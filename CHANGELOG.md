# Changelog

The version of the specification has two numbers. Releases have a third one, for changes that only make the text clearer:

- **1.1.x:** clearer or corrected text. The format is the same.
- **1.x:** something new. All older links stay valid.
- **x.0:** older links may not work any more.

## Unreleased

All older links stay valid.

**New**

- If `record-type` is missing, or if `txt` does not work, a VayDNS client may try other record types ([§2.3.1](SPEC.md#231-transport-parameters)).

## 1.1.0 (2026-12-31)

All links of version 1.0 stay valid.

**New**

- Backend `reverse`, used with VayDNS: the client gives the server a way out to the internet. It has one parameter, `secret`, which is required ([§2.6](SPEC.md#26-reverse-backend)).
- More record types for VayDNS: `null`, `caa`, `private`, `https`, `ptr`, and numbers from `65280` to `65534` ([§2.3.1](SPEC.md#231-transport-parameters)).
- Clients must not connect with a link whose transport or backend they do not support, and should say so ([§5](SPEC.md#5-conformance)).
- Tools that create links should say that a link is a secret ([§1](SPEC.md#1-overview)).

**Clearer**

- What it means if `record-type`, `clientid-size`, `idle-timeout`, `keepalive` or `cert` is missing.
- The base64-JSON form does not protect the passwords and keys in a link.

**Deprecated**

- `dnstt-compat` and `clientid-size`: VayDNS v0.5 removes the first and ignores the second.

## 1.0.0 (2026-04-11)

The first version: the transports DNSTT, VayDNS, Slipstream and MasterDnsVPN, the backends SOCKS5, SSH, Shadowsocks and Custom, and the two forms of a link.

A text from three days earlier, also marked as version 1.0, had the transport before the domain (`dnst://vaydns@t.example.com/socks`) and no backend Custom. Links in that form are not valid.
