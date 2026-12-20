# ColoCrossing review: is the $3.95 VPS with 20 TB of transfer worth it, what does the 100% uptime claim actually cover, and can you get your money back? (all six plans, real first-year cost, and the terms to read before you pay)

ColoCrossing's cheapest VPS is **$3.95 a month** for 1 vCPU, 1 GB of RAM, 25 GB of SSD and 20 TB of transfer on a 1 Gbps port. Its cheapest dedicated server is **$34.95 a month** for a Xeon E3-1240v3, 16 GB of RAM, a 1 TB SSD, 40 TB of transfer and IPMI. Neither price is an introductory rate, and neither product ships with a refund window.

That mix of generous bandwidth, flat pricing and almost no buyer protection is what decides whether ColoCrossing fits you. Below are the six VPS plans and the dedicated line, what a year really costs once payment fees are counted, what the "100% uptime" promise actually says in the contract, and where the terms make life harder than the sales pages suggest. Figures were checked against the public plan pages and the provider's own contract documents in November 2026; the checkout page is the final word.

## Which ColoCrossing plan most people should buy

A single small site, a monitoring box, a VPN endpoint or one container runs comfortably on the Starter plan at $3.95. Move to Standard at $6.95 when you want 2 GB of RAM and a second vCPU for a couple of containers, a small database or a lightly used mail relay. Anything above Premium at $13.95 is for people who already know why they need 4 GB or more, because these are unmanaged servers and you supply the administration.

> **Quick pick:** Starter ($3.95) for one small workload, Standard ($6.95) for two or three. Both include 20 TB of transfer, one IPv4 address, root access and a 1 Gbps port, and both cost the same in month twelve as in month one.
>
> 👉 [check the current Starter VPS price and order](https://cloud.colocrossing.com/aff.php?aff=2350)

## All six ColoCrossing VPS plans

Every plan runs on Virtualizor with KVM, gives you root, and includes one IPv4 address. The image list covers AlmaLinux, CentOS, Debian, Ubuntu, Fedora and Windows, and you can adjust individual resources before or after purchase. There is no control panel bundled; cPanel or Plesk is your own purchase and your own install.

| Plan | vCPU / RAM | SSD | Transfer / port | Monthly | Order |
| --- | --- | --- | --- | --- | --- |
| Starter | 1 / 1 GB | 25 GB | 20 TB / 1 Gbps | **$3.95** | [order Starter](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Standard | 2 / 2 GB | 50 GB | 20 TB / 1 Gbps | **$6.95** | [order Standard](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Premium | 3 / 4 GB | 100 GB | 20 TB / 1 Gbps | **$13.95** | [order Premium](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Professional | 4 / 8 GB | 165 GB | 20 TB / 1 Gbps | **$24.95** | [order Professional](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Enterprise | 6 / 12 GB | 200 GB | 20 TB | **$39.00** | [order Enterprise](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Enterprise+ | 8 / 16 GB | 330 GB | 20 TB | **$45.00** | [order Enterprise+](https://cloud.colocrossing.com/aff.php?aff=2350) |

Two of those six are hard to get. Enterprise and Enterprise+ showed zero available in the cloud store when the plans were checked, and a third-party stock tracker listed both as sold out while the four cheaper plans stayed in stock. If you need 12 GB or 16 GB, ask sales before you plan around it.

The price per gigabyte of RAM bottoms out at Enterprise+ ($2.81) and Professional ($3.12), but the spread across the whole range is small, from $2.81 to $3.95. Pick by what your workload needs rather than by squeezing the ratio; the difference between Starter and Standard is $3 a month.

Two gaps worth knowing before you order. There is no mention of IPv6 anywhere on the plan pages, so if your stack needs it, get a written answer from sales first. And no plan includes backups, snapshots or a custom ISO at no cost; those are paid add-ons and the prices are not published.

## Dedicated servers: $34.95 entry, $875 at the top

The entry machine is the $34.95 Bronze: Xeon E3-1240v3, 16 GB of RAM, a 1 TB SSD, 40 TB of transfer, a /30 IPv4 block, IPMI and remote reboot. Every server on the main listing carries the same 40 TB allowance and the same management features, so the entry box is not a stripped-down loss leader.

Above that the catalogue widens considerably. The cheap tier is Xeon E3 v3 and v6 hardware (four cores, eight threads), the dual-socket Intel machines are mostly E5 v2 and v4 generations, and the current-generation single-core performance sits in the Ryzen 9 line: 3900X, 5950X, 7950X and 9950X. AMD EPYC 7551, 7402P and 7C13 systems and dual Xeon Gold and Platinum servers fill out the top, with prices running from $179 to $875 a month.

A year on Bronze is $419.40 at list. Silver Plus works out to $719.40, a dual Xeon E5-2683v4 to $1,559.40 and Gold Plus to $1,919.40.

👉 [see the dedicated server lineup and current pricing](https://cloud.colocrossing.com/aff.php?aff=2350)

## What a year actually costs, including the payment surcharge

There is no first-term discount to expire, which makes the arithmetic honest for once. The listed price is the regular monthly price and setup is free, so twelve months is simply the monthly figure times twelve. One extra line item matters: the master services agreement adds a **3.5% service charge** to invoices paid by credit card or PayPal. On the $34.95 Bronze that is about $1.22 a month, taking the bill to roughly $36.17.

| Plan | 12 months at list | With the 3.5% card/PayPal fee |
| --- | --- | --- |
| Starter VPS | $47.40 | ~$49.06 |
| Standard VPS | $83.40 | ~$86.32 |
| Professional VPS | $299.40 | ~$309.88 |
| Bronze dedicated | $419.40 | ~$434.08 |

The surcharge clause is written for contract customers, and nothing on the self-service VPS order form states whether it applies there. Treat the right-hand column as the worst case and check your first invoice. ACH, wire transfer and check avoid the fee under the agreement, though those are realistic mainly with a US bank account.

The agreement also allows fee increases of up to 3% a year with 30 days' notice, and charges 1% a month compounded on overdue invoices. That is not the same thing as a promotional price doubling at renewal, but it does mean the number is not frozen forever.

## What the 100% uptime promise actually covers

The marketing pages repeat "100% Uptime SLA" and "100% network uptime SLA". The contract says something narrower. The master services agreement promises 100% uninterrupted internet transit **to colocation customers**, and the compensation is one day of prorated fees for each hour of downtime, or part of an hour, capped at **50% of that month's fees**. Scheduled maintenance of up to 20 minutes a month is excluded, along with causes outside the provider's direct control.

An older terms of service document still published on the site goes further in the other direction and states that ColoCrossing "makes no guarantees of service of any kind", with no credit schedule at all.

If you are buying a VPS or a dedicated server and counting on the SLA to justify putting production on it, get the applicable document confirmed in writing before you pay. A 50%-of-one-month cap is a modest remedy for a multi-day outage.

👉 [compare the six VPS plans on the order page](https://cloud.colocrossing.com/aff.php?aff=2350)

## The parts of the contract that change the deal

**No refunds on cloud VPS.** The knowledge base is blunt: ColoCrossing does not offer refunds for Cloud VPS services, whether monthly or annual, partial months, unused time or upgrades. There is no trial and no hourly billing either. A one-week test on Standard costs $6.95, the same as a full month, because you pay a month up front and leave with nothing back.

**Cancellation timing.** Requests go through the online billing centre. A cancellation submitted less than six days before the invoice due date is applied to the following billing date, so a late request buys you another month. Contract customers auto-renew and need 60 days' written notice before the end of term.

**Support can be billed.** The terms of service state that support is billable at **$125 per hour in 15-minute increments**, and that every support request is eligible. The document does not say how strictly that is applied to routine tickets. On a $3.95 server, it is worth knowing the right exists.

**Backups, snapshots, custom ISOs and DDoS mitigation are paid extras.** None of the prices are published. DDoS is described as an add-on on the product pages while the home page FAQ says most data centre plans include mitigation; get the answer for your specific server in writing rather than assuming. Older forum posts from long-term users describe 4-hour null routing after an attack at Chicago and Dallas, which is history rather than a statement about today, but it explains why serious buyers ask.

**IPv6 is unlisted.** One IPv4 address per VPS is what the pages promise. Ask.

**Three different company names appear in the paperwork.** The customer portal's master services agreement is issued by "HostPapa, Inc., doing business as ColoCrossing" under Ontario law. An older terms of service PDF still on the site names "ColoCrossing, a division of Velocity Servers Inc.". The site footer carries a Managed.com logo marked "Deluxe company" with no explanation. Which entity you contract with is only settled by the agreement shown at checkout.

## Locations: ten facilities, two of them not where the name says

The data centre page lists Atlanta, Buffalo, Chicago, Dallas, Dublin, Los Angeles, New York City, San Jose, Seattle and Toronto, all described as SSAE 18 certified with 24/7 staffing. Two entries need reading closely. The "New York City" facility has a Piscataway, New Jersey address, and the "San Jose" facility is in Santa Clara. The same page also claims "8 Tier 3 Nationwide Datacenters" elsewhere, and the quote form offers Ashburn and Amsterdam, neither of which appears in the facility list.

VPS are sold in six of those cities: Buffalo, Los Angeles, Chicago, Dallas, Toronto and Dublin. Dublin is the only European location, which matters if your users are in the EU and you were hoping for Frankfurt or Amsterdam. Dedicated servers and colocation cover the wider list.

## What customers actually report

Two public review pools give you a sample, not a verdict. Trustpilot sits at **2.6 to 2.7 out of 5 from 111 reviews**, and the Better Business Bureau shows 3/5 from just two reviews, a sample too small to generalise from. The pattern inside those reviews splits by product line.

Long-running colocation and VPS customers describe something solid. A BBB reviewer in August 2024 had run a VPS for over ten years and rated support above average, performance and stability excellent, with one caveat: some blacklists cover ColoCrossing's entire IPv4 range, so email deliverability can break. A Trustpilot reviewer in November 2025, fifteen years with the company, could not remember the last unscheduled outage and reported ticket responses in 5 to 10 minutes. A WebHostingTalk colocation customer who racked his own gear in Buffalo described a year of 100% power and network uptime and remote hands answering in 2 to 3 minutes.

Recent VPS and dedicated complaints run the other way. One Dallas customer documented a single 13-hour-26-minute outage and roughly 23 hours of downtime across a couple of months, with ticket replies limited to "check now". Another reported buying a dedicated server, waiting two days without delivery, cancelling and provisioning a bare-metal box elsewhere in 20 minutes. A September 2025 reviewer described repeated hardware failures, a virtual machine partition lost after a drive problem, and a $25 compensation offer. Spam and phishing complaints about hosted content appear more than once, including from people who simply blocked the provider's IP ranges.

If email matters to your project, the blacklist pattern shows up in both the positive and negative reviews, and it is the single most repeated technical complaint.

## How ColoCrossing compares on price

These figures are starting prices from third-party review databases, not quotes verified line by line on each provider's site.

| Provider | Cheapest VPS | Cheapest dedicated | Trustpilot |
| --- | --- | --- | --- |
| ColoCrossing | $3.95/mo | $34.95/mo | ~2.6 |
| RackNerd | $1.83/mo billed annually | $139/mo | 4.3 |
| Database Mart | $2.52/mo | $27/mo | 4.4 |
| ServerHub | $5 per 30 days | $48/mo | — |

RackNerd wins on entry price and location count, with more facilities across North America, Europe and Asia. Database Mart undercuts ColoCrossing on dedicated hardware. ServerHub includes IPMI and 20 TB of bandwidth at $48. Where ColoCrossing holds its ground is bandwidth per dollar on the VPS side and the 40 TB plus IPMI bundle at $34.95 on bare metal. Where it loses is anything involving a refund, a managed service, or a spotless paper trail.

## FAQ

**Does ColoCrossing really offer 100% uptime?**
The marketing pages say yes. The contract promises 100% transit to colocation customers, credits one day of prorated fees per hour of downtime, caps the credit at 50% of that month's bill, and excludes up to 20 minutes of scheduled maintenance monthly. An older terms document disclaims guarantees entirely.

**Can I get a refund?**
Not on Cloud VPS. The knowledge base states plainly that no refunds are offered, monthly or annual. If ColoCrossing cancels a service itself, unused fees "may be returned" pro rata, which is a possibility rather than a commitment.

**Who owns ColoCrossing?**
The paperwork does not give one answer. The master services agreement is issued by HostPapa, Inc. doing business as ColoCrossing, under Ontario law; an older terms PDF names Velocity Servers Inc.; the footer shows a Managed.com logo. Check the agreement presented at checkout.

**Which plan is the best value?**
Standard at $6.95 doubles your RAM and vCPU count over Starter for $3 more, and Professional at $24.95 gives 8 GB for $3.12 per gigabyte. Enterprise+ has the lowest cost per gigabyte at $2.81 but is frequently out of stock.

**Can I run Windows?**
Windows images are selectable on the VPS plans. One review of the plan pages notes they are trial images with no licence sold, so continued use needs a licence you supply. Confirm the current terms before relying on it.

**Is IPv6 available?**
It is not mentioned on any plan page. One IPv4 address is included. Ask sales in writing if you need IPv6.

## Which ColoCrossing product fits, and when to walk away

Only need cheap bandwidth for one small workload? Starter at $3.95 with 20 TB is hard to beat. Running two or three containers or a small database? Standard at $6.95. Need a Windows test box on a budget? Starter plus your own licence. Want bare metal with IPMI at the lowest entry price here? The $34.95 Bronze with 40 TB. Care about single-core performance? Skip the E3 and E5 tiers and price a Ryzen 9 7950X or 9950X build. Need a refund window, managed support, or current-generation CPUs at entry level? Buy elsewhere.

Two things to confirm before you pay: which legal entity and which SLA document apply to your order, and whether the 3.5% card surcharge lands on your invoice. Both answers come from the checkout flow and the first invoice, not the sales pages.

👉 [start with the $3.95 Starter plan or browse the full lineup](https://cloud.colocrossing.com/aff.php?aff=2350)
