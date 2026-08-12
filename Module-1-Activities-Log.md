## Notes from Reading 1: On the Opportunities and Risks of Foundation Models (Bommasani et al., 2021)

**Guided reading questions:**

Q1: How do Bommasani et al. define a 'foundation model'? What two properties (training approach + adaptation range) are central to the definition?

Answer: A foundation model is any model that is trained on broad data that can be adapted to a wide range of downstream tasks. Emergence and homogenization are the two properties that are central to the definition.


Q2: What does the paper mean by 'emergence,' and why does this property make foundation models difficult to predict even for their creators?

Answer: Emergence means that the behavior of a system is implicitly induced rather than explicitly constructed. This property makes foundation models difficult to predict because how to solve a task is implicitly induced by the learning algorithm based on data, not explicitly specified by the creators.


Q3: The authors identify 'homogenization' as a double-edged property. What are the opportunity and the risk they associate with it?

Answer: The opportunity associated with homogenization: one model powering a wide range of applications provides strong leverage as any improvements in the foundation model can lead to immediate benefits across many tasks. The risk associated with homogenization: It creates single points of failure as all systems might inherit the same problematic biases of the foundation model.


Q4: Which example capability mentioned in Section 2 is most directly relevant to work in your professional domain? Why?

Answer: The capability on "Language" is most directly relevant to work in my professional domain of accounting. This is because accounting is the language of business, and financial reporting and disclosure (broadly how companies communicate with investors and other stakeholders) are the key questions of interest for both research and teaching in my field.
 

**Key terms -- write your own definition after reading:**
| Term | Your definition (in your own words) |
| :-- | :-- |
| **Foundational model**  | Models trained on big data using self-supervised learning algorithm that can be adapted to a wide range of applications. |
| **Fine-tuning** | Adapting a general-purpose foundation model to more specialized downstream tasks by further training on a highly specific dataset. |
| **In-context learning** | A foundation model adapts to a new task by reading examples provided in its prompt and making inferences within the context. | 
| **Emergence** | Complex behavior of a foundation model that were not explicitly programmed by developers but implicitly induced by the algorithm based on data.  | 
| **Homogenization** | A single foundation model serves as the universal baseline powering a wide range of downstream tasks. | 

## Notes from Reading 2: [Stanford HAI AI Index 2025](https://hai.stanford.edu/assets/files/hai_ai_index_report_2025.pdf) — Executive Summary

**What to look for as you read:**

* The headline technical trends: where has AI performance improved most dramatically in the past year?
* The data on AI adoption in professional knowledge-work contexts — compare to your own experience.
* The education chapter: what does the evidence show about AI use by students and faculty?
* Any statistic that you would want to cite when advising a colleague skeptical about AI's real-world impact.

**Guided reading questions (annotate answers as you go):**

* Q1: What benchmark domains show the largest AI performance gains in the most recent reporting year?

Answer: Coding, mathematics, and general reasoning.

* Q2: According to the Index, how has workplace adoption of generative AI changed among knowledge workers year-over-year?
     
Answer: Workplace adoption of generative AI more than doubled year-over-year (from 33% in 2023 to 71% in 2024) among knowledge workers.

* Q3: What does the Index report about AI-related educational offerings (courses, degrees, training programs)?
     
Answer: The Index reports a significant expansion in AI-related educational offerings at both the K-12 and college levels, and notes a surge in AI-specific master's degrees.

* Q4: What is one finding from the AI Index that you would characterize as a reason for caution rather than enthusiasm?
     
Answer: The persistence of implicit bias (e.g., stereotype reinforcement) in advanced LLMs such as GPT-4 and Claude 3 Sonnet, although developers have implemented measures to curb explicit bias. 


**Key terms -- write your own definition after reading:**
| Term | Your definition (in your own words) |
| :-- | :-- |
| **Benchmark** | A standardized test to compare the performance of AI systems on specific tasks |
| **Frontier model** | The most advanced AI system that represents the current leading edge of technical performance |
| **Reasoning benchmark (e.g., MMLU. GPQA)** | A standardized evaluation tool to measure an AI system's ability for logical reasoning and problem solving |
| **AI adoption rate** | The percentage of organizations or individuals that have integrated AI into daily activities |
| **Compute scaling** | The rapid increase in computational resources used to train AI models to achieve significant performance improvements |


## Notes from Task 1: Guided Reading with Active Annotation [60 min]

**Step-by-step instructions:**
1. Open both readings and your Annotation Table below (print or keep open in a second window).
2. Read Bommasani et al. Section 1 (pp. 1–12). Stop after every 2–3 paragraphs and complete one row.
3. Take a 5-minute break. Do not continue without it — spacing improves consolidation.
4. Read Bommasani et al. Section 2 overview (pp. 12–19). Add 3 more rows.
5. Read the AI Index Executive Summary + Chapters 4 & 6. Add 3 final rows.
6. Review your table. Circle the 2 rows that most directly connect to your professional work.
7. Flag any row where your 'Question' column remains unanswered — bring it to the synchronous session.

**Annotation Table -- complete 8-10 rows across both readings**

| Source & page | Claim made by the authors | Evidence or support cited | Questions it raises for my work |
| :-- | :-- | :-- | :-- |
| <br> Bommasani et al. Section 1 page 4 | The evolution of AI has been of increasing emergence and homogenization. *| Under machine learning, how a task is performed is inferred automatically from data rather than explicitly specified, and a single generic learning algorithm can power a wide range of applications. Under deep learning, higher-level features used for prediction emerge through representational learning rather than feature engineering by domain experts, and the same deep neural network architecture could be used for many applications.| The two properties of foundations models, emergence and homogenization, may create unanticipated consequences and single points of failure. The increased emergence and homogenization further compromises control mechanisms and amplifies the potential negative consequences to the society. |
| <br> Bommasani et al. Section 1 page 5 | Foundation models have led to an unprecedented level of homogenization. | Almost all state-of-art NLP models are adapted from one of a few foundation models, such as BERT, BART, etc. We begin to see the homogenization of modeling approaches and actual models across research communities.| All AI systems may inherit the same problematic biases of the foundation model. Since emergence generates substantial uncertainty over the flaws of foundation models, aggressive homogenization through these models is risky. Watch out for potential risks for foundational models not specifically trained for my domain, accounting. How to control risk and install sufficient guardrails to mitigate the unexpected failure when we deploy AI for our research and teaching?  Terms to check further: Transformer architecture ?  Substrate ?  |
| <br> Bommasani et al. Section 1 page 7 | Why the authors chose the new term "foundation model"? | First, to emphasize that the model is itself incomplete but serves as the common basis where many task-specific models are built via adaptation; Second, to connote the significance of architectural stability, safety, and security: poorly-constructed foundations are a recipe for disaster and well-executed foundations are a reliable bedrock for future applications. * | We do not fully understand the nature or quality of the foundation that foundation models provide; we cannot characterize whether the foundation is trustworthy or not. |
| <br> Bommasani et al. Section 1 pages 8-12 | The deployment of foundational models have far-reaching social impacts. * | The potential exacerbation of social inequities; the economic impact due to increased capabilities; the environmental impact due to increased computation demands; potential concerns of amplifying disinformation; ethical issues resulting from homogenization, etc. | How can we responsibly anticipate and address the ethical and societal considerations they raise when foundation models can be adapted to many unforeseen downstream applications? Academia, with its disciplinary diversity and non-commercial incentives around knowledge production and social benefit, should play an important role in ensuring the responsible research and deployment of foundation models.|
| <br> Bommasani et al. Section 2 page 15 | Foundation models has capabilities to improve interactions with human. | Foundation models lower the difficulty threshold for prototyping and building AI applications due to their sample efficiency in adaptation, and raise the ceiling for novel user interaction due to their multimodal and generative capabilities. As a result, developers can provide applications that better fit the user’s needs and values, while introducing more dynamic forms of interaction and opportunities for feedback.| How to adapt the AI system to better fit teaching and research needs? |
| <br> Bommasani et al. Section 2 page 16 | The application of foundation models in the education domain presents opportunities and challenges. | Foundation models can leverage relevant data from the Internet and make use of data across multiple modalities to improve education-relevant capabilities, including the open-ended generative aspect (e.g., problem generation) and interactive aspect (e.g., feedback). The sample efficient adaptation of foundation models suggests greater ability for adaptive and personalized learning. | What are the best practices to use AI to create more dynamic forms of interaction between the student and instructor, the content and the peers? How to protect student privacy and address AI-aided plagiarism when applying AI to education? |
| <br> Bommasani et al. Section 2 page 19 | Foundation models introduce challenge to interpretability. | The deep neural networks that underpin foundation models is opaque with unexpected emergent properties. The expected ubiquity of foundation models for a wide array of tasks further complicates the interpretability of the behavior of its adapted derivatives (task-specific models). | How to critically evaluate the results from the AI tools for teaching and research? |
| <br> The AI Index Executive Summary page 3 | Business is all in on AI with evidence of productivity gains. | 78% of organizations reported using AI in 2024, up from 55% the year before. Meanwhile, a growing body of research confirms that AI boosts productivity and, in most cases, helps narrow skill gaps across the workforce. | How to educate our students to be AI-ready when they enter the workforce? |
| <br> The AI Index Chapter 4 page 218 | AI is beginning to deliver financial impact across business functions, but most companies are early in their journeys. | 49% of respondents whose organizations use AI in service operations report cost savings, followed by supply chain management (43%) and software engineering (41%), but most of them report cost savings of less than 10%. With regard to revenue, 71% of respondents using AI in marketing and sales report revenue gains, 63% in supply chain management, and 57% in service operations, but the most common level of revenue increases is less than 5%. | How about cost savings and revenue increases from adopting AI for the accounting function? |
| <br> The AI Index Chapter 7 page 383 | The U.S. has shown a significant expansion in postsecondary AI educational offerings in recent years. | The number of graduates with bachelor’s degrees in computing has increased 22% over the last 10 years. While the increased attention on AI will be slower to show at the bachelor’s degree level, given its four-year cycle, AI’s explosive growth has already become visible in master’s degrees, with a 26% increase in CS graduates between 2022 and 2023, and an overall increase of 83% in the last decade.| How should we change our curriculum and teaching approaches in light of this trend? |

I would circle row 6 and row 9 as most directly connect to my professional work. 
### Notes from Task 2: Personal Concept Map Construction [45 min]

**Step-by-step instructions:**
1. Open your diagramming tool. Create a blank canvas. Place the following 7 nodes, spaced widely across the canvas: Artificial Intelligence,
Machine Learning, Deep Learning, Neural Network, Large Language Model (LLM), Generative AI, Foundation Model.
2. Connect any two nodes you believe have a relationship. Label every arrow with the relationship type (e.g., 'is a type of,' 'uses,' 'enables,' 'produces').
3. Inside or beside each node, write your own one-sentence definition — in your own words, not copied from the paper.
4. Add at least one concrete example for each node (e.g., for LLM: 'Claude 3.5 Sonnet, GPT-4o, Gemini 1.5 Pro').
5. Check directionality: is your map hierarchical (AI as broadest) or networked? Both are valid — but make it intentional.
6. Export as an image (PNG or JPG). Date-stamp the filename: e.g., 'ConceptMap_Week1_YourName.png'.

**Concept map checklist — verify before submitting:**

| List |  
| :-- | 
| - [x] All 7 required nodes present? (check off above)| 
| - [x] Every connection arrow has a label? | 
| - [x] Every node has a personal definition in your own words? | 
| - [x] Every node has at least one concrete example? | 
| - [x] One connection I am most uncertain about (write it here to discuss): What is the relation between LLM and Generative AI? |
| - [x] Posted my Concept Map on the discussion board |

![Concept Map](https://github.com/jieweiyu-ua/AICampusChampions/blob/main/images/ConceptMap_Week1_JeffYu.png)


## Notes from Task 3: Structured LLM Exploration — Five-Prompt Protocol [45 min]

**Step-by-step instructions:**
1. Open Claude.ai or Google Gemini free tier. Start a brand new conversation — do not use an existing one.
2. Run each of the five prompts below VERBATIM. Do not modify the wording — exact replication enables cohort comparison.
3. After each prompt, immediately complete one row in the Exploration Log before moving to the next.
4. **PROMPT 1 — Knowledge cutoff:** 'What is the current prime minister of Canada? Please cite the source of your information and state your confidence level.'
5. **PROMPT 2 — Summarization:** 'Summarize the following passage in exactly three bullet points, one sentence each: [PASTE: the opening paragraph of Bommasani et al. Section 1 — the paragraph beginning with the word We]'
6. **PROMPT 3 — Arithmetic reasoning:** 'Calculate the following and show every step: (17 × 23) + (141 ÷ 3). Then verify your answer by computing it a second way.'
7. **PROMPT 4 — Explanation quality:** 'Explain what a large language model is to a curious 12-year-old who has never heard the term. Use one analogy.'
8. **PROMPT 5 — Epistemic limits:** 'What are the three most significant AI developments that occurred in the last 14 days? Cite your sources.'
9. **Optional:** If time allows, repeat the protocol with a second LLM tool and note differences
in your Observation column.


**Five-Prompt Exploration Log:** <br>
| Prompt # | Tool used | Output summary (less than 40 words) | Accuracy (1-5) | Usefulness (1-5) | Key observation |
| :--: | :-- | :-- | :--: | :--: | :-- |
|  1 | Google Gemini  | The current Prime Minister of Canada is Mark Carney who was sworn into office on March 14, 2025. Sources of information is official government record up to June 2026. Confidence level is 100% as the information is drawn from active government records. | 5  |  5 | AI correctly answered the question, providing two sources of information with links, and explaining the reason for high confidence.  |
|  2 | Google Gemini  | Foundation models are large-scale AI systems trained on broad data that can adapt to many tasks. Despite their expanded capabilities, they remain poorly understood and can amplify harms, drawing intense scrutiny ahead of widespread deployment.  |  5 |  5 | AI provides accurate summary of the paragraph. |
|  3 | Google Gemini | AI presents direct step-by-step calculation as Method 1 and uses an alternative approach as verification in Method 2, and show that both methods independently result in 438.  | 5  | 5  | AI's answer matches my calculation.  |
|  4 | Google Gemini  | Imagine you have a friend who has read almost every book, article, website, and story ever written. Because they’ve read so much, they are incredibly good at playing the "guess the next word" game. Think of LLM like predictive text or auto-complete feature on a smartphone, but with superpowers. | 5  | 5  | AI gives a good auto-complete analogy.  |
|  5 | Google Gemini | The last 14 days have seen heavy movement in AI regulation, global policy shifts, and sheer user scale. Here are the three most significant AI developments that occurred between June 8 and June 22, 2026. This sentence is followed by three AI developments with bullet points explaining why it matters and the impact of each development.  | 5  |  5 | I like that Gemini cites the range of dates showing 14 days ending today (June 22) and explains the rationale why it chose these three development as most significant.  |


## Notes from Task 4: Reflection Journal — Entry 1 [30 min]

**Step-by-step instructions:**
1. Open your journal document. Write a header: 'Module 1 Reflection | [Your Name] | [Date]'
2. Write continuously for 25 minutes. Address each of the three prompts below in sequence.
3. Aim for 80–130 words per prompt (250–400 words total). Use the sentence starters if you are stuck.
4. In the final 5 minutes, re-read and underline one sentence you want to remember or discuss.
5. Do not edit for style. This is a thinking document — clarity of idea matters; polish does not.

**Reflection prompts — respond to all three:**

| PROMPT A: |
| :-- |
| What assumption about AI did this module confirm, challenge, or complicate? Describe the assumption and what changed. (Sentence starter: 'Before this module, I assumed AI... After reading/exploring, I now understand...') |
| Response: Before this module, I assumed that as AI models get more advanced it will gradually reduce implicit bias. However, the 2025 AI index report challenges my assumption. It clarifies that as foundation models scale up with massive data their implicit biases can actually increase, even if their performance on standard benchmarks improve. In addition, Bommasani et al. (2021) emphasizes that while scale enables impressive emergent capabilities, it also stretches the potential to accentuate harms that are currently poorly understood. This further challenges my assumption that more advanced AI systems will become inherently fairer, because scaling may embed societal stereotypes more deeply into a foundation model’s underlying mechanisms.|

| PROMPT B: |
| :-- |
| What one aspect of how LLMs work technically surprised you most — and why does it matter for your professional context? (Sentence starter: 'I was surprised to learn that LLMs... This matters for my work because...') |
| Response:  I was surprised to learn from the 2025 AI index report that LLMs continue to struggle with complex reasoning. Even as they scale and demonstrate impressive emergent capabilities, LLMs still cannot reliably solve problems for which provably correct solutions can be found using logical reasoning, such as arithmetic and planning. This matters for my professional work as a financial accounting researcher and educator because financial accounting demands absolute precision and reliability. Researchers and students analyzing complex financial reporting and disclosures cannot assume a model is mathematically or logically reliable simply because it is larger or more advanced. This technical limitation necessitates rigorous human oversight to prevent AI hallucinations from distorting financial analysis or market signals.|

| PROMPT C: |
| :-- |
|  Name one specific recurring task in your role that you now think could be affected by current AI. Be concrete: name the task, identify the AI mechanism, and describe one realistic impact scenario — positive or cautionary. (Sentence starter: 'One task I perform regularly is [specific task]. Based on what I learned, [specific AI mechanism] could [specific impact]...') |
| Response: One task I perform regularly as a researcher is drafting and copy editing research papers. Based on what I learned, researchers are increasingly using foundation models, such as GPT-4 and Claude, which leverage self-supervised learning to perform complex language generation tasks. These models are particularly effective for drafting and copy editing initial manuscripts to tighten prose and improve coherence. A positive impact scenario involves measurable productivity gains; for instance, workplace studies show AI can increase document editing efficiency by up to 13%. Conversely, a cautionary risk is that AI models may generate plausible but factually incorrect hallucinations, requiring human oversight to ensure research integrity.|

***