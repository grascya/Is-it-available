# Configuration

`DEFAULT_COUNTRY: Ghana`

## How country resolution works

- The skill checks service availability against `DEFAULT_COUNTRY` above.
- To change your home country permanently, edit the value after `DEFAULT_COUNTRY:` (use the full country name, e.g. `Nigeria`).
- If a request names a specific country (e.g. "is this available in Germany?"), that country overrides `DEFAULT_COUNTRY` for that request only.
