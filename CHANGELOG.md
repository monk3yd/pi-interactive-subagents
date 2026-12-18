# Changelog

All notable changes to this fork will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Widget styling & `/subagents` command**: theme-aware widget borders, a Braille spinner for running subagents, and a unified `/subagents` command for listing, viewing, and resuming child sessions.
- **Interactive Herdr resume lifecycle**: Herdr surface focus with safe interactive resume — tracks the child before focusing, deduplicates concurrent resumes of the same session, and relaunches (rather than resuming) once the pane has exited.
- **Durable completion sidecar & liveness probing**: writes `<sessionFile>.done` on clean completion so nested subagents are detected even if the end sentinel scrolls out of the pane buffer, adds a `surfaceAgentState` probe (`alive | no-agent | gone | unknown`) with a 10s startup grace window, and adds a synchronous Herdr desktop exit probe.

### Fixed
- **Dead-pane handling & nested subagent delivery**: reads 200 lines of the pane (instead of 5) when scanning for the end sentinel so noisy shell/direnv prompts cannot push it out of the sampled buffer; evicts dead-but-tracked entries across `subagent_message`, steering, and widget refresh without reporting cancellation as failure or closing a reused surface; and falls back from steer to resume (clearing stale `.done`/`.exit` sidecars first) when the target pane has already exited.

## [1.2.0]

Upstream baseline (`jordyvanvorselen/pi-interactive-subagents` `1.2.0`): Herdr desktop app support.
