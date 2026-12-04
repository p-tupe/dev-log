---
modified: 2026-11-30T13:04:12-05:00
---

# Rust

## Resources

- https://doc.rust-lang.org <- Has many things
- https://rust-unofficial.github.io/patterns/intro.html <- idiomatic rust
- https://blessed.rs/crates | https://lib.rs/ <- Popular crates
- https://rust-lang-nursery.github.io/rust-cookbook/ <- How to use 'em
- https://github.com/rust-unofficial/awesome-rust <- Stuff made in rust
- https://github.com/pretzelhammer/rust-blog <- Good stuff
- https://benjamingeer.eu/en/post/hypermedia-rust/

## Must Know Crates

| name                   | function               |
| ---------------------- | ---------------------- |
| tokio +full            | async runtime          |
| serde +derive          | (de)serialization glue |
| serde_json             | json parser            |
| quick_xml +serialize   | xml parser             |
| tracing (& subscriber) | logging in axum        |
| log (& env_logger)     | logging in general     |
| jiff                   | datetime stuff         |
| axum                   | web server             |
| regex                  | regular expressions    |
| rand                   | random numbers         |
| anyhow                 | error handling         |
| confy                  | app configuration      |
| dirs                   | more user directories  |
| walk_dir               | to walk directories    |
| sqlx                   | sqlite, postgres       |
| reqwest/ureq +json     | http libs              |
| clap                   | cli arg parsing        |
| indicatif              | cli progress bars      |

## How to

### Conquer Command

```rust
Command::new(x).spawn()?; //  fire 'n forget
Command::new(x).status()?; // fire 'n .. wait until complete to see if worked or not
Command::new(x).output()?; // wait to completion (includes status along with rest of dump)
```

### Get `Date.now()` JS equivalent

```rust
let now = std::time::SystemTime::now()
    .duration_since(SystemTime::UNIX_EPOCH)?.as_millis();
```

### Optimize release binary

In the project's `cargo.toml`:

```toml
[profile.release]
# remove symbol names (and DWARF) from the binary
strip = "symbols"
# optimize across crates
lto = "thin"
# compile the crate as a single unit
codegen-units = 1
# panic terminates instead of unwinding the stack
panic = "abort"
```

### Embed a file into the binary

```rust
let embedded_file = include_str!("./path/to/file");
```

Can use this to add README as doc string

```rust
#![doc = include_str!("../README.md")]
```

### Build a cross-platform executable

- [https://priteshtupe.com/posts/cargo-cross-compile/](https://priteshtupe.com/posts/cargo-cross-compile/)

> As seen on [official docker rust image](https://hub.docker.com/_/rust/#compile-your-app-inside-the-docker-container)

```bash
# change os and arch as required
docker run --rm --platform os/arch --user "$(id -u)":"$(id -g)"  \
    -v "$PWD":/usr/src/app -w /usr/src/app \
    rust:slim cargo build --release
# use rust:alpine for static musl'd bin
```

> See [cross](https://github.com/cross-rs/cross) for complex usecases (does not work on MacOS though :/)

### Run rust from a (minimal) docker file

- [github.com code-example](https://github.com/p-tupe/code-examples/blob/main/rust/with-docker/Dockerfile)

### Run rust as standalone script

```bash
#!/usr/bin/env -S cargo +nightly -Zscript
---cargo
[dependencies]
serde_json = "*"
---
fn main() {}
```

### Quickly convert a digit (0-9) into char

```rust
(digit + b'0') as char
// To reverse
char.to_digit(10) // 10: Radix, can be 2 - 26
```

### Buffer a file by line

> https://doc.rust-lang.org/stable/rust-by-example/std_misc/file/read_lines.html

```rust
let file = File::open("./cargo.toml")?;
for line in BufReader::new(file).lines() {
    println!("{}", line?);
}

// Same, functional
BufReader::new(File::open("./cargo.toml")?)
    .lines()
    .map_while(Result::ok)
    .for_each(|l| println!("{}", l));

// For a more memory-efficient version
let file = File::open("./cargo.toml")?;
let mut reader = BufReader::new(file);
let mut line = String::new(); // Only a single line in memory allocated
while reader.read_line(&mut line)? > 0 {
    println!("{}", line);
    line.clear(); // As long as it is cleared in time
}
```

### Read a file if supplied or read from stdin

```rust
let input = env::args().nth(1)
    .map_or_else(|| io::read_to_string(io::stdin()), fs::read_to_string)?;
// Ctrl-D to end if stdin ip
```

### State-Type Pattern

- [priteshtupe.com/posts/state-type-rust/](https://priteshtupe.com/posts/state-type-rust/)

### Actor Pattern

- [priteshtupe.com/posts/rust-actors/](https://priteshtupe.com/posts/rust-actors/)

### Cross-compile easily

- [priteshtupe.com/posts/cargo-cross-compile/](https://priteshtupe.com/posts/cargo-cross-compile/)

### Build a simple website with axum and askama

- [priteshtupe.com/posts/rust-spa-tutorial/](https://priteshtupe.com/posts/rust-spa-tutorial/)

### Multi-thread on cpu-bound tasks

- [priteshtupe.com/posts/rust-threads-scope/](https://priteshtupe.com/posts/rust-threads-scope/)
