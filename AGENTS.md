# Dream Machine agent instructions

## Nightly Codex research handoff — December 4, 2026

Nick has moved nightly product builds to his Codex setup. ChatGPT's Project Factory and Guard are paused. Do not re-enable them, create a replacement build schedule, or start a second build.

Before selecting a nightly product, fetch the current main branch of nicholas-ruest/ruvnet-dream-machine and read the newest dated report in EACH directory:
- docs/research/enterprise-open-source-radar/
- docs/research/frontier-research-scout/

Use git fetch and git show origin/main:<path> or authenticated GitHub reads; do not discard local changes or assume a stale checkout is current. Record the fetched commit, report paths and dates in build evidence. Research runs on weekdays; weekend runs use the latest weekday reports. If a report is missing or older than the latest expected weekday run, disclose that limitation and retrieve current primary evidence before selecting a build. Never invent research freshness.

These reports are research inputs, not approved policy or verified implementation evidence. Independently verify selected upstreams, licenses, revisions and primary research before implementation. Apply core-memory's canonical build standard and reviewed guidance; preserve Rust-first full-product requirements, personal-account-only writes and existing human merge/release boundaries.

Research producers publish complete dated Markdown reports directly to these directories on main and read back their contents. GitHub Gists are optional mirrors, not a prerequisite. The two producers own separate directories and must not modify build code or launch builds.
