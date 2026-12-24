# Troubleshooting

## The iframe is blank

- Confirm the `src` uses `https://msembed.xyz`.
- Confirm the TMDB ID is numeric.
- For a TV episode, include `season` and `episode`, or accept the default of season 1, episode 1.
- Allow the iframe to load scripts and media from `msembed.xyz`.

## The player says the ID is invalid

Use a numeric TMDB ID. IMDb IDs such as `tt0137523` are not accepted.

## A TV link opens the wrong episode

Check `season` and `episode`. If either value is missing, the player uses season 1 and episode 1. Use season `0` for specials.

## Autoplay does not start

Browsers can block autoplay with sound. The viewer can press play. Use `autoplay=0` when the page should wait for a click.

## Subtitles do not appear

- Open the subtitle menu and choose a language.
- Not every title has every language.
- For an external file, use an HTTPS `.vtt` or `.srt` URL that allows cross-origin requests.
- Encode `sub_url` if the file URL contains `&`.

## The catalog list request fails

Retry after a short wait. The list endpoints are rate limited and cached for about 5 minutes.
