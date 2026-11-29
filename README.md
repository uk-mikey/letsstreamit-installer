# LetsStreamIt installer

Standalone distribution of the LetsStreamIt one-line installer, kept as a third download
host in case the LetsStreamIt domains are unavailable. `install.sh` here is a
byte-identical copy of `public/install.sh` in the panel source; keep the two in sync.

- **Repository:** `uk-mikey/letsstreamit-installer` (default branch `main`)
- **File:** `install.sh` — 3,250 lines, 155,892 bytes
- **Release:** 1.1.5
- **SHA-256:** `c56c386d58136a311de92ea4dc15c51b453625f2ed173445d784134423a7acaa`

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
# expected: c56c386d58136a311de92ea4dc15c51b453625f2ed173445d784134423a7acaa
```

## Download hosts

| Host | URL |
| --- | --- |
| Primary | `https://onair.letsstreamit.com/install.sh` |
| Third host | `https://raw.githubusercontent.com/uk-mikey/letsstreamit-installer/main/install.sh` |

If the primary domain does not answer, the script uses its own source-tarball fallback, so
a normal install needs only one reachable URL to start.

## Backup source archives

The tarball fallback tries these in order when a download from `DEFAULT_SOURCE_URL` fails
(`BACKUP_SOURCE_URLS` in `install.sh`):

| Host | URL | Fetchable by `curl` |
| --- | --- | --- |
| Google Drive | `https://drive.usercontent.google.com/download?id=1k1iaD80IH2ULnV8iEWjeBaznXunM--cx&export=download&confirm=t` | yes — 3,490,566 bytes, `ea3a4e2b…` |
| OneDrive | `https://1drv.ms/u/c/a465a359eb6dceb4/IQAlOB0rn-7YRIjQwE8nnFwMAS7Z-5xjDo5MVDNteANl05A` | no — HTTP 403 "The request is blocked"; browser only |
| Google Drive (2026-11-28 snapshot) | `https://drive.usercontent.google.com/download?id=1eJPcTe_MKBAlSQn5oUzYfEP4nqqRXpMa&export=download&confirm=t` | yes — 3,420,754 bytes, `4e3f48d7…` |

Both archives carry `package.json` version 1.1.1, so the script's 1.1.5 version floor refuses
them — the fallback reaches each host and then stops. Mirroring a 1.1.5-or-newer archive is
what makes those entries produce an install.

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
