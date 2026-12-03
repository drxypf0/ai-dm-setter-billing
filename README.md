# AI DM appointment setter: what it costs per month, how per-message and per-conversation billing change the math, and when you don't need one (CloseBot's plans inside)

AI DM appointment setters in this category list between $79 and $400 a month, and the billing unit behind the number matters more than the number. CloseBot runs on a different model from most of them: a free tier capped at 100 messages a month, a Business plan that folds message costs into the subscription, and an Agency plan at $0.012 per message that you re-bill to clients at your own markup. It also expects you to plug in your own OpenAI or Anthropic API key, which adds a line to your bill that the pricing page doesn't put in front of you.

It's worth paying for when DMs arrive faster than anyone on your team can answer and one booked call covers several months of the subscription. It isn't worth it when you get a handful of DMs a week, or when the only thing you send back is a link.

What follows covers what these agents actually do inside a conversation, when your leads really write in, the human cost you're comparing against, and how to turn three different billing models into one number you can compare.

> **Quick pick:** If your client conversations already live in GoHighLevel or HubSpot, start on CloseBot's free plan (100 messages a month) and move to Business once you pass it. If you sell straight out of Instagram with no CRM behind it, a DM-native tool will get you live in an afternoon instead. 👉 [See CloseBot's current plans and per-message rates](https://closebot.com/plans?fpr=li87)

## CloseBot's plans, side by side

CloseBot splits into three plans. The public plans page shows the per-message rate and what's bundled; it doesn't publish a monthly subscription figure for Business.

| Plan | What you get | Price | Best for | Link |
| --- | --- | --- | --- | --- |
| Free | Agent builder, 1 MB knowledge library, 100 messages a month | $0, then $0.08 per message over the cap | Testing an agent on your own offer | [Start on the free plan](https://closebot.com/plans?fpr=li87) |
| Business | Message costs bundled into the subscription, wallet-based overage protection when you go past the limit | Monthly figure isn't shown on the public plans page | Running your own inbox at volume | [See how Business is billed](https://closebot.com/plans?fpr=li87) |
| Agency | White-label client portal, re-billing, 50+ extra templates, 24/7 human support, 7-day trial | $0.012 per message, re-billable at your markup | Agencies reselling setter services | [Compare the Agency plan](https://closebot.com/plans?fpr=li87) |

The plans page also lists up to 100k AI replies, unlimited team seats and unlimited training uploads across the paid tiers, plus native HubSpot and HighLevel integrations.

Two costs sit outside that table, and both are documented in CloseBot's help docs rather than on the plans page. First, V2 requires your own API key from a provider like Anthropic or OpenAI, and the subscription doesn't cover those token costs. Second, if you build with the Agent Node and unlock the larger instruction size and extra tools, you're billed token costs instead of message segments, so a heavy agent can cost more per message than the segment count implies. Budget for both before you set CloseBot against a flat-rate tool. 👉 [Check the token and overage terms](https://closebot.com/plans?fpr=li87)

## What the agent is doing during a 24-message conversation

The median conversation that ends in a booking runs 24 messages, 14 of them from the lead. That figure comes from Setor's own dashboard, covering 48 accounts over 90 days as of November 2, 2026, so treat it as one vendor's operating data rather than an industry audit. The same dataset puts the median time from first message to booked slot at 4.4 hours, with one conversation in four getting a time inside 54 minutes.

Reply speed in that dataset: median 2 minutes 24 seconds, 88.2% out within five minutes. The delay is deliberate. Default behaviour is a random 10 to 180 second pause after the lead's last message, so the person can finish typing instead of getting cut off mid-sentence. Users set the range.

A 24-message thread is where keyword flows fall apart, because the lead's fifth message is usually the one nobody scripted. CloseBot's answer to that is architectural: you describe the objective, attach knowledge and tools, and let the agent reason through the thread rather than drawing a button tree. The plans page sells "Advanced AI Agent Actions" and an Agent Node; that's the machinery for a tool-using agent, not a branching flowchart.

Qualification happens in the same thread. In the 90-day Setor dataset, 17,935 people were filtered out before reaching a closer's calendar, and 97 in 100 of those decisions were made by the setter itself. Whether that number transfers to your offer depends entirely on how precisely you can write your fit criteria. Vague criteria produce a polite agent that books anyone.

## When your DMs actually arrive

This is the part that decides whether you need the tool at all. Across those same 48 accounts and 5,078 bookings in 90 days, **68.8% of bookings were made outside 9:00 to 17:00 on a weekday**. The day-by-day split: Monday 866, Tuesday 719, Wednesday 652, Thursday 588, Friday 649, Saturday 690, Sunday 915. Sunday is the strongest day of the week and Thursday the weakest, a 327-booking gap. Weekends account for 31.6%, and 706 bookings landed between 22:00 and 7:00. The timezone is Warsaw, which covers nearly all of the accounts in the sample.

Read that as a staffing problem rather than a marketing one. A team working 9 to 5 is offline for two of every three bookings it eventually gets. If your own inbox follows the same shape, the question stops being "can I afford an AI setter" and becomes "how many leads am I currently losing between Friday evening and Monday morning".

Channel mix matters too: 34% of booked calls in that dataset came from Messenger rather than Instagram. If you've been treating Messenger as an afterthought, the data says otherwise.

## What a human setter costs to compare against

PayScale's US averages for appointment setters, drawn from 57 salary profiles and updated October 15, 2026, put base pay at **$13 to $21 an hour, plus $9,000 to $15,000 a year in commission**. For a single shift of DM coverage, Setterr quotes **$1,500 to $4,000 a month**.

Put the two side by side. At the low end of the AI market you're paying $79 to $149 a month; at the top, $400. That's somewhere between 5% and 20% of one human shift, before you count the commission. A tool at $250 a month needs to produce roughly one extra booked call every month or two to justify itself, depending on what your calls are worth.

The comparison isn't purely financial, though. A human setter reads tone, handles the weird edge cases and remembers that this lead rescheduled twice. An AI setter works every hour, applies the same qualification rule to lead 400 as to lead 1, and needs someone to audit its transcripts. Most teams that report good results run both: the agent covers nights and weekends, a person handles the threads that need judgment. G2 reviewers of CloseBot describe exactly this arrangement, with one user calling it "super helpful as a tool that accompanies my part-time appointment setter".

## Three billing models, one conversion

Pricing pages in this category quote in units that can't be compared directly. Here's what each one actually charges for:

- **Per conversation.** Setterr charges $250 a month for 500 AI conversations and $400 for 1,000, with no per-lead fee and no contract. A "conversation" is a thread, so a lead who sends 40 messages costs the same as one who sends three.
- **Per AI message.** Swepety's Starter is $79 for 900 messages, Pro is $149 for 2,000, and Agency is $399 for five Instagram accounts at 5,000 messages each, plus $49 a month per extra seat. ManySetter is $119 per live setter for 1,500 replies, with extra blocks at $39 per 500.
- **Per seat or per setter.** ManySetter's $119 is charged per live setter, and each one includes five team member seats. Add a team member for $9 a month.
- **Per message plus your own API bill.** CloseBot's Agency rate is $0.012 per message, re-billable; Business bundles messages into the subscription; Free allows 100 and charges $0.08 each after that. Token costs from your AI provider sit on top.

To compare them, convert your own numbers into outbound AI messages. Take your monthly DM conversations, multiply by the outbound messages per conversation, and you have the unit two of these four models charge in.

A worked example. Say you handle 300 conversations a month and the agent sends roughly 10 messages in each, which is what a 24-message thread with 14 lead messages implies. That's 3,000 outbound AI messages.

- Setterr: 300 conversations fits inside the $250 tier (500 allowance).
- Swepety: 3,000 messages exceeds Pro's 2,000, so you'd be buying top-ups or stepping up.
- ManySetter: 3,000 replies needs two setters at $119, or one setter plus three extra 500-reply blocks.
- CloseBot Agency: 3,000 × $0.012 is $36 in platform message fees, plus your token bill, plus the agency subscription.

Run the same arithmetic on your real inbox before you look at any pricing page twice. A tool that looks $100 cheaper per month can be the more expensive one at your volume.

## Will it get your account banned, and can you take over?

The ban question has a factual answer. Meta enforces a 24-hour messaging window: automation can only run within 24 hours of the lead's last message. Tools that respect it connect through Meta's official Instagram Messaging API and never ask for your password or use session-cloning tricks. Tools that ignore it are the ones that get accounts restricted.

CloseBot takes a different route to the same problem. It connects to your CRM through native HubSpot and HighLevel integrations and works the text channels inside that inbox, so the messaging policies that apply are those platforms' own. If your business already runs on GoHighLevel, that's an advantage: the agent sits where your pipeline and your team already are. If you don't have a CRM, it's an extra system to buy and maintain before the agent answers a single DM.

On takeover, the standard across this category is that a human reply stops the automation for that contact. Setor switches the AI off the moment you answer from the Instagram app and cancels queued messages; Swepety pauses for 24 hours after a manual reply; Setterr runs draft mode by default so nothing sends until you approve it. Ask any vendor you're evaluating to show you the takeover step before you buy.

One operational caveat from CloseBot's own users: a G2 reviewer noted it "can require a lot of user management to prevent it from sending a message to the wrong people", with manual unsends as the cleanup. Others report UI bugs and inconsistent support response times alongside praise for setup speed and time saved. Plan on reviewing transcripts weekly for the first month. 👉 [Test it on your own DMs first](https://closebot.com/plans?fpr=li87)

## Who shouldn't buy an AI DM appointment setter

Three groups should skip this category entirely.

If you get a handful of DMs a week, a free tier or a $30 flow builder handles it. CloseBot's free plan exists for exactly this and stops at 100 messages a month for a reason.

If the only thing you send back is a booking link or a lead magnet, a keyword flow does the job for less money and less setup. The value of an agent shows up in threads that need qualification, objection handling and follow-up, not in link delivery.

If you can't write down your fit criteria in three or four concrete rules, don't buy yet. An agent with vague instructions will book unqualified calls and you'll conclude the category doesn't work, when the problem was the brief. Setor's 97-in-100 figure for self-filtered bookings only holds for accounts with sharp criteria.

## How to choose

Match the plan shape to your situation rather than to the feature list.

**Solo operator, one Instagram account, under 500 conversations a month.** Start with a DM-native tool at the low end of the range, or CloseBot's free plan if you already have a CRM. The deciding factor at this size is setup time, not features.

**Business running its own inbox on GoHighLevel or HubSpot.** CloseBot Business, because the agent lives inside the CRM you already pay for and message costs come bundled. Confirm the monthly subscription figure and your token spend before you commit.

**Agency with several client accounts.** CloseBot Agency, where the white-label portal and $0.012 re-billable rate are the point. Swepety Agency at $399 for five accounts and ManySetter's per-setter model are the alternatives to price against it.

**Done-for-you, no setup on your side.** Expect to pay an agency on top of any software subscription. The tool cost becomes the smaller line item.

Two things to confirm before you enter a card number. First, how your monthly volume converts into the plan's billing unit, including what an overage costs. Second, whether AI provider tokens are your bill or theirs, and roughly how much they'll add. With CloseBot V2 they're yours, and that changes the true monthly cost by an amount only your own transcript volume can tell you.

👉 [Pick the CloseBot plan that matches your monthly DM volume](https://closebot.com/plans?fpr=li87)
