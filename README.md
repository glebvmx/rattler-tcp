# rattler-tcp

[Русский](README.ru.md) · [Roadmap](ROADMAP.md) · [Handoff](HANDOFF.md)

A Rattler library for reading and writing TCP segments over IPv4 and IPv6. The initial work covers packets and options. Connection management has its own later milestones.

**Planning stage.** This repository contains design and acceptance criteria. No executable, verified library or release is available yet.

Use [rattler-ip](https://github.com/glebvmx/rattler-ip) for address types and checksum arithmetic. TCP connections and local sockets are outside [Rattler NOS](https://github.com/glebvmx/rattler-nos) 0.2.0. Transit tests do not establish TCP interoperability.
