# Music Generation

Open **Music**, then use **Create** to compose a song or **Library** to browse your saved tracks and playlists. Music uses YuE2 through ComfyUI and is available in the desktop, browser and mobile layouts.

## Models and setup

Connect to ComfyUI, open **Generation settings**, then **Models and setup**. Choose **Download INT8 · 4.0 GB** or **Download BF16 · 7.8 GB**, then **Refresh** and select the **YuE2 checkpoint**. Downloads follow the account's model-download permissions. The official Comfy-Org checkpoints belong in `ComfyUI/models/checkpoints` and include the generator, text encoder and audio VAE.

If native YuE2 support is missing, a managed installation offers **Update and restart ComfyUI**. MooshieUI v2.3.4 targets the tested source labelled **v0.35.0 + YuE2**; plain ComfyUI v0.35.0 does not contain the required music nodes. For a remote ComfyUI server, its operator must update and restart that server. Refresh Music after it reconnects.

The official BF16 baseline is an NVIDIA GPU with 24 GB VRAM. INT8 generation has been tested on an RTX 5070 with 12 GB, including a 47.6-second song; this does not establish support for every GPU or longer arrangement. Apple Silicon music generation remains unqualified. The checkpoint weights use **CC BY-NC 4.0**, a non-commercial license. See the [official models and license](https://huggingface.co/Comfy-Org/YuE2).

## Compose a song

1. Enter an optional **Song title**.
2. In **Style**, describe the genre, lyric language, mood, vocal delivery, instruments, groove, tempo and production sound.
3. In **Lyrics**, put each sung phrase on its own line. Separate sections with labels such as `[verse]`, `[chorus]` and `[bridge]`. **Add verse** and **Add chorus** insert section labels. Keep musical instructions in Style.
4. Set **Max length** from 1 to 360 seconds. This is a cutoff, so leave time for breaths, instrumental transitions and the ending. A song may finish before the limit, or be cut off when it reaches it.
5. Open **Generation settings** to choose the checkpoint, steps, seed and **Score planning**. **Melody and chords** plans the full score; **Melody only** plans melody; **Off** skips score planning. An optional **ABC score** can replace automatic planning. Clear the score to use Off.
6. Choose **Generate song**. The progress panel follows model loading, score writing, composition, rendering, decoding and FLAC saving. The first run can take longer while the model loads.

Completed songs retain their generation settings. When a score is available, **Use this score and settings** loads it back into the composer. Review or clear an existing score when changing lyrics, since the new words may not fit it.

## Generate lyrics or enhance a style

Set up a model or API provider in **Settings > Prompt Assistant** first. Music uses that same configuration, with writing instructions for YuE2. When an external provider is selected, the supplied writing context is sent to it.

- **Enhance style**, above Style, expands the musical direction with compatible details about vocals, instruments, rhythm, tempo, production and arrangement. Current lyrics can guide this rewrite.
- **Generate lyrics**, above Lyrics, opens a popup asking **What should the lyrics be about?** Describe the topic, story, mood, perspective or language, then submit. The current style and Max length guide a compact draft.
- **Use existing lyrics as context** starts unchecked. Check it when you want the instructions to revise the current draft. Leave it unchecked for fresh lyrics; the existing lyrics are then excluded from that request. Earlier song lyrics are not added as writing history.
- **Undo style enhancement** and **Undo generated lyrics** restore the previous field. Cancelling or editing the draft while a request is running prevents a late result from overwriting your work.

The assistant uses a conservative text budget that includes repeated choruses and reserves time for instruments and breathing. This helps fit the requested length but cannot guarantee the timing of sung audio. Short clips need a brief hook rather than a full verse, chorus and bridge.

## Library, titles and playlists

**Library** shows **All songs** and your playlists. **Search songs** matches titles and musical styles. **Sort songs** offers Song title or Date added for the full library, and Song title or Playlist order inside a playlist.

Use **Create playlist** above the playlist list. Each song's **Edit song** menu lets you change its title and tick the playlists it belongs to. A selected playlist offers **Rename playlist** and Delete. Deleting a playlist keeps its songs in the library.

**Play all** plays the displayed list in order; **Shuffle** starts a shuffled queue. Click a song to play it. The list shows its title, style and length, with Date added on wider screens.

Songs, audio, titles, playlists and manual lyric timings are stored on this device for the current account. Saved tracks survive a page reload and do not depend on ComfyUI retaining its job history. The library is not shared between devices or browser profiles and does not scan older files in ComfyUI's output folder. Clearing site/app data can remove it. If a save fails, the app shows an error and marks the song as not saved; retry or download the audio.

## Playback and export

The bottom player stays available while you browse other pages. It shares playback with the main player in Create: play/pause, seek position, volume and repeat stay together. Previous and next follow the current queue. **Open main player** returns to Create; **Stop and close player** ends playback and hides the bar. A song finishing generation does not interrupt a track already playing.

**Download FLAC** saves the original lossless recording, using the song title in the filename. Desktop opens a Save dialog; browser mode starts a download. ComfyUI also writes generated files under `ComfyUI/output/audio`. Download files for backups or sharing, since the local library is device-specific.

## Sync lyrics manually

In the main player, choose **Sync manually**. Play the song and press **Mark next line** when each sung line starts. **Set to now** marks a specific line, or enter a start time in seconds directly.

Start times must increase and fall within the song's length. Leave unmarked lines blank. Each marked line stays active until the next marked line or the end of the song. **Save** keeps the timings, **Cancel** discards the draft, and **Clear timings** clears the draft marks before saving.

After saving, **Follow** scrolls with the active lyric. Click a timed line to jump to it. Scrolling the lyric pane manually turns Follow off. Synchronization is manual; no speech recognition model is loaded.

## See also

- [[Prompt Assistant]] for model and endpoint setup
- [[Models and the Model Hub]] for download permissions and model management
- [[Server, LAN and Multi-User]] for hosted accounts
