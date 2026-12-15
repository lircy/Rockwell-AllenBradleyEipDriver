# AllenBradleyEipDriver

EtherNet/IP communication driver for Rockwell Allen-Bradley ControlLogix / CompactLogix / SoftLogix PLCs, written in C# (the only managed dependency is the `Microsoft.Extensions.Logging` abstraction shipped in `Lib\`).

- Target framework: .NET Framework 4.0 (C# 7.3, buildable with VS2017+)
- Namespace: `AB_EIP_CONTROL_LOGIX_SERIES`
- Verified environment: SoftLogix5800 v21.11 (1789-L60/A), RSLogix 5000 v21 project

## Features

| Category | Details |
|---|---|
| Connection | TCP 44818, RegisterSession, ForwardOpen / LargeForwardOpen (automatic fallback when large-packet negotiation fails), KeepAlive |
| Reliability | Automatic reconnection on link loss (exponential backoff, configurable retries/intervals), connection sequence-number validation, stale-response cleanup, immediate detection of remote close |
| Read | Single tag, batch read (multi-service packing & splitting), array batch read, bit addressing (`Tag.0` / `Tag.DN`), whole-struct read, struct arrays |
| Write | Single tag, batch write, bit write (Read-Modify-Write), whole-struct write, struct array element write |
| Tag tree | Online browse (lazy expansion), offline parsing of `.acd` project archives; both online and offline tree nodes carry the External Access flag |
| Device info | Friendly names for vendor / device type / product family / catalog number (CIP code tables); `ShortDescription` prints an RSLinx-style description |

## Package Layout

```
AllenBradleyEipDriver.sln                 Solution file
├─ Lib\                                   Prebuilt assemblies
│  ├─ AllenBradleyEipDriver.dll           Driver library (namespace: AB_EIP_CONTROL_LOGIX_SERIES)
│  └─ Net4x.Extensions.Logging.Abstractions.dll   ILogger abstraction dependency
├─ TestAllenBradleyEipDriver.Console\     Console demo
└─ TestAllenBradleyEipDriver.GUI\         WinForms demo
```

## Quick Start

```csharp
using AB_EIP_CONTROL_LOGIX_SERIES;

var driver = new AllenBradleyEipDriver();
// driver.Logger = new MyLogger();        // optional: inject Microsoft.Extensions.Logging.ILogger

// Connect (port defaults to 44818, slot defaults to 1)
bool ok = driver.Connect("192.168.0.1", 44818, 1);   // true = success

// Tag tree: offline .acd archive, or online from the PLC
bool loaded = driver.LoadSymbolsFromFile("project.acd");   // or: driver.LoadSymbolsFromPLC()

// Browse the tree: null = top level; pass a node's SymbolPath to expand it
List<SymbolNode> groups = driver.Browse(null);
List<SymbolNode> leaves = driver.LoadAllSymbolicInfo();   // all leaf symbols

// Batch read
var names = new List<string> { "BOOL1", "ut1.userint1" };
List<PValue> values;
ok = driver.Read(names, out values);       // values[i].ToString() shows the value

// Write (typed value)
ok = driver.Write("HMI_Speed", PValue.Create(VarType.REAL, 12.5));

driver.Disconnect();                       // idempotent; Dispose() is equivalent
```

Optional automatic reconnection (disabled by default) and connection-state events are available; reconnect notifications are raised on a background thread, so UI consumers must marshal back to the UI thread themselves.

## API Reference

### AllenBradleyEipDriver — Methods

| Member | Description |
|---|---|
| `bool Connect(string host, int port = 44818, byte slot = 1)` | Establish TCP + CIP connection; `true` on success |
| `void Disconnect()` | Disconnect and release resources (idempotent; `Dispose()` is equivalent) |
| `bool LoadSymbolsFromPLC()` | Load the tag tree online |
| `bool LoadSymbolsFromFile(string path)` | Load the tag tree from an `.acd` archive (`.acd` only) |
| `List<SymbolNode> Browse(string symbolPath)` | Expand one level of the tree (`null` = top level; lazy loading) |
| `List<SymbolNode> LoadAllSymbolicInfo()` | Fully expand and return all symbols |
| `bool Read(List<string> tags, out List<PValue> values)` | Batch read |
| `bool Read(string tag, int count, out List<PValue> values)` | Array / struct-array batch read |
| `bool Write(string tag, PValue value)` | Single write (`PValue.Create(VarType.X, val)`; use a `.bit` suffix on the tag for bit writes) |
| `bool Write(List<string> tags, List<PValue> values)` | Batch write |
| `bool WriteByText(string tag, string text)` | Write by text, auto-parsed to the tag type |
| `bool TryResolveSymbolType(string symbolPath, out VarType datatype)` | Data type by symbol path, straight from the loaded tree (no node to fetch first) |
| `bool TryResolveSymbolNode(string symbolPath, out SymbolNode node)` | Node lookup by symbol path, straight from the loaded tree (index lookup, no walk): returns a plain value node identical to what `Browse` hands out, spelled the way the tree spells it; `false` + `null` when the tree is not loaded or the path is not in it, never throws |

### AllenBradleyEipDriver — Properties

| Member | Description |
|---|---|
| `bool IsConnected` | Connection state |
| `DeviceInfo DeviceInformation` | Device info (available after Connect) |
| `int LastErrorCode` / `string LastErrorText` | Per-instance result of the last operation |
| `ILogger Logger` | Optional logging injection (NullLogger when unset) |
| `LogLevel MinimumLogLevel` | Minimum log level forwarded to `Logger` |
| `ReconnectOptions Reconnect` | Auto-reconnect config: `Enabled` / `MaxRetries` / `InitialDelayMs` / `MaxDelayMs` / `Multiplier` |
| `int ReconnectAttempts` | Reconnect attempt counter |
| Events `ConnectionLost` / `Reconnecting` / `Reconnected` | Reconnect notifications (background thread; UI must marshal) |

### SymbolNode (tree node / symbol)

| Member | Description |
|---|---|
| `string Name` / `string SymbolPath` | Node name / full symbol path (e.g. `Program:MainProg1.local_bool1`, `ut11[0,0].userint1`) |
| `VarType Datatype` | Data type |
| `bool IsContainer` | `true` for groups / structs / arrays that can be expanded further |
| `VarType ArrayDataType` | Element type, only meaningful when `Datatype == ARRAY` |
| `int[] ArrayDims` / `int[] ArrayLowerBounds` | Per-dimension element count / first index of an array-name node, in declaration order and of equal length; `null` on every other node. Offline from the `.acd`, in the same packed shape as the elements the tree publishes (a BOOL array is DWORD-packed: 32 BOOLs = 1 DWORD element); online from the type object's `Lx/Ly/Lz`, indices always starting at 0. A host that composes `tag[i]` paths must use `ArrayLowerBounds` |
| `AccessRight Access` | External access flag (members inherit from the owning tag) |
| `string Comment` | Declaration comment; empty when none. Offline (`.acd`) it carries the tag-level / struct-member-level description stored in the project file; online it is always empty because the controller's symbol object exposes no description attribute |

### PValue value types

`PValue.Create(VarType.X, value)` builds a typed value; `ValueBool/ValueSInt/ValueInt/ValueDInt/ValueLInt/ValueUSInt/ValueUInt/ValueUDInt/ValueULInt/ValueReal/ValueLReal/ValueString/ValueStruct/...` are also available directly. Struct values resolve member names recursively (nested structs/arrays included).

## Symbol Path Syntax

- Controller-scoped tags: `Tag`, `Tag[2]`, `Tag[0,1]`, `Struct.member`, `Struct[0,0].member`
- Program scope: `Program:MainProg1.local_bool1`
- Module tags: `Local:3:C.Data[0]` (whole reads are limited by the PLC; reading per member is recommended)
- Bit addressing: `BOOL1.0` (numeric bit), `timer1.DN` (named bit); bit writes internally use Read-Modify-Write
- STRING is expanded as struct members `s1.LEN` / `s1.DATA[n]`, and can also be read/written as a whole
- Symbol paths are case-insensitive on every path surface (`Browse` parent path, `TryResolveSymbolType`, `TryResolveSymbolNode`, read / write / array read / whole-struct write); lookups report the tree's own spelling, and read/write normalize the caller's spelling to it before the request goes out

## Notes & Known Limitations

1. **Whole-struct access on user-defined UDTs** requires the tag tree to be loaded first — call `LoadSymbolsFromPLC()` / `LoadAllSymbolicInfo()` before a cold whole-struct read/write, otherwise an explicit error is raised.
2. Tags with External Access = `None` are hidden entirely by Rockwell — neither online browse nor the offline tree lists them (consistent with RSLogix behavior).
3. Batch reads are automatically grouped by the negotiated packet size; Partial Transfer automatically degrades to a single-tag whole read.
4. When writing a BOOL tag, the driver writes a whole byte (PLC BOOL storage semantics); use the `.bit` suffix for bit operations.
5. Thread safety: requests on a single connection are serialized internally; concurrent reads from multiple threads sharing one driver instance will be serialized — for throughput, prefer batch reads over multithreaded single reads.
6. Reconnect events are raised on a background thread; WinForms/WPF subscribers must marshal back to the UI thread themselves.
7. **BOOL arrays are presented as packed DWORD arrays** (the CIP storage view, not the Studio 5000 declared view): a `BOOL[64]` tag is stored and addressed by the PLC as `DWORD[2]`, so both online browse and the offline `.acd` tree show it as an `ARRAY` of `DWORD` (`ba[0]` / `ba[1]`). Individual bits are reached with the `.bit` suffix (`ba[0].0` .. `ba[1].31`); `ba[2]` / `ba[63]` are rejected with "Path destination unknown".
8. **The symbol-tree index is keyed by the node's full path** (case-insensitive) instead of a 32-bit hash of it, so two different tags can no longer land on the same entry.

## References & Acknowledgements

- Struct read/write, batch read/write, LargeForwardOpen, etc. ported from [node-ethernet-ip](https://github.com/BrianDAdams/node-ethernet-ip)
- `.acd` parsing based on the reverse-engineering work of [hutcheb/acd](https://github.com/hutcheb/acd)
- L5X parsing previously referenced [L5Sharp](https://github.com/tjkalkes/L5Sharp) (that parser has been removed; `.acd` only is supported now)

## Test Demos

**Console** (`TestAllenBradleyEipDriver.Console.exe`):

```
TestAllenBradleyEipDriver.Console.exe <host> [port=44818] [slot=1] [symbolFile]
```

Connects to the PLC, loads the tag tree (offline `.acd` archive when `symbolFile`
is given, otherwise online from the PLC), prints the top-level tag groups,
sample-reads up to 8 readable leaf tags, then disconnects. Read-only demo —
write examples are shown as comments at the end of `Program.cs`.

**GUI** (`TestAllenBradleyEipDriver.GUI.exe`): enter host/port/slot in the connection
area -> load a `.acd` project or fetch the online tree -> pick tags in the tree
(lazy expansion) -> single-point read/write. Driver-internal logs are written to the
log area through the injected ILogger.