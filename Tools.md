Various tools we use in our project.

# Code formatters and linters
## Rust
For Rust formatting and linting we use `rustfmt` and `clippy` respectively.

To format your code written in Rust, navigate to the directory containing `Cargo.toml`, and run `cargo fmt`.
Don't forget to commit your changes after the formatter have finished!

To check your with clippy, run `cargo clippy --all-features` in the source directory.