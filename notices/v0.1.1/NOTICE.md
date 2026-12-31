# Ameow Extractor 0.1.1 · 第三方告知

适用于 Windows x64 和 Apple Silicon Mac。点击组件查看对应版本，点击文件名阅读本页原文。署名、附录与例外按所列顺序与正文一并适用。HTTP 和 HTTPS 区分原件标题中的网址。

[组件依赖](#extractor) · [Rust 标准库](#rust-11001) · [标准库依赖](#rust-crates) · [许可全文](#licenses)

Windows 版静态链接 Microsoft C 运行库，相关组件适用 Microsoft 的相应条款。各材料的版权归各自权利人。第三方许可仅适用于相应材料，不改变 Ameow Extractor 自有代码的许可范围。

## Extractor

共 44 个包，含构建时依赖。unicode-ident 的 Unicode 条件与软件许可同时适用。regex-syntax 的 Unicode 数据表另有声明。

组件与版本 | 许可 | 随附文件与正文
---|---|---
[aho-corasick 1.1.5](https://crates.io/crates/aho-corasick/1.1.5)、[memchr 2.8.4](https://crates.io/crates/memchr/2.8.4) | Unlicense OR MIT | [COPYING](#dual-license) · [署名](#mit-aho-corasick) [LICENSE-MIT](#mit) · [UNLICENSE](#unlicense)
[displaydoc 0.2.7](https://crates.io/crates/displaydoc/0.2.7) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [LICENSE-MIT](#mit)
[form_urlencoded 1.2.3](https://crates.io/crates/form_urlencoded/1.2.3) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-form-urlencoded) [LICENSE-MIT](#mit)
[icu_collections 2.4.0](https://crates.io/crates/icu_collections/2.4.0)、[icu_locale_core 2.4.0](https://crates.io/crates/icu_locale_core/2.4.0)、[icu_normalizer 2.4.0](https://crates.io/crates/icu_normalizer/2.4.0)、[icu_normalizer_data 2.4.0](https://crates.io/crates/icu_normalizer_data/2.4.0)、[icu_properties 2.4.0](https://crates.io/crates/icu_properties/2.4.0)、[icu_properties_data 2.4.0](https://crates.io/crates/icu_properties_data/2.4.0)、[icu_provider 2.4.0](https://crates.io/crates/icu_provider/2.4.0)、[litemap 0.8.3](https://crates.io/crates/litemap/0.8.3)、[potential_utf 0.1.6](https://crates.io/crates/potential_utf/0.1.6)、[tinystr 0.8.5](https://crates.io/crates/tinystr/0.8.5)、[writeable 0.6.4](https://crates.io/crates/writeable/0.6.4)、[yoke 0.8.4](https://crates.io/crates/yoke/0.8.4)、[yoke-derive 0.8.4](https://crates.io/crates/yoke-derive/0.8.4)、[zerofrom 0.1.8](https://crates.io/crates/zerofrom/0.1.8)、[zerofrom-derive 0.1.8](https://crates.io/crates/zerofrom-derive/0.1.8)、[zerotrie 0.2.5](https://crates.io/crates/zerotrie/0.2.5)、[zerovec 0.11.9](https://crates.io/crates/zerovec/0.11.9)、[zerovec-derive 0.11.7](https://crates.io/crates/zerovec-derive/0.11.7) | Unicode-3.0 | [版权](#unicode-icu) [LICENSE](#unicode-3) [ICU](#icu-source)
[idna 1.1.0](https://crates.io/crates/idna/1.1.0)、[percent-encoding 2.3.2](https://crates.io/crates/percent-encoding/2.3.2)、[url 2.5.9](https://crates.io/crates/url/2.5.9) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-idna) [LICENSE-MIT](#mit)
[idna_adapter 1.2.2](https://crates.io/crates/idna_adapter/1.2.2) | Apache-2.0 OR MIT | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-idna-adapter) [LICENSE-MIT](#mit)
[itoa 1.0.19](https://crates.io/crates/itoa/1.0.19)、[proc-macro2 1.0.112](https://crates.io/crates/proc-macro2/1.0.112)、[quote 1.0.47](https://crates.io/crates/quote/1.0.47)、[serde 1.0.230](https://crates.io/crates/serde/1.0.230)、[serde_core 1.0.230](https://crates.io/crates/serde_core/1.0.230)、[serde_derive 1.0.230](https://crates.io/crates/serde_derive/1.0.230)、[serde_json 1.0.157](https://crates.io/crates/serde_json/1.0.157)、[syn 3.0.10](https://crates.io/crates/syn/3.0.10) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) · [LICENSE-MIT](#mit)
[regex 1.13.2](https://crates.io/crates/regex/1.13.2)、[regex-automata 0.4.19](https://crates.io/crates/regex-automata/0.4.19) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#rust-contributors-2014) [LICENSE-MIT](#mit)
[regex-syntax 0.8.12](https://crates.io/crates/regex-syntax/0.8.12) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#rust-contributors-2014) [LICENSE-MIT](#mit) · [src/unicode_tables/LICENSE-UNICODE](#unicode-tables)
[smallvec 1.16.7](https://crates.io/crates/smallvec/1.16.7) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-smallvec) [LICENSE-MIT](#mit)
[stable_deref_trait 1.2.1](https://crates.io/crates/stable_deref_trait/1.2.1) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-stable-deref-trait) [LICENSE-MIT](#mit)
[synstructure 0.14.0](https://crates.io/crates/synstructure/0.14.0) | MIT | [署名](#mit-synstructure) [LICENSE](#mit)
[unicode-ident 1.0.27](https://crates.io/crates/unicode-ident/1.0.27) | (MIT OR Apache-2.0) AND Unicode-3.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) · [LICENSE-MIT](#mit) · [版权](#unicode-ident) [LICENSE-UNICODE](#unicode-3)
[utf8_iter 1.1.0](https://crates.io/crates/utf8_iter/1.1.0) | Apache-2.0 OR MIT | [COPYRIGHT](#utf8-iter) · [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-utf8-iter) [LICENSE-MIT](#mit)
[utf_types 1.0.0](https://crates.io/crates/utf_types/1.0.0) | Apache-2.0 OR MIT | [COPYRIGHT](#mozilla) · [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-utf8-iter) [LICENSE-MIT](#mit)
[zmij 1.0.23](https://crates.io/crates/zmij/1.0.23) | MIT | [LICENSE-MIT](#mit)

## Rust 1.100.1

[署名](#mit-rust) [rust-standard-library-MIT.txt](#mit) · [HTTP](#apache-http) [rust-standard-library-Apache-2.0.txt](#apache-2) [附录](#appendix) [例外](#llvm-rust)

The Rust Standard Library is dual-licensed under Apache 2.0 and MIT terms.

Copyrights in the Rust Standard Library are retained by their contributors. No copyright
assignment is required to contribute to the Rust project.
Some files include explicit copyright notices and/or license notices. For full authorship
information, see the version control history or <https://thanks.rust-lang.org>.
Except as otherwise noted (below and/or in individual files), the Rust Standard Library is
licensed under the <http://www.apache.org/licenses/LICENSE-2.0> Apache License, Version 2.0
or the <http://opensource.org/licenses/MIT> MIT license, at your option.
This file describes the copyright and licensing information for the source code within The
Rust Project git tree related to the Rust Standard Library, and the third-party dependencies
used when building the Rust Standard Library.

### In-tree files

The following licenses cover the in-tree source files that were used in this release:

~~~
File/Directory: .
License: Apache-2.0 OR MIT
Copyright: The Rust Project Developers (see https://thanks.rust-lang.org)
Exceptions:
File/Directory: library/core/src/unicode
License: Unicode-3.0
Copyright: 1991-2024 Unicode, Inc
Exceptions:
File/Directory: mod.rs
License: Apache-2.0 OR MIT
Copyright: The Rust Project Developers (see https://thanks.rust-lang.org)
File/Directory:
License: Apache-2.0 WITH LLVM-exception AND (Apache-2.0 OR MIT)
Copyright: 2003-2019 University of Illinois at Urbana-Champaign
Copyright: The Rust Project Developers (see https://thanks.rust-lang.org)
File/Directory: library/backtrace
License: Apache-2.0 OR MIT
Copyright: 2014 Alex Crichton
Copyright: The Rust Project Developers (see https://thanks.rust-lang.org)
File/Directory: library/std/src/sync/mpmc
License: Apache-2.0 OR MIT
Copyright: 2019 The Crossbeam Project Developers
Copyright: The Rust Project Developers (see https://thanks.rust-lang.org)
File/Directory: library/std/src/sys/sync/mutex/fuchsia.rs
License: BSD-2-Clause AND (Apache-2.0 OR MIT)
Copyright: 2016 The Fuchsia Authors
Copyright: The Rust Project Developers (see https://thanks.rust-lang.org)
~~~

## Rust crates

标准库清单覆盖多个平台，包含 141 个包。标有“见组件来源”的条目在原清单中仅列许可，未附正文。

The following licenses cover the out-of-tree crates that were used in the Rust Standard Library in this release:

组件与版本 | 许可 | 随附文件与正文 | 作者
---|---|---|---
[aho-corasick 1.1.4](https://crates.io/crates/aho-corasick/1.1.4)、[quickcheck 1.1.0](https://crates.io/crates/quickcheck/1.1.0)、[termcolor 1.4.1](https://crates.io/crates/termcolor/1.4.1) | Unlicense OR MIT | [署名](#mit-aho-corasick) [LICENSE-MIT](#mit) · [UNLICENSE](#unlicense) | `Andrew Gallant <jamslam@gmail.com>`
[anstream 1.0.0](https://crates.io/crates/anstream/1.0.0)、[anstyle 1.0.14](https://crates.io/crates/anstyle/1.0.14)、[anstyle-parse 1.0.0](https://crates.io/crates/anstyle-parse/1.0.0)、[anstyle-query 1.1.5](https://crates.io/crates/anstyle-query/1.1.5)、[anstyle-wincon 3.0.11](https://crates.io/crates/anstyle-wincon/3.0.11)、[clap 4.6.0](https://crates.io/crates/clap/4.6.0)、[clap_builder 4.6.0](https://crates.io/crates/clap_builder/4.6.0)、[clap_derive 4.6.0](https://crates.io/crates/clap_derive/4.6.0)、[clap_lex 1.1.0](https://crates.io/crates/clap_lex/1.1.0)、[colorchoice 1.0.5](https://crates.io/crates/colorchoice/1.0.5)、[env_filter 1.0.1](https://crates.io/crates/env_filter/1.0.1)、[env_logger 0.10.2](https://crates.io/crates/env_logger/0.10.2)、[env_logger 0.11.10](https://crates.io/crates/env_logger/0.11.10)、[is_terminal_polyfill 1.70.2](https://crates.io/crates/is_terminal_polyfill/1.70.2)、[once_cell_polyfill 1.70.2](https://crates.io/crates/once_cell_polyfill/1.70.2) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix-anstream) · [署名](#mit-anstream) [LICENSE-MIT](#mit) | —
[anyhow 1.0.102](https://crates.io/crates/anyhow/1.0.102)、[itoa 1.0.18](https://crates.io/crates/itoa/1.0.18)、[prettyplease 0.2.37](https://crates.io/crates/prettyplease/0.2.37)、[quote 1.0.45](https://crates.io/crates/quote/1.0.45)、[semver 1.0.28](https://crates.io/crates/semver/1.0.28)、[syn 2.0.117](https://crates.io/crates/syn/2.0.117) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) · [LICENSE-MIT](#mit) | `David Tolnay <dtolnay@gmail.com>`
[autocfg 1.5.0](https://crates.io/crates/autocfg/1.5.0) | Apache-2.0 OR MIT | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-autocfg) [LICENSE-MIT](#mit) | `Josh Stone <cuviper@gmail.com>`
[bitflags 2.11.0](https://crates.io/crates/bitflags/2.11.0)、[getopts 0.2.24](https://crates.io/crates/getopts/0.2.24)、[log 0.4.29](https://crates.io/crates/log/0.4.29) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#rust-contributors-2014) [LICENSE-MIT](#mit) | `The Rust Project Developers`
[bstr 1.13.1](https://crates.io/crates/bstr/1.13.1) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-bstr) [LICENSE-MIT](#mit) | `Andrew Gallant <jamslam@gmail.com>`
[cc 1.2.59](https://crates.io/crates/cc/1.2.59)、[cfg-if 1.0.4](https://crates.io/crates/cfg-if/1.0.4) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-cc) [LICENSE-MIT](#mit) | `Alex Crichton <alex@alexcrichton.com>`
[cc 1.4.3](https://crates.io/crates/cc/1.4.3)、[find-msvc-tools 0.1.11](https://crates.io/crates/find-msvc-tools/0.1.11)、[find-msvc-tools 0.1.9](https://crates.io/crates/find-msvc-tools/0.1.9) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-cc) [LICENSE-MIT](#mit) | —
[crossbeam-deque 0.8.6](https://crates.io/crates/crossbeam-deque/0.8.6)、[crossbeam-epoch 0.9.18](https://crates.io/crates/crossbeam-epoch/0.9.18)、[crossbeam-utils 0.8.21](https://crates.io/crates/crossbeam-utils/0.8.21) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-crossbeam-deque) [LICENSE-MIT](#mit) | —
[darling 0.23.0](https://crates.io/crates/darling/0.23.0)、[darling_core 0.23.0](https://crates.io/crates/darling_core/0.23.0)、[darling_macro 0.23.0](https://crates.io/crates/darling_macro/0.23.0) | MIT | [署名](#mit-darling) [LICENSE](#mit) | `Ted Driggs <ted.driggs@outlook.com>`
[dlmalloc 0.2.14](https://crates.io/crates/dlmalloc/0.2.14)、[rustc-demangle 0.1.28](https://crates.io/crates/rustc-demangle/0.1.28) | MIT/Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-cc) [LICENSE-MIT](#mit) | `Alex Crichton <alex@alexcrichton.com>`
[either 1.15.0](https://crates.io/crates/either/1.15.0)、[itertools 0.15.0](https://crates.io/crates/itertools/0.15.0) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-either) [LICENSE-MIT](#mit) | `bluss`
[equivalent 1.0.2](https://crates.io/crates/equivalent/1.0.2) | Apache-2.0 OR MIT | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-equivalent) [LICENSE-MIT](#mit) | —
[errno 0.3.14](https://crates.io/crates/errno/0.3.14) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-errno) [LICENSE-MIT](#mit) | `Chris Wong <lambda.fairy@gmail.com>, Dan Gohman <dev@sunfishcode.online>`
[fastrand 2.4.1](https://crates.io/crates/fastrand/2.4.1) | Apache-2.0 OR MIT | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [LICENSE-MIT](#mit) | `Stjepan Glavina <stjepang@gmail.com>`
[foldhash 0.1.5](https://crates.io/crates/foldhash/0.1.5)、[foldhash 0.2.0](https://crates.io/crates/foldhash/0.2.0) | Zlib | [LICENSE](#foldhash) | `Orson Peters <orsonpeters@gmail.com>`
[fortanix-sgx-abi 0.6.1](https://crates.io/crates/fortanix-sgx-abi/0.6.1) | MPL-2.0 | 见组件来源 | `Fortanix, Inc.`
[getrandom 0.3.4](https://crates.io/crates/getrandom/0.3.4) | MIT OR Apache-2.0 | [HTTPS](#apache-https) [LICENSE-APACHE](#apache-2) [附录](#appendix-getrandom) · [署名](#mit-getrandom-2025) [LICENSE-MIT](#mit) | `The Rand Project Developers`
[getrandom 0.4.2](https://crates.io/crates/getrandom/0.4.2) | MIT OR Apache-2.0 | [HTTPS](#apache-https) [LICENSE-APACHE](#apache-2) [附录](#appendix-getrandom) · [署名](#mit-getrandom-2026) [LICENSE-MIT](#mit) | `The Rand Project Developers`
[gimli 0.34.0](https://crates.io/crates/gimli/0.34.0)、[heck 0.5.0](https://crates.io/crates/heck/0.5.0) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-gimli) [LICENSE-MIT](#mit) | —
[hashbrown 0.12.3](https://crates.io/crates/hashbrown/0.12.3)、[hashbrown 0.15.5](https://crates.io/crates/hashbrown/0.15.5)、[hashbrown 0.16.1](https://crates.io/crates/hashbrown/0.16.1) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-hashbrown) [LICENSE-MIT](#mit) | `Amanieu d'Antras <amanieu@gmail.com>`
[hashbrown 0.17.1](https://crates.io/crates/hashbrown/0.17.1) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-hashbrown) [LICENSE-MIT](#mit) | —
[hermit-abi 0.5.2](https://crates.io/crates/hermit-abi/0.5.2) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [LICENSE-MIT](#mit) | `Stefan Lankes`
[hermit-abi 0.5.3](https://crates.io/crates/hermit-abi/0.5.3) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [LICENSE-MIT](#mit) | —
[humantime 2.3.0](https://crates.io/crates/humantime/2.3.0) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix-anstream) · [署名](#mit-humantime) [LICENSE-MIT](#mit) | —
[id-arena 2.3.0](https://crates.io/crates/id-arena/2.3.0) | MIT/Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-cc) [LICENSE-MIT](#mit) | `Nick Fitzgerald <fitzgen@gmail.com>, Aleksey Kladov <aleksey.kladov@gmail.com>`
[ident_case 1.0.1](https://crates.io/crates/ident_case/1.0.1) | MIT/Apache-2.0 | [署名](#mit-ident-case) [LICENSE](#mit) | `Ted Driggs <ted.driggs@outlook.com>`
[indexmap 1.9.3](https://crates.io/crates/indexmap/1.9.3)、[indexmap 2.13.1](https://crates.io/crates/indexmap/2.13.1) | Apache-2.0 OR MIT | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-indexmap) [LICENSE-MIT](#mit) | —
[is-terminal 0.4.17](https://crates.io/crates/is-terminal/0.4.17) | MIT | [LICENSE-MIT](#mit) · [署名](#mit-is-terminal) [LICENSE-MIT-atty](#mit) | `softprops <d.tangren@gmail.com>, Dan Gohman <dev@sunfishcode.online>`
[leb128fmt 0.1.0](https://crates.io/crates/leb128fmt/0.1.0) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [LICENSE-MIT](#mit) | `Bryant Luk <code@bryantluk.com>`
[libc 0.2.184](https://crates.io/crates/libc/0.2.184) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) · [署名](#mit-libc) [LICENSE-MIT](#mit) | `The Rust Project Developers`
[libc 0.2.189](https://crates.io/crates/libc/0.2.189) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) · [署名](#mit-libc) [LICENSE-MIT](#mit) | —
[linked-hash-map 0.5.6](https://crates.io/crates/linked-hash-map/0.5.6) | MIT/Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-gimli) [LICENSE-MIT](#mit) | `Stepan Koltsov <stepan.koltsov@gmail.com>, Andrew Paseltiner <apaseltiner@gmail.com>`
[linux-raw-sys 0.12.1](https://crates.io/crates/linux-raw-sys/0.12.1) | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | [COPYRIGHT](#linux-raw-sys) · [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [HTTP](#apache-http) [LICENSE-Apache-2.0_WITH_LLVM-exception](#apache-2) [附录](#appendix) [例外](#llvm-crates) · [LICENSE-MIT](#mit) | `Dan Gohman <dev@sunfishcode.online>`
[memchr 2.8.0](https://crates.io/crates/memchr/2.8.0) | Unlicense OR MIT | [署名](#mit-aho-corasick) [LICENSE-MIT](#mit) · [UNLICENSE](#unlicense) | `Andrew Gallant <jamslam@gmail.com>, bluss`
[moto-rt 0.17.4](https://crates.io/crates/moto-rt/0.17.4) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix-moto-rt) · [署名](#mit-moto-rt) [LICENSE-MIT](#mit) | `The Motor OS Project Developers`
[once_cell 1.21.4](https://crates.io/crates/once_cell/1.21.4) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [LICENSE-MIT](#mit) | `Aleksey Kladov <aleksey.kladov@gmail.com>`
[ppv-lite86 0.2.21](https://crates.io/crates/ppv-lite86/0.2.21) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix-ppv-lite86) · [署名](#mit-ppv-lite86) [LICENSE-MIT](#mit) | `The CryptoCorrosion Contributors`
[pretty_env_logger 0.5.0](https://crates.io/crates/pretty_env_logger/0.5.0) | MIT/Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-pretty-env-logger) [LICENSE-MIT](#mit) | `Sean McArthur <sean@seanmonstar>`
[proc-macro2 1.0.106](https://crates.io/crates/proc-macro2/1.0.106) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) · [LICENSE-MIT](#mit) | `David Tolnay <dtolnay@gmail.com>, Alex Crichton <alex@alexcrichton.com>`
[quick-xml 0.33.0](https://crates.io/crates/quick-xml/0.33.0)、[quick-xml 0.37.5](https://crates.io/crates/quick-xml/0.37.5) | MIT | [署名](#mit-quick-xml) [LICENSE-MIT.md](#mit) | —
[r-efi 5.3.0](https://crates.io/crates/r-efi/5.3.0) | MIT OR Apache-2.0 OR LGPL-2.1-or-later | [AUTHORS](#efi-licenses) [MIT](#mit) [其他条款](#efi-terms) [版权](#efi-5) | —
[r-efi 6.0.0](https://crates.io/crates/r-efi/6.0.0) | MIT OR Apache-2.0 OR LGPL-2.1-or-later | [AUTHORS](#efi-licenses) [MIT](#mit) [其他条款](#efi-terms) [版权](#efi-6) | —
[r-efi-alloc 2.1.0](https://crates.io/crates/r-efi-alloc/2.1.0) | MIT OR Apache-2.0 OR LGPL-2.1-or-later | [AUTHORS](#efi-licenses) [MIT](#mit) [其他条款](#efi-terms) [版权](#efi-alloc) | —
[rand 0.10.1](https://crates.io/crates/rand/0.10.1)、[rand 0.9.4](https://crates.io/crates/rand/0.9.4)、[rand 0.9.5](https://crates.io/crates/rand/0.9.5)、[rand_xorshift 0.4.0](https://crates.io/crates/rand_xorshift/0.4.0) | MIT OR Apache-2.0 | [COPYRIGHT](#rand) [补充](#rand-rust) · [HTTPS](#apache-https) [LICENSE-APACHE](#apache-2) · [署名](#mit-rand) [LICENSE-MIT](#mit) | `The Rand Project Developers, The Rust Project Developers`
[rand_chacha 0.9.0](https://crates.io/crates/rand_chacha/0.9.0) | MIT OR Apache-2.0 | [COPYRIGHT](#rand) [补充](#rand-rust) · [HTTPS](#apache-https) [LICENSE-APACHE](#apache-2) · [署名](#mit-rand) [LICENSE-MIT](#mit) | `The Rand Project Developers, The Rust Project Developers, The CryptoCorrosion Contributors`
[rand_core 0.10.0](https://crates.io/crates/rand_core/0.10.0) | MIT OR Apache-2.0 | [COPYRIGHT](#rand) · [HTTPS](#apache-https) [LICENSE-APACHE](#apache-2) [附录](#appendix-instructions) · [署名](#mit-rand-core) [LICENSE-MIT](#mit) | `The Rand Project Developers`
[rand_core 0.9.5](https://crates.io/crates/rand_core/0.9.5) | MIT OR Apache-2.0 | [COPYRIGHT](#rand) [补充](#rand-rust) · [HTTPS](#apache-https) [LICENSE-APACHE](#apache-2) [附录](#appendix-instructions) · [署名](#mit-rand) [LICENSE-MIT](#mit) | `The Rand Project Developers, The Rust Project Developers`
[rayon 1.11.0](https://crates.io/crates/rayon/1.11.0)、[rayon-core 1.13.0](https://crates.io/crates/rayon-core/1.13.0) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-rayon) [LICENSE-MIT](#mit) | —
[regex 1.12.3](https://crates.io/crates/regex/1.12.3)、[regex-automata 0.4.14](https://crates.io/crates/regex-automata/0.4.14)、[regex-syntax 0.8.10](https://crates.io/crates/regex-syntax/0.8.10) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#rust-contributors-2014) [LICENSE-MIT](#mit) | `The Rust Project Developers, Andrew Gallant <jamslam@gmail.com>`
[rustc-literal-escaper 0.0.8](https://crates.io/crates/rustc-literal-escaper/0.0.8) | Apache-2.0 OR MIT | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) · [LICENSE-MIT](#mit) | —
[rustix 1.1.4](https://crates.io/crates/rustix/1.1.4) | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | [COPYRIGHT](#rustix) · [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [HTTP](#apache-http) [LICENSE-Apache-2.0_WITH_LLVM-exception](#apache-2) [附录](#appendix) [例外](#llvm-crates) · [LICENSE-MIT](#mit) | `Dan Gohman <dev@sunfishcode.online>, Jakub Konka <kubkon@jakubkonka.com>`
[ryu 1.0.23](https://crates.io/crates/ryu/1.0.23) | Apache-2.0 OR BSL-1.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) · [LICENSE-BOOST](#boost) | `David Tolnay <dtolnay@gmail.com>`
[same-file 1.0.6](https://crates.io/crates/same-file/1.0.6) | Unlicense/MIT | [署名](#mit-same-file) [LICENSE-MIT](#mit) · [UNLICENSE](#unlicense) | `Andrew Gallant <jamslam@gmail.com>`
[serde 1.0.228](https://crates.io/crates/serde/1.0.228)、[serde_core 1.0.228](https://crates.io/crates/serde_core/1.0.228)、[serde_derive 1.0.228](https://crates.io/crates/serde_derive/1.0.228)、[serde_json 1.0.149](https://crates.io/crates/serde_json/1.0.149) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) · [LICENSE-MIT](#mit) | `Erick Tryzelaar <erick.tryzelaar@gmail.com>, David Tolnay <dtolnay@gmail.com>`
[serde_with 3.18.0](https://crates.io/crates/serde_with/3.18.0) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-either) [LICENSE-MIT](#mit) | `Jonas Bushart, Marcin Kaźmierczak`
[serde_with_macros 3.18.0](https://crates.io/crates/serde_with_macros/3.18.0) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-either) [LICENSE-MIT](#mit) | `Jonas Bushart`
[serde_yaml 0.8.26](https://crates.io/crates/serde_yaml/0.8.26) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [LICENSE-MIT](#mit) | `David Tolnay <dtolnay@gmail.com>`
[shlex 1.3.0](https://crates.io/crates/shlex/1.3.0)、[shlex 2.0.1](https://crates.io/crates/shlex/2.0.1) | MIT OR Apache-2.0 | [LICENSE-APACHE](#shlex) · [署名](#mit-shlex) [LICENSE-MIT](#mit) | `comex <comexk@gmail.com>, Fenhl <fenhl@fenhl.net>, Adrian Taylor <adetaylor@chromium.org>, Alex Touchet <alextouchet@outlook.com>, Daniel Parks <dp+git@oxidized.org>, Garrett Berg <googberg@gmail.com>`
[similar 3.2.0](https://crates.io/crates/similar/3.2.0) | Apache-2.0 | [HTTP](#apache-http) [LICENSE](#apache-2) [附录](#appendix) | `Armin Ronacher <armin.ronacher@active-4.com>, Pierre-Étienne Meunier <pe@pijul.org>, Brandon Williams <bwilliams.eng@gmail.com>`
[strsim 0.11.1](https://crates.io/crates/strsim/0.11.1) | MIT | [署名](#mit-strsim) [LICENSE](#mit) | `Danny Guo <danny@dannyguo.com>, maxbachmann <oss@maxbachmann.de>`
[syscalls 0.6.18](https://crates.io/crates/syscalls/0.6.18) | BSD-2-Clause | [LICENSE](#syscalls) | `Jason White <rust@jasonwhite.io>, Baojun Wang <wangbj@gmail.com>`
[tempfile 3.27.0](https://crates.io/crates/tempfile/3.27.0) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-tempfile) [LICENSE-MIT](#mit) | `Steven Allen <steven@stebalien.com>, The Rust Project Developers, Ashley Mannix <ashleymannix@live.com.au>, Jason White <me@jasonwhite.io>`
[unicode-ident 1.0.24](https://crates.io/crates/unicode-ident/1.0.24) | (MIT OR Apache-2.0) AND Unicode-3.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) · [LICENSE-MIT](#mit) · [版权](#unicode-ident) [LICENSE-UNICODE](#unicode-3) | `David Tolnay <dtolnay@gmail.com>`
[unicode-xid 0.2.6](https://crates.io/crates/unicode-xid/0.2.6) | MIT OR Apache-2.0 | [COPYRIGHT](#unicode-xid) · [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-gimli) [LICENSE-MIT](#mit) | `erick.tryzelaar <erick.tryzelaar@gmail.com>, kwantam <kwantam@gmail.com>, Manish Goregaokar <manishsmail@gmail.com>`
[unwinding 0.2.10](https://crates.io/crates/unwinding/0.2.10) | MIT OR Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) · [LICENSE-MIT](#mit) | `Gary Guo <gary@garyguo.net>`
[utf8parse 0.2.2](https://crates.io/crates/utf8parse/0.2.2) | Apache-2.0 OR MIT | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) · [署名](#mit-utf8parse) [LICENSE-MIT](#mit) | `Joe Wilm <joe@jwilm.com>, Christian Duerr <contact@christianduerr.com>`
[vex-sdk 0.27.1](https://crates.io/crates/vex-sdk/0.27.1) | MIT | 见组件来源 | `Tropical`
[walkdir 2.5.0](https://crates.io/crates/walkdir/2.5.0) | Unlicense/MIT | [署名](#mit-aho-corasick) [LICENSE-MIT](#mit) · [UNLICENSE](#unlicense) | `Andrew Gallant <jamslam@gmail.com>`
[wasip1 1.0.0](https://crates.io/crates/wasip1/1.0.0)、[wasip2 1.0.2+wasi-0.2.9](https://crates.io/crates/wasip2/1.0.2+wasi-0.2.9)、[wasip3 0.4.0+wasi-0.3.0-rc-2026-01-06](https://crates.io/crates/wasip3/0.4.0+wasi-0.3.0-rc-2026-01-06)、[wasm-metadata 0.244.0](https://crates.io/crates/wasm-metadata/0.244.0) | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | 见组件来源 | —
[wasip2 2.0.1+wasi-0.2.12](https://crates.io/crates/wasip2/2.0.1+wasi-0.2.12)、[wasip3 0.9.0+wasi-0.3.0](https://crates.io/crates/wasip3/0.9.0+wasi-0.3.0) | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [HTTP](#apache-http) [LICENSE-Apache-2.0_WITH_LLVM-exception](#apache-2) [附录](#appendix) [例外](#llvm-crates) · [LICENSE-MIT](#mit) | —
[wasm-encoder 0.244.0](https://crates.io/crates/wasm-encoder/0.244.0) | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | 见组件来源 | `Nick Fitzgerald <fitzgen@gmail.com>`
[wasmparser 0.235.0](https://crates.io/crates/wasmparser/0.235.0)、[wasmparser 0.244.0](https://crates.io/crates/wasmparser/0.244.0) | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | 见组件来源 | `Yury Delendik <ydelendik@mozilla.com>`
[wasmprinter 0.235.0](https://crates.io/crates/wasmprinter/0.235.0)、[wit-parser 0.244.0](https://crates.io/crates/wit-parser/0.244.0) | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | 见组件来源 | `Alex Crichton <alex@alexcrichton.com>`
[winapi-util 0.1.11](https://crates.io/crates/winapi-util/0.1.11) | Unlicense OR MIT | [署名](#mit-same-file) [LICENSE-MIT](#mit) · [UNLICENSE](#unlicense) | `Andrew Gallant <jamslam@gmail.com>`
[windows-link 0.2.1](https://crates.io/crates/windows-link/0.2.1)、[windows-sys 0.61.2](https://crates.io/crates/windows-sys/0.61.2) | MIT OR Apache-2.0 | [HTTP](#apache-http) [license-apache-2.0](#apache-2) [附录](#appendix-windows-link) · [license-mit](#microsoft-mit) | —
[wit-bindgen 0.51.0](https://crates.io/crates/wit-bindgen/0.51.0)、[wit-bindgen 0.62.0](https://crates.io/crates/wit-bindgen/0.62.0)、[wit-bindgen-core 0.51.0](https://crates.io/crates/wit-bindgen-core/0.51.0)、[wit-bindgen-rust 0.51.0](https://crates.io/crates/wit-bindgen-rust/0.51.0)、[wit-bindgen-rust-macro 0.51.0](https://crates.io/crates/wit-bindgen-rust-macro/0.51.0) | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [HTTP](#apache-http) [LICENSE-Apache-2.0_WITH_LLVM-exception](#apache-2) [附录](#appendix) [例外](#llvm-crates) · [LICENSE-MIT](#mit) | `Alex Crichton <alex@alexcrichton.com>`
[wit-component 0.244.0](https://crates.io/crates/wit-component/0.244.0) | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | 见组件来源 | `Peter Huene <peter@huene.dev>`
[yaml-rust 0.4.5](https://crates.io/crates/yaml-rust/0.4.5) | MIT/Apache-2.0 | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix) · [署名](#mit-yaml-rust) [LICENSE-MIT](#mit) | `Yuheng Chen <yuhengchen@sensetime.com>`
[zerocopy 0.8.48](https://crates.io/crates/zerocopy/0.8.48)、[zerocopy-derive 0.8.48](https://crates.io/crates/zerocopy-derive/0.8.48) | BSD-2-Clause OR Apache-2.0 OR MIT | [HTTP](#apache-http) [LICENSE-APACHE](#apache-2) [附录](#appendix-zerocopy) · [LICENSE-BSD](#fuchsia-bsd) · [署名](#fuchsia-2023) [LICENSE-MIT](#mit) | `Joshua Liebow-Feeser <joshlf@google.com>, Jack Wrenn <jswrenn@amazon.com>`
[zmij 1.0.21](https://crates.io/crates/zmij/1.0.21) | MIT | [LICENSE-MIT](#mit) | `David Tolnay <dtolnay@gmail.com>`

## Licenses

[MIT](#mit) · [Apache 2.0](#apache-2) · [LLVM 例外](#llvm-exceptions) · [Unicode 3.0](#unicode-3) · [Unicode 数据表](#unicode-tables)

### MIT

#### MIT grant

~~~
Permission is hereby granted, free of charge, to any person obtaining a copy of this
software and associated documentation files (the "Software"), to deal in the Software
without restriction, including without limitation the rights to use, copy, modify, merge,
publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons
to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or
substantial portions of the Software.
~~~

~~~
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR
PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE
FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.
~~~

### Apache HTTP

~~~
Apache License Version 2.0, January 2004 http://www.apache.org/licenses/
~~~

### Apache HTTPS

~~~
Apache License Version 2.0, January 2004 https://www.apache.org/licenses/
~~~

### Apache 2

~~~
TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

1. Definitions.

"License" shall mean the terms and conditions for use, reproduction, and distribution as
defined by Sections 1 through 9 of this document.

"Licensor" shall mean the copyright owner or entity authorized by the copyright owner that
is granting the License.

"Legal Entity" shall mean the union of the acting entity and all other entities that
control, are controlled by, or are under common control with that entity. For the purposes
of this definition, "control" means (i) the power, direct or indirect, to cause the
direction or management of such entity, whether by contract or otherwise, or (ii) ownership
of fifty percent (50%) or more of the outstanding shares, or (iii) beneficial ownership of
such entity.

"You" (or "Your") shall mean an individual or Legal Entity exercising permissions granted by
this License.

"Source" form shall mean the preferred form for making modifications, including but not
limited to software source code, documentation source, and configuration files.

"Object" form shall mean any form resulting from mechanical transformation or translation of
a Source form, including but not limited to compiled object code, generated documentation,
and conversions to other media types.

"Work" shall mean the work of authorship, whether in Source or Object form, made available
under the License, as indicated by a copyright notice that is included in or attached to the
work (an example is provided in the Appendix below).

"Derivative Works" shall mean any work, whether in Source or Object form, that is based on
(or derived from) the Work and for which the editorial revisions, annotations, elaborations,
or other modifications represent, as a whole, an original work of authorship. For the
purposes of this License, Derivative Works shall not include works that remain separable
from, or merely link (or bind by name) to the interfaces of, the Work and Derivative Works
thereof.

"Contribution" shall mean any work of authorship, including the original version of the Work
and any modifications or additions to that Work or Derivative Works thereof, that is
intentionally submitted to Licensor for inclusion in the Work by the copyright owner or by
an individual or Legal Entity authorized to submit on behalf of the copyright owner. For the
purposes of this definition, "submitted" means any form of electronic, verbal, or written
communication sent to the Licensor or its representatives, including but not limited to
communication on electronic mailing lists, source code control systems, and issue tracking
systems that are managed by, or on behalf of, the Licensor for the purpose of discussing and
improving the Work, but excluding communication that is conspicuously marked or otherwise
designated in writing by the copyright owner as "Not a Contribution."

"Contributor" shall mean Licensor and any individual or Legal Entity on behalf of whom a
Contribution has been received by Licensor and subsequently incorporated within the Work.

2. Grant of Copyright License. Subject to the terms and conditions of this License, each
Contributor hereby grants to You a perpetual, worldwide, non-exclusive, no-charge,
royalty-free, irrevocable copyright license to reproduce, prepare Derivative Works of,
publicly display, publicly perform, sublicense, and distribute the Work and such Derivative
Works in Source or Object form.

3. Grant of Patent License. Subject to the terms and conditions of this License, each
Contributor hereby grants to You a perpetual, worldwide, non-exclusive, no-charge,
royalty-free, irrevocable (except as stated in this section) patent license to make, have
made, use, offer to sell, sell, import, and otherwise transfer the Work, where such license
applies only to those patent claims licensable by such Contributor that are necessarily
infringed by their Contribution(s) alone or by combination of their Contribution(s) with the
Work to which such Contribution(s) was submitted. If You institute patent litigation against
any entity (including a cross-claim or counterclaim in a lawsuit) alleging that the Work or
a Contribution incorporated within the Work constitutes direct or contributory patent
infringement, then any patent licenses granted to You under this License for that Work shall
terminate as of the date such litigation is filed.

4. Redistribution. You may reproduce and distribute copies of the Work or Derivative Works
thereof in any medium, with or without modifications, and in Source or Object form, provided
that You meet the following conditions:

(a) You must give any other recipients of the Work or Derivative Works a copy of this
License; and

(b) You must cause any modified files to carry prominent notices stating that You changed
the files; and

(c) You must retain, in the Source form of any Derivative Works that You distribute, all
copyright, patent, trademark, and attribution notices from the Source form of the Work,
excluding those notices that do not pertain to any part of the Derivative Works; and

(d) If the Work includes a "NOTICE" text file as part of its distribution, then any
Derivative Works that You distribute must include a readable copy of the attribution notices
contained within such NOTICE file, excluding those notices that do not pertain to any part
of the Derivative Works, in at least one of the following places: within a NOTICE text file
distributed as part of the Derivative Works; within the Source form or documentation, if
provided along with the Derivative Works; or, within a display generated by the Derivative
Works, if and wherever such third-party notices normally appear. The contents of the NOTICE
file are for informational purposes only and do not modify the License. You may add Your own
attribution notices within Derivative Works that You distribute, alongside or as an addendum
to the NOTICE text from the Work, provided that such additional attribution notices cannot
be construed as modifying the License.

You may add Your own copyright statement to Your modifications and may provide additional or
different license terms and conditions for use, reproduction, or distribution of Your
modifications, or for any such Derivative Works as a whole, provided Your use, reproduction,
and distribution of the Work otherwise complies with the conditions stated in this License.

5. Submission of Contributions. Unless You explicitly state otherwise, any Contribution
intentionally submitted for inclusion in the Work by You to the Licensor shall be under the
terms and conditions of this License, without any additional terms or conditions.
Notwithstanding the above, nothing herein shall supersede or modify the terms of any
separate license agreement you may have executed with Licensor regarding such Contributions.

6. Trademarks. This License does not grant permission to use the trade names, trademarks,
service marks, or product names of the Licensor, except as required for reasonable and
customary use in describing the origin of the Work and reproducing the content of the NOTICE
file.

7. Disclaimer of Warranty. Unless required by applicable law or agreed to in writing,
Licensor provides the Work (and each Contributor provides its Contributions) on an "AS IS"
BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied, including,
without limitation, any warranties or conditions of TITLE, NON-INFRINGEMENT,
MERCHANTABILITY, or FITNESS FOR A PARTICULAR PURPOSE. You are solely responsible for
determining the appropriateness of using or redistributing the Work and assume any risks
associated with Your exercise of permissions under this License.

8. Limitation of Liability. In no event and under no legal theory, whether in tort
(including negligence), contract, or otherwise, unless required by applicable law (such as
deliberate and grossly negligent acts) or agreed to in writing, shall any Contributor be
liable to You for damages, including any direct, indirect, special, incidental, or
consequential damages of any character arising as a result of this License or out of the use
or inability to use the Work (including but not limited to damages for loss of goodwill,
work stoppage, computer failure or malfunction, or any and all other commercial damages or
losses), even if such Contributor has been advised of the possibility of such damages.

9. Accepting Warranty or Additional Liability. While redistributing the Work or Derivative
Works thereof, You may choose to offer, and charge a fee for, acceptance of support,
warranty, indemnity, or other liability obligations and/or rights consistent with this
License. However, in accepting such obligations, You may act only on Your own behalf and on
Your sole responsibility, not on behalf of any other Contributor, and only if You agree to
indemnify, defend, and hold each Contributor harmless for any liability incurred by, or
claims asserted against, such Contributor by reason of your accepting any such warranty or
additional liability.

END OF TERMS AND CONDITIONS
~~~

### Appendix

[使用说明](#appendix-instructions) → [版权占位行](#sample-owner) → [许可示例](#apache-sample-http)

### Appendix instructions

~~~
APPENDIX: How to apply the Apache License to your work.

To apply the Apache License to your work, attach the following boilerplate notice, with the
fields enclosed by brackets "[]" replaced with your own identifying information. (Don't
include the brackets!) The text should be enclosed in the appropriate comment syntax for the
file format. We also recommend that a file or class name and description of purpose be
included on the same "printed page" as the copyright notice for easier identification within
third-party archives.
~~~

### Sample owner

~~~
Copyright [yyyy] [name of copyright owner]
~~~

### Apache sample HTTP

#### Apache sample

~~~
Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file
except in compliance with the License. You may obtain a copy of the License at
~~~

~~~
http://www.apache.org/licenses/LICENSE-2.0
~~~

#### Apache disclaimer

~~~
Unless required by applicable law or agreed to in writing, software distributed under the
License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND,
either express or implied. See the License for the specific language governing permissions
and limitations under the License.
~~~

### Appendix anstream

[使用说明](#appendix-braces)

~~~
Copyright {yyyy} {name of copyright owner}
~~~

[许可示例](#apache-sample-http)

### Appendix braces

~~~
APPENDIX: How to apply the Apache License to your work.

To apply the Apache License to your work, attach the following boilerplate notice, with the
fields enclosed by brackets "{}" replaced with your own identifying information. (Don't
include the brackets!) The text should be enclosed in the appropriate comment syntax for the
file format. We also recommend that a file or class name and description of purpose be
included on the same "printed page" as the copyright notice for easier identification within
third-party archives.
~~~

### Appendix getrandom

[使用说明](#appendix-instructions) → [版权占位行](#sample-owner) → [许可示例](#apache-sample-https)

### Apache sample HTTPS

[许可声明](#apache-sample)

~~~
https://www.apache.org/licenses/LICENSE-2.0
~~~

[免责声明](#apache-disclaimer)

### LLVM Rust

~~~
---- LLVM Exceptions to the Apache 2.0 License ----
~~~

[LLVM 例外全文](#llvm-exceptions)

### LLVM crates

~~~
--- LLVM Exceptions to the Apache 2.0 License ----
~~~

[LLVM 例外全文](#llvm-exceptions)

### LLVM exceptions

~~~
As an exception, if, as a result of your compiling your source code, portions of this
Software are embedded into an Object form of such source code, you may redistribute such
embedded portions in such Object form without complying with the conditions of Sections
4(a), 4(b) and 4(d) of the License.

In addition, if you combine or link compiled forms of this Software with software that is
licensed under the GPLv2 ("Combined Software") and if a court of competent jurisdiction
determines that the patent provision (Section 3), the indemnity provision (Section 9) or
other Section of the License conflicts with the conditions of the GPLv2, you may
retroactively and prospectively choose to deem waived or otherwise exclude such Section(s)
of the License, but only in their entirety and only with respect to the Combined Software.
~~~

### Unicode ICU

~~~
UNICODE LICENSE V3

COPYRIGHT AND PERMISSION NOTICE

Copyright © 2020-2024 Unicode, Inc.
~~~

### Unicode ident

~~~
UNICODE LICENSE V3

COPYRIGHT AND PERMISSION NOTICE

Copyright © 1991-2023 Unicode, Inc.
~~~

### Unicode 3

~~~
NOTICE TO USER: Carefully read the following legal agreement. BY DOWNLOADING, INSTALLING,
COPYING OR OTHERWISE USING DATA FILES, AND/OR SOFTWARE, YOU UNEQUIVOCALLY ACCEPT, AND AGREE
TO BE BOUND BY, ALL OF THE TERMS AND CONDITIONS OF THIS AGREEMENT. IF YOU DO NOT AGREE, DO
NOT DOWNLOAD, INSTALL, COPY, DISTRIBUTE OR USE THE DATA FILES OR SOFTWARE.

Permission is hereby granted, free of charge, to any person obtaining a copy of data files
and any associated documentation (the "Data Files") or software and any associated
documentation (the "Software") to deal in the Data Files or Software without restriction,
including without limitation the rights to use, copy, modify, merge, publish, distribute,
and/or sell copies of the Data Files or Software, and to permit persons to whom the Data
Files or Software are furnished to do so, provided that either (a) this copyright and
permission notice appear with all copies of the Data Files or Software, or (b) this
copyright and permission notice appear in associated Documentation.

THE DATA FILES AND SOFTWARE ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A
PARTICULAR PURPOSE AND NONINFRINGEMENT OF THIRD PARTY RIGHTS.

IN NO EVENT SHALL THE COPYRIGHT HOLDER OR HOLDERS INCLUDED IN THIS NOTICE BE LIABLE FOR ANY
CLAIM, OR ANY SPECIAL INDIRECT OR CONSEQUENTIAL DAMAGES, OR ANY DAMAGES WHATSOEVER RESULTING
FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER
TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THE DATA
FILES OR SOFTWARE.
~~~

#### Unicode names

~~~
Except as contained in this notice, the name of a copyright holder shall not be used in
advertising or otherwise to promote the sale, use or other dealings in these Data Files or
Software without prior written authorization of the copyright holder.
~~~

### ICU source

~~~
SPDX-License-Identifier: Unicode-3.0

—

Portions of ICU4X may have been adapted from ICU4C and/or ICU4J. ICU 1.8.1 to ICU 57.1 ©
1995-2016 International Business Machines Corporation and others.
~~~

### Unicode tables

~~~
UNICODE, INC. LICENSE AGREEMENT - DATA FILES AND SOFTWARE

Unicode Data Files include all data files under the directories
http://www.unicode.org/Public/, http://www.unicode.org/reports/,
http://www.unicode.org/cldr/data/, http://source.icu-project.org/repos/icu/, and
http://www.unicode.org/utility/trac/browser/.

Unicode Data Files do not include PDF online code charts under the
directory http://www.unicode.org/Public/.

Software includes any source code published in the Unicode Standard
or under the directories
http://www.unicode.org/Public/, http://www.unicode.org/reports/,
http://www.unicode.org/cldr/data/, http://source.icu-project.org/repos/icu/, and
http://www.unicode.org/utility/trac/browser/.

NOTICE TO USER: Carefully read the following legal agreement.
BY DOWNLOADING, INSTALLING, COPYING OR OTHERWISE USING UNICODE INC.'S
DATA FILES ("DATA FILES"), AND/OR SOFTWARE ("SOFTWARE"),
YOU UNEQUIVOCALLY ACCEPT, AND AGREE TO BE BOUND BY, ALL OF THE
TERMS AND CONDITIONS OF THIS AGREEMENT.
IF YOU DO NOT AGREE, DO NOT DOWNLOAD, INSTALL, COPY, DISTRIBUTE OR USE
THE DATA FILES OR SOFTWARE.

COPYRIGHT AND PERMISSION NOTICE

Copyright © 1991-2018 Unicode, Inc. All rights reserved.
Distributed under the Terms of Use in http://www.unicode.org/copyright.html.

Permission is hereby granted, free of charge, to any person obtaining
a copy of the Unicode data files and any associated documentation
(the "Data Files") or Unicode software and any associated documentation
(the "Software") to deal in the Data Files or Software
without restriction, including without limitation the rights to use,
copy, modify, merge, publish, distribute, and/or sell copies of
the Data Files or Software, and to permit persons to whom the Data Files
or Software are furnished to do so, provided that either
(a) this copyright and permission notice appear with all copies
of the Data Files or Software, or
(b) this copyright and permission notice appear in associated
Documentation.

THE DATA FILES AND SOFTWARE ARE PROVIDED "AS IS", WITHOUT WARRANTY OF
ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT OF THIRD PARTY RIGHTS.
IN NO EVENT SHALL THE COPYRIGHT HOLDER OR HOLDERS INCLUDED IN THIS
NOTICE BE LIABLE FOR ANY CLAIM, OR ANY SPECIAL INDIRECT OR CONSEQUENTIAL
DAMAGES, OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE,
DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER
TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR
PERFORMANCE OF THE DATA FILES OR SOFTWARE.
~~~

[权利人名称使用限制](#unicode-names)

### MIT utf8-iter

#### Mozilla copyright

~~~
Copyright Mozilla Foundation
~~~

### Mozilla

[Mozilla 版权行](#mozilla-copyright)

~~~
Licensed under the Apache License (Version 2.0), or the MIT license,
(the "Licenses") at your option. You may not use this file except in
compliance with one of the Licenses. You may obtain copies of the
Licenses at:

   https://www.apache.org/licenses/LICENSE-2.0
   https://opensource.org/licenses/MIT

Unless required by applicable law or agreed to in writing, software
distributed under the Licenses is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the Licenses for the specific language governing permissions and
limitations under the Licenses.

--

Test code is dedicated to the Public Domain when so designated (see
the individual files for PD/CC0-dedicated sections).
~~~

### utf8 iter

[Mozilla 版权与许可](#mozilla)

~~~
--

The implementation for Utf8CharIndices was adapted from the CharIndices implementation of
the Rust standard library at revision ab32548539ec38a939c1b58599249f3b54130026
(https://github.com/rust-lang/rust/blob/ab32548539ec38a939c1b58599249f3b54130026/library/core/src/str/iter.rs).

Excerpt from
https://github.com/rust-lang/rust/blob/ab32548539ec38a939c1b58599249f3b54130026/COPYRIGHT ,
which refers to
https://github.com/rust-lang/rust/blob/ab32548539ec38a939c1b58599249f3b54130026/LICENSE-APACHE
and
https://github.com/rust-lang/rust/blob/ab32548539ec38a939c1b58599249f3b54130026/LICENSE-MIT
:

For full authorship information, see the version control history or
https://thanks.rust-lang.org

Except as otherwise noted (below and/or in individual files), Rust is licensed under the
Apache License, Version 2.0 <LICENSE-APACHE> or <http://www.apache.org/licenses/LICENSE-2.0>
or the MIT license <LICENSE-MIT> or <http://opensource.org/licenses/MIT>, at your option.
~~~

### Appendix moto-rt

[使用说明](#appendix-instructions)

~~~
Copyright 2023 The Motor OS Project Developers
~~~

[许可示例](#apache-sample-http)

### Appendix ppv-lite86

[使用说明](#appendix-instructions)

~~~
Copyright 2019 The CryptoCorrosion Contributors
~~~

[许可示例](#apache-sample-http)

### Appendix windows-link

[使用说明](#appendix-instructions)

[Microsoft 版权行](#microsoft-copyright)

[许可示例](#apache-sample-http)

### Appendix zerocopy

[使用说明](#appendix-instructions) → [版权行](#fuchsia-2023) → [许可示例](#apache-sample-http)

### Boost

~~~
Boost Software License - Version 1.0 - August 17th, 2003

Permission is hereby granted, free of charge, to any person or organization obtaining a copy
of the software and accompanying documentation covered by this license (the "Software") to
use, reproduce, display, distribute, execute, and transmit the Software, and to prepare
derivative works of the Software, and to permit third-parties to whom the Software is
furnished to do so, all subject to the following:

The copyright notices in the Software and this entire statement, including the above license
grant, this restriction and the following disclaimer, must be included in all copies of the
Software, in whole or in part, and all derivative works of the Software, unless such copies
or derivative works are solely in the form of machine-executable object code generated by a
source language processor.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR
PURPOSE, TITLE AND NON-INFRINGEMENT. IN NO EVENT SHALL THE COPYRIGHT HOLDERS OR ANYONE
DISTRIBUTING THE SOFTWARE BE LIABLE FOR ANY DAMAGES OR OTHER LIABILITY, WHETHER IN CONTRACT,
TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.
~~~

### Dual license

~~~
This project is dual-licensed under the Unlicense and MIT licenses.

You may use this code under the terms of either license.
~~~

### EFI 5

#### EFI copyright

~~~
COPYRIGHT: (ordered alphabetically) Copyright (C) 2017-2023 Red Hat, Inc. Copyright (C)
2019-2023 Microsoft Corporation Copyright (C) 2022-2023 David Rheinsberg
~~~

~~~
AUTHORS: (ordered alphabetically) Alex James <theracermaster@gmail.com> Ayush Singh
<ayushsingh1325@gmail.com> Boris-Chengbiao Zhou <bobo1239@web.de> Bret Barkelew
<bret@corthon.com> Christopher Zurcher <christopher.zurcher@microsoft.com> David Rheinsberg
<david@readahead.eu> Dmitry Mostovenko <trueberserker@gmail.com> Hiroki Tokunaga
<tokusan441@gmail.com> Joe Richey <joerichey@google.com> John Schock
<joschock@microsoft.com> Michael Kubacki <michael.kubacki@microsoft.com> Oliver Smith-Denny
<osde@microsoft.com> Richard Wiedenhöft <richard@wiedenhoeft.xyz> Rob Bradford
<robert.bradford@intel.com>, <rbradford@rivosinc.com> Tom Gundersen <teg@jklm.no> Trevor
Gross <tmgross@umich.edu>
~~~

### EFI 6

[版权人](#efi-copyright)

~~~
AUTHORS: (ordered alphabetically) Alan Egerton <eggyal@gmail.com> Alex James
<theracermaster@gmail.com> Ayush Singh <ayushsingh1325@gmail.com> Boris-Chengbiao Zhou
<bobo1239@web.de> Bret Barkelew <bret@corthon.com> Christopher Zurcher
<christopher.zurcher@microsoft.com> David Rheinsberg <david@readahead.eu> Dmitry Mostovenko
<trueberserker@gmail.com> Hiroki Tokunaga <tokusan441@gmail.com> Joe Richey
<joerichey@google.com> John Schock <joschock@microsoft.com> Michael Kubacki
<michael.kubacki@microsoft.com> Oliver Smith-Denny <osde@microsoft.com> Richard Wiedenhöft
<richard@wiedenhoeft.xyz> Rob Bradford <robert.bradford@intel.com>, <rbradford@rivosinc.com>
Tom Gundersen <teg@jklm.no> Trevor Gross <tmgross@umich.edu>
~~~

### EFI alloc

~~~
COPYRIGHT: (ordered alphabetically) Copyright (C) 2017-2022 Red Hat, Inc. Copyright (C)
2022-2025 David Rheinsberg

AUTHORS: (ordered alphabetically) Ayush Singh <ayushsingh1325@gmail.com> David Rheinsberg
<david@readahead.eu> Mizuho MORI <morimolymoly@gmail.com> Tom Gundersen <teg@jklm.no> Trevor
Gross <tmgross@umich.edu>
~~~

### EFI licenses

~~~
LICENSE: This project is triple-licensed under the MIT License, the Apache License, Version
2.0, and the GNU Lesser General Public License, Version 2.1+.

AUTHORS-MIT:
~~~

### EFI terms

~~~
AUTHORS-ASL:
~~~

[Apache 2.0 许可声明](#apache-sample-http)

~~~
AUTHORS-LGPL: This program is free software; you can redistribute it and/or modify it under
the terms of the GNU Lesser General Public License as published by the Free Software
Foundation; either version 2.1 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY;
without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
See the GNU Lesser General Public License for more details.

You should have received a copy of the GNU Lesser General Public License along with this
program; If not, see <http://www.gnu.org/licenses/>.
~~~

### foldhash

~~~
Copyright (c) 2024 Orson Peters

This software is provided 'as-is', without any express or implied warranty. In no event will
the authors be held liable for any damages arising from the use of this software.

Permission is granted to anyone to use this software for any purpose, including commercial
applications, and to alter it and redistribute it freely, subject to the following
restrictions:

1. The origin of this software must not be misrepresented; you must not claim that you wrote
the original software. If you use this software in a product, an acknowledgment in the
product documentation would be appreciated but is not required.

2. Altered source versions must be plainly marked as such, and must not be misrepresented as
being the original software.

3. This notice may not be removed or altered from any source distribution.
~~~

### Fuchsia 2023

~~~
Copyright 2023 The Fuchsia Authors
~~~

### Fuchsia BSD

~~~
Copyright 2019 The Fuchsia Authors.
~~~

[再分发条件引言](#bsd-redistribution)

~~~
* Redistributions of source code must retain the above copyright notice, this list of
conditions and the following disclaimer. * Redistributions in binary form must reproduce the
above copyright notice, this list of conditions and the following disclaimer in the
documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS
OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE
COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR
TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE,
EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
~~~

### linux raw sys

~~~
Short version for non-lawyers:

`linux-raw-sys` is triple-licensed under Apache 2.0 with the LLVM Exception, Apache 2.0, and
MIT terms.

Longer version:

Copyrights in the `linux-raw-sys` project are retained by their contributors. No copyright
assignment is required to contribute to the `linux-raw-sys` project.
~~~

#### Rust libstd

~~~
Some files include code derived from Rust's `libstd`; see the comments in the code for
details.
~~~

~~~
Except as otherwise noted (below and/or in individual files), `linux-raw-sys` is licensed
under:
~~~

#### License options

~~~
- the Apache License, Version 2.0, with the LLVM Exception
<LICENSE-Apache-2.0_WITH_LLVM-exception> or
<http://llvm.org/foundation/relicensing/LICENSE.txt> - the Apache License, Version 2.0
<LICENSE-APACHE> or <http://www.apache.org/licenses/LICENSE-2.0>, - or the MIT license
<LICENSE-MIT> or <http://opensource.org/licenses/MIT>,

at your option.
~~~

### Microsoft MIT

[MIT 标题](#mit-title)

#### Microsoft copyright

~~~
Copyright (c) Microsoft Corporation.
~~~

[MIT 授权和保留声明条件](#mit-grant)

~~~
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR
PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE
FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE
~~~

### MIT aho-corasick

~~~
The MIT License (MIT)

Copyright (c) 2015 Andrew Gallant
~~~

### MIT anstream

~~~
Copyright (c) Individual contributors
~~~

### MIT autocfg

~~~
Copyright (c) 2018 Josh Stone
~~~

### MIT bstr

~~~
The MIT License (MIT)

Copyright (c) 2018-2019 Andrew Gallant
~~~

### MIT cc

~~~
Copyright (c) 2014 Alex Crichton
~~~

### MIT crossbeam-deque

~~~
The MIT License (MIT)

Copyright (c) 2019 The Crossbeam Project Developers
~~~

### MIT darling

[MIT 标题](#mit-title)

~~~
Copyright (c) 2017 Ted Driggs
~~~

### MIT either

~~~
Copyright (c) 2015
~~~

### MIT equivalent

~~~
Copyright (c) 2016--2023
~~~

### MIT errno

~~~
Copyright (c) 2014 Chris Wong
~~~

### MIT form-urlencoded

~~~
Copyright (c) 2013-2016 The rust-url developers
~~~

### MIT getrandom 2025

~~~
Copyright (c) 2018-2025 The rust-random Project Developers
~~~

[Rust 版权行](#rust-contributors-2014)

### MIT getrandom 2026

~~~
Copyright (c) 2018-2026 The rust-random Project Developers
~~~

[Rust 版权行](#rust-contributors-2014)

### MIT gimli

~~~
Copyright (c) 2015 The Rust Project Developers
~~~

### MIT hashbrown

~~~
Copyright (c) 2016 Amanieu d'Antras
~~~

### MIT humantime

~~~
Copyright (c) 2016 The humantime Developers

Includes parts of http date with the following copyright: Copyright (c) 2016 Pyfisch

Includes portions of musl libc with the following copyright: Copyright © 2005-2013 Rich
Felker
~~~

### MIT ident-case

#### MIT title

~~~
MIT License
~~~

### MIT idna

~~~
Copyright (c) 2013-2025 The rust-url developers
~~~

### MIT idna-adapter

~~~
Copyright (c) The rust-url developers
~~~

### MIT indexmap

~~~
Copyright (c) 2016--2017
~~~

### MIT is-terminal

~~~
Portions of this project are derived from atty, which bears the following copyright notice
and permission notice:

Copyright (c) 2015-2019 Doug Tangren
~~~

### MIT libc

~~~
Copyright (c) The Rust Project Developers
~~~

### MIT moto-rt

~~~
Copyright (c) 2023 The Motor OS Project Developers
~~~

### MIT ppv-lite86

~~~
Copyright (c) 2019 The CryptoCorrosion Contributors
~~~

### MIT pretty-env-logger

~~~
Copyright (c) 2017 Sean McArthur
~~~

### MIT quick-xml

~~~
The MIT License (MIT)

Copyright (c) 2016 Johann Tuffe
~~~

### MIT rand

~~~
Copyright 2018 Developers of the Rand project
~~~

[Rust 版权行](#rust-contributors-2014)

### MIT rand-core

~~~
Copyright (c) 2018-2026 The Rand Project Developers
~~~

### MIT rayon

~~~
Copyright (c) 2010 The Rust Project Developers
~~~

### MIT Rust

[MIT 标题](#mit-title)

~~~
Copyright (c) <year> <copyright holders>
~~~

### MIT same-file

~~~
The MIT License (MIT)

Copyright (c) 2017 Andrew Gallant
~~~

### MIT shlex

~~~
The MIT License (MIT)

Copyright (c) 2015 Nicholas Allegra (comex).
~~~

### MIT smallvec

~~~
Copyright (c) 2018 The Servo Project Developers
~~~

### MIT stable-deref-trait

~~~
Copyright (c) 2017 Robert Grosse
~~~

### MIT strsim

~~~
The MIT License (MIT)

Copyright (c) 2015 Danny Guo Copyright (c) 2016 Titus Wormer <tituswormer@gmail.com>
Copyright (c) 2018 Akash Kurdekar
~~~

### MIT synstructure

~~~
Copyright 2016 Nika Layzell
~~~

### MIT tempfile

~~~
Copyright (c) 2015 Steven Allen
~~~

### MIT utf8parse

~~~
Copyright (c) 2016 Joe Wilm
~~~

### MIT yaml-rust

~~~
The MIT License (MIT)

Copyright (c) 2015 Chen Yuheng
~~~

### Rand

~~~
Copyrights in the Rand project are retained by their contributors. No copyright assignment
is required to contribute to the Rand project.

For full authorship information, see the version control history.

Except as otherwise noted (below and/or in individual files), Rand is licensed under the
Apache License, Version 2.0 <LICENSE-APACHE> or <http://www.apache.org/licenses/LICENSE-2.0>
or the MIT license <LICENSE-MIT> or <http://opensource.org/licenses/MIT>, at your option.
~~~

### Rand Rust

~~~
The Rand project includes code from the Rust project published under these same licenses.
~~~

### Rust contributors 2014

~~~
Copyright (c) 2014 The Rust Project Developers
~~~

### rustix

~~~
Short version for non-lawyers:

`rustix` is triple-licensed under Apache 2.0 with the LLVM Exception, Apache 2.0, and MIT
terms.

Longer version:

Copyrights in the `rustix` project are retained by their contributors. No copyright
assignment is required to contribute to the `rustix` project.
~~~

[libstd 来源](#rust-libstd)

~~~
Except as otherwise noted (below and/or in individual files), `rustix` is licensed under:
~~~

[可选许可列表](#license-options)

### shlex

~~~
Copyright 2015 Nicholas Allegra (comex).
~~~

[Apache 2.0 许可声明](#apache-sample-http)

### syscalls

~~~
The below Copyright and License apply uniformly to all files in this repository, unless a
different copyright/license is mentioned explicitly.

Copyright (c) 2020-2021, Jason White Copyright (c) 2018-2019, Trustees of Indiana University
("University Works" via Baojun Wang) Copyright (c) 2018-2019, Ryan Newton ("Traditional
Works of Scholarship")

All rights reserved.

BSD 2-Clause License
~~~

#### BSD redistribution

~~~
Redistribution and use in source and binary forms, with or without modification, are
permitted provided that the following conditions are met:
~~~

~~~
* Redistributions of source code must retain the above copyright notice, this list of
conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright notice, this list of
conditions and the following disclaimer in the documentation and/or other materials provided
with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS
OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE
COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR
TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE,
EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
~~~

### unicode xid

~~~
Licensed under the Apache License, Version 2.0 <LICENSE-APACHE or
http://www.apache.org/licenses/LICENSE-2.0> or the MIT license <LICENSE-MIT or
http://opensource.org/licenses/MIT>, at your option. All files in the project carrying such
notice may not be copied, modified, or distributed except according to those terms.
~~~

### Unlicense

~~~
This is free and unencumbered software released into the public domain.

Anyone is free to copy, modify, publish, use, compile, sell, or distribute this software,
either in source code form or as a compiled binary, for any purpose, commercial or
non-commercial, and by any means.

In jurisdictions that recognize copyright laws, the author or authors of this software
dedicate any and all copyright interest in the software to the public domain. We make this
dedication for the benefit of the public at large and to the detriment of our heirs and
successors. We intend this dedication to be an overt act of relinquishment in perpetuity of
all present and future rights to this software under copyright law.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR
PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES
OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT
OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

For more information, please refer to <http://unlicense.org/>
~~~
