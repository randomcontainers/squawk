# Extra license files

Two crates that the squawk binary records publish no license text. Each directory in `crates/` holds the texts for one of them, and `scripts/cargo-licenses.py` adds them to the crate's own files in the image. The build stops when the binary records a crate without any license file, and when a directory here matches no crate it records.

A directory named with a version, `crates/<crate>-<version>/`, covers only that version, so the build also stops when the crate moves to another version, and the texts are checked again before the directory is renamed. A directory without a version, `crates/<crate>/`, covers every version. Its `EXPRESSION` file holds the crate's license expression, and the build stops when the crate's expression changes.

| Files | Source |
|---|---|
| `crates/borsh/LICENSE-APACHE`, `crates/borsh/LICENSE-MIT` | `LICENSE-APACHE` and `LICENSE-MIT` of [near/borsh-rs](https://github.com/near/borsh-rs) at borsh-v1.5.7, the commit that the crate's `.cargo_vcs_info.json` names |
| `crates/la-arena-0.3.1/LICENSE-APACHE`, `crates/la-arena-0.3.1/LICENSE-MIT` | `LICENSE-APACHE` and `LICENSE-MIT` of [rust-lang/rust-analyzer](https://github.com/rust-lang/rust-analyzer) at commit a0467c54, "Release la-arena 0.3.1". The crate has no `.cargo_vcs_info.json` |

`crates/native-covered` lists the crates with a `links` key whose native code the image's license files cover. The build stops when the binary records any other crate that builds or links native code, and when it no longer records a crate listed there.

| Line | Reason |
|---|---|
| `libmimalloc-sys@0.1.49: c_src/mimalloc/v3/LICENSE` | libmimalloc-sys compiles the copy of Microsoft's mimalloc that it bundles, and this version builds the mimalloc 3 sources. The line copies mimalloc's license from there into the image. It names the crate version, so the build stops when a new version could bundle another mimalloc release |
| `openssl-sys` | The build sets `OPENSSL_NO_VENDOR`, so openssl-sys links the distro's OpenSSL, which keeps its own license as a distro package, instead of compiling the copy in openssl-src |
| `rayon-core` | Its `links` key only makes sure that a single copy is linked. It builds no native code |
