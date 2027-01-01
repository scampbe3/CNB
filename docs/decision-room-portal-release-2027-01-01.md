# Decision Room portal production release — January 1, 2027

The [Squarespace Decision Room page](https://www.cupcakesandbroccoli.com/decision-room) already pointed to production from **Member sign-in** and **Open the portal**. The release required no Squarespace code block changes.

| Production detail | Value |
| --- | --- |
| Portal | [Decision Room portal](https://decision-room-portal.persistentredwood512.chatgpt.site) |
| Founder signup | [Founder signup](https://decision-room-portal.persistentredwood512.chatgpt.site/founders/join) |
| Sites version | 11 |
| Portal source commit | `4ae1150f0e714cc77c011ae1d76358f719abba54` |
| Successful deployment | `appgdep_6b3821a536f88191867fcce350a38db8` |

The portal source is managed separately from this repository.

## Changes

- Removed the **Member Resources**, **My Profile**, and **Your Membership** cards from the signed-in overview and replaced the permanent navigation row with a hamburger menu. **My Profile** and **Membership** are available from the menu. **Wiki** and **Grants** remain on the overview.
- Shipped founder signup and email verification. In **My Profile**, founders can import a LinkedIn ZIP or CSV, select at least 20 connections, and delete or replace an upload. The portal submits only selected connections. Employment verification supports company matching in **Ask the Room**.
- **Ask the Room** can surface a pilot member with podcast experience. The result stays visible with a **Direct email off** note until the member opts in. After opt-in, the message button opens a pre-filled email. Free accounts cannot access the member network. The broader paid-member rollout remains off. No founder invitations were sent.

## Verification

- Verified the Squarespace entry and live founder signup.
- All 20 automated portal tests passed.
