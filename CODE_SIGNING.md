# Code signing policy

The Windows release is built from the public source and workflow in this repository. The build tests the installed app, its shortcuts, normal shutdown, upgrades and uninstallation. The release checksum identifies the executable published on the Flixify download page.

Flixify is preparing to use SignPath.io for code signing with a certificate from SignPath Foundation. The published Windows test installer is unsigned. The build workflow uses a temporary signing certificate on its Windows runner to verify the signature and installation checks.

Repository maintainers are responsible for reviewing source and build changes. Approved release maintainers will review the exact build artifact before requesting a signature. The signed release must pass publisher, timestamp and SHA-256 verification before distribution.

The installer displays the [Windows privacy policy](PRIVACY.md) and an optional usage measurement setting. See [Third-party runtime notices](licenses/THIRD-PARTY-NOTICES.md) for the libraries included with the installer.
