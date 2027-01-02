# UltraMusic Changelog

## v3.17.5
- **Made-up uploads are flagged even when MusicBrainz is busy.** When MusicBrainz answered "busy" during a check, releases it could not be asked about were listed ticked, so 11 made-up Frédéric Chopin uploads came through. Now 4 or more recent releases from one artist in one check, or releases dated long after the artist died, are flagged and unticked whether or not MusicBrainz answered. Desktop and Android.
- **MusicBrainz requests name the project page.** MusicBrainz asks apps to say who they are; UltraMusic now sends its GitHub project page with each request (no e-mail), so it is less likely to be slowed down as an unknown app. Desktop and Android.

## v3.17.4
- **Recently added is the last 30 days.** The Recently added list and its count in the sidebar covered every track in the library (164,465); they now show what came into the library in the last 30 days, newest first. Desktop and Android.

## v3.17.3
- **Releases found before the MusicBrainz check are judged before they are shown.** Releases an automatic check found with 3.17.0 or older (such as 16 made-up Frédéric Chopin uploads) were shown unjudged and ticked when New releases was opened. They are now checked against MusicBrainz first, about a second each, so likely unofficial uploads arrive flagged and unticked, and bootlegs, compilations and live albums are left out. Desktop and Android.

## v3.17.2
- **New releases shows what earlier checks found.** Opening New releases soon after starting the app ran a new check instead of showing the releases the automatic check had found (the 118 on the button): they were recorded as seen, so the check said "No new releases". The page now always shows what is waiting, and a manual check shows it with its own results.
- **Releases kept by older versions get the new filters.** Releases an automatic check found before 3.17.1 and nobody has opened yet lose the old catalogue additions and the repeats as soon as they are read, and the next check judges the rest against MusicBrainz and flags likely unofficial uploads, as it does for new ones. Desktop and Android.

## v3.17.1
- **Listening lists show their real size.** Never played and Recently added showed 500 and 200 in the sidebar, the most each list shows, not how many tracks they have. The sidebar now gives the real number, and the list says when it shows only the first ones. Desktop and Android.
- **Recently added is when a track came into the library.** It used the file's modified time, which changes every time tags are rewritten (moods, lyrics, volume leveling), so a retagged album jumped to the top. The library index now keeps the date it first saw each file; a renamed or converted file keeps its date. Dates already changed by earlier rewrites can't be recovered. Desktop and Android.
- **Android: ticking an artist ticks its flagged releases too.** Releases flagged as likely unofficial uploads start unticked, but ticking the whole artist now includes them, whether its list is open or closed.

## v3.17.0
- **New releases are checked against MusicBrainz.** Before a release is listed as new, the check looks it up on MusicBrainz, the open music database: bootlegs, compilations and live albums are left out (the check's summary says how many), and a release MusicBrainz doesn't know yet is marked "not on MusicBrainz yet" and looked at again at the next check. If MusicBrainz can't be reached nothing is left out. Can be turned off in Settings. Desktop and Android.
- **Likely fake uploads are flagged.** Releases MusicBrainz doesn't know that appear under a long-dead artist (16 made-up "2026" Chopin albums such as "Waltz in the Winter Conservatory"), or four or more at once from one artist, are marked "looks like an unofficial upload" and not ticked for download. Desktop and Android.

## v3.16.2
- **The new-release check no longer fails on a page YouTube Music sends oddly.** Now and then YouTube Music answers an artist page in a layout the app can't read, or without its albums (Foreigner, Pink Lint, Teddybears and Filter on Dec 31); the same pages read fine minutes later. The check now asks again, then finds the albums by searching, and never records an empty answer as what was seen. An artist with only singles on YouTube Music is mentioned as a note instead of an error. Desktop and Android.
- **The new-release check lists only new releases.** Older releases YouTube Music only now lists (48 Charlie Parker compilations from 2012-2014, 1970 Elvis Presley reissues) are recorded as seen without being listed: a release counts as new when it came out in the year before the last check or later. A release found under two folders of the same artist ("Frank Sinatra" and "Frank Sinatra, Gene Kelly, Jule Styne") is listed once. Desktop and Android.

## v3.16.1
- **The Windows app opens again.** Since 3.15.0 the window could show "File not found" (ERR_FILE_NOT_FOUND) instead of the app: the saved theme was added to the page's address in a way Windows took for part of the file name. If your UltraMusic shows that page, install this version by hand, because the app's own updater cannot be reached from it.
- **Answering No to "Carry on with your last download?" now clears the list.** Albums with failed tracks used to be kept, so an album with a track that can never be downloaded was offered again at every start. No (Forget it on Android) now forgets every album listed. Desktop and Android.

## v3.16.0
- **Android: music keeps playing in the background.** The phone player now runs as a media playback service with a lasting notification, so Android no longer stops it after a while in the background.
- **Android: headset, Bluetooth and lock-screen controls.** Play/pause, next, previous and seeking work from headphones, Bluetooth devices and the lock screen, which also shows the cover and a seek bar.
- **Android: gapless playback and crossfade.** Tracks follow each other without a gap, and a crossfade of 2, 4 or 6 seconds can be set from the player's ⋮ menu, with the desktop's rules (no fade inside an album played in order, with a sleep timer or Repeat one).
- **Android: volume leveling raises quiet tracks too.** Quiet tracks are now turned up as well as loud ones down, within the same +6 dB and peak limits as the desktop.
- **Android: moods and smart playlists.** A Moods tab plays a mood or sets the moods of a track or album; smart playlists can be created and edited with the desktop's rules; the listening lists show plays, last played and skips.
- **Android: tapping a notification opens the app.** Download, scan, Library Doctor and player notifications now bring the app to the front.
- **Android: accent colour and compact rows.** Settings has the desktop's accent colours and Compact rows. Every screen follows the theme and accent, and rows grow with larger text so nothing is cut off.
- **Android: the new-release check also runs while the app stays open.** It is checked every 10 minutes, as on the desktop, not only when the app starts or comes back.
- **Library Doctor's Find duplicates ticks whole groups on Android.** As on the desktop, one tick per group moves all of its extra copies. The Doctor's confirmations carry the same Plex play-count warning as the desktop, and its check and fixes give counted notifications.
- **Desktop Find duplicates warns about Plex and notifies.** Its confirmation now mentions that Plex may reset play counts, and moving the copies gives a notification when the window is in the background.

## v3.15.1
- **The Android app is built again.** The phone app's build broke when Google listed a pre-release of its Android build tools; it now uses only stable ones, so the APK with everything new in 3.15.0 (the music player, settings, Library Doctor and download queue) is attached to this release.

## v3.15.0
- **A music player on Android.** The phone app now has a Library button: browse artists, albums and tracks with covers, search, a play queue (Play next, Add to queue), shuffle, Repeat all / Repeat one, a sleep timer, volume leveling, lyrics (synced lines follow along), playlists with .m3u8 export and import, play counts with Most played / Recently played / Never played / Recently added, and Previous / Play / Next on the lock-screen notification. History's Open has a Play button. It uses the same library index, playlists and play history rules as the desktop. Android may stop playback after a long time in the background.
- **Library stats.** A stats page shows artists, albums, tracks, size, formats, top artists, recently added albums and owned and skipped counts. Desktop and Android.
- **Search your own library.** A "My library" search type finds artists, albums and tracks you already have.
- **Back up and restore settings.** Settings can save UltraMusic's own settings and lists (never music) to one zip and restore them; the settings before a restore are kept. Desktop and Android.
- **Player keyboard shortcuts and media keys.** Space, arrows and the keyboard's media keys control the desktop player.
- **Playlists: .m3u8 export and import, reorder.** Playlists can be exported as .m3u8 and .m3u/.m3u8 files imported; tracks can be dragged or moved up and down.
- **Play queue.** Play next and Add to queue on track rows, and a Queue panel in the player bar to reorder or remove what plays next.
- **Download history.** "Recently added" lists every album downloaded, by day, with what each got; Open shows the folder. Desktop and Android.
- **See and edit the download queue.** While a download runs, a Queue panel shows the albums still to come: remove one, move it to the front, or add more to the running download. Desktop and Android.
- **Automatic new-release check: Off / Daily / Weekly.** What a check finds is kept until you look, and the New button shows how many. Desktop and Android.
- **Notifications for long jobs.** When the window is in the background, a notification says when a download, scan, check or library change finishes or needs you (drive missing, disk full, throttled). Can be turned off in Settings. Desktop and Android.
- **Download speed limit and download hours.** Settings can cap the download speed and keep downloads to set hours; outside them a download waits and carries on by itself.
- **Lyrics in the player.** A Lyrics panel shows the track's lyrics and follows synced ones; missing lyrics can be fetched and saved into the file.
- **Download discography.** An artist page can download its whole discography with filters (albums, Singles & EPs, live, compilations, what you don't have yet), straight away or added to the running download. Desktop and Android.
- **Incomplete albums.** A report lists albums missing tracks, with one-click Fill gaps. Desktop and Android.
- **Listening history.** Play counts, last played and skips are kept; Most played, Recently played, Never played and Recently added lists, and smart playlists can use play and skip rules.
- **Library Doctor: Find duplicates.** Finds duplicate albums and tracks and lists them for review first; only the copies you tick are moved to a holding folder, and Undo puts them back. Desktop and Android. On Android the tidy holding folder is now inside the library, as on the desktop.
- **Album covers in the lists and the player.** Covers from the library show in the library lists, the player and the download lists.
- **Repeat and sleep timer.** The player has Off / Repeat all / Repeat one and a sleep timer (minutes, or end of track, album or queue) that fades out.
- **Appearance.** Light, dark or follow-system theme and text size, plus accent colour and compact rows on the desktop. Desktop and Android.
- **Volume leveling, gapless playback and crossfade.** The desktop player can level volume with ReplayGain (album or track), play albums without gaps, and crossfade between tracks. Android levels loud tracks down.
- **Android keeps every saved setting.** The phone app forgot some settings on restart (the storage question came back); it now keeps them all.

## v3.14.1
- **A track the album page links to another track's video gets its own audio.** YouTube Music sometimes lists two tracks of an album with the same video (Wu-Tang Clan's "Protect Ya Neck (Shao Lin Version)" points at "Protect Ya Neck"), so the same audio arrived twice and the second track was refused as a duplicate on every run. Such tracks now use the album's own audio track with the same title and length. Desktop; Android with the next Android build.

## v3.14.0
- **Downloads wait for a library drive that has gone.** When the drive the library is on disappears (a Google Drive mount that stopped, a USB drive unplugged), downloads now pause with one message and carry on by themselves when it is back, instead of failing every track after 4 attempts with "cannot find the path specified". Stop gives up the wait. Desktop; Android with the next Android build.
- **Skipped tracks can be cleared.** Each skipped track has its own Clear button, and "Clear all" now sits next to the Skipped tracks heading; it was at the very bottom, under every owned album. A cleared track is tried again by the next download.

## v3.13.7
- **Artists are matched to the YouTube Music page that has your albums.** When several pages share a name (three "Sade" pages, a "Bob Marley & The Wailers" page with no albums next to Bob Marley's), the scan took the first exact name even if it had none of your albums, and the new-release check then said "no releases found" every time. Both now compare the candidates with the album folders on disk and use the page that has them; your own saved answers are never overridden. Desktop; Android with the next Android build.

## v3.13.6
- **Albums with failed tracks are kept when you answer No to "Carry on with your last download?"** Only the unfinished queue is forgotten; the albums that had failed tracks stay under Retry failed and are offered again at the next start. Desktop; Android with the next Android build.

## v3.13.5
- **A failed song stays on Retry failed** when another song of the same album is downloaded later. Desktop; Android with the next Android build.
- **The new-release check waits while its record is locked.** If another program had release_watch.json open, the check treated every artist as new to it and recorded their releases as already seen, so releases since the last check were never listed. It now says to try again in a moment. Desktop; Android with the next Android build.
- **Owned albums aren't refilled while the owned list is locked.** An album is held for a retry instead. Desktop; Android with the next Android build.
- **A repeated Doctor undo also restores the album's saved location.** Desktop; Android with the next Android build.

## v3.13.4
- **Linux: YouTube lookups work out of the box.** The .deb installed yt-dlp without its challenge solver, so lookups could fail with "Signature solving failed"; it now installs it and recommends Node.js or QuickJS, which yt-dlp needs. Linux only.
- **Linux: the package asks for Python 3.10 or newer,** which the app needs; on an older Python it installed and then failed to set up. Linux only.
- **Linux: the window matches its menu entry,** so the dock shows UltraMusic's icon and the launch spinner stops. Linux only.

## v3.13.3
- **Albums you already downloaded aren't offered again at the next start.** After a stopped download, downloading the rest again left the first download's copies in the queue, so the next start asked to carry on with albums already on disk. Desktop; Android with the next Android build.
- **Closing the window stops the download.** The download carried on unseen while the app finished closing and could even start the next queued download, so it could overlap a new copy of the app and lose queue entries. Closing now stops it, and the album in progress and everything queued are offered at the next start. Desktop only.
- **Retry failed keeps every album that failed this session.** A queued download that went well used to empty the Retry failed list. Desktop; Android with the next Android build.

## v3.13.2
- **The window opens and the library appears sooner.** The download engine now loads while the page does, instead of before the window was created, and the artist list is read in one listing: the window is usable about half a second sooner and the Library list about a second sooner. Desktop only.
- **The first Artist search, and repeating one, are faster.** The search connection is set up while the app starts, and whether an artist has albums is remembered for 30 minutes. Desktop only.

## v3.13.1
- **Artist pages paint far faster on a cloud drive.** Working out which albums are in the library listed the artist folder again for every album; on the Google Drive library an artist with ~100 releases took 2-3 s each time a row was repainted, and up to 25 s the first time. It now takes a few hundredths of a second (a few seconds the first time), with the same results. Desktop; the shared album count is faster on Android too.
- **Albums filed under another artist stay found after the Doctor merges duplicates.** The saved location now follows the copy that was kept (and goes back on undo), so a later scan doesn't download the album again. The library index also drops quarantined copies right away instead of at the next full refresh. Desktop; Android with the next Android build.

## v3.13.0
- **Duplicate albums never quarantine the only copy of a track.** A deluxe copy with a "(feat. …)" version, a bonus folder or files that couldn't be read was moved to quarantine as a duplicate, taking tracks you had nowhere else, and a later scan downloaded the album again. Such copies are now left alone and listed with the reason. Desktop; Android with the next Android build.
- **An undo that stopped part-way can be finished.** Retrying it reported every already-restored file as "the original name is taken", so it never finished and older tidies could never be undone. Desktop; Android with the next Android build.
- **The cookie setup window says Connected only when the helper works,** shows when the last cookies arrived, and says when they are days old. Desktop only.
- **The cookie helper can be set up from a folder with accents or non-Latin letters in its name.** Desktop only.
- **Android: the Owned albums list is grouped by artist with "Unmark all",** as on the desktop. Android with the next Android build.

## v3.12.0
- **Artists with only EPs are checked.** Library Scan, the new-release check and the artist page used only an artist's Albums, so an artist whose YouTube Music page has no albums (Ephixa, for example) showed as having nothing. They now use that artist's EPs; singles, 2-track EPs and remix EPs still stay out, and artists with albums are unchanged. Desktop; Android with the next Android build.
- **Fresh cookies from the browser are no longer lost.** When a download or another program had the cookie file open at the moment the browser extension sent new cookies, the update was dropped ("Access is denied" in cookie_helper.log) and a copy of the cookies was left in the data folder each time. The helper now waits a moment and saves, and clears those leftover copies. Desktop only.
- **The cookie helper is set up again after the app moves.** If UltraMusic was reinstalled to another folder, the browser started a helper that no longer existed and the setup window still said it was set up. The app now points it at the running copy when it starts. Desktop only.

## v3.11.2
- **A slow search no longer paints over what you opened next.** A late search answer could replace a newer search or the artist you had just clicked, and a failed search left "Searching…" on screen. Desktop only.
- **Switching section during a download keeps the new section on screen.** Opening Scan Library, New releases, Doctor or Skipped while an artist's download ran had that artist's albums redrawn over it. Desktop only.
- **Retry failed can't queue the same albums twice.** The button now turns off while the retry is requested. Desktop only.
- **Android: the Library Doctor and moving the music folder wait for downloads.** Tidy, Duplicate albums, Shorten long paths, Undo and "Move my music here" could change files a download was still writing; they are now refused while a download, scan or check runs, as on the desktop. After the move, albums filed under another artist are still found. Android with the next Android build.

## v3.11.1
- **Age-restricted tracks are no longer skipped for good after a hiccup.** When a download needing your cookies hit a passing error (a busy server, a cut-off download), the retries ran without the cookies, failed at the age check and the track was put on the skipped list. Retries now keep the cookies, the "page needs to be reloaded" refusal is retried on purpose without them once, and a download cut off halfway starts afresh instead of failing with HTTP 416. Desktop; Android with the next Android build.
- **Library Scan no longer hides albums behind a folder that only starts with the same letters.** Daryl Hall's 'D' counted as complete because of the folder 'Do It for Love'. A folder now has to match whole words. Desktop; Android with the next Android build.
- **The new-release check doesn't offer albums you already have.** It now uses the same test as Library Scan: owned albums, albums filed under another artist (collaborations) and another release's folder are recognised. After an artist folder was matched to a different YouTube Music artist (Lukas Nelson once compared with Willie Nelson's page), the whole catalogue is no longer listed as new. Desktop; Android with the next Android build.

## v3.11.0
- **Doubtful matches in song-list and playlist imports are flagged.** Each imported line used to take YouTube Music's first result, which could be a cover, a karaoke version or another artist's song. The best of the top five results is now used, and a match that still looks wrong is listed unticked, with the reason and what it matched. Desktop; Android with the next Android build.
- **Imported songs from singles download.** A song from a single, a short release or a remix or best-of album was silently dropped on the desktop. A song whose album lists another upload of it now gets that album's track instead of nothing. The old desktop window no longer crashes on a song with no album. Desktop; Android with the next Android build.
- **A locked data file is no longer treated as damaged.** If antivirus or a sync program had a file open at startup (owned albums, skipped tracks, unticked artists, the download queue, settings, artist matches), the app could load the older backup or start empty and then save over the real file. It now waits, and never saves over a file it couldn't read. Desktop; Android with the next Android build.
- **Two saves of the same file at once can't clash.** Desktop; Android with the next Android build.

## v3.10.1
- **Tracks that failed as "wrong length" now download.** On some albums YouTube Music links a track to its music video, a different cut from the album recording, so the download was rightly refused. The retry now takes the audio-only track from the album's own playlist, which has the right length. Tracks already on the skipped list from earlier runs need a Retry from Skipped Tracks. Desktop; Android with the next Android build.
- **An album folder the drive can't open no longer fails the album every time.** A folder named on another computer with a character Windows doesn't allow ("Who Believes In Angels?") can show up on a cloud or network drive without being openable. Downloads no longer pick it; they use a normal folder instead. Desktop; Android with the next Android build.
- **Playlists can't be wiped by a locked file.** If playlists.json couldn't be read at the moment of a change, every playlist was replaced by just that change. The change is now refused with a message instead. Adding a track while the library renamed tracks no longer undoes the rename. Desktop only.
- **An open playlist's buttons keep working.** After adding a track to a playlist from the player bar, or after a library refresh, the open playlist's Play, ▶ and ✕ buttons acted on the list of playlists instead of its tracks. Shuffle now starts on a random track, and Play after a list ends starts it again from the top. Desktop only.
- **Updates are safer.** The updater only installs an installer named for the release's version, so an older signed installer can't be slipped into a newer release. A failed hourly check no longer breaks the Install button. Albums saved just before an update are added to the library first. Desktop only.
- **Settings survive a briefly locked config file.** A download that started while the settings file couldn't be read used the default settings (MP3 instead of FLAC, for example), and saving Settings then could overwrite your choices. The last good settings are now kept. Desktop only.
- **Android: albums marked as owned are listed unticked with Unmark,** as on the desktop since 3.10.0. Android with the next Android build.

## v3.10.0
- **Albums marked as owned say so.** An album on your owned list is skipped by downloads even when tracks are missing, but its row only said "Partly in library", so Download seemed to do nothing ("Skipped — marked as owned" in the log). The row now says "Marked as owned" with an Unmark button, and downloading an owned album asks whether to unmark it and fetch the missing tracks. Desktop only.

## v3.9.8
- **The library index can't be replaced by a near-empty one.** If the index file was locked for a moment (antivirus, another program reading it) when a downloaded album was added, a mood was changed or the analyser added moods, the app read it as empty and saved over the whole library index with just those few tracks. It now waits and tries again; a refresh that finds the file damaged keeps it aside (library_index.json.damaged-<date>) and builds a new one. Desktop only.
- **Opening UltraMusic just after closing it works.** While the closing copy finished adding the last saved albums to the library, a new launch quietly did nothing; it now waits for it and opens. Desktop only.
- **Pause, Resume, Pause before a download starts leaves it paused,** as the button says. Desktop only.

## v3.9.7
- **A library refresh can't wipe the index if the file is briefly locked.** If the saved index couldn't be read at the moment a refresh saved (antivirus, another program reading it), artists the refresh hadn't reached yet could be dropped, and the cut-down index counted as up to date. It is now read again, and nothing is dropped when it can't be read. Desktop only.
- **Albums saved just before closing the app reach the library.** Albums waiting to be added to the library index are added when the window closes. Desktop only.
- **A failed song keeps its retry place in the web app too.** The 3.9.6 fix now also covers songs downloaded through the normal queue. Desktop; Android with the next Android build.
- **Albums the app skips on purpose aren't offered as Retry failed.** A Various Artists compilation or a single that isn't an album is no longer kept for a retry that can never succeed. Desktop; Android with the next Android build.
- **An artist-name answer given after the scan stopped waiting isn't silently lost.** The question closes when the scan stops waiting (after 15 minutes, or on Stop), and a late answer says to scan again. Desktop; Android with the next Android build.
- **Resume pressed just as a download starts is kept.** Desktop only.

## v3.9.6
- **Downloads no longer rewrite the whole library index for every album.** Saved albums are now added to the index in batches (after a pause in downloading, at most once a minute, and when the queue ends), only changed files are read, and an album that was already complete changes nothing. A long resume of mostly complete albums used to read and write the 50 MB index hundreds of times. Desktop only.
- **A library refresh during a download no longer brings back deleted tracks.** A track upgraded in place while a refresh ran could be listed twice, once pointing at the old, deleted file. Desktop only.
- **A failed song keeps its retry place when another song of its album downloads.** Desktop; Android with the next Android build.
- **Searching and browsing work while a download is paused or stopping.** Pause and Stop now only hold the downloads themselves; searches, album lists, imports and the new-release check used to wait until Resume. Desktop and Android engine; Android with the next Android build.
- **Android: one long job at a time.** Scan, Retag and the new-release check wait for a running download instead of undoing its Stop, can't be started twice, and Stop stays available while anything still runs. Android with the next Android build.
- **Android: the weekly new-release check keeps what it found.** "Later" keeps the new releases for the New button instead of losing them, and they no longer replace a list you are working on. Android with the next Android build.
- **Android: late results don't replace the screen you moved to,** and a download started from a new search can no longer be filed under the artist you were browsing before. Doctor buttons keep working after a confirmation is dismissed, single-album downloads get Retry failed too, and returning to the app no longer resets a running download's status. Android with the next Android build.
- **Stop works while a download waits for a retag or doctor change.** Pressing Stop then cancelled the retag instead and the download started anyway; now the download doesn't start, the retag carries on, and a Pause pressed while waiting is kept. Desktop only.
- **A damaged settings file no longer blocks saving settings.** It is kept as ultramusic_config.json.corrupt-<date> and replaced, keeping the library folder when the app knows it. Desktop only.
- **A scan can't get stuck as "already running".** Waiting for your answer about artist names now ends on Stop or after 15 minutes (those artists are asked about again next scan). Desktop; Android with the next Android build.

## v3.9.5
- **Scan and New releases work after a stopped download.** After you pressed Stop (or a throttle or a full disk stopped a download), a library scan quit at the first artist and said "Nothing missing", and New releases found nothing. They now start fresh, wait while a download runs, and say so when a scan was stopped. Desktop only.
- **The "in library" labels follow a download again.** A clash between two parts of the page stopped the album labels and ticks from updating track by track. Desktop only.
- **A slow artist no longer takes over the page.** Opening an artist and then going to the Doctor, Import, Search, a scan or a playlist before its albums arrived used to replace that view with the artist's albums. Desktop only.
- **Scans, retags and doctor changes can't run twice at once.** A second Scan or New releases waits for the first, and Retag and the doctor's Apply and Undo refuse while another of them runs; their buttons stay off until it finishes, and downloads wait until all of them are done. Desktop only.

## v3.9.4
- **Saving the library index no longer fails while it is being read.** With 3.9.3 each downloaded album is added to the library index at once, and Windows refuses to replace a file that the app is reading at that moment, so albums could log "Couldn't add … to the library index: PermissionError". The save now waits a moment and tries again, and the app no longer re-reads the whole index just to show when it was updated. Playlists and settings are saved the same way. Desktop only.
- **Albums with failed tracks are offered again after a restart.** The Retry failed list was only kept while the app was open; albums that finished with failed tracks are now saved with the unfinished queue, so the next start offers them too, and only their missing tracks are downloaded. Desktop; Android with the next Android build.

## v3.9.3
- **New downloads show up in the library right away.** When a download finishes, just the saved albums are added to the library index, so the player, smart playlists and mood filters have them straight away instead of up to a day later. Desktop only.
- **Cookies from the browser extension are used without a restart.** When the app started without a cookie file, cookies the extension sent later were ignored until the app was restarted; they are now used from the next download. Desktop only.
- **Mood edits are no longer lost during a library refresh.** A refresh that was running while you changed moods, or while new moods were added, could overwrite them. Desktop only.
- **Clearing a track's moods sticks.** Moods you removed no longer come back on the next library refresh. Desktop only.
- **Resuming a stopped download keeps your choices.** After Stop, a close or a crash, resuming re-downloaded whole albums: single songs became their full albums and unticked tracks came back. The songs and tracks you picked are now what resumes. Desktop only.
- **Settings are saved safely.** The settings file is written in one step, and a settings file that can't be read is no longer saved over (which could lose the library folder). A momentary read failure no longer switches the library to the Music folder. Desktop only.
- **A download waits while the library doctor is changing folders.** Starting a download during a Tidy, Duplicates, Undo or Retag used to run both at once; the download now starts when the doctor is done. Desktop only.
- **Streamed tracks keep playing after a few hours.** YouTube's stream links expire; the player now looks a track up again when its link is old or stops working, instead of skipping it. Desktop only.
- **The library doctor can no longer half-move a folder.** A folder with a file open (by the player, Plex or antivirus) used to be copied to the quarantine and then partly deleted, with nothing for Undo to restore. Folders are now only renamed; one that can't be is left as it was and reported, and every change is in the undo record before it happens. A duplicate folder is kept when moving its extra tracks into the other copy fails. Desktop; Android with the next Android build.
- **The library doctor leaves its own quarantine alone.** It no longer reports files in `_tidy_quarantine` as stray, moves them again, or renames them. Desktop; Android with the next Android build.
- **Live albums are no longer called duplicates of the studio album.** "Album (Live from the World Tour)" or "Album (Live) (Deluxe Edition)" stay separate from "Album"; deluxe and plain editions are still grouped. Desktop; Android with the next Android build.
- **Undo can go back more than one tidy.** Once the newest Tidy, Duplicates or Shorten change is fully undone, Undo offers the one before it; before, only the newest could ever be undone. Desktop; Android with the next Android build.
- **Only one UltraMusic window at a time.** Opening the app again brings the open window to the front instead of starting a second copy over the same downloads, and the installer can now see a running UltraMusic and ask to close it. Desktop only.
- **Renamed or upgraded tracks keep their moods and playlist places.** When a track's file is renamed (a Tidy rename, Shorten long paths, a duplicates merge) or upgraded to another format, it now stays in your manual playlists and keeps the moods you set, instead of silently dropping out. Desktop only.
- **A throttled song-list or playlist import says so.** Lookups YouTube Music refused for a moment are tried again after a pause, and any still refused are listed as "lookup failed, try again later" instead of "not found" or "no album found". Desktop; Android with the next Android build.
- **ffmpeg is found where the installer finds it.** The app now looks for ffmpeg in the same places as before the new window (C:\ffmpeg\bin, WinGet, Chocolatey, Scoop, and the PATH as Windows has it now), instead of failing every track; if it really is missing, the app says so at startup. Desktop only.
- **"Stop after N GB" works again.** Downloads now count the space they use, so the limit stops the batch; a full disk stops it at once instead of retrying each track. Desktop only.
- **No more false "Couldn't save the cover art" warnings.** Two tracks of one album finishing at once no longer race to write the cover. Desktop; Android with the next Android build.
- **Long tracks are no longer cut off while converting.** The safety stop for a stuck conversion used to end every conversion the app was running (and the check of a finished track, which then threw a good download away), after a fixed 2.5 minutes. It now stops only the stuck track's own conversion, and long tracks get as long as they last. Desktop and Android engine; Android with the next Android build.
- **One refused video no longer pauses an overnight download.** A single "HTTP 403" is now retried for that track alone; only several different videos refused in a short time count as throttling. If the throttling question goes unanswered for 15 minutes, downloads carry on (the pause was the cool-down). Desktop; Android with the next Android build.
- **A track whose download failed can't be saved half-finished.** The partial file a failed download leaves is deleted, so it is never checked and kept as if it were complete. Desktop; Android with the next Android build.

## v3.9.2
- **Artist search is faster.** The check that hides channels with no albums now asks about every result at once instead of one after another. Desktop only.
- **Mood tagging stays quiet on PCs without the mood analyser.** It checks once whether the analyser is installed; without it, downloads no longer log "Mood tags skipped" for every album, and WSL is no longer started once per track. Desktop only.
- **A stuck mood analyser no longer stops mood tagging.** A track that takes more than 5 minutes is skipped, and an analyser that keeps stopping leaves the rest of the album for later. Desktop only.
- **Correction to v3.9.1:** the newer yt-dlp reaches Android with the next Android build; v3.9.1 shipped for desktop only.

## v3.9.1
- **YouTube downloads fail less often.** The downloader is updated to the newest yt-dlp, which fixes YouTube's "page needs to be reloaded" errors. Desktop and Android.

## v3.9.0
- **Mood tags for new albums.** Each album you download gets mood tags in the background, and the library fills them in. It needs the mood analyser (WSL); without it the moods are simply skipped and downloads are never slowed. Desktop only.
- **Albums you already have under another spelling are recognised.** "Speak & Spell" and "Speak and Spell", or "ÅNOMÅLY" and "Anomaly", now count as the same album, so it is not downloaded a second time.

## v3.8.1
- **Artist search hides channels with no albums.** Searching for an artist no longer lists same-name YouTube Music channels that only have singles, which used to open to "No releases found". Desktop only.

## v3.8.0
- **Hidden artists leave the Artists list.** An artist hidden with Hide artist no longer appears in the left-hand list, not only in scans. Reset hidden brings them back. Desktop only.

## v3.7.1
- **Switching artists during downloads no longer brings back the previous artist's albums.** Each finished album used to redraw the list still on screen, which was the old artist's. Desktop only.

## v3.7.0
- **Owned albums grouped by artist.** The Skipped / Owned section lists owned albums under each artist, with an "Unmark all" button for that artist. The single-album "Unmark owned" buttons are still there. Desktop only.

## v3.6.0
- **The status line says what a download is waiting for.** During a YouTube Music back-off or a retry round it counts down ("Backing off after YouTube refused '…' · 42 s left") instead of showing a silent count. Desktop and Android share the same messages.
- **Switching artists no longer shows the previous artist's albums.** A list that was still loading for the old artist can no longer overwrite the new one. Desktop only.
- **Release rows line up.** Checkbox, cover, title, year, track count and buttons sit in fixed columns, and the Play buttons no longer shift on rows with "Partly in library". Desktop only.
- **Track-count loading says what it's doing.** "Checking album 3 of 40" replaces "Fetching track counts". Desktop and Android.

## v3.5.0
- **The library opens without re-reading the drive.** An index updated in the last 24 hours is used as it is at startup, so the app no longer walks the whole library on every launch. The Refresh library button still does a full pass when you've added music. Progress now counts artist folders, not files. Desktop only.

## v3.4.0
- **Album and artist tags.** Album rows show the themes and moods the library has for that album, and the artist page shows the artist's. Clicking a tag makes a smart playlist of every library track with it (or opens it if it exists). Desktop only. The Android app doesn't have these yet, so the APK in this release doesn't include them.

## v3.3.0
- **Theme tags.** Tracks can carry a theme, starting with christmas. A track is tagged when its album title has a seasonal word ("Classic Christmas") or when Last.fm's tags for the album say so. Smart playlists gain a Theme rule, and track rows show theme chips. Desktop only. The Android app doesn't have themes yet, so the APK in this release doesn't include them.

## v3.2.1
- **Artist folders ignore accents.** A new album now joins the artist's existing folder even when the accents differ (for example "Édith Piaf" and "Edith Piaf", or "Jóhann Jóhannsson" and "Johann Johannsson"), instead of starting a second folder. Names in other scripts are unaffected.

## v3.2.0
- **A music player in the app.** Play, pause, next, previous, shuffle, seek and volume, with the bottom bar showing what's playing. Albums, artists and tracks in search results play from your library when they're there, and stream from YouTube when they're not. Desktop only.
- **Playlists, manual and smart.** A manual playlist holds the tracks you add in the order you add them. A smart playlist fills itself from rules on artist, album, title, genre, mood, year, decade or when a track was added, and updates when new music is indexed. Desktop only.
- **Moods.** A mood list from Plex's vocabulary, with play-by-mood and per-track moods. Moods can be set for a track or for a whole album folder, and typing completes from the list. Plex's sonic-analysis moods can be copied into the library with `tools\import_plex_moods.py`. Desktop only.
- **A library index.** The library is indexed once and kept up to date, so the player and smart playlists don't walk the network drive each time. Desktop only.

## v3.1.2
- **An artist page the app can't read says so.** Instead of "Couldn't load releases: KeyError", the app explains that YouTube Music's page for the artist uses a layout it can't read yet. Desktop only.

## v3.1.1
- **The status line is shorter and says when it's waiting on YouTube Music.** It fits without scrolling, and a stall names its cause. Desktop only.

## v3.1.0
- **The app tells you about a new version while it's open.** The update check runs again every hour, not only at launch, so a release that comes out later shows its banner without a restart. Desktop only.
- **Fewer empty YouTube Music replies, and a shorter log.** Lookups are spaced at least half a second apart, which keeps most of YouTube Music's refused bursts from happening. A retry is logged once a minute; the ones in between are counted and reported when YouTube Music answers again. Desktop and Android.

## v3.0.9
- **An edition without its name in the folder is not downloaded twice.** "The Rising Tied (Deluxe Edition)" with 19 tracks already in "The Rising Tied" now downloads only the missing track, not all 20 again. Desktop and Android.

## v3.0.8
- **A new artist appears in the left pane while downloading.** The artist list refreshes as tracks land, so a new artist no longer needs a restart to show up. Desktop only.

## v3.0.7
- **An artist search says when no artist has the name typed.** YouTube Music ranks near-miss spellings first ("Dee Gees" shows Bee Gees), so the results now note the closest match. Desktop only.

## v3.0.6
- **The log is no longer flooded with "(slow)" lines.** A slow window call is logged at most once a minute, so a library lookup that runs during a download doesn't repeat the same line. Desktop only.
- **The status line stays on the current task.** It shows the progress line during a download; log lines go to the log only, so the status no longer jumps back and forth. Desktop only.

## v3.0.5
- **Throttling is detected from empty replies too.** When YouTube Music answers five times in a row with empty or unreadable replies and nothing in between succeeds, the app now asks whether to stop or continue, as it does for an explicit rate limit. Desktop and Android.
- **Resume no longer duplicates the unfinished list.** Resuming an unfinished download replaces that list, and each album is counted and downloaded once even if the saved list held it twice. Desktop only.
- **Retry and resume keep each album's exclusions and unfinished albums are not doubled.** Retried and resumed albums keep the tracks they were left with. Desktop only.
- **An artist page says when the search failed.** It shows the search error instead of "Couldn't find this artist" when YouTube Music doesn't answer. Desktop only.
- **Failed alternate-source searches say why.** The log shows the underlying error instead of only the error type. Desktop and Android.

## v3.0.4
- **Retry and resume don't re-download what you left out.** Retried and resumed albums kept only their album name, so tracks already in the library, or deliberately unticked, were fetched again. They now keep their exclusions. Desktop only.
- **Library labels follow each track.** "In library" and "partial" labels in the album list update as each track lands, not only when a whole album finishes. Desktop only.

## v3.0.3
- **A stuck conversion no longer freezes a download.** The ffmpeg step that converts a downloaded track had no time limit, so a hung conversion could stall its download for minutes. Conversions running past 150 seconds are now stopped and the track is retried. Desktop and Android.

## v3.0.2
- **Update installs by itself.** The update banner in the window now downloads the new version, checks its signature, installs it and restarts UltraMusic, instead of opening the releases page. Desktop only.
- **Fixed a startup crash in the installed app.** The optional diagnostics file was written into the install folder, which a normal user can't write to, so the window could fail to open. It is now written to the app's data folder, and the window opens even if it can't be written. Desktop only.

## v3.0.1
- **Faster artist pages and fewer redraws.** The album list is redrawn once per finished album instead of twice, and each album folder is counted again only when it has changed, so the window no longer re-checks every album's status on the library drive each time. Desktop only.

## v3.0.0
- **New window.** UltraMusic now opens in a new window built from HTML, replacing the old one. Everything the old window did is there: searching, artist pages, downloads with track picks, library scan with artist confirmation, Library Doctor, retag, import of song lists, retry and resume, skipped and owned albums, settings and region. The new window checks for updates when it opens and shows a banner with the download page; it does not install updates by itself. Desktop only.
- **Browser cookies, kept fresh automatically.** When YouTube's cookies expire, the app now uses a browser cookie file or the signed-in browser where it can. For Chrome and Edge, a small browser extension sends fresh YouTube cookies to UltraMusic. Set it up once from the **Browser cookies setup** button: press **Set up the helper**, then load the extension folder in the browser's extensions page (Developer mode, Load unpacked). Desktop only.
- **Artist albums show what is left.** The count under an artist's name follows the list as albums land in your library. An album downloaded to a folder other than the one its artist name suggests is counted where it was saved.
- **Search defaults to Artist,** and the app remembers the last search type you chose.

## v2.20.0
- **Throttle prompt recommends stop or continue.** When YouTube may be throttling, the prompt now says which choice fits the circumstances and why: stop after an explicit rate-limit response a few minutes ago, or after a cool-down still fails; continue while downloads still succeed or when there is no rate-limit response yet (a 90-second cool-down, then retry). The recommended choice is highlighted. Clusters of "unavailable" videos now ask you instead of being ignored, so the warning and the behaviour match. Desktop and Android.

## v2.19.6
- **Don't stop a batch on clusters of missing video IDs.** Generic "video unavailable" responses are treated as track-level outcomes; the app only pauses to ask about stopping when YouTube provides an explicit rate-limit signal. Tracks interrupted during alternate-upload downloads are now marked unfinished in the log. Desktop and Android.

## v2.19.5
- **Keep downloading when an alternate-source search returns an unreadable response.** An ambiguous empty response no longer triggers a throttle prompt; the search remains inconclusive, alternate lookups cool down briefly, and other tracks continue. Confirmed HTTP 429 responses still pause immediately, including non-JSON responses. Desktop and Android.

## v2.19.4
- **Pace alternate-source catalog lookups.** Track workers share a single spaced search slot, including when an upload has no usable audio format, and a transient catalog failure stops that regional search rather than trying more regions. Incomplete searches remain retryable and are not reported as proof that a recording is missing. Desktop and Android.

## v2.19.3
- **Explain why a download was paused.** Throttle prompts and logs identify the type of response without exposing URLs or cookies, and a generic webpage network error no longer triggers a misleading throttling warning. Desktop and Android.

## v2.19.2
- **Avoid flooding YouTube Music during artist and library checks.** Album track-count lookups run one at a time with spacing, without stacking a second retry loop on top of the client retries. Scans stop after a transient catalog failure and preserve unchecked results for later; downloads keep their existing concurrency. Desktop and Android.

## v2.19.1
- **Keep specialized backfill recovery queues separate.** A backfill launcher can use its own recovery file, preventing an older installation from consuming entries whose verified filing artist it cannot understand.

## v2.19.0
- **Preserve a verified release filing artist.** A backfill queue can explicitly retain a verified album artist even when YouTube credits only performers; the choice survives a restart and is shared by desktop and Android. Ordinary artist-page downloads still require matching credits.

## v2.18.2
- **Warn when different slots for the same song contain identical audio.** Before placing a new MP3 or FLAC, compare its encoded audio with matching songs already in the album, ignoring tags. If the bytes match, keep the existing file and report the new track as needing another source. Concurrent tracks are checked safely on desktop and Android.

## v2.18.1
- **Avoid duplicate albums filed under another credited artist.** Downloads use the saved location for the same release ID, and can recognize a complete imported copy using its credited artist and matching track titles. Ambiguous or partial possible copies are left for review. Desktop and Android.
- **Keep scan results tied to the current library.** Saved locations from another library no longer hide missing albums.
- **Reduce repeated catalog lookups during a scan.** A release listed by multiple artists needs only one track-count lookup per scan.

## v2.18.0
- **Queue more downloads while one is running.** New selections wait in order, and unfinished albums and selected songs are saved for the next launch on desktop and Android.
- **Ask when YouTube starts throttling.** Downloads pause and offer a choice to stop or continue. Stopping keeps the affected album and later queued work for the next launch.
- **Show artist changes in the log.** The download log now announces each artist as its releases are reached.

## v2.17.1
- **A new album joins the artist folder the library already has, however YouTube Music spells the artist.** UltraMusic named the folder from YouTube's spelling, so an artist the library files as "Huey Lewis & The News" or "Weird Al Yankovic" could get a second folder called "Huey Lewis and The News" or "'Weird Al' Yankovic" (and, with it, a second artist in Plex and on the site). It now treats "&" and "and", a leading "The", quotes and apostrophes as the same name, files the album under the existing folder exactly as it is spelled there, and writes that spelling into the album-artist tag. A folder that does not exist yet is still created from YouTube's spelling. Desktop and Android (shared code).

## v2.17.0
- **Tracks YouTube refused only because it was throttling are now tried again automatically.** When a track is turned down during a throttle, UltraMusic waits 2 minutes for YouTube to calm down (the other downloads wait too) and asks for just those tracks again, then once more after 5 minutes, before the album is reported. Before, they were left as "try again later" and had to wait for the next run. Tracks that are still refused after that stay missing and are never counted as removed. Desktop and Android (shared download code).
- **Throttled lookups and downloads wait longer before giving up.** A refused download now waits 15 s, then 1 minute (it was 8 s and 16 s), a burst of "unavailable" answers pauses everything for 90 s (it was 30 s), and a catalog lookup that gets an empty answer is asked again after 2 s, 6 s, 20 s and 1 minute (it was 2 s and 6 s). A throttle usually lasts a minute or more, so the short waits were burning through the tries while it was still active.
- **Importing a long list no longer trips YouTube's throttle.** The lookups for a pasted or imported song list now run two at a time with a short pause between them (they were six at once with no pause), and a list of more than 150 lines asks first, with a rough time estimate and a suggestion to split it.
- **"Stop after N albums / N GB" and "Pause after each artist" have their own row,** so they are no longer pushed off the right edge on a large screen or at a high display scale.

## v2.16.6
- **Library Doctor no longer moves things outside the library, and never moves a whole artist folder.** Duplicate-album and tidy moves put their quarantine folder *beside* the library (in the folder above it), so a quarantined artist could end up outside the music folder. The quarantine folder is now inside the library. A move of a whole artist folder (or of anything directly in the library) is refused, and only album folders and the files inside them move. Desktop and Android.

## v2.16.5
- **Donated-library track filenames with an artist prefix now match correctly.** Files such as `01 - Massive Attack - Protection.mp3` are compared against the track title after removing the prefix only when it matches the containing artist folder. This prevents correct albums from being mislabeled as different editions, while unrelated titles remain protected. Desktop and Android.

## v2.16.4
- **A greyed-out track is no longer treated as unavailable when its alternate-source lookup failed.** Catalog request errors or missing search metadata now leave the track eligible for a later retry. Album results distinguish tracks still missing locally from searches that did not complete, instead of saying the album is complete. Desktop and Android.

## v2.16.3
- **A YouTube upload with no usable audio format no longer makes UltraMusic retry that same video three times.** It now searches for the same recording using a strict title, artist and duration match, then tries one alternate upload. This fixes cases like Scorpions' *Mind Like A Tree*, where YouTube Music has the official 5:35 recording but the album's selected video exposes no downloadable format. Desktop and Android.

## v2.16.2
- **YouTube Music throttling no longer makes concurrent retries stampede the catalog.** When a lookup gets an empty or rate-limited response, UltraMusic briefly cools down that region's client and spaces follow-up requests by 250 ms. Successful lookups remain concurrent, and the normal retry waits are unchanged. The shared behavior applies to desktop and Android.
## v2.16.1
- **A queued track that is greyed out is now fetched even when its album is already on your drive.** A queue entry that names a track and another upload to fetch it from was skipped when the album's folder counted as "complete" only because that track is greyed out on the album's own release ("already complete, 14 of 16 tracks on disk"). The album is now carried on with and the track is fetched from the other upload; a greyed-out track that is already on disk is still left alone. Shared with the phone app.

## v2.16.0
- **The download queue can now hold particular tracks, not only whole albums.** A queued entry can name just the tracks wanted from an album and, for a track that failed or is greyed out on the album's own release, another upload to fetch it from. UltraMusic looks the album up once and fetches only those tracks, so nothing else is scanned again. Saved with the queue, so a restart carries on with them. Nothing new on screen yet: the ARMGDDN backfill tools use it to retry tracks. The shared download code is in the phone app too, but no phone screen uses it yet.

## v2.15.4
- **"Greatest Hits" is no longer on the built-in exclude list.** The list named "Greatest Hits" as a word to skip; it is removed so those albums are never filtered out by that word. The other keywords ("best of", "collection", "compilation" and so on) still apply. Shared with the phone app.

## v2.15.3
- **Linux AppImage: the search result list now draws.** The AppImage was built without a part of the Pillow imaging library that the result rows need, so after a search the list stayed empty and the log showed "No module named 'PIL._tkinter_finder'". The build now includes it. Desktop only; the Windows installer and the `.deb` were not affected.

## v2.15.2
- **New: a Linux AppImage.** `UltraMusic-2.15.2-x86_64.AppImage` runs on any Linux distribution without an install step, including Arch and CachyOS where the `.deb` could not be converted. It needs the system's `ffmpeg` (Arch / CachyOS: `sudo pacman -S ffmpeg`). Built by `tools/build_appimage.sh` (in WSL on Windows). The `.deb` is still published for Debian / Ubuntu. Desktop only; the phone app is unchanged.

## v2.15.1
- **The greyed-out search no longer promises "a minute or two".** The log now says what it is doing ("looking for the same recordings on other releases and in other regions") without a time estimate, since a search that finds nothing can finish in seconds. Desktop and Android.

## v2.15.0
- **A wrong-length track now says why it was refused.** The batch summary read "2 x wrong length: Ns vs Ns expected". When the search for another version finished and found none, it now reads "no other version of this length found: 246s vs 303s expected", and the log says that YouTube Music has no other version in any region searched, so the file is most likely a different cut of the song. A search that failed (a network or rate-limit problem) still reads "wrong length" without the claim.
- **A version that is too far from the album's length can be accepted by you.** Such a version (for example 246 s where the album lists 303 s) was rejected and thrown away. It is now kept as a *near match* and listed under **Skipped / Owned → Skipped tracks → Near matches** with its artist, album, and how far off it is. **Accept** downloads that version into the album, skipping only the length check for that one video; nothing else is accepted. The app still never takes such a version on its own. Desktop only for now: the phone app keeps rejecting these until its next build.

## v2.14.0
- **A download requested while another is running now waits in a queue instead of running alongside it.** Before, clicking Download on another album (or Download Selected, Retry failed, Resume, an import) while a download was in progress started a second download at the same time. The two shared the Stop button, the pause and the queue record, so a second click could cancel a Stop you had just pressed, and both could fetch the same album. Now the new request is queued ("⏳ Queued 'Album': it starts when the current download finishes"), and queued downloads start one after another, in the order asked. Stop ends the running download and drops everything still queued (logged as "Stopped: N queued download(s) were dropped"). Desktop and Android.
- **Limitation:** a queued download is not written to the resume record until it starts, so if the app is closed before it starts, that queued download is not offered again. The download that is running is unaffected.

## v2.13.0
- **An album's other tracks no longer wait while a greyed-out track is searched for.** Tracks listed with no video are looked for on other releases and in other regions (one search per region, seconds each, over a minute for an album with many of them). That search ran first, before any track of the album started, so the whole album waited for it. Now the album starts downloading its available tracks at once, the searches run on two background threads, and a track whose substitute is found joins the download queue at that moment; one that is not found is reported as unavailable, as before. An album that is otherwise complete (nothing else to download) is still searched first, since there is nothing to overlap it with. The same identical-title and same-act rules apply, and Stop interrupts the searches. Desktop and Android.

## v2.12.1
- **The app no longer looks hung at the end of an album while the next one is being prepared.** With albums overlapping (v2.11.0), the next album's lookup ran on the same thread that reports finished albums, so when that album had many greyed-out tracks (a 27-track live album: about 80 seconds of searching other regions) the album before it sat at "Track 6/6" with a silent log for over a minute. The lookup now runs on its own thread: a finished album is reported the moment its tracks are done. Desktop and Android.
- **The search for greyed-out tracks says what it is doing and Stop works during it.** It logs "looking for the same recordings on other releases and in other regions. This can take a minute or two", shows that in the status line, and checks Stop between tracks instead of finishing the whole search first.

## v2.12.0
- **Picture... tells you the exact size to make the picture.** Before the file chooser opens, a box gives the size in pixels that fills the results area exactly when the window is maximized on your display at your scaling, its shape, and what happens at any other size (for example "make it 3322 × 627 pixels, 5.30:1, a wide strip; your display is 3440 × 1440 at 150 % scaling"). The size is measured on the real window, not estimated from the display size. On Android the same size for the phone's current orientation is shown in the status line.

## v2.11.2
- **Updated the YouTube Music library (ytmusicapi 1.12.2 → 1.12.3)** in the desktop app, the Linux package and the Android build. Nothing else in the app changed; the update keeps the YouTube Music lookups current.

## v2.11.1
- **A self-titled album no longer claims another release's folder.** The 2006 album *Pearl Jam* was matched to the folder `Pearl Jam Twenty Original Motion Picture Soundtrack` (29 live tracks) because the folder's name starts with the album's name, and the word "Original" made it look like an edition label, so the album was skipped as "a different edition" and never downloaded. A folder that only starts with the album's name is now treated as another release when what follows contains real words that are not an edition label ("Twenty", "Motion Picture", "Soundtrack"), its files cannot be renumbered into this album and fewer than half of the album's titles are in it: the album gets its own folder and the other folder is left alone. A "(Deluxe Edition)" folder with different tracks is still protected, as before.
- **The end-of-run list of skipped editions is short.** It repeated every per-track difference already shown when the album was skipped; it now names the album and the file counts only. Desktop and Android.

## v2.11.0
- **Downloads no longer pause between albums.** A batch used to finish every track of an album, then look up the next album (its track list, the other-region searches for greyed-out tracks, the cover), and only then start downloading again, so the download workers sat idle at every album boundary. The next album is now looked up and planned while the current one's tracks download, and its tracks join the same worker pool right behind them. The number of simultaneous downloads is unchanged (same pool), so this does not send more requests at once. Safety rules: at most two albums are in flight; an album that would use a folder another album is still filling (a deluxe edition of the same name, say) waits for it and is then planned against what is really on disk; each album's failed tracks stay with that album; the "stop after N albums" limit is exact, the GB limit and "pause after each artist" wait for the albums in flight to finish first; the progress bar and status line never go backwards while two albums overlap. Desktop; the Android app gets it in its next APK (the shared download code is the same).

## v2.10.6
- **The row of buttons across the top wraps instead of being cut off.** On a large display with display scaling (a 4K screen at 250 %) the eleven header buttons were wider than the window, so the left-most ones ("Provide Cookies", "Retag Artist") were squeezed against the edge and their text clipped. The buttons now lay out left to right and start a new row when the next one would not fit, at any window width and scaling. Desktop only (the Android layout is separate and unaffected).

## v2.10.5
- **The background picture is no longer faded.** The picture was blended 80 % into the window colour, which washed it out; it is now shown at full strength (with only the slight softening kept). Desktop and Android.

## v2.10.4
- **The throttling line now says which region's catalog it was asking.** Looking for the right-length version of a track asks this region's catalog and then up to three others, one search each, with the same query; when YouTube Music throttled them, the log showed the same line four times ("try 2 of 3" each, because each search has its own counter), which looked like one search stuck in a loop. It now reads, for example, "[search 'Queen In the Lap of the Gods...Revisited' in the GB catalog]". Desktop and Android.

## v2.10.3
- **Fixed a wrong-recording rule I added in v2.8.0, and the matcher is now safer and finds more of the right ones.** The "credited to another artist" step accepted any recording with the same title and length, whoever it was by, and filled five greyed-out tracks with the wrong recordings (Paul Carrack's own "Love Will Keep Us Alive" for the Eagles' track, a karaoke group's "Get Over It" and "Ain't Nothing Like The Real Thing", the London Symphony Orchestra's "Elegy: The Great Peconic", and a cover of "Ebony & Ivory"). That step is removed. Matching now requires the same act: the same artist name, or one name containing the other ("Tom Petty" and "Tom Petty And The Heartbreakers"; each at least 6 letters), and a recording whose title, album or artist says karaoke, tribute, cover, instrumental, "originally performed", "hit crew" and the like is never accepted (unless the track you want is itself, say, an instrumental). The two changes together fix real failures: the album credited four *Heartbreakers Beach Party* tracks to "Tom Petty" while the official audio is credited to "Tom Petty And The Heartbreakers", so the exact-length official audio was never matched; it is now. Also: the "closest length" rule no longer applies to live tracks or demos (a different length usually means a different performance), and a substitute accepted by closest length is checked against its own length instead of the album's (that is what rejected the real Boston "Cool the Engines", 4:24 against the album's 4:36). Desktop and Android.

## v2.10.2
- **A folder named after an alias or side project is now recognised through its albums.** "Dee Gees" (a Foo Fighters side project) has no artist page on YouTube Music, only the album *Dee Gees: Hail Satin / Foo Fighters: Live*, credited to "Dee Gees" under Foo Fighters' artist id. The scan found no artist of that name, offered the similar-sounding "Bee Gees" (86 %), and when that was skipped it kept skipping the folder. Now, when no artist page has the folder's name, the scan looks for albums that YouTube Music credits to exactly that name, found through the albums already in the folder, and checks the folder against those albums only; it never scans the whole discography of the artist behind the credit, which would list a whole catalogue against a folder holding one album. The log says so ("YouTube Music has no artist page under that name, but it credits 1 album(s) to it"). Only when no album is credited to the name does it still ask which artist it is. Desktop and Android.
- **The throttling line now says which search it was** ("[search 'Yoü And I']" instead of "[search]"), so a run of them can be traced to what the app was looking for. Desktop and Android.

## v2.10.1
- **The background picture now fits the visible area exactly, with nothing to scroll.** On a display with scaling above 100 % (150 % on a wide screen) the picture was drawn 1.5 times too big: it overflowed into a scrollbar and only a zoomed-in middle part of it showed, with the sides cut off. It is now drawn at exactly the size of the visible list area (cut to fill, never padded with bars or stretched), so as much of the picture shows as the shape of the window allows; on a very wide window that is a band across the middle, on a taller one more of it. Desktop.

## v2.10.0
- **New: a muted background picture of your choice.** Pick any picture with **Picture...** (next to the new **Background artwork** checkbox in the settings row) and it is shown faded behind the app's results. On desktop it fills the results area while nothing is listed and steps aside as soon as results appear, because the panels on top of it are opaque; on Android it sits faded behind the whole list. The picture is copied into the app's own data folder as `background.jpg`, scaled down to at most 1600 px, so the original can move or be deleted; dropping your own `background.jpg` into that folder works too. It is blended about 80 % into the app's dark colour with a slight blur, so text stays easy to read, and it is cut to fill the area, never stretched. Untick the checkbox to turn it off. A missing or damaged picture is simply not shown. No picture is bundled with the app. Desktop and Android.

## v2.9.4
- **After "Carry on with your last download?" the window no longer disappears behind other windows.** After an in-app update the installer starts the app, and Windows does not give a program started that way the foreground; when the question was answered the main window was left behind other windows, so the program looked as if it had vanished while the download carried on in the background (the log showed it resuming and downloading). The window is now brought to the front before the question and again after it is answered (restoring it first if it was minimized), and the status bar says "Resuming the last download: N album(s)...". The same raise is applied to the weekly "new releases" question. Desktop.

## v2.9.3
- **Retries are now logged, so a slow run can be seen to be throttled.** When a YouTube Music lookup comes back empty, is rate-limited or hits a network problem and the app waits before asking again, the log now says so: "⏳ YouTube Music answered with nothing (it is throttling this connection) [get_album]; waiting 4 s, then asking again (try 2 of 3)." It names what happened (an empty reply, a rate limit or a network problem), which call it was, how long the wait is and which try comes next, in both apps. Before, these waits were silent, and a throttled run looked like a slow one. Desktop and Android.

## v2.9.2
- **Every YouTube Music lookup now asks again when the reply is empty, and says what is happening if it still fails.** A search could end with "Search Error: Expecting value: line 1 column 1 (char 0)": that is YouTube Music answering with nothing, which it does for some requests when it is rate-limiting a connection, and it hits one search type and not another within the same minute. v2.3.2 added retries only for album and counterpart lookups; search, artist pages, albums, playlists and every other lookup in both apps now go through one client that waits 2 s and then 6 s and asks again on an empty reply, a rate limit or a network hiccup (other errors are not retried). If it still fails, the message reads "YouTube Music didn't answer (an empty reply, usually a temporary rate limit on this connection). Wait a minute and try again." instead of the raw error. Desktop and Android.

## v2.9.1
- **Progress bars show real progress during a run.** Several views did not: (1) in a batch, an album skipped as "already complete" set the bar to 100 % in the middle of the run, and albums skipped for other reasons (owned, a different edition, unavailable) did not move it at all, so it waited and then jumped; now after every album, whatever happened to it, the bar moves to the end of that album's share of the batch (album 2 of 5 = 40 %); (2) Stop, running out of disk space, a limit, a stopped scan, a stopped retag or a stopped import reset the bar to 0 %; now the bar stays where the run had got to; (3) loading an artist's discography sat at a fixed 50 % through all the track-count lookups and then jumped to 100 %; it now moves with each lookup; (4) on Android, a batch showed one album's tracks and started again from zero for every album; it now shows the whole batch ("Album 2/4 [5/10] Song"), and a single album still shows its own tracks. Desktop and Android.

## v2.9.0
- **A folder with the right tracks under the wrong numbers is fixed, not skipped as "a different edition".** When a folder's files don't line up with the real album by number, the app now checks them by title: if at least 80 % of the files match a track of the real album (case, punctuation, "&" / "and" and "(feat. ...)" ignored), it renames them to the real album's numbers (in two steps, so files that swap numbers cannot collide), says so in the log ("renumbered 5 file(s) to match the real album, for example '03 - X' -> '05 - X'"), and then fetches what is missing, so you end up with the complete real album. A folder whose titles really are different (another release, a different edition with other tracks) is still left alone and reported, and a folder where two files would take the same number is never guessed. Desktop and Android.
- **Fixed a mistake in v2.6.1 that made `My Lives`, `Greatest Hits`, `Rock 'N' Roll Hero` and `Prime Cuts` look like a different edition.** A greyed-out track already on disk was skipped by the re-check without keeping its place in the album's numbering, so its file looked like a stray from another edition. It keeps its place now.
- **A track with no version at all is no longer reported as "removed or region-blocked".** Greyed-out tracks (no audio or video version on YouTube Music) logged a failure of that kind whenever their album was processed, which also counted them as failed tracks. They are now reported as "unavailable on YouTube Music (greyed out: no audio or video version) — nothing to download", not as failures.
- **The message no longer says "listed with no video".** The search covers audio tracks as well as videos, so it now says "unavailable on YouTube Music (greyed out, no audio or video version)". Desktop and Android.

## v2.8.0
- **More greyed-out tracks get filled: a three-step search, still by identical title.** A track an album lists with no video is now looked for in this region's catalog and up to eight others (one search per region), and the strictest rule that finds anything wins: (1) identical title, a credited artist in common, length within 3 s, as before; then, with **Accept the closest version** on, (2) identical title, same artist, official audio, the closest length within 12 % (at least 5 s), and (3) identical title and exact length (within 3 s) credited to another artist, official audio only, for compilations that credit a track to one artist and its own release to another ("Get Over It" listed under a different name). The log says which rule was used and how the length differs ("closest length: 4:24 instead of 4:36" / "credited to another artist"). User-uploaded videos are never used, a mix, remaster, live or demo label still never matches, and "&" now counts the same as "and" in a title. On your library this fills 10 more of the 62 tracks still greyed out (6 by closest length, 4 by credited artist); the other 52 have no recording with that title on YouTube Music at all (16 are Phil Collins demos, plus live radio broadcasts and spoken clips). Desktop and Android.

## v2.7.0
- **A greyed-out track is only replaced by a recording with an identical title.** v2.5.1 accepted any same-length recording of the same song, so a track could be filled in from a differently labelled version: "My Journey's End" from "My Journey's End (2025 Mix)", "Love Will Keep Us Alive" from the "(1999 Remaster)", a "Trust Me (Dialogue)" clip from the song "Trust Me". The title must now be the same once case, punctuation and "(feat. ...)" credits are ignored (so "Walk This Way" still finds "Walk This Way (feat. Aerosmith)"); a mix, remaster, live or demo label makes it a different title and the track stays greyed out. If the first search hit is a labelled version, the next results are still checked for an identical one. Desktop and Android.

## v2.6.1
- **Re-checking greyed-out tracks no longer searches for tracks that are already on disk.** A second pass of "Look for greyed-out tracks elsewhere" looked up every track an album lists with no video again, including the ones an earlier pass had already downloaded (26 of them for one soundtrack), spending a YouTube search on each before finding the files were there. Now only the greyed-out tracks that are still missing from the album folder are searched for. Desktop and Android.

## v2.6.0
- **New: look for greyed-out tracks elsewhere, for the whole collection.** v2.5.1 looks for a track an album lists with no video as a song of another release, but only when that album is processed, and an album missing only greyed-out tracks counts as complete, so albums from earlier runs were never revisited. The Skipped tracks window (desktop) and popup (Android) now have a button, **Look for greyed-out tracks elsewhere (N)**, that runs every album with greyed-out tracks on record (the count is the tracks): each is searched for as a song of another release by its own artist, title and listed length, and downloaded when a strict match is found; the rest stay as they are. It asks YouTube Music about every one of them, so it takes a while; Pause and Stop work as in any download. Desktop and Android.

## v2.5.1
- **A track the album lists with no video is now looked for as a song of another release.** "Greatest Hits (Deluxe)" by Aerosmith lists two tracks called "Walk This Way": Aerosmith's own (fine) and the Run D.M.C. version, which has no video on that album ("greyed out"). The app only ever tried tracks that had a video, so it reported "43 of 44 tracks on disk" and moved on, although Run D.M.C.'s "Walk This Way (feat. Aerosmith)" is on YouTube Music as a song on *Raising Hell*. Now, for a track with no video, the app searches for the same recording using that track's own artist, title and listed length (this region's catalog first, then up to three others), with the strict matcher already used for wrong-length retries: same title and version, a credited artist in common, length within 3 seconds. When one is found, the log says so, it is downloaded and checked against the album's length like any other track; when none matches the track stays greyed out as before. A failing search never stops the album. Desktop and Android.

## v2.5.0
- **New: Library Doctor → Shorten long paths.** For files whose full path is over Windows' 259-character limit (the Doctor's "FYI" note), it renames each file with a shorter title so the whole path fits, with a few characters to spare. Only the title part is cut: the track number and the format stay, and the app already accepts a title trimmed to fit a path, so every track is still recognised, the scan does not list it as missing and nothing is downloaded again (a test checks exactly that). A title is never cut below 12 letters or digits; if the folders alone are already too long, the file is listed and left alone so you can shorten the folder name by hand. You see the plan first, nothing is deleted, and **Undo last tidy** restores the full names. On your library the 46 long paths all fit by trimming titles. Desktop and Android.

## v2.4.1
- **Popups now really open in the middle.** v2.4.0 worked out the position from the screen size Windows reports, which on a scaled display (150 % on a 3440-wide screen) is a smaller, scaled number, so popups opened to the left and too high. A popup now centers itself over the maximized main window using the sizes the toolkit reports once it is on screen, allowing for its title bar and borders, and does so again a moment later in case the window is moved as it appears. Desktop.
- **Updating from inside the app no longer stops at "Setup has detected that UltraMusic is currently running".** The app started the installer and exited 100 ms later, but Setup checks for a running UltraMusic the moment it starts, so it lost that race every time and asked you to close the app yourself. Now the app lets go of its running-instance lock, hands the installer to a small launcher that starts it about four seconds later, and exits at once, so the app is already gone when Setup looks. Windows.

## v2.4.0
- **Desktop: the app opens maximized, and every popup opens in the middle of the screen.** The main window starts maximized (and returns to a centered 1180x820 window if you un-maximize it). The Doctor, the log, Skipped Tracks and the artist-match window used to open wherever they landed; they are now centered, including on screens with display scaling above 100 % (at 150 % a popup opened too far right, because the window grows with the scaling but its position did not).
- **"Already complete" now checks the tracks, not just how many files there are, and says when a bigger edition covers the album.** The log said "'Wildflowers': already complete — 54 of 15 tracks on disk". That was right (your folder "Wildflowers & All The Rest (Deluxe Edition)" has all 15 Wildflowers tracks inside its 54) but it looked like a mismatch, and the check behind it only compared counts: any folder with enough files counted as complete. Now, when the file count is enough, the folder must also have the album's tracks by title (case, punctuation and "(feat. ...)" ignored; at least 85%). A larger edition that has them is reported as "already covered — '<folder>' is a larger edition (54 files) that has all 15 of its tracks"; a folder that only has enough files of other tracks is no longer called complete and goes through the usual checks (reported as a different edition, or its missing tracks fetched). Desktop and Android.

## v2.3.2
- **A throttled YouTube Music lookup is asked again instead of failing at once, and says what it is.** When YouTube Music is rate-limiting, its answer is empty, and the app showed the raw message "Expecting value: line 1 column 1 (char 0)" and gave up on the album (or, for a track that came back the wrong length, gave up looking for the right version: "counterpart lookup failed (JSONDecodeError)"). Album lookups and the counterpart lookup now retry up to twice after a short wait (4 s then 12 s for an album, 3 s then 9 s for a counterpart) when the answer is empty, rate-limited or a network hiccup; other errors are not retried. If an album lookup still fails, the log says "YouTube Music answered with nothing after 3 tries (a temporary rate limit)", the album is counted as failed for this run so it appears under **Retry failed**, and nothing about it is remembered for good. A track whose right-version lookup stays throttled is still reported as inconclusive, so it is never skipped on later runs because of it. Desktop and Android.

## v2.3.1
- **A folder that is another release is recognised on its own, with or without a scan.** "A Star Is Born Soundtrack" (34 tracks, with dialogue) was skipped as "a different edition" because your folder "A Star Is Born Soundtrack (Without Dialogue)" (19 tracks) starts with its name. v2.1.2 fixed this only when a Library Scan had just told the app about the artist's other releases; a resumed download, a Retry failed or a single download had no scan and still got stuck. Now, when the folder only starts with the album's name, what follows is not an edition label ("Deluxe", "Expanded", "Anniversary", "Bonus", "Remastered", "Version", ...) and its tracks do not match, it is treated as another release: the album downloads into a folder of its own and the other folder is left alone. A folder labelled as an edition ("Rumours (Deluxe Edition)") is still treated as the same album and never gets a second copy beside it. Desktop and Android.

## v2.3.0
- **Library Doctor: Duplicate albums now merges editions instead of leaving them alone.** Two copies of an album that each had tracks the other lacked (a standard album and its Expanded or Collector's Edition, for example The Marshall Mathers LP 2, Night Visions and The Miracle) used to be left alone because tracks were compared by number, and editions number their tracks differently (one even uses CD 01 / CD 02 folders). Tracks are now matched by title (case, punctuation and "(feat. ...)" ignored). The copy with more of the album stays; a track only the other copy has is moved in (next free number if its own is taken); a track that is in a better format in the other copy (FLAC over MP3) replaces the worse file, which goes to quarantine; then the emptied folder goes to quarantine too. The plan is shown before anything moves, nothing is deleted, and **Undo last tidy** puts every file back. Desktop and Android.
- **Library Doctor window (desktop):** the report now word-wraps instead of running off the edge, and the buttons are on two rows so they are no longer squeezed together.

## v2.2.2
- **Two spellings of one artist folder are now one artist (AC-DC / AC_DC).** An older version of the app saved a "/" in an artist's name as "_", so a library can hold both `AC-DC` and `AC_DC`. The scan only looked inside the folder it was scanning, so `AC-DC` (which held just `Live`) was reported as missing 21 albums that were sitting in `AC_DC`. Now an artist folder is searched together with its other spelling (folders whose names are equal once punctuation is ignored), both in Library Scan and New releases and when downloading, so albums found in either are counted as owned and missing tracks are filled in where the album already is. A release found for both spellings is listed once. Nothing is moved or renamed; new albums still go to the folder named the current way. Desktop and Android.

## v2.2.1
- **Library Doctor: Tidy now reads vinyl-style names.** Files named like `a1-elvis_presley-heartbreak_hotel_(take_5).flac` ... `b7-...` (a side letter and a track number) used to be left alone as having no track number. When every file in a folder has a side letter and number and none repeats, Tidy now numbers them in order (side A first, side B carrying on after it), removes the artist prefix, turns underscores into spaces and capitalises the words: `01 - Heartbreak Hotel (Take 5).flac`. A folder where only some files fit the pattern is still left alone. Like every tidy it can be undone. Desktop and Android.

## v2.2.0
- **Carry on after a restart.** A download's queue is saved as it runs, so a reboot, a crash or a closed window no longer loses it: the next start asks "Carry on with your last download?" and picks up at the next album (albums already downloaded are skipped; answering No forgets the queue). Stopping a batch with Stop, a limit or a full disk keeps what was left, and finishing one clears it. A single imported song is not carried over (resuming it without its exclusions would download its whole album). Desktop and Android.
- **New: 🆕 New releases.** Compares every artist in your library with what the last check saw of their YouTube Music discography and lists only what has appeared since, in the same result screen as Library Scan (tick, download, mark owned). It is quick because it asks only for each artist's release list (no track counts except for the few new ones) and never searches for an artist or asks a question: an artist the app does not know yet is skipped until one Library Scan has found it. The first check of an artist only records what is there. A new edition of an album you already have, an album already in your library, and artists or albums you unticked are not listed. Optional **Check for new releases weekly** (off by default) runs the check quietly when the app opens and only speaks up if something is new. Desktop and Android.
- **Library Doctor: Duplicate albums.** Finds an album that exists twice for one artist (same title once the year and edition words are ignored, for example "LOOM" and "LOOM (2024)") and keeps the better copy: the one with more of the album, then the better format (FLAC, Opus or M4A over MP3), then the bigger files. The other folder moves to the quarantine folder, and only when the kept copy has every one of its tracks; if each copy has tracks the other lacks, the pair is left alone and listed so you can merge by hand. Nothing is deleted, you see the plan and confirm, and **Undo last tidy** puts the folder back. Desktop and Android.
- **↻ Retry failed.** After a batch with failed tracks, one button runs those albums again. Tracks already on disk are skipped, so only the failed ones are fetched (tracks YouTube reports as removed are still skipped, as in any run). Desktop (header button, shows the count) and Android (button at the top of the list).
- **New: 🔗 Playlist link.** Paste a YouTube or YouTube Music playlist link and its songs are listed like an imported song list: tick the ones you want and download them (each song on its own, not its whole album). A video with no album is looked up by search so it can be downloaded as a song of its album; what cannot be used is listed in the log. Public and unlisted playlists work; private ones and personal mixes cannot be read, and the app says so. Desktop and Android.

## v2.1.2
- **A folder that is another release of the same artist is no longer claimed by the release with the shorter name.** The scan matched "Hail to the Thief" (the studio album, 14 tracks) to your folder "Hail to the Thief (Live Recordings 2003-2009)" (12 tracks) only because the studio title is the start of the folder name, then skipped it as "a different edition". Now, when the artist has another release whose title is exactly that folder name, the folder belongs to that release; the studio album is listed as missing and downloads into its own "Hail To the Thief" folder next to the live one, and the live folder is left alone. A hand-kept edition that is NOT another release (for example "Abbey Road Anniversary Edition" for "Abbey Road") is still recognised as before. This applies to a download that follows a Library Scan (the scan is what knows the artist's other releases); a single album downloaded by hand behaves as before. Desktop and Android.
- **Correction:** the v2.0.0 notes said an emulator tests each release build. It did not work yet (the release APK has only ARM libraries and the CI emulator is x86_64). A weekly job now builds a separate x86_64 copy of the app just for that test; the shipped APK is unchanged.

## v2.1.1
- **Library Scan is now much faster, and "use saved results" finally makes a difference.** Measured on a 1,300-album library on Google Drive: a scan that used the saved results still took 194 seconds, because almost all of it (168 s) was spent reading the library folders: it made about 93,000 separate file-status requests (roughly 2 ms each on a cloud drive) and listed each artist's folder again for every one of its albums. Folders are now listed once and files are counted without any extra request per file. The same scan takes 34 seconds the first time after updating and **7 seconds** after that, with identical results (the 34 s is YouTube searches for each artist's name, which are now remembered for a week too). Desktop and Android; downloading and tidying get the same faster folder counting.

## v2.1.0
- **New: "Accept the closest version" (off by default; desktop and Android).** Some compilations (Queen Forever, the Beatles Anthologies, R.E.M. Complete Rarities) list their tracks only as music videos, whose length differs from the album's listed length, while the audio-only studio version lives on the original album a few seconds longer or shorter. Until now those tracks were reported as "wrong length" and left out. With this option on, when no exact-length version exists the app uses the closest audio-only version of the same song: same title, same artist, not live or remixed, within 12% (at least 5 seconds) of the wanted length, checked against its own length so a truncated download is still refused. The log says which version was used and how its length differs (for example "3:33 instead of 3:15"). Off, nothing changes.
- **Expired cookie files are now recognised.** YouTube rotates the cookies of the browser session an exported file came from, often within hours, so a file saved a few hours ago can be dead even though it lists expiry dates a year away. The app used to report age-restricted tracks as "blocked even with your cookies", and after two runs skipped them for good. It now detects YouTube's "cookies are no longer valid" message, says plainly that the cookie file has expired and how to export a fresh one (private/incognito window, then close it), never remembers those tracks as blocked, and on desktop switches to your browser's live cookies when it found some.

## v2.0.2
- **Library Doctor no longer counts long paths as a problem.** The health check used to list every path over 240 characters among the problems, although the app cannot fix them (shortening a name would make it look like the track is missing and download it again) and they work in Plex, on cloud drives and in this app. Now only paths over Windows' real limit (259 characters) are mentioned, in a separate "FYI, not counted" note, and a clean library shows 0 problems. Desktop and Android.

## v2.0.1
- **Library Doctor: Tidy no longer says "every file is already named NN - Title" when the health check has just listed files that are not.** Files with no track number it can read (for example scene-style names like `a1-elvis_presley-heartbreak_hotel_(take_5).flac`) are left alone, and Tidy now says exactly that: how many files in how many folders, an example, and that they need renaming by hand (the desktop window also lists them). The health check section is now titled "FOLDERS WITH FILES NOT NAMED ..." because its number counts folders, not files. Desktop and Android.

## v2.0.0
- **Android: your music now goes to the phone's own Music folder.** With Android's "All files access" (a one-time switch the app asks about; **🩺 Doctor → Storage…** shows the state) downloads are saved to `Music/UltraMusic`: Plex, music players and file managers can see them, and they survive an uninstall. Without the permission nothing changes (the app-private folder). Once you allow it, the app offers to move the music already in the private folder, never overwriting a file. Settings, lists and caches stay app-private. This changes where files are saved, hence the new major version.
- **Android: tested on an emulator.** After each release build an emulator installs the APK, grants the permission, launches the app and checks that it starts without errors and picks the shared folder (the parts that only exist on a phone: native libraries, the permission switch, scoped storage).
- **Safer and easier to keep up to date.** GitHub Actions are pinned to exact commits, Dependabot watches the Python pins and the Actions weekly (the repeated yt-dlp / ytmusicapi pins follow from `requirements.txt` automatically), and a failing weekly check now opens an issue.
- **More tested.** The download engine both apps share (retries, rate limits, cookies, blocked and unavailable tracks, the wrong-length search) went from about half covered to 94%, Library Scan and the phone code gained tests too, and CI now fails if the shared code's coverage drops below 88%.
- **Smaller files.** The desktop window code is split by screen (`gui_scan.py`, `gui_doctor.py`, `gui_lists.py`, `gui_import.py`, `gui_updates.py`, `gui_theme.py`) and so is the Android screens file (`screens_*.py`, `widgets.py`), with the existing screen tests unchanged.

## v1.0.79
- **Android: the permanent signing key is live.** This is the first APK signed with the app's own permanent key (fingerprint `848bb2a2...a52e`), and the build now refuses to publish an APK signed with any other key. From the release after this one, a phone updates the app in place and keeps its music, settings and lists. **Moving from an earlier APK to this one needs one uninstall first**, because earlier builds were signed with throwaway keys; uninstalling deletes the app's own music folder and settings, so copy anything you want to keep out of the app's folder before you do.

## v1.0.78
- **Your lists can no longer be wiped by a crash.** The owned list, skipped list, unticked list, saved artist matches and settings are written safely now (to a temporary file, flushed to disk, then renamed over the old one, with the previous good version kept as a `.bak`). If a file is found damaged anyway it is moved aside, the last good copy is restored, and the log says so, instead of silently starting from an empty list that the next save would write over the real one. Desktop and Android.
- **Library Scan is much faster the second time.** Each artist's album list and track counts are saved for a week. Scanning again asks whether to use them (fast, and far fewer requests to YouTube, which helps with rate limits) or to ask YouTube again; your own folders are always read fresh, so what you have is always up to date. Desktop and Android.
- **Copy diagnostics** (in the log window on desktop, in the Log screen on Android): copies versions, settings, list sizes and the recent log to the clipboard for a bug report, with your library folder, data folder and user name replaced by placeholders. No cookies or tokens are ever included. Log lines in the log file now carry the date, and the file rotates at 2 MB instead of growing forever.
- **Android: a permanent signing key.** Every Android build used to be signed with a different throwaway key, so a phone could not update the app in place (and uninstalling deletes its music and settings). The build now re-signs with one permanent key kept in the repository secrets, refuses to publish an APK signed with any other key, and `tools/make_android_keystore.ps1` creates the key once. Until that one-time setup is done the APK is still signed with a throwaway key.
- Behind the scenes: the desktop screens (Library Scan, the unticked list, song import, Library Doctor, diagnostics) are now tested automatically on a virtual display in CI, next to the Android screens; a test also catches stray control characters that a backslash escape once put into scripts and the README.

## v1.0.77
- **New: 🩺 Library Doctor (Windows, Linux and Android).** A read-only health check of your library (failed writes, leftover temp files, empty or artwork-only folders, gaps and duplicates in track numbers, a track kept as both MP3 and FLAC, oddly named and stray files, over-long paths). It only reads folder listings and file sizes. **Tidy** renames files to `NN - Title` (including `Artist - Album - 01 - Title` and `01. Title`) and moves stray rip files (`.m3u .sfv .nfo .cue .log .txt`) and artwork-only folders to a quarantine folder next to the library. Nothing is deleted or overwritten, every change is journaled to its own undo file, and **Undo last tidy** puts everything back. You can save the report as a text file.
- **Android now retries a wrong-length download from another version**, like the desktop app already did (music-video cuts, the same recording in another release or region). The yt-dlp download, rate-limit and throttle handling, cookies and wrong-length search are now one shared engine used by both apps instead of two copies that had drifted apart.
- **Android builds are more robust:** native-library sources (freetype, x264) are pre-fetched from mirrors, the build retries once, and the release script re-runs a failed Android build once before giving up. Behind the scenes: tests now fail instead of silently skipping, a lint check and a headless run of the Android screens are part of CI, and the one-off library and Plex helper scripts moved to a `tools` folder.

## v1.0.76
- **A throttled YouTube no longer gets real tracks skipped for good.** YouTube answers rate-limited requests with "Video unavailable", the same message it gives for a removed track. A track that failed that way on two runs was marked "removed" and skipped from then on, so two throttled runs could wipe out playable tracks (confirmed with a real one from an R.E.M. run). Now an "unavailable" result does not count toward that skip while the app suspects a throttle (it announced one in the last 10 minutes, or 4 came back within a minute with no success between). The log and the batch summary say "unavailable while YouTube was throttling — try again later" instead of "removed", and nothing is added to the Skipped list. Tracks that are really gone are still learned in calm stretches. On desktop and Android alike.
- If an earlier run already marked playable tracks as removed, use 🚫 Skipped Tracks → Reset all (retry everything); only the ones that are really gone will fail again.

## v1.0.75
- **Android: untick single tracks inside a release, and import a song list.** Open a release with the ▸ button and untick the tracks you do not want; they are left out of that release's download. **📄 Import list** reads a .txt (one song per line, `#` for comments), matches each line on YouTube Music, shows what it found and what it could not, and downloads just the songs you leave ticked (not their whole albums). Both already existed on the desktop; the Android app now has everything the desktop has except auto-update and browser-cookie detection, which a phone cannot do.
- The song-list reading, matching and "this song only" logic is now shared code used by both apps; a list that starts with a byte-order mark no longer leaves it stuck to the first song.

## v1.0.74
- **The Android app now matches the desktop app (and will from now on).** New on the phone: **Library Scan** (compares your music folder with each artist's YouTube Music albums, asks which artist a oddly named folder is, and lists what is missing); **Download selected** for an artist's releases or scan results; **Original (no re-encode)** and the honestly named FLAC/MP3 formats; **Stop after N albums / N GB** and **Pause per artist**, plus automatic stops; **↺ Reset unticked** (artists and albums you untick in a scan are remembered and left out of later scans until you reset); an **Owned albums** list you can edit and import into; **Retry cookie-blocked only** in Skipped; and a low-storage warning. Android and desktop now run the same shared code for the scan, the artist album list and the batch controls.
- The Windows app uses that shared code too; behaviour is unchanged (checked against a 19-scenario transcript).
- `release.ps1` now runs the unit tests in the dev environment (all 310 run; before, a fifth silently skipped on the bare system Python), and the README's release instructions had a corrupted script name that is fixed.

## v1.0.73
- **Library Scan remembers what you unticked.** Untick an artist, or a single album, in the scan results and later scans no longer check or list it, so you do not have to untick it again every time. The status line says how many were left out, and the new **↺ Reset unticked** button (with a count) brings them all back for a complete scan. Ticking an item again restores it, and nothing is hidden from direct downloads or from the Skipped / Owned list.

## v1.0.72
- **New format: "Original (no re-encode)".** YouTube only serves lossy audio (Opus at about 134 kbps, or AAC). Original keeps that stream exactly as YouTube sent it (`.opus`, or `.m4a` when only AAC exists), fully tagged with cover art: nothing is re-encoded, and the files are about 12 times smaller than FLAC (measured on one real track: 4.7 MB against 59.1 MB). It only fills what is missing; it never replaces an MP3 and a FLAC is never swapped for it. Plex reads both containers.
- **FLAC and MP3 are now named for what they are.** The old "FLAC (lossless container)" suggested lossless audio; since the source is lossy, FLAC is a conversion of it, not an upgrade (the "24-bit" is padding). The menu now says "FLAC (re-encoded, big)" and "MP3 320 kbps (re-encoded)", and choosing one logs a one-line explanation.
- **Every download now carries a `SOURCE` tag** (for example `YouTube Opus 135 kbps 48 kHz`), so a converted file can always be told from a genuinely lossless one later. Applies to Original, FLAC and MP3, on desktop and Android.
- **Failures in plain words.** Errors are classified (network, rate limit, sign-in/age, unavailable, a YouTube page this version can't read, a file or folder that changed under the app, drive full) and shown as one short sentence instead of a long exception, and a batch ends with a "By reason" count (for example `3 x marked removed or region-blocked; 2 x wrong length`). A folder renamed or moved by another program mid-run is reported as exactly that and the run carries on.
- **Android runs the same album pipeline as the desktop app.** The two copies had drifted; it is now one module used by both. The phone gains the desktop's handling of greyed-out tracks and podcast episodes, `cover.jpg`, per-track failure reasons and the clearer log lines, and says "wasn't downloaded" instead of "all tracks downloaded" when an album was skipped.
- A download rejected for any reason other than length (an empty file, a bad header) is no longer reported as "wrong length".
- Under the hood: dependencies are pinned (`requirements.txt`, `requirements-dev.txt`, and yt-dlp/ytmusicapi in the Android build); a weekly job tries the newest yt-dlp and ytmusicapi against a real download, conversion and validation, so a YouTube-side change is noticed before a release; the album pipeline has its own 25 tests that need no display, plus format, error and packaging tests (285 in all); `finish_release.ps1` attaches the APK and syncs the changelog.

## v1.0.71
- **Albums whose declared track count is higher than what YouTube Music actually lists no longer stay incomplete forever.** Eagles' Legacy declares 116 tracks but lists 113 (and BULLY declares 18 but lists 17), so a complete folder was reported as short on every scan. Scan Library now compares your folder with the tracks the album really lists. Very large albums (200+ tracks) are still compared with the declared count.

## v1.0.70
- **Every album now logs its result.** After an album is processed the log says how many of its tracks are on disk and which tracks YouTube Music lists with no video (greyed out), instead of staying silent when an album is already complete. Use it to see why an album is a track or two short.

## v1.0.69
- **Albums that are one or a few tracks short no longer stay on the list forever.** YouTube Music lists some tracks with no video at all (greyed out), and the downloader skipped them without a word, so the album stayed incomplete on every scan (for example Metallica's Load and ReLoad box sets, The Complete Stevie Wonder, Elton John's Duets). The log now says `⏭ '<track>' has no playable video on YouTube Music (greyed out) — nothing to download.`, and an album missing only such tracks counts as complete from the next scan after you download it once.

- **An album filed under a different artist is no longer reported as missing under the first one.** Downloads such as Biggie's "Unsolved" (credited to Biggie and 2Pac, filed under 2Pac) were listed as missing in the Notorious B.I.G folders on every scan, because the scan only looked inside each artist's own folder. The app now remembers where each album was downloaded; download an affected album once more (it is skipped as complete) and the scan finds it.

- **Two library folders matched to the same artist are flagged.** If two folders use the same saved YouTube Music artist (for example Bruce Springsteen's E Street Band and Sessions Band folders, which then list the same releases), the scan log now warns and names the file to edit to fix the wrong one.

## v1.0.68
- **Scan Library says why an album is listed as incomplete.** Under each artist it now logs, per album, how many tracks you have against YouTube Music's count, which folder it matched, and how many tracks are known-unavailable (up to 12 albums per artist). Use it to see why an artist with only a few missing tracks never clears.

## v1.0.67
- **A track with no video of the right length is no longer reported on every run.** When the only video that exists is a different length than the track (for example P!NK "There You Go" on Greatest Hits, listed at 3:30 but only available as a 3:51 music video) and no other version can be found, it used to fail on every batch. After two runs with the same result it is now skipped like other unavailable tracks, albums missing only such tracks count as complete, and it appears in 🚫 Skipped Tracks as "only available at the wrong length" where you can retry it. Changing your cookies does not release it.
- **A library folder with no findable artist is now matched through its own albums.** YouTube Music's search returns nothing at all for a name made only of symbols such as `¥$` (Kanye West / Ty Dolla $ign), so the folder was reported as "no similar artist". When the artist search finds nothing, the app now searches for up to three of the albums in the folder and uses the artist credited on the result whose name matches the folder (the artist's own page, or failing that the albums found for them, are then used for the scan).

## v1.0.66
- **Artists whose name is only symbols are found.** The Kanye West / Ty Dolla $ign duo `¥$` was reported as "no similar artist on YouTube Music" because every character of its name counts as punctuation, which the matching threw away. Artist names with no letters or digits are now compared by their symbols.
- **The log says why no right version was found.** When a wrong-length track can't be fixed, a `🔎` line lists what was tried: whether a counterpart video was listed, whether the search matched, and the length of each candidate that was downloaded and rejected.
- **The log says what the search returned** when a library folder has no matching artist.

## v1.0.65
- **Tracks skipped because of bad cookies are released automatically.** A track marked "blocked even with your cookies" is a verdict about those cookies, not about the track. The app now remembers which cookies each verdict was made with; when your cookies change (a new export, or after you import a file with 🍪 Provide Cookies) every such track is tried again, with a log line saying how many. Tracks that were removed or region-blocked stay skipped. Verdicts recorded by older versions count as stale, so the first run after updating retries them all once.
- **New "Retry only cookie-blocked tracks" button** in 🚫 Skipped Tracks, for doing it by hand without clearing the removed/region-blocked ones.
- **Removed or region-blocked tracks also look in the current region.** Availability can differ per release, so the same recording on another album may be playable here. Matching is as strict as before (same title, version, artist and length).
- **Artists whose page can't be read are found by search.** Jon Bon Jovi (and similar artists served as plain channels) failed with a `twoColumnBrowseResultsRenderer` error in Scan Library; their albums are now found by searching the artist's name. Other errors, such as rate limits, are still reported as before.
- **Fewer double downloads.** For tracks whose video isn't the plain audio track (music videos and other uploads), the app checks the video's length before downloading and goes straight to the right version, instead of downloading the wrong one first. The retry log line now shows the video type, so the next log shows which tracks needed it.

## v1.0.64
- **"Please sign in" is now recognised as a sign-in problem.** It used to be retried three times and reported as a generic failure; it now fails fast, is remembered like other blocked tracks, and counts toward the new end-of-batch hint (also on Android).
- **Wrong-length downloads get a second chance.** When a download comes back a different length than the track (typically the music-video cut or another version), the app now looks for the audio-only counterpart and a matching recording in the catalogs, and uses one only if it passes the same length check. A track with no right version is still rejected, and nothing wrong is saved.
- **Fixed `cover.jpg` write errors (and false track failures).** Several tracks of one album wrote the same `cover.jpg.part` at once, giving "Permission denied" / "Invalid argument" on Google Drive, and a cover failure could mark a good track as failed. Cover art is now written once per album, and a cover that can't be written is only a warning.
- **The failed-track summary now says why.** Each failed track in "Batch finished with N failed track(s)" carries its reason (needs an age-verified account, wrong length, no longer available, and so on). If any tracks were age-restricted or sign-in only, the log ends with how to fix the account and cookies.

## v1.0.63
- **Fixed good files being thrown away as "the wrong size" on Google Drive.** Cloud-synced virtual drives (Google Drive for desktop) can report a stale, smaller size for a moment after a write, so some perfectly good copies were rejected and deleted (and retried, and failed again) depending on timing. The copy is now flushed to disk and a size mismatch is re-checked for up to 20 seconds before it counts; a file that really is short is still rejected, and the message now says how many bytes arrived.
- **Scan Library now asks where to download.** Downloads go to the saved Download Folder, not to the folder you scanned, so scanning one library while a stale setting pointed at another quietly filled the wrong place. If the scanned folder differs, you are asked whether to use it as the Download Folder.

## v1.0.62
- **The Windows build now bundles yt-dlp's YouTube solver components** (`yt-dlp[default]`, including `yt-dlp-ejs`), which formats on some videos depend on. Includes everything from v1.0.61.

## v1.0.61
- **A library drive that rejects writes now stops the run.** If 5 files in a row can't be written to the library folder (a cloud-synced folder such as Google Drive over its upload quota, or a drive that is full, offline or failing), the run stops once with a clear message instead of retrying every remaining track. Nothing corrupt is kept. Run Scan Library again once the drive is fixed or the quota has reset; only the missing tracks are fetched.

## v1.0.60
- **Fixed the Windows installer crashing on start** in the v1.0.58 and v1.0.59 builds (missing modules). Includes everything from v1.0.58.

## v1.0.59
- **Fixed the Windows installer crashing on start** (`No module named 'tkinter.font'`) in the short-lived v1.0.58 build. Includes everything from v1.0.58.

## v1.0.58
- **Blocked tracks no longer stop the run.** Tracks blocked even with your cookies (e.g. explicit tracks the signed-in account can't access) are skipped and reported as before; after 5 in a row you get one warning instead of the run stopping. Tip: make sure the YouTube account behind your cookies is age-verified.

## v1.0.57
- **Fixed albums claiming the wrong folder.** The app accepted any folder whose name *starts with* the album title and took whichever the operating system listed first, so `Red` could claim `Red (Taylor's Version)` even with a real `Red` folder beside it (and the reverse in scans and upgrades). An exact match (also ignoring a trailing year like `(2012)` or old punctuation) now always wins; the "starts with" match is only a fallback and picks the closest name.

## v1.0.56
- **A failed or invalid download can no longer cost you a file.** Every download is checked before it may replace anything: not empty, the right file signature (FLAC/MP3), parses, its length is within a few seconds of the length YouTube Music reports, and (desktop) it decodes end to end with ffmpeg. Files are written to a temporary `.part` name, size-checked and renamed into place, so a failed copy (full disk, Drive hiccup) never leaves a zero-byte or truncated file and never touches an existing one. The old MP3 is deleted only after the new FLAC is validated, fully written and verified at its final name.
- **Zero-byte files never count as "already have it"**, and are deleted automatically (with leftover `.part` files) when an album is processed. Fixes the empty FLACs left behind by the out-of-space errors.
- **Different editions are left alone.** If a folder's numbered files don't match YouTube Music's release by number *and* title (or are too oddly named to match), the album is skipped untouched and reported ("looks like a different edition") instead of having tracks replaced or added. Missing or upgradeable tracks are only fetched when every file on disk matches.
- **Controlled batches.** New settings next to Keep existing files: **Stop after N albums / N GB** (stops cleanly between albums; the rest stay queued) and **Pause after each artist** (press Resume for the next). A run now also stops itself after 5 tracks in a row are blocked even with your cookies.
- **Disc subfolders** named `Digital Media NN`, `Vinyl NN` and `12 Vinyl NN` now count like `CD NN`/`Disc NN`.
- **Bulk "Mark owned" import:** Skipped / Owned → Owned albums → **Import list…** reads a text file, one per line: `Artist - Album` (or `Artist | Album`, or an `MPREb_…` album ID).
- Symbol-only track titles (`$`, `★`) are now matched correctly.

## v1.0.55
- Fixed the "What's New" list shown in the installer: versions 1.0.50–1.0.54 were listed out of order. No app changes.

## v1.0.54
- **"Keep existing files (no MP3→FLAC upgrades)" is now OFF by default** (v1.0.53 shipped it on). With it off, downloading as FLAC upgrades an existing MP3 to FLAC and removes the MP3, as in earlier versions; tick it to leave existing files alone. The setting is unchanged if you already chose one. Mark owned is the way to protect individual albums from refilling or upgrading.

## v1.0.53
- **Owned albums.** New **Mark owned** button on every album row (and **Mark all owned** on a Scan Library artist). An owned album is checked before anything on disk is counted, so it is never downloaded, re-downloaded, refilled or listed by Scan Library — trimmed albums and albums you deleted on purpose stay exactly as you left them. It is keyed by the YouTube Music album ID, and also recognised by artist + title if the same album turns up under another ID (another region's catalog). Reversible: **🚫 Skipped / Owned → Owned albums** lists them with Remove / Clear all. Desktop and Android (Owned button on album rows; Clear owned in the 🚫 Skipped popup).
- **Existing files are no longer upgraded by default.** New option **Keep existing files (no MP3→FLAC upgrades)**, ON by default: a track that already exists in any format is left alone, so downloading as FLAC no longer replaces your MP3s with FLACs and deletes the MP3s (this is what rewrote a hand-trimmed Eminem album). Missing tracks are still filled in. Untick it to get the old upgrade behaviour. Desktop and Android.
- **Multi-disc albums kept in `CD 1` / `Disc 2` subfolders** now count toward an album being complete (previously only files directly in the album folder counted, so such albums looked incomplete and were refilled).

## v1.0.52
- **Tracks blocked even with your cookies now go on the skipped list too.** If a download is refused (age-restricted, private, members-only) while a cookie file or detected browser session is in use, the track counts like a removed one: after two separate runs it is skipped from then on, shown on the 🚫 Skipped Tracks list with its reason. Without cookies nothing is remembered, since a cookie file could fix it. After adding a new cookie file, use Reset all on the Skipped Tracks list to try them again. Desktop and Android.

## v1.0.51
- **Low-disk-space warning.** Before a download starts, the app checks the library drive and, if under 2 GB is free, asks whether to start anyway (a cloud-drive folder can report inaccurate free space, so it is only a warning). The run still stops by itself if a write actually fails.
- **Tracks that keep failing are remembered and skipped.** A track that fails as removed/region-blocked on two separate runs is marked unavailable and skipped from then on, so scans and downloads stop retrying it (rate limits, full disks and network errors are never counted). An album missing only such tracks no longer shows up as incomplete in Scan Library. A track that later downloads fine is forgotten. Reversible: the new **🚫 Skipped Tracks** button lists them, lets you retry one, or **Reset all (retry everything)** to do a complete scan again. Desktop and Android (🚫 Skipped button).

## v1.0.50
- **A full drive now stops the download run instead of failing every remaining track.** When the library drive (or the temp folder) ran out of space, each track retried the write four times, failed, and the run carried on to the next one — a Scan Library run could grind through hundreds of tracks like that before anyone noticed. A "No space left on device" error now stops everything at once with one clear message (💾 Out of disk space), removes the half-written file so it can't pass for a finished track, and leaves the albums in the list so you can download them again after freeing space — only the missing tracks are fetched. Applies to desktop/Linux and Android.

## v1.0.49
- Fixed the Scan Library progress bar jumping back to 50% over and over: loading each artist's track counts was resetting the shared progress bar. The bar now advances steadily with the number of folders scanned.

## v1.0.48
- Fixed the update prompt showing the new version with a doubled "v" ("vv1.0.47").

## v1.0.47
- **Scan Library now offers near-matches for folders it could not match exactly.** When a library folder has no artist with exactly the same name on YouTube Music (a different spelling, "The" prefix, punctuation, a typo), the scan asks before skipping it: a window lists each such folder with the closest artists and their similarity, pre-selecting a candidate only when it is a very close match (80%+) and otherwise defaulting to Skip. Nothing is applied until you press Continue scan. Your answers are remembered (artist_matches.json in the app data folder), so each folder is only asked about once. Folders with nothing similar are listed in the log as before.

## v1.0.46
- **Fixed Scan Library glitching the whole window on big libraries.** A scan that found over a thousand missing releases built a card (thumbnail, checkbox, buttons) for every one at once, which exhausted Windows' graphics handles — the window then painted garbage outside its frame. Results are now one collapsed row per artist ("Artist • N missing or incomplete") with a checkbox and a ▸ button; an artist's albums are only drawn when you expand it, where you can untick individual ones. A ticked artist you never expand is downloaded in full.

## v1.0.45
- **New: 🔍 Scan Library.** Pick your music folder and the app compares every artist folder with that artist's YouTube Music discography, then lists every release that's missing or only partly downloaded (with "you have N" next to the track count), grouped by artist, ready to tick and send through Download Selected Releases. Only exact artist-name matches are scanned — a folder with no exact match is skipped and listed in the log rather than guessed at, so one artist's albums can never be downloaded into another's folder. An album that exists but whose track count couldn't be checked (rate limit) is not re-queued, since there's no way to tell if it's complete. Downloads from the scan file under the same artist folder they were found in. Stop works during a scan. Desktop/Linux only for now.

## v1.0.44
- **Tracks removed or blocked in your region are now sourced from other regions.** When YouTube Music says a track is unavailable (or a download comes back "no longer available"), the app searches the United Kingdom, Canada, Australia, Germany, France, Japan, Brazil and Mexico catalogs for the *same recording* released under a different ID, and downloads that instead. The match is deliberately strict — same title, same version (a live/demo/remix/acoustic cut never stands in for the studio track and vice versa), a credited artist in common, and a length within 3 seconds — because a wrong substitute silently putting the wrong audio in your library is worse than a clearly reported missing track. The file is still named and tagged with the original track's title and album, and each substitution is logged (🌍). If a long run of lookups finds nothing, the app stops searching other regions for the rest of the session. Tracks already on disk are no longer reported as failures just because YouTube flags them. Only YouTube Music catalogs are searched — regular YouTube uploads are not used. Applies to desktop/Linux and Android.
- **Fixed View Log needing two clicks the first time.** The log window opened and was immediately buried under the main window (Windows re-activates the main window after the click finishes). It's now an owned window of the main one, which Windows always keeps on top of it. Verified with real clicks, including with the main window maximized.

## v1.0.43
- **Albums hit by a rate limit are no longer lost.** Two separate things made them disappear, so a stopped artist run could never be finished: (1) an album that lost tracks to the limit was still treated as "done" and removed from the release list, and (2) when the artist's releases were loaded again, any release whose track-count lookup failed (also usually the limit) was recorded as "0 tracks" and silently filtered out. Now an album with missing tracks stays in the list with a visible "⚠ N track(s) didn't download" note — download it again and only the missing tracks are fetched — and a failed lookup is retried, then kept in the list with a "?" track count instead of being dropped. If the artist's album list itself can't load because of the limit, it now says so instead of "No releases found."
- Android release builds now actually use their build cache (a release is built on a fresh tag each time, and tag builds could never see each other's caches, so every release rebuilt everything — about 30 minutes instead of 7). A master-branch build keeps a cache warm for them.

## v1.0.42
- **Stopped filing albums under the wrong artist** (e.g. Kanye West's *DONDA 2* ending up in a `DONDA` artist folder, tagged Artist and AlbumArtist "DONDA"). The app trusted the *first* artist YouTube Music credits, and for some releases that's a stand-in entity named after the project (*DONDA 2* is credited `DONDA, Kanye West, Ye`). The artist is now chosen from better evidence, in order: the artist whose page you're downloading from; a credited artist that already has a folder in your library; the first credit that isn't a project-named stand-in. The per-track Artist tag gets the same treatment, while ordinary collaborations still keep their first-credited performer. When the app files something under a different name than the first credit, it says so in the log (🎯). Applies to both the desktop/Linux and Android apps.
- A stand-in folder that already exists in your library (like the `DONDA` one) is deliberately *not* treated as evidence, so it can't attract more albums.

## v1.0.41
A reliability pass over the five highest-impact problems found in a code review.
- **Downloads no longer stall on genuinely removed tracks.** The v1.0.35 "is YouTube rate-limiting me?" check treated every dead track as a possible throttle once six came back unavailable in a row, pausing all downloads for 30 seconds each. For a catalog with hundreds of removed tracks that meant hours. It now pauses and retries once per suspected burst, and a track that's still unavailable after the pause counts as confirmed gone — which also raises the bar for the next pause. A 400-track run of removals now costs about 7 pauses instead of hundreds.
- **Fewer duplicates in partly-downloaded albums.** Tracks were recognised only by the exact filename the current version would produce, so tracks saved by an older version (`Who Believes In Angels_.mp3`) were downloaded again next to themselves whenever the album wasn't 100% complete. They're now matched by track number plus a punctuation-insensitive title, in any supported format, and a lower-quality copy is replaced rather than duplicated. `cover.jpg` is now written by whichever track lands first, not only track 1.
- **Updates are signature-checked.** The auto-updater used to run whatever installer it downloaded. Releases are now signed with a key that stays on the maintainer's machine, and the app refuses to run an installer whose signature doesn't verify (or that has none). Applies from this version onward — copies older than 1.0.41 still update unverified this one time. Also fixed: if an update failed, the "Update failed" dialog never actually appeared (a Python scoping bug swallowed it).
- **Fixed non-Latin album names matching each other.** Folder matching stripped every non-ASCII character, so any two Japanese (or Korean, etc.) album folders under one artist compared as identical.
- **Android:** cookie import now handles the `content://` file locations Android's picker returns, three error messages that were silently dropped now show up, there's a Log button (and a log file) for diagnosing problems on the phone, and "unavailable" bursts are handled like on desktop. Not yet verified on a physical device.
- Under the hood: the logic shared by the desktop and Android apps now lives in one module with 42 automated tests (run on every push), instead of two hand-synced copies — and a test now guards against the Linux package missing a module the app imports, which is what broke the 1.0.31 `.deb`.

## v1.0.40
- Fixed "View Log" opening behind the main window on the first click (looked like it opened and immediately closed) — a freshly created log window was never explicitly raised/focused, only a second click did that, via the "already open" path. Verified directly: now shows in front on the very first click.

## v1.0.39
- Fixed real duplicate downloads: an album already on disk in one format (e.g. MP3, from before the FLAC option existed or a change of format setting) was invisible to the "already have this" check, which only ever looked for the currently-selected format's file extension — so switching format, or just revisiting an old album, silently redownloaded every track and dropped the new copies in the same folder alongside the originals. Every track now checks for an existing copy in any supported format: an equal-or-better existing file is left alone (never downgraded, never duplicated), and downloading in a genuinely higher-quality format now replaces the old lower-quality file instead of sitting next to it. Applies to both the desktop/Linux app and the Android app.
- Android also gained the album-level "already complete, skip" fast path desktop already had — it never existed there before, so a fully-downloaded album still re-fetched its thumbnail and looped every track's existence check instead of recognizing upfront there was nothing to do.

## v1.0.38
- **Android app brought to feature parity with desktop/Linux**: FLAC option, lyrics embedding, region selector, Retag Library + new Retag Artist (with live progress and a Stop button), and manual cookie import via the system file picker. Also picked up the readable-filename fix and the cookiejar-corruption fix from earlier desktop releases, which the Android port had predated and still carried the old versions of.
- All three platforms now remember whichever of Song/Album/Artist you searched with last and reopen with that preselected, instead of always defaulting back to Album.

## v1.0.37
- Fixed a hard, unrecoverable track failure when the destination drive briefly drops out mid-write (confirmed with a real case: a USB hard drive momentarily disconnecting/reconnecting under sustained multi-track write load — Windows itself logged the disk error and recovered within about a second, but the app had already permanently failed every track that happened to be writing at that exact moment, with zero retry). Writing the finished file into the library folder now retries a few times with backoff before giving up, the same courtesy already given to network errors elsewhere in the app — a genuinely dead/still-disconnected drive still fails correctly after retries are exhausted.

## v1.0.36
- Retag Library ran with no visible progress and no way to stop it. It now shows a live count ("Retagging... 120/840 checked, 6 fixed") on the app's regular progress bar, and the Stop button cancels it cleanly.
- New **Retag Artist** button — scopes the same AlbumArtist fix to one artist's folder instead of requiring a full library rescan every time.
- Fixed illegal Windows filename characters (`: * ? " < > | /`) all collapsing to a single `_`, mangling real titles beyond recognition ("Nebraska '82: Expanded Edition" became "Nebraska '82_ Expanded Edition", "Who Believes In Angels?" became "Who Believes In Angels_"). Each character now gets a readable substitute instead (`:` → ` -`, `/`/`\`/`|` → `-`, `"` → `'`, `<`/`>` → `(`/`)`, `?`/`*` removed).
- Fixed a duplicate-download risk that fixing the above would otherwise have caused: folders already on disk under the old, more heavily-mangled naming (e.g. from before this fix, or from any other punctuation quirk) are now matched against the newly-computed name using a punctuation-insensitive comparison, so an existing album is still recognized as already downloaded instead of getting a second copy under its corrected name.

## v1.0.35
- Found the actual cause of the "removed or deleted" mass-failures v1.0.33/v1.0.34 were chasing: it's real YouTube-side rate-limiting, confirmed directly against yt-dlp itself — the exact same block shows up as a generic "Video unavailable" through one internal player client and as an explicit "rate-limited by YouTube for up to an hour" through another, for the same video, at the same time. The app was treating the vaguer message as a confirmed permanent deletion instead of a rate limit. **This release can't undo YouTube's own block** — only waiting (up to an hour, per YouTube's own message) or switching networks does that. What it fixes: a burst of 6+ "unavailable" results in a row with zero successes between them is no longer trusted individually — it's now treated as suspected throttling, backed off, and reported once clearly instead of flooding the failure list with hundreds of individually "removed" tracks that are actually just fine.

## v1.0.34
- Actually fixed the "removed or deleted" false-failure bug from v1.0.33 — that fix's own recheck was the thing silently failing. It ran concurrently with several other tracks' real downloads sharing the same connection pool, so under real load the recheck request itself kept timing out, and a failed recheck was being treated the same as a confirmed-still-unavailable one — quietly recreating the exact mass-failure bug it was supposed to fix (confirmed: a real 400+ track re-run produced zero recheck-success AND zero recheck-error log lines, meaning every single recheck was erroring out invisibly). A recheck that can't complete is no longer treated as evidence of anything — it now falls through to attempting the real download, where a genuinely unavailable track still gets caught and reported correctly by the app's existing download-failure classification.

## v1.0.33
- Fixed real songs getting reported as "removed or deleted" when they weren't. YouTube Music's album-listing API occasionally marks a track unavailable even though it plays fine (confirmed: a ~0.3% false-positive rate even under normal conditions), and that rate can spike much higher during a transient bad response — a real report showed an artist's entire 400+ track discography, including massive hits like "Rocket Man" and "Tiny Dancer," all flagged unavailable in one run, then working again on a fresh request seconds later. Every "unavailable" track now gets one cheap, independent recheck before being reported as gone — a track that's actually fine proceeds to download instead of failing; a track that's genuinely removed still fails the same as before.

## v1.0.32
- Actually fixed the "does not look like a Netscape format cookies file" corruption bug from v1.0.29 — that fix only protected successful downloads. On a track that failed (rate-limited, unavailable, network error — most of what happens during a big batch), the protection got skipped entirely, leaving every failed track free to corrupt the cookies file for everyone else running at the same time. This showed up as a real user report: downloading an artist's whole catalog produced hundreds of false "no longer available" failures, because cookies broke partway through and the rest of the run went out anonymously into YouTube's rate limiting. Verified directly: reproduced the corruption with pure failures under the old code (49 errors), reproduced zero errors under the same conditions with the fix.

## v1.0.31
- Fixed the Linux `.deb` installing but then crashing immediately on launch (`ModuleNotFoundError: No module named 'version'`). The package builder never included `version.py`, even though the app imports it directly — it was left out because the file list that builds the package and the file list that computes checksums were two separate, hand-maintained copies that had drifted apart. Merged into one list so this can't happen again.

## v1.0.30
- Fixed the Linux `.deb` failing to install entirely ("unable to create '/opt/ultramusic/ultramusic_gui.py.dpkg-new': No such file or directory"). The package builder never wrote explicit directory records into the archive, only file records — some dpkg configurations don't reliably auto-create missing parent directories from that alone. The archive now includes proper directory entries for every folder it installs into, matching what `dpkg-deb` itself produces.

## v1.0.29
- Fixed cookies randomly breaking mid-download on large batches ("does not look like a Netscape format cookies file"). yt-dlp rewrites the whole cookies file on every single track it finishes, and with 4 tracks downloading in parallel all sharing that one file, one track's write could land while another was mid-read, corrupting it. This could silently drop your signed-in session partway through a big run, making otherwise-available tracks fail. Downloads no longer trigger that rewrite — cookies still load and work exactly the same, just without the race.

## v1.0.28
- Actually fixed the "Change Folder" truncation from v1.0.27 — widening the button alone wasn't the real problem. The header row had grown too crowded (five buttons plus the folder pill competing for the same row), so the last-packed element got clipped regardless of its own width. Split the header into two rows — folder path/button on top, action buttons below — so nothing gets squeezed out again as more buttons are added.

## v1.0.27
- Fixed the "Change Folder" button text getting clipped on some systems (font/DPI-scaling dependent) — widened the button.

## v1.0.26
- **Retag Library** — new button in the header that rescans an existing music folder and fixes AlbumArtist on tracks that were downloaded before v1.0.25's tagging fix, without re-downloading anything.
- **FLAC option** — a new Format dropdown lets you download as FLAC instead of MP3 320kbps. Note this re-encodes YouTube's source stream into a lossless container; it avoids MP3's extra lossy transcoding step but doesn't exceed the source's actual quality.
- **Lyrics embedding** — new "Embed lyrics" checkbox (on by default) fetches and embeds plain lyrics into each downloaded track via lrclib.net, best-effort — a missing lyrics match never fails or slows down the download.

## v1.0.25
- Fixed AlbumArtist tagging on soundtracks/compilations with guest performers — a track by a guest artist (e.g. Kenny G on a Whitney Houston soundtrack) was getting tagged with AlbumArtist = the guest, not the album's actual credited artist. This fragmented the album into separate folders/artists in Plex and similar library software. AlbumArtist is now always the album's credited artist across every track, while Artist still correctly reflects the individual track's performer.

## v1.0.24
- Fixed the "Provide Cookies" import silently accepting the wrong file. It now checks the file is actually a valid Netscape-format cookies.txt before saving it, and tells you right away if it isn't — instead of the file being accepted and downloads failing later with a confusing "does not look like a Netscape format cookies file" error.

## v1.0.23
- Fixed "Requested format is not available" failures on some tracks — YouTube requires a JavaScript runtime to properly decode certain videos' audio streams, which the downloader wasn't using even when one (like Node.js) was already installed on your system.

## v1.0.22
- Replaced the cookie-export popup (which kept freezing the app on Windows across several attempts to fix it) with a plain "🍪 Provide Cookies" button in the header — click it anytime. If you don't have an exported cookies file yet, it walks you to the browser extension that creates one; once you do, it lets you select it directly. Same outcome as the old popup, none of the freeze risk.

## v1.0.21
- Fixed a real hard freeze in the cookie-export popup (confirmed: even "Close window" from the taskbar had no effect) caused by a Windows-specific quirk in the visibility fix from 1.0.20. Removed the risky call; the popup still comes to the front, just via a safer method.

## v1.0.20
- The cookie-export popup can no longer hang the app under any circumstance — it now gives up automatically after 5 minutes with no response, and clicking Stop closes it immediately. Also made the popup harder to miss (it was likely opening behind other windows, which looked exactly like a freeze).

## v1.0.19
- Fixed the new cookie-prompt popup being able to hang the app entirely if it failed to open correctly.

## v1.0.18
- When cookies are needed but can't be auto-extracted, the app now pauses and shows a popup with a button to get the cookie-export extension and select your exported file directly — instead of just failing and burying the reason in the log.

## v1.0.17
- Fixed misleading advice when Chrome/Edge cookies can't be auto-extracted due to their newer built-in encryption (a security feature those browsers added — closing them doesn't help, unlike the other cookie issue fixed in 1.0.14). The app now says so clearly and suggests Firefox or a manual cookie export instead.

## v1.0.16
- Fixed the installer pointing people at a changelog they couldn't access. What's new is now shown directly in the installer itself, and the full changelog is public here.

## v1.0.15
- Fixed a "Failed to load Python DLL" crash some people hit on launch — switched the Windows build to a more reliable packaging mode that doesn't re-extract files on every startup.

## v1.0.14
- Fixed the automatic YouTube cookie bypass for age-restricted videos — it wasn't working for most people because Chrome/Edge lock their cookie file while running. The app now retries automatically and gives clearer guidance if it still can't get cookies.

## v1.0.13
- **Auto-update** — the app checks for new versions on its own and can install them for you (Windows).
- **Import from a text file** — turn an exported playlist (Spotify, Amazon Music, etc.) into downloads.
- **Region selector** — search other countries' YouTube Music catalogs (e.g. Japan, for anime music not on the US catalog).
- Installer now cleanly removes the old version before installing a new one.
- Fixed the results list looking "stuck" after a search with fewer results than before.

## v1.0.12
- Albums can now be expanded to select individual tracks — same feature now works from a direct album search, not just an artist's full discography.

## v1.0.11
- Your download folder, cookies, and log now survive reinstalls/upgrades (moved to a proper per-user settings location instead of wherever the app happened to be launched from).

## v1.0.10
- Fixed very large albums/box sets (500+ tracks) being silently capped at ~200 tracks.

## v1.0.9
- ffmpeg setup made much simpler — just drop `ffmpeg.exe` next to the app instead of messing with Windows PATH/winget.

## v1.0.8
- ffmpeg detection no longer depends on Windows PATH working correctly — checks common install locations directly.

## v1.0.7
- Deleted/removed YouTube videos now fail instantly instead of wasting time retrying something that can never succeed.

## v1.0.6
- Distinguishes real download failures from tracks that were never actually music (bonus videos, podcast episodes, etc. mixed into an album listing).

## v1.0.5
- Album search results are now expandable to select individual tracks (previously only worked from an artist's discography view).

## v1.0.4
- Age-restricted videos no longer get wrongly treated as "rate limited" (was wasting ~48 seconds per track).
- Automatic cookie sourcing from a logged-in browser, so age-restricted/private videos mostly just work.
- Failures now show up clearly in the app (a red "⚠ N Failed" badge), not just buried in a log file.
- New: expand an artist's albums to select/deselect individual tracks before downloading.

## v1.0.3
- Fixed downloads failing on very long track/album names (Windows path length limit).
- Fixed ffmpeg sometimes not being found even when correctly installed.

## v1.0.2
- Fixed a bug where one bad album in a batch download could silently stop the whole batch.

## v1.0.1
- Clearer guidance when ffmpeg isn't installed yet.

## v1.0.0
- First public release: search and download albums/songs from YouTube Music with tags and cover art, batch-download an artist's discography, pause/resume/stop, and a redesigned interface.
