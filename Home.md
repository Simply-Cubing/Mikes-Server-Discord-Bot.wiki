Welcome to the Mikes-Server-Discord-Bot wiki!

**# Use:**

Discord Bot designed specifically for Mike’s Server. Currently includes moderation features for admins and also reaction roles (for annoucement pings). A ticketing system as well.

In the future the bot will likely have minigames and fun activities but for now most features are primarily designed for admins to have more control of the moderation and environment of the server.

**## Command list:**

——————————————————————————-——————————————————————————-—————

```/help```: takes you to this github wiki

**Parameters:**

None

——————————————————————————-——————————————————————————-—————

```/ban```: allows moderators/admins to ban users, REQUIRES: ```ban_members``` discord permission
 
**Parameters:**

reason: reason for ban (type: string)

user: user to ban (type: discord.Member)

——————————————————————————-——————————————————————————-—————

```/warn```: allows moderators/admins to warn users for misbehaviour, REQUIRES: ```ban_members``` discord permission

**Parameters:**

reason: reason for warning (type: string)

user: user to warn (type: discord.Member)

——————————————————————————-——————————————————————————-—————

```/submit_appeal```: allows users to submit appeals to be unbanned if a user was banned in the server. 

**Parameters:**

ban_reason = reason the user was banned (multiple choice or OTHER), (own perspective) (type: discord choice)

unban_reason = reason the user should be unbanned, (type: string)

additional_info (OPTIONAL): allows users to provide additional info that doesn’t fit with one of those parameters OR if ban_reason = “OTHER” allows the user to type their cause of ban in their own words (type: string)

——————————————————————————-——————————————————————————-—————

```/deny```: allows admins/moderators to deny ban appeals, REQUIRES: ```ban_members``` discord permission

**Parameters:**

reason: Reason for denial (type: string)

user: User whose appeal you’d like to deny (type: discord.Member)

——————————————————————————-——————————————————————————-—————

```/accept```: allows admins/moderators to deny ban appeals, REQUIRES: ```ban_members``` discord permission

**Parameters:**

reason: Reason for acceptance (type: string)

user: User whose appeal you’d like to accept (type: discord.Member)

——————————————————————————-——————————————————————————-—————
```/ticket```: allows all users to join a private channel with the server admins to report users, suggest server ideas, or talk about miscellaneous things

**Buttons**

Suggestion Ticket: joins the suggestion room

Report Ticket: joins the user report room

Miscellaneous Ticket: joins the miscellaneous ticket room

Misusage of this command will result in a warning

——————————————————————————-——————————————————————————-—————
```/purge```: allows admins to delete any amount of messages, REQUIRES: ```ban_members``` discord permission

**Parameters**

limit: number of messages you want to delete (type: integer)

——————————————————————————-——————————————————————————-—————
```/get_math_question```: Allows ALL users to get a random math question, then run ```/submit_answer``` to answer.

**PLANNED:** 

A dropdown button feature is planned for answers instead of running two commands but this is what we’re doing for now.

**Parameters**

None (may add a difficultly parameters in the future)

——————————————————————————-——————————————————————————-—————
```/submit_answer```: Allows a user to submit their answer to the math question.

**Parameters**

answer: your answer to the math question (type: integer)




