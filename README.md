![West 9 Studios — Sample Analyzer](Screenshots/header.png)

# Sample Analyzer

**Sample Library and Mix Analysis.** Sample Analyzer is a free macOS app that measures a folder of drum samples and saves a clear report, measures the balance of a song's stems against the finished song, and shows how the instruments sit in a finished mix — all on your Mac.

[**Download Sample Analyzer 1.8.7**](https://github.com/west9studios/Sample-Analyzer-Releases/releases/latest) · macOS 13 or later · 7.6 MB · Free, no account or licence key

## What it does


- **Sample library analysis:** choose one audio file or a folder of kicks, snares, hats or other sounds and measure it: peak, RMS, loudness, crest factor, length, pitch, stereo and frequency balance. A single file is measured on its own; every folder inside a chosen folder is measured as its own group.
- **Built around known-good sounds:** measure sounds you already trust, then use the results as a reference for your own music. Samples give you instrument profiles; finished songs and stems show how the instruments sit against each other and the song.
- **Reference profiles and matching:** every run saves a profile of its sounds (the usual range of each measurement, per sample type). Choose one as the reference, measure another folder such as your own library, and every sound is marked as a match or as different, with the reason. Select sounds and right-click to reveal them in Finder: keep the matches, and decide for yourself about the rest. Nothing is ever deleted or moved for you.
- **Scan overview:** the headline figures for the whole run at the top of the results and the report — samples measured, time taken, stereo and pitched files, and the median peak, RMS, crest factor and effective duration.
- **Reports:** a short summary, a full spreadsheet and a reference profile for every run, saved to a new folder in one central `Sample Analyzer Reports` folder on your Desktop.
- **Library insights:** sounds grouped by their low end, and a list of the ones that start abruptly so you know which to listen to.
- **Song Stem Analysis:** choose a ZIP or a folder of stems (for example from Suno). See every stem's loudness, true peak, loudness range, peaks, RMS and crest factor, and how each compares with the finished song.
- **Mixdown aware:** choose the finished song separately, or let Sample Analyzer find it. The stems are lined up with the song in time, and you're told how closely they add up to it.
- **A plain-English summary:** what mastering did to the song, whether the stems would clip added together, where the song sits against streaming levels, and which parts lead the mix.
- **Instrument Detection and Mix Balance:** listen to a finished song on your Mac, find its instruments, and see how they sit in the mix — how strongly each stands out, how much of the song it plays in, how much louder the song gets when it plays, and the song's balance across seven frequency ranges.
- **Progress you can see:** every long job shows a progress bar with the time so far and roughly how long is left, and can be stopped.
- **Read-only:** your samples, stems and songs are never changed.
- **Your colours:** Dark by default, like the other West 9 Studios apps, with Light and Match the Mac options and a Colours window.
- **Native on every Mac:** runs on Apple silicon and Intel Macs.

## See it in action

<table>
  <tr>
    <td width="50%"><img src="Screenshots/library.png" alt="Sample Analyzer measuring a folder of kicks, with progress" /></td>
    <td width="50%"><img src="Screenshots/song.png" alt="Sample Analyzer stem detail and sounds heard in the song" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Measure a sample library, with progress you can see</sub></td>
    <td align="center"><sub>Stem detail and the sounds heard in the song</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="Screenshots/stems.png" alt="Sample Analyzer reconstructed mix compared with the song" /></td>
    <td width="50%"><img src="Screenshots/help.png" alt="Sample Analyzer Help Center" /></td>
  </tr>
  <tr>
    <td align="center"><sub>The stems added together, compared with the finished song</sub></td>
    <td align="center"><sub>A Help Center for every function</sub></td>
  </tr>
</table>

## What's new

- Small fixes and improvements, so everything works as it should.

The full history is in the app under **Help > What's New**.

## Install

1. Download the DMG from the [latest release](https://github.com/west9studios/Sample-Analyzer-Releases/releases/latest).
2. Open it and drag **Sample Analyzer** into **Applications**.
3. Launch the app. If macOS blocks the first launch, open **System Settings > Privacy & Security** and choose **Open Anyway**.

Nothing to install: Sample Analyzer carries its own audio measuring tools (FFmpeg, under the LGPL; see Third-Party Notices.txt in the app and the disk image, and the FFmpeg source on each release page).

Once installed, Sample Analyzer checks for new versions when it starts. Choose **Update & Relaunch** when the orange notice appears and the app updates itself. Each release also publishes a `.sha256` file if you want to verify your download.

Version 1.8.7 was released on 28 December 2026. DMG SHA-256: `100ee695dda0598cd124af252b9fcbb0647ddfbf4cb50168480317d5cf21af6d`

## More from West 9 Studios

### Apps

- [Studio Lab](https://github.com/west9studios/Studio-Lab-Releases): batch process samples, mix and arrange music, finalise DJ mixes.
- [Mix Reference](https://github.com/west9studios/Mix-Reference-Releases): compare your mix with a reference track.
- [Sample Analyzer](https://github.com/west9studios/Sample-Analyzer-Releases): analyse sample libraries and song stems.
- [Mac Utility](https://github.com/west9studios/Mac-Utility-Releases): audio workstation maintenance: disk space, plugins, startup items and sample-library tidying.
- [Screen Audio](https://github.com/west9studios/Screen-Audio-Releases): capture your screen and your Mac's sound from the menu bar.
- [Film Deck](https://github.com/west9studios/Film-Deck-Releases): edit video on your Mac.
- [Film Player](https://github.com/west9studios/Film-Player-Releases): watch your films in almost any format, right where they are.
- [Code Desk](https://github.com/west9studios/Code-Desk-Releases): lightweight code-editing for your Mac.
- [Wire Desk](https://github.com/west9studios/Wire-Desk-Releases): draw screens as wireframes that people and AIs can build from.
- [Wax Lyrical](https://github.com/west9studios/Wax-Lyrical-Releases): write songs with rhymes, syllables and ideas beside you.

### VST3 plugins

- [SL Groove Accomplice](https://github.com/west9studios/SL-Groove-Accomplice-Releases): patterns, chords and melodies for any instrument, in time with your song.
- [SL Instrument](https://github.com/west9studios/SL-Instrument-Releases): play your own SFZ instruments and SoundFonts where they are, and build new ones.
- [SL Print](https://github.com/west9studios/SL-Print-Releases): reverse, mirror, whip and fold back the notes of any VST3 instrument.
- [SL One Shot](https://github.com/west9studios/SL-One-Shot-Releases): play one-shots from your own folders, and single hits straight out of loops.

## Licence

SAMPLE ANALYZER — PLAIN-LANGUAGE LICENCE NOTICE

Sample Analyzer is free to use. It remains the property of West 9 Studios.
You may not redistribute, resell, modify, or reverse-engineer Sample Analyzer,
or claim it as your own. No licence key or payment is required.

Sample Analyzer is provided “as is”, without warranty, express or implied.
West 9 Studios is not responsible for loss or damage arising from its use.

OPEN-SOURCE COMPONENTS

The app uses only frameworks supplied with macOS. Audio measurements are
performed by the supplied analyse_library.sh script and the locally installed
FFmpeg executable. FFmpeg is not included with this app; users must install it
separately. FFmpeg is distributed under its own licence by its maintainers.

PRIVACY

Sample Analyzer analyses the folders and files you choose on your Mac. Audio
files and analysis results are not uploaded or sent anywhere. Instrument
Detection uses the sound recognition built into macOS, which runs entirely on
your Mac. The app writes its reports (text and CSV) to new folders on your
Desktop. It does not modify source audio. The only network connection the app
makes is the update check: it asks GitHub whether a newer version of Sample
Analyzer has been published, and sends nothing about you, your Mac or your files.

This is a plain-language notice, not legal advice.
