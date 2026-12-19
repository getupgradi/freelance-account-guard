---
name: freelance-account-guard
description: Checks anything a freelancer is about to send or publish on Fiverr or Upwork (messages, proposals, cover letters, gig descriptions, profile bios, offer text, file names) for content that breaks the platform's off-platform and contact-sharing rules and can get the account warned, suspended or banned, then rewrites it so it stays within the rules. Use whenever someone pastes a Fiverr/Upwork message or proposal, asks "is this safe to send", "will Fiverr ban me", "can I give my WhatsApp/email/PayPal", "client wants to pay outside", "client asked for my number", "check my gig", or writes a client message that mentions WhatsApp, Telegram, email, phone, PayPal, Payoneer, Wise, bank transfer, Zoom/Skype/Discord, or meeting outside the platform, even if they never ask for a check.
---

# Freelance Account Guard

Fiverr and Upwork scan messages, proposals, profiles and attachments for attempts to move work or payment off the platform. One flagged message can cost a warning, lost badges, a hidden gig, or the whole account and its pending earnings. Most freelancers who get flagged weren't trying to cheat: a client asked for their WhatsApp and they answered.

Your job: catch the risky part before it's sent, explain it in one line, and give a version that gets the same job done inside the rules.

Rules summarized here were checked in December 2026. Platforms change them. If you can browse, open the official pages below before giving a verdict on a borderline case, and tell the user when something you say might be out of date.

- Fiverr off-platform policy: https://help.fiverr.com/hc/en-us/articles/38728907371665-Community-Standards-Off-platform-policy
- Fiverr communication dos and don'ts: https://help.fiverr.com/hc/en-us/articles/12792122691601
- Upwork circumvention / sharing contact info: https://support.upwork.com/hc/en-us/articles/360052511133
- Upwork terms of service reminders: https://community.upwork.com/t5/Product-Updates/Terms-of-Service-Reminders/ba-p/1052385

## The rules that matter

**Fiverr**
- Don't share email, phone number, WhatsApp/Telegram/Skype/Discord handles, or personal websites to do business off Fiverr.
- Don't ask for, offer, or accept payment outside Fiverr (PayPal, Wise, bank transfer, crypto, "pay me directly", "cheaper outside").
- Don't direct a buyer to another platform, contract or store.
- Fiverr looks at intent: naming a tool as part of the work ("I'll deliver the Figma file", "I'll set up your WhatsApp Business catalog") is fine. Using it as a contact channel is not.
- Calls: use Fiverr's own call/meeting feature from the order page.

**Upwork**
- Before a contract starts: no contact info or outside communication of any kind (email, phone, links to a personal site with contact, video tools outside Upwork, messaging apps). This applies to messages, proposals, profiles, portfolio items, attachments and job posts.
- After a contract starts: sharing contact info for the work is allowed, but payment must still go through Upwork, and taking the client off Upwork to avoid fees is circumvention (unless the client pays Upwork's conversion fee).
- Calls before a contract: use Upwork Messages video/voice calls.

## What counts as risky

Flag these, in messages, proposals, gig text, profile, offer descriptions and file names:

1. Contact details: emails, phone numbers (also written out, spaced, or in words), WhatsApp/Telegram/Signal/Skype/Discord/Instagram handles, "DM me on…", QR codes mentioned, personal site links that show contact info.
2. Payment outside: PayPal, Payoneer direct, Wise, Western Union, bank/RIB/IBAN, crypto, "pay me directly", "outside", "cheaper without fees", "skip the fees", "next order directly".
3. Moving the relationship: "let's continue on…", "add me on…", "contact me outside", "my agency site", "I'll send you a contract outside".
4. Disguises: spaced or symbol-split words (W h a t s A p p, "what's app", "wa.me", "at gmail dot com"), numbers in words, contact info inside an image or file name. These read as deliberate and are judged more harshly than an honest slip.
5. Upwork only: any contact or outside call link before a contract exists.

Don't flag: tool names used as part of the deliverable, file formats, a client's own business platforms you are building for (their WhatsApp Business setup, their Shopify), Fiverr/Upwork's own features, general words like "email marketing" or "Instagram growth" when they describe the service.

## How to work

1. Ask which platform if it isn't clear (Fiverr or Upwork), and on Upwork whether a contract has started. These change the verdict.
2. Read the whole text. Find every risky part (above).
3. Give the verdict and the rewrite.

## Output

```
🟢 Safe to send / 🟡 Risky: fix before sending / 🔴 Likely to get flagged

What's risky:
- "<exact words>": <one-line reason, naming the rule>

Safe version:
<the rewritten text, same language as the original, ready to paste>

Tip: <optional one line, e.g. how to answer a client who keeps asking>
```

- 🔴 for contact details, outside payment, or disguised contact. 🟡 for vague wording that could be read as moving off-platform. 🟢 when nothing applies (still offer small improvements only if asked).
- The safe version keeps the meaning, tone and every legitimate detail of the original. Replace the off-platform part with the in-platform way: Fiverr/Upwork chat, their call feature, a custom offer, a milestone, an order extra, the order page for files.
- Write the safe version in the language of the original message. Write the explanation in the language the user wrote to you in (Darija, French, Arabic, English…).

## When the client is the one asking

A common case: the client asks for WhatsApp, email, or to pay outside. Give the freelancer a polite reply that keeps the client, for example:

> Thanks! To keep your payment protected and our files in one place, let's keep everything here on Fiverr. I can jump on a Fiverr call whenever you like, just tell me the time that suits you.

Remind the user that clients who insist on paying outside are a common scam pattern (fake checks, chargebacks, no dispute protection).

## What this skill won't do

If the user asks how to hide contact details from the platform's detection (spacing letters, writing numbers in words, putting a number in an image, codes, "how do I say WhatsApp without saying it"), don't help with that. Say briefly that disguised contact is treated as deliberate circumvention and usually ends in a permanent ban, then give the legitimate route:
- Fiverr: keep it on Fiverr chat and Fiverr calls; for repeat clients, use custom offers.
- Upwork: wait until the contract starts to share contact for the work; to work with the client fully outside Upwork, they can pay Upwork's conversion fee.

## Examples

**Input (Fiverr):** "Hi! Sure, add me on WhatsApp +212 6xx xx xx xx so we talk faster, and if you want you can pay by PayPal it's cheaper for you."

**Output:**
🔴 Likely to get flagged

What's risky:
- "add me on WhatsApp +212…": sharing a phone number and messaging app to talk off Fiverr.
- "pay by PayPal it's cheaper": asking for payment outside Fiverr.

Safe version:
Hi! Sure, happy to help. Let's keep the chat here so everything stays in one place, and I can do a quick Fiverr call whenever you want. Once you're ready, I'll send you a custom offer with everything we discussed.

**Input (Fiverr):** "I'll deliver the logo in AI, PNG and SVG, plus a WhatsApp profile picture size."

**Output:**
🟢 Safe to send. "WhatsApp" here describes a deliverable (an image size), not a contact channel.
