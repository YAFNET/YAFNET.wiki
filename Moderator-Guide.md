# Moderator Guide

This page is for the moderators of a YAF.NET v4 forum and for the admins who set up moderation. It explains the moderation queue, the tools to manage topics and posts, warnings, the moderation log and appeals, canned replies and moderator notes. The members find a shorter version in the forum help (**Help > Moderator Guide**).

## Who is a moderator

A user is a moderator of a forum when one of their roles has an access mask with **Moderator Access** in that forum, or when the user was added as a moderator of the forum. How to set this up: [Make someone a moderator of one forum](Admin-Users-Roles-and-Permissions#make-someone-a-moderator-of-one-forum) and [Forum moderators](Admin-Forums-and-Categories#forum-moderators). Admins are moderators of all forums.

Moderators see **Moderate** in the header. The page lists the forums they moderate with the number of **Unapproved Posts** and **Reported Posts**, and the links to **Moderate topics** of each forum, to **Canned Replies**, **Moderation Log** and **Appeals** (4.2.0+).

## The moderation queue

### Unapproved posts

In a pre-moderated forum (see [Moderation](Admin-Forums-and-Categories#moderation)) and for users with **Moderate all Posts** (see [Edit User](Admin-Users-Roles-and-Permissions#edit-user)) new posts are only shown after a moderator approved them. The moderators of the forum get an email for each post that waits.

Open **Moderate > Unapproved Posts** of the forum. Each post has **Approve Post** and **Delete Post**.

Since 4.2.0:

- **Bulk actions**: select posts (or **Select all on this page**) and click **Approve** or **Delete** to handle them at once.
- **The author of each post**: the number of posts, since when the author is a member, the badge **New member** while the [limits for new members](Admin-Host-Settings#new-members-420) apply, the number of [moderator notes](#moderator-notes-420) and, for admins and for moderators who may see IP addresses (**Allow Moderators View IPs:** in [Host Settings](Admin-Host-Settings#permission)), the IP address of the post.
- After each action the page reloads with the notice ("Post approved.", "Post deleted."), a reload of the page does not repeat the action.

### Reported posts

Members report posts with **Report** (who may report is set with **Report Post Permissions:** in the Host Settings). **Moderate > Reported Posts** shows each reported post with the reasons, who reported it and how often. Read the post (and its history, if it was edited), then edit or delete it, answer the author by private message (**Reply by private message to**) or do nothing, and click **Mark as resolved**. The author information is shown like for the unapproved posts.

## Managing topics

In a topic, **Manage Topic** (moderators only) has:

| Action | What it does |
|---|---|
| **Move Topic** | Moves the topic to another forum. It can leave a link in the old forum for some days (**Show Moved Topics:** in the Host Settings). |
| **Lock Topic** / **Unlock Topic** | No more replies (moderators can still reply). |
| **Delete Topic** | Deletes the topic. Admins can restore it in [Restore & Delete Topics](Admin-Maintenance#restore--delete-topics). |
| **Merge Topic** (4.2.0+) | Moves all posts of the topic into another topic, also in another forum you moderate. The posts are sorted by their dates. The watchers, the tags and the reply drafts go with them, the poll and the marked answer too if the other topic has none. The merged topic can stay as a link to the other topic for some days (**Leave a link to the other topic in this forum**); opening the link or the old address of the topic shows the other topic. This can't be undone. |
| **Split Topic** (4.2.0+) | Lists the posts of the topic: the selected posts are moved into a new topic (enter its forum and subject) or into another topic. The first post stays. **Split topic from here** in the menu of a post opens the page with this post and all following posts selected. |

**Moderate > Moderate topics** lists all topics of a forum: select several and lock, move or delete them at once.

Sticky topics and announcements are set with **Priority:** when the first post is written or edited. Since 4.2.0 they can end by themselves (**Pinned until**), and admins, moderators and members with **Priority Access** can schedule a new topic (**Publish later**): the background task *ScheduledTopics* publishes it at that time, until then it is listed under **My Drafts > Scheduled Topics**.

### Automatic locking (4.2.0+)

A forum can lock its topics automatically after some days without a post, or some days after a topic was solved (has a marked answer). This is set per forum by an admin, see [Moderation](Admin-Forums-and-Categories#moderation).

## Managing posts

The menu of a post (the three dots) has for moderators:

- **Edit** and **Delete** for the posts of all members. When you delete a post, **Delete all linked posts?** also deletes the replies to it. Admins can also erase posts permanently.
- **Move** moves the post to another topic or splits it into a new topic.
- **Warn User** (4.2.0+), see [Warnings](#warnings-420).
- **Make Wiki Post** / **Remove Wiki** (4.2.0+): every member who can reply and edit in the forum can then edit the post (not in a locked topic or forum, without the time limit for editing own posts). The subject and the tags of the topic stay with the topic starter and the moderators. The author of a post can make it a wiki post too.
- The history of an edited post shows its earlier versions, an earlier version can be restored.

Moderators can reply and edit in locked topics, and their posts are not checked by the spam protection.

## Warnings (4.2.0+)

A warning tells a member that a post broke the rules. It has points; when the active points of a member reach a limit, the member is suspended automatically.

1. Choose **Warn User** in the menu of the post.
2. Enter the **Reason**, the **Points** and **Points count for (days)** (preset from the host setting, 0: the points always count).
3. Keep **Tell the member in a private message** on to send the reason and the points to the member in a private message from you.
4. Click **Warn**.

The page also shows the earlier warnings of the member with their active points and how many points suspend the member. **Remove** takes a warning back, its points no longer count.

The member and the moderators see the warning below the post. When the warning makes the active points reach **Warning points that suspend a member**, the member is suspended for **Days of the suspension** and gets the suspension email. Only the warning that crosses the limit suspends, later warnings while the member is still above the limit don't suspend again.

Who can be warned: not guests, not admins and not yourself; other moderators only by admins. The warnings are kept when the post is erased (without the link to the post) and deleted with the user.

The limits are set by the host admin in **Host > Host Settings > Features > Warnings**, see [Host Settings](Admin-Host-Settings#warnings-420):

| Setting | Default |
|---|---|
| **Warning points that suspend a member** | `10` (0: warnings never suspend) |
| **Days of the suspension** | `7` |
| **Days the points of a warning count** | `30` (0: the points always count) |

## Moderation log (4.2.0+)

Every decision of a moderator about the post, topic or account of another member is written to the moderation log with its reason: deleted, restored, edited and moved posts, deleted, locked, unlocked, moved, merged and split topics, warnings, suspensions and their end. The member gets a notification. What you do with your own posts and topics is not logged.

Open it on the **Team** page or on **Moderate** with **Moderation Log**. Who sees what:

- **Members** see the actions in the forums they can read, by default without the name of the moderator ("A moderator").
- **Warnings and suspensions** are only shown to the member and the moderators.
- **Concerning me** lists the decisions about the own posts, topics and account.

The host admin sets who can see the log and whether it shows the names, see [Host Settings](Admin-Host-Settings#moderation-log-and-appeals-420).

> [!TIP]
> Always enter a reason when you delete a post or warn a member. The member reads it, and it prevents many appeals.

## Appeals (4.2.0+)

A member can appeal once against a decision, by default within 14 days (**Days to appeal** in the Host Settings), with **Appeal** in **Concerning me** of the moderation log.

The open appeals are on **Moderate > Appeals**. Another moderator of the forum decides, not the one who made the decision; appeals against suspensions are only decided by administrators. Administrators can decide every appeal that is not about themselves.

- **Accept** undoes the decision: the deleted post or topic is restored, the topic is unlocked, the warning is removed or the suspension ends. Moved, merged, split and edited posts and topics are not changed back, do that yourself if needed.
- **Reject** needs an **Answer**.

The member gets a notification with the answer.

## Canned replies (4.2.0+)

Canned replies are answers moderators give often, e.g. "Please use the search first" or the rules for signatures. They are managed on **Moderate > Canned Replies**: **Add canned reply** with a **Title** and the **Text** (BB code), edit or delete them. All moderators and admins of the board share them, a board can have up to 100.

On the reply page, the button **Canned Replies** next to the editor lists them; a click inserts the text at the cursor of the editor (both editors), so you can still change it. Members don't see the button. The quick reply has no canned replies.

## Moderator notes (4.2.0+)

On the profile of a member, admins and moderators find the card **Moderator notes**: short notes about the member, e.g. "Warned by PM about advertising, 12.03." Only admins and moderators see the card, not the member and not other members. Each note shows its author and the date; it can be deleted by its author or an admin. The moderation queue shows the number of notes next to the author of a post.

The notes are internal moderation data: they are not part of the data download of the member (**Download my data**).

## New members (4.2.0+)

Against spam bots and spammers, the host admin can limit what new members do (posts per day, no links, no private messages, no uploads), see [New Members](Admin-Host-Settings#new-members-420). The moderation queue marks their posts with the badge **New member**.

## See also

- [Admin Guide](Admin-Guide)
- [Forums and Categories](Admin-Forums-and-Categories) - pre-moderated forums, automatic locking and forum moderators
- [Users, Roles and Permissions](Admin-Users-Roles-and-Permissions) - suspend, ban and delete users
- [Host Settings](Admin-Host-Settings) - warnings, moderation log, appeals and new members
- [Spam protection](Protect-YAF.NET-against-Spam-BOTS)
