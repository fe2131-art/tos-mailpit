# Mailpit for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Mailpit](https://github.com/axllent/mailpit)
— an open-source email and SMTP testing tool with a
web interface — for TerraMaster NAS devices running
TOS 7.0+.

Single container, no external database. Packaged from
the official Mailpit container image,
`axllent/mailpit:v1.34.1`. Captured messages are stored
in the TOS data folder (the most recent 500 are kept by
default). Only the web interface port is published; the
SMTP port (1025) is not published, so applications
cannot deliver mail to it over SMTP from the LAN —
messages can be sent through the REST API instead. The
POP3 server stays disabled.

## License

Mailpit is licensed under the **MIT License**; see
`upstream-LICENSE.txt`.

## First run

Open the app from the TOS desktop. There is no login
and the connection is unencrypted HTTP, so anyone who
can reach the port can view, send and delete captured
messages. Use it only on a trusted LAN, never expose it
to the internet. The first download is about 18 MB.

## Package contents

The submitted package
(`mailpit-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `mailpit-fe2131art.lang`
and `mailpit-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both packages
deterministically; the resulting sha256 values match
the submitted release assets.

## Links

- Upstream: https://github.com/axllent/mailpit
- Official site: https://mailpit.axllent.org/
