# iOS In-App Browser & WKWebView Privacy Audit (2026–2027)

An engineering reference catalog documenting how popular social apps open external links inside embedded `WKWebView` / in-app browsers on iOS 26–27, common URL click-identifier parameters, and how native WebKit `SFContentBlockerManager` rules compare against local loopback DNS blockers.

## Summary Matrix

| App / Context | Embedded View | Common URL Click IDs | Telemetry Considerations | Recommended Native Mitigation |
|---|---|---|---|---|
| Instagram (iOS) | `WKWebView` (`Instagram` UA token) | `igshid`, `fbclid` | In-app JS context & referral tracking pixels | Safari open + WebKit Web/In-App Tracker toggles |
| TikTok (iOS) | `WKWebView` (`Bytedance`/`TikTok` UA) | `ttclid`, `utm_*` | Embedded link telemetry & third-party ad pixels | Open in Safari + Advanced Tracking Protection |
| Facebook (iOS) | `WKWebView` (`FBAN`/`FBAV` UA) | `fbclid`, `hrc` | Cross-site pixels & referral attribution tags | Granular WebKit Content Blocker lists |
| X / Twitter (iOS) | `SFSafariViewController` / WebView | `twclid`, `s`, `t` | Link wrapper redirects + analytics beacons | Link Tracking Protection + WebKit rules |
| Generic Public Wi-Fi | System apps outside Safari | N/A (L3/DNS exposure) | Unencrypted DNS / plaintext SNI on open LANs | Kernel AES-256 IKEv2 VPN alongside Safari rules |

## Files

- `data/ios27_webview_trackers.json` — Structured reference entries for programmatic auditing.
- `data/ios27_webview_trackers.csv` — Tabular version for spreadsheet review.

## Why Separate IKEv2 VPN + WebKit Content Blockers?

iOS provides **one standard VPN slot**. Local loopback DNS adblockers occupy that slot without encrypting public Wi-Fi traffic, disconnecting real VPNs. Pairing Apple's kernel **IKEv2/IPsec** (`NEVPNProtocolIKEv2`) with sandboxed **WebKit Content Blockers** (`SFContentBlockerManager`) runs full-app encryption and granular Safari filtering simultaneously without conflicts.

## Related Browser Diagnostic & iOS Tools

- **Client-Side In-App Browser & Fingerprint Analyzer:** [maxsafetyvpn.com/tools/in-app-browser-tracker-fingerprint/](https://maxsafetyvpn.com/tools/in-app-browser-tracker-fingerprint/)
- **Live DNS & Encrypted SNI (ECH) Audit:** [maxsafetyvpn.com/tools/dns-sni-encryption-check/](https://maxsafetyvpn.com/tools/dns-sni-encryption-check/)
- **iOS Utility:** MaxSafety VPN & AdsBlocker — 1-tap zero-login AES-256 IKEv2 VPN paired with 4 independent WebKit Safari toggles (Ads, Web Trackers, In-App Trackers, Adult Sites).

## License

MIT
