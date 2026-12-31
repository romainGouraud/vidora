# Vidora roadmap

What we are working on, what comes next, and what we are exploring. The order follows your votes: add a 👍 to [Ideas](https://github.com/romainGouraud/vidora/discussions/categories/ideas) and to [site requests](https://github.com/romainGouraud/vidora/issues?q=is%3Aopen+label%3Asite-request+sort%3Areactions-%2B1-desc).

*Last updated: December 31, 2026.*

## In progress

- **Fewer failed downloads, from real failures**: each release starts from the anonymous error reports (no addresses, no file names) and fixes the most frequent causes first.
- **Microsoft Edge Add-ons**: version 1.0.95 is under review; 1.0.94 is available.
- **The right video, first time**: on pages with several players, previews or separate sound tracks, the card offers the video you came for, with its sound.
- **Capture while playing**: a clearer "Capture" offer on the in-page button for videos that cannot be fetched directly.
- **Measuring what matters, privately**: a daily anonymous signal (no identifier, no address) to count active devices and check each fix, with a screen in Settings that shows exactly what is sent.

## Next

- **Resume of large direct files in more cases**: since 1.0.90, a large file cut midway is resumed where it stopped when the site allows it; we are measuring how often this works before extending it.
- **More course platforms**: Kajabi and Patreon next, with the same "whole course" card as on Skool and Teachable where the platform allows it.
- **Online tools in more languages.**
- **Resume after a browser crash for streams with a separate audio track in MPEG-TS** (1.0.79 covers single-track MPEG-TS and fMP4 streams).

## Exploring

- **Firefox version.**
- **Subscriber-only Twitch VODs** (public clips and VODs already work).

Ideas move from Exploring to Next when they get votes and are technically possible.

## Recently shipped

**1.0.95 (December 2026)**: after a failure, the popup, the button on the page and the download centre show the same next step; vertical videos in their full quality; several formats of one film on one card; videos already open found right after installation; a pasted link picks the video of the page, not its background; no "Done" without a file on a full disk; videos still waiting when the browser closes keep their place for 24 hours and start on their own; a recording whose quality changes is saved whole; expired Vimeo links renewed; the name you typed is kept when the link is renewed; a regression of 1.0.94 fixed (videos not found on pages with a link inside a drawing); reports from a private window never name a site.

**1.0.94 (December 2026)**: includes 1.0.93, never published on its own. Interrupted downloads keep what was received and continue from the missing piece, for up to 24 hours; a missing piece is looked for in an identical copy of the stream; playback capture stops by itself when the whole video is there, and says what is missing otherwise; free disk space checked before saving; the page reads the video for Vidora when the site refuses the extension but not the page; direct files checked after saving (sound, length); more time for slow servers; clearer messages for Vimeo, Dailymotion and Bunny.

**1.0.92 (December 2026)**: includes 1.0.91, never published on its own. The download button on videos keeps the sound of streams served as separate picture and sound; files with parts the site did not provide are marked incomplete; "Record the playback" offered when a site blocks a download; a pause with a clear message for sites that keep refusing, and a bounded wait on rate limits; one automatic relaunch of stalled HLS downloads; more reliable downloads on several public adult video sites, ads before the video skipped; certificate and proxy failures named; clearer failure messages; fewer duplicated frames from some HLS streams; no rating request in private browsing.

**1.0.90 (November 27, 2026)**: sound looked for in another quality when the chosen one is silent (HLS); large direct files resumed after a cut when the site allows it; long live streams saved in numbered parts; more patience with stuck segments; two relay defects behind some HLS 403 errors fixed and clearer messages for the others; fewer false "disk full" refusals; "Idea?" in the popup and "Suggest this site"; the privacy notice also on the welcome page; three security hardenings.

**1.0.89 (November 21, 2026)**: one video = one card with a Download button and a quality or audio-only menu, in the popup and on the page; cancelled live streams keep what was recorded; live streams to MKV or MP3; sharper playback recording; live captures that no longer break playback; better detection of pages that play a video without a card; clear refusal of decoy and ad-waiting live playlists.

**1.0.88 (November 11, 2026)**: large single-file videos (VK, OK.ru, Dzen) fetched in pieces to disk; stalled downloads detected in seconds instead of hanging; automatic resume of streaming downloads within two hours after a restart; fresh links picked up while you watch; clear messages instead of endless retries for downloads that cannot succeed; private browsing writes no page address to disk; many interface fixes.

**1.0.87 (November 4, 2026)**: downloads through the page when a website firewall refuses a direct download; slower, paused and retried downloads on servers that limit connections, remembered per server; stuck and cut-short segments handled; fresh links in more cases; the in-page button keeps its target; Vimeo pages and late players found more often; a "Resume" banner in the popup; clear messages for MEGA, closed tabs, session-only streams and expired links.

**1.0.86 (October 25, 2026)**: "Resume" offered instead of a failure when you close or restart Chrome during a direct download; fresh links picked up on streams whose signed links expire; more captures and recordings that end with a video (in-page button, late video buffers, player source swaps); clear messages for network problems, deleted Bunny and Twitch videos, subscriber-only Twitch VODs, Telegram and MEGA; two-track WebM and more DASH streams assembled; Vimeo playlist links refreshed.

**1.0.85 (October 21, 2026)**: public broadcasters (Arte, ARD Mediathek, SVT Play, Yle Areena) with whole series; on-device transcription and chapter suggestions with Chrome's built-in AI; a keyboard shortcut for the side panel; videos found again when you come back to a tab; detection code loaded only where a video can play (about four times lighter on pages full of ad frames); rate limits handled per server; every assembled video checked before delivery; one memory budget for large downloads; security hardening (no requests to your local network from a page's stream list, sender checks on page messages).

**1.0.84 (submitted October 20, 2026)**: faster large downloads over several connections; complete subtitles (HLS, DASH, Vimeo) with your preferred language and on-device translation; the side panel becomes a download manager (search, filters, "Already downloaded" badge, show in folder); the video you are watching comes first; rename in the card; "Capture" on the in-page button; title, date and thumbnail written into the MP4; keyboard and screen reader accessibility; a "What Vidora sends" screen; better detection of players that load videos in a background worker; multi-part DASH videos assembled into one file; Hotmart lessons keep downloading when their token expires.

**1.0.83 (October 18, 2026)**: clear Vimeo messages, in your language, when Chrome's site access setting or an anti-robot check blocks the player; one card per Bunny Stream video; no double download when Chrome stops the extension mid-transfer ("Resume" is offered instead); fixes for streams refused with the page address, servers refusing bursts, lists of lists, players added late and expired signed links.

**Online tools (October 18, 2026)**: [MKV to MP4](https://getvidora.com/tools/mkv-to-mp4-converter/) and [video to GIF](https://getvidora.com/tools/video-to-gif/), free, in your browser, nothing uploaded.

**1.0.82 (October 18, 2026)**: Skool lessons whose video is on Vimeo, Loom or Wistia are now part of the whole-course download; Bunny Stream "play" links found and downloaded; torrent links no longer shown as videos; a clear state instead of endless retries when Chrome blocks Vidora on the Vimeo player.

**1.0.81 (October 17, 2026)**: Teachable courses (a lesson with its sound and real title, the whole course in one click); Kajabi and Wistia videos with their real title and a single card; sound kept on videos offered in several languages; a clear message when a site's video can only be read by its own player.

**1.0.80 (October 16, 2026)**: Instagram reels, video posts and carousels with sound, at the best quality available; "Audio only" always saves a real .m4a file; Vimeo videos opened a while ago no longer fail on an expired link; more Vimeo videos found on course platforms; an easier-to-read review request.

**1.0.79 (October 16, 2026)**: Google Drive videos downloaded as the original file, with sound; resume after a browser crash for the most common stream format (MPEG-TS), with a check that the server still sends the same video; steadier Vimeo messages; save retry also without notifications.

**1.0.78 (October 15, 2026)**: downloads continue on their own after a quick browser restart; faster Skool lessons; quality choice on more servers; a clear message instead of silence on unreadable Vimeo videos; one automatic retry when Chrome briefly fails to save a finished file.

**1.0.77 (October 12, 2026)**: a stream whose server briefly returns errors (502, 503) no longer fails the whole download; rating and sharing links open the store you installed from.

**1.0.76 (October 11, 2026)**: long downloads that survive interruptions and slow servers; quality lists loading on more sites; placeholder files no longer saved as a success; better course platform support; "Retry save" when the disk is full; capture while playing from the button on the video.

**1.0.75 (October 10, 2026)**: live streams recorded until you press Stop; capture while playing; whole Skool courses; Bilibili; MKV instead of raw .ts; MP3 audio; subtitles as SRT; file name templates; preview and copy (link, ffmpeg, yt-dlp); Brave "disk full" fix.

Full history: [changelog](https://getvidora.com/changelog/?utm_source=github&utm_medium=roadmap).

## Never

YouTube (Chrome Web Store policy) and DRM-protected services (Netflix, Disney+, Prime Video...). Vidora does not bypass copy protection.
