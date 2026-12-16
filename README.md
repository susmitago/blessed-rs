# [Blessed.rs](https://blessed.rs)

A community guide to the Rust ecosystem

Edit [crate listings](data/crates.json) or [editor listings](data/editors.json) to update the catalog. The [crate list page](src/routes/crate_list.rs) renders the crate entries.

## Testing locally

- Run `cargo run` then open http://localhost:3333 in your browser
- If port 3333 is busy, run `PORT=3334 cargo run` in a POSIX shell and open http://localhost:3334.
- If you want to automatically recompile and re-run on save you can install [cargo-watch](https://crates.io/crates/cargo-watch) (`cargo install cargo-watch`) then use `cargo watch -x run` instead of `cargo run`.