# FrameDAG Contracts

**Single source of truth for FrameDAG protobuf/gRPC contracts.**

This repository contains protocol definitions shared by:

- `framedag` media core (`source/protos` consumer)
- `framedag-edge` Portal / Edge API (`contracts/proto` consumer)
- `framedag-platform` control plane / worker / platform agent

## Layout

```text
proto/
├── format.proto
├── access_agent.proto
├── cluster_manager.proto
├── media_hub.proto
├── platform_agent.proto
├── audio_agent.proto
├── video_agent.proto
├── webrtc_agent.proto
├── recording_agent.proto
├── streaming_agent.proto
├── sip_gateway.proto
├── internal.proto
├── node_manager.proto
├── process_agent.proto
├── framedag_common.proto
└── framedag_worker.proto
```

- `format/access/cluster/media_hub/*_agent/platform_agent`: framedag media plane and Edge Platform Agent contracts.
- `framedag_common/framedag_worker`: framedag-platform worker / control-plane contracts.

## Build integration

Consumers point CMake at this repository with:

```text
FRAMEDAG_CONTRACTS_ROOT=/path/to/framedag-contracts
```

The consumer generates its own language bindings under its build directory; this repository does not ship pre-generated code.

Default sibling layout:

```text
<workspace>/
├── framedag/
├── framedag-edge/
├── framedag-platform/
└── framedag-contracts/
```

## Change workflow

1. Edit `.proto` files only in this repository.
2. Update consumers that depend on changed messages/RPCs.
3. Run builds/tests in `framedag`, `framedag-edge`, and `framedag-platform`.
4. Commit contracts together with compatible consumer updates.

## Upstream attribution

Several protobuf definitions are derived from the [Open WebRTC Toolkit (OWT Server)](https://github.com/open-webrtc-toolkit/owt-server) contracts (Copyright (C) Intel Corporation and OWT-Server contributors, Apache-2.0). They were renamed/restructured into `framedag.*` packages for FrameDAG; the original Intel copyright and Apache-2.0 license notices are retained. See [`NOTICE`](NOTICE) for details.

## License

Apache-2.0 (see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE)).
