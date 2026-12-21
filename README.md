# Root Cause Analysis

When facing production incidents we usually need quick mitigation to put out the fire and there is no time to deeply look at the underlying causes, treating symptoms and not the problem.

The goal of an RCA process is to discover the real cause behind the incident to fully understand how to solve it, prevent it in the future and have a record of successful strategies in order to share knowledge and repeat things that worked.

_Incidents could be defined as events that cause disruption to or a reduction in the quality of a production service or product feature which requires an emergency response._

In addition to discovering the root cause, we should strive to provide context and information that will result in an action or a decision: good analysis is actionable analysis.

The content on this repository should be shared once the incidents are mitigated or resolved so that potential vulnerabilities are not exposed.

In order to perform an Incident Analysis, you can choose the tool that better fits the situation, some common examples are: [5 Whys](https://en.wikipedia.org/wiki/Five_whys), [Fishbone Diagram](https://en.wikipedia.org/wiki/Ishikawa_diagram) (many potential causes, cause & effect) or [Change Impact Analysis](https://en.wikipedia.org/wiki/Change_impact_analysis)

Incidents Severity is categorized on the following levels:

- **SEV-1**: Critical issues impacting more than 50% of our users (a.k.a “Oh Fuck!”). The incident degrades the experience to a point in which the user decides to drop Decentraland Platform. Requires immediate resolution
- **SEV-2**: Critical system issue actively impacting a limited number of users. The users can still interact in Decentraland word but they get frustrated by the inability to live a full experience. Requires immediate resolution
- **SEV-3**: Stability or minor user impacting issue that requires immediate attention from the service owner, otherwise it might become a SEV-2 incident. Very restricted incident that is internally visible and should be mitigated as soon as possible; without extended user awareness and impacting non-critical flows
- **SEV-4**: Minor issue requiring action but not affecting the ability to use the platform
- **SEV-5**: Cosmetic issues or bugs not affecting the users’ ability to use the platform, but it's relevant to give awareness to the other teams

To add new incidents use the date of the event as the Id with the following format `YYYY-MM-DD`. If there is more than one event on the same date you may need to use a suffix as part of the file name.

---

## Incidents Index

- [2026-07-07](incidents/2026-07-07.md) Remote users disappear when teleporting back to Genesis Plaza from a World
- [2026-06-18](incidents/2026-06-18.md) Mass service request failures ("Premature close") after Node.js security patch hardened keep-alive socket pooling
- [2026-05-04](incidents/2026-05-04.md) Intermittent Crashing in Genesis Plaza (Part #2)
- [2026-04-17](incidents/2026-04-17.md) Intermittent Crashing in Genesis Plaza (Mitigation)
- [2026-03-17](incidents/2026-03-17.md) Users unable to login with Crypto wallets / Magic options
- [2026-03-11](incidents/2026-03-11.md) Profile dapp wallet connection broken due to thirdweb dependency mismatch
- [2026-03-04](incidents/2026-03-04.md) Avatar creation flow hung and login failures due to corrupt identity
- [2025-11-18](incidents/2025-11-18.md) Cloudflare Global Network experiencing issues
- [2025-11-15](incidents/2025-11-15.md) Genesis Plaza appearing in Worlds
- [2023-10-03](incidents/2023-10-03.md) Marketplace search not working
- [2023-08-30](incidents/2023-08-30.md) Users are not able access authenticated services
- [2023-08-24](incidents/2023-08-24.md) Users are not able to join Decentraland
- [2023-08-17](incidents/2023-08-17.md) Mic remains open when releasing the T key
- [2023-05-23](incidents/2023-05-23.md) Cannot log in to Goerli network
- [2023-05-16](incidents/2023-05-16.md) Places API is inaccessible
- [2023-05-08](incidents/2023-05-08.md) Some users are not loading
- [2023-04-13](incidents/2023-04-13.md) Users are not visible in any realm other than Heimdallr
- [2023-03-28](incidents/2023-03-28.md) User connections constantly reconnected to the same realm
- [2023-03-23](incidents/2023-03-23.md) Chats showing out of order
- [2023-03-22](incidents/2023-03-22.md) NFT names not displaying as alias
- [2023-03-09-2](incidents/2023-03-09-2.md) Ghost mode in builder
- [2023-03-09](incidents/2023-03-09.md) Decentraland Homepage is down
- [2023-02-27](incidents/2023-02-27.md) Get Friends, Private Chat and Friends Requests not working
- [2023-02-14](incidents/2023-02-14.md) Reference client cannot be launched
- [2023-02-06](incidents/2023-02-06.md) Social Service Migration
- [2023-02-02-2](incidents/2023-02-02-2.md) Transak widget not working
- [2023-02-02](incidents/2023-02-02.md) The teleport get freezed for all users using DEBUG_MODE
- [2023-02-01](incidents/2023-02-01.md) Loading an avatar with Thunder Earrings is crashing the client
- [2023-01-12-2](incidents/2023-01-12-2.md) Users unable to login to DG realm
- [2023-01-12](incidents/2023-01-12.md) Some users are not able to list or make friend requests
- [2023-01-11](incidents/2023-01-11.md) Users with many wearables are being shown an empty list
- [2023-01-09](incidents/2023-01-09.md) Users unable to obtain their correct profiles
- [2023-01-05](incidents/2023-01-05.md) Desktop launcher doesn't launch correct version
- [2022-12-27](incidents/2022-12-27.md) SDK Preview doesn't work
- [2022-12-09](incidents/2022-12-09.md) Wrong online users metric on the status page
- [2022-12-07-3](incidents/2022-12-07-3.md) Some users do not see the execution of Custom Emotes
- [2022-12-07-2](incidents/2022-12-07-2.md) Higher than normal crashes on desktop platforms (windows)
- [2022-12-07](incidents/2022-12-07.md) Some Realms show partial info of others
- [2022-12-05-03](incidents/2022-12-05-03.md) Events API inaccessible
- [2022-12-05-02](incidents/2022-12-05-02.md) Crash when opening backpack
- [2022-12-05](incidents/2022-12-05-01.md) Chat & Friends service unavailable
- [2022-11-28](incidents/2022-11-28.md) Scenes MessageBus not working in production
- [2022-11-17](incidents/2022-11-17.md) Changes in user profile not updating in peer perspective
- [2022-11-15](incidents/2022-11-15.md) NFTs with animated gif thumbnails have stopped showing thumbnails
- [2022-11-13](incidents/2022-11-13.md) Users joined to the #mvmf channel noticing huge lags
- [2022-11-04](incidents/2022-11-04.md) 3d models from other scenes appearing on other scense
- [2022-10-27](incidents/2022-10-27.md) Marketplace failed to display NFTs
- [2022-10-17](incidents/2022-10-17.md) Some 3D models not rendering
- [2022-09-08](incidents/2022-09-08.md) Users not able to see or chat with each other
- [2022-09-01](incidents/2022-09-01.md) Users not able to save passport
- [2022-08-18](incidents/2022-08-18.md) Scenes not loading in Europe region
- [2022-08-02](incidents/2022-08-02.md) The Graph indexing delay prevented users from changing their wearables
- [2022-07-25](incidents/2022-07-25.md) Cloudflare XSS protection prevented some users to deploy scenes or smart wearables
- [2022-07-12](incidents/2022-07-12.md) Catalyst node continuously rebooted after an update rollout
- [2022-06-06](incidents/2022-06-06.md) Social metrics tracking discrepancies
- [2022-05-18](incidents/2022-05-18.md) Some issues were detected after the explorer release on
- [2022-04-22](incidents/2022-04-22.md) Infura outage caused problem with different Services
- [2022-02-12](incidents/2022-02-12.md) CDN proxies stopped working affecting the ability to join Decentraland and some sites
- [2022-02-05](incidents/2022-02-05.md) Wearables not loading on some users backpack due to corrupted dropped wearable

## Vulnerabilities Index
- [2026-12-18](vulnerabilities/2026-12-18.md) Editing a legacy listing left the previous on-chain order executable
- [2026-10-11](vulnerabilities/2026-10-11.md) Rental listings were matched to on-chain rentals by signature alone
- [2026-09-30](vulnerabilities/2026-09-30.md) Client-controlled Builder forum posts let a collection creator publish content under Decentraland's forum account
- [2026-09-12](vulnerabilities/2026-09-12-2.md) Scene JavaScript reached arbitrary native memory through a stale WebAssembly tag check in the mobile client
- [2026-09-12](vulnerabilities/2026-09-12.md) A development key bundled in the production Mobile Hub was accepted for backoffice administration
- [2026-09-11](vulnerabilities/2026-09-11.md) A World restricted to a community let non-members in
- [2026-09-08](vulnerabilities/2026-09-08.md) A scene fetch() followed a cross-scheme redirect to file:// and returned the local response
- [2026-09-04](vulnerabilities/2026-09-04.md) A USD-priced listing was shown and charged as if the amount were MANA
- [2026-09-03](vulnerabilities/2026-09-03-2.md) Estate offers were signed against a composition the bidder was never shown
- [2026-09-03](vulnerabilities/2026-09-03.md) The Auth request page simulated a typed-data field that was not the one being signed
- [2026-09-02](vulnerabilities/2026-09-02-3.md) A stored javascript: forum link in Builder ran in a curator's session
- [2026-09-02](vulnerabilities/2026-09-02-2.md) The Auth request page previewed one typed-data payload while the wallet signed another
- [2026-09-02](vulnerabilities/2026-09-02.md) Rental listing cancellation ignored which signer bumped the asset index
- [2026-08-27](vulnerabilities/2026-08-27.md) The Auth request page dispatched transaction fields its review never showed
- [2026-08-25](vulnerabilities/2026-08-25.md) Signed-fetch metadata keys fell outside the signature, letting a scene act as the visiting user
- [2026-08-13](vulnerabilities/2026-08-13.md) A profile deployment could carry another user's address in its avatar identity fields
- [2026-08-12](vulnerabilities/2026-08-12.md) Invalid scene base breaks deployment identity across Genesis City and Worlds
- [2026-08-11](vulnerabilities/2026-08-11.md) Case-sensitive scene-signer check in signed-fetch lets a scene act as the visiting user
- [2026-08-07](vulnerabilities/2026-08-07-3.md) Unauthenticated worker bootstrap re-handed the engine's shared memory in the Bevy Explorer web client
- [2026-08-07](vulnerabilities/2026-08-07-2.md) A URL query parameter selected the trusted super-user scene in the Bevy Explorer web client
- [2026-08-07](vulnerabilities/2026-08-07.md) Scene sandbox escape reaches same-origin capabilities and persisted session credentials in the Bevy Explorer web client
- [2026-08-03](vulnerabilities/2026-08-03.md) Batch LAND withdrawal from an Estate was authorized once for the whole batch
- [2026-07-30](vulnerabilities/2026-07-30.md) Unauthorized third-party emote deployment hijacks an approved third-party wearable's pointer
- [2026-07-26](vulnerabilities/2026-07-26.md) Client-supplied `asset_pack_id` lets any user insert assets into another user's Builder asset pack
- [2026-07-23](vulnerabilities/2026-07-23-2.md) Missing third-party manager authorization on the Builder collection publish route
- [2026-07-23](vulnerabilities/2026-07-23.md) Stored CSS defacement of DAO proposal pages via unsanitized Snapshot vote rationale
- [2026-07-22](vulnerabilities/2026-07-22.md) Scene thumbnail filename injects markup into the Places social endpoint (stored XSS / defacement)
- [2026-07-20](vulnerabilities/2026-07-20.md) Marketplace accepts bids priced in an arbitrary ERC-20 that the UI presents to the seller as MANA
- [2026-07-01](vulnerabilities/2026-07-01.md) Missing state-machine validation lets any user forge non-consensual friendships and bypass the ONLY_FRIENDS voice gate
- [2026-06-08](vulnerabilities/2026-06-08.md) Parcel-restricted world collaborator can deploy to and delete scenes across the entire world
- [2026-05-18](vulnerabilities/2026-05-18.md) Prompt injection in unity-explorer Claude PR review workflow
- [2026-04-07](vulnerabilities/2026-04-07.md) Any Authenticated User Can Modify or Permanently Delete Any Event
- [2026-03-04](vulnerabilities/2026-03-04.md) Unauthenticated newsletter unsubscription of other users
- [2025-10-23](vulnerabilities/2025-10-23.md) GitHub Actions Script Injection
- [2025-09-29](vulnerabilities/2025-09-29.md) Exposure of RTMP password in Admin Tools UI
- [2025-08-25](vulnerabilities/2025-08-25.md) XSS through state parameter
- [2025-05-26](vulnerabilities/2025-05-26.md) Cache poisoning through WAF and a big amount of headers
- [2025-05-23](vulnerabilities/2025-05-23.md) Blocking users through cookie poisoning and WAF
- [2025-02-27](vulnerabilities/2025-02-27.md) AWS Key Exposed
- [2025-01-07](vulnerabilities/2025-01-07.md) Temp Atlas Server DoS
- [2024-12-25](vulnerabilities/2024-12-25.md) Ability leaks the IP address and user agent of the other user
- [2024-12-18](vulnerabilities/2024-12-18.md) Ability leaks the IP address and user agent of the other user
- [2024-12-16](vulnerabilities/2024-12-16.md) Leaked email addresses from specific studio
- [2024-12-14](vulnerabilities/2024-12-14.md) Unrestricted external integration of Intercom Widget
- [2024-12-07](vulnerabilities/2024-12-07.md) Leaked deprecated AWS Dev account's keys
- [2024-12-03](vulnerabilities/2024-12-03.md) Public IP Leaked for events
- [2024-10-08](vulnerabilities/2024-10-08.md) Archipelago handshake enabled signing any message for signedFetch
- [2024-03-19](vulnerabilities/2024-03-19.md) Allows user 1 to create text message for other user 2
- [2024-03-14](vulnerabilities/2024-03-14.md) Stored XSS in custom link on `decentraland.org/profile/accounts/{id}`
- [2024-03-09](vulnerabilities/2024-03-09.md) CRLF injection can make many subdomains of decentraland.org totally inaccessible to any specific user
- [2024-03-08](vulnerabilities/2024-03-08.md) Open redirect on `/auth/setup?redirectTo=`
- [2024-03-01](vulnerabilities/2024-03-01-2.md) Any user can add themselves as a manager of any job they know they ID
- [2024-03-01](vulnerabilities/2024-03-01.md) Files uploaded by studios, job creators and for conversations are publicly available
- [2024-02-28](vulnerabilities/2024-02-28-2.md) Leak of API token through path traversal leads to arbitrary code execution, XSS etc
- [2024-02-28](vulnerabilities/2024-02-28.md) Email Verification Bypass on Decentraland Studios Signup - No User interaction required
- [2024-02-27](vulnerabilities/2024-02-27.md) Misconfiguration in X causes various vulnerabilities
- [2024-2-21](vulnerabilities/2024-02-21.md) peer.decentraland.org multiple sites arbitrary file reads [LFI]
- [2024-01-28](vulnerabilities/2024-01-28.md) Campaign Role Misconfiguration: Owner Demotion via Collaborator Privileges
- [2024-01-26](vulnerabilities/2024-01-26.md) Vulnerability in Deployment Rights Assignment for Decentraland Names
- [2024-01-14](vulnerabilities/2024-01-14.md) Unrestricted Webpage Modification and Rendering of External Resources
- [2024-01-06](vulnerabilities/2024-01-06.md) Adding Items to any User's Collections
- [2023-08-31](vulnerabilities/2023-08-31.md) DOM-based XSS via SSO_URL parameter on https://play.decentraland.org/
- [2023-07-31](vulnerabilities/2023-07-31.md) Marketplace Expired Listing Issue
- [2023-01-24](vulnerabilities/2023-01-24.md) Discord Broken Link Hijack on Decentraland DAO Transparency Dashboard - Official DCL DAO Discord servers
- [2022-07-05](vulnerabilities/2022-07-05.md) Potentially outdated prices provided by the implementation of ChainlinkOracle
- [2022-07-06](vulnerabilities/2022-07-06.md) Take over of broken or expired Links
- [2022-07-13](vulnerabilities/2022-07-13.md) Arbitrary Modification content stored on S3
- [2022-07-20](vulnerabilities/2022-07-20.md) Cloudflare bypass for Biz environment
- [2022-08-11](vulnerabilities/2022-08-11.md) Broken access control when deleting single items
- [2022-08-12](vulnerabilities/2022-08-12.md) Subdomain takeover of osquery.decentraland.org
- [2022-08-23](vulnerabilities/2022-08-23.md) Stored XSS - Execute Malicious Javascript on Victim's Browser
- [2022-08-28](vulnerabilities/2022-08-28.md) AWS Credentials leaked in Docker Image
- [2022-11-07](vulnerabilities/2022-11-07.md) SQL injection on governance API
- [2022-11-18](vulnerabilities/2022-11-18.md) Misconfigured SSO Function Allows Authenticated Access To Grafana
- [2022-11-22](vulnerabilities/2022-11-22.md) Dangling Call from wMana
