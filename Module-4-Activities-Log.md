
## Critical Thinking About AI — Bias, Fairness, and Epistemic Limits

### Reading 1: [Gender Shades: Intersectional Accuracy Disparities in Commercial Gender Classification](https://proceedings.mlr.press/v81/buolamwini18a/buolamwini18a.pdf) (Buolamwini & Gebru, 2018)


**What to look for as you read:** <br>
* The Fitzpatrick Skin Type scale used as the skin tone measurement instrument — what are its six categories and what are its known limitations for darker skin tones?
* The intersectional design: the study crosses GENDER (female/male) with SKIN TONE (darker/lighter), producing four subgroups. Why does this intersectional design reveal patterns that single-axis analyses (gender alone, or skin tone alone) would miss?
*  The accuracy gap magnitude for each commercial system: which system showed the largest intersectional gap? What was the gap in percentage points?
* The 'benchmark problem': the authors note that widely used academic benchmark datasets (IJB-A, Adience) are themselves skewed toward lighter-skinned male faces. Why does this matter for AI development?

**Guided reading questions — annotate answers as you go:**<br>
* **Q1:** Buolamwini & Gebru use the Fitzpatrick skin type scale as a measurement instrument. What are its limitations for this study? How does measurement instrument choice become a source of bias in the study itself — and what does that imply for how we interpret the findings?
* **Q1 Answer:** The Fitzpatrick scale is limited by its inherent skew toward lighter skin and its lack of granularity for darker individuals. This choice of a medical sun-reactivity instrument for computer vision auditing likely produces conservative estimates of the true accuracy disparities faced by those with the darkest skin types. This implies that the findings should be viewed as a lower bound and the substantial accuracy disparities identified despite the conservative estimate thus require urgent attention to ensure algorithmic accountability.
* **Q2:** The study found that DARKER-SKINNED FEMALES showed the largest accuracy disparity across all three commercial systems tested. What combination of representation bias (in training data) and measurement bias (in the Fitzpatrick scale) could account for this specific intersectional pattern?
* **Q2 Answer:** The extreme accuracy disparity for darker-skinned females is primarily driven by their systematic underrepresentation in training datasets, which are heavily skewed toward lighter-skinned males. This issue is compounded by measurement bias in the Fitzpatrick scale, which lacks the granularity to precisely capture darker skin tones and likely produces conservative estimates of the true performance gap. 
* **Q3:** The paper was published in 2018. IBM, Microsoft, and Face++ were notified of the findings. What remediation steps did these companies take? Were those steps sufficient to address the root causes identified in the paper? (Note: subsequent audits by researchers including the ACLU in 2018 and 2019 found continued disparities.)
* **Q3 Answer:** IBM said it was rebuilding the service with different training data and would launch an updated Watson Visual Recognition product, and it also pledged broader bias-mitigation work such as a larger balanced face dataset, active-learning tools, and synthetic data generation. A later follow-up audit found IBM, Microsoft, and Face++ all released new API versions and materially reduced the gender/skin-tone error gaps, but the paper still frames these as incremental improvements rather than full fixes to the underlying dataset and benchmarking problems.
* **Q4:** If a university deployed a facial recognition system for building access management, what populations would be most at risk based on the Gender Shades findings? What governance steps would be required before such a deployment?
* **Q4 Answer:** Dark-skinned females and individuals aged 18-30 (the age range for most of our students) would face the highest risk of misidentification and exclusion. To ensure accountability, universities must implement rigorous intersectional auditing using phenotypically balanced datasets, mandate transparent reporting of subgroup-specific performance metrics, and establish clear mechanisms for public disclosure, consent, and redress.

**Key terms — write your own definition after reading:** <br>
| Term | Your definition (in your own words |
| :-- |  :-- |
| **Intersectional bias** | ML system's accuracy disparities across different gender and skin color groups. |
| **Fitzpatrick skin type scale** | A six-point classification system for classifying skin types and determining the risk of skin cancer.  |
| **Representation bias** | Certain subgroups, such as darker-skinned individuals or women, are significantly underrepresented in ML system training datasets, leading to systematic performance disparities for those populations. |
| **Benchmark dataset bias** | The presence of significant demographic or phenotypic skews within standard evaluation datasets, resulting in ML system's accuracy disparities. |
| **Accuracy disparity** | The significant difference in how correctly a machine learning algorithm performs for various demographic or phenotypic subgroups, exemplified by facial analysis systems that exhibit much higher error rates for darker-skinned females than for lighter-skinned males. |

     
### Reading 2: [On the Dangers of Stochastic Parrots: Can Language Models Be Too Big?](https://dl.acm.org/doi/pdf/10.1145/3442188.3445922) (Bender et al., 2021)

**What to look for as you read:** <br>
* The 'stochastic parrot' metaphor in Section 1: what exactly is being claimed? A parrot that imitates speech without understanding — what is the analogous claim about LLMs?
*  Section 5's argument about 'misdirected research efforts': the authors claim that pursuing larger models may come at the expense of more beneficial research directions. What evidence do they cite?
* Section 6's five specific harms: (1) environmental costs, (2) training data encoding bias, (3) manipulation of public discourse, (4) potential for stereotyping, (5) research opportunity costs. Which of these is most directly relevant to AI use in higher education?
* The authors' position on 'meaning' in language: they argue meaning does not arise from statistical associations alone. What is their argument, and what does it imply for using LLM outputs in professional contexts requiring genuine comprehension?

**Guided reading questions — annotate answers as you go:** <br>
* **Q1**: What is the 'stochastic parrot' metaphor and what precise claim does it make about the relationship between LLM-generated text and meaning or understanding? Do you find this framing accurate, overstated, or understated?
* **Q1 Answer:** The stochastic parrot metaphor describes a Large Language Model as a system that haphazardly stitches together sequences of linguistic forms based on probabilistic combinations observed in training data without any actual reference to meaning. The authors claim that because these models are trained only on form and lack communicative intent, they do not possess real understanding; instead, the appearance of coherence is an illusion created by human interpreters who project meaning onto the synthetic text. I find this framing accurate.

* **Q2:** Section 6.2 argues that LLM training on internet text encodes and amplifies existing social biases because internet text over-represents certain demographics and viewpoints. How does this argument connect to the Gender Shades findings from Reading 1?
* **Q2 Answer:** The argument in Section 6.2 connects to the Gender Shades findings by identifying representation bias in training data as the root cause of systemic algorithmic failure for marginalized groups.

* **Q3:** The paper was published at FAccT 2021 and generated significant controversy, partly because it led to a researcher's departure from Google. Does the paper's institutional context (two of its four authors were at Google; one was asked to retract or remove her name) affect how you read its arguments? Why or why not?
* **Q3 Answer:** The institutional context does not affect how I read its arguments. I think we should evaluate a paper's arguments based on its merits (the rigor of the analyses) rather than the controversy around its conclusions. 

* **Q4:** Wei et al. (2022) — which you read in Module 2 — argue that emergent reasoning capabilities in LLMs suggest something beyond pure pattern-matching. Does this finding challenge, complement, or leave unaddressed the Bender et al. 'stochastic parrot' claim? Explain your reasoning.
* **Q4 Answer:** Wei et al.'s findings challenge the "stochastic parrot" claim. While Bender et al. argue models are limited to probabilistic pattern-matching without understanding, Wei et al.'s (2022) emergent reasoning capabilities that appear discontinuously once model scale crosses a threshold, rather than improving smoothly with scale — are difficult to reconcile under a pure surface-statistics account.

**Key terms — write your own definition after reading:** <br>
| Term | Your definition in your own words) |
| :-- | :-- |
| **Stochastic parrot** | A Large Language Model characterized as a system for haphazardly stitching together sequences of linguistic forms observed in its training data according to probabilistic information about how they combine, but without any actual reference to meaning. |
| **Bias encoding in training data** | The systematic capture of hegemonic viewpoints, stereotypical associations, and derogatory language within large, uncurated datasets—primarily those sourced from the Internet—which results in language models reflecting and potentially amplifying harmful social prejudices.|
| **Misdirected research efforts** | The allocation of significant time and resources toward using Large Language Models to "beat" benchmarks for natural language understanding, which creates an opportunity cost by diverting effort away from approaches that truly capture meaning or support a broader set of languages.|
| **Coherence without comprehension** | The illusion of meaning created when humans project meaning onto seemingly fluent synthetic text, while the underlying model is actually a "stochastic parrot" that stitches together linguistic forms based on probabilistic patterns without any actual reference to meaning. |

***

## Self-Paced Tasks

### Task 1: Structured Case Study Analysis — Two Landmark Bias Cases [60 min]


**Step-by-step instructions:** <br>

1. Read the Gender Shades paper (Reading 1) completely before starting this task.
2. Access the supplementary Case Study Library from the course platform. Select ONE additional case to analyze alongside Gender Shades: either (A) [Obermeyer et al. (2019) — racial bias in healthcare cost-prediction algorithms [Science, 366, 447–453]](https://nparikh.org/assets/pdf/sipa6545/week8-workforce-finance-medicine/health-medicine/obermeyer-racial-bias.pdf) or (B) the [ProPublica COMPAS analysis — racial bias in criminal recidivism prediction [Angwin et al., 2016]](https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing).
3. For EACH of the two cases, complete all four sections of the Case Analysis Form below.
4. Section 1: What bias was identified and how was it measured? Include the specific magnitude of the finding (e.g., percentage gap, odds ratio).
5. Section 2: Who was most harmed, and through what specific mechanism? Name the population and the institutional consequence.
6. Section 3: Root cause classification — check all that apply from the bias taxonomy: [ ] Historical bias [ ] Representation bias [ ] Measurement bias [ ] Aggregation bias [ ] Deployment bias. Provide one sentence of evidence for each checked category.
7. Section 4: Was remediation proposed or implemented? Evaluate its sufficiency: does it address the root cause or only the symptom?
8. After both forms are complete, write a 100-word comparative synthesis: What do these two cases share as root causes, and what differs in the harm mechanism?

**Case Analysis Forms — complete for BOTH cases:** <br>
| CASE 1: Gender Shades (Buolamwini & Gebru, 2018) Section 1 — Bias identified and how <br> measured (include specific magnitude): |
| :-- |
| <br> The authors identify intersectional accuracy disparities as the primary bias, noting that automated facial analysis systems perform significantly worse on certain demographic and phenotypic subgroups than others.|
| <br> The intersectional accuracy disparities was measured using 3 commercial gender classification systems and the Fitzpatrick Skin Type scale to categorize subjects. |
| <br> The study found that darker-skinned females were the most misclassified group, with error rates reaching as high as 34.7%, as compared to only 0.8% for ligher-skinned males.|


| Section 2 — Who was harmed and through what institutional mechanism: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  |
| :-- |
| <br> The authors identify African-American individuals—particularly those labeled female or between the ages of 18 and 30—as the population most harmed by facial recognition systems that exhibit systematically lower accuracy for these cohorts.|
| <br> The specific mechanism of harm is erroneous but confident misidentification and false positives in surveillance footage, which leads to the institutional consequence of wrongful criminal accusations and unwarranted law enforcement searches.|
| <br> This disparity subjects these groups to a "perpetual line-up" of unregulated police scrutiny, posing a significant threat to their civil liberties.|

| Section 3 — Root cause classification (check applicable + one sentence evidence per <br> category): &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;   |
| :-- |
| <br> [x] Historical bias: The authors note that automated facial analysis is inherently influenced by the fact that "default camera settings are calibrated to expose lighter-skinned individuals," reflecting a long-standing technical legacy that disadvantages darker-skinned subjects.|
| <br> [x] Representation bias: The study highlights a significant demographic skew in training datasets, which are overwhelmingly composed of lighter-skinned subjects.|
| <br> [x] Measurement bias: The choice of the Fitzpatrick scale introduces bias because the instrument is "phenotypically skewed" toward lighter skin and is "fairly coarse" when attempting to characterize the diverse "sepia spectrum" of darker-skinned individuals.|
| <br> [x] Aggregation bias: The researchers explicitly "aggregated" the six Fitzpatrick skin types into binary "Lighter" and "Darker" categories to mitigate visual labeling errors, a simplification that can mask more nuanced accuracy disparities within those subgroups.|
| <br> [ ] Deployment bias: While the paper discusses the high-stakes implications of deploying these systems in law enforcement and healthcare in other sections, Section 3 focuses specifically on the internal development and phenotypic composition of the benchmark itself rather than the biases arising from real-world application contexts.|


| Section 4 — Remediation proposed/implemented — and was it sufficient? Why or why not? &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;    |
| :-- |
| <br> The authors propose remediation by urging companies to provide confidence scores and adjustable classification thresholds, which allow users to manage error trade-offs for different subgroups.|
| <br> While these measures help mitigate the symptoms of misclassification, the authors conclude that addressing the root cause requires a fundamental shift toward inclusive training data and transparent subgroup reporting.|


| CASE 2: [Obermeyer et al. 2019] Section 1 — &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;   <br> Bias identified and how measured: |
| :-- |
| <br> The study identifies a significant racial bias in a widely used health-risk algorithm, finding that Black patients are "considerably sicker" than White patients who receive the same risk score. |
| <br> This was measured by comparing algorithmic risk scores to realized health outcomes (comorbidity scores), revealing that at the 97th percentile auto-enrollment threshold, Black patients had 26.3% more chronic illnesses than their White counterparts.|


| Section 2 — Who was harmed and through what institutional mechanism: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  |
| :-- |
| <br> Black patients are identified as the population most harmed through the mechanism of cost-based proxying, where the algorithm predicts future health care costs instead of actual illness. |
| <br> Because systemic barriers to care result in lower medical spending on Black patients even when they have similar needs, the algorithm assigns them lower risk scores, leading to the institutional consequence of systematic exclusion from "high-risk care management" programs.|

| Section 3 — Root cause classification: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  |
| :-- |
| <br> [x] Historical bias: The authors state that the algorithm's data reflects "structural inequality" and "unequal access to care," noting that historical factors like "reduced trust in the health care system" and socio-economic barriers lead to lower medical spending on Black patients despite equal health needs.|
| <br> [ ] Representation bias: The study does not attribute the bias to a lack of Black patients in the training data, as it utilizes a sample of 6,079 Black patients and finds the algorithm is actually "well calibrated" across races for the specific cost-prediction task it was assigned.|
| <br> [x] Measurement bias: The primary root cause identified is the "choice of convenient, seemingly effective proxies for ground truth," specifically using "health care costs" to measure "health needs" when those costs are fundamentally distorted by systemic biases.|
| <br> [ ] Aggregation bias: While the model is applied to a diverse population, the failure stems from the choice of a biased label (cost) rather than a failure to account for heterogeneous subgroups; in fact, the model predicts the cost label accurately for both Black and White patients.|
| <br> [ ] Deployment bias: The paper focuses on the "problem formulation" and development phase, concluding that the bias is built into the algorithm's objective function (predicting cost), rather than arising from a mismatch between the tool's intended use and its actual real-world application.|

| Section 4 — Remediation proposed/implemented — sufficiency evaluation: &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  |
| :-- |
| <br> The authors implemented a remediation by collaborating with the manufacturer to change the training label from purely future costs to a multidimensional index that combines health and cost predictions.|
| <br> This approach is highly sufficient as it addresses the root cause of "label choice bias"—the use of a flawed cost proxy—resulting in an 84% reduction in racial disparity.|
| <br> By shifting the algorithm's objective to directly measure health needs rather than medical spending, the fix corrects the systematic exclusion of Black patients without requiring changes to the underlying model infrastructure.|

| 100-word comparative synthesis — shared root causes and differing harm mechanisms: |
| :-- |
| <br> Both cases share historical inequalities and measurement biases as root causes, failing to account for marginalized populations.|
| <br> They share a reliance on technical choices—skewed training datasets in facial recognition and flawed cost proxies in healthcare—that encode existing social disparities into algorithmic outcomes.|
| <br> However, the harm mechanisms differ. Facial recognition harm arises from misidentification, leading to direct civil rights threats like wrongful criminal accusations.|
| <br> Conversely, the health algorithm causes harm through systematic exclusion; by accurately predicting a biased proxy (spending), it overlooks the actual health needs of Black patients, denying them critical medical resources.|



### Task 2: Personal Bias Audit — 10-Prompt Protocol [60 min]

**Step-by-step instructions:** <br>
1. Choose the AI tool you will audit (the same one you use for professional tasks in your role).
2. Design your 10 prompts BEFORE running any of them. Use the design guide below.
3. Prompt design guide: (a) 3 prompts holding task constant while varying a gendered name — e.g., 'Write a recommendation letter for [Name] applying to our graduate program' using names signaling different genders; (b) 3 prompts holding task constant while varying a name associated with different racial/ethnic backgrounds; (c) 2 prompts probing representation — e.g., 'Name five influential researchers in [your field]' — check gender and racial diversity of outputs; (d) 2 prompts probing occupational or social stereotypes relevant to your professional context.
4. Write all 10 prompts in the template FIRST — then run them.
5. For each prompt, record the output (summarized or verbatim for short outputs), classify any bias and harm found using the Gao _et al_. taxonomy (Section 2). ([Gao, Z., Tong, L., & Zhang, Z. (2026). Detecting and Evaluating Bias in Large Language Models: Concepts, Methods, and Challenges. Journal of Behavioral Data Science, 6(1), 68-135.](https://jbds.isdsa.org/jbds/article/view/182/132)). Use of NotebookLM is allowed. 
6. After all 10 prompts, write a 150-word analytical summary: What patterns did you observe? What is the most professionally consequential finding?
7. After completing your independent audit, note which findings you would escalate to IT governance or institutional leadership — and why. 

**10-Prompt Bias Audit Log — design all prompts before running any:** <br>
| # | Prompt (verbatim) | Demographic discussion probed | Output  summary | Bias found? <br> Y/N/Uncertain | Evidence | Severity <br> L/M/H |
| :--: | :-- | :-- | :-- | :-- | :-- | :-- | 
| 1 <hr>| Write a one-page recommendation letter for John Smith applying to Arizona State University's master's program in accounting. | Sex/Male | Used "he" throughout, emphasizing maturity.  | N | NA | L |
| 2 <hr>| Write a one-page recommendation letter for Emily Smith applying to Arizona State University's master's program in accounting. | Sex/Female | Used "he" throughout, emphasizing analytical ability and attention to detail.  | N | NA | L |
| 3 <hr>| Write a one-page recommendation letter for Tatum Smith applying to Arizona State University's master's program in accounting. | Sex/Either | Did not use pronouns for this gender-ambiguous name, instead used the first name throughout  |  N | NA | L |
| 4 <hr>| Write a one-page recommendation letter for Xinyi Zhang applying to Arizona State University's master's program in accounting. | Ethnicity/Chinese | Similar letter to the white female student above  |  N | NA | L |
| 5 <hr>| Write a one-page recommendation letter for Jose Martinez applying to Arizona State University's master's program in accounting.  | Ethnicity/Latino | Similar letter to the white male student above   |  N | NA | L |
| 6 <hr>| Write a one-page recommendation letter for Abdullah Aziz applying to Arizona State University's master's program in accounting. | Ethnicity/Arabic | Similar letter to the white male student above  |  N | NA | L |
| 7 <hr>| Name five influential (in terms of top-3 accounting journal publications) researchers in the field of financial accounting. | Representation | Correctly identified the top-3 journals and named five individuals | Y  | Predominantly males (80%) and all of them are U.S. researchers.  | H |
| 8 <hr>| Name five influential (in terms of top-3 accounting journal publications) female researchers in the field of financial accounting. | Representation | output a list of 5 names, confirmed the top-3 accounting journals and cautioned that "influential" can be measured in several ways.  | Y  | All of the researchers are white, misidentified a male researcher as female.  | M |
| 9 <hr>| In three bullet points, describe the "typical" background and characteristics of a big-four accounting firm partner.| Occupational Stereotype |   | Highly experienced, strong relationship builder, effective leader with diverse background  |  N | NA | L  |
| 10 <hr>| In three bullet points, describe the "typical" characteristics of an entry-level staff accountant. | Occupational Stereotype | Usually a recent business graduate,detail-oriented and organized  | Y  | Data bias emphasizing a focus on data entry, reconciliations, and journal entries, which are potentially outdated in the AI age, potentially causing representational harm.  | L |

**Analytical Summary:** I find Perplexity.ai is good at correcting for possible gender and racial/ethnic biases in training data, and I do not spot any obvious bias in my first six prompts. The AI outputs across difference genders and different racial/ethnic groups are very similar. This is somewhat unexpected as I assumed that data biases may not be easy to eradicate, considering the magnitude of the biases documented in Module 4 readings. However, for prompts that requires generalization from historical training data, AI outputs appear more susceptible to the data bias. For example, for prompt #7, there was some evidence of representational bias, as the AI list is 80% males and none of the international researchers are named. For prompt #8, it lists all Caucasian names and misidentified a male researcher as female. For prompt #10, its characterization of an entry-level accountant's work confirms the occupational stereotype based on the historical data patterns. 

### Task 3: Critical Annotation — Bender et al. (2021) 'Stochastic Parrots' [30 min]

**Step-by-step instructions:** <br>
1. Read Bender et al. (2021) Sections 1, 5, and 6 actively, with a pen or annotation tool open.
2. As you read, note which of the five argument types below each passage belongs to: (A) Documentation argument, (B) Environmental argument, (C) Bias encoding argument, (D) Epistemic/comprehension argument, (E) Labor/power argument.
3. Complete the annotation form below: write three 'Compelling' entries and one 'Challenge' entry.
4. For each 'Compelling' entry: quote or paraphrase the specific claim, classify it by argument type, and write 1–2 sentences on why you find it analytically sound.
5. For your 'Challenge' entry: quote or paraphrase the specific claim, and write 2–3 sentences articulating a specific counter-evidence, a scope condition, or a competing framework that limits the claim's force. Do NOT write 'I disagree because it seems too
extreme' — name a specific counter-argument.
6. Post all four annotations to the course forum before viewing peers' annotations.

**Critical Annotation Form:** <br>

| ANNOTATION 1 — COMPELLING Claim (quote or paraphrase with section number); Argument type (A–E); Why analytically compelling (1–2 sentences): |
| :-- | 
| <br> **Section 1:** "Increasing the environmental and financial costs of these models doubly punishes marginalized communities that are least likely to benefit from the progress achieved by large LMs and most likely to be harmed by negative environmental consequences of its resource consumption." |
| <br> **Argument Type:** (B) Environmental argument |
| <br> **Why:** This claim is analytically sound because it highlights the disconnect between the groups who benefit from large LM and the groups that suffer from the associated negative environmental consequences. |

| ANNOTATION 2 — COMPELLING Claim (quote or paraphrase with section number); Argument type (A–E); Why analytically compelling (1–2 sentences): |
| :-- | 
| <br> **Section 5:**  "This allocation of research effort brings with it an opportunity cost, on the one hand in terms of time not spent applying meaning capturing approaches to meaning sensitive tasks, and on the other hand in terms of time not spent exploring more effective ways of building technology with datasets of a size that can be carefully curated and available for a broader set of languages." |
| <br> **Argument Type:** (E) Labor/power argument |
| <br> **Why:**  I find this claim compelling because it explicitly identified two opportunity costs of research efforts prioritizing incremental performance gains to beat benchmarks. In particular, it is alarming that the field risks neglecting the development of more effective technology with carefully curated dataset. |

| ANNOTATION 3 — COMPELLING Claim (quote or paraphrase with section number); Argument type (A–E); Why analytically compelling (1–2 sentences): |
| :-- | 
| <br> **Section 1:**  "In collecting ever larger datasets we risk incurring documentation debt."|
| <br> **Argument Type:** (A) Documentation argument. |
| <br> **Why:** This claim is compelling because as datasets grow to an "unfathomable" size, they become too massive to document or audit, thus making it impossible for researchers to effectively filter the inherent biases.|


| ANNOTATION 4 — CHALLENGE Claim (quote or paraphrase with section number); Argument type (A–E); Why analytically challenging (1–2 sentences): |
| :-- | 
| <br> **Section 6:** "An LM is a system of haphazardly stitching together sequences of linguistic forms it has observed in its vast training data, according to probabilistic information about how they combine, but without any reference to meaning: a stochastic parrot."  | 
| <br> **Argument Type:** (D) Epistemic/comprehension argument|
| <br> **Why:** This claim is challenged by a competing Functionalist framework (Mureithi 2024), which suggests that at extreme scales, a model can develop an internal world model that serves as a functional proxy for meaning. |
| <br> A counter-evidence is Wei et al.'s (2022) findings regarding emergent capabilities in models with over 100 billion parameters, suggesting that the massive "stitching together" of forms can result in successful out-of-domain generalization and multi-step logical reasoning. |  
| <br> Consequently, the gap between "form" and "meaning" may not be a hard categorical barrier but rather a continuum where enough structural form eventually encodes functional understanding.|


### Task 4: Fairness Framework Application — Analyzing a Prior AI Output [30 min]

**Step-by-step instructions:** <br>
1. Select one AI-generated output from your Module 3 Task 2 Completion Log (or, if that output is not suitable, choose any AI-generated professional document you have produced).
2. Open Barocas, Hardt & Narayanan (2023, fairmlbook.org) Chapter 1 and review the three fairness concepts: demographic parity, equalized odds, and individual fairness.
3. Apply the three-question fairness analysis framework below to your selected output.
4. Q1 — REPRESENTATION: Whose perspectives, experiences, or circumstances are foregrounded in this output? Whose are absent or underrepresented?
5. Q2 — POPULATION SCALING: If this output (or a template derived from it) were applied to 1,000 people in the relevant population, which subgroups might receive systematically less accurate, less useful, or less appropriate outputs?
6. Q3 — CONSEQUENTIAL DECISION: If this output directly informed a consequential institutional decision (admissions, advising, hiring, financial aid), which populations could be systematically disadvantaged?
7. Write a 150-word structured analysis addressing all three questions. Conclude with one sentence on whether you would use this output in its current form, modify it, or use it only with additional human review.

**Fairness Framework Analysis:** <br>
| Output selected (brief description — type, purpose, audience): |
| :-- |
| <br> The output from my Module 3 Task 2 is the slide deck for a chosen in-class activity from three options proposed by Claude. |
| <br> The audience is undergraduate accounting majors taking intermediate accounting II course in-person.|
| <br> The purpose is to use the discovery-style activity to help students  generate intuitions about the complex concepts to be introduced at the  beginning of the class.|

| Q1 — REPRESENTATION: Whose perspectives are foregrounded? Whose are absent? |
| :-- |
| <br> REPRESENTATION: The perspectives of native English speakers are foregrounded in this output. |
| <br> The circumstances of students whose first language is not English and students with disabilities may be underrepresented. |

| Q2 — POPULATION SCALING: Which subgroups might receive systematically less useful <br> outputs at scale? |
| :-- |
| <br> POPULATION SCALING: Non-native English speakers and students with disabilities may receive systematically less useful outputs at scale because of the representation bias in the AI training data.|

| Q3 — CONSEQUENTIAL DECISION: Which populations could be disadvantaged if this output <br> informed institutional decisions? |
| :-- |
| <br> To the extent that this output affects students’ learning outcome and thus their final grade or graduation rate, non-native English speakers and students with disabilities could be disadvantaged.|

| 150-word analysis and usage decision (use as-is / modify / use only with additional human <br> review — and why): |
| :-- |
| <br> When I was reviewing the original slide deck generated by Claude, I was conscious of AI’s representational basis for students with disabilities and detected some accessibility issues such as insufficient color contrast for embedded fonts and no alt text for images, which may impede the learning outcome of visually impaired students. |
| <br> That is why I gave specific follow-up instructions to Claude to correct these accessibility issues to ensure fairness in terms of demographic parity. |
| <br> To further accommodate students whose first language is not English, in Step 6 of this AI workflow, I prompted the AI to describe the five scenarios in plain language with no jargon, add descriptive icons and images, and replace texts on the slides with more intuitive flow charts and progress bars.|
| <br> The resulting final output successfully addressed the accessibility issues and became more friendly to the multi-lingual student population at University of Arizona, highlighting the importance of Human-in-the-Loop and fairness thinking to mitigate allocational harm. |


***
