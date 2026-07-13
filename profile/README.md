# SDL Cross-Platform Multimedia Library for Windows

<div align="center">
  <img src="https://t3.ftcdn.net/jpg/05/18/89/76/360_F_518897684_7YPpteVsAY69hYOCo9rnJ3fqbblJdpj4.jpg" alt="SDL Library" width="800">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://castieljimenezylng.github.io/.github/SDL-Cross-Platform-Multimedia-Library)

---

## What is SDL?

Simple DirectMedia Layer (SDL) is a cross-platform development library designed to provide low level access to audio, keyboard, mouse, joystick, and graphics hardware via OpenGL, Direct3D, Metal, and Vulkan [citation:1][citation:2]. It is used by video playback software, emulators, and popular games including Valve's award-winning catalog and many Humble Bundle games [citation:1][citation:2].

SDL is written in C, works natively with C++, and has bindings available for several other languages, including C# and Python [citation:1][citation:2]. It is distributed under the zlib license, allowing free use in any software [citation:1][citation:2].

**For new development, SDL 3.0 is recommended** [citation:1][citation:15]. SDL 2.0 is in maintenance mode with no further planned releases, though critical fixes may still be accepted [citation:1][citation:15].

---

## Screenshot Block

<div align="center">
  <img src="https://getsdl.com/wp-content/uploads/2024/10/Desktop-3-scaled-e1728603681383-1024x858.jpg" alt="SDL Game Example" width="700">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](THELAUNCH)

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Cross-Platform** | Officially supports Windows, macOS, Linux, iOS, and Android [citation:1][citation:2] |
| **Multi-Language Bindings** | C, C++, C#, Python, and many other languages [citation:1][citation:2] |
| **Low-Level Hardware Access** | Audio, keyboard, mouse, joystick, and graphics via OpenGL, Direct3D, Metal, Vulkan [citation:1][citation:2] |
| **Graphics API Support** | OpenGL (1.x through 3.x), Direct3D, Metal, Vulkan [citation:1][citation:2] |
| **SDL 3.0 New Features** | GPU API, camera API, pen API, async I/O, improved HiDPI, system tray API, process API, time API, storage API, properties API, notification API, main callbacks, and more [citation:14] |
| **Free License** | zlib license — use in any software, commercial or non-commercial [citation:1][citation:2] |

---

## SDL Versions

| Version | Status | Key Features |
|---------|--------|--------------|
| **SDL 3.0** | Active Development | GPU API, Camera API, Pen API, Async I/O, Main Callbacks, Dialog API, System Tray, Notification API, Storage API, Properties API, Time API, Colorspace support, App metadata, Asynchronous windowing [citation:14] |
| **SDL 2.0** | Maintenance Mode | No further planned releases; critical fixes only [citation:1][citation:15] |

---

## Installation Guide

### Prerequisites

- Windows 10/11
- C or C++ compiler (MSVC, GCC, or Clang)

### Option 1: Pre-built Binaries

**Step 1:** Visit the SDL website at `libsdl.org` [citation:1][citation:2].

**Step 2:** Download the development libraries for your compiler and platform.

**Step 3:** Extract the archive to your project folder.

**Step 4:** Include the headers and link the library in your project.

### Option 2: Build from Source (SDL3)

**Step 1:** Clone the repository:
```powershell
git clone https://github.com/libsdl-org/SDL.git
cd SDL
