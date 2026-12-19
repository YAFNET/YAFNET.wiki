# Admin Guide

This guide is for the administrators of a YAF.NET v4 forum. This page explains who can open the admin area, where to find each page and what to do after the installation. Each part of the admin area has its own page, linked below.

For the members of your forum there is the forum help (**Help** in the header). It explains posting, private messages, the profile and the other end-user features. For moderators there is the [Moderator Guide](Moderator-Guide).

## Admins and host admins

YAF.NET has two kinds of administrators:

| | Admin | Host admin |
|---|---|---|
| Who | Every member of a role with **Is Admin** turned on (**Admin > Users and Roles > Roles**). After the installation this is the role *Administrators*. | A user with the **Host Admin** switch turned on (**Edit User > User Details**). The account you create in the installation wizard is a host admin. |
| Menu | **Admin** | **Admin** and **Host** |
| Admin pages | Only the pages the host admin allows them (see [Admin page access](#admin-page-access)) | All pages |

Only the host admin can:

- use the **Host** menu: **Host Settings**, **Boards**, **Admin Page Access**, **Languages**, **Database** (**DB Maintenance**, **Run SQL Query**, **Database Backup**) and **Restart App**. These pages can't be given to other admins.
- turn the **Host Admin** switch of a user on or off. A board admin doesn't see this switch.
- edit the account of a host admin. Other admins get an "access denied" message.

> [!NOTE]
> The **Host Admin** switch gives a user every right in the forum, including Run SQL Query and the database backup, which holds all users and password hashes. Turn it on only for people who also run the server. For everyone else, use an admin role and give them only the pages they need.

YAF.NET won't let you remove **Is Admin** from the last role that has it, because then the board would have no admins left. Members of an admin role can't be suspended or deleted from the admin pages either.

## Opening the admin area

Log in with an admin account. The header has two extra menus:

- **Admin**: the admin pages of the board. Only admins and host admins see it.
- **Host**: the host admin pages. Only host admins see it.

**Admin > Admin Index** opens the dashboard. Every admin page also has a breadcrumb that leads back to it.

## The admin menu

### Admin menu

| Section | Pages | Guide page |
|---|---|---|
| **Admin Index** | The dashboard (see below) | this page |
| **Community Health** (4.2.0+) | How active the community is and which topics wait for a reply | [this page](#community-health-420) |
| **Settings** | **Board Announcement**, **Board Settings**, **Settings History** (4.2.0+) | [Board Settings](Admin-Board-Settings) |
| | **Categories & Forums** | [Forums and Categories](Admin-Forums-and-Categories) |
| | **Replace Words**, **BBCode Extensions** | [Content](Admin-Content) |
| **Spam Protection** | **Spam Event Log**, **Spam Check Words**, **Banned Emails**, **Banned IPs**, **Banned Names**, **Banned User Agents**, **Banned Countries** | [Spam protection](Protect-YAF.NET-against-Spam-BOTS) |
| **Users and Roles** | **Custom Profile Definitions**, **Access Masks**, **Access Check** (4.2.0+), **Roles**, **Users**, **Ranks**, **Medals**, **Achievements** (4.1.0+) | [Users, Roles and Permissions](Admin-Users-Roles-and-Permissions) |
| | **Mail**, **Digest** | [Mail and Notifications](Admin-Mail-and-Notifications) |
| **Maintenance** | **User Attachments**, **Topic Tags** | [Content](Admin-Content) |
| | **Prune Topics**, **Restore & Delete Topics**, **Private Messages**, **Event Log** | [Maintenance](Admin-Maintenance) |

### Host menu (host admin only)

| Entry | Pages | Guide page |
|---|---|---|
| **Host Settings** | The tabs **Server Info**, **Host Setup**, **Features**, **Display**, **Adverts**, **Permission**, **Avatars**, **Cache**, **Search**, **Logs** | [Host Settings](Admin-Host-Settings) |
| **Boards** | Create, edit and delete boards | [Boards, Languages and Page Access](Admin-Boards-Languages-and-Page-Access#boards) |
| **Admin Page Access** | Choose which admin pages each board admin can open | [Boards, Languages and Page Access](Admin-Boards-Languages-and-Page-Access#admin-page-access) |
| **Languages** | The language files and the language editor | [Boards, Languages and Page Access](Admin-Boards-Languages-and-Page-Access#languages) |
| **Mail Queue** (4.2.0+) | The waiting, failed and sent mails | [Mail and Notifications](Admin-Mail-and-Notifications#mail-queue-420) |
| **Database** | **DB Maintenance**, **Run SQL Query**, **Database Backup** | [Maintenance](Admin-Maintenance), [Database backup](Database-Backup) |
| **Restart App** | Restarts the application (all boards) | [Maintenance](Admin-Maintenance) |

**Database Backup** only shows up when your server can make a backup. See [Database backup](Database-Backup).

## The Admin Index (dashboard)

**Admin > Admin Index** gives you an overview of the board you are logged in to:

| Part | What it shows |
|---|---|
| Version check | The installed version (**YAF.NET 4.x.x**). It also shows either **Up to date** or **A New Version is available!**. If a new version is out, a box at the top of the page has a **Download Upgrade Package** link. The forum checks the latest release on GitHub once a day. For updating, see [Update v4 to a newer v4](Upgrade-YAF.NET-v4.x.x). |
| Key figures | **Number of posts** (with **Posts per day**), **Number of topics** (with **Topics per day**), **Number of users** (with **Users per day**), **Number of forums** (with **Number of categories**), **Size of database** and **Board started**. Deleted topics and posts are not counted. |
| Mail queue warning (4.2.0+) | Only for host admins, when mails could not be sent or the mail server throttles the sending, with a link to **Host > Mail Queue**. See [Mail and Notifications](Admin-Mail-and-Notifications#mail-queue-420). |
| **Posts in the last 30 days** (4.2.0+) | A chart of the posts and the new topics of every day (approved and not deleted, updated every 10 minutes) |
| **Most active forums (30 days)** (4.2.0+) | The ten forums with the most posts in the last 30 days |
| **New user registrations by month** | A chart of the registrations in the last two years |
| **Task Manager** | The background tasks of the forum (for example the digest, the nightly backup, and since 4.2.0 *MailSendTask*, *ScheduledTopics* and *AutoLockTopics*), whether each one is **Running** or **Finished**, and how long it has been running |
| **User browser(s)**, **User platform(s)**, **User country(s)** | Charts of the browsers, operating systems and countries of the visitors who are online right now. The country chart only appears when the GeoIP country database (`GeoIP.dat` in `wwwroot`) is installed. |
| **Who is Online** | Each visitor (members, guests and search engine bots) with the page they are on, the IP address and its number of requests, the user agent and the referrer. The IP address links to an IP lookup service (set in [Host Settings](Admin-Host-Settings)). **Add Banned IP Address** bans the IP right away. |
| **Unverified Users** | The users who have registered but are not approved yet. For each one you can **Edit User**, **Resend Email Verification**, **Approve user** or **Delete user**. **Approve All** approves all of them. **Delete All More Than Days Old** deletes the unapproved users that registered more than the given number of days ago. |

> [!TIP]
> Check the **Unverified Users** list regularly. If many of them look like bots, see [Spam protection](Protect-YAF.NET-against-Spam-BOTS). If you want to approve every new member yourself, see [Private forum](Setup-a-Private-Forum---Admin-has-to-approve-new-Users).

## Community Health (4.2.0+)

**Admin > Community Health** shows how the community of the board did in the last **7**, **30** or **90 days**, compared with the same number of days before. A board admin needs the page in [Admin page access](#admin-page-access).

| Part | What it shows |
|---|---|
| Key figures | **New topics**, **Replies**, **Active posters** and **New members** with their change in percent, the topics that got a reply from another member (**Answered**), the topics **Answered within 24 hours** and the median **Time to the first reply**. Replies of the topic starter don't count as an answer. |
| **Topics without a reply, by age** | All open topics without a reply, from less than a day to more than 30 days old |
| **Waiting longest for a first reply** | The topics of the period that still have no reply, the oldest first |
| **Forums** | The new topics, the answered share and the time to the first reply of each forum |
| **Regulars who stopped posting** | Members with at least 5 posts in the period before and none since, with their last post and last visit. **Message** sends them a private message. |

> [!TIP]
> Start with **Waiting longest for a first reply**: new members often don't come back when their first topic gets no answer.

## Admin page access

A board admin can only open the admin pages that the host admin allows. The **Admin** menu only lists those pages. Other pages show **Host Admin permissions required!**

> [!IMPORTANT]
> A new admin can only open the **Admin Index**; its actions on users and banned IP addresses also need access to these pages. After you add a user to an admin role, open **Host > Admin Page Access**, pick the user, choose the pages they need and click **Save**.

How to do this is explained in [Boards, Languages and Page Access](Admin-Boards-Languages-and-Page-Access#admin-page-access).

## First steps after the installation

When the installation wizard is done, you are logged in as the host admin. Go through this list:

1. **Check the mail settings.** Registration mails, password resets and notifications are sent through the SMTP server set in `MailConfiguration` in the **appsettings.json** (see [Installation](Installation-YAF.NET-v4.x.x)). To check that sending works, use **Mail Testing** on **Admin > Users and Roles > Mail**. See [Mail and Notifications](Admin-Mail-and-Notifications).
2. **Set up the board.** In **Admin > Settings > Board Settings**, set the **Board Name**, the **Forum Email** (the sender address of the forum mails), the **Culture** (it also sets the language of the board) and the **Theme**. To use your own logo, see [Change the board logo](Change-Board-Logo). To change the look of the forum, see [Themes](Customization). Details: [Board Settings](Admin-Board-Settings).
3. **Choose how people register.** The registration and login options are under **Host > Host Settings > Host Setup**. See [Host Settings](Admin-Host-Settings). For a forum where you approve every new member, see [Private forum](Setup-a-Private-Forum---Admin-has-to-approve-new-Users).
4. **Create your categories and forums.** A new board comes with a *Test Category*, a *Test Forum* and a welcome topic. Rename or delete them, then add your own in **Admin > Settings > Categories & Forums**. See [Forums and Categories](Admin-Forums-and-Categories).
5. **Set up the roles and permissions.** A new board has the roles *Administrators*, *Registered Users* and *Guests*, and the access masks from *Admin Access* to *No Access*. Decide what guests can see, add roles (for example moderators) and set the access of each role in each forum. See [Users, Roles and Permissions](Admin-Users-Roles-and-Permissions).
6. **Turn on the spam protection.** Do this before you open the registration to the public. See [Spam protection](Protect-YAF.NET-against-Spam-BOTS).
7. **Set up backups.** Turn on the nightly backup (**Host > Database > Database Backup**) or use the backup of your hosting provider. See [Database backup](Database-Backup).
8. **Behind a proxy?** If the forum runs behind a reverse proxy or CDN (for example Cloudflare), set `TrustedProxies`. Otherwise all visitors get the IP address of the proxy, and IP bans and the spam checks don't work. See [Reverse proxy and Cloudflare](Reverse-Proxy-and-Cloudflare).
9. **Add more admins.** Put the people who help you into an admin role, or a moderator role for single forums. Then give each board admin their pages in **Host > Admin Page Access** (see [above](#admin-page-access)).
10. **Optional:** set up [push notifications](Push-Notifications), the [limits for new members](Admin-Host-Settings#new-members-420), the [warnings](Admin-Host-Settings#warnings-420) and the [moderation log and appeals](Admin-Host-Settings#moderation-log-and-appeals-420), and look through the other [BoardConfiguration settings](BoardConfiguration-Settings). To add your own pages, see [Plugins](Plugins).

If something doesn't work, see [Troubleshooting](Troubleshooting). Errors are listed in **Admin > Maintenance > Event Log**.

## See also

- [Board Settings](Admin-Board-Settings)
- [Host Settings](Admin-Host-Settings)
- [Forums and Categories](Admin-Forums-and-Categories)
- [Users, Roles and Permissions](Admin-Users-Roles-and-Permissions)
- [Moderator Guide](Moderator-Guide)
- [Content](Admin-Content)
- [Mail and Notifications](Admin-Mail-and-Notifications)
- [Maintenance](Admin-Maintenance)
- [Boards, Languages and Page Access](Admin-Boards-Languages-and-Page-Access)
- [Spam protection](Protect-YAF.NET-against-Spam-BOTS)
- [Database backup](Database-Backup)
- [BoardConfiguration Settings](BoardConfiguration-Settings)
