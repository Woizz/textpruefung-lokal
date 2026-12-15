# Third-party components

The full source archive linked from [GitHub Releases](https://github.com/Woizz/textpruefung-lokal/releases) includes the licence files at the paths below. `Third-Party-Licenses.zip` includes the notices for the release.

| Component | Licence and source |
| --- | --- |
| PDF.js and its embedded worker | Apache-2.0. [PDF.js 5.6.205](https://github.com/mozilla/pdf.js/releases/tag/v5.6.205), [licence](https://github.com/mozilla/pdf.js/blob/v5.6.205/LICENSE). The source archive includes `arbeit/vendor/LICENSE-pdfjs`. |
| JSZip | MIT. [JSZip 3.10.1](https://github.com/Stuk/jszip/tree/v3.10.1), [licence](https://github.com/Stuk/jszip/blob/v3.10.1/LICENSE.markdown). The source archive includes `arbeit/vendor/LICENSE-jszip`. |
| CMaps and standard fonts | Licence files are provided in `arbeit/vendor/cmaps` and `arbeit/vendor/standard_fonts`. |
| WebView2 SDK components in the Windows installer | [Microsoft.Web.WebView2 1.0.4022.49](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.4022.49). See `licenses/WebView2-LICENSE.txt` and `licenses/WebView2-NOTICE.txt`. |
| WiX Burn in the Windows installer | MS-RL. [Complete WiX source for tag wix3141rtm](https://github.com/wixtoolset/wix3/archive/refs/tags/wix3141rtm.zip). See `licenses/WiX-MS-RL.txt`. |

PDF.js is adapted and embedded at build time for local PDF import. On first launch, the app downloads [Amazon Corretto 21](https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/downloads-list.html) and the [free LanguageTool engine](https://dev.languagetool.org/http-server) directly from their providers. Both components retain the licence files supplied in their original archives.
