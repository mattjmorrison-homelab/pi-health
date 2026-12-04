# Use Go for the pi-health watchdog binary

* Status: accepted
* Deciders: mattjmorrison
* Date: 2026-08-28

Technical Story: this repo's "go rewrite" PR (#2, merged 2026-08-28), which replaced the original `health-check.sh` bash script with a Go binary. The decision itself was never written down at the time; this ADR documents it retroactively based on the reasoning the implementation itself reflects.

## Context and Problem Statement

`pi-health` is a watchdog that runs standalone on `pi1.local`, an old, resource-constrained single-board computer (ARMv6 — the original Raspberry Pi 1 chip, older and weaker than the arm64 Pi 5s used elsewhere in this homelab). It originally shipped as a plain bash script (`health-check.sh`) and was later rewritten in Go. What language/runtime should a tiny, periodic watchdog binary like this actually be built in, given pi1's constraints?

## Decision Drivers

* Must cross-compile cleanly for `linux/arm`, `GOARM=6` — pi1's actual, older instruction set, not the arm64 used by this homelab's newer Pi 5 nodes.
* Deployment is a single binary copied to the Pi over SSH (see `deploy.sh`) — no package manager, no runtime install step on the target device.
* The actual workload is trivial: one HTTP GET, occasionally one HTTP POST, a small state file, run once every 2 minutes by a systemd timer (not a long-running daemon).
* Whatever is chosen needs to be testable (`go test`/unit tests), since this logic now lives in `internal/watchdog` specifically to keep it testable, per this repo's own README.

## Considered Options

* Go
* C / C++
* Rust
* Keep it as a bash script

## Decision Outcome

Chosen option: "Go", because:

* Cross-compilation to pi1's ARMv6 target is a single build flag (`GOARM=6`) with no cross-toolchain or sysroot to set up. C/C++ would need a matching ARM cross-compiler and sysroot; Rust's ARMv6 target support is less first-class than ARMv7/arm64 and typically needs extra tooling.
* Go produces a single statically-linked binary (`CGO_ENABLED=0`) with no runtime dependency on the target device — copy it over SSH and run it. A dynamically-linked C/C++ binary risks a glibc mismatch against whatever's actually on pi1; a static C/C++ build takes deliberate extra effort (e.g. musl).
* The actual task — one HTTP call every 2 minutes, no concurrency, no latency sensitivity — doesn't call for Rust's core strengths (zero-cost abstraction, no GC pauses, fearless concurrency) or justify C/C++'s manual memory management for zero practical benefit at this scale.
* Go's standard library (`net/http`, `os`) covers everything this watchdog needs with no external dependencies at all — no supply-chain surface to manage for a thing running unattended on an unmonitored Pi.
* A plain bash script (the original implementation) is harder to unit test and more fragile around HTTP error handling/state-file logic than a typed, tested Go package — part of why this repo's logic was moved into a dedicated, 100%-unit-tested `internal/watchdog` package during the rewrite.

### Positive Consequences

* Single static binary deploys cleanly to a constrained, older ARM device with nothing else to install.
* Core logic is unit-testable (`internal/watchdog`), unlike the original bash script.

### Negative Consequences

* Go's garbage collector and runtime add overhead C would avoid — irrelevant here, since the process runs for a few hundred milliseconds every 120 seconds, but worth naming as the real tradeoff being accepted.
