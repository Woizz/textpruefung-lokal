# Textprüfung Lokal

Textprüfung Lokal checks writing on your computer and creates PDF proofing reports with colour-coded findings. It uses the free LanguageTool engine and works without a LanguageTool account.

## Download and setup

Download the installer for your system below. See [GitHub Releases](https://github.com/Woizz/textpruefung-lokal/releases) for checksums and release notes.

| System | Download | Open the app |
| --- | --- | --- |
| Windows x64 | [Download Windows setup (.exe)](https://github.com/Woizz/textpruefung-lokal/releases/download/v1.1.0/Textpruefung-Lokal-1.1.0-Windows-x64-Setup.exe) | Run the installer, then open **Textprüfung Lokal** from the Start menu. The app uses .NET Framework 4.8 and Microsoft Edge WebView2. |
| macOS 12 or newer on Apple silicon | [Download macOS app (.zip)](https://github.com/Woizz/textpruefung-lokal/releases/download/v1.1.0/Textpruefung-Lokal-1.1.0-macOS-arm64.zip) | Extract the ZIP and open **Textprüfung Lokal.app**. |

The app interface is in German. On the first launch, select **Jetzt einrichten** (Set up now). You need an internet connection and about 2 GB of free disk space. The app downloads Java 21 and the free LanguageTool engine from their providers. You can then check texts offline.

Version 1.1.0 is a pre-release. The Windows installer is unsigned. The macOS app is ad-hoc signed and has no Apple notarisation. macOS may prevent the downloaded app from opening. [Apple guidance on Gatekeeper](https://support.apple.com/en-us/102445)

## Check your writing

- Enter text directly or import PDF, DOCX, ODT, TXT and Markdown files. PDFs need a text layer.
- Choose German (Switzerland, Germany or Austria), French (Switzerland or France), Italian or English (UK or US) for each text.
- Check one text or process several in a batch. Select which findings to include and export individual or combined PDF reports.

Text and results stay in the app during the session. Exported reports are saved at the location you choose. Please use a fictional sample when reporting a bug.

## Source and licences

[Download the full source archive](https://github.com/Woizz/textpruefung-lokal/releases/download/v1.1.0/Textpruefung-Lokal-1.1.0-Source.zip) for the complete Windows and macOS sources.

[Build instructions](BUILD.md) · [MIT licence](LICENSE) · [Third-party licences and sources](Drittanbieter.md)

Textprüfung Lokal is an independent project that uses the free LanguageTool engine.
