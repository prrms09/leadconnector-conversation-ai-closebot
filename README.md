# leadconnector ai chatbot: built-in Conversation AI or CloseBot? What each costs, where the limits bite, and how to pick (plan table + per-message math)

If your leads already live in LeadConnector, there are two ways to put an AI chatbot on them. One is Conversation AI, which ships inside the platform and is billed as AI usage. The other is CloseBot, a third-party sales bot built for GoHighLevel and LeadConnector accounts, with a free tier and paid plans that a 2026 third-party review prices at roughly $97 to $497 a month.

Two questions decide which one you want. Are you running your own pipeline, or a stack of client sub-accounts? And how much control do you need over what happens when a conversation goes off-script?

> **Short version.** One location, one offer, mostly FAQs and appointment booking: the built-in Bot Goals setup handles it, and you pay only the AI usage your plan meters. An agency running client sub-accounts that wants white-label access and the ability to re-bill AI costs: CloseBot's agency tier is the one built for that, at a flat $0.012 per message you can mark up.

👉 [Start CloseBot on the 7-day paid-plan trial](https://app.closebot.com/a?fpr=li87)

## CloseBot plans at a glance

| Plan | Best for | What the plans page lists | Price | Get started |
| --- | --- | --- | --- | --- |
| Free | Testing whether the bot's sales logic fits your offer | Free tier; the paid feature set is locked | $0 | [Check the free plan](https://app.closebot.com/a?fpr=li87) |
| Business | One business or a small agency running its own pipeline | 15+ templates, advanced AI agent actions, up to 100k AI replies, unlimited team seats, unlimited training uploads; message costs included in the plan price unless you go over the limit | ~$97/mo (third-party figure) | [Check Business pricing](https://app.closebot.com/a?fpr=li87) |
| Agency | Agencies managing client sub-accounts | Business features plus 50+ extra templates, 24/7 human support, re-billing, and a white-label client portal; flat $0.012 per message, re-billable | ~$497/mo (third-party figure) | [Check Agency pricing](https://app.closebot.com/a?fpr=li87) |

CloseBot's plans page lists the tiers and what sits in each one but doesn't print a monthly number. The $97 and $497 figures come from a third-party review published in 2026, so treat them as a budget range and confirm the exact amount on the checkout screen. What the official page does state plainly: **no refunds**, a free plan, and a **7-day trial on any paid plan** before the first charge.

One billing detail worth reading twice. CloseBot counts one message as one segment, unless you're using the Agent Node with extra tools and unlimited instruction size. That setup bills token costs instead, so a single message can consume more than one segment. Agencies on high-volume flows should test a week of real traffic before promising a client a fixed AI budget.

## What the built-in Conversation AI actually does

Lead Connector's own agent runs on SMS, WhatsApp, Facebook, Instagram, web chat and voice. Within those channels it answers FAQs from approved business knowledge, collects and writes contact details into CRM fields, books, reschedules or cancels appointments, triggers workflows, and hands the conversation to a person when the setup says to.

The configuration surface is a single Bot Goals tab with three parts: the prompt, the available actions, and a live test panel. The prompt splits into personality (five presets, from "Friendly and approachable" to "Formal and structured"), a goal or intent field, additional information, and custom values pulled from the contact record. The additional information box is where most of the real behavior lives. Official examples include "Ask one question at a time," "Mirror the customer's language," and "Do not guess when the answer is unavailable."

Appointment booking carries five switches: pick a calendar, send the booking link instead of booking directly, pause bot responses after a booking, trigger a workflow after a booking, and transfer to an employee or another bot after a booking. The help doc includes a warning that's easy to ignore and expensive to learn the hard way: **don't write specific available time slots into the prompt.** Availability changes, and static slot text produces wrong answers. Slots have to come from the calendar configuration.

On model quality, the official wording is that in a production evaluation "all eight GPT-5.x models matched or exceeded GPT-4.1 accuracy." No sample size, no methodology, no numbers. That's the entire published claim, so don't build a buying decision on a percentage you saw somewhere else.

## Three build layers, and which one you actually need

Most confusion about this product comes from mixing up the layers. They solve different problems and none of them is a prerequisite for the others.

### Layer 1: Bot Goals

One goal, a handful of actions, no branching. If your bot needs to answer questions, grab an email and push people toward a calendar, this is the whole job. You write the personality, the goal and a few rules, attach the booking action, and test in the side panel. Nothing here requires the flow canvas.

### Layer 2: Flow Builder

The canvas looks like the Automations workflow builder and behaves nothing like it. The help doc repeats that point in callout boxes because people assume their automation knowledge transfers. It doesn't.

The first mechanic to internalize is the difference between looping actions and one-shot actions. **Capture Information and Book Appointment keep working toward their objective across multiple messages** until the objective is met or a clear exit appears, like the contact saying they don't want to book. **AI Message and Custom Message fire exactly once** and move on. Build a booking flow without an exit condition and you get a bot that asks for the appointment four times in a row.

The second mechanic is what `[END]` means. It marks the end of a goal, not the end of the conversation. The contact stays there, chat continues, and there's no objective anymore unless you end things explicitly through max messages, a timeout, or the End Conversation action (which can also reactivate the bot after a set number of hours).

Third, triggers. The default Chat Initiated trigger is the only thing that can start a flow. Custom triggers can't launch a flow; they fire after a contact reaches `[END]`, sending the conversation back to an earlier point. You get a maximum of three, each with a priority from 1 to 10 (higher wins when several could fire) and a sensitivity setting of Low, Medium or High that decides how readily the AI abandons the current path. Mid-flow interruption is described in the help doc as coming later, so routing around an in-progress flow today means combining AI Splitter with If/Else branches. AI Splitter sends no message and collects nothing; it only classifies what's already been gathered, and it needs a "no condition met" fallback branch or the flow dead-ends.

Fourth, Transfer Bot. It moves the contact to a different bot, exits the current flow, and doesn't come back unless another transfer sends them home. That's deliberate. It's for paths that look alike but differ in details that would confuse a single context, like car insurance split by state.

### Layer 3: Agent Studio and the API

Agent Studio is the visual builder for agents, tools, routing, knowledge, tests and versions. AI Studio, despite the similar name, is something else entirely: a conversational builder for websites, landing pages, forms and booking pages. Generated forms and booking components in AI Studio are **not connected automatically**; someone has to complete the account-level connection step.

Programmatic creation goes through `POST /conversation-ai/agents` with a Bearer token, the `conversation-ai.write` scope and a `Version: v3` header. Mode takes `off`, `suggestive` or `auto-pilot`. Two fields trip people up: setting `fullPrompt` overrides personality, goal and instructions entirely at generation time, and `respondToImages` and `respondToAudio` both default to `false`, so a bot that ignores photos and voice notes is behaving as configured, not broken.

## The numbers that decide whether a long conversation holds

| Setting | Ceiling | What it controls |
| --- | --- | --- |
| Max messages (Flow Builder) | Set up to 100 | How long a flow can run before it stops |
| `autoPilotMaxMessages` (API) | Default 75, max 100 | Messages before human intervention is required |
| Objective description | 500 characters | How much instruction fits in one Capture Information step |
| `waitTime` | 5 minutes / 300 seconds | Delay before the agent replies |
| `sleepTime` | 48 hours / 2,880 minutes | How long the bot stays quiet |
| Custom triggers | 3 | Number of alternate entry points after `[END]` |
| Trigger priority | 1 to 10 | Which trigger wins when several match |

One inconsistency worth knowing if you build multi-channel: the marketing page lists SMS, WhatsApp, Facebook, Instagram, web chat and voice. The API channel enum adds `Email` and `Live_Chat`. If email is part of your plan, confirm it's enabled for your account before you promise it to anyone.

## Where CloseBot's model differs

CloseBot is a dedicated sales bot rather than a feature inside the CRM. Per the third-party review, connection happens through LeadConnector OAuth with permissions for contacts, conversations, calendars and workflows, and full deployment takes 3 to 8 hours per sub-account once you count knowledge base training and conversation design. That setup estimate is the most useful line in the review, because it's the number nobody puts on a pricing page.

The agency tier is where the economics separate. A flat $0.012 per message that you can re-bill means the AI cost is a pass-through line item rather than a margin hit, and the white-label client portal means the bot doesn't carry someone else's logo. If you're charging clients $100 to several thousand a month for AI receptionist work, that structure matters more than any individual feature.

What it doesn't give you: refunds. There's a free plan and a 7-day trial on paid tiers, so the trial is your entire evaluation window. Book a real test conversation and a real calendar booking inside those seven days.

|  | Lead Connector Conversation AI (built in) | CloseBot |
| --- | --- | --- |
| Where it runs | Inside the LeadConnector account | Separate platform connected to the account |
| How AI is billed | Usage-based on Launch and Growth; bundled on AI Unlimited | Free tier, paid tiers, per-message on Agency |
| Configuration | Bot Goals, then Flow Builder, then Agent Studio or API | Conversation flows, knowledge base, escalation rules |
| White label and re-billing | Platform-level, not part of the bot itself | Included on the Agency tier |
| Commitment | Tied to your platform plan | 7-day trial, no refunds after billing |

## What a month of messages costs

CloseBot Agency runs $0.012 per segment. At 5,000 messages a month that's $60 in message costs on top of the plan fee; at 20,000 messages it's $240. Add the reported $497 plan price and a 20k-message month lands near $737 before any markup. Re-billed at cost to clients, the message portion is neutral; the plan fee is your overhead.

Lead Connector meters AI usage on Launch and Growth and bundles eligible unlimited premium AI usage into AI Unlimited. The plan page separates the tiers on that basis rather than quoting a per-conversation rate, so the honest way to budget is to run your real conversation volume for a month and read the usage line.

If you're weighing the two, that's the deciding variable. Predictable per-message pricing favors CloseBot at high volume. Low, spiky volume inside a platform you already pay for favors the built-in bot.

👉 [See CloseBot's current plans before you run the numbers](https://app.closebot.com/a?fpr=li87)

## Questions that come up before signing up

**Do I need CloseBot if LeadConnector already has Conversation AI?** No. They solve overlapping problems from different angles. The built-in bot keeps everything in one system with one bill. CloseBot adds a dedicated sales layer with white-label and re-billing for agencies.

**Can the bot book into my real calendar?** Both can. The built-in version has five booking switches including send-link-only and pause-after-booking. CloseBot connects to GoHighLevel calendars through the OAuth integration.

**How do I stop it from messaging someone ten times?** Set a max message count (up to 100 in Flow Builder, 75 default via API), give each Capture Information objective a maximum attempt count, and use End Conversation where a hard stop belongs.

**Will it invent answers?** Any bot will if the knowledge base is thin. The built-in version tells you to add "do not guess when the answer is unavailable" to the prompt, and its own documentation notes that knowledge quality depends on how well the source material is maintained. Neither product removes the need for human review on edge cases.

**What if I don't like it?** CloseBot has no refund policy. Use the free plan or the 7-day trial to test properly, and don't enable a paid tier on a client account before you've run a booking end to end.

## How to decide

- **One location, FAQs plus booking, no branching:** Bot Goals alone. Skip Flow Builder entirely; the looping actions will cause more trouble than they solve.
- **Multiple intents that need routing, or qualification steps that must complete before booking:** Flow Builder, with exit conditions written into every looping action.
- **Agency with client sub-accounts, white-label needs and AI costs you want to re-bill:** CloseBot Agency. The $0.012 per message and the client portal are the reason.
- **Single business that wants a sales-focused bot outside the platform:** CloseBot Business, with the free tier first to test the conversation design.

Two things to confirm on the checkout screen before you pay: the actual monthly amount (the plans page doesn't print it, and the $97/$497 range is third-party reporting), and whether your expected message volume sits inside the plan's included replies or tips into overage. Both change the real monthly cost more than any feature comparison will.

👉 [Check current CloseBot pricing and start the trial](https://app.closebot.com/a?fpr=li87)
