# RimWorld Multiplayer Mod - Claude Code Session Guide

## Project Overview

RimWorld Multiplayer mod enables cooperative multiplayer gameplay for RimWorld. Built with C# targeting .NET Framework 4.8 (LangVersion 12), it uses Harmony 2.4.1 for runtime patching and LiteNetLib for UDP networking. The mod synchronizes game state across clients through a deterministic command-based system, ensuring tick-precise simulation alignment.

**Key Technologies**:
- C# 12 (LangVersion), .NET 4.8
- Harmony 2.4.1 (runtime IL patching)
- LiteNetLib (UDP networking)
- RimWorld.MultiplayerAPI 0.6.0
- RestSharp 106.15.0

**Project Structure**:
```
Source/
├── Client/           (260 files) - UI, patching, sync logic, game state
├── Common/           (83 files)  - Networking, serialization, shared systems
├── Server/           (2 files)   - Standalone server implementation
├── MultiplayerLoader/ (5 files)  - Early-stage loader for pre-patching
└── Tests/            (7 files)   - xUnit tests for serialization/packets
```

**Build Output**:
- `Multiplayer.dll` - Main mod assembly
- `MultiplayerCommon.dll` - Shared client/server code
- `MultiplayerLoader.dll` - Early initialization loader
- Dependencies: LiteNetLib, 0MultiplayerAPI, RestSharp

---

## Architecture Fundamentals

### 1. Command-Based Synchronization

All game-changing actions flow through the **ScheduledCommand** system:

```csharp
public class ScheduledCommand(CommandType type, int ticks, int factionId,
                                int mapId, int playerId, byte[] data)
```

**Flow**: Player Action → Sync Handler → ByteWriter Serialization → ClientCommandPacket → Server → Validation → ServerCommandPacket Broadcast → All Clients → Command Queue → Deterministic Execution at Tick

**Command Types**:
- **Global**: `GlobalTimeSpeed`, `PauseAll`, `CreateJoinPoint`
- **Mixed**: `Sync` (method calls), `DebugTools`
- **Map-specific**: `MapTimeSpeed`, `Designator`

### 2. Client-Server Model

**Server (`MultiplayerServer.cs`)**:
- Authoritative 60Hz tick simulation
- Command queue distribution
- Player connection management
- State machines for connection lifecycle
- Can run embedded (in-game host) or standalone (dedicated)

**Client (`Multiplayer.cs`, `MultiplayerGame.cs`)**:
- Receives commands from server
- Local prediction with server reconciliation
- Per-map async time control (`AsyncTimeComp`)
- Desync detection via `SyncCoordinator`
- Replay recording/playback support

### 3. Connection State Machines

Connections progress through states with attribute-based packet handlers:

```
SteamState → JoiningState → LoadingState → PlayingState
```

**Pattern**:
```csharp
[PacketHandler(Packets.Client_Command)]
public void HandleCommand(ByteReader data) { }
```

**States**: `ServerSteamState`, `ServerJoiningState`, `ServerLoadingState`, `ServerPlayingState`

### 4. Sync System - The Core Innovation

Three handler types synchronize game state:

**SyncMethod** - Method call synchronization:
```csharp
// Registration in SyncMethods.cs
SyncMethod.Register(typeof(Pawn_DraftController), nameof(Pawn_DraftController.Drafted))
    .CancelIfAnyArgNull()
    .SetDebugOnly();
```

**SyncField** - Field/property synchronization:
```csharp
// Registration in SyncFields.cs
SyncField.Register(typeof(Pawn_MedicalCareUtility), "MedicalCareSelectButton")
    .InGameLoop();
```

**SyncDelegate** - Lambda/delegate synchronization:
```csharp
SyncDelegate.Register(method, fields);
```

**Attribute-Based Auto-Registration**:
```csharp
[SyncMethod]
public void MyMethod() { }

[SyncWorker]
public static void SyncMyType(SyncWorker sync, ref MyType obj) { }
```

### 5. Serialization System

Custom binary serialization (`SyncSerialization.cs`) supports:
- Primitives, enums, strings
- Collections (Array, List, Dictionary, HashSet, Tuple)
- RimWorld types (Defs, Things, Pawns, Maps)
- Nullable types
- Extensible via `ISynchronizable` or registered handlers

**Core Classes**:
- `ByteWriter`/`ByteReader` - Binary I/O with prefixed length encoding
- `SyncWorkerDictionaryTree` - Type-based dispatch
- `SyncTypeHelper` - Type compatibility checking
- `LoggingByteWriter` - Debug variant for desync investigation

### 6. Packet System

**Modern IPacket Pattern**:
```csharp
[PacketDefinition(Packets.Client_Command)]
public struct ClientCommandPacket : IPacket
{
    public CommandType type;
    public int mapId;
    public byte[] data;

    public void Bind(PacketBuffer buf) {
        buf.BindEnum(ref type);
        buf.Bind(ref mapId);
        buf.BindBytes(ref data);
    }
}
```

**Features**:
- Automatic fragmentation for packets >64KB
- Reassembly on receive
- Max 32MB packet size

### 7. Async Time System

Independent time control per map/world:

```csharp
public interface ITickable {
    int TickableId { get; }
    Queue<ScheduledCommand> Cmds { get; }
    float TimeToTickThrough { get; set; }
    TimeSpeed DesiredTimeSpeed { get; }
    void Tick();
    void ExecuteCmd(ScheduledCommand cmd);
}
```

**Time Control Modes**:
- `HostOnly` - Only host controls speed
- `LowestWins` - Slowest player sets pace
- Vote-based systems

**Components**:
- `AsyncTimeComp` - Per-map time management
- `AsyncWorldTimeComp` - World timeline
- Server coordinates tick execution across all clients

### 8. Session System

Manages complex UI states (caravans, trading, rituals):

```
Session (base)
├── ExposableSession (saved to game)
│   ├── CaravanFormingSession
│   ├── TransporterLoading
│   ├── MpTradeSession
│   └── MapPortalSession
├── SemiPersistentSession (temporary)
│   ├── RitualSession
│   └── PsychicRitualSession
└── PauseLockSession (behavior modifier)
```

**SessionManager** (per Map/World):
- Concurrent session management
- Conflict detection (`ISessionWithCreationRestrictions`)
- Tick callbacks (`ITickingSession`)
- Serialization support (`IHasSessionData`)

### 9. Context System

**FactionContext** - Faction switching:
```csharp
FactionContext.Push(targetFaction);
try { /* operations as targetFaction */ }
finally { FactionContext.Pop(); }
```

**MpContext** - State through sync calls:
```csharp
var context = writer.MpContext();
context.map = currentMap;
```

**ThingContext** - Thing parent tracking during serialization

### 10. Harmony Patching Strategy

**Early Patches** (`EarlyPatchAttribute`):
- Applied during mod construction
- Critical timing patches (RNG, def constructors)

**Late Patches**:
- Applied after all mods load via `LongEventHandler.ExecuteWhenFinished`

**Patch Categories**:
- `Determinism.cs` - Deterministic RNG, sorting, iteration
- `TickPatch.cs` - Game loop interception
- `HashCodes.cs` - Consistent hashing
- `Seeds.cs` - RNG seed management
- `UniqueIds.cs` - Deterministic ID generation
- `Feedback.cs` - UI feedback interception
- `ThingMethodPatches.cs` - Thing/Pawn syncing

**Convention**: `[HarmonyPatch(typeof(Target), nameof(Target.Method))]` above static classes

---

## Core Components Reference

### Critical Entry Points

**`Multiplayer.cs`** - Main static class:
- `InitMultiplayer(ModContentPack)` - Entry point
- `harmony` - Harmony instance
- References: `game`, `session`, `server`
- State properties: `Client`, `IsReplay`, `ShouldSync`, `InInterface`

**`MultiplayerGame.cs`** - Per-game instance:
- Component storage: `gameComp`, `worldComp`, `mapComps`
- Async time components
- Faction management
- Session coordination

**`MultiplayerServer.cs`** - Server implementation:
- 60Hz main loop
- Player connection management
- Command broadcasting
- Tick coordination
- Chat command handling

### Key Systems

**`TickPatch.cs`** - Game loop control:
- Intercepts `TickManager.TickManagerUpdate`
- Simulation speed calculation
- Command queue processing
- Frozen state handling

**`SyncCoordinator.cs`** - Desync detection:
- Collects `ClientSyncOpinion` each tick
- Checksums: random state, map hashes, thing counts
- Compares local vs remote opinions
- Triggers desync event with diff logs

**`ConnectionBase.cs`** - Network abstraction:
- Packet fragmentation/reassembly
- State machine integration
- Send/receive abstractions
- Keepalive support

**`LiteNetManager.cs`** (`INetManager`):
- LiteNetLib wrapper
- UDP communication
- Connection lifecycle
- Direct IP and LAN discovery

### Utility Classes

- `MpReflection` - Reflection helpers
- `TypeCache` - Cached type lookups
- `ThingsById` - Fast thing ID lookup
- `OnMainThread` - Marshal to Unity thread
- `LongEventTask` - Async operations with UI
- `SimpleProfiler` - Performance profiling (debug)
- `DeepProfilerWrapper` - RimWorld profiler integration

### Extension Methods

- `CollectionExtensions` - `RemoveFirst`, `RemoveNulls`, etc.
- `Extensions` - General helpers
- `MpMethodUtil` - Method resolution

---

## Coding Standards

### Naming Conventions

**From `.editorconfig` and `Multiplayer.sln.DotSettings`**:

- **Classes/Types**: PascalCase (`AaBb`) or PascalCase_PascalCase (`AaBb_AaBb`)
- **Enum Members**: PascalCase (`AaBb`) or PascalCase_PascalCase
- **Public Fields**: camelCase (`aaBb`) or PascalCase (`AaBb`) - both allowed
- **Private Fields**: camelCase (`aaBb`)
- **Static Fields (non-private)**: camelCase or PascalCase - both allowed
- **Properties**: PascalCase
- **Methods**: PascalCase
- **Parameters**: camelCase (can use `__` or `___` prefix for special cases)
- **Local Variables**: camelCase
- **Static Singletons**: lowercase (`harmony`, `settings`)
- **Sync Handlers**: Descriptive (`SyncDraftController`, `SyncMedCare`)
- **Patches**: Target class + "Patch" or descriptive (`TickPatch`, `DrawPosPatch`)

### Indentation & Formatting

**From `.editorconfig`**:
```
Default: 2 spaces
C#/JS/TS/SQL: 4 spaces, CRLF line endings
Charset: UTF-8
Insert final newline: true
Trim trailing whitespace: true
```

### File Organization

- **One class per file** (mostly)
- **Nested classes** for tight coupling (e.g., `MultiplayerServer.PlayerInfo`)
- **Partial classes** for large sync registrations (`SyncFields`)
- **Grouped by feature**: `/Syncing/`, `/Networking/`, `/Patches/`, `/Persistent/`, `/AsyncTime/`

### Disabled Inspections (ReSharper)

The team explicitly disables these suggestions:
- `ArrangeTypeMemberModifiers`, `ArrangeTypeModifiers`
- `ConvertIfStatementToSwitchStatement`
- `FieldCanBeMadeReadOnly` (global/local)
- `InvertIf`
- `InvokeAsExtensionMethod`
- `MemberCanBeMadeStatic` (global/local)
- `MemberCanBePrivate`
- `PublicConstructorInAbstractClass`
- `RedundantAssignment`
- `SuggestVarOrType` (all variants)

**Interpretation**: Favor explicit control flow, mutability, and accessibility over automatic refactorings.

### Attribute Usage

- `[HarmonyPatch]` - Harmony patches
- `[EarlyPatch]` - Early application timing
- `[SyncMethod]` / `[SyncWorker]` - Auto sync registration
- `[PacketHandler]` - Packet routing
- `[PacketDefinition]` - Packet metadata

---

## Development Workflows

### Branch & Commit Standards

**From `CONTRIBUTORS.md` and recent commits**:

1. **Base branch**: Always branch from `dev` (not `development`)
2. **Branch naming**: Include issue number: `issue-{number}-{description}`
   - Example: `issue-786-fix-work-tab`
3. **Commit messages**: Prefix with `#{issue_number}`
   - Example: `#786: Fix work tab showing wrong pawns in multifaction`
4. **Commit style**: Descriptive, present tense, focus on "what" and "why"
   - Recent examples:
     - `Fix work tab showing wrong pawns in multifaction (#786)`
     - `Partially revert #780 (#785)`
     - `Introduce INetManager (#779)`

### Pull Request Process

**From `CONTRIBUTORS.md`**:

1. Assign yourself to the issue
2. Create feature branch with issue number
3. Complete feature and **test thoroughly**
4. Create PR to `dev` branch
5. Require **at least two reviewer approvals**
6. Work with reviewers on requested changes
7. Merge via **"Squash and Merge"** method

### Testing Requirements

- Test changes thoroughly before PR
- Run existing xUnit tests in `Source/Tests/`
- For sync changes, test in local multiplayer (multiple instances)
- Verify no desyncs with common scenarios

### Build & Debug Setup

**From Dev Wiki**:

- **Target Platform**: Visual Studio Code on Windows (other platforms "may vary")
- **Required**: .NET 8 or higher installed
- **Clone Location**: `RimWorldDev\Mods\Multiplayer` (build expects this path)
- **Submodules**: Use `git clone --recursive` to fetch language files
- **Build**: Ctrl+Shift+B in IDE → outputs to `Assemblies/` and `AssembliesCustom/`
- **Debugging**: dnSpy on port 55555 (Windows-only), supports multiple instances

---

## Common Patterns

### Adding a Synced Method

```csharp
// In SyncMethods.cs Init()
SyncMethod.Register(typeof(MyClass), nameof(MyClass.MyMethod))
    .CancelIfAnyArgNull()  // Optional: cancel if args are null
    .SetDebugOnly()        // Optional: only sync in debug mode
    .TransformField(...)   // Optional: field transformation
    .ExposeValue(...);     // Optional: expose for inspection
```

### Adding a Synced Field

```csharp
// In SyncFields.cs
SyncField.Register(typeof(MyClass), "myField")
    .InGameLoop()          // Execute in game loop
    .PostApply(...);       // Optional: post-apply callback
```

### Creating a Harmony Patch

```csharp
[HarmonyPatch(typeof(TargetClass), nameof(TargetClass.TargetMethod))]
static class MyDescriptivePatch
{
    static bool Prefix(/* match method signature */)
    {
        // Return false to skip original method
        return true;
    }

    static void Postfix(/* match method signature */)
    {
        // Runs after original method
    }
}
```

### Adding a Packet

```csharp
// 1. Add to Packets enum
public enum Packets : byte
{
    Client_MyPacket = 42,
    // ...
}

// 2. Define packet struct
[PacketDefinition(Packets.Client_MyPacket)]
public struct ClientMyPacket : IPacket
{
    public int data;
    public string message;

    public void Bind(PacketBuffer buf)
    {
        buf.Bind(ref data);
        buf.Bind(ref message);
    }
}

// 3. Add handler in connection state
[PacketHandler(Packets.Client_MyPacket)]
void HandleMyPacket(ByteReader data)
{
    var packet = data.ReadPacket<ClientMyPacket>();
    // Process packet
}
```

### Custom Sync Worker

```csharp
[SyncWorker]
static void SyncMyType(SyncWorker sync, ref MyType obj)
{
    if (sync.isWriting)
    {
        sync.Write(obj.field1);
        sync.Write(obj.field2);
    }
    else
    {
        obj = new MyType
        {
            field1 = sync.Read<int>(),
            field2 = sync.Read<string>()
        };
    }
}
```

### Implementing a Session

```csharp
public class MySession : ExposableSession, ISessionWithCreationRestrictions
{
    public MySession(Map map) : base(map) { }

    public override bool IsSessionValid => /* validation logic */;

    public bool CanExistWith(Session other) => /* conflict check */;

    public override void ExposeData()
    {
        base.ExposeData();
        Scribe_Values.Look(ref myData, "myData");
    }
}
```

### Faction-Aware Operations

```csharp
// Standard pattern for multi-faction support
FactionContext.Push(targetFaction);
try
{
    // Perform faction-specific operations
    DoSomethingAsFaction();
}
finally
{
    FactionContext.Pop();
}
```

### Logging

```csharp
// General RimWorld logging
Log.Message("Info message");
Log.Warning("Non-critical issue");
Log.Error("Error occurred");

// Multiplayer-specific
MpLog.Log("MP-specific info");

// Server-side
ServerLog.Log("Server event");
ServerLog.Error("Server error");
```

---

## Critical Files Reference

### Core Systems
- `/Client/Multiplayer.cs` - Main entry point and static state
- `/Client/MultiplayerGame.cs` - Per-game instance
- `/Common/MultiplayerServer.cs` - Server implementation
- `/Client/Patches/TickPatch.cs` - Game loop control

### Sync System
- `/Client/Syncing/Sync.cs` - Sync registration hub
- `/Common/Syncing/SyncSerialization.cs` - Binary serialization
- `/Client/Syncing/Handler/SyncMethod.cs` - Method synchronization
- `/Client/Syncing/Handler/SyncField.cs` - Field synchronization
- `/Client/Syncing/Handler/SyncDelegate.cs` - Delegate synchronization

### Networking
- `/Common/Networking/ConnectionBase.cs` - Base connection class
- `/Common/Networking/Packets.cs` - Packet definitions
- `/Common/Networking/MpConnectionState.cs` - State machine base
- `/Common/LiteNetManager.cs` - LiteNetLib wrapper

### Commands
- `/Common/ScheduledCommand.cs` - Command data structure
- `/Common/CommandHandler.cs` - Server command processing

### Desyncs
- `/Client/Desyncs/SyncCoordinator.cs` - Desync detection
- `/Client/Desyncs/ClientSyncOpinion.cs` - State snapshots
- `/Client/Desyncs/DesyncTracerSystem.cs` - Trace collection

### Patches
- `/Client/Patches/Determinism.cs` - Deterministic behavior
- `/Client/Patches/Seeds.cs` - RNG seed management
- `/Client/Patches/UniqueIds.cs` - ID generation
- `/Client/Patches/HashCodes.cs` - Consistent hashing

### Async Time
- `/Client/AsyncTime/AsyncTimeComp.cs` - Per-map time control
- `/Client/AsyncTime/AsyncWorldTimeComp.cs` - World timeline
- `/Client/AsyncTime/ITickable.cs` - Tickable interface

### Sessions
- `/Client/Persistent/Session.cs` - Base session class
- `/Client/Persistent/ExposableSession.cs` - Saveable sessions
- `/Client/Persistent/SessionManager.cs` - Session coordination

---

## Known Issues & Active Development

### Current Open Issues (from GitHub)

**High Priority**:
- #659: Events triggering on wrong colony in multifaction
- #669: Scenarios incorrectly handled in multifaction
- #754: `GetRpb` Mac compatibility issue
- #788: Cannot spawn mechanoids

**Active Features**:
- #710: VTR (Vanilla Traits Reimagined) implementation improvements
- #739: Use faction's storyteller instead of AsyncTimeComp's
- #688: Welcome window for new players
- #666: Desync issue template

### Recent PRs (Open)

- #787: Ensure goodbye packet on client disconnect
- #775: Multifaction event fix for incorrect map
- #773: Sync for devmode repair gizmo
- #683: Clean up stack traces (remove useless info, shorten paths)
- #583: Prepatcher warning for rituals

### Common Desync Causes

- Non-deterministic RNG usage (patch with `Determinism.cs` patterns)
- Unsynced collection iteration order (use `CollectionExtensions`)
- Unsynced method calls (register with `SyncMethod`)
- Unsynced field changes (register with `SyncField`)
- Platform-specific behavior (hash codes, sorting, floating point)

---

## Troubleshooting & Debug Tools

### Desync Investigation

1. **Collect sync opinions**: `ClientSyncOpinion` logs contain checksums
2. **Check stack traces**: Desync events include execution traces
3. **Use `LoggingByteWriter`**: Traces serialization operations
4. **Enable deep profiling**: `DeepProfilerWrapper` for performance
5. **Check command queues**: Verify tick alignment across clients

### Network Debugging

- **LiteNetLib statistics**: Connection quality metrics
- **Packet fragmentation**: Check for >64KB packets
- **Keepalive**: Verify client-server heartbeat
- **State transitions**: Log connection state changes

### Performance Profiling

- **`SimpleProfiler`**: Debug builds only, low overhead
- **`DeepProfilerWrapper`**: Integrates with RimWorld profiler
- **Frame time tracking**: `TickPatch` monitors simulation speed

---

## Project-Specific Terminology

From `Multiplayer.sln.DotSettings` user dictionary:

- **Tickable**: Entity that can be ticked (maps, world)
- **Exposable**: RimWorld serializable objects
- **Syncable/Synchronizable**: Can be synchronized across network
- **Despawn**: Remove from game world
- **Ideo**: RimWorld ideology system
- **Psyfocus/Psylinkable**: Psychic power system
- **Tradeable/Transferable**: Items in trade/transfer UI
- **Rottable/Refuelable**: Thing components
- **Humanlike**: Human or humanoid pawns
- **Forbiddable/Haulable**: Item interaction flags
- **Biosculpter**: RimWorld healing/enhancement pod
- **Cryptosleep**: Suspended animation
- **Desync**: State mismatch between clients
- **Multifaction**: Multiple-faction gameplay mode

---

## Important Notes

### Security & Safety

- Input validation required for all network packets
- Command permission checks on server
- No client-side trust for game-changing actions
- Desync detection prevents malicious state manipulation

### Performance Considerations

- 60Hz tick rate requires efficient command processing
- Large packets auto-fragment (>64KB)
- Async time allows independent map speeds
- Session system minimizes state synchronization

### Compatibility

- Harmony patches may conflict with other mods
- MultiplayerAPI provides compatibility layer
- Prepatcher required for some RimWorld features (rituals)
- Steam integration for authentication (optional)

---

## Quick Reference Commands

### Building
```bash
# Visual Studio / Rider
Ctrl+Shift+B  # Build solution

# CLI (if configured)
dotnet build Source/Multiplayer.sln
```

### Testing
```bash
# Run xUnit tests
dotnet test Source/Tests/Tests.csproj
```

### Git Workflow
```bash
# Clone with submodules
git clone --recursive https://github.com/rwmt/Multiplayer.git

# Create feature branch from dev
git checkout dev
git pull origin dev
git checkout -b issue-123-my-feature

# Commit with issue reference
git commit -m "#123: Add sync for new feature"
```

### Debugging (Windows)
1. Launch RimWorld with Doorstop (Unity debugging enabled)
2. Attach dnSpy to port 55555
3. Set breakpoints in decompiled or source code
4. Enable "Show hidden compiler generated types" in dnSpy options

---

## Resources

- **Discord**: https://discord.gg/S4bxXpv
- **Dev Wiki**: https://hackmd.io/@rimworldmultiplayer/dev-home
- **Steam Workshop**: https://steamcommunity.com/sharedfiles/filedetails/?id=2606448745
- **Documentation**: https://hackmd.io/@rimworldmultiplayer/docs/
- **Issues/PRs**: https://github.com/rwmt/Multiplayer
- **Main Branch**: `master`
- **Active Development**: `dev`

---

## Summary for AI Assistants

When contributing to this codebase:

1. **Always branch from `dev`** (not master or development)
2. **Use issue numbers** in branch names and commit messages
3. **Test thoroughly** before PR, especially for sync changes
4. **Follow naming conventions**: PascalCase classes, camelCase fields/params
5. **Use 4-space indentation for C#** (2 spaces for other files)
6. **Register synced methods/fields** in `SyncMethods.cs`/`SyncFields.cs`
7. **Use Harmony attributes** for patches: `[HarmonyPatch(typeof(X), nameof(X.Y))]`
8. **Implement packets** with `IPacket` interface and `PacketDefinition` attribute
9. **Handle factions** with `FactionContext.Push/Pop` pattern
10. **Log appropriately**: `MpLog` for MP-specific, `ServerLog` for server, `Log` for general
11. **Require 2+ reviewer approvals** for PRs
12. **Merge via "Squash and Merge"** to keep history clean
13. **Check for desyncs** when modifying simulation code
14. **Verify determinism** when adding RNG, sorting, or ID generation

The architecture prioritizes deterministic execution, efficient command-based sync, and comprehensive desync detection to enable stable cooperative gameplay.
