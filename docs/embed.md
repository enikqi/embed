# Embed

Use one player link. You can open it in the browser, or set it as the iframe `src`.

## Movie

The movie ID goes after `#movie=`.

```text
https://msembed.xyz/#movie=27205
```

That example is Inception.

## Series episode

The show ID goes after `#tv=`. Add `season` and `episode` in the same hash.

```text
https://msembed.xyz/#tv=66732&season=1&episode=1
```

That example is Stranger Things S1E1.

If you omit season or episode, the player uses season 1 and episode 1. Season `0` is for specials.

## Iframe

Copy the player link into `src`. Keep the frame wide enough for a 16:9 player, and allow autoplay and fullscreen.

Movie:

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

Series:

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

## Check the link

Paste the player link in a new tab first. If the title opens there, the same link can go in the iframe.

You can also use the test form at <https://msembed.xyz/#test-player>.

Next: [Options](options.md), [Subtitles](subtitles.md).
