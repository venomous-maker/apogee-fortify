# Changelog

Every release of apogee-fortify, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.2 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.1 (2026-12-29)

### Security

- **Signing in no longer tells which accounts exist.** An unknown email was refused without
  checking a password, so the time of a refusal told an attacker whether the address had an
  account. Now it costs one password check too, as a wrong password does
  (`Passwords.checkNobody`, from apogee-auth 0.3.1).

## 0.3.0 (2026-12-29)

- Needs grav 1.24.0 or later, and the new releases of the packages it depends on.

## 0.2.0 (2026-12-18)

- Uses the releases that fix the issues reported by @Steiner-254: apogee-http 0.5.0,
  apogee-validation 0.4.0, apogee-mail 0.5.0, grav-db 0.4.1 and grav-orbit 0.4.0.

### Requirements

- Needs grav 1.17.0 or later.

## 0.1.4 (2026-12-15)

- Dependencies moved to their new releases: apogee-validation 0.3.0, apogee-session 0.2.5, apogee-auth 0.2.5, apogee-package 0.1.4, apogee-crypt 0.2.4.

## 0.1.3 (2026-12-09)

- Needs grav 1.15.1 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own, and with 1.15.0 a dependency's
  named import (grav-cache's `RateLimiter`) outranked the tests' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-container 0.2.1, apogee-http 0.3.1, apogee-routing 0.3.1, apogee-session 0.2.4, apogee-validation 0.2.2, apogee-auth 0.2.4, apogee-crypt 0.2.3, apogee-config 0.2.1, apogee-mail 0.3.3, apogee-package 0.1.3, grav-orbit 0.3.2, apogee-testing 0.1.2.

## 0.1.2 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-auth, apogee-crypt, apogee-mail, apogee-package, apogee-session.

## 0.1.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-crypt, apogee-mail, apogee-package, grav-db, grav-orbit.

## 0.1.0 (2026-11-25)

- Registration, login with a two-factor challenge, logout, password reset by
  email, email verification by signed link, password confirmation and change,
  and two-factor setup with recovery codes (RFC 6238), as routes.
- Two-factor codes and secrets come from std's `Totp` and `Base32` (needs grav
  1.13.0 or newer).
- `ModelUsers` for an Orbit model; `FortifyUsers` for anything else.
- Reset tokens as an Orbit model with its migration; an Orbit store and a
  memory one; a migration adding `email_verified_at` and `two_factor` to the
  users table when missing.
- `FortifyPackage`: connects itself to an apogee-framework app (settings, the
  routes in the web group, the users from auth.model, the links by email).

### Dependencies

- Uses apogee-http 0.3.0, apogee-routing 0.3.0, apogee-session 0.2.2, apogee-validation 0.2.1, apogee-auth 0.2.2, apogee-crypt 0.2.0, apogee-mail 0.3.0, apogee-package 0.1.0, grav-orbit 0.3.0, apogee-testing 0.1.1 (from their GitHub tags).
