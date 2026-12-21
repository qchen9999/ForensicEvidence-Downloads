# Forensic Evidence Viewer downloads

Prebuilt Desktop and MCP releases of **Forensic Evidence Viewer** by BBSoft LLC.

Visit the [product page](https://bbsoftllc.com/forensic-evidence/) or open the [0.4.0 release](https://github.com/qchen9999/ForensicEvidence-Downloads/releases/tag/v0.4.0) for downloads and release notes.

## Version 0.4.0

Investigate activity across a case with the case-wide timeline. Review local AI conversations and supported exports offline, link findings to evidence, and export a PDF report.

**Upgrading an older case?** Version 0.3.17 cannot reopen a case saved in format 4. Back up the entire case folder with the viewer closed. Choose **Save a copy** when prompted if you still need the original in an earlier version. Scanning or indexing can trigger this prompt.

| Platform | Requirements | Packages |
| --- | --- | --- |
| Windows x64 | 64-bit Intel or AMD | Signed desktop MSI and portable Desktop and MCP ZIPs |
| Linux x64 | glibc 2.35 or later, Ubuntu 22.04 baseline | Desktop and MCP TAR.GZ archives |
| macOS Apple Silicon | macOS 14 or later, ARM64 | Desktop and MCP TAR.GZ app bundles |

On Windows, use the MSI installer or extract the complete portable ZIP. **BBSOFT LLC** signs the installer and selected first-party executables and libraries. Dokany 2.x is a separate prerequisite for Windows read-only mounting.

On Linux and macOS, extract the entire archive and follow its README. The macOS builds use ad hoc signatures and have no Apple Developer ID signature or notarization. **macOS endpoint logical-file collection remains experimental**, with known limits on opening sources and maintaining containment throughout collection. Synthetic release checks do not establish privileged service or device lifecycle behavior or separate-host physical acquisition.

Optional AI search, OCR and picture categorization require separately supplied runtimes, model weights or configuration. AI drafting sends selected findings and records to your configured Ollama server. Linux memory acquisition requires explicit package permission, root privileges and a compatible kernel. Volatility 3, exact-build kernel symbols, Python and NSRL databases remain separate optional installations.

Compare each download with its SHA-256 sidecar or [SHA256SUMS.txt](https://github.com/qchen9999/ForensicEvidence-Downloads/releases/download/v0.4.0/SHA256SUMS.txt). Verify publisher signatures separately.

## Third-party components

Binary packages retain third-party license notices. The [0.4.0 dependency-source release](https://github.com/qchen9999/ForensicEvidence-Downloads/releases/tag/dependencies-v0.4.0) supplies corresponding native dependency sources, license texts, provenance and reader rebuild materials. The components retain their respective licenses and applicable replacement rights. The companion manifest documents a historical APFS validation-test substitution.

GitHub's automatic source archives contain only the release information from this downloads repository. For product support, contact [support@bbsoftllc.com](mailto:support@bbsoftllc.com).
