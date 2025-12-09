# Tokei Execution Flow

## Overview
This document outlines the execution flow of Tokei, from the command-line invocation to the final statistics output.

## Execution Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant Main as main.rs
    participant CLI as cli.rs
    participant Config as config.rs
    participant Languages as languages.rs
    participant Input as input.rs
    participant Utils as utils/fs.rs
    participant Rayon as Rayon (Parallel)
    participant Printer as cli_utils.rs

    User->>Main: tokei [args]
    Main->>CLI: Cli::from_args()
    CLI-->>Main: args struct
    
    Main->>Config: Config::from_config_files()
    Config-->>Main: Base Config
    
    Main->>Main: Verify inputs/paths
    
    Main->>Languages: Languages::new()
    
    alt File Input / Stdin
        Main->>Input: add_input(input, &mut languages)
        Input->>Languages: Update stats directly
    else Directory Scan
        Main->>Languages: get_statistics(paths, ignored, config)
        Languages->>Utils: get_all_files(paths, ignored, ...)
        
        loop Walk Directory
            Utils->>Utils: WalkDir / Ignore check
            Utils->>Languages: Collect matching files
        end
        
        Languages->>Rayon: par_iter_mut().for_each()
        
        Note over Rayon: Parallel Processing
        Rayon->>Languages: l.total() (Aggregate child stats)
    end
    
    Main->>Printer: Printer::new(...)
    
    alt Sorting
        Main->>Languages: sort_by(category)
    end
    
    Main->>Printer: print_header()
    Main->>Printer: print_results()
    Main->>Printer: print_total()
    
    Printer-->>User: Display Table/Output
```

## Detailed Steps

### 1. Initialization (`main.rs`)
- **Argument Parsing**: Uses `clap` via `Cli::from_args()` to parse command-line headers.
- **Configuration**: Loads configuration from files (e.g., `tokei.toml`) and overrides it with CLI arguments.
- **Language Map Creation**: Initializes an empty `Languages` struct.

### 2. Input Handling
- **Explicit Inputs**: If inputs are provided via piping or direct file argument (handling formatted input like JSON), `input::add_input` is called to parse and populate `Languages`.
- **Directory Scanning**: For standard usage, `Languages::get_statistics` is called with the target paths.

### 3. File Discovery (`utils/fs.rs`)
- **Walking**: Tokei uses the `ignore` crate to walk directories. This automatically respects `.gitignore`, `.ignore`, and `.tokeignore` files.
- **Classification**: Files are matched against known extensions/filenames defined in `languages.json` (compiled into the binary).

### 4. Analysis & Aggregation (`languages.rs`)
- **Parallel processing**: Once files are identified and grouped by language, Tokei uses `rayon` (`par_iter_mut`) to process languages in parallel.
- **Counting**: For each language, it sums up the statistics (`code`, `comments`, `blanks`) from its file reports using `Language::total()`.

### 5. Output Generation (`cli_utils.rs`)
- **Formatting**: The `Printer` struct handles table layout. It calculates column widths dynamically based on content or terminal size.
- **Sorting**: If requested, the languages are sorted by the specified criteria (lines, code, etc.).
- **Display**: The final table is printed to `stdout`. Alternatively, if a serialization format (JSON, YAML, etc.) is selected, `serde` is used to dump the `Languages` struct directly.
