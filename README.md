# Freelance Account Guard

A Claude skill that checks what you're about to send on **Fiverr** or **Upwork** (messages, proposals, gig descriptions, profile text) and tells you if it can get your account warned or banned, then gives you a safe version to send instead.

![The problem](images/1-problem.png)

[English](#english) · [الدارجة](#الدارجة)

<a name="english"></a>

## The problem

Fiverr and Upwork don't allow sharing contact details or taking payment outside the platform. Many freelancers get flagged just because a client asked for their WhatsApp and they answered. The result can be a warning, a hidden gig, or a banned account with the money still inside.

## What it does

For any text you paste, you get:

- 🟢 safe / 🟡 risky / 🔴 likely to get flagged
- the exact words that are risky, and which rule they break
- a rewritten version that keeps your meaning and stays within the rules, ready to paste

It knows the difference between Fiverr and Upwork, and between before and after an Upwork contract starts. It answers in your language (Darija, French, Arabic, English).

It does **not** help hide contact details from the platforms. If you ask for that, it explains the risk and gives you the allowed way instead.

![How it works](images/2-how-it-works.png)

## Example

**You paste (Fiverr):**
> Sure, add me on WhatsApp +212 6xx xx xx xx, and you can pay by PayPal, it's cheaper.

**You get:**
> 🔴 Likely to get flagged
> - "add me on WhatsApp +212…": sharing a phone number to talk off Fiverr
> - "pay by PayPal": payment outside Fiverr
>
> **Safe version:** Sure, happy to help! Let's keep the chat here so everything stays in one place. I can do a quick Fiverr call whenever you want, and I'll send you a custom offer.

![Install](images/3-install.png)

## Install

**Claude.ai / Claude desktop:** download this repo as a ZIP, then go to *Settings → Capabilities → Skills → Upload skill* and upload the `freelance-account-guard` folder (zipped).

**Claude Code:** copy the `freelance-account-guard` folder into `~/.claude/skills/`.

Then just paste a message and ask: "is this safe to send on Fiverr?"

## Notes

- Platform rules were checked in December 2026 and can change. Official pages: [Fiverr off-platform policy](https://help.fiverr.com/hc/en-us/articles/38728907371665-Community-Standards-Off-platform-policy), [Upwork circumvention](https://support.upwork.com/hc/en-us/articles/360052511133).
- This is not legal advice and not affiliated with Fiverr or Upwork.


---

<a name="الدارجة"></a>

<div dir="rtl">

## الدارجة

**Freelance Account Guard** سكيل ديال Claude كتشوف أي حاجة غادي تصيفطها ولا تنشرها فـ **Fiverr** ولا **Upwork** (ميساج، بروبوزال، الديسكريبشن ديال الـ Gig، البروفايل)، وكتقول ليك واش فيها شي حاجة تقدر تبلوكي ليك الكونط، ومن بعد كتعطيك نسخة آمنة تصيفطها.

### المشكل

Fiverr و Upwork ما كيخليوكش تعطي النمرة، الواتساب، الإيميل، ولا تخلص برا البلاتفورم (PayPal، Wise، فيرمو). بزاف ديال الفريلانسرز كيتبلوكاو غير حيت الكليان طلب منهم الواتساب وهوما عطاوه. النتيجة: تنبيه، الـ Gig كيتخبى، ولا الكونط كيتبلوكا والفلوس اللي فيه كتمشي.

### شنو كتدير

كتكوبي أي ميساج وكتعطيك:

- 🟢 آمن / 🟡 فيه خطر / 🔴 غالبا غادي يتبلوكا
- الكلمات اللي فيها المشكل بالضبط، وشنو القاعدة اللي كتخرق
- نسخة جديدة فيها نفس المعنى، وماشي ضد القوانين، واجدة تكوبيها

كتفرق بين Fiverr و Upwork، وبين قبل وبعد ما يبدا الكونترا فـ Upwork. وكتجاوبك باللغة اللي كتبتي بيها (الدارجة، الفرنسية، العربية، الإنجليزية).

**ما كتعاونكش تخبي** النمرة ولا الواتساب على البلاتفورم. إلا طلبتي هادشي، كتشرح ليك الخطر وكتعطيك الطريقة المسموحة.

### مثال

**كتكوبي (Fiverr):**
> Sure, add me on WhatsApp +212 6xx xx xx xx, and you can pay by PayPal, it's cheaper.

**كتعطيك:**
> 🔴 غالبا غادي يتبلوكا
> - "add me on WhatsApp +212…": عطيتي النمرة باش تهضرو برا Fiverr
> - "pay by PayPal": خلاص برا Fiverr
>
> **النسخة الآمنة:** Sure, happy to help! Let's keep the chat here so everything stays in one place. I can do a quick Fiverr call whenever you want, and I'll send you a custom offer.

### كيفاش تزيدها

**Claude.ai ولا Claude ديال البيسي:** نزل هاد الريبو ZIP، ومن بعد سير لـ *Settings ← Capabilities ← Skills ← Upload skill* وطلع الدوسي `freelance-account-guard` (مزيبي).

**Claude Code:** كوبي الدوسي `freelance-account-guard` لـ `~/.claude/skills/`.

من بعد غير كوبي الميساج وقول لـ Claude: "واش هادشي آمن نصيفطو فـ Fiverr؟"

### ملاحظات

- القوانين ديال البلاتفورمات تشافت فـ دجنبر 2026 وتقدر تتبدل. الصفحات الرسمية: [Fiverr](https://help.fiverr.com/hc/en-us/articles/38728907371665-Community-Standards-Off-platform-policy)، [Upwork](https://support.upwork.com/hc/en-us/articles/360052511133).
- هادي ماشي استشارة قانونية، وما عندناش علاقة رسمية مع Fiverr ولا Upwork.

</div>

---

Made by **Upgradi** · AI b Darija · Instagram [@getupgradi](https://instagram.com/getupgradi) · Telegram [t.me/getupgradi](https://t.me/getupgradi)
