# Bright Data free trial: how long does it last, do you need a credit card, and what do 5,000 monthly credits actually buy? (7-day Playground vs 30-day Limited Trial, and why proxies work differently)

Signing up gets you two free things at once. The first is a 7-day Playground trial that requires no credit card. The second is a recurring free tier of 5,000 credits a month, worth roughly $7.50, which renews on the 1st and keeps renewing long after the Playground week is over. A third mechanism, the 30-day Limited Trial carrying a $5 credit for proxy services, only appears once you verify your account.

Three clocks start from one signup. That is why descriptions of the Bright Data free trial contradict each other, and why "is it 7 days or 30?" has no single answer. What follows separates the three, puts real numbers on what 5,000 credits buy, lists which products sit outside the free allowance, and covers what happens to your card at the end.

**The short version**

> Testing a scraping API, search data or a cloud browser: the 5,000 monthly credits are enough for a genuine evaluation, and they cost nothing.
> Testing residential, ISP or datacenter proxies: verify your account and use the 30-day Limited Trial. The monthly credits do not touch proxies.
> Moving into production: compare pay-as-you-go against the $499/month plan for that specific product before you deposit anything.

👉 [Start the free Bright Data trial](https://get.brightdata.com/1i6720kvc3fm)

## Playground, free tier and Limited Trial: what each one really is

|  | Playground mode | Monthly free tier | Limited Trial |
| --- | --- | --- | --- |
| **How long** | 7 days from signup | Recurring, resets on the 1st | 30 days |
| **Card required** | No | No | No, but account verification is |
| **What it covers** | Platform exploration. Proxy networks and Web Unlocker are unavailable to personal-email accounts with no payment method on file | 5,000 credits shared across Web Unlocker API, SERP API, Web Scraper API, Scraper Studio and Browser API | $5 credit for any proxy service, plus Web Unlocker access |
| **Best for** | Checking whether the dashboard and docs fit how your team works | Evaluating the API products against real targets | Testing residential, ISP or datacenter proxies before committing |

The 7-day clock and the monthly clock both start at signup. The 30-day clock starts when you verify your account, which makes verification the only way to reach proxies inside your first week. That $5 is a credit with an expiry date, not a discount, and anything left when the 30 days end is gone.

Two conditions are worth checking before you plan around the 30-day option. It does not apply in certain countries, and if you don't see it in the Control Panel, the fallback is to fund the account, with a $10 minimum for pay-as-you-go. Verification is also what lifts the Playground restrictions on speed, bandwidth and requests per second.

## What Bright Data costs once the free allowance runs out

Bright Data prices each product on its own meter. There is no single subscription that switches everything on, so the honest comparison is per product: what a request, a record or a gigabyte costs on pay-as-you-go, and where the monthly plan starts paying off.

| Product | Free allowance | Pay as you go | Monthly plan | Start |
| --- | --- | --- | --- | --- |
| Residential proxies | None | $8 per GB at list | $499/mo for 141 GB, $999 for 332 GB, $1,999 for 798 GB | [Start free](https://get.brightdata.com/1i6720kvc3fm) |
| Web Unlocker API | 5,000 shared credits/mo | $1.50 per 1,000 requests | $499/mo Scale plan | [Start free](https://get.brightdata.com/1i6720kvc3fm) |
| SERP API | 5,000 shared credits/mo | $1.50 per 1,000 requests | $499/mo Scale plan | [Start free](https://get.brightdata.com/1i6720kvc3fm) |
| Web Scraper API | 5,000 shared credits/mo | $1.50 per 1,000 records | $499/mo Scale plan | [Start free](https://get.brightdata.com/1i6720kvc3fm) |
| Browser API | 5 credits per MB, about 1 GB/mo | $8 per GB | $499/mo Scale plan | [Start free](https://get.brightdata.com/1i6720kvc3fm) |
| Enterprise | — | Quoted | Quoted | [Talk to sales](https://get.brightdata.com/1i6720kvc3fm) |

The three residential tiers deserve a closer look because the per-GB rate is not what you pay in month one if you buy the smallest plan. The $499 tier includes 141 GB and is displayed at $3.50 per GB against a $7 list rate, using the 50% coupon currently shown on the residential page. The $999 tier gives 332 GB at a displayed $3.00 per GB, and the $1,999 tier gives 798 GB at $2.50. Above 1 TB the pricing becomes custom.

Two billing details affect the real cost. Residential and mobile traffic waits on a compliance check before it flows, so a residential purchase is not instant. Monthly plans bill on the 1st, and volume included in a plan does not carry into the following month, which means an oversized plan used lightly costs more than pay-as-you-go for the same traffic.

## What 5,000 credits buy, product by product

All five eligible products draw from one shared pool, so you can split the 5,000 credits across a few of them during an evaluation instead of picking one.

| Product | Credit cost | What 5,000 credits cover |
| --- | --- | --- |
| Web Unlocker API | 1 per request | 5,000 page fetches through anti-bot protection |
| SERP API | 1 per request | 5,000 search queries |
| Web Scraper API | 1 per delivered record | 5,000 records |
| Scraper Studio | 1 per page load | 5,000 page loads |
| Browser API | 5 per MB of traffic | 1,000 MB, close to 1 GB |

Do the division and the shape of a free month becomes clear: 5,000 requests is about 166 a day. A daily price check across 100 product pages plus 60 searches fits comfortably. A one-off crawl of a 5,000-page catalogue fits exactly once. An hourly job that re-checks 1,000 pages will exhaust the pool in five hours and then stop until the 1st.

That arithmetic also explains why the free tier is best treated as an evaluation budget rather than a small production budget. The Bright Data MCP server pulls from the same pool, so any agent or coding-assistant integration you wire up spends the same credits: its advertised 5,000 requests per month is this pool, with search running on the SERP API and page fetching on the Fetch API.

## Can you use residential proxies for free?

No. Datacenter, ISP and residential proxies sit outside the monthly 5,000 credits entirely. What exists instead is a separate one-time $2 trial credit on signup that expires after 7 days, plus a $5 bonus when you add a payment method, valid for 30 days. The Limited Trial's $5 credit is the same money described from the other direction.

This is the single most common mismatch between what people expect from a Bright Data free trial and what they get. Someone who wants to route a scraper through rotating residential IPs for a month cannot do it on the free tier, no matter how light the traffic is. The realistic free window for proxies is a few dollars of credit, which is enough to confirm that a zone works, that your certificate is installed and that your target site responds the way you expect, and not much more.

Adding a card is a verification step. It does not trigger a charge on its own; billing only starts when you deposit funds and then spend beyond the free allowance.

👉 [See what the $5 proxy trial credit covers](https://get.brightdata.com/1i6720kvc3fm)

## Limits that only show up in the documentation

**Rate limit while unfunded.** Accounts without funds are capped at 1,000 requests per minute across SERP API, Web Unlocker API and proxies. You can see the exact figure in the Control Panel under the zone's Overview tab, in Access details. The cap lifts automatically once you add funds.

**Playground is not a load test.** The docs describe Playground mode as small-scale testing and exploration, explicitly not for large-scale tests or production. Speed, bandwidth and requests per second are all constrained until you verify.

**Credits expire monthly.** Unused credits are forfeited on the 1st. There is no rollover and no way to bank a quiet month for a busy one.

**Not every account type gets the free tier.** Accounts on custom pay-as-you-go pricing and pre-commit subscription accounts are excluded. If you upgrade to a pre-commit plan, monthly free credits stop, though whatever is left at the moment of upgrade can still be spent.

**Tracking usage is straightforward.** The Billing Overview page has a Free Tier Credits block showing the remaining balance and the next renewal date, and the same included/used/left figures are available programmatically from the Account Management API's free tier endpoint. Free-tier accounts can open support tickets or ask the in-dashboard assistant, Sophie.

## Will the trial charge you automatically when it ends?

No, and the mechanism is worth understanding because it is unusual. Bright Data runs a pre-paid wallet: you are only ever charged for money you deliberately deposit. With no deposit, an exhausted free tier is a hard stop. Requests return an error and you are prompted to top up. There is no surprise invoice and no silent conversion into a paid subscription.

If you have deposited funds, usage rolls onto that balance at pay-as-you-go rates and service continues without interruption. Auto-recharge is optional and works on a threshold rather than a target: when your available balance falls below a quarter of the amount you configured, rounded up, it charges that amount once. It does not top the balance back up to a fixed level, and the amount must be a whole number of dollars.

The practical consequence for a trial is simple. Skip the deposit and the worst outcome is an error message on the 1st of the next month when the credits reset. Deposit $10 and the free credits still get consumed first, with pay-as-you-go rates applying only after they run out.

👉 [Check how the pre-paid wallet works before you deposit](https://get.brightdata.com/1i6720kvc3fm)

## Two setup details that waste the first hour

**Product credentials are not your account password.** Proxy, Web Unlocker and Browser API usernames and passwords are created per product, inside that product's Overview tab. The password you use to sign in to the website only opens the dashboard. Teams that hand out the dashboard login and expect it to work in a proxy string lose an afternoon to 407 errors.

**The old proxy ports are dead.** Bright Data now serves traffic on port 44445, introduced alongside a new root certificate in July 2026. The certificates on ports 22225 and 33335 expired on 25 September 2026 at 00:00 UTC, and traffic still pointed at them fails. Port 44445 uses `brightdata_root_ca_44445.crt`, and any zone that requires KYC or an SSL certificate, including residential, Web Unlocker and SERP zones, needs the certificate that matches the port in use. Your network team also needs outbound access to `brd.superproxy.io` on 44445.

Two smaller items belong on the same checklist. Set an IP allowlist on each proxy zone so only known servers can use it, after confirming your outbound IP is static, or you will lock yourself out. And if you plan to authenticate by IP and port alone rather than by API key or username, the Proxy Manager tool handles that.

## Who the free trial suits, and who should skip it

The free tier fits developers and small data teams who need to pull public web pages at a volume that anti-bot systems would otherwise block, extract structured search results, or run Puppeteer and Playwright scripts against a hosted browser with unblocking built in. It also fits anyone who wants to test whether the SERP API's JSON output is good enough to replace a homegrown parser.

It does not fit people looking for a free VPN or a private browsing proxy. Bright Data states plainly that it is not a VPN and does not encrypt your traffic; it is built for collecting public web data, and the company points privacy-seeking users at a separate VPN product. It is also a poor fit for someone who needs to scrape a handful of pages once a month: the certificate installation, zone configuration and allowlist work cost more time than the task is worth, and a plain HTTP request would do.

There is one more group worth naming. Anyone planning heavy residential traffic should price the $499 plan against pay-as-you-go at their expected volume before depositing, because the per-GB rate on a plan only beats the $8 list rate once the included gigabytes are actually used.

## FAQ

**Do you need a credit card for the Bright Data free trial?**
Not for the 7-day Playground or the recurring 5,000 monthly credits. A card, or another verification method, is what unlocks the 30-day Limited Trial and proxy access, and it is a verification step rather than a charge.

**Are 5,000 credits a month enough to evaluate the product?**
For API products, usually yes. That is 5,000 page fetches, search queries or records, or about 1 GB of browser traffic, split however you like across the five eligible products. It is not enough to benchmark a production workload, which is what the pay-as-you-go rates are for.

**Can I use residential proxies on the free tier?**
No. Proxies are excluded from the monthly credits. You get a one-time $2 credit valid for 7 days, and a further $5 valid for 30 days after adding a payment method.

**Will I be charged when the free credits run out?**
Only if you have deposited funds. Without a deposit the account hard-stops and requests return an error. With a deposit, usage continues against your balance at pay-as-you-go rates.

**Can I combine a promo code with the free credits?**
Yes. Free credits are consumed first, and the promo discount applies to whatever pay-as-you-go usage follows.

**Why don't I see the 30-day trial option?**
It is not offered in every country. When it is missing, funding the account is the intended path, and $10 is enough to start on pay-as-you-go.

## Picking your route

Match the free mechanism to what you actually need to test. If the job is Web Unlocker, the SERP API, the Web Scraper API, Scraper Studio or the Browser API, sign up and use the 5,000 monthly credits; there is nothing to pay and nothing to cancel. If the job is proxies, verify the account, take the 30-day $5 credit and treat it as a configuration test rather than a traffic trial. If you already know the volume you need, price pay-as-you-go against the $499 monthly plan for that one product, since each product bills on its own meter and a plan that suits your scraping load may be irrelevant to your browser load.

Two things to confirm before any deposit: the current per-unit rate for the exact product you will use, and whether the 30-day trial is offered in your country. Rates and plan inclusions change, and the numbers above reflect what the pricing pages and documentation showed at the time of writing.

👉 [Start with the 5,000 monthly credits and see how far they go](https://get.brightdata.com/1i6720kvc3fm)
