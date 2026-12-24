# MSEmbed embed notes

Short notes for opening the MSEmbed player and putting it on a site.

The player is at [msembed.xyz](https://msembed.xyz). This repository is only the notes. It does not contain the player source.

## Before you embed

You need a numeric TMDB ID.

For a series you also need the season and the episode. If those are missing, the player opens season 1, episode 1.

A normal embed does not need an account or an API key.

IMDb IDs such as `tt0137523` are not accepted. Use the TMDB number.

## Movie link

Inception is TMDB `27205`:

```text
https://msembed.xyz/#movie=27205
```

Put that link in an iframe:

```html
<iframe
  src="https://msembed.xyz/#movie=27205"
  title="MSEmbed player"
  width="100%"
  height="480"
  style="border: 0; aspect-ratio: 16 / 9;"
  allow="autoplay; fullscreen"
  allowfullscreen
></iframe>
```

Replace `27205` with the movie you want.

## Series link

Stranger Things, season 1, episode 1:

```text
https://msembed.xyz/#tv=66732&season=1&episode=1
```

```html
<iframe
  src="https://msembed.xyz/#tv=66732&season=1&episode=1"
  title="MSEmbed player"
  width="100%"
  height="480"
  style="border: 0; aspect-ratio: 16 / 9;"
  allow="autoplay; fullscreen"
  allowfullscreen
></iframe>
```

Use season `0` for specials when the show has them.

## Try a title first

Open the test player on the site, enter the ID, and load it before you paste the iframe:

<https://msembed.xyz/#test-player>

The full public reference is also on the site:

<https://msembed.xyz/docs>

## Pages in this repo

| Page | What it covers |
| --- | --- |
| [Embed](docs/embed.md) | Movie and series links, and the iframe. |
| [Options](docs/options.md) | Query links, autoplay, and ID rules. |
| [Subtitles](docs/subtitles.md) | Built-in tracks and your own subtitle file. |
| [Lists](docs/lists.md) | Public JSON lists of TMDB IDs. |
| [Problems](docs/problems.md) | Blank iframe, bad ID, autoplay, missing subtitles. |

## Other files

- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)
- [License](LICENSE)

Available quality, audio, and subtitle languages depend on the title.

For entertainment purposes only.
