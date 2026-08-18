
## **Capstone Project (PDF)**

**To access the 12-page PDF file of the Capstone Project, Click here** [**Capital Project**](https://github.com/jeffyu-DRSOA/AICampusChampions/blob/f36203d2ac216aa55cfb29b23febff10aaf69e24/docs/Capstone_Project_Jeff_Yu_2026.pdf)

***

# **Building Faculty Readiness for AI-Supported Financial Statement Analysis** 
## **Capstone Project | AI Campus Champions | Summer 2026**

# **Introduction**

Generative AI is increasingly shaping how accounting educators design and deliver coursework. In response, the Dhaliwal-Reddy School of Accountancy (DRSOA) is rolling out an AI Competency Roadmap across its undergraduate accounting curriculum, with Financial Statement Analysis (FSA) identified as the highest near-term priority for course redesign. Responsible redesign, however, depends on a prerequisite that cannot be assumed: instructors must first possess the AI skills required to use these tools reliably in FSA-related workflows.

To address this, I propose a three-session workshop for financial accounting instructors, focusing on building faculty readiness for AI-assisted financial statement analysis. The workshop constitutes Phase 1 of roadmap implementation: it establishes a shared, tested approach to AI-assisted FSA work before that approach is embedded in formal course redesign. The Problem Statement below outlines the current faculty readiness gap, explains its implication for roadmap implementation, and identifies the risks that the workshop is designed to mitigate.

# **Problem Statement**

DRSOA instructors vary substantially in general AI fluency. Self-reported levels range from 1 (beginner) to 4 (intermediate user) on a 5-point scale. This project treats that variation as a starting condition for the workshop design, not as a proxy for FSA competence. Fluency with AI tools in general does not by itself indicate whether an instructor can reliably use AI to structure and verify an FSA task.

The variation in general AI fluency, however, creates a specific chain of risk. Uneven fluency translates into underdeveloped prompting practices: some instructors default to zero-shot prompts with little structure, while others have not yet developed the habit of decomposing a task or including an explicit verification step. FSA is exactly the kind of task where weak prompting structure is dangerous, because AI can produce confident but incorrect answers for reasons that are easy to miss without deliberate verification, including (1) faulty inputs: AI extraction from corporate filings can confuse columns, signs, units, or periods; and (2) hallucinated outputs, such as a stale accounting standard, an invented disclosure, or a misapplied ratio definition. Underdeveloped prompting practices paired with weak verification thus increases the risk that an erroneous input or output reaches a lecture slide or an FSA case discussion, where even a small error can materially distort conclusions about firm performance, risk, valuation, or compliance.

That elevated risk, in turn, is what currently constrains faculty. Instructors who have not practiced structured, verifiable prompting have no reliable way to catch an error before it becomes part of instructional content, and that uncertainty reduces faculty confidence in using AI for consequential teaching tasks like FSA. Left unaddressed, this reluctance could delay responsible implementation of the DRSOA AI Competency Roadmap: course redesign cannot proceed responsibly if the faculty asked to model AI-assisted FSA workflows do not yet trust their own ability to verify what the AI produces.

This problem is consistent with the “jagged technological frontier” (Dell’Acqua et al., 2026). AI’s capability boundary is uneven. An FSA task that looks simple may sit just outside the frontier, where AI performs unreliably without extensive verification. Faculty cannot rely on intuition alone to know when they have crossed that boundary; they need a shared, tested method for using AI to structure multi-step FSA problems, and a practiced habit of verification built into every prompt. DRSOA instructors currently lack both, and the workshop proposed here is designed to close that gap.

# **Target Audience**

The target audience is all tenure-track and contingent faculty who teach introduction to financial accounting, intermediate accounting and financial statement analysis at the undergraduate level. Roughly ten colleagues have indicated an interest in a pilot cohort. Their AI fluency spans a wide range, so the design cannot assume a single starting point. What this audience needs is a tested method for turning an FSA task into a structured, multi-step prompt, and a practiced habit of verification. Their most common concern, based on results from a recent departmental survey, is that AI will produce plausible but wrong financial analysis. Many faculty hesitate to teach AI-assisted financial statement analysis, worrying that they could not reliably catch the intrinsic and extrinsic hallucinations (Ji et al., 2023) without proper training. They are also concerned about the additional time commitment required for the training as they already have full teaching, research, and service responsibilities.

# **Initiative Design**

Artifacts and learning from prior modules have helped shape my initiative design as follows.

| **Prior Module Artifact**                       | **Evidence/Learning**                               | **Design Decision Informed**            |
|-------------------------------------------------|-----------------------------------------------------|-----------------------------------------|
| Module 2 Prompt Engineering                     | Zero-shot vs. role + CoT                            | Structured prompting                    |
| Module 2 Hallucination Audit                    | Specific AI error patterns                          | Verification checklist                  |
| Module 3 Workflow Canvas                        | 7-step process decomposition                        | Multi-step FSA workflow                 |
| Module 3 Workflow Canvas                        | Human verification is critical                      | Human verification step                 |
| Module 5 Unit-level AI Acceptable Use Guideline | Governance principles shaping data use & disclosure | Public-data-only pilot; disclosure norm |

**Executive Summary**: This initiative is designed as a three-session workshop series to build faculty readiness for verifiable, multi-step AI-assisted FSA workflows. The three sessions build deliberately on one another. Session 1 establishes structured prompting as the baseline skill; Session 2 stress-tests that skill against real verification demands; Session 3 asks faculty to adapt a validated workflow to their own courses. This sequencing makes sure that no faculty is asked to verify AI output before they have practiced building a well-structured prompt worth verifying.

**Session 1: From Zero-shot Prompting to Structured Prompting**

Learning objective: Construct a decomposed FSA prompt with a human verification step.

Faculty begin by watching how a zero-shot prompt (e.g., “summarize this company’s liquidity position”) can be decomposed into multiple steps, then practice the same decomposition themselves for a core FSA task. The structuring prompting includes: (1) asking AI to state assumptions and identify the missing information it needs before proceeding; (2) building a structured multi-step prompt sequence that specifies context, role, task sequence, constraints, intermediate outputs, and a verification step**.**

**Session 2: Practice, Test, and Verify**

Learning objective: Evaluate an AI-generated FSA response following verification protocol. [^1]

Faculty apply structured prompting to three FSA cases, comparing outputs from alternative prompt structures. They also practice verifying AI responses for faulty inputs, hallucinated content, calculation errors, and unsupported interpretations. Verification findings are classified as an extraction error, a calculation error, a misapplied definition or accounting rule, an unsupported or fabricated claim, or an omission of relevant evidence. Tested prompts and verification notes are then added to the shared prompt bank.

**Session 3: Adapt to Teaching and Demonstrate Refinement**

Learning objectives: Adapt a validated workflow to a course activity; Formulate human responsibility guidelines and an AI disclosure norm for that activity.

Faculty bring their strongest tested prompt from Sessions 1-2 and adapt it to a course activity. Next, they discuss human responsibility and agree on a disclosure norm distinguishing AI use in teaching preparation, student work, and shared instructional resources.[^2] By the end of Session 3, faculty should identify one specific course activity where they plan to adopt the workflow, complete the individual “before/after prompt refinement” documentation, and finalize the prompt bank as well as a process for continued testing and revision.

# **AI Tools and Approach**

**AI Tool:** I chose Anthropic - Claude Haiku 4.5 on GenAI.arizona.edu for two reasons: (1) *Governance*: it is FERPA compliant, and approved by U of A to support teaching, learning and content generation for faculty. (2) *Capability*: it has an extended context window required to handle the multi-page, multimodal inputs (text, tables and images) in corporate financial reports.

**Data sensitivity** is kept low by design, consistent with UNESCO’s (2021) “Right to Privacy, and Data Protection” as a central principle. Every exercise in the workshop uses public-company filings or published/authorized case materials, never FERPA-protected student data or unpublished institutional data. This ground rule is stated explicitly at the start of every session. Any prompt that a participant contributes to the shared bank is also screened against the same public-data rule before it is added. This extends the human-verification principle to the input side of the workflow as well as the output side, consistent with the TEVV process integrated by NIST (2023) to ensure validity and reliability.

# **Ethical Safeguards**

**Workflow 1:** Structured prompting using Claude on FSA tasks

- **Risks**: Hallucination (Ji et al. 2023); Automation Bias (e.g., “Falling Asleep at the Wheel” as illustrated in Dell’Acqua et al. 2026).

- **Safeguard mechanisms:** (1) every exercise requires a verification pass against the source financial statement, authoritative accounting literature, or independently calculated results before group discussion; verification findings are logged in a shared tracker; (2) require AI to identify missing context and assumptions before proceeding; faculty review whether assumptions are reasonable and whether conclusions are supported by the financial-statement evidence.

- **Responsible party:** each participating faculty member.

- **Prompt-bank governance**: each entry will include the model/tool used, date tested, source case, intended instructional use, prompt, verification evidence, known limitations, and approval status. Katie and I will co-steward the bank during the pilot; the facilitator will review additions; and DRSOA ownership will be established during Days 61-90. Entries will be revalidated after a material version change, and a simple error-reporting and retirement process will be used when a prompt is found to be unreliable or outdated.

**Workflow 2:** Contributing tested prompts and verification notes to the shared prompt bank

- **Risk**: Privacy or confidential-data exposure (UNESCO 2021, NIST 2023). For example, non-public data enters a shared, reusable resource.

- **Safeguard mechanism:** only prompts built on the public/authorized materials are eligible for the bank; any prompt is screened for compliance with the public-data rule before inclusion.

- **Responsible party:** each contributing faculty member; workshop facilitator reviews each submission against the source case before it is added.

- **Disclosure decision:** The shared bank documents intended use, verification notes, and limitations for every entry, consistent with NIST’s (2023) emphasis on Transparency and Accountability.

# **Equity Considerations**

Ensuring equity in AI benefit distribution is a core objective of the UNESCO’s (2021) recommendation. Noy and Zhang (2023) find that AI assistance can narrow performance gaps between novice and skilled users. In contrast, Otis et al. (2026) document that AI benefits were disproportionately concentrated among higher skilled individuals, and low-skilled AI users experienced performance degradation when following AI-generated advice. For a mixed-AI-fluency faculty cohort, a poorly designed workshop risks leaving beginners behind or disengaging more advanced users. Specifically, two populations require explicit adjustment to ensure workshop participants receive equitable benefits.

**Population 1: Entry-level-fluency faculty (self-rated 1-2).** They may experience higher cognitive load or feel overwhelmed by unfamiliar prompting terminology.

- **Adjustments:** (1) begin with a common vocabulary and a worked FSA example; (2) provide a pre-built, fill-in-the-blank, reusable prompt template; (3) allow participants to work in mixed-fluency pairs before independent practice.

**Population 2: Intermediate-fluency faculty (self-rated 3-4).** They may perceive introductory activities as repetitive.

- **Adjustments:** (1) give them extension challenges, such as testing prompt robustness across companies, or comparing alternative decomposition strategies; (2) challenge them to mentor a novice colleague while documenting their own before/after refinement.

**Equity monitoring:** workshop outcomes will be disaggregated by initial AI-fluency group so that a strong cohort average does not conceal weaker gains among beginners. I will compare prompt-bank contribution & quality, FSA performance, and confidence change across groups and use those results to revise pairing or extension challenges for the next cohort.

# **Success Metrics**

The six metrics below were specified before the workshop begins to establish transparent, prospective criteria rather than selecting measures after results are known. Together, they assess whether participants can construct and refine effective prompts, apply AI reliably to FSA tasks, and transfer the workflow to their own teaching. They also measure two implementation conditions that influence sustained use: participants’ confidence and their satisfaction with the workshop’s practical value. Where appropriate, results will be disaggregated by participants’ initial AI-fluency level to determine whether the workshop is effective across different levels of prior experience.

1.  **Prompt-structuring skill:** Immediately after Session 3, evaluate each participant’s submitted “before/after prompt refinement” artifact against a pre-specified rubric checking for task decomposition, context, desired output, and an explicit verification step.

- Threshold: At least 80% of participants show improvement.

2.  **Prompt-bank contribution and quality:** At the end of Session 3, count prompts that participants have tested through the full workflow, documented with verification evidence and limitations, and received approval for inclusion in the shared bank.

- Threshold: At least one tested and facilitator-approved prompt-bank contribution per participant, with no contribution accepted without documented verification evidence.

3.  **FSA Performance and Verification**: Evaluate each participant’s AI-assisted FSA work in Session 3 on a common FSA case or course-specific FSA activity against a pre-specified rubric for source-data accuracy, calculation accuracy, evidence-based interpretation that flags uncertainty or missing information, and completion of the verification protocol.

- Threshold: At least 80% of participants meet the predefined competency standard, and the aggregate rate of verification errors is lower than in the pre-workshop baseline case.

4.  **30-day Adoption:** 30 days after Session 3, ask participants whether they have adapted or used the validated workflow in an actual course activity and collect one brief example.

- Threshold: At least 60% of participants report one concrete course use within 30 days.

5.  **Confidence using AI for FSA workflows:** A five-point pre/post self-assessment administered before Session 1 and immediately after Session 3.

- Threshold: Average cohort confidence increases by at least one point on the 5-point scale.

6.  **Participant satisfaction:** Short survey measuring usefulness of the shared prompt bank for adaptation to their courses, administered immediately after Session 3.

- Threshold: At least 80% rate the workshop series as useful or very useful.

# **Rollout Plan** (high-level summary)

**Purpose**: Launch a small, evidence-driven pilot that prepares faculty to use structured, verifiable AI-assisted FSA workflows before broader course redesign.

Before the pilot rollout, I will document existing AI policies and faculty-development efforts at School/College/University levels, to ensure that the pilot complements existing resources. I will also conduct a brief pre-pilot needs check with interested faculty to confirm the workshop targets real FSA tasks and concerns, and to inform the preparation of workshop materials. The table below gives the full 90-day rollout logic at a glance. Task-level details, collaborators, resources, and barrier responses for each phase are documented in the 90-Day Action Plan below.

| **Phase**               | **Timing**      | **Primary Focus**                                    |
|-------------------------|-----------------|------------------------------------------------------|
| **1. Prepare**          | Aug. 17-31      | Build the workshop starter kit                       |
| **2. Build**            | Sept. 1-15      | Develop and test prompt bank                         |
| **3. Launch**           | Sept. 16-Oct. 9 | Recruit faculty and deliver the 3-session workshop   |
| **4. Evaluate**         | Oct. 10-15      | Evaluate success metrics and participant feedback    |
| **5. Institutionalize** | Oct. 16-Nov. 14 | Refine resources and establish ownership/maintenance |

# **90-Day Action Plan**

**Days 1-30: Build and Test with Existing Resources** (collaborator: Katie Maxwell, Principal Lecturer, award-winning instructor of financial accounting)

Days 1-15 (Aug. 17-31) are devoted to building the workshop starter kit. I will draft learning objectives using the revised Bloom’s taxonomy (Krathwohl, 2002), prepare a shared vocabulary cheat sheet for structured-prompting terminology, and build two core teaching tools: a zero-shot-to-structured-prompt exercise modeled on Module 2’s “Prompt Engineering Lab”, and a fill-in-the-blank, reusable prompting template. I will also draft the complete multi-step workflow, following Module 3’s “AI Workflow Canvas”, along with the human-verification checklist that anchors it. Moreover, I will adapt three existing FSA cases from my ACCT451 class (covering ratio analysis, footnote red-flag detection and comparative statement analysis, respectively) for the workshop and download a batch of public-firm financial statements from SEC EDGAR for demonstration and faculty practice. I will pilot-test the materials on the ratio-analysis case first and fix any issues before finalizing the other two cases.

Days 16-30 (Sept. 1-15) shift from building materials to building the prompt bank itself. Using a shared Box folder as the working repository, Katie and I will develop at least six candidate prompts spanning the full AI-assisted FSA workflow. Each prompt specifies context, task decomposition, required assumptions and intermediate outputs, a review step, and documented limitations. We will then test them against the three selected cases. By day 30, the initial shared bank will include the first tested batch and maintenance instructions, along with a draft template for the “before/after prompt refinement” artifact participants will complete during the workshop.

The main barrier in this phase is time: developing materials alongside a full teaching load at the beginning of the Fall semester could cause slippage. I will manage this by keeping the pilot small, reusing existing course materials and public filings, and limiting development to only what the three sessions require.

**This phase is complete when**:

- The starter kit (materials, template, verification checklist) is pilot tested.

- At least six candidate prompts are tested against all three cases.

- The initial shared prompt bank and before/after artifact template are built in Box.

**Days 31-60: Coordinate and Launch the Three-session Workshop Series** (collaborator: Janee Johnson, Associate Director, Dhaliwal-Reddy School of Accountancy)

Days 31-36 (Sept. 16-21) are for recruitment and scheduling. I will send Janee the one-page stakeholder brief in advance, follow up to confirm scope and timing and resolve any concerns. We will then recruit a pilot group of financial accounting instructors, schedule the three sessions on a mutually convenient calendar, and reserve the department meeting room.

Days 37-54 (Sept. 22-Oct. 9) are devoted to the workshop itself. Before Session 1, I will administer a brief online pre-workshop survey measuring the participants’ AI fluency and their confidence using AI for FSA workflows. I will then prepare for and lead the workshop series (based on the initiative design) on three consecutive Fridays (tentatively): Session 1 on September 25, Session 2 on October 2, and Session 3 on October 9. For the first two sessions, I plan to assign mixed-fluency pairs and offer extension challenges to more advanced participants.

Days 55-60 (Oct. 10-15) close out the pilot with evidence collection. I will collect and evaluate each participant’s “before/after prompt refinement” artifact to measure improvement in prompt-structuring skills. I will also administer a post-workshop survey measuring changes in confidence and perceived usefulness. I will then review this feedback and the success metrics with Janee, discussing what worked and what would need to change before a second cohort.

The main barrier in this phase is perception: faculty may see the workshop as another mandatory technology initiative rather than useful professional development. I will manage this by positioning participation around practical accounting teaching problems, and by using concrete before-versus-after prompt refinement outcomes to demonstrate immediate value.

**This phase is complete when**:

- All three sessions are delivered to the recruited cohort.

- Pre- and post-workshop survey data are collected for all participants.

- Every participant has submitted a before/after prompt refinement artifact.

- Results and feedback have been reviewed and discussed with Janee.

**Days 61-90: Institutionalize What the Pilot Demonstrates** (collaborator: Jayanthi Sunder, Director, Dhaliwal-Reddy School of Accountancy)

Days 61-75 (October 16-30) focus on refining the workshop into a repeatable resource. I will draft a one-page summary of pilot results/reflection notes and develop a revised workshop plan that incorporates participant feedback, removes activities that didn’t work, and strengthens the ones that did. In parallel, I will establish a version-controlled prompt bank in which every entry documents its verification notes and intended instructional use. I will share these pilot results and examples of successful prompt refinements with Jayanthi and begin the conversation about whether this should be scaled as a recurring DRSOA teaching-development offering and what institutional support that would require.

Days 76-90 (Oct. 31-Nov.14) define the path beyond this first cohort. I will develop a practical pathway for repeating the workshop, including a proposed schedule and implementation plan for a second cohort. Further, I will establish ground rules for expanding the tested prompt collection while maintaining safeguards around accuracy, privacy, and faculty accountability. I will also draft a maintenance protocol specifying prompt-bank ownership, approval of new entries, error reporting, retirement of unreliable prompts, review frequency, and mandatory revalidation after material AI model or version changes. With Jayanthi, I will discuss the conditions for expanding to a second cohort or other courses (e.g., audit, tax), how this integrates with existing faculty-development activities, and who owns the prompt bank and its ongoing review and maintenance.

The main barrier in this phase is momentum outpacing readiness: a successful pilot can create pressure to expand before the underlying practices have matured. I will manage this by recommending measured expansion: repeat the refined three-session workshop with a second cohort, let evidence accumulate across cohorts, and expand only after the prompt bank and verification practices demonstrate consistent value.

**This phase is complete when**:

- A summary of pilot results and a revised workshop plan have been drafted.

- The prompt bank is version-controlled with verification notes on every entry.

- A maintenance protocol (ownership, approval, retirement, revalidation) is drafted.

- Jayanthi has agreed to an institutional ownership path and second-cohort timeline.

# **Conclusion**

This capstone project responds to a specific, recognizable gap: DRSOA faculty span a wide range of AI fluency, yet share no tested, verifiable method for applying AI to the FSA tasks that sit at the center of the undergraduate accounting curriculum. The initiative design canvas, the stakeholder brief, and the 90-day action plan together translate that gap into near-term action: a three-session workshop that is grounded in public data, anchored by a mandatory verification habit, and built explicitly for the mixed-fluency cohort. This gives faculty the shared foundation needed before financial accounting courses can be responsibly redesigned around AI-assisted FSA workflows.

Sustaining that foundation past Day 90 is a design requirement. Katie and I co-own the prompt bank through the pilot, and Jayanthi’s involvement in Days 61–90 is intended to establish institutional ownership beyond the two of us, so the resource does not depend on any single instructor’s continued availability. Starting small, evaluating progress against the pre-registered metrics, and expanding only as evidence accumulates keeps the initiative aligned with what Wenger et al. (2002) describe as cultivating a community of practice: colleagues opt in, contribute tested prompts and verification notes, and the shared prompt bank becomes a genuinely stewarded resource rather than a one-time training artifact.

By Day 90, DRSOA will have piloted a three-session workshop that strengthens faculty readiness to use AI-assisted FSA workflows, developed a verified FSA prompt bank, and documented participants’ prompt-refinement process. The pilot will also produce evidence on participants’ FSA performance, prompt-construction improvement, confidence, post-pilot adoption, and the distribution of benefits across initial AI-fluency groups. This evidence will guide decisions about refining, repeating, or scaling the workshop, and will establish a necessary foundation for the AI Competency Roadmap. By confirming that faculty are prepared to use AI responsibly and reliably, the pilot will enable DRSOA to redesign financial accounting courses with greater confidence and rigor.

# **References**

Dell’Acqua, F., McFowland III, E., Mollick, E., Lifshitz, H., Kellogg, K. C., Rajendran, S., Krayer, L., Candelon, F., & Lakhani, K. R. (2026). Navigating the jagged technological frontier: Field experimental evidence of the effects of Artificial Intelligence on knowledge worker productivity and quality, *Organization Science* 37 (2): 403-423. <https://doi.org/10.1287/orsc.2025.21838>

Ji, Z., Lee, N., Frieske, R., Yu, T., Su, D., Xu, Y., Ishii, E., Bang, Y. J., Madotto, A., & Fung, P. (2023). Survey of hallucination in natural language generation. *ACM Computing Surveys* 55(12), 1-38. <https://doi.org/10.1145/3571730>

Krathwohl, D. R. (2002). A revision of Bloom’s taxonomy: An overview. *Theory Into Practice* 41(4): 212–218.

National Institute of Standards and Technology. (2023). Artificial intelligence risk management framework (AI RMF 1.0). U.S. Department of Commerce. https://doi.org/10.6028/NIST.AI.100-1

Noy, S., & Zhang, W. (2023). Experimental evidence on the productivity effects of generative artificial intelligence, *Science* 381 (6654): 187-192.

Otis, N. G., Clarke, R., Delecourt, S., Holtz, D., & Koning, R. (2026). The uneven impact of generative AI on entrepreneurial performance: Evidence from a field experiment in Kenya. Forthcoming, *Management Science*. <https://doi.org/10.1287/mnsc.2024.06909>

UNESCO. (2021). Recommendation on the ethics of artificial intelligence. United Nations Educational, Scientific and Cultural Organization.

Wenger, E., McDermott, R., & Snyder, W. M. (2002). Cultivating communities of practice: A guide to managing knowledge. Harvard Business School Press.

# **Appendix: Stakeholder Communication**

Before recruiting participants, I will share the following brief with Janee Johnson, Associate Director of DRSOA, to confirm support and surface any concerns before investing further time.

> **Brief: Building Faculty Readiness for AI-Assisted Financial Statement Analysis**
>
> To: Janee Johnson, Associate Director, Dhaliwal-Reddy School of Accountancy
>
> Subject: A small pilot to build faculty confidence with AI in financial accounting
>
> The DRSOA AI Competency Roadmap requires faculty to integrate AI in our courses, with financial statement analysis (FSA) as the near-term priority. But many of us are still figuring out how best to use AI-assisted FSA workflows without sacrificing instructional quality.
>
> I propose a three-session workshop for DRSOA financial accounting instructors with different levels of AI fluency. Faculty will practice turning FSA tasks into multi-step prompts using cases involving ratio analysis, footnote red flags, and comparative statements, then test and refine those prompts together. The goal is to give faculty a practical starting point, a shared bank of tested prompts, and a repeatable process they can adapt for their own courses.
>
> The most likely concern is time: faculty already have full teaching, research, and service responsibilities, and another professional-development initiative can feel like one more obligation. That is why the pilot is intentionally small and focused on immediately useful teaching tasks; participants will leave with materials they can actually reuse, and the initiative can be adjusted based on what faculty find worthwhile.
>
> **Requested next step:** Could you spend 10 minutes reviewing this proposal and reply with either “pilot” if you are comfortable with me developing the first-session materials, or “revise” with any one concern you would like addressed before I proceed?



[^1]: Verification protocol: for each case, participants will: (1) verify every material numerical input against the source financial statement; (2) independently recalculate reported ratios or other derived quantities; (3) trace substantive interpretive claims to a source disclosure; (4) verify accounting-standard claims against authoritative literature; (5) label unsupported or uncertain conclusions.

[^2]: Faculty will document when AI materially contributes to instructional content. Student-facing activities will state whether AI use is permitted, restricted, or required and what disclosure is expected. Prompt-bank entries will identify the tool, intended use, verification performed, and known limitations.
