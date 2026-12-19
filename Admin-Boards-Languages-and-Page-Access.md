# Boards, Languages and Admin Page Access

This page covers three host admin pages in the **Host** menu:

- **Host > Boards**: create and manage several boards in one database.
- **Host > Languages**: the language files and the language editor.
- **Host > Admin Page Access**: which admin pages each board admin can open.

All three pages are **host admin only**. They can't be given to other admins. For the difference between admins and host admins, see the [Admin Guide](Admin-Guide#admins-and-host-admins).

## Boards

**Host > Boards**

One YAF.NET database can hold several **boards**. Each board is a separate forum with its own categories, forums, topics, users, roles and settings. The boards only share the database, the program files (themes, language files) and the host admin pages.

### How boards are shown

Each running forum application shows **one** board. Which one is set by `BoardID` in the `BoardConfiguration` section of the **appsettings.json** (default `1`, see [BoardConfiguration Settings](BoardConfiguration-Settings)). To put a second board online, run a second instance of the forum (another IIS site, service or container) with the same connection string and `"BoardID": 2`.

If the boards should keep their uploads and images apart, set `MultiBoardFolders` to `true`. Each board then gets its own folders, for example `wwwroot/2/Uploads`. See [BoardConfiguration Settings](BoardConfiguration-Settings).

### The board list

Each board is shown as a card with:

- its name, its **ID** (`#2`; this is the number you use for `BoardID`) and its description (or **No description**)
- **Current board** on the board this application runs on, and the language of the board's culture
- the number of **Users**, **Topics**, **Posts** and **Forums**, and when the board was started (**Since** ...)
- the **Edit** and **Delete** buttons. Right-click a card (long press on a phone) to get the same actions as a menu.

### Create a board

1. Click **New Board**.
2. Enter the **Name** (required), the **Culture**, which also sets the language of the new board, and an optional **Description**. The description is used in the meta description tag of the board's pages.
3. Choose the first admin of the new board:
   - Leave **Create New Superuser (Host Admin):** off to become the admin of the new board yourself, with your current account.
   - Turn it on to create a new account instead. Enter its **User Name:**, **User Email:**, **Password:** and **Verify Password:**. The usual password rules apply. If the account can't be created, the board is not created and the error is shown.

   Either way, the first user of the new board is a host admin and a member of its *Administrators* role.
4. Click **Save**.

A new board starts with the same content as a fresh installation:

- the roles *Administrators*, *Registered Users* and *Guests*, the default ranks, and the access masks *Admin Access*, *Moderator Access*, *Member Access*, *Read Only Access* and *No Access*
- a *Test Category* with a *Test Forum* and a welcome topic
- the default BBCode extensions and spam check words

Its board settings start with the default values. Set the new board up from its own forum instance, as described in [First steps after the installation](Admin-Guide#first-steps-after-the-installation).

### Edit a board

**Edit** changes the **Name**, **Culture** and **Description** of a board. The culture also sets the board's language. It is the same setting as **Culture** in [Board Settings](Admin-Board-Settings). All other settings of a board are changed in the admin area of that board.

### Delete a board

> [!WARNING]
> Deleting a board permanently removes all its categories, forums, topics, posts, users, roles and settings. This can't be undone, so make a [database backup](Database-Backup) first.

1. Click **Delete** on the board's card.
2. The dialog shows what will be deleted. Type the board name exactly as shown, then click **Delete**.

You can't delete the **Current board** (the board this application runs on). To delete it, open the admin area of another board.

## Languages

**Host > Languages**

The forum texts are stored in language files (`wwwroot/languages/*.json`), one per language, for example `german-du.json`. All boards use the same files. Which language people see is set in two places:

- the **Culture** of the board ([Board Settings](Admin-Board-Settings)) sets the default language
- if **Allow User Change Language:** is on (**Host > Host Settings > Permission**, see [Host Settings](Admin-Host-Settings)), members can choose their own language in their settings

### The language list

Each language file is shown as a card with:

- the language name and its **Culture Tag** (for example `de`)
- how many texts are translated (for example **2900 of 3100 translated**, with a progress bar), or **Complete**
- the file name and an **Edit** button

Incomplete languages are listed first. A text counts as translated when it differs from the English text, so a text that is (correctly) the same as in English, such as a product name, also counts as not translated.

### Translate with the language editor

1. Click **Edit** on a language. The **Language Translator** opens.
2. The **Select a Page:** list on the left shows each section of the language file (for example `DEFAULT`, `ADMIN_ADMIN`), with the number of translated texts. Click a section to open it.
3. Each text shows its **Resource Name**, the **Original Resource** (English) and the **Localized Resource** field. Texts that still need work are marked **Needs Translation.**. **Copy English text** fills the field with the English text.
4. To work only on the missing texts, turn on **Only texts that are not translated**.
5. Click **Save**. The forum uses the changed file right away.

Some tips:

- **Save before you open another section.** Clicking a section loads it without saving, so your changes in the current section are lost.
- If you leave a field empty, the English text is saved.
- Keep the placeholders `{0}`, `{1}`, ... and the BBCode/HTML tags of the English text, otherwise the text is shown wrong or causes an error.

> [!WARNING]
> The language editor writes into the language file in the program folder. **An update of YAF.NET replaces the language files**, so your changes are lost. Keep a copy of every file you changed and compare it with the new version after the update. In Docker, the file is inside the container and is lost when the container is recreated, unless you mount `wwwroot/languages` as a volume. Please also consider contributing your translation to the [YAF.NET project](https://github.com/YAFNET/YAFNET) so it is included in the next release.

## Admin Page Access

**Host > Admin Page Access**

Members of a role with **Is Admin** are board admins. A board admin can only open the admin pages that the host admin allows. Pages they aren't allowed to open don't appear in their **Admin** menu, and a direct link shows **Host Admin permissions required!**. Host admins can always open all pages.

> [!IMPORTANT]
> A new board admin can only open the **Admin Index** until you save their page access. Its actions (approving or deleting unverified users, editing users, banning IP addresses from **Who is Online**) also need access to the **Users** and **Banned IPs** pages. Save the page access every time you add someone to an admin role.

### The admin list

The page lists the board admins of the current board (host admins are not listed), each with a progress bar of the allowed pages (for example **12 of 37 pages**). If there are no board admins, the page shows **There are no board admins, the host admins can open all admin pages.**

To add someone to the list, add them to an admin role: **Admin > Users and Roles > Users > Edit User > User Roles**. See [Users, Roles and Permissions](Admin-Users-Roles-and-Permissions).

### Give an admin access to pages

1. Click the admin's name or **Edit**. The page **Page Access For** *name* opens.
2. The pages are grouped like the admin menu: **Admin Index**, **Settings**, **Spam Protection**, **Users and Roles** and **Maintenance**. Each page has a switch with its title and its internal name (for example `Admin_Users`). **Community Health**, **Settings History** and **Access Check** (4.2.0+) are in the group **Other pages** at the end.
3. Turn on the pages the admin needs. The **All** switch in a section header turns all pages of that section on or off.
4. Click **Save**.

The other buttons:

| Button | What it does |
|---|---|
| **Grant All** | Allows all pages of the list and saves right away |
| **Revoke All** | Removes all pages except the **Admin Index** and saves right away |
| **Cancel** | Goes back to the list without saving |

The **Admin Index** is always allowed (its switch can't be turned off). It is saved together with the other pages.

The host pages (**Host Settings**, **Boards**, **Admin Page Access**, **Languages**, **DB Maintenance**, **Run SQL Query**, **Database Backup**, **Restart App**) are not in the list and can never be given to a board admin.

### Edit pages are separate pages

Many admin pages have a separate page for adding and editing, with its own switch. Turn on both, otherwise the admin sees the list but gets **Host Admin permissions required!** when they click **Edit** or **Add**:

| List page | Its edit pages |
|---|---|
| **Categories & Forums** | **Add/Edit Forum**, **Add/Edit Category**, **Delete Forum** |
| **BBCode Extensions** | **BBCode Extension** (the edit page) |
| **Access Masks** | **Add/Edit Access Masks** |
| **Roles** | **Add/Edit Role** |
| **Users** | **Edit User**, **New User** |
| **Ranks** | **Add/Edit Rank** |
| **Medals** | **Add/Edit Medal** |
| **Achievements** (4.1.0+) | **Edit Achievement** |

The **All** switch of a section is the easiest way to give a list page together with its edit pages.

### Examples

- **User manager** (approves, edits and suspends members): **Admin Index**, **Users**, **Edit User**, **New User**, and, if they should handle spam, the pages of **Spam Protection**.
- **Content admin** (forums and texts): the **Settings** section without **Board Settings**, plus **Topic Tags**, **User Attachments** and **Restore & Delete Topics**.
- **Community manager** (4.2.0+): **Admin Index**, **Community Health** and **Access Check**.

> [!TIP]
> Only give **Roles**, **Access Masks** and **Edit User** to people you fully trust. With them, an admin can give themselves or others more rights in the forums.

## See also

- [Admin Guide](Admin-Guide)
- [Users, Roles and Permissions](Admin-Users-Roles-and-Permissions)
- [Board Settings](Admin-Board-Settings)
- [Host Settings](Admin-Host-Settings)
- [BoardConfiguration Settings](BoardConfiguration-Settings)
- [Database backup](Database-Backup)
- [Docker](Docker)
