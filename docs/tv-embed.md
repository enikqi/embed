# TV embed

Set the show TMDB ID, season, and episode in the same link. If season or episode is omitted, the player opens season 1, episode 1.

| Value | Required | Description |
| --- | --- | --- |
| `tv` | Yes | Numeric TMDB ID of the show. |
| `season` | No | Season number. Use `0` for specials. Defaults to `1`. |
| `episode` | No | Episode number, starting at `1`. Defaults to `1`. |

## Player link

```text
https://msembed.xyz/#tv=66732&season=1&episode=1
```

## Iframe

```html
<iframe
  src="https://msembed.xyz/#tv=66732&season=1&episode=1"
  title="MSEmbed Play"
  style="width: 100%; aspect-ratio: 16 / 9; border: 0;"
  allow="autoplay; fullscreen; picture-in-picture 'none'"
></iframe>
```

## Query string

A series link must include `type=tv`:

```text
https://msembed.xyz/?tmdb=66732&type=tv&season=1&episode=1
https://msembed.xyz/?id=66732&type=tv&season=1&episode=1
```

## Click to play

```text
https://msembed.xyz/#tv=66732&season=1&episode=1&autoplay=0
```

Season `0` is used for specials when the title has them.

See [Parameters](parameters.md) and [Catalog lists](catalog.md).
