# 0.5.6

- Update the pinned NUI development fork to `50f96b41` (`v0.9.4-pre.1`), rebased on
  upstream main (`6c268778`) with Object Store support, hardened CBOR/CDDL validation
  (`@cbortech/cbor` 0.27.3), consolidated Subjects Explorer, and connection/WebSocket/shutdown fixes.
- Update the Go builder image to `golang:1.27.5-alpine`, runtime base image to
  `ghcr.io/nats-nui/nui:0.11.0`, and refresh the Go and frontend dependency overlays.
- Remove superseded `connection-pool.patch` and `connection-events.patch` now included
  in the pinned fork and rebase the remaining ingress, logging, schema containment and
  bucket recovery patches.

# 0.5.5

- Bundle the authoritative CDDL for linked Hearth feedback, sampled guidance
  fingerprints and exact retry provenance. Keep fork and dependency pins unchanged.

# 0.5.4

- Bundle the authoritative CDDL for Hearth's curated home observations, bounded
  help requests and fingerprint-based repeat suppression.
- Keep the NUI development fork and dependency pins unchanged.

# 0.5.3

- Refresh the verbatim board CDDL for Hearth's bounded activity journal,
  cadence/persona settings and version-one HTTP results.
- Keep the NUI development fork and dependency pins unchanged.

# 0.5.2

- Refresh the verbatim board CDDL from agent-message-board `8780b1b` for Hearth
  options, structured decisions, setup markers and exact outgoing retry plans.
- Keep the development NUI fork and dependency pins unchanged.

# 0.5.1

- Keep optional frontend configuration inside the HA ingress path and handle
  unavailable configuration without an unhandled startup rejection.
- Refresh the board CDDL with all three managed resource profiles. Remove the
  completed migration response; active payloads remain schema version 1.
- Verify bundled schema refresh and custom schema persistence across restarts.

# 0.5.0

- Build the pinned development fork combining current CBOR/CDDL support and the
  latest SUBJECTS explorer/watch changes, rather than the upstream main release.
- Bundle the authoritative agent-board CDDL contract and refresh image-owned
  schemas separately from user schemas; retain ingress, data and recovery fixes.
- Apply schema path containment to CDDL as well as protobuf.

# 0.4.4

- Add one-time local NUI connection provisioning over HA internal app DNS.
- Keep provisioning on the internal network with default-role metadata access; no host port or manager privileges.
- Preserve existing connections, edits and deletions. Custom authentication/TLS uses normal NUI setup.

# 0.4.3

- Rebuild closed cached connections and return bucket errors without crashing NUI.
- Check watcher creation before reading bucket updates.

- Fix key/value bucket size, maximum value size and replica settings being
  silently ignored because frontend field names differed from nats.go JSON.
- Populate those settings correctly when reopening a bucket for editing.
- Add frontend API contract regression tests for bucket creation and updates.

# Changelog

## 0.4.2

Require an explicit list of Home Assistant user IDs for console access. The list
starts empty and denies access until configured; sidebar visibility alone is
insufficient authorization. Watchdog retains a restricted health endpoint.

Prevent concurrent connection deletion and requests from racing in the connection
pool. Retry after a failed connection refresh instead of reusing the closed
connection. Synchronize status notifications with subscription cancellation and
close notification channels when a connection closes. Run the full connection
package and regression tests with Go's race detector during each image build.

## 0.4.1

Apply Alpine security updates during builds, including patched OpenSSL libraries.
Correct exit-trap quoting for shell analysis; shutdown cleanup behavior is preserved.

## 0.4.0

Rebuild patched Go/frontend dependencies with Go 1.27.1; run 81 frontend tests and a Linux binary vulnerability gate. Harden schema file containment and ingress request isolation. Add traversal, symlink, spoofed-header, and cross-site request regression checks.

## 0.3.0

- Community release candidate with pinned inputs and isolated image-build tests.
- Release, contributor, security and licensing guidance.
- Runtime privilege/readiness hardening and stronger release checks.


## 0.2.1

- New Info page, configuration help and general-purpose documentation.
- Configurable service log detail; routine HTTP access logs disabled.
- Clear startup, readiness, shutdown and service-failure messages.
- Existing connections and ingress-only access are preserved.

## 0.2.0

- Require HA ingress; remove standalone port access.
- Proxy HTTP and WebSockets only from Supervisor.
- Bind NUI backend to container loopback; preserve connections and schemas.
