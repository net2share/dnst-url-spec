# DNST URL SPEC

A standard URL format for sharing DNS-tunneled proxy configurations across clients and apps.

The `dnst://` scheme encodes everything a client needs to connect through a DNS tunnel — the transport (DNSTT, VayDNS, Slipstream, MasterDNS, ...), the backend service behind it (SOCKS, SSH, Shadowsocks, ...), and any transport- or backend-specific parameters — in a single shareable link.

The goal of this repo is to define a single source of truth that all DNS-tunneling clients and management tools can implement, replacing the fragmented per-project formats in use today.

## Scope

Version 1.0 of this spec was designed around the following transports and backends:

**Transports**

- [DNSTT](https://www.bamsoftware.com/software/dnstt/)
- [VayDNS](https://github.com/net2share/vaydns)
- [Slipstream](https://github.com/Mygod/slipstream-rust)
- [MasterDnsVPN](https://github.com/masterking32/MasterDnsVPN)

**Backends**

- SOCKS5
- SSH (password or private key)
- Shadowsocks — used with Slipstream via [SIP003](https://github.com/Mygod/slipstream-rust/blob/main/docs/sip003.md), or with DNSTT via the [Mygod/dnstt](https://github.com/Mygod/dnstt) fork which adds a server-side SIP003 wrapper
- Custom — arbitrary TCP service forwarding (e.g. VLESS, VMESS, or any other protocol)

Version 1.1 adds the **Reverse** backend, used with VayDNS: the client gives the server a way out to the internet. It also adds more record types for VayDNS, see the [changelog](CHANGELOG.md). All links of version 1.0 stay valid.

The format is intentionally extensible — new transports and backends can be added without changing the URL grammar. See [§7 of SPEC.md](SPEC.md#7-future-extensions) for guidance.

### Not in scope

IP-level DNS tunnels like [iodine](https://github.com/yarrick/iodine) are intentionally not covered in v1.0. These create a TUN interface and expose raw L3 packets rather than a userspace TCP stream, so the "transport + backend" model this spec is built around does not apply to them. A future version may add an optional no-backend mode if there is demand.

## Documents

- [SPEC.md](SPEC.md) — the formal specification: URL grammar, parameter table, encoding rules, and the equivalent base64-JSON form
- [EXAMPLES.md](EXAMPLES.md) — concrete example URLs for each transport and backend combination
- [CHANGELOG.md](CHANGELOG.md) — what changed in each version

## Status

**Stable — v1.1.** Fixed versions are on the [releases page](https://github.com/net2share/dnst-url-spec/releases). See [net2share/vaydns#49](https://github.com/net2share/vaydns/issues/49) for the conversation that led to this spec.

## Adopters

- [DNSTM](https://github.com/net2share/dnstm) — DNS tunnel manager (since v0.8.0)
- [DNSTC](https://github.com/net2share/dnstc) — DNS tunnel client (imports DNSTT and Slipstream tunnels)
- [Hiddify](https://github.com/hiddify/hiddify-app) — multi-protocol proxy client (planned)
- [SlipNet](https://github.com/anonvector/SlipNet) — Android proxy client (planned)
- [SlipGate](https://github.com/anonvector/slipgate) — Linux server tunnel manager (planned)

If you're implementing `dnst://` in your project, open a PR to add it here.

## License

[MIT](LICENSE)
