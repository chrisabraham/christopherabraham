> A Bay Area therapy center's WordPress site answered at six sitemap addresses. A pattern rule consolidated them onto one sitemap, verified address by address.
>
> Source: https://christopherabraham.com/case-studies/sitemap-consolidation/ · Updated 2026-12-08 · By Christopher Abraham

# Therapy center: six legacy sitemap addresses consolidated onto one sitemap

A therapy center in the San Francisco Bay Area runs a WordPress site that had accumulated sitemap addresses the way WordPress sites do: the legacy sitemap index, the core WordPress sitemaps, and the SEO plugin's sitemaps, all live at once, some of them dead ends. The engagement set one destination, /sitemap.xml, routed every legacy address to it with a pattern rule the client's developer shipped, and verified each address live afterward.

## The decisions
- One [canonical sitemap address](https://christopherabraham.com/guides/xml-sitemaps/): /sitemap.xml, serving 200.
- Every legacy sitemap address redirects to it in one hop: the old index, the category and author sitemaps, the numbered post sitemaps, and the .xml.gz versions.
- The comments feed returns 410 Gone. It is retired, not redirected.
- The main feed routes to the blog, and the retreats feed returns 404, as agreed with the client.

## How it was checked

The client approved all three redirect decisions on October 19, 2026, and her developer shipped the pattern rule that night. The recheck on October 20 fetched each address individually: sitemap_index.xml, category-sitemap.xml, author-sitemap.xml, wp-sitemap-posts-post-1.xml, post-sitemap.xml, and wp-sitemap.xml each returned a single 301 to /sitemap.xml, which served a clean 200. No chains, no loops. The verified result was reported to the client the same day, and an on-page SEO next-steps plan followed on October 21.

## Status

The sitemap and feed work is complete and verified. This study claims that consolidation and its verification. The record holds no traffic measurement for the period after the fix, so it claims no traffic outcome.

## Suggested next

If this page was useful, read this next: [A serialized novel: 17 years of Movable Type URLs, all kept](https://christopherabraham.com/case-studies/movable-type-novel/).

**[Christopher Abraham](https://christopherabraham.com/about/)** is an independent SEO consultant in Arlington, Virginia, Top Rated on Upwork with 100% Job Success, who writes from his own client work and checks every claim against primary sources. He has built websites since 1994 and practiced SEO since 1998. [How these pages are written](https://christopherabraham.com/about/editorial-policy/) · [LinkedIn](https://www.linkedin.com/in/chrisabraham) · [Upwork](https://www.upwork.com/freelancers/chrisjabraham)

Updated December 8, 2026
