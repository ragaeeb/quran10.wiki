#summary The change log for the app.

v4.5.0.0:
 * Restart the dismiss timer every time an action is pressed in the mushaf page #488
 * Hide the left right arrows in the mushaf page after some time #487
 * Remove Google Assistance #483
 * Use new SimilarReference API to decorate similar ayat #482
 * Implement smart searching #467
 * Implement translators for quotes #476
 * Capture ayat links from within the same process #474
 * Remove non-Quran related views and flows #466
 * Embed the translations in the app #465
 * Clean out data folder for old translations and tafsir #481
 * Escape all HTML characters before showing quote #461
 * Use new showConfirmDialog API #460
 * Additional tafsir tracking #79
 * Additional non-textual tafsir tracking #144
 * Open Range action does not work as expected in Juz mode #321
 * When using Compare in Juz mode the page should scroll to the appropriate index #326
 * Use authentic Spanish translation #446
 * Implement mushaf pages mirror #459
 * Allow adding bookmarks to page number as well #480
 * Use a single instance of ComponentDefinition instead of multiple ones to save memory #430
 * Support page-by-page downloads of recitation #5
 * Missing verse in surah 3 between verse 191 and 192 #434
 * Externalize host URLs into bar-descriptor #486
 * Play Bismillah before start of each surah #171
 * Implement tajweed recitation feature #456
 * Implement searching with arabic tashkeel #484
 * Implement latest tutorials API #478
 * Implement articles tab #477
 * If shared folder access is not available use app private directory #457
 * Externalize ayat image downloading #475
 * Add hindi localization support #489
 * Embed tafsir in the app #469

v4.3.0.0:
 * Replace Translation dropdown icons with flags #215
 * Restore Russian translations #439
 * Update Urdu translation #440
 * Restore German translation #441
 * Restore Hausa translations #442
 * Restore Bengali translation #444
 * Implement Bosnian translation #445
 * Implement Albanian translation #447
 * Implement Uyghur translation #448
 * Implement backwards compatibility for 10.2.1 #450
 * German localization #451
 * Thai localization #452
 * App always reports newer translations are available #453
 * Clear Cache should remove all other translations and tafsir in the data folder #454

v4.1.0.0:
 * Check for newer tafsir updates if an article is not found #436
 * Implement profile sharing #437
 * Implement tafsir sharing #438

v4.0.1.1:
 * Display the companions on the map with a different icon #432
 * The kunya should be displayed before the name #428
 * Remove Salah al Budair #429

v4.0.1.0:
 * https://github.com/canadainc/quran10/issues?q=milestone%3A%22Quran10+v4.0.1.0%22+is%3Aclosed
 * Review dialog kept popping up over and over #423
 * Sunnah10 and Salat10 deferred checks are failing #424
 * Tafsir Ibn Kathir is not being ordered properly #425
 * When doing the salutation suffix we should check if the is_companion is 1 instead of its existence #426
 * Allow controlling whether extra spacing between arabic letters show up or not #427

v4.0.0.6:
 * [[full list]](https://github.com/canadainc/quran10/issues?q=milestone%3A%22Quran10+v4.0.0.6%22+is%3Aclosed)
 * Add support for bookmarking last read position #1
 * Reduce database file size by making translations lazily downloadable #2
 * Add support for tafsir bookmarking #8
 * Add additional invocation targets #11
 * Arabic localization #13
 * Implement juz picker #48
 * Integrate with Canada Inc Library #49
 * Break up tafsir into another database #52
 * Improve search #54
 * UI polish #55
 * Performance and unit-testing #60
 * Integrate Tafsir Saadi Arabic #63
 * Integrate Tafsir Ibn Katheer Arabic #64
 * Add similarities #78
 * Update mushaf assets #80
 * Implement google suggestions in search #85
 * Implement now playing data #91
 * Implement custom dialog for permission failures #107
 * Add Transfers tab #112
 * Feature Request: implement next and previous chapters actions #124
 * Warn user when the device is offline #131
 * Implement version checker #140
 * Implement surah picker card #142
 * Tafsir header text is showing outside of boundaries #147
 * Split out reciters into database #152
 * Time values are falling into active text #153
 * Support Select Range for multiple surahs #157
 * If user tries playing another ayat from context menu while an ayat is already playing both of them are showing the orange playing state #160
 * Mushaf View Q30 #161
 * Missing reciters #162
 * Double highlight when tapping memorize while already playing #163
 * Supplications are not ordered by verse number #164
 * Basmalah is not using appropriate font #166
 * Make Tafsir pages use a TextArea instead of Label #168
 * 110:3 is not showing arabic #169
 * Support ayat images #170
 * Difficult to differentiate between fathah and dlammah In ha letter #172
 * Pages are missing in Mushaf #175
 * Implement quotes table #181
 * Enable bulk mushaf downloading option #186
 * Implement dynamic bookmark #187
 * Improve app startup time #188
 * Search results do not show up in the order of the Surahs #192
 * Support playing Qu'ran from beginning to the end #196
 * Implement setting to keep device awake during recitation #201
 * Use me_quran font #208
 * Update Help and Settings icons #209
 * Bookmarks tab is missing title bar #210
 * Change 'Clear Bookmarks' icon #211
 * Change Supplication icon #212
 * Supplications tab is missing title bar #213
 * Change the icon for Hudhaifi, and Husayri reciters #216
 * Add Husary recitation #217
 * Add signature actions #218
 * Detect when the user is offline #220
 * Support ordering by dropdown in main Quran tab #222
 * Implement side-by-side comparison of surahs #223
 * Removing scaling effect on ayat press-and-hold #224
 * Use custom spinner in Search tab #225
 * Use custom spinner in surah page #226
 * Use custom spinner in main chapters picker #227
 * Improve random ayat performance #229
 * Enable touch-sensitive keyboard scrolling on Passport #230
 * Replace (SAW) in english translation with ﷺ symbol #232
 * Show supplication count in main tabbed pane #233
 * Inputting special characters like apostrophes in main surah search page fails the search #235
 * Time formats are being picked up as Quran10 active text #236
 * Show progress bar when mushaf page is downloading #238
 * Keep the surah page title bar sticky so that we can easily navigate to the next surah at all times #240
 * Implement backup and restore functionality #241
 * Add addititional supplications #242
 * When translations are enabled overlay transliteration on tap of arabic text #243
 * Implement notices for removals #244
 * Rename 'bookmarks' to Favourites #245
 * Allow tagging for favourites #246
 * Implement jump to top and jump to bottom in necessary places in the app #247
 * Changing the font size causes flicker in surah page #249
 * Use a spinner in the bookmarks page #250
 * Implement ayat page #251
 * In search results highlight the query match #252
 * Implement surah restriction in search #253
 * Don't request focus on surah picker text field on non-physical keyboard devices #254
 * large amount of white space #255
 * BlackBerry Classic support #256
 * Implement Mushaf stretch mode #257
 * letters are no longer readable #258
 * Implement animations #259
 * Indonesian localization #260
 * French localization #261
 * Spanish localization #263
 * Download mushaf pages to the user's shared directory #265
 * arabic un properly read after updating software BlackBerry 10 serial 10.3.1.1565 #267
 * Implement free space checking before downloading files #268
 * Show biography page #269
 * Add additional regex matching for invocation #270
 * Guard against network failures #271
 * Tapping on header in Supplications page does not open surah page to the right verse #272
 * Feature Request - Support multiple mushaf styles #275
 * Feature Request - Support page jumping in Mushaf #276
 * Recitations are showing up in the Music app #277
 * Refactor code #278
 * Implement automatic tafsir and translation updating #279
 * Use native surah picker for mushaf sheet #280
 * Implement biography page #281
 * Implement locations view #282
 * Clean up data folder #284
 * App is sometimes showing new arabic font instead of the classical one #285
 * Allow pinch gestures in the surah page to directly control the translation size #286
 * Arabic verse is getting cut off #287
 * Don't show the arabic and the translation in the title bar #289
 * Display the duaa in the supplications pane directly #290
 * Implement better tutorials #291
 * Don't show full names for authors #293
 * Can't seem to pan left to right in the mushaf mode #294
 * Move tutorials and flags into their own settings file #296
 * Maher bin Hamad Al-Mueaqly recitations don't work #297
 * Remove Radio pane #298
 * Clean up logging #299
 * Show non-blocking prompts #308
 * When launching another card from an existing one both cards closed once just one of them was dismissed #310
 * Review all strings #312
 * Display playback errors to the user #315
 * Move the navigation buttons into the chapter title bar itself #316
 * Move the follow button to the action bar #317
 * Support P/N keyboard shortcuts to go to the next or previous page in the mushaf mode #331
 * Open the Settings page when the app is launched on a fresh install #332
 * App doesn't automatically try to resume downloads once the device is online again after being offline #339
 * Fetch only last few characters of the body to determine the tafsir type #341
 * Decorate the icons of tafsir in the chapter tafsir page #342
 * Download All should just download all the images one by one #349
 * Don't perform surah name invocation if Translation is set to None #353
 * Don't create scene cover for card launches #355
 * Integrate new video tutorial URI #365
 * Controls listening to persistent change events are sometimes causing reference errors #371
 * Fetch the mushaf settings after lazy initialization #372
 * Destroyed objects are still listening to signals #373
 * Compress images to reduce app size #409
 * Implement search picker #411
 * Add Share framework support #413
 * Russian localization #414
 * Turkish localization #415
 * If user's locale is arabic, then default to None for translation #416
 * Remove the app description from the help page #419
 * Advertise Salat10 & Sunnah10 apps #420

v3.5.2.0:
 * Issue 158	If you switch the translation to anything other than English, tapping on a verse shows a blank tafsir page
 * Issue 159	Revert the backgrounded player feature
 * Issue 160	If user tries playing another ayat from context menu while an ayat is already playing both of them are showing the orange playing state

v3.5.1.0:
 * Issue 146	After Select Range is triggered, the text font on the verses is left white
 * Issue 148	Some Tafsir descriptions are showing up as a "."
 * Issue 149	Search screen text field does not get focus automatically
 * Issue 150	App continues to play recitation for 1-2 seconds if you close the app while it is playing
 * Issue 154	Start the title bar arrow animation asynchronously after a delay
 * Issue 155	If the user had "Imlaei" script selected before the upgrade after upgrading none of the surahs will open
 * Issue 156	Show shadda tutorial

v3.5.0.0:
 * Issue 3	Reduce the number of database connections
 * Issue 12	Add invocation target for qu'ran search
 * Issue 14	Integrate Uthmani calligraphy font for 10.2 OS
 * Issue 15	Setting Repeat Recitation mode does not immediately take effect
 * Issue 17	Add memorization mode
 * Issue 19	Current font leads to missing characters 
 * Issue 25	Update assets
 * Issue 26	Integrate with OS 10.1 TitleBar
 * Issue 42	Surah Al-Baqarah:7 has broken transliteration
 * Issue 44	mushaf page size too big, doesn't adjust to screen size
 * Issue 49	Integrate with Canada Inc Library
 * Issue 50	Validate permissions
 * Issue 55	UI polish
 * Issue 56	Display surah/ayat first in the scene cover
 * Issue 57	[Battery] Update the active frame every 60 seconds when visible
 * Issue 61	Integrate with active text integration
 * Issue 67	Add ability to set a bookmark/shortcut name
 * Issue 70	verses list should scroll to the last position after switching arabic
 * Issue 76	Audio is restarting for Surah Al-Baqarah:255
 * Issue 81	Sureh Al-Fath ayah #5 recitation repeats twice and goes out of sync with highliting
 * Issue 82	Make Active Downloads an InOut overlay
 * Issue 83	Dim mushaf page on touch down
 * Issue 84	Implement BBM Channel link
 * Issue 87	Extend BB10 search
 * Issue 90	Re-organize project structure
 * Issue 93	Splash screen has black streaks on it
 * Issue 94	Compress assets
 * Issue 95	Replace toggle setting pair with checkbox
 * Issue 96	Integrate app with updated Canada Inc library
 * Issue 97	General code cleanup and refactoring
 * Issue 98	Get rid of agreement sheet
 * Issue 99	Remove the Sunnah10 action from the Qu'ran tab
 * Issue 100	Remove the "Link Tafsir to Translation"
 * Issue 101	Implement tafsir in an additional page instead of on long press
 * Issue 102	Show placeholder when lists are empty
 * Issue 103	resume the app from where it was closed ie. last read verse
 * Issue 108	Implement BBM Channel link
 * Issue 109	Include info about why we only show certain translations
 * Issue 110	If the user selects a range to be played then download only that range
 * Issue 111	Do all I/O work in a different thread
 * Issue 114	Implement pinch to zoom
 * Issue 115	Remove the Top/Bottom actions on physical keyboard devices
 * Issue 117	Group supplications by chapter number
 * Issue 118	Add icons for all toasts
 * Issue 119	Clean up reciters
 * Issue 120	Remove Imlaei script
 * Issue 121	Settings and Help pages should use native look & feel
 * Issue 122	Get rid of scroll animation during invocation
 * Issue 123	Implement Al Furqan arabic notice
 * Issue 125	Implement Canada Inc log collection feature
 * Issue 127	Implement accordion fade animation on peek for the Qu'ran tab
 * Issue 129	Show alphanumeric keyboard in the chapter Quran tab text field
 * Issue 130	Implement zoom animations for image loading
 * Issue 131	Warn user when the device is offline
 * Issue 132	Mushaf pages are choppy when scrolling
 * Issue 133	Feature Request: Implement prev/next navigation to navigate between surahs
 * Issue 134	Implement keyboard shortcuts
 * Issue 135	Scale verse when user touches down on it
 * Issue 136	Animate a bookmark when it is being deleted
 * Issue 137	Add clear bookmarks action
 * Issue 138	Implement toast tutorials
 * Issue 139	Update help page
 * Issue 142	Implement surah picker card
 * Issue 143	Certain characters cause the search to fail
 * Issue 145	Prompt user to see video tutorial
 * Issue 151	Basmalah gets truncated if font size is too large

v2.9.0.7:
 * Issue 20:	Add a setting to always show tafsir regardless of the translation they are using.
 * Issue 41: Broken transliteration regression fix.

v2.9.0.5:
 * Issue 4: Add activation highlight.
 * Issue 6: Add Qu'ran supplications tab.
 * Issue 18: Add BB10 homescreen bookmark support.
 * Issue 24: Can't use filter by typing in surah # only.
 * Issue 27: Make bug report a part of the app itself in a WebView instead of launching browser.
 * Issue 37: Add radio tab.
 * Issue 38: Uthmani script still has the basamalahs included
 * Additional tafsir.
 * Issue 39: Some ayat seem get truncated in smaller screen devices.
 * Issue 40: App would not work on 10.0 OS due to broken backwards compatibility.

v2.5.0.1:
 * Add support for invocation as a card and as an app to open specific surahs, verses, and Ibn Katheer Tafsir.
 * Bug-fix: Remove highlight on active in Tafsir ibn katheer.
 * Add agreement information to let users know about fonts.
 * Add bug-report icon.
 * Minor padding and alignment fixes.
 * General software refactoring.
 * Add downloads remaining progress bar for recitation downloads instead of annoying popup toasts.
 * Support added for both Uthmani as well as Simple arabic.
 * Update help page.
 * Add more tutorials.
 * Additional tafsir for verses as well as surahs.
 * Added mushaf browsing.
 * New feature: Allow jumping to specific ayat/chapters by putting in the numeric input into the text field.
 * Recitations now works for range, play from here, and play all.
 * Used tabbed pane view instead.
 * Allow multiple bookmarks and show bookmarks count.
 * Support for variable font sizes for both primary and translation text.
 * Performance: Playlist generation and download algorithm is more efficient and involves less lookups.
 * Abort the download requests when application exits.
 * Don't show Basmalah for Surah Tawbah as well as Surah Al-Fatiha.
 * Play from here feature added.
 * Only show english tafsirs if the translation language is English.
 * Fix silent errors where blank chapterID lookup was being done.
 * New feature: Highlight the verses which have tafsirs available.
 * Update bookmark asset.
 * Fixed bug where search with arabic-only would not work.
 * Move Tafsir Ibn Katheer into its own page.
 * Use the dual channel player for improved playback performance and to reduce awkward pauses.
 * Scene cover is now lazily created and destroyed to improve battery by not waking up device when scene cover is not in view.
 * Pause/resume feature added during playback.
 * Battery saving algorithm added to prevent unnecessary screen updates while the app is minimized or asleep.
 * Remove animations setting.


v2.0.5.0:
 * Using a revised Uthmani script for arabic text.
 * Made original text font larger as requested by users.
 * App now runs in background so playback is not interrupted.
 * Added Qu'ran interpretation resource.

v2.0.0.0:
 * Begin playback as soon as downloads are complete.
 * Performance improvements: Load all images asynchronously, reduce asset size. Also load media player lazily.
 * Initial search field gets focus by default on keypress for physical keyboard devices.
 * Initial search field now has animation.
 * Ibn Katheer Tafsir support along with control over how much screen size it occupies.
 * App design improvements.
 * New icon added for app.
 * Live tile cover now updates to show a random ayat of the Qu'ran every minute.
 * New assets and icons.
 * Added "follow recitation" feature.
 * Bug-fix: If download location cannot be accessed, show an error message describing to the user how to fix it.
 * Fix layout stretching issue on search fields.
 * Transliteration support is now back with underlining!
 * Rearranged the app settings controls to make more sense.
 * Background gradient image cropped to improve readability.

v1.5.1.0:
 * Major bug-fix: Arabic was actually not Qu'ran but was actually Tafsir by King Fahad complex. Arabic is now from the original book.

v1.5.0.3:
 * Broken link fix for two of the reciters not being able to download properly.
 * Major performance improvements, surah loading and lookups is now very fast.
 * New translations added: Russian, Spanish, German, Chinese.
 * Unverified translations (Somali) removed.
 * Replaced English with just the most authentic translation: Muhsin Khan.
 * Added audio playback and verse by verse recitation and lazy downloading (so initial download is not really big).
 * Added search surah feature.
 * Added search within Qu'ran feature.
 * Added better integration to BB10 by adding Share feature.
 * Replaced arabic text with most authentic one King Fahad Complex.
 * Remove transliteration for this release (there are plans to bring it back in a future release when BlackBerry provides API to show underlines in HTML text).

v1.0.0.1 (Initial release):
 * All surahs: their english & arabic names as well as the surah #.
 * Original arabic translation
 * English transliteration.
 * Translations: Bengali, English Pickthall, English Shakir, French, Indonesian Bahasa, Malaysian, Somali Al Barwani, Thai, Turkish Ali Bulac, Urdu Ahmed Ali)
 * Settings toggle to turn off animations.
 * Single Copy and multi Copy actions.
 * Standard set of green theme assets.
 * Active cell highlights upon selection and activation.
 * Basic help page.
 * Top/bottom jump actions.
 * Activity indicator when loading.
 * GroupDataModel to show headers.
 * Single bookmark support.