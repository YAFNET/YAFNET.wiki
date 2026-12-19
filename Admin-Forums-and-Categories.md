# Categories and Forums

This page explains how you set up the structure of your board: the categories, the forums and sub forums in them, their order, their settings and who can access and moderate them.

Everything is on one page: **Admin > Settings > Categories & Forums**.

> [!NOTE]
> A host admin can always open this page. Another admin needs the pages **Categories & Forums**, **Add/Edit Forum**, **Add/Edit Category** and **Delete Forum** in [Admin Page Access](Admin-Boards-Languages-and-Page-Access#admin-page-access). The edit pages are separate pages there.

## How a board is structured

```
Category                 e.g. "General"
├── Forum                e.g. "Announcements"
├── Forum                e.g. "Support"
│   └── Sub forum        e.g. "Installation"
│       └── Sub forum    (any depth)
└── Forum (Remote URL)   a link to another site
```

- A **category** groups forums. It has no topics of its own.
- A **forum** belongs to exactly one category and holds the topics.
- A **sub forum** is a forum with a **Parent Forum**. On the board index it is listed under its parent forum. Sub forums can have sub forums of their own.

## The Categories & Forums page

The page shows one card per category, in the order of the board, with its forums as a tree. The header shows the number of categories and forums.

Each forum row shows:

- The name and the description.
- Badges: **Locked**, **Moderated**, **Posts not counted** (the forum has **No posts count** on), **Link** (the forum has a **Remote URL**).
- The number of topics and posts and the time of the last post (not for link forums).
- The buttons **Edit**, **Copy** and **Delete**. Right-click a row for the same actions plus **New Category** and **New Forum**.

Each category card has the buttons **New Forum** (a new forum in this category), **Edit** and **Delete**. An inactive category is marked **Inactive**.

At the top you find **New Category**, **New Forum** and the **Tools** menu.

## Categories

### Create or edit a category

Click **New Category**, or **Edit** on a category card.

| Setting | Description |
|---|---|
| **Category Name:** | The name shown on the board index. It must be unique in the board. |
| **Sort Order:** | The position of the category; lower numbers come first. A new category gets the highest sort order + 1, so it is added at the end. You can also change the order by drag and drop (see [Change the order](#change-the-order)). |
| **Category Image:** | An optional image shown next to the category name. The list shows the image files in the folder `wwwroot/images/Categories`; see [Images](#category-and-forum-images). |
| **Active** | Only active categories are shown. Turn it off to hide the category **with all its forums** from everybody (admins too) without deleting anything. The category stays in the admin list, marked **Inactive**. |

### Delete a category

Only an **empty** category can be deleted. As long as a category has forums, its **Delete** button is disabled; the tooltip says why. Move the forums to another category first (**Edit** the forum and change its **Category:**), or delete them.

### Category and forum images

The image lists show the image files in these folders of the application:

| Image | Folder |
|---|---|
| Category images | `wwwroot/images/Categories` |
| Forum images | `wwwroot/images/Forums` |

There is no upload on these pages: copy the image files into the folder (with FTP, `docker cp`, ...), then they are in the list. With `StaticFilesRoot` or `MultiBoardFolders` the folders are in a sub folder of `wwwroot`, see [BoardConfiguration Settings](BoardConfiguration-Settings#files-and-folders).

## Forums

### Create a forum

1. Create a category first, if there is none (**New Forum** is only shown when the board has a category).
2. Click **New Forum** at the top (or the **+** button of a category card to create it in that category).
3. Enter at least the **Name:** and the **Description:**, choose the **Category:** and, for a sub forum, the **Parent Forum:**.
4. Check the **Access Masks** of the roles (see [Access per role](#access-per-role)).
5. Click **Save**.

**Copy** on a forum row opens a new forum with all settings and access masks of that forum. Change the name (or the category): the name must be unique in the category.

### Forum settings

The **Add/Edit Forum** page has these sections.

#### General

| Setting | Description |
|---|---|
| **Name:** | The name of the forum. It must be unique in its category. A **new** forum also may not have the name of any other forum of the board, unless the host admin turned on **Allow Forums With Same Name:** (**Host Settings > Permission**, see [Host Settings](Admin-Host-Settings)). |
| **Sort Order:** | The position among the forums of the same level; lower numbers come first. A new forum gets the highest sort order of the board + 1, so it is added at the end. Drag and drop is easier (see [Change the order](#change-the-order)). |
| **Description:** | Required. Shown under the forum name on the board index and as the tooltip of the forum link. |
| **Category:** | The category of the forum. Changing it reloads the page, because the list of parent forums depends on the category. This is also how you **move a forum to another category**. |
| **Parent Forum:** | Makes the forum a sub forum of another forum of the same category. **None** makes it a top level forum. A forum can't be its own parent or the sub forum of one of its own sub forums. |

#### Options

| Setting | Default | Description |
|---|---|---|
| **Locked:** | off | Nobody can start topics or reply in the forum, and users can't edit, delete or attach files to their posts in it. Moderators of the forum still can. The forum shows a lock icon. Use it to close a forum but keep it readable. |
| **Hide if no access:** | **on** for a new forum | Users without **Read Access** don't see the forum at all. When it is off, they see the forum in the list with the text **(No Access)**, but can't open it. |
| **No posts count:** | off | Posts in this forum don't count for the users' post counts (and so not for ranks that depend on the number of posts). Useful for test, game or off-topic forums. Whether these posts are shown in **Active Discussions** is set with **Show 'no-count' Forum Posts in Active Discussions:** (**Host Settings > Display**). In the admin list the forum has the badge **Test**. |
| **Remote URL:** | empty | Turns the forum into a link: on the board index the forum name links to this URL (opened in a new tab, with an external link icon), without topics or post counts. Only users with **Read Access** see the link. Leave it empty for a normal forum. |

#### Moderation

| Setting | Description |
|---|---|
| **Pre-moderated:** | New posts must be approved by a moderator before other users see them. The moderators of the forum get an email for each post that needs approval, and approve or delete it under **Moderate** in the header. Posts of admins and of the moderators of the forum are approved right away. |
| **Moderate only new Topics but not Replies?** | Only the first post of a new topic needs approval; replies are published right away. |
| **Moderate all Posts or only until a User reaches x amount of Posts** | With **Moderate all Posts** on, every post is moderated. Turn it off and enter a number to moderate only users with fewer posts than that number; once a user has written that many posts, their posts are approved automatically. Posts of guests are always moderated. |

The two last options are only shown when **Pre-moderated:** is on.

Automatic locking (4.2.0+), also in this section:

| Setting | Description |
|---|---|
| **Lock topics after days without a post** | Topics without a new post for this number of days are locked. Sticky topics and announcements stay open. Empty or 0: never. |
| **Lock solved topics after days** | Topics with a marked answer are locked this number of days after their last post. Empty or 0: never. |

The background task *AutoLockTopics* checks the forums every hour (the first time one minute after the start of the application). Deleted, moved and already locked topics are skipped. Moderators can still reply in a locked topic and unlock it with **Manage Topic > Unlock Topic**.

Product versions (4.2.0+), also in this section:

| Setting | Description |
|---|---|
| **Product versions** | For a forum about a product: its versions, separated by commas, the oldest first, e.g. `3.2, 4.0, 4.1`. The last one is the current version. Empty: the topics have no version. |

With product versions, a new topic tells which version it applies to (**Applies to version**, the current version by default, or **Any version**), and the topic lists show the version as a badge. See [Keep answers up to date with product versions](#keep-answers-up-to-date-with-product-versions-420).

> [!TIP]
> You can also moderate a single user in all forums: **Moderate all Posts** on the user's page, see [Users, Roles and Permissions](Admin-Users-Roles-and-Permissions).

#### Access Masks

One row per role with the access mask the role has in this forum. See [Access per role](#access-per-role).

#### Appearance

| Setting | Description |
|---|---|
| **Forum Image:** | An image shown instead of the default forum icon on the board index (see [Images](#category-and-forum-images)). **None** uses the default icon. |
| **Theme:** | A theme for the pages of this forum (topic list, topics), if it should differ from the board theme. A theme the user chose in their profile has priority. Leave **Choose a theme** for the board theme. See [Themes](Customization). |
| **Styles:** | CSS styles of the forum name in the forum lists (board index, sub-forums, forum page), e.g. `color: red; font-weight: bold;`. Leave it empty for the normal look. |

### Change the order

Drag a category or a forum by its handle (the grip icon on the left) and drop it at the new position. The new order is saved right away (a message confirms it). You can sort:

- the categories, and
- the forums of one level: the top level forums of a category, or the sub forums of one forum.

Drag and drop does **not** move a forum to another category or another parent forum. Do that on the forum's edit page (**Category:** and **Parent Forum:**).

The **Tools** menu sorts everything by name at once: **Re-Order all Categories ASC** / **DESC** and **Re-Order all Forums ASC** / **DESC** (the forums of each category). This replaces your current order and can't be undone.

### Delete a forum

Click **Delete** on the forum row. The **Delete Forum** page shows the number of topics, posts and sub forums of the forum and gives you two choices:

- **Keep the topics:** turn on **Move all Topics, before Deleting?** and choose the forum under **New Forum:**. All topics with their posts, polls and attachments are moved to that forum, then the forum is deleted. The personal access masks of users in the forum move to the new forum (a user who already has one there keeps that one). Subscriptions to the deleted forum are removed.
- **Delete everything:** leave the switch off. The forum is deleted **permanently with all its topics, posts, polls and attachments**. As a safety check you must type the forum name into the box before **Delete Forum** works.

In both cases the **sub forums are not deleted**: they become top level forums of the category. The deletion runs as a background task and can take a moment for a large forum.

> [!WARNING]
> Deleting without moving can't be undone, and the topics don't go to the recycle bin. Make a [database backup](Database-Backup) first if you are not sure.

## Access per role

Who can see a forum and what they can do in it is set **per forum and role** with an **access mask**. An access mask is a set of rights (**Read Access**, **Post Access**, **Reply Access**, **Priority Access**, **Poll Access**, **Vote Access**, **Moderator Access**, **Edit Access**, **Delete Access**). A new installation has the masks **Admin Access**, **Moderator Access**, **Member Access**, **Read Only Access** and **No Access**.

On the **Add/Edit Forum** page, the **Access Masks** card lists every role of the board. Choose the mask of each role and save.

- A **new forum** starts with the same mask for **all** roles: **New Forum Default Access mask:** in **Admin > Settings > Board Settings** (section **New forums**), **Member Access** in a new installation. Check the list before you save: usually guests should get less (e.g. **Read Only Access**) and the administrators more.
- A user who is in several roles gets the rights of all of them combined.
- You can also set the access of one role in all forums at once on the role's page (**Admin > Users and Roles > Roles**).
- Uploading and downloading attachments are not part of the access mask; they are set per role (**Upload Access** and **Download Access** on the role's page).

How roles, access masks and personal access masks work together is explained in [Users, Roles and Permissions](Admin-Users-Roles-and-Permissions).

## Forum moderators

There is no separate "moderator list" to maintain: a user is a **moderator of a forum** when they have an access mask with **Moderator Access** in that forum. There are two ways:

- **For a role** (recommended): give the role the mask **Moderator Access** (or another mask with **Moderator Access**) in the forum's **Access Masks** card. All members of the role moderate the forum.
- **For a single user**: open **Moderate** in the header, choose the forum, and under **Members** click **Invite User**. Search the user and choose an **Access Mask:** with **Moderator Access**. This personal access mask only applies to this forum. Only admins see the **Members** card.

Moderators of a forum can edit, delete, move and lock the topics and posts of all users there, post in a locked forum, approve posts in a pre-moderated forum and handle reported posts. They see **Moderate** in the header, get the emails about posts that need approval, and are listed under **Moderators** on the forum's topic list and on the **Team** page.

> [!NOTE]
> The role option **Is Forum Moderator:** is something else: it gives the members of the role a few board-wide extras (e.g. they can always edit their signature and hide poll results, and only admins can suspend them), but **not** moderator rights in any forum. Admins can use the **Moderate** pages of all forums, but to edit or delete the posts of other users in a forum, their role needs a mask with **Moderator Access** there too (like **Admin Access**).

## How to ...

### Make a forum read-only

Choose one of these, depending on who still may write:

- **Nobody except the moderators:** turn on **Locked:**. Everybody can still read, the moderators can still post (e.g. for an announcements forum).
- **Only some roles:** give the roles that should only read the mask **Read Only Access** in the **Access Masks** card, and keep **Member Access** (or **Moderator Access**) for the roles that may post.

### Create a hidden staff forum

1. Create the forum (**New Forum**).
2. In **Access Masks**, set **No Access** for the guests and the normal member roles.
3. Set **Moderator Access** (or **Admin Access**) for your staff roles, e.g. the administrators and a "Moderators" role.
4. Keep **Hide if no access:** on, so the other users don't even see that the forum exists.
5. Click **Save**.

To hide a whole set of forums, put them in their own category; you still set the access per forum.

### Create a moderated forum

1. **Edit** the forum and turn on **Pre-moderated:**.
2. Choose what is moderated: only new topics (**Moderate only new Topics but not Replies?**), all posts, or only posts of users with fewer than *x* posts (turn off **Moderate all Posts** and enter the number).
3. Make sure the forum has moderators (see [Forum moderators](#forum-moderators)); they get an email for every post that waits for approval.
4. Click **Save**.

The waiting posts are under **Moderate** (in the header) **> Unapproved Posts**. Until a moderator approves a post, the other users don't see it.

### Keep answers up to date with product versions (4.2.0+)

1. **Edit** the forum and enter the versions of your product in **Product versions**, the oldest first.
2. When you release a new version, add it at the end of the list.

The topics about an older version are then marked as **Outdated** and show a notice that their answers may no longer apply. The topic starter, the author of the accepted answer and the moderators can confirm with **Still applies to ...** that a topic is also valid for the current version. Who replies to an outdated topic is asked to tell which version the answer applies to.

The topic starter or a moderator can change the version of a topic by editing its first post.

### Move a forum to another category

**Edit** the forum, choose the new **Category:** (the page reloads), choose the **Parent Forum:** (or **None**) and click **Save**. Then drag the forum to its place in the new category.

## See also

- [Admin Guide](Admin-Guide)
- [Users, Roles and Permissions](Admin-Users-Roles-and-Permissions): roles, access masks, personal access masks
- [Board Settings](Admin-Board-Settings): **New Forum Default Access mask:**
- [Host Settings](Admin-Host-Settings): forum names, no-count posts
- [Maintenance](Admin-Maintenance): prune topics, recycle bin
- [Admin Page Access](Admin-Boards-Languages-and-Page-Access#admin-page-access)
- [Private forum](Setup-a-Private-Forum---Admin-has-to-approve-new-Users)
