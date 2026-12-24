# FAQ

## How do I load a title?

Choose Movie or TV, enter a TMDB ID, then click **Load Player**. Quick examples fill the form for you.

## Which IDs are supported?

Use a numeric TMDB ID.

## How do TV seasons work?

Switch to TV Show to set Season and Episode. Shareable URLs keep those values in the hash or query string. If they are omitted, the player opens season 1, episode 1.

## Can I embed this on my site?

Yes. Use an iframe pointing at a `#movie=` or `#tv=` URL. No MSEmbed API key is required for the public player page.

## Does the player start automatically?

Yes, unless the link includes `autoplay=0`. Browsers may still block autoplay with sound.

## Can I add my own subtitles?

Yes. Add `sub_url` with an HTTPS WebVTT or SRT file. See [Subtitles](subtitles.md).

## Where can I get TMDB IDs?

Use TMDB, or the public catalog lists documented in [Catalog lists](catalog.md).
