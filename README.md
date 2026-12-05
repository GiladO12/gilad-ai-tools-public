# Gilad AI Tools — public site

Static website served with GitHub Pages at `https://gilado12.github.io/gilad-ai-tools-public/`.

This repository contains **only public-facing material**: a home page, per-tool pages, privacy policies and support information. It contains no extension source code, credentials, reports or personal data.

## Structure

```
index.html                  Home page, lists the tools
privacy/index.html          Index of all privacy policies
support/index.html          How to get help
<tool>/index.html           One overview page per tool
<tool>/privacy/index.html   One privacy policy per tool
assets/site.css             Shared styles
404.html                    Not-found page
.nojekyll                   Serve files as-is (no Jekyll build)
```

Current tools: `gotabs/`.

## Adding another extension

1. Copy `gotabs/` to `<new-tool>/` and edit the overview and `privacy/index.html` for that tool.
2. Add the tool to the home page and to `privacy/index.html`.
3. Use relative links so the site works under the `/gilad-ai-tools-public/` path.
4. Review the policy against the tool's actual behavior before publishing.

## Support

Open a public issue in this repository. Do not post private Gmail addresses, saved searches or exports.
