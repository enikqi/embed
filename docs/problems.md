# Problems

## The iframe stays blank

- The `src` should start with `https://msembed.xyz`.
- The ID should be a TMDB number, not a title and not an IMDb ID.
- For a series, include season and episode, or accept S1E1.
- The page that holds the iframe must be allowed to load `msembed.xyz`.

Open the same player link in a normal tab. If that tab fails too, the link is the problem. If the tab works and the iframe does not, check the iframe markup and the site that embeds it.

## The player asks for a numeric TMDB ID

The link used an IMDb ID, a title, or another value that is not a TMDB number.

Fight Club on TMDB is `550`, not `tt0137523`.

## A series opened the wrong episode

Check `season` and `episode`. Missing values fall back to season 1, episode 1. Specials use season `0`.

A series query link also needs `type=tv`. Without it, the player treats the ID as a movie.

## Playback does not start by itself

Browsers often block autoplay with sound until the viewer interacts with the page. Press play, or add `autoplay=0` if you do not want the player to try.

## Subtitles are missing

- Open the subtitle menu and choose a track.
- The title may not include the language you want.
- An external file needs an HTTPS `.vtt` or `.srt` URL, and the file host must allow cross-origin requests.
- If the file URL contains `&`, encode `sub_url`.

## A list request fails

Wait a moment and try again. List responses are cached for about 5 minutes and are rate limited.
