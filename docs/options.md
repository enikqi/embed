# Options

The usual links use a hash:

```text
https://msembed.xyz/#movie=27205
https://msembed.xyz/#tv=66732&season=1&episode=1
```

The same player also accepts a query string. After it opens, the address is rewritten to the hash form.

## Query string

| Name | When you need it | Meaning |
| --- | --- | --- |
| `tmdb` or `id` | Always | Numeric TMDB ID. |
| `type` | Series | Set `type=tv`. A movie can leave this out. |
| `season` | Series, optional | Defaults to `1`. Use `0` for specials. |
| `episode` | Series, optional | Defaults to `1`. |
| `autoplay` | Optional | `0` waits for the viewer to press play. |
| `sub_url` | Optional | HTTPS address of a subtitle file. |
| `sub_label` | Optional | Name shown for that subtitle. |
| `sub_lang` | Optional | Language code, such as `en` or `sq`. |

Movie examples:

```text
https://msembed.xyz/?tmdb=27205
https://msembed.xyz/?id=27205
```

Series example:

```text
https://msembed.xyz/?tmdb=66732&type=tv&season=1&episode=1
```

## Autoplay

By default the player tries to start when the page opens. Some browsers still block autoplay with sound. The viewer can press play.

Add `autoplay=0` when the page should wait:

```text
https://msembed.xyz/#movie=27205&autoplay=0
https://msembed.xyz/#tv=66732&season=1&episode=1&autoplay=0
https://msembed.xyz/?tmdb=27205&autoplay=0
```

## IDs

Pass a numeric TMDB ID. Do not pass an IMDb ID, and do not use the `imdb` query name.

```text
Good:  https://msembed.xyz/#movie=27205
Bad:   https://msembed.xyz/#movie=tt1375666
```

Subtitle file options are covered in [Subtitles](subtitles.md).
