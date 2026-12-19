# VRA+

**Vulnerability Remediation Automation by Rebellis.** VRA+ scans code, dependencies, containers and infrastructure, then opens pull or merge requests with fixes verified by your own build. Optional AI, with your own API key or a local model, fixes what rules can't.

- Get started in 10 minutes: https://vra-plus.io/getting-started.html
- Website: https://vra-plus.io
- Downloads: [latest release](https://github.com/gboie/vra-plus/releases/latest)

| Platform | File |
|---|---|
| Linux x86-64 | `vra-linux-amd64` |
| Debian / Ubuntu | `vra-linux-amd64.deb` |
| RHEL / Fedora | `vra-linux-amd64.rpm` |
| macOS Apple Silicon | `vra-darwin-arm64` |
| macOS Intel | `vra-darwin-amd64` |
| Windows x86-64 | `vra-windows-amd64.exe` |

```bash
curl -fLO https://github.com/gboie/vra-plus/releases/latest/download/vra-linux-amd64
chmod +x vra-linux-amd64 && sudo mv vra-linux-amd64 /usr/local/bin/vra
vra --version
```

## This repository

Release downloads only. Each VRA+ release publishes its binaries here; the source code and the website live elsewhere.

Documentation: https://vra-plus.io/docs.html
