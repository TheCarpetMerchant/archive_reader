## Changelog

### 1.7.3
- Sort To Read by last read
- Margins can be set much bigger
- Show your current chapter in bold in the side menu
- Link to download more TTS voices
- Bunch of fixes (Bookmarks, offline for new chapters, needing to hit search twice...)
- Removed the last dependency on Google services.


### 1.7.2
- Comments history (from the history page, same as kudos history)
- Fix To Read works metadata not updating on its own
- Fix a whole bunch of small things


### 1.7.1
- Fix an issue where huge works could not download chapter-by-chapter


### 1.7.0
- History upgrade ! Now saved locally _**with content**_. Every work you open is available offline. The first app-open may take a while as offline data is reorganized.
- Works get downloaded as soon as you add them to To Read ; no need to open them anymore
- Kudos history
- Import/export works with their chapters
- Fix page nav
- Website status displayed as per otwstatus.org
- Updates can now see restricted works
- Filters on Saved Searches
- Fix the text wrapping around islands
- Some TTS fixes

Sorry this took this long to come out, I just kept adding stuff and reworked the offline features in light of the earlier apocalypse. This also includes a surprise for January :)
Don't hesitate to send an email if something looks broken, there's a lot of technical changes.


### 1.6.20
- Cloud backups for Premium users
- Allow use of a Magic link to log in
- Fix multiselect, other bugfixes


### 1.6.19
- This release migrates Premium accounts away from Google's infrastructure towards a self-hostable and open source alternative. If it fails for your account, simply creating a new one with the same email address will recover your subscription.
- Export lists of works to Excel
- Check on disk space to help prevent issues
- Other bugfixes


### 1.6.18
- Bookmark series
- Made pop-up messages less cluttery, you now swipe down to get rid of them
- Added a sample text in reader theme editing page
- Handle redirect to the "Change password" page upon login correctly
- Fix searching in text issues
- Fix popup for search saving not showing up in certain cases
- Fix performance issues on some weird works


### 1.6.17
- Translations using the Owl-Alpha model on OpenRouter (it's free). You can find instructions in the app in the options list at the bottom-right when reading -> Translate
- Option to exclude AI-generated works from searches (based on the canonical tags 'AI-Generated Text' and 'Created Using Generative AI')
- You can set a name on saved searches
- Improved app update screen to show the changelog
- Fix login
- Fix OS navigation bar not having the right background color it was ugly


### 1.6.16
- Fix for when Cloudflare is up
- Added tags to collections & collection searches


### 1.6.15
- Fix collections search
- Fix manual update link
- Fix default Roboto font not having the correct sizes
- Verify NSFW status correctly when opening a work


### 1.6.14
- Remove more Google dependencies
- Fix the back button appearing on every tab of the home page
- Fix white flickering when navigating using the side-menu on newer android versions
- Replace snackbars with low popups
- Make link opening from other apps work if the user enables it from app settings
- Fix bottom popups covered by navigation bar
- Reduced apk size by not shipping 2000 font descriptors lol

### 1.6.13
- Fix issue where certain devices would have the bottom options bar hidden by the navigation bar while reading
- Next updates will now be available straight through the app !
- Remove some old Google tracking stuff


### 1.6.12
- Add "Replace with" function (to replace y/n)
- Fix automatic updates issue introduced in 1.6.11


### 1.6.11
- Add your own custom fonts
- Show/Hide works that are already in your To Read list
- Show chapters read in green
- Add word count to bookmark search
- Fix 20 subscriptions max message repeatedly coming up
- Fix top bar color in reader
- Fix TTS notification + react to interruptions


### 1.6.10
- Fix Mark for Later
- Add parsing for double font style tags similar to the default workskin


### 1.6.9
- Fix some freezes


### 1.6.8
- Fix empty chapter titles
- Kudos-to-hits ratio filter
- Fix some freezes when losing connection


### 1.6.6
- Fix wrongful requests leading to error 200


### 1.6.4
- Allow for pagination of a series' works
- Bugfixes for searches


### 1.6.3
- Fix Updates
- Sort alphabetically option in tags list


### 1.6.1
- Allow different subscription durations so you can pay less for longer durations
- Fix Explicit works >300k words not opening
- Fix premium signing in which closed too soon


### 1.6.0
- Fix the Updates
- Allow manually triggering the updates
- By popular demand, this switches to having a few ads instead of a time limit
- Other bugfixes.
