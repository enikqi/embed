# Parameters

Player options can be set in the hash or in the query string.

## Hash links

```text
https://msembed.xyz/#movie=27205
https://msembed.xyz/#tv=66732&season=1&episode=1
```

## Query links

| Value | Required | Description |
| --- | --- | --- |
| `tmdb` or `id` | Yes | Numeric TMDB ID. |
| `type` | For TV | Use `tv` for a series episode. Movies can omit this. |
| `season` | No | TV season. Defaults to `1`. |
| `episode` | No | TV episode. Defaults to `1`. |
| `autoplay` | No | `0` waits for a click. |
| `sub_url` | No | HTTPS URL of an external subtitle file. |
| `sub_label` | No | Label shown for the external subtitle. |
| `sub_lang` | No | Language code for the external subtitle. |

After the player opens, the address is rewritten to the hash form, such as `#movie=27205`.

## Autoplay

The player tries to start when the link opens. Add `autoplay=0` to wait until the viewer presses play. Browsers may still block autoplay with sound.

```text
https://msembed.xyz/#movie=27205&autoplay=0
https://msembed.xyz/#tv=66732&season=1&episode=1&autoplay=0
https://msembed.xyz/?tmdb=27205&autoplay=0
```

## IDs

Use a numeric TMDB ID. Do not pass an IMDb ID. A request with `imdb` is rejected.
