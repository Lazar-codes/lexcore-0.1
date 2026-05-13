LEXCORE — PLATFORM ARCHITECTURE
Legal Intelligence Platform for Serbian and European Law
Version 0.3 | Architecture Document (Locked) | 12 May 2026

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


1. VISION AND SCOPE

LexCore is a standalone desktop application that functions as a digital lawyer's
assistant. It combines a comprehensive Serbian legal database (SrbLex, 556K+
documents) with AI-powered analysis, document review, drafting, and production
capabilities. The platform operates with any LLM — local (Ollama) or cloud
(OpenRouter, Claude API, OpenAI, etc.) — and is designed to evolve into a
commercial SaaS product.

The core principle: AI serves as a reasoning and interface layer on top of a
robust, independently maintained legal database. The platform makes a general-
purpose LLM think and work like a Serbian lawyer — not through a single system
prompt, but through a structured methodology pipeline, a layered knowledge
system, and continuous learning from user feedback.


2. SYSTEM ARCHITECTURE OVERVIEW

┌─────────────────────────────────────────────────────────────────┐
│                         USER INTERFACE                          │
│  Chat Interface │ Document Viewer │ Source Panel │ Settings     │
│  (Desktop GUI via PyWebView — web app in native window)        │
│  Post-MVP. MVP exposes the engine through a CLI only.           │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                      MODE DISPATCHER                            │
│  Determines which "brain" to activate based on the task         │
│  Analysis │ Contract Review │ Drafting │ Precedent │ Simple Q&A │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                  CONTEXT ASSEMBLY ENGINE                        │
│  Selects and loads relevant knowledge within token budget       │
│  Tier 1 (principles) + Tier 2 (methodology) + Tier 3 (learned) │
│  + Topic Map triggers + SrbLex provisions + Corrections         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                     LLM REASONING LAYER                         │
│  LLM reasons within source, citation, and temporal constraints     │
│  Supports: single-call (large context) or chained (small local) │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                    VERIFICATION LAYER + CLAIM LEDGER             │
│  Decomposes LLM output into individual claims                   │
│  Each claim tracked: text, source type, cited article/case,     │
│    quote span, confidence level, citation/support status       │
│  Cross-checks citations against SrbLex source text              │
│  Runs deterministic consistency checks on documents             │
│  No citation marked verified without retrieved source text         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                    DOCUMENT ENGINE                               │
│  Reads/writes Word, PDF, Excel, images                          │
│  Produces clean amended files, summaries, comments; redlines later │
│  Drafts new documents from templates + LLM output              │
│  Enforces naming conventions and formatting standards            │
│  WRITES are post-MVP. MVP performs reads only.                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                    FEEDBACK & LEARNING                           │
│  Thumbs down + conversational corrections                       │
│  Corrections stored in Tier 3 (per-user)                        │
│  Periodic review for Tier 2 promotion (requires approval)       │
│  Post-MVP. MVP captures raw feedback only (Section 9.2a).       │
└─────────────────────────────────────────────────────────────────┘


3. OPERATING MODES

The platform uses different reasoning configurations ("brains") for different
tasks. Each mode loads different guidelines, uses different pipeline steps,
and produces different output formats. Modes are the primary mechanism for
preventing guideline overload — the LLM only sees what's relevant.

3.1 ANALYSIS MODE
    Purpose: Answer legal questions, interpret provisions, assess exposure.
    Pipeline: Qualify → Retrieve → Interpret → Synthesize
    Context loaded: Core methodology + interpretation methods + topic map
    Output: Structured analysis with sources, exposure assessment, caveats
    Self-critique: Yes (automatic for substantive questions)
    Web search: The platform can search online for doctrinal guidance,
    application examples, and comparative insights when SrbLex provides
    the law text but the user needs guidance on how to apply it.

3.2 CONTRACT REVIEW MODE
    Purpose: Review uploaded contracts for issues and risks.
    Pipeline: Identify type → Consistency check (deterministic) →
             Proofreading pass (semantic errors, party name swaps like
             lessor/lessee, grammatical mistakes, typos) →
             Load relevant law → Clause-by-clause analysis → Synthesis
    Context loaded: Contract review methodology + relevant domain checklist
                    + ZOO provisions + lex specialis per topic map
    Output: Issues list (Critical/Significant/Minor) + exposure assessment
    Self-critique: Yes (always for document review)
    Key principle: The system must aim for the "great catch" — discovering
    something legally off that isn't immediately obvious. This is the
    highest-value capability. Catching typos matters, but catching a
    substantive legal problem the client didn't notice is what makes
    the platform indispensable.

3.3 DRAFTING MODE
    Purpose: Create new legal documents (tužba, podnesak, ugovor, etc.)
    Pipeline: Determine document type → Search for template/examples
             (SrbLex or online) → Draft structure → Draft content →
             Consistency check → Format check
    Context loaded: Document templates + formatting rules + relevant law
    Output: Complete document file (.docx) with proper formatting
    Self-critique: Yes (review draft before presenting)

3.4 AMENDMENT MODE
    Purpose: Modify existing documents per instructions.
    Pipeline: Read document → Understand structure → Apply changes →
             Consistency check → Produce clean output + change summary
    Context loaded: Formatting rules + relevant domain guidelines
    Output: Clean amended document with change summary; comments/suggestions optional
    Self-critique: No (user provides specific instructions)

3.5 PRECEDENT SEARCH MODE
    Purpose: Find relevant court practice and analyze case law.
    Pipeline: Qualify legal question → Search SrbLex (court_practice) →
             Rank by court hierarchy → Summarize holdings
    Context loaded: Precedent search methodology + court hierarchy rules
    Output: Ranked list of decisions with holdings and relevance assessment
    Self-critique: No (factual retrieval, not analysis)

3.6 SIMPLE Q&A MODE
    Purpose: Quick answers, definitions, simple app/help questions, and short legal lookups.
    Pipeline: Non-legal app/help questions may use direct LLM response with minimal context.
              Legal provision lookups always retrieve from SrbLex, even when the answer is short.
    Context loaded: Tier 1 only for non-legal questions; SrbLex source text for legal lookups.
    Output: Concise text response with citation when legal content is involved.
    Self-critique: No

Each mode can be selected explicitly by the user or inferred from the input.
"Review this contract" → Contract Review. "Draft a tužba" → Drafting.
"What does Član 580 ZOO say?" → Simple Q&A. Ambiguous inputs default to
Analysis mode.

Mode definitions are stored as configuration files, not hardcoded. Adding a
new mode or tweaking an existing one means editing a config file, not
rewriting code. This is important because modes will be refined significantly
between versions based on real usage.

MODE-TO-PHASE MAPPING:
    Analysis (3.1) → Phase 2 baseline, Phase 3 full
    Simple Q&A (3.6) → Phase 2 (degenerate Analysis mode, same pipeline)
    Contract Review (3.2) → Phase 4 (MVP killer workflow)
    Precedent Search (3.5) → Phase 3 capability surface; not an MVP
        deliverable unless contract review needs case-law search in the
        first useful version. Treat as Phase 3 stretch.
    Drafting (3.3) → Phase 5 (post-MVP)
    Amendment (3.4) → Phase 5 (post-MVP, depends on Document Engine writes)

    MVP MODES: Analysis, Simple Q&A, Contract Review.
    POST-MVP MODES: Precedent Search, Drafting, Amendment.


4. KNOWLEDGE ARCHITECTURE — THE TIER SYSTEM

4.1 TIER 1 — PLATFORM PRINCIPLES
    Scope: Universal, non-negotiable, always loaded
    Size: ~200 tokens (15-20 sentences maximum)
    Who can change: Platform owner only (admin access)
    Storage: Single configuration file, version-controlled

    Content:
    - Never state law without citing the specific provision (član, stav, tačka)
    - Never present LLM training knowledge as verified — flag it explicitly
    - When SrbLex has the text, use it verbatim — do not paraphrase from memory
    - Always identify temporal applicability before substantive analysis
    - Flag uncertainty explicitly rather than answering confidently
    - Always establish which party the client is before analysis
    - Frame ALL findings from the client's exposure perspective
    - Distinguish between provisions with real sanctions and those without
    - For document review/drafting, perform self-critique before final output
    - Every output with legal claims must distinguish: SrbLex-verified,
      platform-derived, and LLM-supplementary content
    - Consistency checking is always on unless user explicitly opts out

4.2 TIER 2 — GENERAL GUIDELINES
    Scope: Universal for all users/installations, curated
    Size: ~500-800 tokens per mode (only relevant section loaded)
    Who can change: Platform owner; promotion from Tier 3 requires approval
    Storage: Directory of markdown files, organized by mode and domain

    Structure:
    lexcore-knowledge/
    ├── methodology/
    │   ├── interpretation-methods.md    (gramatičko, sistematsko, teleološko...)
    │   ├── norm-hierarchy.md            (lex superior/specialis/posterior)
    │   └── source-evaluation.md         (how to weigh different sources)
    ├── modes/
    │   ├── analysis.md                  (analysis mode guidelines)
    │   ├── contract-review.md           (review mode guidelines)
    │   ├── drafting.md                  (drafting mode guidelines)
    │   ├── amendment.md                 (amendment mode guidelines)
    │   └── precedent-search.md          (search mode guidelines)
    ├── domains/
    │   ├── contracts-general.md         (ZOO-based review methodology)
    │   ├── contracts-entertainment.md   (performer agreements, ZASP, checklists)
    │   ├── contracts-lease.md           (zakup specifics)
    │   ├── criminal-defense.md          (defense strategy, BSD fees)
    │   ├── litigation.md                (tužba, podnesak methodology)
    │   └── echr.md                      (ECHR application methodology)
    ├── formatting/
    │   ├── serbian-legal-style.md       (language, defined terms, conventions)
    │   ├── court-documents.md           (submission formatting)
    │   └── contracts.md                 (contract formatting conventions)
    └── templates/
        ├── tuzba.md                     (structure, required elements)
        ├── podnesak.md
        ├── ugovor-general.md
        ├── zalba.md
        ├── zahtev-troskovi.md
        └── izjava.md                    (statements)

    The system is NOT limited to these document types. Any legal document
    can be reviewed, amended, or drafted. The templates above are starting
    points — new templates are added as needs arise. The platform handles
    any document the user provides, even without a matching template.

    Initial content seeded from Seraphiel's practice patterns:
    - Contract review: check defined term consistency, party name accuracy,
      date and number cross-references, signatory blocks
    - Entertainment contracts: overtime, stand-by, cancellation fees,
      transport/accommodation, product placement, CGI/AI, ZASP collective rights
    - Fee calculations: determine ratione temporis tariff applicability,
      BSD 50% rule, PDV applicability, per-item calculation with tariff references
    - Issue classification: Critical / Significant / Minor — present critical first
    - Exposure framing: not "this violates the law" but "here is the client's
      practical exposure and the actual consequence of non-compliance"

    Guidelines are written as principles with examples, not rigid procedures.
    They tell the LLM what to care about, not what exact steps to follow.
    This preserves the LLM's ability to think critically and catch unexpected
    issues — the "great catch" capability that makes the platform valuable.

4.3 TIER 3a — FIRM KNOWLEDGE BASE (future, multi-tenant)
    Scope: Shared within a law firm/organization
    Size: Variable
    Who can change: Firm administrator
    Storage: Shared database partition, importable/exportable

    This tier serves as a common rules set for the firm. It can be
    imported when onboarding a new firm — a firm admin configures
    their institutional knowledge, and every lawyer in the firm
    inherits it automatically. Individual users then build their
    own Tier 3b on top.

    Content examples:
    - "Our firm always uses this confidentiality clause structure"
    - "Standard performer checklist for our entertainment practice"
    - "Our billing rates and fee calculation procedures"
    - Firm-wide correction patterns accumulated from all lawyers

4.4 TIER 3b — INDIVIDUAL USER PROFILE
    Scope: Per-user, private
    Size: Variable, grows from usage
    Who can change: Automatically from feedback + manual edits
    Storage: User-partitioned database

    Content types:
    - Preference corrections (style, formatting, terminology choices)
    - Factual corrections (wrong article cited, outdated tariff, missed law)
    - Methodological corrections (skipped analysis step, wrong hierarchy)
    - Each correction tagged with: type, context, trigger conditions,
      date, application count

    Only contextually relevant corrections are loaded per request.
    Corrections matching the current task context: ~200-400 tokens.

4.5 TIER 2 CONTENT AUTHORING

Tier 2 markdown files are written by a Serbian-qualified lawyer (initially
Seraphiel). The files are part of the product's intelligence, not
documentation. Content authoring runs in parallel with code phases — each
code phase has a matching content deliverable, and a phase is not done
until both ship.

Content schedule:
    Phase 1: methodology/source-evaluation.md
             methodology/norm-hierarchy.md
    Phase 2: modes/analysis.md
             methodology/interpretation-methods.md
             modes/simple-qa.md
    Phase 3: formatting/serbian-legal-style.md
             (Precedent Search content deferred unless it becomes MVP)
    Phase 4: modes/contract-review.md
             domains/contracts-general.md
             domains/contracts-entertainment.md (initial seed)
             formatting/contracts.md
    Phase 5+: drafting/amendment guides, additional domain files

Files are versioned in git alongside code. Tier 3b promotion (Section 9.3)
adds to these files over time; the initial set is hand-authored. If forced
to choose between writing code and writing Tier 2 content for a given
phase, content wins — code without Tier 2 produces unreliable output.


5. KNOWLEDGE CONFLICT RESOLUTION

When SrbLex data, platform guidelines, and LLM training data conflict:

    HIERARCHY (highest authority first):

    1. SrbLex source text and metadata — authoritative for what the law,
       case, or legal source actually says. The retrieved text is the
       ground truth. The LLM must never answer from training memory when
       the actual text is available from SrbLex.

    2. Temporal applicability rules — which version of the law applies
       to the facts at hand. Current consolidated text is NOT always the
       applicable text. For past events, old tariffs, transitional
       provisions, deadlines, and procedural history, the system must
       determine which version was in force at the relevant time.
       This is a first-class rule, not a user correction. The system
       must actively ask: "which version applies to these facts?"
       before proceeding with analysis.

    3. User/firm corrections (Tier 3b/3a) — authoritative for methodology,
       preferences, known practice patterns, and reminders about what
       to check. User corrections can say "always check old tariff
       ratione temporis" or "for performer agreements, also check ZASP."
       They CANNOT override what the retrieved law text actually says.

    4. Platform methodology (Tier 2) — authoritative for how to reason.
       Interpretation methods, analysis structure, output format.

    5. LLM supplementary knowledge — always flagged. If the LLM knows
       relevant doctrine, comparative law, or ECHR principles not in
       the platform's files, it may contribute — but must FLAG the
       content as "LLM assessment — not verified against source text."

    RULES:

    For positive law (text of statutes, articles):
        SrbLex is always authoritative. Current text is not always
        applicable text — temporal rules must be checked first.

    For methodology (how to analyze):
        Platform guidelines (Tier 2) prevail over LLM's general tendencies.
        The LLM follows the platform's analysis methodology, not its own.

    For doctrine, theory, comparative insights:
        The LLM's knowledge supplements the platform but must be flagged.

    For user corrections:
        Corrections prevail over methodology and preferences but never
        override the retrieved law text itself.

    OUTPUT TRANSPARENCY:
        Every output distinguishes claim sources visually:
        - [VERIFIED] — cross-checked against SrbLex text
        - [PLATFORM] — derived from Tier 2 methodology
        - [LLM ASSESSMENT] — from LLM training, not independently verified


5A. CLAIM LEDGER

Every legal output is internally decomposed into individual claims.
This is the mechanism that makes verification concrete rather than
a generic "cross-check pass."

    CLAIM RECORD:
    - claim_id: unique identifier
    - claim_text: the specific legal statement being made
    - source_type: srblex_source | platform_methodology | legal_inference | llm_assessment
    - cited_provision: exact article/case reference (e.g., "čl. 580 st. 1 ZOO")
    - retrieved_text_span: the exact text from SrbLex used as evidence
    - source_document_id: SrbLex identifier for the underlying document
    - source_span_start: character offset of the retrieved span within the source
    - source_span_end: end offset of the retrieved span
    - applicable_version: which version of the law was used
        (gazette ref, version date, in-force range)
    - applicable_date_basis: why this version was selected
        (contract date | event date | filing date | hearing date |
         current date | user-specified)
    - retrieval_timestamp: when the source was retrieved
    - confidence: high | medium | low
    - citation_status: citation_verified | citation_unverified | citation_contradicted
        (does the citation reference resolve to a real provision in SrbLex?)
    - support_status: source_supported | unsupported | contradicted | llm_supplementary
        (does the retrieved text actually support what the claim says?)
    - mode: which operating mode produced the claim
    - matter_id: case/matter context (nullable for general Q&A)
    - session_id: chat session reference

    QUALITY GATES:
    - No citation can be marked citation_verified unless the claim ledger
      links it to exact retrieved text from SrbLex (resolvable via
      source_document_id + source_span_start/end).
    - Every claim citing positive law must record applicable_version and
      applicable_date_basis. Claims without version metadata are flagged
      confidence=low and the user is prompted to confirm temporal
      applicability.
    - Legal conclusions may be source_supported rather than exact text
      matches; the ledger must show the verified source text and the
      reasoning bridge.
    - No contract review can finish without deterministic consistency
      checks completing first.
    - No cloud LLM provider can be used without visible user opt-in
      confirming that document content will be sent to a third-party API.

    The claim ledger is internal — the user sees the tagged output
    ([VERIFIED], [PLATFORM], [LLM ASSESSMENT]). But the ledger stores
    the full chain of evidence behind each tag. This supports:
    - Debugging: when a claim is wrong, trace exactly where it came from,
      which version of the law was used, and why that version was chosen
    - Evaluation: measure citation accuracy across test datasets
    - Learning: when a user corrects a claim, the ledger captures what
      went wrong and what the correct source should have been


6. LEGAL TOPIC MAP

A structured lookup table connecting factual patterns to applicable legislation
beyond the obvious primary law. Ensures the system catches lex specialis
requirements that a general search would miss.

6.1 STRUCTURE
    Each entry:
    - Trigger keywords (what to look for in the document or query)
    - Additional legislation to consult
    - Reason (why this connection matters)
    - Key provisions to pull from SrbLex

6.2 INITIAL SEED (from practice patterns)
    Financial leasing + sublease → Zakon o finansijskom lizingu
    Agricultural land + purchase → Zakon o poljoprivrednom zemljištu (čl. 72)
    Employment + foreign national → Zakon o zapošljavanju stranaca
    Performer + likeness/AI → ZASP (čl. 115-120, čl. 78)
    Construction + permit → Zakon o planiranju i izgradnji
    Consumer contract → Zakon o zaštiti potrošača
    Personal data in contract → Zakon o zaštiti podataka o ličnosti
    Real estate transaction → Zakon o prometu nepokretnosti
    (To be expanded collaboratively)

6.3 GROWTH MECHANISM (Phase 7+)
    The growth mechanism described below is part of the Feedback &
    Learning phase. MVP topic map is hand-seeded only (Section 6.2
    initial seed plus additions during Phase 4 contract review work).

    When the system misses an applicable law and the user corrects it:
    1. Correction stored in Tier 3b
    2. System extracts: what keywords were present, what law was missing
    3. Proposes a new topic map entry for user review
    4. Approved entries added to the topic map permanently

    Eventually, the system can proactively suggest entries:
    "In 3 of 4 recent employment reviews, you also checked ZZS for
    foreign nationals. Add as automatic trigger?"

6.4 TOKEN COST
    Minimal. Only matching entries are loaded (~50-100 tokens).
    The map itself is a lightweight index, not full law text.
    Matched entries trigger SrbLex lookups for actual provisions.


7. DOCUMENT ENGINE

7.1 SUPPORTED FORMATS
    Input: .docx, .doc (converted), .pdf, .xlsx, .xls, .csv, images (OCR)
    Output: .docx (primary), .pdf (export)

    MVP: read-only. Writes (amended documents, drafted documents) are
    post-MVP. MVP contract review outputs are structured reports,
    not modified .docx files.

7.2 FILE NAMING CONVENTION (post-MVP, when writes ship)
    New documents:
        {YYYYMMDD}_{DocumentType}_{Parties}_{DDMonYYYY}.docx
        Example: 20260509_Tužba_Imlek_vs_Srbotrade_9May2026.docx

    Amended documents:
        {YYYYMMDD}_amended_{OriginalName}_{DDMonYYYY}.docx
        Example: 20260509_amended_UG-PRIME-MAKSIMOVIĆ_D_9May2026.docx

    Subsequent versions:
        {YYYYMMDD}_amended_v2_{OriginalName}_{DDMonYYYY}.docx
        Date in filename always reflects when that version was produced.

    RULE: Original files are NEVER modified or deleted. The system always
    produces a new file alongside the original.

7.3 DOCUMENT WORKFLOWS

    Read & Analyze (MVP):
        1. Extract text + structure (preserve paragraph/heading hierarchy)
        2. Run deterministic consistency checks (defined terms, party names,
           dates, numbers, cross-references, signatory blocks)
        3. Pass extracted text + consistency report to LLM for substantive review
        4. Present findings with issue classification (Critical/Significant/Minor)

    Amend (Post-MVP Clean Copy):
        1. Read document structure and preserve formatting where practical
        2. LLM determines what to change based on user instructions
        3. Produce a clean amended .docx alongside a change summary
        4. Optionally add comments/suggestions for important edits
        5. Run consistency check on amended version

    Amend (Future Tracked Changes):
        1. Unpack .docx XML and apply edits as true Word tracked changes
        2. Run consistency check on amended version
        3. Output amended file with all changes visible
        4. This is a later feature after clean-copy amendment is stable

    Draft New Document (Post-MVP):
        1. LLM determines document type and structure
        2. Search SrbLex for examples/templates, or search online
        3. If user attached a template, work from the template
        4. Generate document content following formatting guidelines
        5. Run consistency check
        6. Output formatted .docx file

7.4 DETERMINISTIC CONSISTENCY CHECKER (runs before LLM, no token cost)
    - Defined term extraction and usage consistency
    - Party name consistency (nominative/genitive/dative/accusative forms)
    - Semantic role swaps (e.g., "lessor" used where "lessee" intended,
      "zakupodavac" vs "zakupac" in wrong context)
    - Date consistency across document
    - Numerical consistency (amounts, calculations, cross-references)
    - Signatory block vs. preamble party consistency
    - Cross-reference validation (references to other članovi within document)
    - Basic proofreading: typos, incomplete sentences, missing words
    Always runs unless user explicitly says "skip consistency check."

    SCOPE OF GUARANTEES:
    The consistency checker is heuristic, not exhaustive. Its measured
    quality is evaluated against the curated test set only. The system
    does not claim — and cannot claim — that it catches every consistency
    issue in arbitrary documents. Test set performance is the floor;
    real-world performance varies with document quality and complexity.

7.5 DOCUMENT ACCESS MODES (post-MVP)
    Folder mode and chat-based file uploads are post-MVP UI features.
    MVP accepts a single file path via CLI argument.

    Chat Mode (post-MVP):
        User uploads a file or pastes text in the chat interface.
        System processes and returns results/files in the conversation.

    Folder Mode (post-MVP):
        User points LexCore at a directory on their filesystem.
        System can read any file in that directory.
        Output files are saved alongside originals (never overwriting).
        "Review everything in the Maksimović folder" — system processes
        all documents in the specified folder.


8. TOKEN EFFICIENCY AND MODEL ROUTING

8.1 TOKEN BUDGET
    Target: System overhead under 2,000-3,000 tokens total.
    This is the starting point. If output quality suffers from too little
    context, the budget can be scaled up selectively. If quality suffers
    from too much context (LLM drowning in instructions), it can be
    trimmed. Each context component is independently toggleable — a
    feature-flag system allows enabling/disabling individual guideline
    sections without code changes. The architecture supports both
    directions: adding more and removing.

    Tier 1 principles:        ~200 tokens  (always loaded)
    Tier 2 guidelines:        ~500 tokens  (mode-relevant section only)
    Tier 3 corrections:       ~300 tokens  (context-matched only)
    Topic map matches:        ~100 tokens  (trigger entries only)
    SrbLex provisions:     ~1,000 tokens  (specific articles, not whole laws)
    Consistency report:       ~200 tokens  (if applicable)
    ─────────────────────────────────────
    Total overhead:        ~2,300 tokens

    Remaining context: available for document text + LLM reasoning.

    The 2,300-token overhead is a starting calibration on a clean MVP
    workload (one retrieved law, 7-15 article references). Real contract
    reviews may retrieve 20-40 provisions across multiple laws, pushing
    SrbLex content to 4,000-6,000 tokens. This is fine on large-context
    models. On small local models, the chained-mode pipeline (Section 8.2)
    handles this by feeding sections sequentially.

    There is no hard cap. The targets are starting calibration, not
    architectural constraints.

8.2 SMART MODEL ROUTING
    At startup, the platform detects the LLM's capabilities:

    Large context model (>32K, via API — OpenRouter, Claude, etc.):
        - Single-call mode
        - Load more context, fuller SrbLex excerpts
        - Can process entire documents in one pass
        - Self-critique in same call or follow-up call

    Small context model (<16K, local Ollama):
        - Chained mode (map-reduce)
        - Call 1: Triage (identify document type, parties, framework)
        - Calls 2-N: Section-by-section analysis (3-4 clauses per call)
        - Final call: Synthesize findings into consolidated analysis
        - Each call stays within context limit
        - Token cost is higher (multiple calls) but works on limited hardware
        - On local models, tokens are free — latency is the only cost

    The platform determines routing automatically based on provider config.
    No user configuration needed.

8.3 SELF-CRITIQUE (ADVERSARIAL REVIEW)
    For Analysis, Contract Review, and Drafting modes:
        After the main LLM pass, a second call reviews the output.
        "Find every weakness, unsupported claim, missed issue."
        Both the analysis and the critique are presented to the user.

    For Amendment, Precedent Search, and Simple Q&A:
        No self-critique (user gives specific instructions or factual retrieval).

    Toggle: User can request "review quickly" to skip self-critique,
    or "review thoroughly" to force it even in modes where it's off by default.


9. FEEDBACK AND LEARNING SYSTEM

9.1 FEEDBACK MECHANISMS (post-MVP)

    Thumbs Down:
        Quick negative feedback on a response.
        System asks: "What was wrong?"
        Options: Legal error / Formatting / Missing information / Other
        Based on category + context, creates a Tier 3b correction automatically.

    Conversational Correction:
        User explains what was wrong in natural language.
        "No, BSD fees for this case should use the old tariff for hearings
        that happened before July 2025."
        System extracts the correction, categorizes it (factual/methodological/
        preference), and stores in Tier 3b with full context.

9.2 CORRECTION STORAGE (post-MVP)
    Each correction record:
    - Type: factual | methodological | preference
    - Context: mode, legal area, document type, specific trigger
    - What was wrong: description of the error
    - Correct approach: what should be done instead
    - Date created
    - Times applied: count of subsequent uses
    - Promoted: whether it's been promoted to Tier 2

9.2a EARLY FEEDBACK CAPTURE (FROM DAY ONE — MVP REQUIREMENT)
    From the first usable version, store every interaction outcome:
    - Original prompt / user query
    - Retrieved sources (what SrbLex returned)
    - System answer / output
    - User rejection or correction (if any) — manually flagged via CLI
    - Mode used
    - Matter / document context
    - Error category: citation | law | reasoning | formatting | missing issue
    No promotion workflow. No automatic correction loading. Just capture
    the raw data. This becomes the evaluation dataset and training data
    for the learning system built later. Do not lose early feedback.

9.3 TIER PROMOTION WORKFLOW (post-MVP)
    Corrections accumulate in Tier 3b. Periodically (on user request or
    scheduled), the system presents promotion candidates:

    "These corrections appear universally applicable:
     1. [FACTUAL] Always check ZASP čl. 115-120 for performer AI clauses
        — Applied 8 times, always relevant
     2. [METHODOLOGICAL] For BSD calculations, verify tariff version
        ratione temporis before calculating
        — Applied 12 times

     Promote to general guidelines? [Review each]"

    User reviews, approves, rejects, or edits each candidate.
    NOTHING enters Tier 2 without explicit approval.
    User can also demote Tier 2 entries back or delete them.


10. DATA LAYER

10.1 SRBLEX INTEGRATION
    SrbLex is the primary legal knowledge base.
    556,289 documents: 93K legislation, 99K court practice, 17K opinions,
    21K court bulletins (VSS/VKS/VS 2005-2025, US 2009-2025), 870 intl.
    8.4 GB SQLite database. 98.7% text coverage.

    Integration model: Read-only bridge. LexCore never writes to SrbLex.
    SrbLex is maintained as an independent data product.

    Abstraction: LexCore talks to a "Legal Knowledge Base" interface.
    SrbLex is one implementation. Future jurisdictions (Croatian, Bosnian,
    EU-focused) would implement the same interface with different data.
    SrbLex is the default and deeply integrated, but not hardcoded into
    every function.

    TEMPORAL / VERSION HANDLING:
    Every statute and case retrieval must carry version metadata:
    - Version date (which amendment/version of the law)
    - Službeni glasnik reference (number and year of publication)
    - "In force as of" date
    - "In force until" date (if superseded or repealed)
    Current consolidated text is NOT always the applicable text.
    For past events, old tariffs, transitional provisions, deadlines,
    and procedural history, the system must determine which version
    was in force at the relevant time and retrieve that version.
    This is critical for ratione temporis analysis.

    ACCEPTED RISK — TEMPORAL COVERAGE GAPS:
    SrbLex temporal metadata coverage may be incomplete for some laws,
    especially older statutes and certain bylaw types. When version
    metadata is absent from a retrieval:
    - The claim is flagged confidence=low
    - The output explicitly states "version metadata unavailable —
      please confirm temporal applicability for the facts at hand"
    - The system does not silently assume the current consolidated text
      is the applicable text
    This is a real-world limitation of the upstream data product.
    The architecture handles it gracefully rather than pretending
    the data is always complete.

    Updates: Settings page to point to a new SrbLex database file.
    System detects new version, verifies integrity, reconnects.
    As SrbLex grows, LexCore benefits automatically.

10.2 LOCAL DATABASE
    Desktop mode: SQLite (zero setup, embedded)
    Server mode: PostgreSQL + pgvector

    Stores:
    - Document metadata and processing state
    - Semantic chunks with embeddings
    - Chat sessions and message history
    - Tier 3 corrections and user profiles
    - Topic map entries
    - Scrape run history
    - Feedback records

    Schema includes user_id from day one for future multi-tenant support.

10.3 VECTOR EMBEDDINGS
    Model: nomic-embed-text via Ollama (local, no cloud dependency)
    Dimensions: 768
    Storage: JSON in SQLite, native vector in pgvector
    Used for: Semantic search component of hybrid search

10.4 HYBRID SEARCH
    Combines keyword search (SQL LIKE/FTS) with semantic search (cosine
    similarity on embeddings). Results merged via Reciprocal Rank Fusion.
    Searches both SrbLex and local database.

10.5 CASE / MATTER MANAGEMENT
    The platform organizes all work by client and case/matter. This is the
    fundamental unit of organization — every document, analysis, chat session,
    and correction is associated with a client and case.

    MVP scope: matter_id and client_name fields exist in the schema and
    are accepted as CLI arguments. The folder structure below is a
    convention — the MVP does not auto-create or enforce it.

    FOLDER STRUCTURE (post-MVP UI feature):
    workspace/
    ├── Imlek/
    │   ├── Tužba_vs_Srbotrade/
    │   │   ├── original/              (uploaded/received documents)
    │   │   ├── amended/               (platform-produced amendments)
    │   │   ├── drafts/                (platform-generated documents)
    │   │   ├── analysis/              (exported analysis reports)
    │   │   └── correspondence/        (or any user-created subfolder)
    │   └── Ugovor_distribucija/
    │       ├── original/
    │       └── amended/
    ├── Slavic_Artists/
    │   ├── Maksimović_Prime_Production/
    │   │   ├── original/
    │   │   └── amended/
    │   └── Bela_Nedelja_Baš_Čelik/
    │       ├── original/
    │       └── amended/
    └── ...

    RULES:
    - Users can create any subfolder structure within a case
    - Platform suggests default subfolders (original, amended, drafts)
      but does not enforce them
    - Case context is available to the LLM — when working within a case,
      the system knows the client, the matter type, and can reference
      other documents in the same case
    - Chat history is per-case — conversations about a contract review
      stay with that case, not in a global chat log
    - Case metadata: client name, matter type, date opened, status
      (active/archived), assigned lawyer (multi-tenant), notes
    - Searching within a case vs. across all cases — user can scope
      searches to a specific client or matter

    DATABASE:
    - Cases table: id, client_name, matter_name, matter_type,
      date_opened, status, user_id, notes, folder_path
    - All documents, chat sessions, corrections linked to case_id
    - Schema supports multi-tenant: each user sees only their cases,
      firm admins see all

    FUTURE:
    - Case templates (new litigation matter auto-creates standard subfolders)
    - Deadline tracking and reminders
    - Conflict checking (new client vs. existing opposing parties)
    - Case archiving with retention policies


11. LLM PROVIDER LAYER

11.1 SUPPORTED PROVIDERS

    Ollama (default):
        Local, fully offline, free. Models: llama3.1:8b, nomic-embed-text.
        Platform detects Ollama, checks installed models, offers to pull
        missing ones.

    OpenAI-Compatible (universal):
        Covers: OpenRouter, Together AI, Groq, DeepInfra, Fireworks,
        Mistral API, vLLM, llama.cpp, LM Studio.
        Configuration: base URL + API key + model name.
        Presets for common providers (one-click setup).

    OpenAI Direct:
        Native OpenAI API. Models: gpt-4o, etc.

    Anthropic Direct:
        Native Anthropic API. Models: claude-sonnet-4, claude-opus-4, etc.
        Embeddings fall back to Ollama (Anthropic has no embedding API).

11.2 PROVIDER DETECTION
    At startup: check if configured provider is available.
    If not: fall back to Ollama. If Ollama unavailable: show setup guidance.

    For embeddings: always prefer Ollama nomic-embed-text (free, local,
    consistent). Only use cloud embeddings if Ollama is unavailable.


12. MCP INTEGRATION (POST-MVP)

LexCore is primarily a standalone application. MCP is an additional
access point, not the core architecture. MCP integration is post-MVP.

12.1 LEXCORE AS MCP SERVER
    Exposes LexCore's capabilities to external LLM environments:
    - search_legislation(query, filters)
    - search_court_practice(query, filters)
    - get_article(law_id, article_numbers)
    - analyze_legal_question(query)
    - review_contract(file_path)

    Claude Desktop or any MCP client can call these tools.
    Allows using LexCore from Claude without switching windows.

12.2 LEXCORE CONSUMING MCP SERVERS
    LexCore can use external MCP tools for supplementary capabilities:
    - Web search (for template discovery, doctrinal research)
    - File system access
    - Future: specialized legal databases for other jurisdictions


13. USER INTERFACE (POST-MVP)

MVP exposes the engine via CLI only. The desktop GUI ships in Phase 6,
after the engine works end-to-end on the killer workflow.

13.1 DESKTOP APPLICATION
    Technology: PyWebView (native window wrapping web UI).
    Same codebase for Windows, Linux, macOS.
    Runs locally — no internet required for core functionality.

13.2 INITIAL UI DESIGN

    Chat Interface (main view):
        Full-screen conversation, like Claude Desktop.
        User types, system responds.
        Handles: analysis, questions, drafting instructions, everything.

    Source Panel (collapsible side panel):
        Shows retrieved SrbLex sources when system uses them.
        Click to read full text.
        Keeps chat clean while providing source transparency.

    Document Viewer (split view for document work):
        When reviewing a contract, document appears alongside chat.
        System highlights issues directly in document view.
        Click an issue to see full analysis in chat.

    Top Bar:
        Mode selector (Analysis / Contract Review / Drafting / etc.)
        Workspace folder path
        Status indicator (LLM connection, SrbLex status)

    Settings:
        LLM provider configuration (provider presets + custom)
        SrbLex database path
        Tier management (view/edit Tier 2 guidelines)
        Correction review (Tier 3 → Tier 2 promotion)

    Design: Minimal, dark theme, professional. No dashboards, no complex
    navigation, no feature bloat. A chat window with supporting panels.
    Additional features added incrementally based on actual need.


14. MULTI-TENANT READINESS

Built for single user now. Architecture anticipates commercial product.

14.1 CURRENT (Single User)
    - All tiers active, one user
    - SQLite local database
    - Tier 3b = the only user profile

14.2 FUTURE (Multi-Tenant SaaS)
    - User accounts with authentication
    - Tier 3a: firm-level shared knowledge base (importable)
    - Tier 3b: individual user profiles within a firm
    - Role-based access (admin, lawyer, paralegal)
    - Shared SrbLex instance, per-tenant Tier 3 partitions
    - PostgreSQL backend with tenant isolation
    - Web-hosted deployment (Docker/Kubernetes)
    - Subscription billing

    Database schema includes user_id from day one.
    Tier system designed with firm/individual separation from the start.
    No architectural refactoring needed for multi-tenant transition.


15. SECURITY AND COMPLIANCE

15.1 DATA HANDLING
    - All legal data sourced from official public sources
    - SrbLex data: publicly available legislation and published court decisions
    - No proprietary database dependencies
    - Client documents processed locally — never sent to cloud unless
      user explicitly chooses a cloud LLM provider
    - With Ollama: 100% offline operation, nothing leaves the machine

15.2 FUTURE CONSIDERATIONS
    - Encryption at rest for client documents
    - Audit logging for compliance
    - Data retention policies per client
    - GDPR compliance for EU deployment


16. TECHNOLOGY STACK

    Component               Technology
    ─────────────────────────────────────────────────────
    Language                 Python 3.11+
    API Framework            FastAPI (async)
    Desktop GUI              PyWebView (post-MVP)
    Database (Desktop)       SQLite + aiosqlite
    Database (Server)        PostgreSQL 16 + pgvector
    ORM                      SQLAlchemy 2.0 (async)
    Document Processing      python-docx + docxtpl (templates),
                             PyMuPDF/pypdf (PDF), openpyxl (Excel)
    LLM (Default)            Ollama (llama3.1:8b + nomic-embed-text)
    LLM (Cloud)              OpenAI-compatible API (universal)
    Vector Search            Cosine similarity / pgvector
    Task Scheduling          APScheduler
    CLI                      Click + Rich
    Deployment               Docker, Kubernetes, native install


17. FILE STRUCTURE

    lexcore/
    ├── src/lexcore/
    │   ├── api/                 FastAPI server + REST endpoints
    │   ├── cli/                 Command-line interface (MVP surface)
    │   ├── config/              Settings (env-aware, deployment modes)
    │   ├── db/                  Database engine + sessions
    │   ├── models/              SQLAlchemy models
    │   ├── llm/
    │   │   ├── base.py          Abstract provider interface
    │   │   ├── ollama.py        Ollama provider
    │   │   ├── openai_compat.py Universal OpenAI-compatible provider
    │   │   ├── anthropic.py     Anthropic provider
    │   │   └── factory.py       Provider creation + routing
    │   ├── engine/
    │   │   ├── modes/           Mode definitions (analysis, review, draft...)
    │   │   ├── context.py       Context assembly + token budget manager
    │   │   ├── verification.py  Claim verification against SrbLex
    │   │   ├── claim_ledger.py  Claim decomposition, tracking, evidence chain
    │   │   └── critique.py      Self-critique / adversarial review
    │   ├── knowledge/
    │   │   ├── tiers.py         Tier loading + management
    │   │   ├── topic_map.py     Legal topic map + trigger matching
    │   │   └── corrections.py   Feedback storage + promotion logic
    │   ├── documents/
    │   │   ├── reader.py        Read Word/PDF/Excel/images (MVP)
    │   │   ├── writer.py        Produce Word documents (post-MVP)
    │   │   ├── consistency.py   Deterministic consistency checker
    │   │   ├── naming.py        File naming convention enforcement
    │   │   └── formatter.py     Formatting rules application
    │   ├── search/
    │   │   ├── hybrid.py        Keyword + semantic + RRF fusion
    │   │   ├── srblex.py        SrbLex bridge (read-only)
    │   │   └── embeddings.py    Embedding generation + storage
    │   ├── feedback/
    │   │   ├── collector.py     Raw capture (MVP) + thumbs/correction (post)
    │   │   └── promoter.py      Tier 3 → Tier 2 promotion workflow
    │   ├── cases/
    │   │   ├── manager.py       Case/matter CRUD + folder management
    │   │   ├── context.py       Case-aware context for LLM sessions
    │   │   └── search.py        Within-case and cross-case search
    │   └── mcp/                 MCP server interface (post-MVP)
    ├── knowledge/               Tier 2 guideline files (markdown)
    │   ├── methodology/
    │   ├── modes/
    │   ├── domains/
    │   ├── formatting/
    │   └── templates/
    ├── ui/                      Web UI (post-MVP)
    ├── deploy/
    │   ├── docker/
    │   └── scripts/             Install scripts (Windows/Linux)
    ├── tests/
    ├── pyproject.toml
    └── README.md


18. DEVELOPMENT PHASES

    CORE FRAMING:
    LexCore is a legal verification and review engine that happens to
    have a CLI (MVP) or chat (post-MVP) as its interface. It is NOT
    "AI legal chat with documents." This framing keeps the architecture
    honest: optimize for citation accuracy, source grounding, and claim
    reliability — not conversational quality or response speed.

    BUILD ORDER:
        core engine → CLI → eval harness → API → frontend

    NOT:
        frontend → hope the legal engine catches up later

    KILLER WORKFLOW (MVP TARGET):
    "Review this Serbian contract and find issues with cited legal sources."
    Concretely, this CLI command must work end-to-end:

        lexcore review-contract path/to/contract.docx --client "Buyer"

    And it must return:
    - Critical / Significant / Minor issues
    - Cited SrbLex provisions for each substantive issue
    - Temporal / version metadata for cited law
    - Deterministic consistency findings
    - Claim ledger entries persisted for every legal claim
    - Evaluation score if run against a fixture in the test set

    If this one workflow works beautifully — with verified citations,
    deterministic consistency checks, client exposure assessment, and
    the occasional "great catch" — the platform has a spine. Everything
    else builds on this foundation.

    MVP BOUNDARY:
    MVP = Phase 0 through Phase 4 inclusive, delivered as a CLI tool.
    No frontend. No drafting. No amendments. No SaaS. No tracked changes.
    No MCP integration. No web UI. No folder mode.

    Phase 5 (Drafting), Phase 6 (Desktop GUI), Phase 7 (Feedback System)
    are pre-1.0 enhancements, not MVP. They begin only after Phases 0–4
    are stable against the evaluation suite.

    What "MVP done" looks like:
    - The `lexcore review-contract` CLI command runs end-to-end
    - Returns Critical/Significant/Minor issues with verified SrbLex citations
    - Every legal claim recorded in the claim ledger with applicable_version
      and applicable_date_basis
    - 15 of 20 contract-review samples in the evaluation set produce
      correct issue identification with verified citations
    - All deterministic consistency checks run without false negatives
      ON THE CURATED EVALUATION SET (no broader claim is made)

    NON-GOALS FOR MVP:
    - Frontend / GUI of any kind
    - SaaS / multi-tenant deployment
    - Mobile application
    - Drafting Mode
    - Amendment Mode (including clean-copy amendment)
    - Precedent Search Mode (Phase 3 stretch only)
    - True .docx tracked changes
    - Full firm knowledge system (Tier 3a)
    - Tier 3 → Tier 2 promotion workflow
    - Topic map auto-growth
    - Billing / subscription management
    - Broad jurisdiction support beyond Serbian law
    - Voice input / dictation
    - MCP server / client integration
    - Direct scraping of legal sources (SrbLex is consumed as an
      external data product; scraping is a separate workstream)
    - Folder mode / chat upload UI
    - Embeddings via cloud provider
    These are all future features. They must not distract from making
    the core verification engine reliable.

    NOTE ON LOCAL MODELS:
    Local small models (llama3.1:8b) are suitable for routing, extraction,
    summarization, and offline fallback. For substantive legal reasoning —
    applying interpretation methods, catching clause conflicts, assessing
    exposure — a stronger model is recommended (larger local model or
    cloud API via OpenRouter/Claude/OpenAI). The architecture supports
    both, but users should be informed that output quality scales with
    model capability.


    Phase 0 — Evaluation Bedrock (minimum unblocking set)
        Build the smallest test dataset that lets Phases 1–4 measure themselves:
        - 10 legal Q&A with known-correct answers and citations
        - 5 contract review samples with known issues (1 great-catch trap)
        - 10 article lookup tests (correct law, article, version, metadata)
        - 5 Serbian language edge cases (ćirilica/latinica, terminology)
        Drafting test cases are deferred to Phase 5, where they belong.
        Datasets grow incrementally each phase as real cases surface gaps.
        Definition of Done: Test suite exists, runs automatically via
        `lexcore eval`, all test cases have documented expected outputs,
        results are persisted for regression tracking.

    Phase 1 — SrbLex Bridge + Search
        Read-only legal database access, article retrieval, version
        metadata (gazette reference, effective dates, in-force status),
        keyword/FTS search, court practice search, source objects.
        No AI yet. Make legal retrieval boringly reliable.
        Tier 2 content deliverable: methodology/source-evaluation.md,
        methodology/norm-hierarchy.md.
        Definition of Done: 10 article lookup tests pass with correct
        law, article, version, and citation metadata.

    Phase 2 — Minimal Legal Chat (CLI)
        Provider abstraction (Ollama + OpenAI-compatible), simple
        Analysis mode + Simple Q&A mode, source-grounded answers,
        citation display, claim ledger. Output must distinguish
        verified, inferred, and uncertain claims.
        Tier 2 content deliverable: modes/analysis.md,
        methodology/interpretation-methods.md, modes/simple-qa.md.
        Definition of Done: 7 of 10 legal Q&A tests produce correctly
        cited, source-grounded answers. Claim ledger tracks every claim
        with full metadata (Section 5A).

    Phase 3 — Retrieval Quality
        Hybrid search (keyword + semantic + RRF), topic map triggers,
        legal area filters, court hierarchy ranking, temporal filters,
        query decomposition. This is where the product starts feeling
        "lawyerly."
        Tier 2 content deliverable: formatting/serbian-legal-style.md.
        Precedent Search Mode is a stretch goal here — implement only
        if Phase 4 contract review genuinely needs case-law search.
        Definition of Done: 9 of 10 legal Q&A tests pass. Topic map
        catches lex specialis in 90%+ of trigger cases on the test set.

    Phase 4 — Contract Review MVP (KILLER WORKFLOW)
        .docx/PDF reading, deterministic consistency checks, clause
        extraction, issue classification (Critical/Significant/Minor),
        proofreading pass, source-backed legal analysis, client exposure
        assessment. Output is a structured CLI report — NOT modified
        documents.
        Tier 2 content deliverables: modes/contract-review.md,
        domains/contracts-general.md, domains/contracts-entertainment.md
        (initial seed), formatting/contracts.md.
        Definition of Done: `lexcore review-contract` command works
        end-to-end. 4 of 5 contract review samples produce correct
        issue identification with verified citations. All consistency
        checks run without false negatives on the curated evaluation set.

        === MVP COMPLETE AT END OF PHASE 4 ===

    Phase 5 — Drafting + Document Production (post-MVP)
        Drafting Mode, Amendment Mode (clean-copy), drafting from
        templates/LLM knowledge, clean .docx generation, formatting
        rules, naming conventions, consistency checks on output.
        Add comments/suggestions to amended documents.
        True tracked changes is a LATER addition after this is stable.
        Phase 5 also adds the 3 drafting template tests deferred from Phase 0.
        Definition of Done: 8 of 10 drafting tests produce correctly
        formatted documents matching expected structure.

    Phase 6 — Desktop Application (post-MVP)
        PyWebView GUI: chat interface, source panel, document viewer,
        settings, provider status, case/matter selection. Keep it
        focused. The UI exposes the already-working engine — it does
        not hide unfinished logic.
        Definition of Done: All Phase 1-5 functionality accessible
        through the GUI. User can complete the killer workflow entirely
        within the desktop app.

    Phase 7 — Feedback + Learning (post-MVP)
        Thumbs down UI, correction extraction, Tier 3 storage,
        promotion review workflow. Use this only after base retrieval
        and citation system is stable — otherwise you risk teaching
        around foundational bugs.
        Note: raw feedback capture (prompts, sources, answers,
        rejections) starts in Phase 2 (Section 9.2a). Full learning
        system here.
        Definition of Done: Corrections are stored, retrievable,
        and loaded contextually. Promotion review UI works.

    Phase 8 — Hardening (post-MVP)
        Regression tests against full evaluation suite, adversarial
        test cases, packaging and installers, offline mode verification,
        database migration strategy, logging, crash recovery,
        backup/restore, performance profiling on the full 8.4 GB SrbLex.
        Definition of Done: All evaluation tests pass. Clean install
        works on fresh Windows and Linux machines. Full SrbLex loads
        and searches typical article/court-practice queries in <2 seconds
        on defined baseline hardware (to be specified before Phase 8).

    Phase 9 — Commercial / SaaS (post-MVP)
        Only after the desktop version is genuinely useful:
        Authentication, tenant isolation, Tier 3a firm knowledge,
        admin controls, billing, web deployment (Docker/Kubernetes),
        audit logs, stricter compliance, encryption at rest.

    Phase 10 — Extended Platform (future)
        Voice input / dictation for mobile use.
        Mobile application (iOS/Android).
        True .docx tracked changes.
        Additional jurisdiction support (Croatian, Bosnian, EU-only).
        Advanced case management (deadlines, conflict checking).
        Document collaboration (multiple lawyers on same case).
        MCP server / client integration.

    The platform is designed to be scalable — new features are added
    incrementally without requiring architectural refactoring.

    SECURITY-COMPATIBLE DECISIONS (built into architecture from Phase 0):
    Even before enterprise security is implemented, these irreversible
    architectural decisions must be security-compatible from day one:
    - Matter IDs and user IDs in all database schemas
    - Provider audit records (which LLM processed which document)
    - Document provenance tracking (who uploaded, when, what version)
    - Cloud/offline flags (clear distinction in data flow)
    - Clean boundaries around file access (no silent reads/writes)
    These are hooks, not implementations. They don't slow the MVP
    but they prevent painful refactoring later.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This document represents the LOCKED architecture as of 12 May 2026.
All design decisions were made collaboratively through architecture
review (v0.3-DRAFT → review → v0.3 LOCKED).

No code is to be written that contradicts this architecture without
first revising this document. Revisions get a new dated filename
(20260XXX_LexCore_Architecture_vN_DDMonYYYY.md) and a brief changelog
entry below.

CHANGELOG:
- v0.3 (12 May 2026): Locked. Applied reviewer edits to v0.3-DRAFT:
  MVP boundary set to Phases 0–4 CLI-only; Phase 0 trimmed (drafting
  tests moved to Phase 5); claim ledger extended (source_document_id,
  source_span_start/end, applicable_date_basis); Precedent Search
  demoted from MVP; consistency-check guarantees scoped to evaluation
  set; Tier 2 content authoring plan added; non-goals expanded; build
  order made explicit (engine → CLI → eval → API → frontend).
- v0.3-DRAFT (11 May 2026): Initial consolidated draft.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
