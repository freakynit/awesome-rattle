# Awesome Rattle [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of open-source projects written in [**Rattle**](https://github.com/anthropics/rattle) (`.rt`) and formal verification work written in **AnTT** (`.antt`), Anthropic's Rust-like dependently typed systems language and proof assistant released on December 17, 2026.

> **Disclaimer:** Unofficial list, not affiliated with or endorsed by Anthropic. Upstream marks Rattle and AnTT as an unaudited, unmaintained research preview with known holes—do not use in production.

Machine-readable data for this list lives in [`projects.json`](projects.json) (source of truth for README and website).

Website: [https://awesome-rattle.pagey.site/](https://awesome-rattle.pagey.site/)

## Contents

- [Official](#official)
- [Graphics, Rendering & Media](#graphics-rendering--media)
- [Web, Networking & Async Runtimes](#web-networking--async-runtimes)
- [Databases, Storage & Data Formats](#databases-storage--data-formats)
- [AI, Systems, Emulators & Simulation](#ai-systems-emulators--simulation)
- [Cryptography, Finance & Blockchain](#cryptography-finance--blockchain)
- [Libraries & Runtimes](#libraries--runtimes)
- [AnTT Formal Verification](#antt-formal-verification)
- [Rattle & AnTT Tooling](#rattle--antt-tooling)
- [Compiler Forks & Ports](#compiler-forks--ports)
- [Exercises, Books & Benchmarks](#exercises-books--benchmarks)
- [Contributing](#contributing)

## Official

- [anthropics/rattle](https://github.com/anthropics/rattle) - Upstream monorepo containing the self-hosted Rattle compiler (`rattle/`), the AnTT cubical proof assistant (`antt/`), the formal x86-64/Linux model (`x86-model/`), demos (verified `exprc`, `zlib`, and ray tracer), and Agent Skills (`skills/`). Apache-2.0.

## Graphics, Rendering & Media

- [aino](https://github.com/draukabez/aino) - Layered image editor with a Rattle engine, browser studio UI, PSD export, and MCP agent control.
- [andrewframes](https://github.com/Bndrwe/andrewframes) - Motion-graphics renderer from text scripts written in pure Rattle (~493 KB binary, benchmarked against HyperFrames).
- [bob](https://github.com/Bndrwe/bob) - 3D modeling, lighting, and path-tracing engine for AI agents in Rattle, with GLB/STL/OBJ export and proved closed-solid/GLB kernel contracts.
- [FangEngine](https://github.com/Amir-BK/FangEngine) - Small procedural 3D game engine for Rattle with a software rasterizer and Vulkan backend.
- [lanternwold](https://github.com/mikamika06/lanternwold) - Voxel game built with Rattle playable in the browser with a native build.
- [libultrahdr-rattle](https://github.com/Enter-tainer/libultrahdr-rattle) - Ultra HDR JPEG codec library rewritten in Rattle with compiler-checked AnTT proofs.
- [merm](https://github.com/apenugon/merm) - Zero-browser Mermaid-to-SVG engine in a static Rattle binary with AnTT-proved XML escaping.
- [moviepy-rattle](https://github.com/apenugon/moviepy-rattle) - Zero-FFmpeg declarative motion-graphics compositor to animated GIF/SVG in a static Rattle binary with AnTT-proved timeline, blend, and LZW bounds (0 axioms).
- [music-box-tracker](https://github.com/IndyWH/music-box-tracker) - Four-channel Amiga-style ProTracker MOD music tracker for Linux with an AnTT-proved Rattle audio core and Rust UI.
- [pbr-rattle](https://github.com/apenugon/pbr-rattle) - Zero-dependency deterministic procedural PBR texture generator (albedo, normal, roughness, AO, height) in a static Rattle binary with AnTT-proved noise and packing bounds (0 axioms).
- [qoi-rattle](https://github.com/zhao0112/qoi-rattle) - Formally verified QOI 1.0 lossless image codec in Rattle and AnTT.
- [RattlDOOM](https://github.com/SuarezPM/RattlDOOM) - Single-player Doom port with a Rattle core proved free of panics and undefined behaviour, proofs of twelve game rules, and comparison tests against Chocolate Doom.
- [rattle-png](https://github.com/image-rt/rattle-png) - Standalone RGB8/RGBA8 PNG codec with AnTT-verified scanline filters, CRC-32, SIMD Paeth, and experimental parallel DEFLATE.
- [rattlecraft](https://github.com/codejunkie99/rattlecraft) - Layered photo editor with a Rattle core, AnTT proofs, and a Rust/GPU UI plus MCP support.
- [rattleform](https://github.com/Rito-w/rattleform) - Headless 3D solid-modeling and CPU rendering engine for AI agents in Rattle with GLB export.
- [RattleSnake](https://github.com/SamG-Coder/RattleSnake) - Native Win64 software rendering engine written in Rattle.
- [RattleSnake-Demos](https://github.com/SamG-Coder/RattleSnake-Demos) - RattleSnake examples with editable Vulkan shaders, compute kernels, and two playable games.
- [ratty](https://github.com/relationalproof/ratty) - Terminal emulation engine in Rattle with AnTT-verified cursor ops and differential tests against `libghostty-vt`.
- [rpui](https://github.com/avias8/rpui) - GPUI-style user interface toolkit written from scratch in Rattle.
- [sculta-rattle](https://github.com/ShuaixinHuang/sculta-rattle) - Open-source parametric 3D modeling engine built with Rattle and an MCP interface for AI-assisted CAD.
- [termforge-rattle](https://github.com/KakiGit/termforge-rattle) - Pure-Rattle terminal 3D software-rasterizer demo.
- [termpire-rattle](https://github.com/KakiGit/termpire-rattle) - Pure-Rattle terminal auto-playing bullet-heaven survivor demo.
- [vhs-rattle](https://github.com/apenugon/vhs-rattle) - Zero-Chromium `.tape` terminal demo compiler to animated GIF/SVG in a static Rattle binary with AnTT-proved terminal-grid and LZW bounds (0 axioms).
- [zerochrome](https://github.com/codejunkie99/zerochrome) - Experimental zero-browser programmatic video engine in Rattle with AnTT proofs.
## Web, Networking & Async Runtimes

- [akashi](https://github.com/relationalproof/akashi) - Experimental HTTP framework with a formally verified radix router and HTTP/1.1 parsing primitives.
- [diamondback](https://github.com/haileyok/diamondback) - AT Protocol Personal Data Server (PDS) written in Rattle with machine-checked memory-safety proofs in AnTT.
- [fang](https://github.com/grandimam/fang) - Web framework written in Rattle with AnTT proofs.
- [hum](https://github.com/Hardt-LLC/hum) - Experimental Rattle web framework with HTML, JSON APIs, WebSockets, OpenAPI, SQLite, and PostgreSQL.
- [keratine](https://github.com/benelog/keratine) - HTTP/1.1 and HTTP/2 web framework written in Rattle with AnTT-proved request handling.
- [ratgnix](https://github.com/mikolalysenko/ratgnix) - Minimal nginx-like HTTP reverse proxy and load balancer with checked contracts and reproducible benchmarks.
- [ratio](https://github.com/xuckless/ratio) - `io_uring`-based async I/O runtime with stackless tasks on work-stealing workers.
- [Rattle-Fang](https://github.com/hvckfy/Rattle-Fang) - Experimental Gin-inspired HTTP web framework written in Rattle.
- [rattle-web](https://github.com/hikashop-nicolas/rattle-web) - Experimental HTTP/1.1 and HTTP/2 server in Rattle with TLS 1.3 and machine-checked AnTT proofs.
- [rattle-workers](https://github.com/southpolesteve/rattle-workers) - Proof-of-concept running Rattle programs on Cloudflare Workers via AnTT → Rattle MIR → WebAssembly.
- [RattleWire](https://github.com/relationalproof/RattleWire) - High-performance HTTP and WebSocket library built with formal verification in mind.
- [raxum](https://github.com/KiwiPopLLC/raxum) - Asynchronous web framework built on Rokio.
- [rokio](https://github.com/KiwiPopLLC/rokio) - Experimental async runtime in Rattle.

## Databases, Storage & Data Formats

- [borsh-rattle](https://github.com/jiayaoqijia/borsh-rattle) - Borsh binary serialization format in Rattle, proved to have a canonical encoding per value.
- [cap](https://github.com/zerosize-dev/cap) - Verified RFC 8259 JSON parser in Rattle with hand-written AVX-512 kernels checked by AnTT.
- [coilcsv](https://github.com/iluebbe/coilcsv) - CSV per RFC 4180, proved to read exactly the texts its specification calls CSV and to read back what it writes.
- [coilproto](https://github.com/iluebbe/coilproto) - Protocol Buffers wire format, proved to take exactly the messages its specification allows and to read back what it writes. Reads no `.proto` files and refuses groups.
- [coilson](https://github.com/iluebbe/coilson) - JSON per RFC 8259, with proved contracts that say which texts are read and as what tree, and that writing reads back.
- [fst-rattle](https://github.com/jiayaoqijia/fst-rattle) - Ordered byte-string maps/sets (FST) in Rattle with AnTT proofs.
- [JomoDB_rattle](https://github.com/ryogrid/JomoDB_rattle) - Embedded transactional key-value store ported from C++23 JomoDB to Rattle with AnTT proofs.
- [lemmadb](https://github.com/reachjalil/lemmadb) - Small PostgreSQL-compatible database with a Rattle core proved against AnTT contracts.
- [markitdown-rattle](https://github.com/apenugon/markitdown-rattle) - Zero-Python document-to-Markdown CLI and stdio MCP server (DOCX/XLSX/PPTX/HTML/CSV/JSON/PDF) in a 399 KB static Rattle binary with AnTT-proved zip-bomb and XXE guards (0 axioms).
- [parquet-rt](https://github.com/relationalproof/parquet-rt) - Apache Parquet reader and writer with checked contracts, interoperability tests, and `arrow-rs` benchmarks.
- [qedb](https://github.com/relationalproof/qedb) - Experimental SQL database with a B+ tree, WAL, snapshot isolation, and formally verified properties.
- [rason](https://github.com/relationalproof/rason) - JSON parser and serializer with borrowed strings, typed derives, AnTT proofs for selected operations, and benchmarks.
- [ratdis](https://github.com/mikolalysenko/ratdis) - Minimal Redis-compatible cache with checked contracts, AnTT proofs, and reproducible benchmarks.
- [rattle-json](https://github.com/Zdgsd/rattle-json) - JSON parser and emitter in Rattle with AnTT proofs.
- [RattleKV](https://github.com/relationalproof/RattleKV) - In-memory key-value server implementing a Redis RESP2 subset with AnTT-verified storage ops and differential tests against Redis 7.2.4.
- [RattleSQL](https://github.com/RattleSQL/RattleSQL) - From-scratch SQLite-compatible embedded database engine in Rattle (v0.2.0 read-only `SELECT` subset, work in progress).
- [ravel](https://github.com/KiwiPopLLC/ravel) - Format-independent serialization and deserialization library for Rattle.
- [ravel-json](https://github.com/KiwiPopLLC/ravel-json) - JSON encoding and decoding for Rattle built on Ravel.
- [rjaq](https://github.com/Constantine3/rjaq) - Native Rattle `jq`-style CLI for streaming and summarizing JSON and JSONL logs.
- [roarproof](https://github.com/jpg/roarproof) - Formally verified Roaring bitmap library written in Rattle and AnTT.
- [rokio-postgres](https://github.com/KiwiPopLLC/rokio-postgres) - Experimental asynchronous PostgreSQL client for Rattle designed for Rokio.
- [zip-rattle](https://github.com/jiayaoqijia/zip-rattle) - ZIP32 reader/writer (Stored and DEFLATE) in Rattle with proved record fields, limits, and CRCs.
## AI, Systems, Emulators & Simulation

- [boros](https://github.com/RattleSolana/boros) - Machine learning framework in Rattle with a formally verified CPU core in AnTT, usable from Rattle, Python, or CLI.
- [certus](https://github.com/relationalproof/certus) - Verifiable browser runtime for AI agents built with Rattle and AnTT.
- [evenstep](https://github.com/ngomes82/evenstep) - Headless 2D physics engine for deterministic simulation experiments.
- [fet-rattle](https://github.com/pookey/fet-rattle) - Port of the FET school timetabling program to Rattle with a proved timetable checker.
- [llm.rattle](https://github.com/bruce3401/llm.rattle) - Small Llama inference engine proved memory safe, with a proved AVX-512 VNNI INT8 dot product.
- [ml-with-rattle](https://github.com/ZW471/ml-with-rattle) - Proved machine-learning library in Rattle and AnTT with tensors, autograd, layers, plotting, and CUDA examples.
- [OpenSciLang](https://github.com/Ephemeral6/OpenSciLang) - Scientific claim-to-experiment platform with substantial Rattle and AnTT formal-verification modules.
- [pocket-snake](https://github.com/Ticklect/pocket-snake) - Retro Snake game with rules written in Rattle's dialect and AnTT proofs, compiled to a single HTML/Wasm file.
- [ratnes](https://github.com/mikolalysenko/ratnes) - Cycle-accurate NES emulator in Rattle doubling as a formal console semantics in AnTT.
- [rattle-automata](https://github.com/aarondcarr/rattle-automata) - Cellular automaton with machine-checked proofs (plus an unofficial prebuilt x86-64 Linux compiler).
- [rattle-machine-learning](https://github.com/alexvresearch/rattle-machine-learning) - Classical machine learning library in Rattle with AnTT proofs.
- [rattle-ode](https://github.com/vicgalle/rattle-ode) - ODE solvers in Rattle with AnTT proofs of accuracy and floating-point error bounds.
- [RattleOS](https://github.com/johnmai-dev/RattleOS) - From-scratch x86-64 operating system written in Rattle (research preview).
- [rattletoads](https://github.com/sadovsky/rattletoads) - Formally verified NES emulator written in Rattle and AnTT.
- [ratvisor](https://github.com/conol-tony/ratvisor) - Minimalist hypervisor written in Rattle with AnTT verification across its crates.
- [rex](https://github.com/iritur/rex) - Operating system experiment targeting end-to-end proofs down to machine bytes.
- [sattle](https://github.com/ozanerdem/sattle) - Programmable SAT solver for experimenting with solving strategies and formal verification.
- [verne](https://github.com/crutcher/verne) - Implementation of the core of the Julia language written in Rattle and verified with AnTT.

## Cryptography, Finance & Blockchain

- [aes-gcm-siv-rattle](https://github.com/jiayaoqijia/aes-gcm-siv-rattle) - AES-GCM-SIV authenticated encryption in Rattle proved against RFC 8452.
- [CBHV (`rattle-demo`)](https://github.com/Adam-Vandervorst/CBHV/tree/rattle-demo/rattle) - Functional specification, assembly generator, and adherence proof replacing AVX-512 intrinsic-heavy code.
- [challenger](https://github.com/LJ-XRPL/challenger) - Rust XRP Ledger stack with an experimental Rattle/AnTT archive and Bloom-filter verification suite.
- [eth-cl-rattle](https://github.com/jiayaoqijia/eth-cl-rattle) - Ethereum consensus core in Rattle with AnTT proofs.
- [leanVM-rattle](https://github.com/jiayaoqijia/leanVM-rattle) - Rattle port of Ethereum's post-quantum `leanVM` zkVM with memory-safety proofs in AnTT.
- [matching-engine-ideas](https://github.com/mattyv/matching-engine-ideas) - Exchange matching engine research repo including a Rattle and AnTT proof suite (`rattle/`).
- [openssl-rattle](https://github.com/jiayaoqijia/openssl-rattle) - Rattle port of OpenSSL symmetric primitives (SHA-2, SHA-3, HMAC, HKDF, AES-GCM, ChaCha20-Poly1305) with AnTT proofs.
- [opentick](https://github.com/RitOnchain/opentick) - Self-hosted TradingView-style charting terminal built as a native Rattle binary with a ~130 KB web UI and zero dependencies.
- [opus-client](https://github.com/opus-genesis/opus-client) - Solana Virtual Machine execution engine and map with translated AnTT specifications and proofs.
- [pmamm-antt](https://github.com/princedotrs/pmamm-antt) - Experimental, unaudited AnTT port of Paradigm's `pm-AMM` prediction-market AMM math.
- [rand_chacha-rattle](https://github.com/jiayaoqijia/rand_chacha-rattle) - ChaCha8/12/20 PRNGs in Rattle with AnTT proofs.
- [rattle-base32](https://github.com/dalangdalang934/rattle-base32) - RFC-4648 Base32 decoder and RFC-6238 TOTP dynamic truncation kernel.
- [rattle-beancount](https://github.com/apenugon/rattle-beancount) - Formally verified port of Beancount double-entry and lot-booking core built on `rattle-fin`.
- [rattle-crypto](https://github.com/safdafang/rattle-crypto) - Formally verified classical and post-quantum cryptography in Rattle and AnTT (ML-KEM-768, SHA-3, BLAKE3, ChaCha20, X25519, Ed25519).
- [rattle-dinero](https://github.com/apenugon/rattle-dinero) - Formally verified port of `dinero.js` built on `rattle-fin`.
- [rattle-fin](https://github.com/apenugon/rattle-fin) - Verified foundational finance and accounting library (0 axioms, 0 proof holes): money, allocation, ledger, lots, and settlement.
- [rattle-finance](https://github.com/dalangdalang934/rattle-finance) - Offline fixed-point finance library and CLI (fees, P&L, break-even, DCA, moving averages, drawdown).
- [rattle-ledger](https://github.com/relationalproof/rattle-ledger) - Formally verified double-entry bookkeeping ledger kernel in Rattle and AnTT.
- [rattle-orderbook](https://github.com/dalangdalang934/rattle-orderbook) - Offline order book simulator for market depth, partial fills, VWAP, and slippage.
- [rattle-seeds](https://github.com/apenugon/rattle-seeds) - Pure-Rattle verified foundational libraries for `maraca.dev` (`http`, `tls13`, `x25519`, `chacha20poly1305`, `hmac`, `sha256`, etc.).
- [rattle-sha3](https://github.com/mikekelly/rattle-sha3) - SHA-3 and SHAKE (FIPS 202) in Rattle ported from SymCrypt's verified Rust, with AnTT Keccak/sponge proofs.
- [Rattle-Solana-Client](https://github.com/RattleSolana/Rattle-Solana-Client) - Experimental Solana validator client written in Rattle.
- [rattle-spliit](https://github.com/apenugon/rattle-spliit) - Formally verified port of Spliit expense splitting and reimbursement solver built on `rattle-fin`.
- [rattlesnake](https://github.com/BastianMIllan/rattlesnake) - Solana sBPF interpreter proved equal to a formal sBPF specification and differential-tested against Agave 4.3.2.
- [rs_merkle-rattle](https://github.com/jiayaoqijia/rs_merkle-rattle) - Merkle trees, proofs, and multiproofs in Rattle with AnTT verification.
- [sidewinder](https://github.com/oddurs/sidewinder) - Formally verified AVX2 ChaCha20 (RFC 8439) in Rattle and AnTT.
- [subtle-rattle](https://github.com/jiayaoqijia/subtle-rattle) - Port of Rust's `subtle` crate in Rattle providing branchless mask comparisons and choices with AnTT proofs.
- [terminal-zero](https://github.com/RitOnchain/terminal-zero) - Self-hosted Bloomberg-style financial research terminal in Rattle aggregating free market and macro data sources.
- [tradingagents-rattle](https://github.com/henryzhangpku/tradingagents-rattle) - Multi-agent financial research tool (portfolio risk, equity analysis, DCF valuation) with Rattle/AnTT modules.

## Libraries & Runtimes

- [anbani](https://github.com/anbani/anbani) - Georgian alphabet and language toolkit including a verified Rattle/AnTT package (`packages/rattle/anbani`).
- [argsmith](https://github.com/freakynit/argsmith) - Command-line argument parser for Rattle with flags, typed values, subcommands, and generated help.
- [base32-rattle](https://github.com/jiayaoqijia/base32-rattle) - Base32 encoder/decoder in eleven alphabets with AnTT proofs.
- [beads_rattle](https://github.com/Dicklesworthstone/beads_rattle) - Rattle port of `beads_rust` (`br`) with AnTT specs proved per command and differential tests against `br`.
- [clasp](https://github.com/clasp-rt/clasp) - Experimental zero-dependency, formally verified CLI argument parser for Rattle (static and dynamic APIs).
- [coilback](https://github.com/iluebbe/coilback) - Hex and Base64 per RFC 4648, with a proved round trip and a strict Base64 decoder that takes only what the encoder writes.
- [coilbig](https://github.com/iluebbe/coilbig) - Integers of any size, signed and unsigned, proved to give the exact result, also for division, modular powers and decimal text. Multiplies by the school method.
- [coildate](https://github.com/iluebbe/coildate) - Gregorian calendar dates with proved day numbering, weekdays, and ISO 8601 reading and writing.
- [coildiff](https://github.com/iluebbe/coildiff) - Myers' diff of two lists, proved to turn one into the other and that no edit script is shorter.
- [coilmend](https://github.com/iluebbe/coilmend) - Reed-Solomon codes over bytes, as QR codes use them, with proved contracts for parity and for mending errors and gaps up to the code's limit.
- [coilregex](https://github.com/iluebbe/coilregex) - Regular expressions on bytes with a search that never backtracks, proved to find the first match and its longest end.
- [coilroute](https://github.com/iluebbe/coilroute) - Dijkstra's shortest paths, proved to return a route that exists and that none is cheaper. The running time is not proved.
- [coiltile](https://github.com/iluebbe/coiltile) - QR code encoder proved to draw the standard's picture in the smallest version that fits, from which a specified reader gets the text back.
- [fixedbitset-rattle](https://github.com/jiayaoqijia/fixedbitset-rattle) - Port of Rust's `fixedbitset` crate in Rattle with bit-by-bit AnTT proofs.
- [gjc-rattle](https://github.com/yazzang-homelab/gjc-rattle) - Formally verified AVX2 SIMD hot paths for `gajae-code`, benchmarked against Bun/TS and Rust.
- [itertools-rattle](https://github.com/jiayaoqijia/itertools-rattle) - Iterator adaptors ported from Rust `itertools` to Rattle with AnTT proofs.
- [memchr-rattle](https://github.com/jiayaoqijia/memchr-rattle) - Port of Rust's `memchr` crate in Rattle with AVX2 byte/substring search proved in AnTT.
- [num-bigint-rattle](https://github.com/jiayaoqijia/num-bigint-rattle) - Port of Rust's `num-bigint` arbitrary-precision integer crate in Rattle with AnTT arithmetic proofs.
- [otp-rattle](https://github.com/jaher/otp-rattle) - Erlang/OTP core runtime and behaviours modelled and proved in AnTT.
- [rally](https://github.com/KiwiPopLLC/rally) - Command-line argument parsing and help generation library for Rattle.
- [rastro](https://github.com/KiwiPopLLC/rastro) - Structured events and spans library for tracing Rattle programs.
- [ratterm](https://github.com/KakiGit/ratterm) - `crossterm`-style terminal I/O library for Rattle.
- [rattle-hangul](https://github.com/kmsk99/rattle-hangul) - Formally verified Korean (Hangul) utilities ported from `toss/es-hangul`.
- [rattle-libs](https://github.com/johnpyp/rattle-libs) - Monorepo of standalone Rattle libraries, command-line tools, and examples built with Bazel.
- [rattle-queue](https://github.com/MacHatter1/rattle-queue) - Experimental in-memory queue with expiring leases and checked per-job receipt contracts.
- [rattle-roaringbitmap](https://github.com/OnlyMyRailgun/rattle-roaringbitmap) - A 32-bit Roaring bitmap library with AnTT proofs that switching between arrays and bitmaps preserves set membership.
- [rattle-stack/core](https://github.com/rattle-stack/core) - Rattle utility libraries with AnTT contracts (IEEE reciprocal square roots, wire-order byte reads/writes, bounded spans).
- [rattle-tckn-iban](https://github.com/berkayvuran/rattle-tckn-iban) - Turkish ID (TC Kimlik No) and IBAN validators with machine-checked proofs.
- [rattle-wasm-runtime](https://github.com/saggl/rattle-wasm-runtime) - WebAssembly 1.0 decoder in Rattle with AnTT proofs.
- [rift](https://github.com/KiwiPopLLC/rift) - Typed errors and error reporting library for Rattle.
- [safe-rename](https://github.com/FilippTrigub/safe-rename) - Batch file renamer with a machine-checked proof that rename plans never overwrite or lose files.
- [wasmparser-rattle](https://github.com/jiayaoqijia/wasmparser-rattle) - Incremental WebAssembly core module reader/validator in Rattle with AnTT proofs.

## AnTT Formal Verification

Projects focused primarily on AnTT specifications, models, and proofs (`.antt`) rather than full Rattle applications:

- [antt2lean](https://github.com/ANRGUSC/antt2lean) - Experimental AnTT-to-Lean 4 translator and independent proof checker.
- [btc-pq-antt](https://github.com/quantumkets385/btc-pq-antt) - Executable AnTT formal models of Bitcoin BIP-363 SHRINCS multi-key state binding.
- [coldrattle](https://github.com/augustesirois/coldrattle) - Quantum-safe Solana vault proved in AnTT down to sBPF bytes.
- [formspec](https://github.com/shiqimei/formspec) - Requirements DSL in Rattle that generates AnTT contracts for proving implementations against explicit assumptions.
- [four-color-theorem](https://github.com/AntoniovanDijck/four-color-theorem) - Interactive Four Color Theorem checker implemented in Rattle with 931 `.antt` proof files.
- [percolator-antt](https://github.com/aeyakovenko/percolator-antt) - Percolator perpetuals protocol functional models and user-promise proofs in AnTT (ported from `percolator-lean`).
- [pico-proof-compare](https://github.com/aosen-xiong/pico-proof-compare) - Cross-system comparison of PICO calculus mechanizations across seven verification systems including AnTT.
- [proofloop](https://github.com/vpetreski/proofloop) - Agentic workflow where Claude writes code and proofs checked by the AnTT kernel.
- [proven-fizzbuzz](https://github.com/g-br-l/proven-fizzbuzz) - Modulo-free FizzBuzz machine-checked to match its definition for every `n`.
- [rattle-json-ratchets](https://github.com/MuncleUscles/rattle-json-ratchets) - Verified RFC 8259 JSON parser race and AnTT soundness arena.
- [rattle-lean](https://github.com/duckki/rattle-lean) - Lean port of the Rattle language semantics from AnTT.
- [svm-antt](https://github.com/aeyakovenko/svm-antt) - Solana runtime model (accounts, commit, CPI, SPL, traces) and sBPF v3 compiler/ISA work in AnTT.
- [td-solver-rattle](https://github.com/ManuelLerchner/td-solver-rattle) - Verified side-effecting top-down solver for abstract interpretation in AnTT.

## Rattle & AnTT Tooling

Tooling repositories that themselves contain `.rt` and/or `.antt` code or fixtures:

- [hiss](https://github.com/mikamika06/hiss) - Unofficial Cargo-like build tool prototype for Rattle.
- [ij-rattle](https://github.com/jonnyzzz/ij-rattle) - Unofficial Rattle and AnTT plugin for IntelliJ-based IDEs and source of Ratchet IDE.
- [maraca](https://github.com/apenugon/maraca) - Cargo-like package manager, zero-Bazel native build driver, proof-strength/mutation auditor, and `maraca.dev` registry for Rattle and AnTT (includes verified `.rt`/`.antt` example crate).
- [proofline](https://github.com/Maokami/proofline) - Neovim plugin and resolver for navigating between Rattle contracts and AnTT proofs.
- [rat](https://github.com/querygraph/rat) - Package manager for Rattle that checks versions against contracts.
- [rattle-anything](https://github.com/fatihuzuntas/rattle-anything) - Workflow to port code to Rattle, compare against the original, and prove its contracts.
- [rattle-assure](https://github.com/EuanSmith2/rattle-assure) - Checker for catching faked or weakened Rattle/AnTT proofs generated by agents.
- [rattle-audit](https://github.com/dhruvildarji/rattle-audit) - Lists what a human still needs to review in a proved Rattle program and flags weak contracts.
- [rattle-couplet](https://github.com/notrabbits/rattle-couplet) - Unofficial tool checking whether a Rattle function's `ensures` contract uniquely determines its output.
- [rattle-fmt](https://github.com/saadfikri/rattle-fmt) - Zero-dependency code formatter for Rattle.
- [rattle-frost](https://github.com/apenugon/rattle-frost) - Capability review and seccomp CLI for Rattle crates, ported to Rattle with AnTT proofs.
- [rattle-guard](https://github.com/Krshs90/rattle-guard) - Static TCB and contract auditor for Rattle with a Rust CLI, GitHub Action (SARIF), and browser auditor.
- [rattle-lsp](https://github.com/wamra/rattle-lsp) - Language server for `.rt` files with definitions, references, hover contracts, call hierarchy, and rename.
- [rattle-on](https://github.com/xiaolai/rattle-on) - Development server for engineers and coding agents that checks executable Rattle models and tests real implementations against the same cases.
- [rattle-playground (jedipunkz)](https://github.com/jedipunkz/rattle-playground) - Browser/container playground for Rattle and AnTT.
- [rattle-playground (mikamika06)](https://github.com/mikamika06/rattle-playground) - Unofficial online playground for writing, verifying, and running Rattle.
- [rattle-proof-lab](https://github.com/kawasaki345/rattle-proof-lab) - Proof repair for Rattle and AnTT using bounded search, SQLite retrieval, and ProofBench adapters.
- [rattle-stack/tools](https://github.com/rattle-stack/tools) - Developer tools for Rattle and AnTT: project scaffolding, contract diffing, proof failure reader, and VS Code support.
- [rattle-toolchain](https://github.com/ngomes82/rattle-toolchain) - Ubuntu 24.04 Docker build and proof checks for Rattle and AnTT on Linux amd64.
- [rattle-wasm](https://github.com/justbecauselabs/rattle-wasm) - Runs Anthropic's Rattle path tracer modules in the browser via a Rust-to-Wasm port.
- [rattle-workshop](https://github.com/pete-builds/rattle-workshop) - Tested container recipe for building Rattle with notes and sample `.rt`/`.antt` programs.
- [rattlebell](https://github.com/rattlebell/rattlebell) - Package manager (`bell`) and registry (`rattlebell.com`) for Rattle.
- [rattlekit](https://github.com/ohernandezdev/rattlekit) - Unofficial LSP, editor integrations (VS Code, Neovim, Helix, Zed, Emacs, JetBrains), and linter.
- [Rattler](https://github.com/RattleSolana/Rattler) - Toolkit for building, testing, and verifying Solana programs written in Rattle.
- [rattlery/core](https://github.com/rattlery/core) - Shared core for the `rtly` package manager and Rattlery registry (manifest, cache keys, signatures, trust rules).
- [rattleup](https://github.com/mikamika06/rattleup) - Unofficial prebuilt binaries and installer for Rattle on x86-64 Linux.
- [unrattle](https://github.com/wnzai/unrattle) - Converts Rattle (`.rt`) repositories into standard Rust Cargo projects.

## Compiler Forks & Ports

- [bend2rattle](https://github.com/audreyt/bend2rattle) - Translator from Bend 2 programs and laws into Rattle code and AnTT specifications.
- [danger](https://github.com/JackDanger/danger) - Rust- and Rattle-compatible language fork experimenting with TLA+ and P-style formal modeling.
- [OpenRattle](https://github.com/Tom-R-Main/OpenRattle) - Independent Apache-2.0 community fork of Rattle, AnTT, and `x86-model`.
- [rattle (arm64 macOS)](https://github.com/punnerud/rattle-macos) - Work-in-progress fork porting Rattle to native ARM64 macOS (Apple Silicon).
- [rattle (openrattleorg)](https://github.com/openrattleorg/rattle) - Active community-governed fork of `anthropics/rattle` accepting human and AI contributions.
- [rattle (rattle-foundation)](https://github.com/rattle-foundation/rattle) - Independent community fork providing Linux and Windows downloads.
- [rattle (rattlelang)](https://github.com/rattlelang/rattle) - Independent community fork focused on small, reviewed language, compiler, and proof changes.
- [rattle (xymoxy)](https://github.com/xymoxy/rattle) - Self-hosted native Apple Silicon (`arm64-macos`) port of the Rattle compiler and AnTT prover.
- [rattle-arm](https://github.com/NianJiuZst/rattle-arm) - Rattle-inspired verified systems language and toolchain targeting native ARM64 and x86-64.
- [rattle-arm (hcrosse)](https://github.com/hcrosse/rattle-arm) - Standalone ARM64 compiler with Mach-O/ELF64 emitters and AnTT ISA proof for Rattle.
- [rattle-arm (jiayaoqijia)](https://github.com/jiayaoqijia/rattle-arm) - Independent research port of Rattle for Apple Silicon; proofs cover MIR rather than the final arm64 executable.
- [rattle-arm64](https://github.com/Droptops/rattle-arm64) - Native AArch64 Linux research port of Rattle with AnTT certificates and concurrency proofs.
- [rattle-power](https://github.com/Scottcjn/rattle-power) - Independent research port with native backends, processor models, and AnTT proofs for POWER (`ppc64le`), ARM64, macOS, and MIPS64.
- [rattle-wasm (by77er)](https://github.com/by77er/rattle-wasm) - WebAssembly backend compiling Rattle MIR to `.wasm` with an AnTT preservation proof (research project).
- [rattle-wasm (davesnx)](https://github.com/davesnx/rattle-wasm) - Fork adding a WebAssembly codec checked against MIR and the pinned core suite.
- [rattle-windows](https://github.com/qubitpage/rattle-windows) - Unofficial fork building native Windows (`.exe`), Android (`.apk`), ARM64 Linux, and macOS programs.
- [rattlec](https://github.com/RattleSolana/rattlec) - Standalone compiler translating Rattle programs directly to deployable Solana sBPF v3 ELF binaries without LLVM.
- [rattlex](https://github.com/chigwell/rattlex) - Maintained fork of Rattle focused on formal verification and a verified backend.
- [ts-rattle](https://github.com/pingdotgg/ts-rattle) - Experimental port of the TypeScript 7 compiler into Rattle built as an AI model stress test.

## Exercises, Books & Benchmarks

Repositories with real `.rt` and/or `.antt` source programs:

- [awesome-rattle](https://github.com/Beig-Rules/awesome-rattle) - A-to-Z guide to Rattle contracts and AnTT proofs (English + Persian) with seven contract crates compiled and proved via rattleup.
- [rattle-bench](https://github.com/CS21B043/rattle-bench) - Reproducible benchmarks comparing Rattle against C, Rust, Java, and Python.
- [rattle-bench (apenugon)](https://github.com/apenugon/rattle-bench) - Head-to-head benchmarks of 14 Rattle primitives against crates.io crates and Rust `std`.
- [Rattle-Book](https://github.com/lordxmen2k/Rattle-Book) - *Rattle: A Beginner's Book of Proofs* with hundreds of companion `.rt` and `.antt` examples.
- [rattle-lab](https://github.com/modimorph/rattle-lab) - Measured Rattle inference kernels and reproducible CPU experiments.
- [rattle-llm-eval](https://github.com/EricFinland/rattle-llm-eval) - 20-task LLM benchmark for writing verified Rattle/AnTT code.
- [rattle-vs-rust](https://github.com/iiviie/rattle-vs-rust) - Runtime, build time, memory, and backend comparisons between Rattle and Rust.
- [rattlebench](https://github.com/rattle-stack/rattlebench) - Coding-agent benchmark suite of small Rattle verification challenges.
- [rattlings](https://github.com/fkodom/rattlings) - Rustlings-style small exercises for learning Rattle and AnTT.
- [sasso-rattle](https://github.com/momiji-rs/sasso-rattle) - Rust vs. Rattle benchmarks for `sasso` with machine-checked AnTT contracts.
- [understanding-rattle](https://github.com/Devanshupardeshi/understanding-rattle) - The build-rattle skill helps AI agents build complete Rattle applications with 11 chapters, a Rattle CLI, and AnTT proofs for its allocation logic.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.
