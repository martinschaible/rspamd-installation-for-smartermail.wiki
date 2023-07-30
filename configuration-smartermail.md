## Configuration SmarterMail

This part is very easy. Login to your SmarterMail Server as an administrator, choose "Antispam" and click on "New Server" at *Remote Rspam Servers*.

✏️ Enter *name* for this server. I used the DNS name of my Rspamd Server, eg. **rspamd.netfusion.ch**.<br>
✏️ Enter *Rspamd Server Adress*. Add the full address of the server like: **https:/rspamd.netfusion.ch**<br>
✏️ Enter *Checkv2 Endpoint*, which is **/checkv2**<br>
✏️ Enter *Learnspam Endpoint*, which is **/learnspam**<br>
✏️ Enter *Learnham Endpoint*, which is **/learnham**<br>

Save this configuration.

On the same page hit "Spam Checks". Click " Remote Rspamd" and activate *Enable Spool Filtering*.

:point_right: For testing i don't want that Rspam is able to score spam. I set the *Scoring Factor to 0️⃣.

Then head over the WebGui of Rspamd.

:point_right: Login and click on *History*. You should see the first processed mails!

You should be very happy now 😄 At least, i was. 