_Add captions to Gource output._

### Overview

Gource can display captions along the timeline by specifying a caption file in the pipe ('|') delimited format below, via the **--caption-file** command-line option:

  * **timestamp** - A unix timestamp of when to display the caption.
  * **caption**   - The caption to appear.

Entries must be in chronological order.

### Example

```
1275543595|John joins the project
1327553595|Version 1.0 released
```

### Other Options

  * **caption-size** SIZE        - Font size of captions.
  * **caption-colour** FFFFFF    - Caption colours in hex (eg FF0000).
  * **caption-duration** SECONDS - How long each captions appears for in seconds.
  * **caption-offset** PIXELS    - Horizontal offset of captions (0=centered).
