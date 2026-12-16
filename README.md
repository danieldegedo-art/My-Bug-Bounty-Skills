# My Bug Bounty Skills

A consolidated collection of **253 security / bug-bounty / red-team skills**, gathered from every source repository into a single `skills/` directory.

Each skill lives in `skills/<name>/` with its own `SKILL.md` (plus any `references/`, `scripts/`, `docs/` or `assets/` it ships).

## Notes on consolidation

- Skill names must be globally unique, so skills that shared a name across source repos were kept **both** and disambiguated with a short source suffix (the `SKILL.md` `name:` field was updated to match the directory):
  - `-abh` = Agentic-Bug-Hunter · `-cbh` = Claude-BugHunter · `-cosint` = Claude-OSINT · `-cred` = Claude-Red · `-oc` = offensive-claude
  - `bug-bounty-abh-master` is the 48 KB monolithic master skill from the Agentic-Bug-Hunter repo root (single-file; it references that repo's tooling).
- One exact duplicate was de-duplicated: `reverse-engineer-anything` existed identically in `rea/.agents/` and `rea/.cursor-plugin/`; a single copy was kept.
- `skills/references/` is **not a skill** — it is offensive-claude's shared cross-skill reference library (50 vuln-class / evidence-standard docs that several skills link to as `skills/references/*.md`). It has no `SKILL.md`.

## Helper scripts & shared resources (`support/`)

Several skills call helper scripts that originally lived at their home repo's root (outside its `skills/` folder). Those were pulled in so the skills stay self-contained, namespaced per source repo under `support/` to avoid cross-repo collisions (e.g. two different `engine/` packages). The path references inside the affected skills were repointed to these locations.

| Location | What it is |
|---|---|
| `support/agentic-bug-hunter/bughunter/` | The full `bughunter` Python package — the `tools/` catalogue (~50 scanners/orchestrators), plus `memory/`, `agents/`, `mcp/`, `wordlists/`. |
| `support/offensive-claude/engine/` | Engagement engine (`engine.py`, rebuttal/scorecard/tracer, etc.). |
| `support/offensive-claude/templates/` | Scope / finding / report / threat-model templates referenced by the discipline skills. |
| `support/claude-bughunter/engine/` | Claude-BugHunter's engine (`diff.py`, `scope.py`, `skill_map.py`, tests). |
| `support/claude-bughunter/scripts/install.sh` | Installer referenced by the toolkit skills. |
| `support/claude-osint/scripts/` | claude-osint repo-maintenance helpers (`sync-skill-content.sh`, identifier scanners). |
| `support/rea/scripts/`, `support/rea/src/kuna/` | rea release/CI helper scripts and the Kuna string-inventory sources its maintenance skills analyze. |

> Note: `skills/<name>/scripts/` files (e.g. the OSINT skills' own `secret_scan.py` / `h1_reference.py`) already shipped inside their skill folders and were kept there — only genuinely external helpers were pulled into `support/`. Each pulled package is copied whole, so its own internal imports stay intact when run from its `support/<repo>/` root.

### Running the scripts — PyPI dependencies

The scripts aren't vendored with their third-party libraries. **[`REQUIREMENTS.md`](REQUIREMENTS.md)** documents every PyPI package the Python helpers import (across both `support/` and `skills/*/scripts/`), grouped by purpose, with per-group `pip install` commands and native-library caveats. **[`requirements.txt`](requirements.txt)** installs the light core set; heavier/optional groups (binary-RE, cloud/AD, ML, the LLM autopilot layer) are listed commented-out — uncomment what you need.

```bash
pip install -r requirements.txt   # core; see REQUIREMENTS.md for the rest
```

## Skill count by source repository

| Source repo | Skills |
|---|---:|
| Agentic-Bug-Hunter | 26 |
| chain-strike | 1 |
| Claude-BugHunter | 85 |
| claude-code-pentest | 6 |
| Claude-OSINT | 10 |
| Claude-Red | 79 |
| ida-pro-mcp | 1 |
| offensive-claude | 38 |
| rea | 7 |
| **Total** | **253** |

## Skill index

### Agentic-Bug-Hunter (26)

| Skill | Description |
|---|---|
| [`agentic-app-audit`](skills/agentic-app-audit/) | Black-box security audit of a DEPLOYED AI agent (not the MCP server behind it) — tool-call hijacking, cross-session memory poisoning, confused-deputy via con... |
| [`argus`](skills/argus/) | Argus — the all-seeing scanner suite |
| [`bb-methodology-abh`](skills/bb-methodology-abh/) | Use at the START of any bug bounty hunting session, when switching targets, or when feeling lost about what to do next |
| [`bug-bounty-abh`](skills/bug-bounty-abh/) | Complete bug bounty workflow — recon, pre-hunt learning, vulnerability hunting (IDOR, SSRF, XSS, auth bypass, CSRF, race conditions, SQLi, XXE, file upload, ... |
| [`bug-bounty-abh-master`](skills/bug-bounty-abh-master/) | Complete bug bounty workflow — recon (subdomain enumeration, asset discovery, fingerprinting, HackerOne scope, source code audit), pre-hunt learning (disclos... |
| [`bug-chaining`](skills/bug-chaining/) | > |
| [`bugcrowd-reporting-abh`](skills/bugcrowd-reporting-abh/) | Bugcrowd-specific reporting tactics complementing report-writing: VRT category search-and-fallback strategy when no exact match exists, manual severity overr... |
| [`cicd-security`](skills/cicd-security/) | CI/CD pipeline security hunting — GitHub Actions workflow injection, secret exfiltration, self-hosted runner poisoning, dependency confusion, OIDC token thef... |
| [`client-reverse`](skills/client-reverse/) | Client-side request-signing and anti-bot token reversal for bug bounty — when a request carries a sign/sig/hmac/token/nonce/timestamp/X-Sensor header that Bu... |
| [`cloud-pentest`](skills/cloud-pentest/) | Post-access cloud exploitation for AWS, GCP, and Azure — what to do AFTER you obtain credentials or reach a metadata endpoint |
| [`credential-attack`](skills/credential-attack/) | Password spray methodology for bug bounty — when to do it vs web-vuln hunting, the wordlist-gen + breach-check + osint-employees + spray pipeline, mode selec... |
| [`graphql-audit`](skills/graphql-audit/) | GraphQL security hunting — introspection abuse, field suggestion enumeration (clairvoyance), batching DoS, IDOR via aliasing, auth bypass, injection via argu... |
| [`johnwick`](skills/johnwick/) | Use when the user says "run johnwick" / "/johnwick", hands you a bug-bounty target or scope and wants the full manual+recon+automated hunt run end-to-end, or... |
| [`jsmax`](skills/jsmax/) | High-impact JavaScript analysis and exploitation engine |
| [`llm-redteam`](skills/llm-redteam/) | LLM application red-teaming — prompt injection (direct + indirect), jailbreak, system-prompt leak, data exfiltration, guardrail bypass, multi-turn crescendo,... |
| [`mcp-server-audit`](skills/mcp-server-audit/) | Security audit of Model Context Protocol (MCP) servers — tool poisoning, prompt injection via tool descriptions and results, unscoped/over-privileged tools, ... |
| [`meme-coin-audit-abh`](skills/meme-coin-audit-abh/) | Meme coin and token security audit — rug pull detection (honeypot, hidden mint, fee manipulation, LP lock bypass), Solana SPL token analysis (freeze authorit... |
| [`mobile-pentest-abh`](skills/mobile-pentest-abh/) | Mobile app pentest for bug bounty (Android APK + iOS IPA) — runtime-first workflow: install app, proxy through Burp/mitmproxy, drive the UI, capture packets,... |
| [`omni-killchain`](skills/omni-killchain/) | > |
| [`pii-hunter`](skills/pii-hunter/) | > |
| [`report-writing-abh`](skills/report-writing-abh/) | Bug bounty report writing for H1/Bugcrowd/Intigriti/Immunefi — report templates, human tone guidelines, impact-first writing, CVSS 3.1 scoring, title formula... |
| [`security-arsenal-abh`](skills/security-arsenal-abh/) | Security payloads, bypass tables, wordlists, gf pattern names, always-rejected bug list, and conditionally-valid-with-chain table |
| [`triage-validation-abh`](skills/triage-validation-abh/) | Finding validation before writing any report — 7-Question Gate (all 7 questions), 4 pre-submission gates, always-rejected list, conditionally valid with chai... |
| [`web2-recon-abh`](skills/web2-recon-abh/) | Web2 recon pipeline — subdomain enumeration (subfinder, Chaos API, assetfinder), live host discovery (dnsx, httpx), URL crawling (katana, waybackurls, gau), ... |
| [`web2-vuln-classes`](skills/web2-vuln-classes/) | Complete reference for 26 web2 bug classes with root causes, detection patterns, bypass tables, exploit techniques, and real paid examples |
| [`web3-audit-abh`](skills/web3-audit-abh/) | Smart contract security audit — 10 DeFi bug classes (accounting desync, access control, incomplete path, off-by-one, oracle, ERC4626, reentrancy, flash loan,... |

### chain-strike (1)

| Skill | Description |
|---|---|
| [`attack-chain-builder`](skills/attack-chain-builder/) | Links multiple low/medium findings into high/critical exploit chains |

### Claude-BugHunter (85)

| Skill | Description |
|---|---|
| [`apk-redteam-pipeline`](skills/apk-redteam-pipeline/) | End-to-end Android APK red-team pipeline — automated APK acquisition (Play Store + apkpure + apkmirror fallback), jadx decompilation, secret/URL/JWT/Firebase... |
| [`bb-local-toolkit`](skills/bb-local-toolkit/) | Use the full bug bounty workflow when you also need the local path of a tool, wordlist, or clone (SecLists, jhaddix, ffuf, dalfox, ghauri, trufflehog) |
| [`bb-methodology-cbh`](skills/bb-methodology-cbh/) | Use at the START of any bug bounty hunting session, when switching targets, or when feeling lost about what to do next |
| [`bug-bounty-cbh`](skills/bug-bounty-cbh/) | Guide a bug bounty task from recon and HackerOne scope through research, vulnerability testing, finding validation, and reporting |
| [`bugcrowd-reporting-cbh`](skills/bugcrowd-reporting-cbh/) | Bugcrowd-specific reporting tactics complementing report-writing: VRT category search-and-fallback strategy when no exact match exists, manual severity overr... |
| [`cloud-iam-deep`](skills/cloud-iam-deep/) | Cloud IAM red-team attack chain across AWS, Azure, GCP — focused on EXTERNAL exploitation paths and post-credential-discovery privilege analysis |
| [`enterprise-vpn-attack`](skills/enterprise-vpn-attack/) | External SSL VPN / remote-access appliance attack matrix — Cisco ASA/AnyConnect, Fortinet FortiGate/FortiOS, Citrix NetScaler/ADC, Palo Alto GlobalProtect, P... |
| [`evidence-hygiene`](skills/evidence-hygiene/) | Evidence-capture and PoC-redaction discipline for bug-bounty submissions: cookie redaction protocol (which fields to mask, Preview annotation / Burp panel hi... |
| [`exploit-completion`](skills/exploit-completion/) | Drive a single exploit attempt all the way to proof instead of giving up one step early — for the failure where you found the bug and wrote the right payload... |
| [`hunt-api-misconfig`](skills/hunt-api-misconfig/) | Hunt API security misconfiguration — mass assignment, prototype pollution, HTTP verb tampering |
| [`hunt-aspnet`](skills/hunt-aspnet/) | Hunt ASP.NET-specific surface — ViewState deserialization (signed-only vs encrypted), machineKey recovery, dual-parser MAC-bypass anti-pattern, request-valid... |
| [`hunt-ato`](skills/hunt-ato/) | Hunt account takeover taxonomy — 9 distinct paths to ATO, plus chains |
| [`hunt-auth-bypass`](skills/hunt-auth-bypass/) | Hunting skill for auth bypass vulnerabilities |
| [`hunt-brute-force`](skills/hunt-brute-force/) | Hunt Missing/Weak Rate Limiting — login brute force, OTP/2FA brute force (10^6 keyspace), password-reset-token brute, credential stuffing, username/email enu... |
| [`hunt-business-logic`](skills/hunt-business-logic/) | Hunting skill for business logic vulnerabilities |
| [`hunt-cache-poison`](skills/hunt-cache-poison/) | Hunting skill for cache poison vulnerabilities |
| [`hunt-captcha-bypass`](skills/hunt-captcha-bypass/) | Hunt CAPTCHA Bypass — 6 distinct patterns: (1) CAPTCHA field simply omitted from the request (server-side validation absent), (2) CAPTCHA token replayed from... |
| [`hunt-cicd`](skills/hunt-cicd/) | Hunt CI/CD pipeline vulnerabilities — GitHub Actions workflow injection (pull_request_target Pwnrequest + ${{ }}-into-shell), self-hosted runner poisoning, O... |
| [`hunt-clickjacking`](skills/hunt-clickjacking/) | Hunt Clickjacking — missing X-Frame-Options / CSP frame-ancestors lets an attacker embed the target page in an invisible iframe and trick victims into clicki... |
| [`hunt-cloud-misconfig`](skills/hunt-cloud-misconfig/) | Hunt cloud / infrastructure misconfigurations |
| [`hunt-cors`](skills/hunt-cors/) | Hunt CORS Misconfiguration — origin-reflection with credentials, null-origin trust, subdomain-regex bypass (unanchored vs unescaped-dot vs prefix-only), pre-... |
| [`hunt-csrf`](skills/hunt-csrf/) | Hunting skill for csrf vulnerabilities |
| [`hunt-deserialization`](skills/hunt-deserialization/) | Hunt Insecure Deserialization — Java gadget chains (ysoserial), PHP object injection (phpggc), Python pickle RCE, .NET BinaryFormatter, Ruby Marshal.load, JN... |
| [`hunt-dispatch`](skills/hunt-dispatch/) | Skill-set loader for /hunt orchestrator |
| [`hunt-dom`](skills/hunt-dom/) | Hunt client-side DOM vulnerabilities — DOM Clobbering (overwrite JS globals via HTML injection), PostMessage hijacking (missing origin check), Service Worker... |
| [`hunt-exceptional-conditions`](skills/hunt-exceptional-conditions/) | Hunt mishandling of exceptional conditions — feed an endpoint malformed/unexpected input (wrong type, broken JSON, oversized field, null byte) and make it fa... |
| [`hunt-file-upload`](skills/hunt-file-upload/) | Hunt file upload bugs — RCE via webshell, XSS via SVG/HTML, SSRF via XXE in DOCX, path traversal via filename |
| [`hunt-fintech-graphql`](skills/hunt-fintech-graphql/) | Hunt fintech-specific GraphQL vulnerabilities: money-movement mutations (transfers, redemptions, withdrawals, card top-ups), ledger/balance/portfolio query I... |
| [`hunt-forgot-password`](skills/hunt-forgot-password/) | Hunt Forgot Password / Account Recovery Authentication Flaws — 5 distinct patterns: (1) username enumeration via different responses for valid vs invalid ema... |
| [`hunt-graphql`](skills/hunt-graphql/) | Hunting skill for graphql vulnerabilities |
| [`hunt-grpc`](skills/hunt-grpc/) | Hunt gRPC vulnerabilities — server reflection enabled (enumerate all services/methods), missing authentication / metadata-stripping on internal endpoints, pl... |
| [`hunt-host-header`](skills/hunt-host-header/) | Hunt Host Header Injection — password reset poisoning → ATO, web cache poisoning via unkeyed Host/X-Forwarded-Host, routing-based SSRF (Host picks upstream →... |
| [`hunt-html-injection`](skills/hunt-html-injection/) | Hunt HTML Injection — user-supplied input is rendered as raw HTML in the response without sanitisation, allowing an attacker to inject arbitrary HTML tags (b... |
| [`hunt-http-smuggling`](skills/hunt-http-smuggling/) | Hunt HTTP request smuggling (CL.TE, TE.CL, H2.CL, H2.TE) |
| [`hunt-idor`](skills/hunt-idor/) | Hunting skill for idor vulnerabilities |
| [`hunt-jwt-crypto`](skills/hunt-jwt-crypto/) | Hunt JWT cryptographic failures — alg:none signature-stripping and RS256→HS256 key-confusion that let an attacker forge a token for any identity (e.g |
| [`hunt-k8s`](skills/hunt-k8s/) | Hunt Kubernetes & Docker — API anonymous access, kubelet 10250 exec (SPDY/WebSocket, NOT plain POST) and the simpler /run primitive, etcd 2379 unauth, dashbo... |
| [`hunt-laravel`](skills/hunt-laravel/) | Hunt Laravel specific vulnerabilities — Debug mode leakage (APP_DEBUG=true exposes full stack trace + env vars), Laravel Telescope/Horizon dashboard unauthor... |
| [`hunt-ldap`](skills/hunt-ldap/) | Hunt LDAP Injection and XPath Injection — authentication bypass, blind char-by-char attribute exfiltration, AD user/group enumeration, XML-store XPath bypass |
| [`hunt-lfi`](skills/hunt-lfi/) | Hunt Local File Inclusion (LFI), Remote File Inclusion (RFI), and Path Traversal — /etc/passwd read, log poisoning → RCE, PHP filter-chain RCE (no upload nee... |
| [`hunt-llm-ai`](skills/hunt-llm-ai/) | Hunt LLM/AI feature bugs — prompt injection, indirect injection, exfiltration via tool-use/markdown, ASCII smuggling, agentic AI security (OWASP Agentic Apps... |
| [`hunt-mfa-bypass`](skills/hunt-mfa-bypass/) | Hunt MFA / 2FA bypass — 7 distinct patterns |
| [`hunt-misc`](skills/hunt-misc/) | Hunting skill for misc vulnerabilities |
| [`hunt-nextjs`](skills/hunt-nextjs/) | Hunt Next.js specific vulnerabilities — Server Actions arbitrary function execution, Middleware auth bypass via static asset paths, ISR cache poisoning, Imag... |
| [`hunt-nodejs`](skills/hunt-nodejs/) | Hunt Node.js specific vulnerabilities — Prototype Pollution → RCE chains (lodash/merge/assign), Express trust proxy misconfiguration, child_process/eval inje... |
| [`hunt-nosqli`](skills/hunt-nosqli/) | Hunt NoSQL Injection — MongoDB operator injection ($where, $regex, $gt, $ne), CouchDB, Redis command injection, auth bypass via NoSQLi, data dump |
| [`hunt-ntlm-info`](skills/hunt-ntlm-info/) | Hunt NTLM/Negotiate information disclosure on internet-reachable IIS/SharePoint/Exchange |
| [`hunt-oauth`](skills/hunt-oauth/) | Hunting skill for oauth vulnerabilities |
| [`hunt-open-redirect`](skills/hunt-open-redirect/) | Hunt Open Redirect — all types including low-impact, chained to OAuth token theft → ATO, phishing chains |
| [`hunt-race-condition`](skills/hunt-race-condition/) | Hunting skill for race condition vulnerabilities |
| [`hunt-rag-vector`](skills/hunt-rag-vector/) | Hunt vector-store / embedding-layer weaknesses in RAG pipelines (OWASP LLM08 Vector and Embedding Weaknesses) — persistent corpus poisoning that survives acr... |
| [`hunt-rce`](skills/hunt-rce/) | Hunting skill for rce vulnerabilities |
| [`hunt-saml`](skills/hunt-saml/) | Hunt SAML / SSO attacks |
| [`hunt-session`](skills/hunt-session/) | Hunt Session Management vulnerabilities — session fixation (no regeneration on login), insufficient invalidation on logout / password-change / email-change, ... |
| [`hunt-shadow-api`](skills/hunt-shadow-api/) | Hunt shadow / zombie / undocumented API surface (OWASP API9 Improper Inventory Management) — enumerate the full API version history (v1/v2/beta/legacy paths,... |
| [`hunt-sharepoint`](skills/hunt-sharepoint/) | Hunt Microsoft SharePoint Server (2013/2016/2019/Subscription Edition) on-prem farms — anonymous endpoint enumeration, version disclosure, legacy SOAP login ... |
| [`hunt-source-leak`](skills/hunt-source-leak/) | Hunt source code and build artifact leakage — JavaScript source maps (.js.map) reconstructing TypeScript/ES6 source, Swagger/OpenAPI JSON endpoint discovery,... |
| [`hunt-spa-api`](skills/hunt-spa-api/) | Discover a single-page-app's hidden backend API from its public JS bundle, then test that API for broken access control / missing authentication |
| [`hunt-springboot`](skills/hunt-springboot/) | Hunt Spring Boot specific vulnerabilities — Actuator endpoints (heapdump, env, loggers, mappings, shutdown), Spring Expression Language (SpEL) injection → RC... |
| [`hunt-sqli`](skills/hunt-sqli/) | Hunting skill for sqli vulnerabilities |
| [`hunt-ssrf`](skills/hunt-ssrf/) | Hunting skill for ssrf vulnerabilities |
| [`hunt-ssti`](skills/hunt-ssti/) | Hunt server-side template injection (SSTI) across Jinja2 (Flask/Django), Twig (Symfony), Freemarker (Java), ERB (Rails), Spring, Velocity, Mako, Thymeleaf, S... |
| [`hunt-subdomain`](skills/hunt-subdomain/) | Hunting skill for subdomain takeover vulnerabilities |
| [`hunt-tls-network`](skills/hunt-tls-network/) | Hunt TLS/SSL and DNS misconfigurations — missing HSTS (downgrade attack), weak cipher suites, expired/invalid certificates, mTLS bypass, missing SPF/DKIM/DMA... |
| [`hunt-websocket`](skills/hunt-websocket/) | Hunt WebSocket vulnerabilities — Cross-Site WebSocket Hijacking (CSWSH), missing/weak Origin validation on the WS handshake, no per-message authentication, m... |
| [`hunt-xss`](skills/hunt-xss/) | Hunting skill for xss vulnerabilities |
| [`hunt-xxe`](skills/hunt-xxe/) | Hunting skill for xxe vulnerabilities |
| [`ios-redteam-pipeline`](skills/ios-redteam-pipeline/) | End-to-end iOS red-team pipeline — IPA acquisition (App Store extraction, TestFlight, enterprise/ad-hoc sideload), class-dump/Hopper/Ghidra static analysis, ... |
| [`m365-entra-attack`](skills/m365-entra-attack/) | Microsoft 365 / Entra ID red-team attack chain — current 2026 reality |
| [`meme-coin-audit-cbh`](skills/meme-coin-audit-cbh/) | Meme coin and token security audit — rug pull detection (honeypot, hidden mint, fee manipulation, LP lock bypass), Solana SPL token analysis (freeze authorit... |
| [`mid-engagement-ir-detection`](skills/mid-engagement-ir-detection/) | Methodology for detecting client SOC patches, attacker activity, and security-state changes that occur DURING a red-team engagement — and converting those ob... |
| [`offensive-osint-cbh`](skills/offensive-osint-cbh/) | Operational arsenal for authorized external red-team and bug-bounty recon |
| [`okta-attack`](skills/okta-attack/) | Okta-as-IdP red-team attack chain — tenant discovery, user enumeration (multiple vectors), authentication flow analysis (factors enumeration, push-notificati... |
| [`osint-methodology-cbh`](skills/osint-methodology-cbh/) | Plan and run OSINT for authorized red-team reconnaissance and external attack-surface assessments |
| [`recon-scope-triage`](skills/recon-scope-triage/) | Triage ASM/recon output for ownership before testing — separate the target's real assets from namespace-collision noise |
| [`redteam-mindset`](skills/redteam-mindset/) | Red-team operator discipline — the mindset corrections that separate offensive testing from defensive WAPT |
| [`redteam-report-template`](skills/redteam-report-template/) | Client-facing red-team deliverable format — codifies the Subject / Observations / Description / Impact / Recommendation / PoC structure used for external red... |
| [`regression-hunting`](skills/regression-hunting/) | Use when re-testing a target you've hunted before, on a retainer/continuous-scope program, or any time the question is "what changed since last time?" rather... |
| [`report-writing-cbh`](skills/report-writing-cbh/) | Bug bounty report writing for H1/Bugcrowd/Intigriti/Immunefi — report templates, human tone guidelines, impact-first writing, CVSS 3.1 scoring, title formula... |
| [`security-arsenal-cbh`](skills/security-arsenal-cbh/) | Security payloads, bypass tables, wordlists, gf pattern names, always-rejected bug list, and conditionally-valid-with-chain table |
| [`supply-chain-attack-recon`](skills/supply-chain-attack-recon/) | External recon for software supply-chain attack surface — package-namespace squatting candidates, dependency-confusion vulnerabilities, GitHub Actions inject... |
| [`triage-validation-cbh`](skills/triage-validation-cbh/) | Finding validation before writing any report — 7-Question Gate (all 7 questions), 4 pre-submission gates, always-rejected list, conditionally valid with chai... |
| [`vmware-vcenter-attack`](skills/vmware-vcenter-attack/) | VMware vSphere / vCenter Server external attack matrix — version fingerprinting, the high-impact CVE chain (CVE-2021-21972 vRealize unauth file upload, CVE-2... |
| [`web2-recon-cbh`](skills/web2-recon-cbh/) | Web2 recon pipeline — subdomain enumeration (subfinder, Chaos API, assetfinder), live host discovery (dnsx, httpx), URL crawling (katana, waybackurls, gau), ... |
| [`web3-audit-cbh`](skills/web3-audit-cbh/) | Smart contract security audit — 10 DeFi bug classes (accounting desync, access control, incomplete path, off-by-one, oracle, ERC4626, reentrancy, flash loan,... |

### claude-code-pentest (6)

| Skill | Description |
|---|---|
| [`api-breaker`](skills/api-breaker/) | Automated API security testing starting from domains |
| [`attack-path-architect`](skills/attack-path-architect/) | Generates strategic attack trees and kill chains from reconnaissance data or domain input |
| [`cloud-pivot-finder`](skills/cloud-pivot-finder/) | Maps cloud infrastructure from domains and identifies pivot paths from external to cloud internals |
| [`recon-dominator`](skills/recon-dominator/) | Automated full-scope reconnaissance starting from a domain or domain list |
| [`vuln-chain-composer`](skills/vuln-chain-composer/) | Composes multi-step exploit chains by correlating vulnerabilities across domains, calculates real impact of chained findings, generates end-to-end PoC script... |
| [`webapp-exploit-hunter`](skills/webapp-exploit-hunter/) | Automated web application vulnerability scanner and exploit generator starting from domains or URLs |

### Claude-OSINT (10)

| Skill | Description |
|---|---|
| [`cloud-saas-exposure`](skills/cloud-saas-exposure/) | Organization-grade cloud and supply-chain attack-surface discovery: S3/GCS/Azure Blob bucket discovery via observed-name mining (CNAME/cert-SAN/Wayback) and ... |
| [`continuous-exposure-monitoring`](skills/continuous-exposure-monitoring/) | Turns one-shot external recon into a continuous monitoring program |
| [`email-domain-security`](skills/email-domain-security/) | Rigorous, defensible email-spoofability verdict and SPF supply-chain risk analysis computed from published DNS alone |
| [`exposure-risk-quantification`](skills/exposure-risk-quantification/) | FAIR-aligned exposure quantification: turns a pile of recon findings into a defensible 0-100 + A-F org risk score (Likelihood x Impact, three ownership-aware... |
| [`identity-provider-recon`](skills/identity-provider-recon/) | Organization-grade identity-fabric mapping: tenant/federation fingerprinting and the pre-auth user-ENUMERATION oracle methodology — enumeration and fingerpri... |
| [`offensive-osint-cosint`](skills/offensive-osint-cosint/) | Operational arsenal for external red-team and bug-bounty reconnaissance |
| [`org-attack-surface`](skills/org-attack-surface/) | Org-grade attack-surface mapping: given a company's legal identity, discover its ENTIRE owned internet footprint — corporate family -> owned domains -> owned... |
| [`osint-autopilot`](skills/osint-autopilot/) | End-to-end external OSINT engagement autopilot |
| [`osint-methodology-cosint`](skills/osint-methodology-cosint/) | Comprehensive OSINT methodology for external red-team operations and authorized attack-surface assessments |
| [`run-claude-osint`](skills/run-claude-osint/) | Build, validate, and run the claude-osint skills repo — check SKILL.md frontmatter, run the secret_scan.py and h1_reference.py helpers, run sync-skill-conten... |

### Claude-Red (79)

| Skill | Description |
|---|---|
| [`offensive-active-directory`](skills/offensive-active-directory/) | Active Directory attack methodology for internal network red team engagements |
| [`offensive-advanced-redteam`](skills/offensive-advanced-redteam/) | Comprehensive red team operations methodology covering full engagement lifecycle from planning through reporting |
| [`offensive-ai-security`](skills/offensive-ai-security/) | AI/LLM security offensive checklist: prompt injection, jailbreaking, model extraction, training data poisoning, adversarial inputs, LLM-assisted attack autom... |
| [`offensive-anti-forensics`](skills/offensive-anti-forensics/) | Anti-forensics and evidence destruction techniques for red team operators conducting authorized engagements |
| [`offensive-api-abuse`](skills/offensive-api-abuse/) | Advanced API exploitation methodology focused on business logic abuse and sophisticated attack patterns that bypass traditional security controls |
| [`offensive-api-security`](skills/offensive-api-security/) | Comprehensive API security testing methodology covering REST, gRPC, and WebSocket attack surfaces |
| [`offensive-basic-exploitation`](skills/offensive-basic-exploitation/) | Week 5 exploit development curriculum |
| [`offensive-bluetooth-ble`](skills/offensive-bluetooth-ble/) | Bluetooth Low Energy (BLE) attack methodology — GATT enumeration, characteristic read/write without auth, pairing downgrade (Just Works forced), LE Secure Co... |
| [`offensive-bluetooth-classic`](skills/offensive-bluetooth-classic/) | Bluetooth Classic (BR/EDR) attack methodology — device discovery, service enumeration via SDP, LMP/L2CAP layer attacks, legacy PIN cracking (BlueBorne / KNOB... |
| [`offensive-bug-identification`](skills/offensive-bug-identification/) | Systematic bug identification methodology: source code review patterns, black-box testing strategies, taint analysis, dangerous function hunting, data flow t... |
| [`offensive-business-logic`](skills/offensive-business-logic/) | Business logic vulnerability testing for web/mobile/API engagements |
| [`offensive-c2-frameworks`](skills/offensive-c2-frameworks/) | Command and Control framework deployment, configuration, and operational tradecraft for red team engagements |
| [`offensive-cicd-pipeline`](skills/offensive-cicd-pipeline/) | Comprehensive CI/CD pipeline exploitation methodology covering GitHub Actions injection vectors (expression injection via PR titles and issue bodies, workflo... |
| [`offensive-cicd-secrets`](skills/offensive-cicd-secrets/) | Comprehensive secrets extraction methodology targeting CI/CD environments across all major platforms |
| [`offensive-cloud`](skills/offensive-cloud/) | Cloud security attack methodology covering AWS, Azure, and GCP |
| [`offensive-container-escape`](skills/offensive-container-escape/) | Container escape and breakout techniques targeting Docker, containerd, and Podman runtimes |
| [`offensive-crash-analysis`](skills/offensive-crash-analysis/) | Week 4 exploit development curriculum |
| [`offensive-crypto-attacks`](skills/offensive-crypto-attacks/) | Systematic methodology for identifying and exploiting cryptographic implementation weaknesses in real-world applications |
| [`offensive-data-exfiltration`](skills/offensive-data-exfiltration/) | Dense methodology covering DNS exfiltration (dnscat2, iodine, dns2tcp), HTTPS tunneling (domain fronting, CDN abuse, legitimate service channels), ICMP tunne... |
| [`offensive-deauth-disassoc`](skills/offensive-deauth-disassoc/) | Deauthentication and disassociation attacks against 802.11 networks — targeted single-client deauth for handshake capture, broadcast deauth for DoS (with aut... |
| [`offensive-dependency-confusion`](skills/offensive-dependency-confusion/) | Deep-dive offensive methodology for dependency confusion and namespace attacks across all major package ecosystems |
| [`offensive-deserialization`](skills/offensive-deserialization/) | Insecure deserialization exploitation across Java, PHP, .NET, Python, Node.js, and Ruby |
| [`offensive-edr-evasion`](skills/offensive-edr-evasion/) | EDR evasion offensive checklist: hook unhooking (user/kernel), direct syscalls, PPID spoofing, process injection variants, AMSI bypass, ETW patching, memory ... |
| [`offensive-evil-twin`](skills/offensive-evil-twin/) | Evil Twin / KARMA / Mana access point methodology — rogue AP construction with hostapd-mana / wifiphisher / airgeddon, KARMA universal probe response, Mana s... |
| [`offensive-exploit-dev-course`](skills/offensive-exploit-dev-course/) | Full exploit development course roadmap and syllabus: weekly topics, recommended reading, lab setup, and learning path from vulnerability classes through adv... |
| [`offensive-exploit-development`](skills/offensive-exploit-development/) | Exploit development operational guide: environment setup, debugging workflow, PoC development lifecycle, writing reliable exploits, using pwntools/pwndbg, he... |
| [`offensive-fast-checking`](skills/offensive-fast-checking/) | Speed-optimized offensive checklist for rapid assessment: quick-win vulnerability patterns, fast recon shortcuts, automated scanner configurations, and triag... |
| [`offensive-file-upload`](skills/offensive-file-upload/) | File upload vulnerability checklist: MIME type bypass, extension bypass, magic byte manipulation, path traversal in filenames, stored XSS via SVG/HTML upload... |
| [`offensive-fuzzing`](skills/offensive-fuzzing/) | Practical offensive fuzzing methodology covering target identification, fuzzer selection (AFL++, libFuzzer, Honggfuzz, Boofuzz, syzkaller), harness writing, ... |
| [`offensive-fuzzing-course`](skills/offensive-fuzzing-course/) | Week 2 of the exploit development curriculum |
| [`offensive-graphql`](skills/offensive-graphql/) | Offensive methodology for attacking GraphQL APIs during penetration tests and bug bounty engagements |
| [`offensive-idor`](skills/offensive-idor/) | IDOR (Insecure Direct Object Reference) testing checklist: object ID enumeration, horizontal/vertical privilege escalation, GUID predictability, indirect ref... |
| [`offensive-initial-access`](skills/offensive-initial-access/) | Initial access techniques checklist: phishing (spear/smishing), credential stuffing, exposed service exploitation, supply chain attacks, watering hole, VPN/R... |
| [`offensive-iot`](skills/offensive-iot/) | IoT and embedded device security testing methodology |
| [`offensive-jwt`](skills/offensive-jwt/) | JWT attack methodology for penetration testers |
| [`offensive-k8s-attacks`](skills/offensive-k8s-attacks/) | Kubernetes cluster attack techniques covering the full attack lifecycle from initial foothold in a pod to cluster-wide compromise |
| [`offensive-keylogger-arch`](skills/offensive-keylogger-arch/) | Low-level keylogger architecture design: kernel driver hooks (WH_KEYBOARD_LL, SetWindowsHookEx), ETW-based input capture, user-mode vs kernel-mode approaches... |
| [`offensive-krack-fragattacks`](skills/offensive-krack-fragattacks/) | KRACK (CVE-2017-13077..082) and FragAttacks (CVE-2020-24586..588 + 26139-26147) — key reinstallation, fragmentation, and aggregation attacks against WPA2 sup... |
| [`offensive-lateral-movement`](skills/offensive-lateral-movement/) | Comprehensive lateral movement tradecraft for authorized red team engagements covering credential-based movement (pass-the-hash, pass-the-ticket, overpass-th... |
| [`offensive-linux-privesc`](skills/offensive-linux-privesc/) | Comprehensive Linux privilege escalation methodology for offensive security engagements |
| [`offensive-lorawan-sub-ghz`](skills/offensive-lorawan-sub-ghz/) | LoRaWAN and sub-GHz (433 / 868 / 915 MHz) attack methodology — LoRaWAN ABP/OTAA join attack, network/session key reuse, frame counter replay, downlink inject... |
| [`offensive-mitigations`](skills/offensive-mitigations/) | Security mitigation reference and bypass catalog: ASLR, DEP/NX, RELRO, stack canaries, CFI, sandboxing, seccomp |
| [`offensive-mobile`](skills/offensive-mobile/) | Mobile (Android + iOS) application penetration testing methodology |
| [`offensive-netexec`](skills/offensive-netexec/) | > |
| [`offensive-network-attacks`](skills/offensive-network-attacks/) | Dense description covering ARP spoofing, LLMNR/NBT-NS/mDNS poisoning, DNS poisoning, MITM attacks, VLAN hopping, DHCP attacks, 802.1X/NAC bypass, IPv6 attacks |
| [`offensive-oauth`](skills/offensive-oauth/) | OAuth 2.0 attack checklist: authorization code interception, redirect_uri bypass, CSRF on OAuth flow, state parameter abuse, open redirector chaining, token ... |
| [`offensive-open-redirect`](skills/offensive-open-redirect/) | Open redirect vulnerability checklist: parameter identification, bypass techniques (URL encoding, double slashes, CRLF injection, protocol handlers), chainin... |
| [`offensive-osint-cred`](skills/offensive-osint-cred/) | Comprehensive OSINT methodology skill for offensive security, red team intelligence gathering, and bug bounty reconnaissance |
| [`offensive-osint-methodology`](skills/offensive-osint-methodology/) | Structured OSINT methodology framework: target definition, source selection, collection workflows, data correlation, timeline reconstruction, and reporting |
| [`offensive-parameter-pollution`](skills/offensive-parameter-pollution/) | HTTP parameter pollution (HPP) checklist: duplicate parameter injection, backend vs frontend parsing differences, WAF bypass via HPP, server-side vs client-s... |
| [`offensive-persistence`](skills/offensive-persistence/) | Comprehensive persistence tradecraft for authorized red team engagements covering Windows and Linux mechanisms |
| [`offensive-phishing`](skills/offensive-phishing/) | Phishing campaign execution methodology for authorized red team engagements |
| [`offensive-race-condition`](skills/offensive-race-condition/) | Race condition (TOCTOU) testing checklist: identifying timing windows, Burp Suite Turbo Intruder, Last-Byte sync technique, rate limit bypass, double-spend a... |
| [`offensive-rce`](skills/offensive-rce/) | Remote Code Execution testing checklist: OS command injection, SSTI-to-RCE, deserialization RCE, file upload RCE, XXE with SSRF to RCE, RCE via dependency co... |
| [`offensive-reporting`](skills/offensive-reporting/) | Penetration test and red team report writing methodology |
| [`offensive-request-smuggling`](skills/offensive-request-smuggling/) | HTTP request smuggling checklist: CL.TE, TE.CL, TE.TE variants, detection with timing and differential responses, WAF bypass, cache poisoning, credential hij... |
| [`offensive-shellcode`](skills/offensive-shellcode/) | Shellcode development reference for offensive security engagements |
| [`offensive-social-engineering`](skills/offensive-social-engineering/) | Social engineering attack techniques beyond email phishing for authorized red team and physical penetration testing engagements |
| [`offensive-sqli`](skills/offensive-sqli/) | SQL injection testing skill for offensive security assessments and bug bounty hunting |
| [`offensive-ssrf`](skills/offensive-ssrf/) | Server-Side Request Forgery testing checklist: SSRF discovery, blind SSRF with out-of-band, cloud metadata endpoints (AWS/GCP/Azure), SSRF filter bypass tech... |
| [`offensive-ssti`](skills/offensive-ssti/) | Dense description covering Server-Side Template Injection across Jinja2, Twig, Freemarker, Velocity, Pebble, Smarty, Mako, Handlebars, ERB, Thymeleaf, EJS, Pug |
| [`offensive-supply-chain`](skills/offensive-supply-chain/) | Comprehensive offensive methodology for software supply chain attacks covering the full kill chain from reconnaissance through exploitation |
| [`offensive-tls-attacks`](skills/offensive-tls-attacks/) | Comprehensive methodology for auditing and exploiting TLS/SSL implementations and misconfigurations across network services and mobile applications |
| [`offensive-toctou`](skills/offensive-toctou/) | Time-of-Check / Time-of-Use (TOCTOU) race condition exploitation methodology across binary, kernel, filesystem, web, and container layers |
| [`offensive-vuln-classes`](skills/offensive-vuln-classes/) | Exploit development curriculum covering core vulnerability classes with real-world CVE case studies: stack/heap buffer overflows, use-after-free, integer ove... |
| [`offensive-waf-bypass`](skills/offensive-waf-bypass/) | WAF bypass techniques checklist: encoding bypass (URL/HTML/Unicode/double encoding), case variation, comment injection, HTTP header manipulation, chunked enc... |
| [`offensive-wifi`](skills/offensive-wifi/) | Wireless / 802.11 attack methodology for red team engagements and wireless security assessments |
| [`offensive-wifi-recon`](skills/offensive-wifi-recon/) | Wi-Fi reconnaissance methodology — adapter selection, monitor mode and packet injection setup, regulatory domain handling, multi-band airspace mapping, hidde... |
| [`offensive-windows-boundaries`](skills/offensive-windows-boundaries/) | Windows security boundary taxonomy and attack surface enumeration: kernel/user boundary, sandbox boundaries (LPAC, AppContainer), COM/RPC boundaries, hypervi... |
| [`offensive-windows-mitigations`](skills/offensive-windows-mitigations/) | Deep-dive on Windows exploit mitigations: ASLR, DEP/NX, CFG, CET/Shadow Stack, SEHOP, Heap Guard, ACG, Arbitrary Code Guard |
| [`offensive-windows-privesc`](skills/offensive-windows-privesc/) | Comprehensive Windows privilege escalation methodology for offensive security engagements |
| [`offensive-wpa-enterprise`](skills/offensive-wpa-enterprise/) | WPA/WPA2/WPA3-Enterprise (802.1X / EAP) attack methodology — EAP method identification (PEAP-MSCHAPv2, EAP-TTLS, EAP-TLS, EAP-GTC, EAP-PWD, EAP-FAST), evil-t... |
| [`offensive-wpa2-psk`](skills/offensive-wpa2-psk/) | WPA/WPA2-PSK attack methodology — four-way handshake capture via targeted deauthentication, PMKID attacks (no client required), hcxdumptool / hcxpcapngtool c... |
| [`offensive-wpa3-sae`](skills/offensive-wpa3-sae/) | WPA3 / SAE (Simultaneous Authentication of Equals) attack methodology — transition-mode (mixed WPA2/WPA3) downgrade, Dragonblood side-channel attacks (CVE-20... |
| [`offensive-wps`](skills/offensive-wps/) | WPS (Wi-Fi Protected Setup) PIN attack methodology — Pixie Dust offline attack against vulnerable chipsets (Ralink, Realtek, Broadcom, MediaTek), online PIN ... |
| [`offensive-xss`](skills/offensive-xss/) | Cross-Site Scripting testing checklist: stored/reflected/DOM/blind XSS discovery, polyglot payloads, CSP bypass, XSS filter bypass, event handler injection, ... |
| [`offensive-xxe`](skills/offensive-xxe/) | XML External Entity injection testing checklist: classic XXE, blind XXE (out-of-band), XXE via file upload (SVG/docx), XXE in SOAP/REST, error-based XXE, XIn... |
| [`offensive-z-wave`](skills/offensive-z-wave/) | Z-Wave attack methodology — sniffing with Z-Force / EZ-Wave / RTL-SDR + ZniffMobile, S0 (legacy) network-key derivation flaw and key reuse, S2 (modern) ECDH ... |
| [`offensive-zigbee-thread-matter`](skills/offensive-zigbee-thread-matter/) | Zigbee, Thread, and Matter mesh-protocol attack methodology — IEEE 802.15.4 sniffing with TI CC2531 / CC2540 / Sonoff Zigbee Dongle E, KillerBee toolkit, Tou... |

### ida-pro-mcp (1)

| Skill | Description |
|---|---|
| [`idapython`](skills/idapython/) | IDA Pro Python scripting for reverse engineering |

### offensive-claude (38)

| Skill | Description |
|---|---|
| [`active-directory-attack`](skills/active-directory-attack/) | Use when attacking a Windows Active Directory domain — Kerberos roasting/delegation, coercion + NTLM/Kerberos relay (CVE-2025-33073), ADCS ESC1-16 (EKUwu), t... |
| [`advanced-redteam`](skills/advanced-redteam/) | Use when designing C2 infrastructure or OPSEC for a long-haul red-team op — redirectors, malleable profiles, tiered/segregated infra, living-off-the-land, da... |
| [`ai-agent-redteam`](skills/ai-agent-redteam/) | Use when red-teaming an agentic AI / LLM application — indirect & zero-click prompt injection, MCP tool poisoning, persistent memory poisoning, excessive-age... |
| [`ai-security`](skills/ai-security/) | Use when attacking an AI/ML system or model — prompt injection & jailbreaks (Crescendo, Skeleton Key, Best-of-N), RAG/vector poisoning, agentic/MCP exploitat... |
| [`browser-exploitation`](skills/browser-exploitation/) | Use when building a client-side browser exploit — V8/JSC JIT type confusion to renderer R/W, V8 heap-sandbox escape, renderer-to-browser sandbox escape (Mojo... |
| [`cicd-supply-chain`](skills/cicd-supply-chain/) | Use when attacking or auditing a CI/CD pipeline or software supply chain — pwn requests, poisoned pipeline execution, compromised/mutable-tag actions, depend... |
| [`cloud-security`](skills/cloud-security/) | Use when attacking AWS/Azure/GCP cloud — IAM/identity privilege escalation, IMDS/metadata SSRF, Entra device-code & PRT theft, GCP impersonation chains, Kube... |
| [`coding-mastery`](skills/coding-mastery/) | Use when writing security tooling, exploits, scanners, or C2 in Python/C/Go/Rust/ASM — systems & network programming, automation, cryptography implementation |
| [`container-k8s-escape`](skills/container-k8s-escape/) | Use when breaking out of a container or escalating inside Kubernetes — runc/BuildKit CVEs, privileged/capability/cgroup misconfig escapes, NVIDIA GPU toolkit... |
| [`crypto-analysis`](skills/crypto-analysis/) | Use when assessing cryptography — TLS/PKI auditing, RSA/ECC key attacks, ECDSA nonce lattice recovery, symmetric/AEAD misuse, JWT/JOSE forgery, hash cracking... |
| [`edr-evasion`](skills/edr-evasion/) | Use when bypassing EDR/AV to run a payload — hook unhooking, direct/indirect syscalls, PPID spoofing, process injection, AMSI bypass, ETW patching, memory/sl... |
| [`engagement-flow`](skills/engagement-flow/) | Use when starting, planning, or running a multi-phase pentest or red-team engagement — to sequence the Cyber Kill Chain phases with quality gates instead of ... |
| [`engagement-memory`](skills/engagement-memory/) | Use when recalling prior techniques at recon/weaponize, or recording a confirmed finding at report — cross-engagement pattern memory ranked by impact |
| [`exploit-development`](skills/exploit-development/) | Use when turning a memory-corruption bug into a working PoC — stack/ROP, glibc heap & FSOP, format strings, browser/JIT type confusion & UAF, Linux/Windows k... |
| [`finding-discipline`](skills/finding-discipline/) | Use when about to record, claim, rate the severity of, or report any security finding — before marking anything [CONFIRMED] or writing it into the report |
| [`incident-response`](skills/incident-response/) | Use when responding to or forensically investigating an incident — triage acquisition (Velociraptor/KAPE), Volatility 3 memory forensics, Chainsaw/Hayabusa E... |
| [`initial-access`](skills/initial-access/) | Use when gaining initial access to a target — phishing, payload delivery, HTML smuggling, ISO/IMG/MOTW bypass, supply-chain, credential stuffing, exposed-ser... |
| [`keylogger-arch`](skills/keylogger-arch/) | Use when designing or analyzing keystroke/input capture — SetWindowsHookEx, raw input devices, ETW-based capture, kernel drivers, stealth techniques and thei... |
| [`malware-analysis`](skills/malware-analysis/) | Use when reverse-engineering or detecting malware — static triage + capa/YARA-X, emulation/DBI/.NET unpacking, dynamic/fileless/Volatility 3 memory analysis,... |
| [`mobile-pentest-oc`](skills/mobile-pentest-oc/) | Use when pentesting an Android/iOS app — Frida 17 instrumentation, SSL-pinning & root/jailbreak bypass, Android 14/15 CA injection, exported-component/conten... |
| [`network-attack`](skills/network-attack/) | Use when attacking a network or moving laterally — L2/L3 poisoning (LLMNR/mDNS, ARP/DHCP, mitm6), coercion + NTLM relay (CVE-2025-33073), TUN pivoting (Ligol... |
| [`opsec-discipline`](skills/opsec-discipline/) | Use when about to take any outward or offensive action (request, payload, persistence, lateral movement, exfil, or feeding captured traffic to the model) — t... |
| [`privesc-linux`](skills/privesc-linux/) | Use when escalating privileges on a Linux host — SUID/SGID & GTFOBins, sudo LPE (CVE-2025-32462/32463), capabilities & LD_PRELOAD, kernel LPE (CVE-2024-1086,... |
| [`privesc-windows`](skills/privesc-windows/) | Use when escalating privileges on a Windows host — SeImpersonate Potato chains (GodPotato/PrintNotifyPotato), service & DLL hijacking, UAC bypass (fodhelper/... |
| [`recon-osint`](skills/recon-osint/) | Use when mapping a target's external attack surface or gathering OSINT — subdomain enumeration, attack-surface mapping (httpx/katana/JS secrets), subdomain t... |
| [`red-team-ops`](skills/red-team-ops/) | Use when running a full red-team engagement end-to-end — initial access, persistence, privilege escalation, defense evasion, C2 infrastructure, EDR bypass, l... |
| [`reverse-engineering`](skills/reverse-engineering/) | Use when reverse-engineering a binary or firmware — static triage + decompilation (Ghidra/IDA/Binary Ninja), dynamic instrumentation (GDB/Frida 17/angr), ant... |
| [`scope-discipline`](skills/scope-discipline/) | Use when about to send a request to, scan, enumerate, exploit, or otherwise interact with any host, IP, URL, or asset — before the first packet reaches a target |
| [`shellcode-dev`](skills/shellcode-dev/) | Use when writing position-independent shellcode or a loader — PEB walking, API hashing, null-byte avoidance, encoders, loaders, PE-to-shellcode conversion, c... |
| [`threat-hunting`](skills/threat-hunting/) | Use when hunting threats or engineering detections — ATT&CK Detection-Strategies, Sigma + correlation with Detection-as-Code CI, Windows endpoint hunting (Sy... |
| [`threat-model-discipline`](skills/threat-model-discipline/) | Use when starting an engagement, before exploitation, or whenever the attack surface changes — build/validate the threat model and detect drift (new unreview... |
| [`using-offensive-claude`](skills/using-offensive-claude/) | Use when starting any offensive-security engagement or task — establishes how to find and invoke the right skill before any action (including clarifying ques... |
| [`vulnerability-analysis`](skills/vulnerability-analysis/) | Use when auditing source code for vulnerabilities — drive CodeQL/Semgrep/Joern to taint untrusted data source-to-sink across injection, memory safety, deseri... |
| [`web-pentest`](skills/web-pentest/) | Use when pentesting a web application or API — injection, XSS/CSP, SSRF/cloud-metadata, HTTP desync & cache poisoning, SSTI/prototype-pollution/deserializati... |
| [`windows-boundaries`](skills/windows-boundaries/) | Use when crossing a Windows security boundary or escaping a sandbox — kernel/user crossing (win32k/dxgkrnl UAF CVE-2025-24983), BYOVD kernel R/W, UAC/COM ele... |
| [`windows-mitigations`](skills/windows-mitigations/) | Use when bypassing a Windows exploit/platform mitigation — ASLR/DEP/CFG/XFG/CET, ACG/CIG, WDAC/App Control, ASR/AMSI/ETW, PPL/LSA Protection, BYOVD/VBS/HVCI |
| [`wireless-rf`](skills/wireless-rf/) | Use when the target has a non-Wi-Fi radio attack surface — Bluetooth/BLE (GATT, pairing, KNOB/BIAS/BleedingTooth), Zigbee/Thread/Matter & Z-Wave mesh (Touchl... |
| [`writing-offensive-skills`](skills/writing-offensive-skills/) | Use when creating or editing a skill in this offensive-claude repo — for the SKILL.md conventions (trigger descriptions, technique map, runnable scripts, OPS... |

### rea (7)

| Skill | Description |
|---|---|
| [`rea-analysis-optimization`](skills/rea-analysis-optimization/) | Optimize REA providers and shared analysis workflows for agent context, latency, CPU, and memory while preserving correctness and Evidence |
| [`rea-artifact-format`](skills/rea-artifact-format/) | Add or change a file format that inspect_artifact recognizes and extract_artifact extracts, such as a firmware image, ROM or compiled program container; not ... |
| [`rea-bug-fix`](skills/rea-bug-fix/) | Fix a reproduced REA defect at its owning boundary; use when a tool, contract, recovery, lifecycle, or result is wrong, not for new features or suite-wide CI... |
| [`rea-changelog-update`](skills/rea-changelog-update/) | Prepare or rewrite REA release changelogs and GitHub release notes from pinned Git history, with verified contributor thanks and Release Please synchronization. |
| [`rea-ci-tests-audit`](skills/rea-ci-tests-audit/) | Audit REA CI and test suites for correctness, fixture drift, false passes, and measured performance; use for suite or workflow investigations and efficiency ... |
| [`rea-tool-design`](skills/rea-tool-design/) | Audit, investigate, design, or change REA investigation tools, CLI/MCP contracts, provider capabilities, and Evidence semantics. |
| [`reverse-engineer-anything`](skills/reverse-engineer-anything/) | Reverse engineer native, managed, Electron/JavaScript, packaged, firmware, and browser targets with REA, and build agent environments (AgentEnv bundles) of w... |

