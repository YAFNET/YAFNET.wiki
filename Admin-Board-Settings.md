# Board Settings and Board Announcement

This page explains these pages under **Admin > Settings**:

* **Board Settings**: the name, language, theme, logo and mail address of the board, and the defaults for new users and new forums.
* **Board Announcement**: a message shown at the top of every forum page.
* **Settings History** (4.2.0+): who changed which setting, with undo.

Host admins can always open these pages. A board admin needs the pages in **Host > Admin Page Access** (see [Admin page access](Admin-Guide#admin-page-access)).

## Board Settings

Open **Admin > Settings > Board Settings**, change the settings and click **Save**. The page shows *The board settings were saved.* and stays open.

Every setting on this page belongs to the **current board**. With several boards (see [Boards](Admin-Boards-Languages-and-Page-Access)) each board has its own values. The settings for the whole installation are in the [Host Settings](Admin-Host-Settings). Each info icon next to a label shows a short help text.

### General

| Setting | Description | Default |
|---|---|---|
| **Board Name:** | The name of the board. It is shown in the header and the page titles, and it is the sender name of the forum mails. Required, max. 50 characters. | The name you entered during the installation |
| **Description:** | A short description of the board, used in the `meta description` tag of the pages (what search engines show). Max. 255 characters. | empty |
| **Culture:** | The language and culture of the board. It sets the **language file** of the board and the format of dates and numbers. Users see the board in this language unless they choose their own language (only possible when **Allow User Change Language:** is on in the Host Settings). Guests see the forum in their browser's language if the forum has a language file for it, otherwise in this language. | The culture chosen during the installation |
| **Forum Base URL Mask:** | The full public URL of the forum, e.g. `https://forum.example.com/`. Links in pages and in mails sent while someone uses the forum are built from the address of the current request. This URL is used when there is no request, e.g. in the **digest** mails that a background task sends. Set it to the address your users really use (behind a reverse proxy: the public address, see [Reverse proxy and Cloudflare](Reverse-Proxy-and-Cloudflare)). | The URL of the installation |

### Appearance

| Setting | Description | Default |
|---|---|---|
| **Theme:** | The theme of the board. Users can choose their own theme when **Allow User Change Theme:** is on in the Host Settings, and a forum can have its own theme (**Admin > Settings > Categories & Forums**, edit a forum). See [Themes](Customization). | `yaf` |
| **Board Logo:** | The logo in the header, in the mail templates and in the RSS/Atom feeds. The list shows the images of the `images/Logos` folder; the preview below the list shows the selected logo. If you don't select a logo, the current one is kept. **Upload logo** (4.2.0+) uploads a new logo and **Create app icons** (4.2.0+) creates the favicon and the icons of the installed app from the current logo, see [Change the board logo](Change-Board-Logo). | `YAFLogo.svg` |
| **Show Topic Default:** | The preselected time range of the topic list of a forum (all topics, or only the topics from the last day, two days, week, two weeks, month, two months, six months or year). Users can change it on the topic list. | All |
| **Default Collapsible Panel State** | Whether the categories on the start page (and the forum panel on a topic list) are **Expanded** or **Collapsed** when a user opens the forum. Users can open and close each panel; this is remembered for their session. | Expanded |

### New users

| Setting | Description | Default |
|---|---|---|
| **Default Notification Setting:** | The email notification setting of new user accounts: **Turn off notifications**, **Notification for topics you've posted to or watched** or **Notification for topics or forums you've selectively watched (listed below)**. Users can change it in their notification preferences. | Turn off notifications |
| **Default Page Size** | The number of entries per page in the lists (5, 10, 20, 25 or 50 entries) for new users. Users can change it in their settings. | 5 Entries |

> [!NOTE]
> **Default Notification Setting:** and **Default Send Digest "On" for New Users?** (in the **Digest** section) are applied to users that an admin creates with **Admin > Users and Roles > Users > New User** and to users imported with **Import User(s)**. They are also applied to users who register themselves on the registration page. **Default Page Size** is used for all new users.

### Mails

| Setting | Description | Default |
|---|---|---|
| **Forum Email:** | The sender (from) address of all mails of the forum (notifications, verification mails, digest, mass mail). It is also used as the contact address of the push notifications and in the feeds. Use an address that your mail server is allowed to send from. The mail server itself is set up in the `appsettings.json` (see [Mail and notifications](Admin-Mail-and-Notifications)). | The address entered during the installation |
| **Send Email Notification On User Register to Emails:** | A list of addresses, separated by a semicolon (`;`), that get a mail each time a new user registers, e.g. `admin@example.com;moderator@example.com`. No mail is sent for registrations that the spam check detects as a bot (see [Spam protection](Protect-YAF.NET-against-Spam-BOTS)). Leave it empty to send no mails. | empty |
| **Email Moderators On New Moderated Post:** | Sends a mail to the moderators of the forum when a new post needs their approval (a moderated forum, or a post that the spam check flagged as unapproved). | On |
| **Email Moderators On a Reported Post:** | Sends a mail to the moderators of the forum when a user reports a post (only on the first report of a post). | On |
| **Email Users on Medal Award:** | Sends a mail to a user who is awarded a medal (not for the medals of a role). | On |

### Digest

The digest is a mail with the new topics and posts of the forum. Users turn it on in their notification preferences.

| Setting | Description | Default |
|---|---|---|
| **Allow Digest Email Sending for Users:** | Turns the digest on for the board. The other two settings are only shown when this is on. | Off |
| **Default Send Digest "On" for New Users?** | New user accounts get the digest turned on (see the note above which new users). | Off |
| **Hours Between Digest Sending:** | The minimum number of hours between two digests. The digest is only sent at night, between midnight and 6:00 (server time), so with the default of `24` it is sent once per night. Must be at least `1`. | 24 |

The digest uses the **Forum Base URL Mask:** for its links, so set that URL first. You can send a test digest or start the sending right away in **Admin > Users and Roles > Digest** (see [Mail and notifications](Admin-Mail-and-Notifications)).

### New forums

| Setting | Description | Default |
|---|---|---|
| **New Forum Default Access mask:** | The access mask that is preselected for every role when you create a new forum. You can still change the access of each role before you save the forum. See [Users, roles and permissions](Admin-Users-Roles-and-Permissions). | **Member Access** of the first board |

> [!TIP]
> On an additional board, open the Board Settings once, choose the access mask of **this** board in **New Forum Default Access mask:** and click **Save**. The default value points to an access mask of the first board.

### How to set up the board after the installation

1. Open **Admin > Settings > Board Settings**.
2. Check **Board Name:**, enter a **Description:** and choose the **Culture:**.
3. Check that **Forum Base URL Mask:** is the public URL of your forum.
4. Choose the **Theme:** and the **Board Logo:**.
5. Enter the **Forum Email:** and, if you want a mail for each new registration, your address in **Send Email Notification On User Register to Emails:**.
6. Click **Save**.

## Board Announcement

A board announcement is a message at the top of every page of the forum, below the breadcrumb. Everyone sees it: guests, users and admins. Use it for maintenance windows, rule changes or events. There is only one announcement at a time.

Open **Admin > Settings > Board Announcement**.

### Create an announcement

1. Enter the text in **Announcement Message:**. It is formatted like a post: use BB codes such as `[b]`, `[i]` or `[url]` (HTML is shown as text). The **Preview** below shows how the announcement looks while you type.
2. Choose the color in **Type:**: `primary`, `secondary`, `success`, `danger`, `warning`, `info` (default), `light` or `dark`. These are the Bootstrap alert colors of the theme, e.g. `warning` for maintenance or `danger` for important notices.
3. Choose how long it is shown in **Announcement visible for...**: click **1 day**, **1 week** or **1 month**, or enter a number and choose **month**, **days** or **hours**. The time counts from the moment you save. The default is 1 day.
4. Click **Save**.

Saving a new announcement replaces the current one.

### The current announcement

When an announcement is active, the page shows it at the top in the box **Current Announcement visible until**, with the end date and time (in your time zone).

* To change it, edit the fields below (they are filled with the current text and type), set a new duration and click **Save**.
* To end it now, click **Remove**.

When the end time has passed, the announcement disappears and is deleted automatically.

### Dismissing

Users can close the announcement with the **×** button. This only hides it on the current page: it is shown again on the next page, until it ends or you remove it. Keep important announcements short, and remove them when they are no longer needed.

## Settings History (4.2.0+)

**Admin > Settings > Settings History** keeps every save of the [Host Settings](Admin-Host-Settings), the Board Settings (also the logo) and the Board Announcement that changed a value. The **History** button on the Host Settings and Board Settings pages opens it too.

Each version, the newest first, shows who saved it, when and on which page, and the value of each changed setting **Before** and **After** the save. Passwords and keys are shown as *hidden*. **Search a setting** finds the versions that changed a setting.

* **Undo** gives all settings of a version their old values back.
* **Restore** gives a single setting its old value back.

A setting that was changed again after the version keeps its current value; the page tells you which ones. The undo is saved as a new version marked **Undo of**, so you can undo it as well.

Not in the history are the values the forum changes itself (e.g. statistics or the time of the last digest) and changes made before the update to 4.2.0: the history starts with the first save after the update.

A board admin with access to the page sees and restores only the settings of their own board, a host admin sees all settings.

## See also

- [Admin Guide](Admin-Guide)
- [Host Settings](Admin-Host-Settings)
- [Mail and notifications](Admin-Mail-and-Notifications)
- [Boards, Languages and Page Access](Admin-Boards-Languages-and-Page-Access)
- [Change the board logo](Change-Board-Logo)
- [Themes](Customization)
- [BoardConfiguration Settings](BoardConfiguration-Settings)
