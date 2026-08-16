# postfix (Cygwin port, 3.5.8)

Postfix 3.5.8 built as a Cygwin package, matching the version RHEL 8.10 ships
(`postfix-3.5.8-7.el8`). Cygwin's own package is frozen at 2.11.9-1 (2017), so
this port forward-ports the Cygwin patch to the current RHEL release.

Built for, and consumed by,
[cyg-rhel-8.10](https://github.com/phdye-cygwin/cyg-rhel-8.10), a no-admin
RHEL 8.10 replica for Cygwin. This repository holds the buildable source: the
pristine upstream tarball, the Cygwin port patch, and the `cygport` recipe.
It does not carry built binaries; build them with `cygport postfix.cygport
all` inside a Cygwin shell with `cygport` installed.

## What's here

- `postfix.cygport` — the build recipe. Notably adds `-DFD_SETSIZE=1024`
  (without it, Postfix 3.x's `master` panics `event_enable_read: bad file
  descriptor: 64` on Cygwin's 64-fd `select()` cap) and registers the service
  with `master -d` (3.x daemonizes by default; Cygwin's service manager needs
  it not to).
- `postfix-3.5.8-1-cygwinport.patch` — the Cygwin port itself, forward-ported
  from Christian Franke's original 2.11.9-1 Cygwin port. Covers `makedefs`
  platform detection, `sys_compat.c` uid/gid emulation, and the
  `CYGWIN-PATCHES` packaging glue (README, sample `main.cf`,
  `postfix-config`).
- `postfix-3.5.8.tar.gz` — pristine upstream source, Source0 from AlmaLinux's
  `postfix-3.5.8-7.el8.src.rpm` (sha256
  `22582628cf3edc18c5155c9ff44543dd95a9435fb68135d76a99f572cb07456f`).

## License

`LICENSE` and `TLS_LICENSE` are upstream Postfix's own, verbatim: dual
IBM Public License 1.0 / Eclipse Public License 2.0. They govern the
pristine source. The Cygwin port patch is a derivative work of that source
and is offered under the same terms. See `NOTICE` for attribution.
