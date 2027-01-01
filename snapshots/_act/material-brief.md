# Material source changes (2027-01)

Automated T17/T18 brief from the monthly source job. **Not legal advice.**
Review the diffs, update DE cornerstone prose and/or vendor table cells as needed, then merge.
Merging clears the lawyer review badge on affected DE pages (if set).

## Affected pages

- `ai-procurement-checklist` — sources: `anthropic-ai-fluency`
- `ai-security-risks` — sources: `owasp-llm01-prompt-injection`, `owasp-llm06-excessive-agency`
- `eu-ai-act-swiss-exporters` — sources: `consilium-digital-omnibus-ai`
- `finma-ai-expectations` — sources: `finma-guidance-08-2024-news`
- `us-hosted-llms-ndsg` — sources: `dpf-participant-list`

## Vendor table

Material vendor sources triggered structured field extraction into `data/vendors.json`.
Review proposed claim cells before merge. Identity fields (`id` / `name` / `website`) are never auto-changed.

- `anthropic`
  - sources: `anthropic-certifications`, `anthropic-regional-compliance`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2SrmRVjpwZY9FTPeG"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2SrmRVjpwZY9FTPeG"}
- `aws-bedrock`
  - sources: `aws-bedrock-security`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2UvndHTJkLXEjdr2G"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2UvndHTJkLXEjdr2G"}
- `cohere`
  - sources: `cohere-enterprise-data`, `cohere-trust`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2X4mQLuvXF7PnqPGX"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2X4mQLuvXF7PnqPGX"}
- `deepl`
  - sources: `deepl-infrastructure`, `deepl-pro-security`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2ZB2iZzVZJBipK1Qd"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2ZB2iZzVZJBipK1Qd"}
- `exoscale`
  - sources: `exoscale-ai`, `exoscale-compliance`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2bJGGrThEXGdChszF"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2bJGGrThEXGdChszF"}
- `google-cloud`
  - sources: `google-cloud-dpa`, `google-cloud-ml-locations`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2dRm1r15PkLZmoPae"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2dRm1r15PkLZmoPae"}
- `huggingface`
  - sources: `huggingface-security`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2fUJ4VXqDSWPkP4HS"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2fUJ4VXqDSWPkP4HS"}
- `infomaniak`
  - sources: `infomaniak-trust`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2hdGKTsN4y7f7BYAK"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2hdGKTsN4y7f7BYAK"}
- `microsoft-azure`
  - sources: `microsoft-azure-openai-privacy`, `microsoft-dpa`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2joF8pU6uKbYGsqdH"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2joF8pU6uKbYGsqdH"}
- `mistral`
  - sources: `mistral-dpa`, `mistral-home`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2mvVWEe9Z6KX1NYVN"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2mvVWEe9Z6KX1NYVN"}
- `openai`
  - sources: `openai-business-data`, `openai-dpa`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2p3EZ3nG27EuZQwGZ"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2p3EZ3nG27EuZQwGZ"}
- `ovhcloud`
  - sources: `ovhcloud-ai-endpoints`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2rEC4LfjujULSiswm"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2rEC4LfjujULSiswm"}

## Per-source classifications

### `dpf-participant-list`

- **Confidence:** low
- **Dependent pages:** `us-hosted-llms-ndsg`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1Tiab75K6KEqkdKEn"}
- **Patch:** `snapshots/_diffs/dpf-participant-list.patch`

```diff
Index: snapshots/dpf-participant-list.txt
===================================================================
--- snapshots/dpf-participant-list.txt
+++ snapshots/dpf-participant-list.txt
@@ -189,19 +189,19 @@
 Latest News
 
 Press Release
-FTC Finalizes Order Resolving Antitrust Concerns Stemming from Beretta, Ruger Stock Purchase Deal
+Federal Trade Commission Approves Order Preserving Competition in Market for Wound Care Products
 
-November 25, 2026
+December 22, 2026
 
 View News and Events
 
 Upcoming Event
 
-Dec10
+Jan06
 
-Understanding the Take It Down Act
+Fresh Start: Navigating Debt and Avoiding Scams in the New Year
 
-Thursday, December 10, 2026 | 1:00PM
+Wednesday, January 6, 2027 | 1:00PM
 
 View more Events
 
@@ -575,6 +575,10 @@
 Cases
 Google, Inc., In the Matter of
 Cases
+ExpatEdge Partners, LL
+Cases
+Onyx Graphics, Inc.
+Cases
 World Innovators, Inc., In the Matter of
 Cases
 Progressive Gaitways LL
@@ -583,10 +587,6 @@
 Cases
 Collectify LL
 Cases
-ExpatEdge Partners, LL
-Cases
-Onyx Graphics, Inc.
-Cases
 Best Priced Brands, LLC, et al.
 Federal Register Notices
```

### `finma-guidance-08-2024-news`

- **Confidence:** low
- **Dependent pages:** `finma-ai-expectations`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1VoM8px71M4pjfaA6"}
- **Patch:** `snapshots/_diffs/finma-guidance-08-2024-news.patch`

```diff
Index: snapshots/finma-guidance-08-2024-news.txt
===================================================================
--- snapshots/finma-guidance-08-2024-news.txt
+++ snapshots/finma-guidance-08-2024-news.txt
@@ -365,7 +365,7 @@
 FR
 IT
 
-© 2026 FINMA
+© 2027 FINMA
 
 Media
 
@@ -387,4 +387,4 @@
 
  
 
-© 2026 FINMA
+© 2027 FINMA
```

### `consilium-digital-omnibus-ai`

- **Confidence:** low
- **Dependent pages:** `eu-ai-act-swiss-exporters`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1Xr8ECP6xHYUGN2Fj"}
- **Patch:** `snapshots/_diffs/consilium-digital-omnibus-ai.patch`

```diff
Index: snapshots/consilium-digital-omnibus-ai.txt
===================================================================
--- snapshots/consilium-digital-omnibus-ai.txt
+++ snapshots/consilium-digital-omnibus-ai.txt
@@ -5,10 +5,10 @@
 
 EN - English
 
-FR - français
-
 EN - English
 
+FR - français
+
 News
 
 Topics
@@ -728,7 +728,7 @@
 
 15/04/2026
 
-Inter Ikea Systems BV
+Intric
 
 KOKALARI Arba
 
@@ -738,7 +738,7 @@
 
 15/04/2026
 
-Intric
+Inter Ikea Systems BV
 
 MCNAMARA Michael
```

### `anthropic-ai-fluency`

- **Confidence:** low
- **Dependent pages:** `ai-procurement-checklist`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1ZsvGidfrafjg7Gnw"}
- **Patch:** `snapshots/_diffs/anthropic-ai-fluency.patch`

```diff
Index: snapshots/anthropic-ai-fluency.txt
===================================================================
--- snapshots/anthropic-ai-fluency.txt
+++ snapshots/anthropic-ai-fluency.txt
@@ -23,4 +23,4 @@
 
 Throughout this process, Claude assisted one or more of the human authors with structural development, resource and exercise design, and content drafting, critiquing, editing and rewriting. The human authors wrote, designed, edited and provided continual vision, expertise, critical judgment, and domain knowledge and made all final decisions about both content and approach.
 All AI-generated and co-created content underwent thorough validation, editing, and curation by the human authors. The final materials accurately reflect the human authors' understanding, expertise, and intended pedagogical approach. While AI assistance was instrumental in producing these materials, the human authors maintain responsibility for the content.
-This disclosure is made in the spirit of transparency advocated by the AI Fluency Framework and to acknowledge the evolving role of AI in educational content development and other creative and intellectual work.Introduction to AI FluencyIntroduction to AI FluencyThe AI Fluency FrameworkWhy do we need AI Fluency?The 4D FrameworkDeep Dive 1: What is Generative AI? (Part 1)Generative AI fundamentalsCapabilities & limitationsDelegationA closer look at DelegationProject planning and DelegationDescriptionA closer look at DescriptionDeep Dive 2: Effective prompting techniquesEffective prompting techniquesDiscernmentA closer look at DiscernmentThe Description-Discernment loopThe Description-Discernment loopDiligenceA closer look at DiligenceConclusion & badgeConclusionCourse quizQuizAdditional activitiesCompletion badgeLearn about AIAI FluencyHow AI worksCollaborating with AIBuilding human-agent teamsBuild with ClaudeBy audienceClaude for workClaude for personal useClaude for higher educationClaude for K-12Claude for nonprofitsClaude for small businessBy typeAll resourcesCoursesTutorialsUse casesWebinarsBy productClaudeClaude CoworkClaude CodeClaude TagClaude PlatformHelp and docsFAQHelp Center (opens in new tab)Developer docs (opens in new tab)Developer blog (opens in new tab)© 2026 Anthropic PBCPrivacy choicesPrivacy policy (opens in new tab)Usage policy (opens in new tab)Language English
+This disclosure is made in the spirit of transparency advocated by the AI Fluency Framework and to acknowledge the evolving role of AI in educational content development and other creative and intellectual work.Introduction to AI FluencyIntroduction to AI FluencyThe AI Fluency FrameworkWhy do we need AI Fluency?The 4D FrameworkDeep Dive 1: What is Generative AI? (Part 1)Generative AI fundamentalsCapabilities & limitationsDelegationA closer look at DelegationProject planning and DelegationDescriptionA closer look at DescriptionDeep Dive 2: Effective prompting techniquesEffective prompting techniquesDiscernmentA closer look at DiscernmentThe Description-Discernment loopThe Description-Discernment loopDiligenceA closer look at DiligenceConclusion & badgeConclusionCourse quizQuizAdditional activitiesCompletion badgeClaude AcademyClaude Academy home pageLearn about AIAI FluencyHow AI worksCollaborating with AIBuilding human-agent teamsBuild with ClaudeHelp and docsFAQHelp Center (opens in new tab)Developer docs (opens in new tab)Developer blog (opens in new tab)By audienceClaude for workClaude for personal useClaude for higher educationClaude for K-12Claude for nonprofitsClaude for small businessUnified Claude for adminsBy typeAll resourcesCoursesTutorialsUse casesWebinarsBy productClaudeClaude CoworkClaude CodeClaude TagClaude PlatformTerms and policiesPrivacy policy (opens in new tab)Usage policy (opens in new tab)© 2026 Anthropic PBCPrivacy choicesLanguage English
```

### `openai-business-data`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1bvSMBPcH2WHBgnXp"}
- **Patch:** `snapshots/_diffs/openai-business-data.patch`

```diff
Index: snapshots/openai-business-data.txt
===================================================================
--- snapshots/openai-business-data.txt
+++ snapshots/openai-business-data.txt
@@ -1,1 +1,1 @@
-Skip to main contentResearchProductsBusinessDevelopersCompanyFoundation(opens in a new window)Log inTry ChatGPT(opens in a new window)ResearchProductsBusinessDevelopersCompanyFoundation(opens in a new window)Try ChatGPT(opens in a new window)LoginOpenAISafetyBusiness data privacy, security, and complianceTrust, security, and privacy are at the core of our mission at OpenAI. Your organization’s data always remains confidential, secure, and entirely owned by you—across ChatGPT Enterprise, ChatGPT Business, ChatGPT Edu, ChatGPT for Healthcare, ChatGPT for Teachers, and our API platform.OpenAI Trust Portal(opens in a new window)Enterprise privacy commitmentsOpenAI is trusted byOpenAI security and privacyWe don’t train our models on your organization’s data by default.By default, we do not use data from ChatGPT Enterprise, ChatGPT Business, ChatGPT Edu, ChatGPT for Healthcare, ChatGPT for Teachers, or our API platform—including inputs or outputs—for training or improving our models. Our models are trained on publicly available knowledge on the Internet, data provided through third-party partnerships, and information that our researchers provide or generate. If you are interested in helping us improve our models, you can do so through explicit opt-in⁠⁠⁠(opens in a new window) in the API dashboard.Learn how ChatGPT and our models are developed ↗ ⁠(opens in a new window)Your data is encrypted at rest and in transit between you and OpenAI, and between OpenAI and its service providers.Whether you’re sending inputs or receiving outputs, your business data remains protected from unauthorized access. We use strong, industry-standard cryptography to protect your data. This includes using AES-256 encryption at rest and TLS 1.2 or higher in transit.With Enterprise Key Management (EKM)⁠(opens in a new window), customers can control their own encryption keys, adding another layer of security and compliance.We offer data retention controls for qualifying organizations to help you stay compliant.Qualifying organizations are able to configure how long OpenAI retains business data, including opting for our zero data retention policy in the API platform.Learn more⁠⁠ about our data retention policies for ChatGPT Enterprise, Business, Edu, ChatGPT for Healthcare, and the API platform⁠⁠(opens in a new window).We build security into our products and infrastructure. Security starts at design. We embrace zero trust and defense in-depth approaches to guide our overall security program. Our software development lifecycle ensures we design and architect security into our products from inception, and we appropriately address risks to our supply chain. We implement layered security controls across our endpoints, infrastructure, networks, and applications. We also invest heavily in research and security for next-generation technologies, such as agents.We protect your data with thorough testing and monitoring.Our OpenAI security team has an on-call rotation 24/7 365 days of the year in case of potential security incidents, with automated alerts and manual investigation processes in place to address suspicious activity. OpenAI’s infrastructure undergoes regular audits, including red team and adversarial assessments, by independent third parties to ensure adherence to the highest security standards.Compliance and governanceWe adhere to industry standards and regulatory compliance requirements.OpenAI’s data protection practices support your compliance with GDPR, CCPA, and other privacy laws, and align with CSA STAR⁠⁠(opens in a new window), SOC 2 Type 2 Trust Services Criteria⁠⁠(opens in a new window), and ISO/IEC 27001⁠(opens in a new window), 27017⁠(opens in a new window), 27018⁠(opens in a new window), 27701⁠(opens in a new window) certifications. We offer a Bu

… truncated …
```

### `openai-dpa`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1dwz1kqsb1q4x2tKG"}
- **Patch:** `snapshots/_diffs/openai-dpa.patch`

```diff
Index: snapshots/openai-dpa.txt
===================================================================
--- snapshots/openai-dpa.txt
+++ snapshots/openai-dpa.txt
@@ -1,1 +1,1 @@
-Skip to main contentResearchProductsBusinessDevelopersCompanyFoundation(opens in a new window)Log inTry ChatGPT(opens in a new window)ResearchProductsBusinessDevelopersCompanyFoundation(opens in a new window)Try ChatGPT(opens in a new window)LoginOpenAISelect language…Updated: December 1, 2025OpenAI Data Processing AddendumDownload PDF(opens in a new window)Effective: January 1, 2026(View previous data processing addendum)This OpenAI Data Processing Addendum (“DPA”) supplements, and is incorporated into, the OpenAI Services Agreement (“Agreement”) governing use of the Services and is entered as of the Effective Date between the customer identified above (“Customer”) and OpenAI OpCo, LLC, on its behalf and on behalf of its Affiliates, as appropriate, unless Customer is based within a European Economic Area country or Switzerland, in which case it is entered into with OpenAI Ireland Ltd., on its behalf and on behalf of its Affiliates, as appropriate (“OpenAI”). Capitalized terms not defined in the DPA have the meanings provided in the Agreement. In this DPA, OpenAI and Customer are each referred to as a “Party” and collectively as the “Parties.” Customer represents it is lawfully able to enter into this Agreement and, if it is entering into the Agreement for an entity, that it has legal authority to bind that entity. By clicking “I agree,” accepting the Order Form, or using the Services, Customer agrees to this Agreement.1. Details.1.1 Scope and Roles. As part of providing the Services to the Customer under the Agreement, OpenAI may Process Customer Data on behalf of Customer. OpenAI acts as a Data Processor on the Customer’s behalf, and this DPA governs such Processing.1.2 Details of Processing. OpenAI will only Process Customer Data for the purposes of delivering the Services to Customer pursuant to the Agreement and this DPA. Details regarding the nature, duration, as well as the types of Customer Data and categories of Data Subjects involved, are set out in Schedule 1 (Details of Processing) to this DPA. OpenAI and Customer each agree to comply with their respective obligations under Data Protection Laws in connection with the Services.2. OpenAI Obligations.2.1 Customer Instructions. The Parties agree that this DPA, the Agreement (including the Order Form), and any instructions provided via the configuration tools and other tools within the Services made available by OpenAI within the Services, constitute Customer’s documented instructions regarding OpenAI’s processing of Customer Data (“Customer Instructions”). OpenAI will process Customer Data only in accordance with Customer Instructions, unless required to do so by applicable law to which OpenAI is subject, in which case OpenAI will inform Customer of this requirement prior to processing unless legally prohibited from doing so.2.2 Notices to Customer. OpenAI will promptly inform Customer in writing if, in OpenAI’s opinion, a Customer Instruction violates Data Protection Laws. OpenAI will, to the extent legally permitted, inform Customer if OpenAI receives a legally binding request for disclosure of Customer Data by a law enforcement authority.2.3 Confidentiality. OpenAI will ensure that all persons authorized by OpenAI to process Customer Data have committed themselves to confidentiality or are under an appropriate statutory obligation of confidentiality.2.4 Data Subject Requests. OpenAI will, to the extent legally permitted, inform Customer if OpenAI receives a request to exercise data subject rights pursuant to Data Protection Laws (“Data Subject Request”) in respect of Customer Data.  OpenAI will not respond to any such request without Customer’s prior written authorization, except that Customer authorizes OpenAI to redirect Data Subject Requests as necessary to allow Customer to respond directly

… truncated …
```

### `anthropic-regional-compliance`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1g4UjDhqTZN6FWCRe"}
- **Patch:** `snapshots/_diffs/anthropic-regional-compliance.patch`

```diff
Index: snapshots/anthropic-regional-compliance.txt
===================================================================
--- snapshots/anthropic-regional-compliance.txt
+++ snapshots/anthropic-regional-compliance.txt
@@ -1,3 +1,3 @@
-Skip to main contentProductProductsClaudeClaude CodeClaude CoworkClaude DuetClaude PlatformClaude TagMore from ClaudeSpecializedCapabilitiesExtensionsModelsProduct announcementIntroducing Claude DuetA research preview is available by waitlist today, starting with US Pro, Max, and Ultra subscribers.Claude SecurityClaude ScienceArtifactsDesignConnectorsPluginsSkillsClaude in ChromeClaude for Google WorkspaceClaude for Microsoft 365Mythos (including Fable)OpusSonnetHaikuImport to ClaudeDownload appsLogin (opens in new tab)DevelopersBuild withClaude CodeClaude PlatformClaude ShipCode ReviewManaged AgentsFor developersClaude AcademyCommunityDeveloper blogFeatured storyStripeStripe deploys Claude Code to 1,370 engineers with zero-configuration enterprise rolloutDeveloper docsConsoleEnterpriseProductsOverviewClaude Code for EnterpriseClaude PlatformClaude ShipSolutionsUse CasesDepartmentsIndustriesFeatured storyPalo Alto NetworksPalo Alto Networks accelerates secure software development with Claude and Google CloudAI AgentsCodingCommerceCustomer supportCybersecurityLegalSalesFinancial advisorsFinancial servicesGovernmentHealthcareHigher educationK-12 teachersLife sciencesManufacturingNonprofitsBrowse marketplaceCustomer storiesContact salesResourcesInsightsResourcesArticlesWebinarsCustomer storiesAnthropic newsGo furtherLearnEventsCommunityMarketplaceFeatured articleThe AI-native SDLC playbookHow to transform your software development lifecycle with AI—stage by stage.Claude AcademyCoursesTutorialsUse casesPricingPlansIndividualTeam & EnterpriseAPIHelp choosingNot sure which plan fits?Chat with a buying specialistLoginContact salesTry ClaudePlatform/Regional complianceExplore hereAsk questions about this pageCopy as markdownDeploy Claude confidently, wherever you areClaude is available globally with regional data residency and inference, comprehensive compliance certifications, and deployment across all major cloud platforms.Contact salesVisit Trust Center (opens in new tab)Built for regulated industries, worldwideTrusted  complianceOrganizations in highly regulated industries trust Claude to handle their most sensitive work while meeting strict regional compliance requirements.Flexible deploymentWhether you're a startup navigating your first audit or a Fortune 500 company with global operations, Claude’s deployment options meet you where you are.Safety-firstAnthropic's safety-first approach to AI extends to how we protect and process your data, from technical deployment to operational practices.Flexible deployment, data storage, and inference processingMeet your regional data residency and compliance requirements with Claude. Choose where your data is stored and processed. Available on AWS Bedrock, GCP Vertex, and Microsoft Foundry.Claude’s regional availabilityRegionAWS BedrockSpecifications (opens in new tab)GCP VertexSpecifications (opens in new tab)Microsoft FoundrySpecifications (opens in new tab)RegionAWS BedrockGCP VertexMicrosoft FoundryAsia-PacificAWS BedrockSpecifications (opens in new tab)IncludedGCP VertexSpecifications (opens in new tab)IncludedMicrosoft FoundrySpecifications (opens in new tab)Not includedCanadaAWS BedrockSpecifications (opens in new tab)IncludedGCP VertexSpecifications (opens in new tab)Not includedMicrosoft FoundrySpecifications (opens in new tab)Not includedEuropeAWS BedrockSpecifications (opens in new tab)IncludedGCP VertexSpecifications (opens in new tab)IncludedMicrosoft FoundrySpecifications (opens in new tab)Coming soonUnited StatesAWS BedrockSpecifications (opens in new tab)IncludedGCP VertexSpecifications (opens in new tab)IncludedMicrosoft FoundrySpecifications (opens in new tab)Included
+Skip to main contentProductProductsClaudeClaude CodeClaude CoworkClaude DuetCl

… truncated …
```

### `anthropic-certifications`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1i62k1UJwQCCvm3dG"}
- **Patch:** `snapshots/_diffs/anthropic-certifications.patch`

```diff
Index: snapshots/anthropic-certifications.txt
===================================================================
--- snapshots/anthropic-certifications.txt
+++ snapshots/anthropic-certifications.txt
@@ -1,1 +1,1 @@
-Skip to main contentAPI DocsRelease NotesContact SupportEnglishFrançaisDeutschBahasa IndonesiaItaliano日本語한국어PortuguêsPусский简体中文Español繁體中文EnglishAPI DocsRelease NotesContact SupportEnglishFrançaisDeutschBahasa IndonesiaItaliano日本語한국어PortuguêsPусский简体中文Español繁體中文EnglishSearch for articles...All CollectionsCommercial Customers Compliance Controls & CertificationsWhat Certifications has Anthropic obtained?What Certifications has Anthropic obtained? October 30, 2026This article is about our commercial products such as Claude for Work and the Anthropic API. For our consumer products such as Claude Free, Pro, Max, Ultra, and when accounts from those plans use Claude Code, see here. Anthropic is committed to the safety and security of our users' information and maintains the following compliance credentials:HIPAA-ready configuration (BAA available)ISO 27001:2022 (Information Security Management)ISO/IEC 42001:2023 (AI Management Systems)SOC 2 Type I & Type IIFor more information and to request copies of our compliance documentation, please visit our Trust Portal.Related ArticlesBusiness Associate Agreements (BAA) for Commercial CustomersI have a zero data retention agreement with Anthropic. What products does it apply to?Does Anthropic Act as a Data Processor or Controller?Anthropic Interviewer sessions completed after March 23, 2026Did this answer your question?Disappointed Reaction😞Neutral Reaction😐Smiley Reaction😃ProductResearchCompanyNewsCareersTerms of Service - ConsumerTerms of Service - CommercialPrivacy PolicyUsage PolicyResponsible Disclosure PolicyCompliance
+Skip to main contentAPI DocsRelease NotesContact SupportEnglishFrançaisDeutschBahasa IndonesiaItaliano日本語한국어PortuguêsPусский简体中文Español繁體中文EnglishAPI DocsRelease NotesContact SupportEnglishFrançaisDeutschBahasa IndonesiaItaliano日本語한국어PortuguêsPусский简体中文Español繁體中文EnglishSearch for articles...All CollectionsCommercial Customers Compliance Controls & CertificationsWhat Certifications has Anthropic obtained?What Certifications has Anthropic obtained? October 30, 2026This article is about our commercial products such as Claude for Work and the Anthropic API. For our consumer products such as Claude Free, Pro, Max, Ultra, and when accounts from those plans use Claude Code, see here. Anthropic is committed to the safety and security of our users' information and maintains the following compliance credentials:HIPAA-ready configuration (BAA available)ISO 27001:2022 (Information Security Management)ISO/IEC 42001:2023 (AI Management Systems)SOC 2 Type I & Type IIFor more information and to request copies of our compliance documentation, please visit our Trust Portal.Related ArticlesBusiness Associate Agreements (BAA) for Commercial CustomersI have a zero data retention agreement with Anthropic. What products does it apply to?Does Anthropic Act as a Data Processor or Controller?How does Anthropic Interviewer collect and use my data?Anthropic Interviewer sessions completed after March 23, 2026Did this answer your question?Disappointed Reaction😞Neutral Reaction😐Smiley Reaction😃ProductResearchCompanyNewsCareersTerms of Service - ConsumerTerms of Service - CommercialPrivacy PolicyUsage PolicyResponsible Disclosure PolicyCompliance
```

### `google-cloud-dpa`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1kB2jESTq5ehs2BQ9"}
- **Patch:** `snapshots/_diffs/google-cloud-dpa.patch`

```diff
Index: snapshots/google-cloud-dpa.txt
===================================================================
--- snapshots/google-cloud-dpa.txt
+++ snapshots/google-cloud-dpa.txt
@@ -134,9 +134,9 @@
 
 AI-assisted code refactoring, assessment, and transformation for legacy applications.
 
-Gemini for enterprise
+Gemini for business
 
-Enterprise-ready generative AI and agents to accelerate innovation across your organization.
+One universal agent for everyone at work. One governed platform to build on.
 
 AI Hypercomputer
 
@@ -182,18 +182,14 @@
 
 Build and manage agents that live across the entire customer lifecycle.
 
-Gemini for enterprise
+Gemini for business
 
-Unified agentic portfolio for your entire organization.
+One universal agent for everyone at work. One governed platform to build on.
 
 AI Commerce Search
 
 Google-quality search and product recommendations for retailers.
 
-Google Cloud with Gemini
-
-AI assistants for application development, coding, and more.
-
 Physical AI
 
 Simulate, train, and operate the next generation of robots, autonomous vehicles, industrial devices, and machines.
@@ -298,9 +294,9 @@
 
 Unified program and AI-powered tools for end-to-end cloud migration and modernization.
 
-Gemini for enterprise
+Gemini for business
 
-Enterprise-ready generative AI and agents to accelerate innovation across your organization.
+One universal agent for everyone at work. One governed platform to build on.
 
 AI Hypercomputer
 
@@ -416,13 +412,13 @@
 
 Featured Products
 
-Gemini for enterprise
+Gemini for business
 
-Secure platform to discover, create, run, and govern AI agents for employees.
+One universal agent for everyone at work. One governed platform to build on.
 
 Gemini platform
 
-Unified platform for ML models, generative AI, and agent building.
+Unified platform and API for ML models, generative AI, and agent building.
 
 Compute Engine
 
@@ -468,11 +464,11 @@
 
 Gemini platform
 
-Unified platform for ML models, generative AI, and agent building.
+Unified platform and API for ML models, generative AI, and agent building.
 
-Gemini for enterprise
+Gemini for business
 
-Secure platform to discover, create, run, and govern AI agents for employees.
+One universal agent for everyone at work. One governed platform to build on.
 
 Gemini for customer experience
 
@@ -1080,9 +1076,9 @@
 
 Build automations and applications on a unified platform.
 
-Gemini for enterprise
+Gemini for business
 
-Secure platform to discover, create, run, and govern AI agents for employees.
+One universal agent for everyone at work. One governed platform to build on.
 
 Google Workspace
 
@@ -1214,26 +1210,6 @@
 
 Service for centralized, application-consistent data protection.
 
-Web3
-
-Blockchain Node Engine
-
-Fully managed node hosting for developing on the blockchain.
-
-Blockchain RPC
-
-Enterprise-grade RPC for building on the blockchain.
-
-Web3
-
-Blockchain Node Engine
-
-Fully managed node hosting for developing on the blockchain.
-
-Blockchain RPC
-
-Enterprise-grade RPC for building on the blockchain.
-
 Pricing
 
 close
@@ -1484,7 +1460,7 @@
 
 Application Modernization with AI
 
-Gemini for enterprise
+Gemini for business
 
 AI Hypercomputer
 
@@ -1508,12 +1484,10 @@
 
 Gemini for customer experience
 
-Gemini for enterprise
+Gemini for business
 
 AI Commerce Search
 
-Google Cloud with Gemini
-
 Physical AI
 
 APIs and Applications
@@ -1566,7 +1540,7 @@
 
 Google Cloud Modernize
 
-Gemini for enterprise
+Gemini for business
 
 AI Hypercomputer
 
@@ -1624,7 +1598,7 @@
 
 Featured Products
 
-Gemini for enterprise
+Gemini for business
 
 Gemini platform
 
@@ -1652,7 +1626,7 @@
 
 Gemini platform
 
-Gemini for enterprise
+Gemini for business
 
 Gemini for customer experience
 
@@ -1974,7 +1948,7 @@
 
 AppSheet Automation
 
-Gemini for enterprise
+Gemini for business
 
 Google Workspace
 
@@ -2044,18 +2018,6 @@
 
 Backup and DR Service
 
-Web3
-
-Blockchain Node Engine
-
-Blockchain RPC
-
-Web3
-
-Blockc

… truncated …
```

### `google-cloud-ml-locations`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1nLFyRLSNHnLQc4fv"}
- **Patch:** `snapshots/_diffs/google-cloud-ml-locations.patch`

```diff
Index: snapshots/google-cloud-ml-locations.txt
===================================================================
--- snapshots/google-cloud-ml-locations.txt
+++ snapshots/google-cloud-ml-locations.txt
@@ -1,22 +1,22 @@
-Skip to main content
+Zum Hauptinhalt springen
 
-Documentation
+Dokumentation
 
 close
 
-Get Started
+Jetzt starten
 
-Get Started with Google Cloud
+Erste Schritte mit Google Cloud
 
-Product List
+Produktliste
 
 Cloud Customer Care
 
-Featured Products
+Vorgestellte Produkte
 
 Agent Platform
 
-Apigee API Management
+API-Verwaltung mit Apigee
 
 BigQuery
 
@@ -36,41 +36,41 @@
 
 Looker
 
-Cross-product Tools
+Produktübergreifende Tools
 
-Access and resources management
+Zugriffs- und Ressourcenverwaltung
 
-Costs and usage management
+Kosten- und Nutzungsmanagement
 
-Infrastructure as code
+Infrastruktur als Code
 
-SDK, languages, frameworks, and tools
+SDK, Sprachen, Frameworks und Tools
 
-Technology Areas
+Technologiebereiche
 
-AI and ML
+KI und ML
 
-Application development
+Anwendungsentwicklung
 
-Application hosting
+Anwendungshosting
 
 Compute
 
-Data analytics and pipelines
+Datenanalyse und Pipelines
 
-Databases
+Datenbanken
 
-Distributed, hybrid, and multicloud
+Verteilt, Hybrid und Multi-Cloud
 
-Industry solutions
+Branchenlösungen
 
 Migration
 
-Networking
+Netzwerk
 
-Observability and monitoring
+Beobachtbarkeit und Monitoring
 
-Security
+Sicherheit
 
 Storage
 
@@ -102,119 +102,119 @@
 
 한국어
 
-Sign in
+Anmelden
 
-Gemini Enterprise Agent Platform
+Gemini platform
 
-Start free
+Jetzt kostenlos testen
 
-Overview
+Übersicht
 
 Studio
 
-Agents
+Agenten
 
-Models
+Modelle
 
 Notebooks
 
-API reference
+API-Referenz
 
-Pricing
+Preise
 
 Agent Platform
 
-Generative AI
+Generative KI
 
-Engineering Blog
+Entwicklerblog
 
-Documentation
+Dokumentation
 
-More
+Mehr
 
-Overview
+Übersicht
 
 Studio
 
-Agents
+Agenten
 
-Models
+Modelle
 
 Notebooks
 
-API reference
+API-Referenz
 
-Pricing
+Preise
 
-More
+Mehr
 
-Engineering Blog
+Entwicklerblog
 
 Console
 
-Home
+Übersicht
 
-Platform overview
+Plattformübersicht
 
-Agent Platform documentation
+Dokumentation
 
 Studio
 
-Agents
+Agenten
 
-Models
+Modelle
 
 Notebooks
 
-API reference
+API-Referenz
 
-Resources
+Ressourcen
 
-All resources
+Alle Ressourcen
 
-Glossary
+Glossar
 
-Billing questions
+Fragen zur Abrechnung
 
-Agent Gateway regulatory compliance
+Einhaltung regulatorischer Anforderungen für KI-Agenten-Gateways
 
-Agent-related support and resources
-Quotas and system limitsSupported locationsGet help for agents
+Support und Ressourcen für Agenten
+Kontingente und SystemlimitsUnterstützte StandorteHilfe zu KI-Agenten erhalten
 
-Model-related support and resources
-Data residencyDeployment and endpoint locationsSupported capabilitiesThroughput quotaFrequently asked questions
+Modellbezogener Support und Ressourcen
+DatenstandortBereitstellungs- und EndpunktstandorteUnterstützte FunktionenDurchsatzkontingentHäufig gestellte Fragen
 
-Machine learning services
-LocationsQuotasTroubleshooting
+Dienste für das maschinelle Lernen
+StandorteKontingenteFehlerbehebung
 
-Support policy
-Shared responsibilityFramework support policySupported frameworksSecurity bulletinsService level agreementSecurity controls
+Supportrichtlinie
+Geteilte VerantwortungFramework-SupportrichtlinieUnterstützte FrameworksSicherheitsbulletinsService Level AgreementSicherheitskontrollen
 
 AI Agent Ecosystem Program
-OverviewPartners
+ÜbersichtPartner
 
-Agent Platform and zero data retention
+Agent Platform und keine Datenaufbewahrung
 
-Release notes
+Versionshinweise
 
-Name changes from Vertex AI
+Namensänderungen
 
-Pricing
-Agent PlatformGenerative AI
+Preise
+Agent PlatformGenerative KI
 
-Get Started
+Jetzt starten
 
-Get Started with Google Cloud
+Erste Schritte mit Google Cloud
 
-Product List
+Produktliste
 
 Cloud Customer Care
 
-Featured Products
+Vorgestellte Produkte
 
 Agent Platform
 
-Apigee API Management
+API-Verwaltung mit Api

… truncated …
```

### `microsoft-azure-openai-privacy`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1pTGF1T1TcaWyTrJ2"}
- **Patch:** `snapshots/_diffs/microsoft-azure-openai-privacy.patch`

```diff
Index: snapshots/microsoft-azure-openai-privacy.txt
===================================================================
--- snapshots/microsoft-azure-openai-privacy.txt
+++ snapshots/microsoft-azure-openai-privacy.txt
@@ -10,6 +10,8 @@
 
 More info about Internet Explorer and Microsoft Edge
 
+Documentation index: https://learn.microsoft.com/llms.txt
+
 Table of contents
 
 Exit editor mode
@@ -51,20 +53,24 @@
 Important
 Non-English translations are provided for convenience only. Please consult the EN-US version of this document for the definitive version.
 
-This article provides details regarding how data provided by you to Foundry Models sold by Azure in Microsoft Foundry are processed, used, and stored. A 'model sold by Azure' is an AI model designated and deployed as such in Foundry, and includes Azure OpenAI models. Models sold by Azure store and process data to provide the service and to monitor for uses that violate the applicable product terms. Please also see Microsoft Products and Services Data Protection Addendum, which governs data processing by Models sold by Azure. Foundry is an Azure service; learn more about applicable Azure compliance offerings.
+This article provides details regarding how data provided by you to Foundry Models sold by Azure in Microsoft Foundry are processed, used, and stored. A 'model sold by Azure' is an AI model designated and deployed as such in Foundry, and includes Azure OpenAI models. Models sold by Azure store and process data to provide the service and to monitor for uses that violate the applicable product terms. Please also see Microsoft Products and Services Data Protection Addendum (DPA), which governs data processing by Models sold by Azure. Foundry is an Azure service; learn more about applicable Azure compliance offerings.
 
 Important
-Your prompts (inputs) and completions (outputs), your embeddings, and your training data:
+Microsoft Foundry is a Microsoft Azure service. Accordingly, the service is subject to the DPA, and your prompts (inputs) and completions (outputs), your embeddings, and your training data:
 
-are NOT available to other customers.
-are NOT available to OpenAI or other providers of Models sold by Azure.
-are NOT used by providers of Models sold by Azure to improve their models or services.
-are NOT used to train any generative AI foundation models without your permission or instruction.
-Customer Data, Prompts, and Completions are NOT used to improve Microsoft or third-party products or services without your explicit permission or instruction.
+are NOT available to other customers,
+are NOT available to OpenAI or other providers of Models sold by Azure,
+are NOT used by providers of Models sold by Azure to improve their models or services,
+are NOT used to train any generative AI foundation models,
+are NOT used to improve Microsoft or third-party products or services,
 
-Your fine-tuned Models sold by Azure are available exclusively for your use.
-Foundry is an Azure service; Microsoft hosts the Models sold by Azure in Microsoft's Azure environment and Models sold by Azure do NOT interact with any services operated by providers of Models sold by Azure, for example, OpenAI (e.g. ChatGPT, or the OpenAI API).
+in each case, without your permission or instruction, including through the DPA or other explicit authorization. Your fine-tuned Models sold by Azure are available exclusively for your use unless you choose to make your fine-tuned models available.
+In addition:
 
+Microsoft hosts the Models sold by Azure in Microsoft's Azure environment;
+Models sold by Azure are distinct from any services operated by providers of Models sold by Azure, for example, OpenAI (e.g., ChatGPT, or the OpenAI API); and
+Microsoft Foundry data processing (including Models sold by Azure) is subject to the DPA, which contains your documented instructions to Microsoft.
+
 What data does Foundry process to provide Models sold by Azure?
 Foundry processes the following types of d

… truncated …
```

### `microsoft-dpa`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1rUobTb1mCaZAbrjY"}
- **Patch:** `snapshots/_diffs/microsoft-dpa.patch`

```diff
Index: snapshots/microsoft-dpa.txt
===================================================================
--- snapshots/microsoft-dpa.txt
+++ snapshots/microsoft-dpa.txt
@@ -33,7 +33,7 @@
 Software development companies
 Microsoft solution providers
 Services Provider License Agreement (SPLA)
-Microsoft Partner Network
+Microsoft AI Cloud Partner Program
 
 Find a Microsoft partner
 For SMBs
@@ -46,7 +46,7 @@
 
 Tools and resources
 Product fulfillment
-Volume Licensing Service Center (VLSC)
+Microsoft 365 admin center
 VLSC training and resources
 Business Center (for MPSA customers)
 Business Center training and resources
@@ -57,7 +57,7 @@
 Resources
 
 Contact a Volume Licensing Activation Center
-Access the Volume Licensing Service Center
+Microsoft 365 admin center
 Find training and resources for the VLSC
 Contact Support for the Volume Licensing Service Center
 
@@ -475,6 +475,14 @@
 
 Microsoft Product and Services Data Protection Addendum (WW)
 
+November
+01
+2026
+
+Arabic
+
+Microsoft Product and Services Data Protection Addendum (WW)
+
 May
 22
 2026
```

### `mistral-dpa`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1tWLU3W4hp8aKTXRW"}
- **Patch:** `snapshots/_diffs/mistral-dpa.patch`

```diff
Index: snapshots/mistral-dpa.txt
===================================================================
--- snapshots/mistral-dpa.txt
+++ snapshots/mistral-dpa.txt
@@ -1,1 +1,1 @@
-Legal CenterTermsAI GovernanceAI ModelsAI Systems Search... ⌘K TermsAI ModelsAI Systems Contents On this page Terms Get startedFor Consumers EU - Terms of ServiceROW - Terms of ServiceFor Commercial Customers Commercial Terms of ServiceAdditional Product TermsPartner-served deployment termsData Processing AddendumFor Partners Connectors termsFor Everyone Privacy PolicyUsage PolicyCookie PolicyLicense NoticeApplicant Privacy Policy Data Processing Addendum Effective: July 27, 2026 Versions This Data Processing Addendum (the “Data Processing Addendum” or the “DPA”) forms part of and supplements the Agreement entered into by and between Mistral AI and Customer as of the Effective Date. 1. DefinitionsFor the purposes of this Data Processing Addendum:(a) “Agreement” means the service agreement entered into by and between the Parties, governing the provision of the Mistral AI Products by Mistral AI to the Customer. The DPA is hereby incorporated to the Agreement by reference.(b) “Applicable Data Protection Law” means any applicable privacy, data security, or data protection law or regulation, including, to the extent applicable, Regulation (EU) 2016/679 of the European Parliament and of the Council of 27 April 2016 applicable since 25 May 2018 (the “GDPR”) and the California Consumer Privacy Act of 2018, as amended, and associated regulations promulgated thereunder (“CCPA”).(c) “Description of Processing” means the Description of Processing attached to the Data Processing Addendum available at https://legal.mistral.ai/terms/data-processing-addendum (as such URL may be updated by Mistral AI from time to time.(d) “International Data Transfer” means any transfer of Personal Data to a Restricted Country.(e) “Mistral AI Products” means the products and services provided by Mistral AI to the Customer under the Agreement.(f) “Personal Data” means any Customer Data that: (a) consists of “personal data” or “personal information” (or analogous variations of such terms) as defined under Applicable Data Protection Law, and (b) which Mistral AI Processes as a Processor, as further described in the Agreement.(g) “Process” or “Processing” means the processing of Personal Data as described in the Description of Processing.(h) “Restricted Country” means any country located outside of the European Economic Area (EEA) and that does not benefit from an adequacy decision from the European Commission.(i) “SCC” means the clauses annexed to the EU Commission Implementing Decision 2021/914 of June 4, 2021 on standard contractual clauses for the transfer of personal data to third countries pursuant to the GDPR, the text of which is available at: https://eur-lex.europa.eu/eli/dec_impl/2021/914/oj?uri=CELEX:32021D0914.(j) “Subprocessor” means any Processor appointed by Mistral AI to carry-out all or part of the Processing on behalf of the Customer.(k) “Trust Center” means the Mistral AI Trust Center available at https://trust.mistral.ai/ (as such URL may be updated by Mistral AI from time to time).The terms “Controller”, “Processor”, “Data Subjects”, and “Personal Data Breach”, (in each case, or analogous variations thereof as defined in Applicable Data Protection Law) as used in this Agreement will have the meanings in the Applicable Data Protection Law, and if not defined, then as defined under GDPR. The capitalized terms not defined herein shall have the meaning given in the Agreement.2. Role of the Parties and description of the Processing2.1 Role of the PartiesCustomer is the Controller of the Personal Data. Mistral AI Processes the Personal Data on behalf of Customer as a Processor.2.2 Description of the ProcessingA description of the Processing is available in the Description of Processing. Mistral AI may update the Description of the Processing from time to time to reflect new 

… truncated …
```

### `mistral-home`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1vY8d2q88QKKv7t7g"}
- **Patch:** `snapshots/_diffs/mistral-home.patch`

```diff
Index: snapshots/mistral-home.txt
===================================================================
--- snapshots/mistral-home.txt
+++ snapshots/mistral-home.txt
@@ -1,9 +1,5 @@
 Skip to content
 
-Get in touch
-
-Menu
-
 ResearchSovereign AI
 
 Cloud
@@ -16,86 +12,52 @@
 
 Try Vibe
 
-Why Sovereign AI
+Sovereign AIWhy Sovereign AIProducts
 
-Products
+MethodSovereign AI in practiceProducts
 
-Method
+Vibe
 
-Sovereign AI in practice
+Studio
 
-Inference
+ForgeCloudInferenceComputeCustomersEnergy & utilitiesManufacturingFinancial servicesPublic sectorCybersecurityAll customersCompanyBlogDocsAbout usCareersResearchSovereign AICloudCustomersCompanyWhy Sovereign AI
 
-Compute
-
-Energy & utilities
-
-Manufacturing
-
-Financial services
-
-Public sector
-
-Cybersecurity
-
-All customers
-
-Blog
-
-Docs
-
-About us
-
-Careers
-
-ResearchSovereign AICloudCustomersCompany
-
-Why Sovereign AI
-
 Products
 
-Method
+MethodSovereign AI in practice
 
-Sovereign AI in practice
+Vibe
 
-Inference
+Studio
 
-Compute
+ForgeInferenceComputeEnergy & utilitiesManufacturingFinancial servicesPublic sectorCybersecurityAll customersBlogDocsAbout usCareers
 
-Energy & utilities
+Get in touchStart building
 
-Manufacturing
+Vibe
 
-Financial services
+WorkCode
 
-Public sector
+Studio
 
-Cybersecurity
+APIAgentsAudioDocument AIWorkflowsApps
 
-All customers
+Pricing
 
-Blog
+Search Mistral website
 
-Docs
-
-About us
-
-Careers
-
-Get in touchStart building
-
-Studio
-
 Vibe
 
-Pricing
+Mistral Cloud
 
-Mistral is #1 in Sovereign AI.Mistral is #1 in Sovereign AI.
+Research
 
-Vibe for desktop
+Sovereign AI
 
-Try Vibe
+Mistral Discovery: Frontier AI in the hands of scientistsAll0Pages0Models0Customers0News0Loading...Unable to load search results.Try againNo resultsTry adjusting your search or filters to find what you are looking for.Mistral is #1 in Sovereign AI.Mistral is #1 in Sovereign AI.Mistral 5. Nano and Flash
 
+Mistral 5. Nano and Flash
+
 No one else should hold the strings to yourProcess knowledgeIntellectual propertyInventionDataCore product developmentQuality standardsDiscoveryProprietary AIPrivate code baseDecision logicEngineering practicesDesign tradeoffsMistral lets you decidehow AI works in your organization.Frontier open models
 
 Frontier open models
@@ -145,8 +107,22 @@
 
 Sovereign AILearn about AI dependencies, where control matters, and what it takes to stay sovereign.
 
-CloudAccess models, regional inference, and dedicated compute on Mistral infrastructure.Build with usCustomersPartnersBrandPricingDive deeperCodingDocument intelligenceSpeechApplied AI servicesAll use casesCompanyTerms of ServicePrivacy PolicyPrivacy choicesData processing agreementTrust CenterLegal noticeGet Mistral Vibe
+CloudAccess models, regional inference, and dedicated compute on Mistral infrastructure.Build with usCustomersPartnersBrandPricingDive deeperCodingDocument intelligenceSpeechApplied AI servicesAll use casesCompanyTerms of ServicePrivacy PolicyPrivacy choicesData processing agreementTrust CenterLegal noticeGet Mistral VibeDownload for macOSDownload for WindowsDownload for LinuxDownload for iOSDownload for Android
 
+macOS
+
+Windows
+
+Linux (AppImage)
+
+Linux (Debian, Ubuntu)
+
+iOS
+
+Android
+
+All platforms
+
 Mistral AI © 2026
 
 English
```

### `aws-bedrock-security`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1xaAhqSm4NGFRogTi"}
- **Patch:** `snapshots/_diffs/aws-bedrock-security.patch`

```diff
Index: snapshots/aws-bedrock-security.txt
===================================================================
--- snapshots/aws-bedrock-security.txt
+++ snapshots/aws-bedrock-security.txt
@@ -2,6 +2,10 @@
 
 Filter: All
 
+AWS sites
+
+AWS sites
+
 English
 
 Contact us
@@ -32,29 +36,29 @@
 
 Explore topics
 
-AWS re:Invent Livestream
+2026 re:Invent launches
 
-Go beyond watching with guided labs and live Q&A
+Every new service and feature from re:Invent 2026
 
-Build & Deploy AI Agents
+Build with Amazon Ergo
 
-88% of agent pilots stall. Learn what the rest do differently
+Fast, low cost frontier open weight model for agentic work
 
-Get started
+Now free on demand
 
-Sign up free, connect your coding agent, and start building
+Watch top curated sessions from anywhere in nine languages
 
-Data for agentic AI
+Automated reasoning
 
-The 7 essential data capabilities to scale agentic AI
+AWS Greenlight keeps agents within bounds and on task
 
-Analyst Report
+Shared knowledge for agents
 
-AWS named a Leader in the 2026 Gartner Magic Quadrant for SCPS
+Let agents understand how your business works with AWS Context
 
-AI for Small Businesses
+Missed re:Invent?
 
-Solutions designed for your business. Delivered by AWS Partners
+Stream keynotes and sessions on demand from re:Invent 2026
 
 News & announcements
 
@@ -136,19 +140,19 @@
 AWS Quick
 The AI assistant built only for work
 
-Transform
+AWS Transform
 Eliminate tech debt with agentic AI to modernize legacy systems and code
 
-Aurora
+Amazon Aurora
 Serverless relational database service for PostgreSQL, MySQL, and DSQL
 
 Amazon Bedrock
 The trusted platform to run inference and build agents at scale
 
-Amazon Connect Customer
-AI-native solution for delivering exceptional experiences across customer interactions
+Amazon Ergo
+A fast, cost-effective frontier open weight model for software engineering and agentic workflows
 
-EC2
+Amazon EC2
 Secure and resizable compute capacity for virtually any workload
 
 What’s new
```

### `infomaniak-trust`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs1zffsDyzkFYKj5ArH"}
- **Patch:** `snapshots/_diffs/infomaniak-trust.patch`

```diff
Index: snapshots/infomaniak-trust.txt
===================================================================
--- snapshots/infomaniak-trust.txt
+++ snapshots/infomaniak-trust.txt
@@ -1,1 +1,1 @@
-Our productsCollaborative toolsWeb & DomainsCloud ComputingEvents & MarketingStreamingkDrive Store, collaborate and share your fileskChat Communicate live with your teamsSwissTransfer Send your files up to 50 GB free of chargeCustom Brand Control the brand image of your productsMail Service Create your email addresses with your domainkMeet Organise your meetings online in complete securitykPaste Share and encrypt your sensitive informationChk Link reducer & QR code generatorCollaborative suiteDiscover the collaborative suitekSuite PROFor organisations that want to collaborate in a 100% sovereign ecosystemkSuite For individuals who want an ethical email address, drive and AI, free for lifeEuria, the ethical AI The sovereign AI assistant that respects privacy and the planet.Find the web hosting solution you needCompare our web hosting solutionsDomain Name Reserve your domain name at the best priceWeb Hosting Create your website with over 100 CMSCloud Server Power up your sites with guaranteed resourcesSSL Certificates Secure your websites with an EV or DV certificateSite Creator Create your website with easeWordpress Hosting Create your WordPress website easilyNode.js Hosting Create a dynamic, interactive site with Node.jsOptionsDomain Privacy Protect your domains’ private dataFastAnycast DNS Speed up your site access timesDynDNS Access your devices remotelyRenewal Warranty Secure your domains against loss and theftCloud servicesCloud ComputingBuild the cloud infrastructure that meets your needsCompare our solutionsPublic Cloud (IaaS) Create your projects in a high-end, ultra-competitive CloudVPS Cloud Create a Windows / Linux serverKubernetes Service Deploy containerised apps on a large scaleGPU Cloud Run your AI projects, perform intensive computations or rendering jobs using GPU machinesVPS Lite Create a Windows/Linux server at a low costDatabase Service Manage your databases with a managed solutionObject Storage Store and manage your files with an S3-compatible cloud solutionJelastic Cloud (PaaS) Create your own customised environmentsOther servicesAI Services Boost your productivity with our sovereign AISwiss Backup Back up your devices in the CloudNAS Synology Rent a NAS in our secure data centersVery High Availability Create a multi-data center infrastructure with customised SLAsHousing Install your servers in our data centersAuth Add a privacy-friendly login method to your appsInfomaniak Events, the independent local events portalOnline ticketing service with a wide choice of concerts, shows and events.Discover all the eventsTicketing Create your ticketing service and sell ticketsAccess Control Control access to your events with easeGuest manager Automate your event invitationsNewsletter Send your newsletters at competitive pricesRadio Streaming Create and broadcast your own live radio station onlineVideo-Streaming Create and broadcast live events and TV onlineVOD & AOD service Host and broadcast your recordings without limitsResourcesDocumentationGuides & tutorialsAPI documentationSpecial offersGet started for freeStudent programmeBecome an affiliatePartner programmeFind a partnerBecome a partnerInfomaniak AcademySupport & contactContact SupportPremium support - 24/7Contact our sales departmentHiring an expertMigrate to InfomaniakInvestorsAbout usInfomaniak’s valuesResponsibility, Social and LocalDigital sovereigntyLong-term commitmentAbout InfomaniakAbout usGovernanceInfomaniak is recruitingPress and communicationBlog and newsImpact report 2024Your securityData confidentialityBug Bounty ProgramTrust centerInfrastructuresData centersGet started for freeLog inTrust centerOverviewSecurity through total controlLearn more about how we put security, confidentiality and compliance at the heart of our services to ensure your data is prot

… truncated …
```

### `huggingface-security`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs22hTWukEZy8F4Yvro"}
- **Patch:** `snapshots/_diffs/huggingface-security.patch`

```diff
Index: snapshots/huggingface-security.txt
===================================================================
--- snapshots/huggingface-security.txt
+++ snapshots/huggingface-security.txt
@@ -1,4 +1,4 @@
-Hugging Face Search models, datasets, users... Ctrl K Models Datasets Spaces Buckets Docs Enterprise Pricing More Website Tasks HuggingChat Collections Languages Organizations Community Blog Posts Daily Papers Hardware Learn Discord Forum GitHub Solutions Team & Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Hub documentation Security Hub 🏡 View all docsAWS Trainium & InferentiaAccelerateBitsandbytesCLIChat UIDataset viewerDatasetsDeploying on AWSDiffusersGoogle CloudGoogle TPUsGradioHubHub Python LibraryHuggingface.jsInference Endpoints (dedicated)Inference ProvidersKernelsLeRobotLeaderboardsLightevalMicrosoft AzureOpenEnvOptimumPEFTReachy MiniSafetensorsSentence TransformersTRLTasksText Embeddings InferenceTokenizersTrackioTransformersTransformers.jsXetsmolagentstimm Search documentation ARENESFRIDJAKOPTRUTRVIZH API docs 🤗 Hugging Face Hub Team & Enterprise Plans Single Sign-On (SSO) Audit Logs Storage Regions Data Studio for Private datasets Resource Groups (Access Control) Advanced Compute Options Advanced Security Tokens Management Service Accounts Publisher Analytics Gating Group Collections Network Security Download Analytics Rate Limits Blog Articles Nightwatch PRO Plan Repositories Getting Started with Repositories Repository Settings Storage Limits Storage Backend (Xet) Local Cache Pull Requests & Discussions Notifications Collections Webhooks GitHub Actions Notebooks Next Steps Licenses Models The Model Hub Model Cards Eval Results Leaderboard Data Gated Models Pre-Release Model Pages Uploading Models Downloading Models Integrated Libraries Model Widgets Model Inference Models Download Stats Model Release Checklist Hardware Local Apps Frequently Asked Questions Advanced Topics Datasets Datasets Overview Dataset Cards Gated Datasets Uploading Datasets Uploading Datasets (for LLMs) Downloading Datasets Streaming Datasets Integrated Libraries Data Studio Agent Traces Datasets Download Stats Spaces Spaces Overview Spaces GPU Upgrades Spaces ZeroGPU Spaces Dev Mode Spaces Disk Usage & Storage Spaces Custom Domain Spaces as MCP servers Spaces as Agent Tools Spaces as API Endpoints Gradio Spaces Streamlit Spaces Static HTML Spaces Docker Spaces Embed your Space Run Spaces with Docker Spaces Configuration Reference Sign-In with HF button Featured Spaces Spaces Changelog Advanced Topics Storage Buckets new Migration Guide Access Patterns S3 Compatibility Bucket Integrations Bucket Security Container Images new Access Control Jobs Jobs Overview Quickstart Pricing and Billing Manage Jobs Configuration Using Docker images Serve Models Train Models Examples & Tutorials Process Large Datasets Schedule Jobs Webhook Automation Reference Agents Agents Overview Hugging Face CLI for AI Agents Hugging Face MCP Server Hugging Face Agent Skills Building agents with the HF SDK Local Agents with llama.cpp Agent Libraries Session Traces Format Other Organizations Billing Security User Access Tokens Trusted Publishers (CI/CD) Two-Factor Authentication Passkeys Git over SSH Signing Commits with GPG Single Sign-On (SSO) Advanced Access Control (Resource Groups) Programmatic User Access Control Management Removing Sensitive Data Malware Scanning Pickle Scanning Secrets Scanning Protect AI JFrog Moderation Paper Pages Academia Hub Blog Articles Search Digital Object Identifier (DOI) Hub API Endpoints OAuth / Sign in with HF Join the Hugging Face community and get access to the augmented documentation experience Collaborate on models, datasets and Spaces Faster examples with accelerated inference Switch between documentation themes Sign Up to get started
+Hugging Face Search models, datasets, users... Ctrl K Models Datasets Spaces Buckets Docs Enterprise Pricing More Websit

… truncated …
```

### `cohere-trust`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs24ikToCvcYLdgutwm"}
- **Patch:** `snapshots/_diffs/cohere-trust.patch`

```diff
Index: snapshots/cohere-trust.txt
===================================================================
--- snapshots/cohere-trust.txt
+++ snapshots/cohere-trust.txt
@@ -202,9 +202,6 @@
 Vulnerability Management
 
 Vulnerability and Patch Management Policy
-
-Third-Party Penetration Test
-
 Incident Response
 
 Incident Response Plan Testing
@@ -325,9 +322,6 @@
 Vulnerability and Patch Management Policy
 A Vulnerability Management and Patch Management Policy outlines the processes to efficiently respond to identified vulnerabilities.
 
-Third-Party Penetration Test
-A 3rd party is engaged to conduct a network and application penetration test of the production environment at least annually. Critical and high-risk findings are tracked through resolution.
-
 Incident Response
 
 Incident Response Plan Testing
```

### `cohere-enterprise-data`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs26mXhHme7BFDZ4HYJ"}
- **Patch:** `snapshots/_diffs/cohere-enterprise-data.patch`

```diff
Index: snapshots/cohere-enterprise-data.txt
===================================================================
--- snapshots/cohere-enterprise-data.txt
+++ snapshots/cohere-enterprise-data.txt
@@ -1,1 +1,1 @@
-Skip to contentProductsProductsSolutionsSolutionsResourcesResourcesBlogBlogResearchResearchCompanyCompanySign inRequest a demoPlatformNorthEnterprise-ready AI for businessCompassIntelligent search and discoveryModel VaultDedicated model inference platformNorth CapabilitiesAgentsAutomationsSkillsLibrariesModelsCommandGenerative language modelsTranscribeSpeech recognition modelNorth Small TranslateMachine translation modelParseNewDocument parsing modelEmbedNewSemantic representation modelRerankNewRetrieval optimization modelModels OverviewProductProducts OverviewTotal Cost of AI OwnershipPricingFeaturedNorth 2: Cohere's latest platform update — with 15+ new featuresDeployPrivate DeploymentsOn-prem or isolated VPCsSecurityProtect your data at every stageSee deployment optionsBy IndustryFinancial ServicesPublic SectorTechnologyTelecommunicationsEnergy and UtilitiesHealthcareLife SciencesManufacturingFeaturedModel Vault provides fully-isolated, performant inference with Saas simplicityInsightsCustomer StoriesFor DevelopersDevelopersModels OverviewDocsDiscordLLM UniversityConnectPartnersEventsWebinarsMerch StoreFeaturedAda finds the right ingredients for faster, more efficient AI agentsBlogThe latest news, launches, and insightsRead moreCohere Expands Its Sovereign AI Platform with AISLE and cubicCohere to acquire AISLE to advance cyber-resilient sovereign AINorth 2: Enterprise AI without compromisesResearchCohere LabsCohere’s ML research labExplorationsFuture(s) of WorkHow will AI change the way we work?Aya ModelsMultilingual AI at scaleAll PapersInitiativesOpen Science CommunityChampioning global, open scienceCatalyst GrantsSupporting impactful ML endeavorsResourcesBlogHugging FaceEventsFeaturedThe future of work debate has an evidence problemAboutCareersNewsroomProductsSolutionsResourcesBlogResearchCompanySign inRequest a demoPlatformNorthEnterprise-ready AI for businessCompassIntelligent search and discoveryModel VaultDedicated model inference platformNorth CapabilitiesAgentsAutomationsSkillsLibrariesModelsCommandGenerative language modelsTranscribeSpeech recognition modelNorth Small TranslateMachine translation modelParseNewDocument parsing modelEmbedNewSemantic representation modelRerankNewRetrieval optimization modelModels OverviewProductProducts OverviewTotal Cost of AI OwnershipPricingFeaturedNorth 2: Cohere's latest platform update — with 15+ new featuresDeployPrivate DeploymentsOn-prem or isolated VPCsSecurityProtect your data at every stageSee deployment optionsBy IndustryFinancial ServicesPublic SectorTechnologyTelecommunicationsEnergy and UtilitiesHealthcareLife SciencesManufacturingFeaturedModel Vault provides fully-isolated, performant inference with Saas simplicityInsightsCustomer StoriesFor DevelopersDevelopersModels OverviewDocsDiscordLLM UniversityConnectPartnersEventsWebinarsMerch StoreFeaturedAda finds the right ingredients for faster, more efficient AI agentsBlogThe latest news, launches, and insightsRead moreCohere Expands Its Sovereign AI Platform with AISLE and cubicCohere to acquire AISLE to advance cyber-resilient sovereign AINorth 2: Enterprise AI without compromisesResearchCohere LabsCohere’s ML research labExplorationsFuture(s) of WorkHow will AI change the way we work?Aya ModelsMultilingual AI at scaleAll PapersInitiativesOpen Science CommunityChampioning global, open scienceCatalyst GrantsSupporting impactful ML endeavorsResourcesBlogHugging FaceEventsFeaturedThe future of work debate has an evidence problemAboutCareersNewsroomReady to put AI to work?Request a demoPlatformsNorthCompassProduct OverviewModelsCommandTranscribeEmbedRerankAyaParseNorth Small TranslateModels OverviewCustomizationPricingIndustriesFinancial ServicesPublic SectorTelecommunicationsTechnologyEnergy and UtilitiesHealthcar

… truncated …
```

### `exoscale-compliance`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs28nq6VykPyCP7Kia7"}
- **Patch:** `snapshots/_diffs/exoscale-compliance.patch`

```diff
Index: snapshots/exoscale-compliance.txt
===================================================================
--- snapshots/exoscale-compliance.txt
+++ snapshots/exoscale-compliance.txt
@@ -66,7 +66,7 @@
 
 Object Storage
 
-Object StorageS3-compatible storage across 8 European zones
+Object StorageS3-compatible storage across 9 European zones
 
 Archival StorageNewCold archives and long-term backups
 
@@ -112,6 +112,8 @@
 
 VPCNewVirtual Private Cloud: subnets, routing, Security Groups
 
+Private ConnectDedicated link from your infrastructure
+
 DNS and Content Delivery
 
 DNSAnycast resolution at low latency
@@ -124,7 +126,7 @@
 
 IAMRoles, API keys and fine-grained access control
 
-Audit TrailsA record of every action taken on your account
+Audit TrailA record of every action taken on your account
 
 EncryptionEncryption at rest and in transit
 
@@ -362,7 +364,7 @@
 
 Object Storage
 
-Object StorageS3-compatible storage across 8 European zones
+Object StorageS3-compatible storage across 9 European zones
 
 Archival StorageNewCold archives and long-term backups
 
@@ -420,6 +422,8 @@
 
 VPCNewVirtual Private Cloud: subnets, routing, Security Groups
 
+Private ConnectDedicated link from your infrastructure
+
 DNS and Content Delivery
 
 DNSAnycast resolution at low latency
@@ -438,7 +442,7 @@
 
 IAMRoles, API keys and fine-grained access control
 
-Audit TrailsA record of every action taken on your account
+Audit TrailA record of every action taken on your account
 
 EncryptionEncryption at rest and in transit
 
@@ -847,6 +851,8 @@
 
 VPCNew
 
+Private Connect
+
 DNS
 
 CDN
@@ -857,7 +863,7 @@
 
 IAM
 
-Audit Trails
+Audit Trail
 
 Encryption
```

### `exoscale-ai`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2Aq6nDQPoh7t7VuDv"}
- **Patch:** `snapshots/_diffs/exoscale-ai.patch`

```diff
Index: snapshots/exoscale-ai.txt
===================================================================
--- snapshots/exoscale-ai.txt
+++ snapshots/exoscale-ai.txt
@@ -66,7 +66,7 @@
 
 Object Storage
 
-Object StorageS3-compatible storage across 8 European zones
+Object StorageS3-compatible storage across 9 European zones
 
 Archival StorageNewCold archives and long-term backups
 
@@ -112,6 +112,8 @@
 
 VPCNewVirtual Private Cloud: subnets, routing, Security Groups
 
+Private ConnectDedicated link from your infrastructure
+
 DNS and Content Delivery
 
 DNSAnycast resolution at low latency
@@ -124,7 +126,7 @@
 
 IAMRoles, API keys and fine-grained access control
 
-Audit TrailsA record of every action taken on your account
+Audit TrailA record of every action taken on your account
 
 EncryptionEncryption at rest and in transit
 
@@ -362,7 +364,7 @@
 
 Object Storage
 
-Object StorageS3-compatible storage across 8 European zones
+Object StorageS3-compatible storage across 9 European zones
 
 Archival StorageNewCold archives and long-term backups
 
@@ -420,6 +422,8 @@
 
 VPCNewVirtual Private Cloud: subnets, routing, Security Groups
 
+Private ConnectDedicated link from your infrastructure
+
 DNS and Content Delivery
 
 DNSAnycast resolution at low latency
@@ -438,7 +442,7 @@
 
 IAMRoles, API keys and fine-grained access control
 
-Audit TrailsA record of every action taken on your account
+Audit TrailA record of every action taken on your account
 
 EncryptionEncryption at rest and in transit
 
@@ -763,6 +767,8 @@
 
 VPCNew
 
+Private Connect
+
 DNS
 
 CDN
@@ -773,7 +779,7 @@
 
 IAM
 
-Audit Trails
+Audit Trail
 
 Encryption
```

### `ovhcloud-ai-endpoints`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2CrekYmDgxDHqtXXg"}
- **Patch:** `snapshots/_diffs/ovhcloud-ai-endpoints.patch`

```diff
Index: snapshots/ovhcloud-ai-endpoints.txt
===================================================================
--- snapshots/ovhcloud-ai-endpoints.txt
+++ snapshots/ovhcloud-ai-endpoints.txt
@@ -1,4 +1,4 @@
-For AI agents: the complete documentation index is available at https://docs.ovhcloud.com/en/llms.txt, the full documentation bundle is available at https://docs.ovhcloud.com/en/llms-full.txt, and this page is available as Markdown at https://docs.ovhcloud.com/en/guides/public-cloud/ai-machine-learning/ai-endpoints-capabilities.md.Skip to content>DOCS_Developer HubToolsSDKsThe official clients: Python, Go, Node.js, OKMSCLIThe ovhcloud command line, for every productTerraformThe OVH provider, your infrastructure as codeBuild with AIPlaygroundLabs(opens in a new tab)DocumentationEN🇫🇷 Français🇬🇧 English🇩🇪 Deutsch🇪🇸 Español🇮🇹 Italiano🇵🇱 Polski🇵🇹 PortuguêsAppearanceSystemLightDarkConsole(the OVHcloud Console, opens in a new tab)Developer HubSDKsCLITerraformBuild with AIPlaygroundLabs(opens in a new tab)DocumentationMenuOn this pageHome›Public Cloud›AI›AI Endpoints›Key concepts›AI Endpoints - Features, Capabilities and LimitationsAI Endpoints - Features, Capabilities and Limitations View as MarkdownSave as PDFAsk AIFind out about current features, capabilities and limitations of AI EndpointsInfo
+For AI agents: the complete documentation index is available at https://docs.ovhcloud.com/en/llms.txt, the full documentation bundle is available at https://docs.ovhcloud.com/en/llms-full.txt, and this page is available as Markdown at https://docs.ovhcloud.com/en/guides/public-cloud/ai-machine-learning/ai-endpoints-capabilities.md.Skip to content>DOCS_Developer HubToolsSDKsThe official clients: Python, Go, Node.js, OKMSCLIThe ovhcloud command line, for every productTerraformThe OVH provider, your infrastructure as codeBuild with AIPlaygroundLabs(opens in a new tab)DocumentationEN🇫🇷 Français🇬🇧 English🇩🇪 Deutsch🇪🇸 Español🇮🇹 Italiano🇵🇱 Polski🇵🇹 PortuguêsAppearanceSystemLightDarkConsole(the OVHcloud Console, opens in a new tab)Developer HubSDKsCLITerraformBuild with AIPlaygroundLabs(opens in a new tab)DocumentationMenuOn this pageDocumentation›AI›AI Endpoints›AI Endpoints - Features, Capabilities and LimitationsAI Endpoints - Features, Capabilities and Limitations View as MarkdownSave as PDFAsk AIFind out about current features, capabilities and limitations of AI EndpointsInfo
 AI Endpoints is covered by the OVHcloud Public Cloud Special Conditions (see Appendix 10 – "Specific Conditions – AI Endpoints").
 Introduction
 AI Endpoints is a serverless platform provided by OVHcloud that offers easy access to a selection of world-renowned, pre-trained AI models. The platform is designed to be simple, secure, and intuitive, making it an ideal solution for developers who want to enhance their applications with AI capabilities without extensive AI expertise or concerns about data privacy.
@@ -40,4 +40,4 @@
 Please feel free to send us your questions, feedback, and suggestions regarding AI Endpoints:
 
 In the #ai-endpoints channel of the OVHcloud Discord server, where you can engage with the community and OVHcloud team members.
-Was this page helpful?YesNoEdit this pageLast updated: November 10, 2026Previous pageAI EndpointsNext pageAI Endpoints - Structured OutputSearch⌘KDocumentationWelcomeProduct changelogE-Learning & certificationsMigrationSupportWebmailBare Metal CloudDedicated ServersKey ConceptsBare Metal 3-AZ Region - Service presentationOVHcloud Control Panel for Kimsufi & So you Start Dedicated ServersShared responsibility for Dedicated ServersUnderstanding the dedicated server boot processWhat is Encryption at Rest on a dedicated server?Encryption at Rest requirements and limitationsEncryption at Rest on dedicated servers: FAQGetting StartedHow to get started with a dedicated serverHow to get started with a Kimsufi, So you Start or Rise dedicated serverHow to get started with SSH connectionsHow to Create SSH K

… truncated …
```

### `deepl-infrastructure`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2Eth6VfBigdnPW6jL"}
- **Patch:** `snapshots/_diffs/deepl-infrastructure.patch`

```diff
Index: snapshots/deepl-infrastructure.txt
===================================================================
--- snapshots/deepl-infrastructure.txt
+++ snapshots/deepl-infrastructure.txt
@@ -1,1 +1,1 @@
-DeepL for AI agentsDeepL Translation Flow: New AI-powered workflows for key use cases and integrationsThe ROI of AI-native translationBuilding for Europe’s sovereignty needsWhat MCP changes about enterprise softwareDeepL is now available in Microsoft Copilot, ChatGPT and Claude via MCPProductsDeepL TranslatorTranslate securely, efficiently, and accuratelyDeepL WriteEnhance your writing and adapt to your audienceDeepL VoiceConverse across languages in real timeDeepL IntegrationsCombine Language AI with essential productivity toolsOverviewSolutionsEnterpriseEnterprise overviewEnterprise security & trustMarket-leading QualityCustomization HubDeepL on AWS MarketplaceNewUse casesDocument translationCustomer supportInternal communicationMarketingGlobal expansionTeamsLocalizationLegalMarketing & CommunicationsCustomer ServiceSalesBusiness OperationsIndustryLegal & professional servicesRetail & e-commerceManufacturingGovernmentFinancial servicesPharma & life sciencesHealthcareISV & technologyContact salesDevelopersDeepL for DevelopersDocumentationAPI referenceCommunityFree API KeyPricingAppsNewAppsDesktop appBrowser extensionMobile appsVoice Desktop AppNewExplore all appsIntegrationsAI agentsMicrosoft WordGoogle WorkspaceMicrosoft 365ResourcesLearnBlogCustomer storiesEvents & WebinarsDeepL AcademyReports & guidesThe Case for Specialist AIDeepL Spring Event HubGet supportHelp CenterApps and integrationsBecome a PartnerLog inStart free trialMenuIntroducing Aure v2: Our fastest real-time AI voice translation modelTry it nowBack to blogWe’re expanding DeepL’s data infrastructure – here’s what’s changing and whyBy DeepL TeamLast updated: April 23, 2026In this postWhat’s changingWhat doesn’t changeWhy we’ve made this changeEnabling greater choice for customersBuilt in Europe, for global trustGlobal scale and performance require global data infrastructure. We are expanding DeepL’s data infrastructure and adding AWS as a sub-processor, to align with DeepL’s growth and deliver the performance all of our customers expect. We know this raises important questions about customer data, where it’s stored and how it’s controlled. This update explains what’s changing, what isn’t, and how your data remains protected when using DeepL.What’s changingIn order to bring DeepL to more customers worldwide, this is what we’re changing:We will no longer process data exclusively within EuropeWe are adding AWS as a sub-processor to support global scale and performanceThis ensures that DeepL delivers low-latency and real-time performance, everywhere in the world.What doesn’t changeWhat absolutely does not change is the way that we protect customer data, and the control that our customers have over who can access it.DeepL remains the data processor. We have added AWS as a sub-processor to our services providing the necessary infrastructure for global scale. AWS will not control or access customer data in any usable form. Your data is encrypted in transit and at rest, and we do not use customer data from paid services to train our AI models.Our security features are designed to give you full control over your data. With Bring Your Own Key (BYOK) encryption, you generate and manage your own encryption keys, and you can revoke access to your data at any time. Once you remove your key, your data is completely out of reach of DeepL and any infrastructure partner we work with.DeepL will continue to comply with all of the strict data privacy and security standards that we do today. These include the C5 Type 2 attestation from Germany’s Federal Office for Information Security, the United States Health Insurance Portability and Accountability Act (HIPAA), GDPR, ISO 27001 and SOC 2 Type 2. We are trusted to handle data for Europe and the world’s public services and most sen

… truncated …
```

### `deepl-pro-security`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2Gvj7owngQWMunwpq"}
- **Patch:** `snapshots/_diffs/deepl-pro-security.patch`

```diff
Index: snapshots/deepl-pro-security.txt
===================================================================
--- snapshots/deepl-pro-security.txt
+++ snapshots/deepl-pro-security.txt
@@ -1,2 +1,2 @@
-DeepL for AI agentsDeepL Translation Flow: New AI-powered workflows for key use cases and integrationsThe ROI of AI-native translationBuilding for Europe’s sovereignty needsWhat MCP changes about enterprise softwareDeepL is now available in Microsoft Copilot, ChatGPT and Claude via MCPProductsDeepL TranslatorTranslate securely, efficiently, and accuratelyDeepL WriteEnhance your writing and adapt to your audienceDeepL VoiceConverse across languages in real timeDeepL IntegrationsCombine Language AI with essential productivity toolsOverviewSolutionsEnterpriseEnterprise overviewEnterprise security & trustMarket-leading QualityCustomization HubDeepL on AWS MarketplaceNewUse casesDocument translationCustomer supportInternal communicationMarketingGlobal expansionTeamsLocalizationLegalMarketing & CommunicationsCustomer ServiceSalesBusiness OperationsIndustryLegal & professional servicesRetail & e-commerceManufacturingGovernmentFinancial servicesPharma & life sciencesHealthcareISV & technologyContact salesDevelopersDeepL for DevelopersDocumentationAPI referenceCommunityFree API KeyPricingAppsNewAppsDesktop appBrowser extensionMobile appsVoice Desktop AppNewExplore all appsIntegrationsAI agentsMicrosoft WordGoogle WorkspaceMicrosoft 365ResourcesLearnBlogCustomer storiesEvents & WebinarsDeepL AcademyReports & guidesThe Case for Specialist AIDeepL Spring Event HubGet supportHelp CenterApps and integrationsBecome a PartnerLog inStart free trialMenuIntroducing Aure v2: Our fastest real-time AI voice translation modelTry it nowSecure and compliant Language AI for business communicationDeepL ensures your business data remains protected with enterprise-grade security and compliance. Our advanced encryption and adherence to global regulations provide peace of mind, enabling confident multilingual communication across borders. Contact salesStart free trialTrusted by over 200,000 businesses globallySuperior data safety with industry-leading infrastructureDeepL oversees the AI development process, ensuring security and compliance across every step.Visit our Trust Center to access documents and reports and to learn more about DeepL's data privacy, security, and compliance measures.Visit our Trust CenterRigorous regulatory compliance and data protectionDeepL adheres to the GDPR—one of the strictest data protection and privacy laws worldwide—ensuring your data remains protected and compliant.SOC 2 Type IICertified for security, availability, and confidentiality.Download the audit verdictGDPR complianceWe fully align with EU data protection laws.View data privacy informationRegular penetration testingBoth internal and external experts continually assess our systems.Download our security assessmentContact sales See pricing Enterprise-grade data encryption, handling, and controlYour data is kept safe with advanced encryption, secure handling, and full control at every stage.
+DeepL for AI agentsDeepL Translation Flow: New AI-powered workflows for key use cases and integrationsThe ROI of AI-native translationGavin Mee appointed Chief Commercial Officer at DeepL Building for Europe’s sovereignty needsWhat MCP changes about enterprise softwareProductsDeepL TranslatorTranslate securely, efficiently, and accuratelyDeepL VoiceConverse across languages in real timeDeepL WriteEnhance your writing and adapt to your audienceDeepL IntegrationsCombine Language AI with essential productivity toolsOverviewSolutionsEnterpriseEnterprise overviewEnterprise security & trustMarket-leading QualityCustomization HubDeepL on AWS MarketplaceNewUse casesDocument translationCustomer supportInternal communicationMarketingGlobal expansionTeamsLocalizationLegalMarketing & CommunicationsCustomer ServiceSalesBusiness OperationsIndustryLegal & professional servicesRetail & e-commerceManufa

… truncated …
```

### `owasp-llm01-prompt-injection`

- **Confidence:** low
- **Dependent pages:** `ai-security-risks`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2JxW9ofYiQo2SofUt"}
- **Patch:** `snapshots/_diffs/owasp-llm01-prompt-injection.patch`

```diff
Index: snapshots/owasp-llm01-prompt-injection.txt
===================================================================
--- snapshots/owasp-llm01-prompt-injection.txt
+++ snapshots/owasp-llm01-prompt-injection.txt
@@ -1,6 +1,6 @@
 Skip to content
 
-Join us in London, Black Hat Week on 12/9/2026 – Agentic AI Security Summit Europe 2026
+Join us at RSA Conference 2027 – GenAI Agentic AI Security Summit 2027
 
 |
```

### `owasp-llm06-excessive-agency`

- **Confidence:** low
- **Dependent pages:** `ai-security-risks`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Cibs2Lz3Y1iKrMY38jAWu"}
- **Patch:** `snapshots/_diffs/owasp-llm06-excessive-agency.patch`

```diff
Index: snapshots/owasp-llm06-excessive-agency.txt
===================================================================
--- snapshots/owasp-llm06-excessive-agency.txt
+++ snapshots/owasp-llm06-excessive-agency.txt
@@ -1,6 +1,6 @@
 Skip to content
 
-Join us in London, Black Hat Week on 12/9/2026 – Agentic AI Security Summit Europe 2026
+Join us at RSA Conference 2027 – GenAI Agentic AI Security Summit 2027
 
 |
```

## Fetch failures

These sources kept their previous snapshot (`change: kept`). Vendor refresh (T18) and `last_verified` bumps skip them — do not leave rows to rot.

### `eur-lex-ai-act-de`

- **HTTP:** 202
- **Error:** HTTP 202 Accepted after 3 attempts (tried 3 URLs; last: https://eur-lex.europa.eu/eli/reg/2024/1689/oj/deu/pdf)
- **Consecutive failures:** 1
- **Last ok:** 2026-12-02T01:17:11.455Z
- **Vendor:** (none)
- **Dependent pages:** `eu-ai-act-swiss-exporters`, `ai-procurement-checklist`
- **Configured fallbacks:** `https://eur-lex.europa.eu/legal-content/DE/TXT/PDF/?uri=CELEX:32024R1689`, `https://eur-lex.europa.eu/eli/reg/2024/1689/oj/deu/pdf`
- **Hint:** add a `fallback_urls` entry in `data/sources.json`, or seed manually: `npm run snapshot:sources -- --id=eur-lex-ai-act-de --seed-file=<path>`

### `eur-lex-ai-act-en`

- **HTTP:** 202
- **Error:** HTTP 202 Accepted after 3 attempts (tried 3 URLs; last: https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng/pdf)
- **Consecutive failures:** 1
- **Last ok:** 2026-12-02T01:17:14.770Z
- **Vendor:** (none)
- **Dependent pages:** `eu-ai-act-swiss-exporters`
- **Configured fallbacks:** `https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32024R1689`, `https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng/pdf`
- **Hint:** add a `fallback_urls` entry in `data/sources.json`, or seed manually: `npm run snapshot:sources -- --id=eur-lex-ai-act-en --seed-file=<path>`

## Editor checklist

- [ ] Read each patch and rationale above
- [ ] Update affected DE markdown bodies where obligations/dates/terms changed
- [ ] Confirm `last_verified` after human verification (not auto-bumped for material)
- [ ] Request lawyer re-review (T29) if the page previously carried a badge
- [ ] Review `data/vendors.json` claim cells and sources
- [ ] Confirm `last_checked` and leave unverified cells as `{ value: null, source_url: null }` when evidence is weak
- [ ] For each fetch failure: try a browser-reachable alternate URL as `fallback_urls`, or seed a local snapshot
- [ ] Confirm skipped vendors (`vendors_skipped` in `_act.json`) are not silently stale

