<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qedran-dark.svg">
  <img src="assets/qedran-light.svg" width="360" alt="QEDRAN — Quod Erat Demonstrandum.">
</picture>

# TCP segments for IPv4 and IPv6

[Qedran](https://github.com/glebvmx/rattler) · **Designed for AI. Verified by mathematics.**

Design only. No properties of this library have been proved yet. Full compiler correctness remains open.

[Русский](README.ru.md) · [Roadmap](ROADMAP.md) · [Handoff](HANDOFF.md)

A Qedran library for reading and writing TCP segments over IPv4 and IPv6. The initial work covers packets and options. Connection management has its own later milestones.

**Planning stage.** This repository contains design and acceptance criteria. No executable, verified library or release is available yet.

Use [rattler-ip](https://github.com/glebvmx/rattler-ip) for address types and checksum arithmetic. TCP connections and local sockets are outside [Qedran NOS](https://github.com/glebvmx/rattler-nos) 0.2.0. Transit tests do not establish TCP interoperability.
