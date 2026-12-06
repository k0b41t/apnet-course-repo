# Redaction Checklist (NET-4)

Use this **before** you share anything about a network with an AI tool: a question, a diagram, documentation or command output. Network professionals do the same before they post on a forum or open a vendor ticket.

## Remove or replace

| Remove | Replace with |
|---|---|
| Passwords, Wi-Fi keys, PSKs, PINs | `<WIFI-PASSWORD>`, `<ADMIN-PASSWORD>` |
| API keys, certificates, private keys, tokens | `<KEY-REMOVED>` |
| Real usernames and email addresses | `user1`, `admin-account` |
| Real IP addresses (school, home, lab public IPs) | `10.X.X.0/24`, `<PUBLIC-IP>` |
| MAC addresses and serial numbers | `AA:BB:CC:XX:XX:XX`, `<SERIAL>` |
| Real device and network names (SSIDs, hostnames) | `SW-1`, `AP-Guest`, `Office-WiFi` |
| Location details (building, room) | `Building A` |

## Then check

- [ ] I described the **problem** instead of pasting a full configuration or capture.
- [ ] If I'm sharing configuration lines, I removed every line with a secret (passwords, keys, users).
- [ ] Nothing I'm sharing came from a network outside the isolated lab.
- [ ] I reread the whole prompt one more time before sending it.
- [ ] If something can't be redacted, I'll use a local model or skip AI.

## Example

**Before (don't send):**

```
/interface wifi security add name=office authentication-types=wpa2-psk,wpa3-psk passphrase=Rams2027!
/ip address add address=172.16.40.1/24 interface=bridge-office
```

**After (OK to share):**

```
/interface wifi security add name=office authentication-types=wpa2-psk,wpa3-psk passphrase=<WIFI-PASSWORD>
/ip address add address=10.X.X.1/24 interface=bridge-office
```

Question: "Clients on this bridge can't get addresses. What DHCP settings should I check?"
