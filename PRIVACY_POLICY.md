# Privacy Policy - Tabletop Tavern Bug Report Bot

**Effective date:** 14 December 2026
**Operator:** Memori Studios (the developer of Tabletop Tavern)
**Discord application ID:** 1489905782584774676
**Contact:** tj@memoristudios.com

This policy covers the Tabletop Tavern Bug Report Bot, the Discord bot that Memori Studios runs in the official Tabletop Tavern Discord
server (the "Bot"). Bug reports sent from inside the game are also covered by the game's own privacy
policy: https://www.frostbloomgames.com/tabletop-tavern-privacy.

## What the Bot is for

Players report bugs and suggest features in two forum channels: `#report-a-bug` and `#suggestions`.
The Bot copies those posts to the developer's private task boards so each one is tracked until it is
fixed or answered, and it tells players in the forum when their report's status changes. That is its
only job, apart from two announcement pings described below.

## What the Bot can access

The Bot uses Discord's HTTP API only. It has these permissions, set on each channel separately:

| Channel | Permissions | Why |
| --- | --- | --- |
| `#report-a-bug` (forum) | View Channel, Read Message History, Send Messages in Threads, Manage Threads | Read reports and replies; set status tags, add the card number to titles, post one status reply |
| `#suggestions` (forum) | View Channel, Read Message History, Send Messages in Threads, Manage Threads | Read new suggestions; set status tags and titles, post one status reply |
| Announcements channel | View Channel, Send Messages | Ping the patch-notes role when a new Steam announcement appears |
| One developer channel | View Channel, Send Messages | Tell the developer when someone streams the game on Twitch |

It uses Discord's **Message Content** intent, which it needs to read the text and attached files of
forum posts and their replies. It reads:

- In `#report-a-bug`: every post made on or after 1 September 2026, with its title, tags, and every
  message in it (text, attached files such as screenshots and the game's `LogFiles.zip`, the author's
  Discord user id and username, and the times it was posted and edited).
- In `#suggestions`: the title and first message of posts made in the last 7 days.

The Bot does not read direct messages, member lists, presence or activity status, voice, or any other
channel. It has no commands and does not moderate, kick, ban or message members.

## What we do with it

- **Tracking.** Each open bug report gets a card on the developer's bug board, and each new suggestion
  a card on the development board, in Notion. A card holds the post's text, the reporter's Discord
  username and a link to the post.
- **Telling players where things stand.** When a card's status changes, the Bot updates the post's tag
  and, when a report is fixed, cannot be reproduced or will not be changed, posts one reply saying so.
- **Diagnosis.** Log files and screenshots are kept so the developer can find the cause of a bug.
  Reports may be summarised and analysed with AI-assisted development tools provided by Anthropic
  (Claude); text sent to those tools is processed under Anthropic's own terms and is used by Memori
  Studios only to fix the game.
- **Statistics.** Counts such as how many reports are open and how long fixes take are shown on a
  private dashboard only the developer can see.

We do not use any of this for advertising or profiling, and we do not sell or rent it.

## Storage and retention

- Forum posts and messages are stored in a database on a server Memori Studios rents. Attached files
  are saved on the same server and copied each night to a backup drive Memori Studios owns. Only the
  developer has access.
- Attached files are deleted from the server and the backup after **1 year**.
- Message text and usernames are kept in the database while they are needed to track and fix the bug
  or answer the suggestion. When you ask us to remove a post (see below), it is deleted from the
  database.
- Database backups are kept for up to 60 days, so a deleted item can remain in a backup for up to
  60 days more.
- Cards on the task boards are kept while they are useful for fixing and verifying a bug or
  suggestion, and are deleted or anonymised when they are no longer needed.
- The Bot's token is stored only on that server and is never logged.

## Sharing

Post contents are seen by the Memori Studios developer and by the services named above (Discord,
Notion, and Anthropic's Claude), each under their own privacy policies. They are not shared with anyone
else.

## Your choices

- You can edit or delete your own posts at any time. The Bot picks up edits to posts made in the
  last 3 days, and notes when a post has been deleted from Discord.
- To have a report or suggestion removed from our database, task boards and files, email the address
  above and name the post. We will remove it, and backups that still hold it are deleted within
  60 days.
- If you would rather not have a report read by the Bot at all, do not post it in the forums; you can
  send it to the contact address instead.

## Children

The Tabletop Tavern Discord server follows Discord's own minimum age requirements. The Bot does not
knowingly collect information from anyone below that age.

## Changes to this policy

If the Bot gains new permissions or new uses, this document will be updated and the effective date
changed. The current version is always at the URL where you are reading it.
