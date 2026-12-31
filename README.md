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
- [ascii-eye-wallpaper](https://github.com/marscfy/ascii-eye-wallpaper) - Interactive ASCII eye live wallpaper for Linux and Windows built with a minimal `#![no_std]` Rattle core.
- [bob](https://github.com/Bndrwe/bob) - 3D modeling, lighting, and path-tracing engine for AI agents in Rattle, with GLB/STL/OBJ export and proved closed-solid/GLB kernel contracts.
- [chess3d-rattle](https://github.com/makarov-mm/chess3d-rattle) - 3D chess implementation written in Rattle.
- [explorer](https://github.com/openrattle-base/explorer) - Browser-based desktop backed by Rattle programs including a terminal, ray tracer, zlib, file manager, and calculator.
- [FangEngine](https://github.com/Amir-BK/FangEngine) - Small procedural 3D game engine for Rattle with a software rasterizer and Vulkan backend.
- [gossamer](https://github.com/ethaenall/gossamer) - Real-time water, cloth, and hair physics simulation written in Rattle/OpenRattle with AnTT specs.
- [libultrahdr-rattle](https://github.com/Enter-tainer/libultrahdr-rattle) - Ultra HDR JPEG codec library rewritten in Rattle with compiler-checked AnTT proofs.
- [lukendeasy/open-diagram](https://github.com/lukendeasy/open-diagram) - Python architecture diagram builder with Rattle/AnTT self-checking layout verification.
- [Mateooo93/shake](https://github.com/Mateooo93/shake) - GPU-accelerated native Wayland UI framework for Rattle with formally verified layout, color, and animation.
- [merm](https://github.com/apenugon/merm) - Zero-browser Mermaid-to-SVG engine in a static Rattle binary with AnTT-proved XML escaping.
- [moviepy-rattle](https://github.com/apenugon/moviepy-rattle) - Rattle motion graphics compositor that renders `.comp` scripts to animated GIFs, PNG keyframes, and Y4M video without FFmpeg.
- [music-box-tracker](https://github.com/IndyWH/music-box-tracker) - Four-channel Amiga-style ProTracker MOD music tracker for Linux with an AnTT-proved Rattle audio core and Rust UI.
- [pbr-rattle](https://github.com/apenugon/pbr-rattle) - Deterministic procedural PBR texture generator in Rattle with AnTT proofs for texture dimensions and pixel bounds.
- [png-rattle](https://github.com/jiayaoqijia/png-rattle) - PNG encoder and decoder in Rattle matching the `png` crate interface, with proofs covering pixel-decoding steps.
- [qoi-rattle](https://github.com/zhao0112/qoi-rattle) - Formally verified QOI 1.0 lossless image codec in Rattle and AnTT.
- [qtbridge-rattle](https://github.com/prnogaj/qtbridge-rattle) - Unofficial bridge for writing Qt Quick apps with the logic in Rattle and the UI in QML, in the spirit of Qt Bridges for Rust and C#.
- [ratshade](https://github.com/ay27/ratshade) - Zero-dependency headless 3D diagnostic renderer (.blend, .glb, .fbx, .obj, .ply, .stl) and shader DSL written in Rattle with AnTT proofs.
- [RattlDOOM](https://github.com/SuarezPM/RattlDOOM) - Single-player Doom port with a Rattle core proved free of panics and undefined behaviour, proofs of twelve game rules, and comparison tests against Chocolate Doom.
- [rattle-drape](https://github.com/makarov-mm/rattle-drape) - Cloth simulation written in Rattle with AnTT index-bounds proof.
- [rattle-osc7501](https://github.com/RattleNative/rattle-osc7501) - Program Status Protocol (OSC 7501) for Rattle, with AnTT contracts and conformance tests.
- [rattle-png](https://github.com/image-rt/rattle-png) - Standalone RGB8/RGBA8 PNG codec with AnTT-verified scanline filters, CRC-32, SIMD Paeth, and experimental parallel DEFLATE.
- [Rattlebox](https://github.com/matteo101man/Rattlebox) - Bevy-inspired game engine in Rattle with AnTT proofs and a playable samurai duel demo.
- [rattlecraft](https://github.com/codejunkie99/rattlecraft) - Layered photo editor with a Rattle core, AnTT proofs, and a Rust/GPU UI plus MCP support.
- [RattleCV](https://github.com/Sakiel2025/RattleCV) - Formally verified computer vision library with core algorithms implemented in Rattle, Python bindings, and a lightweight C transport.
- [rattleform](https://github.com/Rito-w/rattleform) - Headless 3D solid-modeling and CPU rendering engine for AI agents in Rattle with GLB export.
- [rattlefx](https://github.com/codejunkie99/rattlefx) - Motion-graphics and VFX compositor with a Rattle core, AnTT formal proofs, HDR effects, and 3D ray-traced scenes.
- [RattleKit](https://github.com/KunPang1/RattleKit) - Native macOS GUI toolkit for Open Rattle on Apple Silicon wrapping AppKit windows, menu bars, Core Graphics, screen capture, and OCR.
- [RattleKit-demo](https://github.com/KunPang1/RattleKit-demo) - Three native Mac games (Between Windows, Mochi Tide, OrbitPost) and a menu bar utility built with Open Rattle and RattleKit.
- [RattleSnake](https://github.com/SamG-Coder/RattleSnake) - Native Win64 software rendering engine written in Rattle.
- [RattleSnake-Demos](https://github.com/SamG-Coder/RattleSnake-Demos) - RattleSnake examples with editable Vulkan shaders, compute kernels, and two playable games.
- [ratty](https://github.com/relationalproof/ratty) - Terminal emulation engine in Rattle with AnTT-verified cursor ops and differential tests against `libghostty-vt`.
- [recuva](https://github.com/velofy/recuva) - File recovery for macOS, Windows and Linux. CLI and desktop interface, with an engine written in Rattle and proved memory safe.
- [rpui](https://github.com/avias8/rpui) - GPUI-style user interface toolkit written from scratch in Rattle.
- [sculta-rattle](https://github.com/ShuaixinHuang/sculta-rattle) - Open-source parametric 3D modeling engine built with Rattle and an MCP interface for AI-assisted CAD.
- [silent-night-in-rattle](https://github.com/aldegad/silent-night-in-rattle) - Pure Rattle CPU path-traced short films with zero external engines or assets and AnTT proofs.
- [snake](https://github.com/openrattle-base/snake) - A snake game whose referee is written in Rattle and proved memory safe. Play at openrattle.dev/snake.
- [termforge-rattle](https://github.com/KakiGit/termforge-rattle) - Pure-Rattle terminal 3D software-rasterizer demo.
- [termpire-rattle](https://github.com/KakiGit/termpire-rattle) - Pure-Rattle terminal auto-playing bullet-heaven survivor demo.
- [threert](https://github.com/0xHayd3n/threert) - three.rt — Standalone Three.js-compatible WebGPU/WebGL2 + Anthropic Rattle WASM SIMD128 3D engine.
- [titancodec](https://github.com/skyboardsoftware/titancodec) - Educational formally verified media codec (TCOD) project using AnTT, Rattle, and zero-alloc Go bindings.
- [trailbrake](https://github.com/palemdev/trailbrake) - Sim racing game with a custom engine and physics written in Rattle.
- [vhs-rattle](https://github.com/apenugon/vhs-rattle) - Rattle compiler for `.tape` terminal demos that produces animated GIFs, SVGs, and PNG keyframes without Chromium.
- [yeoul](https://github.com/midagedev/yeoul) - Cross-platform terminal emulator engine with AnTT proof obligations for row-update operations.
- [zerochrome](https://github.com/codejunkie99/zerochrome) - Experimental zero-browser programmatic video engine in Rattle with AnTT proofs.

## Web, Networking & Async Runtimes

- [akashi](https://github.com/relationalproof/akashi) - Experimental HTTP framework with a formally verified radix router and HTTP/1.1 parsing primitives.
- [cascabel](https://github.com/jsl/cascabel) - Experimental web framework with typed routes, forms and WebSockets, plus libraries with proved contracts for JSON, money and dates, and for CSV, PDF and XLSX export.
- [chigwell/rattlex-html-entities](https://github.com/chigwell/rattlex-html-entities) - HTML entity decoding/encoding library in Rattlex for the `rxmd` ecosystem.
- [chigwell/rattlex-html-escape](https://github.com/chigwell/rattlex-html-escape) - HTML escaping library in Rattlex for the `rxmd` ecosystem.
- [chigwell/rattlex-httpx](https://github.com/chigwell/rattlex-httpx) - HTTP client for Rattlex with sync/async APIs, HTTPS, HTTP/2, streaming, and JSON.
- [chigwell/rattlex-uri](https://github.com/chigwell/rattlex-uri) - URI parser and utilities in Rattlex for the `rxmd` ecosystem.
- [chigwell/rattlex_http](https://github.com/chigwell/rattlex_http) - Native HTTP/1.1, epoll, and WebSocket library for Rattlex on Linux x86-64.
- [chigwell/rattlex_static](https://github.com/chigwell/rattlex_static) - Static site and SPA server built with Rattlex featuring CLI, gzip, and WebSocket support.
- [diamondback](https://github.com/haileyok/diamondback) - AT Protocol Personal Data Server (PDS) written in Rattle with machine-checked memory-safety proofs in AnTT.
- [discord.rt](https://github.com/discordRT/discord.rt) - Direct Discord API (REST v10, Gateway v10, Voice v8) implementation for Rattle.
- [fang](https://github.com/grandimam/fang) - Web framework written in Rattle with AnTT proofs.
- [hum](https://github.com/Hardt-LLC/hum) - Experimental Rattle web framework with HTML, JSON APIs, WebSockets, OpenAPI, SQLite, and PostgreSQL.
- [Ironwire](https://github.com/chtouroudev-ui/Ironwire) - HTTP/1.1 server written in Rattle with formally verified request parsing and AnTT proofs.
- [keratine](https://github.com/benelog/keratine) - HTTP/1.1 and HTTP/2 web framework written in Rattle with AnTT-proved request handling.
- [qedact](https://github.com/davidlbowman/qedact) - Telemetry redaction you can prove: a verified OTLP redaction proxy written in Rattle.
- [ratgnix](https://github.com/mikolalysenko/ratgnix) - Minimal nginx-like HTTP reverse proxy and load balancer with checked contracts and reproducible benchmarks.
- [ratio](https://github.com/xuckless/ratio) - `io_uring`-based async I/O runtime with stackless tasks on work-stealing workers.
- [rattle-async](https://github.com/danieljohnmorris/rattle-async) - Asynchronous networking runtime for Rattle with inline OS reactors, deterministic simulation, and AnTT-verified concurrency kernels.
- [Rattle-Fang](https://github.com/hvckfy/Rattle-Fang) - Experimental Gin-inspired HTTP web framework written in Rattle.
- [rattle-http](https://github.com/omnet-systems/rattle-http) - Proved HTTP/1.1 server and framework in Rattle with a non-panicking parser, benchmarked against nginx and hyper.
- [rattle-network](https://github.com/roflcopterpanda/rattle-network) - A formally verified userspace network stack built in rattle, Anthropic's research language.
- [rattle-profile-rater](https://github.com/ionisingTuna/rattle-profile-rater) - Local GitHub profile rater whose HTTP server and scoring engine are written in Rattle.
- [rattle-web](https://github.com/hikashop-nicolas/rattle-web) - Experimental HTTP/1.1 and HTTP/2 server in Rattle with TLS 1.3 and machine-checked AnTT proofs.
- [rattle-workers](https://github.com/southpolesteve/rattle-workers) - Proof-of-concept running Rattle programs on Cloudflare Workers via AnTT → Rattle MIR → WebAssembly.
- [rattlecord](https://github.com/LucasCzechia/rattlecord) - A Discord bot library in Anthropic's Rattle, from the WebSocket up, with a tic-tac-toe bot that never loses.
- [RattleCraft](https://github.com/PrivacyOnion/RattleCraft) - Zero-dependency Minecraft 1.8.9 (protocol 47, offline) server written in Rattle Foundation.
- [RattleWire](https://github.com/relationalproof/RattleWire) - High-performance HTTP and WebSocket library built with formal verification in mind.
- [raxum](https://github.com/KiwiPopLLC/raxum) - Asynchronous web framework built on Rokio.
- [rokio](https://github.com/KiwiPopLLC/rokio) - Experimental async runtime in Rattle.
- [rwf](https://github.com/vcombey/rwf) - Rattle Web Framework · Typed HTML, OpenAPI routes and PostgreSQL in Rattle.
- [strata](https://github.com/bigunmd/strata) - Experimental browser for signed web apps featuring a native desktop controller runtime written in Rattle.
- [wirelab](https://github.com/davidfowl/wirelab) - Experimental HTTP/1.1 server and client research project incorporating Rattle and AnTT verified state-machine components.

## Databases, Storage & Data Formats

- [borsh-rattle](https://github.com/jiayaoqijia/borsh-rattle) - Borsh binary serialization format in Rattle, proved to have a canonical encoding per value.
- [cap](https://github.com/zerosize-dev/cap) - Verified RFC 8259 JSON parser in Rattle with hand-written AVX-512 kernels checked by AnTT.
- [chigwell/rattle-json](https://github.com/chigwell/rattle-json) - JSON reader, searcher, editor, and writer for Rattlex.
- [clamp](https://github.com/mansoor-mamnoon/clamp) - Extractor for untrusted zip, tar and gzip files, with contracts for path containment, link targets and output size. Name clashes are tested, not proved.
- [coilcsv](https://github.com/iluebbe/coilcsv) - CSV per RFC 4180, proved to read exactly the texts its specification calls CSV and to read back what it writes.
- [coilproto](https://github.com/iluebbe/coilproto) - Protocol Buffers wire format, proved to take exactly the messages its specification allows and to read back what it writes. Reads no `.proto` files and refuses groups.
- [coilson](https://github.com/iluebbe/coilson) - JSON per RFC 8259, with proved contracts that say which texts are read and as what tree, and that writing reads back.
- [CompressionAlgo](https://github.com/Dizzident/CompressionAlgo) - Experimental formally verified compression engine built in Rattle with AnTT proofs.
- [fst-rattle](https://github.com/jiayaoqijia/fst-rattle) - Ordered byte-string maps/sets (FST) in Rattle with AnTT proofs.
- [JomoDB_rattle](https://github.com/ryogrid/JomoDB_rattle) - Embedded transactional key-value store ported from C++23 JomoDB to Rattle with AnTT proofs.
- [lemmadb](https://github.com/reachjalil/lemmadb) - Small PostgreSQL-compatible database with a Rattle core proved against AnTT contracts.
- [markitdown-rattle](https://github.com/apenugon/markitdown-rattle) - Document-to-Markdown CLI and stdio MCP server written in Rattle with AnTT proofs for ZIP expansion and XML entity guards.
- [nuthatch-org/burrmill](https://github.com/nuthatch-org/burrmill) - DuckDB SQL dialect engine in Rust with overflow errors, verifiable receipts, and Rattle/AnTT kernels.
- [nuthatch-org/nuthatch](https://github.com/nuthatch-org/nuthatch) - Local on-chain data indexer in Rust incorporating a verified Rattle window module (`window/`).
- [parquet-rt](https://github.com/relationalproof/parquet-rt) - Apache Parquet reader and writer with checked contracts, interoperability tests, and `arrow-rs` benchmarks.
- [qedb](https://github.com/relationalproof/qedb) - Experimental SQL database with a B+ tree, WAL, snapshot isolation, and formally verified properties.
- [rason](https://github.com/relationalproof/rason) - JSON parser and serializer with borrowed strings, typed derives, AnTT proofs for selected operations, and benchmarks.
- [Rata](https://github.com/soliumsite/Rata) - Dual-engine Windows archiver combining Zstandard 1.6 and Anthropic's Rattle (`.rtz` and `.tar.zst`). Apache-2.0.
- [ratdis](https://github.com/mikolalysenko/ratdis) - Minimal Redis-compatible cache with checked contracts, AnTT proofs, and reproducible benchmarks.
- [ratrel](https://github.com/co-dh/ratrel) - Port of the `rel` relational engine to Rattle and AnTT.
- [rattle-dataframe](https://github.com/alexvresearch/rattle-dataframe) - DataFrame library in Rattle supporting CSV, JSON Lines, Apache Arrow, Parquet, lazy queries, joins, and grouped statistics with proved contracts.
- [rattle-gz](https://github.com/babang1da/rattle-gz) - Safe unpacker for tar, tar.gz, tar.xz and zip (refuses zip slip, symlink tricks, bombs) with an xz/LZMA2 decoder, plus gz: a gzip/pigz alternative on a formally verified deflate.
- [rattle-hyphenation](https://github.com/MaratLOTR/rattle-hyphenation) - A multilingual word hyphenation library for Rattle, inspired by Pyphen. Supports 6 languages, custom dictionaries and Unicode.
- [rattle-json](https://github.com/Zdgsd/rattle-json) - JSON parser and emitter in Rattle with AnTT proofs.
- [rattle-migrate](https://github.com/omnet-systems/rattle-migrate) - Translate C directories into Rattle, with an executable UTF-8 port and an agent skill for difficult cases.
- [rattle-streaming-poc](https://github.com/nielsencampos/rattle-streaming-poc) - Kafka and PostgreSQL clients written in Rattle with AnTT proofs reading a live earthquake stream; study project.
- [rattle-vc-diff](https://github.com/Muhammad-B-Sayed/rattle-vc-diff) - VCDIFF patch decoder in Rattle with three decoder cores proved against a common reference.
- [RattleKV](https://github.com/relationalproof/RattleKV) - In-memory key-value server implementing a Redis RESP2 subset with AnTT-verified storage ops and differential tests against Redis 7.2.4.
- [RattleSQL](https://github.com/RattleSQL/RattleSQL) - From-scratch SQLite-compatible embedded database engine in Rattle (v0.2.0 read-only `SELECT` subset, work in progress).
- [ravel](https://github.com/KiwiPopLLC/ravel) - Format-independent serialization and deserialization library for Rattle.
- [ravel-json](https://github.com/KiwiPopLLC/ravel-json) - JSON encoding and decoding for Rattle built on Ravel.
- [rjaq](https://github.com/Constantine3/rjaq) - Native Rattle `jq`-style CLI for streaming and summarizing JSON and JSONL logs.
- [roarproof](https://github.com/jpg/roarproof) - Formally verified Roaring bitmap library written in Rattle and AnTT.
- [rokio-postgres](https://github.com/KiwiPopLLC/rokio-postgres) - Experimental asynchronous PostgreSQL client for Rattle designed for Rokio.
- [zip-rattle](https://github.com/jiayaoqijia/zip-rattle) - ZIP32 reader/writer (Stored and DEFLATE) in Rattle with proved record fields, limits, and CRCs.

## AI, Systems, Emulators & Simulation

- [aero-verified](https://github.com/alex-janjic/aero-verified) - Aviation pilot rules (FAA Parts 61, 117 and 135) as rule engines proved to match their spec for every input, written in Rattle. Research only.
- [battle](https://github.com/midagedev/battle) - Native macOS multi-agent terminal app containing Rattle scripts and AnTT verification files.
- [boros](https://github.com/RattleSolana/boros) - Machine learning framework in Rattle with a formally verified CPU core in AnTT, usable from Rattle, Python, or CLI.
- [cdeust/ai-architect-mcp-codebase](https://github.com/cdeust/ai-architect-mcp-codebase) - Cross-platform code intelligence MCP server incorporating Rattle/AnTT security-gate proofs.
- [certus](https://github.com/relationalproof/certus) - Verifiable browser runtime for AI agents built with Rattle and AnTT.
- [dragon-fly](https://github.com/l-Log-l/dragon-fly) - Minecraft 1.21.11 Fabric physics-engine mod (alpha) with a verified Rattle/AnTT kernel subset.
- [drew-dot-com/charter](https://github.com/drew-dot-com/charter) - Agent town sandbox built with Rattle and AnTT proof artifacts.
- [ds41-fast-rattle](https://github.com/christopherowen/ds41-fast-rattle) - Work-in-progress port of the ds41-fast DeepSeek-V4.1-Flash engine to Rattle with AnTT proofs.
- [evenstep](https://github.com/ngomes82/evenstep) - Headless 2D physics engine for deterministic simulation experiments.
- [EVOLVE](https://github.com/VelobyteAI/EVOLVE) - Contract-based serving framework and searchable library of verified optimizations in Rattle and AnTT.
- [fastdive](https://github.com/velofy/fastdive) - macOS voice-controlled Claude Code companion with a core engine written in Rattle.
- [ferrite](https://github.com/wesdyqq/ferrite) - Fast, lightweight alternative firmware for the SNOWSKY Echo Mini, built with Rattle and C.
- [fet-rattle](https://github.com/pookey/fet-rattle) - Port of the FET school timetabling program to Rattle with a proved timetable checker.
- [flywheel_tools_assembler](https://github.com/Dicklesworthstone/flywheel_tools_assembler) - Hand-written arm64 and x86-64 ports of Agent Flywheel tools with Rattle/AnTT proofs for x86-64 `asm fn` kernels.
- [hatch](https://github.com/openrattle-base/hatch) - Small image model whose training and pixel-art generation both run in Rattle.
- [llama.rattle](https://github.com/V3sr/llama.rattle) - GGUF LLM inference engine in Rattle for x86-64 Linux/WSL2 with AnTT proofs, chat, and OpenAI/Anthropic-compatible APIs.
- [llm.rattle](https://github.com/bruce3401/llm.rattle) - Small Llama inference engine proved memory safe, with a proved AVX-512 VNNI INT8 dot product.
- [metalsharp/mast](https://github.com/metalsharp/mast) - Windows-on-Apple-Silicon compatibility layer incorporating verified Rattle API-layer and CPU decode modules.
- [ml-with-rattle](https://github.com/ZW471/ml-with-rattle) - Proved machine-learning library in Rattle and AnTT with tensors, autograd, layers, plotting, and CUDA examples.
- [OpenRattle](https://github.com/Zdgsd/OpenRattle) - Experimental Rattle-based coding agent exploring machine-checkable control logic and safer tool execution.
- [OpenSciLang](https://github.com/Ephemeral6/OpenSciLang) - Scientific claim-to-experiment platform with substantial Rattle and AnTT formal-verification modules.
- [pocket-snake](https://github.com/Ticklect/pocket-snake) - Retro Snake game with rules written in Rattle's dialect and AnTT proofs, compiled to a single HTML/Wasm file.
- [proof-chip](https://github.com/Vivek0712/proof-chip) - Formally proved RV32I RISC-V processor with Rattle and AnTT verification components.
- [ratboy](https://github.com/pepassaco/ratboy) - Game Boy and Game Boy Color emulator written in Rattle aimed at hardware-accurate verification.
- [ratchet](https://github.com/h1km4t1ll0/ratchet) - Self-hosted AI agent with a Rattle core, programmable tools, scheduled scripts, shared memory, and reviewable self-improvement.
- [ratnes](https://github.com/mikolalysenko/ratnes) - Cycle-accurate NES emulator in Rattle doubling as a formal console semantics in AnTT.
- [rattle-alu](https://github.com/innovisora-ai/rattle-alu) - 8-bit Rattle ALU compiled to Verilog via Google XLS with Verilator tests, Yosys LUT counts, and SAT equivalence checks.
- [rattle-automata](https://github.com/aarondcarr/rattle-automata) - Cellular automaton with machine-checked proofs (plus an unofficial prebuilt x86-64 Linux compiler).
- [rattle-check](https://github.com/Hqzdev/rattle-check) - Find counterexamples in Rust and TypeScript. A Rust CLI, nine agent skills for Codex and Claude Code, and experimental Rattle contracts.
- [rattle-llm-advantage](https://github.com/ngmisl/rattle-llm-advantage) - Pre-registered A/B: does Rattle (verified Rust-like language) beat Rust when LLMs write and review all the code? Verdict: no measurable advantage on 3 small tasks.
- [rattle-machine-learning](https://github.com/alexvresearch/rattle-machine-learning) - Classical machine learning library in Rattle with AnTT proofs.
- [rattle-ode](https://github.com/vicgalle/rattle-ode) - ODE solvers in Rattle with AnTT proofs of accuracy and floating-point error bounds.
- [rattle-sgl](https://github.com/PeaBrane/rattle-sgl) - Verified scheduling core for single-device LLM serving written in Rattle with AnTT proofs.
- [rattle-win](https://github.com/mohamedmastouri-hue/rattle-win) - Experimental Windows user-mode ELF64 loader, syscall shim, and single-file .exe bundler for running Rattle's Linux x86-64 binaries without WSL.
- [RattleOS](https://github.com/johnmai-dev/RattleOS) - From-scratch x86-64 operating system written in Rattle (research preview).
- [rattletoads](https://github.com/sadovsky/rattletoads) - Formally verified NES emulator written in Rattle and AnTT.
- [ratvisor](https://github.com/conol-tony/ratvisor) - Minimalist hypervisor written in Rattle with AnTT verification across its crates.
- [rclrattle](https://github.com/proxi666/rclrattle) - ROS 2 Jazzy client for Rattle with generated Int32 bindings, talker/listener examples, and rclpy/rclcpp interop tests.
- [rcore-rattle](https://github.com/mingyang91/rcore-rattle) - Personal experiment: Rattle formal verification of rCore ch4 (page table), M0 probes.
- [rex](https://github.com/iritur/rex) - Operating system experiment targeting end-to-end proofs down to machine bytes.
- [rustrush-rattle](https://github.com/chavansrikar/rustrush-rattle) - RustRush 2.5 — Learn Rust interactively, play real Rust/WASM demos, and explore Anthropic's Rattle research preview (Contract Lab + editable Speed Lab simulations).
- [sattle](https://github.com/ozanerdem/sattle) - Programmable SAT solver for experimenting with solving strategies and formal verification.
- [system-deck](https://github.com/Shrinkvine/system-deck) - A native Linux system monitor and task manager for Ubuntu. Track CPU, GPU and memory usage and manage systemd services, Docker containers and Ollama models. Built with Rattle, GTK4 and Libadwaita.
- [triton-guard](https://github.com/tgghzyh/triton-guard) - A Rattle-based formal verification toolkit for AI inference correctness. Replay KV cache conflicts, stale speculative state and asynchronous collective errors on a CPU.
- [unlimited-code](https://github.com/RitOnchain/unlimited-code) - Browser-based coding agent powered by a Rattle core engine (ported from TypeScript).
- [verne](https://github.com/crutcher/verne) - Implementation of the core of the Julia language written in Rattle and verified with AnTT.
- [YoungEscapist/nixithos](https://github.com/YoungEscapist/nixithos) - Systemd-free NixOS distribution incorporating Rattle/AnTT compositor components.

## Cryptography, Finance & Blockchain

- [aes-gcm-siv-rattle](https://github.com/jiayaoqijia/aes-gcm-siv-rattle) - AES-GCM-SIV authenticated encryption in Rattle proved against RFC 8452.
- [amaru-rattle](https://github.com/lambdasistemi/amaru-rattle) - Universal proofs for selected Amaru ledger rules in Lean, AnTT and Rattle.
- [BrianBland/sidewinder](https://github.com/BrianBland/sidewinder) - Experimental zero-dependency Base node and block builder written in Rattle.
- [bruce3401/rattle-mm](https://github.com/bruce3401/rattle-mm) - Market-making research kernels with GLFT quoting, order-book microstructure, and Rattle/AnTT checks.
- [CBHV (`rattle-demo`)](https://github.com/Adam-Vandervorst/CBHV/tree/rattle-demo/rattle) - Functional specification, assembly generator, and adherence proof replacing AVX-512 intrinsic-heavy code.
- [challenger](https://github.com/LJ-XRPL/challenger) - Rust XRP Ledger stack with an experimental Rattle/AnTT archive and Bloom-filter verification suite.
- [danieljohnmorris/rattle-tls](https://github.com/danieljohnmorris/rattle-tls) - Pure-Rattle TLS 1.3 client and server with WebPKI X.509 verification, X25519MLKEM768, and AnTT-verified handshake state.
- [eth-cl-rattle](https://github.com/alt-research/eth-cl-rattle) - Ethereum consensus core in Rattle with AnTT proofs.
- [evm-rattle](https://github.com/alt-research/evm-rattle) - Ethereum Virtual Machine with all 149 opcodes proved to do what their specification says. Written in Rattle.
- [gaiap](https://github.com/ericfode/gaiap) - Generally Accepted Interstellar Accounting Practices for SpaceMolt. Faction books, initiative budgets, issuer reporting and a Rattle reference implementation.
- [henryzhangpku/ai-hedge-fund-rattle](https://github.com/henryzhangpku/ai-hedge-fund-rattle) - Experimental AI Hedge Fund backtesting CLI in Rattle.
- [JupitersGhost/Chaos-Quartz](https://github.com/JupitersGhost/Chaos-Quartz) - Entropy harvester with NIST 800-90B tests built using Nim, Rust, Rattle, and AnTT.
- [KhairallahA/openchart](https://github.com/KhairallahA/openchart) - Open-source TradingView-style charting desktop binary written in Rattle.
- [leanVM-rattle](https://github.com/alt-research/leanVM-rattle) - Rattle port of Ethereum's post-quantum `leanVM` zkVM with memory-safety proofs in AnTT.
- [matching-engine-ideas](https://github.com/mattyv/matching-engine-ideas) - Exchange matching engine research repo including a Rattle and AnTT proof suite (`rattle/`).
- [opaque-lattice](https://github.com/coleleavitt/opaque-lattice) - Post-quantum OPAQUE-style aPAKE in Rattle implementing garbled-circuit OPRF, ML-KEM, and ML-DSA from scratch.
- [openssl-rattle](https://github.com/jiayaoqijia/openssl-rattle) - Rattle port of OpenSSL symmetric primitives (SHA-2, SHA-3, HMAC, HKDF, AES-GCM, ChaCha20-Poly1305) with AnTT proofs.
- [opentick](https://github.com/RitOnchain/opentick) - Self-hosted TradingView-style charting terminal built as a native Rattle binary with a ~130 KB web UI and zero dependencies.
- [opus-client](https://github.com/opus-genesis/opus-client) - Solana Virtual Machine execution engine and map with translated AnTT specifications and proofs.
- [pmamm-antt](https://github.com/princedotrs/pmamm-antt) - Experimental, unaudited AnTT port of Paradigm's `pm-AMM` prediction-market AMM math.
- [provenjwt](https://github.com/CuKhoi/provenjwt) - JWT (HS256) verifier with machine-checked proofs, written in Rattle. Plus 165 attack tokens and 59 key sets to test any JWT library.
- [rand_chacha-rattle](https://github.com/jiayaoqijia/rand_chacha-rattle) - ChaCha8/12/20 PRNGs in Rattle with AnTT proofs.
- [rat-sdk](https://github.com/fwmu/rat-sdk) - Experimental library for writing Solana programs in Rattle with proved account-lookup logic.
- [rattle-base32](https://github.com/dalangdalang934/rattle-base32) - RFC-4648 Base32 decoder and RFC-6238 TOTP dynamic truncation kernel.
- [rattle-beancount](https://github.com/apenugon/rattle-beancount) - Formally verified port of Beancount double-entry and lot-booking core built on `rattle-fin`.
- [rattle-crypto](https://github.com/safdafang/rattle-crypto) - Formally verified classical and post-quantum cryptography in Rattle and AnTT (ML-KEM-768, SHA-3, BLAKE3, ChaCha20, X25519, Ed25519).
- [rattle-dinero](https://github.com/apenugon/rattle-dinero) - Formally verified port of `dinero.js` built on `rattle-fin`.
- [rattle-fin](https://github.com/apenugon/rattle-fin) - Verified foundational finance and accounting library (0 axioms, 0 proof holes): money, allocation, ledger, lots, and settlement.
- [rattle-finance](https://github.com/dalangdalang934/rattle-finance) - Offline fixed-point finance library and CLI (fees, P&L, break-even, DCA, moving averages, drawdown).
- [rattle-https-tls](https://github.com/martinshane/rattle-https-tls) - HTTPS and TLS client for Anthropic's Rattle programming language. TLS by BearSSL, with proofs for the HTTP/1.1 and JSON parsers written in Rattle.
- [rattle-ledger](https://github.com/relationalproof/rattle-ledger) - Formally verified double-entry bookkeeping ledger kernel in Rattle and AnTT.
- [rattle-ledger](https://github.com/aahmed-se/rattle-ledger) - A BookKeeper-inspired replicated ledger in Rattle with quorum proofs, three bookies and process recovery tests.
- [rattle-orderbook](https://github.com/dalangdalang934/rattle-orderbook) - Offline order book simulator for market depth, partial fills, VWAP, and slippage.
- [rattle-seeds](https://github.com/apenugon/rattle-seeds) - Pure-Rattle verified foundational libraries for `maraca.dev` (`http`, `tls13`, `x25519`, `chacha20poly1305`, `hmac`, `sha256`, etc.).
- [rattle-sha3](https://github.com/mikekelly/rattle-sha3) - SHA-3 and SHAKE (FIPS 202) in Rattle ported from SymCrypt's verified Rust, with AnTT Keccak/sponge proofs.
- [Rattle-Solana-Client](https://github.com/RattleSolana/Rattle-Solana-Client) - Experimental Solana validator client written in Rattle.
- [rattle-spliit](https://github.com/apenugon/rattle-spliit) - Formally verified port of Spliit expense splitting and reimbursement solver built on `rattle-fin`.
- [rattle-tls](https://github.com/0xMassi/rattle-tls) - Experimental zero-FFI TLS 1.3 + HTTP/2 client (with Chrome 158 wire emulation) and formally verified crypto primitives in Rattle.
- [rattlecolator](https://github.com/Mizd1r/rattlecolator) - toly's Percolator, written in Anthropic's Rattle, running on Solana. Perps on any Solana token with isolated insurance funds.
- [rattlesnake](https://github.com/BastianMIllan/rattlesnake) - Solana sBPF interpreter proved equal to a formal sBPF specification and differential-tested against Agave 4.3.2.
- [rs_merkle-rattle](https://github.com/jiayaoqijia/rs_merkle-rattle) - Merkle trees, proofs, and multiproofs in Rattle with AnTT verification.
- [sbox-lut3](https://github.com/claykrs/sbox-lut3) - Minimum 3-input LUT (`vpternlog`/`LOP3`) crypto S-box and Ascon circuits with a Rattle/AnTT proof down to machine code.
- [sidewinder](https://github.com/oddurs/sidewinder) - Formally verified AVX2 ChaCha20 (RFC 8439) in Rattle and AnTT.
- [Solizardking/Crust](https://github.com/Solizardking/Crust) - Proof-oriented Rust-inspired blockchain programming language and stdlib with AnTT and Lean proofs.
- [subtle-rattle](https://github.com/jiayaoqijia/subtle-rattle) - Port of Rust's `subtle` crate in Rattle providing branchless mask comparisons and choices with AnTT proofs.
- [terminal-zero](https://github.com/RitOnchain/terminal-zero) - Self-hosted Bloomberg-style financial research terminal in Rattle aggregating free market and macro data sources.
- [tradingagents-rattle](https://github.com/henryzhangpku/tradingagents-rattle) - Multi-agent financial research tool (portfolio risk, equity analysis, DCF valuation) with Rattle/AnTT modules.
- [zec-client](https://github.com/zecclient/zec-client) - Performance-first Zcash desktop client for Windows. Make shielded payments, track portfolios, explore on-chain markets and review cross-chain swaps through 1Click.

## Libraries & Runtimes

- [alexvresearch/rattle-parallel](https://github.com/alexvresearch/rattle-parallel) - Parallel collections and algorithms for Rattle with reusable CPU workers and ordered pipelines.
- [anbani](https://github.com/anbani/anbani) - Georgian alphabet and language toolkit including a verified Rattle/AnTT package (`packages/rattle/anbani`).
- [argsmith](https://github.com/freakynit/argsmith) - Command-line argument parser for Rattle with flags, typed values, subcommands, and generated help.
- [base32-rattle](https://github.com/jiayaoqijia/base32-rattle) - Base32 encoder/decoder in eleven alphabets with AnTT proofs.
- [beads_rattle](https://github.com/Dicklesworthstone/beads_rattle) - Rattle port of `beads_rust` (`br`) with AnTT specs proved per command and differential tests against `br`.
- [bwa-rattle](https://github.com/xuzhougeng/bwa-rattle) - Reimplementation of `bwa mem` in Rattle targeting byte-for-byte stdout compatibility with bwa v0.7.19 (`0.7.19-r1273`).
- [chigwell/rattlex-markdown](https://github.com/chigwell/rattlex-markdown) - Markdown parser and renderer in Rattlex for the `rxmd` ecosystem.
- [chigwell/rattlex-markdown-ast](https://github.com/chigwell/rattlex-markdown-ast) - Markdown AST library in Rattlex for the `rxmd` ecosystem.
- [chigwell/rattlex-markdown-cli](https://github.com/chigwell/rattlex-markdown-cli) - Markdown CLI tool in Rattlex for the `rxmd` ecosystem.
- [chigwell/rattlex-markdown-html](https://github.com/chigwell/rattlex-markdown-html) - Markdown-to-HTML library in Rattlex for the `rxmd` ecosystem.
- [chigwell/rattlex-unicode](https://github.com/chigwell/rattlex-unicode) - Unicode utilities in Rattlex for the `rxmd` ecosystem.
- [clasp](https://github.com/clasp-rt/clasp) - Experimental zero-dependency, formally verified CLI argument parser for Rattle (static and dynamic APIs).
- [codeql-rattle](https://github.com/flisk-sh/codeql-rattle) - Unofficial community Rattle checks that report to GitHub Code scanning via SARIF. Not made or endorsed by GitHub, the CodeQL team or the Rattle authors.
- [coilback](https://github.com/iluebbe/coilback) - Hex and Base64 per RFC 4648, with a proved round trip and a strict Base64 decoder that takes only what the encoder writes.
- [coilbig](https://github.com/iluebbe/coilbig) - Integers of any size, signed and unsigned, proved to give the exact result, also for division, modular powers and decimal text. Multiplies by the school method.
- [coildate](https://github.com/iluebbe/coildate) - Gregorian calendar dates with proved day numbering, weekdays, and ISO 8601 reading and writing.
- [coildiff](https://github.com/iluebbe/coildiff) - Myers' diff of two lists, proved to turn one into the other and that no edit script is shorter.
- [coilmend](https://github.com/iluebbe/coilmend) - Reed-Solomon codes over bytes, as QR codes use them, with proved contracts for parity and for mending errors and gaps up to the code's limit.
- [coilregex](https://github.com/iluebbe/coilregex) - Regular expressions on bytes with a search that never backtracks, proved to find the first match and its longest end.
- [coilroute](https://github.com/iluebbe/coilroute) - Dijkstra's shortest paths, proved to return a route that exists and that none is cheaper. The running time is not proved.
- [coiltile](https://github.com/iluebbe/coiltile) - QR code encoder proved to draw the standard's picture in the smallest version that fits, from which a specified reader gets the text back.
- [encoding_rs-rattle](https://github.com/jiayaoqijia/encoding_rs-rattle) - Port of all 40 WHATWG web encodings in Rattle matching the `encoding_rs` interface, proved against the spec.
- [fixedbitset-rattle](https://github.com/jiayaoqijia/fixedbitset-rattle) - Port of Rust's `fixedbitset` crate in Rattle with bit-by-bit AnTT proofs.
- [gjc-rattle](https://github.com/yazzang-homelab/gjc-rattle) - Formally verified AVX2 SIMD hot paths for `gajae-code`, benchmarked against Bun/TS and Rust.
- [itertools-rattle](https://github.com/jiayaoqijia/itertools-rattle) - Iterator adaptors ported from Rust `itertools` to Rattle with AnTT proofs.
- [jeo-bot](https://github.com/akillness/jeo-bot) - JEO SuperAgent Secretary Bot framework — jeo-code structure re-architected in Rust with a Rattle (.rt/.antt) verified core.
- [lastcopy](https://github.com/moelsaka01/lastcopy) - Duplicate-file cleaner whose removal planner is proved in Rattle/AnTT never to delete the last copy.
- [lexical-core-rattle](https://github.com/jiayaoqijia/lexical-core-rattle) - Integer and float decimal parsing and formatting in Rattle matching `lexical-core`, with AnTT proofs.
- [memchr-rattle](https://github.com/jiayaoqijia/memchr-rattle) - Port of Rust's `memchr` crate in Rattle with AVX2 byte/substring search proved in AnTT.
- [num-bigint-rattle](https://github.com/jiayaoqijia/num-bigint-rattle) - Port of Rust's `num-bigint` arbitrary-precision integer crate in Rattle with AnTT arithmetic proofs.
- [otp-rattle](https://github.com/jaher/otp-rattle) - Erlang/OTP core runtime and behaviours modelled and proved in AnTT.
- [pathdiff-rattle](https://github.com/jiayaoqijia/pathdiff-rattle) - Relative-path computation in Rattle matching `pathdiff`, proved for Linux paths.
- [rally](https://github.com/KiwiPopLLC/rally) - Command-line argument parsing and help generation library for Rattle.
- [rastro](https://github.com/KiwiPopLLC/rastro) - Structured events and spans library for tracing Rattle programs.
- [ratgrep](https://github.com/saromanov/ratgrep) - ripgrep-compatible file search CLI written in Rattle.
- [ratterm](https://github.com/KakiGit/ratterm) - `crossterm`-style terminal I/O library for Rattle.
- [Rattle-Code](https://github.com/RattleBloodTools/Rattle-Code) - An open-source, native code editor built with Rattle, designed for performance, reliability, and a lightweight development experience. Currently under active development.
- [rattle-demos](https://github.com/wurly200a/rattle-demos) - Three versions of one Rattle program: how code, contracts and proofs change together.
- [rattle-frost](https://github.com/keithadler/rattle-frost) - A frost-style review layer for Rattle programs: what the proofs allow in plain English, capability diffs, policy, signed approvals, and seccomp filters from the proof.
- [rattle-graph](https://github.com/0xR3da/rattle-graph) - Graph algorithms and CSR data structures in Rattle with machine-checked row-degree proofs and a Python Dijkstra reference checker.
- [rattle-hangul](https://github.com/kmsk99/rattle-hangul) - Formally verified Korean (Hangul) utilities ported from `toss/es-hangul`.
- [rattle-idea](https://github.com/thegoat-cipher/rattle-idea) - RQ1 working set: stack-bounded total correctness (new home).
- [rattle-libs](https://github.com/johnpyp/rattle-libs) - Monorepo of standalone Rattle libraries, command-line tools, and examples built with Bazel.
- [rattle-linalg](https://github.com/0xR3da/rattle-linalg) - Linear algebra library in Rattle with machine-checked exact u8-to-u32 widening dot products and 2x2 matrix-vector products.
- [rattle-queue](https://github.com/MacHatter1/rattle-queue) - Experimental in-memory queue with expiring leases and checked per-job receipt contracts.
- [rattle-roaringbitmap](https://github.com/OnlyMyRailgun/rattle-roaringbitmap) - A 32-bit Roaring bitmap library with AnTT proofs that switching between arrays and bitmaps preserves set membership.
- [rattle-stack/core](https://github.com/rattle-stack/core) - Rattle utility libraries with AnTT contracts (IEEE reciprocal square roots, wire-order byte reads/writes, bounded spans).
- [rattle-tckn-iban](https://github.com/berkayvuran/rattle-tckn-iban) - Turkish ID (TC Kimlik No) and IBAN validators with machine-checked proofs.
- [rattle-tensor](https://github.com/alexvresearch/rattle-tensor) - N-dimensional tensor library in Rattle with matrix products, elementwise math, and proved contracts.
- [rattle-utf8](https://github.com/maxjski/rattle-utf8) - AVX2 UTF-8 validator in Rattle with AnTT proofs and reproducible x86-64 Linux benchmarks.
- [Rattle-vs-Rust-adventure](https://github.com/xiaohuangbo/Rattle-vs-Rust-adventure) - Rattle edition of the crab-fishing adventure game 《钓蟹大冒险》.
- [rattle-wasm](https://github.com/VarunChopra261/rattle-wasm) - WebAssembly plugin runner in Rattle proved to isolate plugins within their own memory.
- [rattle-wasm-runtime](https://github.com/saggl/rattle-wasm-runtime) - WebAssembly 1.0 decoder in Rattle with AnTT proofs.
- [rattlepack](https://github.com/ananjaemin/rattlepack) - React Native build tools for Apple Silicon with a native Rattle resolver, incremental graphs, checked linking and local HMR.
- [rattleR](https://github.com/oryxonchain/rattleR) - An experimental port of selected R operations to Rattle, with GNU R reference tests and a machine-checked proof for a sample mean.
- [rattlery/seeds](https://github.com/rattlery/seeds) - Proved Rattle dependency libraries including SHA-256, JSON, CSV, Base64, hex, UUID, and semver.
- [rattlex-difflib](https://github.com/chigwell/rattlex-difflib) - Sequence comparison and patch generation library in Rattlex/Rattle with a CPython interface.
- [ratwc](https://github.com/saromanov/ratwc) - SIMD-accelerated parallel `wc` implementation in Rattle with a formally verified SIMD matching kernel.
- [rift](https://github.com/KiwiPopLLC/rift) - Typed errors and error reporting library for Rattle.
- [safe-rename](https://github.com/FilippTrigub/safe-rename) - Batch file renamer with a machine-checked proof that rename plans never overwrite or lose files.
- [wasmparser-rattle](https://github.com/jiayaoqijia/wasmparser-rattle) - Incremental WebAssembly core module reader/validator in Rattle with AnTT proofs.

## AnTT Formal Verification

Projects focused primarily on AnTT specifications, models, and proofs (`.antt`) rather than full Rattle applications:

- [ANRGUSC/stateright-frontends](https://github.com/ANRGUSC/stateright-frontends) - Experimental multi-language verification harnesses (including Rattle) targeting Stateright.
- [antt2lean](https://github.com/ANRGUSC/antt2lean) - Experimental AnTT-to-Lean 4 translator and independent proof checker.
- [audreyt/kami-press](https://github.com/audreyt/kami-press) - Portable zero-PII periodical press kit backed by a Bend-verified AnTT shipping-decision kernel.
- [btc-pq-antt](https://github.com/quantumkets385/btc-pq-antt) - Executable AnTT formal models of Bitcoin BIP-363 SHRINCS multi-key state binding.
- [coldrattle](https://github.com/augustesirois/coldrattle) - Quantum-safe Solana vault proved in AnTT down to sBPF bytes.
- [definitely-proved](https://github.com/ndokutovich/definitely-proved) - External machine-checked Rattle/AnTT contract specifications for Rust libraries.
- [formspec](https://github.com/shiqimei/formspec) - Requirements DSL in Rattle that generates AnTT contracts for proving implementations against explicit assumptions.
- [four-color-theorem](https://github.com/AntoniovanDijck/four-color-theorem) - Interactive Four Color Theorem checker implemented in Rattle with 931 `.antt` proof files.
- [kixel-ai/klaw](https://github.com/kixel-ai/klaw) - Exhaustive breadth-first model checker for pure Rust state machines with Rattle/AnTT fixtures.
- [lean-like-language](https://github.com/Robertorosmaninho/lean-like-language) - A second kernel for Lean 4, in Rust and proved memory-safe by Rattle. Re-checks Lean proofs 2× faster than Lean's own checker. Experimental.
- [MuncleUscles/pnp.fun](https://github.com/MuncleUscles/pnp.fun) - Open AI-agent research on post-quantum Ethereum, P vs NP, and Yang–Mills with AnTT and Lean artifacts.
- [percolator-antt](https://github.com/aeyakovenko/percolator-antt) - Percolator perpetuals protocol functional models and user-promise proofs in AnTT (ported from `percolator-lean`).
- [pico-proof-compare](https://github.com/aosen-xiong/pico-proof-compare) - Cross-system comparison of PICO calculus mechanizations across seven verification systems including AnTT.
- [Prattle](https://github.com/Mikolaj/Prattle) - Haskell-based prototype and property specification generator targeting AnTT (early experimental v0.1).
- [proofloop](https://github.com/vpetreski/proofloop) - Agentic workflow where Claude writes code and proofs checked by the AnTT kernel.
- [proven-fizzbuzz](https://github.com/g-br-l/proven-fizzbuzz) - Modulo-free FizzBuzz machine-checked to match its definition for every `n`.
- [rattle-json-ratchets](https://github.com/MuncleUscles/rattle-json-ratchets) - Verified RFC 8259 JSON parser race and AnTT soundness arena.
- [rattle-lean](https://github.com/duckki/rattle-lean) - Lean port of the Rattle language semantics from AnTT.
- [rattle-nix](https://github.com/tomasz-feliksik/rattle-nix) - Unofficial Nix flake for Anthropic's Rattle compiler and the AnTT proof assistant.
- [rattle-ptx](https://github.com/AjayCSE29/rattle-ptx) - Formal NVIDIA PTX 8.0+ model and compiler/runtime specifications written in AnTT.
- [svm-antt](https://github.com/aeyakovenko/svm-antt) - Solana runtime model (accounts, commit, CPI, SPL, traces) and sBPF v3 compiler/ISA work in AnTT.
- [td-solver-rattle](https://github.com/ManuelLerchner/td-solver-rattle) - Verified side-effecting top-down solver for abstract interpretation in AnTT.
- [verified-trajectories](https://github.com/allwinlucious/verified-trajectories) - Trajectory generation proved correct: math in Lean, code in Rattle, tested against Ruckig.
- [vox](https://github.com/querygraph/vox) - Verified parallel programming in OxCaml with AnTT and Lean, including the Aurox library and `vox` CLI.
- [wcook04/practical-formal-verification](https://github.com/wcook04/practical-formal-verification) - Formal verification research workflow prototype combining Dafny, Lean, Rattle, and AnTT.

## Rattle & AnTT Tooling

Tooling repositories that themselves contain `.rt` and/or `.antt` code or fixtures:

- [akz4ol/agentlint](https://github.com/akz4ol/agentlint) - Supply-chain security scanner for AI agent configs (Claude Code, Cursor, CLAUDE.md) with Rattle/AnTT verification artifacts.
- [antlr/grammars-v4](https://github.com/antlr/grammars-v4) - ANTLR v4 grammar collection including a Rattle grammar and sample `.rt` programs (`rattle/`).
- [archiet-guard](https://github.com/Archiet-Ltd/archiet-guard) - Requirements traceability tool for Rattle that identifies requirements lacking contracts or tests.
- [baby-rattle-types](https://github.com/punnerud/baby-rattle-types) - Multi-language comment-based numeric type and proof checker backed by AnTT and Rattle verification crates.
- [cargo-antt](https://github.com/GavinRay97/cargo-antt) - Formal verification tool for safe Rust using Aeneas and AnTT dependent type theory with Rust-native contracts.
- [Charmer](https://github.com/Tracework1/Charmer) - Cross-platform Node.js preflight checker for auditing Rattle contracts without installing the full Linux compiler.
- [checker](https://github.com/openrattle-base/checker) - L0 bounded contract checker, openrattle CLI and proof-receipt format. Not the Rattle compiler; a receipt is not a proof.
- [chigwell/cookiecutter-rattlex-package](https://github.com/chigwell/cookiecutter-rattlex-package) - Cookiecutter template generating Rattlex libraries with contracts, tests, and `rpack` dependencies.
- [chigwell/rattlex-python](https://github.com/chigwell/rattlex-python) - Build tool for native CPython extensions from Rattlex with generated bindings and typed wheels.
- [claim-checker](https://github.com/teamsylas-local/claim-checker) - Claim checker for Oracle code written in Rattle that reports settled, refused, or malformed claims.
- [ij-rattle](https://github.com/jonnyzzz/ij-rattle) - Unofficial Rattle and AnTT plugin for IntelliJ-based IDEs and source of Ratchet IDE.
- [maraca](https://github.com/apenugon/maraca) - Package manager, native build driver, and proof auditor for Rattle and AnTT with a verified example crate.
- [port-to-rattle-anything](https://github.com/NicolasBecasAzagra/port-to-rattle-anything) - Unofficial agent skill for porting programs to Rattle, comparing behavior, and proving contracts.
- [PyRattle](https://github.com/QuicqDev/PyRattle) - Run compiled Rattle programs from Python using text or JSON over standard I/O.
- [rack](https://github.com/rattlerack/rack) - Package manager and build tool with a prebuilt toolchain for x86-64 Linux and Macs (Apple silicon, macOS 27 or later), and a registry that checks proofs (experimental).
- [rat](https://github.com/querygraph/rat) - Package manager for Rattle that checks versions against contracts.
- [rattle-agent](https://github.com/wantedvikas/rattle-agent) - GitHub Codespaces setup and Claude Code skill for running Rattle and writing AnTT proofs.
- [rattle-anything](https://github.com/fatihuzuntas/rattle-anything) - Workflow to port code to Rattle, compare against the original, and prove its contracts.
- [rattle-anything](https://github.com/gokulanand-art/rattle-anything) - An AI-accessible, proof-aware software migration and verification platform built around Rattle and AnTT.
- [rattle-assure](https://github.com/EuanSmith2/rattle-assure) - Checker for catching faked or weakened Rattle/AnTT proofs generated by agents.
- [rattle-audit](https://github.com/dhruvildarji/rattle-audit) - Lists what a human still needs to review in a proved Rattle program and flags weak contracts.
- [rattle-CI-CD-Kit](https://github.com/Ace4rr/rattle-CI-CD-Kit) - Pinned OCI toolchain, zero-dependency orchestrator, and formal proof CI/CD quality gates for Rattle projects.
- [rattle-couplet](https://github.com/notrabbits/rattle-couplet) - Unofficial tool checking whether a Rattle function's `ensures` contract uniquely determines its output.
- [rattle-docker](https://github.com/burkestar/rattle-docker) - Build Rattle code using Docker.
- [rattle-fmt](https://github.com/saadfikri/rattle-fmt) - Zero-dependency code formatter for Rattle.
- [rattle-frost](https://github.com/apenugon/rattle-frost) - Capability review and seccomp CLI for Rattle crates, ported to Rattle with AnTT proofs.
- [rattle-guard](https://github.com/Krshs90/rattle-guard) - Static TCB and contract auditor for Rattle with a Rust CLI, GitHub Action (SARIF), and browser auditor.
- [rattle-intellij-plugin](https://github.com/ptmt/rattle-intellij-plugin) - Unofficial IntelliJ Platform plugin for Rattle (`.rt`) and the AnTT proof assistant (`.antt`).
- [rattle-kit](https://github.com/bordumb/rattle-kit) - Assurance toolkit for anthropics/rattle: automated TCB/axiom auditing, x86-run differential fuzzing, and a verified-core + attested-boundary demo.
- [rattle-lsp](https://github.com/wamra/rattle-lsp) - Language server for `.rt` files with definitions, references, hover contracts, call hierarchy, and rename.
- [rattle-on](https://github.com/xiaolai/rattle-on) - Development server for engineers and coding agents that checks executable Rattle models and tests real implementations against the same cases.
- [rattle-playground (jedipunkz)](https://github.com/jedipunkz/rattle-playground) - Browser/container playground for Rattle and AnTT.
- [rattle-pm](https://github.com/Zdgsd/rattle-pm) - Lockfile-first package manager prototype (v0) for Rattle with AnTT contract-diff demo fixtures.
- [rattle-prebuilt](https://github.com/Abreto/rattle-prebuilt) - Unofficial Rattle compiler builds for x86-64 Linux (AVX2) · 可复现构建、免 sudo 安装与中文入门.
- [rattle-registry](https://github.com/papaonlegs/rattle-registry) - Lightweight static Bazel-compatible module registry for Rattle packages with bundled `.rt`/`.antt` fixtures.
- [rattle-stack/tools](https://github.com/rattle-stack/tools) - Developer tools for Rattle and AnTT: project scaffolding, contract diffing, proof failure reader, and VS Code support.
- [rattle-tab](https://github.com/yacinealloul/rattle-tab) - Rattle's proof checker (AnTT) compiled to WebAssembly: paste a proof, your browser checks it. Unofficial.
- [rattle-toolchain](https://github.com/ngomes82/rattle-toolchain) - Ubuntu 24.04 Docker build and proof checks for Rattle and AnTT on Linux amd64.
- [rattle-toolchain](https://github.com/rattle-tools/rattle-toolchain) - Precompiled Rattle toolchain for Docker and CI/CD with formal proof verification.
- [rattle-toolchain](https://github.com/ngmisl/rattle-toolchain) - Podman/Docker image of Anthropic's Rattle compiler, bootstrapped from source once and reused anywhere. Unofficial.
- [rattle-wasm](https://github.com/justbecauselabs/rattle-wasm) - Runs Anthropic's Rattle path tracer modules in the browser via a Rust-to-Wasm port.
- [rattle-windows-compiler](https://github.com/olekspa/rattle-windows-compiler) - Unofficial native Windows x64 port of Anthropic's Rattle compiler and AnTT toolchain. Work in progress.
- [rattle-workshop](https://github.com/pete-builds/rattle-workshop) - Tested container recipe for building Rattle with notes and sample `.rt`/`.antt` programs.
- [rattlebell](https://github.com/rattlebell/rattlebell) - Package manager (`bell`) and registry (`rattlebell.com`) for Rattle.
- [rattlecage](https://github.com/offlineartisan/rattlecage) - Agent skills, tools, and portable AnTT proofs for optimizing DSP code with Rattle.
- [rattlekit](https://github.com/ohernandezdev/rattlekit) - Unofficial LSP, editor integrations (VS Code, Neovim, Helix, Zed, Emacs, JetBrains), and linter.
- [Rattler](https://github.com/RattleSolana/Rattler) - Toolkit for building, testing, and verifying Solana programs written in Rattle.
- [rattlery/core](https://github.com/rattlery/core) - Shared core for the `rtly` package manager and Rattlery registry (manifest, cache keys, signatures, trust rules).
- [renaesop/rattlebuild](https://github.com/renaesop/rattlebuild) - Rattle-built native and WebAssembly bundler for JavaScript, TypeScript, JSX, and CSS.
- [rox](https://github.com/querygraph/rox) - Tooling for proving properties about ordinary Rust code using Rattle and AnTT.
- [saadfikri/rattle-proof-coverage](https://github.com/saadfikri/rattle-proof-coverage) - Proof coverage badge generator for Rattle repositories scanning contracts and generating shields.io badges.
- [sidefang](https://github.com/Maokami/sidefang) - Neovim plugin and resolver for navigating between Rattle contracts and AnTT proofs.
- [sublime-rattle](https://github.com/aahmed-se/sublime-rattle) - Rattle (.rt) syntax highlighting for Sublime Text 4, including contracts and embedded AnTT expressions.
- [swl-rattle](https://github.com/Silent-Wolf-Labs/swl-rattle) - An unofficial build of Anthropic's Rattle for x86-64 Linux.
- [unrattle](https://github.com/wnzai/unrattle) - Converts Rattle (`.rt`) repositories into standard Rust Cargo projects.
- [vscode-rattle](https://github.com/rattle-foundation/vscode-rattle) - VS Code extension for Rattle and AnTT featuring syntax highlighting, inline proof goals, counterexamples, LSP, and formatting.
- [xiaolai/faber](https://github.com/xiaolai/faber) - CLI-first cross-platform UI verification and live VM/device workbench with Rattle/AnTT modules.

## Compiler Forks & Ports

- [14c4/rattle-gpu](https://github.com/14c4/rattle-gpu) - Proof-producing NVIDIA PTX GPU backend for Rattle with AnTT proofs.
- [a64-crosscheck](https://github.com/ethaenall/a64-crosscheck) - Cross-checker for Rattle ARM64 machine code using Lean, native hardware, and differential compiler tests.
- [bend2rattle](https://github.com/audreyt/bend2rattle) - Translator from Bend 2 programs and laws into Rattle code and AnTT specifications.
- [bruce3401/rattle-arm64](https://github.com/bruce3401/rattle-arm64) - Experimental Apple Silicon ARM64/NEON fork of Anthropic's Rattle compiler.
- [christopherowen/rattle-arm64](https://github.com/christopherowen/rattle-arm64) - Community fork porting Anthropic's Rattle compiler to ARM64.
- [cykaan/rattle-tr](https://github.com/cykaan/rattle-tr) - Turkish-maintained fork of Rattle with localized docs and proved stdlib modules.
- [danger](https://github.com/JackDanger/danger) - Rust- and Rattle-compatible language fork experimenting with TLA+ and P-style formal modeling.
- [ever-guild/rattle](https://github.com/ever-guild/rattle) - Research fork of Anthropic's Rattle with prebuilt compilers and reproducible CI experiments.
- [guizo](https://github.com/cfigueiroa/guizo) - Independent experimental, unaudited fork of `anthropics/rattle` renamed to Guizo, recording fault fixes with regression tests.
- [Hipatia](https://github.com/aggregat-4-cl/Hipatia) - Experimental native Rattle compiler and automated theorem prover combining E-Graph equality saturation with ABI tests.
- [irvinebroque/rattle](https://github.com/irvinebroque/rattle) - Fork of Rattle adding export of checked Rattle functions to WebAssembly.
- [lean-rattle](https://github.com/Lean-Client/lean-rattle) - Experimental Rattle MIR to Solana sBPF compiler, LiteSVM examples and reproducible Lean vs Rattle benchmarks for the validator client, AMM v2 and Fair Launch.
- [New1Direction/rattle](https://github.com/New1Direction/rattle) - Unofficial fork of Rattle and AnTT bundling `rattle-gate` v0.7.0.
- [OpenRattle](https://github.com/Tom-R-Main/OpenRattle) - Independent Apache-2.0 community fork of Rattle, AnTT, and `x86-model`.
- [orbitalronin94/rattle](https://github.com/orbitalronin94/rattle) - Rattle Ronin fork exploring reproducible Linux distribution tooling and paired benchmark release gates.
- [pmarreck/rattle](https://github.com/pmarreck/rattle) - Research fork of Rattle aiming for proved correctness, determinism, and CPU/memory cost bounds.
- [rattle](https://github.com/disturbing/rattle) - Opinionated fork of `anthropics/rattle` focused on language efficiency (tree counts truncated).
- [rattle](https://github.com/second-state/rattle) - Fork of `anthropics/rattle` adding a WebAssembly compiler target (tree counts truncated).
- [rattle (openrattleorg)](https://github.com/openrattleorg/rattle) - Active community-governed fork of `anthropics/rattle` accepting human and AI contributions.
- [rattle (rattle-foundation)](https://github.com/rattle-foundation/rattle) - Independent community fork providing Linux and Windows downloads.
- [rattle (rattlelang)](https://github.com/rattlelang/rattle) - Independent community fork focused on small, reviewed language, compiler, and proof changes.
- [rattle (xymoxy)](https://github.com/xymoxy/rattle) - Self-hosted native Apple Silicon (`arm64-macos`) port of the Rattle compiler and AnTT prover.
- [rattle-arm](https://github.com/NianJiuZst/rattle-arm) - Rattle-inspired verified systems language and toolchain targeting native ARM64 and x86-64.
- [rattle-arm (hcrosse)](https://github.com/hcrosse/rattle-arm) - Standalone ARM64 compiler with Mach-O/ELF64 emitters and AnTT ISA proof for Rattle.
- [rattle-arm (jiayaoqijia)](https://github.com/jiayaoqijia/rattle-arm) - Independent research port of Rattle for Apple Silicon; proofs cover MIR rather than the final arm64 executable.
- [rattle-arm64](https://github.com/Droptops/rattle-arm64) - Native AArch64 Linux research port of Rattle with AnTT certificates and concurrency proofs.
- [rattle-core](https://github.com/oxura/rattle-core) - Rattle toolchain for developers and AI agents. Build native Android apps in Rattle with a UI SDK, ARM64 compiler, hot reload, language server, MCP tools and optional formal verification (recursive git tree truncated at GitHub limit).
- [rattle-litewait](https://github.com/hoxxveny/rattle-litewait) - Unofficial lower-memory build and workflow setup for running Rattle and checking proofs on ordinary hardware.
- [rattle-mac](https://github.com/saadfikri/rattle-mac) - Packaging and pre-compiled stdlib setup for running Rattle natively on macOS Apple Silicon (ARM64).
- [rattle-mac](https://github.com/chuyu112/rattle-mac) - Experimental Rattle → Metal compiler for Apple Silicon · 六景渲染、光线追踪与形式化验证实验.
- [rattle-mpe](https://github.com/punnerud/rattle-mpe) - Work-in-progress independent fork (Rattle MPE) porting Rattle to native ARM64 macOS (Apple Silicon).
- [rattle-power](https://github.com/Scottcjn/rattle-power) - Independent research port with native backends, processor models, and AnTT proofs for POWER (`ppc64le`), ARM64, macOS, and MIPS64.
- [rattle-wasm (by77er)](https://github.com/by77er/rattle-wasm) - WebAssembly backend compiling Rattle MIR to `.wasm` with an AnTT preservation proof (research project).
- [rattle-wasm (davesnx)](https://github.com/davesnx/rattle-wasm) - Fork adding a WebAssembly codec checked against MIR and the pinned core suite.
- [rattle-windows](https://github.com/qubitpage/rattle-windows) - Unofficial fork building native Windows (`.exe`), Android (`.apk`), ARM64 Linux, and macOS programs.
- [Rattle-Wins-11](https://github.com/dreman1166-maker/Rattle-Wins-11) - Windows-native backend port of Anthropic's Rattle programming language.
- [rattle2rust](https://github.com/ANRGUSC/rattle2rust) - Translator from scalar Rattle to `no_std` Rust with RV32 machine-code validation via RV2Lean.
- [rattlec](https://github.com/RattleSolana/rattlec) - Standalone compiler translating Rattle programs directly to deployable Solana sBPF v3 ELF binaries without LLVM.
- [rattled](https://github.com/embedder-dev/rattled) - Embedded firmware verification fork of `anthropics/rattle` with NUCLEO-H563ZI showcase firmware (tree counts truncated).
- [rattlex](https://github.com/chigwell/rattlex) - Maintained fork of Rattle focused on formal verification and a verified backend.
- [research-ag/rattle-wasm](https://github.com/research-ag/rattle-wasm) - Fork adding `mir_to_wasm` WebAssembly compilation and a proved ICRC-1 ledger example.
- [SmitVadodariya/rattle](https://github.com/SmitVadodariya/rattle) - Fork of Rattle adding a native Win64 compatibility lane.
- [tekkenking/rattle-relay](https://github.com/tekkenking/rattle-relay) - Independent fork of Rattle advancing whole-program formal verification for AI-generated code.
- [ts-rattle](https://github.com/pingdotgg/ts-rattle) - Experimental port of the TypeScript 7 compiler into Rattle built as an AI model stress test.
- [xiaohuangbo/rattle_for_deepseek_harness](https://github.com/xiaohuangbo/rattle_for_deepseek_harness) - Rattle CN: Simplified Chinese maintained fork merging `openrattleorg/rattle`.

## Exercises, Books & Benchmarks

Repositories with real `.rt` and/or `.antt` source programs:

- [antt-eats-lean](https://github.com/firstpair/antt-eats-lean) - AnTT Eats Lean — Formal Verification with AnTT and Lean, by Alexy Khrabrov.
- [awesome-rattle](https://github.com/Beig-Rules/awesome-rattle) - A-to-Z guide to Rattle contracts and AnTT proofs (English + Persian) with seven contract crates compiled and proved via rattleup.
- [chartless](https://github.com/ravistakumar/chartless) - A benchmark of how well coding agents work in a language they have never seen: 44 proof tasks in AnTT, judged by AnTT's own checker, with and without a skill. Control agents and shortcut scans included.
- [doxa-labs/rattle-coffee-bench](https://github.com/doxa-labs/rattle-coffee-bench) - Reproducible benchmark suite and data evaluating the Rattle language.
- [LiShuMing/xlab](https://github.com/LiShuMing/xlab) - Systems programming research lab containing verified Rattle kernel experiments (`labs/verified-kernels/`).
- [Oracle](https://github.com/teamsylas-local/Oracle) - Integer toy-world simulation and measurement reporter with a Rattle implementation.
- [rattle-and-agent-skills](https://github.com/rattle-tools/rattle-and-agent-skills) - Examples of using Rattle to specify and prove enforceable behavioral policies for Agent Skills.
- [rattle-bench](https://github.com/CS21B043/rattle-bench) - Reproducible benchmarks comparing Rattle against C, Rust, Java, and Python.
- [rattle-bench](https://github.com/weklund/rattle-bench) - Apples-to-apples benchmark and claim audit of Anthropic's Rattle language vs idiomatic optimized Rust.
- [rattle-bench (apenugon)](https://github.com/apenugon/rattle-bench) - Head-to-head benchmarks of 14 Rattle primitives against crates.io crates and Rust `std`.
- [Rattle-Book](https://github.com/lordxmen2k/Rattle-Book) - *Rattle: A Beginner's Book of Proofs* with hundreds of companion `.rt` and `.antt` examples.
- [rattle-example](https://github.com/luojia65/rattle-example) - Example project written in Rattle (WTFPL licensed).
- [rattle-famous-bugs](https://github.com/artempartos/rattle-famous-bugs) - Eleven famous bugs (Heartbleed, CrowdStrike, Ariane 5, goto fail, Therac-25) ported to Anthropic's Rattle. The compiler refuses each one at the line that caused it; the fix proves.
- [rattle-guide](https://github.com/ChinmayBhattt/rattle-guide) - A simple, beginner-friendly step-by-step guide, documentation, diagrams, and starter template to learn Anthropic's Rattle programming language and AnTT proof assistant.
- [rattle-lab](https://github.com/modimorph/rattle-lab) - Measured Rattle inference kernels and reproducible CPU experiments.
- [rattle-llm-eval](https://github.com/EricFinland/rattle-llm-eval) - 20-task LLM benchmark for writing verified Rattle/AnTT code.
- [rattle-playground](https://github.com/Divij-Bhoj/rattle-playground) - Prove your first Rattle program in a free GitHub Codespace: prebuilt compiler, starter proofs, one click. Unofficial.
- [Rattle-Two-Languages](https://github.com/valorisa/Rattle-Two-Languages) - Guide en français et exemples exécutables sur les deux langages nommés Rattle : le langage vérifié d'Anthropic (contrats requires/ensures, preuves AnTT) et l'esolang à commandes d'un caractère.
- [rattle-vs-rust](https://github.com/iiviie/rattle-vs-rust) - Runtime, build time, memory, and backend comparisons between Rattle and Rust.
- [rattlebench](https://github.com/rattle-stack/rattlebench) - Coding-agent benchmark suite of small Rattle verification challenges.
- [RATTLEd](https://github.com/SuarezPM/RATTLEd) - Collection of Rattle and AnTT verification studies testing proof specifications and failure modes.
- [rattlings](https://github.com/fkodom/rattlings) - Rustlings-style small exercises for learning Rattle and AnTT.
- [sasso-rattle](https://github.com/momiji-rs/sasso-rattle) - Rust vs. Rattle benchmarks for `sasso` with machine-checked AnTT contracts.
- [understanding-rattle](https://github.com/Devanshupardeshi/understanding-rattle) - The build-rattle skill helps AI agents build complete Rattle applications with 11 chapters, a Rattle CLI, and AnTT proofs for its allocation logic.
- [voxel-garage](https://github.com/bebuu-998/voxel-garage) - Side-by-side voxel car rendering comparison across Rattle, Blood, and Rust.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.
