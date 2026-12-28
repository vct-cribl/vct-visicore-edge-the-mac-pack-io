# VisiCore - The Mac Pack

[![Latest release][badge-latest]][latest] [![License][badge-license]][license]

## About this Pack

The Mac Pack collects security and stability events from Macs with Cribl Edge.
It uses only built-in Cribl Sources, with no scripts. Every Source is off by
default, so you turn on only what you need.

## Deployment

1. Turn on the Sources you need.
2. Route the events to your Destination by `__packsource`.

Every Source sets `__packsource` to the Pack ID and the Source name without
`vct_in_`, for example `vct-visicore-edge-the-mac-pack-io.macos_ul_all`.

Don't select this Pack as a Pipeline in one of your Routes. Its events would be
processed twice.

## Sources

### Apple Unified Logs

Choose one of these two options:

- **All in one:** turn on only `vct_in_macos_ul_all`. It uses far less CPU
  than all six separate Sources.
- **Pick your own:** turn on only the separate Sources you need. Start with the
  first two.

**Don't turn on `vct_in_macos_ul_all` together with any other Source in this
table.** Events would arrive twice. See [Performance](#performance).

| Source | Collects | Turn on |
| --- | --- | --- |
| `vct_in_macos_ul_authentication` | Screen unlocks, and SSH, Screen Sharing, and SMB logins | Always |
| `vct_in_macos_ul_system_security` | Malware detections, log tampering, and changes to system extensions, login items, and MDM profiles | Always |
| `vct_in_macos_ul_tcc_privacy` | App permissions added, changed, or reset, such as camera or Full Disk Access | To review app permissions |
| `vct_in_macos_ul_application_firewall` | Blocked connections and firewall changes | If you use the macOS firewall |
| `vct_in_macos_ul_volume_mounts` | Disk images and Mac-formatted drives opened and ejected | To track software from disk images |
| `vct_in_macos_ul_stability` | Crashes, memory pressure, and overheating | For IT health data |
| `vct_in_macos_ul_all` | Everything above | Alone, instead of the six above |

### Log files

| Source | Reads by default |
| --- | --- |
| `vct_in_macos_file_system_log` | `/var/log/system.log` |
| `vct_in_macos_file_install_log` | `/var/log/install.log` |
| `vct_in_macos_file_sudo_log` | `/var/log/sudo.log`, if `sudo` is set to write it |
| `vct_in_macos_file_wifi_log` | `/var/log/wifi.log` |
| `vct_in_macos_file_jamf_pro` | `/var/log/jamf.log` |
| `vct_in_macos_file_jamf_protect` | `/var/log/JamfProtect.log` |
| `vct_in_macos_file_munki` | Munki logs in `/Library/Managed Installs/Logs` |
| `vct_in_macos_file_osquery` | osquery results and snapshots in `/var/log/osquery` |

By default, log file Sources check for new lines every 60 seconds and skip
lines that were there before. You can change the folder and the interval in
each Source.

If a log file Source collects nothing, check that Edge can read the file. Only
root and admin accounts can read some macOS logs, such as `system.log`.

## Performance

Each Unified Logs Source reads the macOS log on its own, so fewer Sources use
less CPU. For example, on a recent Mac:

- **All in one:** about 5% of one CPU core.
- **All six separate Sources:** about 25% of one CPU core.

Your numbers depend on the Mac and how busy it is.

## Extensions

Two optional Packs add more readings. Install only the ones you need:

- [Power][power]: battery health and thermal conditions.
- [GPU][gpu]: GPU use, power, temperatures, and memory on Apple silicon Macs.

## Fields

Events get standard [OCSF][ocsf] fields where they apply, such as `class_uid`.

osquery events also get a `datatype`, which matches the `sourcetype` in
[Splunk's osquery add-on][ta-osquery]:

| Variable | Default |
| --- | --- |
| `vct_datatype_osquery_results` | `osquery:results` |
| `vct_datatype_osquery_snapshots` | `osquery:snapshots` |

### If you use Splunk

Set `vct_enable_splunk_fields` to `true` to add an `index` and a `sourcetype`.
The `sourcetype` is the `datatype` for osquery events, and `__packsource` for
all other events.

| Variable | Default index | Used for |
| --- | --- | --- |
| `vct_index_security` | `macos_security` | All other events |
| `vct_index_health` | `os` | Events from `vct_in_macos_ul_stability` |

## Upgrades

See [Upgrade an Existing Pack][upgrade] in the Cribl docs.

## Release Notes

### Version 0.8.4 - 2026-12-28

- Initial release
- Six Apple Unified Logs Sources for logins, system security, app privacy,
  firewall, disk images, and stability, and one that combines all six
- Eight log file Sources for macOS, Jamf Pro, Jamf Protect, Munki, and osquery
- OCSF fields, and optional Splunk fields
- Sample events for every Pipeline. Personal details are replaced with example
  values. The Jamf Protect samples come from Jamf, under the MIT license.

## Authors

- Jacob Evans - <jevans@visicoretech.com>
- VisiCore Tech - <CriblPacks@VisiCoreTech.com>

## Contributing to the Pack

Open an issue or a pull request in the [GitHub repository][repo], or email
<CriblPacks@VisiCoreTech.com>. VisiCore Tech supports this Pack on a
best-effort basis.

## License

This Pack uses the following license: [Apache 2.0][license].

[badge-latest]: https://img.shields.io/github/v/release/VisiCore/vct-visicore-edge-the-mac-pack-io
[latest]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-io/releases/latest
[badge-license]: https://img.shields.io/github/license/VisiCore/vct-visicore-edge-the-mac-pack-io
[gpu]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-gpu-io
[license]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-io/blob/main/LICENSE
[ocsf]: https://schema.ocsf.io/
[power]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-power-io
[repo]: https://github.com/VisiCore/vct-visicore-edge-the-mac-pack-io
[ta-osquery]: https://github.com/splunk/TA-osquery
[upgrade]: https://docs.cribl.io/edge/packs/#upgrading
