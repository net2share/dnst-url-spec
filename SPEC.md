# dnst:// URL Specification

**Status:** Stable  
**Version:** 1.1

## 1. Overview

A `dnst://` URL is a self-contained, shareable representation of a DNS-tunneled proxy configuration. It encodes the transport layer (the DNS tunnel itself), the backend service that runs behind the tunnel, and all parameters needed for a client to establish the connection.

Two equivalent forms are defined:

- **Human-readable form** — a structured URL with a hostname, path, query parameters, and fragment
- **Base64-JSON form** — a base64url-encoded JSON object, used when embedded data (TLS certificates, SSH private keys) makes the human-readable form impractical, or when keyword-based detection should be avoided

A compliant client MUST support parsing both forms. A compliant generator SHOULD be able to emit both.

**A link is a secret.** It can contain passwords or an SSH private key, and whoever has it can use the tunnel. The base64-JSON form is no protection: everybody can decode it. Tools that create links SHOULD say so.

### 1.1 Scope

This version of the specification was designed around the following transports and backends. Parameter names and semantics are defined with these in mind, but the grammar is deliberately extensible (see §7).

**Transports**

- [DNSTT](https://www.bamsoftware.com/software/dnstt/) (`dnstt`)
- [VayDNS](https://github.com/net2share/vaydns) (`vaydns`)
- [Slipstream](https://github.com/Mygod/slipstream-rust) (`slipstream`)
- [MasterDnsVPN](https://github.com/masterking32/MasterDnsVPN) (`masterdns`)

**Backends**

- SOCKS5 (`socks`)
- SSH (`ssh`) — password or private key authentication
- Shadowsocks (`shadowsocks`) — used with Slipstream via [SIP003](https://github.com/Mygod/slipstream-rust/blob/main/docs/sip003.md), or with DNSTT via the [Mygod/dnstt](https://github.com/Mygod/dnstt) fork which adds a server-side SIP003 wrapper
- Custom (`custom`) — arbitrary TCP service forwarding (e.g. VLESS, VMESS, or any other protocol)
- Reverse (`reverse`) — used with VayDNS: the client gives the server a way out to the internet (see §2.6)

## 2. Human-readable form

### 2.1 Grammar

```
dnst://<domain>/<transport>/<backend>?<params>#<tag>
```

| Component     | Meaning                                                                 |
| ------------- | ----------------------------------------------------------------------- |
| `dnst://`     | Scheme — fixed                                                          |
| `<domain>`    | Tunnel domain (the NS-delegated name)                                   |
| `<transport>` | Transport type (e.g. `dnstt`, `vaydns`, `slipstream`, `masterdns`)      |
| `<backend>`   | Backend type (e.g. `socks`, `ssh`, `shadowsocks`, `custom`, `reverse`)  |
| `<params>`    | URL-encoded query string of transport and backend parameters (see §2.3) |
| `<tag>`       | Optional human-friendly name for the tunnel (URL-fragment)              |

The domain occupies the URL authority position, while the transport and backend types form the path (`/<transport>/<backend>`). The tag, when present, is placed in the URL fragment, since it does not affect the resource being addressed.

### 2.2 Distinguishing the two forms

A parser distinguishes the two forms by inspecting the content immediately after the `dnst://` prefix:

- If it contains a `/` character, it is the **human-readable form** (the domain will always contain a `/` before the transport path)
- Otherwise, it is the **base64-JSON form** (base64url characters only, no `/`)

### 2.3 Parameters

All parameters are flat key-value pairs in the query string. Disambiguation comes from context: the transport and backend in the URL structure tell a parser which layer a given parameter belongs to.

Where the same parameter is semantically identical across multiple layers, the same name is reused — for example, `password` is used for the SOCKS user password, the SSH user password, and the Shadowsocks server password. Where two layers would otherwise collide on a name with different meanings, a distinct name is chosen — for example, `mkey` for the MasterDNS pre-shared encryption key and `pk` for the SSH private key.

#### 2.3.1 Transport parameters

| Parameter       | Type                  | Used by       | Meaning                                                                                       |
| --------------- | --------------------- | ------------- | --------------------------------------------------------------------------------------------- |
| `pubkey`        | hex string (64 chars) | dnstt, vaydns | Server public key                                                                             |
| `cert`          | base64url(DER)        | slipstream    | TLS certificate (see §2.4). May be omitted; the client then cannot check the server           |
| `record-type`   | string                | vaydns        | DNS record type: `txt`, `cname`, `a`, `aaaa`, `mx`, `ns`, `srv`; from VayDNS v0.2.8 on also `null` and `caa`; from v0.4.0 on also `private`, `https`, `ptr`, or a number from `65280` to `65534`. `a` and `aaaa` need v0.3.0 or later on both sides. If missing, the client may try several types, beginning with `txt`; a client that cannot do that uses `txt`. Some tools always write `txt`, so a client may also try others if `txt` does not work |
| `dnstt-compat`  | bool                  | vaydns        | Use DNSTT wire compatibility mode. Deprecated: VayDNS v0.5 removes it                         |
| `clientid-size` | int                   | vaydns        | Client ID size in bytes. If missing, VayDNS from v0.3.0 on tries 4 and 2, and older versions use 2, so any other size must be in the link. Deprecated: VayDNS v0.5 ignores it |
| `idle-timeout`  | duration (e.g. `60s`) | vaydns        | Idle session timeout. Default `10s`, or `2m` with `dnstt-compat`. VayDNS v0.2.1 to v0.2.6 used `60s` |
| `keepalive`     | duration              | vaydns        | Keepalive interval. Default `2s`, or `10s` with `dnstt-compat`. VayDNS v0.2.1 to v0.2.6 used `10s` |
| `mkey`          | hex string            | masterdns     | Pre-shared symmetric encryption key                                                           |
| `encryption`    | int                   | masterdns     | Encryption method ID (0=None, 1=XOR, 2=ChaCha20, 3=AES-128-GCM, 4=AES-192-GCM, 5=AES-256-GCM) |

#### 2.3.2 Backend parameters

| Parameter  | Type                  | Used by                 | Meaning                                                          |
| ---------- | --------------------- | ----------------------- | ---------------------------------------------------------------- |
| `user`     | string                | socks, ssh              | Username                                                         |
| `password` | string                | socks, ssh, shadowsocks | Password / shared key                                            |
| `pk`       | base64url(key body)   | ssh                     | SSH private key (see §2.4)                                       |
| `method`   | string                | shadowsocks             | Encryption method (e.g. `aes-256-gcm`, `chacha20-ietf-poly1305`) |
| `secret`   | hex string (64 chars) | reverse                 | Proves to the server that the client may be its way out (§2.6)   |

### 2.4 Encoding of certificates and keys

The `cert` and `pk` parameters carry binary cryptographic material that would otherwise be expressed as PEM. PEM is not directly usable in a URL because it contains newlines, `-----BEGIN ... -----` headers, and the `+` and `/` characters from standard base64. To keep URLs compact and URL-safe, both parameters use **base64url encoding** (RFC 4648 §5): standard base64 with `-` and `_` instead of `+` and `/`, and no `=` padding.

#### 2.4.1 `cert` (TLS certificate)

A PEM certificate is just a header-wrapped base64 encoding of the certificate's binary DER form:

```
-----BEGIN CERTIFICATE-----
MIIBkTCCATagAwIBAgI...      ← base64(DER)
...
-----END CERTIFICATE-----
```

The value of `cert` in a `dnst://` URL is the **base64url encoding of those raw DER bytes** — equivalent to taking the body of the PEM, removing the line breaks, and replacing `+`/`/` with `-`/`_`.

To convert back to PEM:

1. Replace `-` with `+` and `_` with `/`, re-add `=` padding to make the length a multiple of 4 — this gives standard base64
2. Wrap with `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` headers, inserting a newline every 64 characters

Most TLS libraries also accept the raw DER bytes directly, so step 2 is only needed when the consumer specifically requires PEM.

#### 2.4.2 `pk` (SSH private key)

SSH private keys come in several PEM formats (PKCS#1, PKCS#8, OpenSSH). The value of `pk` is the **base64url encoding of the inner base64 body of the PEM file** — that is, the same conversion as for `cert`: take the PEM body, strip newlines, replace `+`/`/` with `-`/`_`, drop `=` padding.

To convert back to PEM, reverse the process and re-add the appropriate `-----BEGIN ... PRIVATE KEY-----` / `-----END ... PRIVATE KEY-----` headers matching the original key format.

#### 2.4.3 In the base64-JSON form

In the JSON form (§3), `cert` and `pk` are stored as **PEM strings** directly, including headers and `\n` line breaks, since JSON has no problem encoding those characters. No transformation is needed.

### 2.5 Tag

The tag is an arbitrary user-friendly name for the configuration. It is placed in the URL fragment and MUST be percent-encoded if it contains characters not permitted in a URL fragment. Clients MAY treat the tag as a display label only and SHOULD NOT use it as a unique identifier.

### 2.6 Reverse backend

With every other backend, the client uses a service of the server. With `reverse` it is the other way round: the client runs on a computer with free internet access and opens the tunnel, and the server's programs reach the internet through that computer.

- `secret` is required.
- The link gives its user no proxy.
- `dnstt-compat` and `clientid-size` are not used with it; a client ignores them.
- Whoever has the link can become the server's way out, and then sees where its programs connect to. Keep such a link as private as a password.

## 3. Base64-JSON form

### 3.1 Format

```
dnst://<base64url-encoded JSON>
```

The payload is the JSON object defined in §3.2, encoded with **base64url without padding** (RFC 4648 §5).

### 3.2 JSON structure

```json
{
  "tag": "tunnel-name",
  "transport": {
    "type": "vaydns",
    "domain": "t.example.com",
    "pubkey": "ab3f...c8",
    "record_type": "cname",
    "dnstt_compat": false,
    "idle_timeout": "10s",
    "keepalive": "2s"
  },
  "backend": {
    "type": "ssh",
    "user": "tunnel",
    "password": "secret"
  }
}
```

#### 3.2.1 Top-level fields

| Field       | Type   | Required | Meaning                                |
| ----------- | ------ | -------- | -------------------------------------- |
| `tag`       | string | no       | Display name for the configuration     |
| `transport` | object | yes      | Transport layer configuration (§3.2.2) |
| `backend`   | object | yes      | Backend service configuration (§3.2.3) |

#### 3.2.2 `transport` object

The defaults of missing fields are those of §2.3.1.

| Field           | Type   | Used by       | Meaning                                                       |
| --------------- | ------ | ------------- | ------------------------------------------------------------- |
| `type`          | string | all           | Transport type (`dnstt`, `vaydns`, `slipstream`, `masterdns`) |
| `domain`        | string | all           | Tunnel domain                                                 |
| `pubkey`        | string | dnstt, vaydns | Server public key (64-char hex)                               |
| `cert`          | string | slipstream    | TLS certificate (PEM)                                         |
| `record_type`   | string | vaydns        | DNS record type                                               |
| `dnstt_compat`  | bool   | vaydns        | DNSTT wire compatibility                                      |
| `clientid_size` | int    | vaydns        | Client ID size in bytes                                       |
| `idle_timeout`  | string | vaydns        | Idle timeout (Go duration string)                             |
| `keepalive`     | string | vaydns        | Keepalive interval                                            |
| `mkey`          | string | masterdns     | Pre-shared symmetric key                                      |
| `encryption`    | int    | masterdns     | Encryption method ID                                          |

#### 3.2.3 `backend` object

| Field      | Type   | Used by                 | Meaning                                      |
| ---------- | ------ | ----------------------- | -------------------------------------------- |
| `type`     | string | all                     | Backend type (`socks`, `ssh`, `shadowsocks`, `custom`, `reverse`) |
| `user`     | string | socks, ssh              | Username                                     |
| `password` | string | socks, ssh, shadowsocks | Password / shared key                        |
| `pk`       | string | ssh                     | SSH private key (PEM)                        |
| `method`   | string | shadowsocks             | Encryption method                            |
| `secret`   | string | reverse                 | Secret of the reverse tunnel (64-char hex)   |

Fields not applicable to the active transport or backend type SHOULD be omitted.

## 4. Equivalence

The human-readable and base64-JSON forms are semantically equivalent: any configuration expressible in one form can be expressed in the other. A round-trip between the two forms MUST preserve all configuration data, with the exception of representations that are inherently constrained (e.g. embedding a long PEM certificate in a human-readable URL is permitted but discouraged).

## 5. Conformance

A conforming **client**:

- MUST parse both the human-readable and base64-JSON forms
- MUST distinguish the two forms by checking for `/` in the content after `dnst://`
- MUST ignore unknown parameters (forward compatibility)
- MUST NOT connect with a link whose transport or backend type it does not support, and SHOULD say so
- SHOULD validate that required transport/backend fields are present before attempting to connect

A conforming **generator**:

- MUST emit syntactically valid URLs of one or both forms
- SHOULD emit both forms when sharing, allowing the recipient to choose
- MUST omit fields not applicable to the selected transport/backend

## 6. Why two forms?

The base64-JSON form exists for two reasons:

1. **Practical** — some transports (notably Slipstream) require embedding TLS certificates, and SSH backends may require private keys. These are too large or contain newlines that make the human-readable form unwieldy
2. **Safety** — in heavily surveilled environments, human-readable URLs expose domain names and parameters in plaintext. When share links are distributed via SMS or monitored messengers, the base64 form helps avoid keyword-based detection. It does not protect the passwords and keys in the link, see §1

Both forms produce the same final configuration; clients should treat them as interchangeable.

## 7. Future extensions

This specification is intentionally minimal. New transports and backends can be added by extending §2.3 and §3.2 with new `type` values and any new parameters. New parameters SHOULD reuse existing names where the meaning is identical, and choose distinct names where it is not, to keep the flat namespace clean.
