# VPS monthly billing: how your invoice is calculated, why a powered-off server still costs money, and when paying annually actually saves (full plan table, from $3.00/mo)

Three things decide what a monthly VPS invoice says: the billing unit, the date the period resets, and whether the first period gets prorated. Everything else on the bill is something you added. If you're comparing a $3 box against a $10 box, monthly billing is the right default, and annual prepay only wins when the renewal price is locked and you're sure you'll stay put.

What follows is how each billing model turns into a number, why "powered off" doesn't stop a meter, two worked examples of monthly versus annual, and the current BuyVM lineup with prices read off its plan and order pages.

> **Quick pick.** A DNS node, a VPN endpoint or one small site fits the Ryzen KVM 512MB at **$3.00/month**. Take the 1GB at **$5.00/month** if you want Windows templates or space for a database. BuyVM bills monthly, prorates your first invoice to the 1st of the month, and gives you three days to change your mind. 👉 [See BuyVM's current monthly prices](https://my.frantech.ca/aff.php?aff=7343)

## BuyVM's full plan lineup, and why two price lists exist

BuyVM sells through Frantech and runs two plan families that don't price the same way. The Ryzen KVM line uses NVMe storage and shows up on the order store at $3.00, $5.00 and $10.00 a month for 512MB, 1GB and 2GB. The older SLICE line runs on SSD with its own numbering and its own prices. If you've seen a review quoting $3.50 for 1GB and then found $5.00 at checkout, both numbers are real, they just belong to different families.

| Plan | What you get | Price (USD) | Billing | Order |
| --- | --- | --- | --- | --- |
| Ryzen KVM 512MB | 1 vCPU (fair-share), 512MB RAM, 10GB NVMe, unmetered 1 Gbps, /48 IPv6 | **$3.00/mo** | Monthly | [Order the 512MB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Ryzen KVM 1GB | 1GB RAM, NVMe, Windows Server template at no licence cost | **$5.00/mo** | Monthly | [Order the 1GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Ryzen KVM 2GB | 2GB RAM, NVMe | **$10.00/mo** | Monthly | [Order the 2GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM SLICE 512 | 512MB RAM, SSD | **$24.00/yr** (about $2.00/mo) | Annual | [Order the annual 512MB slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM SLICE 1024 | 1 vCPU, 1GB RAM, 20GB SSD | **$3.50/mo** | Monthly | [Order SLICE 1024](https://my.frantech.ca/aff.php?aff=7343) |
| KVM SLICE 2048 | 2GB RAM, SSD | **$7.00/mo** | Monthly | [Order SLICE 2048](https://my.frantech.ca/aff.php?aff=7343) |
| KVM SLICE 4096 | 4GB RAM, dedicated cores | **$15.00/mo** | Monthly | [Order SLICE 4096](https://my.frantech.ca/aff.php?aff=7343) |

Everything is quoted in USD. IPv6 comes as a /48 on every plan, and unmetered traffic means no overage line on the invoice, not that the network is a free-for-all: the acceptable use policy still applies and the 1 Gbps port is shared with your neighbours. Confirm the price on the order form for the location you actually pick, because stock and pricing differ between Las Vegas, Luxembourg and the other locations, and popular tiers sell out for weeks at a time.

Add-ons sit outside the plan price: a DDoS-filtered IPv4 runs **$3.00/month per IP**, nightly backups cost **10% of the plan price** with 7 days of retention, and block storage is **$1.25/month per 256GB** with five free snapshots per location. Payment goes through card, PayPal, crypto or Alipay.

## How a VPS monthly billing invoice is actually calculated

A "monthly" bill can mean four different things depending on the provider, and the difference shows up as real money when the calendar month has 31 days.

| Model | Example provider | What one month means |
| --- | --- | --- |
| Hourly meter, invoiced after use | Spaceship PAYG | Hours the VM was actually running |
| Hourly meter with a 672-hour cap | Vultr, most products | You are never billed for more than 672 hours |
| Hourly meter on a 730-hour model | Vultr GPU and VX1 | The actual hours in that month, 720 or 744 |
| Flat month, paid in advance | BuyVM, OVHcloud monthly | One price, resets on your due date |

The 672 and 730 numbers are both industry convention, and mixing them up is where estimates go wrong. 672 is four weeks of hours. 730 is 365 days times 24 divided by 12. Vultr moved its GPU products to the 730-hour model on 1 October 2024 and published the conversion: a plan that had been priced at $0.179/hour against 672 hours became $0.165/hour against 730, so the monthly figure stayed roughly level while the hourly line moved. Its bandwidth allowances are calculated on the same basis for those products, spread across the month hour by hour, which is why a burst early in the month can trigger overage before the month is out.

### The billing date follows your first order, not the calendar

Spaceship spells this out with a clean timeline. Subscribe on 5 November and your next invoice lands around 5 December, covering 5 November through 4 December. Buy a second VM on 15 November and it still bills on the 5 November anniversary, because the payment date is set by your first pay-as-you-go plan and every VM on the account shares one invoice. The billable hour count shifts slightly between months simply because February has fewer days than January.

OVHcloud and BuyVM use the other convention: prorate the partial month, then settle on the 1st. BuyVM's FAQ says services are prorated to the first of the month, so an order placed on the 20th carries a small first charge and the first full invoice arrives on the 1st. Vultr goes further and invoices everything on the 1st regardless of when you signed up, with a one-hour minimum billing unit.

👉 [Start with the $3.00/month 512MB slice and see the prorated total at checkout](https://my.frantech.ca/aff.php?aff=7343)

### The estimate email before the invoice is a worst case

Five days before your payment date, Spaceship sends a notification with an estimated total for every pay-as-you-go subscription on the account. That estimate assumes each VM ran for the entire billing period. If a VM sat idle for two weeks, the real invoice comes in lower. Useful to know before you open the email and assume the worst, and equally useful in reverse: a VM that genuinely runs all month will land at the estimate, not below it.

## Does a powered-off VPS still cost money?

Usually yes, and the button you press matters more than the power state.

Spaceship's help page says it twice. Turning a VM off without fully terminating it still attracts charges because the resources stay reserved for you, and the page states plainly that resources are billed even when the virtual machine is turned off. The same page also carries a marketing line about only paying for the hours your VM runs, which contradicts the operational paragraph two screens down. The operational paragraph is the one that shows up on your invoice.

Vultr's FAQ gives the same answer in its own words: a server that is powered off but not destroyed from the account keeps billing. Stop and destroy are different API calls and different buttons.

On BuyVM the question mostly dissolves, because billing is monthly and prepaid. Powering the box down on day three doesn't reduce the invoice you already paid, and there's no hourly meter quietly accruing behind it. What actually limits your exposure is the 3-day refund window, not the power switch.

The practical rule for any provider: find the terminate or destroy control and read what it says about data. Powering off preserves the disk, which is exactly why it preserves the charge.

## Monthly, a 12-month commitment billed monthly, and 12 months paid upfront

These are three different products and providers mix them freely. OVHcloud lets you pay monthly no matter which commitment you chose, and a 12 or 24-month commitment gets you a discounted monthly rate. The catch sits in the cancellation clause: with a 12 or 24-month commitment you can only cancel by paying off the remaining balance for the full term. Month-to-month can be cancelled any time from the manager.

The billing dance is worth seeing once. Buy a VPS on 4 December for a 12-month term at $100 after discount and it runs to 4 December the following year. On that date you're charged a prorated amount covering you to 1 December of the year after, and from then on the 1st of the month is your renewal date, billed in full every 12 months. Two dates, two proration events, one invoice that looks strange the first time.

BuyVM only sells monthly, with the single exception of the $24/year 512MB slice. That removes the buyout risk entirely: there's no year to pay off if you leave, and no commitment discount to be tempted by.

## Monthly vs annual: divide by 12, then check the renewal price

Effective monthly cost is the annual price divided by 12. Not the discount percentage, not the "save 40%" badge.

A plan at $8/month costs $96 over a year. The same plan at $72 paid annually works out to $6/month, a $24 saving. A plan at $15/month costs $180 a year; at $120 annually it's $10/month, a $60 saving. Both maths are simple and both are honest, and both fall apart in three situations.

**The renewal price jumps.** First-term promotional pricing is the standard trick. The discount applies to the first invoice only, and the second-year rate resets toward the monthly price. Check the renewal rate before you annualise anything.

**You leave early.** Partial refunds usually cover only unused full months, some providers charge a cancellation fee, and many don't refund at all once the term has started.

**You upgrade mid-term.** Changing plan inside a paid year often triggers a new charge at the new rate for the remaining period, which can wipe out the saving you locked in.

BuyVM is a useful counter-example on the first point. Its plan pages list one price per plan, with no introductory rate and no separate renewal rate, so the number you see is the number you keep paying. That makes the annual option a straight comparison rather than a bet: the $24/year 512MB SLICE is $2.00/month effective, while the Ryzen 512MB at $3.00/month runs $36 across a year. Small absolute difference, no renewal cliff.

## What else ends up on the invoice

Plan price is rarely the whole bill. The usual extras:

- **IP addresses.** Extra IPv4 beyond the included one, and any DDoS-filtered IP, which BuyVM prices at $3.00/month each.
- **Backups and snapshots.** BuyVM charges 10% of the plan price for nightly backups with 7-day retention; snapshots are free up to five per location.
- **Block storage.** $1.25/month per 256GB slab, the cheapest way to add capacity without moving to a bigger slice.
- **Control panel licences.** cPanel and similar are licensed separately from the instance on most clouds.
- **Tax.** VAT or sales tax depends on your billing country, and plan pages generally quote before tax. Check the total on the first invoice rather than assuming the listed price is final.
- **Credits.** SLA compensation and promotional credit offset an invoice rather than arriving as cash. BuyVM's wiki describes a 99.9% monthly availability target with credit requests filed within a week of an outage; the marketing site doesn't publish a formal SLA document, so treat that as a policy statement rather than a contract term.

👉 [Check the current plan and add-on prices before you order](https://my.frantech.ca/aff.php?aff=7343)

## Which BuyVM plan fits which job

**512MB at $3.00/month:** a DNS resolver, a WireGuard endpoint, a monitoring node, a Tor bridge or relay (explicitly allowed, open a ticket and block SMTP), or one static site behind a cache. The 10GB disk is the real constraint; a single apt upgrade on a Debian box can get close to filling it.

**1GB at $5.00/month:** the sensible default for a small app with a database, and the cheapest tier where Windows Server templates come without a licence charge.

**2GB at $10.00/month:** Docker with a few containers, a small game server, or several services on one box.

**SLICE 4096 at $15.00/month:** the first tier with dedicated cores. Below it, CPU is fair-share, which is fine for a website and miserable next to a compile job.

**Who shouldn't buy here:** anyone who needs hourly billing with programmatic create and destroy, an autoscaling API, or a region in Asia-Pacific. BuyVM has no hourly meter, provisioning happens from a billing panel with no serious infrastructure-as-code story, and its locations are North American and European. Anyone who wants managed support should also look elsewhere; these are unmanaged slices with ticket support, staffed on weekdays with weekend tickets typically answered within a couple of hours.

## FAQ

**Is BuyVM billed hourly?** No. Monthly, prorated to the 1st of the month, plus the one annual 512MB slice.

**I ordered on the 20th. What will the first invoice look like?** A prorated charge for the rest of the month, then a full month on the 1st.

**Does the price go up at renewal?** The plan pages list a single price per plan with no separate renewal rate. Confirm it on the order form for your location, since the two plan families are priced differently.

**Can I run Windows?** Yes, on KVM slices with 1GB of RAM or more, at no licence cost. The 512MB tier isn't a Windows box.

**Does unmetered mean unlimited everything?** It means no overage invoice. The port is shared 1 Gbps and the acceptable use policy still governs what you run.

**How long do I have to change my mind?** Three days.

## Final decision rules

Running a DNS node, a VPN endpoint or one low-traffic site: take the 512MB at $3.00/month and keep an eye on the disk. Need Windows or a database: 1GB at $5.00. Compiling or running something CPU-hungry: jump to SLICE 4096 for the dedicated cores. Staying longer than a year and want the lowest possible rate: the $24/year slice, with the understanding that it's the older SSD family.

Before you pay, check three things on the order form: the price for your chosen location, whether tax gets added for your billing country, and whether the tier is in stock. Stock droughts on the cheap slices are normal weather here, not a site glitch.

👉 [See all BuyVM plans and current monthly prices](https://my.frantech.ca/aff.php?aff=7343)
