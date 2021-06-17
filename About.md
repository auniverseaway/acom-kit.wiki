

## Introduction
This project aims to answer the question, "What does adobe.com v4 look like?" You might be asking what 1, 2, and 3 versions were. Here they are:

1. V1 was the original adobe.com on CQ. This was started pre-Day acquisition. Built by an external vendor and maintained by the original internal adobe.com team.
2. V2 was "Beagle" a complete reset to marry AEM 6.0, HTL, a static style guide, and lessons learned from the component bloat of V1.
3. V3 was "Dexter" another reset to use more modern AEM technologies - Core Components, Touch UI, editable templates, etc. It was also the first platform designed to support many different "consumers". It might be most famous for giving authors the power to make any design necessary without engineering involvement.

## Landscape changes

At the time of writing, we're four years into the beginning of the Dexter-era (which is about the same time between Beagle > Dexter). Many developments have happened since. Both internal and external to Adobe:

1. Lighthouse and visitor performance became a much more prominent focus.
2. The Dexter authoring paradigm proved to be successful, but overly complicated for anyone not trained.
3. Tooling for serverless technologies have dramatically improved. AEM is no longer our only attack vector to solve a problem.

## Moving forward

This repo is a Helix Pages project. Helix Pages is a new CMS built from the ground up to leverage serverless technologies and reduce all friction for creating content. It requires almost no author or developer training and prioritizes simplicity and obviousness over tooling and libraries.

Helix Pages are built using Google Docs or Microsoft Word. To add context around content, a metaphor of "blocks" has been created to help shape content. Blocks are simply tables in your document with a header to define what block should be used to view. "Marquee" "Z Pattern" "Aside" "Carousel" would all be examples of blocks.

### A developer perspective
What makes blocks different from traditional AEM components is that they are much lighter in code and in concept. A typical AEM component would require Java for back-end logic, XML for the authoring UI, HTL for the static view, CSS for styling, and JS for any interactivity.

With blocks, the HTML is provided by Helix and rendered based on the table in a doc. A developer only needs to be concerned with styling (CSS) and interactivity (JS). This lightness allows us to be less precious about block counts (formerly component bloat). This is especially true with dynamic block loading based on the content of the page.

### An author perspective
With a pendulum swing back to engineering being responsible for views and interactivity, we have opened up authoring to more people. You no longer need to be trained in the ways of AEM and Dexter to be able to create a page. This opens up the possibility of adobe.com being able to support many more business units than ever before.

## Project Principles
1. Start with content first. Never code and work backwards to content.
2. Keep the content simple and obvious. Don't over think too many table cells.
3. Content structure should be flat. Think in terms of big blocks (Marquee, Z-Pattern, Media Block, etc.). Don't get ultra modular like Dexter.
4. Don't immediately jump to blocks to solve a particular problem. You can have content outside of blocks.
5. Speed is king. If it's not fast, don't do it.
6. Avoid chaining modules. Almost everything should be scripts.js -> module.js
7. Use JS to create more contextual class names instead of something like, `div > p:first-child > a` being in your CSS, it should just be, `cta`.
8. Content that will most likely load above the fold should be either put in the main styles.css or should be pre-loaded.
9. Content that will be on every page (columns, typography) should be put in the main styles.css.
10. Speed, simplicity, and lightness are preferred over libraries, dependencies, utilities, and tooling.
11. Ever green browsers are preferred, but don't go out of your way to break IE11 (choosing grid instead of flexbox for no good reason).
