# Пульс · Pulse

**Find the moments you would keep from a Twitch recording, then turn them into vertical clips.** Pulse is a Windows desktop app for streamers and editors. It uses your past picks to rank new suggestions, so a channel built around commentary can favor different moments from one built around gameplay.

[Watch the app tour · 60 fps](assets/pulse.mp4) · [Watch the Shorts editor · 60 fps](assets/shorts.mp4) · [Licensing and acquisition](#licensing-and-acquisition) · [Telegram · @bycevick](https://t.me/bycevick)

[![Animated preview of the Pulse library, ratings and editor in day and night modes](assets/tour.gif)](assets/pulse.mp4)

The MP4 tours show the Russian interface in motion. The GIF is a lower-frame-rate preview. Both tours are silent and use cropped stills from gameplay clips with sample captions, names, timings and votes.

## From a long recording to a shortlist

Paste a Twitch recording link and request 1–50 clips. Set a time range to skip the warm-up or focus on a particular match. Turn on exact count when you want Pulse to look for additional candidates to fill the shortlist.

Pulse looks for changes in speech, laughter, vocal intensity, on-screen movement and chat reactions when available. It checks nearby dialogue for the setup and the response, adjusts cut points and filters repeats of the same event.

[![Daylight review screen with a time range, clip count and two suggestions](assets/day.jpg)](assets/day.jpg)

Hover for a silent preview or open the clip. If a punchline needs more context, follow the timestamp back to Twitch. Keep the clip, trim it, download an MP4 or open the Shorts editor.

## Teach Pulse what makes a good clip

Imagine a match with a loud explosion followed by a quiet joke. You keep the joke and flag the explosion as noise. Pulse can use both decisions when ranking similar moments in later recordings.

**Likes** save stream clips to Favorites. Search by title, rename a pick or filter by date when you return to edit.

[![Favorites in dark mode with two saved clips and search filters](assets/saved.jpg)](assets/saved.jpg)

**Dislikes** can include a reason. A cut that starts too late calls for a different correction from a clip that simply is not funny. Pulse supports nine reasons covering humor, missing context, clipped beginnings or endings, excessive length, routine gameplay, noise, repetition and too much focus on the background video instead of the streamer.

**Personalization** compares new candidates with rated examples by meaning, reaction patterns and scene structure. It also compares the qualities of accepted and rejected cuts within a batch. Reasons can lower the rank of future candidates with similar problems. Votes stay local and can be reset. They guide the shortlist without guaranteeing that every pick will match your taste.

## Bring your own clips

Import local videos to use the trim and Shorts tools without starting a Twitch search. If you already have a folder of highlights that define your channel, enable the option to count imports as likes. Successfully analyzed clips can then serve as positive examples for future searches. Leave it off when you only want to edit.

[![Uploads library with the optional like setting, search, date filters and editing actions](assets/library.jpg)](assets/library.jpg)

## Shorts editor

[Watch the caption and styling walkthrough · MP4 at 60 fps](assets/shorts.mp4)

**Frame the shot.** Choose a layout with or without gameplay, check the 9:16 preview and set the in and out points on the timeline. Export a 1080 × 1920 MP4.

[![Vertical preview with a caption draft, composition choices and trim handles](assets/editor.jpg)](assets/editor.jpg)

**Edit the words.** Generate Russian captions locally or add a line by hand. Replay a phrase at 0.75×, correct the text, split or merge lines and adjust their timing. Group captions by word, in sets of 2–3 or 4–5 words, or by meaning. You can retry recognition on a single line.

**Choose a look.** Switch between eight presets and preview the same line in different styles. Arcade adds an angled shadow, Neon adds a glow, Focus highlights the last word and Rhythm varies the emphasis across words.

[![Neon caption styling with the glow color, size and thickness controls](assets/neon.jpg)](assets/neon.jpg)

Choose from seven listed fonts, including Impact, Georgia and Arial Black. Adjust size, text color and outline thickness. Depending on the preset, you can also change the shadow, glow or accent colors.

[![Open font picker alongside the caption preview and editable transcript](assets/fonts.jpg)](assets/fonts.jpg)

**Choose whose speech to keep.** Use all voices or select a streamer voice profile. Mark lines that belong to the streamer, exclude other speakers and add voice samples to refine the profile. Check the result when voices overlap.

## Read the results

The Statistics tab shows likes, dislikes and unrated clips. Open a batch to revisit individual picks and see why clips were rejected. If missing context keeps coming up, check the lead-in before exporting the next batch.

[![Statistics showing two likes, one dislike and a visual history of three clips](assets/history.jpg)](assets/history.jpg)

Here, two likes out of three ratings give a 67% approval rate. This measures the editor’s choices, not detection accuracy.

## Day and night

Switch between [daylight](assets/day.jpg) and night mode. Enable silent previews on hover for quick review, or use reduced motion to disable transitions and automatic previews.

[![Night mode with the same collection shown in daylight above](assets/dark.jpg)](assets/dark.jpg)

## Settings for your workflow

| Control | What it changes |
| --- | --- |
| Performance | Choose an economy, balanced or maximum profile. Enable parallel processing to run multiple stages together. |
| Hardware acceleration | Use supported GPU acceleration for speech recognition and voice separation. Optional lossless NVENC encoding can produce much larger files. |
| Local cache | Reuse caption and isolated voice data with a 512 MB cache limit. Clear analysis data when you need disk space. |
| Library and ratings | Manage stored clips and reset preference history separately. |

## Current limits

Twitch recordings must be accessible online. Speech recognition currently targets Russian. Processing time and acceleration options depend on the computer. Review suggested cuts, speaker selection and captions before publishing.

## Licensing and acquisition

Contact [@bycevick on Telegram](https://t.me/bycevick) to discuss a commercial license, commission a custom workflow or negotiate the purchase of project rights. Include your intended use and any integration requirements.

This showcase contains documentation and demo media only. Source code, builds and models are private. No license or transfer of rights is granted here. Third-party footage remains the property of its respective owners.
