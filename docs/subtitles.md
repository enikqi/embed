# Subtitles

MSEmbed can show subtitle tracks that are available for the selected title. Availability varies by movie, episode, and language.

Viewers can turn subtitles on or off from the player controls and choose a language when more than one track is available.

## External subtitles

Add your own subtitle file with `sub_url`. The player loads it in the viewer’s browser and turns it on.

| Value | Required | Description |
| --- | --- | --- |
| `sub_url` | Yes | HTTPS URL of a `.vtt` or `.srt` file. |
| `sub_label` | No | Name shown in the subtitle menu. Defaults to the file name. |
| `sub_lang` | No | Language code, such as `en` or `sq`. |

The subtitle host must allow cross-origin requests.

### Movie

```text
https://msembed.xyz/#movie=27205&sub_url=https://example.com/english.vtt&sub_label=English&sub_lang=en
```

### TV episode

```text
https://msembed.xyz/#tv=66732&season=1&episode=1&sub_url=https://example.com/english.vtt&sub_label=English&sub_lang=en
```

### Iframe

```html
<iframe
  src="https://msembed.xyz/#movie=27205&sub_url=https://example.com/english.vtt&sub_label=English&sub_lang=en"
  title="MSEmbed Play"
  style="width: 100%; aspect-ratio: 16 / 9; border: 0;"
  allow="autoplay; fullscreen; picture-in-picture 'none'"
></iframe>
```

If the subtitle URL contains `&`, encode the whole `sub_url` value.

```text
https://msembed.xyz/#movie=27205&sub_url=https%3A%2F%2Fexample.com%2Fsubs%2Fenglish.vtt&sub_label=English&sub_lang=en
```

The same parameters also work on a query link, such as `?tmdb=27205&sub_url=...`.

The external subtitle stays on for that viewing. After the player opens, the address is rewritten to the plain player link.
