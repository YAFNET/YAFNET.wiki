# YAF.NET Features

* Written in C# and ASP.NET Core (YAF.NET v4: .NET 10 or .NET 11, YAF.NET v3: .NET Framework 4.8.1)
* Open source under the [Apache License 2.0](https://github.com/YAFNET/YAFNET/blob/master/LICENSE.md)
* 100% free

## Supported databases
* Microsoft SQL Server / SQL Server Express (2012 or later)
* MySQL / MariaDB
* PostgreSQL
* SQLite (with System.Data.SQLite, or with Microsoft.Data.Sqlite e.g. on ARM64)

## General features

* Unlimited boards, categories and forums
* User photo albums with automatic thumbnails
* Polls
* Events with a calendar: a topic can carry an event (date, location), members say they are going, download it for their calendar app (iCalendar), and the calendar page shows the events of all forums by month (4.2.0+)
* Real-time chat and private messages
* Real-time notifications
* Real-time updates: new topics and posts appear without reloading the page (also for guests)
* Browser push notifications and installable as Progressive Web App (PWA)
* Timestamps are displayed in relative time
* Drag & drop upload of multiple images and other files
* Mark topic(s) or forum(s) as read
* Reading offline: the watched topics, and any other topic you save, can be read without a connection; texts written offline are saved as drafts when you are online again (4.2.0+)
* WYSIWYG BBCode editor
* Multilingual support (also for RTL languages)
* Unicode (UTF-8) encoding
* RSS & Atom feeds for all pages (e.g. forums, topics, active discussions)
* Daily email digest
* Available as stand-alone application, [DNN](https://github.com/YAFNET/YAFNET-DNN) and [mojoPortal](https://github.com/YAFNET/YAFNET-mojoPortal) modules (v3 only) and integrated into your own application (NuGet packages)
* Stable and secure
* Great performance, even for forums with a large number of users and posts
* Instant full text search
* 29 included themes, 26 of them [Bootswatch themes](https://github.com/thomaspark/bootswatch)
* [Plugins](Plugins): add your own pages, menu links, controllers and event handlers without changing the forum (4.2.0+)

## Member management

* ASP.NET Identity
* User system with unlimited roles and permissions
* Rank system
* Role-specific colors
* Login with user name, display name or email and password
* Two-factor authentication (2FA)
* Passkeys: sign in without a password with fingerprint, face, device PIN or a security key (4.2.0+)
* Limits for new members: posts per day, no links, no private messages, no uploads until a number of posts or days (4.2.0+)
* New members see their limits, and when they end, at the top of the pages (4.2.0+)
* Warnings with points that suspend a member automatically (4.2.0+)

## Security

* Forums can be hidden from users without access
* Access rights based on roles or individual user accounts
* Email verification
* Ban lists for IP addresses, email addresses, user names, countries and user agents
* Bad word replacement
* Rate limiting and security headers
* Account lockout after failed logins, admins can unlock the account (4.2.0+)

## Spam protection
* Block spam messages and their users with the spam words list
* Automatically reject bots during registration via StopForumSpam.com and BotScout.com

See [Protect YAF.NET against spam bots](Protect-YAF.NET-against-Spam-BOTS).

## Forums

* Unlimited number of categories, forums and sub forums per board
* Permissions can be set per role or for individual users
* Product versions per forum: topics tell which version they apply to and are marked as outdated when a newer version is out (4.2.0+)
* Forum experts: the members with the most accepted answers and reactions in a forum get an "Expert" badge (4.2.0+)

## Topics

* Real-time topic and forum notifications
* New topics move to the top of the topic list and new replies appear on the last page of an open topic without reloading
* Topic and forum email notifications
* Shows the users who are viewing the topic
* New post indicator
* Printer-friendly topic view
* Tools to manage topics - edit, delete, move, lock, merge and split (4.2.0+), etc.
* Subscribe to a topic via Atom or RSS feed
* Topic timestamps are displayed in relative time, e.g. "4 minutes ago"
* The topic starter can mark a reply as the answer
* Show similar topic titles
* Topic tags
* Unread topics list, jump to the first unread post and mark a topic as unread again (4.2.0+)
* Scheduled topics (publish later) and sticky topics with an end date (4.2.0+)
* Automatic locking of topics after days without a post or after they were solved, per forum (4.2.0+)
* Conversations: a reply shows which post it answers, and the posts that reply to or quote each other can be read on their own page as a reply tree (4.2.0+)
* "Changed since your last visit": shows what was edited in a post since you read it, also when a quoted post was changed after the reply (4.2.0+)

## Posting & community

* Unicode emoji
* All common BBCodes
* Custom BBCodes
* WYSIWYG or standard (BBCode) editor for posts
* Attached images with modal image view
* Quick reply box
* Post preview
* Polls
* Post reporting - report posts to moderators
* User post count
* Thanks system
* Post timestamps are displayed in relative time, e.g. "4 minutes ago"
* Real-time notifications when a user is mentioned or quoted in a message
* Drafts of new topics and replies are saved automatically (also the quick reply) and restored when the page is opened again, "My Drafts" lists them (4.2.0+)
* Wiki posts that all members can edit (4.2.0+)
* Bookmarks for single posts with notes, "My Bookmarks" lists them (4.2.0+)

## Member features

* Member profile page
* Member list (with search)
* Optional theme selection per member
* Private messages
* Friends list
* Who's online
* Member signatures
* Favorite topics list
* User albums
* Reputation system with reputation bar
* Achievements (trophies) for posts, reactions and reputation, shown on the profile and up to 3 next to each post
* Medals for users and groups
* User read tracking
* User info hover cards
* "Known for" on the profile: the forums where the member has accepted answers and reactions (4.2.0+)
* Block other users
* Download my data: all data the forum keeps about the member as a ZIP file (JSON and the uploaded files) (4.2.0+)

## Avatar options

* Avatar galleries defined by the admin
* Custom avatars - users can upload an image or specify a URL
* Generated avatars for users without an avatar: the initials of the user name with a unique color, or (4.2.0+) identicon, pixel, marble, Bauhaus, rings, sunset or face

## Attachments

* Multiple attachments per message, allowed file types defined by the admin
* Attachments are stored on the file system
* Images can be attached directly to a message via drag & drop in the editor

## User settings

* Time zone, editor, language and theme
* Auto-watch topics the user has posted in
* Email notifications for new posts in forums or topics
* Block users

## Moderation

* Moderation queue with bulk approve / delete and information about the author (posts, member since, new member, moderator notes, IP) (4.2.0+)
* Reported posts
* Merge and split topics (4.2.0+)
* Warnings with points and automatic suspension (4.2.0+)
* Canned replies shared by the moderators (4.2.0+)
* Moderator notes on the profile of a member (4.2.0+)
* Public moderation log: the decisions of the moderators with their reason, the names of the moderators are hidden from the members by default (4.2.0+)
* Appeals: a member can appeal against a decision, another moderator decides and an accepted appeal undoes deletions, locks, warnings and suspensions (4.2.0+)

See the [Moderator Guide](Moderator-Guide).

## Web-based administration

* Edit user accounts
* Approve user accounts
* Anti-spam settings
* Board statistics and dashboard charts (posts and new topics of the last 30 days, most active forums (4.2.0+))
* Mass email to all users or a specific role
* Mail queue: mails are sent in the background and sent again when the mail server fails or throttles, with an hourly limit and a page to see and resend them (4.2.0+)
* Upload the board logo (also SVG) and create the favicon and the app icons from it (4.2.0+)
* Custom profile fields with a visibility setting (4.2.0+)
* Community Health: replies, response times, unanswered topics and regular posters who stopped posting, compared with the period before (4.2.0+)
* Access Check: shows what a member or a role can do in each forum, and why (4.2.0+)
* Settings History: who changed which setting and when, undo a whole save or restore a single value (4.2.0+)
* Mass user import / export
* Database maintenance
* Run SQL queries
* Database backup: nightly or on-demand zipped backups of the database, uploads and images to download (host admin, all four databases, see [Database Backup](Database-Backup))

## Task manager

* Prune Topics
* Private messages management
* Event log
* Restart the application

## Language

* 25 languages included
* Built-in language manager

## Search

* Internal full text search engine for advanced searching
* Quick search

## Help

* Customizable help guide included

## Support

* Free community support in the [YAF.NET support forum](https://forum.yetanotherforum.net/)
