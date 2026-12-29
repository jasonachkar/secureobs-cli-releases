# secureobs

Command-line interface for SecureObs.

`secureobs` validates and uploads results from independent security scanners
(such as LASA) to SecureObs over authenticated HTTPS, manages your active
organization and project context, and evaluates build gates.

Nothing leaves your machine unless you run an upload command.

## First steps

```sh
secureobs version
secureobs --help
secureobs doctor
```

## Documentation

- CLI guide: https://docs.secureobs.com/integrations/cli/
- Troubleshooting: https://docs.secureobs.com/troubleshooting/cli/
- Release notes: https://docs.secureobs.com/changelog/

See `THIRD_PARTY_NOTICES.txt` in this archive for Go module dependencies.
