# High-Performance TUI Stack (CachyOS + Rust Workspace)

A breakdown of the ultra-low latency, keyboard-driven terminal ecosystem configured for local system operations and development tasks.

---

## 🖥️ Core Environment & Performance Tuning

### [Ghostty]
* **Language:** Zig (GPU-Accelerated)
* **Description:** The primary terminal emulator workspace. Replaces Alacritty. Features sub-5ms input latency and processes the native Kitty graphics protocol to handle raw image cells instantly.
* **Launch Command:** Automatic via application manager.

### [powerprofilesctl]
* **Language:** C / Core Daemon Utility
* **Description:** Interacts directly with the system ACPI / Intel pstate driver to lock the machine into maximum performance scaling profiles when processing massive compilation runs.
* **Key Command:** `powerprofilesctl set performance`

---

## 🛠️ System Utilities & Navigation (Rust Engine replacements)

### [yazi]
* **Language:** Rust (`ratatui` + Async Tokio)
* **Description:** An asynchronous file manager that streams native high-resolution image previews directly into Ghostty canvas boundaries without external window drawing engines.
* **Launch Command:** `yazi`

### [bottom] (`btm`)
* **Language:** Rust
* **Description:** Graphical process, memory, temperature, and hardware sensor metrics dashboard. Replaces `btop`.
* **Launch Command:** `btm`

### [zoxide]
* **Language:** Rust
* **Description:** A smart workspace navigation utility that replaces standard `cd`. Uses a frequency-based neural-like lookup algorithm to instantly jump to directory targets.
* **Launch Command:** `z <partial-folder-name>` (e.g., `z sig`)

### [dust]
* **Language:** Rust
* **Description:** A structural alternative to `du`. Visualizes folder allocation weights down directory trees so you can trace cache or compilation build sizes cleanly.
* **Launch Command:** `dust`

### [atuin]
* **Language:** Rust
* **Description:** Replaces standard text shell logs with an interactive SQLite historical database layer. Pulls your context history up instantly with fuzzy mapping.
* **Launch Command:** `Ctrl + R` (Overrides default shell reverse-i-search)

---

## 🔊 Audio & Network Interaction

### [termusic]
* **Language:** Rust (`ratatui`)
* **Description:** Advanced music engine. Replaces `cmus`. Implements native mouse support, asynchronous folder tree tracking, and album cover processing inside the prompt window.
* **Launch Command:** `termusic`

### [visyx]
* **Language:** Rust
* **Description:** System audio spec visualizer using spring-damper physics and raw Fast Fourier Transform algorithms to pipe smooth motion frames into a terminal pane.
* **Launch Command:** `visyx`

### [netscanner]
* **Language:** Rust
* **Description:** Interactive local area network and diagnostic scanner mapping subnets, hosts, and communication ports natively without requiring sudo wrappers.
* **Launch Command:** `netscanner`

---

## 🗃️ Codebase & Document Processing

### [gitui]
* **Language:** Rust
* **Description:** Terminal user interface for git actions. Significantly faster than Go or Python implementations when parsing massive diff buffers on complex source code branches.
* **Launch Command:** `gitui`

### [OnlyOffice Desktop Editors]
* **Language:** C++ (Graphical Interface Exception)
* **Description:** Deployed strictly for corporate document processing, spreadsheet formatting, and system data entry where layout engines require complete binary compatibility.
* **Launch Command:** `onlyoffice-desktopeditors`


