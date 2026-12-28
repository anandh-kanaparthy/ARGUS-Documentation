ARGUS

.NET Dependency & API Impact Intelligence

Evidence-backed analysis of how third-party API and SDK changes intersect with your .NET application's dependencies and source code.

ARGUS is a proprietary engineering intelligence platform designed to identify application-specific impact from changes in third-party APIs and SDKs.

It correlates verified upstream change intelligence with resolved NuGet dependencies and actual C# source-code usage through Roslyn-based static analysis.

Rather than treating every package update or provider changelog entry as an application-level issue, ARGUS evaluates the relationship between an upstream change, the dependency versions present in an application, and the relevant source-code usage.

Official product: https://argus-web-ad6c.onrender.com/

---

01 — Engineering problem

Third-party API and SDK evolution introduces a recurring challenge for .NET engineering teams: determining which upstream changes are relevant to their actual applications.

A changelog entry does not establish application impact. A package inventory does not establish whether an affected API is used. A dependency version match alone does not demonstrate that a particular source-code location is affected.

Engineering teams need to distinguish between:

- Changes that exist upstream.
- Changes relevant to their resolved dependencies.
- Changes associated with API surfaces used by their applications.
- Findings supported by sufficient evidence to justify investigation.

ARGUS addresses this distinction through dependency-aware and source-aware impact correlation.

02 — Technical architecture and analysis model

ARGUS organizes impact analysis around five connected engineering responsibilities.

Analysis layer| Responsibility
Upstream intelligence| Identify verified third-party SDK and API changes.
Dependency resolution| Determine relevant installed and resolved NuGet package versions.
Source-code analysis| Examine C# API usage through Roslyn-based static analysis.
Evidence evaluation| Associate findings with supporting technical evidence.
Impact assessment| Present confidence and severity information for engineering review.

Correlation sequence

"Upstream change → NuGet dependency match → C# source usage → Evidence evaluation → Impact assessment"

The central distinction is between the presence of a dependency and actual application usage of the affected API surface.

A package-level match is not automatically equivalent to confirmed source-code impact.

03 — Supported provider ecosystems

The current ARGUS intelligence catalogue covers six third-party provider ecosystems.

Provider| Integration domain
Stripe| Payment APIs
OpenAI| AI APIs
Twilio| Communications APIs
AWS| Cloud SDKs and services
Microsoft Azure| Cloud SDKs and services
Microsoft Graph| Microsoft platform APIs

Current rule catalogue:

- 15 verified intelligence rules.
- 1 additional rule quarantined from verified coverage.
- 16 total catalogue entries.

These figures represent the current documented catalogue, not exhaustive coverage of every provider API, SDK release or possible breaking change.

04 — Evidence and finding evaluation

ARGUS incorporates an L0–L4 Evidence Model to structure the evaluation of evidence associated with impact findings.

The purpose is to distinguish the strength and progression of supporting evidence rather than treating every detected upstream change or dependency match as equally conclusive.

Impact findings include supporting evidence and confidence/severity information, providing engineers with a more traceable basis for investigation and prioritization.

05 — Roslyn-based source analysis

Source-level analysis is a defining part of the ARGUS operating model.

Using Roslyn-based static analysis, ARGUS examines relevant C# source-code usage and correlates it with the API surfaces associated with upstream changes.

This supports a more meaningful investigation than package-version comparison alone:

Is the affected dependency present, and does the application actually use the API surface associated with the change?

This distinction helps engineers focus on application-relevant findings instead of treating every upstream release as an actionable application issue.

06 — Local-first source handling

ARGUS is designed around a local-first source-analysis workflow.

- Full application source code remains in the customer's local environment or runner.
- C# source analysis is performed locally.
- Structured scan metadata and finding evidence can be submitted through the ingestion interface.
- Full source-tree upload is not required by the documented workflow.

This separates local source analysis from centralized ingestion of structured results.

Further details: "Security and source handling" (https://argus-web-ad6c.onrender.com/security).

07 — Engineering scope and boundaries

ARGUS is focused on third-party dependency and API change impact intelligence.

It complements established software engineering and security practices; it does not claim to replace them.

Capability| ARGUS scope
Third-party SDK/API change intelligence| Core
NuGet dependency correlation| Core
Roslyn-based C# source analysis| Core
Evidence-backed impact findings| Core
Confidence and severity information| Core
Vulnerability scanning| Not a replacement
Automated NuGet upgrades| Not provided
Automatic source-code rewriting| Not provided
Runtime and integration testing| Not a replacement

ARGUS supports impact investigation and engineering decision-making. Remediation, code modification, dependency upgrades and release validation remain part of the customer's engineering workflow.

08 — Product documentation

Resource| Purpose
"Official website" (https://argus-web-ad6c.onrender.com/)| Product introduction
"Product overview" (https://argus-web-ad6c.onrender.com/product)| Product capabilities
"How it works" (https://argus-web-ad6c.onrender.com/how-it-works)| Analysis workflow
"Provider ecosystems" (https://argus-web-ad6c.onrender.com/providers)| Provider coverage
"Documentation" (https://argus-web-ad6c.onrender.com/docs)| Product documentation
"Security" (https://argus-web-ad6c.onrender.com/security)| Source-handling approach
"Pricing" (https://argus-web-ad6c.onrender.com/pricing)| Commercial information
"Technical guides" (https://argus-web-ad6c.onrender.com/guides)| Technical guidance
"Contact" (https://argus-web-ad6c.onrender.com/contact)| Product enquiries

---

Product identity

ARGUS — .NET Dependency & API Impact Intelligence

A specialized engineering intelligence platform connecting upstream third-party API evolution, resolved NuGet dependencies and actual C# source-code usage.

Official website: https://argus-web-ad6c.onrender.com/

Repository purpose: Public-facing product information and technical documentation.

Software distribution: ARGUS is proprietary software. This repository provides product documentation and does not distribute the application's proprietary source code or grant rights to its implementation.