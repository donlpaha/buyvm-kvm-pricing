# BuyVM Frantech pricing: what each KVM slice costs now, which one fits, and why new orders no longer start at $2/month (full plan table + add-on costs)

BuyVM is the consumer brand of Frantech Solutions, and the $2/month figure you keep seeing is the old price. Since an October 2026 price notice, new orders start at **$3/month** for the 512 MB KVM slice, **$5** for 1 GB and **$10** for 2 GB. Customers already on those plans renew at $2.50, $4.50 and $8.50, so the $2 quote survives mainly in older reviews and on pages nobody has updated.

What hasn't changed: every slice is a real KVM virtual machine on a 1 Gbps port with no per-gigabyte billing, and the parts that make BuyVM interesting are the add-ons (a $3 DDoS-filtered IP, $1.25 per 256 GB of detachable storage) rather than the base plan. Below are all eleven slices on the current list, what a realistic monthly bill looks like once you add what you actually need, and the two risks worth knowing before you pay.

> **Quick pick:** most readers want **Slice 2048 at $10/mo** (2 GB RAM, 40 GB disk) if a database or a couple of containers are involved, or **Slice 1024 at $5/mo** for one small site or bot. The cheapest thing that works is **Slice 512 at $3/mo**, which handles a VPN endpoint, a monitoring probe or a static page.
> 👉 [Check current slice prices and stock in the Frantech store](https://my.frantech.ca/aff.php?aff=7343)

## What Frantech Solutions has to do with BuyVM

Frantech Solutions owns the hardware, the network and the control panel; BuyVM is the name it sells VPS hosting under. The company's own about page dates the business to 2010 and calls itself "a pioneer of the affordable virtual server market since 2010," which matches how the low-end hosting crowd treats it: a provider that has stayed in the conversation for over a decade without vanishing. Founder Francisco Dias is also behind BuyShared.

That ownership matters at support time. Tickets go through Frantech's billing portal at my.frantech.ca, the control panel (Stallion) sits on manage.buyvm.net, and there's no third-party data center to blame when something breaks. The product lines are KVM slices, OpenVZ containers and a KVM storage VPS line. This article sticks to KVM slices, because that's what the price change covered and what nearly everyone buys.

## Every KVM slice on the current price list

| Plan | RAM / CPU | Storage | New orders | Existing customers at renewal | Order |
| --- | --- | --- | --- | --- | --- |
| Slice 512 | 512 MB / 1 core | 10 GB SSD | **$3.00/mo** | $2.50/mo | [Order Slice 512](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 1024 | 1 GB / 1 core | 20 GB SSD | **$5.00/mo** | $4.50/mo | [Order Slice 1024](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 2048 | 2 GB / 1 core | 40 GB SSD | **$10.00/mo** | $8.50/mo | [Order Slice 2048](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 4096 | 4 GB / 1 dedicated core | 80 GB SSD | **$20.00/mo** | $17.00/mo | [Order Slice 4096](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 8GB | 8 GB / 2 dedicated cores | 160 GB SSD | **$38.00/mo** | $34.00/mo | [Order Slice 8GB](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 12GB | 12 GB / 3 dedicated cores | 240 GB SSD | **$56.00/mo** | $50.00/mo | [Order Slice 12GB](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 16GB | 16 GB / 4 dedicated cores | 320 GB SSD | **$75.00/mo** | $66.00/mo | [Order Slice 16GB](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 20GB | 20 GB / 5 dedicated cores | not listed | **$95.00/mo** | $83.00/mo | [Order Slice 20GB](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 24GB | 24 GB / 6 dedicated cores | not listed | **$115.00/mo** | $100.00/mo | [Order Slice 24GB](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 28GB | 28 GB / 7 dedicated cores | not listed | **$130.00/mo** | $116.00/mo | [Order Slice 28GB](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 32GB | 32 GB / 8 dedicated cores | not listed | **$145.00/mo** | $132.00/mo | [Order Slice 32GB](https://my.frantech.ca/aff.php?aff=7343) |

All prices USD, monthly, bandwidth unmetered on a 1 Gbps port on every slice. Figures come from BuyVM's October 2026 price notice; the four largest slices appear in that notice without disk sizes, and the order page is where you confirm the final spec and price.

## What the October 2026 price change actually means

Frantech's email to customers gave the reason plainly: it had never raised prices before, absorbed every data center and bandwidth increase along the way, and then took hikes above 15% from most of its facilities in six months. Existing services move to the middle column at their next renewal. Anything ordered now pays the right-hand column.

Three things follow from that, and none of them are in the reviews still ranking for this search:

- **Cheap slices took the bigger relative hit.** The 512 MB slice went from $2 to $3, a 50% jump. The 16 GB slice went from $60 to $75, which is 25%. If you were planning to buy the smallest plan because it's nearly free, the maths changed more than it did for someone buying the big ones.
- **Customers got no grandfathering.** The notice has a separate column for existing services, and it's higher than what they were paying. Long-term customers renewing this year are paying more too.
- **The store and the product pages disagree right now.** Third-party checks in late 2026 found the order store listing Las Vegas at $3 / $5 / $10 for 512 MB / 1 GB / 2 GB, while a product page still advertised $3.50 for 1 GB. Both numbers are "real"; the checkout total is the one you pay.

## What a $3 slice turns into at the end of the month

The base plan is the cheap part. Every add-on is priced separately, and the useful ones are the reason people pick BuyVM over a generic $5 VPS.

| Add-on | Price | What it does |
| --- | --- | --- |
| DDoS-filtered IP | **$3.00/mo per IP** | A separate protected IP you route traffic through, filtering ICMP, SYN, UDP and reflection attacks |
| Block Storage Slab, 256 GB | **$1.25/mo** | Detachable storage over InfiniBand RDMA, movable between servers in the same facility without downtime or a reboot |
| Block Storage Slab, 512 GB / 1 TB | $2.50 / $5.00 per month | Same product, larger sizes |
| Automatic nightly backups | **10% of the base plan** (minimum $0.50 on 512 MB and 1 GB) | Nightly backups you restore yourself from the panel |
| Offloaded MySQL | $1.00/mo per location | Managed database instance separate from your slice |
| Extra IPv4 address | $1.00/mo per IP | Beyond the address included with the slice |

Two bills to keep in mind. A Slice 512 with a filtered IP is **$6/mo**, double the sticker price. Add a 1 TB slab and you're at **$11/mo**, close to four times the entry price. A Slice 2048 with backups and a filtered IP runs about **$14/mo**. None of that is hidden, but the "$3 VPS" framing falls apart the moment you need protection or real storage, and it's better to know that before you order than after.

The DDoS IP is worth understanding properly, because it isn't a checkbox that protects your server in place. It's a filtered address, and BuyVM's own wiki documents GRE and IPIP tunneling so you can point that filtered traffic at a machine in another location entirely. If you're protecting a game server or a public API that has already been hit once, the $3 is the cheapest part of the whole exercise.

## Unmetered bandwidth: what the 1 Gbps port promises

No monthly gigabyte allowance and no per-GB overage charge. BuyVM gives you a 1000 Mbps port and bills the plan, not the traffic. That's unusual at this price: most hosts in the $3–10 range include 1–2 TB a month and then either bill extra or throttle you.

Worth being precise about the ceiling. A 1 Gbps port can theoretically move more than 300 TB in a month, and nobody on a shared port sustains that. BuyVM publishes an Acceptable Use Policy that governs what the connection may be used for, and "unmetered" describes the billing model rather than unlimited permission. For a seedbox, a Plex library or a backup target, the practical difference between this and a 2 TB cap is the difference between a working plan and a surprise invoice.

## What Stallion gives you, and what ships with every slice

Stallion is BuyVM's own control panel, not a licensed SolusVM skin. From the browser you get start, stop and reboot, live CPU/RAM/bandwidth graphs, reverse DNS, IPv6 and Anycast IP assignment, snapshot creation and restore, and over 100 OS templates covering Linux distributions, FreeBSD/OpenBSD/NetBSD, Windows, OpenVPN-AS, DirectAdmin and the TurnKey appliance library, plus custom ISOs and Docker. It's SolusVM API compatible, so existing automation scripts generally carry over.

Every slice includes one IPv4 address and an IPv6 allocation, five free snapshots per location, and a DirectAdmin licence that is locked to BuyVM IP addresses with no exceptions. Anycast is documented in the wiki as free functionality, and there are official guides for the Stallion panel, storage slabs, offloaded SQL and GRE/IPIP tunneling. That documentation depth is unusual for a host this size, and it's the difference between a panel you can figure out at 2 a.m. and one you can't.

## Who should buy this, and who should pay someone else

BuyVM's own FAQ says it without decoration: "All services are completely unmanaged." Support fixes infrastructure. It will not debug your Nginx config, tune your PHP-FPM pool or rescue a WordPress plugin conflict.

That makes it a good fit if you're comfortable on the command line and want cheap compute with real bandwidth: VPN endpoints, monitoring nodes, small APIs, bots, game servers, seedboxes, Plex and backup targets, staging boxes you spin up and destroy. It's a bad fit if you want a managed WordPress host, a phone number to call, or someone to hold your hand through a migration. Nothing about the price changes that.

Stock is the other half of the buying decision. BuyVM doesn't oversell, which means popular plans at popular locations sell out, and the restock window is narrow: daily between 8 and 10 AM PST, with the best availability on the 1st and 7th of the month after cancellations clear.
👉 [See which slices are in stock in your preferred location](https://my.frantech.ca/aff.php?aff=7343)

## The two risks worth knowing before you pay

**Sellouts.** Covered above. If a plan shows available, that's the moment to order, not next week.

**The backup and snapshot outage.** A customer on r/VPS who had been with BuyVM since 2022 reported in June 2026 that snapshots and backups had been failing since May 13. Support told them the backup servers were under maintenance and it would be "a week or more." On June 2 the feature was still broken and two follow-up questions had gone unanswered. A month later the same user updated the thread: no response, problem persisting, planning to move. A commenter in that thread said a Trustpilot reviewer had reported the same fault since January 2026. Others described support tickets going unanswered entirely, and one suggested the Discord as a faster route, noting it's staffed by "only a handful of staff members."

Treat that as what it is: one documented incident with a long tail, from a provider whose reputation is otherwise built on staying alive when others fold. Third-party reviews put Trustpilot at roughly 3.9–4.0 out of 5 across nearly 920 reviews, with the recurring complaints being sellouts and occasional block storage reliability problems.

The practical lesson is about your own setup, not about BuyVM's uptime. Snapshots live on BuyVM's infrastructure, and third-party checks have not found a way to download a snapshot or backup off the platform. The terms put backup responsibility on you. So run your own backups to storage you control (restic or borg to object storage costs a few dollars a month), and don't schedule a risky upgrade on the assumption that a platform snapshot will be there. If a snapshot is the only copy of something, it isn't a backup.
👉 [Start with the cheapest slice and test backups yourself before committing](https://my.frantech.ca/aff.php?aff=7343)

## Ordering quirks that catch people out

- **Billing is pro-rated to the 1st of the month.** Order after the 20th and you're charged the remainder of the current month plus the whole of the next one. Monthly invoices go out 10 days ahead, annual ones 15 days ahead.
- **Setup isn't instant.** One to three hours during business hours is typical, and new accounts can take up to 24 hours because of fraud checks. Weekend orders may sit until Monday.
- **Don't sign up over a VPN or with mismatched details.** The FAQ lists signups from VPNs or proxies, payment methods not in your name, and mismatched PayPal and Frantech email addresses as grounds for removal and refund. Order from your normal connection with your real name and address.
- **Annual billing has historically been 12× the monthly rate, not a discount.** The $24/year figure quoted everywhere is twelve times the old $2. Don't assume paying yearly saves anything; check what the checkout quotes for each term.
- **Your price can move again.** Frantech held prices flat for years and then raised them across the board, existing customers included. Budget for that possibility rather than treating today's number as permanent.

## Which slice to order

- **VPN endpoint, uptime probe, static page, IRC bouncer** → Slice 512, $3/mo.
- **One WordPress site, a small API, a Discord or Telegram bot with a database** → Slice 1024 at $5/mo if traffic is light, Slice 2048 at $10/mo if you'd rather not think about RAM again.
- **Media library, Plex, backups, anything storage-heavy** → smallest slice that fits the CPU work, plus a 1 TB slab at $5/mo, or look at the separate storage VPS line.
- **Public game server or anything that has already been flooded** → add the $3/mo filtered IP from day one.

Two things to confirm on the order page before you pay: the actual price and billing term for the slice and location you picked (the table above reflects the October 2026 notice, and pages are still catching up), and whether that location has stock right now. Las Vegas, New York, Miami and Luxembourg are the locations BuyVM and third-party reviews list, but availability differs by the hour.

👉 [Compare the current slices and place an order at the Frantech store](https://my.frantech.ca/aff.php?aff=7343)

## FAQ

**Is BuyVM the same company as Frantech?** Yes. Frantech Solutions operates the infrastructure and BuyVM is its VPS brand. Billing runs through my.frantech.ca, the panel through manage.buyvm.net.

**Is BuyVM managed?** No. The official FAQ states all services are completely unmanaged. Support handles infrastructure faults and billing, not application problems.

**Can I upgrade later?** Yes, through the client area. Upgrades and downgrades are processed manually, so expect the same one-to-three-hour window as a new order.

**Is there a money-back guarantee?** I couldn't find a published refund window on BuyVM's own pages. The FAQ discusses refunds in the context of accounts removed for policy violations, not as a trial period. Treat the first month on the smallest slice as your trial, and pay monthly until you're sure.
