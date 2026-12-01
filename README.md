# hardenedfox

A curated, opinionated `user.js` configuration for hardening Firefox. Focuses on mitigating fingerprinting, restricting telemetry, and enforcing strict privacy defaults over browser convenience or marketing claims.

> [!NOTE]
> This project is inspired by the research and structure of the [Arkenfox project](https://github.com/arkenfox/user.js). The syntax-checking parrot markers are retained as a nod to their foundational work, but this file is independently maintained and curated to align with specific operational security and privacy requirements.

### Target Configuration
- **Compatibility**: Firefox 161.0+
- **Focus**: Anti-fingerprinting, telemetry suppression, strict Enhanced Tracking Protection (ETP), and disk avoidance.
- **DNS**: Browser-level DNS-over-HTTPS (DoH) enforced via Quad9 (malware/threat blocking). *Can be disabled if using system/network-level DNS (e.g., Pi-hole, router DoH).*

---

## Key Features

- **Telemetry & Data Collection**: Comprehensive disabling of Mozilla telemetry, crash reporting, normative studies, and background data submission.
- **Anti-Fingerprinting**: `privacy.resistFingerprinting` (RFP) enabled by default, alongside strict window sizing constraints and WebGL/WebGPU disabling.
- **Network Hardening**: Speculative connections, DNS prefetching, and implicit outbound requests are blocked to prevent metadata leakage.
- **Enhanced Tracking Protection**: Set to the "Strict" category with bounce tracking protection enabled.
- **AI & Smart Features**: Explicitly disables emerging browser AI features (e.g., `browser.ml.enable`, `browser.smartwindow`) to prevent unsanctioned local data processing.
- **Shutdown Sanitization**: Configured to clear history, cache, and form data on shutdown while preserving necessary session continuity where appropriate.

---

## Installation

1. **Locate your Firefox profile directory**:
   - Open Firefox and navigate to `about:support`.
   - Find the "Profile Folder" (or "Profile Directory") row and click "Open Folder" (or "Show in Finder" on macOS).

2. **Download the configuration**:
   - Download the raw [`user.js`](https://raw.githubusercontent.com/znthlab/hardenedfox/main/user.js) file from this repository.

3. **Apply the configuration**:
   - Place the downloaded `user.js` file directly into your Firefox profile folder.
   - If an existing `user.js` is present, back it up before replacing it.

4. **Restart Firefox**:
   - Close all Firefox instances completely and restart the browser. The preferences will be applied automatically on startup.

---

## Important Trade-offs & Warnings

> [!WARNING]
> **Reduced Convenience**: This configuration prioritizes security and privacy over out-of-the-box web compatibility. 
> - **WebGL/WebGPU**: Disabled by default (Section 5500). This may break interactive web applications, 3D rendering, or certain video playback services.
> - **Resist Fingerprinting (RFP)**: Enabling RFP (Section 4500) forces your timezone to UTC and may alter how certain fonts or canvas elements render, which can break some web applications.
> - **Form Autofill**: Disabled to prevent local data leakage. You may need to rely on external, encrypted password managers.

If a specific feature is required for your workflow, review the corresponding section in the `user.js` file and comment out the relevant `user_pref` lines.

---

## Maintenance & Updates

Firefox frequently introduces new features, UI changes, and telemetry vectors. This repository is actively updated to address these shifts and maintain strict privacy defaults.

To update your configuration:
1. Download the latest `user.js` from this repository.
2. Replace the existing file in your Firefox profile folder.
3. Restart Firefox.

> [!TIP]
> Avoid making direct edits to this `user.js` file. If you require persistent custom overrides, create a separate `user-overrides.js` file in the same directory and merge it using a script, or maintain your own fork of the repository.

---

## License

MIT License. See the [LICENSE](LICENSE) file for details.