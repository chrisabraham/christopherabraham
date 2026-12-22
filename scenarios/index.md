> Help organized by symptom instead of service name: pages Google will not index, traffic lost in a redesign, a suspended profile, AI answers naming a rival.
>
> Source: https://christopherabraham.com/scenarios/ · Updated 2026-12-22 · By Christopher Abraham

# Start from the symptom, not the service name

Nobody wakes up wanting an indexing audit. People wake up to a symptom: sales pages missing from Google, a redesign that cost a third of the traffic, a rival's name coming out of ChatGPT. This page is organized the way problems actually arrive. Find the sentence closest to yours, read the likely causes and the first three checks, and follow the links to the guide, the case study, and the service that match.

## Google crawled my product pages and will not index them

Search Console lists the pages as crawled, currently not indexed, and weeks pass without movement. The products are the pages that make money, so every week in the queue is a week of invisible inventory.

**Likely causes.** The crawler may be receiving a thin version of the page because details load late, or only after a shopper scrolls. The pages may also be near copies of each other, or canonical tags may be pointing Google at a category page instead. Sometimes the honest answer is quality: Google looked, found little worth keeping, and spent its crawl budget elsewhere.

**First three checks.**
1. Compare the raw HTML of one product page against the rendered version, and count the words a crawler actually receives.
2. Read the exact reason codes in the Page indexing report instead of the summary numbers at the top.
3. Check whether the page links from anywhere a crawler travels, or sits reachable only through filters and facets.

**Start here:** the guide to [reading the Page indexing report](https://christopherabraham.com/guides/page-indexing-report/), the case of [product details that loaded only on scroll](https://christopherabraham.com/case-studies/scroll-gated-products/), and the [indexing repair service](https://christopherabraham.com/services/indexing/).

## Traffic fell after the redesign

The new site launched to compliments, and then the graph bent downward and stayed bent. The agency calls it a settling period. Months later it has not settled.

**Likely causes.** Redirects are the first suspect: addresses changed without a map, or a map that sends every old page to the home page. After that come templates that dropped content the old site carried, headings flattened into decoration, and settings carried over from staging, including the switch that asks search engines to stay away.

**First three checks.**
1. Test a sample of old addresses from before the launch and record where each one lands today.
2. Compare word counts and heading structure on the ten highest earning pages, old version against new.
3. Look at the launch date in Search Console and separate the pages that vanished from the pages that merely slipped.

**Start here:** the guide to [recovering after an update or a rebuild](https://christopherabraham.com/guides/update-recovery-2026/), the case of [a medical clinic moved from WordPress to Next.js](https://christopherabraham.com/case-studies/clinic-migration/), and the [technical SEO audit service](https://christopherabraham.com/services/seo-audit/).

## ChatGPT names my competitor

A prospect asks an AI assistant who to hire, and the answer lists three rivals and leaves this business out. The website ranks respectably in Google, which makes the omission feel stranger.

**Likely causes.** Answer engines assemble their picture from sources a business does not control: directories, review sites, articles, and the business's own pages read literally. Thin facts, conflicting facts, and a website that never states plainly what the business does all push the engines toward whoever is easier to describe. Sometimes the business is absent from the two or three sources an engine trusts most for that category.

**First three checks.**
1. Ask the ten questions a buyer would ask, in each major engine, and write down every name that comes back.
2. Trace one wrong or missing fact to the page the engine learned it from.
3. Read the home page as a stranger would and mark every claim a machine could verify against another source.

**Start here:** the guide to [correcting what AI answers say about a business](https://christopherabraham.com/guides/correct-ai-answers/), the case of [accurate AI answers for job seekers](https://christopherabraham.com/case-studies/recruiting-answers/), and the [AI visibility service](https://christopherabraham.com/services/ai-visibility/).

## My Business Profile got suspended

The listing vanished from Maps, the reviews went with it, and the notice from Google explains almost nothing. An appeal already sent with a guess attached may have made the record worse.

**Likely causes.** Suspensions usually trace to a fact on the listing that drifted from the paperwork: a name with keywords added, an address where nobody works, a category the business does not qualify for, or edits made in a burst that tripped a filter. Eligibility is the quiet one; whole categories of business cannot hold a storefront style listing at all.

**First three checks.**
1. Put the listing side by side with the business license, lease, and signage photos, and list every mismatch.
2. Reconstruct the last month of edits to the profile, including who made them and from which account.
3. Confirm the business model fits the listing type, using my guide to [service area businesses and their listings](https://christopherabraham.com/guides/service-area-business/).

**Start here:** the case of [a suspended profile reinstated for a therapy practice](https://christopherabraham.com/case-studies/profile-reinstated/), and the [profile reinstatement service](https://christopherabraham.com/services/gbp-reinstatement/).

## An old article owns my name

Searching the owner's name, or the company name, brings up a years old article that nobody would choose as an introduction. It outranks the company's own site, and it is the first thing a client, a lender, or a recruit reads.

**Likely causes.** The article usually sits on a stronger domain than anything the subject publishes, and nothing newer competes with it. A thin personal web presence, a company site that never mentions its founder by name, and a decade of silence everywhere else leave the old piece as the only story in the drawer.

**First three checks.**
1. Record the first two pages of results for the name, exactly as a stranger sees them, with dates.
2. Sort the results into pages the subject controls, pages friendly editors control, and pages nobody can move.
3. Check what the AI assistants answer about the name, since they summarize the same first page.

**Start here:** the guide [who wrote your reputation](https://christopherabraham.com/guides/who-wrote-your-reputation/), the case of [the Super Size Me counter campaign](https://christopherabraham.com/case-studies/super-size-me-counter-campaign/), and the reputation work listed under [online reputation management on the services page](https://christopherabraham.com/services/).

## My developer left and the site lives in a repo

The site runs fine until it does not. The code sits in a GitHub repository nobody at the company can read, the last developer is gone, and a small change, a new page, a corrected address, has become a hiring project.

**Likely causes.** Nothing is broken yet; what is missing is a steward. Repositories record every change ever made, which makes them the easiest sites in the world to hand over, provided the new mechanic reads the history before touching anything. The risks are stale dependencies, a build nobody has run in a year, and credentials that left with the developer.

**First three checks.**
1. Confirm who owns the repository, the domain, and the hosting account, in writing, before any work starts.
2. Run the site's own build on a fresh copy and see whether it still completes.
3. Read the commit history for the last six months to learn what the site was becoming before work stopped.

**Start here:** the guide to [SEO inside a code repository](https://christopherabraham.com/guides/seo-in-your-repository/), the case of [a headless local business kept current through GitHub](https://christopherabraham.com/case-studies/headless-local/), and the [git based website service](https://christopherabraham.com/services/git-based-websites/).

## Two SEOs gave me opposite advice

One consultant says rebuild. Another says the site is fine and the problem is content. Both sound certain, both brought charts, and the owner is expected to pick a winner.

**Likely causes.** The two probably examined different evidence: one crawled the site, the other read a dashboard. Advice also follows inventory, since a firm that sells rebuilds finds rebuild shaped problems. Genuine uncertainty exists in search, but it is narrower than the disagreement usually suggests, and most contested claims can be settled against the live site in an afternoon.

**First three checks.**
1. Ask each side for the specific pages and data behind its three strongest claims.
2. Test the cheapest contested claim directly against the live site and record the result.
3. Separate the advice into claims about the site, claims about Google, and claims about the market, and weigh each kind differently.

**Start here:** the guide to [SEO advice worth refusing](https://christopherabraham.com/guides/seo-advice-to-refuse/), the case of [a counselling practice whose fix had to be verified twice](https://christopherabraham.com/case-studies/squarespace-titles-headings/), and the [SEO report review service](https://christopherabraham.com/services/seo-report-review/).

## None of these is quite it

Symptoms overlap, and some problems arrive wearing another problem's clothes. The full list of what I do sits on the [capabilities page](https://christopherabraham.com/capabilities/), the priced services are in [services](https://christopherabraham.com/services/), and a first message through [contact](https://christopherabraham.com/contact/) only needs a site address and the symptom in your own words. I reply with a first read and the checks I would run, in that order.

## Suggested next

If this page was useful, read this next: [SEO services](https://christopherabraham.com/services/).

Updated December 22, 2026
