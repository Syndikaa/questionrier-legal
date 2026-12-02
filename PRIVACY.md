# Questionrier Privacy Policy

**Effective date:** December 2, 2026

This Privacy Policy explains what data **Questionrier**, a Discord bot (application ID `1568007858572894218`) run by the Azure Latch team ("we", "us", "our"), collects, how we use it, and the choices you have. Questionrier runs only in the official Azure Latch Discord server. It applies to:

- **Question Helpers:** members with the Question Helper role;
- **members who ask questions** in the server's questions channel;
- **staff** who manage Question Helpers;
- **people who receive a gifted reward.**

## 1. Data we collect

### About Question Helpers

| Data | Where it comes from | Why |
| --- | --- | --- |
| Discord user ID, username and whether you have the Question Helper role | Discord | To know who is a Question Helper and count their replies |
| For each reply you make in the questions channel: the reply's message ID, its channel, when it was sent, and the ID of the message it replied to | Discord | To count your helps, build the leaderboard and let staff review them |
| When the bot first saw you with the role, and your most recent counted reply | Questionrier | To track inactivity |
| Help counts, leaderboard placements and past season results | Questionrier | To rank Question Helpers and give rewards |
| Leave of absence: start and end dates and the reason you enter | You | To pause inactivity tracking |
| Reward claims: the Roblox username and user ID you enter, the rewards you pick, whether each was delivered, and any one-use reward code made for you | You and Roblox | To deliver rewards and never deliver one twice |
| Staff records: warnings, with when and by whom each was given and which reply it was for; reward exclusions; and removals, with the reason and how many helps were removed | Staff | To manage the Question Helper program fairly |

### About members who ask questions

When a Question Helper replies to your message in the questions channel, Questionrier checks who wrote your message and whether you are a bot or a Question Helper. It saves only your message's ID, as part of the Question Helper's help record. It does not save your user ID, username or message text.

### Message content

Questionrier does not save the text of any message. When a staff member runs `/qhlog`, the bot fetches two messages from Discord: a Question Helper's counted reply and the message it answered. The bot shows their text to that staff member, in a reply only they can see. Nothing is stored, and the text is not used for anything else.

### About people who receive a gift

A Question Helper can give part of a reward to another Roblox account. We then store that account's Roblox username and user ID with the reward, so the item can be delivered.

### About staff

Questionrier stores the Discord user IDs of the bot managers. When staff run commands, their Discord username and ID are recorded in the logs described below.

### What Questionrier does not collect

- It does not read or save messages outside the questions channel.
- It does not save the text of any message.
- It never asks for a Roblox or Discord password.
- It does not collect payment information, email addresses, IP addresses or location.

## 2. How we use data

We use the data above only to:

- count helps and show the Question Helper leaderboard;
- run leave of absence, inactivity checks, warnings and other staff management;
- deliver seasonal rewards in Azure Latch;
- keep a record of staff actions and reward deliveries, so the team can review them and stop abuse;
- fix bugs and keep the bot secure.

We do not sell data, use it for advertising, or use it to train AI or machine learning models.

## 3. Where data is stored

- **Questionrier's records:** a private server hosted by DigitalOcean. This holds help records, leave, rewards, warnings and staff records.
- **Server logs:** the same server keeps a log of bot activity, for example "username claimed their reward". It includes Discord usernames, Discord and Roblox user IDs, and message IDs.
- **Staff log:** staff actions and reward deliveries are posted to a private, staff-only Discord channel.
- **Rewards in Azure Latch:**
  - Items and currency go into the player's Azure Latch game data, stored in Roblox's Data Stores.
  - A one-use reward code, if one is needed, is stored the same way.
  - When the player is in a game, the item is sent to that game server.
- **Timed whitelist rewards:**
  - The whitelist is a **public** GitHub repository. It lists the receiving Roblox user ID.
  - Its change history shows the claiming Question Helper's Discord username and the receiving Roblox user ID. For example: "Question Helper Request: username added 123456 to mvps/Ronaldo until ...".
  - A private GitHub repository keeps an audit record with the Question Helper's Discord user ID and username.

## 4. How long we keep data

- **Help records:** each reply is kept for the current season. When the season ends, individual replies are replaced by each Question Helper's total and placement, and those totals are kept as history. A deleted reply stops counting and its record is removed.
- **Warnings:** a warning counts for 30 days. After that it expires but stays in the Question Helper's warning history.
- **Leave, rewards and staff records:** kept so rewards are never delivered twice and staff can review past decisions.
- **Whitelist rewards:** they are removed from the public list when they expire. The repository's change history keeps past changes.
- **Server and staff logs:** kept as long as needed to run the bot and review staff actions.
- **Pending confirmations:** for example, a warning waiting for its Warn button. These live only in memory and end when the bot restarts.

## 5. Sharing

We share data only:

- with the Azure Latch staff who manage the Question Helper program;
- with service providers that run the bot and the game: Discord, Roblox, DigitalOcean and GitHub, under their own privacy policies;
- publicly where this policy says so, which is the whitelist repository described above;
- when required by law, or to protect the safety of players, staff or the service.

## 6. Your choices and rights

- **Stop being tracked:** without the Question Helper role, your replies are no longer counted.
- **Access or deletion:** you can ask what data Questionrier holds about you, or ask us to delete it. Contact us as described below. We may keep some records where they're needed to deliver rewards you're owed, review staff decisions or prevent abuse.
- **Rewards in the game:** Azure Latch keeps items and currency on your game profile under its own rules.

Depending on where you live, you may have other rights over your data, such as correction or objection. Contact us to use them.

## 7. Security

- Tokens and keys are kept on a private server.
- Only the people who run the bot can reach that server.
- Staff commands work only for the owner and the managers they add.

No system is perfectly secure, so we can't guarantee absolute security.

## 8. Children

Questionrier is used in a Discord server. Anyone using it must meet the minimum age set by Discord's and Roblox's terms. If you think a child has given us data through Questionrier, contact us and we'll delete it.

## 9. Changes to this policy

We may update this Privacy Policy. Changes are published at the same place, with a new effective date. If you keep using Questionrier after a change, you accept the updated policy.

## 10. Contact

For privacy questions or requests, contact Azure Latch staff in the official Azure Latch Discord server. Don't post private details in a public channel. Ask staff for a private way to reach us instead.
