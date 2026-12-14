# Awesome Indie iOS

> Tools, templates, and patterns for shipping iOS apps as a solo indie developer — without subscriptions, third-party SDKs, or telemetry.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

This list focuses on what actually ships products: orchestration, build pipelines, signing, App Store submission, monetization patterns. It deliberately excludes:

- ❌ Analytics SDKs (the indie ethos here is verifiable privacy)
- ❌ Third-party crash reporters (Apple's built-in is sufficient)
- ❌ Subscription-platform tools (we want one-time IAP)
- ❌ "Acquire users with growth hacks" content (no Reddit-spamming guides)

If you ship offline-first iOS utilities with one-time purchases, this list is for you.

## Contents

- [Project + Build](#project--build)
- [Code Signing + Distribution](#code-signing--distribution)
- [App Store Connect Automation](#app-store-connect-automation)
- [Privacy + Compliance](#privacy--compliance)
- [Monetization (One-Time IAP)](#monetization-one-time-iap)
- [Marketing for Solo Devs](#marketing-for-solo-devs)
- [Agent + AI Workflow Tools](#agent--ai-workflow-tools)
- [Open Source Reference Portfolios](#open-source-reference-portfolios)
- [Books + Long-Form Reading](#books--long-form-reading)
- [Communities](#communities)
- [Anti-Recommendations](#anti-recommendations)

## Project + Build

- [XcodeGen](https://github.com/yonaskolb/XcodeGen) - Declarative `project.yml` → `.xcodeproj`. Eliminates merge-conflict pain on shared projects. Required if more than one human (or one human + AI agent) edits the project.
- [Tuist](https://tuist.io/) - Alternative to XcodeGen with a Swift-based DSL. Better for very large projects; XcodeGen is lighter for single-app indie work.
- [SwiftFormat](https://github.com/nicklockwood/SwiftFormat) - Consistent style across an autonomous-agent + human collaboration. Ship-quality formatting without arguing about it.

## Code Signing + Distribution

- [fastlane match](https://docs.fastlane.tools/actions/match/) - Encrypted certs + profiles in a private git repo, shared across multiple apps. Solves the "signing certs are hard" pain for multi-app portfolios.
- [Apple App Store Connect API](https://developer.apple.com/documentation/appstoreconnectapi) - Official; required for any modern automation. Generate an API key (`.p8` file) in ASC and you can drive submissions, fetch sales data, manage TestFlight without a logged-in browser.
- [App Store Connect API rate limits](https://developer.apple.com/documentation/appstoreconnectapi/identifying_rate_limits) - Read the limits before you build polling automation; they're more restrictive than they look.

## App Store Connect Automation

- [CaptionDeck](https://github.com/davghz/captiondeck) - Turn portrait iPhone screenshots and a TSV of headlines into 1320 × 2868 PNGs offline on macOS. Free evaluation, one-time license per app.
- [fastlane deliver](https://docs.fastlane.tools/actions/deliver/) - Push metadata + screenshots + binary to ASC. Use with `fastlane match` for end-to-end automation.
- [fastlane snapshot](https://docs.fastlane.tools/actions/snapshot/) - Auto-capture App Store screenshots from UITests on multiple simulators. Solves the "you need 6.7" + 6.5" + 5.5" screenshots" requirement.
- [fastlane precheck](https://docs.fastlane.tools/actions/precheck/) - Catches some metadata issues before deliver. Doesn't catch all of them — see [autoapp-toolkit](https://github.com/jiejuefuyou/autoapp-toolkit)'s `verify_all.sh` for a more thorough pre-flight.

## Privacy + Compliance

- [Apple Privacy Manifest](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files) - Required since iOS 17.4 for any third-party SDKs. Even if you have none, declare an empty `PrivacyInfo.xcprivacy` to be explicit.
- [Required Reasons APIs](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api) - 4 API categories require declared reasons (UserDefaults, FileTimestamp, DiskSpace, SystemBootTime). Most apps need all 4.
- [`nm` for binary verification](https://man7.org/linux/man-pages/man1/nm.1.html) - `nm -gU YourApp.app/YourApp | grep -iE 'URL|HTTP|Network'` — if no output, your app has no networking symbols. Privacy proof anyone can run on a downloaded App Store app.

## Monetization (One-Time IAP)

- [StoreKit 2](https://developer.apple.com/documentation/storekit) - Modern Swift API, async/await, no callback hell. Use this, not the legacy StoreKit.
- [StoreKit Configuration File](https://developer.apple.com/documentation/xcode/setting_up_storekit_testing_in_xcode) - Local IAP testing without ASC setup. Test the paywall in simulator before any submission.
- [Adapty's "One-Time Purchase Wins" report (2024)](https://adapty.io/) - The data behind why one-time IAP outperforms subscription for utility apps. (You'll have to find the specific report; their site reorganizes.)
- [App Store Pricing Tiers](https://help.apple.com/app-store-connect/#/dev997f9cf7c) - $0.99 / $1.99 / $2.99 / $3.99 etc. The Tier 3 ($2.99) is the sweet spot for utility apps based on conversion data.

## Marketing for Solo Devs

- [r/iOSProgramming Show & Tell](https://www.reddit.com/r/iOSProgramming/) - Where indie iOS apps actually get exposure. Post under "Showcase" flair after the app is on TestFlight or App Store, not before.
- [Hacker News "Show HN" guide](https://news.ycombinator.com/showhn.html) - Read the rules. The post needs to be the App Store URL, not a blog post; the comments need to start within 5 minutes; you can't ask for upvotes.
- [Indie Hackers Milestones](https://www.indiehackers.com/milestones) - Long-form posts about specific shipping events. The audience is real people building products, not lurkers.
- [ASO basics — Apple Developer ASO content](https://developer.apple.com/app-store/product-page-optimization/) - Apple's own guidance is more honest than most third-party ASO blogs.

## Agent + AI Workflow Tools

- [Claude Code](https://claude.com/claude-code) - Anthropic's CLI agent. Best for tasks where you want autonomy (10+ session work) under a clear contract.
- [Cursor](https://www.cursor.com/) - IDE-integrated. Good for tighter human/AI loops where you're driving.
- [autoapp-toolkit](https://github.com/jiejuefuyou/autoapp-toolkit) - The orchestration layer for running a multi-app iOS portfolio with one Claude Code agent. State.yml + decisions.md + verifier scripts. MIT.
- [Aider](https://github.com/paul-gauthier/aider) - Git-aware AI pair programmer. CLI; good for surgical commits.

## Open Source Reference Portfolios

- [autoapp-hello (AutoChoice)](https://github.com/jiejuefuyou/autoapp-hello) - Decision wheel iOS app. SwiftUI + StoreKit 2 + XcodeGen + fastlane match + GitHub Actions. Read the whole repo to see a working multi-stage build.
- [autoapp-altitude-now (AltitudeNow)](https://github.com/jiejuefuyou/autoapp-altitude-now) - CMAltimeter + Swift Charts + UITest-driven screenshots. Reference for sensor-based offline apps.
- [autoapp-days-until (DaysUntil)](https://github.com/jiejuefuyou/autoapp-days-until) - Single-screen list app. Simplest pattern — start here if you're scaffolding your first.
- [autoapp-prompt-vault (PromptVault)](https://github.com/jiejuefuyou/autoapp-prompt-vault) - Search + tag filter + modal editor. Reference for "library-of-X" patterns.

## Books + Long-Form Reading

- ["The Mom Test" by Rob Fitzpatrick](https://www.momtestbook.com/) - How to validate product ideas without leading questions. Required reading before building.
- [Patrick McKenzie's "Salary Negotiation" article](https://www.kalzumeus.com/2012/01/23/salary-negotiation/) - Adjacent topic; same intellectual honesty as the indie dev mindset.
- ["High Output Management" by Andy Grove](https://www.amazon.com/High-Output-Management-Andrew-Grove/dp/0679762884) - Old, still right. Indie dev = solo manager + solo IC; this book covers the management half.

## Communities

- [/r/iOSProgramming](https://www.reddit.com/r/iOSProgramming/) - Active. Critical of low-effort posts; rewards thorough showcases.
- [Indie Hackers](https://www.indiehackers.com/) - Real entrepreneurs sharing real numbers. Less iOS-specific but more business-focused.
- [Hacker News](https://news.ycombinator.com/) - Show HN works for genuine products. Don't post prematurely.
- [iOS Dev Slack](https://ios-developers.io/) - Real-time questions; declining activity but knowledgeable members.

## Anti-Recommendations

Things in iOS indie space that look helpful but cost more than they save:

- ❌ **Subscription-only paywall services** (Superwall, Adapty's paywall builder, etc.) - You're trading $99/mo to spec your paywall in a vendor's UI. Just write SwiftUI.
- ❌ **Mixpanel / Amplitude / any third-party analytics** - You're pasting a tracking SDK into a privacy-claimed app. Either you don't claim privacy or you don't add the SDK; pick.
- ❌ **AI-driven ASO keyword tools costing $50+/mo** - The math: a $50/mo tool needs to drive +$600/year in revenue per app to pay for itself. For most $2.99 utility apps, that's 200 extra purchases per app per year. Most of these tools don't deliver that.
- ❌ **"Generate full apps with AI" platforms** (e.g., Bolt.new style for iOS) - The output isn't ready for ASC submission. The agent / human in the loop is non-optional.

## Contributing

PRs welcome for:
- Tools that meet the criteria (offline-friendly, indie-aligned, no subscription gating)
- Open-source reference apps (we want examples not promotion)
- Anti-recommendations (with concrete reasoning, not just "this sucked")

PRs not welcome for:
- Affiliate links of any kind
- "Top 10 Apps" content marketing posts
- Anything subscription-only that has no free / trial / one-time alternative

## Maintainer

Built by [@jiejuefuyou](https://github.com/jiejuefuyou) — see [autoappnotes.substack.com](https://autoappnotes.substack.com) for the long-form indie dev log.

## License

CC0 1.0 (public domain). Copy, fork, redistribute. No attribution required (but appreciated).
