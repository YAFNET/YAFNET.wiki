# Users, Roles and Permissions

This page explains who can do what in your forum and how you manage the members. You find the pages under **Admin > Users and Roles**: **Custom Profile Definitions**, **Access Masks**, **Access Check** (4.2.0+), **Roles**, **Users**, **Ranks**, **Medals** and **Achievements** (4.1.0+). (**Mail** and **Digest** are in the same menu section, see [Mail and Notifications](Admin-Mail-and-Notifications).)

A board admin only sees the pages the host admin allows them, see [Admin page access](Admin-Guide#admin-page-access).

## How permissions work

Three things decide what a member can do:

| What | Where | Decides |
|---|---|---|
| **Roles** | **Admin > Users and Roles > Roles** | Board-wide rights (admin, upload, download), limits (signature, albums), the name color, and which access mask the role has in each forum. Every user is a member of one or more roles. |
| **Access masks** | **Admin > Users and Roles > Access Masks** | A named set of rights *inside a forum*: read, post, reply, moderate and so on. A role gets one access mask per forum. |
| **Ranks** | **Admin > Users and Roles > Ranks** | A title for the user (for example *Newbie*, *Member*), more limits (signature, albums) and the name color. Every user has exactly one rank. |

### The rights in a forum

For each forum, a role has one access mask, for example *Member Access* in the forum "General" and *Read Only Access* in the forum "Announcements". You set them on the role (**Edit Role > Forum access**) or on the forum (**Admin > Settings > Categories & Forums**, edit the forum, **Access Masks**). Both show the same data. See [Forums and Categories](Admin-Forums-and-Categories).

### Several roles: the rights add up

A user who is a member of several roles gets, **in each forum, every right that any of their access masks grants**. There is no "deny": a role with *No Access* in a forum doesn't take away the access another role of the same user gives.

Example: Anna is in *Registered Users* (*Member Access* in all forums) and in *Helpers* (*Moderator Access* in the forum "Support"). In "Support" she can moderate, in all other forums she has the member rights.

> [!IMPORTANT]
> Because rights only add up, you can't lock a user out of a forum with an extra role. Remove the user from the roles that give the access instead. This is also why the [private forum](Setup-a-Private-Forum---Admin-has-to-approve-new-Users) setup moves users from one role to the other.

Besides the roles, a user can have their **own access mask** in a forum. An admin sets it on the moderation page of the forum (**Moderate** in the header, choose the forum, **Members** > **Invite User**: pick the user and an access mask). It adds up with the role access masks in the same way.

To see the result for a member or a role, use the [Access Check](#access-check-420) (4.2.0+).

The board-wide rights and limits combine like this:

| Right / limit | Comes from | Combined |
|---|---|---|
| Admin | Role (**Is Admin**) | Admin if any role has it |
| Upload and download of attachments | Role (**Upload Access**, **Download Access**) | Allowed if any role allows it. These are board-wide, not per forum. |
| Max number of chars in a signature | Roles and rank | The highest value of all roles and the rank |
| Albums and images per album | Roles and rank | The highest value of all roles and the rank |
| Signature BBCodes | Roles and rank | All BBCodes of the lists of all roles and the rank |
| Name color (style) | Roles and rank | The style of the role with the lowest **Priority** that has one; if no role has a style, the rank style |

> [!NOTE]
> YAF.NET v4 has no per-role or per-rank limits for private messages or attachments. Private messages are turned on or off for the whole board (**Host > Host Settings > Features**, **Allow Private Messages**). The maximum size of an upload is set for everyone (**Host > Host Settings > Host Setup**, **Max File Size**).

### Admins and moderators

- **Admin**: every member of a role with **Is Admin**. Admins get the **Admin** menu and, in the forums they can read, extra moderation abilities. The admin flag does **not** make a forum visible: what an admin can read still comes from the access masks. The default *Administrators* role has *Admin Access* in every forum for that reason. The host admin is set per user (**Edit User > User Details > Host Admin**), see [Admin Guide](Admin-Guide#admins-and-host-admins).
- **Moderator of a forum**: a user who has **Moderator Access** in that forum (through a role or an own access mask). They see **Moderate** in the header, can edit, move and delete all posts and topics of that forum, approve posts and handle reported posts. They are listed as moderators of the forum and get the moderator mails (see [Mail and Notifications](Admin-Mail-and-Notifications#what-mails-the-forum-sends)).
- The role switch **Is Forum Moderator** does **not** make anyone a moderator of a forum. It only gives a few extras: its members can always edit their signature (also when signatures are turned off) and can hide poll results (also when users aren't allowed to). Use **Moderator Access** in an access mask for real moderation rights.

### Guests

Visitors who are not logged in use the built-in **Guest** user, which is a member of the *Guests* role (the role with the guest flag). What guests can see and do is therefore the access mask of the *Guests* role in each forum. A new board gives guests *Read Only Access* in the test forum.

- The guest role's forum access is set on each forum (**Admin > Settings > Categories & Forums**, edit the forum, **Access Masks**). **Edit Role** doesn't show the forum list for the guest role.
- The guest flag can't be changed, and the guest role and the guest user can't be deleted. Never add real users to the guest role.
- To hide the whole forum from visitors, turn on **Require User Login** in **Host > Host Settings > Host Setup**.

### What a new board has

| Roles | Flags | Signature | Albums / images |
|---|---|---|---|
| *Administrators* | Is Admin, Upload Access, Download Access | 256 chars, `URL,IMG,SPOILER,QUOTE` | 10 / 120 |
| *Registered Users* | Is Start, Download Access | 128 chars, `URL,IMG,SPOILER,QUOTE` | 5 / 30 |
| *Guests* | Is Guest | 0 | 0 / 0 |

| Access mask | Rights |
|---|---|
| *Admin Access*, *Moderator Access* | All rights |
| *Member Access* | Read, Post, Reply, Vote, Edit, Delete |
| *Read Only Access* | Read |
| *No Access* | None |

The ranks are *Administration*, *Guest*, *Newbie* (the start rank, on the ladder), *Member* (ladder, 10 posts) and *Advanced Member* (ladder, 30 posts).

> [!NOTE]
> *Registered Users* can't upload attachments on a new board. To allow it, turn on **Upload Access** on the role.

## Roles

**Admin > Users and Roles > Roles** lists the roles of the board. Each row shows the badges **Admin**, **Moderator** (the **Is Forum Moderator** switch), **Start group** and **Guest**, the description, the priority, the signature and album limits and the **Upload** / **Download** rights. The button with the number opens the user list filtered to the members of the role.

- **New Role** creates a role. **Edit** opens it. **Delete** removes the role, its forum access and its medals; the members lose the role (and its name color). The guest role and roles with **Is Admin** can't be deleted.
- **Provider Roles** (only shown if there are any): roles of the login system that have no YAF role on this board, for example from another board or an integration. **Add to YAF** creates a role from it and opens it for editing; **Delete** deletes it from the login system.

> [!WARNING]
> After **Add to YAF**, check the **Forum access** of the new role before you add members. Set the access masks you want (**Set all forums to** helps).

### Edit Role

| Field | Description |
|---|---|
| **Name** | The name of the role. It must be unique on the board. Renaming keeps the members. |
| **Priority** | A number. Roles are listed in this order, and for the name color the role with the lowest priority wins. |
| **Description** | Shown in the role list. |
| **Is Start** | New users become members of every role with this switch. At least one role should have it, otherwise new users have no role. |
| **Is Forum Moderator** | Small extras only (see [Admins and moderators](#admins-and-moderators)). It doesn't give moderation rights in a forum. |
| **Is Admin** | The members are admins of the board. YAF.NET doesn't let you remove it from the last role that has it. |
| **Upload Access** | The members can upload attachments (board-wide). |
| **Download Access** | The members can download attachments (board-wide). |
| **Max number of chars in a user signature** | `0` means no signature from this role. The highest value of the user's roles and rank counts. |
| **User signature BBCodes** | Comma separated BBCodes allowed in signatures, for example `URL,IMG,QUOTE`. See the table above for how the lists of several roles combine. |
| **User Albums Number** | How many albums a member can create. |
| **Album Images Number** | How many images each album can hold. |
| **Style** | CSS for the user name, for example `color: green; font-weight: bold`. The preview below shows it. Shown when **Use styled nicks** is on (**Host > Host Settings > Features**). |
| **Initial Access Mask** | Only for a new role: the access mask the role gets in all forums. |
| **Forum access** | For an existing role: the access mask in each forum, grouped by category. **Set all forums to** changes all of them at once; the changes are saved with **Save**. |

The guest role shows a note instead of the guest flag; its flag can't be changed.

## Access Masks

**Admin > Users and Roles > Access Masks** lists the access masks with a column for each right and **Used by** (how many roles and users use the mask). A mask that is in use can't be deleted: first give the roles and users another mask.

### Edit Access Mask

| Field | Description |
|---|---|
| **Name** | The name shown in the access mask lists. |
| **Order** | The sort order (0 to 32767). |
| **Presets** | **No access**, **Read only**, **Member** and **Moderator** set the switches below to the rights of the default masks. |

The rights:

| Right | Allows |
|---|---|
| **Read Access** | Reading topics and posts. Without it the forum is not accessible (and hidden if the forum has **Hide if no access**). |
| **Post Access** | Starting new topics. |
| **Reply Access** | Replying to topics. |
| **Priority Access** | Changing the priority of a topic (Normal, Sticky, Announcement). |
| **Poll Access** | Creating polls. |
| **Vote Access** | Voting in polls. |
| **Moderator Access** | Moderating the forum: editing and deleting all posts and topics, and the other moderation tools. |
| **Edit Access** | Editing one's own posts. |
| **Delete Access** | Deleting one's own posts. |

Uploading and downloading attachments are not part of the access mask; they are the **Upload Access** and **Download Access** switches of the role.

## Access Check (4.2.0+)

**Admin > Users and Roles > Access Check** answers questions like "Why can't Anna post in this forum?". Enter a user name or display name and click **Check member**, or choose a role and click **Check role**. The **Access Check** buttons on **Edit User** and **Edit Role** open the page for that user or role.

- **The summary** shows the roles of the member (click a role to check it), how many forums the member can read and whether the roles allow uploads and downloads. It also tells you when the member is suspended or not approved yet, or when the [limits for new members](Admin-Host-Settings#new-members-420) apply.
- **The table** lists all forums with the nine rights of the access masks.
- **Click a forum** to see why: for each right, the access masks that give it (from the roles and the member's own access mask). It also explains when the forum is invisible to the member because no mask applies, when it is locked and when it is moderated.

The check of a role shows only what this role gives. The other roles and the own access masks of a member can give more.

The page only shows the rights, it doesn't change anything and doesn't sign you in as the member.

## Users

**Admin > Users and Roles > Users** lists the users of the board with avatar, name, e-mail, posts, join date and last visit. Badges show **Guest**, **Host admin**, **User Disabled**, **Not Approved** and **Suspended until ...**.

### Search and filter

Click **Filter** to search:

| Filter | Description |
|---|---|
| **User Name Contains** | Part of the user name or display name |
| **Email Contains** | Part of the e-mail address |
| **Role** | Only members of this role |
| **Rank** | Only users with this rank |
| **Filter by join date since** | Users who joined since your last visit, in the last hour ... last month, or **Show All** |
| **Show only suspended users?** | Only users with a suspension |
| **Show** | Users per page |

**Search** applies the filter, **Clear** resets it.

There is no filter for unapproved users. They have the **Not Approved** badge, and the **Unverified Users** list on the **Admin Index** shows all of them (see [Admin Guide](Admin-Guide#the-admin-index-dashboard)).

### Buttons

| Button | Description |
|---|---|
| **New User** | Opens **Register User** (see below). |
| **Import User(s)** | Imports users from a file (see below). |
| **Export All User(s) as XML** | Downloads all users of the board as an XML file. It contains personal data (e-mail addresses, IP addresses), so store it safely. |
| **Tools** > **Lock inactive accounts** | Locks all accounts whose last visit is more than the given number of years ago. A locked account is set to not approved and disabled, and its logins end; its posts are kept. Admins and your own account are not locked. |

### Bulk actions

Tick the users (or **Select all on this page**). A bar with the actions appears:

| Action | Description |
|---|---|
| **Approve** | Approves the selected users. They get the welcome notification (see [Mail and Notifications](Admin-Mail-and-Notifications#what-mails-the-forum-sends)). |
| **Suspend** | Suspends them for a number of days, hours or minutes, with an optional reason. They get a suspension mail. |
| **Remove suspension** | Ends their suspension. They get a mail. |
| **Roles** | **Add to role** or **Remove from role**. A user keeps at least one role; the last role is not removed. |
| **Delete** | Deletes the accounts (see [Delete a user](#delete-a-user)). |

The guest, host admins and your own account can't be selected. **Suspend** and **Delete** skip members of admin roles. The message after the action says how many users were skipped.

### Import users

**Import User(s)** accepts:

- an **XML** file as created by **Export All User(s) as XML**, or
- a **CSV** file whose first line has the column names. `Name` and `Email` are required. Optional columns are `RealName`, `Blog`, `Location`, `City`, `Interests`, `Homepage`, `Occupation`, `Gender`, `Birthday`, `Country`, `Region` (country and region codes), `Timezone`, `LanguageFile`, `Culture` and `ThemeFile`.

```csv
Name,Email,RealName,Country
jane,jane@example.com,Jane Doe,DE
john,john@example.com,John Smith,US
```

Users whose name or e-mail already exists are skipped. Each imported user is approved, becomes a member of the **Is Start** roles and gets an e-mail with a generated password (template `NOTIFICATION_ON_REGISTER`), so make sure mail sending works before you import.

### Register User

**New User** opens **Create New User**:

| Field | Description |
|---|---|
| **User Name**, **Email**, **Password**, **Confirm Password** | The account. The same rules as on the registration page apply (name length, banned names, password rules). |
| **Approve right away** | On: the user can log in at once, no mail is sent. Off: the user gets a mail to verify the address and is not approved until they do. |

After **Register User**, the new user opens in **Edit User**. The user gets the **Is Start** roles and the start rank like a normal registration.

### Approve new users

New members confirm their e-mail address with the link in the verification mail; that approves them. If they don't, you can approve them yourself:

- **Admin Index** > **Unverified Users**: **Approve user**, **Approve All**, **Resend Email Verification**, or **Delete user** / **Delete All More Than Days Old**.
- **Users**: tick the users and click **Approve**.
- **Edit User > User Details**: **Approve user**.

Approving sends the welcome notification if it is turned on (**Host > Host Settings > Host Setup**, **Send User Welcome Notification**).

To check every new member yourself before they can read the forums, see [Private forum](Setup-a-Private-Forum---Admin-has-to-approve-new-Users). To get a mail for each registration, enter your address in **Admin > Settings > Board Settings > Send Email Notification On User Register to Emails**.

## Edit User

Click a user name (or **Edit**) in the user list. The header shows the user with their badges and **View profile**. The tabs:

| Group | Tab | Description |
|---|---|---|
| Account | **User Details** | Name, display name, e-mail, join date and last visit (read only). The number of **Failed Logins:** and whether the account is **Locked Out:** (after 10 failed logins, with the time the lockout ends); **Unlock** resets the failed logins and ends the lockout (4.2.0+). The status (**Is Guest**, **User Disabled**, or **Not Approved** with **Approve user**). **Rank**: the user's rank. **Moderate all Posts**: every post of the user needs approval by a moderator. **Exclude from Active Users**: the user isn't shown in the active user lists. **Host Admin** (only for host admins): makes the user a host admin. |
| | **User Roles** | The roles of the user as switches. **Send User Notification?** mails the user the roles that were added or removed. A user keeps at least one role: saving without any role is refused. |
| | **User Password** | Set a new password. **Send Email Notification** mails the new password to the user. Not shown for the guest. |
| Profile | **User Profile** | The profile fields (display name, real name, birthday, location, homepage, interests, ...) and the custom profile fields. |
| | **User Settings** | E-mail address, language, theme, page size, **Hide me from active users** and the activity stream. |
| | **User Avatar** | Upload, choose or delete the avatar. |
| | **User Signature** | Edit the signature (with the limits of the user's roles and rank). |
| Content | **Attachments** | The user's attachments; tick and **Delete Attachment(s)**. |
| | **User Reputation** | The points: **Set Points**, **Add Points**, **Remove Points**. |
| Moderation | **User Suspend** | The current suspension and a new one (see below). Not shown for the guest. |
| | **User Kill & Ban** | Delete all posts, ban and delete or suspend (see below). Not shown for the guest. |

### Suspend a user

A suspended user can't use the forum: every page shows the suspension message with the reason and the end date. The suspension ends by itself at the end date. Since 4.2.0 members are also suspended automatically when their warnings reach the warning points of the forum, see [Warnings](Moderator-Guide#warnings-420).

1. Open **Edit User > User Suspend** (or tick users in the list and use **Suspend**).
2. Enter a **Suspend Reason** (the user sees it) and the duration in days, hours or minutes.
3. Click **Suspend**. The user gets a mail with the reason and the end date.

**Remove Suspension** ends it early; the user gets a mail. Members of admin roles, host admins and the guest can't be suspended. To log each suspension in the Event Log, turn on **Allow log when users suspended or un-suspended** (**Host > Host Settings > Logs**).

### Delete a user

**Delete** in the user list (or the bulk action) deletes the account. The topics and posts are kept and shown as posts of a guest with the user's name. Private messages, albums, avatar, friends and thanks of the user are deleted. This can't be undone. You can't delete yourself, the guest, admins or host admins.

### Kill & Ban (spammers)

**Edit User > User Kill & Ban** removes a spammer completely:

| Option | Description |
|---|---|
| **IP Addresses** | The IP addresses the user posted from (with a lookup link). |
| **Ban Email Addresses of User?** | Adds the e-mail address to **Banned Emails**. |
| **Ban IP Addresses of User?** | Adds the IP addresses to **Banned IPs**. |
| **Ban User Name of User?** | Adds the name to **Banned Names**. |
| **Suspend or Delete this Account?** | **Delete Account**, or **Suspend this account for 5 years** (no mail is sent). |
| **Posts of the user that are deleted:** | How many posts the user has (**View All** opens them in the search). These posts are **always** deleted by **Kill User and Ban**. |
| **Report User as BOT to StopForumSpam.com** | Only shown when a StopForumSpam API key is set. |

**Kill User and Ban** asks for confirmation; the bans and the deleted posts can't be undone. Admins and the guest can't be killed. See [Spam protection](Protect-YAF.NET-against-Spam-BOTS).

## Ranks

**Admin > Users and Roles > Ranks** shows the **Rank ladder** (the ranks users climb with their posts, with the post count of each step) and the **Other ranks**, which only an admin gives (**Edit User > User Details > Rank**). The **Start rank** has a badge. The user button opens the user list filtered to the rank.

A rank can't be deleted while users have it, and the start rank can't be deleted.

### Edit Rank

| Field | Description |
|---|---|
| **Name**, **Description** | The title shown with the user. |
| **Priority** | The sort order of the ranks. |
| **Is Start** | New users get this rank. Only one rank is the start rank: turning it on removes the flag from the current start rank. |
| **Is Ladder Group** | The rank is part of the ladder. |
| **Minimum Posts** | The posts needed to reach this ladder rank. |
| **Max number of chars in a user signature**, **User signature BBCodes**, **User Albums Number**, **Album Images Number** | Limits like on the role. The higher value of the rank and the roles counts. |
| **Style** | CSS for the user name. A role style wins over the rank style. |

How the ladder works: when a user's post is counted and their current rank is a ladder rank, they get the ladder rank with the highest **Minimum Posts** they have reached. Posts in forums that don't count posts don't count. A user with a rank that isn't on the ladder (for example one you gave by hand) is never promoted.

## Medals

**Admin > Users and Roles > Medals** lists the medals by category, with the number of users and roles that have each medal. Deleting a medal removes it from all users and roles.

### Edit Medal

| Field | Description |
|---|---|
| **Name** | The name of the medal. |
| **Category** | Groups the medals in the list. |
| **Description** | What the medal is for. |
| **Medal Image** | An image from `wwwroot/images/Medals`. Put your own images there. |
| **Show Message** | Shows the medal message with the medal. |
| **Message** | The default message. |
| **Allow Hiding** | Allows hiding the medal for single users or roles with **Hide** of the award. |

After you saved the medal, the page shows who has it:

- **Individual Medal Holders** > **Add User**: pick the **User**, optionally a **Message** and **Sort Order** that override the defaults, and **Hide**. The user gets a mail when the medal is awarded the first time.
- **Medal Group Holders** > **Add Group**: the same for a **Group** (role). All members of the role show the medal.

Medals are shown in the user profile and, if **Show Medals** is on (**Host > Host Settings > Display**), with the posts.

## Achievements (4.1.0+)

Members unlock achievements (trophies) automatically with their posts, topics, reactions, membership days and reputation. **Admin > Users and Roles > Achievements** lists them by what they count, with the number of members who have each one. A board starts with a set of default achievements.

| Field | Description |
|---|---|
| **Name**, **Description**, **Icon** | What the members see. |
| **Counts**, **Goal** | What is counted and the number that has to be reached. |
| **Second goal counts**, **Second goal** | Optional: both goals have to be reached. |
| **Points** | The achievement points the member gets. |
| **Rarity** | How rare the achievement is; it sets the color of the trophy. |
| **Active** | Inactive achievements can't be unlocked and aren't listed. Members who have one keep it. |

**Check all members** awards the achievements to all members who have already reached them, e.g. after you added a new one. To turn the achievements off, use **Enable Achievements** (**Host > Host Settings > Display**).

## Custom Profile Definitions

**Admin > Users and Roles > Custom Profile Definitions** adds your own fields to the user profile, for example "Company" or "Favorite team". The list shows how many users have a value for each field. Deleting a field also deletes the values of the users.

**Add New Definition** (or **Edit**):

| Field | Description |
|---|---|
| **Name** | The label of the field. |
| **Data Type** | **Text**, **Number** or **Check** (a checkbox). |
| **Length** | The maximum length of the value. |
| **Show in User Info** | Shows the value in the user info next to each post. |
| **Visible to** (4.2.0+) | Who sees the value in the profile and in the user info of the posts: **Administrators only**, **Registered Users** or **All Users** (the default). The member always sees the own value. The list shows the setting of the fields that are not visible to all users. |
| **Show on Register Page** | Asks for the field on the registration page. |
| **Required** | The field must be filled. |
| **Default Value** | Pre-filled in the field when the user has no value yet. Useful for required fields. |

Users fill the fields in their profile; admins in **Edit User > User Profile**. The values are shown in the user profile.

## How to ...

### Make someone a moderator of one forum

1. **Admin > Users and Roles > Access Masks**: check that there is a mask with **Moderator Access** (the default *Moderator Access* has all rights).
2. **Admin > Users and Roles > Roles** > **New Role**, for example "Support Moderators". Set **Initial Access Mask** to *No Access* and click **Save**.
3. Open the role again. Under **Forum access**, set the forum "Support" to *Moderator Access*. Click **Save**.
4. **Admin > Users and Roles > Users**, open the user, **User Roles**: turn on "Support Moderators", **Save**.

The user keeps their other roles, so they still have their member rights in the other forums. For a single person you can also give the user their own mask: **Moderate** in the header, choose the forum, **Members** > **Invite User**, pick the user and *Moderator Access*.

### Approve new users before they can post

See [Approve new users](#approve-new-users). For a forum where new members can't read anything until you approve them, follow [Private forum](Setup-a-Private-Forum---Admin-has-to-approve-new-Users).

### Make a forum read-only for members

Open the forum (**Admin > Settings > Categories & Forums**, edit the forum) and set **Access Masks** for *Registered Users* to *Read Only Access*. Keep *Moderator Access* or *Admin Access* for the roles that should still post. Remember that rights add up: if a user is also in another role with post rights in that forum, they can still post.

### Hide a forum from guests

Set the access mask of *Guests* in that forum to *No Access* and turn on **Hide if no access** on the forum.

### Give a role longer signatures or more albums

Edit the role and raise **Max number of chars in a user signature**, **User Albums Number** or **Album Images Number**. The highest value of the user's roles and rank counts, so the other roles don't limit it. For signature BBCodes, enter the full list on the role with the most rights (the lists are not merged). Albums must be turned on (**Enable Album Feature**, **Host > Host Settings > Host Setup**).

### Let a role upload attachments

Edit the role and turn on **Upload Access**. It applies in all forums where the user can post or reply. There is no per-role attachment size or count; the size limit for everyone is **Max File Size** (**Host > Host Settings > Host Setup**).

### More private messages for a role

Not possible: v4 has no private message limits per role or rank. Private messages are on or off for all users (**Allow Private Messages**, **Host > Host Settings > Features**).

### Give someone admin rights

Add the user to a role with **Is Admin** (for example *Administrators*). Then, as host admin, give them their pages in **Host > Admin Page Access** (see [Boards, Languages and Page Access](Admin-Boards-Languages-and-Page-Access#admin-page-access)); a new admin has no pages until you do.

## See also

- [Admin Guide](Admin-Guide)
- [Forums and Categories](Admin-Forums-and-Categories)
- [Mail and Notifications](Admin-Mail-and-Notifications)
- [Host Settings](Admin-Host-Settings)
- [Boards, Languages and Page Access](Admin-Boards-Languages-and-Page-Access)
- [Private forum](Setup-a-Private-Forum---Admin-has-to-approve-new-Users)
- [Spam protection](Protect-YAF.NET-against-Spam-BOTS)
