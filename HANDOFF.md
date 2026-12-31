# rattler-tcp handoff

**Starting point** — planning only. Target 0.1.0 is provisional until version and artifact history have been checked.

## First change

Start with a fixed-header decoder and a bounded option iterator. Pass the complete IP context to the checksum verifier. Keep connection state out of the segment parser.

## First acceptance test

Compare a SYN with MSS 1460 and Data Offset 6 against an independent encoding. Reject Data Offset 4, a segment truncated to 23 bytes with Data Offset 6 and an option with a zero length. Check that an unknown length-delimited option cannot trap the iterator.

Keep the first PR small. Link its exact revision, proof report and differential test output from the [roadmap](ROADMAP.md) before checking off any item. Record the pinned dependency versions and the limits of the evidence.
