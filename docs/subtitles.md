# Subtitles

If the title has subtitle tracks, the viewer can turn them on from the player and pick a language. Not every movie or episode has every language.

## Your own file

Add `sub_url` when you want a specific subtitle file. The player loads that file in the browser and turns it on.

The file must be:

- an `https://` URL
- a `.vtt` or `.srt` file
- served with cross-origin access, so the player page can read it

| Name | Required | Meaning |
| --- | --- | --- |
| `sub_url` | Yes | Address of the subtitle file. |
| `sub_label` | No | Label in the subtitle menu. If omitted, the file name is used. |
| `sub_lang` | No | Language code such as `en` or `sq`. |

Movie:

```text
https://msembed.xyz/#movie=27205&sub_url=https://example.com/english.vtt&sub_label=English&sub_lang=en
```

Series:

```text
https://msembed.xyz/#tv=66732&season=1&episode=1&sub_url=https://example.com/english.vtt&sub_label=English&sub_lang=en
```

The same values work on a query link, for example `?tmdb=27205&sub_url=...`.

## Encode the subtitle URL

If the subtitle address itself contains `&`, encode the whole `sub_url` value. Otherwise the player will treat the rest as extra options.

```text
https://msembed.xyz/#movie=27205&sub_url=https%3A%2F%2Fexample.com%2Fsubs%2Fenglish.vtt&sub_label=English&sub_lang=en
```

## Iframe with a subtitle file

```html
<iframe
  src="https://msembed.xyz/#movie=27205&sub_url=https://example.com/english.vtt&sub_label=English&sub_lang=en"
  title="MSEmbed player"
  width="100%"
  height="480"
  style="border: 0; aspect-ratio: 16 / 9;"
  allow="autoplay; fullscreen"
  allowfullscreen
></iframe>
```

The external file stays selected for that viewing. After the player opens, the visible address is rewritten to the plain player link.
