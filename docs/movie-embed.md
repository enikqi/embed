# Movie embed

Set the movie TMDB ID after `#movie=`.

| Value | Required | Description |
| --- | --- | --- |
| `movie` | Yes | Numeric TMDB ID of the film. |

## Player link

```text
https://msembed.xyz/#movie=27205
```

## Iframe

```html
<iframe
  src="https://msembed.xyz/#movie=27205"
  title="MSEmbed Play"
  style="width: 100%; aspect-ratio: 16 / 9; border: 0;"
  allow="autoplay; fullscreen; picture-in-picture 'none'"
></iframe>
```

## Query string

A movie can also be opened with `tmdb` or `id`:

```text
https://msembed.xyz/?tmdb=27205
https://msembed.xyz/?id=27205
```

Use a numeric TMDB ID. IMDb IDs are not accepted.

## Click to play

Add `autoplay=0` if the player should wait until the viewer presses play:

```text
https://msembed.xyz/#movie=27205&autoplay=0
```

See [Parameters](parameters.md) and [Subtitles](subtitles.md).
