> **This is a mirror, kept alive so [MLM](https://github.com/CampingAvocado/MLM) can build.**
>
> The commit MLM pins is `2861a903d9e79d5cb2f613af4a282ce8a336b6e9`, on the `mlm-pin`
> branch. It is one commit on top of upstream, "Allow : when not windows".

### Where the original went

MLM used to depend on `StirlingMouse/sanitize-filename`. In July 2026 MyAnonaMouse blocked the MLM
client site-wide over a bug in how it built torrent download links. Not long after, the
author's GitHub account was gone, and this dependency with it. MLM stopped building for
everyone, because Cargo could no longer resolve the URL in its Cargo.toml.

The commit itself was still reachable through the upstream fork network, so this repo is
that commit, re-hosted so the build works again.

### What this repo is not

It is a mirror, not a maintained fork. Nothing here is modified and nothing new is
planned. For real development, issues or releases, go upstream to
[kardeiz/sanitize-filename](https://github.com/kardeiz/sanitize-filename).

---

# sanitize-filename

A basic filename sanitizer, based on Node's [sanitize-filename](https://www.npmjs.com/package/sanitize-filename).

Use like:

```rust
extern crate sanitize_filename;

fn main() {
    println!("{}", sanitize_filename::sanitize("some-user-defined/../../../string"));
    // prints some-user-defined......string
}
```

You can also configure a few basic options:

```rust
let options = sanitize_filename::Options {
    truncate: true, // true by default, truncates to 255 bytes
    windows: true, // default value depends on the OS, removes reserved names like `con` from start of strings on Windows
    replacement: "" // str to replace sanitized chars/strings
};

let sanitized = sanitize_filename::sanitize_with_options("some-user-defined/../../../string", options);
```

Also provides a basic command line binary. Use like:

```bash
cargo install sanitize-filename
sanitize-filename my_filename.txt
```

```
Pass a file name to clean to the program (also reads STDIN)

FLAGS:
    -r, --replace <r>          Replacement characters
    --windows, --no-windows    Whether to handle filenames for Windows
    --truncate, --no-truncate  Whether to truncate file names to 255 bytes
```
