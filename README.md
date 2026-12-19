# Freelance Account Guard

A Claude skill that checks what you're about to send on **Fiverr** or **Upwork** (messages, proposals, gig descriptions, profile text) and tells you if it can get your account warned or banned, then gives you a safe version to send instead.

**بالدارجة:** سكيل ديال Claude كتشوف الميساج قبل ما تصيفطو للكليان فـ Fiverr ولا Upwork. إلا كان فيه شي حاجة تقدر تبلوكي ليك الكونط (الواتساب، النمرة، الإيميل، PayPal، الخلاص برا)، كتقول ليك علاش وكتكتب ليك ميساج آمن.

## The problem

Fiverr and Upwork don't allow sharing contact details or taking payment outside the platform. Many freelancers get flagged just because a client asked for their WhatsApp and they answered. The result can be a warning, a hidden gig, or a banned account with the money still inside.

## What it does

For any text you paste, you get:

- 🟢 safe / 🟡 risky / 🔴 likely to get flagged
- the exact words that are risky, and which rule they break
- a rewritten version that keeps your meaning and stays within the rules, ready to paste

It knows the difference between Fiverr and Upwork, and between before and after an Upwork contract starts. It answers in your language (Darija, French, Arabic, English).

It does **not** help hide contact details from the platforms. If you ask for that, it explains the risk and gives you the allowed way instead.

## Example

**You paste (Fiverr):**
> Sure, add me on WhatsApp +212 6xx xx xx xx, and you can pay by PayPal, it's cheaper.

**You get:**
> 🔴 Likely to get flagged
> - "add me on WhatsApp +212…": sharing a phone number to talk off Fiverr
> - "pay by PayPal": payment outside Fiverr
>
> **Safe version:** Sure, happy to help! Let's keep the chat here so everything stays in one place. I can do a quick Fiverr call whenever you want, and I'll send you a custom offer.

## Install

**Claude.ai / Claude desktop:** download this repo as a ZIP, then go to *Settings → Capabilities → Skills → Upload skill* and upload the `freelance-account-guard` folder (zipped).

**Claude Code:** copy the `freelance-account-guard` folder into `~/.claude/skills/`.

Then just paste a message and ask: "is this safe to send on Fiverr?"

## Notes

- Platform rules were checked in December 2026 and can change. Official pages: [Fiverr off-platform policy](https://help.fiverr.com/hc/en-us/articles/38728907371665-Community-Standards-Off-platform-policy), [Upwork circumvention](https://support.upwork.com/hc/en-us/articles/360052511133).
- This is not legal advice and not affiliated with Fiverr or Upwork.

---

Made by **Upgradi** · AI b Darija · Instagram [@getupgradi](https://instagram.com/getupgradi) · Telegram [t.me/getupgradi](https://t.me/getupgradi)
