# ownCloud Infinite Scale for TerraMaster TOS 7

ownCloud Infinite Scale (oCIS) is a modern file sync and share platform: store, sync and share files and folders with spaces, links and collaborators, from the web UI or the ownCloud desktop and mobile apps. Single Go binary with built-in user management and OpenID Connect login, no database needed.

TOS 7 App Center package (Docker, x86_64 and aarch64) of [ownCloud Infinite Scale](https://github.com/owncloud/ocis), published by Venel.

- Help and privacy policy (config.ini help link): https://v3nel.github.io/tos-ocis/
- Privacy policy: [PRIVACY.md](PRIVACY.md)
- Web interface after install: https://<NAS-IP>:19200

## Features

- File sync and share with personal and project spaces, public links and collaborators
- Web UI plus ownCloud desktop, Android and iOS clients
- Built-in user management and OpenID Connect sign-in
- No database: metadata and files are stored on disk in the data folder

## How to use

1. After installation, open the app data folder (DockerAppData/ocis) with the TOS file manager and edit config/ocis-url: replace https://localhost:19200 with the exact address you will use, for example https://192.168.1.20:19200. Restart the app from the App Center.
2. Open that address. The certificate is self-signed: accept the browser warning (or put oCIS behind a reverse proxy with a real certificate and set that URL instead).
3. Sign in as admin with the password in config/admin-password, change it, and create users in Admin settings.
4. Connect the ownCloud desktop or mobile apps to the same address.

## Package details

| Item | Value |
|---|---|
| App ID | ocis |
| Package version | 8.2.4 |
| Image | owncloud/ocis:8.2.4 (Docker Hub) |
| Multi-arch index digest | sha256:63accabc8546ee6e7dc5c549b8247df5c2517c3dab59cacc08bb6339c288166c |
| x86_64 digest | sha256:6fc36121889d278cf70d023b873965a9e7cd957635a55fa01fcc48ade981f765 |
| aarch64 digest | sha256:7b2a3efb7a9978d4bd1063f19d20ebbde90301979e55cdef8f8b193a656cc651 |
| User | 1000:1000 (non-root) |

Ports (NAS → container):

| NAS | Container | Use |
|---|---|---|
| 19200 | 9200 | web interface (https) |

Data folders:

| NAS | Container | Content |
|---|---|---|
| `DockerAppData/ocis/config` | `/etc/ocis` | ocis.yaml (generated secrets), admin-password (mode 600), ocis-url (the address you open oCIS at) |
| `DockerAppData/ocis/data` | `/var/lib/ocis` | files, spaces, users and search index |

Archives (dist/):

~~~
fd7e3b62cf034f869541d5514e1396e5c838495261aaf54bb77675ed9880ff73  ocis_x86_64.tar.gz
2668d1149e96700e98301646e91a4d5c393bd693405163b254248b827102858b  ocis_aarch64.tar.gz
~~~

## Build and test

~~~sh
make build   # regenerate package/ and dist/ from tos7-spec.json + image-lock.json
make test    # static checks, official TOSAppSelfTestingTool, live Docker smoke test
~~~

No timezone is set: the containers use the NAS timezone. No root, no privileged mode, no host network, no reserved TOS port.

## License

Packaging files: MIT, see [LICENSE](LICENSE). ownCloud Infinite Scale itself: Apache-2.0, see [NOTICE](NOTICE).
