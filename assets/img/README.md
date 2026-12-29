# Images

| Filename | What | If it's missing |
|---|---|---|
| `profile.jpg` | Your portrait, shown beside the letter. 3:4 portrait crop (currently 930×1240). | A gradient tile with "ZK". |
| `logos/quantic.png`, `logos/nus.svg`, `logos/stanford.svg` | School logos in the Education list. Quantic's is from quantic.edu; the NUS crest and Stanford wordmark are from Wikipedia / Wikimedia Commons. | A broken image; keep these three. All three have transparent backgrounds; in dark mode the page puts a light tile behind them. |
| `logos/grab.svg`, `logos/stellar.png`, `logos/saf.svg` | Company logos under the years in "My journey", all with transparent backgrounds. Grab and SAF are vector files from Wikipedia; the Stellar Loyalty one is the old logo with its white background removed. | A broken image. |
| `music/stage.jpg`, `music/bass.jpg`, `music/crowd.jpg` | Gig photos under "Catalyst, the band": one wide, two below. | A broken image; remove the `<img>` in `index.html` if you drop one. |
| `fitness/hyrox.jpg`, `fitness/run.jpg` | Race photos under "Training for something", shown side by side. | Same as above. |
| `projects/catalyst-*.png`, `projects/fitness-*.png` | App screenshots in "Side Projects". Taken from demo copies: a made-up song and invented health numbers. Keep it that way: no real lyrics or real health data. | A broken image; remove that `<li class="frame">` in `index.html` if you drop one. |
| `cover.jpg` | Optional wide photo for the band at the top of the page (a skyline, a stage). | The teal-to-rose gradient. |
| `moment.jpg` | Optional photo below the letter, with a caption you can edit in `index.html`. | The block removes itself. |
