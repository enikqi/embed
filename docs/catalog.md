# Catalog lists

These endpoints return TMDB IDs that can be used in a player link. The response is a JSON array. No API key is required, and browser requests are allowed.

| Endpoint | Returns |
| --- | --- |
| `GET /api/list/movie` | Movie IDs. Each item has `tmdb_id`. |
| `GET /api/list/tv` | Series IDs. Each item has `tmdb_id`. |
| `GET /api/list/episode` | Episodes. Each item has `tmdb_id`, `s`, and `e`. |

## Movie list

```text
https://msembed.xyz/api/list/movie
```

```json
[
  { "tmdb_id": 27205 },
  { "tmdb_id": 68721 }
]
```

## Series list

```text
https://msembed.xyz/api/list/tv
```

## Episode list

```text
https://msembed.xyz/api/list/episode
```

```json
[
  { "tmdb_id": 66732, "s": 1, "e": 1 }
]
```

Use a movie `tmdb_id` in `#movie=`. Use an episode `tmdb_id`, `s`, and `e` in `#tv=`, `season`, and `episode`.

Lists are cached for about 5 minutes and are rate limited.
