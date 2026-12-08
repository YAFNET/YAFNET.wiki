# Mail and Notifications

This page explains how YAF.NET sends e-mails: where the mail server is configured, which mails the forum sends and when, how you change their texts, the mail queue (4.2.0+), and the two admin pages **Admin > Users and Roles > Mail** (mails to a role, mail test) and **Admin > Users and Roles > Digest** (the daily digest). Browser push notifications are explained on their own page, [Push notifications](Push-Notifications).

## Setting up mail

### The mail server (appsettings.json)

All mails go through one SMTP server. It is set in the `MailConfiguration` section of the **appsettings.json** (for the other settings in that file see [BoardConfiguration Settings](BoardConfiguration-Settings)):

```json
"MailConfiguration": {
  "UserName": "forum@example.com",
  "Password": "secret",
  "Host": "smtp.example.com",
  "Port": 587
}
```

| Setting | Description |
|---|---|
| `Host` | The SMTP server. |
| `Port` | The port, usually `587` (submission) or `25`. |
| `UserName`, `Password` | The login of the mail account. The forum only logs in when **both** are set. |
| `Security` | Optional. The encryption of the connection, see below. |
| `MaxMailsPerHour` | Optional (4.2.0+). The most mails the forum sends in one hour, e.g. the hourly limit of your hoster. The other mails wait in the [mail queue](#mail-queue-420). Empty or 0: no limit. |

By default the encryption depends on the port: on port `465` the connection is encrypted from the start (SSL/TLS), on all other ports with STARTTLS when the server offers it. For a server that needs something else, set `Security` to `SslOnConnect` (SSL/TLS from the start), `StartTls` (STARTTLS required), `StartTlsWhenAvailable` or `None`.

In Docker, set the values as environment variables (`MailConfiguration__Host`, `MailConfiguration__Port`, ...), see [Docker](Docker). The settings are read at startup, so restart the application after a change.

### The sender address (Board Settings)

The mails are sent from the **Forum Email** with the **Board Name** as sender name. Set it in **Admin > Settings > Board Settings**, section **Mails** (see [Board Settings](Admin-Board-Settings)). Use an address your SMTP server is allowed to send from; many servers refuse other sender addresses or the mails end up as spam.

### Test it

**Admin > Users and Roles > Mail** has a **Mail Testing** box (see [below](#mail-testing)). Send a test mail after the installation and after every change of the mail settings.

### When sending fails

Since 4.2.0 every mail goes through the [mail queue](#mail-queue-420), so no mail is lost when the mail server is not reachable or throttles the sending:

- A mail the mail server can't take now is sent again later (after 1, 5, 15 and 30 minutes, then every 1 to 4 hours, for 3 days). A mail it refuses for good (e.g. an unknown address) is not sent again.
- If the mail server reports a sending limit (for example the hourly limit of a hoster), the waiting mails are **paused for one hour** (also after a restart of the application) and then sent.
- Errors are written to the **Event Log** (**Admin > Maintenance > Event Log**) and shown in **Host > Mail Queue**. The admin dashboard warns the host admin about failed mails and a throttled mail server.
- A refused recipient doesn't stop the other mails of a batch (digest, watch notifications, mails to a role).

The test mails (**Mail Testing**, the digest test and the installation) are still sent at once and show the error of the mail server.

Before 4.2.0 the mails were sent directly: a failed mail was lost, and while sending was paused after a sending limit, the mails of that hour were not sent later.

### Mail queue (4.2.0+)

Every mail of the forum is saved in the table `MailQueue` first and sent in the background by the task *MailSendTask* (every minute), so a post no longer waits for the mail server. **Host > Mail Queue** (host admins) lists the mails with the recipient, the subject, when it was queued and sent, the **Attempts**, the **Next attempt** and the **Last error** of the mail server. The buttons **All**, **Waiting**, **Failed** and **Sent** (with the number of mails) filter the list.

- **Send now** sends a waiting or failed mail at once, **Delete** deletes it.
- **Send all now** sends all waiting and failed mails, e.g. after the mail settings were fixed.
- **Delete failed mails** deletes all failed mails.
- The page shows when the mail server throttles the sending and, with `MaxMailsPerHour`, how many mails were sent in the last hour.

Sent mails are deleted after 2 days, failed mails after 30 days. The waiting and failed mails to a deleted user are deleted with the user.

See also [Troubleshooting](Troubleshooting).

## What mails the forum sends

Every mail has a text template in the language files (see [E-mail templates](#e-mail-templates)). Notifications to a member (watched topics, digest, medals, roles, suspensions) are sent in the member's language if members may choose their language, otherwise in the board language. The other mails use the language of the page that sends them.

### To users

| Mail | When | Template | Setting |
|---|---|---|---|
| Verify your e-mail address | After the registration; when an admin creates a user without **Approve right away**; **Resend Email Verification** on the Admin Index; when a user tries to log in without having verified | `VERIFYEMAIL` | Always (the registration needs it) |
| Welcome | When the account is approved (by the verification link or by an admin) | `NOTIFICATION_ON_WELCOME_USER` | **Send User Welcome Notification** (**Host > Host Settings > Host Setup**): **Send No Message**, **Send as email** (default) or **Send as private message** |
| New post in a watched topic or forum | Someone posts in a topic or forum the user watches (and the user can still read the forum) | `TOPICPOST` | The user's notification preference (see [Topic notifications](#topic-notifications)) |
| Daily digest | Once per period, with the new and active topics | (own HTML template) | See [Digest](#digest) |
| Reset password | The user requests a new password with **Forgot Password** | `RESET_PASS` | Always |
| Change e-mail address | The user changes their e-mail address: a link to confirm the new address | `CHANGEEMAIL` | **Allow Email Change** (**Host > Host Settings**) |
| New password set by an admin | **Edit User > User Password** with **Send Email Notification** | `PASSWORDRETRIEVAL_ADMIN` | Per change |
| Account created by import | **Import User(s)**: the user name and a generated password | `NOTIFICATION_ON_REGISTER` | Always on import |
| Medal awarded | A medal is awarded to the user (the first time, not to a role) | `NOTIFICATION_ON_MEDAL_AWARDED` | **Email Users on Medal Award** (Board Settings) |
| Roles changed | **Edit User > User Roles** with **Send User Notification?** | `NOTIFICATION_ROLE_ASSIGNMENT`, `NOTIFICATION_ROLE_UNASSIGNMENT` | Per change (not for the bulk role actions) |
| Suspended | **Edit User > User Suspend** or the bulk **Suspend**, with the reason and end date | `NOTIFICATION_ON_SUSPENDING_USER` | Always (not for **Suspend this account for 5 years** in Kill & Ban) |
| Suspension ended | The suspension is removed or has ended | `NOTIFICATION_ON_SUSPENDING_ENDED_USER` | Always |
| Topic sent by a user | A member uses **Email this topic** to send a link to someone | `EMAILTOPIC` | **Allow Email Topic** (**Host > Host Settings**) |
| Mail from a member | A member writes to another member from the profile | (the member's text) | **Allow Email Sending** (**Host > Host Settings**); users can block it in their profile |

> [!NOTE]
> YAF.NET doesn't send an e-mail for a new private message; members see new messages in the forum.

### To admins and moderators

| Mail | To | When | Template | Setting |
|---|---|---|---|---|
| New user registered | The addresses in **Send Email Notification On User Register to Emails** (separated by `;`) | A user registers (not when the spam check flags them) | `NOTIFICATION_ON_USER_REGISTER` | **Admin > Settings > Board Settings**, **Mails** |
| Possible spam bot registered | All members of admin roles | The spam check flags a registration and **Handling of Bots during Registration** is set to the option that sends the admins an e-mail | `NOTIFICATION_ON_BOT_USER_REGISTER` | **Host > Host Settings**, see [Spam protection](Protect-YAF.NET-against-Spam-BOTS) |
| Post needs approval | The moderators of the forum | A post must be approved (moderated forum, moderated user, or detected as spam) | `NOTIFICATION_ON_MODERATOR_MESSAGE_APPROVAL`, `NOTIFICATION_ON_MODERATOR_SPAMMESSAGE_APPROVAL` | **Email Moderators On New Moderated Post** (Board Settings, on by default) |
| Post reported | The moderators of the forum | A member reports a post (the first report) | `NOTIFICATION_ON_MODERATOR_REPORTED_MESSAGE` | **Email Moderators On a Reported Post** (Board Settings, on by default) |

The moderators of a forum are the users with **Moderator Access** in that forum, through a role or their own access mask (see [Users, Roles and Permissions](Admin-Users-Roles-and-Permissions#admins-and-moderators)). With the default access masks this includes the *Administrators*.

### Topic notifications

A member gets a mail for a new post when they **watch** the topic or its forum. In their **Notification Preferences** (in the user menu) each member chooses:

- **Notification for topics you've posted to or watched**: topics are watched automatically when the user posts in them.
- **Notification for topics or forums you've selectively watched**: only the topics and forums the user watches (for example with **Watch this topic**).
- **Turn off notifications**: no mails.

New members start with the **Default Notification Setting** of **Admin > Settings > Board Settings** (section **New users**). The default is **Turn off notifications**. Members get no mail for their own posts, and only if they can still read the forum. The forum help (**Help** in the header) explains watching to your members.

If push notifications are set up, watchers also get a browser push notification for each new post. See [Push notifications](Push-Notifications).

## E-mail templates

The texts of the mails are in the language files, page `TEMPLATES`, as `<NAME>_TEXT` (for example `TOPICPOST_TEXT`, `VERIFYEMAIL_TEXT`). The subjects are separate texts, most of them in the page `COMMON` (for example `TOPIC_NOTIFICATION_SUBJECT`). Edit them in **Host > Languages** (see [Boards, Languages and Page Access](Admin-Boards-Languages-and-Page-Access#languages)); change the template in every language your members use.

The placeholders in curly brackets are replaced when the mail is sent. Every template can use `{forumname}` (the board name) and `{forumlink}` (the address of the forum). The other placeholders depend on the mail, for example `{user}`, `{link}`, `{topic}`, `{postedby}`, `{bodytruncated}`, `{suspendReason}`, `{suspendedUntil}`, `{roles}`, `{medalname}`. Use only the placeholders that the English template of the same mail uses; others stay empty.

Each mail is sent as plain text and as HTML. For the HTML version, the text is put into `EmailTemplate.html` of the theme (`wwwroot/css/themes/<theme>/EmailTemplate.html`), which adds the board logo and the link to the subscription settings. BBCodes in the template text (for example `[b]`) are formatted in the HTML version. The digest uses `DigestTopicTemplate.html` in the same folder.

> [!WARNING]
> The language files and the theme files are part of the installation package. An update replaces them, so keep a copy of your changes and apply them again after an update (see [Update v4 to a newer v4](Upgrade-YAF.NET-v4.x.x)). For changed theme files, a theme of your own is safer, see [Themes](Customization).

## Mail

**Admin > Users and Roles > Mail** sends a mail to all members of one role, for example to announce maintenance.

### Compose Email

| Field | Description |
|---|---|
| **To** | The role. Each role shows the number of recipients: the approved, not disabled members with an e-mail address. The guest role is not listed. |
| **Subject** | The subject (required). |
| **Message** | The text. It is sent as plain text, BBCodes and HTML are not formatted. |

**Send Mail** asks for confirmation with the role and the number of recipients, then sends the mails right away from the **Forum Email** and shows to how many recipients the mail was sent. If the role has no member with an e-mail address, nothing is sent and a warning says so. A user who is in several roles gets one mail per role you send to.

> [!TIP]
> To reach all members, send to the start role (on a new board *Registered Users*). Note that members of other roles who are not in it (for example admins) don't get the mail.

Large mailings can hit the sending limit of your mail provider; see [When sending fails](#when-sending-fails).

### Mail Testing

Sends a single test mail with the settings of the appsettings.json:

| Field | Description |
|---|---|
| **From Mail Address** | The sender, pre-filled with the **Forum Email**. |
| **To Mail Address** | Where the test mail goes. |
| **Subject**, **Message** | Pre-filled with a test text. |

**Send Mail** shows **Mail Sent. Verify it's received at your entered email address.** or the error of the mail server (for example an authentication error). If it is sent but doesn't arrive, check the spam folder and the sender address.

## Digest

The digest is a mail with the new topics and the topics with new replies since the last digest, from the forums the member can read. Members turn it on in their **Notification Preferences** (**Receive once daily digest/summary of activity?**). A member gets no digest if nothing happened.

### Turning it on

The digest is set in **Admin > Settings > Board Settings**, section **Digest**:

| Setting | Default | Description |
|---|---|---|
| **Allow Digest Email Sending for Users** | Off | Turns the digest on for the board. |
| **Default Send Digest "On" for New Users?** | Off | New members start with the digest turned on. |
| **Hours Between Digest Sending** | 24 | The period of the digest: it is sent at most once per period and contains the topics of that period. At least 1. |

The digest is only sent **between midnight and 6:00 (server time)**. The forum checks every five minutes whether the period has passed. With the default of 24 hours, members get one digest per night. In a Docker container the server time is usually UTC.

### The Digest page

**Admin > Users and Roles > Digest** shows:

- whether the digest is on (**The digest is sent to the users who receive it**) or off (with a link **Turn it on in the board settings**),
- **Last Digest Sent**: when the digest was last sent, or **Never**.

When the digest is on:

| Button | Description |
|---|---|
| **Force Digest Send** | Sends the digest to all members who receive it within the next minutes, without waiting for the night. It counts as the digest of the period: the next one follows after **Hours Between Digest Sending**. |
| **Send Test Digest** | Enter an **Email** and click **Send Test**: sends *your* digest (the topics you can read in the current period) to that address and says so. If there are no new or active topics, the digest is empty: nothing is sent and a warning says so, so test on a board with recent posts. |

## Push notifications

Besides e-mails, YAF.NET can send browser push notifications for new posts in watched topics and forums. They need HTTPS and VAPID keys in the appsettings.json. See [Push notifications](Push-Notifications).

## See also

- [Users, Roles and Permissions](Admin-Users-Roles-and-Permissions)
- [Board Settings](Admin-Board-Settings)
- [Host Settings](Admin-Host-Settings)
- [Boards, Languages and Page Access](Admin-Boards-Languages-and-Page-Access)
- [Push notifications](Push-Notifications)
- [BoardConfiguration Settings](BoardConfiguration-Settings)
- [Docker](Docker)
- [Troubleshooting](Troubleshooting)
