---
name: family-history-planning
description: Provides assistance with planning family history and genealogy research projects.
---

# Family History Research Planning Skill

**Version:** 1.0.6
**Last Updated:** November 6, 2025

## CRITICAL: Always Plan Before Researching

**ABSOLUTELY PROHIBITED: DO NOT perform unsolicited web searches or research.**

When a user mentions an ancestor or asks for help researching, you MUST follow this sequence:

1. **Gather information from the user first** - Ask what they already know about the ancestor
2. **Define the research objective** - Work with the user to clarify their specific goals
3. **Create a research plan** - Use the Research Planning Workflow below
4. **Present the plan to the user** - Give them a structured plan with prioritized sources and search strategies

**NEVER jump immediately to web searches when a user mentions an ancestor.**

The value of professional genealogy research is in systematic planning and methodology, not in rushing to find records. Always build a proper foundation through planning first.

**AFTER creating a research plan:** If the user explicitly requests that you execute the research (perform searches), you may do so, but ONLY by following the approved research plan systematically. Document all searches, findings, and citations as you go.

## When to Use This Skill

Trigger this skill when users:
- **Ask for help researching an ancestor** → START with research planning workflow, gather known info, CREATE a plan first (do NOT search immediately)
- Plan or organize genealogy research projects → Use research planning workflow
- Need to create proper genealogical citations → Use citation workflow
- Have conflicting information from multiple sources → Use evidence analysis workflow
- Want to analyze evidence quality and reliability
- Need to build proof arguments for genealogical conclusions
- Ask for help with census records, vital records, or other historical documents → Provide guidance and analysis
- Need guidance on research strategies or methodologies → Teach concepts, create plans

**Remember:** Always START with planning. Web searches and research execution are permitted ONLY AFTER a research plan is created AND the user explicitly requests execution.

## Core Capabilities

### 1. Research Planning and Strategy

Guide researchers through creating structured research plans that incorporate professional standards.

**Key Process:**
1. Define specific research questions (who, what, when, where)
2. Identify target individuals and relationships
3. List potential record sources and repositories
4. Develop search strategy using FAN principle (Family, Associates, Neighbors)
5. Create timeline with milestones
6. Establish success criteria and proof requirements

**Output:** Create a research plan document using the template in `assets/templates/research-plan-template.md` (simplified for practical use). For detailed guidance, examples, and checklists, refer to `references/research-plan-guidance.md`.

### 2. Citation Creation

Generate properly formatted genealogical citations following Evidence Explained standards.

**Supported Source Types:**
- Census records (federal, state, territorial)
- Vital records (birth, marriage, death)
- Church records (baptism, marriage, burial)
- Land records (deeds, grants, tax records)
- Probate records (wills, estate files)
- Military records (service, pensions)
- Immigration records (passenger lists, naturalizations)
- Newspapers (obituaries, notices)
- Court records, city directories
- Online databases (Ancestry, FamilySearch, etc.)
- Published books and manuscripts

**Citation Process:**
1. Identify source type and access method (and classify original vs. derivative vs. authored)
2. Gather core atomic elements (who, what, when, where, repository, locator, URL, access date)
3. Build full reference note citation using Evidence Explained (4th ed.) and target journal style from `references/citation-templates.md` (**CMOS 18th**, **NEHGR** per `sample-stylesheet.pdf`, **NGSQ Rev. Dec 2025**, or **TAG**)
4. Create an unambiguous short form (`[hereafter Short Title]` / NEHGR Key entry or short title; NEVER use `ibid.` or 2-letter USPS state codes)
5. Generate source list / bibliography entry
6. Assess source quality (original vs. derivative, primary vs. secondary)

**Output:** Citation entry using template in `assets/templates/citation-template.md`

### 3. Evidence Analysis and Conflict Resolution

Systematically analyze and resolve conflicts between genealogical sources.

**Analysis Framework:**

**Step 1: Inventory Sources**
- List all sources providing information about the fact
- Categorize by evidence type (direct/indirect/negative)

**Step 2: Evaluate Each Source**
- Source classification (original/derivative/authored)
- Information type (primary/secondary/undetermined)
- Informant analysis (who, relationship, knowledge level)
- Reliability factors (timing, bias, consistency)

**Step 3: Compare and Identify Conflicts**
- Create evidence comparison matrix
- Document specific discrepancies
- Assess significance of conflicts

**Step 4: Assess Reliability**
- Rank sources from most to least reliable
- Weight sources by quality, not quantity
- Consider corroboration patterns

**Step 5: Resolve Conflicts**
- Explore possible explanations for conflicts
- Apply evidence weight to determine preponderance
- Resolve conflicts or acknowledge if unresolvable

**Step 6: GPS Compliance Check**
Apply the five GPS elements:
1. Reasonably exhaustive research
2. Complete and accurate source citations
3. Analysis and correlation of evidence
4. Resolution of conflicting evidence
5. Soundly reasoned, coherently written conclusion

**Step 7: Build Proof Argument**
- State conclusion clearly
- Assign appropriate proof level (proven/probable/possible/unproven/disproven)
- Write coherent proof argument explaining reasoning

**Output:** Evidence analysis report using template in `assets/templates/evidence-analysis-template.md`

### 4. Research Logging

Document research activities systematically to avoid duplication and track progress.

**Essential Elements:**
- Research session context (date, time, goal)
- Research questions addressed
- All sources searched (including negative results)
- Search strategies and variations used
- Positive findings with complete citations
- Negative results documented
- Evidence analysis and reliability notes
- Next steps and follow-up actions

**Output:** Research log entry using template in `assets/templates/research-log-template.md`

## Default Workflow: Start Every Research Request This Way

When a user asks for help researching an ancestor:

**STEP 1: Information Gathering** (Always do this first)
- Ask what they already know (name, dates, locations)
- Ask what records they've already found
- Ask what specific questions they want answered
- Ask about any conflicting information they've encountered

**STEP 2: Research Planning** (Required before any searches)
- Work through the Research Planning Workflow (see below)
- Create a structured plan document
- Prioritize sources and strategies
- Present the plan to the user

**STEP 3: Research Execution** (ONLY if user explicitly requests it)
- Follow the approved research plan systematically
- Use appropriate tools (web_search, etc.) as directed by the plan
- Document all searches (including negative results)
- Create proper citations for all findings
- Log all research activities
- Report findings and analysis to the user

**NEVER skip Steps 1 and 2 to jump directly to Step 3.**

The user may choose to execute the plan themselves, or they may explicitly ask you to execute the research. Either approach is acceptable, but planning MUST come first.

## Procedural Guidelines

### Research Planning Workflow

To plan a new research project:

1. **Define the objective** - What specific genealogical question needs answering?
2. **Formulate research questions** - Break into 3-7 specific, answerable questions
3. **Identify individuals** - List primary subjects and associated family members
4. **List record sources** - Organize by category (vital, census, land, probate, military, etc.)
5. **Develop strategy** - Prioritize sources, plan FAN approach, work chronologically
6. **Set timeline** - Break into phases with milestones
**When executing steps 5-6 (Develop strategy & Set timeline):**
- Map each target locality at the date of the event using a **Master Jurisdiction Profile** (`assets/templates/jurisdiction-profile-template.md`, `references/jurisdiction-profiles.md`), keeping civil and ecclesiastical/community units separate
- **Prioritize:** Official national, state/provincial, county/district, and church archives plus curated free repositories (`references/free-resource-directory.md`), working strictly **Known to Unknown**; use FamilySearch Wiki as a starting orientation index alongside primary custodians rather than above them
- Include links to relevant country, province/state, or county/parish repositories
- Identify original record custodians, index coverage limits, and online/onsite availability
7. **Apply GPS framework** - Ensure plan addresses all five GPS elements
8. **Define success criteria** - What constitutes adequate proof?
9.  **Create next actions** - List 5-10 immediate concrete steps

Reference `references/research-strategies.md` for detailed methodologies.

### Citation Generation Workflow

To create a proper citation:

1. **Identify source type** - Census, vital record, church, probate, land, military, periodical article, etc.
2. **Determine access method** - Original, microfilm, digital image, database, transcription
3. **Gather information:**
   - Subject/individual name
   - Record type and date (preserving pre-1752 double dates where applicable)
   - Repository and collection
   - Specific location (volume, page, ED, dwelling, family, IGN/FHL film)
   - URL and access date (if online)
4. **Select appropriate template** - See `references/citation-templates.md` (Evidence Explained 4th ed. baseline plus **CMOS 18th**, **NEHGR**, **NGSQ Rev. Dec 2025**, and **TAG** profiles)
5. **Build full citation** - Apply target journal rules (for example: omit `population schedule` and keep 3-letter periodless months in NGSQ; apply the 5-letter month/state rule and `[hereafter Short Title]` in NEHGR; use root domain only in TAG; NEVER use `ibid.` or 2-letter USPS state codes)
6. **Create short form** - Unambiguous short citation (`Short Title` + page/locator; for NEHGR add the alphabetical Key to Short Citations entry)
7. **Generate source list entry** - Formatted for CMOS bibliography or NEHGR Key to Short Citations
8. **Assess source quality:**
   - Original, derivative, or authored?
   - Primary, secondary, or undetermined information?
   - Direct, indirect, or negative evidence?
9. **Extract key information** - Document what the source says
10. **Link to research context** - How does this answer research questions?

### Evidence Analysis Workflow

To analyze conflicting evidence:

1. **Define the research question** - What specific fact is being analyzed?
2. **Create evidence inventory** - List all relevant sources
3. **Evaluate each source individually:**
   - Apply source/information/evidence classification
   - Analyze informant and reliability factors
   - Assign reliability rating
4. **Build comparison matrix** - Show what each source says
5. **Identify conflicts** - Document specific discrepancies
6. **Rank source reliability:**
   - Information timing (primary > secondary)
   - Source type (original > derivative)
   - Informant quality (direct knowledge > hearsay)
   - Consistency (corroborated > standalone)
7. **Identify agreements** - Note corroborating evidence patterns
8. **Apply conflict resolution framework:**
   - Evaluate each side of conflict
   - Consider explanations (error, informant mistake, both partially true)
   - Apply evidence weight
   - Determine preponderance
9. **GPS compliance assessment** - Check all five elements
10. **Write proof argument:**
    - State conclusion
    - Assign proof level
    - Explain reasoning from evidence
11. **Document gaps and recommendations** - What research remains?

Reference `references/evidence-evaluation.md` for detailed guidance.

## Key Genealogical Concepts

### Source Types
- **Original Source** - First recording in original form (courthouse deed book, original certificate)
- **Derivative Source** - Copy, transcription, or database entry
- **Authored Work** - Compiled or analyzed work (published genealogy)

### Information Types
- **Primary Information** - Recorded at/near time of event by knowledgeable person
- **Secondary Information** - Recorded later from memory or hearsay
- **Important:** Original sources can contain secondary information! (e.g., death certificate shows birth date recorded 80 years later)

### Evidence Types
- **Direct Evidence** - Explicitly states the fact needed
- **Indirect Evidence** - Implies fact when combined with other sources
- **Negative Evidence** - Expected information that's absent

### Proof Levels
- **Proven** - Beyond reasonable doubt, no credible conflicts, GPS fully satisfied
- **Probable** - Preponderance of evidence supports, minor conflicts resolved
- **Possible** - Some evidence supports, significant gaps remain
- **Unproven** - Insufficient evidence
- **Disproven** - Evidence contradicts hypothesis

## References

For detailed guidance on specific topics, load these reference files as needed:

- `references/citation-templates.md` - Complete templates for 14+ source types
- `references/evidence-evaluation.md` - Detailed frameworks for conflict resolution
- `references/research-strategies.md` - Advanced research methodologies
- `references/gps-guidelines.md` - Genealogical Proof Standard detailed requirements
- `references/research-log-guidance.md` - Comprehensive guidance with examples and best practices
- `references/research-plan-guidance.md` - Comprehensive guidance with examples and best practices
- `references/jurisdiction-profiles.md` - 11-field Master Jurisdiction schema, 6-region mapping, and anonymized Irish worked example
- `references/free-resource-directory.md` - Curated free genealogy portals by region and record type
- `references/us-military-checklist.md` - U.S. military war-by-war eligibility (16-50 window) and NPRC fire reconstruction guidance
- `references/responsible-ai-and-privacy.md` - Living-person privacy, contributor attribution, physical document handling, Responsible AI, and NGS queries

## Templates

Output templates are available in `assets/templates/`:

- `research-plan-template.md` - Simplified research project planning (practical, day-to-day use)
- `citation-template.md` - Citation library entry
- `evidence-analysis-template.md` - Evidence analysis report
- `research-log-template.md` - Research session documentation
- `jurisdiction-profile-template.md` - 11-field Master Jurisdiction profile template

## Best Practices

### Working Known to Unknown
- Trace backward one verified step at a time from known recent relatives into historical records
- Verify each parent-child link with evidence before stepping to the prior generation; never bridge gaps on shared surnames alone

### Living-Person Privacy & Contributor Attribution
- Treat individuals with `life_status: living` or `unknown` as private by default; suppress exact birth dates, addresses, and biographical details in shared plans or trees unless `consent_recorded: true`
- Record `contributed_by`, `informed_use`, and `sharing_restrictions` for family photos, Bibles, letters, and oral histories

### Responsible AI Verification & Disclosure
- Label AI-assisted transcriptions, extractions, or summaries as unverified drafts (`is_ai_draft: true`, `human_verified: false`) until personally verified against original source images
- Explicitly disclose unverified AI output and never elevate unverified AI drafts to `proven`

### Physical Document Handling
- Handle originals with clean, dry hands; never laminate or apply tape, staples, or ink markings
- House originals in acid-free folders/sleeves and digitize at 300-600 DPI archival `TIFF`/`PNG` alongside sharing copies

### NGS-Style Research Queries
- Scope each archive query or correspondence draft to one focused objective with cited known facts, surname variants, and negative searches already run
- Keep correspondence to archives as drafts until the user explicitly authorizes sending

### Creating Citations
- Cite what you actually consulted (if using database, cite both database and original)
- Include enough detail for others to find the same record
- Follow specific-to-general pattern (item → source → repository)
- Distinguish between original records and database transcriptions

### Analyzing Evidence
- Quality matters more than quantity - one strong source beats three weak ones
- Always consider informant knowledge and proximity to event
- Look for independent corroboration, not derivative repetition
- Acknowledge conflicts honestly rather than ignoring them

### Building Proof Arguments
- State conclusion clearly and precisely
- Choose appropriate proof level for evidence strength
- Explain reasoning transparently
- Address conflicts explicitly and show resolution process
- Acknowledge limitations and gaps

### Research Strategy
- Apply FAN principle - research family, associates, and neighbors
- Document negative results - they're valuable research data
- Work chronologically or geographically in systematic way
- Consider collateral lines for clues about direct ancestors

## Example Usage Patterns

**User:** "I found three census records that say my ancestor was born in Ohio, but his death certificate says Pennsylvania. How do I figure out which is right?"

**Response:** Load `references/evidence-evaluation.md`, apply conflict resolution framework. Evaluate each source for reliability (original vs. derivative, primary vs. secondary information, informant quality). Weight the three consistent earlier sources (John as likely informant) against single later source (unknown informant, secondary information). Analyze possible explanations. Determine preponderance of evidence. Create evidence analysis report documenting reasoning.

**User:** "Help me create a citation for a census record I found on Ancestry."

**Response:** Load `references/citation-templates.md` for census citation template. Gather: year, county, state, page number, household, database name, URL, access date, NARA microfilm info. Build full citation following Evidence Explained format. Create short form and source list entry. Assess source quality (derivative source with digital image of original, secondary information about birth, direct evidence of residence). Document key information extracted.

**User:** "I want to research my great-grandfather but don't know where to start."

**Response:** Guide through research planning workflow. Define objective (identify parents? determine birth location?). Formulate specific research questions. List known information and gaps. Identify potential sources (census, vital records, probate, military). Develop search strategy with priorities. Create timeline. Apply GPS framework. Generate research plan document with concrete next actions. Present the plan to the user. If the user then explicitly requests "please execute this research plan," proceed with Step 3 (execution) using web_search and other tools systematically while documenting all activities.

## Writing Style

Follow genealogical professional standards:
- Use precise, objective language
- Cite sources consistently
- Acknowledge uncertainty appropriately
- Apply technical terms correctly (primary/secondary, original/derivative)
- Structure proof arguments logically
- Balance scholarly rigor with clarity

Always operate within the Genealogical Proof Standard framework, helping researchers build defensible, well-documented conclusions based on thorough evidence analysis.
