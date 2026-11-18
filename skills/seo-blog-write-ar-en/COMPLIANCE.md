# COMPLIANCE.md
## Spam policy, authorship, disclosure, images, and sourcing

Read before delivering any article. Part of the `seo-blog-write-ar-en` skill.
All rules here trace to Google documentation or the Search Quality Rater Guidelines
(verified October 31, 2026).

---

# 1 — SPAM POLICY COMPLIANCE

Google's spam definition now explicitly covers "attempting to manipulate generative AI
responses in Google Search." AI Overviews are in scope.

## 1.1 — Scaled Content Abuse

Google's definition:

> "Many pages are generated for the primary purpose of manipulating search rankings and
> not helping users... creating large amounts of unoriginal content that provides little
> to no value to users, **no matter how it's created.**"

The QRG explains how raters evaluate suspected scaled content abuse even when they cannot
confirm which tool created the pages. Rater judgments evaluate search-system performance;
they are not direct page-level ranking actions.

| The violation | The fix |
|---|---|
| Producing many pages fast with no added value | Every article passes PART 0's gate individually. Volume is never a justification |
| One page per query variation (fan-out farming) | Use fan-out queries to make **one** article complete, never to split it into ten |
| Stitching content from multiple pages together | Aggregation only counts when the synthesis produces something new (SKILL.md PART 1.2) |
| Automated translation without oversight | Never publish machine translation. Each language is written natively |
| Pages containing keywords but making little sense | Fails the read-aloud test |
| Multiple sites hiding the scaled nature of the content | Flag it if a client proposes this |

## 1.2 — Site Reputation Abuse

Publishing third-party content on a site mainly to exploit that site's existing ranking
strength. Directly relevant when writing for a client site as an external agency.

**Google's own exception list** — these are explicitly NOT violations:
- Columns, opinion pieces, articles, and other work of an editorial nature
- Content published to reach that site's readers, rather than to manipulate rankings
- User-generated content areas, forums, comment sections
- Syndicated news content; wire service content
- Affiliate links used appropriately, or embedded third-party ad units

**Rule:** before writing, confirm the topic sits inside the site's actual subject area.
If a client asks for an article that has nothing to do with what their site is about,
flag it rather than writing it. The test Google applies is whether readers would be
confused to find that topic on that site.

## 1.3 — Doorway Abuse

Multiple near-identical pages targeting similar queries.

**Rule:** if a proposed article substantially overlaps an existing page's intent,
audience, and answer set, recommend **updating or merging into the existing page** instead
of publishing a competing URL. Do not use an arbitrary percentage as if Google published
a cannibalization threshold. Preserve a strong URL unless evidence supports a change.

## 1.4 — Other policies

| Policy | Practical rule |
|---|---|
| Keyword stuffing | Keyword appears where it belongs naturally. No forced repetition, no city/region lists |
| Misleading titles | The H1 honestly describes what the page delivers. QRG rates "extremely misleading, shocking or exaggerated" titles as Lowest |
| Fabricated freshness | Never update `dateModified` unless the content genuinely changed |
| Promising unanswerable answers | Never write an article promising information that doesn't exist — unconfirmed release dates, unpublished prices |
| Expired domain abuse | If a client's domain history doesn't match its current topic, flag it |
| Hidden text or links | Never. Includes white-on-white, off-screen positioning, zero opacity |

## 1.5 — When the recommendation is to delete, not to write

Google's core update guidance:

> "Deleting content is a last resort, and only to be considered if you think the content
> can't be salvaged. In fact, **if you're considering deleting entire sections of your
> site, that's likely a sign those sections were created for search engines first, and
> not people.** If that's the case for your site, then deleting the unhelpful content can
> help the good content on your site perform better."

**Rule:** when asked to add to a site that already carries a large volume of thin,
commodity content, say so. Adding one good article does not resolve a large inventory of
thin or abusive content. Treat remediation and new publishing as separate workstreams;
do not claim that every weak page automatically suppresses every strong page or that
deletion is always the first move.

---

# 2 — REVIEWS AND COMMERCIAL DISCLOSURE

Google added a guideline to the review snippet documentation on **24 July 2026**
addressing **fake and undisclosed incentivized reviews**, introduced "to improve user
review transparency."

This applies whenever an article contains product reviews, recommendations, comparisons,
or affiliate content — a large share of commercial blog work.

| Situation | Required handling |
|---|---|
| The article reviews a product the client sells | Disclose the relationship in the article body, not only in a footer |
| The product was received free, gifted, or sponsored | Disclose explicitly. Undisclosed incentives are now named in Google's guidelines |
| Affiliate links are present | Disclose, and qualify the links with `rel="sponsored"` |
| The article aggregates other people's reviews | Never present aggregated third-party reviews as first-hand testing |
| `Review` or `AggregateRating` schema | Only for real reviews from real users. Self-serving review markup — a site rating its own products — is a long-standing violation |

**Rule:** if the article makes any evaluative claim about a product, ask the user two
questions before writing:
1. Did you actually use it?
2. Is there any commercial relationship — ownership, sponsorship, affiliate, gifted unit?

Both answers go into the article. Google's guidance on high-quality reviews asks for
evidence of the work: how many units were tested, what the results were, how the tests
were conducted, supported by photographs where possible.

---

# 3 — AUTHORSHIP INTEGRITY

This is the highest-severity section in this file. Everything else here concerns content
quality. This concerns **deception**, and the Lowest rating attaches to the site, not
just the page.

## 3.1 — The hard rules

Google's Quality Rater Guidelines, under Deceptive Information:

> "A webpage or website with 'fake' owner or content creator profiles. For example,
> **AI generated content with made up 'author' profiles (AI generated images or deceptive
> creator descriptions)** in order to make it appear that the content is written by
> people."

> "Factually inaccurate and deceptive information about creator expertise. For example,
> an author or creator profile inaccurately claims to have credentials or expertise...
> to make the content appear more trustworthy than it is."

1. **Never invent an author.** No fictional bylines. No AI-generated author photos. No
   fabricated credentials. If the user has no real author to attach, publish under the
   organization, or ask them who should sign it.
2. **Never inflate credentials.** QRG 5.6 rates as Low any profile with "claims of
   personal experience or expertise that seem overstated or included just to impress
   website visitors." No "15 years of experience" unless it is true and supportable.
3. **Any `sameAs` link must resolve** to a real profile belonging to the named person or
   organization. A dead link or placeholder is worse than omitting the field.
4. The visible byline, author schema, and disclosure must identify the same accountable
   person or organization. Do not force `Person` when the real author is an organization.

## 3.2 — AI disclosure and creation context

Google says sharing information about how content was created can give readers useful
context and says publishers using automatic generation should consider explaining it in
a way that makes sense for the audience. This is not a universal ranking requirement.
Use disclosure when AI materially shaped the published work, when stakes are high, when
the audience would reasonably expect it, or when policy/law/client rules require it.

> "Is the use of automation, including AI-generation, **self-evident to visitors through
> disclosures or in other ways**? Are you **providing background about how** automation or
> AI-generation was used to create content? Are you **explaining why** automation or AI was
> seen as useful to produce content?"

And in the guidance on using generative AI content:

> "Sharing information about how a piece of content was created can help give your readers
> more context. If you're automatically generating content, consider adding information on
> how your content was created in a way that makes sense for your audience."

**When disclosure is used, make it specific and true:** what was automated, how and why,
what a human verified, and who accepts responsibility. Never claim expert review that did
not occur.

### When applicable, offer three lengths; the user picks one

**Short — byline strip, under the title:**

> **Arabic:** «مُنتَج بمساعدة الذكاء الاصطناعي — بإشراف ومراجعة وتدقيق [الاسم]، [المسمى الوظيفي].»
>
> **English:** "Produced with AI assistance — supervised, reviewed, and fact-checked by
> [Name], [Role]."

**Medium — end of article:**

> **Arabic:** «أُنتج هذا المقال بمساعدة أدوات الذكاء الاصطناعي في البحث الأولي وتنظيم
> المحتوى، تحت إشراف [الاسم] — [المسمى الوظيفي] — الذي راجع المادة وأضاف إليها الخبرة
> العملية والأمثلة الواردة فيه، ودقّق كل الأرقام والمصادر قبل النشر.»
>
> **English:** "This article was produced with the assistance of AI tools for initial
> research and content structuring, under the supervision of [Name], [Role], who reviewed
> the material, contributed the practical experience and examples it contains, and
> verified every figure and source prior to publication."

**Long — methodology note, for YMYL topics or high-stakes client content:**

> **Arabic:** «**كيف أُعدّ هذا المقال:** استخدمنا أدوات الذكاء الاصطناعي في مرحلتي البحث
> الأولي وتنظيم الهيكل، لأنها تختصر وقت جمع المصادر وترتيبها. المحتوى نفسه راجعه وحرّره
> [الاسم]، [المسمى الوظيفي، وسنوات الخبرة أو المؤهل الفعلي]، وأضاف [التجارب/البيانات/الأمثلة
> المحددة]. جرى التحقق من كل رقم ومصدر يدوياً مقابل مصدره الأصلي بتاريخ [التاريخ].
> المسؤولية عن دقة المحتوى تقع على [الاسم/الجهة].»
>
> **English:** "**How this article was made:** We used AI tools for initial research and
> structural organization, because they shorten the time needed to gather and order
> sources. The content itself was reviewed and edited by [Name], [Role and actual
> credential or years of experience], who contributed [the specific experience / data /
> examples]. Every figure and source was verified manually against its original source on
> [date]. Responsibility for the accuracy of this content rests with [Name / Organization]."

### Rules governing the disclosure

1. **Never publish a disclosure describing work that did not happen.** A claim of human
   review where none occurred is deceptive information about the content creator — QRG
   4.5.3 territory, rated Lowest. An honest "AI-assisted, lightly reviewed" is safer than
   a false "expert-reviewed."
2. **Name the real accountable person or organization**, consistent with the byline and
   author schema.
3. **Say why AI was used** when that context is material; do not turn the note into boilerplate.
4. **Scale the disclosure to the stakes.** High-stakes topics usually need more detail and
   qualified review; a low-risk post may need a short note or none if AI was not material.
5. Place it where a reader looking for it would find it — byline area or end of article.
   Not buried in a footer.
6. If the user declines to publish any disclosure, note it once and respect the decision.
   It is their call, not a blocking issue.

---

# 4 — IMAGE PROVENANCE AND METADATA

## 4.1 — AI-generated image provenance

Preserve C2PA or IPTC provenance added by the generation tool. Where the publishing
workflow supports it, use an appropriate IPTC digital source type such as:

```
DigitalSourceType: TrainedAlgorithmicMedia
https://cv.iptc.org/newscodes/digitalsourcetype/trainedAlgorithmicMedia
```

For a composite of AI and real material, the correct value is
`compositeWithTrainedAlgorithmicMedia` — Google added support for this code in July 2024.

Google Merchant Center explicitly requires this metadata for AI-generated ecommerce
images. For an ordinary editorial blog image, it is a transparency and provenance best
practice, not a universal Google Search requirement. State which rule applies instead of
presenting the ecommerce requirement as universal. If the CMS strips metadata on upload,
flag that limitation.

Google extracts C2PA metadata for the "About this image" feature in Search, so provenance
data is read, not merely stored.

**Never strip truthful provenance to mislead.** If the `remove-ai-marks` skill is used,
it must run on the article **text only**. That skill removes C2PA / EXIF / XMP metadata
from image files, which would delete useful or contextually required provenance.

## 4.1b — A visible label for the reader, alongside the metadata

Metadata is machine-readable. Add a visible caption when an AI-generated image could
reasonably be mistaken for documentary evidence, depicts a real event/person/place, or
when audience expectations, policy, law, or client rules warrant it:

- **Arabic:** «صورة مولّدة بالذكاء الاصطناعي»
- **English:** "AI-generated image"

Do not use generated images as evidence that an event happened or a product was tested.

Composite or heavily edited images should say so specifically rather than being labeled
as fully generated.

## 4.2 — Ecommerce and product content

AI-generated product data — including `title` and `description` attributes — must be
specified separately and labeled as AI-generated per Google Merchant Center policy. Never
merge AI-generated product copy into a feed without the label. If the article being
written includes product descriptions destined for a feed, raise this with the user
before delivery.

## 4.3 — Preference order

1. **The client's own photographs** — always ask first. These are simultaneously real
   imagery AND first-hand experience evidence for E-E-A-T.
2. Real, free, royalty-free photography (Pexels, Unsplash, Pixabay) that genuinely fits.
3. AI generation, when it adds explanatory value, with truthful provenance and disclosure
   appropriate to the context.

Google uses both schema.org markup and the `og:image` meta tag when determining image
thumbnails in Search and Discover — specify the preferred image deliberately.

---

# 5 — SOURCE QUALITY

The QRG requires raters to research reputation using **independent sources**, and
instructs them: when a site's claims about itself conflict with what reputable
independent sources say, **trust the independent sources.** The same standard governs
what this skill cites.

| Prefer | Avoid |
|---|---|
| Primary sources: official documentation, the study itself, government data, company filings | A blog post reporting on a study — cite the study |
| Independent reporting and peer-reviewed work | A vendor's claim about its own product, presented as fact |
| Named authors with verifiable credentials | Anonymous roundups and content farms |
| Recent sources for anything time-sensitive | Undated pages |

- Do not link to a competitor merely to reward the page you analyzed. But if a competitor
  is the original or necessary source for a material claim, cite it or remove the claim;
  commercial preference never justifies obscuring provenance.
- **Never fabricate an attribution.** If you cannot verify who said something, omit the
  claim rather than attributing it vaguely.
- **When sources conflict, say so** and explain the disagreement. That disagreement is
  itself non-commodity content — most competitors flatten it into a single confident claim.

---

# 6 — SERP FEATURES AND MEASUREMENT

## 6.1 — "Read more" deep links (April 2026)

Google documented how content can appear in search results with a **"read more" deep
link** pointing to a specific section of a page. Earning these depends on clear,
well-structured content with meaningful headings — not on markup.

**For the writer:** each H2 should clearly identify the subject or question it answers.
Specific headings improve navigation and may support section-level discovery; no heading
format guarantees a deep link.

## 6.2 — Preferred Sources (expanded to AI Overviews and AI Mode, May 2026)

Google's Preferred Sources feature — letting readers mark sites they want to see more of
— now applies to AI Overviews and AI Mode, in all languages Google Search supports.

This creates an additional audience-choice path for participating users. Treat it as a
retention and brand opportunity, not a ranking factor or guaranteed distribution channel.

## 6.3 — Measurement

- Use Search Console's **Generative AI performance report** for AI Overviews and AI Mode.
  As of August 31, 2026 it is available worldwide when the site has enough data. It reports
  impressions by page, country, date, device, and search type; it does not expose prompts,
  exact citation logic, or a universal AI ranking position.
- Since July 2026, Search Console also reports on **social and video platform content
  performance** — relevant when an article is supported by video or social distribution.
- Use the normal Search performance report for queries, clicks, CTR, position, country,
  device, and canonical URL analysis. Pair both reports with analytics conversions.
- Third-party visibility tools and manual prompt tests are directional diagnostics, not
  official ranking data. Label platform, date, locale, prompt, and repeat-run variation.

---

# 7 — THINGS YOU CAN IGNORE (Google's own mythbusting)

Google published an explicit list of tactics that do nothing for Search, including its
generative AI features. Do not implement these, and do not recommend them.

| Tactic | Google's position |
|---|---|
| `llms.txt` and similar AI files | Google Search does not use them. Neither helps nor harms. Fine to maintain for other systems |
| "Chunking" content into small pieces for AI | Not required. Google's systems handle multi-topic pages. There is no ideal page length |
| Rewriting content specifically for AI systems | Not required. The systems understand synonyms and intent |
| Special schema or Markdown versions for AI | Not required. Structured data is not needed for generative AI features — keep it for rich results |
| Chasing inauthentic "mentions" | Not as helpful as claimed |
| "AEO" / "GEO" as a separate discipline | Google: "optimizing for generative AI search is optimizing for the search experience, and thus still SEO" |

## On third-party tools and services (Google's June 2026 page)

Google published a dedicated page on evaluating third-party SEO tools and services. It
names four categories of claim to treat skeptically:

| Claim to distrust | Why |
|---|---|
| Guaranteed rankings, or a promised position | Nobody can guarantee a Google ranking. Google states this directly |
| "Certified by Google" / "Google partner" for SEO | Google does not certify or endorse any SEO service |
| "Offering to generate SEO-optimized content for you" | Named explicitly on the page as a service to evaluate critically |
| "AEO" / "GEO" tools promising AI-search visibility | Named explicitly. Google's position is that this is just SEO |

Google's own words:

> "Third-party tools don't have access to our internal ranking data. They can't guarantee
> performance. Any predictions are their own."

**Questions Google suggests asking before buying a tool or hiring a service:** what
exactly will be changed on the site, what evidence supports the approach, does it conflict
with Google's spam policies, and can the results be verified in Search Console rather than
in the vendor's own dashboard.

**Applied to this pipeline:** a RankMath score, an Ahrefs difficulty figure, or any tool's
content grade is that vendor's metric — not Google's. Optimize for the reader first, treat
tool scores as a secondary sanity check, and never degrade the writing to raise a score.
When reporting to a client, report from Search Console.

---

# 8 — COMPLIANCE CHECKLIST

Run before delivering.

**Spam**
- [ ] Topic sits inside the site's real subject area
- [ ] No substantial intent overlap with an existing page; update/merge/create decision recorded
- [ ] Fan-out queries used to deepen one article, not to spawn several
- [ ] No machine translation published
- [ ] Site-wide content health flagged if the site is full of thin pages

**Reviews / commercial**
- [ ] If the article evaluates anything: "did you use it?" and "any commercial
      relationship?" both asked and answered
- [ ] All incentives, sponsorships, and affiliate links disclosed in the body
- [ ] `rel="sponsored"` specified for affiliate links
- [ ] No `Review`/`AggregateRating` schema applied to the site's own products

**Authorship**
- [ ] Real accountable person or organization — no invented persona or credentials
- [ ] No unsupported expertise claims
- [ ] Any `sameAs` resolves to the correct real profile
- [ ] Byline, author schema, and disclosure identify the same accountable entity

**Disclosure**
- [ ] If AI materially shaped the work or context warrants disclosure, accurate options offered
- [ ] The disclosure describes work that actually happened
- [ ] "Why AI was used" is answered, not just "that it was"

**Images**
- [ ] User asked about their own photos first
- [ ] Provenance preserved; Merchant Center requirements not misapplied as a universal blog rule
- [ ] Metadata-stripping on CMS upload checked
- [ ] Product copy destined for a feed flagged for AI labeling

**Sources**
- [ ] Primary sources cited, not intermediaries
- [ ] Original sources cited even when a necessary source is a competitor
- [ ] No fabricated attributions
- [ ] Every number has provenance
- [ ] Conflicting sources surfaced rather than flattened
