# Nexro TV

<p align="center">
  <a href="https://shiva-technologies-group.vercel.app/"><img src="https://img.shields.io/badge/Explore%20STG-Official%20Website-C9A96E?style=for-the-badge&labelColor=111111" alt="Explore Shiva Technologies Group" /></a>
</p>

Separate deliverables in this repository:

- `website/`: static Nexro Remote AI website, deployed using GitHub Pages.
- `android/`: Android TV launcher source. GitHub Actions builds a debug APK artifact.

The launcher shows only apps actually installed on the TV; it does not fabricate movie, TV-show, library or recommendation rows. Real control depends on Android TV capabilities and permissions. Standard Android apps cannot universally power off a TV.

## Website
Enable GitHub Pages with the GitHub Actions source in Settings → Pages. The `website/` folder is deployed by `.github/workflows/pages.yml`.

## Android APK
Open Actions → Build Nexro TV Launcher APK → Run workflow. Download the APK artifact from the completed run. This is a debug APK, not a release-signed Play Store package.

## Pairing
The website and launcher use a PIN-paired local bridge on port 8765. Both devices should be on the same Wi-Fi. HTTPS GitHub Pages to an HTTP LAN bridge can be blocked by browser security; use a browser that permits local-network access or a secure local bridge.

---

## Ownership and credits

- **Project owner / creator:** Shiva Putti
- **GitHub:** [@puttishiva147](https://github.com/puttishiva147)
- **Repository:** [puttishiva147/NexroTV-](https://github.com/puttishiva147/NexroTV-)
- **Documentation reviewed:** 15 November 2026

Repository creation time and latest source update are maintained by GitHub repository metadata and commit history. The documentation review date above is not a substitute for either timestamp. Third-party libraries, APIs, trademarks and platform components retain their respective owners' rights and licence terms.

---

<div align="center">
  <img src="STG-logo.svg" alt="Shiva Technologies Group (STG) official wordmark" width="240" />
  <p><strong>Developed &amp; Maintained by Shiva Technologies Group (STG)</strong></p>
  <p>This project is part of the STG product portfolio. Its product identity, technical scope, licence, and third-party attributions remain as documented above.</p>
</div>


## Repository standards
[Contributing guidelines](CONTRIBUTING.md) · [Security policy](SECURITY.md)
