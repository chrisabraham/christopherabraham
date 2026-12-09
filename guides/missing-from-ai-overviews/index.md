> A site can rank well and still never appear in Google AI Overviews. I check three gates in order: a Search Console setting, the index, and the page itself.
>
> Source: https://christopherabraham.com/guides/missing-from-ai-overviews/ · Updated 2026-12-08 · By Christopher Abraham

# Why your website is missing from Google AI Overviews

By [Christopher Abraham](https://christopherabraham.com/about/) · Published November 29, 2026 · Updated December 8, 2026

Your site ranks. Your pages get traffic. Then a buyer asks Google a question in your market, an AI Overview answers it, and your business is not among the sources, while competitors with weaker sites are. Nothing looks broken, because the failure usually is not in your content at all. It is at one of three gates that stand in front of the answer, and I check them in a fixed order.

## The first gate: a setting most owners have never opened

[Search Console](https://gerriscorp.com/services/search-console/) holds a setting called Search generative AI. It manages whether content from your site is used for grounding or displayed, links included, in generative AI features on Google Search and Discover, such as AI Overviews and AI Mode. The choices are Include, the default, and an exclusion that removes your links and content from those features. It does not touch your ordinary rankings, and it is not used as a ranking signal for the rest of Search. A site set to Exclude keeps every blue link it has earned and earns no AI citations at all, and no standard report announces the difference.

The setting reached every website worldwide on August 31, 2026, after a first rollout in the United Kingdom. It arrived inside Settings, a screen most owners open once, at verification, and never again. I learned that this setting existed on the morning of November 29, 2026, and I work in Search Console every day. If it hid from me, it can hide from anyone. The check takes a minute: select the property, open Settings, open Search generative AI, and read what it says. Do it for the domain property if you have one, and for every URL prefix property in real use, because a sub property can inherit the choice from its parent and the screen may be reporting a decision made one level up. A full walkthrough, with the inheritance cases, is published free on my practice site: [the Search generative AI setting, step by step](https://gerris.ai/guides/search-generative-ai-setting/).

## The second gate: the index

Google states the eligibility rule flatly: only pages that are indexed and eligible to be shown in Search with a snippet can be shown as supporting links in [AI Overviews](https://gerris.ai/guides/google-ai-overviews-sources/) or AI Mode. A page outside the index is not a candidate, whatever it says. The two failure states I meet most are crawled, currently [not indexed](https://christopherabraham.com/services/indexing/), where Google read the page and declined to store it, and discovered, currently not indexed, where the crawl has not yet been spent. Each has a cause, and the cause is the repair: crawl budget spent on junk URLs, canonical signals that contradict each other, a sitemap advertising pages the site itself disowns, thin templated duplicates competing with the real page. My [page indexing report guide](https://christopherabraham.com/guides/page-indexing-report/) covers how to read the evidence. Until the money pages are verifiably in the index, every later step in this guide is premature.

## The third gate: the page's own snippet settings

A page can be indexed, ranking, and still disqualified by its own tags. The robots meta directives nosnippet and max-snippet, and the data-nosnippet attribute on a passage, govern how much of your text may appear in Search results, AI Overviews and AI Mode included, and Google adds that nosnippet and max-snippet can also keep content from being used as a direct input to the AI features. Set deliberately, that is a surgical tool: a price under negotiation stays out of answers while the page stays in. Left on by accident, it is a silent disqualification, and accidents are the norm. Themes ship with it. Plugins set it. A staging migration carries it live, usually onto the money pages, because those are the pages themes and plugins touch most. I extract the robots directives and the X-Robots-Tag headers from every money page and compare them against what the owner intended. The gap between the two is where citations quietly die.

## After the gates: ranking and corroboration

Passing the gates makes a page eligible. It does not cite it. Google's own description of the pipeline runs in this order: the ranked results for the question, then related searches the model runs itself to cover the other parts of the question, then an answer synthesized from what it retrieved, then links to the pages that support each claim. The citation follows the claim. The page that states the price supports the price sentence; the page that states the warranty supports the warranty sentence. A competitor with a thinner site and one plainly stated fact takes the citation for that fact from a stronger site that implied it or buried it. This is why the arithmetic of citations is the arithmetic of footprint: a November 2026 benchmark of 136 sites found AI Overviews citing a near constant share of each site's ranking keywords, between 9.5% and 12.8% at every size, while the counts rose with the footprint itself. Grow the number of real buyer questions your pages genuinely answer, state the facts on those pages plainly and early, and keep the same facts identical on your site, your Business Profile, and your listings, so the checking step finds no contradiction to settle against you.

## Cited is not the same as shown

Google's attribution and factuality documentation, updated on November 24, 2026, separates two events that most AI visibility reporting merges into one. The first event is support. The answer is grounded in retrieved pages, and a page whose facts hold up a sentence in that answer is a supporting source for the claim, whether or not a reader ever sees its name. The second event is display. Google chooses which supporting pages also appear as visible links, and its stated considerations for that choice include the relevance of the page, its quality, the layout of the answer, and the diversity of the sources already shown. Support is earned claim by claim, at the moment the answer is built. Display is a separate decision made afterward, under space constraints, and no supporting page is guaranteed a visible link.

The consequence lands in the reporting. A tool that counts visible links understates the pages doing the supporting work underneath an answer. A tool that counts supporting sources overstates what a reader could actually click. When I report AI visibility I keep the two counts apart and say which one a number describes, because an owner deciding where to spend money deserves to know whether the gap sits in the evidence under the answer or in the links on its surface. A business can be cited constantly and displayed rarely, and the repair for that condition is different from the repair for a business no answer uses at all.

## The order I check them in
1. **The setting.** Search Console, Settings, Search generative AI, read for every property in use. One minute, and it is either the whole problem or ruled out.
2. **The index.** The [Page indexing report](https://christopherabraham.com/guides/page-indexing-report/) and URL Inspection on the homepage and the money pages, with every exclusion named before anything is fixed.
3. **The snippet posture.** Every robots directive and header on the money pages, against the owner's intent.
4. **The record.** Only then the content work: the questions the pages answer, the facts they state, and whether your site, profile, and listings tell one story.

That order is the front half of my [AI Visibility Audit](https://christopherabraham.com/services/ai-visibility/), which runs it alongside the 24 buyer questions and the source comparison for $750 fixed. Owners who would rather run the order themselves have everything they need on this page and in the walkthrough it links to. The gates are not a secret. They are just unmarked, and unmarked is not the same as hidden once somebody points.

## Questions I get asked about this

### My rankings are fine. Can this still be a settings problem?

Yes, and that is the usual shape of it. The Search generative AI exclusion and a stray nosnippet both leave ordinary rankings untouched while removing the page from the AI features. Healthy blue links and total AI absence is a settings signature, not a content signature.

### Does the Search generative AI setting affect my normal Google rankings?

No. Google states the control is not used as a ranking or inclusion signal for other parts of Search. It governs grounding and display inside the generative AI features only, and it does not govern model training either. Training is the Google-Extended token in robots.txt, a different switch for a different use.

### I set Include. When will I appear in AI Overviews?

Changes generally apply within a few days. Appearing is a second question: the page must be indexed and snippet eligible, and then citations follow rankings and [corroboration](https://christopherabraham.com/guides/glossary/#corroboration) over weeks, not overnight. Watch the Generative AI performance report in Search Console to see your pages begin to surface.

### Does an llms.txt file fix this?

No. Google has stated in writing that Google Search does not use llms.txt. The file has real readers among the other assistants and agents, and I keep one on my own sites, but it opens none of the three gates. My [llms.txt guide](https://christopherabraham.com/guides/llms-txt/) gives the file its honest scope.

## Related reading

More guides on aI search and structured data:
- [The Search Generative AI setting, checked property by property](https://christopherabraham.com/guides/search-generative-ai-setting-check/)
- [The AI search readiness checklist](https://christopherabraham.com/guides/ai-search-checklist/)
- [AI catnip for fall 2026: become the source worth citing](https://christopherabraham.com/guides/ai-catnip/)
- [How to write an llms.txt file](https://christopherabraham.com/guides/llms-txt/)

When you want it done for you:
- [AEO and GEO consulting for companies and agencies](https://christopherabraham.com/services/ai-search/)
- [Schema markup and entity SEO](https://christopherabraham.com/services/schema/)
- [AI visibility: what the answer engines say about your business, and how to change it](https://christopherabraham.com/services/ai-visibility/)

## Let me help you with this

If you'd rather have this done than do it yourself, it's exactly the work I do for clients. Tell me about your site and I'll tell you where I'd start.

[Book a 30 minute call](https://calendly.com/chrisabraham/30) [Call +1 202-352-5051](tel:+12023525051) [Email cja@well.com](mailto:cja@well.com)

Prefer to hire through Upwork? I'm [Top Rated there too](https://www.upwork.com/freelancers/chrisjabraham).

## Sources
- [Google Search Central: Attribution and factuality in Search generative AI features](https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality)
- [Google Search Central: Control how your content is used for generative AI at Google](https://developers.google.com/search/docs/fundamentals/gen-ai-controls)
- [Google Search Central: AI features and your website](https://developers.google.com/search/docs/appearance/ai-features)

**[Christopher Abraham](https://christopherabraham.com/about/)** is an independent SEO consultant in Arlington, Virginia, Top Rated on Upwork with 100% Job Success, who writes from his own client work and checks every claim against primary sources. He has built websites since 1994 and practiced SEO since 1998. [How these pages are written](https://christopherabraham.com/about/editorial-policy/) · [LinkedIn](https://www.linkedin.com/in/chrisabraham) · [Upwork](https://www.upwork.com/freelancers/chrisjabraham)
