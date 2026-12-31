# rattler-tcp roadmap

[Overview](README.md) · [Next task](HANDOFF.md)

## 0.1.0 · Segment codec

- [ ] **Header.** Parse ports, sequence and acknowledgment numbers, Data Offset, flags, window, checksum and urgent pointer. Validate a header of 20–60 bytes inside the supplied segment before accessing options or payload.
- [ ] **Options.** Walk EOL, NOP, MSS, Window Scale, SACK Permitted, SACK blocks and Timestamps. Bound each read, check fixed lengths, preserve well-formed unknown options and distinguish structural errors from state-dependent policy.
- [ ] **Encoding.** Emit canonical padding and Data Offset. Include the IPv4 or IPv6 pseudo-header in the checksum. Accept odd payload lengths. Report malformed and unsupported segments explicitly.
- [ ] **Proof targets.** Show option parsing advances or terminates, payload cannot overlap the header and supported canonical segments round-trip. Apply the same corpus to an independent Go parser.
- [ ] **Boundaries.** Cover truncated options, the maximum header, unknown kinds, a changed pseudo-header, zero payload and sequence number 0xffffffff.

## Later milestones

1. Specify wrapping sequence arithmetic, receive windows and ACK admission.
2. Add connection establishment, simultaneous open, orderly shutdown, reset handling and TIME-WAIT.
3. Model retransmission timers, reassembly, flow control and congestion control. Require interoperability tests before offering a socket API.

## Specifications

[TCP](https://www.rfc-editor.org/rfc/rfc9293) · [Window Scale and Timestamps](https://www.rfc-editor.org/rfc/rfc7323) · [SACK](https://www.rfc-editor.org/rfc/rfc2018)

## Acceptance for the first library release

- [ ] Publish a Bazel module named `rattler_tcp` with an external consumer example. Pin every dependency by version, source revision and digest. Keep clocks, sockets and operating system calls outside the protocol library.
- [ ] Specify public input limits and errors. Check contracts with AnTT and retain at least one deliberately false contract that fails at its stated goal. Document assumptions and unproved properties.
- [ ] Run the same valid and rejected inputs through Rattler and an independent Go reference. Compare bytes, outcomes and state changes where applicable. Keep deterministic vectors, fuzz regressions and benchmark inputs.
- [ ] Run portable checks on GitHub and proof checks in an isolated test environment after independent review of the exact revision. Record revision, logs, one versioned archive and its SHA-256. Verify the archived consumer before claiming compatibility.
