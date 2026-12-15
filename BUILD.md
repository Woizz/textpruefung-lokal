# Build from source

Download and extract `Textpruefung-Lokal-1.1.0-Source.zip` from [GitHub Releases](https://github.com/Woizz/textpruefung-lokal/releases). Run the commands below from the extracted source folder.

## macOS on Apple silicon

You need Xcode with its command-line tools configured and Python 3.11 or newer. Use an output folder that does not already contain an app with the same name.

```sh
python3 arbeit/desktop/build-public.py --dest build/macos
ditto -c -k --keepParent 'build/macos/Textprüfung Lokal.app' Textpruefung-Lokal-1.1.0-macOS-arm64.zip
```

The build is ad-hoc signed by default. To sign with a Developer ID certificate, use the `--developer-id` option. Apple notarisation is a separate step. [Apple guidance on signing and notarisation](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)

## Windows x64

You need Windows x64, .NET Framework 4.8, Windows PowerShell 5.1 and Python 3.11 or newer. Download these original NuGet packages.

- [Microsoft.Web.WebView2 1.0.4022.49](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.4022.49)
- [WiX 3.14.1](https://www.nuget.org/packages/WiX/3.14.1)

Save both `.nupkg` files in the current directory. The preparation script verifies the SHA-256 checksums and creates a build folder.

```powershell
py -3 arbeit/desktop/windows-public/prepare.py build/windows --webview2 microsoft.web.webview2.1.0.4022.49.nupkg --wix wix.3.14.1.nupkg
./build/windows/Build.ps1
```

The installer and `SHA256-Windows.txt` are written to `build/windows`. The app requires the Microsoft Edge WebView2 Runtime. [Microsoft WebView2 distribution guidance](https://learn.microsoft.com/microsoft-edge/webview2/concepts/distribution)
