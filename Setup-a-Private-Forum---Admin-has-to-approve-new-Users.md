# Set up a private forum (admin has to approve new users)

New users are added to an "Unapproved" role without access to the forums. An admin moves them to the "Approved" role.

Video guide: [Set up a private forum](https://www.youtube.com/watch?v=R_QYdq9VTM0)

1. Go to **Admin > Users and Roles > Roles** and create a role named "Unapproved".
   * Turn on the **Is Start** flag. New users are added to the start roles.
   * Set the access mask of every forum to **No Access** for this role.
2. Rename the "Registered" role to "Approved" and turn off its **Is Start** flag.
3. To get an email when a new user needs approval, go to **Admin > Settings > Board Settings** and enter your email address in **Send Email Notification On User Register to Emails**.
4. (Optional) To show the forum only to logged-in users, turn on **Require User Login** in **Host Settings > Login/Registration Settings**.

To approve a user, edit the user in **Admin > Users and Roles > Users**, remove the "Unapproved" role and add the "Approved" role.
