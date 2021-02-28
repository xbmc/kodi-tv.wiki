## Introduction

Many of the pages on the site are relatively simple static pages (or at least mostly static).  Those files are in `src/pages` and can be edited with any text editor.  These are all `mdx` files, meaning they can use Markdown and JSX for formatting.

## Required Information

To build the page name, each page needs some Metadata.  That is handled with the following lines:

```
import MetadataHeader from "src/components/SiteMetadata"

<MetadataHeader title="About" />
```

Every page should include this at the top.

## General Structure

The pages are stored in the same way the URL for the page is written.  So, for instance, if you are looking at `http://localhost:8000/about` that file is at `src/pages/about/index.mdx`.