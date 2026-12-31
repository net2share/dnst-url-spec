# dnst:// URL Examples

Concrete examples of `dnst://` URLs across all transport and backend combinations. See [SPEC.md](SPEC.md) for the full specification.

In all examples below, `pubkey`, `cert`, and similar long values are abbreviated with `...` for readability.

## DNSTT

### DNSTT + SOCKS

```
dnst://t.example.com/dnstt/socks?pubkey=ab3f...c8#my-tunnel
```

### DNSTT + SSH (password)

```
dnst://t.example.com/dnstt/ssh?pubkey=ab3f...c8&user=tunnel&password=secret#my-tunnel
```

### DNSTT + Shadowsocks

Requires a DNSTT server with SIP003 plugin support, such as the [Mygod/dnstt](https://github.com/Mygod/dnstt) fork which wraps `dnstt-server` as a Shadowsocks plugin.

```
dnst://t.example.com/dnstt/shadowsocks?pubkey=ab3f...c8&method=aes-256-gcm&password=secret#my-tunnel
```

## VayDNS

### VayDNS + SOCKS (minimal)

```
dnst://t.example.com/vaydns/socks?pubkey=ab3f...c8&record-type=txt#my-tunnel
```

### VayDNS + SOCKS (tuned)

```
dnst://t.example.com/vaydns/socks?pubkey=ab3f...c8&record-type=cname&keepalive=5s&idle-timeout=25s#my-tunnel
```

### VayDNS + SOCKS with auth

```
dnst://t.example.com/vaydns/socks?pubkey=ab3f...c8&record-type=txt&user=foo&password=bar#my-tunnel
```

### VayDNS + SSH (password)

```
dnst://t.example.com/vaydns/ssh?pubkey=ab3f...c8&record-type=txt&user=tunnel&password=secret#my-tunnel
```

### VayDNS + SSH (private key)

```
dnst://t.example.com/vaydns/ssh?pubkey=ab3f...c8&record-type=txt&user=tunnel&pk=MIIEowIBAAKCAQEA...#my-tunnel
```

### VayDNS + Reverse

Opened on a server with free internet access, which becomes the way out for the tunnel's server. Private, like a password.

```
dnst://r.example.com/vaydns/reverse?pubkey=ab3f...c8&record-type=txt&secret=7c1d...e4#way-out
```

### VayDNS in DNSTT-compat mode

Deprecated: VayDNS v0.5 removes this mode.

```
dnst://t.example.com/vaydns/socks?pubkey=ab3f...c8&record-type=txt&dnstt-compat=true#my-tunnel
```

## Slipstream

### Slipstream + SOCKS (no cert)

```
dnst://a.example.com/slipstream/socks#my-tunnel
```

### Slipstream + SOCKS (with cert)

```
dnst://a.example.com/slipstream/socks?cert=MIIBkTCB...#my-tunnel
```

### Slipstream + Shadowsocks

Slipstream is typically paired with Shadowsocks via [SIP003](https://github.com/Mygod/slipstream-rust/blob/main/docs/sip003.md), where slipstream-server runs as a Shadowsocks plugin on the server side. The same approach also works with DNSTT via the [Mygod/dnstt](https://github.com/Mygod/dnstt) fork.

```
dnst://a.example.com/slipstream/shadowsocks?cert=MIIBkTCB...&method=aes-256-gcm&password=secret#my-tunnel
```

## MasterDNS

### MasterDNS + SOCKS

```
dnst://v.example.com/masterdns/socks?mkey=abcdef1234&encryption=5#my-tunnel
```

### MasterDNS + SOCKS with auth

```
dnst://v.example.com/masterdns/socks?mkey=abcdef1234&encryption=5&user=foo&password=bar#my-tunnel
```

### MasterDNS + Custom (TCP forwarding)

MasterDnsVPN supports a TCP forwarding mode that can carry any protocol (VLESS, VMESS, etc.). This maps to the `custom` backend type.

```
dnst://v.example.com/masterdns/custom?mkey=abcdef1234&encryption=5#my-tunnel
```

## Base64-JSON form

For configurations that include a TLS certificate or SSH private key, the base64-JSON form is more practical. The example below is the same as the **Slipstream + Shadowsocks** entry above, but with a real (truncated) certificate embedded.

```
dnst://eyJ0YWciOiJteS10dW5uZWwiLCJ0cmFuc3BvcnQiOnsidHlwZSI6InNsaXBzdHJlYW0iLCJkb21haW4iOiJhLmV4YW1wbGUuY29tIiwiY2VydCI6Ii0tLS0tQkVHSU4gQ0VSVElGSUNBVEUtLS0tLVxuTUlJQmtUQ0IuLi5cbi0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0ifSwiYmFja2VuZCI6eyJ0eXBlIjoic2hhZG93c29ja3MiLCJtZXRob2QiOiJhZXMtMjU2LWdjbSIsInBhc3N3b3JkIjoic2VjcmV0In19
```

Decoded JSON:

```json
{
  "tag": "my-tunnel",
  "transport": {
    "type": "slipstream",
    "domain": "a.example.com",
    "cert": "-----BEGIN CERTIFICATE-----\nMIIBkTCB...\n-----END CERTIFICATE-----"
  },
  "backend": {
    "type": "shadowsocks",
    "method": "aes-256-gcm",
    "password": "secret"
  }
}
```

The same approach applies to SSH backends with embedded private keys, or any other configuration where embedded data would make the human-readable URL unwieldy.
