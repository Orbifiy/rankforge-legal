# RankForge Terms of Service

**Last updated:** August 16, 2026

These Terms of Service ("Terms") govern your access to and use of RankForge (the "Service" or "Bot"), a Discord bot developed by Orbifiy ("we," "us," "our") that connects Discord servers to Roblox for account verification, group rank management, and related server-management features. By adding RankForge to a Discord server, or by using its commands as a member of a server where it's installed, you agree to these Terms.

If you do not agree to these Terms, do not use RankForge.

---

## 1. What RankForge Does

RankForge is a third-party Discord bot that is **not affiliated with, endorsed by, or sponsored by Roblox Corporation or Discord Inc.** "Roblox" and "Discord" are trademarks of their respective owners.

RankForge provides:
- **Account verification** — linking a Discord account to a Roblox account, either by (a) a one-time code placed temporarily in a Roblox profile bio, or (b) "Sign in with Roblox" using Roblox's official OAuth 2.0 login, depending on what a server has configured.
- **Roblox group rank management** — reading a member's rank in a Roblox group, and, for authorized staff, changing a member's rank in a Roblox group the server manages.
- **Discord role synchronization** — automatically assigning or removing Discord roles based on a linked Roblox account's group membership/rank.
- **Server moderation tools** — manual moderation commands, automatic moderation (spam/mass-mention/invite-link/word filtering), anti-raid protection, and anti-nuke protection, some of which can automatically kick, ban, time out, or otherwise restrict members based on rules a server's administrators configure.
- **Community features** — XP/leveling, medals, tickets, giveaways, application forms, welcome/leave messages, and activity logging, as configured per server.
- **An optional web dashboard** — a browser-based interface using Discord OAuth login for server administrators to configure the above without slash commands.

## 2. Roblox API Usage

RankForge interacts with Roblox in three distinct ways:

1. **Public read access** — RankForge reads publicly-available Roblox data (usernames, profile bios, group membership, group ranks, avatars, badges) using Roblox's public web APIs. No Roblox login is required or performed for these reads.
2. **Authenticated write access (Open Cloud)** — when a server provides its own Roblox Open Cloud API key, RankForge uses it solely to change a member's rank within that server's Roblox group, and only in direct response to an authorized staff member's command. RankForge never requests or stores a server's Open Cloud API key anywhere other than that server's own bot configuration.
3. **Roblox OAuth 2.0 ("Sign in with Roblox")** — where enabled, RankForge lets a user link their Roblox account by authenticating directly with Roblox through Roblox's own consent screen. RankForge never sees, requests, or stores a user's Roblox password. RankForge only requests the minimum OAuth scopes needed to identify the linked account (the account's Roblox user ID and username).

Use of Roblox's APIs through RankForge is subject to Roblox's own [Terms of Use](https://en.help.roblox.com/hc/en-us/articles/115004647846) and API/OAuth terms, in addition to these Terms. You are responsible for ensuring your own use of Roblox complies with Roblox's rules.

## 3. Discord API Usage

RankForge uses Discord's API and Discord's official OAuth2 system (for the optional web dashboard) in accordance with [Discord's Developer Terms of Service](https://discord.com/developers/docs/policies-and-agreements/developer-terms-of-service) and [Discord's Developer Policy](https://discord.com/developers/docs/policies-and-agreements/developer-policy). RankForge requests only the Discord permissions and intents needed to provide the features a server administrator enables.

## 4. Eligibility

RankForge is intended for use in accordance with Discord's and Roblox's own minimum age requirements and terms of service. If you do not meet the eligibility requirements of Discord or Roblox, you may not use features of RankForge that interact with those platforms.

## 5. Data We Collect and Store

To provide its features, RankForge stores data including, as applicable to a given server's configuration: Discord user and server IDs, linked Roblox user IDs and usernames, verification history, moderation records (warnings, kicks, bans, timeouts, and the actions of automated moderation/anti-raid/anti-nuke systems), XP/activity levels, medals, ticket and application records, and general server activity logs used for the `/activity` feature.

This data is stored to operate the features described in Section 1 and is not sold to third parties.

## 6. Server Administrator Responsibilities

If you add RankForge to a Discord server or configure any of its features, you are responsible for:
- Ensuring your use of RankForge's moderation and automated-action features (including auto-mod, anti-raid, and anti-nuke) complies with Discord's Terms of Service and Community Guidelines, and is applied fairly to your members.
- Safeguarding any Roblox Open Cloud API key you provide to RankForge, and understanding that RankForge will use it to make real, live changes to your Roblox group's membership ranks when commanded to by your server's authorized staff.
- The accuracy of any roles, permissions, or configuration you set up through RankForge's commands or dashboard.

## 7. Acceptable Use

You agree not to use RankForge to:
- Violate Discord's or Roblox's Terms of Service, Community Guidelines, or applicable law.
- Attempt to circumvent, disable, or interfere with RankForge's verification, moderation, or security features.
- Use RankForge to harass, abuse, or harm any person or community.
- Attempt to gain unauthorized access to RankForge's infrastructure, source code execution environment, or the accounts/data of other users.

We reserve the right to restrict or block a server's or user's access to RankForge for violations of these Terms.

## 8. Automated Moderation Disclosure

Some RankForge features (auto-moderation, anti-raid, anti-nuke, and blacklist enforcement) can automatically take action against a Discord account — including deleting messages, applying timeouts, kicking, or banning — based on rules a server's administrators configure, without a human reviewing each individual action beforehand. These features are opt-in and disabled by default until a server's administrators explicitly enable them.

## 9. No Warranty; Service Availability

RankForge is provided "as is" and "as available," without warranties of any kind, express or implied. We do not guarantee that RankForge will be uninterrupted, error-free, or available at all times. Features that depend on Roblox's or Discord's own APIs may be affected by outages, rate limits, or changes on those platforms that are outside our control.

## 10. Limitation of Liability

To the maximum extent permitted by law, RankForge and its developer(s) are not liable for any indirect, incidental, special, consequential, or punitive damages, or any loss of data, roles, rank standing, or Discord/Roblox account status, arising from your use of or inability to use RankForge — including actions taken by RankForge's automated moderation, rank-management, or account-linking features.

## 11. Termination

We may suspend or terminate RankForge's availability to any server or user, at any time, for any reason, including violation of these Terms. You may stop using RankForge at any time by removing it from your Discord server and/or running `/unverify` to unlink your Roblox account.

## 12. Changes to These Terms

We may update these Terms from time to time. Continued use of RankForge after changes take effect constitutes acceptance of the revised Terms. Material changes will be reflected by updating the "Last updated" date above.

## 13. Contact

Questions about these Terms can be directed to the RankForge support server: [https://discord.gg/fdnd98TzhJ](https://discord.gg/fdnd98TzhJ)

---

*This document is a general-purpose template and does not constitute legal advice. Consider having it reviewed by a qualified professional, particularly given RankForge's handling of real user data and automated moderation actions across multiple communities.*
