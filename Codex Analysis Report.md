# Codex Subprocess and Terminal I/O System Analysis

## Executive Summary

This document provides a comprehensive analysis of Codex's subprocess management, terminal I/O handling, and advanced character processing systems. Codex implements sophisticated mechanisms for managing child processes, capturing output streams, handling signals, and processing terminal input with proper Unicode support.

## 1. PROCESS MANAGEMENT ARCHITECTURE

### 1.1 System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    Codex Process Manager                         │
│                                                                   │
│  ┌────────────────────────────────────────────────────────┐    │
│  │              ProcessStore (Max 64 processes)            │    │
│  │                                                          │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐            │    │
│  │  │Process 1 │  │Process 2 │  │Process N │  ...       │    │
│  │  │PID: 1234 │  │PID: 5678 │  │PID: 9012 │            │    │
│  │  │TTY: true │  │TTY: false│  │TTY: true │            │    │
│  │  │Last: T1  │  │Last: T2  │  │Last: T3  │            │    │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘            │    │
│  │       │             │             │                     │    │
│  └───────┼─────────────┼─────────────┼─────────────────────┘    │
│          │             │             │                           │
│          ▼             ▼             ▼                           │
│  ┌──────────────────────────────────────────────────────┐      │
│  │           LRU Eviction Policy                         │      │
│  │  • Protects 8 most recent processes                   │      │
│  │  • Evicts oldest exited processes first               │      │
│  │  • Falls back to LRU for running processes            │      │
│  └──────────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Core Process Management

**File Reference**: `codex/codex-rs/core/src/unified_exec/process_manager.rs`

Codex uses a sophisticated process management system that allows multiple tool executions to be run concurrently and reused efficiently:

- **Process Pool**: Maintains up to 64 concurrent processes with LRU (Least Recently Used) eviction policy
- **Process Reuse**: Processes are kept in memory and reused for subsequent tool calls
- **LRU Eviction Protection**: Protects 8 most-recently-used processes from being evicted
- **Process ID Management**: Generates random process IDs in production or deterministic IDs in tests

### 1.3 Process Lifecycle Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    Process Lifecycle                             │
└─────────────────────────────────────────────────────────────────┘

1. SPAWN REQUEST
   ├─> Allocate Process ID (random or deterministic)
   ├─> Check sandbox permissions
   └─> Determine TTY vs Pipe mode

2. PROCESS CREATION
   ├─> Open PTY pair (master/slave) or pipe
   ├─> Set process group (setpgid)
   ├─> Set parent death signal (Linux: PR_SET_PDEATHSIG)
   ├─> Spawn child process
   └─> Close slave FD in parent

3. I/O SETUP
   ├─> Create broadcast channel for output (256 buffer)
   ├─> Create MPSC channel for input (128 buffer)
   ├─> Spawn reader thread (blocking, 8KB buffer)
   ├─> Spawn writer task (async)
   └─> Spawn exit watcher task

4. EXECUTION
   ├─> Stream output to subscribers
   ├─> Accept input via write_stdin()
   ├─> Update last_used timestamp
   └─> Monitor exit status

5. TERMINATION
   ├─> Detect process exit
   ├─> Collect remaining output (50ms grace period)
   ├─> Emit ExecCommandEnd event
   ├─> Remove from ProcessStore
   └─> Cleanup resources (abort tasks, close FDs)

6. EVICTION (if pool full)
   ├─> Sort by last_used timestamp
   ├─> Protect 8 most recent
   ├─> Prefer exited processes
   └─> Kill process group (SIGKILL)
```

**Key Implementation Details**:
- **File**: `codex/codex-rs/core/src/unified_exec/process_manager.rs:115-246`
- **Spawn Function**: `codex/codex-rs/utils/pty/src/pty.rs:59-174`
- **Process Group Setup**: `codex/codex-rs/utils/pty/src/process_group.rs`

### 1.4 Process Store Structure

The process manager maintains an in-memory store of processes with metadata:

```rust
struct ProcessEntry {
    process: Arc<UnifiedExecProcess>,
    call_id: String,
    process_id: String,
    command: Vec<String>,
    tty: bool,
    last_used: Instant,
}
```

**File Reference**: `codex/codex-rs/core/src/unified_exec/mod.rs`

## 2. SUBPROCESS IMPLEMENTATION

### 2.1 PTY-based Process Spawning Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    PTY Architecture                              │
└─────────────────────────────────────────────────────────────────┘

                    ┌──────────────────┐
                    │  Codex Process   │
                    │   (Parent)       │
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │  portable-pty    │
                    │  openpty()       │
                    └────────┬─────────┘
                             │
              ┌──────────────┴──────────────┐
              │                             │
         ┌────▼─────┐                 ┌────▼─────┐
         │  Master  │                 │  Slave   │
         │   FD     │                 │   FD     │
         └────┬─────┘                 └────┬─────┘
              │                             │
    ┌─────────┼─────────┐                  │
    │         │         │                  │
┌───▼───┐ ┌──▼───┐ ┌───▼────┐      ┌─────▼──────┐
│Reader │ │Writer│ │ Waiter │      │Child Process│
│Thread │ │ Task │ │  Task  │      │  (bash,    │
│       │ │      │ │        │      │   python,  │
│8KB buf│ │Async │ │Blocking│      │   etc.)    │
└───┬───┘ └──▲───┘ └───┬────┘      └────────────┘
    │        │         │
    │        │         │
    ▼        │         ▼
Broadcast    │      Exit Code
Channel      │      (oneshot)
(256 buf)    │
             │
          MPSC Channel
          (128 buf)
```

**File Reference**: `codex/codex-rs/utils/pty/src/pty.rs:59-174`

Codex uses `portable-pty` library for cross-platform PTY management:

- **Cross-platform support**: Uses `native_pty_system()` on Unix and `ConPtySystem` on Windows
- **Standard Configuration**: 24×80 PTY size with standard environment
- **Process Group Management**: Ensures child processes run in isolated groups

**Environment Variables Set** (`process_manager.rs:50-61`):
```
NO_COLOR=1, TERM=dumb, LANG=C.UTF-8, LC_CTYPE=C.UTF-8,
LC_ALL=C.UTF-8, COLORTERM="", PAGER=cat, GIT_PAGER=cat,
GH_PAGER=cat, CODEX_CI=1
```

### 2.2 Asynchronous I/O Handling Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    I/O Flow Architecture                         │
└─────────────────────────────────────────────────────────────────┘

OUTPUT FLOW (Child → Parent):
═══════════════════════════════

Child Process (bash/python/etc)
    │
    │ writes to stdout/stderr
    ▼
PTY Slave FD
    │
    │ (kernel PTY driver)
    ▼
PTY Master FD
    │
    │ read() in blocking thread
    ▼
Reader Thread (spawn_blocking)
    │
    │ buf = [0u8; 8_192]
    │ reader.read(&mut buf)
    ▼
Broadcast Channel (tokio::sync::broadcast)
    │
    ├──────────────┬──────────────┬──────────────┐
    │              │              │              │
    ▼              ▼              ▼              ▼
Subscriber 1  Subscriber 2  Subscriber 3  OutputBuffer
(UI Stream)   (Transcript)  (Events)      (Collection)
    │              │              │              │
    └──────────────┴──────────────┴──────────────┘
                         │
                         ▼
              Tool Response / UI Display


INPUT FLOW (Parent → Child):
═══════════════════════════

User Input / Tool Call
    │
    │ write_stdin(data)
    ▼
MPSC Channel Sender (tokio::sync::mpsc)
    │
    │ writer_tx.send(bytes)
    ▼
MPSC Channel Receiver
    │
    │ writer_rx.recv().await
    ▼
Writer Task (async)
    │
    │ writer.lock().await
    │ writer.write_all(&bytes)
    │ writer.flush()
    ▼
PTY Master FD
    │
    │ (kernel PTY driver)
    ▼
PTY Slave FD
    │
    │ appears on stdin
    ▼
Child Process
```

**Key Implementation Details**:

**File**: `codex/codex-rs/utils/pty/src/pty.rs:97-127`

Core I/O management uses Tokio's asynchronous capabilities:

```rust
// Output Reader (blocking thread for PTY reading)
let reader_handle: JoinHandle<()> = tokio::task::spawn_blocking(move || {
    let mut buf = [0u8; 8_192];
    loop {
        match reader.read(&mut buf) {
            Ok(0) => break,  // EOF
            Ok(n) => {
                let _ = output_tx_clone.send(buf[..n].to_vec());  // Broadcast output
            }
            Err(e) if e.kind() == ErrorKind::Interrupted => continue,
            Err(e) if e.kind() == ErrorKind::WouldBlock => {
                std::thread::sleep(Duration::from_millis(5)); continue;
            }
            Err(_) => break,
        }
    }
});

// Input Writer (asynchronous)
let writer_handle: JoinHandle<()> = tokio::spawn({
    let writer = Arc::clone(&writer);
    async move {
        while let Some(bytes) = writer_rx.recv().await {
            let mut guard = writer.lock().await;
            use std::io::Write;
            let _ = guard.write_all(&bytes);
            let _ = guard.flush();
        }
    }
});
```

**Why This Architecture Works**:

1. **Broadcast Channel**: Multiple subscribers can receive the same output simultaneously
   - UI can display real-time output
   - Transcript can record full session
   - Events can be emitted for logging
   - OutputBuffer collects for tool responses

2. **Blocking Reader Thread**: PTY reads are blocking operations, so they run in `spawn_blocking`
   - Prevents blocking the async runtime
   - 8KB buffer size balances memory and throughput
   - Handles EINTR and EWOULDBLOCK gracefully

3. **Async Writer**: Input writing is async to avoid blocking on slow processes
   - MPSC channel queues input
   - Mutex ensures sequential writes
   - Flush ensures data reaches child immediately

4. **Output Collection with Deadline** (`process_manager.rs:539-598`):
   - Collects output until deadline expires
   - Provides 50ms grace period after process exit
   - Handles both streaming and snapshot collection

### 2.3 Signal Handling and Process Group Management

```
┌─────────────────────────────────────────────────────────────────┐
│              Signal Forwarding Architecture                      │
└─────────────────────────────────────────────────────────────────┘

USER PRESSES Ctrl-C:
═══════════════════

Terminal
    │
    │ Ctrl-C (SIGINT)
    ▼
Codex TUI Process (Parent)
    │
    │ Signal handler intercepts
    ▼
Process Manager
    │
    │ Lookup process by ID
    ▼
kill_process_group_by_pid(child_pid)
    │
    │ 1. getpgid(child_pid) → pgid
    │ 2. killpg(pgid, SIGKILL)
    ▼
Process Group (PGID)
    │
    ├─────────┬─────────┬─────────┐
    │         │         │         │
    ▼         ▼         ▼         ▼
Child    Grandchild Grandchild Grandchild
Process  Process 1  Process 2  Process 3
(bash)   (python)   (node)     (etc.)
    │         │         │         │
    └─────────┴─────────┴─────────┘
              │
              ▼
        All terminated


PROCESS GROUP ISOLATION:
═══════════════════════

Fork/Exec Sequence:
    │
    ▼
pre_exec hook runs in child:
    │
    ├─> setpgid(0, 0)           // Create new process group
    │                            // Child becomes group leader
    │
    ├─> setsid()                // Start new session (detach from TTY)
    │                            // Only for non-interactive processes
    │
    └─> prctl(PR_SET_PDEATHSIG, SIGTERM)  // Linux only
                                           // Send SIGTERM if parent dies
    │
    ▼
Child Process Spawned
    │
    ├─> PGID = PID (group leader)
    ├─> No controlling TTY (if detached)
    └─> Will receive SIGTERM if parent dies


PARENT DEATH SIGNAL (Linux):
═══════════════════════════

Parent Process
    │
    │ Captures parent PID before fork
    │ parent_pid = getpid()
    ▼
Fork
    │
    ├──────────────┬──────────────┐
    │              │              │
Parent         Child          Race Condition Check
    │              │              │
    │              ├─> prctl(PR_SET_PDEATHSIG, SIGTERM)
    │              │
    │              ├─> if getppid() != parent_pid:
    │              │       raise(SIGTERM)  // Parent died during fork
    │              │
    │              └─> Continue execution
    │
    │ (if parent dies)
    │
    X (parent exits)
         │
         │ Kernel sends SIGTERM to child
         ▼
    Child receives SIGTERM
         │
         └─> Cleanup and exit
```

**File References**:
- **Process Group Management**: `codex/codex-rs/utils/pty/src/process_group.rs`
- **Signal Forwarding**: `codex/codex-rs/utils/pty/src/process_group.rs:86-112`

Codex implements robust process group management:

**Key Functions**:

1. **`set_process_group()`** (line 71-78):
   ```rust
   pub fn set_process_group() -> io::Result<()> {
       let result = unsafe { libc::setpgid(0, 0) };
       if result == -1 {
           Err(io::Error::last_os_error())
       } else {
           Ok(())
       }
   }
   ```
   - Called in `pre_exec` hook
   - Makes child the leader of its own process group
   - Isolates child from parent's process group

2. **`set_parent_death_signal()`** (line 27-39) - Linux only:
   ```rust
   pub fn set_parent_death_signal(parent_pid: libc::pid_t) -> io::Result<()> {
       if unsafe { libc::prctl(libc::PR_SET_PDEATHSIG, libc::SIGTERM) } == -1 {
           return Err(io::Error::last_os_error());
       }

       // Race condition check: parent may have died between fork and prctl
       if unsafe { libc::getppid() } != parent_pid {
           unsafe { libc::raise(libc::SIGTERM); }
       }

       Ok(())
   }
   ```
   - Ensures child terminates if parent dies unexpectedly
   - Prevents orphaned processes
   - Handles race condition between fork and exec

3. **`detach_from_tty()`** (line 49-59):
   ```rust
   pub fn detach_from_tty() -> io::Result<()> {
       let result = unsafe { libc::setsid() };
       if result == -1 {
           let err = io::Error::last_os_error();
           if err.raw_os_error() == Some(libc::EPERM) {
               return set_process_group();
           }
           return Err(err);
       }
       Ok(())
   }
   ```
   - Creates new session for non-interactive children
   - Detaches from controlling terminal
   - Falls back to `setpgid` if already session leader

4. **`kill_process_group_by_pid()`** (line 90-112):
   ```rust
   pub fn kill_process_group_by_pid(pid: u32) -> io::Result<()> {
       let pid = pid as libc::pid_t;
       let pgid = unsafe { libc::getpgid(pid) };
       if pgid == -1 {
           let err = io::Error::last_os_error();
           if err.kind() != ErrorKind::NotFound {
               return Err(err);
           }
           return Ok(());
       }

       let result = unsafe { libc::killpg(pgid, libc::SIGKILL) };
       if result == -1 {
           let err = io::Error::last_os_error();
           if err.kind() != ErrorKind::NotFound {
               return Err(err);
           }
       }

       Ok(())
   }
   ```
   - Resolves process group ID from PID
   - Sends SIGKILL to entire process group
   - Handles "process not found" gracefully

**Why This Matters**:

- **Ctrl-C Forwarding**: When user presses Ctrl-C, Codex can terminate the entire process tree, not just the immediate child
- **Zombie Prevention**: Parent death signal ensures children don't become zombies
- **Clean Shutdown**: Process groups ensure all descendants are terminated together
- **Security**: Process isolation prevents children from affecting parent's terminal state

## 3. TERMINAL I/O AND INPUT PROCESSING

### 3.1 Character Input Processing Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│              Terminal Input Processing Flow                      │
└─────────────────────────────────────────────────────────────────┘

User Keyboard Input
    │
    │ Raw key events
    ▼
Terminal Event Handler
    │
    ├─> Ctrl+C → Signal handler
    ├─> Ctrl+D → EOF handling
    ├─> Backspace → delete_backward()
    ├─> Delete → delete_forward()
    ├─> Arrow keys → cursor movement
    └─> Printable chars → insert_str()
    │
    ▼
TextArea Widget (textarea.rs)
    │
    ├─> Maintains text buffer (String)
    ├─> Tracks cursor position (byte offset)
    ├─> Manages text elements (placeholders, etc.)
    └─> Uses unicode-segmentation for boundaries
    │
    ▼
Grapheme-Aware Operations
    │
    ├─> prev_atomic_boundary() for backspace
    ├─> next_atomic_boundary() for delete
    └─> Respects UTF-8 char boundaries
    │
    ▼
Text Buffer Update
    │
    └─> replace_range() with proper boundaries
```

**File Reference**: `codex/codex-rs/tui/src/bottom_pane/textarea.rs`

### 3.2 Backspace and Unicode Character Handling

#### 3.2.1 The Problem: Naive Backspace Implementation

```
NAIVE APPROACH (WRONG):
═══════════════════════

Text: "Hello 你好 👨‍👩‍👧‍👦"
Bytes: [H][e][l][l][o][ ][你(3 bytes)][好(3 bytes)][ ][👨‍👩‍👧‍👦(25 bytes)]

User presses backspace:
    cursor_pos -= 1  // WRONG! Might split UTF-8 sequence

Result: "Hello 你好 �"  // Corrupted! Partial emoji bytes


CODEX APPROACH (CORRECT):
═════════════════════════

Text: "Hello 你好 👨‍👩‍👧‍👦"
Grapheme clusters: [H][e][l][l][o][ ][你][好][ ][👨‍👩‍👧‍👦]

User presses backspace:
    1. Get current position
    2. Find previous grapheme boundary
    3. Delete entire grapheme cluster

Result: "Hello 你好 "  // Correct! Entire emoji deleted
```

#### 3.2.2 Grapheme Cluster Boundary Detection

```
┌─────────────────────────────────────────────────────────────────┐
│           Grapheme Cluster Boundary Detection                    │
└─────────────────────────────────────────────────────────────────┘

Example: "A你👨‍👩‍👧‍👦B"

Byte Layout:
┌─┬─────────┬───────────────────────────────────────┬─┐
│A│  你     │        👨‍👩‍👧‍👦                      │B│
│1│ 3 bytes │         25 bytes                      │1│
└─┴─────────┴───────────────────────────────────────┴─┘
 0  1     4   5                                  30 31

Grapheme Boundaries: [0, 1, 4, 29, 30, 31]

Character Details:
- 'A': 1 byte, 1 grapheme cluster
- '你': 3 bytes (E4 BD A0), 1 grapheme cluster
- '👨‍👩‍👧‍👦': 25 bytes, 1 grapheme cluster
  - 👨 (U+1F468) Man
  - ZWJ (U+200D) Zero-Width Joiner
  - 👩 (U+1F469) Woman
  - ZWJ (U+200D)
  - 👧 (U+1F467) Girl
  - ZWJ (U+200D)
  - 👦 (U+1F466) Boy
- 'B': 1 byte, 1 grapheme cluster


Backspace Operation:
═══════════════════

Cursor at position 31 (after 'B'):
    │
    ├─> prev_atomic_boundary(31)
    │   └─> GraphemeCursor::prev_boundary()
    │       └─> Returns 30 (start of 'B')
    │
    └─> delete_range(30..31)
        └─> Result: "A你👨‍👩‍👧‍👦"

Cursor at position 30 (after emoji):
    │
    ├─> prev_atomic_boundary(30)
    │   └─> GraphemeCursor::prev_boundary()
    │       └─> Returns 5 (start of emoji)
    │
    └─> delete_range(5..30)
        └─> Result: "A你B"  // Entire emoji deleted!

Cursor at position 5 (after '你'):
    │
    ├─> prev_atomic_boundary(5)
    │   └─> GraphemeCursor::prev_boundary()
    │       └─> Returns 1 (start of '你')
    │
    └─> delete_range(1..5)
        └─> Result: "A👨‍👩‍👧‍👦B"  // Entire Chinese char deleted!
```

#### 3.2.3 Implementation Details

**File**: `codex/codex-rs/tui/src/bottom_pane/textarea.rs:964-1014`

Codex implements sophisticated text editing capabilities that properly handle Unicode characters:

```rust
fn prev_atomic_boundary(&self, pos: usize) -> usize {
    if pos == 0 {
        return 0;
    }

    // Handle element boundaries (emojis, special characters)
    if let Some(idx) = self.elements.iter().position(|e| pos > e.range.start && pos <= e.range.end) {
        return self.elements[idx].range.start;
    }

    // Use Unicode grapheme clustering for proper character boundary detection
    let mut gc = unicode_segmentation::GraphemeCursor::new(pos, self.text.len(), false);
    match gc.prev_boundary(&self.text, 0) {
        Ok(Some(b)) => {
            if let Some(idx) = self.find_element_containing(b) {
                self.elements[idx].range.start
            } else {
                b
            }
        }
        Ok(None) => 0,
        Err(_) => pos.saturating_sub(1),
    }
}
```

**Key Features**:

1. **Element Awareness**: Treats special text elements (like placeholders) as atomic units
2. **Grapheme Cursor**: Uses `unicode_segmentation::GraphemeCursor` for proper Unicode handling
3. **Fallback Safety**: Falls back to byte-level subtraction on error (rare)
4. **Boundary Validation**: Ensures we never split a grapheme cluster

### 3.3 Delete Operations

```rust
pub fn delete_backward(&mut self, n: usize) {
    if n == 0 || self.cursor_pos == 0 {
        return;
    }
    let mut target = self.cursor_pos;
    for _ in 0..n {
        target = self.prev_atomic_boundary(target);  // Correct boundary detection
        if target == 0 {
            break;
        }
    }
    self.replace_range(target..self.cursor_pos, "");
}

pub fn delete_forward(&mut self, n: usize) {
    if n == 0 || self.cursor_pos >= self.text.len() {
        return;
    }
    let mut target = self.cursor_pos;
    for _ in 0..n {
        target = self.next_atomic_boundary(target);  // Correct boundary detection
        if target >= self.text.len() {
            break;
        }
    }
    self.replace_range(self.cursor_pos..target, "");
}
```

**File Reference**: `codex/codex-rs/tui/src/bottom_pane/textarea.rs:483-509`

### 3.4 Unicode Text Processing Deep Dive

```
┌─────────────────────────────────────────────────────────────────┐
│              Unicode Processing Architecture                     │
└─────────────────────────────────────────────────────────────────┘

Dependencies:
├─> unicode-segmentation (grapheme cluster detection)
├─> unicode-width (display width calculation)
└─> Rust's built-in UTF-8 validation

Text Representation:
═══════════════════

Internal Storage: String (UTF-8 encoded bytes)
    │
    ├─> Cursor Position: byte offset (not character index!)
    ├─> Text Elements: Vec<TextElement> (special ranges)
    └─> Kill Buffer: String (for yank/paste)

Grapheme Iteration:
    for (byte_pos, grapheme) in text.grapheme_indices(true) {
        // byte_pos: byte offset in string
        // grapheme: &str representing one grapheme cluster
    }

Character Boundary Validation:
    if text.is_char_boundary(pos) {
        // Safe to split string at this position
    }


Example: Chinese Input with Backspace
═════════════════════════════════════

Input: "你好世界"
Bytes: [E4 BD A0][E5 A5 BD][E4 B8 96][E7 95 8C]
       └─ 你 ─┘└─ 好 ─┘└─ 世 ─┘└─ 界 ─┘
Positions: 0    3    6    9    12

Cursor at position 12 (after 界):
    │
    ├─> User presses backspace
    │
    ├─> prev_atomic_boundary(12)
    │   └─> GraphemeCursor finds boundary at 9
    │
    ├─> delete_range(9..12)
    │   └─> Removes bytes [E7 95 8C]
    │
    └─> Result: "你好世" (cursor at 9)

Cursor at position 9 (after 世):
    │
    ├─> User presses backspace
    │
    ├─> prev_atomic_boundary(9)
    │   └─> GraphemeCursor finds boundary at 6
    │
    ├─> delete_range(6..9)
    │   └─> Removes bytes [E4 B8 96]
    │
    └─> Result: "你好" (cursor at 6)


Why This Works Correctly:
═════════════════════════

1. GraphemeCursor respects Unicode grapheme cluster boundaries
2. Each Chinese character is one grapheme cluster
3. Backspace deletes entire grapheme, not individual bytes
4. No partial UTF-8 sequences are ever created
5. Display width is calculated correctly for CJK characters
```

**File Reference**: `codex/codex-rs/tui/src/bottom_pane/textarea.rs:1-20`

The system uses `unicode_segmentation` and `unicode_width` crates for robust Unicode handling:

```rust
// Proper grapheme cluster iteration
for (pos, ch) in self.text.grapheme_indices(true) {
    // Process each grapheme cluster properly
}

// UTF-8 boundary safety
if self.text.is_char_boundary(pos) {
    // Safe to split at this point
}
```

**Additional Text Operations**:

1. **Word-based deletion** (`textarea.rs:511-526`):
   ```rust
   pub fn delete_backward_word(&mut self) {
       let start = self.beginning_of_previous_word();
       self.kill_range(start..self.cursor_pos);
   }

   pub fn delete_forward_word(&mut self) {
       let end = self.end_of_next_word();
       if end > self.cursor_pos {
           self.kill_range(self.cursor_pos..end);
       }
   }
   ```

2. **Line-based operations** (`textarea.rs:528-556`):
   ```rust
   pub fn kill_to_end_of_line(&mut self) {
       let eol = self.end_of_current_line();
       let range = if self.cursor_pos == eol {
           if eol < self.text.len() {
               Some(self.cursor_pos..eol + 1)
           } else {
               None
           }
       } else {
           Some(self.cursor_pos..eol)
       };

       if let Some(range) = range {
           self.kill_range(range);
       }
   }
   ```

3. **Yank (paste) operation** (`textarea.rs:558-564`):
   ```rust
   pub fn yank(&mut self) {
       if self.kill_buffer.is_empty() {
           return;
       }
       let text = self.kill_buffer.clone();
       self.insert_str(&text);
   }
   ```

## 4. SIGNAL HANDLING AND TERMINATION

### 4.1 Ctrl-C Handling

Codex properly forwards interrupt signals to child processes:

- **SIGINT Forwarding**: Ctrl-C is sent to the correct process group
- **Process Group Isolation**: Child processes run in their own process groups
- **Graceful Cleanup**: Processes are terminated with `SIGKILL` when needed

### 4.2 Signal Architecture

```rust
// Process termination uses:
// 1. Process group identification via getpgid()
// 2. Group-wide killing via killpg()
// 3. Parent-child relationship management
```

## 5. PYTHON IMPLEMENTATION GUIDE

To replicate Codex's subprocess management in Python, here's a comprehensive approach:

### 5.1 Complete PTY Process Manager

```python
import pty
import os
import subprocess
import asyncio
import signal
import select
import time
from typing import Tuple, Optional, Dict, List
from dataclasses import dataclass
from collections import OrderedDict

@dataclass
class ProcessEntry:
    """Represents a managed process"""
    process: subprocess.Popen
    master_fd: int
    command: List[str]
    tty: bool
    last_used: float
    output_queue: asyncio.Queue
    input_queue: asyncio.Queue
    reader_task: Optional[asyncio.Task] = None
    writer_task: Optional[asyncio.Task] = None
    exit_code: Optional[int] = None


class PythonProcessManager:
    """
    Python implementation of Codex's process management system.

    Features:
    - PTY-based process spawning
    - Process pooling with LRU eviction
    - Async I/O handling
    - Signal forwarding
    - Process group management
    """

    def __init__(self, max_processes: int = 64, protected_count: int = 8):
        self.processes: Dict[int, ProcessEntry] = {}
        self.max_processes = max_processes
        self.protected_count = protected_count
        self.process_id_counter = 1000

    async def spawn_pty_process(
        self,
        command: List[str],
        cwd: str = None,
        env: Dict[str, str] = None
    ) -> Tuple[int, ProcessEntry]:
        """
        Spawn a process with PTY support.

        Mimics: codex/codex-rs/utils/pty/src/pty.rs:59-174
        """
        # Check if we need to evict processes
        if len(self.processes) >= self.max_processes:
            await self._prune_processes()

        # Create PTY pair
        master_fd, slave_fd = pty.openpty()

        # Set PTY size (24x80 like Codex)
        import fcntl
        import termios
        import struct
        winsize = struct.pack('HHHH', 24, 80, 0, 0)
        fcntl.ioctl(slave_fd, termios.TIOCSWINSZ, winsize)

        # Prepare environment
        process_env = os.environ.copy()
        if env:
            process_env.update(env)

        # Add Codex-style environment variables
        process_env.update({
            'NO_COLOR': '1',
            'TERM': 'dumb',
            'LANG': 'C.UTF-8',
            'LC_CTYPE': 'C.UTF-8',
            'LC_ALL': 'C.UTF-8',
            'COLORTERM': '',
            'PAGER': 'cat',
            'GIT_PAGER': 'cat',
            'GH_PAGER': 'cat',
            'CODEX_CI': '1',
        })

        # Create process with PTY and process group isolation
        def preexec_fn():
            """
            Pre-exec function to set up process group.
            Mimics: codex/codex-rs/utils/pty/src/process_group.rs
            """
            # Create new process group (setpgid(0, 0))
            os.setpgid(0, 0)

            # Set parent death signal (Linux only)
            if hasattr(signal, 'SIGTERM'):
                try:
                    import ctypes
                    import ctypes.util
                    libc = ctypes.CDLL(ctypes.util.find_library('c'))
                    PR_SET_PDEATHSIG = 1
                    libc.prctl(PR_SET_PDEATHSIG, signal.SIGTERM)
                except:
                    pass  # Not on Linux or prctl not available

        process = subprocess.Popen(
            command,
            stdin=slave_fd,
            stdout=slave_fd,
            stderr=slave_fd,
            cwd=cwd,
            env=process_env,
            preexec_fn=preexec_fn,
            start_new_session=False  # We handle this in preexec_fn
        )

        # Close slave fd in parent process
        os.close(slave_fd)

        # Set master FD to non-blocking
        import fcntl
        flags = fcntl.fcntl(master_fd, fcntl.F_GETFL)
        fcntl.fcntl(master_fd, fcntl.F_SETFL, flags | os.O_NONBLOCK)

        # Create queues for I/O
        output_queue = asyncio.Queue(maxsize=256)
        input_queue = asyncio.Queue(maxsize=128)

        # Create process entry
        pid = process.pid
        entry = ProcessEntry(
            process=process,
            master_fd=master_fd,
            command=command,
            tty=True,
            last_used=time.time(),
            output_queue=output_queue,
            input_queue=input_queue
        )

        # Start I/O tasks
        entry.reader_task = asyncio.create_task(
            self._reader_loop(pid, master_fd, output_queue)
        )
        entry.writer_task = asyncio.create_task(
            self._writer_loop(pid, master_fd, input_queue)
        )

        # Start exit watcher
        asyncio.create_task(self._exit_watcher(pid, process))

        # Store process
        self.processes[pid] = entry

        return pid, entry

    async def _reader_loop(self, pid: int, master_fd: int, output_queue: asyncio.Queue):
        """
        Read output from PTY in a loop.
        Mimics: codex/codex-rs/utils/pty/src/pty.rs:97-113
        """
        loop = asyncio.get_event_loop()

        while True:
            try:
                # Use run_in_executor for blocking read
                data = await loop.run_in_executor(
                    None,
                    self._read_pty,
                    master_fd
                )

                if not data:
                    break  # EOF

                # Broadcast to queue (non-blocking)
                try:
                    output_queue.put_nowait(data)
                except asyncio.QueueFull:
                    # Drop oldest data if queue is full
                    try:
                        output_queue.get_nowait()
                        output_queue.put_nowait(data)
                    except:
                        pass

            except Exception as e:
                break

        # Reader finished
        if pid in self.processes:
            self.processes[pid].reader_task = None

    def _read_pty(self, master_fd: int) -> bytes:
        """Blocking read from PTY with proper error handling"""
        try:
            return os.read(master_fd, 8192)
        except OSError as e:
            if e.errno in (errno.EAGAIN, errno.EWOULDBLOCK):
                time.sleep(0.005)  # 5ms like Codex
                return b''
            elif e.errno == errno.EIO:
                return b''  # EOF
            else:
                raise

    async def _writer_loop(self, pid: int, master_fd: int, input_queue: asyncio.Queue):
        """
        Write input to PTY in a loop.
        Mimics: codex/codex-rs/utils/pty/src/pty.rs:117-127
        """
        while True:
            try:
                data = await input_queue.get()
                if data is None:
                    break  # Shutdown signal

                # Write to PTY
                os.write(master_fd, data)

            except Exception as e:
                break

        # Writer finished
        if pid in self.processes:
            self.processes[pid].writer_task = None

    async def _exit_watcher(self, pid: int, process: subprocess.Popen):
        """Watch for process exit"""
        loop = asyncio.get_event_loop()

        # Wait for process to exit
        exit_code = await loop.run_in_executor(None, process.wait)

        # Update entry
        if pid in self.processes:
            self.processes[pid].exit_code = exit_code

    async def write_stdin(self, pid: int, data: bytes) -> bool:
        """
        Write data to process stdin.
        Mimics: codex/codex-rs/core/src/unified_exec/process_manager.rs:248-335
        """
        if pid not in self.processes:
            return False

        entry = self.processes[pid]
        entry.last_used = time.time()

        try:
            await entry.input_queue.put(data)
            # Give process time to react (100ms like Codex)
            await asyncio.sleep(0.1)
            return True
        except:
            return False

    async def read_output(self, pid: int, timeout: float = 2.0) -> bytes:
        """
        Read output from process with timeout.
        Mimics: codex/codex-rs/core/src/unified_exec/process_manager.rs:539-598
        """
        if pid not in self.processes:
            return b''

        entry = self.processes[pid]
        output = bytearray()
        deadline = time.time() + timeout

        while time.time() < deadline:
            try:
                remaining = deadline - time.time()
                if remaining <= 0:
                    break

                data = await asyncio.wait_for(
                    entry.output_queue.get(),
                    timeout=min(remaining, 0.1)
                )
                output.extend(data)

            except asyncio.TimeoutError:
                # Check if process exited
                if entry.exit_code is not None:
                    # Give 50ms grace period for remaining output
                    try:
                        data = await asyncio.wait_for(
                            entry.output_queue.get(),
                            timeout=0.05
                        )
                        output.extend(data)
                    except asyncio.TimeoutError:
                        break
                continue

        return bytes(output)

    def forward_signal(self, pid: int, sig: int = signal.SIGINT):
        """
        Forward signal to process group.
        Mimics: codex/codex-rs/utils/pty/src/process_group.rs:90-112
        """
        try:
            # Get process group ID
            pgid = os.getpgid(pid)
            # Send signal to entire process group
            os.killpg(pgid, sig)
        except ProcessLookupError:
            pass  # Process already dead
        except Exception:
            pass

    def terminate_process(self, pid: int):
        """
        Terminate process and cleanup.
        Mimics: codex/codex-rs/utils/pty/src/process_group.rs:90-112
        """
        if pid not in self.processes:
            return

        entry = self.processes[pid]

        # Kill process group
        try:
            pgid = os.getpgid(pid)
            os.killpg(pgid, signal.SIGKILL)
        except:
            pass

        # Cancel tasks
        if entry.reader_task:
            entry.reader_task.cancel()
        if entry.writer_task:
            entry.writer_task.cancel()

        # Close FD
        try:
            os.close(entry.master_fd)
        except:
            pass

        # Remove from store
        del self.processes[pid]

    async def _prune_processes(self):
        """
        Evict oldest process using LRU policy.
        Mimics: codex/codex-rs/core/src/unified_exec/process_manager.rs:600-648
        """
        if len(self.processes) < self.max_processes:
            return

        # Sort by last_used
        sorted_pids = sorted(
            self.processes.keys(),
            key=lambda pid: self.processes[pid].last_used,
            reverse=True
        )

        # Protect most recent processes
        protected = set(sorted_pids[:self.protected_count])

        # Find candidate to evict (prefer exited processes)
        candidate = None
        for pid in sorted(self.processes.keys(),
                         key=lambda p: self.processes[p].last_used):
            if pid in protected:
                continue
            if self.processes[pid].exit_code is not None:
                candidate = pid
                break

        # If no exited process, evict oldest
        if candidate is None:
            for pid in sorted(self.processes.keys(),
                            key=lambda p: self.processes[p].last_used):
                if pid not in protected:
                    candidate = pid
                    break

        if candidate:
            self.terminate_process(candidate)


# Example usage:
async def main():
    manager = PythonProcessManager()

    # Spawn a bash process
    pid, entry = await manager.spawn_pty_process(['bash', '-i'])

    # Write command
    await manager.write_stdin(pid, b'echo "Hello World"\n')

    # Read output
    output = await manager.read_output(pid, timeout=1.0)
    print(output.decode('utf-8', errors='replace'))

    # Terminate
    manager.terminate_process(pid)

if __name__ == '__main__':
    asyncio.run(main())
```

## 6. KEY SYSTEM FEATURES

### 6.1 Output Streaming Architecture

```rust
// Broadcast channel for output streaming
let (output_tx, _) = broadcast::channel::<Vec<u8>>(256);

// Process reader in separate thread
let reader_handle: JoinHandle<()> = tokio::task::spawn_blocking(move || {
    let mut buf = [0u8; 8_192];
    loop {
        match reader.read(&mut buf) {
            Ok(0) => break,  // EOF
            Ok(n) => {
                let _ = output_tx_clone.send(buf[..n].to_vec());  // Broadcast
            }
            Err(e) if e.kind() == ErrorKind::Interrupted => continue,
            Err(_) => break,
        }
    }
});
```

### 6.2 Process Pool Management

```rust
// LRU-based process pool eviction
fn prune_processes_if_needed(store: &mut ProcessStore) -> bool {
    if store.processes.len() < MAX_UNIFIED_EXEC_PROCESSES {
        return false;
    }

    // Protect 8 most recently used processes
    let protected: HashSet<String> = by_recency
        .iter()
        .take(8)
        .map(|(process_id, _, _)| process_id.clone())
        .collect();

    // Evict oldest exited processes
    let candidate = lru
        .iter()
        .find(|(process_id, _, exited)|
            !protected.contains(process_id) && *exited
        );

    // ... eviction logic
}
```

## 7. ADVANCED CHARACTER HANDLING

### 7.1 Grapheme Cluster Detection

Codex leverages the `unicode-segmentation` crate for precise Unicode handling:

```rust
use unicode_segmentation::GraphemeCursor;

fn get_grapheme_cluster_boundaries(text: &str) -> Vec<usize> {
    let mut boundaries = Vec::new();
    let mut cursor = GraphemeCursor::new(0, text.len(), true);

    while let Some(pos) = cursor.next_boundary(text, 0) {
        boundaries.push(pos);
    }

    boundaries
}
```

### 7.2 Emoji and Complex Character Handling

```rust
// Handles emoji ZWJ sequences (like 👨‍👩‍👧‍👦)
// Properly treats multi-codepoint sequences as atomic units
// Ensures backspace deletes entire emoji, not individual codepoints
```

## 8. PERFORMANCE OPTIMIZATIONS

### 8.1 Efficient Memory Usage

- **Buffered Reading**: 8KB buffer size for PTY readers
- **Stream Processing**: Broadcast channels for efficient output distribution
- **Memory Management**: Proper cleanup of dead processes

### 8.2 Concurrency Patterns

- **Tokio-based**: Async I/O for high-throughput processing
- **Separate Threads**: Blocking readers for PTY operations
- **Channel-based Communication**: Efficient inter-process communication

## 9. SECURITY CONSIDERATIONS

### 9.1 Process Isolation

- **Process Groups**: Each child runs in isolated process group
- **Session Management**: Detach from controlling TTY for non-interactive processes
- **Resource Limits**: Parent-child relationships managed properly

### 9.2 Signal Safety

- **Proper Signal Handling**: SIGINT and SIGTERM forwarded correctly
- **Race Condition Prevention**: Parent death signal handling for Linux
- **Graceful Shutdown**: Proper cleanup of resources on termination

### 5.3 Complete Python Unicode Text Editor

```python
import unicodedata
try:
    import regex  # pip install regex
    HAS_REGEX = True
except ImportError:
    import re as regex
    HAS_REGEX = False

class UnicodeTextEditor:
    """
    Complete Unicode-aware text editor implementation.
    Mimics: codex/codex-rs/tui/src/bottom_pane/textarea.rs
    """

    def __init__(self, text: str = ""):
        self.text = text
        self.cursor_pos = 0
        self.kill_buffer = ""

    def get_grapheme_boundaries(self) -> list:
        """Get grapheme cluster boundaries"""
        if HAS_REGEX:
            boundaries = [0]
            for match in regex.finditer(r'\X', self.text):
                boundaries.append(match.end())
            return boundaries
        else:
            # Fallback: use character boundaries
            return [i for i in range(len(self.text) + 1)]

    def prev_boundary(self, pos: int) -> int:
        """Find previous grapheme boundary"""
        if pos == 0:
            return 0
        boundaries = self.get_grapheme_boundaries()
        for i in range(len(boundaries) - 1, -1, -1):
            if boundaries[i] < pos:
                return boundaries[i]
        return 0

    def next_boundary(self, pos: int) -> int:
        """Find next grapheme boundary"""
        if pos >= len(self.text):
            return len(self.text)
        boundaries = self.get_grapheme_boundaries()
        for boundary in boundaries:
            if boundary > pos:
                return boundary
        return len(self.text)

    def delete_backward(self, count: int = 1):
        """Delete backward by grapheme clusters"""
        if count == 0 or self.cursor_pos == 0:
            return
        target = self.cursor_pos
        for _ in range(count):
            target = self.prev_boundary(target)
            if target == 0:
                break
        self.text = self.text[:target] + self.text[self.cursor_pos:]
        self.cursor_pos = target

    def delete_forward(self, count: int = 1):
        """Delete forward by grapheme clusters"""
        if count == 0 or self.cursor_pos >= len(self.text):
            return
        target = self.cursor_pos
        for _ in range(count):
            target = self.next_boundary(target)
            if target >= len(self.text):
                break
        self.text = self.text[:self.cursor_pos] + self.text[target:]

    def insert(self, s: str):
        """Insert text at cursor"""
        self.text = self.text[:self.cursor_pos] + s + self.text[self.cursor_pos:]
        self.cursor_pos += len(s)


# Test the implementation
if __name__ == '__main__':
    editor = UnicodeTextEditor("Hello 你好 👨‍👩‍👧‍👦 World")
    editor.cursor_pos = len("Hello 你好 👨‍👩‍👧‍👦")
    print(f"Before: '{editor.text}'")
    editor.delete_backward(1)
    print(f"After deleting emoji: '{editor.text}'")
    assert "👨‍👩‍👧‍👦" not in editor.text
    print("✅ Unicode handling works correctly!")
```

## 6. OVERALL SYSTEM ARCHITECTURE

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         CODEX SYSTEM ARCHITECTURE                            │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                              USER LAYER                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│  Terminal UI (TUI)                                                           │
│  ├─> Chat Composer (textarea.rs)                                            │
│  │   ├─> Unicode-aware text editing                                         │
│  │   ├─> Grapheme cluster detection                                         │
│  │   └─> Keyboard event handling                                            │
│  └─> Display Rendering                                                       │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          PROCESS MANAGEMENT LAYER                            │
├─────────────────────────────────────────────────────────────────────────────┤
│  UnifiedExecProcessManager (process_manager.rs)                             │
│  ├─> ProcessStore (64 process pool, LRU eviction)                          │
│  ├─> Process ID allocation (random/deterministic)                           │
│  ├─> exec_command() - spawn and collect output                             │
│  ├─> write_stdin() - send input to process                                 │
│  └─> terminate_all_processes() - cleanup                                    │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            PTY/PIPE LAYER                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│  PTY System (pty.rs)                                                         │
│  ├─> portable-pty (cross-platform)                                          │
│  │   ├─> Unix: native_pty_system()                                          │
│  │   └─> Windows: ConPtySystem                                              │
│  ├─> PTY Configuration (24x80, environment vars)                            │
│  └─> Process Group Setup (process_group.rs)                                 │
│      ├─> setpgid(0, 0) - create process group                              │
│      ├─> setsid() - detach from TTY                                         │
│      └─> prctl(PR_SET_PDEATHSIG) - parent death signal                     │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            I/O HANDLING LAYER                                │
├─────────────────────────────────────────────────────────────────────────────┤
│  Async I/O (Tokio-based)                                                     │
│  ├─> Reader Thread (spawn_blocking)                                         │
│  │   ├─> 8KB buffer reads from PTY master                                   │
│  │   ├─> Broadcast channel (256 buffer)                                     │
│  │   └─> Multiple subscribers (UI, transcript, events)                      │
│  ├─> Writer Task (async)                                                     │
│  │   ├─> MPSC channel (128 buffer)                                          │
│  │   ├─> Mutex-protected writes                                             │
│  │   └─> Immediate flush                                                     │
│  └─> Exit Watcher (spawn_blocking)                                          │
│      ├─> wait() for process exit                                            │
│      ├─> 50ms grace period for remaining output                             │
│      └─> Emit ExecCommandEnd event                                          │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          SIGNAL HANDLING LAYER                               │
├─────────────────────────────────────────────────────────────────────────────┤
│  Process Group Management (process_group.rs)                                │
│  ├─> kill_process_group_by_pid()                                            │
│  │   ├─> getpgid(pid) - get process group ID                               │
│  │   └─> killpg(pgid, SIGKILL) - kill entire group                         │
│  ├─> Ctrl-C Forwarding                                                       │
│  │   └─> Signal sent to process group, not just child                       │
│  └─> Orphan Prevention                                                       │
│      └─> Parent death signal ensures cleanup                                │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            CHILD PROCESSES                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│  bash, python, node, git, etc.                                              │
│  ├─> Running in isolated process groups                                     │
│  ├─> Connected via PTY (interactive) or pipes (non-interactive)            │
│  ├─> Environment configured for non-interactive use                         │
│  └─> Can spawn grandchildren (all in same process group)                   │
└─────────────────────────────────────────────────────────────────────────────┘


DATA FLOW:
═════════

User Input → TextArea → ProcessManager → write_stdin() → MPSC Channel
    → Writer Task → PTY Master → PTY Slave → Child Process

Child Output → PTY Slave → PTY Master → Reader Thread → Broadcast Channel
    → [UI Display, Transcript, Events, OutputBuffer] → User/Tool Response
```

## 7. KEY IMPLEMENTATION FILES

| Component | File Path | Lines | Description |
|-----------|-----------|-------|-------------|
| Process Manager | `core/src/unified_exec/process_manager.rs` | 115-666 | Main process pool and lifecycle management |
| PTY Spawning | `utils/pty/src/pty.rs` | 59-174 | Cross-platform PTY process spawning |
| Process Groups | `utils/pty/src/process_group.rs` | 1-158 | Signal handling and process isolation |
| Text Editor | `tui/src/bottom_pane/textarea.rs` | 483-1014 | Unicode-aware text editing |
| I/O Handling | `core/src/unified_exec/process.rs` | 44-80 | Output buffering and streaming |
| Async Watchers | `core/src/unified_exec/async_watcher.rs` | - | Exit monitoring and event emission |

## 8. ADVANCED CHARACTER HANDLING

### 8.1 Grapheme Cluster Detection

Codex leverages the `unicode-segmentation` crate for precise Unicode handling:

```rust
use unicode_segmentation::GraphemeCursor;

fn get_grapheme_cluster_boundaries(text: &str) -> Vec<usize> {
    let mut boundaries = Vec::new();
    let mut cursor = GraphemeCursor::new(0, text.len(), true);

    while let Some(pos) = cursor.next_boundary(text, 0) {
        boundaries.push(pos);
    }

    boundaries
}
```

### 8.2 Emoji and Complex Character Handling

```rust
// Handles emoji ZWJ sequences (like 👨‍👩‍👧‍👦)
// Properly treats multi-codepoint sequences as atomic units
// Ensures backspace deletes entire emoji, not individual codepoints
```

## 9. PERFORMANCE OPTIMIZATIONS

### 9.1 Efficient Memory Usage

- **Buffered Reading**: 8KB buffer size for PTY readers
- **Stream Processing**: Broadcast channels for efficient output distribution
- **Memory Management**: Proper cleanup of dead processes

### 9.2 Concurrency Patterns

- **Tokio-based**: Async I/O for high-throughput processing
- **Separate Threads**: Blocking readers for PTY operations
- **Channel-based Communication**: Efficient inter-process communication

## 10. SECURITY CONSIDERATIONS

### 10.1 Process Isolation

- **Process Groups**: Each child runs in isolated process group
- **Session Management**: Detach from controlling TTY for non-interactive processes
- **Resource Limits**: Parent-child relationships managed properly

### 10.2 Signal Safety

- **Proper Signal Handling**: SIGINT and SIGTERM forwarded correctly
- **Race Condition Prevention**: Parent death signal handling for Linux
- **Graceful Shutdown**: Proper cleanup of resources on termination

## 11. CONCLUSION

Codex's subprocess and terminal I/O systems demonstrate sophisticated engineering in:

1. **Process Management**: Efficient pooling and reuse of processes with LRU eviction
2. **Terminal Handling**: Cross-platform PTY support with proper signal forwarding
3. **Unicode Processing**: Robust grapheme cluster detection for international character support
4. **Concurrency**: Asynchronous I/O with proper resource management
5. **Security**: Proper isolation and cleanup of child processes

### Key Takeaways for Python Implementation:

1. **Use PTY for Interactive Processes**: `pty.openpty()` provides terminal emulation
2. **Process Group Isolation**: `os.setpgid(0, 0)` in `preexec_fn` prevents signal leakage
3. **Async I/O**: Use `asyncio` with `run_in_executor` for blocking PTY reads
4. **Unicode Handling**: Use `regex` library with `\X` pattern for grapheme clusters
5. **Signal Forwarding**: Use `os.killpg()` to terminate entire process groups
6. **Parent Death Signal**: Use `prctl(PR_SET_PDEATHSIG)` on Linux to prevent orphans

The system's strength lies in its attention to detail in handling edge cases like Unicode characters, signal propagation, and process lifecycle management - all critical for a reliable terminal-based tool execution system.

### Further Reading:

- **PTY Programming**: Stevens & Rago, "Advanced Programming in the UNIX Environment"
- **Unicode Segmentation**: Unicode Standard Annex #29 (Text Segmentation)
- **Process Groups**: POSIX.1-2017 Process Groups and Sessions
- **Async I/O**: Tokio documentation and async Rust patterns