# How do I download an m3u8 (HLS) video in Chrome and save it as MP4?

*Checked on 2026-12-01 against Vidora 1.0.90 (the version published on the Chrome Web Store).*

**Short answer.** An `.m3u8` file is a playlist, not a video. It lists the short segments that the player loads one after another ([RFC 8216](https://www.rfc-editor.org/rfc/rfc8216)). Getting one MP4 means fetching every segment, plus the audio track when it is separate, decrypting them when the stream uses AES-128, and joining everything without re-encoding. You can do that in two ways: with the Vidora extension, from the page where the video plays, or with ffmpeg, once you have the playlist address. Vidora refuses DRM-protected streams.

## What an m3u8 contains

- A **master playlist** lists other playlists, usually one per quality. A **media playlist** lists the segments ([RFC 8216](https://www.rfc-editor.org/rfc/rfc8216)).
- The audio can be a separate playlist, declared by an `#EXT-X-MEDIA:TYPE=AUDIO` line ([RFC 8216, section 4.3.4.1](https://www.rfc-editor.org/rfc/rfc8216#section-4.3.4.1)). A tool that saves only the video playlist produces a silent file.
- `#EXT-X-KEY:METHOD=AES-128` means each segment is encrypted with a key that the playlist points to ([section 4.3.2.4](https://www.rfc-editor.org/rfc/rfc8216#section-4.3.2.4)). Vidora (with the standard `identity` key format) and ffmpeg both handle it: see our test below.
- `#EXT-X-ENDLIST` says that no more segments will be added ([section 4.3.3.4](https://www.rfc-editor.org/rfc/rfc8216#section-4.3.3.4)). A playlist without it can still grow, as a live stream does ([section 6.2.1](https://www.rfc-editor.org/rfc/rfc8216#section-6.2.1)).

## Option 1: with Vidora, from the page

Vidora is an extension for Chrome, Edge, Brave and Opera on a computer.

1. Install Vidora from the [Chrome Web Store](https://chromewebstore.google.com/detail/pjnnoldljndmfifpnfmbpbehklaaboje?utm_source=github&utm_medium=docs&utm_content=hls-to-mp4) or from [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/lmaadmjhjpdkalajdadnhpabfapepaek).
2. Open the page and start the video. Vidora picks up the `.m3u8` request the player makes.
3. Click the Vidora icon. The video is listed with its qualities. By default, Vidora selects the best quality up to 1080p. Higher qualities are in the list when the stream has them.
4. Click **Download**. Vidora fetches the segments in your browser and decrypts AES-128. It also adds the separate audio track, then saves one MP4 without re-encoding. If the sound or the picture cannot go into an MP4 (MP3 or AC-3 sound, HEVC picture), the file is saved as `.mkv` instead, still without re-encoding, and the card tells you.

Other things you can do from the card:

- **Download all** queues every video detected in the tab. By default it runs two downloads at a time, and you can set one, two or three in Settings.
- **Copy ffmpeg command** and **Copy yt-dlp command**, when Vidora can build them, give you the command for the same stream if you prefer the terminal.
- **Live streams.** When the playlist has no end, the popup records the stream until you press **Stop and save**. Recording also stops at a maximum duration (4 hours by default; 1, 2, 4, 8 or 12 hours in Settings) or at a size limit. The card tells you how many segments the stream dropped before Vidora could read them.
- **Players that hide their stream.** When no playlist can be read outside the player, the card offers **Capture while playing**. Vidora then saves what the player itself loads, in the original quality. Let the video play to the end.

## Option 2: with ffmpeg, from the command line

1. Open the page and press F12 to open DevTools. In the **Network** tab, type `m3u8` in the filter box, then start the video.
2. Right-click the first playlist that appears (usually the master playlist) and copy its link.
3. Run:

   ```
   ffmpeg -i "PLAYLIST_URL" -c copy video.mp4
   ```

   `-c copy` copies the streams without decoding or re-encoding them ([ffmpeg documentation: stream copy](https://ffmpeg.org/ffmpeg.html#Streamcopy)). Give ffmpeg the master playlist, not a quality playlist. In our test, the master playlist gave a file with picture and sound, while the quality playlist alone gave a silent file.
4. If the server answers `403 Forbidden`, it may be checking which page the request comes from. Pass the address of the page where the video plays as the referer ([ffmpeg HTTP options](https://ffmpeg.org/ffmpeg-protocols.html#http)):

   ```
   ffmpeg -referer "https://PAGE_ADDRESS/" -i "PLAYLIST_URL" -c copy video.mp4
   ```

We tested these commands on 2026-12-01 with ffmpeg 6.1.1, on streams we made ourselves:

- An AES-128 stream, behind a server that refuses requests without the right referer. Without `-referer`, ffmpeg stopped with `403 Forbidden`. With it, ffmpeg fetched the key on its own and wrote a 12-second MP4 with picture (H.264) and sound (AAC).
- A stream whose sound is a separate audio playlist. The master playlist gave a file with picture and sound. The quality playlist alone gave picture only.

Some sites sign their playlist addresses, and a signed link can stop working after a while. If the command fails, reload the page and copy a fresh link.

## Limits

- **DRM is never bypassed.** Widevine, PlayReady and FairPlay streams are refused, and the card says the video is protected by DRM. Vidora also refuses `SAMPLE-AES` streams, and AES-128 with a proprietary key format (a `KEYFORMAT` other than `identity`), because that key is not served in clear.
- **YouTube is not supported**, on youtube.com or embedded in another site. Vidora blocks YouTube addresses, including the servers that deliver its video.
- **Expired links.** A signed link can expire during a long download. The card then says "Link expired: replay the video, retry", or "Link expired: reload the page, retry" when the link came from the page itself.
- **Sites that refuse direct downloads.** Some sites only serve the video to their own player, or block downloads with a firewall. The card says so and offers to record the playback instead, which runs in real time.
- **Incomplete downloads.** If the source stops sending segments, Vidora does not present the result as complete. The card reports the failure and offers **Keep the partial** with the percentage that was received. A live recording says how many segments it missed.
- **Your rights.** Only download videos you have the right to keep.

## More

- Step-by-step guide with troubleshooting: [How to convert M3U8 to MP4](https://getvidora.com/blog/m3u8-to-mp4/?utm_source=github&utm_medium=docs&utm_content=hls-to-mp4)
- Finding the playlist address by hand: [How to find the M3U8 URL](https://getvidora.com/blog/find-m3u8-url/?utm_source=github&utm_medium=docs&utm_content=hls-to-mp4)
- Get Vidora: [Chrome Web Store](https://chromewebstore.google.com/detail/pjnnoldljndmfifpnfmbpbehklaaboje?utm_source=github&utm_medium=docs&utm_content=hls-to-mp4). Free today. A paid plan is planned; a free plan will stay available.
- Something failed? [Report the site](https://github.com/romainGouraud/vidora/issues/new?template=site-request.yml) (DRM excepted).
