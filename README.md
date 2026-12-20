# ColoCrossing Plans: What the Six VPS Tiers Cost, Which Ones Are in Stock, and When Annual Beats Monthly

ColoCrossing lists six Cloud VPS plans from **$3.95 to $45.00 a month**, and every one of them includes 20TB of monthly transfer on a 1Gbps port, one IPv4 and no setup fee. The 12GB and 16GB tiers were showing out of stock in the most recent inventory crawl, so what you can actually order today comes down to four monthly plans (1GB, 2GB, 4GB, 8GB) plus a handful of annual Black Friday SKUs. In the regular monthly lineup the **8GB at $24.95** (4 vCPU, 165GB SSD) is the only tier under $3.20 per GB of RAM, and it is where most buyers should start.

Below: the full price table, the annual-versus-monthly arithmetic, why the catalog shows 110 plans when only six products exist, and the restrictions that decide whether this host suits your workload.

> **Quick pick:** need a box running today and want the best monthly value? Take the 8GB plan at $24.95. Only need a monitoring probe or a VPN node? The $3.95 Starter is enough. 👉 [Check current ColoCrossing plan availability](https://cloud.colocrossing.com/aff.php?aff=2350)

## All six Cloud VPS plans

Monthly list prices from the official pricing page, read on 24 November 2026. Billing is available monthly, quarterly, semi-annually or annually.

| Plan | vCPU · RAM · SSD | Traffic | Monthly | Per GB RAM | Order |
| --- | --- | --- | --- | --- | --- |
| Starter | 1 · 1GB · 25GB | 20TB | **$3.95** | $3.95 | [Order Starter](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Standard | 2 · 2GB · 50GB | 20TB | **$6.95** | $3.48 | [Order Standard](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Premium | 3 · 4GB · 100GB | 20TB | **$13.95** | $3.49 | [Order Premium](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Professional | 4 · 8GB · 165GB | 20TB | **$24.95** | $3.12 | [Order Professional](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Enterprise | 6 · 12GB · 200GB | 20TB | **$39.00** | $3.25 | [Order Enterprise](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Enterprise+ | 8 · 16GB · 330GB | 20TB | **$45.00** | $2.81 | [Order Enterprise+](https://cloud.colocrossing.com/aff.php?aff=2350) |

Every plan is KVM on the Virtualizor panel, with SSD storage rather than NVMe, snapshots included, backups sold as a paid add-on, and support for custom ISOs and one-click apps.

Two caveats on the table. The 12GB and 16GB rows are still the published list prices, but VPSGlance's 14 December 2026 crawl found both out of stock, along with all the ultra-cheap 1GB and 2GB annual specials. Stock is concentrated in the 4GB to 8GB middle of the range. Separately, the per-GB figure is a ratio, not a recommendation. The 16GB tier has the lowest ratio in the table at $2.81 and still costs $45 a month, which is a lot of server for a side project.

## Why there are 110 plans and only 10 you can buy

ColoCrossing has 110 tracked SKUs on VPSGlance, the third-largest catalog that site follows. On 14 December 2026, 10 were in stock, 100 were out of stock and none had been delisted. That 9.1% in-stock rate is the lowest on the tracker, and it is misleading if you read it as a supply problem.

110 SKUs is not 110 products. The real hardware line is the six RAM tiers above. The rest are campaign and channel variants of the same machines: 18 Singles Day listings, 14 Black Friday listings (2025 and 2026 editions side by side), 13 base tiers, 10 under a VPSJYZ campaign code, 30 seasonal promos from Spring, Fall, Summer, Memorial Day, Valentines and LinkedIn, 18 more under VPSXXS and ZP codes, 4 LowEndBox and LowEndTalk community specials, and 3 Cloud Metal servers.

The 1GB tier shows how messy this gets. The same 1 vCPU / 1GB / 20–30GB box appears in the database at $10.99, $11.00, $11.11, $11.99, $12.00, $14.22, $14.99 and $17.99 per year, with the differences sitting in the listing title rather than the hardware.

Two rules follow from that. Compare CPU, RAM and disk before you compare prices, and ignore the campaign name entirely. And treat "out of stock" as a closed promo window, not a discontinued product: nothing has been delisted, and the seasonal SKUs come back when the next sale opens.

## Cloud Metal: dedicated cores for less than the 8GB VPS

Cloud Metal is a separate product line from Cloud VPS, and the distinction matters because spec sheets that say "dedicated-core plans: no" are describing the VPS line only.

| Plan | Dedicated cores · RAM · SSD | Traffic | Monthly | Order |
| --- | --- | --- | --- | --- |
| Metal 8GB | 4 · 8GB · 120GB | 20TB | **$20.00** | [Order Metal 8GB](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Metal 16GB | 8 · 16GB · 250GB | 20TB | **$38.00** | [Order Metal 16GB](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Metal 32GB | 8 · 32GB · 500GB | 20TB | **$78.00** | [Order Metal 32GB](https://cloud.colocrossing.com/aff.php?aff=2350) |

All three come with one IPv4 and no setup fee, and they run on the same panel and provisioning flow as the VPS line.

The Metal 8GB is the odd number in this whole catalog. It costs $4.95 less per month than the 8GB Cloud VPS, gives up 45GB of disk, and swaps shared vCPUs for four dedicated cores. If your workload is CPU-sensitive (a database, a game server, anything where a noisy neighbour on shared hardware shows up as latency spikes), that trade is worth taking. If you mainly need disk space for backups or media, the 165GB on the VPS plan is the better buy.

## Monthly or annual: the real first-year numbers

Annual promos are where ColoCrossing's pricing actually lives, and the gap against monthly billing is wide enough to change your budget.

| Tier | Monthly billing, first year | 2026 Black Friday annual | Difference |
| --- | --- | --- | --- |
| 1GB | $47.40 | $17.99/yr (20GB SSD) | about $29 less |
| 2GB | $83.40 | $22.88/yr or $29.99/yr (40GB SSD) | $53 to $60 less |
| 4GB | $167.40 | $24.99/yr flash (30GB) or $49.99/yr (60GB) | $117 to $142 less |
| 8GB | $299.40 | $96.99/yr (80GB SSD) | about $202 less |

Normalised per GB of RAM per month, the annual deals land between $0.52 and $1.50, against $3.12 to $3.95 on the monthly tiers. That is a 2x to 7x difference for the same class of hardware, which explains why the host leans on annual promos and why the monthly catalog stays small.

The number that should shape your budget is what happened between the 2025 and 2026 sales. Last year's Black Friday listings put 4GB at $4.99 a year, 8GB at $9.99, 12GB at $12.99 and 16GB at $15.99. This year the 4GB flash offer is $24.99 and the 8GB is $96.99, roughly 5x and 10x higher for comparable tiers. VPSGlance reads that as the end of a loss-leader phase. Whatever label you put on it, last year's prices are not a planning assumption.

Renewal pricing is the other unknown. The annual SKUs advertise a first-term price, and ColoCrossing's plan pages do not state what year two costs. Open a ticket and get the renewal rate in writing before you prepay a year. On a $96.99 plan, a jump to list price at renewal doubles your effective cost.

👉 [See which annual ColoCrossing plans are open right now](https://cloud.colocrossing.com/aff.php?aff=2350)

## What you give up

**No hourly billing.** Monthly, quarterly, semi-annual and annual only. If your workflow involves spinning up six identical nodes for an afternoon and destroying them, this host is the wrong shape for it.

**No refunds and no trial.** ColoCrossing's knowledge base states that Cloud VPS services are not refunded, monthly or annual, and the plan pages publish no trial or credit. Testing a plan costs a full month, which is the strongest argument for paying monthly until the server has proven itself on your workload.

**Windows is a trial image, not a licence.** Server 2016, 2019, 2022 and 2025 are selectable on every Cloud VPS at no extra charge, but no Windows licence is sold. Long-term use needs a licence you supply.

**cPanel costs extra.** It is a paid add-on at order: $23 a month for Solo (one account) up to $64 a month for Premier (100 accounts). On a $3.95 server that is the dominant line item.

**Backups are an add-on.** Snapshots are included, scheduled backups are not.

**The SLA is a promise without published terms.** ColoCrossing advertises 100% network and uptime, and the credit schedule behind it is not on the site. Treat it as a marketing line until support shows you the remedy.

**Support has a price list.** The terms of service reserve the right to bill support at $125 an hour in 15-minute increments. How strictly that is applied to routine tickets is unclear, and it is worth knowing the clause exists on an unmanaged $3.95 box.

**Payment methods are not on the plan page.** Card, PayPal, ACH, wire and check appear in the master services agreement, and the checkout page reveals which gateways apply once a plan is in the cart.

**Reputation is split.** Trustpilot sits at 2.6 from 112 reviews, and one hosting directory ranks the brand #112 of 157. Long-term colocation and dedicated customers describe years of uptime and account managers who know their setups. On the cloud VPS side the picture is mixed: Dallas comes up repeatedly in reports of extended outages and short support replies, while Buffalo and Chicago draw better comments, and plenty of reviewers mention tickets answered within seconds for routine issues.

👉 [Start with a monthly ColoCrossing plan before committing to a year](https://cloud.colocrossing.com/aff.php?aff=2350)

## Who this fits, and who should walk away

It fits side projects, personal sites, dev and staging environments, VPN and proxy nodes, small self-hosted apps, and anyone who needs dedicated CPU cores without a dedicated server budget. The colocation side of the business has kept customers for 15 years, which says something about the facilities even if it says little about a $3.95 VPS.

It does not fit production systems that cannot absorb a multi-hour outage, teams that need to spin up matching nodes on demand, or anyone who needs contractual response times. A managed host or an hourly-billed cloud costs multiples of this and is the right answer for those cases. If IPv6 is on your requirements list, ask support first: the offer lists one IPv4 and nothing else.

## Questions that come up before ordering

**Does ColoCrossing bill hourly?** No. The shortest cycle is one month.

**Can I get a refund if the server underperforms?** Not for Cloud VPS, per the knowledge base. Assume the money is spent.

**Are the 12GB and 16GB plans available?** They are listed at $39 and $45 a month but were out of stock as of the 14 December 2026 crawl. Check the order page rather than the price table.

**Do discount codes work?** Third-party pages circulate codes claiming 25% to 35% off monthly plans. The official pricing page lists none, and the codes could not be verified, so try one in the checkout field if you like and do not build your budget around it.

**Which locations can I pick?** Buffalo, Chicago, Dallas, Los Angeles, Toronto and Dublin for Cloud VPS. The company operates 10 facilities in total, including New York City, Atlanta, Seattle and San Jose, but those are colocation sites rather than VPS sales locations.

## Picking a plan

Match the plan to the job rather than to the per-GB ratio.

Only a probe, a tunnel endpoint or a single static page? Starter at $3.95 a month, or the $17.99 annual if the promo window is open.

A site or small application with a database on the same box? 8GB at $24.95 monthly, or the 8GB Black Friday annual at $96.99 if you can accept annual prepay and a smaller 80GB disk.

CPU-bound work where shared cores have burned you before? Metal 8GB at $20, which is cheaper than the 8GB VPS and the best-value line in the catalog.

Two things to confirm before you pay: the renewal rate that applies in year two, and the data centre you are actually provisioning into. The order page lets you choose the location, and the plan listing does not always name it.

👉 [Compare ColoCrossing plans and pick a data centre](https://cloud.colocrossing.com/aff.php?aff=2350)
