# Tokei Project Structure

## Overview
Tokei is a utility to count lines of code, comments, and blanks in various programming languages. It is designed to be fast and accurate. The project is structured as both a library (`lib.rs`) and a command-line interface (`main.rs`).

## Directory Structure

```
├── Cargo.toml          # Project configuration and dependencies
├── languages.json      # Configuration file for supported languages
├── src/
│   ├── main.rs         # CLI entry point
│   ├── lib.rs          # Library entry point and module declarations
│   ├── cli.rs          # CLI argument parsing and logic
│   ├── cli_utils.rs    # Utilities for CLI output (Printer)
│   ├── config.rs       # Configuration handling
│   ├── consts.rs       # Constants (column widths, etc.)
│   ├── input.rs        # Input processing and serialization/deserialization
│   ├── language/       # Core language logic
│   │   ├── mod.rs      # Language struct and aggregation
│   │   ├── languages.rs# Collection of languages (Languages struct)
│   │   ├── language_type.rs # Enum of supported languages
│   │   └── ...
│   ├── stats.rs        # Code stats definitions (CodeStats, Report)
│   ├── utils/          # Utility modules
│   │   ├── fs.rs       # File system traversal
│   │   └── ...
└── tests/              # Integration tests
```

## Architecture Diagram

```mermaid
graph TD
    User[User] --> CLI[main.rs / CLI]
    CLI --> Config[Config]
    CLI --> Languages[Languages Collection]
    
    subgraph Core Logic
        Languages -->|Contains| Language[Language Struct]
        Language -->|Contains| Report[Report Struct]
        Report -->|Contains| CodeStats[CodeStats Struct]
        
        Languages -->|Uses| Utils[Utils / FS]
        Utils -->|Walks| Files[File System]
        
        Files -->|Read| Content[File Content]
        Content -->|Parsed by| Language
    end
    
    CLI --> Printer[Printer / Output]
    Printer -->|Formats| Stats[Statistics]
    
    subgraph Serialization
        Input[input.rs] -->|Handles| Formats[JSON/YAML/CBOR]
        CLI --> Input
    end
```

## Key Components

### 1. `src/main.rs` & `src/cli.rs`
Handles command-line arguments using `clap`. Takes user input (files, flags) and configures the execution.

### 2. `src/lib.rs`
Exposes the core functionality as a library. It re-exports key structs like `Languages`, `Language`, `Config`, etc.

### 3. `src/language/`
- **`Languages` (`languages.rs`)**: The top-level container for all statistics. It is a `BTreeMap<LanguageType, Language>`. It manages the parallel processing of files.
- **`Language` (`mod.rs`)**: Represents statistics for a specific language (e.g., Rust, Python). It aggregates reports from multiple files.
- **`LanguageType`**: An enum defining all supported languages.

### 4. `src/stats.rs`
- **`CodeStats`**: The atomic unit of counting. It holds `code`, `comments`, `blanks`. It supports arithmetic operations via `AddAssign`.
- **`Report`**: Binds `CodeStats` to a file path (`PathBuf`).

### 5. `src/input.rs`
Handles non-standard inputs (like piping from stdin) and manages serialization/deserialization of results to/from JSON, YAML, etc.

### 6. `src/utils/fs.rs`
Responsible for efficiently walking the directory tree, respecting `.gitignore` and ignore files, using the `ignore` crate.
