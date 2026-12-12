# OPBrowser Wiki

OPBrowser is an experimental Windows 11 browser built around an original web engine
and original ECMAScript engine.

## Start here

- [Browse with tabs, search and bookmarks](https://github.com/Gerbesh/OPBrowser/wiki/Navigation)

- [Current Status (verified metrics and missing features)](https://github.com/Gerbesh/OPBrowser/wiki/Current-Status)
- [Project Overview](https://github.com/Gerbesh/OPBrowser/wiki/Project-Overview)
- [Roadmap](https://github.com/Gerbesh/OPBrowser/wiki/Roadmap)
- [Known Test Divergences (Rec.2020)](https://github.com/Gerbesh/OPBrowser/wiki/Known-Test-Divergences)
- [Code Graph (crate dependencies)](https://github.com/Gerbesh/OPBrowser/wiki/Code-Graph)
- [Code Slicer (source-backed feature paths)](https://github.com/Gerbesh/OPBrowser/wiki/Code-Slicer)
- [Architecture](https://github.com/Gerbesh/OPBrowser/wiki/Architecture)
- [Rendering Pipeline](https://github.com/Gerbesh/OPBrowser/wiki/Rendering-Pipeline)
- [CSS Syntax Foundation](https://github.com/Gerbesh/OPBrowser/wiki/CSS-Syntax-Foundation)
- [CSS Block Box Model](https://github.com/Gerbesh/OPBrowser/wiki/CSS-Box-Model)
- [Stylesheet Loading](https://github.com/Gerbesh/OPBrowser/wiki/Stylesheet-Loading)
- [Document Source Loading](https://github.com/Gerbesh/OPBrowser/wiki/Document-Source-Loading)
- [HTML Text Decoding](https://github.com/Gerbesh/OPBrowser/wiki/HTML-Text-Decoding)
- [Image Loading](https://github.com/Gerbesh/OPBrowser/wiki/Image-Loading)
- [Inline Layout](https://github.com/Gerbesh/OPBrowser/wiki/Inline-Layout)
- [Page Reflow](https://github.com/Gerbesh/OPBrowser/wiki/Page-Reflow)
- [Navigation](https://github.com/Gerbesh/OPBrowser/wiki/Navigation)
- [JavaScript Engine](https://github.com/Gerbesh/OPBrowser/wiki/JavaScript-Engine)
- [Request Filtering](https://github.com/Gerbesh/OPBrowser/wiki/Request-Filtering)
- [Development Workflow](https://github.com/Gerbesh/OPBrowser/wiki/Development-Workflow)
- [Compatibility Strategy](https://github.com/Gerbesh/OPBrowser/wiki/Compatibility-Strategy)

The canonical implementation plan is
[docs/PROJECT_PLAN.md](https://github.com/Gerbesh/OPBrowser/blob/main/docs/PROJECT_PLAN.md).
This `wiki/` directory is the version-controlled source of the
[published OPBrowser GitHub Wiki](https://github.com/Gerbesh/OPBrowser/wiki).
Run `python tools/publish_wiki.py --target target/opbrowser-wiki-publish --write`
against a checkout of the separate Wiki Git repository, then commit and
push that repository. Source links are rewritten for GitHub Wiki during
publication; editing a page on GitHub directly can cause it to drift
from these tracked sources.
