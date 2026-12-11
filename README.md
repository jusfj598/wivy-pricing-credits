# Wivy AI Pricing: Is $0.04 a Second Real, Do You Need Create or Pro, and What's Refundable? (Full Credit Cost Table)

Wivy AI pricing comes in three shapes as of December 2026: a **$15 pay-as-you-go pack of 2,000 credits**, **Create at $39 a month** ($21 a month billed yearly) and **Pro at $149 a month** ($82 yearly). The "$0.04 a second" on the homepage is the 480p rate for Seedance 2.5 at the $15 pack price. The same 10-second clip at 1080p costs 644 credits, which works out to **$4.83**.

That gap is the whole story of this pricing page. Below are the plans, what each credit buys at the resolution you'll actually use, the billing details that don't match from page to page, and the money you can't get back.

> **Quick pick:** start with the $15 pack of 2,000 credits. There's no subscription and no free trial, so it's the cheapest way to find out what a clip you'd keep actually costs. Move to yearly Create at $21 a month once you're generating every month, because that drops the rate to $7 per 1,000 credits. 👉 [Get the 2,000-credit pack for $15](https://wivy.ai/?ref=likk)

## The plans, in one table

| Plan | Price and billing | Credits | Best for | Buy |
| --- | --- | --- | --- | --- |
| Pay as you go | $15 for 2,000 credits, no subscription (the pricing FAQ lists top-ups at $19 per 1,000) | 2,000 per purchase | Testing models, one-off projects | [$15 starter pack](https://wivy.ai/?ref=likk) |
| Create | $39/mo, or $21/mo billed yearly | 3,000 per month | One person producing weekly | [Create plan](https://wivy.ai/?ref=likk) |
| Pro | $149/mo, or $82/mo billed yearly | 20,000 per month, plus 133 bonus | Small teams needing seats and more generations at once | [Pro plan](https://wivy.ai/?ref=likk) |
| Enterprise | Custom | Custom | Volume buyers negotiating rates | [Ask about Enterprise](https://wivy.ai/?ref=likk) |

Every tier, including pay as you go, includes all the models, HD to 4K export, watermark removal and commercial use, according to the pricing page. Plans add seats and a higher number of simultaneous generations.

Yearly billing is where the real discount sits. Create drops by $18 a month, Pro by $67 a month. Pro's yearly rate of $82 for 20,000 credits is $4.10 per 1,000, which is the cheapest published number on the page and roughly half the monthly Create rate of $13.

## Why $0.04 a second is a 480p number

Wivy's credit table charges by the second, and the per-second rate climbs steeply with resolution. The headline rate matches Seedance 2.5 at 480p, the lowest setting available. Here's what one finished clip costs at the two pay-as-you-go figures the site quotes:

| Clip | Credits | At $15 per 2,000 | At $19 per 1,000 |
| --- | --- | --- | --- |
| Seedance 2.5, 480p, 10 sec | 54 | $0.41 | $1.03 |
| Seedance 2.5, 720p, 10 sec | 255 | $1.91 | $4.85 |
| Seedance 2.5, 1080p, 10 sec | 644 | $4.83 | $12.24 |
| Kling 4.0, 720p, 10 sec | 121 | $0.91 | $2.30 |
| Kling 4.0, 1080p, 10 sec | 268 | $2.01 | $5.09 |
| Veo 3.1, 1080p, 8 sec | 159.2 | $1.19 | $3.02 |

The dollar columns are conversions from Wivy's own credit rates, not prices printed on the site. The two columns exist because the plan card and the FAQ disagree: 2,000 credits for $15 works out to $7.50 per 1,000, while the FAQ's top-up price of $19 per 1,000 is more than double that. At $7.50, the pack beats monthly Create ($13 per 1,000). At $19, monthly Create is the cheaper option. Check the number at checkout before you decide which one you're buying.

1080p is where budgets break. A single 10-second Seedance clip at full resolution costs about twelve times the 480p version at the same credit rate. If your plan assumed $0.04 a second across the board, run your actual settings through the table first.

## What 3,000 credits actually produces

Create's monthly allowance is small in practice. Wivy's own conversion table gives **117 seconds of Seedance 2.5 at 720p**, which is 11 complete 10-second clips. The same 3,000 credits buy 247 seconds of Kling 4.0 at 720p (24 clips), or 150 seconds of Veo 3.1 at 1080p (18 clips at eight seconds each).

Those figures assume every generation is a keeper. Generative video rarely works that way, so budget two or three attempts per usable clip and Create realistically covers three to five finished shots a month. If you need more than that, do the arithmetic before subscribing: at $4.83 per 1080p Seedance clip on the $15 pack rate, the $149 Pro plan pays for itself at roughly 31 full-resolution clips a month.

👉 [See the Create plan at $39 a month](https://wivy.ai/?ref=likk) if 11 clips per month covers your output; otherwise price Pro against your real volume first.

## The terms that change the math

**All payments are final.** Wivy's refund policy states every payment is non-refundable apart from rights the law gives you. There is no free plan, no trial and no free credits. The $15 pack is the only cheap way to test the platform, and that $15 is gone whether or not you like the output.

Credits may or may not expire. The pricing page says credits from plans and top-ups never expire. The terms say credits last for the period shown when you buy. Those can't both be right, so read what the checkout page says before you commit to a large top-up.

Which balance pays for what is also unresolved. The pricing FAQ says API, SDK and MCP calls draw on a separate Developer USD balance at API rates. The homepage and the MCP page both say you pay from one credit balance, at the same rates in the app, through MCP and through the API. Confirm the answer in your dashboard's Billing section before you fund an API workflow.

Two smaller items worth knowing. A single top-up above **$200** comes with **$50 in bonus credits**. And Wivy assigns you whatever rights it holds in your outputs, but doesn't promise they're unique or copyrightable, and each model maker's own terms still apply on top.

The platform also bans cloning a real person's face or voice without documented consent, fake endorsements and deceptive deepfakes, and requires AI labelling where a platform or the law demands it. If client work involves real people, that clause matters more than the price.

👉 [Start with the $15 pack before committing to a plan](https://wivy.ai/?ref=likk) — it's the only way to test a platform with no refunds and no trial.

## API and MCP: what you're charged and what to lock down

Every API or MCP generation runs through three steps: a quote, your approval, then the submit. The quote shows a maximum price in US dollars, so you see the ceiling before anything is deducted. Workspace owners can set daily and monthly spending limits, which is the control I'd configure before letting an AI agent anywhere near a funded balance.

The MCP server connects Claude through Customize → Connectors, ChatGPT through a custom MCP server entry, and tools like Cursor or Codex with a scoped API key used as a Bearer token. Setup steps and the server address live in Wivy's MCP documentation, and the menus shift often enough that you should follow the docs rather than a screenshot.

On the API side you get one Bearer key with scopes, TypeScript and Python SDKs, auto top-up and low-balance alerts. Video jobs run in the background, so the flow is quote, submit, then poll for the result. Uploads cap at 100 MiB per file and are kept for 90 days. Wivy's own announcement claims no concurrency or hourly limits.

The security detail buried in the terms: API keys and MCP connections act with the full authority of your account. Give each tool its own restricted key instead of reusing one master key across every integration.

## Is Wivy the cheapest? What its own comparison table shows

Wivy calls itself the lowest-priced option and backs it with a table comparing its API rates against fal, Higgsfield and kie.ai, using competitor prices it says it checked on 17 November 2026. These are Wivy's numbers, not independently verified, and the table doesn't state resolution, clip length or mode for any row.

| Model | Wivy | fal | Higgsfield | kie.ai |
| --- | --- | --- | --- | --- |
| Seedance 2.5 | $0.04 | $0.215 | $0.206 | $0.14 |
| Kling 4.0 | $0.09 | $0.157 | $0.157 | $0.1425 |
| GPT Image 2 | $0.0058 | $0.006 | not listed | $0.03 |
| Nano Banana 2.1 | $0.0192 | not listed | not listed | $0.02 |
| OmniHuman 2 | $0.0893 | not listed | not listed | $0.07 |

Two things stand out. Even in Wivy's own table, **kie.ai is cheaper on OmniHuman 2**. And because Wivy's figures start "from" the lowest setting while the competitors' rows carry no settings at all, the comparison isn't like for like. The listed rates are low, but "cheapest" isn't proven.

Keep model versions straight when you compare. GPT Image 2 at $0.0058 an image and GPT Image 2.5, quoted at $0.0288 in a promotional post, are different models; the higher figure isn't a price increase. The same goes for ElevenLabs voice pricing, listed at $0.068 and $0.0672 per 1,000 characters in different places, which is rounding, not a discount.

Quality claims are harder to check. One user replying to Wivy's launch post said a bitrate test put Wivy level with Krea and ahead on price, with another tool producing a higher bitrate but a less cinematic result. That's a single reply from one account, not a benchmark.

## Who should skip it

Skip Wivy if you only ever use one model and that model's own app sells a flat monthly plan you're happy with. You'd be paying for breadth you don't use.

Skip it if you need a refund window or a free tier to evaluate output quality. Neither exists here.

Skip it if you're producing UGC-style product ads with AI actors as your main job. The same company runs MakeUGC for that specific format, with plans from $59 a month and a $1 start, and the workflow is built around it rather than around a model picker.

## How to choose in one minute

Testing models, or making fewer than ten clips a month: **the $15 pack**. Nothing else makes sense until you know your cost per keeper.

Producing weekly at 720p: **yearly Create at $21 a month**. $7 per 1,000 credits, 3,000 credits a month, roughly 11 Seedance clips at 720p.

Running a team with several seats, or pumping out more than 30 full-resolution clips a month: **yearly Pro at $82 a month**. The $67 monthly saving over the $149 rate only pays off if you'll genuinely burn 20,000 credits.

Three checks before you pay. Confirm at checkout whether your credits have an expiry date, since the pricing page and the terms disagree. Confirm in Billing which balance your API or MCP calls draw from. And generate one clip at the resolution you'll really use, then divide its cost by the number of takes you kept, because that number is your actual price per second.

👉 [Open Wivy and check the live rate for the model you'll use](https://wivy.ai/?ref=likk)
