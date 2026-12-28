# Changelog

Every release of venom-console is listed here, newest first. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/). Releases live on the branch of their line
(`0.x`, `1.x`) and each one is tagged, so any version can be installed,
read and patched:

    pip install "venom-console==0.0.2"
    git checkout v0.0.1

## [Unreleased]

## [1.0.0] - 2026-12-28

The first stable release. Everything documented keeps working in every 1.x release; the
[API stability page](https://venom.twelveai.app/docs/1.x/stability) says exactly what that covers.

### Changed

- The `.env.example` of a new application has an empty `APP_KEY`; its `.env` still gets a real one.
- `venom new` writes an application for the 1.x line: `venom-framework>=1.0,<2` and `venom-orm>=1.0,<2`.
- An install that falls back to GitHub takes the `1.x` branches.
- Tested on Python 3.11 to 3.15.

## [0.0.10] - 2026-12-22

### Fixed

- `this.fail()` is typed `NoReturn` instead of `None`, so a type checker knows a guard that fails ends there and narrows
  what follows. No change at runtime.

## [0.0.9] - 2026-12-22

### Added

- The package ships a `py.typed` marker, so type checkers read its type hints.

## [0.0.8] - 2026-12-22

### Security

- `venom new` leaves the session cookie's `secure` setting to the framework (`env('SESSION_SECURE_COOKIE')`),
  so cookies are Secure on HTTPS by default, and writes `trusted_proxies` into `config/app.py`.

## [0.0.7] - 2026-12-12

### Added

- `venom new --database=sqlsrv`: a new application set up for SQL Server, with the `sqlsrv` connection in `config/database.py`, port 1433 in `.env` and `venom-orm[sqlsrv]` in its dependencies. SQL Server is also offered when `venom new` asks which database to use.

## [0.0.6] - 2026-12-11

### Added

- `venom new` writes `package.json` and `vite.config.js`, so `npm install` and `npm run dev` work in a new project. The config holds a small plugin that tells Venom where the dev server is and reloads the browser when a view, a route or a translation changes. `node_modules/`, `public/build/` and `public/hot` are ignored by git.

### Changed

- `venom new` writes `venom-framework>=0.0.15,<0.1`.

## [0.0.5] - 2026-12-11

### Changed

- `venom new` writes `venom-framework>=0.0.14,<0.1` and `venom-orm>=0.0.7,<0.1`, and a commented `[tool.venom.paths]` table in `pyproject.toml` that shows the default folders and how to move them.

## [0.0.4] - 2026-12-10

### Changed

- `venom new` writes current version floors, `venom-framework>=0.0.13,<0.1` and `venom-orm>=0.0.6,<0.1`, so a new app always gets a framework and ORM that work together. VenomORM is installed in every new project.

## [0.0.3] - 2026-12-10

### Changed

- Generators follow Laravel: relationships as methods, migrations with `up()`/`down()`.

## [0.0.2] - 2026-12-09

### Changed

- Piravel is now Venom. This package was published as `piravel-console` 0.0.1 and is now `venom-console` (`pip install venom-console`). Nothing else changed.

## [0.0.1] - 2026-12-09

The first release. The command framework and the `venom` executable.

[Unreleased]: https://github.com/Laozofficial/venom-console/compare/v0.0.6...0.x
[0.0.6]: https://github.com/Laozofficial/venom-console/compare/v0.0.5...v0.0.6
[0.0.5]: https://github.com/Laozofficial/venom-console/compare/v0.0.4...v0.0.5
[0.0.4]: https://github.com/Laozofficial/venom-console/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/Laozofficial/venom-console/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/Laozofficial/venom-console/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/Laozofficial/venom-console/releases/tag/v0.0.1
