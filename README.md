# zz

**A zero-dependency file watcher in 60 lines of std-only Rust.**
Reruns your command every time your `.rs` files change. No crates, no `Cargo.toml`, one file.

```
>>> cargo check
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.12s
<<< ok
```

## Why?

You want `cargo watch`, but:

- you don't want to wait for 47 crates to compile before your watcher even starts,
- you're in a scratch project / a coding interview / an air-gapped box,
- you just like knowing exactly what your tools do.

So: copy one file, `rustc` it, done. Total install time ≈ 0.4 s.

## Quick start

1. Copy the code below into `zz.rs`.
2. `rustc -O zz.rs`
3. Run it in your project root:

```bash
./zz              # defaults to `cargo check`
./zz cargo test   # or any command you like
./zz make docs    # doesn't even have to be Rust
```

## The whole program

```rust
use std::collections::HashMap;
use std::path::{Path, PathBuf};
use std::process::Command;
use std::time::{Duration, SystemTime};

const IGNORE: &[&str] = &["target", ".git", "node_modules"];

fn main() {
    let args: Vec<String> = std::env::args().skip(1).collect();
    let (prog, rest): (&str, Vec<String>) = match args.split_first() {
        Some((p, r)) => (p, r.to_vec()),
        None => ("cargo", vec!["check".to_string()]),
    };

    let mut prev: HashMap<PathBuf, SystemTime> = HashMap::new();
    let mut first = true;

    loop {
        let mut now = HashMap::new();
        snapshot(Path::new("."), &mut now);

        if first || now != prev {
            first = false;
            let label = if rest.is_empty() {
                prog.to_string()
            } else {
                format!("{prog} {}", rest.join(" "))
            };
            println!("\n>>> {label}");
            match Command::new(prog).args(&rest).status() {
                Ok(s) if s.success() => println!("<<< ok"),
                Ok(s) => println!("<<< failed: {s}"),
                Err(e) => println!("<<< cannot spawn: {e}"),
            }
        }

        prev = now;
        std::thread::sleep(Duration::from_millis(250));
    }
}

fn snapshot(dir: &Path, out: &mut HashMap<PathBuf, SystemTime>) {
    if let Ok(entries) = std::fs::read_dir(dir) {
        for e in entries.flatten() {
            let path = e.path();
            if path.is_dir() {
                if !IGNORE.contains(&e.file_name().to_string_lossy().as_ref()) {
                    snapshot(&path, out);
                }
            } else {
                let name = e.file_name().to_string_lossy().into_owned();
                if name.ends_with(".rs") || name == "Cargo.toml" {
                    let t = e
                        .metadata()
                        .ok()
                        .and_then(|m| m.modified())
                        .unwrap_or(SystemTime::UNIX_EPOCH);
                    out.insert(path, t);
                }
            }
        }
    }
}
```

## How it works

- Every 250 ms it walks the directory tree, skipping `target/`, `.git/` and `node_modules/`, and records the mtime of every `.rs` file and `Cargo.toml` in a `HashMap`.
- If the map changed (a file edited, added or deleted) since the last scan — run the command.
- That's it. Polling instead of OS file events: dumber, but ~30 lines shorter and portable to every OS Rust supports.

## Caveats

- Polling means up to ~250 ms of latency after a save. Fine for `check`/`test`, don't build a CDN on it.
- Watches the current directory and below only — run it from the project root.
- Deleting the *only* watched file still triggers a rerun, because the map comparison sees the change. No ghost files stuck in the index.

## License

MIT. The code is short enough to memorize — do it and impress strangers at parties.
