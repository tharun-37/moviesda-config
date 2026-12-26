# Moviesda addon configuration

Edit `config.json` and commit to `main`. Every install of the Moviesda Stremio addon picks up changes within ~30 seconds.

```json
{
  "domain": "moviesda37.com",
  "latestUrl": "/moviesda-tamil-movies-2026/"
}
```

## Settings

- **domain**: The Moviesda site domain (e.g., `moviesda38.com`)
- **latestUrl**: The yearly archive page path for "Latest Movies" catalog (e.g., `/moviesda-tamil-movies-2026/`)

## Changing the yearly archive

When a new year starts (e.g., 2027), update `latestUrl` to:
```json
"latestUrl": "/moviesda-tamil-movies-2027/"
```

The addon will automatically start showing movies from the new year's archive page.
