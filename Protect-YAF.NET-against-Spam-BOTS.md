# Protect YAF.NET against spam bots

YAF.NET checks for spammers at two points: when they **register**, and when they **post** content. This page shows the recommended settings for both.

## Registration

### External anti-spam services

YAF.NET can check new users against [StopForumSpam.com](https://www.stopforumspam.com) and [BotScout.com](https://botscout.com). These services check the user's IP address, email address and user name against their databases of known spammers. YAF.NET can also report detected spammers back to them.

1. Get the free API keys: [StopForumSpam key](https://www.stopforumspam.com/signup) and [BotScout key](https://botscout.com/getkey.htm).
2. Go to **Host Settings > Bot Spam Settings (User Checking)** and enter the keys.
3. In **Choose a Service for Automatically User Bot Checking**, select one service, or both combined:
   * **StopForumSpam.com & BotScout.com** - both services must detect the user
   * **StopForumSpam.com or BotScout.com** - one service is enough (**recommended**)

#### What happens when a bot is detected

Choose the action in **Handling of Bots during Registration** in the same section:

* Do nothing
* Approve User & Log User & Send Admin an Email
* Block User (**recommended**)

Every detection is written to the event log and the spam log.

Turn on **Automatically Ban Ip Address of Detected Bot** to add the IP address of a detected bot to YAF.NET's own ban list. The ban lists for IP addresses, user names, email addresses, countries and user agents can be viewed and edited under **Admin > Spam Protection**.

> [!TIP]
> If you don't want to use an external service, you can import the StopForumSpam.com database directly into YAF.NET's ban lists.

### Spam check words

YAF.NET has its own list of spam words (including URLs). During registration the user profile is checked against it, and later every profile change, including the signature.

This check is always on. A list of words commonly used by spammers is added when you install or upgrade YAF.NET. You can view the list and add your own words, including regular expressions, under **Admin > Spam Protection > Spam Words**.

## Content checking

YAF.NET can also detect spam when a user creates a post.

### Spam service

Under **Host Settings > Spam Settings (Content Checking) > Choose a SPAM Service for Automatically SPAM Checking** select:

* **Internal Spam Check Words** (**recommended**) - uses the spam words list from above
* BlogSpam.NET API - an external service, which has not been reliable for a long time

### What happens with a spam post

Under **Host Settings > Spam Settings (Content Checking) > Handling of as SPAM Detected Messages** choose what happens with the post and the user:

* Do nothing
* Flag the message as unapproved - a moderator or admin has to approve it
* Reject the message
* Delete the message and ban the user (**recommended** with the internal spam words)

To prevent real users from being detected by mistake, set **User Post Count to be ignored from Spam Check**. Users with at least this number of posts are not checked any more.
