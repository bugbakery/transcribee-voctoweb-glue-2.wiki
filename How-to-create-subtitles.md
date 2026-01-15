> [!WARNING]
> This document is subject to change. So it's a good idea to check it again before you start a subtitling session.

> [!NOTE]  
> **Known Issues:**
> - There is no way to edit timing information at the moment
> - Adding paragraphs of new text in most cases won't be shown in the subtitles since the timing is derived from the previous cursor position and will overlap with the previous paragraph (we're working on fixing this while publishing)
> - **Do not copy and paste text**, since timing information is currently copied as well


At the moment, the process looks like this:

1. The glue code creates an entry for every talk uploaded to the congress event on media.ccc.de (state: `new`)
2. A [transcribee](https://github.com/bugbakery/transcribee) document is automatically created for every talk (state: `preparing`)
3. transcribee creates a draft transcription
4. You go to https://subtitles.bugbakery.org and claim a talk with the state `needs correction` or `partially corrected`
5. You correct the draft in transcribee using the `Open Editor` button
6. When you want to stop correcting, you click `Finish work` and
    - enter the time up to which the transcript is corrected (MM:SS or HH:MM:SS) and click `Ok`
    - or choose `Until the end` when the correction of the whole talk is finished (state: done)
7. When the whole talk is corrected, you can hit `Publish`, which uploads the transcript to the talk on https://media.ccc.de. Please note, that it can take a couple of moments for the new version to be visible to you due to caching.

If you want to fix a mistake in already published subtitles, you start with step 4 and claim a talk with the state `done`.


## Login

subtitles.bugbakery.org was intended for subtitling during congress. To allow you to also subtitle outside of congress we will create an account for you if you write an email to [subtitles@bugbakery.org](mailto:subtitles@bugbakery.org?subject=Account%20for%20subtitles.bugbakery.org&body=Hi,%20I%20would%20like%20to%20create%20subtitles.%20My%20preferred%20username%20is:%20) and include your preferred username.

## Contact

The easiest way to contact us is via our matrix room on hackint: https://matrix.to/#/#subtitles2:hackint.org. This is also available via IRC as channel `#subtitles2` on irc.hacking.org. Furthermore you can reach us via [subtitles@bugbakery.org](mailto:subtitles@bugbakery.org).

## Line breaks / Paragraphs

> [!NOTE]
> At the moment there is no way to add a forced line break that will appear in the exported subtitles.

You do not need to care too much about line breaks. We split long-ish lines to multiple easy-to-read cues. Short lines will be merged if they fit in a single cue. We generally try to prevent unnecessary cuts. Most of the time, it's a good idea to have one sentence per line.


## Speaker Names

> [!NOTE]
> Currently we always use the first name of the speaker. This might change in the future. You should wrap non-names like `Audience` in asterisks (`*`), so we can do special handling when exporting the subtitles (e.g. `*Audience Member*`).

Be sure to set the correct speakers in the sidebar. In the published subtitles we automatically show the speaker name every time it changes. Automatic speaker detection should help you to identify which paragraphs were said by one person but the quality highly depends on the specific talk. Renaming a speaker is the fastest way to get all paragraphs that were attributed to one speaker to have the right name. 

If the name of a speaker is not known, describe it by it's role or use what they were referred to (e.g. "Herald", "Signal Angel" or "Microphone 1"). Remember to wrap non-names in asterisks.


## Sounds

Sounds should be wrapped with asterisks (`*`).

Examples: 

```
*applause*
*laughing*
*loud laughing*
*boo*
*disquietness*
*phone ringing*
```


## Bloopers

You don't have to add every verbal error to the transcript. If it adds to the content, it should be included. This for example is the case when the audience or another speaker reacts to it or if it seems intentional. If you are not sure, include it.


## Wrong audio track

If the preview contains the wrong audio track, there probably was a mistake when the talk was published. Most of the time the VOC fixes the mistake pretty quickly, but we already processed the broken version. Please notify us and we will recreate the document.


## Broken automatic transcriptions

The automatic transcription is done by using a machine learning model, which sometimes produces weird results. If the automatic transcription seems off (e.g. it created a new paragraph for each word), it's probably best to tell us and let us recreate the document instead of fixing everything by hand.


## Misc

If you are wondering how to transcribe a special situation, think about how you can make it comprehensible to someone without hearing. When for example the audio cuts out, write that down wrapped in asterisks (`*sound cuts out*`). Then, when a technician announces the reason for the issues to the audience or the stream, create a speaker "Technician" and write down their announcement. 