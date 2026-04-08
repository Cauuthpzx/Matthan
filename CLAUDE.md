# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Veyon (Virtual Eye On Networks) is a C++20 / Qt application for monitoring and controlling computers in classroom/training environments. Licensed under GPLv2.

## Build Commands

```bash
# Configure and build
mkdir build && cd build
cmake ..
make -j$(nproc)

# Build with tests enabled
cmake -DWITH_TESTS=ON ..
make -j$(nproc)

# Run all tests (requires -DWITH_TESTS=ON)
cd build && ctest

# Generate .deb or .rpm package
cmake -DCMAKE_INSTALL_PREFIX=/usr ..
make -j$(nproc)
fakeroot make package
```

### Key CMake Options

| Option | Default | Purpose |
|---|---|---|
| `WITH_TESTS` | OFF | Enable tests and build plugins as SHARED libs |
| `WITH_QT6` | ON | Build against Qt 6 (OFF = Qt 5.15+) |
| `WITH_CORE_ONLY` | OFF | Build only the core library |
| `WITH_ADDONS` | OFF | Build add-ons |
| `WITH_FUZZERS` | OFF | Build LLVM fuzzer tests (implies WITH_TESTS) |
| `WITH_LTO` | ON | Link-time optimization (disabled on Win32) |
| `WITH_PCH` | ON | Precompiled headers |
| `WITH_UNITY_BUILD` | ON | CMake unity builds |

## Architecture

### Applications

Six executables built from top-level directories:

- **`master/`** - Teacher/admin GUI for monitoring and controlling student computers
- **`server/`** - VNC proxy server and computer control server running on each client
- **`service/`** - System service daemon (systemd integration on Linux)
- **`configurator/`** - GUI for configuring Veyon settings and access control
- **`cli/`** - Command-line interface for programmatic access
- **`worker/`** - Background process for executing remote features

### Core Library (`core/`)

Shared library (`veyon-core`) linked by all applications and plugins. Contains:

- **Feature system**: `Feature` defines capabilities, `FeatureManager` discovers/manages them, `FeatureMessage` handles IPC between processes
- **Plugin system**: `PluginInterface` base, with specialized interfaces (`FeatureProviderInterface`, `PlatformPluginInterface`, `ConfigurationPagePluginInterface`, `CommandLinePluginInterface`). `PluginManager` handles discovery/loading.
- **Computer model**: `Computer`, `ComputerControlInterface` (high-level control API), Qt MVC models (`ComputerListModel`, `ComputerMonitoringModel`)
- **Configuration**: `VeyonConfiguration` central settings management
- **Auth & access control**: `AccessControlProvider`, cryptographic auth via QCA/OpenSSL

### Plugin System (`plugins/`)

18 plugins, each built via `build_veyon_plugin()` CMake function. Plugins are MODULE libraries (or SHARED when tests are enabled). Key plugins:

- **`platform/`** - OS-specific implementations (Linux, Windows, macOS, Android) behind `PlatformPluginInterface`
- **`vncserver/`** - VNC server backends
- **`demo/`** - Screen broadcasting
- **`remoteaccess/`** - Remote desktop/screen sharing
- **`ldap/`** - LDAP directory integration
- **`webapi/`** - REST API server (has Python test suite)
- **`authkeys/`** - SSH-style key authentication

### Adding a Plugin Test

Use the `test_veyon_plugin()` macro in the plugin's CMakeLists.txt:
```cmake
test_veyon_plugin(<plugin-target> <test-name>)
```
This creates an executable from `<test-name>.cpp`, links it against `veyon-core` and the plugin, and registers it with CTest.

### Third-Party Dependencies (`3rdparty/`)

Bundled: libvncserver/libvncclient, UltraVNC, libfakekey, QtHttpServer.

## Compiler Settings

- C++20 standard required
- `-Wall -Werror` enforced on all targets
- `-fno-exceptions` (exceptions disabled project-wide)
- `-fstack-protector-strong` and `_FORTIFY_SOURCE=2` hardening
- Qt strict mode: no implicit ASCII casts, no keywords (`Q_SIGNALS`/`Q_SLOTS`/`Q_EMIT` instead of `signals`/`slots`/`emit`), strict iterators

## Platform Targets

Cross-platform: Linux (primary), Windows (i686/x86_64), macOS, Android. Platform-specific code lives in `plugins/platform/<os>/`.
