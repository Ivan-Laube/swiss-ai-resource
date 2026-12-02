# Material source changes (2026-12)

Automated T17/T18 brief from the monthly source job. **Not legal advice.**
Review the diffs, update DE cornerstone prose and/or vendor table cells as needed, then merge.
Merging clears the lawyer review badge on affected DE pages (if set).

## Affected pages

- `ai-procurement-checklist` — sources: `anthropic-ai-fluency`, `edoeb-ki-und-datenschutz`, `eur-lex-ai-act-de`
- `ai-security-risks` — sources: `bacs-ceo-betrug`, `bacs-meldepflicht`, `bacs-woche-2024-14-deepfake-chef`, `bacs-woche-2026-04-dringende-ueberweisung`, `owasp-llm01-prompt-injection`, `owasp-llm06-excessive-agency`
- `eu-ai-act-swiss-exporters` — sources: `consilium-digital-omnibus-ai`, `eur-lex-ai-act-de`, `eur-lex-ai-act-en`
- `ndsg-ai-basics` — sources: `edoeb-ki-und-datenschutz`
- `us-hosted-llms-ndsg` — sources: `dpf-participant-list`

## Vendor table

Material vendor sources triggered structured field extraction into `data/vendors.json`.
Review proposed claim cells before merge. Identity fields (`id` / `name` / `website`) are never auto-changed.

- `aleph-alpha`
  - sources: `aleph-alpha-pga`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zSH4R5XpCW3Ypvv8E"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zSH4R5XpCW3Ypvv8E"}
- `anthropic`
  - sources: `anthropic-certifications`, `anthropic-regional-compliance`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zUKM4iDbJtknbkj4u"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zUKM4iDbJtknbkj4u"}
- `aws-bedrock`
  - sources: `aws-bedrock-security`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zWMdchaJX7oJxo7Z7"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zWMdchaJX7oJxo7Z7"}
- `cohere`
  - sources: `cohere-enterprise-data`, `cohere-trust`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zYPAuF4hbmKsG2b5k"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zYPAuF4hbmKsG2b5k"}
- `deepl`
  - sources: `deepl-infrastructure`, `deepl-pro-security`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zaSgz986tXdi9wEJy"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zaSgz986tXdi9wEJy"}
- `exoscale`
  - sources: `exoscale-ai`, `exoscale-compliance`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zcVDjNckerBVqMGL2"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zcVDjNckerBVqMGL2"}
- `google-cloud`
  - sources: `google-cloud-dpa`, `google-cloud-ml-locations`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zeWXNYi16SiW3VU85"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zeWXNYi16SiW3VU85"}
- `huggingface`
  - sources: `huggingface-security`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zgXowc2xXVF7iTN7u"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zgXowc2xXVF7iTN7u"}
- `ibm-watsonx`
  - sources: `ibm-watsonx-home`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1ziZrX4Stt2rLoQi7d"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1ziZrX4Stt2rLoQi7d"}
- `infomaniak`
  - sources: `infomaniak-trust`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zkbddYnLd8tx6jq1y"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zkbddYnLd8tx6jq1y"}
- `microsoft-azure`
  - sources: `microsoft-azure-openai-privacy`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1znyWHtqk5xDoLizY7"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1znyWHtqk5xDoLizY7"}
- `mistral`
  - sources: `mistral-home`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zq7VNscWU9rdJGPkA"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zq7VNscWU9rdJGPkA"}
- `openai`
  - sources: `openai-business-data`, `openai-dpa`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zs9Y1JrKEwTQXVN8Y"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zs9Y1JrKEwTQXVN8Y"}
- `ovhcloud`
  - sources: `ovhcloud-ai-endpoints`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zuE44bC6GmXfmg6Ge"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zuE44bC6GmXfmg6Ge"}
- `swisscom-ai`
  - sources: `swisscom-ai-platform`
  - fields changed: (no claim fields changed)
  - extract error: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zwEr8V3WMTNzDCPoy"}
  - extract rationale: Parse/API failure; no field patches applied: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zwEr8V3WMTNzDCPoy"}

## Per-source classifications

### `edoeb-ki-und-datenschutz`

- **Confidence:** low
- **Dependent pages:** `ndsg-ai-basics`, `ai-procurement-checklist`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yEj1gr3pTaKYuiZjp"}
- **Patch:** `snapshots/_diffs/edoeb-ki-und-datenschutz.patch`

```diff
Index: snapshots/edoeb-ki-und-datenschutz.txt
===================================================================
--- snapshots/edoeb-ki-und-datenschutz.txt
+++ snapshots/edoeb-ki-und-datenschutz.txt
@@ -1,1 +1,1 @@
-Zum Hauptinhalt springenAlle Schweizer BundesbehördenSprach Dropdown Deutsch ausgewähltDEFRITENEidgenössischer Datenschutz- und Öffentlichkeitsbeauftragter  (EDÖB) Eidgenössischer Datenschutz- und Öffentlichkeitsbeauftragter (EDÖB) Eidgenössischer Datenschutz- und Öffentlichkeitsbeauftragter  (EDÖB) SucheSucheFAQMeldeportaleKontaktVeröffentlicht am 24. September 2025KI und DatenschutzKünstliche Intelligenz durchdringt auch in der Schweiz in rasch zunehmendem Ausmass das Leben der Bevölkerung. Der EDÖB weist darauf hin, dass das Schweizer Datenschutzgesetz (DSG) auf KI-gestützte Datenbearbeitungen direkt anwendbar ist.Das Datenschutzgesetz des Bundes (DSG) ist technologieneutral formuliert und demzufolge auch auf den Einsatz von KI-gestützten Datenbearbeitungen direkt anwendbar, weshalb der EDÖB die Hersteller, Anbieter und Verwender entsprechender Applikationen auf die gesetzliche Pflicht hinweist, bereits bei der Entwicklung neuer Technologien und bei der Planung ihres Einsatzes sicherzustellen, dass die betroffenen Personen über ein möglichst hohes Mass an informationeller Selbstbestimmung und Privatsphäre verfügen.Transparente Information Angesichts des durch das DSG definierten Rechtsrahmens müssen Hersteller, Anbieter und Verwender von KI-Systemen den Zweck, die Funktionsweise und die Datenquellen der auf KI beruhenden Datenbearbeitungen transparent ausweisen. Das gesetzliche Recht der betroffenen Personen auf Transparenz ist eng verbunden mit deren Anspruch, einer automatischen Datenbearbeitung zu widersprechen oder zu verlangen, dass automatisierte Einzelentscheidungen von einem Menschen überprüft werden.Beim Einsatz intelligenter Sprachmodelle, die direkt mit Benutzerinnen und Benutzern kommunizieren, haben Letztere das Recht zu erfahren, ob und inwieweit sie mit einer Maschine korrespondieren und ob die von ihnen eingegebenen Daten zur Verbesserung der selbstlernenden Programme oder zu weiteren Zwecken weiterverwendet werden. Auch die Verwendung von Programmen, welche die Verfälschung von Gesichtern, Bildern oder Sprachnachrichten von identifizierbaren Personen ermöglichen, muss stets deutlich erkennbar sein – soweit sie sich im konkreten Fall nicht ohnehin aufgrund strafrechtlicher Verbote als gänzlich unrechtmässig erweist.Schutz der GrundrechteKI-gestützte Datenbearbeitungen mit hohen Risiken sind datenschutzrechtlich dem Grundsatz nach zulässig, erfordern aber angemessene Massnahmen zum Schutz der potenziell betroffenen Personen. Darum verlangt das DSG bei hohen Risiken eine sog. «Datenschutz-Folgenabschätzung». Anwendungen, die auf eine Aushöhlung der vom DSG geschützten Privatsphäre und informationellen Selbstbestimmung abzielen, sind datenschutzrechtlich verboten. Gemeint sind insbesondere KI-basierte Datenbearbeitungen, die in autoritär regierten Staaten zu beobachten sind, wie die flächendeckende Gesichtserkennung in Echtzeit oder die umfassende Observation und Bewertung der Lebensführung, das sog. «Social Scoring».Siehe auch:Künstliche Intelligenz (KI) im Alltag - Konkrete BeispieleKünstliche Intelligenz (KI) durchdringt sämtliche Lebensbereiche: Sie kann Fachbeiträge oder persönliche Briefe schreiben, Bewerbungsdossiers erstellen und auswerten, Gesundheitsdaten überwachen und die Zufuhr von Medikamenten steuern, die Liebe fürs Leben finden – oder gar ersetzen.Mehr über «Künstliche Intelligenz (KI) im Alltag - Konkrete Beispiele»Meldungen zum Thema KIMitteilung16. Oktober 2026Cyber Security Month - Generative KI am Arbeitsplatz: Datenschutzherausforderungen – Gemeinsame Kampagne des EDÖB und des BACSIm Rahmen des Cyber Security Month, der sich dem Einsatz von KI am Arbeitsplatz widmet, haben der EDÖB und das Bundesamt für Cybersicherheit (BACS) gemeinsam eine Kampagne lanciert, um für die wichti

… truncated …
```

### `dpf-participant-list`

- **Confidence:** low
- **Dependent pages:** `us-hosted-llms-ndsg`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yGjZXMuA5nwJ3PDWp"}
- **Patch:** `snapshots/_diffs/dpf-participant-list.patch`

```diff
Index: snapshots/dpf-participant-list.txt
===================================================================
--- snapshots/dpf-participant-list.txt
+++ snapshots/dpf-participant-list.txt
@@ -189,19 +189,19 @@
 Latest News
 
 Press Release
-FTC Staff Warn Marketers of Healthcare Plans and Lead Generators Not to Deceive Consumers about the Terms of the Advertised Plans
+FTC Finalizes Order Resolving Antitrust Concerns Stemming from Beretta, Ruger Stock Purchase Deal
 
-October 29, 2026
+November 25, 2026
 
 View News and Events
 
 Upcoming Event
 
-Nov05
+Dec10
 
-Nineteenth Annual Microeconomics Conference
+Understanding the Take It Down Act
 
-Thursday, November 5, 2026 - Friday, November 6, 2026
+Thursday, December 10, 2026 | 1:00PM
 
 View more Events
 
@@ -409,6 +409,32 @@
 
 Privacy and Security
 
+Privacy and Security Menu
+
+Privacy and Security
+
+Children's Privacy
+
+Health Privacy
+
+Consumer Privacy
+
+Credit Reporting
+
+Data Security
+
+Gramm-Leach-Bliley Act
+
+Red Flags Rule
+
+Data Privacy Framework
+
+Privacy Shield
+
+U.S.-EU Safe Harbor Framework
+
+Tech
+
 If you work for a business looking to transfer data between the EU and the United States, the FTC has resources to point you in the right direction. On July 17, 2023, the European Commission issued an adequacy decision on the EU-U.S. Data Privacy Framework (DPF). This new voluntary Framework, which replaces the Privacy Shield program, provides a mechanism for companies to transfer personal data from the EU to the United States in a privacy-protective way consistent with EU law. To join the Data Privacy Framework, a company must self-certify to the Department of Commerce that it complies with the Data Privacy Framework Principles. A participating company’s failure to comply with the Principles may violate Section 5 of the FTC Act’s prohibition on unfair and deceptive acts. The FTC is committed to vigorous enforcement of the DPF Principles, and works with privacy authorities in the EU to protect consumer privacy on both sides of the Atlantic. For more information, including how to join, visit the Data Privacy Framework Program. The Data Privacy Framework site also features a searchable list of participating businesses.
 
 Plain Language Guidance
@@ -549,10 +575,6 @@
 Cases
 Google, Inc., In the Matter of
 Cases
-ExpatEdge Partners, LL
-Cases
-Onyx Graphics, Inc.
-Cases
 World Innovators, Inc., In the Matter of
 Cases
 Progressive Gaitways LL
@@ -561,6 +583,10 @@
 Cases
 Collectify LL
 Cases
+ExpatEdge Partners, LL
+Cases
+Onyx Graphics, Inc.
+Cases
 Best Priced Brands, LLC, et al.
 Federal Register Notices
```

### `eur-lex-ai-act-de`

- **Confidence:** low
- **Dependent pages:** `eu-ai-act-swiss-exporters`, `ai-procurement-checklist`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yJoKwmcHdZQL3kpqN"}
- **Patch:** `snapshots/_diffs/eur-lex-ai-act-de.patch`

```diff
Index: snapshots/eur-lex-ai-act-de.txt
===================================================================
--- snapshots/eur-lex-ai-act-de.txt
+++ snapshots/eur-lex-ai-act-de.txt
@@ -1,3907 +1,4917 @@
-Verordnung - EU - 2024/1689 - EN - EUR-Lex
+×
 
+Skip to main content
+
+Log in
+
+My EUR-Lex
+
+My EUR-Lex
+
+Sign in
+
+Register
+
+My recent searches (0)
+
+English
+
+English
+
+Select your language
+
+Official EU languages:
+
+bgбългарски
+
+esEspañol
+
+csČeština
+
+daDansk
+
+deDeutsch
+
+etEesti keel
+
+elΕλληνικά
+
+enEnglish
+
+frFrançais
+
+gaGaeilge
+
+hrHrvatski
+
+itItaliano
+
+lvLatviešu valoda
+
+ltLietuvių kalba
+
+huMagyar
+
+mtMalti
+
+nlNederlands
+
+plPolski
+
+ptPortuguês
+
+roRomână
+
+skSlovenčina
+
+slSlovenščina
+
+fiSuomi
+
+svSvenska
+
+EUR-Lex
+
+Access to European Union law
+
+<a href="https://eur-lex.europa.eu/content/help/eurlex-content/experimental-features.html" target="_blank">More about the experimental features corner</a>
+
+Experimental features
+
+×
+
+Choose the experimental features you want to try
+
+Do you want to help improving EUR-Lex ? This is a list of experimental features that you can enable. These features are still under development; they are not fully tested, and might reduce EUR-Lex stability. Don't forget to give your feedback!
+
+ 
+Warning! Experimental feature conflicts detected.
+
+Replacement of CELEX identifiers by short titles - experimental feature. It replaces clickable CELEX identifiers of treaties and case-law by short titles.
+
+Visualisation of document relationships. It displays a dynamic graph with relations between the act and related documents. It is currently only available for legal acts.
+
+Deep linking. It enables links to other legal acts referred to within the documents. It is currently only available for documents smaller than 900 KB.
+
+Apply
+
+EUR-Lex
+
+Access to European Union law
+
 This document is an excerpt from the EUR-Lex website
 
-1. EUROPA
-2. EUR-Lex home
-3. Verordnung - EU - 2024/1689 - EN - EUR-Lex
+You are here
 
-- Help
-- Print
+EUROPA
 
+EUR-Lex home
+
+Verordnung - EU - 2024/1689 - EN - EUR-Lex
+
+Help
+
+Print
+
 Menu
 
+EU law
+
+Treaties
+Treaties currently in force
+Founding Treaties
+Accession Treaties
+Other treaties and protocols
+Chronological overview
+
+Legal acts
+Consolidated texts
+International agreements
+Preparatory documents
+EFTA documents
+Lawmaking procedures
+Summaries of EU legislation
+Browse by EU institutions
+European Parliament
+European Council
+Council of the European Union
+European Commission
+Court of Justice of the European Union
+European Central Bank
+European Court of Auditors
+European Economic and Social Committee
+European Committee of the Regions
+
+Browse by EuroVoc
+
+EU case-law
+
+Case-law
+Reports of cases
+Directory of case-law
+
+Official Journal
+
+Access to the Official Journal
+Official Journal L series daily view
+Official Journal C series daily view
+Browse the Official Journal
+Legally binding printed editions
+Browse by Official Journal Special Edition
+
+National law and case-law
+
+National transposition
+National case-law
+JURE case-law
+
+Information
+
+Themes in focus
+EUR-Lex developments
+Statistics
+ELI register
+What is ELI?
+ELI background
+Why implement ELI?
+Countries implementing ELI
+Testimonials
+How to implement ELI
+Glossary
+
+EU budget online
+
+Quick search
+
+Use quotation marks to search for an "exact phrase". Append an asterisk (*) to a search term to find variations of it (transp*, 32019R*). Use a question mark (?) instead of a single character in your search term to find variations of it (ca?e finds case, cane, care).
+
+ 
+
+ 
 Search tips
 
-Need more search options? Use the Advanced search
+Need more search options? Use the
 
-Document 32024R1689
+Advanced search
 
-- Help
-- Print
+Document 32024R1689
 
-Regulation (EU) 2024/1689 of the European Parliament and of the Council of 13 June 2024 laying down harmonised rules on artificial intelligence an

… truncated …
```

### `eur-lex-ai-act-en`

- **Confidence:** low
- **Dependent pages:** `eu-ai-act-swiss-exporters`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yLpNHDkXa65xdPWub"}
- **Patch:** `snapshots/_diffs/eur-lex-ai-act-en.patch`

```diff
Index: snapshots/eur-lex-ai-act-en.txt
===================================================================
--- snapshots/eur-lex-ai-act-en.txt
+++ snapshots/eur-lex-ai-act-en.txt
@@ -1,3907 +1,4919 @@
-Regulation - EU - 2024/1689 - EN - EUR-Lex
+×
 
+Skip to main content
+
+Log in
+
+My EUR-Lex
+
+My EUR-Lex
+
+Sign in
+
+Register
+
+My recent searches (0)
+
+English
+
+English
+
+Select your language
+
+Official EU languages:
+
+bgбългарски
+
+esEspañol
+
+csČeština
+
+daDansk
+
+deDeutsch
+
+etEesti keel
+
+elΕλληνικά
+
+enEnglish
+
+frFrançais
+
+gaGaeilge
+
+hrHrvatski
+
+itItaliano
+
+lvLatviešu valoda
+
+ltLietuvių kalba
+
+huMagyar
+
+mtMalti
+
+nlNederlands
+
+plPolski
+
+ptPortuguês
+
+roRomână
+
+skSlovenčina
+
+slSlovenščina
+
+fiSuomi
+
+svSvenska
+
+EUR-Lex
+
+Access to European Union law
+
+<a href="https://eur-lex.europa.eu/content/help/eurlex-content/experimental-features.html" target="_blank">More about the experimental features corner</a>
+
+Experimental features
+
+×
+
+Choose the experimental features you want to try
+
+Do you want to help improving EUR-Lex ? This is a list of experimental features that you can enable. These features are still under development; they are not fully tested, and might reduce EUR-Lex stability. Don't forget to give your feedback!
+
+ 
+Warning! Experimental feature conflicts detected.
+
+Replacement of CELEX identifiers by short titles - experimental feature. It replaces clickable CELEX identifiers of treaties and case-law by short titles.
+
+Visualisation of document relationships. It displays a dynamic graph with relations between the act and related documents. It is currently only available for legal acts.
+
+Deep linking. It enables links to other legal acts referred to within the documents. It is currently only available for documents smaller than 900 KB.
+
+Apply
+
+EUR-Lex
+
+Access to European Union law
+
 This document is an excerpt from the EUR-Lex website
 
-1. EUROPA
-2. EUR-Lex home
-3. Regulation - EU - 2024/1689 - EN - EUR-Lex
+You are here
 
-- Help
-- Print
+EUROPA
 
+EUR-Lex home
+
+Regulation - EU - 2024/1689 - EN - EUR-Lex
+
+Help
+
+Print
+
 Menu
 
+EU law
+
+Treaties
+Treaties currently in force
+Founding Treaties
+Accession Treaties
+Other treaties and protocols
+Chronological overview
+
+Legal acts
+Consolidated texts
+International agreements
+Preparatory documents
+EFTA documents
+Lawmaking procedures
+Summaries of EU legislation
+Browse by EU institutions
+European Parliament
+European Council
+Council of the European Union
+European Commission
+Court of Justice of the European Union
+European Central Bank
+European Court of Auditors
+European Economic and Social Committee
+European Committee of the Regions
+
+Browse by EuroVoc
+
+EU case-law
+
+Case-law
+Reports of cases
+Directory of case-law
+
+Official Journal
+
+Access to the Official Journal
+Official Journal L series daily view
+Official Journal C series daily view
+Browse the Official Journal
+Legally binding printed editions
+Browse by Official Journal Special Edition
+
+National law and case-law
+
+National transposition
+National case-law
+JURE case-law
+
+Information
+
+Themes in focus
+EUR-Lex developments
+Statistics
+ELI register
+What is ELI?
+ELI background
+Why implement ELI?
+Countries implementing ELI
+Testimonials
+How to implement ELI
+Glossary
+
+EU budget online
+
+Quick search
+
+Use quotation marks to search for an "exact phrase". Append an asterisk (*) to a search term to find variations of it (transp*, 32019R*). Use a question mark (?) instead of a single character in your search term to find variations of it (ca?e finds case, cane, care).
+
+ 
+
+ 
 Search tips
 
-Need more search options? Use the Advanced search
+Need more search options? Use the
 
-Document 32024R1689
+Advanced search
 
-- Help
-- Print
+Document 32024R1689
 
-Regulation (EU) 2024/1689 of the European Parliament and of the Council of 13 June 2024 laying down harmonised rules on artificial intelligence an

… truncated …
```

### `consilium-digital-omnibus-ai`

- **Confidence:** low
- **Dependent pages:** `eu-ai-act-swiss-exporters`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yNovfeJLKQttsFSAC"}
- **Patch:** `snapshots/_diffs/consilium-digital-omnibus-ai.patch`

```diff
Index: snapshots/consilium-digital-omnibus-ai.txt
===================================================================
--- snapshots/consilium-digital-omnibus-ai.txt
+++ snapshots/consilium-digital-omnibus-ai.txt
@@ -728,7 +728,7 @@
 
 15/04/2026
 
-Intric
+Inter Ikea Systems BV
 
 KOKALARI Arba
 
@@ -738,7 +738,7 @@
 
 15/04/2026
 
-Inter Ikea Systems BV
+Intric
 
 MCNAMARA Michael
```

### `anthropic-ai-fluency`

- **Confidence:** low
- **Dependent pages:** `ai-procurement-checklist`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yQqTsWpQVauCg1roS"}
- **Patch:** `snapshots/_diffs/anthropic-ai-fluency.patch`

```diff
Index: snapshots/anthropic-ai-fluency.txt
===================================================================
--- snapshots/anthropic-ai-fluency.txt
+++ snapshots/anthropic-ai-fluency.txt
@@ -1,200 +1,26 @@
-Header Navigation
+Claude AcademyExploreWebinarsLoadingAcademy/CoursesCoursesAI Fluency: Framework and foundationsLearn to collaborate with AI effectively, efficiently, ethically, and safely using the 4D framework: Delegation, Description, Discernment, and Diligence.14 lessons4 hr1 quizCompletion badgeStart courseSign in to save progress14 lessons · 1 quizAI Fluency: Framework and foundationsWhat you’ll learnBy the end of this course, you’ll be able toExplain what AI Fluency means and why it matters for collaborating with AI effectively, efficiently, ethically, and safelyApply the 4D framework of Delegation, Description, Discernment, and Diligence to your AI interactionsDistinguish Automation, Augmentation, and Agency as three ways of engaging with AIDescribe how generative AI and large language models work, including their key capabilities and limitationsMake strategic Delegation decisions using Problem Awareness, Platform Awareness, and Task DelegationCommunicate clearly with AI through Product, Process, and Performance Description and foundational prompting techniquesEvaluate AI outputs, processes, and behavior critically and refine results through the Description-Discernment loopPractice Creation, Transparency, and Deployment Diligence to take responsibility for AI-assisted workAt Anthropic, we believe that empowering people with AI, and ensuring that AI makes safe contributions to society, requires engaging with a wide range of human perspectives and experiences. Responsible AI development and engagement isn't something any single discipline or viewpoint can fully address. It demands collaborative approaches that span a wide range of technical, creative, business, scientific, and educational domains. That's why we partnered with educators who bring complementary expertise to create this foundational course on AI collaboration.
+This course is the result of a long partnership between Anthropic and professors Rick Dakan from Ringling College of Art and Design and Joseph Feller from University College Cork. Rick and Joe developed the AI Fluency Framework in 2023-2024, based on their research exploring how AI tools like Claude were transforming creative and business processes. When we saw the framework, we immediately recognized a shared vision: helping people interact with AI effectively and responsibly, beyond just “cool prompts.” Their framework offered exactly the kind of multidisciplinary perspective we believe is essential for navigating AI’s impact on society.
+The AI Fluency Framework they created — four interconnected competencies (Delegation, Description, Discernment, and Diligence) — enables more effective, efficient, ethical, and safe human-AI collaboration, regardless of which new AI models or tools emerge. We collaborated to develop this course based on their framework, bringing together our collective expertise in AI systems, education, creativity, and business innovation. The work was supported in part by the Higher Education Authority (Ireland) through the National Forum for the Enhancement of Teaching and Learning.
+This framework has already informed undergraduate and postgraduate courses at both Ringling College and University College Cork, as well as staff training initiatives and community outreach events. Now, we’re excited to share these insights more broadly through this open online course.
+Our goal is to make AI Fluency accessible and useful to everyone, no matter what stage of AI expertise you find yourself at. We hope you find it valuable in navigating the evolving landscape of AI collaboration.
+About this course
 
-Anthropic Academy
+About this course(opens in new tab)
+Meet your instructors(opens in new tab)
+How we used AI in building the course(opens in new tab)
 
-Cou

… truncated …
```

### `openai-business-data`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1ySt1QmqmpYK82n4ce"}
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
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yUsoz2jLRZa8FfAjJ"}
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
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yWtMPynrc6b7PVBcH"}
- **Patch:** `snapshots/_diffs/anthropic-regional-compliance.patch`

```diff
Index: snapshots/anthropic-regional-compliance.txt
===================================================================
--- snapshots/anthropic-regional-compliance.txt
+++ snapshots/anthropic-regional-compliance.txt
@@ -1,3 +1,3 @@
-Skip to main contentProductProductsClaudeClaude CodeClaude CoworkClaude DuetClaude PlatformClaude TagSpecializedClaude SecurityClaude ScienceCapabilitiesArtifactsDesignConnectorsPluginsSkillsExtensionsClaude in ChromeClaude for Google WorkspaceClaude for Microsoft 365ModelsMythos (including Fable)OpusSonnetHaikuImport to ClaudeDownload appsLogin (opens in new tab)DevelopersBuild withClaude CodeClaude PlatformManaged AgentsFor developersClaude AcademyCommunityDeveloper blogDeveloper docsConsoleEnterpriseEnterpriseOverviewClaude Code for EnterpriseClaude PlatformUse CasesAI AgentsCodingCommerceDepartmentsCustomer supportCybersecurityLegalSalesIndustriesFinancial advisorsFinancial servicesGovernmentHealthcareHigher educationK-12 teachersLife sciencesNonprofitsBrowse marketplaceCustomersContact salesResourcesInsightsResourcesArticlesWebinarsCustomer storiesMarketplaceAnthropic newsLearnClaude AcademyCoursesTutorialsUse casesConnectEventsCommunityPricingOverviewAPILoginContact salesTry ClaudePlatform/Regional complianceExplore hereAsk questions about this pageCopy as markdownDeploy Claude confidently, wherever you areClaude is available globally with regional data residency and inference, comprehensive compliance certifications, and deployment across all major cloud platforms.Contact salesVisit Trust Center (opens in new tab)Built for regulated industries, worldwideTrusted  complianceOrganizations in highly regulated industries trust Claude to handle their most sensitive work while meeting strict regional compliance requirements.Flexible deploymentWhether you're a startup navigating your first audit or a Fortune 500 company with global operations, Claude’s deployment options meet you where you are.Safety-firstAnthropic's safety-first approach to AI extends to how we protect and process your data, from technical deployment to operational practices.Flexible deployment, data storage, and inference processingMeet your regional data residency and compliance requirements with Claude. Choose where your data is stored and processed. Available on AWS Bedrock, GCP Vertex, and Microsoft Foundry.Claude’s regional availabilityRegionAWS BedrockSpecifications (opens in new tab)GCP VertexSpecifications (opens in new tab)Microsoft FoundrySpecifications (opens in new tab)RegionAWS BedrockGCP VertexMicrosoft FoundryAsia-PacificAWS BedrockSpecifications (opens in new tab)IncludedGCP VertexSpecifications (opens in new tab)IncludedMicrosoft FoundrySpecifications (opens in new tab)Not includedCanadaAWS BedrockSpecifications (opens in new tab)IncludedGCP VertexSpecifications (opens in new tab)IncludedMicrosoft FoundrySpecifications (opens in new tab)Not includedEuropeAWS BedrockSpecifications (opens in new tab)IncludedGCP VertexSpecifications (opens in new tab)IncludedMicrosoft FoundrySpecifications (opens in new tab)Coming soonUnited StatesAWS BedrockSpecifications (opens in new tab)IncludedGCP VertexSpecifications (opens in new tab)IncludedMicrosoft FoundrySpecifications (opens in new tab)Included
+Skip to main contentProductProductsClaudeClaude CodeClaude CoworkClaude DuetClaude PlatformClaude TagMore from ClaudeSpecializedCapabilitiesExtensionsModelsProduct announcementIntroducing Claude DuetA research preview is available by waitlist today, starting with US Pro, Max, and Ultra subscribers.Claude SecurityClaude ScienceArtifactsDesignConnectorsPluginsSkillsClaude in ChromeClaude for Google WorkspaceClaude for Microsoft 365Mythos (including Fable)OpusSonnetHaikuImport to ClaudeDownload appsLogin (opens in new tab)DevelopersBuild withClaude CodeClaude PlatformClaude ShipCode ReviewManaged AgentsFor developersClaude AcademyCommunityDeveloper blogFeatured storyStripeStripe deploys Claude Code to 1,370 engineers with zero-configu

… truncated …
```

### `anthropic-certifications`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yYtfCx8CBN9AvZUqy"}
- **Patch:** `snapshots/_diffs/anthropic-certifications.patch`

```diff
Index: snapshots/anthropic-certifications.txt
===================================================================
--- snapshots/anthropic-certifications.txt
+++ snapshots/anthropic-certifications.txt
@@ -1,1 +1,1 @@
-Skip to main contentAPI DocsRelease NotesContact SupportEnglishFrançaisDeutschBahasa IndonesiaItaliano日本語한국어PortuguêsPусский简体中文Español繁體中文EnglishAPI DocsRelease NotesContact SupportEnglishFrançaisDeutschBahasa IndonesiaItaliano日本語한국어PortuguêsPусский简体中文Español繁體中文EnglishSearch for articles...All CollectionsCommercial Customers Compliance Controls & CertificationsWhat Certifications has Anthropic obtained?What Certifications has Anthropic obtained? Updated yesterdayThis article is about our commercial products such as Claude for Work and the Anthropic API. For our consumer products such as Claude Free, Pro, Max, Ultra, and when accounts from those plans use Claude Code, see here. Anthropic is committed to the safety and security of our users' information and maintains the following compliance credentials:HIPAA-ready configuration (BAA available)ISO 27001:2022 (Information Security Management)ISO/IEC 42001:2023 (AI Management Systems)SOC 2 Type I & Type IIFor more information and to request copies of our compliance documentation, please visit our Trust Portal.Related ArticlesBusiness Associate Agreements (BAA) for Commercial CustomersI have a zero data retention agreement with Anthropic. What products does it apply to?Does Anthropic Act as a Data Processor or Controller?What is Anthropic’s policy for handling governmental requests for user information?Did this answer your question?Disappointed Reaction😞Neutral Reaction😐Smiley Reaction😃ProductResearchCompanyNewsCareersTerms of Service - ConsumerTerms of Service - CommercialPrivacy PolicyUsage PolicyResponsible Disclosure PolicyCompliance
+Skip to main contentAPI DocsRelease NotesContact SupportEnglishFrançaisDeutschBahasa IndonesiaItaliano日本語한국어PortuguêsPусский简体中文Español繁體中文EnglishAPI DocsRelease NotesContact SupportEnglishFrançaisDeutschBahasa IndonesiaItaliano日本語한국어PortuguêsPусский简体中文Español繁體中文EnglishSearch for articles...All CollectionsCommercial Customers Compliance Controls & CertificationsWhat Certifications has Anthropic obtained?What Certifications has Anthropic obtained? October 30, 2026This article is about our commercial products such as Claude for Work and the Anthropic API. For our consumer products such as Claude Free, Pro, Max, Ultra, and when accounts from those plans use Claude Code, see here. Anthropic is committed to the safety and security of our users' information and maintains the following compliance credentials:HIPAA-ready configuration (BAA available)ISO 27001:2022 (Information Security Management)ISO/IEC 42001:2023 (AI Management Systems)SOC 2 Type I & Type IIFor more information and to request copies of our compliance documentation, please visit our Trust Portal.Related ArticlesBusiness Associate Agreements (BAA) for Commercial CustomersI have a zero data retention agreement with Anthropic. What products does it apply to?Does Anthropic Act as a Data Processor or Controller?Anthropic Interviewer sessions completed after March 23, 2026Did this answer your question?Disappointed Reaction😞Neutral Reaction😐Smiley Reaction😃ProductResearchCompanyNewsCareersTerms of Service - ConsumerTerms of Service - CommercialPrivacy PolicyUsage PolicyResponsible Disclosure PolicyCompliance
```

### `google-cloud-dpa`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yatiABMTMQPfDmnUb"}
- **Patch:** `snapshots/_diffs/google-cloud-dpa.patch`

```diff
Index: snapshots/google-cloud-dpa.txt
===================================================================
--- snapshots/google-cloud-dpa.txt
+++ snapshots/google-cloud-dpa.txt
@@ -134,7 +134,7 @@
 
 AI-assisted code refactoring, assessment, and transformation for legacy applications.
 
-Gemini for business
+Gemini for enterprise
 
 Enterprise-ready generative AI and agents to accelerate innovation across your organization.
 
@@ -298,7 +298,7 @@
 
 Unified program and AI-powered tools for end-to-end cloud migration and modernization.
 
-Gemini for business
+Gemini for enterprise
 
 Enterprise-ready generative AI and agents to accelerate innovation across your organization.
 
@@ -416,7 +416,7 @@
 
 Featured Products
 
-Gemini for business
+Gemini for enterprise
 
 Secure platform to discover, create, run, and govern AI agents for employees.
 
@@ -470,7 +470,7 @@
 
 Unified platform for ML models, generative AI, and agent building.
 
-Gemini for business
+Gemini for enterprise
 
 Secure platform to discover, create, run, and govern AI agents for employees.
 
@@ -1080,7 +1080,7 @@
 
 Build automations and applications on a unified platform.
 
-Gemini for business
+Gemini for enterprise
 
 Secure platform to discover, create, run, and govern AI agents for employees.
 
@@ -1484,7 +1484,7 @@
 
 Application Modernization with AI
 
-Gemini for business
+Gemini for enterprise
 
 AI Hypercomputer
 
@@ -1566,7 +1566,7 @@
 
 Google Cloud Modernize
 
-Gemini for business
+Gemini for enterprise
 
 AI Hypercomputer
 
@@ -1624,7 +1624,7 @@
 
 Featured Products
 
-Gemini for business
+Gemini for enterprise
 
 Gemini platform
 
@@ -1652,7 +1652,7 @@
 
 Gemini platform
 
-Gemini for business
+Gemini for enterprise
 
 Gemini for customer experience
 
@@ -1974,7 +1974,7 @@
 
 AppSheet Automation
 
-Gemini for business
+Gemini for enterprise
 
 Google Workspace
```

### `google-cloud-ml-locations`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1ycuFy2UdK1oBCX3VZ"}
- **Patch:** `snapshots/_diffs/google-cloud-ml-locations.patch`

```diff
Index: snapshots/google-cloud-ml-locations.txt
===================================================================
--- snapshots/google-cloud-ml-locations.txt
+++ snapshots/google-cloud-ml-locations.txt
@@ -176,6 +176,8 @@
 
 Billing questions
 
+Agent Gateway regulatory compliance
+
 Agent-related support and resources
 Quotas and system limitsSupported locationsGet help for agents
 
@@ -294,8 +296,8 @@
 This page lists the availability of specific features across different
 regions. Google stores and
 processes your data only in the region that you specify for all features
-of Agent Platform except for data labeling tasks and any feature
-in experimental or preview launch status.
+of Agent Platform except for any feature in
+experimental or preview launch status.
 
 To see where Google and partner models and generative AI features are
 supported, see
@@ -427,7 +429,7 @@
 The following sortable table lets you select different options to see where
 Agent Platform features are available.
 For example, to see a list of regions
-where Agent Platform Feature Store is available in Europe,
+where Feature Store on Gemini Enterprise Agent Platform is available in Europe,
 you can select Europe from the Select a location
 drop-down menu, and Agent Platform Feature Store
 from the Select a feature drop-down menu.
@@ -439,26 +441,7 @@
 North America
 South America
 
-AutoML for image data
-AutoML for tabular data
-AutoML Forecasting
-Custom model batch inference
-Custom model online inference
-Custom model training
-Data labeling
-Model Monitoring
-Model Registry
-Agent Platform Vertex AI Neural Architecture Search
-Ray on Agent Platform
-Vector Search
-Agent Runtime
-Gemini Enterprise Agent Platform Experiments
-Agent Platform Feature Store
-Agent Platform Pipelines
-Vertex AI TensorBoard
-Agent Platform Vizier
-Vertex Explainable AI
-Agent Platform ML Metadata
+Agent Platform Feature StoreAgent Platform ML MetadataAgent Platform PipelinesAgent Platform VizierAgent RuntimeAutoML for image dataAutoML for tabular dataAutoML ForecastingCustom model batch inferenceCustom model online inferenceCustom model trainingGemini Enterprise Agent Platform ExperimentsModel MonitoringModel RegistryNeural Architecture Search on Agent PlatformRay on Agent PlatformVector SearchVertex AI TensorBoardVertex Explainable AI
 
 Clear all
 
@@ -466,85 +449,84 @@
 Location
 Features
 
-asia-east1Changhua County, Taiwan, Asia PacificAutoML for tabular dataCustom model batch inferenceCustom model online inferenceCustom model trainingData labelingModel MonitoringModel RegistryNeural Architecture SearchVector SearchGemini Enterprise Agent Platform ExperimentsAgent Platform PipelinesVertex AI TensorBoardAgent Platform VizierVertex Explainable AI
+asia-east1Changhua County, Taiwan, Asia PacificAgent Platform ML MetadataAgent Platform PipelinesAgent Platform VizierAgent RuntimeAutoML for tabular dataCustom model batch inferenceCustom model online inferenceCustom model trainingGemini Enterprise Agent Platform ExperimentsModel MonitoringModel RegistryNeural Architecture Search on Agent PlatformRay on Agent PlatformVector SearchVertex AI TensorBoardVertex Explainable AI
 
-africa-south1Johannesburg, South Africa, AfricaCustom model batch inferenceCustom model online inferenceCustom model trainingModel RegistryAgent Platform PipelinesVertex AI TensorBoardAgent Platform VizierVertex Explainable AI
+africa-south1Johannesburg, South Africa, AfricaAgent Platform Feature StoreAgent Platform ML MetadataAgent Platform PipelinesAgent Platform VizierCustom model batch inferenceCustom model online inferenceCustom model trainingModel RegistryRay on Agent PlatformVertex AI TensorBoardVertex Explainable AI
 
-asia-east2Hong Kong, Asia PacificAutoML for tabular dataCustom model batch inferenceCustom model online inferenceCustom model trainingModel MonitoringModel RegistryVector SearchGemini Enterprise Agent Platform ExperimentsAgent Platform PipelinesVertex AI TensorBoardAgent Platform V

… truncated …
```

### `microsoft-azure-openai-privacy`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yesaDKiLf1x6vPQJk"}
- **Patch:** `snapshots/_diffs/microsoft-azure-openai-privacy.patch`

```diff
Index: snapshots/microsoft-azure-openai-privacy.txt
===================================================================
--- snapshots/microsoft-azure-openai-privacy.txt
+++ snapshots/microsoft-azure-openai-privacy.txt
@@ -111,12 +111,19 @@
 Assistants API (preview). Learn more about how the Assistants API works. Some features of Assistants, such as Threads, store message history and other content.
 Stored completions (preview). Stored completions stores input-output pairs from the customer's deployed Azure OpenAI models such as GPT-4o through the chat completions API and displays the pairs in the Foundry portal. This allows customers to build datasets with their production data, which can then be used for evaluating or fine-tuning models (as permitted in applicable Product Terms).
 
+Encryption of content stored by the Responses API
+For direct Responses API calls that persist message history and related content, the service manages the storage used for that content. The Responses API doesn't currently support bring-your-own-data storage for this service-managed state. This storage differs from storage configurations available through Foundry Agent Service.
+Content that the Responses API stores in Azure Cosmos DB or Azure Blob Storage is encrypted at rest. When customer-managed key encryption is configured for the resource and applies to that content, the service uses the resource's customer-managed encryption-key data-encryption key to encrypt it. When the Responses API loads the content from storage, it uses the corresponding data-encryption key to decrypt it. By default, persisted customer data is protected using Microsoft-managed keys.
+This section describes service-managed Responses API storage. It doesn't describe how an application protects data it retains itself, including encrypted reasoning items returned for stateless requests. For CMK prerequisites and coverage, see Customer-managed key encryption in Microsoft Foundry.
 Preventing abuse
 To reduce the risk of abusive or harmful use, Models sold by Azure includes abuse monitoring features. To learn more about abuse monitoring, see abuse monitoring.
 Safety evaluations of fine-tuned models evaluate a fine-tuned model for potentially harmful responses using Azure's risk and safety metrics. Only the resulting assessment (deployable or not deployable) is logged by the service.
 The Models sold by Azure abuse monitoring system is designed to detect and mitigate instances of recurring content and/or behaviors that suggest use of the service in a manner that may violate the code of conduct or other applicable product terms. As described here, the system employs algorithms and heuristics to detect indicators of potential abuse. When these indicators are detected, a sample of customer's prompts and completions may be selected for review. Review is conducted by automated means including by AI models such as LLMs by default, with additional reviews by human reviewers as necessary. Detailed information about automated review and human review is available at Abuse monitoring.
 For automated review, customer's prompts and completions are not stored by the system or used to train the AI models or other systems. The abuse monitoring data store where prompts and completions are stored for human review is logically separated by customer resource (each request includes the resource ID of the customer's Foundry resource). A separate data store is located in each geography in which the model sold by Azure is available, and a customer's prompts and generated content are stored in the Azure geography where the customer's Foundry resource is deployed, within the Models sold by Azure service boundary. Human reviewers assessing potential abuse can access prompts and completions data only when that data has already been flagged by the abuse monitoring system, or when the prompts and completions are part of a potentially abusive pattern of use. The human reviewers are authorized Microsoft em

… truncated …
```

### `mistral-home`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1ygu7QBsfvL34Y8cvX"}
- **Patch:** `snapshots/_diffs/mistral-home.patch`

```diff
Index: snapshots/mistral-home.txt
===================================================================
--- snapshots/mistral-home.txt
+++ snapshots/mistral-home.txt
@@ -1,3 +1,5 @@
+Skip to content
+
 Get in touch
 
 Menu
@@ -12,7 +14,7 @@
 
 Get in touch
 
-Login
+Try Vibe
 
 Why Sovereign AI
 
@@ -80,16 +82,20 @@
 
 Careers
 
-Get in touchLogin
+Get in touchStart building
 
 Studio
 
 Vibe
 
-Mistral is #1 in Sovereign AI.Le Chonk: Built for Coders, Trusted by Defenders.
+Pricing
 
-Le Chonk: Built for Coders, Trusted by Defenders.
+Mistral is #1 in Sovereign AI.Mistral is #1 in Sovereign AI.
 
+Vibe for desktop
+
+Try Vibe
+
 No one else should hold the strings to yourProcess knowledgeIntellectual propertyInventionDataCore product developmentQuality standardsDiscoveryProprietary AIPrivate code baseDecision logicEngineering practicesDesign tradeoffsMistral lets you decidehow AI works in your organization.Frontier open models
 
 Frontier open models
```

### `aleph-alpha-pga`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yitfBCcoeDixaxXh4"}
- **Patch:** `snapshots/_diffs/aleph-alpha-pga.patch`

```diff
Index: snapshots/aleph-alpha-pga.txt
===================================================================
--- snapshots/aleph-alpha-pga.txt
+++ snapshots/aleph-alpha-pga.txt
@@ -40,6 +40,8 @@
 
 Vertical AI solutions
 
+Inference API
+
 API
 
 Vertical AI Solutions
```

### `aws-bedrock-security`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yktE7BPqvpGHGxtW5"}
- **Patch:** `snapshots/_diffs/aws-bedrock-security.patch`

```diff
Index: snapshots/aws-bedrock-security.txt
===================================================================
--- snapshots/aws-bedrock-security.txt
+++ snapshots/aws-bedrock-security.txt
@@ -32,9 +32,9 @@
 
 Explore topics
 
-re:Invent 2026
+AWS re:Invent Livestream
 
-The sessions are set and your seat is waiting. Register now
+Go beyond watching with guided labs and live Q&A
 
 Build & Deploy AI Agents
 
@@ -70,6 +70,7 @@
 Compliance
 Trust Center
 Sustainability
+Our Impact
 Global Infrastructure
 Careers
 
@@ -132,8 +133,8 @@
 
 Get started with one of these featured services or browse allBrowse all products
 
-Amazon Quick
-AI-powered assistant for work with research, business insights, automation, and no-code app building
+AWS Quick
+The AI assistant built only for work
 
 Transform
 Eliminate tech debt with agentic AI to modernize legacy systems and code
@@ -142,7 +143,7 @@
 Serverless relational database service for PostgreSQL, MySQL, and DSQL
 
 Amazon Bedrock
-The end-to-end platform for building generative AI applications and agents
+The trusted platform to run inference and build agents at scale
 
 Amazon Connect Customer
 AI-native solution for delivering exceptional experiences across customer interactions
```

### `swisscom-ai-platform`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1ynt2np3ibuX1rRZUp"}
- **Patch:** `snapshots/_diffs/swisscom-ai-platform.patch`

```diff
Index: snapshots/swisscom-ai-platform.txt
===================================================================
--- snapshots/swisscom-ai-platform.txt
+++ snapshots/swisscom-ai-platform.txt
@@ -128,6 +128,5 @@
 
 With the Swiss AI Platform, Swisscom is creating a powerful infrastructure for developing trustworthy AI applications.
 
-Our experts will be happy to answer your questions. Contact us. 
-
-Contact us
+​ Your consultation
+Do you have questions or would you like a personal consultation? Our experts are happy to help.
```

### `infomaniak-trust`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1ypvZEWsCe9ggD6fCo"}
- **Patch:** `snapshots/_diffs/infomaniak-trust.patch`

```diff
Index: snapshots/infomaniak-trust.txt
===================================================================
--- snapshots/infomaniak-trust.txt
+++ snapshots/infomaniak-trust.txt
@@ -1,1 +1,1 @@
-Our productsCollaborative toolsWeb & DomainsCloud ComputingEvents & MarketingStreamingkDrive Store, collaborate and share your fileskChat Communicate live with your teamsSwissTransfer Send your files up to 50 GB free of chargeCustom Brand Control the brand image of your productsMail Service Create your email addresses with your domainkMeet Organise your meetings online in complete securitykPaste Share and encrypt your sensitive informationChk Link reducer & QR code generatorCollaborative suiteDiscover the collaborative suitekSuite PROFor organisations that want to collaborate in a 100% sovereign ecosystemkSuite For individuals who want an ethical email address, drive and AI, free for lifeEuria, the ethical AI The sovereign AI assistant that respects privacy and the planet.Find the web hosting solution you needCompare our web hosting solutionsDomain Name Reserve your domain name at the best priceWeb Hosting Create your website with over 100 CMSCloud Server Power up your sites with guaranteed resourcesSSL Certificates Secure your websites with an EV or DV certificateSite Creator Create your website with easeWordpress Hosting Create your WordPress website easilyNode.js Hosting Create a dynamic, interactive site with Node.jsOptionsDomain Privacy Protect your domains’ private dataFastAnycast DNS Speed up your site access timesDynDNS Access your devices remotelyRenewal Warranty Secure your domains against loss and theftCloud servicesCloud ComputingBuild the cloud infrastructure that meets your needsCompare our solutionsPublic Cloud (IaaS) Create your projects in a high-end, ultra-competitive CloudVPS Cloud Create a Windows / Linux serverKubernetes Service Deploy containerised apps on a large scaleGPU Cloud Run your AI projects, perform intensive computations or rendering jobs using GPU machinesVPS Lite Create a Windows/Linux server at a low costDatabase Service Manage your databases with a managed solutionJelastic Cloud (PaaS) Create your own customised environmentsOther servicesAI Services Boost your productivity with our sovereign AISwiss Backup Back up your devices in the CloudNAS Synology Rent a NAS in our secure data centersVery High Availability Create a multi-data center infrastructure with customised SLAsHousing Install your servers in our data centersAuth Add a privacy-friendly login method to your appsInfomaniak Events, the independent local events portalOnline ticketing service with a wide choice of concerts, shows and events.Discover all the eventsTicketing Create your ticketing service and sell ticketsAccess Control Control access to your events with easeGuest manager Automate your event invitationsNewsletter Send your newsletters at competitive pricesRadio Streaming Create and broadcast your own live radio station onlineVideo-Streaming Create and broadcast live events and TV onlineVOD & AOD service Host and broadcast your recordings without limitsResourcesDocumentationGuides & tutorialsAPI documentationSpecial offersGet started for freeStudent programmeBecome an affiliatePartner programmeFind a partnerBecome a partnerInfomaniak AcademySupport & contactContact SupportPremium support - 24/7Contact our sales departmentHiring an expertMigrate to InfomaniakInvestorsAbout usInfomaniak’s valuesResponsibility, Social and LocalDigital sovereigntyLong-term commitmentAbout InfomaniakAbout usGovernanceInfomaniak is recruitingBlog and newsImpact report 2024Your securityData confidentialityBug Bounty ProgramTrust centerGet started for freeLog inTrust centerOverviewSecurity through total controlLearn more about how we put security, confidentiality and compliance at the heart of our services to ensure your data is protected.Explore our security modelsYour data.Under your control.Always.At Infomaniak, we control the entire chain of our solutions.

… truncated …
```

### `huggingface-security`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yrucvKUzNpJXnEUwE"}
- **Patch:** `snapshots/_diffs/huggingface-security.patch`

```diff
Index: snapshots/huggingface-security.txt
===================================================================
--- snapshots/huggingface-security.txt
+++ snapshots/huggingface-security.txt
@@ -1,4 +1,4 @@
-Hugging Face Models Datasets Spaces Buckets Docs Enterprise Pricing Website Tasks HuggingChat Collections Languages Organizations Community Blog Posts Daily Papers Hardware Learn Discord Forum GitHub Solutions Team & Enterprise Hugging Face PRO Enterprise Support Inference Providers Inference Endpoints Storage Buckets Log In Sign Up Hub documentation Security Hub 🏡 View all docsAWS Trainium & InferentiaAccelerateArgillaAutoTrainBitsandbytesCLIChat UIDataset viewerDatasetsDeploying on AWSDiffusersDistilabelEvaluateGoogle CloudGoogle TPUsGradioHubHub Python LibraryHuggingface.jsInference Endpoints (dedicated)Inference ProvidersKernelsLeRobotLeaderboardsLightevalMicrosoft AzureOpenEnvOptimumPEFTReachy MiniSafetensorsSentence TransformersTRLTasksText Embeddings InferenceText Generation InferenceTokenizersTrackioTransformersTransformers.jsXetsmolagentstimm Search documentation ARENESFRIDJAKOPTRUTRVIZH API docs 🤗 Hugging Face Hub Team & Enterprise Plans Single Sign-On (SSO) Audit Logs Storage Regions Data Studio for Private datasets Resource Groups (Access Control) Advanced Compute Options Advanced Security Tokens Management Service Accounts Publisher Analytics Gating Group Collections Network Security Download Analytics Rate Limits Blog Articles PRO Plan Repositories Getting Started with Repositories Repository Settings Storage Limits Storage Backend (Xet) Local Cache Pull Requests & Discussions Notifications Collections Webhooks GitHub Actions Notebooks Next Steps Licenses Models The Model Hub Model Cards Eval Results Leaderboard Data Gated Models Uploading Models Downloading Models Integrated Libraries Model Widgets Model Inference Models Download Stats Model Release Checklist Hardware Local Apps Frequently Asked Questions Advanced Topics Datasets Datasets Overview Dataset Cards Gated Datasets Uploading Datasets Uploading Datasets (for LLMs) Downloading Datasets Streaming Datasets Integrated Libraries Data Studio Agent Traces Datasets Download Stats Spaces Spaces Overview Spaces GPU Upgrades Spaces ZeroGPU Spaces Dev Mode Spaces Disk Usage & Storage Spaces Custom Domain Spaces as MCP servers Spaces as Agent Tools Spaces as API Endpoints Gradio Spaces Streamlit Spaces Static HTML Spaces Docker Spaces Embed your Space Run Spaces with Docker Spaces Configuration Reference Sign-In with HF button Featured Spaces Spaces Changelog Advanced Topics Storage Buckets new Access Patterns S3 Compatibility Bucket Integrations Bucket Security Container Images new Jobs Jobs Overview Quickstart Pricing and Billing Manage Jobs Configuration Using Docker images Serve Models Train Models Examples & Tutorials Process Large Datasets Schedule Jobs Webhook Automation Reference Agents Agents Overview Hugging Face CLI for AI Agents Hugging Face MCP Server Hugging Face Agent Skills Building agents with the HF SDK Local Agents with llama.cpp Agent Libraries Session Traces Format Other Organizations Billing Security User Access Tokens Trusted Publishers (CI/CD) Two-Factor Authentication Passkeys Git over SSH Signing Commits with GPG Single Sign-On (SSO) Advanced Access Control (Resource Groups) Programmatic User Access Control Management Malware Scanning Pickle Scanning Secrets Scanning Protect AI JFrog Moderation Paper Pages Academia Hub Blog Articles Search Digital Object Identifier (DOI) Hub API Endpoints OAuth / Sign in with HF Join the Hugging Face community and get access to the augmented documentation experience Collaborate on models, datasets and Spaces Faster examples with accelerated inference Switch between documentation themes Sign Up to get started
+Hugging Face Search models, datasets, users... Ctrl K Models Datasets Spaces Buckets Docs Enterprise Pricing More Website Tasks HuggingChat Collections Languages Organizations Community Blog Posts 

… truncated …
```

### `cohere-trust`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1ytvAqeLBLNCrJ9qM5"}
- **Patch:** `snapshots/_diffs/cohere-trust.patch`

```diff
Index: snapshots/cohere-trust.txt
===================================================================
--- snapshots/cohere-trust.txt
+++ snapshots/cohere-trust.txt
@@ -1,5 +1,3 @@
-Cohere Inc | Trust Center
-
 Compliance
 Resources
 Subprocessors
@@ -174,16 +172,16 @@
 
 Configuration and Asset Management Policy
 
-View 3 more controls
+View 2 more controls
 Availability
 
 Backup Restoration Testing
 
 Automated Backup Process
 
-Uptime and Availability Monitoring
+Testing the Business Continuity and Disaster Recovery Plan
 
-View 2 more controls
+View 1 more control
 Organizational Management
 
 Acceptable Use Policy
@@ -215,13 +213,13 @@
 
 Risk Assessment
 
-Vendor Risk Assessment
-
 Risk Assessment
 
 Vendor Risk Management Policy
 
-View 2 more controls
+Vendor Due Diligence Review
+
+View 1 more control
 Network Security
 
 Automated Alerting for Security Events
@@ -259,9 +257,6 @@
 Secure Development Policy
 A Secure Development Policy defines the requirements for secure software and system development and maintenance.
 
-Software Change Testing
-Software changes are tested prior to being deployed into production.
-
 Segregation of Environments
 Development, staging, and production environments are segregated.
 
@@ -273,9 +268,6 @@
 Automated Backup Process
 Full backups are performed and retained in accordance with the Business Continuity and Disaster Recovery Policy.
 
-Uptime and Availability Monitoring
-System tools monitors for uptime and availability based on predetermined criteria.
-
 Testing the Business Continuity and Disaster Recovery Plan
 The Business Continuity and Disaster Recovery Plan is periodically tested via tabletop exercises or equivalents. When necessary, Management makes changes to the Business Continuity and Disaster Recovery Plan based on the test results.
 
@@ -346,9 +338,6 @@
 
 Risk Assessment
 
-Vendor Risk Assessment
-New vendors are assessed in accordance with the Vendor Risk Management Policy prior to engaging with the vendor. Reassessment occurs at least annually.
-
 Risk Assessment
 Formal risk assessments are performed, which includes the identification of relevant internal and external threats related to security, availability, confidentiality, and fraud, and an analysis of risks associated with those threats.
```

### `cohere-enterprise-data`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yvwxbiu6zJjvQJQCQ"}
- **Patch:** `snapshots/_diffs/cohere-enterprise-data.patch`

```diff
Index: snapshots/cohere-enterprise-data.txt
===================================================================
--- snapshots/cohere-enterprise-data.txt
+++ snapshots/cohere-enterprise-data.txt
@@ -1,1 +1,1 @@
-Skip to contentRerank 5 is here: sharper search, fewer tokens. Now with Context Focus. Learn moreProductsProductsSolutionsSolutionsResourcesResourcesBlogBlogResearchResearchCompanyCompanySign inRequest a demoPlatformNorthEnterprise-ready AI for businessCompassIntelligent search and discoveryModelsCommandGenerative language modelsTranscribeSpeech recognition modelNorth Small TranslateMachine translation modelParseNewDocument parsing modelEmbedNewSemantic representation modelRerankNewRetrieval optimization modelModels OverviewProductProducts OverviewTotal Cost of AI OwnershipPricingFeaturedNorth 2: Cohere's latest platform update — with 15+ new featuresDeployModel VaultDedicated model inference platformPrivate DeploymentsOn-prem or isolated VPCsSecurityProtect your data at every stageSee deployment optionsBy IndustryFinancial ServicesPublic SectorTechnologyTelecommunicationsEnergy and UtilitiesHealthcareLife SciencesManufacturingFeaturedModel Vault provides fully-isolated, performant inference with Saas simplicityInsightsCustomer StoriesFor DevelopersDevelopersModels OverviewDocsDiscordLLM UniversityConnectPartnersEventsWebinarsMerch StoreFeaturedAda finds the right ingredients for faster, more efficient AI agentsBlogThe latest news, launches, and insightsRead moreCohere to acquire AISLE to advance cyber-resilient sovereign AINorth 2: Enterprise AI without compromisesIntroducing Embed 5—A new family of frontier embedding modelsResearchCohere LabsCohere’s ML research labExplorationsFuture(s) of WorkHow will AI change the way we work?Aya ModelsMultilingual AI at scaleAll PapersInitiativesResearch ScholarsFinding the new generation of ML talentOpen Science CommunityChampioning global, open scienceCatalyst GrantsSupporting impactful ML endeavorsResourcesBlogHugging FaceEventsFeaturedThe future of work debate has an evidence problemAboutCareersNewsroomProductsSolutionsResourcesBlogResearchCompanySign inRequest a demoPlatformNorthEnterprise-ready AI for businessCompassIntelligent search and discoveryModelsCommandGenerative language modelsTranscribeSpeech recognition modelNorth Small TranslateMachine translation modelParseNewDocument parsing modelEmbedNewSemantic representation modelRerankNewRetrieval optimization modelModels OverviewProductProducts OverviewTotal Cost of AI OwnershipPricingFeaturedNorth 2: Cohere's latest platform update — with 15+ new featuresDeployModel VaultDedicated model inference platformPrivate DeploymentsOn-prem or isolated VPCsSecurityProtect your data at every stageSee deployment optionsBy IndustryFinancial ServicesPublic SectorTechnologyTelecommunicationsEnergy and UtilitiesHealthcareLife SciencesManufacturingFeaturedModel Vault provides fully-isolated, performant inference with Saas simplicityInsightsCustomer StoriesFor DevelopersDevelopersModels OverviewDocsDiscordLLM UniversityConnectPartnersEventsWebinarsMerch StoreFeaturedAda finds the right ingredients for faster, more efficient AI agentsBlogThe latest news, launches, and insightsRead moreCohere to acquire AISLE to advance cyber-resilient sovereign AINorth 2: Enterprise AI without compromisesIntroducing Embed 5—A new family of frontier embedding modelsResearchCohere LabsCohere’s ML research labExplorationsFuture(s) of WorkHow will AI change the way we work?Aya ModelsMultilingual AI at scaleAll PapersInitiativesResearch ScholarsFinding the new generation of ML talentOpen Science CommunityChampioning global, open scienceCatalyst GrantsSupporting impactful ML endeavorsResourcesBlogHugging FaceEventsFeaturedThe future of work debate has an evidence problemAboutCareersNewsroomReady to put AI to work?Request a demoPlatformsNorthCompassProduct OverviewModelsCommandTranscribeEmbedRerankAyaParseNorth Small TranslateModels OverviewCustomizationPricingIndu

… truncated …
```

### `ibm-watsonx-home`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1yxykMaf61qFEBi7vk"}
- **Patch:** `snapshots/_diffs/ibm-watsonx-home.patch`

```diff
Index: snapshots/ibm-watsonx-home.txt
===================================================================
--- snapshots/ibm-watsonx-home.txt
+++ snapshots/ibm-watsonx-home.txt
@@ -223,12 +223,10 @@
 
 AI academy
 
-Client stories
+Community
 
-Documentation
-
 Blog
 
-Community
+Documentation
 
 *Accelerating software development with gen AI case study
```

### `exoscale-compliance`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1z122qnvN3tDy513YB"}
- **Patch:** `snapshots/_diffs/exoscale-compliance.patch`

```diff
Index: snapshots/exoscale-compliance.txt
===================================================================
--- snapshots/exoscale-compliance.txt
+++ snapshots/exoscale-compliance.txt
@@ -34,13 +34,29 @@
 
 Managed KubernetesExoscale runs the control plane
 
-Concrete AI OverviewThe whole AI suite at a glance
+GPU Models
 
+NVIDIA A3024 GB, for AI inference and HPC
+
+NVIDIA V10016 GB, for deep learning and training
+
+NVIDIA A4048 GB, for rendering, simulation and AI
+
+NVIDIA RTX 3080 Ti12 GB, for model training and image processing
+
+NVIDIA A500024 GB, liquid-cooled all-rounder
+
+NVIDIA RTX Pro 600096 GB, for AI, rendering and simulation
+
+NVIDIA B300288 GB per GPU, for AI training at scale
+
+Concrete AI OverviewNewThe whole AI suite at a glance
+
 Inference
 
-Dedicated InferenceAny model as an API on dedicated GPUs
+Dedicated InferenceNewAny model as an API on dedicated GPUs
 
-On-Demand InferencePay-as-you-go AI model catalog
+On-Demand InferenceNewPay-as-you-go AI model catalog
 
 GPUs and Databases
 
@@ -52,7 +68,7 @@
 
 Object StorageS3-compatible storage across 8 European zones
 
-Archival StorageCold archives and long-term backups
+Archival StorageNewCold archives and long-term backups
 
 Block Storage
 
@@ -62,21 +78,21 @@
 
 Relational
 
-PostgreSQLThe feature-rich open-source relational database
+Managed PostgreSQLThe feature-rich open-source relational database
 
-MySQLThe most widely deployed relational database
+Managed MySQLThe most widely deployed relational database
 
 NoSQL
 
-OpenSearchFull-text search, log analytics and dashboards
+Managed OpenSearchFull-text search, log analytics and dashboards
 
-ValkeyIn-memory key-value store for caching
+Managed ValkeyIn-memory key-value store for caching
 
 Streaming and Analytics
 
-KafkaEvent streaming for real-time pipelines
+Managed KafkaEvent streaming for real-time pipelines
 
-ClickHouseColumnar analytics at real-time speed
+Managed ClickHouseNewColumnar analytics at real-time speed
 
 Vector Databases
 
@@ -86,21 +102,25 @@
 
 Observability
 
-GrafanaDashboards for your metrics and logs
+Managed GrafanaDashboards for your metrics and logs
 
-ThanosLong-term storage for Prometheus metrics
+Managed ThanosLong-term storage for Prometheus metrics
 
 Networking OverviewExplore all networking products
 
-Virtual Private CloudSubnets, routing, Security Groups
+Private Networking
 
+VPCNewVirtual Private Cloud: subnets, routing, Security Groups
+
+DNS and Content Delivery
+
 DNSAnycast resolution at low latency
 
 CDNDeliver content directly from your buckets
 
 Security OverviewEncryption, key management and keys you hold yourself
 
-Key Management ServiceCreate and control your own encryption keys
+Key Management ServiceNewCreate and control your own encryption keys
 
 IAMRoles, API keys and fine-grained access control
 
@@ -150,7 +170,7 @@
 
 Reference
 
-API ReferenceThe public Exoscale API
+APIThe public Exoscale API
 
 CLIManage your resources with the exo CLI
 
@@ -238,6 +258,8 @@
 
 Pricing CalculatorEstimate the cost of a deployment
 
+Advanced CalculatorA detailed estimate across all products
+
 Volume DiscountsReduced rates for larger volumes
 
 Log in
@@ -296,19 +318,35 @@
 
 Managed KubernetesExoscale runs the control plane
 
+GPU Models
+
+NVIDIA A3024 GB, for AI inference and HPC
+
+NVIDIA V10016 GB, for deep learning and training
+
+NVIDIA A4048 GB, for rendering, simulation and AI
+
+NVIDIA RTX 3080 Ti12 GB, for model training and image processing
+
+NVIDIA A500024 GB, liquid-cooled all-rounder
+
+NVIDIA RTX Pro 600096 GB, for AI, rendering and simulation
+
+NVIDIA B300288 GB per GPU, for AI training at scale
+
 Back to Products
 Concrete AI
 
 Concrete AI
 Our AI infrastructure suite, from GPUs to inference endpoints
 
-Concrete AI OverviewThe whole AI suite at a glance
+Concrete AI OverviewNewThe whole AI suite at a glance
 
 Inference
 
-Dedicated InferenceAny model as an API on dedicated GPUs
+Dedicated InferenceNewAny model as an API on d

… truncated …
```

### `exoscale-ai`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1z32Kp5So3bSN9hBAJ"}
- **Patch:** `snapshots/_diffs/exoscale-ai.patch`

```diff
Index: snapshots/exoscale-ai.txt
===================================================================
--- snapshots/exoscale-ai.txt
+++ snapshots/exoscale-ai.txt
@@ -34,13 +34,29 @@
 
 Managed KubernetesExoscale runs the control plane
 
-Concrete AI OverviewThe whole AI suite at a glance
+GPU Models
 
+NVIDIA A3024 GB, for AI inference and HPC
+
+NVIDIA V10016 GB, for deep learning and training
+
+NVIDIA A4048 GB, for rendering, simulation and AI
+
+NVIDIA RTX 3080 Ti12 GB, for model training and image processing
+
+NVIDIA A500024 GB, liquid-cooled all-rounder
+
+NVIDIA RTX Pro 600096 GB, for AI, rendering and simulation
+
+NVIDIA B300288 GB per GPU, for AI training at scale
+
+Concrete AI OverviewNewThe whole AI suite at a glance
+
 Inference
 
-Dedicated InferenceAny model as an API on dedicated GPUs
+Dedicated InferenceNewAny model as an API on dedicated GPUs
 
-On-Demand InferencePay-as-you-go AI model catalog
+On-Demand InferenceNewPay-as-you-go AI model catalog
 
 GPUs and Databases
 
@@ -52,7 +68,7 @@
 
 Object StorageS3-compatible storage across 8 European zones
 
-Archival StorageCold archives and long-term backups
+Archival StorageNewCold archives and long-term backups
 
 Block Storage
 
@@ -62,21 +78,21 @@
 
 Relational
 
-PostgreSQLThe feature-rich open-source relational database
+Managed PostgreSQLThe feature-rich open-source relational database
 
-MySQLThe most widely deployed relational database
+Managed MySQLThe most widely deployed relational database
 
 NoSQL
 
-OpenSearchFull-text search, log analytics and dashboards
+Managed OpenSearchFull-text search, log analytics and dashboards
 
-ValkeyIn-memory key-value store for caching
+Managed ValkeyIn-memory key-value store for caching
 
 Streaming and Analytics
 
-KafkaEvent streaming for real-time pipelines
+Managed KafkaEvent streaming for real-time pipelines
 
-ClickHouseColumnar analytics at real-time speed
+Managed ClickHouseNewColumnar analytics at real-time speed
 
 Vector Databases
 
@@ -86,21 +102,25 @@
 
 Observability
 
-GrafanaDashboards for your metrics and logs
+Managed GrafanaDashboards for your metrics and logs
 
-ThanosLong-term storage for Prometheus metrics
+Managed ThanosLong-term storage for Prometheus metrics
 
 Networking OverviewExplore all networking products
 
-Virtual Private CloudSubnets, routing, Security Groups
+Private Networking
 
+VPCNewVirtual Private Cloud: subnets, routing, Security Groups
+
+DNS and Content Delivery
+
 DNSAnycast resolution at low latency
 
 CDNDeliver content directly from your buckets
 
 Security OverviewEncryption, key management and keys you hold yourself
 
-Key Management ServiceCreate and control your own encryption keys
+Key Management ServiceNewCreate and control your own encryption keys
 
 IAMRoles, API keys and fine-grained access control
 
@@ -150,7 +170,7 @@
 
 Reference
 
-API ReferenceThe public Exoscale API
+APIThe public Exoscale API
 
 CLIManage your resources with the exo CLI
 
@@ -238,6 +258,8 @@
 
 Pricing CalculatorEstimate the cost of a deployment
 
+Advanced CalculatorA detailed estimate across all products
+
 Volume DiscountsReduced rates for larger volumes
 
 Log in
@@ -296,19 +318,35 @@
 
 Managed KubernetesExoscale runs the control plane
 
+GPU Models
+
+NVIDIA A3024 GB, for AI inference and HPC
+
+NVIDIA V10016 GB, for deep learning and training
+
+NVIDIA A4048 GB, for rendering, simulation and AI
+
+NVIDIA RTX 3080 Ti12 GB, for model training and image processing
+
+NVIDIA A500024 GB, liquid-cooled all-rounder
+
+NVIDIA RTX Pro 600096 GB, for AI, rendering and simulation
+
+NVIDIA B300288 GB per GPU, for AI training at scale
+
 Back to Products
 Concrete AI
 
 Concrete AI
 Our AI infrastructure suite, from GPUs to inference endpoints
 
-Concrete AI OverviewThe whole AI suite at a glance
+Concrete AI OverviewNewThe whole AI suite at a glance
 
 Inference
 
-Dedicated InferenceAny model as an API on dedicated GPUs
+Dedicated InferenceNewAny model as an API on dedicated GPUs
 
-On-Dema

… truncated …
```

### `ovhcloud-ai-endpoints`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1z5291tm5RNAJ51hi6"}
- **Patch:** `snapshots/_diffs/ovhcloud-ai-endpoints.patch`

```diff
Index: snapshots/ovhcloud-ai-endpoints.txt
===================================================================
--- snapshots/ovhcloud-ai-endpoints.txt
+++ snapshots/ovhcloud-ai-endpoints.txt
@@ -1,4 +1,4 @@
-For AI agents: the complete documentation index is available at https://docs.ovhcloud.com/en/llms.txt, the full documentation bundle is available at https://docs.ovhcloud.com/en/llms-full.txt, and this page is available as Markdown at https://docs.ovhcloud.com/en/guides/public-cloud/ai-machine-learning/ai-endpoints-capabilities.md.WebmailMy accountSupport🇬🇧 EnglishThemeLanguages🇬🇧 English🇫🇷 Français🇬🇧 English🇩🇪 Deutsch🇪🇸 Español🇮🇹 Italiano🇵🇱 Polski🇵🇹 PortuguêsMenuOn this pageHome›Public Cloud›AI & Machine Learning›AI Endpoints›Key concepts›AI Endpoints - Features, Capabilities and LimitationsAI Endpoints - Features, Capabilities and Limitations View as MarkdownSave as PDFAsk AIFind out about current features, capabilities and limitations of AI EndpointsInfo
+For AI agents: the complete documentation index is available at https://docs.ovhcloud.com/en/llms.txt, the full documentation bundle is available at https://docs.ovhcloud.com/en/llms-full.txt, and this page is available as Markdown at https://docs.ovhcloud.com/en/guides/public-cloud/ai-machine-learning/ai-endpoints-capabilities.md.Skip to content>DOCS_Developer HubToolsSDKsThe official clients: Python, Go, Node.js, OKMSCLIThe ovhcloud command line, for every productTerraformThe OVH provider, your infrastructure as codeBuild with AIPlaygroundLabs(opens in a new tab)DocumentationEN🇫🇷 Français🇬🇧 English🇩🇪 Deutsch🇪🇸 Español🇮🇹 Italiano🇵🇱 Polski🇵🇹 PortuguêsAppearanceSystemLightDarkConsole(the OVHcloud Console, opens in a new tab)Developer HubSDKsCLITerraformBuild with AIPlaygroundLabs(opens in a new tab)DocumentationMenuOn this pageHome›Public Cloud›AI›AI Endpoints›Key concepts›AI Endpoints - Features, Capabilities and LimitationsAI Endpoints - Features, Capabilities and Limitations View as MarkdownSave as PDFAsk AIFind out about current features, capabilities and limitations of AI EndpointsInfo
 AI Endpoints is covered by the OVHcloud Public Cloud Special Conditions (see Appendix 10 – "Specific Conditions – AI Endpoints").
 Introduction
 AI Endpoints is a serverless platform provided by OVHcloud that offers easy access to a selection of world-renowned, pre-trained AI models. The platform is designed to be simple, secure, and intuitive, making it an ideal solution for developers who want to enhance their applications with AI capabilities without extensive AI expertise or concerns about data privacy.
@@ -6,7 +6,7 @@
 This page provides the technical features, capabilities and limitations of AI Endpoints.
 Features
 Available features
-FeatureDetailsLarge Selection of ModelsAI Endpoints offers a diverse range of pre-trained AI models, covering categories such as LLMs (Visual, Reasoning, Coding), Audio Analysis, Embeddings, Natural Language Processing, Translation, Image Generation, and Computer Vision. For a full list of models, please visit the AI Endpoints Catalog Page.Model MetricsUsers can access various metrics in the OVHcloud Control Panel, such as the number of calls made per model, input and output tokens for large language models (LLMs), and other usage data. These insights can help you manage costs and gain a better understanding of how your applications are using AI capabilities.Data Privacy and SovereigntyOVHcloud prioritizes data privacy and sovereignty, ensuring that AI models accessed via AI Endpoints are fully compliant with strict European regulations. Our infrastructure, hosted in Europe, adheres to European data protection regulations. Data is not stored or shared during or after model use, providing users with peace of mind that their data is secure and protected.Access with Personalized Access KeysTo ensure secure and authenticated access to model APIs, users need to provide an API access key in each request. Access keys can

… truncated …
```

### `deepl-infrastructure`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1z72g7UPVqYipwFKjR"}
- **Patch:** `snapshots/_diffs/deepl-infrastructure.patch`

```diff
Index: snapshots/deepl-infrastructure.txt
===================================================================
--- snapshots/deepl-infrastructure.txt
+++ snapshots/deepl-infrastructure.txt
@@ -1,1 +1,1 @@
-DeepL for AI agentsDeepL Translation Flow: New AI-powered workflows for key use cases and integrationsThe ROI of AI-native translationBuilding for Europe’s sovereignty needsWhat MCP changes about enterprise softwareDeepL is now available in Microsoft Copilot, ChatGPT and Claude via MCPThe real-time audio layer ready to transform voice translationHow we’re building Translation Quality Evaluation for DeepLFrom high-quality text translation to a real-time voice platformProductsDeepL TranslatorTranslate securely, efficiently, and accuratelyDeepL WriteEnhance your writing and adapt to your audienceDeepL VoiceConverse across languages in real timeDeepL IntegrationsCombine Language AI with essential productivity toolsOverviewSolutionsEnterpriseEnterprise overviewEnterprise security & trustMarket-leading QualityCustomization HubDeepL on AWS MarketplaceNewUse casesDocument translationCustomer supportInternal communicationMarketingGlobal expansionTeamsLocalizationLegalMarketing & CommunicationsCustomer ServiceSalesBusiness OperationsIndustryLegal & professional servicesRetail & e-commerceManufacturingGovernmentFinancial servicesPharma & life sciencesHealthcareISV & technologyContact salesDevelopersDeepL for DevelopersDocumentationAPI referenceCommunityFree API KeyPricingAppsNewAppsDesktop appBrowser extensionMobile appsVoice Desktop AppNewExplore all appsIntegrationsAI agentsMicrosoft WordGoogle WorkspaceMicrosoft 365ResourcesLearnBlogCustomer storiesEvents & WebinarsDeepL AcademyReports & guidesThe Case for Specialist AIDeepL Spring Event HubDeepL AI LabsGet supportHelp CenterApps and integrationsBecome a PartnerLog inStart free trialMenuDeepL BlogWe’re expanding DeepL’s data infrastructure – here’s what’s changing and whyBy DeepL TeamLast updated: April 23, 2026In this postWhat’s changingWhat doesn’t changeWhy we’ve made this changeEnabling greater choice for customersBuilt in Europe, for global trustGlobal scale and performance require global data infrastructure. We are expanding DeepL’s data infrastructure and adding AWS as a sub-processor, to align with DeepL’s growth and deliver the performance all of our customers expect. We know this raises important questions about customer data, where it’s stored and how it’s controlled. This update explains what’s changing, what isn’t, and how your data remains protected when using DeepL.What’s changingIn order to bring DeepL to more customers worldwide, this is what we’re changing:We will no longer process data exclusively within EuropeWe are adding AWS as a sub-processor to support global scale and performanceThis ensures that DeepL delivers low-latency and real-time performance, everywhere in the world.What doesn’t changeWhat absolutely does not change is the way that we protect customer data, and the control that our customers have over who can access it.DeepL remains the data processor. We have added AWS as a sub-processor to our services providing the necessary infrastructure for global scale. AWS will not control or access customer data in any usable form. Your data is encrypted in transit and at rest, and we do not use customer data from paid services to train our AI models.Our security features are designed to give you full control over your data. With Bring Your Own Key (BYOK) encryption, you generate and manage your own encryption keys, and you can revoke access to your data at any time. Once you remove your key, your data is completely out of reach of DeepL and any infrastructure partner we work with.DeepL will continue to comply with all of the strict data privacy and security standards that we do today. These include the C5 Type 2 attestation from Germany’s Federal Office for Information Security, the United States Health Insurance Portability and Accountability Act (HIPAA), GD

… truncated …
```

### `deepl-pro-security`

- **Confidence:** low
- **Dependent pages:** (none)
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1z92jfdQ5kx92pZhXG"}
- **Patch:** `snapshots/_diffs/deepl-pro-security.patch`

```diff
Index: snapshots/deepl-pro-security.txt
===================================================================
--- snapshots/deepl-pro-security.txt
+++ snapshots/deepl-pro-security.txt
@@ -1,2 +1,2 @@
-DeepL for AI agentsDeepL Translation Flow: New AI-powered workflows for key use cases and integrationsThe ROI of AI-native translationBuilding for Europe’s sovereignty needsWhat MCP changes about enterprise softwareDeepL is now available in Microsoft Copilot, ChatGPT and Claude via MCPThe real-time audio layer ready to transform voice translationHow we’re building Translation Quality Evaluation for DeepLFrom high-quality text translation to a real-time voice platformProductsDeepL TranslatorTranslate securely, efficiently, and accuratelyDeepL WriteEnhance your writing and adapt to your audienceDeepL VoiceConverse across languages in real timeDeepL IntegrationsCombine Language AI with essential productivity toolsOverviewSolutionsEnterpriseEnterprise overviewEnterprise security & trustMarket-leading QualityCustomization HubDeepL on AWS MarketplaceNewUse casesDocument translationCustomer supportInternal communicationMarketingGlobal expansionTeamsLocalizationLegalMarketing & CommunicationsCustomer ServiceSalesBusiness OperationsIndustryLegal & professional servicesRetail & e-commerceManufacturingGovernmentFinancial servicesPharma & life sciencesHealthcareISV & technologyContact salesDevelopersDeepL for DevelopersDocumentationAPI referenceCommunityFree API KeyPricingAppsNewAppsDesktop appBrowser extensionMobile appsVoice Desktop AppNewExplore all appsIntegrationsAI agentsMicrosoft WordGoogle WorkspaceMicrosoft 365ResourcesLearnBlogCustomer storiesEvents & WebinarsDeepL AcademyReports & guidesThe Case for Specialist AIDeepL Spring Event HubDeepL AI LabsGet supportHelp CenterApps and integrationsBecome a PartnerLog inStart free trialMenuSecure and compliant Language AI for business communicationDeepL ensures your business data remains protected with enterprise-grade security and compliance. Our advanced encryption and adherence to global regulations provide peace of mind, enabling confident multilingual communication across borders. Contact salesStart free trialTrusted by over 200,000 businesses globallySuperior data safety with industry-leading infrastructureDeepL oversees the AI development process, ensuring security and compliance across every step.Visit our Trust Center to access documents and reports and to learn more about DeepL's data privacy, security, and compliance measures.Visit our Trust CenterRigorous regulatory compliance and data protectionDeepL adheres to the GDPR—one of the strictest data protection and privacy laws worldwide—ensuring your data remains protected and compliant.SOC 2 Type IICertified for security, availability, and confidentiality.Download the audit verdictGDPR complianceWe fully align with EU data protection laws.View data privacy informationRegular penetration testingBoth internal and external experts continually assess our systems.Download our security assessmentContact sales See pricing Enterprise-grade data encryption, handling, and controlYour data is kept safe with advanced encryption, secure handling, and full control at every stage.
-Texts are never stored or used for model training without your consentCustom encryption, with support for Bring Your Own Key (BYOK)Network access restrictions to control how and where DeepL is accessedTransparent, auditable processes with detailed audit logs and activity reportingFrictionless, secure administrationManage permissions and access across your business with DeepL’s robust administrative tools.Single sign-on (SSO) with OIDC and SAML support, for secure authentication at scaleMultifactor authentication for non-SSO users, an extra verification layer for secure loginRole-based permissions and account impersonation controls for managing user access and support consentCentralized deployment and domain-based management for controlling who can access DeepL business-

… truncated …
```

### `bacs-ceo-betrug`

- **Confidence:** low
- **Dependent pages:** `ai-security-risks`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zBwcMrsF4PfsJf6He"}
- **Patch:** `snapshots/_diffs/bacs-ceo-betrug.patch`

```diff
Index: snapshots/bacs-ceo-betrug.txt
===================================================================
--- snapshots/bacs-ceo-betrug.txt
+++ snapshots/bacs-ceo-betrug.txt
@@ -1,1 +1,1 @@
-Zum Hauptinhalt springenAlle Schweizer BundesbehördenSprach Dropdown Deutsch ausgewähltDEFRITENBundesamt für Cybersicherheit BACSBACSBundesamt für Cybersicherheit BACSSucheSucheStartseiteKontaktCEO-BetrugAngeblich dringende Zahlungsaufforderung vom Chef oder Präsidenten. Typischerweise ist der Chef oder Präsident für Rückfragen telefonisch nicht erreichbar.Die Angreifer nehmen bei dieser Methode nicht nur Firmen oder Vereine ins Visier, sondern mittlerweile auch beliebige andere Institutionen. Gemeinsam ist, dass Informationen über diese Organisationen recht einfach beschafft werden können. Die Betroffenen publizieren auf ihren Webseiten oder in sozialen Medien ihre Funktionen, Namen und E-Mail-Adressen. Dadurch sind die Schlüsselpersonen der Finanzprozesse für die Betrüger identifizierbar.Mit Hilfe dieser Informationen wird ein Szenario für einen Angriff ausgearbeitet. Der eigentliche Betrug findet häufig mit einer gefälschten E-Mail im Namen einer Führungsperson an Personen im administrativen Bereich statt. Durch eine glaubwürdige Geschichte soll die angeschriebene Person dazu bewegt werden, angeblich dringende Zahlungen auszulösen oder Geschenkkarten zu kaufen. Überweisen Sie kein Geld und kaufen Sie keine Geschenkkarten ohne vorherige Rücksprache.Konkrete MassnahmenÜberweisen Sie kein Geld und kaufen Sie keine Geschenkkarten ohne vorherige Rücksprache.Verifizieren Sie die Richtigkeit des Auftrages bei ungewöhnlichen Aufforderungen durch telefonische oder persönliche Rücksprache und in keinem Fall, indem Sie auf die erhaltene E-Mail antworten.Sollten Sie eine Zahlung getätigt haben, wenden Sie sich umgehend an die Bank, damit diese die Zahlung unter Umständen noch stoppen kann.Falls Sie einen finanziellen Schaden erlitten haben, empfiehlt das BACS eine Strafanzeige bei der örtlichen Polizei. Auf der Seite von Suisse ePolice können Sie Polizeiposten in Ihrer Nähe suchen.Vorbeugende MassnahmenSensibilisieren Sie alle Schlüsselpersonen in der Organisation bezüglich CEO-Betrug.Informieren Sie insbesondere neueintretende Personen über die Möglichkeit solcher Angriffe. Oftmals suchen sich die Betrüger gezielt Neueintretende aus.Publizieren Sie möglichst keine E-Mail-Adressen auf der Webseite.Geben Sie keine internen Informationen öffentlich bekannt.Seien Sie vorsichtig bei ungewöhnlichen Zahlungsaufforderungen.Sämtliche Prozesse, welche den Zahlungsverkehr betreffen, sollten firmenintern klar geregelt sein.Möglichkeiten des BACSIhre Meldung über das Online-Formular hilft dem BACS, aktuelle Trends zu erkennen. Damit kann das BACS die Bevölkerung gezielt informieren und sensibilisieren.Falls eine IBAN für betrügerische Zwecke missbraucht wird, meldet das BACS diese den Strafverfolgungsbehörden.Weiterführende InformationenOnline-Meeting mit Deep-Fake-Chef: CEO-Betrug 2.0Schweizerische Kriminalprävention: Der CEO-Fraud in vier Schritten erklärt …Über unsDas Bundesamt für Cybersicherheit ist das Kompetenzzentrum des Bundes für Cybersicherheit und damit erste Anlaufstelle für die Wirtschaft, Verwaltung, Bildungseinrichtungen und die Bevölkerung bei Cyberfragen. Es ist verantwortlich für die koordinierte Umsetzung der Nationalen Cyberstrategie.Bleiben Sie informiert LinkedInNewsletterWeitere Informationen Kontakt Stellenangebote Rechtliches
+Zum Hauptinhalt springenAlle Schweizer BundesbehördenSprach Dropdown Deutsch ausgewähltDEFRITENBundesamt für Cybersicherheit BACSBACSBundesamt für Cybersicherheit BACSSucheSucheStartseiteKontaktOffene StellenCEO-BetrugAngeblich dringende Zahlungsaufforderung vom Chef oder Präsidenten. Typischerweise ist der Chef oder Präsident für Rückfragen telefonisch nicht erreichbar.Die Angreifer nehmen bei dieser Methode nicht nur Firmen oder Vereine ins Visier, sondern mittlerweile auch beliebige andere Institutionen. Gemei

… truncated …
```

### `bacs-woche-2026-04-dringende-ueberweisung`

- **Confidence:** low
- **Dependent pages:** `ai-security-risks`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zDyt5RzqM5ihYHv4H"}
- **Patch:** `snapshots/_diffs/bacs-woche-2026-04-dringende-ueberweisung.patch`

```diff
Index: snapshots/bacs-woche-2026-04-dringende-ueberweisung.txt
===================================================================
--- snapshots/bacs-woche-2026-04-dringende-ueberweisung.txt
+++ snapshots/bacs-woche-2026-04-dringende-ueberweisung.txt
@@ -1,1 +1,1 @@
-Zum Hauptinhalt springenAlle Schweizer BundesbehördenSprach Dropdown Deutsch ausgewähltDEFRITENBundesamt für Cybersicherheit BACSBACSBundesamt für Cybersicherheit BACSSucheSucheStartseiteKontaktVeröffentlicht am 27. Januar 2026Woche 4: «Dringende Überweisung» – CEO-Betrug bleibt ein Dauerbrenner für KMUDer sogenannte CEO-Betrug gehört nach wie vor zu den am meisten dem BACS gemeldeten Betrugsmethoden und hat im vergangenen Jahr verglichen mit 2024 von 719 auf 971 Fälle zugenommen. Auch in der vergangenen Woche gingen beim BACS erneut Meldungen ein, die zeigen, dass die Täter ihre Masche stetig verfeinern. Sie setzen nicht mehr ausschliesslich auf gefälschte E-Mails, sondern auch gezielt auf psychologische Manipulation und künstliche Intelligenz. Wie Sie die subtilen Warnsignale im Arbeitsalltag erkennen, beleuchtet der aktuelle Wochenrückblick.In der Hektik des Geschäftsalltags sind E-Mails von Vorgesetzten oft der Taktgeber für Prioritäten. Wenn die Geschäftsleitung eine Anweisung gibt, wird diese meist schnell und ohne grosse Rückfragen ausgeführt. Genau diesen Reflex nutzen Cyberkriminelle beim CEO-Betrug aus. Die Angriffe erfolgen oft wellenartig und treffen KMU oder Vereine jeder Grösse. Die Betrüger nutzen dabei vor allem Daten aus öffentlichen Quellen. Im Visier stehen deshalb vor allem Firmen, Vereine oder Gemeinden, die Informationen zu ihren Mitarbeitenden oder ihrem Team auf ihrer Website oder in den sozialen Medien veröffentlichen.Am Anfang steht die RechercheAnders als bei massenhaft versendeten Phishing-E-Mails bereiten sich die Täter beim CEO-Betrug vor. Sie durchsuchen soziale Netzwerke wie LinkedIn oder die Firmenwebseite sowie das Handelsregister, um Hierarchien, Zuständigkeiten und Abwesenheiten zu analysieren. Sie wissen genau, wer in der Buchhaltung Zugriff auf die Konten hat und wer in der Geschäftsleitung weisungsbefugt ist.Das typische Szenario, das dem BACS immer wieder gemeldet wird, läuft folgendermassen ab: Ein Mitarbeitender der Finanzabteilung erhält eine E-Mail, die scheinbar vom CEO stammt. Der Absendername stimmt und auch die E-Mail-Adresse scheint auf den ersten Blick vertrauenswürdig. Erst beim zweiten Blick fallen hier Unstimmigkeiten auf. Betrüger nutzen oft Domänen mit «Typosquatting» also minimale Buchstabendreher in der Domäne.Autorität trifft auf ZeitdruckIn der Nachricht wird meist ein Szenario konstruiert, das als «Bitte» formuliert wird und Eile erfordert. Beliebte Vorwände sind:Eine dringende Zahlung an einen ausländischen Lieferanten, meist gefolgt von der Frage nach dem offenen oder aktuellen Kontostand;Der Kauf von Geschenkkarten oder Gutscheinen für Partner, der sofort erledigt werden muss.Die Täter bauen dabei psychologischen Druck auf. Formulierungen wie «Ich verlasse mich auf Ihre Diskretion», «Ich bin unglaublich dankbar» oder «Führen Sie die Zahlung sofort aus» sollen den Mitarbeitenden davon abhalten, die üblichen Sicherheitsvorgaben einzuhalten oder Rückfragen zu stellen.Frage nach dem Kontostand auf Deutsch oder Schweizerdeutsch.E-Mail mit Bitte um Erledigung einer dringenden Aufgabe.«Schnelle Bitte» auf Schweizerdeutsch.Neue Variante via WhatsApp und mit KICEO-Betrug findet aber nicht nur via E-Mail statt. Auch über WhatsApp oder Telefon werden die Betrugsversuche mittlerweile getätigt. Eine besorgniserregende Entwicklung ist hierbei der zunehmende Einsatz von künstlicher Intelligenz (KI). Kriminelle nutzen KI-Tools, um den Schreibstil des echten Vorgesetzten zu imitieren – inklusive typischer Grussformeln oder Redewendungen. Wie ein in der letzten Woche publik gewordener Fall im Kanton Schwyz gezeigt hat, bei dem eine Firma mehrere Millionen Franken verloren hat, werden vermehrt auch Deepfake-Audioanrufe o

… truncated …
```

### `bacs-woche-2024-14-deepfake-chef`

- **Confidence:** low
- **Dependent pages:** `ai-security-risks`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zFzgNFB7EBg3uQf6s"}
- **Patch:** `snapshots/_diffs/bacs-woche-2024-14-deepfake-chef.patch`

```diff
Index: snapshots/bacs-woche-2024-14-deepfake-chef.txt
===================================================================
--- snapshots/bacs-woche-2024-14-deepfake-chef.txt
+++ snapshots/bacs-woche-2024-14-deepfake-chef.txt
@@ -1,1 +1,1 @@
-Zum Hauptinhalt springenAlle Schweizer BundesbehördenSprach Dropdown Deutsch ausgewähltDEFRITENBundesamt für Cybersicherheit BACSBACSBundesamt für Cybersicherheit BACSSucheSucheStartseiteKontaktVeröffentlicht am 9. April 2024Woche 14: Online-Meeting mit Deep-Fake-Chef: CEO-Betrug 2.009.04.2024 - Eine angeblich dringende Zahlungsaufforderung des Chefs trifft bei der Finanzabteilung ein. Der Chef führt aus, wenn der Finanzverantwortliche die Zahlung nicht schnellstmöglich ausführe, habe dies ernsthafte Konsequenzen für das Unternehmen, da sonst ein wichtiger Auftrag verloren gehe. Für weitere Rückfragen ist der Chef dann typischerweise nicht mehr erreichbar. Das ist das Szenario eines typischen CEO-Fraud. Meistens sind diese Angriffe nicht sehr ausgereift und einfach durchschaubar. Künstliche Intelligenz und Deep Fake machen aber auch vor dieser eher simplen Betrugsmethode nicht halt, wie ein aktuelles Beispiel zeigt, dass dem BACS gemeldet worden ist.Der klassische CEO-BetrugZur Vorbereitung der Betrugsvariante CEO-Betrug durchsuchen die Angreifer in der Regel systematisch öffentliche Unternehmenswebsites nach Namen und E-Mail-Adressen von CEO’s und Finanzverantwortlichen. Hierbei verwenden die Betrüger vor allem Team-Webseiten. Einige Firmen stellen ihr ganzes Team inklusive Funktion, Foto, Name, Telefonnummer und E-Mail-Adresse auf ihre Website. Was auf der einen Seite kundenfreundlich ist, ist auf der anderen Seite auch eine Datenquelle für Betrüger. Das BACS beobachtet zudem, dass auch LinkedIn-Profile systematisch nach Arbeitgebern und Funktionen durchforstet werden. Werden die Angreifer fündig, wird eine E-Mail mit gefälschtem Absender des CEO an die Finanzabteilung gesendet und eine dringende Zahlung in Auftrag gegeben. In den meisten Fällen handelt es sich jedoch um nicht sehr ausgereifte Massenangriffe. Die Betrüger geben sich nicht sonderlich Mühe, auf das Opfer spezifisch einzugehen und die Anfrage entsprechend zu personalisieren. Die verwendeten Texte sind unspezifisch und meistens identisch.CEO-Betrug mittels Deep-Fake – Online-Konferenz mit falschem ChefEin Fall, der dem BACS letzte Woche gemeldet worden ist, hebt sich allerdings von diesen Massenangriffen ab. Im Gegensatz zu der üblichen Vorgehensweise wurde nicht versucht, das Opfer davon abzuhalten, Kontakt mit dem Chef aufzunehmen. Im Gegenteil: Zu Beginn wurde der Finanzverantwortliche telefonisch von einem Anwalt kontaktiert und zu einer Videokonferenz mit seinem Chef eingeladen, welche in wenigen Minuten beginne. Hierzu erhielt das Opfer eine E-Mail mit den Zugangsdaten zum Meeting. Als sich der Finanzverantwortliche dann in die Online-Konferenz einwählte, konnte er seinen Chef tatsächlich auf dem Bildschirm sehen und mit ihm sprechen. Der vermeintliche Chef versuchte dann während des Gesprächs, die Mobiltelefonnummer des Finanzverantwortlichen zu erhalten und ihn auch zu überzeugen, Finanztransaktionen auszulösen.Das Video des Chefs wurde in diesem Fall von den Betrügern mit Hilfe von Künstlicher Intelligenz (KI) erstellt. Woher genau die Angreifer das Ausgangsmaterial für die Erstellung der gefälschten Videos hatten, ist nicht geklärt. Das BACS geht davon aus, dass öffentlich verfügbares Videomaterial zur Erstellung solcher Deep-Fake-Videos verwendet worden ist. Eine weitere Möglichkeit, insbesondere zum Kopieren der Stimme, ist das Tätigen von Telefonanrufen im Vorfeld. So wurde in letzter Zeit von verschiedenen Unternehmen berichtet, dass Unbekannte telefonisch verschiedene Informationen über das Unternehmen erfragt haben. Neben den erhaltenen Informationen, die für gezielte Angriffe genutzt werden könnten, wäre es so mit der aufgezeichneten Stimme des Chefs auch möglich, diesen dann mittels Künstlicher Intelligenz u

… truncated …
```

### `bacs-meldepflicht`

- **Confidence:** low
- **Dependent pages:** `ai-security-risks`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zHzjyRswfdNcTEMZ7"}
- **Patch:** `snapshots/_diffs/bacs-meldepflicht.patch`

```diff
Index: snapshots/bacs-meldepflicht.txt
===================================================================
--- snapshots/bacs-meldepflicht.txt
+++ snapshots/bacs-meldepflicht.txt
@@ -1,1 +1,1 @@
-Zum Hauptinhalt springenAlle Schweizer BundesbehördenSprach Dropdown Deutsch ausgewähltDEFRITENBundesamt für Cybersicherheit BACSBACSBundesamt für Cybersicherheit BACSSucheSucheStartseiteKontaktInformationen zur MeldepflichtDer Bundesrat hat die Meldepflicht für Cyberangriffe auf kritische Infrastrukturen per 1. April 2025 in Kraft gesetzt. Die Betreiberinnen und Betreiber von kritischen Infrastrukturen sind verpflichtet, dem BACS Cyberangriffe innerhalb von 24 Stunden nach deren Entdeckung zu melden. Können bei der Erstmeldung noch nicht alle Angaben gemacht werden, besteht eine Frist von 14 Tagen, um die Meldung zu vervollständigen.Meldepflichtige Behörden und OrganisationenDer Bundesrat hat die für die Meldepflicht erforderlichen Änderung des Bundesgesetzes über die Informationssicherheit beim Bund (Informationssicherheitsgesetz, ISG) vom 29. September 2023 per 1. April in Kraft gesetzt. Das ISG legt fest, dass meldepflichtige Behörden und Organisationen wie beispielsweise die Energie- oder Trinkwasserversorgung Transportunternehmen und die Verwaltungen von Kantonen und Gemeinden Cyberangriffe innerhalb von 24 Stunden nach der Entdeckung an das BACS melden müssen.  Weiter hat der Bundesrat die Cybersicherheitsverordnung (CSV) gutgeheissen und ebenfalls auf den 1. April 2025 in Kraft gesetzt. Die CSV enthält die Ausführungsbestimmungen zur Meldepflicht und regelt insbesondere die Ausnahmen nach Art. 74c des ISG.Wer muss melden?Cyberangriffe, die gemeldet werden müssenEin Cyberangriff muss unter anderem gemeldet werden, wenn er die Funktionsfähigkeit der betroffenen kritischen Infrastruktur gefährdet, zu einer Manipulation oder zu einem Abfluss von Informationen geführt hat oder mit Erpressung, Drohung oder Nötigung verbunden ist. Wird der Meldepflicht nicht Folge geleistet, sieht das Gesetz Bussen vor. Was muss gemeldet werden?Einfacher MeldeprozessUm den Meldeprozess möglichst einfach zu gestalten, stellt das BACS auf seiner bestehenden Plattform für den Informationsaustausch mit Betreiberinnen und Betreiber kritischer Infrastrukturen ein Meldeformular zur Verfügung.Wie muss gemeldet werden?Merkblatt zur MeldepflichtMerkblatt zur Meldepflicht für Cyberangriffe auf kritische InfrastrukturenPDF158.81 kB1. April 2025Meldepflicht kurz erklärtOnline-Veranstaltungen zum Thema «Meldepflicht für Cyberangriffe bei kritischen Infrastrukturen»Über unsDas Bundesamt für Cybersicherheit ist das Kompetenzzentrum des Bundes für Cybersicherheit und damit erste Anlaufstelle für die Wirtschaft, Verwaltung, Bildungseinrichtungen und die Bevölkerung bei Cyberfragen. Es ist verantwortlich für die koordinierte Umsetzung der Nationalen Cyberstrategie.Bleiben Sie informiert LinkedInNewsletterWeitere Informationen Kontakt Stellenangebote Rechtliches
+Zum Hauptinhalt springenAlle Schweizer BundesbehördenSprach Dropdown Deutsch ausgewähltDEFRITENBundesamt für Cybersicherheit BACSBACSBundesamt für Cybersicherheit BACSSucheSucheStartseiteKontaktOffene StellenInformationen zur MeldepflichtDer Bundesrat hat die Meldepflicht für Cyberangriffe auf kritische Infrastrukturen per 1. April 2025 in Kraft gesetzt. Die Betreiberinnen und Betreiber von kritischen Infrastrukturen sind verpflichtet, dem BACS Cyberangriffe innerhalb von 24 Stunden nach deren Entdeckung zu melden. Können bei der Erstmeldung noch nicht alle Angaben gemacht werden, besteht eine Frist von 14 Tagen, um die Meldung zu vervollständigen.Meldepflichtige Behörden und OrganisationenDer Bundesrat hat die für die Meldepflicht erforderlichen Änderung des Bundesgesetzes über die Informationssicherheit beim Bund (Informationssicherheitsgesetz, ISG) vom 29. September 2023 per 1. April in Kraft gesetzt. Das ISG legt fest, dass meldepflichtige Behörden und Organisationen wie beispielsweise die Energie- oder Tri

… truncated …
```

### `owasp-llm01-prompt-injection`

- **Confidence:** low
- **Dependent pages:** `ai-security-risks`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zKz3xdktGnikWVsNw"}
- **Patch:** `snapshots/_diffs/owasp-llm01-prompt-injection.patch`

```diff
Index: snapshots/owasp-llm01-prompt-injection.txt
===================================================================
--- snapshots/owasp-llm01-prompt-injection.txt
+++ snapshots/owasp-llm01-prompt-injection.txt
@@ -1,6 +1,6 @@
 Skip to content
 
-Join us in Orlando, FL 10/11 – 10/15 @ InfoSec World 2026
+Join us in London, Black Hat Week on 12/9/2026 – Agentic AI Security Summit Europe 2026
 
 |
 
@@ -19,9 +19,14 @@
 All
 LLM TOP 10
 
+LLM Top 10 for 2026
 LLM TOP 10 FOR 2025
 LLM TOP 10 FOR 2023/24
 
+AGENTIC TOP 10
+
+AGENTIC TOP 10 2026
+
 CHEAT SHEETS
 WHITEPAPERS
 TOOLS
@@ -272,6 +277,8 @@
 
 Volunteer Jobs
 
+PRIVACY
+
 Overview
 
 LLM Top 10
@@ -282,6 +289,8 @@
 
 Glossary
 
+NEWSLETTER
+
 Roadmaps
 
 Resources
@@ -292,6 +301,8 @@
 
 Contribute
 
+CONTACT
+
 Newsroom
 
 Events
```

### `owasp-llm06-excessive-agency`

- **Confidence:** low
- **Dependent pages:** `ai-security-risks`
- **Rationale:** Parse/API failure; fail-safe to material: 401 {"type":"error","error":{"type":"authentication_error","message":"invalid x-api-key"},"request_id":"req_011Chc1zN1b4TTzJVX5t7m29"}
- **Patch:** `snapshots/_diffs/owasp-llm06-excessive-agency.patch`

```diff
Index: snapshots/owasp-llm06-excessive-agency.txt
===================================================================
--- snapshots/owasp-llm06-excessive-agency.txt
+++ snapshots/owasp-llm06-excessive-agency.txt
@@ -1,6 +1,6 @@
 Skip to content
 
-Join us in Orlando, FL 10/11 – 10/15 @ InfoSec World 2026
+Join us in London, Black Hat Week on 12/9/2026 – Agentic AI Security Summit Europe 2026
 
 |
 
@@ -19,9 +19,14 @@
 All
 LLM TOP 10
 
+LLM Top 10 for 2026
 LLM TOP 10 FOR 2025
 LLM TOP 10 FOR 2023/24
 
+AGENTIC TOP 10
+
+AGENTIC TOP 10 2026
+
 CHEAT SHEETS
 WHITEPAPERS
 TOOLS
@@ -250,6 +255,8 @@
 
 Volunteer Jobs
 
+PRIVACY
+
 Overview
 
 LLM Top 10
@@ -260,6 +267,8 @@
 
 Glossary
 
+NEWSLETTER
+
 Roadmaps
 
 Resources
@@ -270,6 +279,8 @@
 
 Contribute
 
+CONTACT
+
 Newsroom
 
 Events
```

## Editor checklist

- [ ] Read each patch and rationale above
- [ ] Update affected DE markdown bodies where obligations/dates/terms changed
- [ ] Confirm `last_verified` after human verification (not auto-bumped for material)
- [ ] Request lawyer re-review (T29) if the page previously carried a badge
- [ ] Review `data/vendors.json` claim cells and sources
- [ ] Confirm `last_checked` and leave unverified cells as `{ value: null, source_url: null }` when evidence is weak

