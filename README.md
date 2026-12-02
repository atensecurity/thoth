# thoth

Thoth MCP governance runtime + headless control-plane CLI.
Governs MCP tool calls through the Moses enforcement pipeline and supports
GitOps-first tenant bootstrap via `thothctl`.

## Install

The latest release ships `thoth` and `thothctl` for macOS (Apple Silicon and
Intel) and Linux (x86_64 and arm64). Release notes and every asset are on the
[releases page](https://github.com/atensecurity/thoth/releases).

**macOS (Homebrew)**

```bash
brew tap atensecurity/tap
brew install thoth
thoth --version
thothctl --version
```

**macOS (Notarized PKG)**

```bash
curl -LO https://github.com/atensecurity/thoth/releases/latest/download/thoth-macos-universal.pkg
sudo installer -pkg thoth-macos-universal.pkg -target /
/usr/local/bin/thoth --version
/usr/local/bin/thothctl --version
```

**macOS package verification (recommended)**

```bash
pkgutil --check-signature thoth-macos-universal.pkg
spctl --assess --type install --verbose=4 thoth-macos-universal.pkg
xcrun stapler validate thoth-macos-universal.pkg
```

**Linux**

```bash
curl -fsSL https://install.atensecurity.com/thoth | sh
```

**Windows**
Windows builds are published separately from the macOS and Linux release.
See the [releases page](https://github.com/atensecurity/thoth/releases).

## Enterprise deployment notes

- macOS release artifacts ship as universal binaries for `thoth` and `thothctl`.
- Use publisher/trust-based rules in Santa/Jamf/Intune where possible. Keep SHA256
  allowlisting as a fallback control for emergency pinning.

## Documentation

https://docs.atensecurity.com

## Quick verify

```bash
thoth --version
thothctl --version
thoth doctor
```

## Read The Manuals After Install

After installing a new release, read manuals directly in terminal:

```bash
thoth manual
thothctl manual
```

Add these manual outputs to your internal runbooks before rollout.

## Support

support@atensecurity.com

