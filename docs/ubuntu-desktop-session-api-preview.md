---
title: Ubuntu Desktop Session API Preview
description: Planned tenant-scoped Ubuntu desktop sessions in Symbiotyc Cloud, including API boundaries, security requirements and deployment status.
---

# Ubuntu Desktop Session API — Public Contract Preview

This page describes the planned public capability. It is not a declaration that a production endpoint is live.

## Product behavior

An authenticated website user requests a disposable Ubuntu 24.04 desktop with XFCE and Chromium. Symbiotyc Cloud owns the tenant identity, admission, lease, dispatch, lifecycle and protected viewer.

## Conceptual API

- `POST /v1/browser-sessions` — request a session with a bounded TTL and idempotency key.
- `GET /v1/browser-sessions/{id}` — read the caller's own session.
- `POST /v1/browser-sessions/{id}/stop` — request termination.
- Internal runner heartbeat uses GitHub OIDC and is not a public client endpoint.

The current broker prototype uses an administrative bearer token and is not suitable as-is for an untrusted multi-tenant website. A user-scoped identity and authorization layer must be implemented before publishing a callable endpoint.

## Architecture

The current source prototype is [CLOUD-COMPUTE browser-session broker](https://github.com/SYMBIOTYC/CLOUD-COMPUTE/tree/main/services/browser-session). The Ubuntu workflow is [ubuntu-browser-desktop.yml](https://github.com/SYMBIOTYC/CLOUD-COMPUTE/blob/main/.github/workflows/ubuntu-browser-desktop.yml).

The runner is GitHub-hosted and ephemeral. It is not a customer-owned self-hosted runner. A separate JIT runner product requires customer-installed GitHub App authorization and independent isolation controls.

## Security and limits

- No arbitrary workflow, repository, ref, command, URL or runner label from the client.
- Tenant-scoped sessions, quotas, concurrency and cost ceilings are mandatory.
- OIDC trust is restricted to exact repository, branch, workflow and audience.
- VNC/noVNC remain loopback-only until authenticated viewer transport and Access policy are deployed.
- Stop must cancel the exact run recorded by the broker; TTL expiry must revoke the viewer and clean up the run.
- Do not expose tokens, cookies, private endpoints or customer artifacts in this public catalog.

## Status

The runner workflow, broker source and Durable Object store are merged into `SYMBIOTYC/CLOUD-COMPUTE/main` (commit `6d38ac253cc7413d5f06242b31661e0723914fa2`). Linux CI, Bootstrap CI and the Ubuntu desktop smoke workflow passed; see [smoke run #9](https://github.com/SYMBIOTYC/CLOUD-COMPUTE/actions/runs/53013828849). The broker is still not deployed; secrets and repository variables are not configured; website integration, tenant authorization and authenticated viewer are not implemented. This contract remains preview-only.
