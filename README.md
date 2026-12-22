# squawk

Container images with [squawk](https://github.com/sbdchd/squawk), a linter for PostgreSQL migrations. squawk reads SQL files and reports statements that hold a lock long enough to block reads and writes, rewrite a whole table, break clients that still use the old schema, or fail half way through without a way to rerun them, and suggests a fix for most of them. It also formats SQL files. The images build squawk from the source of each squawk release with a pinned Rust release, and link it against the distro's OpenSSL. They are built on Ubuntu and Alpine for `linux/amd64` and `linux/arm64`, and rebuilt when squawk publishes a release and when the base image changes.

This is an unofficial build, not affiliated with or endorsed by the squawk project. Report problems with the image in this repository and problems with squawk itself in the [squawk issue tracker](https://github.com/sbdchd/squawk/issues).

## Quick start

Lint every `.sql` file in `migrations/` and its subdirectories:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/squawk migrations/
```

Without arguments the image prints squawk's help. squawk takes files, directories and quoted glob patterns such as `'migrations/*.sql'`, which it expands itself. A directory is searched for `.sql` files, skipping `node_modules`, `.git`, `.venv`, `dist` and similar directories. squawk prints each problem with the statement it is in and, for most rules, a suggested fix, then a summary line. It exits with 1 when it reports anything, warnings included, with 0 when it reports nothing, and with 2 for a mistake on the command line.

`--reporter` chooses the output: `tty` (the default), `gcc` (one line per problem, with 0-based line and column numbers), `json` or `gitlab`, the code quality report that GitLab merge requests show:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/squawk --reporter=gcc 'migrations/*.sql'
```

Lint SQL from standard input with `check` and `-i`. `--stdin-filepath` sets the file name in the report:

```sh
docker run --rm -i ghcr.io/randomcontainers/squawk check --stdin-filepath=0042_add_index.sql < 0042_add_index.sql
```

The [rule list](https://squawkhq.com/docs/rules) explains each rule with examples. `--pg-version` (for example `--pg-version=13`) sets the PostgreSQL version the migrations run on, which changes some rules: before PostgreSQL 11, adding a column with any default rewrites the table. It defaults to 15. `--assume-in-transaction` tells squawk that your migration tool runs each file in a transaction, so it reports statements such as `create index concurrently` that cannot run inside one when the file has other statements too.

## Configuration

squawk reads `.squawk.toml` from the working directory or the nearest parent directory that has one, not from the directories of the files it lints. In the container the working directory is `/work`, so keep the file at the root of the directory you mount. `--config` (`-c`) reads another file.

```toml
pg_version = "14"
assume_in_transaction = true
excluded_rules = ["prefer-bigint-over-int", "prefer-robust-stmts"]
excluded_paths = ["legacy", "*_backfill.sql"]
```

Each entry of `excluded_paths` is a glob, matched against the path and against the name of each file and directory. `included_rules` turns on the rules that are off by default, such as `require-table-schema`. `--exclude`, `--include`, `--exclude-path` and `--pg-version` replace the values from the file, and `--no-assume-in-transaction` overrides `assume_in_transaction`. A rule name squawk does not know is an error.

To accept a problem in one place, put a comment before the statement:

```sql
-- squawk-ignore ban-drop-column
alter table orders drop column legacy_status;
```

`-- squawk-ignore-file <rule>` at the top of a file ignores the rule in the whole file, and `-- squawk-ignore-file` alone ignores every rule.

## Formatting

`format` rewrites SQL files in place, `format --check` lists the files it would change, and `format --diff` prints the changes. Both exit with 1 when a file is not formatted. `--line-length` sets where lines wrap.

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/squawk format --check 'migrations/*.sql'
```

## CI and pre-commit

squawk releases often, and new releases add rules, so a job on a moving tag can start to fail without a change in your migrations. Replace `<version>`, here and below, with the newest exact version tag (see [Tags](#tags)), and update it by hand.

In GitHub Actions, squawk's default output also writes annotations that show each problem in the pull request's diff, but only when the `GITHUB_ACTIONS` variable is set. `docker run` does not pass the job's variables into the container, so pass it with `-e`:

```yaml
- run: >-
    docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" -e GITHUB_ACTIONS
    ghcr.io/randomcontainers/squawk:<version> 'migrations/*.sql'
```

`upload-to-github` posts the results as a comment on the pull request instead. It also reads its settings from environment variables, which you pass with `-e`: `SQUAWK_GITHUB_TOKEN`, `SQUAWK_GITHUB_REPO_OWNER`, `SQUAWK_GITHUB_REPO_NAME` and `SQUAWK_GITHUB_PR_NUMBER`. squawk's [GitHub integration docs](https://squawkhq.com/docs/github_app) describe the token, or a GitHub App, that it needs.

The image has a shell, so CI systems that run their scripts inside the job's image can use it. In GitLab CI, clear the entrypoint and keep the report when the job fails:

```yaml
squawk:
  image:
    name: ghcr.io/randomcontainers/squawk:<version>
    entrypoint: [""]
  script:
    - squawk --reporter=gitlab 'migrations/*.sql' > gl-code-quality-report.json
  artifacts:
    when: always
    reports:
      codequality: gl-code-quality-report.json
```

pre-commit runs a `docker_image` hook with the repository mounted at `/src` as the working directory and, with rootful Docker, as your user. pre-commit passes the changed files by name:

```yaml
repos:
  - repo: local
    hooks:
      - id: squawk
        name: squawk
        language: docker_image
        entry: ghcr.io/randomcontainers/squawk:<version>
        files: ^migrations/.*\.sql$
```

Docker reuses an image it has already pulled, so a moving tag such as `latest` would stay on the first version it pulled.

## squawk's own image

squawk publishes `ghcr.io/sbdchd/squawk`, built on Debian 12 for `linux/amd64` only, which runs as a `squawk` user in `/data` and has OpenSSL compiled into the binary. These images add `linux/arm64` and an Alpine variant, run as any UID in `/work`, link the distro's OpenSSL, and are rebuilt when the base image changes. They are also signed and list their crates and packages for scanners (see [Verifying](#verifying)).

## What is in the image

- `squawk` in `/usr/local/bin`, built from the release tag with upstream's release profile, which uses link-time optimization. It has the linter, the formatter (`squawk format`), the language server (`squawk server`) and `squawk upload-to-github`.
- `ca-certificates`, for the HTTPS connections of `upload-to-github`.

squawk is linked against the distro's C library, libgcc_s and OpenSSL 3: glibc on Ubuntu, musl on Alpine. It uses OpenSSL only when `upload-to-github` talks to the GitHub API. With squawk's own build settings, cargo compiles a copy of OpenSSL (3.5.2 in squawk 2.75.0) into the binary, and upstream's release binaries are built that way. The image is built with `OPENSSL_NO_VENDOR` set instead, so OpenSSL fixes reach squawk through the base image. Copying `/usr/local/bin/squawk` into another image with `COPY --from` works only on a base with the same C library, at the same or a newer version, libgcc_s and OpenSSL 3. For a single file to copy, use the builds that squawk attaches to each [release](https://github.com/sbdchd/squawk/releases), such as `squawk-linux-musl-x64` and `squawk-linux-musl-arm64`.

`/usr/local/share/randomcontainers/squawk/buildinfo` has the commit, the Rust release with the URL and SHA-256 of each archive it was installed from, the output of `rustc -vV`, the cargo-auditable version, the OpenSSL version squawk was built against, the version squawk reports, and every crate the binary was built from, with its version, whether it is linked in or used only during the build, and its license.

## Default or slim

squawk's default image adds no other tools, so `latest` and `slim` are the same image, with the contents listed above. Use `latest` to run it and the `slim` tags as a base for your own image.

## Tags

`<version>` is a squawk release such as `2.75.0`. `<minor>` and `<major>` are its shorter forms, `2.75` and `2`, and follow the newest release in that series. Each row lists the default tag and its `slim` twin, which point to the same image.

| Tags | Base |
|---|---|
| `latest`, `slim` | Ubuntu |
| `<version>`, `<version>-slim` | Ubuntu |
| `<minor>`, `<minor>-slim`, `<major>`, `<major>-slim` | Ubuntu |
| `ubuntu`, `slim-ubuntu` | Ubuntu |
| `<version>-ubuntu`, `<version>-slim-ubuntu` | Ubuntu |
| `<minor>-ubuntu`, `<minor>-slim-ubuntu`, `<major>-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04`, `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `slim-alpine` | Alpine |
| `<version>-alpine`, `<version>-slim-alpine` | Alpine |
| `<minor>-alpine`, `<minor>-slim-alpine`, `<major>-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24`, `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current squawk version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time. In CI, pin at least the exact version (see [CI and pre-commit](#ci-and-pre-commit)).

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Each image contains squawk built for its own architecture and is built natively on GitHub-hosted runners, without emulation.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. squawk only reads files unless you run `squawk format` without `--check` or `--diff`, so for linting the mount can be read-only (`-v "$PWD:/work:ro"`). It can read and format only the files its UID has access to, so run it as your own user:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

## Extending the slim image

Use a `slim` tag as the base for your own image. `slim`, `slim-ubuntu` and `slim-alpine` move to each new squawk release and are rebuilt when the base image changes. Switch to root to install more, then back. This adds `git`, for a script that lints only the migrations changed on a branch:

```dockerfile
FROM ghcr.io/randomcontainers/squawk:slim-ubuntu@sha256:...
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends git \
 && rm -rf /var/lib/apt/lists/*
USER 1000:1000
```

On Alpine, start from `slim-alpine` and use `apk add --no-cache git`. The entrypoint is `["tini", "--", "squawk"]` and the default command is `--help`; set your own `ENTRYPOINT` if your image runs a script. To pick up new squawk releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

Everything the image adds is under `/usr/local`. `/usr/local/share/randomcontainers/squawk/` holds the version, the source URLs, the build details, the license files and `runtime-deps`, the list of distro packages squawk needs at run time. On Ubuntu it names the OpenSSL package unless the base image already has it; on Alpine it names OpenSSL, musl and libgcc_s by their `so:` names.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/squawk:latest \
  --repo randomcontainers/squawk --signer-repo randomcontainers/ci
```

Each image also has a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures:

```sh
cosign verify ghcr.io/randomcontainers/squawk:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/squawk
```

Each platform image also carries an SPDX SBOM that lists every distro package with its version:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/squawk:latest --format '{{ json .SBOM }}'
```

squawk is built with [cargo-auditable](https://github.com/rust-secure-code/cargo-auditable), which stores the list of crates compiled into it in the binary's `.dep-v0` section. Syft, Grype and Trivy read that list, so SBOM tools and image scanners see those crates. Scanners match them against advisories by version, whether or not squawk calls the affected code, and some crates in squawk's `Cargo.lock` stay at old versions until upstream updates it. The Rust standard library is not in the list, and scanners do not report its advisories; `buildinfo` names the Rust release that built squawk, and [Updates](#updates) says when it moves. OpenSSL is a distro package, so it is in the SBOM and scanners report it with the other packages.

squawk publishes no source tarball, so each version is pinned to the commit of its tag. The build clones the `v<version>` tag of [sbdchd/squawk](https://github.com/sbdchd/squawk) and stops unless the tag points to the commit recorded in `package.yml`. cargo downloads the crates in the tag's `Cargo.lock` and checks each against the checksum there, and the build that follows has no network access. It also stops when upstream's `.cargo/config.toml`, which applies to the build, differs from the SHA-256 pinned in `cargo-config.sha256`.

Rust comes from static.rust-lang.org. The release manifest named in `package.yml` is checked against the SHA-256 recorded there and against its signature, made with the Rust release key (fingerprint `108F 6620 5EAE B0AA A8DD 5E1C 85AB 96E6 FA1B E5FE`, kept in [keys/rust.gpg](keys/rust.gpg)). Each archive installed from it is checked against the SHA-256 that the manifest lists. cargo-auditable, which runs only during the build, is compiled from its crates.io crate, checked against the SHA-256 in `package.yml`, with the crates listed in its own `Cargo.lock`.

## Updates

The project checks the releases of [sbdchd/squawk](https://github.com/sbdchd/squawk/releases) several times a day. A release is picked up once it is 24 hours old. The new version and the commit of its tag are then committed to `package.yml` and the images are rebuilt. Only the newest release is built; tags of older versions stay as they were last built.

The Rust release that builds squawk follows Rust's stable channel. Each new stable release is committed to `package.yml` once it is a day old, and the images are rebuilt with it. cargo-auditable is pinned by hand. squawk usually raises its minimum Rust version soon after each Rust release, and a squawk release that needs a newer Rust than the pinned one does not build until the pin moves. A release also waits for a person when it adds a crate under a license that the image's label does not cover, adds a crate without a license file, adds a crate that builds or links native code (one with a `links` key), changes the version of libmimalloc-sys or la-arena, drops borsh or changes its license (see [Licenses](#licenses)), or changes upstream's `.cargo/config.toml`.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes and at least every 7 days, so distro security fixes, OpenSSL's included, reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim \
  --build-arg VERSION=<version> \
  --build-arg SOURCE_COMMIT=<commit from package.yml> \
  --build-arg RUST_TOOLCHAIN_VERSION=<rust-toolchain version from package.yml> \
  --build-arg RUST_TOOLCHAIN_SHA256=<rust-toolchain sha256 from package.yml> \
  --build-arg CARGO_AUDITABLE_VERSION=<cargo-auditable version from package.yml> \
  --build-arg CARGO_AUDITABLE_SHA256=<cargo-auditable sha256 from package.yml> \
  -t squawk:local .
```

Use `Dockerfile.alpine`, with the same arguments, for the Alpine image. The build downloads 120 to 135 MB of Rust archives on Ubuntu and about 170 MB on Alpine, and the crates in `Cargo.lock`. `--build-arg JOBS=<n>` limits the number of crates cargo compiles in parallel. squawk's release profile uses link-time optimization with a single code generation unit, so the final compile and link of squawk uses one core.

## Licenses

squawk is available under the MIT license or the Apache License 2.0, at your option (`MIT OR Apache-2.0`). The binary also contains the Rust crates squawk depends on. Most of them are under `MIT OR Apache-2.0` or MIT, and the others offer a choice of licenses that includes MIT, except these: openssl, similar and sync_wrapper are Apache-2.0 only, and ryu is under Apache-2.0 or the Boost Software License; curve25519-dalek, ed25519-dalek and subtle are under BSD-3-Clause, and encoding_rs includes WHATWG data under it; the ICU4X crates (icu_collections, icu_locale_core, icu_normalizer, icu_properties, icu_provider and their data crates, litemap, potential_utf, tinystr, writeable, yoke, zerofrom, zerotrie, zerovec and their derive crates) are under Unicode-3.0, and unicode-ident includes Unicode data under it; enum-iterator is under 0BSD, foldhash under the zlib license and simple_asn1 under ISC. libmimalloc-sys compiles mimalloc, Microsoft's memory allocator, which is under MIT. The Rust standard library and the crates it uses are linked in too. They are under `MIT OR Apache-2.0` or another choice that includes MIT, except compiler-builtins, which is under `MIT AND Apache-2.0 WITH LLVM-exception`, and the Unicode data tables in core, which are under Unicode-3.0.

The image's license label is `MIT AND Apache-2.0 AND BSD-3-Clause AND Unicode-3.0 AND 0BSD AND Zlib AND ISC AND Apache-2.0 WITH LLVM-exception`, with MIT chosen wherever a crate offers it, and Apache-2.0 for ryu. The build stops when a crate linked into squawk has a license that this label does not cover. OpenSSL is a distro package and keeps its own license, Apache-2.0, like the other Ubuntu and Alpine packages in the image.

The license files are in `/usr/local/share/randomcontainers/squawk/licenses/`: squawk's `LICENSE-MIT` and `LICENSE-APACHE` from the release tag; `workspace/` with the license files of squawk-line-index, squawk-rowan and squawk-thread, three crates of the squawk repository that were forked from rust-analyzer and rowan and keep their own; `crates/<crate>-<version>/` with the license files of every crate that the binary records, including those used only while it is built, and `crates/CRATES.tsv`, which lists each of them with its license; mimalloc's license in `crates/libmimalloc-sys-<version>/c_src/mimalloc/v3/LICENSE`; and `rust/` with the license files of rust-lang/rust, the standard library and the crates it vendors, from the `rust-src` archive of the Rust release that built squawk (all of them except LLVM's libunwind, which the dynamically linked binary does not contain). Two crates publish no license file, borsh and la-arena. This repository keeps their license texts in [licenses](licenses), and the build copies them into the image.

The source for each image:

- squawk: built from the `v<version>` tag of [sbdchd/squawk](https://github.com/sbdchd/squawk). `/usr/local/share/randomcontainers/squawk/source` names the commit of that tag, the Rust release manifest, the `rust-src` archive with the source of the Rust standard library, and the cargo-auditable crate. The crates are on [crates.io](https://crates.io/) at the versions in that commit's `Cargo.lock`, and `buildinfo` lists those squawk was built from.
- Build scripts: this repository at the commit in the image's `org.opencontainers.image.revision` label.
- Ubuntu packages: the source packages on [Launchpad](https://launchpad.net/ubuntu) for the versions listed in the SBOM. `apt-get source <package>=<version>` fetches a version that is still in the Ubuntu archive.
- Alpine packages: Alpine has no source packages. For the versions listed in the SBOM, the source is the APKBUILD and patches in [aports](https://gitlab.alpinelinux.org/alpine/aports/-/tree/3.24-stable), branch `3.24-stable`, and the archives on [distfiles.alpinelinux.org](https://distfiles.alpinelinux.org/distfiles/v3.24/).

The files in this repository are available under the MIT license, see [LICENSE](LICENSE), except the license texts in `licenses/`, which keep their own terms.

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
