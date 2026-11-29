# LetsStreamIt installer

Standalone distribution of the LetsStreamIt one-line installer, kept as a third download
host in case the LetsStreamIt domains are unavailable. `install.sh` here is a
byte-identical copy of `public/install.sh` in the panel source; keep the two in sync.

- **Repository:** `uk-mikey/letsstreamit-installer` (default branch `main`)
- **File:** `install.sh` — 3,251 lines, 155,963 bytes
- **Release:** 1.1.5
- **SHA-256:** `31c833ef2b49efa66d1b8e6927dbd85b5f75d53b63c260e88de32cc103366a3f`

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/uk-mikey/letsstreamit-installer/main/install.sh | sudo sh
```

```sh
# update an existing install
curl -fsSL https://raw.githubusercontent.com/uk-mikey/letsstreamit-installer/main/install.sh | sudo sh -s -- update

# uninstall (prints the plan unless UNINSTALL=yes)
curl -fsSL https://raw.githubusercontent.com/uk-mikey/letsstreamit-installer/main/install.sh | sudo sh -s -- uninstall
```

## Verify before running

```sh
curl -fsSL -o install.sh https://raw.githubusercontent.com/uk-mikey/letsstreamit-installer/main/install.sh
sha256sum install.sh
# expected: 31c833ef2b49efa66d1b8e6927dbd85b5f75d53b63c260e88de32cc103366a3f
```

## Download hosts

| Host | URL |
| --- | --- |
| Primary | `https://onair.letsstreamit.com/install.sh` |
| Third host | `https://raw.githubusercontent.com/uk-mikey/letsstreamit-installer/main/install.sh` |

If the primary domain does not answer, the script uses its own source-tarball fallback, so
a normal install needs only one reachable URL to start.

The tarball fallback can also try a list of mirrors (`BACKUP_SOURCE_URLS`, tried in order
when a download from `DEFAULT_SOURCE_URL` fails). **That list is currently stale:** the only
mirrored archive is 1.1.1 and this script enforces a 1.1.5 floor, so a mirror download is
refused with a warning instead of being installed. No 1.1.5 source tarball exists on any
reachable host today — the `site-source` release carries no asset, `letsstreamit-panel` is
empty, the FreeBuff hosts are paused for the month, and the Wayback Machine has no capture.
Point the list at a 1.1.5-or-newer archive to make the fallback real.

## Notes

- A normal install needs root: pipe into `sudo sh`.
- Opt out of the install counter with `INSTALL_REPORT=0`; override its endpoint with
  `INSTALL_REPORT_URL=…`.
- No credentials are embedded in the script. `TUNNEL_TOKEN` is read from your environment
  and is only needed for `PROXY_MODE=tunnel`.
- Every option (`APP_DIR`, `SOURCE_URL`, `PANEL_PORT`, `PROXY_MODE`, engine selections) is
  documented in the comment header at the top of `install.sh`.
- To refresh this copy later, overwrite `install.sh` from the panel's `public/install.sh`
  and update the SHA-256 above in the same commit.
