# Changelog

All notable changes are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org).

## [Unreleased]

## [0.3.0] - 2026-12-28

### Added

- gnss_ptp_clockclass: `--ts2phc.clock` selects the clock whose servo lines
  count.

### Changed

- gnss_ptp_clockclass: if ts2phc logs several clocks, the worst one counts.
  Before, it was the clock of the last line. Nothing changes with one clock.
- gnss_ptp_clockclass: `chronyc` is called with `-n`, so it makes no reverse
  DNS lookup.

### Fixed

- gnss_ptp_clockclass: ts2phc's servo state `s3` (locked stable) counts as
  locked, like `s2`. Lines from ts2phc's own holdover do not.
- gnss_ptp_clockclass: clockClass 6 no longer stays announced when the
  systemd unit state or ptp4l's settings cannot be read. The last unit state
  counts for `--max-age`; with a failing GET the class is still lowered,
  never raised.
- A ts2phc line from the future (the clock was set back) no longer counts as
  fresh, in gnss_ptp_clockclass and in `ts2phc_up`.
- `--ts2phc.source=file`: a log from before the last boot no longer counts
  as fresh.

### Security

- The local socket name used to talk to ptp4l has a random part. Before, any
  local user could take the name first and block the connection.
- The example unit of gnss_ptp_clockclass allows IP traffic to localhost
  only. SECURITY.md names the risk that remains, and the documentation says
  that GNSS fix and spoofing indications do not influence the clockClass.
- Release archives are built without write permissions; a separate job
  attests and publishes them.

## [0.2.0] - 2026-11-23

### Added

#### gnss_ptp_clockclass (new, separate program)

- Daemon that sets the clockClass a ts2phc-disciplined ptp4l grandmaster
  announces: 6 while ts2phc's servo is locked (`s2`, fresh line, small
  offset), 7 with accuracy unknown for a limited holdover, 248 otherwise;
  leap second flags from `chronyc tracking`. Port of the clockClass part
  of a shell script, with the same thresholds as defaults.
- Follows ts2phc's journal, evaluates every second, sends `SET
  GRANDMASTER_SETTINGS_NP` only on a change; `--dry-run` computes and logs
  without sending. Lock memory per ptp4l PID in `/run`.
- systemd `Type=notify` unit with watchdog in
  `contrib/gnss_ptp_clockclass/`; documentation in
  `docs/gnss_ptp_clockclass.md`; own release archives
  `gnss_ptp_clockclass-<version>.linux-<arch>.tar.gz`.
- GRANDMASTER_SETTINGS_NP (linuxptp management ID 0xC001) encoder and
  decoder, tested against responses recorded from linuxptp 4.2, fuzzed.

### Changed

- gnss_ptp_exporter: the ptp4l client binds its abstract socket under the
  program name. The exporter stays read-only; a test checks that it cannot
  reach the helper's SET code. Its release archives keep their name and
  layout.

## [0.1.0] - 2026-11-23

### Added

- gpsd collector: fix mode, satellites visible/used per constellation,
  counted once per satellite across signals (`gnssid`, `svid`), C/N0 mean
  and max of used satellites.
- ptp4l collector over the management socket (GET only, read-only socket
  by default): port state, grandmaster role, clockClass, clockAccuracy,
  grandmaster clockClass, steps removed, offset, path delay, gmPresent.
- ts2phc collector from journald or a log file: servo state, offset,
  frequency, age of the newest servo line, per PHC.
- u-blox collector (opt-in): UBX MON-RF jamming, noise, AGC and antenna
  state per RF block; NAV-STATUS spoofing state; polled through gpsd.
- Example systemd unit, Prometheus scrape config and alerting rules.
