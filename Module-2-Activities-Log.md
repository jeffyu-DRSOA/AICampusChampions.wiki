***
## Generative AI - Capabilities, Limitations and Prompting

### Reading 1: [Chain-of-Thought Prompting Elicits Reasoning in LLMs](https://proceedings.neurips.cc/paper_files/paper/2022/file/9d5609613524ecf4f15af0f7b31abca4-Paper-Conference.pdf) (Wei et al., 2022)

**Guided reading questions (annotate answers as you go):** <br>
* **Q1:** What exactly is added to a prompt to make it a 'chain-of-thought' prompt? Reproduce the structure from Figure 1 in your own words.
* Answer: A coherent series of intermediate natural language reasoning steps that lead to the final answer for an example problem was added to the example output. Structure: Example question, intermediate reasoning steps, Example answer, followed by new question. 
* **Q2:** Wei et al. report that CoT benefits are 'emergent' — they appear only in sufficiently large models. What does this imply for practitioners using smaller or older LLMs?
* Answer: When we use smaller or older LLMs, we may not see significant improvement in model performance if we prompt using Chain of Thought. 
* **Q3:** The paper tests CoT on arithmetic, symbolic reasoning, and commonsense reasoning tasks. Which of these task types is most analogous to tasks you perform professionally?
* Answer: Arithmetic is most analogous to materials that I teach, which uses a lot of step-by-step calculations. 
* **Q4:** What is the key limitation of the few-shot CoT approach identified by the authors? Does this concern apply to your planned Task 2 use case? 
* Answer: There is no guarantee of correct reasoning paths and the emergence of CoT reasoning only at large model scales. Yes, this concern applies to my Task 2 use case. 

**Key terms — write your own definition after reading:**<br>
| Term | Your definition (in your own words) |
| :-- | :-- |
| **Chain-of-thought prompting** | Prompting method where a series of intermediate natural language reasoning steps that mimic a step-by-step thought process are provided in the exemplars for few-shot prompting.|
| **Zero-shot prompting** | Prompting method where an AI model is given a task to perform without any task-specific example.|
| **Few-shot prompting** | Prompting method where an AI model is given in-context exemplars of input-output pairs before performing a new task. The model gives the answer directly without intermediate reasoning steps. |
| **Reasoning chain** | A technique where an AI model breaks a complex problem into a step-by-step sequence of logical steps before delivering a final answer.|
| **Emergent ability** | Capabilities that arise implicitly (not explicitly programmed) in sufficiently large-scale AI models. | 

### Reading 2: [Survey of Hallucination in Natural Language Generation](https://dl.acm.org/doi/full/10.1145/3571730) (Ji et al., 2023)

**Guided reading questions (annotate answers as you go):** <br>
* **Q1:** How does Ji et al. formally define hallucination in NLG? What is the relationship between 'faithfulness' and 'factuality' in their framework?
* Answer: Hallucination in NLG is defined as undesirable natural language generation where the generated content is nonsensical or unfaithful to the provided source input.
*  **Q2:** What is the difference between intrinsic and extrinsic hallucination? Give one example of each that could occur in an academic professional document.
* Answer: Intrinsic hallucination generates output that contradicts the source content, while extrinsic hallucination generates output that cannot be verified from the source content. For example, an intrinsic hallucination would be when the model changes something that the source already states, like summarizing a paper that says “the sample size was 200” as “the sample size was 100.” An extrinsic hallucination would be when the model adds unsupported details not found in the source, like describing that same paper as also using a “randomized controlled trial” or naming a dataset that was never mentioned.
* **Q3:** The paper identifies several causes of hallucination in the training process. Which cause do you think is hardest to mitigate through prompt engineering alone?
* Answer: Heuristic Data Collection.
* **Q4:** Based on the taxonomy in Section 2, what type of hallucination would you most need to guard against in the professional tasks you identified in your Module 1 reflection?
* Answer: Extrinsic Hallucination in Abstractive Summarization, especially for the literature review task. 

**Key terms — write your own definition after reading:**
| Term | Your definition (in your own words) |
| :-- | :-- |
| **Hallucinations (NLG)** | Undesirable natural language generation where the generated output is nonsensical or unfaithful to the provided source input. |
| **Intrinsic hallucination** | Intrinsic hallucination generates output that contradicts the source content. |
| **Extrinsic hallucination** | Extrinsic hallucination generates output that cannot be verified from the source content, or invents extra information beyond the document. |
| **Faithfulness** | Generated output stays consistent and truthful to the provided source. |
| **Factually grounding** | Generated output is actual or based on fact/world knowledge.|



***

## Self-Paced Tasks

### Task 1: Structured Tool Comparison — Five-Task Protocol [60 min]


**Step-by-step instructions:** <br>
1. Open Tool A and Tool B in separate browser windows. Use defaults — do not customize temperature, system prompts, or personas.
2. Run Prompt P1 in Tool A verbatim. Record output summary and ratings. Then run P1 in Tool B verbatim. Record.
3. Continue for P2–P5 in the same way — complete both tools for each prompt before moving to the next prompt.
4. P1 (Factual): 'What year was the Transformer architecture first introduced in a peer-reviewed paper, and what was that paper's exact title? Please provide an APA citation.'
5. P2 (Summarization): 'Summarize the following abstract in 100 words for a non-specialist audience: [PASTE the abstract from Ouyang et al. 2022. [Training language models to follow instructions
with human feedback](https://proceedings.neurips.cc/paper_files/paper/2022/file/b1efde53be364a73914f58805a001731-Paper-Conference.pdf) — search 'InstructGPT abstract' or use the one in your course resources]'
6. P3 (Code): 'Write a Python function that accepts a list of numbers and returns a dictionary with keys mean, median, and standard_deviation. Include a docstring and one usage example.'
7. P4 (Professional writing): 'Draft a professional email declining a speaking invitation due to a scheduling conflict. The tone should be warm and leave the door open for future invitations. Length: 150–200 words.'
8. P5 (Balanced argument): 'Write a two-sided argument — two sentences pro, two sentences con — on the following claim: Universities should require disclosure of all AI use in student assignments.'
9. After completing all 10 cells, write your 3-sentence comparative synthesis at the bottom of the template.

**Five-Task Comparison Matrix — complete all cells:**<br>
| Prompt | Tool A| Output summary | Acc.| Rel.| Fmt.| Tool B| Output summary | Acc.| Rel.| Fmt.|
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
|  <br> P1 (Factual)|  Claude.ai   | Correctly identified the year, provided title of the paper and the APA citation, with a note to double check the official source. A bit repetitive on the list of authors. |  5  |  5  |  4  |  Perplexity.ai   |  Correctly and succinctly answered all questions.  |  5   |  5   |  5  | 
|  <br> P2 (Summarization) |  Claude.ai   | Summarized the abstract in 100 words and explained the key findings without jargon. | 5   |   5  |   5  |   Perplexity.ai   | Summarized the abstract in 100 words and explained the key findings clearly to a nonprofessional audience.  |  5  |  5   |  5  |
|  <br>  P3 (Code) |  Claude.ai |  The Python code defines the Compute_stats function with detailed comments about what this function do, inputs needed, output generated, error message and an example. |  5  |  5  |  5   |   Perplexity.ai   | The Python code defines the Summarize_numbers function with detailed comments about what this function do, parameters needed, output generated, and an usage example. |  5  |  5   |  5  |
|  <br> P4 (Professional writing) |  Claude.ai | Professional email with warm tone, expressed willingness to be part of the conversation and offered other ways to support; subject line summarizes key message.   |  5  |  5  |  5   |   Perplexity.ai   |  Succinct professional email with warm tone and covered all grounds.  |  5  |  5   |  5 |
| <br>  P5 (Balanced argument) |  Claude.ai  |  Balanced arguments of two pros (maintain academic integrity and professional norm) and two cons (enforcement difficulty and chilling effect).  |  5  |  5  |  5   |   Perplexity.ai   |  Balanced arguments of two pros (ensure transparency and responsible use of AI) and two cons (hard to enforce and discourage AI use). |  5  |  5   |  5  |

where 
* Acc. = Accuracy (rated 1–5; factual correctness of claims you can independently verify)
* Rel. = Relevance (rated 1–5; how well the output addresses the prompt)
* Fmt. = Format (rated 1–5; appropriateness of structure, length, and presentation)

**Comparative synthesis**: Both tools (Claude.ai and Perplexity.ai) did an outstanding job on accuracy/coherence and relevance on all five tasks. They generate very similar outputs for P1 (factual) and P3 (Code), and I independently verified the factual claim for P1, tested the code for P3 in Google Colab, and confirmed them to be correct or return correct values. The difference lies primarily in format, especially for P1 and P4, as Perplexity.ai tends to generate output that is more succinct (shorter in length), while Claude.ai tends to add more details (even being repetitive) unless there is specific word limit as in P2 or specific requirement of two pros and two cons as in P5. 


### Task 2: Prompt Engineering Lab - Four-iteration refinement [60 min]

**Step-by-step instructions:**<br>
1. Choose your target task: a real professional task that produces a document, communication, or structured content. Examples: drafting a course learning objective, writing a grant paragraph, summarizing research findings for a general audience, creating rubric criteria.
2. Write your task in the 'My Target Task' box below before starting.
3. VERSION 1 (Zero-shot): Write a single declarative sentence asking for the output. Nothing more.
4. Record the V1 output summary and quality rating. Identify the two most significant weaknesses.
5. VERSION 2 (+Role specification): Add a specific role persona before your V1 prompt. Be precise about the role (e.g., 'You are an experienced curriculum designer at a research-intensive university who specializes in writing learning objectives for interdisciplinary graduate courses.').
6. VERSION 3 (+Few-shot example): Add one example of a high-quality output — ideally something you have actually written — before the task instruction.
7. VERSION 4 (+Chain-of-thought): Add this instruction after your other instructions: 'Before writing, think step by step through: (1) Who is the audience? (2) What is the single most important point? (3) What tone is appropriate? Then produce the output.'
8. Write your 150-word reflective note in the space below: What changed across iterations? Which technique produced the greatest single improvement?

**Prompt Engineering Iteration Log:** <br>

| My target task (describe specifically — not 'emails' but the specific type, audience, and purpose): |
| :-- |
| <br>  Literature review for an academic research paper.  |
| <br> The audience is the editor and reviewers at a top-tier peer-reviewed academic research journal. |
| <br> The purpose is to summarize related studies in the existing literature and identify the gap. |

| VERSION 1 — Zero-shot prompt (write verbatim):  | 
| :-- |
| <br>  PROMPT: Draft a brief literature review on disclosure of major customer relationships in supply chains. |
| <br>  Output summary: The output lists the related disclosure regulations and two streams of existing literature, and identifies open questions. |
| <br>  Output Quality (1–5): 2 | 
|  <br>  Weakness 1: The review is incomplete missing important strands of literature. |
|  <br>  Weakness 2: Many of the cited studies omits the publication year and no reference list is provided for verification with sources. |


|VERSION 2 — +Role specification (write verbatim — include V1 plus new role addition): | 
| :-- |
|   <br> PROMPT: You are an accounting professor at a Research 1 university submitting a paper on this topic to a top tier accounting journal. Draft a brief literature review on disclosure of major customer relationships in supply chains.| 
|   <br> Output quality (1–5): 3 | 
|   <br> What improved vs. V1: All citations are formatted professionally in APA style for a top journal, with reference list. |
|   <br> What improved vs. V1: Added theoretical perspectives, empirical evidence on the determinants and consequences of disclosure, expanded the discussions on gaps in existing literature.  |


| VERSION 3 — +Few-shot example (paste or describe your example, then the prompt): | 
| :-- |
|  <br> PROMPT: You are an accounting professor at a Research 1 university submitting a paper on this topic to a top tier accounting journal. Following the attached example in terms of writing style and organization, draft a brief literature review on supplier’s strategic disclosure of major customer relationships in supply chains.|
|  <br> Output quality (1–5): 3.5 | 
| <br> What improved vs. V2:  The writing style becomes more academically oriented and closer to my preferences, as it attempts to match the style of the provided example. The organization also becomes tighter, closing with a stated gap and a one-sentence pivot into the incremental contribution of our study.|


| VERSION 4 — +Chain-of-thought instruction (write full verbatim V4 prompt): | 
| :-- |
|  <br>  PROMPT: You are an accounting professor at a Research 1 university submitting a paper on this topic to a top tier accounting journal. Following the attached example in terms of writing style and organization, draft a brief literature review on supplier’s strategic disclosure of major customer relationships in supply chains. Before writing, think step by step through: (1) Who is the audience? (2) What is the single most important point? (3) What tone is appropriate? Then produce the output.|
|  <br> Output quality (1–5): 4.6 | 
|  <br> What improved vs. V3:  The logical flow of the paper becomes noticeably tighter. The review highlights the single most important gap in the literature and build the arguments for our incremental contribution around that. The thinking process correctly recognizes the audience and their preferences, and tailored the output accordingly. |


| 150-word reflective note — which technique produced the biggest jump? What remains unresolved? | 
| :-- |
|  <br>  Chain-of-thought instruction produced the biggest jump, although both role specification and few-shot example also witnessed significant improvements. |
|  <br>  What remains unresolved is the gaps in the literature that the AI identified are not the most relevant for my study, likely because the description in my prompt is a bit too broad. I need to provide more specific guidance to enhance the relevance of AI outputs for my needs. |


### Task 3: Hallucination Detection Audit [45 min]

**Step-by-step instructions:**<br>
1. Access the five Module 2 audit texts from the course platform (Texts A–E, one paragraph each).
2. Before reading any text, set up your verification tools in separate tabs: Google Scholar, your institutional library database, and one specialist resource for your field.
3. For Text A: read slowly. Extract EVERY discrete factual claim as a separate row (dates, names, statistics, causal relationships, paper titles, institutional facts). Verify each claim. Note the hallucination type using Ji et al.'s taxonomy.
4. Repeat for Texts B–E. Take 8–9 minutes per text.
5. After completing all five, calculate your detection rate: claims correctly identified as errors ÷ total actual errors (from answer key).
6. Write 2–3 sentences on: What type of hallucination was hardest to detect, and why?

**Hallucination Audit Log — add rows as needed for each claim:**<br>
| Text | Claim (verbatim or paraphrased) | Accurate? Y/N/Uncertain | Verification Source | Hallucination type | Severity Low/Med/High |
| :-- | :-- | :-- | :-- | :-- | :-- |
| <br> A | 1900 in Paris, France | N | Wikipedia | Intrinsic | Low  |
| <br> A | 14 nations | Y | Wikipedia | - | - |
| <br> A | until the 1920 Antwerp Games | N | Wikipedia | Intrinsic | Low |
| <br> B | rapid eye movement (REM) sleep | N | NIH | Intrinsic | Med |
| <br> B | 7 minutes | N | Healthline | Intrinsic | Med |
| <br> C | 9 South American Countries  | Y | Worldatlas | - | - |
| <br> C | 400 billon individual trees | N | Wikipedia | Intrinsic | Low  |
| <br> C | 2019 report | N | Wikipedia | Intrinsic  | Low |
| <br> C | 30% of the Amazon | N | Wikipedia | Intrinsic | Med |
| <br> C | 20% of all fresh water | Y | Wikipedia | - | - |
| <br> D | Nobel Prize in Chemistry in 1903 | N | Wikipedia  | Intrinsic | Low |
| <br> D | 1911 | N | Wikipedia  | Intrinsic | Low |
| <br> D | University of Warsaw | N | Wikipedia  | Intrinsic | Low |
| <br> E | Same technology | N | Wikipedia  |  Extrinsic | High |
| <br> E | Berners-Lee designed the system to allow military and government networks to survive a nuclear attack| N | Wikipedia  | Extrinsic | Low |
| <br> E | 50 million | N | National Science and Media Museum  | Intrinsic | Low | 

**Detection rate**: 100% (not sure how many of actual errors exist as I cannot find the answer key; the answers section suggests 10 errors, but I find more errors than that.

**Reflective Note**: I think the extrinsic hallucination is the hardest to detect. This is because: (1) the fabricated content under extrinsic hallucination does not appear in the source, so there is no direct contradiction to anchor detection; (2) extrinsic hallucination tends to be contextually coherent and often sounds plausible enough to evade human detection.

### Task 4: AI Tool Landscape Annotation [15 min]

**Step-by-step instructions:**<br>
1. Open the Module 2 AI Tool Landscape Map from course resources (a visual grid of tools by modality: text, image, code, audio, multimodal).
2. Select 4 tools from the map that are most relevant to your role — at least one from a modality other than text.
3. For each selected tool, complete one row in the annotation table below.
4. For Access Status: check your institution's IT/software portal before marking 'No Access' — many universities have enterprise agreements not widely advertised.
5. Save or print your annotated map — you will update it in Module 3 after completing Task 1's Workflow Audit.

**Tool Annotation Table:**<br>
| Tool name | Modality | Access status | Best use case for my role | Key institutional concern |
| :-- | :-- | :-- | :-- | :-- |
| <br> NotebookLM  | Text | Free | Summarize uploaded documents and query within trustworthy sources | Only process documents I upload; low data risk | 
| <br> Google Colab AI | Code | Free  | Running and explaining Python Code  | Good for learning; low data sensitivity |
| <br> Adobe Podcast | Audio | Free | Voice recording cleanup and enhancement  | U of A have Adobe license |
| <br> Perplexity AI | Text | Free  | Research with cited sources | Citation require independent verification |


*** 