# Bright Data deposit match: how the 1:1 first-deposit bonus works, where the $500 cap bites, and how to stack it with a 50% residential code (90-day rules included)

Bright Data matches your first deposit dollar for dollar, up to $500. Put in $500 and the account balance reads $1,000, with the second $500 sitting there as promotional credits. Put in $600 and you still get $500, so that extra $100 earns nothing. The credits expire 90 days after they are added, and the account needs at least $5 of usage a month or the remaining bonus can be taken back.

Whether the offer is worth taking comes down to two things: can you burn the bonus inside three months, and can you get through the residential KYC check. Since 7 July 2026, new residential zones require a human-reviewed company verification that only registered businesses with a corporate email can pass. ISP and datacenter zones skip that check, which changes who should care about this promotion at all.

> **Short answer:** deposit exactly $500, not a dollar more, and apply the residential code `RESIGB50` before you spend anything. At $4/GB instead of $8/GB, a $500 deposit plus the $500 match buys 250 GB of residential traffic inside the discount window.
> 👉 [Claim the first-deposit match on a new Bright Data account](https://get.brightdata.com/1i6720kvc3fm)

## Every Bright Data plan the match can be spent on

The match lands in your account balance, so it works against any product you enable. The plans below are the ones with published prices.

| Plan | What you get | Price | Billing | Start here |
| --- | --- | --- | --- | --- |
| Residential, pay as you go | Traffic by the GB, no commitment | $8/GB list, $4/GB for 3 months with `RESIGB50` | Prepaid, $10 minimum | [Open a pay-as-you-go account](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, monthly | Volume package, roughly 71 to 400 GB at list rates | $499 / $999 / $1,999 per month | Charged on the 1st | [Compare the monthly residential tiers](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter, pay as you go | Shared pool by the GB | $0.60/GB | Prepaid | [Start with datacenter traffic](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter, monthly | 1,000 GB package | $499 per month | Charged on the 1st | [Check the datacenter package](https://get.brightdata.com/1i6720kvc3fm) |
| ISP / static residential, pay as you go | By the GB, no KYC | $8/GB | Prepaid | [Use ISP proxies without KYC](https://get.brightdata.com/1i6720kvc3fm) |
| ISP / static residential, monthly | 71 GB package | $499 per month | Charged on the 1st | [See the ISP monthly option](https://get.brightdata.com/1i6720kvc3fm) |

Two caveats on those numbers. The $499 monthly residential price on Bright Data's own page is shown with the code applied and the undiscounted total is not published there, so confirm the figure on the checkout screen before you commit. Residential volumes above 1 TB are quote-only, with no fixed published price.

## What actually lands in your account after the first deposit

The match is not a promo code you type in. Bright Data's billing documentation describes it as something that happens when you make your first deposit: "When you make your first deposit into your account, we will match it dollar-for-dollar." You deposit, the credits appear, and you spend the combined balance on traffic.

The word "credits" matters. This is promotional balance, not cash. Bright Data's promo code FAQ confirms the dollar-for-dollar credit applies to the first deposit only, so a second top-up next month gets nothing extra. Third-party reviews are blunt about the consequence: promotional bonus funds are never refundable. If you deposit $500, decide the platform is wrong for you, and ask for the money back, you are asking about a balance that is half bonus.

The cap is where most people misread the offer. Deposit $500, get $500. Deposit $600, get $500. Anything past the first $500 is just your own money sitting in the account, which is fine if you were going to spend it anyway, but it earns no bonus. If you want the largest percentage discount, $500 is the exact number.

👉 [Deposit $500 and get the full $1,000 balance](https://get.brightdata.com/1i6720kvc3fm)

## The 90-day clock is the part that decides whether you win

Matched credits "must be used within 90 days from the date they are added to your account." That is a shorter window than most people assume when they see a $500 bonus, and it sets your minimum burn rate before you have even picked a plan.

Here is the arithmetic at the discounted residential rate:

- $500 deposit + $500 match = $1,000 balance
- At $4/GB, that is 250 GB of residential traffic
- The bonus half, $500, has to be consumed by day 90, which is 125 GB, or about 1.4 GB a day
- Without the code, at $8/GB list, the same $1,000 buys 125 GB total, so the bonus half is only 62.5 GB of traffic

A single residential scraping project doing a few thousand page loads a day will clear 1.4 GB comfortably. A side project that runs a hundred requests a week will not, and the unused credits simply expire. If the second description sounds like you, deposit an amount you will genuinely spend in three months rather than maxing the match for its own sake.

There is a second condition attached. Bright Data requires a minimum monthly usage of $5 to maintain the bonus, and if a month falls below that, the remaining bonus credits may be forfeited. Five dollars is not a high bar, but an account that gets set up and then forgotten for a quarter can lose the bonus before the 90 days are even up.

## Stacking the deposit match with the 50% residential code

Bright Data's promo code FAQ answers this directly: "Yes, you can use both a promo code and the dollar-for-dollar matching promotion together." The code cuts the plan price, the match doubles your first deposit, and both apply to the same account.

The residential code currently in circulation is `RESIGB50`. It takes 50% off residential proxies for three months on pay as you go and on the monthly tiers:

| Residential option | With `RESIGB50` | List rate | Data in the discount window |
| --- | --- | --- | --- |
| Pay as you go | $4/GB | $8/GB | Billed per GB from a $10 minimum |
| $499 monthly tier | $3.50/GB, about 141 GB | about $7/GB, about 71 GB | Roughly double the traffic |
| $999 monthly tier | $3/GB, about 332 GB | about $6/GB, about 166 GB | Roughly double the traffic |
| $1,999 monthly tier | $2.50/GB, about 798 GB | about $5/GB, about 400 GB | Roughly double the traffic |

The monthly figures come from third-party price tracking, not from a total Bright Data publishes on its own pricing page, so treat them as a planning estimate and verify at checkout. From month four the pay-as-you-go rate returns to $8/GB.

Three restrictions are worth knowing before you plan around the code. Only one code can be used per order. The residential code does not apply to the SERP API or the scraper APIs, which run their own separate discounts. And the three-month discount window lines up almost exactly with the 90-day life of the matched credits, so the two savings overlap rather than stack end to end. Use both in the same quarter or you lose the bonus half.

Applying it takes a minute. On pay as you go, open the Billing page, click "Apply a promo code", paste the code and hit Apply. On a subscription, go to Overview, click "Change Plan", pick the tier, click "Upgrade", enter the code in the promo field, wait for the validity confirmation, then click "Pay & Confirm Upgrade".

## Who can actually spend the match on residential traffic

This is the constraint that most write-ups about the deposit match skip, and it decides the answer for a large share of readers. Since 7 July 2026, new residential zones require a human-reviewed company KYC check. Bright Data accepts registered businesses with a corporate email address. A deposit is required before the review starts, and the decision usually arrives within 48 hours.

Once approved, residential traffic is limited to the use case you were approved for. Requests aimed at search engines bypass the residential peer and get routed to the SERP API instead, and government websites are blocked across every network.

Individuals, freelancers and anyone waiting on a review still have usable options. ISP and datacenter proxies need no KYC at all, and both accept the matched credits like any other balance. For a solo buyer, a $500 deposit matched to $1,000 spent on ISP or datacenter traffic is a real discount without a compliance queue in front of it.

👉 [Start with ISP or datacenter zones, which skip the residential KYC](https://get.brightdata.com/1i6720kvc3fm)

## What the first quarter actually costs

Take a registered business testing residential scraping at moderate volume, with no prior spend.

Deposit $500. Balance becomes $1,000. Apply `RESIGB50`, so residential runs at $4/GB for three months. At 1.4 GB a day, the $500 bonus half is gone by around day 90, and the remaining balance carries you into month four at $8/GB. Total cash out of pocket for the quarter: $500. Total traffic: about 250 GB. At list price with no match and no code, $500 buys 62.5 GB.

Now the same buyer depositing $1,000 to be safe. The bonus is still $500, so the balance is $1,500 and the effective discount drops from 50% to 33%. Same 90-day expiry on the bonus portion. There is no scenario where depositing past $500 improves the offer.

The monthly subscription math is different and less forgiving. Monthly commitments do not roll over. Every active month starts fresh, and unused commitment is gone. If you join mid-month, the commitment is prorated, which Bright Data illustrates with a $500 plan joined on 25 June: six active days count as 20% of the month, so June costs $100, leaving $400, and on 1 July another $100 is charged to bring the balance back to the $500 minimum. Billing runs on UTC+0.

## Four things to check before you deposit

**Auto-recharge can fire without you noticing.** It triggers when your available balance drops below a quarter of the set amount. Set it to $200 and a top-up starts once the balance falls under $50.

**Chargebacks cost $150.** If you dispute a card charge and Bright Data judges the dispute unjustified, there is a $150 handling fee per charge. Sort problems out through support first.

**Subscription fees are generally non-refundable.** Third-party reviews describe the policy as "generally, no", with exceptions handled case by case. Promotional bonus funds are never refundable in any case.

**The $500 is not the only free credit.** New accounts start in a 7-day Playground mode with speed, bandwidth and request limits, and there is a one-time $2 signup credit valid for 7 days. Adding a payment method starts a 30-day Limited Trial with a $5 credit, and adding the card does not charge it. Trial traffic shows in the dashboard but is not billed. The 30-day trial is not offered in every country. These credits are separate from the deposit match and do not reduce it.

## How to claim the match, in order

1. Create the account and add a payment method. Pay-as-you-go starts from a $10 deposit, but $500 is the number that maxes the match.
2. If you need residential zones, deposit first, then submit the company KYC. Expect roughly 48 hours for a decision.
3. Apply `RESIGB50` in the Billing section before you start spending, so your first billed gigabytes are already at the discounted rate.
4. Make the first deposit of $500. The matched credits land in the balance, and the 90-day clock starts.
5. Set a usage floor you can actually hit. Below $5 of monthly usage, the remaining bonus is at risk.

## FAQ

**Does the match apply to every deposit I make?**
No. Bright Data's promo code FAQ states the dollar-for-dollar credit works for the first deposit only.

**What happens if I deposit more than $500?**
You get the maximum $500 in credits. A $600 deposit produces $500 in bonus credits and $600 of your own money in the balance, so the extra $100 is not matched.

**Can I combine the match with a promo code?**
Yes, Bright Data confirms both can be used together. The code reduces your plan price and the match doubles the first deposit. Only one code per order.

**Do the matched credits expire?**
Yes, 90 days from the date they are added to your account.

**Is the bonus money refundable?**
No. It is promotional credit, not cash, and promotional bonus funds are never refundable.

**Can I use the match as an individual rather than a company?**
You can open an account and deposit, but new residential zones require company KYC. ISP and datacenter proxies have no KYC requirement.

**What is the smallest deposit that still earns a bonus?**
Any first deposit earns a match. The pay-as-you-go minimum is $10, so a $10 first deposit produces $10 in credits, and $500 is the point where the bonus stops growing.

## Which option fits your case

Registered business testing residential proxies: deposit $500, apply `RESIGB50`, and plan to consume about 1.4 GB a day so the bonus clears before day 90. That combination gets you roughly 250 GB for $500.

Individual or unregistered buyer: skip residential entirely and put the deposit against ISP or datacenter zones, which need no KYC. The match works the same way on those products.

Light or exploratory user: do not chase the $500 cap. Use the 7-day Playground and the trial credits first, then deposit only what you will spend in a quarter. A bonus you cannot burn is worth nothing, and a monthly usage figure under $5 can cost you the remainder.

Before you pay, confirm two numbers on the checkout screen: the undiscounted monthly residential total, since the public page shows the tier with the code applied, and your own realistic monthly spend. Everything else about the offer is fixed and published.

👉 [Make your first deposit and claim the match](https://get.brightdata.com/1i6720kvc3fm)
