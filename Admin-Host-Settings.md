# Host Settings

The host settings are the technical and global settings of YAF.NET: the editor, registration, passwords, spam checks, attachments, the features of the forum, what is shown, permissions, avatars, caching, search and logging. Open them in the **Host** menu of the header: **Host > Host Settings**, then choose a tab (on a small screen the tabs are a drop-down list). **Host admin only.**

The settings of the board itself (name, theme, language, ...) are on the board settings page, see [Board Settings](Admin-Board-Settings).

## Good to know

- **One button saves all tabs.** Change settings on as many tabs as you like, then click **Save Settings** at the bottom. Pressing Enter in a field saves too. The page stays on the tab you are on.
- **Most settings apply to all boards.** A few are stored per board and apply only to the board you are on; they are marked *(board)* in the tables below. If you run several boards (see [Boards](Admin-Boards-Languages-and-Page-Access)), open the host settings in each board to change those.
- Every setting has an info button next to its label with a short help text.
- Size fields are in **bytes** unless noted otherwise (1 MB = 1048576 bytes). An empty size field means "no limit".
- A number field that is empty or not a number keeps its old value when you save; a "... Per Page" value must be at least 1.
- **History** (4.2.0+) at the top opens the [Settings History](Admin-Board-Settings#settings-history-420): who changed which setting, with undo.

## Server Info

Read-only information about the server, useful when you ask for help or report a problem.

| Field | Description |
|---|---|
| **SQL Server Version:** | The database server and its version (SQL Server, MySQL, PostgreSQL or SQLite). |
| **Operating System:** | The operating system of the server. |
| **.NET Runtime Version:** | The .NET version the forum runs on. |
| **Processor Cores:** | The number of processor cores. |
| **Application memory:** | The memory used by the application. |
| **Database Backup** | **Available**, or **Not available:** with the reason why the forum can't back up its database. See [Database Backup](Database-Backup). |

## Setup

### Host Setup

| Setting | Default | Description |
|---|---|---|
| **Server Time Zone Correction:** | `0` | Minutes (-720 to 720) added to all times, only needed if the clock of the server is wrong. The current UTC time of the server is shown below the field. Leave it at 0 on a server with a correct clock. |
| **Enable WYSIWYG Editor** *(board)* | on | On: the posts are written in the visual editor. Off: users write BBCode in a plain text box with a toolbar. |
| **Editor Enter Mode** *(board)* | **Lines are broken with 'br' elements.** | What the Enter key does in the visual editor: a line break, or **New 'p' paragraphs are created.** |
| **Use File Table:** | off | Saves uploaded files (attachments, avatars) in the database instead of the `uploads` folder. Files that were uploaded before stay where they are. |
| **Show Cookie Consent Popup message** *(board)* | on | Shows the cookie notice to visitors until they accept it. |
| **Post editing timeout:** | `30` | Seconds after posting in which an edit is not shown as "edited" to other users. |
| **User/Display Name Min. Length** / **User/Display Name Max Length:** | `3` / `50` | The allowed length of user names and display names at registration. |
| **Max Report Post Length:** | `128` | The maximum length of the text when a user reports a post. |
| **Max Post Size:** | `32767` | The maximum size of a post in bytes. 0 = unlimited (not recommended). |
| **Post Flood Delay:** | `30` | Seconds a user has to wait before the next post. Admins and moderators are not limited. |

**Abandon Sessions for "Don't Track" Users:** (off): search engines and bots get no session. A crawler doesn't keep the session cookie, so without this setting every request of a crawler starts a new session that is kept in the memory of the server for hours. Browsers and crawlers that keep the cookie are not affected.

### Password Strength Settings *(board)*

The rules for new passwords (registration, password change, password reset).

| Setting | Default |
|---|---|
| **Minimum Length:** | `6` |
| **Require non Letter Or Digit:** | on |
| **Require Digit:** | on |
| **Require Lower Case:** | on |
| **Require Upper Case:** | on |

### Spam Settings (Content Checking) and Bot Spam Settings (User Checking)

How new posts are checked for spam (**Choose a SPAM Service for Automatic SPAM Checking:**, default **Internal Spam Check Words**; **Handling of Messages Detected as SPAM**; the post count and the number of links before a post is checked) and how new registrations are checked against StopForumSpam.com and BotScout.com (the services, their API keys, **Handling of Bots during Registration:** and **Automatically Ban IP Address of Detected Bot:**). All of this is explained in [Protect YAF.NET against spam bots](Protect-YAF.NET-against-Spam-BOTS).

### Login/Registration Settings

| Setting | Default | Description |
|---|---|---|
| **Disable New Registrations:** | off | Nobody can register. Use it for a closed forum where you create the accounts yourself (**Admin > Users and Roles > Users**). |
| **Require User Login:** | off | Guests see nothing: every page sends them to the login page. Together with the approval of new users this makes a private forum, see [Private forum](Setup-a-Private-Forum---Admin-has-to-approve-new-Users). |
| **Show Guest Connect Message after first Message and in the page Header:** | on | Shows guests a box with login and register links after the first post of a topic and in the header. |
| **Send User Welcome Notification:** | **Send as email** | Sends new users a welcome message after the registration: **Send No Message**, **Send as email** or **Send as private message**. |
| **Show "Rules" Before Registration:** | on | New users have to accept the forum rules before they can register. |
| **Allowed UserName Characters:** *(board)* | `a-z A-Z 0-9 - . _ @ +` | The characters allowed in user names. Add characters (e.g. umlauts or a space) if your users need them. |

### Attachments Settings

| Setting | Default | Description |
|---|---|---|
| **Max File Size:** | empty (no limit) | The maximum size of an uploaded file, in bytes. The web server may have its own limit, see [Troubleshooting](Troubleshooting#uploads-fail-for-larger-files). |
| **Allowed File Extensions:** | `bmp,doc,gif,jpg,jpeg,webp,mov,mp3,mpg,png,rar,tif,txt,xls,xml,zip` | The file types users can attach, separated by commas. See also [Attachments](Admin-Content). |

Who may upload at all is set per forum in the access masks (see [Users, Roles and Permissions](Admin-Users-Roles-and-Permissions)).

### Album Settings

| Setting | Default | Description |
|---|---|---|
| **Enable Album Feature:** | off | Users can create photo albums in their profile. You also have to set the number of albums and images per role and/or rank, otherwise nobody can create one. |
| **Max Album Image File Size** *(board)* | `1048576` (1 MB) | The maximum size of an album image. Empty = no limit. |
| **Albums Per Page:** / **Album Images Per Page:** *(board)* | `6` / `10` | Paging of the album pages. |

### Image Attachment & Resize Settings

| Setting | Default | Description |
|---|---|---|
| **Image Attachment Display Threshold:** | `262144` (256 KB) | Larger image attachments are shown as a link instead of the image. |
| **Enable Image Attachment Resize:** | on | Shows large image attachments as a thumbnail. |
| **Thumbnail Image Max Width:** / **Thumbnail Image Max Height:** | `200` / `200` | The size of the thumbnails (attachments and album images). |
| **Image Resize Max Width:** / **Image Resize Max Height:** | `2000` / `2000` | The maximum size of resized attachment images. |

## Features

### Display Settings

The first section of the Features tab turns forum features on or off.

| Setting | Default | Description |
|---|---|---|
| **Use User Read Tracking via Database:** | on | Remembers per user which topics and forums were read, so unread posts are marked correctly on every device. Makes the database bigger on large forums. |
| **Show Relative Time:** | on | Shows times as "5 minutes ago" instead of the date. |
| **Use Farsi (Shamsi) Persian Calendar:** | off | Shows all dates in the Persian calendar. |
| **Allow User To Hide Himself:** | off | Users can hide from the active users list. |
| **Show User Online/Offline Status:** | on | Shows the online status of users. Hidden users are shown as offline. |
| **Enable Display Name:** | off | Users get a display name in addition to the user name (used for login). The display name is shown everywhere in the forum. |
| **Allow Display Name Modification:** | on | Users can change their display name in their profile (only with **Enable Display Name:**). |
| **Use styled nicks:** | on | The user names are shown with the style (color, ...) of their role or rank. |
| **Use styled Topic Titles:** | off | Moderators and admins can style topic titles. |
| **Use styled Topic Titles:** (the second switch) | on | This switch has the wrong label: it turns on the list of **similar topics** that is shown while a user types the subject of a new topic. |
| **Show The Date on Which Users Have Thanked Posts:** | on | Shows when a post was thanked. |
| **Enable Friend List:** | on | Users can add each other as friends. |
| **Remove Nested Quotes:** | off | Removes quotes inside quotes when a user quotes a post. |
| **Allow Quick Answer:** | on | Shows the quick reply box below the posts of a topic. |
| **Allow Email Topic:** | on | Users can send a topic by email. |
| **Disable "NoFollow" Tag on Links on Posts Older Than:** | `0` | Days after which links in posts no longer get `nofollow` (only with **Use "NoFollow" Tag in Links:** on the Display tab). 0 = always `nofollow`. |
| **Days before posts are locked:** | `0` | Days after which users can no longer edit or delete their posts. 0 = no limit. Admins are not limited. |
| **Enable Share Menu:** | **Registered Users** | Who sees the share menu of a topic (send by email, copy link): **Administrators only**, **Registered Users** or **All Users**. |

### Hover Cards Settings

| Setting | Default | Description |
|---|---|---|
| **Enable User Info Hover Cards:** | on | Shows a small card with information about the user when you hover over a user name. |
| **Hover Card opening Delay (Milliseconds):** | `2000` | How long to hover before the card opens. |

### Poll Settings

| Setting | Default | Description |
|---|---|---|
| **Max. Allowed Number of Poll Choices:** | `10` | Maximum choices of a poll (up to 99). |
| **Allow Poll Changes After First Vote:** | off | The creator can change the poll after the first vote. |
| **Allow Multiple Choices Voting:** | on | Polls can allow more than one answer. |
| **Allow Users Hide Poll Results:** | on | The creator can hide the results until the poll is closed. |
| **Allow Users Poll Images:** | off | Users can add images to poll choices (admins always can). |

Who may create polls or vote is set in the access masks.

### Private Messages

| Setting | Default | Description |
|---|---|---|
| **Allow Private Messages:** | on | Turns private messages on: users can send private messages to each other. |

### Hot (Popular) Topic Settings *(board)*

A topic is shown as hot when it has at least the given views **or** replies and its last post is not older than the given days.

| Setting | Default |
|---|---|
| **Min. Views to become Hot:** | `100` |
| **Min. Replies to become Hot:** | `10` |
| **Active Days to stay Hot:** | `7` |

### Syndication Feed Settings

| Setting | Default | Description |
|---|---|---|
| **Show Atom Links:** | off | Shows the Atom feed links in the forum. |
| **Max. Topics on the Forum Feed:** *(board)* | `20` | Number of topics in a feed. |
| **Posts Feeds Access:** / **Post Latest Feeds Access:** / **Topics Feeds Access:** | **Registered Users** | Who can read each feed: **Administrators only**, **Registered Users** or **All Users**. |

### Geolocation Settings

| Setting | Default | Description |
|---|---|---|
| **Enable IP Info Service:** | off | Looks up the country and city of a user from the IP address (shown in the profile). |
| **IP Info XML Web Service URL:** | `https://api.ipinfodb.com/v3/ip-city/?key=<your_api_key>&ip={0}` | The lookup service; replace `<your_api_key>` with your key. |
| **IP Info Page URL:** | `https://www.ip2location.com/{0}` | The page that opens when an admin clicks an IP address (`{0}` is the address). |
| **AbuseIPDB API Key:** | empty | Needed to import the AbuseIPDB blacklist into the banned IPs, see [Protect YAF.NET against spam bots](Protect-YAF.NET-against-Spam-BOTS). |

### Reputation Settings

| Setting | Default | Description |
|---|---|---|
| **Use Reputation System:** | on | Users can give or remove reputation on posts. |
| **Allow Negative Reputation:** | on | Users can also remove reputation. Off: reputation can only be added. |
| **Maximum Negative Reputation Value:** / **Maximum Positive Reputation Value:** | `-100` / `500` | The ends of the reputation bar. |
| **Min. Value to allow Add Reputation:** | `1` | The reputation a user needs to give reputation. |
| **Min. Value to allow Remove Reputation:** | `100` | The reputation a user needs to remove reputation. |

### New Members (4.2.0+)

Limits for new members, against spam bots and spammers who register and post at once. A member is new while having fewer posts than **New until posts:** or for **New for days:** after the registration (when both are set, until both are reached). Admins and moderators are never new. With 0 for both (the default) nobody is new and the limits are off.

| Setting | Default | Description |
|---|---|---|
| **New until posts:** | `0` | A member is new while having fewer posts than this (0: the posts don't count). |
| **New for days:** | `0` | A member is new for this many days after the registration (0: the days don't count). |
| **Posts per day:** | `0` | The most topics and replies a new member can write in 24 hours (0: no limit). |
| **No links:** | off | New members can't post links or images from other sites (in posts, edits and the signature). |
| **No private messages:** | off | New members can't send private messages (also not in the chat). |
| **No uploads:** | off | New members can't upload attachments. |
| **Show the limits:** | on | New members see a notice with their limits, and when they end, at the top of the pages. They can hide it until the browser is closed. It is only shown when a limit is on. |

A new member who hits a limit gets a message that says so. The moderation queue shows the badge **New member** next to their posts (see [Moderator Guide](Moderator-Guide)).

### Warnings (4.2.0+)

Moderators warn the author of a post with **Warn User** in the menu of the post, see [Warnings](Moderator-Guide#warnings-420).

| Setting | Default | Description |
|---|---|---|
| **Warning points that suspend a member** | `10` | When the active points of the warnings of a member reach this number, the member is suspended. 0: warnings never suspend. |
| **Days of the suspension** | `7` | The days a member is suspended who reached the warning points. |
| **Days the points of a warning count** | `30` | The preset of the warning page, the moderator can change it for each warning. 0: the points always count. |

### Moderation log and appeals (4.2.0+)

These settings are in the **Warnings** section. What the log contains and how appeals work is explained in the [Moderator Guide](Moderator-Guide#moderation-log-420).

| Setting | Default | Description |
|---|---|---|
| **Show the moderation log to** | **Registered Users** | Who sees the moderation log with the actions in the forums they can read. Moderators always see it, and every member sees the decisions about their own posts, topics and account. The link to the log is on the **Team** page, which only administrators see by default: change **Show Team Page:** (Display tab) if the members should find it there. |
| **Show the names of the moderators in the moderation log** | off | Off: the members see "A moderator" instead of the name. Moderators and admins always see the names. |
| **Days to appeal** | `14` | How many days a member can appeal against a decision. 0: no appeals. |

### Message Notification Settings

**Notification Bar Display Duration:** (default `30`): seconds the notification messages (e.g. "saved") stay on the screen.

## Display

What the forum shows. The most important settings:

| Setting | Default | Description |
|---|---|---|
| **Posts Per Page:** | `20` | Posts per page of a topic. |
| **Active Users Time:** *(board)* | `5` | Minutes a user stays in the active users list after the last page view. |
| **Show Active Discussions:** / **Active Discussions Count:** | on / `5` | The list of the latest topics on the board index. |
| **Enable Real-Time Updates:** | on | New topics and posts appear on open pages without a reload (see [Reverse proxy and Cloudflare](Reverse-Proxy-and-Cloudflare) if it doesn't work behind a proxy). |
| **Show Deleted Messages:** | on | A deleted post leaves a note "message was deleted". |
| **Show Deleted Messages to All:** | off | The note is shown to everybody, not only to admins, moderators and the author. |
| **Show Links in New Window:** | on | Links in posts open in a new tab. |
| **Use "NoFollow" Tag in Links:** | on | Adds `nofollow` to links in posts, so spammers gain nothing from search engines. |
| **Show Help:** | **All Users** | Who can use the forum help (the **Help** link in the header): **Administrators only**, **Registered Users** or **All Users**. |
| **Show Team Page:** | **Administrators only** | Who sees the **Team** link (the admins and moderators). |
| **Show Calendar:** (4.2.0+) | **All Users** | Who sees the **Calendar** link in the header and the calendar with the events of the topics. The events themselves are shown in their topics for everyone who can read the topic. |
| **Show YetAnotherForum Version:** | on | Shows the version in the footer. Turn it off if you don't want to show it. |
| **Hide Copyright:** *(board)* | off | Removes the copyright and the link to YAF.NET from the footer. |
| **Use 2 Column Board layout** *(board)* | off | Shows the forums in the left column and the active discussions and statistics in the right one. |
| **Page title template:** *(board)* | `{title} &#183; {boardName}` | The title of the browser tab. `{title}` is the page, `{boardName}` the board name. |
| **Pager page title template:** *(board)* | ` &#183; {paging}` | Added to the title on page 2 and later. |

Other switches (all on by default unless noted):

| Setting | Description |
|---|---|
| **Show Guests In Detailed Active List:** (off), **Show Crawlers In Active Lists:** (off) | Include guests and search engine bots in the active users lists. |
| **Show 'no-count' Forum Posts in Active Discussions:** | Include the posts of forums that don't count posts. |
| **Show Recent Users in Forum Info:** (off), **Show Forum Statistics:** | Boxes at the bottom of the board index. |
| **Show Page Generated Time:** | The page generation time in the footer. |
| **Show Groups in profile:** (off) | Shows the roles of a user in the profile. |
| **Show Users Browsing:**, **Show Similar Topics:**, **Show Forum Jump Box:**, **Show Medals:** | Elements of the topic and forum pages. |
| **Show Moved Topics:** | A moved topic leaves a link in the old forum. |
| **Enable Achievements** (4.1.0+) | The members unlock [achievements](Admin-Users-Roles-and-Permissions#achievements-410) (trophies). |
| **Show the experts of the forums** (4.2.0+) | The members with the most accepted answers and reactions in a forum in the last 12 months (at most 5 per forum) get an **Expert** badge with their posts there and are listed below the topics of the forum. The profile of a member shows the forums they are **Known for**. The experts are updated every hour. |
| **Sub Forums In Forums List:** (`5`) | How many sub forums are listed under a forum. |
| **Scroll to unread/first post** *(board)*, **Show Scroll Back to Top Button** *(board)* | Scrolling behaviour of the topic pages. |
| **Use Custom Context Menus in Posts:** | A right click in a post opens the forum menu (quote, ...) instead of the browser menu. |

## Adverts

| Setting | Default | Description |
|---|---|---|
| **2nd post ad:** | empty | HTML (e.g. the code of your ad network) that is shown after the first post of each topic. Empty = no ad. |
| **Show Ad to "Signed In" Users:** | on | Off: only guests see the ad. |

## Permission

| Setting | Default | Description |
|---|---|---|
| **Allow User Change Theme:** / **Allow User Change Language:** | off / off | Users can choose their own theme and language in their settings. |
| **Allow Signatures:** | on | Users can have a signature. You also have to set the allowed characters and BBCodes per role and/or rank. |
| **Allow Email Sending:** | on | Users can send emails to each other through the forum. |
| **Allow Email Change:** | on | Users can change their email address. |
| **Allow Moderators View IPs:** | off | Moderators see the IP addresses of posts. |
| **Allow Topics With Same Name:** | **Administrators only** | Who may create a topic with a subject that already exists. |
| **Allow Forums With Same Name:** | off | Allows forums with the same name. |
| **Report Post Permissions:** | **Registered Users** | Who can report posts. |
| **Active Users Viewing Permissions:** | **Registered Users** | Who can see the active users list. |
| **Profile Viewing Permissions:** | **Registered Users** | Who can see the profiles of other users. |
| **Members List Viewing Permissions:** | **Registered Users** | Who can see the members list. |
| **Print View Permissions:** (4.2.0+) | **Registered Users** | Who can open the print view of a topic (all posts on one page, which bots like to use to read the content of the forum). Saving a topic for reading offline needs it too. Before 4.2.0 everyone could open the print view. |

The lists offer **Administrators only**, **Registered Users** and **All Users** (guests included). Before 4.2.0 the first choice was called **Forbidden**; it always meant that only the administrators have the access.

## Avatars

| Setting | Default | Description |
|---|---|---|
| **Allow Avatar Gallery:** | on | Users can choose an avatar from the gallery (`wwwroot/images/Avatars`). |
| **Allow User Avatar uploading:** | off | Users can upload their own avatar. |
| **Avatar Size:** | `50000` | Maximum size of an uploaded avatar in bytes. Empty = no limit. |
| **Avatar Width:** / **Avatar Height:** | `200` / `100` | Maximum size in pixels. |
| **Avatar of users without an avatar:** (4.2.0+) | **Initials** | The picture of the users who have no avatar of their own (uploaded or from the gallery): **Initials** (the initials of the name on a colored background, as before), **Identicon (GitHub style)**, **Pixel**, **Marble**, **Bauhaus**, **Rings**, **Sunset** or **Face**. The page shows a preview of each style. Each user always gets the same picture (it is built from the user key), the pattern styles are square. Saving another style removes the cached avatars, so the new style is shown at once. |

## Cache

YAF.NET keeps some data in memory for the given time, so a change can take that long to show. Each timeout has a **Clear** button that empties that cache at once, and **Clear Cache** in the header empties all caches.

| Setting | Default | What is cached |
|---|---|---|
| **Forum Statistics Cache Timeout:** | `60` minutes | The statistics on the board index. |
| **Board User Statistics Cache Timeout:** | `60` minutes | The user statistics (members, newest member). |
| **Active Discussions Cache Timeout:** | `1` minute | The active discussions list. |
| **Board Moderators Cache Timeout:** | `1440` minutes | The moderators of the forums. |
| **Online User Status Cache Timeout:** | `60000` milliseconds | The online status of the users (no Clear button). |
| **User Lazy Data Cache Timeout:** | `10` minutes | Per user data such as the number of unread private messages. |

> [!TIP]
> Saving the host settings clears the user data cache, so turning a feature such as private messages or albums on or off shows at once.

## Search

| Setting | Default | Description |
|---|---|---|
| **Max Search Results:** | `1000` | Maximum number of search results. 0 = unlimited (not recommended). |
| **Search Text Minimal Length:** | `4` | The minimum length of a search text. |
| **Search Permissions:** | **All Users** | Who can use the search. |
| **Show Quick Search:** | off | Shows a search field in the header. |

### Re-Index Search

New and edited posts are added to the search index when they are saved, and the index is updated by a background task at night. If search results are missing or wrong (e.g. after a database restore or a migration), click **Re-Index Search** and confirm: all posts of the current board are indexed again. The badge **Re-index scheduled** shows that the re-index is waiting for the background task; it starts about 30 seconds after the next page request and can take a while on a large board.

Since v4.2.2 all posts are also indexed again automatically when the index is missing, after the update to v4.2.2 and when the language of the board is changed. The index is stored in `App_Data/Search_Data`, see [`SearchIndexFolder`](BoardConfiguration-Settings#search-index-folder-422).

## Logs

The settings of the [Event Log](Admin-Maintenance#event-log).

| Setting | Default | Description |
|---|---|---|
| **Max event log messages** | `1050` | The log keeps at most this many entries; older ones are deleted. |
| **Max number of days for event log** | `365` | Entries older than this are deleted. It is also the default period of the event log page. |
| **Message history archive time** | `30` | Days the old versions of edited posts are kept (the message history). |

Old entries are removed when the event log page is opened.

### Log scope

What is written to the event log.

| Setting | Default |
|---|---|
| **Allow log Application Errors:** | on |
| **Allow log Application Warnings:** | on |
| **Allow log Application Info:** | on |
| **Allow log Banned IP actions:** | off |
| **Allow log user deleting event:** | off |
| **Allow log when users suspended or un-suspended:** | off |

## See also

- [Admin guide](Admin-Guide)
- [Board Settings](Admin-Board-Settings)
- [Protect YAF.NET against spam bots](Protect-YAF.NET-against-Spam-BOTS)
- [Maintenance](Admin-Maintenance)
- [BoardConfiguration Settings](BoardConfiguration-Settings) (the settings in `appsettings.json`)
- [Database Backup](Database-Backup)
