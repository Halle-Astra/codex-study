# Codex 子进程和终端 I/O 系统分析

## 执行摘要

本文档提供对 Codex 子进程管理、终端 I/O 处理和高级字符处理系统的全面分析。Codex 实现了管理子进程、捕获输出流、处理信号以及使用适当的 Unicode 支持处理终端输入的复杂机制。

## 1. 进程管理架构

### 1.1 系统架构概览

```
┌─────────────────────────────────────────────────────────────────┐
│                    Codex 进程管理器                             │
│                                                                   │
│  ┌────────────────────────────────────────────────────────┐    │
│  │              进程存储 (最大64个进程)                   │    │
│  │                                                          │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐            │    │
│  │  │进程 1    │  │进程 2    │  │进程 N    │  ...       │    │
│  │  │PID: 1234 │  │PID: 5678 │  │PID: 9012 │            │    │
│  │  │TTY: true │  │TTY: false│  │TTY: true │            │    │
│  │  │最后使用: T1│  │最后使用: T2│  │最后使用: T3│            │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘            │    │
│  │       │             │             │                     │    │
│  └───────┼─────────────┼─────────────┼─────────────────────┘    │
│          │             │             │                           │
│          ▼             ▼             ▼                           │
│  ┌──────────────────────────────────────────────────────┐      │
│  │           LRU 淘汰策略                                │      │
│  │  • 保护8个最近使用的进程                             │      │
│  │  • 优先淘汰已退出的最老进程                          │      │
│  │  • 对运行中的进程回退到LRU策略                       │      │
│  └──────────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 核心进程管理

**文件参考**: `codex/codex-rs/core/src/unified_exec/process_manager.rs`

Codex 使用复杂的进程管理系统，允许多个工具执行同时运行并高效复用：

- **进程池**: 最多维护64个并发进程，使用LRU（最近最少使用）淘汰策略
- **进程复用**: 进程保留在内存中，供后续工具调用复用
- **LRU淘汰保护**: 保护8个最近使用的进程不被淘汰
- **进程ID管理**: 在生产环境中生成随机进程ID，或在测试中生成确定性ID

### 1.3 进程生命周期流程

```
┌─────────────────────────────────────────────────────────────────┐
│                    进程生命周期                                 │
└─────────────────────────────────────────────────────────────────┘

1. 创建请求
   ├─> 分配进程ID（随机或确定性）
   ├─> 检查沙箱权限
   └─> 确定TTY模式或管道模式

2. 进程创建
   ├─> 打开PTY对（主/从）
   ├─> 设置进程组（setpgid）
   ├─> 设置父进程死亡信号（Linux: PR_SET_PDEATHSIG）
   ├─> 创建子进程
   └─> 在父进程中关闭从FD

3. I/O设置
   ├─> 创建广播通道用于输出（256缓冲区）
   ├─> 创建MPSC通道用于输入（128缓冲区）
   ├─> 启动读取器线程（阻塞，8KB缓冲区）
   ├─> 启动写入器任务（异步）
   └─> 启动退出监视器任务

4. 执行
   ├─> 流式输出到订阅者
   ├─> 通过write_stdin()接受输入
   ├─> 更新最后使用时间戳
   └─> 监视退出状态

5. 终止
   ├─> 检测进程退出
   ├─> 收集剩余输出（50ms宽限期）
   ├─> 发出ExecCommandEnd事件
   ├─> 从ProcessStore中移除
   └─> 清理资源（中止任务，关闭FD）

6. 淘汰（如果池已满）
   ├─> 按最后使用时间排序
   ├─> 保护8个最近的进程
   ├─> 优先淘汰已退出进程
   └─> 终止进程组（SIGKILL）
```

**关键实现细节**:
- **文件**: `codex/codex-rs/core/src/unified_exec/process_manager.rs:115-246`
- **创建函数**: `codex/codex-rs/utils/pty/src/pty.rs:59-174`
- **进程组设置**: `codex/codex-rs/utils/pty/src/process_group.rs`

### 1.4 进程存储结构

进程管理器维护内存中的进程存储及其元数据：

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

**文件参考**: `codex/codex-rs/core/src/unified_exec/mod.rs`

## 2. 子进程实现

### 2.1 基于PTY的进程创建架构

```
┌─────────────────────────────────────────────────────────────────┐
│                    PTY 架构                                     │
└─────────────────────────────────────────────────────────────────┘

                    ┌──────────────────┐
                    │  Codex 进程      │
                    │   (父进程)       │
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
         │  主FD    │                 │  从FD    │
         │  Master  │                 │  Slave   │
         └────┬─────┘                 └────┬─────┘
              │                             │
    ┌─────────┼─────────┐                  │
    │         │         │                  │
┌───▼───┐ ┌──▼───┐ ┌───▼────┐      ┌─────▼──────┐
│读取器 │ │写入器│ │等待器  │      │子进程       │
│线程   │ │任务  │ │任务    │      │  (bash,    │
│       │ │      │ │        │      │   python,  │
│8KB缓冲│ │异步  │ │阻塞式  │      │   etc.)    │
└───┬───┘ └──▲───┘ └───┬────┘      └────────────┘
    │        │         │
    │        │         │
    ▼        │         ▼
广播通道     │      退出码
(256缓冲)   │      (一次性通道)
             │
          MPSC 通道
          (128缓冲)
```

**文件参考**: `codex/codex-rs/utils/pty/src/pty.rs:59-174`

Codex 使用 `portable-pty` 库进行跨平台PTY管理：

- **跨平台支持**: Unix上使用 `native_pty_system()`，Windows上使用 `ConPtySystem`
- **标准配置**: 24×80 PTY尺寸，标准环境
- **进程组管理**: 确保子进程在隔离的组中运行

**设置的环境变量** (`process_manager.rs:50-61`):
```
NO_COLOR=1, TERM=dumb, LANG=C.UTF-8, LC_CTYPE=C.UTF-8,
LC_ALL=C.UTF-8, COLORTERM="", PAGER=cat, GIT_PAGER=cat,
GH_PAGER=cat, CODEX_CI=1
```

### 2.2 异步I/O处理架构

```
┌─────────────────────────────────────────────────────────────────┐
│                    I/O 流架构                                   │
└─────────────────────────────────────────────────────────────────┘

输出流 (子进程 → 父进程):
═══════════════════════════════

子进程 (bash/python/etc)
    │
    │ 写入stdout/stderr
    ▼
PTY 从FD
    │
    │ (内核PTY驱动)
    ▼
PTY 主FD
    │
    │ 在阻塞线程中read()
    ▼
读取器线程 (spawn_blocking)
    │
    │ buf = [0u8; 8_192]
    │ reader.read(&mut buf)
    ▼
广播通道 (tokio::sync::broadcast)
    │
    ├──────────────┬──────────────┬──────────────┐
    │              │              │              │
    ▼              ▼              ▼              ▼
订阅者1      订阅者2      订阅者3      输出缓冲
(UI流)     (转录记录)   (事件)      (收集)
    │              │              │              │
    └──────────────┴──────────────┴──────────────┘
                         │
                         ▼
              工具响应 / UI显示


输入流 (父进程 → 子进程):
═══════════════════════════

用户输入 / 工具调用
    │
    │ write_stdin(data)
    ▼
MPSC通道发送器 (tokio::sync::mpsc)
    │
    │ writer_tx.send(bytes)
    ▼
MPSC通道接收器
    │
    │ writer_rx.recv().await
    ▼
写入器任务 (异步)
    │
    │ writer.lock().await
    │ writer.write_all(&bytes)
    │ writer.flush()
    ▼
PTY 主FD
    │
    │ (内核PTY驱动)
    ▼
PTY 从FD
    │
    │ 出现在stdin上
    ▼
子进程
```

**关键实现细节**:

**文件**: `codex/codex-rs/utils/pty/src/pty.rs:97-127`

核心I/O管理使用Tokio的异步能力：

```rust
// 输出读取器（用于PTY读取的阻塞线程）
let reader_handle: JoinHandle<()> = tokio::task::spawn_blocking(move || {
    let mut buf = [0u8; 8_192];
    loop {
        match reader.read(&mut buf) {
            Ok(0) => break,  // EOF
            Ok(n) => {
                let _ = output_tx_clone.send(buf[..n].to_vec());  // 广播输出
            }
            Err(e) if e.kind() == ErrorKind::Interrupted => continue,
            Err(e) if e.kind() == ErrorKind::WouldBlock => {
                std::thread::sleep(Duration::from_millis(5)); continue;
            }
            Err(_) => break,
        }
    }
});

// 输入写入器（异步）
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

**为什么这个架构有效**：

1. **广播通道**: 多个订阅者可以同时接收相同的输出
   - UI可以显示实时输出
   - 转录可以记录完整会话
   - 事件可以用于日志记录
   - OutputBuffer收集工具响应

2. **阻塞读取器线程**: PTY读取是阻塞操作，因此在 `spawn_blocking` 中运行
   - 防止阻塞异步运行时
   - 8KB缓冲区大小平衡内存和吞吐量
   - 优雅处理EINTR和EWOULDBLOCK

3. **异步写入器**: 输入写入是异步的，避免在慢速进程上阻塞
   - MPSC通道对输入进行排队
   - 互斥锁确保顺序写入
   - Flush确保数据立即到达子进程

4. **带期限的输出收集** (`process_manager.rs:539-598`):
   - 收集输出直到期限过期
   - 进程退出后提供50ms宽限期
   - 处理流式和快照收集

### 2.3 信号处理和进程组管理

```
┌─────────────────────────────────────────────────────────────────┐
│              信号转发架构                                       │
└─────────────────────────────────────────────────────────────────┘

用户按下 Ctrl-C:
═══════════════════

终端
    │
    │ Ctrl-C (SIGINT)
    ▼
Codex TUI 进程 (父进程)
    │
    │ 信号处理程序拦截
    ▼
进程管理器
    │
    │ 按ID查找进程
    ▼
kill_process_group_by_pid(child_pid)
    │
    │ 1. getpgid(child_pid) → pgid
    │ 2. killpg(pgid, SIGKILL)
    ▼
进程组 (PGID)
    │
    ├─────────┬─────────┬─────────┐
    │         │         │         │
    ▼         ▼         ▼         ▼
子进程    孙进程1    孙进程2    孙进程3
(bash)   (python)   (node)     (etc.)
    │         │         │         │
    └─────────┴─────────┴─────────┘
              │
              ▼
        全部终止


进程组隔离:
═══════════════════════

Fork/Exec 序列:
    │
    ▼
pre_exec 钩子在子进程中运行:
    │
    ├─> setpgid(0, 0)           // 创建新进程组
    │                            // 子进程成为组领导
    │
    ├─> setsid()                // 启动新会话（从TTY分离）
    │                            // 仅用于非交互进程
    │
    └─> prctl(PR_SET_PDEATHSIG, SIGTERM)  // 仅Linux
                                           // 如果父进程死亡则发送SIGTERM
    │
    ▼
子进程创建
    │
    ├─> PGID = PID (组领导)
    ├─> 无控制TTY（如果已分离）
    └─> 如果父进程死亡则接收SIGTERM


父进程死亡信号 (Linux):
═══════════════════════════

父进程
    │
    │ 在fork前捕获父进程PID
    │ parent_pid = getpid()
    ▼
Fork
    │
    ├──────────────┬──────────────┐
    │              │              │
父进程         子进程          竞态条件检查
    │              │              │
    │              ├─> prctl(PR_SET_PDEATHSIG, SIGTERM)
    │              │
    │              ├─> if getppid() != parent_pid:
    │              │       raise(SIGTERM)  // Fork期间父进程死亡
    │              │
    │              └─> 继续执行
    │
    │ (如果父进程死亡)
    │
    X (父进程退出)
         │
         │ 内核发送SIGTERM到子进程
         ▼
    子进程接收SIGTERM
         │
         └─> 清理并退出
```

**文件参考**:
- **进程组管理**: `codex/codex-rs/utils/pty/src/process_group.rs`
- **信号转发**: `codex/codex-rs/utils/pty/src/process_group.rs:86-112`

Codex 实现稳健的进程组管理：

**关键函数**:

1. **`set_process_group()`** (第71-78行):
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
   - 在 `pre_exec` 钩子中调用
   - 使子进程成为其自身进程组的领导
   - 将子进程与父进程的进程组隔离

2. **`set_parent_death_signal()`** (第27-39行) - 仅Linux:
   ```rust
   pub fn set_parent_death_signal(parent_pid: libc::pid_t) -> io::Result<()> {
       if unsafe { libc::prctl(libc::PR_SET_PDEATHSIG, libc::SIGTERM) } == -1 {
           return Err(io::Error::last_os_error());
       }

       // 竞态条件检查：在fork和prctl之间父进程可能已死亡
       if unsafe { libc::getppid() } != parent_pid {
           unsafe { libc::raise(libc::SIGTERM); }
       }

       Ok(())
   }
   ```
   - 确保如果父进程意外死亡，子进程终止
   - 防止孤儿进程
   - 处理fork和exec之间的竞态条件

3. **`detach_from_tty()`** (第49-59行):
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
   - 为非交互式子进程创建新会话
   - 从控制终端分离
   - 如果已经是会话领导，则回退到 `setpgid`

4. **`kill_process_group_by_pid()`** (第90-112行):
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
   - 从PID解析进程组ID
   - 发送SIGKILL到整个进程组
   - 优雅处理"进程未找到"

**为什么这很重要**：

- **Ctrl-C转发**: 当用户按下Ctrl-C时，Codex可以终止整个进程树，而不仅仅是直接子进程
- **僵尸进程预防**: 父进程死亡信号确保子进程不会变成僵尸进程
- **干净关闭**: 进程组确保所有后代一起终止
- **安全性**: 进程隔离防止子进程影响父进程的终端状态

## 3. 终端I/O和输入处理

### 3.1 字符输入处理架构

```
┌─────────────────────────────────────────────────────────────────┐
│              终端输入处理流程                                   │
└─────────────────────────────────────────────────────────────────┘

用户键盘输入
    │
    │ 原始按键事件
    ▼
终端事件处理器
    │
    ├─> Ctrl+C → 信号处理程序
    ├─> Ctrl+D → EOF处理
    ├─> 退格键 → delete_backward()
    ├─> Delete键 → delete_forward()
    ├─> 方向键 → 光标移动
    └─> 可打印字符 → insert_str()
    │
    ▼
TextArea部件 (textarea.rs)
    │
    ├─> 维护文本缓冲区 (String)
    ├─> 跟踪光标位置 (字节偏移)
    ├─> 管理文本元素（占位符等）
    └─> 使用unicode-segmentation处理边界
    │
    ▼
字素感知操作
    │
    ├─> prev_atomic_boundary() 用于退格
    ├─> next_atomic_boundary() 用于删除
    └─> 尊重UTF-8字符边界
    │
    ▼
文本缓冲区更新
    │
    └─> replace_range() 使用正确的边界
```

**文件参考**: `codex/codex-rs/tui/src/bottom_pane/textarea.rs`

### 3.2 退格键和Unicode字符处理

#### 3.2.1 问题：天真的退格实现

```
天真的方法（错误）:
═══════════════════════

文本: "Hello 你好 👨‍👩‍👧‍👦"
字节: [H][e][l][l][o][ ][你(3字节)][好(3字节)][ ][👨‍👩‍👧‍👦(25字节)]

用户按退格键:
    cursor_pos -= 1  // 错误！可能分割UTF-8序列

结果: "Hello 你好 �"  // 损坏！部分表情符号字节


CODEX方法（正确）:
═════════════════════════

文本: "Hello 你好 👨‍👩‍👧‍👦"
字素簇: [H][e][l][l][o][ ][你][好][ ][👨‍👩‍👧‍👦]

用户按退格键:
    1. 获取当前位置
    2. 查找前一个字素边界
    3. 删除整个字素簇

结果: "Hello 你好 "  // 正确！整个表情符号被删除
```

#### 3.2.2 字素簇边界检测

```
┌─────────────────────────────────────────────────────────────────┐
│           字素簇边界检测                                       │
└─────────────────────────────────────────────────────────────────┘

示例: "A你👨‍👩‍👧‍👦B"

字节布局:
┌─┬─────────┬───────────────────────────────────────┬─┐
│A│  你     │        👨‍👩‍👧‍👦                      │B│
│1│ 3字节   │         25字节                        │1│
└─┴─────────┴───────────────────────────────────────┴─┘
 0  1     4   5                                  30 31

字素边界: [0, 1, 4, 29, 30, 31]

字符详情:
- 'A': 1字节, 1个字素簇
- '你': 3字节 (E4 BD A0), 1个字素簇
- '👨‍👩‍👧‍👦': 25字节, 1个字素簇
  - 👨 (U+1F468) 男人
  - ZWJ (U+200D) 零宽度连接符
  - 👩 (U+1F469) 女人
  - ZWJ (U+200D)
  - 👧 (U+1F467) 女孩
  - ZWJ (U+200D)
  - 👦 (U+1F466) 男孩
- 'B': 1字节, 1个字素簇


退格操作:
═══════════════════

光标在位置31（'B'之后）:
    │
    ├─> prev_atomic_boundary(31)
    │   └─> GraphemeCursor::prev_boundary()
    │       └─> 返回30（'B'的开始）
    │
    └─> delete_range(30..31)
        └─> 结果: "A你👨‍👩‍👧‍👦"

光标在位置30（表情符号之后）:
    │
    ├─> prev_atomic_boundary(30)
    │   └─> GraphemeCursor::prev_boundary()
    │       └─> 返回5（表情符号的开始）
    │
    └─> delete_range(5..30)
        └─> 结果: "A你B"  // 整个表情符号被删除！

光标在位置5（'你'之后）:
    │
    ├─> prev_atomic_boundary(5)
    │   └─> GraphemeCursor::prev_boundary()
    │       └─> 返回1（'你'的开始）
    │
    └─> delete_range(1..5)
        └─> 结果: "A👨‍👩‍👧‍👦B"  // 整个中文字符被删除！
```

#### 3.2.3 实现细节

**文件**: `codex/codex-rs/tui/src/bottom_pane/textarea.rs:964-1014`

Codex 实现复杂的文本编辑功能，正确处理Unicode字符：

```rust
fn prev_atomic_boundary(&self, pos: usize) -> usize {
    if pos == 0 {
        return 0;
    }

    // 处理元素边界（表情符号、特殊字符）
    if let Some(idx) = self.elements.iter().position(|e| pos > e.range.start && pos <= e.range.end) {
        return self.elements[idx].range.start;
    }

    // 使用Unicode字素聚类进行正确的字符边界检测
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

**关键特性**：

1. **元素感知**: 将特殊文本元素（如占位符）视为原子单位
2. **字素游标**: 使用 `unicode_segmentation::GraphemeCursor` 进行正确的Unicode处理
3. **回退安全性**: 出错时回退到字节级别减法（罕见）
4. **边界验证**: 确保永远不会分割字素簇

### 3.3 删除操作

```rust
pub fn delete_backward(&mut self, n: usize) {
    if n == 0 || self.cursor_pos == 0 {
        return;
    }
    let mut target = self.cursor_pos;
    for _ in 0..n {
        target = self.prev_atomic_boundary(target);  // 正确的边界检测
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
        target = self.next_atomic_boundary(target);  // 正确的边界检测
        if target >= self.text.len() {
            break;
        }
    }
    self.replace_range(self.cursor_pos..target, "");
}
```

**文件参考**: `codex/codex-rs/tui/src/bottom_pane/textarea.rs:483-509`

### 3.4 Unicode文本处理深入

```
┌─────────────────────────────────────────────────────────────────┐
│              Unicode处理架构                                   │
└─────────────────────────────────────────────────────────────────┘

依赖项:
├─> unicode-segmentation（字素簇检测）
├─> unicode-width（显示宽度计算）
└─> Rust内置的UTF-8验证

文本表示:
═══════════════════

内部存储: String (UTF-8编码字节)
    │
    ├─> 光标位置: 字节偏移（不是字符索引！）
    ├─> 文本元素: Vec<TextElement>（特殊范围）
    └─> 剪切缓冲区: String（用于粘贴/复制）

字素迭代:
    for (byte_pos, grapheme) in text.grapheme_indices(true) {
        // byte_pos: 字符串中的字节偏移
        // grapheme: &str 表示一个字素簇
    }

字符边界验证:
    if text.is_char_boundary(pos) {
        // 在此位置分割字符串是安全的
    }


示例：中文输入与退格键
═════════════════════════════════════

输入: "你好世界"
字节: [E4 BD A0][E5 A5 BD][E4 B8 96][E7 95 8C]
       └─ 你 ─┘└─ 好 ─┘└─ 世 ─┘└─ 界 ─┘
位置: 0    3    6    9    12

光标在位置12（界之后）:
    │
    ├─> 用户按退格键
    │
    ├─> prev_atomic_boundary(12)
    │   └─> GraphemeCursor找到边界在9
    │
    ├─> delete_range(9..12)
    │   └─> 移除字节 [E7 95 8C]
    │
    └─> 结果: "你好世" (光标在9)

光标在位置9（世之后）:
    │
    ├─> 用户按退格键
    │
    ├─> prev_atomic_boundary(9)
    │   └─> GraphemeCursor找到边界在6
    │
    ├─> delete_range(6..9)
    │   └─> 移除字节 [E4 B8 96]
    │
    └─> 结果: "你好" (光标在6)


为什么这能正确工作:
═════════════════════════

1. GraphemeCursor尊重Unicode字素簇边界
2. 每个中文字符是一个字素簇
3. 退格键删除整个字素，而不是单个字节
4. 永远不会创建部分UTF-8序列
5. 对CJK字符正确计算显示宽度
```

**文件参考**: `codex/codex-rs/tui/src/bottom_pane/textarea.rs:1-20`

系统使用 `unicode_segmentation` 和 `unicode_width` 库进行稳健的Unicode处理：

```rust
// 正确的字素簇迭代
for (pos, ch) in self.text.grapheme_indices(true) {
    // 正确处理每个字素簇
}

// UTF-8边界安全性
if self.text.is_char_boundary(pos) {
    // 在此点分割是安全的
}
```

**附加文本操作**：

1. **基于单词的删除** (`textarea.rs:511-526`):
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

2. **基于行的操作** (`textarea.rs:528-556`):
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

3. **粘贴操作** (`textarea.rs:558-564`):
   ```rust
   pub fn yank(&mut self) {
       if self.kill_buffer.is_empty() {
           return;
       }
       let text = self.kill_buffer.clone();
       self.insert_str(&text);
   }
   ```

## 4. 信号处理和终止

### 4.1 Ctrl-C处理

Codex 正确地将中断信号转发给子进程：

- **SIGINT转发**: Ctrl-C被发送到正确的进程组
- **进程组隔离**: 子进程在其自身的进程组中运行
- **优雅清理**: 需要时使用 `SIGKILL` 终止进程

### 4.2 信号架构

```rust
// 进程终止使用：
// 1. 通过getpgid()识别进程组
// 2. 通过killpg()进行组范围终止
// 3. 父子关系管理
```

## 5. Python实现指南

要在Python中复制Codex的子进程管理，以下是全面的方法：

### 5.1 完整的PTY进程管理器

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
    """表示一个被管理的进程"""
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
    Codex进程管理系统的Python实现。

    特性：
    - 基于PTY的进程创建
    - 带LRU淘汰的进程池
    - 异步I/O处理
    - 信号转发
    - 进程组管理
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
        创建带PTY支持的进程。

        模拟：codex/codex-rs/utils/pty/src/pty.rs:59-174
        """
        # 检查是否需要淘汰进程
        if len(self.processes) >= self.max_processes:
            await self._prune_processes()

        # 创建PTY对
        master_fd, slave_fd = pty.openpty()

        # 设置PTY大小（24x80，类似Codex）
        import fcntl
        import termios
        import struct
        winsize = struct.pack('HHHH', 24, 80, 0, 0)
        fcntl.ioctl(slave_fd, termios.TIOCSWINSZ, winsize)

        # 准备环境
        process_env = os.environ.copy()
        if env:
            process_env.update(env)

        # 添加Codex风格的环境变量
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

        # 创建带PTY和进程组隔离的进程
        def preexec_fn():
            """
            预执行函数以设置进程组。
            模拟：codex/codex-rs/utils/pty/src/process_group.rs
            """
            # 创建新进程组（setpgid(0, 0)）
            os.setpgid(0, 0)

            # 设置父进程死亡信号（仅Linux）
            if hasattr(signal, 'SIGTERM'):
                try:
                    import ctypes
                    import ctypes.util
                    libc = ctypes.CDLL(ctypes.util.find_library('c'))
                    PR_SET_PDEATHSIG = 1
                    libc.prctl(PR_SET_PDEATHSIG, signal.SIGTERM)
                except:
                    pass  # 不在Linux上或prctl不可用

        process = subprocess.Popen(
            command,
            stdin=slave_fd,
            stdout=slave_fd,
            stderr=slave_fd,
            cwd=cwd,
            env=process_env,
            preexec_fn=preexec_fn,
            start_new_session=False  # 我们在preexec_fn中处理此问题
        )

        # 在父进程中关闭从FD
        os.close(slave_fd)

        # 将主FD设置为非阻塞
        import fcntl
        flags = fcntl.fcntl(master_fd, fcntl.F_GETFL)
        fcntl.fcntl(master_fd, fcntl.F_SETFL, flags | os.O_NONBLOCK)

        # 为I/O创建队列
        output_queue = asyncio.Queue(maxsize=256)
        input_queue = asyncio.Queue(maxsize=128)

        # 创建进程条目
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

        # 启动I/O任务
        entry.reader_task = asyncio.create_task(
            self._reader_loop(pid, master_fd, output_queue)
        )
        entry.writer_task = asyncio.create_task(
            self._writer_loop(pid, master_fd, input_queue)
        )

        # 启动退出监视器
        asyncio.create_task(self._exit_watcher(pid, process))

        # 存储进程
        self.processes[pid] = entry

        return pid, entry

    async def _reader_loop(self, pid: int, master_fd: int, output_queue: asyncio.Queue):
        """
        循环从PTY读取输出。
        模拟：codex/codex-rs/utils/pty/src/pty.rs:97-113
        """
        loop = asyncio.get_event_loop()

        while True:
            try:
                # 使用run_in_executor进行阻塞读取
                data = await loop.run_in_executor(
                    None,
                    self._read_pty,
                    master_fd
                )

                if not data:
                    break  # EOF

                # 广播到队列（非阻塞）
                try:
                    output_queue.put_nowait(data)
                except asyncio.QueueFull:
                    # 如果队列已满，则丢弃最旧的数据
                    try:
                        output_queue.get_nowait()
                        output_queue.put_nowait(data)
                    except:
                        pass

            except Exception as e:
                break

        # 读取器完成
        if pid in self.processes:
            self.processes[pid].reader_task = None

    def _read_pty(self, master_fd: int) -> bytes:
        """从PTY进行阻塞读取，并正确处理错误"""
        try:
            return os.read(master_fd, 8192)
        except OSError as e:
            if e.errno in (errno.EAGAIN, errno.EWOULDBLOCK):
                time.sleep(0.005)  # 5ms，类似Codex
                return b''
            elif e.errno == errno.EIO:
                return b''  # EOF
            else:
                raise

    async def _writer_loop(self, pid: int, master_fd: int, input_queue: asyncio.Queue):
        """
        循环向PTY写入输入。
        模拟：codex/codex-rs/utils/pty/src/pty.rs:117-127
        """
        while True:
            try:
                data = await input_queue.get()
                if data is None:
                    break  # 关机信号

                # 写入PTY
                os.write(master_fd, data)

            except Exception as e:
                break

        # 写入器完成
        if pid in self.processes:
            self.processes[pid].writer_task = None

    async def _exit_watcher(self, pid: int, process: subprocess.Popen):
        """监视进程退出"""
        loop = asyncio.get_event_loop()

        # 等待进程退出
        exit_code = await loop.run_in_executor(None, process.wait)

        # 更新条目
        if pid in self.processes:
            self.processes[pid].exit_code = exit_code

    async def write_stdin(self, pid: int, data: bytes) -> bool:
        """
        向进程stdin写入数据。
        模拟：codex/codex-rs/core/src/unified_exec/process_manager.rs:248-335
        """
        if pid not in self.processes:
            return False

        entry = self.processes[pid]
        entry.last_used = time.time()

        try:
            await entry.input_queue.put(data)
            # 给进程反应时间（100ms，类似Codex）
            await asyncio.sleep(0.1)
            return True
        except:
            return False

    async def read_output(self, pid: int, timeout: float = 2.0) -> bytes:
        """
        从进程读取输出（带超时）。
        模拟：codex/codex-rs/core/src/unified_exec/process_manager.rs:539-598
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
                # 检查进程是否已退出
                if entry.exit_code is not None:
                    # 为剩余输出提供50ms宽限期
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
        向进程组转发信号。
        模拟：codex/codex-rs/utils/pty/src/process_group.rs:90-112
        """
        try:
            # 获取进程组ID
            pgid = os.getpgid(pid)
            # 向整个进程组发送信号
            os.killpg(pgid, sig)
        except ProcessLookupError:
            pass  # 进程已死亡
        except Exception:
            pass

    def terminate_process(self, pid: int):
        """
        终止进程并清理。
        模拟：codex/codex-rs/utils/pty/src/process_group.rs:90-112
        """
        if pid not in self.processes:
            return

        entry = self.processes[pid]

        # 终止进程组
        try:
            pgid = os.getpgid(pid)
            os.killpg(pgid, signal.SIGKILL)
        except:
            pass

        # 取消任务
        if entry.reader_task:
            entry.reader_task.cancel()
        if entry.writer_task:
            entry.writer_task.cancel()

        # 关闭FD
        try:
            os.close(entry.master_fd)
        except:
            pass

        # 从存储中移除
        del self.processes[pid]

    async def _prune_processes(self):
        """
        使用LRU策略淘汰最旧的进程。
        模拟：codex/codex-rs/core/src/unified_exec/process_manager.rs:600-648
        """
        if len(self.processes) < self.max_processes:
            return

        # 按最后使用时间排序
        sorted_pids = sorted(
            self.processes.keys(),
            key=lambda pid: self.processes[pid].last_used,
            reverse=True
        )

        # 保护最近的进程
        protected = set(sorted_pids[:self.protected_count])

        # 查找要淘汰的候选（优先选择已退出的进程）
        candidate = None
        for pid in sorted(self.processes.keys(),
                         key=lambda p: self.processes[p].last_used):
            if pid in protected:
                continue
            if self.processes[pid].exit_code is not None:
                candidate = pid
                break

        # 如果没有已退出的进程，淘汰最旧的
        if candidate is None:
            for pid in sorted(self.processes.keys(),
                            key=lambda p: self.processes[p].last_used):
                if pid not in protected:
                    candidate = pid
                    break

        if candidate:
            self.terminate_process(candidate)


# 示例用法：
async def main():
    manager = PythonProcessManager()

    # 创建一个bash进程
    pid, entry = await manager.spawn_pty_process(['bash', '-i'])

    # 写入命令
    await manager.write_stdin(pid, b'echo "Hello World"\n')

    # 读取输出
    output = await manager.read_output(pid, timeout=1.0)
    print(output.decode('utf-8', errors='replace'))

    # 终止
    manager.terminate_process(pid)

if __name__ == '__main__':
    asyncio.run(main())
```

### 5.3 完整的Python Unicode文本编辑器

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
    完整的Unicode感知文本编辑器实现。
    模拟：codex/codex-rs/tui/src/bottom_pane/textarea.rs
    """

    def __init__(self, text: str = ""):
        self.text = text
        self.cursor_pos = 0
        self.kill_buffer = ""

    def get_grapheme_boundaries(self) -> list:
        """获取字素簇边界"""
        if HAS_REGEX:
            boundaries = [0]
            for match in regex.finditer(r'\X', self.text):
                boundaries.append(match.end())
            return boundaries
        else:
            # 回退：使用字符边界
            return [i for i in range(len(self.text) + 1)]

    def prev_boundary(self, pos: int) -> int:
        """查找前一个字素边界"""
        if pos == 0:
            return 0
        boundaries = self.get_grapheme_boundaries()
        for i in range(len(boundaries) - 1, -1, -1):
            if boundaries[i] < pos:
                return boundaries[i]
        return 0

    def next_boundary(self, pos: int) -> int:
        """查找下一个字素边界"""
        if pos >= len(self.text):
            return len(self.text)
        boundaries = self.get_grapheme_boundaries()
        for boundary in boundaries:
            if boundary > pos:
                return boundary
        return len(self.text)

    def delete_backward(self, count: int = 1):
        """按字素簇向后删除"""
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
        """按字素簇向前删除"""
        if count == 0 or self.cursor_pos >= len(self.text):
            return
        target = self.cursor_pos
        for _ in range(count):
            target = self.next_boundary(target)
            if target >= len(self.text):
                break
        self.text = self.text[:self.cursor_pos] + self.text[target:]

    def insert(self, s: str):
        """在光标处插入文本"""
        self.text = self.text[:self.cursor_pos] + s + self.text[self.cursor_pos:]
        self.cursor_pos += len(s)


# 测试实现
if __name__ == '__main__':
    editor = UnicodeTextEditor("Hello 你好 👨‍👩‍👧‍👦 World")
    editor.cursor_pos = len("Hello 你好 👨‍👩‍👧‍👦")
    print(f"之前: '{editor.text}'")
    editor.delete_backward(1)
    print(f"删除表情符号后: '{editor.text}'")
    assert "👨‍👩‍👧‍👦" not in editor.text
    print("✅ Unicode处理工作正常！")
```

## 6. 总体系统架构

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         CODEX 系统架构                                     │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                              用户层                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│  终端UI (TUI)                                                               │
│  ├─> 聊天编辑器 (textarea.rs)                                             │
│  │   ├─> Unicode感知文本编辑                                              │
│  │   ├─> 字素簇检测                                                      │
│  │   └─> 键盘事件处理                                                     │
│  └─> 显示渲染                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          进程管理层                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│  UnifiedExecProcessManager (process_manager.rs)                            │
│  ├─> ProcessStore (64进程池，LRU淘汰)                                     │
│  ├─> 进程ID分配（随机/确定性）                                            │
│  ├─> exec_command() - 创建并收集输出                                      │
│  ├─> write_stdin() - 向进程发送输入                                      │
│  └─> terminate_all_processes() - 清理                                     │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            PTY/管道层                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│  PTY系统 (pty.rs)                                                          │
│  ├─> portable-pty (跨平台)                                                │
│  │   ├─> Unix: native_pty_system()                                        │
│  │   └─> Windows: ConPtySystem                                            │
│  ├─> PTY配置 (24x80, 环境变量)                                            │
│  └─> 进程组设置 (process_group.rs)                                        │
│      ├─> setpgid(0, 0) - 创建进程组                                      │
│      ├─> setsid() - 从TTY分离                                             │
│      └─> prctl(PR_SET_PDEATHSIG) - 父进程死亡信号                         │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            I/O处理层                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│  异步I/O (基于Tokio)                                                        │
│  ├─> 读取器线程 (spawn_blocking)                                          │
│  │   ├─> 从PTY主设备进行8KB缓冲读取                                      │
│  │   ├─> 广播通道 (256缓冲区)                                            │
│  │   └─> 多个订阅者 (UI, 转录, 事件)                                      │
│  ├─> 写入器任务 (异步)                                                     │
│  │   ├─> MPSC通道 (128缓冲区)                                            │
│  │   ├─> 互斥锁保护的写入                                                │
│  │   └─> 立即刷新                                                         │
│  └─> 退出监视器 (spawn_blocking)                                          │
│      ├─> wait()等待进程退出                                              │
│      ├─> 50ms宽限期用于剩余输出                                          │
│      └─> 发出ExecCommandEnd事件                                           │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          信号处理层                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│  进程组管理 (process_group.rs)                                            │
│  ├─> kill_process_group_by_pid()                                          │
│  │   ├─> getpgid(pid) - 获取进程组ID                                     │
│  │   └─> killpg(pgid, SIGKILL) - 终止整个组                              │
│  ├─> Ctrl-C转发                                                            │
│  │   └─> 信号发送到进程组，而不仅仅是子进程                               │
│  └─> 孤儿进程预防                                                          │
│      └─> 父进程死亡信号确保清理                                            │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            子进程                                          │
├─────────────────────────────────────────────────────────────────────────────┤
│  bash, python, node, git, 等.                                              │
│  ├─> 在隔离的进程组中运行                                                  │
│  ├─> 通过PTY（交互式）或管道（非交互式）连接                              │
│  ├─> 配置为非交互式使用的环境                                              │
│  └─> 可以创建孙进程（都在同一进程组中）                                   │
└─────────────────────────────────────────────────────────────────────────────┘


数据流:
═════════

用户输入 → TextArea → ProcessManager → write_stdin() → MPSC通道
    → 写入器任务 → PTY主设备 → PTY从设备 → 子进程

子进程输出 → PTY从设备 → PTY主设备 → 读取器线程 → 广播通道
    → [UI显示, 转录, 事件, 输出缓冲] → 用户/工具响应
```

## 7. 关键实现文件

| 组件 | 文件路径 | 行数 | 描述 |
|-----------|-----------|-------|-------------|
| 进程管理器 | `core/src/unified_exec/process_manager.rs` | 115-666 | 主要进程池和生命周期管理 |
| PTY创建 | `utils/pty/src/pty.rs` | 59-174 | 跨平台PTY进程创建 |
| 进程组 | `utils/pty/src/process_group.rs` | 1-158 | 信号处理和进程隔离 |
| 文本编辑器 | `tui/src/bottom_pane/textarea.rs` | 483-1014 | Unicode感知文本编辑 |
| I/O处理 | `core/src/unified_exec/process.rs` | 44-80 | 输出缓冲和流式处理 |
| 异步监视器 | `core/src/unified_exec/async_watcher.rs` | - | 退出监视和事件发出 |

## 8. 高级字符处理

### 8.1 字素簇检测

Codex 利用 `unicode-segmentation` 库进行精确的Unicode处理：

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

### 8.2 表情符号和复杂字符处理

```rust
// 处理表情符号ZWJ序列（如 👨‍👩‍👧‍👦）
// 正确处理多码点序列为原子单位
// 确保退格键删除整个表情符号，而不是单个码点
```

## 9. 性能优化

### 9.1 高效内存使用

- **缓冲读取**: PTY读取器使用8KB缓冲区大小
- **流式处理**: 广播通道用于高效输出分发
- **内存管理**: 正确清理死亡进程

### 9.2 并发模式

- **基于Tokio**: 用于高吞吐量处理的异步I/O
- **独立线程**: 用于PTY操作的阻塞读取器
- **基于通道的通信**: 高效的进程间通信

## 10. 安全考虑

### 10.1 进程隔离

- **进程组**: 每个子进程在隔离的进程组中运行
- **会话管理**: 为非交互进程从控制终端分离
- **资源限制**: 正确管理父子关系

### 10.2 信号安全性

- **正确信号处理**: SIGINT和SIGTERM正确转发
- **竞态条件预防**: Linux的父进程死亡信号处理
- **优雅关机**: 终止时正确清理资源

## 11. 结论

Codex的子进程和终端I/O系统展示了以下方面的复杂工程：

1. **进程管理**: 使用LRU淘汰高效池化和复用进程
2. **终端处理**: 具有正确信号转发的跨平台PTY支持
3. **Unicode处理**: 用于国际字符支持的稳健字素簇检测
4. **并发**: 具有正确资源管理的异步I/O
5. **安全性**: 正确隔离和清理子进程

### Python实现的关键要点：

1. **为交互进程使用PTY**: `pty.openpty()` 提供终端模拟
2. **进程组隔离**: 在 `preexec_fn` 中使用 `os.setpgid(0, 0)` 防止信号泄漏
3. **异步I/O**: 使用带有 `run_in_executor` 的 `asyncio` 进行阻塞PTY读取
4. **Unicode处理**: 使用带 `\X` 模式的 `regex` 库进行字素簇处理
5. **信号转发**: 使用 `os.killpg()` 终止整个进程组
6. **父进程死亡信号**: 在Linux上使用 `prctl(PR_SET_PDEATHSIG)` 防止孤儿进程

系统的优势在于其对边缘情况（如Unicode字符、信号传播和进程生命周期管理）的细致处理——所有这些对于可靠的基于终端的工具执行系统都至关重要。

### 进一步阅读：

- **PTY编程**: Stevens & Rago, "Advanced Programming in the UNIX Environment"
- **Unicode分段**: Unicode标准附录 #29（文本分段）
- **进程组**: POSIX.1-2017 进程组和会话
- **异步I/O**: Tokio文档和异步Rust模式