# Wasmrun External Plugin Specification

This document defines the specification for creating external plugins for wasmrun. External plugins enable support for additional programming languages and compilation toolchains beyond the built-in plugins.

## Overview

External plugins are distributed as Rust crates via crates.io and installed dynamically to `~/.wasmrun/`. They integrate with wasmrun's core system through a Foreign Function Interface (FFI) and implement standardized traits for WebAssembly compilation.

## Plugin Architecture

### Plugin Types

- **Built-in Plugins**: Compiled directly into wasmrun (C/C++, AssemblyScript, Python)
- **External Plugins**: Distributed via crates.io and loaded dynamically (wasmrust, wasmgo)

### Installation Process

1. **Discovery**: Search crates.io for the plugin
2. **Download**: Use `cargo install` to build the plugin
3. **Storage**: Install to `~/.wasmrun/plugins/{plugin_name}/`
4. **Registration**: Update wasmrun config with plugin capabilities
5. **Ready**: Plugin automatically handles supported projects

## Core Requirements

### 1. Rust Library Structure

External plugins must be implemented as Rust library crates with the following structure:

```sh
my-wasm-plugin/
├── Cargo.toml
├── src/
│   ├── lib.rs
│   ├── builder.rs
│   └── plugin.rs
└── README.md
```

### 2. Cargo.toml Configuration

#### Required Dependencies
```toml
[dependencies]
libloading = "0.8"
serde = { version = "1.0", features = ["derive"] }
```

#### Plugin Metadata
```toml
[package.metadata.wasm_plugin]
name = "my-language"
description = "WebAssembly support for MyLanguage"
extensions = ["ml", "mylang"]
entry_files = ["main.ml", "app.ml"]

[package.metadata.wasm_plugin.capabilities]
compile_wasm = true
compile_webapp = false
live_reload = true
optimization = true
custom_targets = ["wasm32-unknown-unknown"]
supported_languages = ["mylanguage"]

[package.metadata.wasm_plugin.dependencies]
tools = ["mylang-compiler", "mylang-tools"]
optional_tools = ["mylang-optimizer"]
```

### 3. Core Traits Implementation

#### Plugin Trait
```rust
use wasmrun_core::{Plugin, PluginInfo, WasmBuilder};

pub struct MyLanguagePlugin;

impl Plugin for MyLanguagePlugin {
    fn info(&self) -> &PluginInfo {
        // Return plugin metadata
    }

    fn can_handle_project(&self, project_path: &str) -> bool {
        // Detect if project uses this language
    }

    fn get_builder(&self) -> Box<dyn WasmBuilder> {
        // Return language-specific builder
    }
}
```

#### WasmBuilder Trait
```rust
impl WasmBuilder for MyLanguageBuilder {
    fn can_handle_project(&self, project_path: &str) -> bool;
    fn build(&self, config: &BuildConfig) -> CompilationResult<BuildResult>;
    fn clean(&self, project_path: &str) -> Result<()>;
    fn clone_box(&self) -> Box<dyn WasmBuilder>;
    fn language_name(&self) -> &str;
    fn entry_file_candidates(&self) -> &[&str];
    fn supported_extensions(&self) -> &[&str];
    fn check_dependencies(&self) -> Vec<String>;
    fn validate_project(&self, project_path: &str) -> CompilationResult<()>;
}
```

## FFI Interface

### Required Exported Functions

External plugins must expose these C-compatible functions:

#### Core Functions
```rust
#[no_mangle]
pub extern "C" fn create_wasm_builder() -> *mut c_void;

#[no_mangle]
pub extern "C" fn can_handle_project(
    builder: *const c_void,
    project_path: *const c_char
) -> bool;

#[no_mangle]
pub extern "C" fn build(
    builder: *const c_void,
    config: *const BuildConfigC
) -> *mut BuildResultC;

#[no_mangle]
pub extern "C" fn clean(
    builder: *const c_void,
    project_path: *const c_char
) -> bool;
```

#### Memory Management
```rust
#[no_mangle]
pub extern "C" fn clone_box(builder: *const c_void) -> *mut c_void;

#[no_mangle]
pub extern "C" fn drop(builder: *mut c_void);

#[no_mangle]
pub extern "C" fn free_build_result(result: *mut BuildResultC);
```

### C-Compatible Data Structures

#### BuildConfigC
```rust
#[repr(C)]
pub struct BuildConfigC {
    pub project_path: *const c_char,
    pub output_dir: *const c_char,
    pub watch: bool,
}
```

#### BuildResultC
```rust
#[repr(C)]
pub struct BuildResultC {
    pub wasm_path: *const c_char,
    pub js_path: *const c_char,
    pub is_wasm_bindgen: bool,
    pub success: bool,
    pub error_message: *const c_char,
}
```

## Plugin Capabilities

### Compilation Capabilities
- **compile_wasm**: Basic WASM compilation support
- **compile_webapp**: Web application generation (with JS bindings)
- **live_reload**: Development server with file watching
- **optimization**: Build optimization levels (debug, release, size)

### Project Detection

Plugins should implement robust project detection based on:
- File extensions (`.rs`, `.go`, `.ml`, etc.)
- Configuration files (`Cargo.toml`, `go.mod`, `project.json`)
- Entry point files (`main.rs`, `main.go`, `main.ml`)

Example implementation:
```rust
fn can_handle_project(&self, project_path: &str) -> bool {
    let path = Path::new(project_path);

    // Check for configuration files
    if path.join("mylang.toml").exists() {
        return true;
    }

    // Check for entry files
    for entry in &["main.ml", "app.ml"] {
        if path.join(entry).exists() {
            return true;
        }
    }

    // Check file extensions
    if let Ok(entries) = std::fs::read_dir(path) {
        for entry in entries.flatten() {
            if let Some(ext) = entry.path().extension() {
                if ext == "ml" || ext == "mylang" {
                    return true;
                }
            }
        }
    }

    false
}
```

## Error Handling

### Compilation Errors
Plugins should provide detailed error information:

```rust
#[derive(Debug)]
pub enum PluginError {
    DependencyMissing { tool: String, install_hint: String },
    ProjectInvalid { reason: String },
    CompilationFailed { stderr: String, exit_code: i32 },
    OutputNotFound { expected_path: String },
}
```

### Memory Safety
- All FFI functions must handle null pointers gracefully
- String memory must be properly allocated and freed
- Use `std::ffi::CString` for C string compatibility

## Dependency Management

### Required Tools
Plugins should check for required compilation tools:

```rust
fn check_dependencies(&self) -> Vec<String> {
    let mut missing = Vec::new();

    if !command_exists("mylang-compiler") {
        missing.push("mylang-compiler not found. Install from: https://mylang.dev".to_string());
    }

    missing
}
```

### Optional Dependencies
Handle optional tools gracefully with feature degradation.

## Testing Requirements

### Unit Tests
- Test project detection logic
- Test compilation with various configurations
- Test error handling scenarios

### Integration Tests
- Test with actual project directories
- Test FFI function exports
- Test memory management

Example test structure:
```rust
#[cfg(test)]
mod tests {
    use super::*;
    use tempfile::TempDir;

    #[test]
    fn test_can_handle_project() {
        let temp_dir = TempDir::new().unwrap();
        let project_path = temp_dir.path();

        // Create test project structure
        std::fs::write(project_path.join("main.ml"), "// test").unwrap();

        let plugin = MyLanguagePlugin::new();
        assert!(plugin.can_handle_project(project_path.to_str().unwrap()));
    }

    #[test]
    fn test_build_basic_project() {
        // Test compilation process
    }
}
```

## Distribution and Publishing

### Crates.io Publication
1. Ensure metadata is properly configured
2. Include comprehensive documentation
3. Add appropriate keywords: `["wasm", "webassembly", "wasmrun", "plugin"]`
4. Include examples and usage documentation

### Versioning
Follow semantic versioning:
- Major: Breaking API changes
- Minor: New features, backward compatible
- Patch: Bug fixes

### Documentation Requirements
- README with installation and usage instructions
- API documentation with `cargo doc`
- Examples of supported project structures
- Troubleshooting guide

## Plugin Installation and Usage

### Installation
```bash
wasmrun plugin install my-wasm-plugin
```

### Usage
```bash
# Automatic detection
wasmrun run ./my-project

# Explicit language specification
wasmrun run ./my-project --language mylanguage
```

### Plugin Management
```bash
# List installed plugins
wasmrun plugin list

# Get plugin information
wasmrun plugin info my-wasm-plugin

# Update plugin
wasmrun plugin update my-wasm-plugin

# Uninstall plugin
wasmrun plugin uninstall my-wasm-plugin
```

## Reference Guide

For detailed implementation guidance, see: [Create Your Own WASM Plugin](https://blog.anirudha.dev/create-your-own-wasm-plugin)

For questions and community support, visit the [wasmrun GitHub repository](https://github.com/anistark/wasmrun).

---

*This specification is subject to updates as wasmrun evolves. Plugin developers should refer to the latest version and test compatibility with current wasmrun releases.*
