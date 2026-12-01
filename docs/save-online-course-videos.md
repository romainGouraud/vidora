# How do I save the videos of an online course I paid for (Skool, Teachable)?

*Checked on 2026-12-01 against Vidora 1.0.90 (the version published on the Chrome Web Store) and the platforms' official help.*

**Short answer.** Use the platform's own download option first, when the course has one. Otherwise, Vidora saves the lessons from the course page in your signed-in browser. On Skool, Teachable and Hotmart Club course pages, a **Course** card lists the lessons by module. Tick the lessons you want, and Vidora saves them through its download queue into numbered folders. On other platforms Vidora works lesson by lesson, and several platforms have not been tested. Vidora cannot save lessons protected by DRM.

## Before you start

- Save only courses you paid for or were given access to, for your own use, and only where the course's terms allow a copy. Do not share your copies with people who have not paid.
- Look for the official route. On Teachable, for example, the creator can turn on **Show download link** on a video block, and also on PDF and audio blocks ([Teachable Support](https://support.teachable.com/en/articles/11682455-add-lesson-content)). If a lesson shows that link, use it.

## Steps on Skool

1. Install Vidora from the [Chrome Web Store](https://chromewebstore.google.com/detail/pjnnoldljndmfifpnfmbpbehklaaboje?utm_source=github&utm_medium=docs&utm_content=course-videos) or from [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/lmaadmjhjpdkalajdadnhpabfapepaek). It runs on Chrome, Edge, Brave and Opera on a computer.
2. Sign in to your community and open the course in the **Classroom**.
3. Click the Vidora icon. The **Course** card shows the number of lessons. Click **Download all**, or **Choose lessons** to tick only some of them. Pick one quality for the whole course, or leave it on **Automatic**. When it can, the card shows an estimate of the total size.
4. Vidora saves the lessons through its download queue, two at a time by default, with a pause of 2 to 4 seconds between lessons. Progress stays visible in the side panel.
5. By default, files are organized as `Course name/Module 01 - Module name/01 - Lesson name`. You can change this with a file name template in Settings.

On Skool, lessons whose video is embedded from Vimeo, Loom or Wistia are saved with the rest. Lessons with no video, and lessons with a YouTube video or a video from another host, are listed as skipped rather than downloaded.

## Steps on Teachable

Teachable plays the videos you upload in the Hotmart Video Player ([Teachable](https://www.teachable.com/blog/course-hosting-platform)).

1. Sign in to the school and open a lesson of the course.
2. Click the Vidora icon. Vidora reads the lesson list in the course sidebar and shows the **Course** card, with the lessons grouped by module. Lessons marked as locked are left out. This also works on schools with a custom domain.
3. Tick the lessons, choose the quality, and start. The rest works as on Skool.

On Teachable, the Course card saves lessons that play in the Hotmart player. A lesson that embeds a Wistia, Vimeo or YouTube video is reported as "video hosted on another site". Open that lesson and use the popup instead (YouTube is never supported). If a lesson contains several videos, the card saves the first one. When the Hotmart player marks a video as DRM-protected, the lesson is reported as "protected by DRM" and is not saved.

**If you are the creator** backing up your own school, keep your original files too. What Vidora saves is the version the player streams, and Teachable describes its player as handling "compression and adaptive delivery" ([Teachable](https://www.teachable.com/blog/course-hosting-platform)).

## When a batch stops

- At the end, Vidora lists every lesson it could not save, with the reason.
- If the same blocking problem happens 3 times in a row before any lesson has been saved, Vidora stops. Blocking problems are: access refused, an expired video token, a lesson page that cannot be parsed or shows another lesson, no video, Chrome blocking site access, and a Vimeo anti-bot check. Vidora then tells you what to do, for example "Sign in to the platform again, then restart." A network error on one lesson does not stop the batch.
- If access is refused 5 times in a row, Vidora stops even after some lessons have been saved. This can happen on a course where the first lessons are free previews.
- If you moved to another course without reloading, the card asks you to reload the page so that it lists the right lessons.

## Other platforms

| Platform | With Vidora |
|---|---|
| Hotmart Club | Course card on the course pages, as on Teachable |
| Kajabi, Thinkific | No Course card. You save lesson by lesson, from the player each lesson uses. Not verified for this guide. |
| Podia | Not tested |
| Udemy, Coursera, MasterClass, LinkedIn Learning | Not tested. Use the platform's own offline option where it offers one. |
| Any course protected by DRM | Not possible |

## Limits

- **DRM.** Lessons protected by Widevine, PlayReady or FairPlay are refused, never bypassed.
- **YouTube.** Lessons that play a YouTube video are not supported.
- **One course page at a time.** The Course card covers the course open in the tab and lists at most 500 lessons. On other pages, **Download all** queues the videos detected in the current tab only.
- **The platform may notice.** Saving a lesson downloads the whole video from the platform's servers with your session. The platform may log these requests. Save only what your plan and the course's terms allow.
- **Documents are not included.** Vidora saves videos. Download PDFs and attachments from the lesson page when the creator allows it.

## More

- Platform by platform, with official offline options: [How to save online courses for offline access](https://getvidora.com/blog/save-online-courses-offline/?utm_source=github&utm_medium=docs&utm_content=course-videos)
- [Skool guide](https://getvidora.com/blog/download-skool-videos/?utm_source=github&utm_medium=docs&utm_content=course-videos), [Teachable guide](https://getvidora.com/blog/download-teachable-course-videos/?utm_source=github&utm_medium=docs&utm_content=course-videos), and [for course creators](https://getvidora.com/for/course-creators/?utm_source=github&utm_medium=docs&utm_content=course-videos)
- Get Vidora: [Chrome Web Store](https://chromewebstore.google.com/detail/pjnnoldljndmfifpnfmbpbehklaaboje?utm_source=github&utm_medium=docs&utm_content=course-videos). Free today. A paid plan is planned; a free plan will stay available.
- Your platform is missing or fails? [Request it](https://github.com/romainGouraud/vidora/issues/new?template=site-request.yml) (DRM excepted).
