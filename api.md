# API & Client Libraries

[DNS Robot](https://dnsrobot.net) provides a free API for programmatic access to all tools. Official client libraries are available for multiple languages.

## API Base URL

```
https://dnsrobot.net/api
```

## Example: DNS Lookup

```bash
curl -X POST https://dnsrobot.net/api/dns-query \
  -H "Content-Type: application/json" \
  -d '{"domain": "example.com", "recordType": "A", "dnsServer": "8.8.8.8"}'
```

## Available Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/dns-query` | POST | [DNS Lookup](https://dnsrobot.net/dns-lookup) |
| `/api/whois` | POST | [WHOIS Lookup](https://dnsrobot.net/whois-lookup) |
| `/api/ssl-certificate` | POST | [SSL Checker](https://dnsrobot.net/ssl-checker) |
| `/api/spf-checker` | POST | [SPF Checker](https://dnsrobot.net/spf-checker) |
| `/api/dkim-checker` | POST | [DKIM Checker](https://dnsrobot.net/dkim-checker) |
| `/api/dmarc-checker` | POST | [DMARC Checker](https://dnsrobot.net/dmarc-checker) |
| `/api/mx-lookup` | POST | [MX Lookup](https://dnsrobot.net/mx-lookup) |
| `/api/ns-lookup` | POST | [NS Lookup](https://dnsrobot.net/ns-lookup) |
| `/api/ip-info` | POST | [IP Lookup](https://dnsrobot.net/ip-lookup) |
| `/api/http-headers` | POST | [HTTP Headers](https://dnsrobot.net/http-headers-checker) |
| `/api/port-check` | GET | [Port Checker](https://dnsrobot.net/port-checker) |

## Client Libraries

| Language | Package | Install |
|----------|---------|---------|
| **Python** | [dnsrobot](https://pypi.org/project/dnsrobot/) | `pip install dnsrobot` |
| **Node.js (CLI)** | [dns-robot-cli](https://www.npmjs.com/package/dns-robot-cli) | `npm install -g dns-robot-cli` |
| **Go** | [dnsrobot-go](https://pkg.go.dev/github.com/dnsrobot/dnsrobot-go) | `go get github.com/dnsrobot/dnsrobot-go` |
| **Ruby** | [dnsrobot](https://rubygems.org/gems/dnsrobot) | `gem install dnsrobot` |
| **PHP** | [dnsrobot/dnsrobot](https://packagist.org/packages/dnsrobot/dnsrobot) | `composer require dnsrobot/dnsrobot` |
| **Rust** | [dnsrobot](https://crates.io/crates/dnsrobot) | `cargo add dnsrobot` |
| **.NET** | [DnsRobot](https://www.nuget.org/packages/DnsRobot) | `dotnet add package DnsRobot` |
| **Dart** | [dnsrobot](https://pub.dev/packages/dnsrobot) | `dart pub add dnsrobot` |
| **Elixir** | [dnsrobot](https://hex.pm/packages/dnsrobot) | `{:dnsrobot, "~> 0.1.0"}` |
| **PowerShell** | [DNSRobot](https://www.powershellgallery.com/packages/DNSRobot) | `Install-Module -Name DNSRobot` |
| **Lua** | [dnsrobot](https://luarocks.org/modules/dnsrobot/dnsrobot) | `luarocks install dnsrobot` |
| **Clojure** | [dnsrobot](https://clojars.org/net.clojars.dnsrobot/dnsrobot) | See Clojars |
| **D** | [dnsrobot](https://code.dlang.org/packages/dnsrobot) | `dub add dnsrobot` |
| **TypeScript/Deno** | [@dnsrobot/client](https://jsr.io/@dnsrobot/client) | `deno add @dnsrobot/client` |

## Links

- [Website](https://dnsrobot.net)
- [All Tools](https://dnsrobot.net/all-tools)
- [GitHub](https://github.com/dnsrobot)
