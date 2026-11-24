# Protect YAF.NET against spam bots

YAF.NET checks for spammers at three points: when they **register**, when they **post**, and on **every request** (banned IP addresses, user agents and countries). This page shows the recommended settings and the **Spam Protection** pages of the admin menu.

The spam settings are in **Host > Host Settings**, tab **Host Setup** (**host admin only**), and they apply to all boards. The ban lists, the spam check words and the spam event log are under **Admin > Spam Protection** and belong to the current board. A board admin can open these pages when the host admin allows them in **Host > Admin Page Access** (see [Admin page access](Admin-Guide#admin-page-access)).

## Recommended settings

| Section | Setting | Recommended |
|---|---|---|
| **Bot Spam Settings (User Checking)** | **Choose a Service for Automatic User Bot Checking:** | **StopForumSpam.com or BotScout.com (Needs Registration)** with a BotScout key, or **StopForumSpam.com** |
| | **Handling of Bots during Registration:** | **Block User** |
| | **Automatically Ban IP Address of Detected Bot:** | On |
| **Spam Settings (Content Checking)** | **Choose a SPAM Service for Automatic SPAM Checking:** | **Internal Spam Check Words** |
| | **Handling of Messages Detected as SPAM:** | **Flag Message as Unapproved**, or **Delete & Ban user** once you trust your spam word list |
| | **User Post Count to be ignored from Spam Check:** | `20` (the default) |

Click **Save Settings** at the bottom of the host settings after a change.

If you want to approve every new member yourself, see [Private forum](Setup-a-Private-Forum---Admin-has-to-approve-new-Users).

## Registration

### Ban lists (always on)

Every registration is checked against the board's own ban lists, also when no external service is selected:

* **Banned Emails**: the email address
* **Banned IPs**: the IP address of the visitor
* **Banned Names**: the user name

A match counts as a detected bot (see [What happens when a bot is detected](#what-happens-when-a-bot-is-detected)). The lists are explained in [The ban lists](#the-ban-lists).

### External anti-spam services

YAF.NET can also check new users against [StopForumSpam.com](https://www.stopforumspam.com) and [BotScout.com](https://botscout.com). These services check the user's IP address, email address and user name against their databases of known spammers.

1. Get the free API keys: [StopForumSpam key](https://www.stopforumspam.com/signup) and [BotScout key](https://botscout.com/getkey.htm) (the **Sign Up here** buttons next to the fields open the sites).
2. Go to **Host > Host Settings**, tab **Host Setup**, section **Bot Spam Settings (User Checking)**, and enter the keys in **BotScout.com API Key:** and **StopForumSpam.com API Key:**.
3. In **Choose a Service for Automatic User Bot Checking:** select:
   * **Disabled** - only the ban lists are checked (the default).
   * **StopForumSpam.com** - no key needed for the check. A user is detected when at least two of user name, email address and IP address are listed.
   * **BotScout.com (Needs Registration)** - needs the BotScout key; without a key StopForumSpam.com is used instead.
   * **StopForumSpam.com or BotScout.com (Needs Registration)** - one service is enough (**recommended**); without a BotScout key only StopForumSpam.com is asked.

The **StopForumSpam.com API Key:** is only needed to **report** a spammer to StopForumSpam.com (see [Remove a spammer](#remove-a-spammer)).

> [!NOTE]
> The option "StopForumSpam.com & BotScout.com" (both services must detect the user) is no longer offered. If your forum still has it saved, the list shows **Disabled**: choose a service again and save.

### What happens when a bot is detected

Every detection is counted as **Denied Registration** in the **Anti Spam Statistics** of the board statistics (on the start page of the forum) and written to the **Spam Event Log** with the user name, email address, IP address and the reason.

Turn on **Automatically Ban IP Address of Detected Bot:** to add the bot to YAF.NET's own ban lists right away: its **IP address**, its **user name** and its **email address** (the name and the address as exact matches). This happens with every handling option below.

Choose the action in **Handling of Bots during Registration:** in the same section:

| Option | What happens |
|---|---|
| **Do nothing** | The user is registered as usual (verification mail, registration notification); the detection is only logged. |
| **Log User & Send Admin an Email (a new account waits for the approval of an admin)** | The account is created (unapproved, no verification mail) and all admins of the board get a mail with a link to the user, so you can check it and approve or delete it. The user is told that an admin has to approve the account. |
| **Block User** (**recommended**) | The registration is refused with *Sorry, Spammers are not allowed in the Forum!* No account is created. |

The same option is used when an existing user puts a spam word into the profile home page or the signature (see the next section).

### Spam check words

YAF.NET has its own list of spam words (including URLs) in **Admin > Spam Protection > Spam Check Words**. A list of words commonly used by spammers is added when you install or upgrade YAF.NET.

The list is used for:

* **Posts**, when **Internal Spam Check Words** is selected (see [Content checking](#content-checking)).
* The **home page** in the profile and the **signature**. This check is always on. When a user with fewer posts than **User Post Count to be ignored from Spam Check:** saves one of them with a spam word, **Handling of Bots during Registration:** decides what happens: **Log User & Send Admin an Email** writes it to the Spam Event Log, **Block User** deletes the user with all posts (and bans the user when **Automatically Ban IP Address of Detected Bot:** is on), **Do nothing** does nothing.

Each entry is a **regular expression**, not case sensitive, that is searched anywhere in the text. A plain word like `viagra` works as expected. Characters like `.`, `+`, `?` and `(` have a special meaning: to block the domain `spam.example`, write `spam\.example`.

On the page you can:

* **Add New Word** - enter the expression in **"Spam" Word (Find) Expression:**. An invalid regular expression is refused.
* **Edit** or **Delete** an entry (the buttons of each row, or right-click a row).
* **Search** - shows the entries that contain the text; **Clear** shows all again.
* **Export to XML** / **Import from XML** - move your list to another forum. The import only adds new words.

## Content checking

YAF.NET checks new topics, replies and edited posts for spam. Admins, moderators of the forum and users with at least **User Post Count to be ignored from Spam Check:** posts (default `20`) are not checked. Guests are always checked.

The settings are in **Host > Host Settings**, tab **Host Setup**, section **Spam Settings (Content Checking)**.

### Spam service

In **Choose a SPAM Service for Automatic SPAM Checking:** select:

* **Internal Spam Check Words** (the default, **recommended**) - checks the post against the spam check words.
* **Disabled** - no spam word check of posts.

The external BlogSpam.NET service is no longer supported. A forum that still has it saved uses the internal spam check words, and the list shows **Internal Spam Check Words**.

Independent of the service, a post is also detected as spam when it contains more links than **Allowed Number of URLs before flagged as SPAM:** (default `10`).

### What happens with a spam post

Under **Handling of Messages Detected as SPAM:** choose what happens with the post and the user. Every detection is written to the **Spam Event Log**.

| Option | What happens |
|---|---|
| **Do nothing** (the default) | The post is published; the detection is only logged. |
| **Flag Message as Unapproved** | The post is saved but hidden until a moderator or admin approves it. The moderators get a mail when **Email Moderators On New Moderated Post:** is on (see [Board Settings](Admin-Board-Settings#mails)). |
| **Reject Message** | The post is not saved; the user sees an error message. |
| **Delete & Ban user** | The user is deleted with all posts and albums and logged out (for a guest the post is just not saved). With **Automatically Ban IP Address of Detected Bot:** on, the IP address, user name and email address are banned too. |

To prevent real users from being detected by mistake, set **User Post Count to be ignored from Spam Check:**. Users with at least this number of posts are not checked any more. Start with **Flag Message as Unapproved** and watch the **Spam Event Log** for a while before you use **Delete & Ban user**.

## The ban lists

The ban lists are under **Admin > Spam Protection**; the tabs at the top of each page switch between the spam pages. A ban works for the current board.

| Page | What it blocks | Mask |
|---|---|---|
| **Banned IPs** | **Every request** from the address (HTTP 403), and registrations | An IPv4 or IPv6 address, or an IPv4 mask with `*` for a whole part, e.g. `192.0.2.*` |
| **Banned User Agents** | **Every request** with a matching user agent (HTTP 403) | A regular expression, not case sensitive, e.g. `SemrushBot` |
| **Banned Countries** | **Every request** from an IP address of the country (HTTP 403) | A country from the list |
| **Banned Emails** | Registrations with a matching email address | A regular expression, not case sensitive, e.g. `@spam\.example$` |
| **Banned Names** | Registrations with a matching user name | A regular expression, not case sensitive, e.g. `^casino` |

> [!NOTE]
> The email and name masks are searched **anywhere** in the value: the name mask `bob` also bans `Bobby` and `jimbob`. Use `^bob$` to ban exactly one name.
>
> Requests **without** a user agent are always blocked.

> [!WARNING]
> Don't ban your own IP address, country or browser: you would lock yourself out of the forum, the admin pages included. If it happens, delete the entry in the database table (`yaf_BannedIP`, `yaf_BannedUserAgent` or `yaf_BannedCountry` with the default table prefix) and restart the application, because the lists are cached.

The country is found with the GeoIP database `wwwroot/GeoIP.dat` that comes with YAF.NET. Without that file **Banned Countries** has no effect. Behind a reverse proxy, make sure the forum sees the real IP address of the visitors, see [Reverse proxy and Cloudflare](Reverse-Proxy-and-Cloudflare).

### Working with the lists

Each ban list page shows the number of entries next to the title and has these buttons:

* **Add New ...** - add an entry with a mask and (for IPs, emails and names) a **Reason:**.
* **Edit** / **Delete** - the buttons of each row, or right-click a row. Countries can only be deleted.
* **Search** (not on **Banned Countries**) - shows the entries whose mask contains the text; **Clear** shows all again.
* **Import ...** (Emails, IPs, Names, User Agents) - upload a `.txt` file with one entry per line. Only new and valid entries are added; the message says how many.
* **Export to Text File** (Emails, IPs, Names, User Agents) - downloads the list, one entry per line.
* **Test** (Emails, IPs, Names, User Agents) - opens a box where you enter a value, e.g. `192.0.2.10` or `name@example.com`, and shows which bans match it, with the same rules as the real check. Use it to check a new mask, or to find out why someone can't register or open the forum.

On **Banned IPs** each address links to the IP info page (**IP Info Page URL:** in the host settings, tab **Features**, section **Geolocation Settings**), and each row shows the reason, the date and the user who added it.

### Import lists from StopForumSpam.com

Instead of asking an external service on each registration, you can import the lists of StopForumSpam.com:

1. Download the lists (IP addresses, email addresses, user names) from [stopforumspam.com/downloads](https://www.stopforumspam.com/downloads/) and unzip them.
2. Open **Banned IPs**, click **Import Address(es)** and select the `.txt` file. Do the same with the email list on **Banned Emails** (**Import Email(s)**) and, if you want, the name list on **Banned Names** (**Import Name(s)**).

> [!WARNING]
> Imported names and email addresses are regular expressions that are searched anywhere in the value. A short name in a name list (e.g. `john`) blocks every user name that contains it. Prefer the IP and email lists, and try a few values with **Test** after an import.

### Import the AbuseIPDB blacklist

[AbuseIPDB](https://www.abuseipdb.com) publishes a blacklist of IP addresses that were reported for abuse.

1. Create a free account on AbuseIPDB and an API key.
2. Enter the key in **Host > Host Settings**, tab **Features**, section **Geolocation Settings**, **AbuseIPDB API Key:**, and save.
3. Open **Admin > Spam Protection > Banned IPs** and click **Import Blacklist from AbuseIPDB**. The button is only shown when the key is set.

The import asks AbuseIPDB for up to 10,000 of the most reported addresses (confidence score of at least 55) and adds the ones that are not in the list yet; the reason of each entry shows the score. If the list can't be loaded (e.g. a wrong key), an error message shows the reason. Repeat the import from time to time, the blacklist changes every day.

## Spam Event Log

**Admin > Spam Protection > Spam Event Log** shows only the spam entries of the event log:

* bots detected at the registration and in the profile
* spam posts
* users reported to StopForumSpam.com
* IP bans set and lifted, and requests blocked by the IP, user agent or country bans (only when **Allow log Banned IP actions:** is on, host settings tab **Logs**)

Each entry shows the message, the user, the IP address (with a link to the IP info page), the URL and the user agent. Choose a period with **Start Date** and **End Date** and click **Apply**. **Delete** removes one entry, **Clean Up** removes all spam entries of the board. How long entries are kept is set in the host settings, tab **Logs** (see [Host Settings](Admin-Host-Settings)).

## Remove a spammer

When a spammer got through, open the user in **Admin > Users and Roles > Users** and go to the tab **User Kill & Ban**:

1. Choose what to ban: **Ban IP Addresses of User?**, **Ban Email Addresses of User?**, **Ban User Name of User?**.
2. Turn on **Report User as BOT to StopForumSpam.com** to help other forums. This option is only shown when the **StopForumSpam.com API Key:** is set and the user has known IP addresses.
3. Choose **Suspend or Delete this Account?** and confirm. All posts of the user are deleted.

See [Users, roles and permissions](Admin-Users-Roles-and-Permissions) for more about users.

> [!NOTE]
> Here the name and email address are added to the ban lists as they are, so they work as regular expressions (see the note in [The ban lists](#the-ban-lists)). Check **Banned Names** afterwards if the name is short or common, and change the mask to `^name$` if needed.

## See also

- [Host Settings](Admin-Host-Settings)
- [Board Settings](Admin-Board-Settings)
- [Users, roles and permissions](Admin-Users-Roles-and-Permissions)
- [Private forum](Setup-a-Private-Forum---Admin-has-to-approve-new-Users)
- [Reverse proxy and Cloudflare](Reverse-Proxy-and-Cloudflare)
- [Admin Guide](Admin-Guide)
