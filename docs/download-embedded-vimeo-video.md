# How do I download a Vimeo video that is embedded on another website?

*Checked on 2026-12-01 against Vidora 1.0.90 (the version published on the Chrome Web Store) and the Vimeo Help Center.*

**Short answer.** Check for an official route first. Vimeo offers downloads only on the video's own page on vimeo.com, not in an embedded player, and only when the owner allows downloads ([Vimeo Help](https://help.vimeo.com/hc/en-us/articles/15059498665745-How-to-change-downloading-permissions-on-my-videos)). If there is no download option, Vidora reads the Vimeo player embedded in the page you are on and saves the video as one file. It requests the video as coming from that page, which is what lets a video restricted to that site play there. It does not unlock passwords, private videos or DRM.

## Why an embedded Vimeo video is different

- An owner can choose the sites where a video may be embedded, up to 50 domains, on every Vimeo plan. Any other site gets an error ([Vimeo Help: domain-level privacy](https://help.vimeo.com/hc/en-us/articles/30030693052305-How-do-I-set-up-domain-level-privacy)).
- With the **Embed only** setting, the video is not viewable on vimeo.com at all ([Vimeo Help: privacy settings](https://help.vimeo.com/hc/en-us/articles/12426199699985-About-video-privacy-settings)).

So copying the Vimeo link into a tool that only takes a link often fails: the video is meant to play on one site, and that tool is not on it.

## Steps with Vidora

Vidora is an extension for Chrome, Edge, Brave and Opera on a computer.

1. Install Vidora from the [Chrome Web Store](https://chromewebstore.google.com/detail/pjnnoldljndmfifpnfmbpbehklaaboje?utm_source=github&utm_medium=docs&utm_content=embedded-vimeo) or from [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/lmaadmjhjpdkalajdadnhpabfapepaek).
2. Open the page that shows the Vimeo player. If the page is behind a login (a course or a members area), sign in first. You do not need to press play: Vidora reads the player's settings when the player loads.
3. Click the Vidora icon. The video is listed with its qualities. By default, Vidora selects the best quality up to 1080p. Higher qualities are in the list when Vimeo offers them.
4. Click **Download**. The video is saved as one file, without re-encoding, with picture and sound when Vimeo provides a sound track.

If the popup stays empty, reload the page, wait until the player shows, then open Vidora again.

## When Vidora shows a message instead of a download

| Situation | What the card says | What you can do |
|---|---|---|
| The owner restricted embedding to other sites | "Vimeo refuses to play this video on this site: its embedding is restricted to other domains." | Nothing from this page: the video does not play here for anyone. |
| Password-protected video | "This Vimeo video is password protected: the player serves no media until the password is entered." | Enter the password in the player on the page, then reopen Vidora. Vidora never guesses or bypasses a password. |
| Video limited to signed-in accounts | "Sign in on the site, then retry" | Signing in usually does not help: Vidora's requests to Vimeo do not carry your Vimeo session. We do not count these videos as supported. |
| Vimeo On Demand video you have not bought | "This video is for rent or purchase on Vimeo On Demand: the player only serves the trailer." | Rent or buy it. |
| DRM-protected video | The card marks it as protected by DRM. | Nothing: Vimeo states that DRM videos cannot be downloaded with third-party tools ([Vimeo Help: DRM](https://help.vimeo.com/hc/en-us/articles/31622243101969-Digital-Rights-Management-DRM-for-my-videos)), and Vidora never bypasses DRM. |
| Vimeo shows an anti-bot check | "Vimeo asked for an anti-bot check. Wait for the video to appear in the page (reload it if needed), then reopen Vidora." | Do what the message says. |
| Chrome blocks Vidora on player.vimeo.com | "Chrome is blocking Vidora's access to the Vimeo player (player.vimeo.com)." | Open `chrome://extensions`, click **Details** under Vidora, set **Site access** to **On all sites**, then reload the page. If the setting is locked, your organization manages it. |

## Limits

- **Only the regular Vimeo player.** Vidora reads Vimeo players on `player.vimeo.com` and on video pages of `vimeo.com`. Sites built with other Vimeo products on their own domain (Vimeo OTT, for example) have not been tested.
- **No DRM, no passwords, no private videos.** These are refused or reported, never worked around.
- **YouTube embeds are not supported.** Vidora does not download from YouTube, on youtube.com or embedded in another site.
- **Your rights.** A domain restriction shows that the owner wants the video to play on one site. Only download videos you have the right to keep, such as your own uploads, a course you paid for where its terms allow a copy, or a video whose owner agreed. When in doubt, ask the owner. They can turn on downloads in one setting.

## More

- Full guide, including yt-dlp: [How to download Vimeo videos](https://getvidora.com/blog/download-vimeo-videos/?utm_source=github&utm_medium=docs&utm_content=embedded-vimeo)
- Private Vimeo videos, restriction by restriction: [Download private Vimeo videos](https://getvidora.com/blog/download-private-vimeo-videos/?utm_source=github&utm_medium=docs&utm_content=embedded-vimeo)
- Get Vidora: [Chrome Web Store](https://chromewebstore.google.com/detail/pjnnoldljndmfifpnfmbpbehklaaboje?utm_source=github&utm_medium=docs&utm_content=embedded-vimeo). Free today. A paid plan is planned; a free plan will stay available.
- A Vimeo embed that fails without one of the messages above? [Report the site](https://github.com/romainGouraud/vidora/issues/new?template=site-request.yml).
