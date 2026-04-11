# Table of Contents
- [Global Features](#global-features)
  * [Remove the banner](#remove-the-banner)
  * [Remove the Seedbox button](#remove-the-seedbox-button)
  * [Remove the Donations menu item](#remove-the-donations-menu-item)
  * [Blurred background](#blurred-background)
  * [Bypass the vault info page](#bypass-the-vault-info-page)
  * [Shorten the vault & ratio text](#shorten-the-vault--ratio-text)
  * [Bonus point change](#bonus-point-delta)
  * [Force navigation to the top](#force-navigation-to-the-top)
- [Home Features](#home-features)
  * [Tidy Homepage News](#tidy-homepage-news)
  * [Gift/Open All Newest Members](#giftopen-all-newest-members)
- [Search Features](#search-features)
  * [Hide/show snatched](#hideshow-snatched)
  * [Persist snatched toggle](#persist-snatched-toggle)
  * [Plaintext search results](#plaintext-search-results)
  * [Collapse the Search Box](#collapse-the-search-box)
  * [Generate Clickable Tags](#generate-clickable-tags)
  * [Random Book Button](#random-book-button)
- [Request Features](#request-features)
  * [MAM-to-Goodreads buttons](#mam-to-goodreads-buttons)
  * [Hide Hidden Requesters](#hide-hidden-requesters)
  * [Plaintext request results](#plaintext-request-results)
- [Torrent Features](#torrent-features)
  * [MAM-to-Goodreads buttons](#mam-to-goodreads-buttons-1)
  * [Currently Reading](#currently-reading)
  * [Default thank you gift](#default-thank-you-gift)
  * [Protect your ratio](#protect-your-ratio)
  * [Ratio Warn Level 1, 2, & 3](#ratio-warn-level-1-2--3)
  * [Minimum Ratio](#minimum-ratio)
- [Shoutbox Features](#shoutbox-features)
  * [Emphasize users](#emphasize-users)
  * [Emphasis style](#emphasis-style)
  * [Emphasize self](#emphasize-self)
  * [Mute users](#mute-users)
  * [Gift Button](#gift-button)
  * [Quick Shout](#quick-shout)
- [Vault Features](#vault-features)
  * [Simplify the vault](#simplify-the-vault)
- [User Features](#user-features)
  * [Default gift](#default-gift)
  * [Gift history](#gift-history)
- [Forum Features](#forum-features)
  * [Thank button](#thank-button)
- [Other Features](#other-features)
  * [Enable MAM+ alerts](#enable-mam-alerts)
  * [Error log](#error-log)
- [Upload Features](#upload-features)

---

Make sure to click the `Save M+ Settings??` button to save your changes.

![image](https://user-images.githubusercontent.com/46079004/203874755-aa384652-f471-48f7-bc39-702572683284.png)

---

# Feature Overview

## Global Features

These features will run on every page since most of them deal with the information displayed at the top of the website.

![image](https://user-images.githubusercontent.com/46079004/203874777-239e2b67-8e42-4920-8a2c-82d09ecd8bca.png)

### Remove the banner

Remove either the Banner Image or the Home button, because both link to the home page.

Hiding the banner image provides a significant increase in vertical space. If your userscript extension is not caching the script's stylesheet, you may experience a "flash" as the banner loads in and is immediately removed. This does not seem to be present in Chrome using Violentmonkey, but appears in Firefox using Tampermonkey.

Hiding the Home button simply tidies up the main menu.

### Remove the Seedbox button

![image](https://user-images.githubusercontent.com/46079004/203875496-451e3733-938b-4a27-9cd7-c642af390e32.png)

This removes the "Get A Seedbox" button from the main menu.

### Remove the Donations menu item

![image](https://user-images.githubusercontent.com/46079004/203875531-06912045-e055-4610-b08a-04946eff190e.png)

This removes the "Donations" button from the main menu.

### Blurred background

Add a subtle blur behind the banner & menu area using colors from the current banner. This obviously does not work very well if you have chosen to hide the banner.

### Bypass the vault info page

After using the Vault once, you know how to use it. By bypassing the Vault Info page and going directly to the vault, you save yourself an unnecessary click and page load.

### Shorten the vault & ratio text

![image](https://user-images.githubusercontent.com/46079004/203875934-1e6a2ddd-6445-42f2-b531-23906ef33387.png)

By default, the Vault and Ratio are displayed as very long and very accurate numbers because some people have complained about how the numbers "don't change". However, we all know this is because those numbers/ratios can be exponentially huge, so small changes wouldn't otherwise show up.

The Vault text is displayed as `X.XXX million`, which provides plenty of detail to let you know the progress of the Vault.

The Ratio text is reduced from six decimal places to two (`X.XX`), which may be a helpful space-saving measure if you've added extra links to your header area.

### Bonus point delta

![image](https://user-images.githubusercontent.com/46079004/203875986-4f635269-e1e6-43c1-a9d3-b7328a76c56e.png)

Add an indication beside the displayed bonus point amount that shows how many points have been gained/lost since the last page navigation/refresh. The amount of points gained from seeding are not updated frequently by the site so don't expect to see much positive change after just a minute or two. Point loss is updated instantly.

### Force navigation to the top

This forces the navigation menu to remain at the top of the page even when scrolling down.

## Home Features

![image](https://user-images.githubusercontent.com/46079004/203874794-8f179aa0-b462-4c58-98b9-d108bf0b24b1.png)

### Tidy Homepage News

This feature does multiple things to clean up the look of the homepage.
- The homepage clock is removed since a global clock already exists on all pages.
- The "Recent News" text is reduced in size.
- An "❎" button is added to each news item which, when clicked, will dismiss that news item.
- If there are no news items on the page, the "Recent News" text is removed

### Gift/Open All Newest Members

![image](https://user-images.githubusercontent.com/46079004/203876047-2504cd1f-5d1c-4da5-b03d-941396450236.png)

This adds two buttons to the Newest Members section of the homepage and provides visual indication of which users have been gifted. (_Note: The visual indicator ONLY shows who has been gifted using this feature_). 
- **Gift All**: Sends the value of points in the adjacent textbox to all ungifted members in the Newest Members section.
- **Open All Ungifted**: Opens the user pages of ungifted members in the Newest Members section.

![New User Gift page features](https://github.com/user-attachments/assets/ca99933a-d09f-493d-a5a0-c42b5ecf7096)

This feature also adds additional buttons to the New Users page:
- **Select 100 Ungifted**: Selects the top 100 (oldest) ungifted members.
- **Unselect All**: Deselects all checkboxes.
- **Gift Amount Textbox**: A textbox which takes a value between 5–100 (default 100).
- **Gift All Selected**: Takes the value from the Gift Amount and sends a gift to each selected member. This button takes a long time to run as it's throttled to only send 1 gift every 3 seconds, so the page should be left open until it completes. A checkmark is placed beside each member who is gifted this way. Each batch of 100 takes 300 seconds and (as of 2024) there are 500 members displayed on the New User page.
- **Open Ungifted in Tabs**: Opens the user pages of ungifted members. This may open a LOT of tabs.

## Search Features

![image](https://user-images.githubusercontent.com/46079004/203874807-004bbb33-70f4-40ee-b0ca-e2f3ae4a3495.png)

### Hide/show snatched

Create a button on the Search page that allows any previously snatched torrent results to be hidden. This includes *any* result that is currently—or has ever been—downloaded by you. By default, the feature does not hide anything until the button is clicked. The button can be found immediately before the Clear New button.

### Persist snatched toggle

Make the Toggle Snatch feature remember if snatches are being hidden/shown. If snatches are set to Hidden, loading a Search page will result in those results being automatically hidden (and vice versa).

*Note: Pages like "My Uploads" also count as search pages but consist solely of results that count as snatched. Using this feature on those pages will hide everything. This may cause confusion if the toggle is actively and set to Hide Snatched.*

### Plaintext search results

Retrieve all results from the current Search page and formats them into a simple plaintext list separated by a new line (`\n`). The titles and authors are not checked for errors, unlike in the MAM-to-Goodreads feature, they are provided as-is. Two buttons are inserted at the top of the search results.

**Show/Hide Plaintext**: Toggles an expandable text field populated with the plaintext results. This is always closed by default.

**Copy Plaintext**: Directly copies the plaintext results to your clipboard for immediate use. The Plaintext Results panel does not need to be open for this to work, as the results are generated as soon as the Search results arrive.

The Plaintext results are primarily useful for automation, so they follow a specific format.
1. `Title `: Full title of the result.
2. `(Series)`: If any series are provided, they appear wrapped in parentheses.
3. `BY Author AND Author`: The first author is always preceded by `BY`; any following authors are preceded by `AND`.
4. `FT Narrator AND Narrator`: The first narrator is always preceded by `FT`; any following narrators are preceded by `AND`.

### Collapse the Search Box

Shrink the Search box down to just the header bar and make it clickable. Clicking on the header bar will then toggle the search box between expanded and collapsed states. This feature also removes the helpful links that take up a significant portion of space above the search box.

### Generate Clickable Tags

Convert the tags for each book on the Search page from plaintext into a clickable link that searches for that tag. There is some minor logic determining what is a tag and what isn't.
1. Anything contained in square brackets or parenthesis is assumed to be a tag
2. The following characters are assumed to denote tag boundaries: `, ; > |`
3. If a string of text is longer than 30 characters after breaking at the above boundaries, it is assumed to *not* be a tag
4. If there are no valid tags that can be generated from the tag field, the original text is not hidden

### Random Book Button

Add a button to the Search box that, when clicked, will open a random upload page in a new tab. This button uses the currently selected category in the Category dropdown to limit the randomly opened page to that category.

*Note: This does not limit results to the "Default Search" settings.*

## Request Features

![image](https://user-images.githubusercontent.com/46079004/203874880-220f70ae-0f25-4efa-9b5d-a7a1dd02bd4d.png)

### MAM-to-Goodreads buttons
See [MAM-to-Goodreads](#mam-to-goodreads-buttons-1) in Torrent Features

### Hide Hidden Requesters

Visually removes any search results on the Request page that were made by users who have their username set to "Hidden". A button is inserted near the Search button that will allow you to temporarily toggle whether hidden requesters are being hidden.

### Plaintext request results

Retrieve all results from the current Request page and formats them into a simple plaintext list separated by a new line (`\n`). The titles and authors are not checked for errors, unlike in the MAM-to-Goodreads feature, they are provided as-is. Additionally, the results ignore the MAM+ Hide Hidden Requester feature and do not distinguish between audiobooks & e-books; limit the scope of your search to filter the results. Two buttons are inserted at the top of the Request results.

**Show/Hide Plaintext**: Toggles an expandable text field populated with the plaintext results. This is always closed by default.

**Copy Plaintext**: Directly copies the plaintext results to your clipboard for immediate use. The Plaintext Results panel does not need to be open for this to work, as the results are generated as soon as the Request results arrive.

The Plaintext results are primarily useful for automation, so they follow a specific format.
1. `Title `: Full title of the result.
2. `(Series)`: If any series are provided, they appear wrapped in parentheses.
3. `BY Author AND Author`: The first author is always preceded by `BY`; any following authors are preceded by `AND`.
4. `FT Narrator AND Narrator`: The first narrator is always preceded by `FT`; any following narrators are preceded by `AND`.

## Torrent Features

![image](https://user-images.githubusercontent.com/46079004/203874894-7202ffcd-37aa-4eef-a20b-516eb71f8dc4.png)

### MAM-to-Goodreads buttons

There are now buttons for MAM-to-Goodreads, MAM-to-StoryGraph, and MAM-to-Audible, all with similar usage.

This is the feature that started it all. Up to four extra buttons will be added to the Torrent details page, each one linking to a custom Goodreads search. The searches are not 100% accurate, as they depend on the information available on the page being both accurate and formatted correctly, but some amount of logic exists to fix common problems. Regardless, once a search has been generated, it's often easy to see why it's not returning results and simply fix it on Goodreads.

Titles are processed to remove any text in brackets, are checked to see if they are split with a dash, removing the second half (unless the first half is the author name), and are shortened enough (if needed) that they should still be specific but not *overly* specific.

Authors with initials are changed from the site's format of `A B Name` to Goodreads' `AB Name`.

**Title + Author**: The most useful search type. This button exists if the author was provided (if an author was not provided, you should probably Report that page). A generic Goodreads search is submitted with the title followed by up to 3 author names.

**Title**: For generic book names, this will seldom be useful. A Goodreads book title search is submitted using only the title. This search may return false positives, but can be useful if the author was not provided or was otherwise inaccurate (misspelled or using a different pen name).

**Author**: Useful for exploring other works by the author(s). This button exists if the author was provided (if an author was not provided, you should probably Report that page). A Goodreads author search is submitted and should accurately find the author page.

**Series**: Useful for exploring the series the book belongs to. This button only exists if a series was provided. If a book has more than one series, a button is generated for each one. Goodreads does not have a series search, so a generic Goodreads search is submitted using the series name and including `,` to try to find books that are part of a series. The search results prioritize book names, but the series is often on the first page or results.

### Default thank you gift

If you have an amount you often prefer to give, autofill the Thanks box with a specified amount. This feature takes any alphanumeric value, though any non-numeric value is considered to be `max`. If the numeric value is higher than your maximum allowable amount (default: `5000`), the maximum will be used instead.

### Currently reading

Adds a textbox which generates a BBCode text snippet suitable for pasting into your forum signature, using data from the current book description.

### Protect your ratio

Add multiple levels of visual warning to the Download button in order to avert unintended ratio loss. The amount of ratio loss that a download would cause is shown above the download button. There are three warning levels.
1. The Download button changes color slightly (green-blue).
1. The Download button changes color noticeably (orange).
1. The Download button changes color obviously (red) and the button text is changed to "FL Recommended".

### Ratio Warn Level 1, 2, & 3

These three options allow you to override the default ratio warning levels to set your own thresholds. If they are empty they will remain at the default values. They must be in order from smallest to largest, though some validation checking is enabled. If a lower value is higher than a higher value, they will both be set to the same value.

1. Ratio Warn L1 defaults to `0.333...`
2. Ratio Warn L2 defaults to `0.666...`
3. Ratio Warn L3 defaults to `1`

### Minimum Ratio

By specifying a number in this setting, the L3 warning will trigger if your ratio would drop below that number. If you wish to use the Minimum Ratio as an alternative to the L3 ratio change, simply set the L3 to a very high number.

## Shoutbox Features

![image](https://user-images.githubusercontent.com/46079004/203874913-b245456f-4699-4442-9f86-545c026d5ef8.png)

### Emphasize users

Emphasize shouts by specified users. You may use User IDs or Usernames; usernames are not case sensitive. Shouts by the relevant users will automatically use the Emphasis Style settings even if no Emphasis Style has been submitted.

### Emphasis style

Change the background color of shouts by people in the Emphasize Users list to make them stand out more. By default, this adds a transparent 50% grey which appears lighter when using the dark theme and darker when using the light theme. Default: `0, 0%, 50%, 0.3`.

The style takes 4 comma-separated values for Hue, Saturation, Lightness, and Alpha (Opacity).

**Hue**: Any number from `0-360` corresponding to the color wheel. The start and end values are both pure `red`.

**Saturation**: Any percent from `0-100%`. A value of `0%` is completely desaturated (grey) and a value of `100%` is fully saturated.

**Lightness**: Any percent from `0-100%`. Values below `50%` are shades of the hue, with `0%` being `black`; values above `50%` are tints of the hue, with `100%` being `white`.

**Alpha**: Any number from `0-1`. A value of `0` is transparent, `0.5` would be half-transparent, and `1` is fully opaque.

### Emphasize Self

Change the background color of shouts by other people who mention your username. By default, this adds a transparent 25% purple. Default: `266, 75%, 63%, 0.25`.

The style takes 4 comma-separated values for Hue, Saturation, Lightness, and Alpha (Opacity).

**Hue**: Any number from `0-360` corresponding to the color wheel. The start and end values are both pure `red`.

**Saturation**: Any percent from `0-100%`. A value of `0%` is completely desaturated (grey) and a value of `100%` is fully saturated.

**Lightness**: Any percent from `0-100%`. Values below `50%` are shades of the hue, with `0%` being `black`; values above `50%` are tints of the hue, with `100%` being `white`.

**Alpha**: Any number from `0-1`. A value of `0` is transparent, `0.5` would be half-transparent, and `1` is fully opaque.

### Mute users

Similarly to the Emphasize Users features, any shout matching a provided User ID or Username will have a style applied to it. By muting a user, any shout they make will be automatically blurred and deemphasized, much like some "spoiler" tags. Hovering the mouse over a muted shout will reveal its text.

Muted shouts receives a blur filter of `3px` and a reduction of opacity to `0.3`. Temporarily unmuted shouts remove the blur but only receive a slight increase in opacity to `0.7`.

*Note: If someone is saying the sort of things that would make you want to mute them, consider if they are breaking site rules. If they are, reporting them is the best cause of action. But I get it, some people just never get along and if you'd just rather not see what certain people say this is a good solution.*

### Gift Button

This adds a button to the message's dot menu which, when clicked, sends the user points and includes the message that the gift originated on. A text input area is added beside the button which defaults to the value set in the [Default Gift](#default-gift) setting, but the value can be temporarily changed before sending the gift. Upon successfully/unsuccessfully sending the points, a message is generated in chat notifying you of how many points were actually sent.

### Quick Shout

Allows the storing and loading of pre-written shoutbox messages. This generates 4 buttons (1 hidden) and an editor textbox (hidden):
- *QuickShout combobox*: This allows you to select which QuickShout you wish to load in, or to create a name for a new QuickShout. With the box selected you can either click it to load a dropdown list of all saved QuickShouts or start typing to narrow down the list / create a new name.
- *Clear button*: Clear the currently selected QuickShout from the editor.
- *Select button*: Copy the text from the editor to the shoutbox input area.
- *Save button*: The save button will save the value of the editor using whatever name is currently entered in the QuickShout combobox. It has 3 color-indicated states:
> 1) Green: The text is saved and matches the stored content.
> 1) Yellow: The text in the editor does not match what is stored, and saving will update the stored text.
> 1) Orange: There is no entry that matches the selected name, and saving will create a new QuickShout.
- *Delete button*: If the selected QuickShout has been saved, a Delete button will appear which will remove the QuickShout when clicked.
- *Editor textbox*: This is where your QuickShouts are displayed to edit. The editor is hidden until text is added in the QuickShout combobox.

## Vault Features

![image](https://user-images.githubusercontent.com/46079004/203874930-0f628610-10b6-4c6c-ba4d-378f035774ad.png)

### Simplify the vault

Remove all images and text from the vault page except for the Donate prompt and list of donations. Everything else is just clutter anyway. This also works on the Vault Info page if you've chosen not to skip over it for some reason.

## User Features

![image](https://user-images.githubusercontent.com/46079004/203874939-51e4fc2e-c100-4a23-ad51-572612ec86ae.png)

### Default gift

Similarly to the Default Thank You Gift, if you have an amount you often prefer to give, autofill the Gift box with a specified amount. This feature takes any alphanumeric value, though any non-numeric value is considered to be `max`. If the numeric value is higher than your maximum allowable amount (default: `1000`), the maximum will be used instead.

### Gift history

This displays both a summary and a log of the gifting history between you and the user whose page you are currently on. Due to API limitations, your gift history will only show the most recent 50 gift exchanges.

The summary indicates how many points you've received & sent and how many wedges you've received & sent. The gift log is a timestamped list of gift exchanges showing the date, inflow/outflow, and amount. In order to save space, the box becomes scrollable if more than a few gifts have been exchanged.

### User Notes

This generates a textbox where you can store text on a user's page. Useful for keeping track of what books they've recommended to you, or anything else you can imagine. Don't use it to be a weird stalker. The text is stored in the usescript.
![User Notes screenshot](https://github.com/user-attachments/assets/b9efcc83-e0c7-40be-8806-4aefe1926ddb)


## Forum Features

![image](https://user-images.githubusercontent.com/46079004/203874964-0baddfb8-0ec2-4f4f-be74-d96c8d304f23.png)

### Thank button

This adds a button to each forum post which, when clicked, sends the user a FL wedge indicating which post it was sent from. You are only able to send one FL wedge per person per day. If the recipient has gifts disabled, sending the FL wedge will fail.

## Other Features

![image](https://user-images.githubusercontent.com/46079004/203874974-d8dfff47-6b2e-4845-85db-67b4ecbe7e50.png)

### Enable MAM+ alerts

MAM+ alerts are my way of letting you know about changes to the extension. A small banner will appear at the bottom of the screen with important or useful information. These banners only show up once and cannot be triggered again. Currently, there are two circumstances where a message will be generated.

**Welcome message**: When installing the script for the first time, a small welcome message will be displayed at the bottom of the page. It directs new users to their Preference page where the MAM+ settings are generated, since practically nothing is enabled in MAM+ by default.

**Update message**: When a new version of the script is installed, the message will display a summary of changes and, if relevant, a list of known bugs that have been introduced.

### Error log

**There is no need to enable this feature for general use** though enabling it will not have any consequences. When enabled, the script will provide more verbose log messages to the Browser console. This is useful only for debugging.

## Upload Features

_Coming soon_