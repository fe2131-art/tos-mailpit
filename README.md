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

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-mailpit#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
