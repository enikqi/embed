# MSEmbed Documentation

MSEmbed Play is an embeddable player for movies and TV episodes. Add it to a page with a public iframe URL and a numeric TMDB ID. No API key is required.

This repository contains documentation only. It does not contain the MSEmbed application source code.

## Live website

- Website: <https://msembed.xyz>
- Docs: <https://msembed.xyz/docs>
- Movie example: <https://msembed.xyz/#movie=27205>
- TV example: <https://msembed.xyz/#tv=66732&season=1&episode=1>

## What MSEmbed offers

- Movies by TMDB movie ID.
- TV episodes by TMDB TV ID, season, and episode.
- A single player link that can be opened directly or placed in an iframe.
- Automatic subtitle tracks when a matching track is available.
- External WebVTT or SRT subtitles through `sub_url`.
- Autoplay, or click-to-play with `autoplay=0`.
- Playback controls for quality, audio, subtitles, volume, seek, and fullscreen.
- Public catalog lists of movie, TV, and episode TMDB IDs.

## Quick start

Copy a player link, put it in the iframe `src`, and replace the TMDB ID.

### Movie

```html
<iframe
  src="https://msembed.xyz/#movie=27205"
  title="MSEmbed Play"
  style="width: 100%; aspect-ratio: 16 / 9; border: 0;"
  allow="autoplay; fullscreen; picture-in-picture 'none'"
></iframe>
```

### TV episode

```html
<iframe
  src="https://msembed.xyz/#tv=66732&season=1&episode=1"
  title="MSEmbed Play"
  style="width: 100%; aspect-ratio: 16 / 9; border: 0;"
  allow="autoplay; fullscreen; picture-in-picture 'none'"
></iframe>
```

## Public player links

Movie:

```text
https://msembed.xyz/#movie={tmdbId}
```

TV episode:

```text
https://msembed.xyz/#tv={tmdbId}&season={season}&episode={episode}
```

If season or episode is omitted, the player opens season 1, episode 1.

The same title can also be opened with a query string:

```text
https://msembed.xyz/?tmdb=27205
https://msembed.xyz/?tmdb=66732&type=tv&season=1&episode=1
```

After the player opens, the address is rewritten to the hash form.

## Documentation

| Page | Description |
| --- | --- |
| [Getting started](docs/getting-started.md) | Basic setup and embed requirements. |
| [Movie embed](docs/movie-embed.md) | How to embed a movie with a TMDB ID. |
| [TV embed](docs/tv-embed.md) | How to embed a TV episode. |
| [Parameters](docs/parameters.md) | Hash and query options, including autoplay. |
| [Subtitles](docs/subtitles.md) | Built-in tracks and external subtitle files. |
| [Catalog lists](docs/catalog.md) | Public JSON lists of TMDB IDs. |
| [Troubleshooting](docs/troubleshooting.md) | Common embed and playback issues. |
| [FAQ](docs/faq.md) | Frequently asked questions. |
| [Contributing](CONTRIBUTING.md) | How to improve this documentation. |
| [Security](SECURITY.md) | How to report a documentation or public embed concern. |

## Notes

Playback, audio, and subtitle availability vary by title and episode. Website owners are responsible for how they use public embeds and for following applicable laws and content policies.

MSEmbed uses TMDB data. This product uses the TMDB API but is not endorsed or certified by TMDB.
