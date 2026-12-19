# Free countdown timer for email outlook: does it actually tick in every version, what do free plans really give you, and which one should you send?

A countdown timer displays in every version of Outlook, because the timer is an image and every Outlook renders images. Whether the seconds move is a separate question: classic Outlook for Windows often shows only the first frame, and even the newer New Outlook has a documented bug that can display wrong numbers. On the free side, Sendtric's free plan gives you 10,000 views a month, keeps its watermark off while you stay under that cap, and asks for nothing but an email confirmation to hand over the code.

> **Quick take:** for a standard sale with one deadline for the whole list, start with Sendtric's free plan: 10,000 monthly views, no card, no watermark under the cap. If your sends regularly clear 10,000 opens, check the paid tiers before the campaign rather than after the watermark shows up.
>
> 👉 [Generate your free Sendtric timer](https://sendtric.com/?via=794S6q)

## What Outlook actually does with a countdown GIF

Classic Outlook for Windows renders email HTML through the Word engine. Microsoft's developer documentation from the 2007 release, where that decision was made, states the consequence under unsupported web features: "Animated GIF images. Only a static representation of the GIF image shows." Microsoft's help pages describe the same symptom for Microsoft 365 and the 2016, 2019, 2021 and 2024 perpetual releases: "If only the first frame of the animation appears, you have animations, or animated GIFs, disabled."

That first frame still tells the truth. A reader who opens your email on Outlook 2016 sees something like "02 days 14 hours" as a still picture, and it was correct at the moment their client fetched the image. A title card, a logo or a frame reading all zeros is not.

| Outlook | Animates? | What decides it |
| --- | --- | --- |
| 2007, 2010, 2013 on Windows | No | Word rendering engine; Microsoft documents a static representation only |
| Microsoft 365 classic, before version 2008 | Only if enabled | The "Play animated GIFs" box under File > Options > Advanced |
| Microsoft 365 classic, version 2008 and later | Only if enabled | The Windows setting "Show animations in Windows" |
| New Outlook for Windows, Outlook on the web | Yes, with a caveat | Web rendering; a May 2025 Microsoft Q&A thread reports wrong numbers from a cached frame |
| Outlook for iOS and Android | Yes | Native apps handle the animation normally |

The settings matter more than most articles admit. Before version 2008, the switch lives inside Outlook. From version 2008 onward Microsoft moved it out of the app entirely: the recipient has to open Windows settings, search "Show animations", and enable "Show animations in Windows" under "Simplify and personalize Windows". That is an operating system accessibility setting. Managed corporate fleets often turn it off to reduce motion, the sender cannot detect it from a send, and the person reading your email almost certainly does not know the setting exists. No tool can force classic Outlook desktop to animate; the only fix is a first frame designed to stand on its own.

New Outlook and Outlook on the web do animate, and introduced their own problem. A Microsoft Q&A thread from 7 May 2025 reports timers resuming from a cached frame so the digits read wrong, on both the desktop and web clients, while mobile Outlook stayed correct. The thread is unresolved. Animated does not automatically mean accurate.

Two practical details while you build the email. Many corporate Outlook configurations don't load remote images until the reader allows them, so your alt text is the only thing those readers see; write "Sale ends Thursday at midnight" rather than "timer". And because the Word engine ignores most CSS, give the image both HTML `width`/`height` attributes and style properties. Change only one and the image stretches, which squeezes whatever sits beside it in a two-column template.

## Sendtric's plans, and what the free tier really includes

Sendtric makes hosted countdown GIFs for email, served from its own global CDN, and lists more than 200,000 clients including Google, HP and Walmart. The generator on its homepage takes your deadline and design, asks you to confirm an email address, then hands over an HTML snippet to paste into your template. Here is the current plan line-up from its pricing page:

| Plan | Views & billing | Price | Watermark | What it adds over the tier below | Link |
| --- | --- | --- | --- | --- | --- |
| Free | 10,000/month | Free | Only if you pass 10,000 monthly views | Standard countdown to a date and time, custom colors, time zone and language, one font, clickable link, no analytics, no rate limits | [ Get the free plan](https://sendtric.com/?via=794S6q) |
| Micro | 150,000/month, or 1,800,000 on annual billing | See pricing page | Never | 900+ fonts, templates, custom labels, background images, evergreen "start on open" timers, hide timer on expiry, Apple Mail hiding, 6 months analytics | [ View Micro](https://sendtric.com/pricing?via=794S6q) |
| Standard | 1,000,000/month, or 12,000,000 annual | See pricing page | Never | Motion and vertical timer styles, transparent backgrounds, custom expired messages, expiration images, count-up timers, layout editing | [ View Standard](https://sendtric.com/pricing?via=794S6q) |
| Power | 5,000,000/month, or 60,000,000 annual | See pricing page | Never | Start-on-email-send timers, dynamic custom event timers, Apple Mail fallback image, full analytics history | [ View Power](https://sendtric.com/pricing?via=794S6q) |
| Enterprise | Up to unlimited views, annual only | Contact sales / demo | Never | Subaccounts, extra users, custom fonts and domains, API and integrations, roles and permissions, account manager | [ Book a demo](https://sendtric.com/pricing?via=794S6q) |

Sendtric prices each paid tier on its pricing page, and annual billing buys a larger view allowance at every level (Micro, for example, jumps from 150,000 monthly views to 1,800,000). Prices change, so confirm on the checkout page before you commit.

Three things about the free tier that affect the Outlook question specifically. First, the free plan has no "hide timer on expiry" and no custom expired message, so a timer that hits zero stays visible at zero; hiding it starts at Micro, a custom message at Standard. Second, analytics are absent, so you won't see open counts from the free plan. Third, the one default font is a real constraint if your brand guidelines are strict; 900+ fonts start at Micro.

👉 [Compare Sendtric's plans and current prices](https://sendtric.com/pricing?via=794S6q)

## What "free" actually costs you

A GIF has no clock inside it. The frames and their delays are fixed when the file is built. A hosted URL works differently: when a reader opens the email, their client requests the image, and the server draws the countdown at that moment. Download the GIF and insert it as a file, and the numbers count from the moment you downloaded it. That file is already wrong by the time it reaches the inbox. Insert the image by URL, never by upload, and send yourself a test before the campaign goes out.

Even hosted timers lose precision in two big clients. Gmail fetches images through its own proxy and keeps a copy per recipient; the first open pulls a fresh countdown, later opens may be served Google's stored copy, and Google does not publish how long it keeps one. Apple Mail with Mail Privacy Protection doesn't wait for an open at all: it fetches through an Apple relay at delivery, so the frames a reader sees were drawn when the message arrived, and testing reports from 2021 put the length of that copy at two to three days. The tool controls only the moment of the fetch; the client decides when to make it. Deadlines far enough out and a first frame that reads correctly as a still image are your margin of safety.

Free tiers also differ in what happens when you cross the cap. Sendtric's free plan keeps working and adds its watermark only once you pass 10,000 monthly views. EmailTimer's accountless timers dry up after 500 opens and show a note that the free opens are used up. Kauntodaun adds a small brand line under the digits past its monthly impression caps. The word "free" hides these differences, so check which failure mode you're signing up for.

## Other free tools, and why their "free" isn't the same unit

| Tool | Free allowance | What it counts | Watermark | Cheapest paid |
| --- | --- | --- | --- | --- |
| EmailTimer.app | 500 opens without an account; 1,000 after claiming with a free account; 5,000 opens/month on a free account | Opens | None | $24/month, 250,000 opens |
| Piksio | 500 images/month | Images rendered | None | Per-recipient personalization is paid |
| Kauntodaun | 25,000 impressions/month without an account; 50,000 on a free account | Impressions | Brand line appears past the caps; never on paid | $7/month, 200,000 impressions |
| InboxTimer | Unlimited | Not capped | None | Requires a free account |

Opens, images and impressions are not interchangeable. A timer embedded in a five-email welcome flow counts every open of every email, which is why a cap that sounds generous can run out mid-campaign. InboxTimer's unlimited free tier is the most forgiving here but requires signing up; Kauntodaun and Piksio need no account at all.

## FAQ

**Why is my countdown frozen in Outlook?** Classic Outlook for Windows renders through the Word engine, and with animations disabled it shows only the first frame. On Microsoft 365 builds before version 2008 the fix is the "Play animated GIFs" box in Outlook's own options; on version 2008 and later it's the Windows-level "Show animations in Windows" setting, which neither of you can control from the send side. Make sure frame one carries the real remaining time.

**The timer animates but shows the wrong number. Why?** Two known causes: the New Outlook cached-frame bug reported to Microsoft in May 2025 and still unresolved, or cached copies from Gmail's image proxy and Apple's Mail Privacy Protection relay. Send yourself a test and compare what different clients show against the real deadline.

**What does the timer show after it hits zero?** On Sendtric's free plan, the timer stays visible at zero. Hiding it on expiry starts at Micro, and a custom expired message or expiration image starts at Standard. Several other tools show a short "Offer ended" line or hide themselves instead.

## Which one should you send

Fixed deadline, under about 10,000 views a month: Sendtric's free plan does the job with no watermark. Need per-recipient or evergreen deadlines, or want expired timers to disappear: that's Sendtric Micro, and the pricing page has current figures. Zero budget with unlimited sends and no objection to an account: InboxTimer. No signup and a cheap upgrade path: Kauntodaun.

Two checks before anything goes out. Estimate your views: a 50,000-subscriber list at a 40% open rate burns more than 20,000 views in a single send once reopens are counted, which puts you past Sendtric's free cap in one campaign. And set the deadline in your audience's time zone, because the timer counts down to one moment for everyone on the list. Then send the test to an Outlook address you actually control.

👉 [Start with Sendtric's free plan](https://sendtric.com/?via=794S6q)
