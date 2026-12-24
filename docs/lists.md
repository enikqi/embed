# Lists

MSEmbed publishes JSON lists of TMDB IDs you can drop into a player link. No API key is required. Browser requests are allowed.

| List | URL | Each item |
| --- | --- | --- |
| Movies | <https://msembed.xyz/api/list/movie> | `tmdb_id` |
| Series | <https://msembed.xyz/api/list/tv> | `tmdb_id` |
| Episodes | <https://msembed.xyz/api/list/episode> | `tmdb_id`, `s`, `e` |

## Movie item

```json
{ "tmdb_id": 27205 }
```

Use that number in a movie link:

```text
https://msembed.xyz/#movie=27205
```

## Episode item

```json
{ "tmdb_id": 66732, "s": 1, "e": 1 }
```

`s` is the season and `e` is the episode:

```text
https://msembed.xyz/#tv=66732&season=1&episode=1
```

## Counts

A small counts response is also public:

```text
https://msembed.xyz/api/list/counts
```

It returns the current catalog sizes for movies, series, and episodes. Those live totals can differ from any numbers shown on the homepage.

## Limits

The lists are cached for about 5 minutes. Requests are rate limited, so retry after a short wait if a call fails.
