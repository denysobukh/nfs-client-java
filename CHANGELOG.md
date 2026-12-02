# Changelog

This changelog covers the maintained fork from the original
[EMCECS/nfs-client-java](https://github.com/EMCECS/nfs-client-java) baseline,
commit [`8d157a6`](https://github.com/EMCECS/nfs-client-java/commit/8d157a6),
after upstream version 1.1.0. Earlier upstream changes are outside this history.
Thanks to the original EMC/Dell maintainers and contributors for the NFS client
on which this fork is based.

### 1.2.0 — 2026-12-02

- Upgrade Shadow to 9.6.1 and CycloneDX to 3.6.1, replacing vulnerable build-time
  Jackson, Log4j, and Plexus Utils dependencies with patched versions.
- Update Netty to 4.2.21.Final, Commons Lang to 3.22.0, Gradle to 9.9.3,
  Spotless to 8.12.0, the SpotBugs plugin to 6.5.15, Error Prone to 2.53.0,
  and JaCoCo to 0.8.16; refresh CI actions and Trivy.
- Upgrade SLF4J API and the test/demo Simple provider to 2.0.20. Applications
  must use an SLF4J 2.0-compatible provider; SLF4J 1.7 bindings are ignored.
  The client still leaves backend selection and configuration to applications.
- Check Gradle and GitHub Actions dependencies weekly with Dependabot.
- Verify the updated client and logging provider on Java 17 and Java 21, the
  Java 25 build and static analysis, and all 12 Docker NFS demo operations.
  Combined line coverage is 83.99%, above the 80% minimum.

- Fix EXCLUSIVE CREATE encoding to send the RFC 1813 fixed eight-byte verifier
  without a length prefix; reject verifiers of other lengths and keep retry
  verifiers stable.
- Finish short WRITE operations before flushing and committing buffered output;
  reject zero-progress and invalid write counts instead of losing buffered data.
- Add independent RFC 1813 and RFC 4506 wire fixtures and tests for all 21 NFSv3
  procedures, including request layouts, success/failure reply unions, optional
  attributes and handles, verifiers, stability modes, and XDR padding.
- Add loopback TCP tests for bare and wrapped RPC calls, NFS errors, verifier
  changes, file metadata and permissions, directory pagination and filtering,
  streams, short reads/writes, and COMMIT ranges without an external NFS server.
- Enforce at least 80% combined JaCoCo line coverage across the client and both
  tool modules in `check`, `build`, CI, and release builds, without production
  exclusions. Generate combined HTML/XML reports, publish coverage on GitHub
  Pages, and display a measured coverage badge.
- Add Spotless with Google Java Format across all Java sources, including the
  tools, demo, and tests; check formatting in CI.
- Add Error Prone during compilation and SpotBugs for every Java source set,
  including tests and the demo, with CI badges and downloadable analysis reports.
  Document narrowly scoped SpotBugs exclusions for intentional API/test patterns.
- Fix RPC response completion races and pending-request cleanup; improve shared
  state visibility and synchronize input-stream operations.
- Protect file handles, device-number arrays, CREATE verifiers, and payload-list
  ownership with defensive copies; compare root handles by content when deciding
  whether to remount after `NFS3ERR_BADHANDLE`.
- Make RPC, NFS, and MOUNT exception status objects serializable while preserving
  canonical status identities; add serialization and request-isolation tests.
- Improve resource cleanup in tests and tools, remove compiler/deprecation and
  Javadoc warnings, and clarify API documentation without changing the Java 17
  bytecode target.
- Preserve the frozen compatibility interface as a `.java.txt` test resource so
  Java source tooling does not treat it as a duplicate production interface.
- Document server-defined directory listing order, continuation-cookie semantics,
  and explicit client-side sorting.

### 1.1.2 — 2026-11-03

- Add configurable NFS and MOUNT destination ports, with independent portmapper
  discovery when either port is zero. Keep existing constructors and automatic
  discovery behavior; support a supplied root handle to skip MOUNT.
- Add `Nfs.getMountPort()` with a default implementation for existing third-party
  implementations, plus source/binary compatibility and custom-port tests.
- Correct unsigned 32-bit XDR decoding, including values above `Integer.MAX_VALUE`,
  with boundary tests.
- Improve MOUNT, portmapper, RPC, transport, and file-operation diagnostics with
  endpoint, procedure, retry, and failure context while retaining exception causes
  and NFS status codes. Warn when output-stream close suppresses a flush failure.
- Add transport, MOUNT, RPC, and stream diagnostic regression tests and
  [logging configuration guidance](Logging.md).
- Upgrade Apache Commons Lang from 3.12.0 to 3.18.0 in the client and reading tool.
- Submit the resolved Gradle dependency graph to GitHub for Dependabot alerts;
  add CycloneDX SBOM generation and scheduled Trivy checks that fail on HIGH or
  CRITICAL vulnerabilities.
- Add a Docker Compose NFSv3 smoke-test demo using NFS-Ganesha and the client
  built from this checkout, with documented setup and cleanup.
- Publish versioned and latest Javadocs for the client and tools through GitHub
  Pages; redirect the site root to the latest client API documentation and update
  fork repository links, installation instructions, and build guidance.

### 1.1.1 — 2026-10-29

- Replace end-of-life Netty 3.10.6.Final with `io.netty:netty-transport` and
  `io.netty:netty-codec-base` 4.2.16.Final; migrate connection handling, event loops,
  promises, channel handlers, and RPC record decoding/writing to Netty 4.2.
- Raise the runtime minimum from Java 8 to Java 17, compile with a JDK 25
  toolchain targeting Java 17 bytecode, and upgrade Gradle from 7.4.2 to 9.3.1.
- Move both tool applications to the maintained Shadow plugin 9.3.2 and update
  their Gradle application and archive configuration.
- Publish the fork under `io.github.denysobukh:nfs-client`, using Maven Central
  Portal publishing and GPG signing with updated POM, SCM, developer, and license
  metadata; remove the legacy release and Cobertura plugins.
- Add GitHub CI and tag-triggered draft release builds with version/tag validation,
  client/source/Javadoc jars, distributions, POM files, and SHA-256 checksums.
- Add a local Maven Central deployment script with preflight checks and deployment
  tracking; keep credentials and generated deployment records outside version control.
- Update the bundled Netty license and replace deprecated boxed-number
  constructors in tests.
