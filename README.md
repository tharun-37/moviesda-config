# Moviesda addon configuration

Edit `config.json` and commit to `main`. Every install of the Moviesda / Nuvio addon picks up changes within ~30 seconds.

```json
{
  "domain": "moviesda37.com",
  "dubbedDomain": "isaidubmovies.com",
  "latestYear": "2026",
  "latestUrl": "/moviesda-tamil-movies-2026/"
}
```

## Settings

- **domain**: The Moviesda site domain (e.g., `moviesda38.com`)
- **dubbedDomain**: The IsaiDub site domain (e.g., `isaidubmovies.com`). Change this whenever IsaiDub moves to a new domain â€” all catalogs, search, meta and streams follow automatically, and previously saved `isaidub:` links are rewritten to the new domain.
- **latestUrl**: The yearly archive page path for "Latest Movies" catalog (e.g., `/moviesda-tamil-movies-2026/`)

Also accepts the alias keys `isaidubDomain`, `isadubDomain`, `dubbed`, or `isaidub` for `dubbedDomain`, and `moviesdaDomain` for `domain`.

## Changing the yearly archive

When a new year starts (e.g., 2027), update `latestUrl` to:
```json
"latestUrl": "/moviesda-tamil-movies-2027/"
```

The addon will automatically start showing movies from the new year's archive page.

## Changing the IsaiDub domain

When IsaiDub changes domains, just set `dubbedDomain` to the new host (no protocol or trailing slash):
```json
"dubbedDomain": "isaidubmovies.com"
```

Commit to `main` â€” the addon refreshes its index and rewrites saved `isaidub:` links within ~30 seconds. Users do not need to reinstall.
