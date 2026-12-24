# Getting started

MSEmbed Play can be opened as a normal page or embedded in another site.

## Requirements

- A numeric TMDB ID.
- For a TV episode, the season and episode numbers.
- An iframe, if the player should appear inside your own page.

No MSEmbed API key is required.

## Open a title

Movie:

```text
https://msembed.xyz/#movie=27205
```

TV episode:

```text
https://msembed.xyz/#tv=66732&season=1&episode=1
```

## Embed a title

Use the same player link as the iframe `src`.

```html
<iframe
  src="https://msembed.xyz/#movie=27205"
  title="MSEmbed Play"
  style="width: 100%; aspect-ratio: 16 / 9; border: 0;"
  allow="autoplay; fullscreen; picture-in-picture 'none'"
></iframe>
```

Keep the iframe responsive with a 16:9 aspect ratio. Allow `autoplay` and `fullscreen`.

## Test before embedding

The site includes a test player at <https://msembed.xyz/#test-player>. Enter a TMDB ID, choose Movie or TV Show, and click **Load Player**. The page also shows the player link and a copyable iframe snippet.

## Next steps

- [Movie embed](movie-embed.md)
- [TV embed](tv-embed.md)
- [Parameters](parameters.md)
- [Subtitles](subtitles.md)
