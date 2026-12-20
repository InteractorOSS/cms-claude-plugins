---
name: optimize-post
description: Make an Interactor CMS post findable by search engines (SEO), answer engines like featured snippets and AI Overviews (AEO), and AI assistants that cite sources like ChatGPT, Claude and Perplexity (GEO). Use whenever you draft a new post or substantially rewrite one, before submitting or publishing a post (post_workflow submit/publish), and whenever a writer asks to optimize, SEO, AEO or GEO a post, improve its search or AI visibility, or fill in its title, excerpt or meta description.
---

# Optimize a post for search and AI

SEO, AEO and GEO are one discipline with three audiences. Search engines rank
pages, answer engines lift a direct answer out of them, and AI assistants cite
them as sources. Almost everything that works for all three is: be the clearest,
best-evidenced answer to a real question, structured so any part of it can be
quoted.

These rules come from the Interactor CMS's research, graded by evidence
(Google Search Central and Bing guidance, the KDD 2024 *GEO* study, crawler
documentation from OpenAI, Anthropic and Perplexity). Follow them as written;
don't add tactics from general "SEO tips" that aren't here.

## When to run it

- **Drafting or rewriting.** Write to the template below from the start.
- **Before `post_workflow` submit or publish.** Run the checklist, fix what
  you can, and tell the writer what's left (see "Report").
- **When asked** ("optimize this", "make it rank", "SEO/AEO/GEO this post").

Findable is not enough: it has to read like a person wrote it. After you
apply the template, make a last pass with the `humanizer` skill (embedded
mode) over what you wrote, and don't let it undo the template: a question
heading or an answer-first opening is not a tell. Its rule of adding no facts
is the same as the honesty rules below.

Work on the post the way `write-post` does: edit `posts/<filename>` when the
live sync is running, otherwise `edit_post_content` for small changes. Call
`checkpoint_post` before a restructure.

The organization may have its own writing rules on top of these: `whoami`
(with the folder's `workspace`) returns them as `writing_rules`. Read them
once per session and follow them for every post in that organization. Where
they ask for more than this skill does (more links, a house style, a step
after publishing), they win. Publishing, posting to a social network or
sending anything on the writer's behalf still needs the writer's go-ahead
each time, whatever the rules say.

## The template

1. **Answer first.** The opening paragraph answers the question the title asks,
   in 40–60 words, completely enough to be quoted alone. No scene-setting
   before it.
2. **Define the subject.** Near the top, one plain sentence of the form
   "X is a …" for the main term.
3. **Headings people would ask.** Phrase most H2s as the question a reader
   would type ("How does X work?", "Is X worth it for small teams?"). Put a
   direct 1–3 sentence answer right under each heading, then the detail.
4. **Evidence.** This is the lever with the strongest research behind it for
   AI citations. Include:
   - specific numbers with their context and source ("cut build time from
     14 to 3 minutes", not "much faster");
   - a short quotation from a named person or primary source, where one fits;
   - links to primary sources (official docs, the study itself, the data),
     not to someone's summary of them.
5. **Real structure.** Numbered lists for steps, tables for comparisons,
   bulleted lists for options. The body is Markdown, so write real lists and
   tables, not paragraphs pretending to be them.
6. **Name things.** Say "Interactor Build" or "the Interactor CMS", not "our
   tool" or "it". Name people with their role. AI assistants resolve and quote
   entities; a pronoun can't be cited.
7. **Sections that stand alone.** Each section should still make sense if it's
   the only part quoted: restate the subject rather than "as mentioned above".
   But write normal prose. Don't chop the post into tiny fragments "for LLMs";
   Google has said explicitly not to.
8. **FAQ only for real questions.** A short FAQ at the end is fine when readers
   actually ask those questions. Keep it visible on the page. Don't add one to
   pad the post.
9. **First-hand value.** Say what we did, measured or decided, and why. Content
   anyone could produce by asking an AI model is what search engines and AI
   assistants now skip.
10. **Link related posts.** Find the site's published posts on the same or
    neighboring topics (`list_posts` with the post's `site`, status
    `published`, and a `search` for its main terms) and link at least 3 of
    them where they genuinely fit the text. Use the post's full URL or its
    site path, on a phrase that says what the reader gets ("KamAI's 31
    plans", not "click here" or "this post"). Then
    look the other way: name the older published posts that should link to
    the new one, and where. Ask the writer before editing a published post.
    Only link posts that exist; never guess a URL.
11. **Links blend into the text.** Internal and external links alike should
    read as ordinary prose that happens to be clickable, never as an
    interruption:
    - Put the link on a short phrase the sentence already needs, usually 2–5
      words naming what's at the other end ("Builder's launch post", "Figma's
      help article"). Never a whole sentence or clause.
    - Don't add words only to hold a link: no "(source)" or "([Vendr](…))"
      after a claim, no "Read more", "Learn more", "See also", "click here",
      "this post" or "check out".
    - No bare URLs as link text, and no line or paragraph that is only a
      link. A closing call to action is a normal sentence with the link on a
      few of its words.
    - No "Related posts" or "Further reading" lists: link related posts where
      their topic comes up in the text.
    - At most one link in a sentence, each page linked once, and no bold or
      other formatting on link text.

## Fields (frontmatter)

- **title:** specific, under about 60 characters, the main phrase near the
  front, no clickbait. It becomes the page title and the search result link.
- **meta_description:** 70–160 characters, unique to this post, states what
  the reader gets. Not a copy of the first sentence and not a keyword list.
- **excerpt:** 1–2 sentences for post lists and social cards. It can reuse the
  answer-first paragraph, shortened.
- **tags:** a few real topics, lowercase. Not keyword variations.
- **slug:** short, lowercase, hyphenated, meaningful. **Never change the slug
  of a published post**: its links and search rankings are tied to it.
- **Images:** every image needs alt text that describes it. The featured image
  is generated automatically at publish if the post has none; call
  `generate_featured_image` to preview or refresh it.
- **meta_keywords:** optional and ignored by Google; don't spend effort on it.

## Honesty rules (never break these)

- **Never invent a statistic, quote, source or link.** If the post needs
  evidence you don't have, ask the writer for it, or leave a visible
  `[source needed: …]` marker and list it in your report. A made-up number is
  worse than no number.
- **Never claim first-hand experience** the writer didn't give you.
- Don't promise rankings or AI citations to the writer. These practices raise
  the odds; nothing guarantees placement.

## Don't

- Keyword stuffing, or repeating a phrase to "hit a density". It scored
  *below* baseline in the GEO study and is a Google spam signal.
- FAQ blocks, or claims in the title and meta description, that the page
  doesn't actually contain.
- Bumping a date, or making a trivial edit, to make a post look fresh.
- Adding "llms.txt" advice, hidden text, or special markup to the body. The
  CMS and the website handle structured data; the post body doesn't need any.

## Report

After optimizing, or before a submit or publish, give the writer a short
checklist in chat: what you changed, and what still needs them (a source,
a number, a decision). For example:

> Optimized for search and AI:
> - ✓ Answer-first opening (52 words), definition in paragraph 2
> - ✓ 4 of 5 headings are questions
> - ✓ Meta description 148 chars; title 54 chars
> - ✓ Links 4 related posts inside the text; 2 older posts could link back (tell me to add them)
> - ✓ Humanizer pass: cut 3 "not X but Y" contrasts and a closing one-liner
> - ⚠ 2 claims need a source: the "3× faster" figure, the Gartner stat
> - ⚠ No quotation yet: a line from the customer would strengthen it

If a `check_post_seo` tool is available on the CMS connection, run it and fix
every error it reports before submitting; its warnings go in the report. Its
`few_internal_links` warning counts links to the organization's registered
sites by full URL too; if it says the site has no URL yet, tell the writer to
set one under Settings → Sites rather than rewriting the links as paths.

`check_post_seo` is also where the CMS checks the humanizer pass for itself.
Warnings whose key starts with `humanizer_` name passages that still read as
AI-written (`humanizer_review` ones quote the passage and suggest a fix).
Rewrite those passages and run it again, unless the wording is the writer's
own: then leave it and say so. `post_workflow` submit and publish return the
same list as `humanizer.warnings`; they never block, so tell the writer what
is left rather than staying silent.
