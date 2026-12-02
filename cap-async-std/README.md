# `cap-async-std` has been discontinued

`cap-async-std` has been discontinued, as it builds on `async-std` which was
discontinued.

Use [`cap-std`](https://crates.io/crates/cap-std) for a synchronous version,
which you can use in a blocking task of an async executor (for instance, in
`spawn_blocking` or `block_on`).
