# trustworthiness


---

## Trang 1

Academic Editors: Lifeng Huang,
Li Pan, Conghui Zheng and Ning Liu
Received: 14 July 2026
Revised: 11 August 2026
Accepted: 13 August 2026
Published: 18 August 2026
Copyright: © 2026 by the authors.
Licensee MDPI, Basel, Switzerland.
This article is an open access article
distributed under the terms and
conditions of the Creative Commons
Attribution (CC BY) license.
Article
A Formal Trustworthiness Construct for Large Language
Model-Based Test Generation: A Multidimensional Index
Empirically Evaluated Through a Multi-Agent Study
Asta Slotkien˙e *
 and Lukas Makaris
Faculty of Fundamental Sciences, Vilnius Gediminas Technical University, LT-10223 Vilnius, Lithuania;
lukas.makaris@stud.vilniustech.lt
* Correspondence: asta.slotkiene@vilniustech.lt
Abstract
Software code testing remains a critically important but labour-intensive process in soft-
ware quality assurance. Existing research evaluates large language model (LLM)-based
unit test generation using various quality metrics, such as correctness, coverage, mutation
score, and test code smells. However, these single metrics do not reflect the trustwor-
thiness of the unit test generation process. Therefore, this research formalises the trust-
worthiness of LLM-based unit test generation as a multidimensional index comprising
reliability, hallucination resistance, maintainability, functional completeness, and human-
reference alignment. In this research, we investigate the effect of prompt engineering
strategies on the trustworthiness of LLM-generated unit tests and compare them with
human-written tests for the same focal methods. Each dimension is fed by a distinct
artefact-level measurement and grounded in dependability theory and ISO/IEC 25010:2023.
A centralised multi-agent system generates, builds, repairs, and measures the tests, so
that all inputs are collected automatically. The index is evaluated on real-world C# focal
methods across 18 model × prompt configurations and a paired human-written baseline.
The human baseline achieves the highest T-UTG value (0.904), and the best configuration,
Combined × Gemini, achieves 0.788. Entropy weighting identifies maintainability and
hallucination resistance as the most discriminating dimensions, and a rank-acceptability
analysis over the whole weight simplex confirms that this ordering does not depend on the
chosen weighting scheme.
Keywords: LLM-based test generation; trustworthiness evaluation; multi-agent system;
unit testing; ISO/IEC 25010
1. Introduction
Automated software testing is a key part of the software development lifecycle, ensur-
ing systems remain reliable and maintainable. Recent advances in artificial intelligence,
particularly in large language models (LLMs), have created new opportunities to address
these challenges [1]. LLMs have demonstrated substantial capabilities across software
engineering tasks [2,3], including initial code generation, program refactoring [4], and auto-
mated test generation. Previous studies have shown that generated tests may suffer from
hallucinations, inconsistencies, and execution failures, which reduce their trustworthiness
and practical usefulness, and that users often need multiple prompting iterations to obtain
a usable result [5,6].
Electronics 2026, 15, 3694 https://doi.org/10.3390/electronics15163694

---

## Trang 2

Electronics 2026, 15, 3694 2 of 24
However, the decision that matters in software quality assurance is not whether an
LLM can generate tests, but whether the generation process can be trusted and whether its
outputs can be accepted into a code base with a bounded, predictable amount of verification
effort. Trust is an accepted dependence, which is the extent to which one component may
justifiably rely on another [7]. For LLM-based test generation, this dependence is currently
accepted mostly on faith: existing evaluations report isolated quality metrics such as com-
pilation success, coverage, or test smells [8–10]. Trustworthiness, as defined in AI research,
evaluates models rather than the software engineering artefacts they developed [11–13].
This paper conceptualises the trustworthiness of LLM-based test generation as a mul-
tidimensional Trustworthiness of Unit Test Generation (T-UTG) index defined across five
dimensions: reliability, hallucination resistance, maintainability, functional completeness,
and human-reference alignment. Each dimension is fed by a distinct primary quality
metric, so that no primary quality metric is used as the direct value of more than one
dimension. In this research, we investigate the effect of prompt engineering strategies on
the trustworthiness of LLM-generated unit tests and compare them with human-written
tests for the same focal methods. In contrast to most prior work, we assess the generated
tests in a broader and more systematic way: we compare six prompting strategies across
three LLMs on real-world C# code, evaluate several complementary quality characteristics
simultaneously, include a human-written test baseline, and execute the entire experimental
workflow with a multi-agent system (MAS) to ensure consistency and repeatability.
The main contributions of this research are as follows:
1. We propose and formalise T-UTG, a multidimensional trustworthiness index for
LLM-based test generation that integrates five dimensions: reliability, hallucination
resistance, maintainability, functional completeness, and human-reference alignment,
which are included in a single direction-aligned evaluation framework.
2. We design and apply a centralised multi-agent evaluation workflow that executes
LLM-based unit test generation as a configuration (an LLM with various prompt
strategies) and automatically collects artefact-level measurements for build repair, test
repair, coverage, defect detection, and test smell analysis.
3. We provide empirical evidence from a paired comparison of LLM-generated and
human-written unit tests for the same focal methods, showing to what extent
MAS-guided prompting strategies can approximate the trustworthiness of human-
written tests.
The rest of this paper is organised as follows. Section 2 reviews the background and
related work on trustworthiness in the context of software quality. Section 3 presents the
design principles and the formal evaluation model of the T-UTG index. Section 4 describes
the experimental methodology and presents the results. Section 5 discusses threats to
validity and limitations, and Section 6 provides conclusions and future work.
2. Background on Trustworthiness in the Software Quality Context
2.1. Trustworthiness in Dependability Theory and Software Quality Standards
The oldest rigorous treatment of trust in computing comes from dependability theory.
Avižienis et al. [7] define dependability as the ability of a system to deliver service that
can justifiably be trusted, decompose it into the attributes of availability, reliability, safety,
integrity, and maintainability, and define trust itself as accepted dependence. Two conse-
quences follow for the present problem: trustworthiness is (1) inherently multi-attribute
and (2) relational, which means something is always trusted by someone, for some pur-
pose, which motivates an explicit human-anchored dimension. On the software product
side, ISO/IEC 25010:2023 [14] structures product quality into characteristics, including
functional suitability, reliability, and maintainability, and ISO/IEC 25059:2023 [15] extends
https://doi.org/10.3390/electronics15163694

---

## Trang 3

Electronics 2026, 15, 3694 3 of 24
the SQuaRE model to AI systems by adding AI-specific characteristics such as functional
adaptability and user controllability. Three of the five T-UTG dimensions, reliability, main-
tainability, and functional completeness, are therefore direct instantiations of standardised
product-quality characteristics and sub-characteristics, applied to the unit test generation
task. Functional completeness is the composite characteristic of functional suitability, which
additionally comprises functional correctness and functional appropriateness.
2.2. Trustworthiness of Large Language Models
The LLM community treats trustworthiness as a multi-dimensional benchmark per-
formance. TrustLLM [11] proposes principles across eight dimensions and benchmarks
six of them: truthfulness, safety, fairness, robustness, privacy, and machine ethics across
30 datasets and 16 models, computing per-dimension task scores and aggregating them into
rankings. Liu et al. [12] survey trustworthy LLM alignment across seven major categories
(reliability, safety, fairness, resistance to misuse, explainability, adherence to social norms,
robustness) and likewise recommend decomposing them into measurable sub-aspects. A
recent review in ACM Computing Surveys [13] consolidates this line of work and argues
that trust in LLMs must combine technical evaluation with accountability and oversight
mechanisms, confirming that trustworthiness assessment remains an open, multi-criteria
problem. These works highlight that trustworthiness is treated as a weighted composition
of heterogeneous dimensions and that its application is task-specific, precisely what is miss-
ing in unit test generation. Composite trust indices with validated aggregation have also
been studied outside the LLM domain, such as a fuzzy MCDM-based trust evaluation of
web services [16], which demonstrates that the aggregation and weighting scheme of a trust
score must itself be examined for robustness, a requirement we adopt for the T-UTG index.
2.3. Quality Evidence for LLM-Generated Unit Tests
In empirical software engineering, studies of LLM unit test generation consistently
report substantial proportions of non-compiling or failing tests that require repair [8,17,18].
Yuan et al. [6] evaluated ChatGPT-generated tests using correctness, sufficiency, readability,
usability, compilation errors, execution failures, and assertion correctness, showing that
LLM-generated tests may be readable and coverage-effective but still unreliable when
compilation or test-oracle quality is weak. Siddiq et al. [9] extended this evaluation by
combining compilation rate, test correctness, coverage, and test smells, thereby showing
that generated tests must be assessed not only by execution and coverage but also by main-
tainability defects. From a maintainability perspective, code smells are recognised threats
to maintainability in test code [19], and LLM-generated tests exhibit them at scale [9,10].
The most recent large-scale evidence strengthens this picture: a 2026 empirical study in
Empirical Software Engineering [10] evaluated four LLMs across five prompting techniques
at the full class level and found that hallucination-driven failures produce compilation
failure rates of up to 86%, while the generated tests persistently contain smells such as
Magic Number Test and Assertion Roulette. Hallucination taxonomies [20–22] converge
on the same observation: the dominant hallucination classes manifest as artefact-level
inconsistencies that are caught during compilation, which motivates treating build-repair
effort as an observable symptom of hallucination. Sometimes the generated code can have
as more advanced issues, such as security vulnerabilities and memory leaks [23].
Workflow-level approaches confirm that trustworthy generation requires validation
and repair loops. ChatUniTest [24] frames test generation as an adaptive generation–
validation–repair workflow with focal-context retrieval; MuTAP [25] uses mutation score
and surviving mutants to measure whether generated tests can reveal faults rather than
merely execute code paths; and Meta’s TestGen-LLM [26] broadens trustworthiness to pro-
https://doi.org/10.3390/electronics15163694

---

## Trang 4

Electronics 2026, 15, 3694 4 of 24
duction readiness, filtering generated tests by build correctness, reliable passing, coverage
improvement, and engineer acceptance. Structured output validation has likewise been
shown to reduce formatting inconsistency before compilation and execution [27]. From the
robustness perspective, LLM-generated tests are non-deterministic, and this instability is
identified as a direct threat to developer trust and to the validity of experimental conclu-
sions [28,29]. Finally, Perry et al. [30] observe that developers poorly calibrate their trust in
AI coding tools, overconfident in outputs that are insecure, which argues for measuring,
rather than assuming, the alignment between generated and human-written artefacts.
2.4. Multi-Agent Workflows for Controlled Experiments
Multi-agent systems (MAS) can perform goal-oriented tasks through planning when
each agent has assigned roles, used tools, and interacted iteratively with external en-
vironments [31,32], and such systems are increasingly applied to software engineering
workflows [33]. Frameworks such as AutoGen demonstrate that multi-agent conversation
can support complex tool-use pipelines [34], while recent analyses of MAS failure modes
emphasise the need for precise task decomposition and role specification to avoid non-
deterministic behaviour, deadlocks, and scope creep [35]. Recent agentic frameworks for
unit test generation improve or evaluate generation along a single axis, such as coverage
and compilation, mutation, and fault detection through a correction loop [36,37]. These
properties make a centralised, orchestrator-based MAS a suitable approach for executing
controlled test-generation experiments comprising fixed, dependent stages, such as code
generation, code build fixes, execution, repair, and evaluation.
2.5. Research Gap
Based on the related work, we identify three gaps that this research addresses. Firstly,
empirical investigations of LLM test generation measure isolated quality metrics such as
code coverage, test smells, and compilation success [8–10,17], but do not integrate these
metrics into a single, validated trust construct that directly compares LLM-generated and
human-written tests for the same focal methods. Second, none of the analysed evaluations
includes a human-reference dimension that compares generated tests with human-written
tests for the same focal methods in a paired design.
Thirdly, hallucination resistance is investigated in the LLM-trust literature [11–13], but
it has rarely been quantified in test generation, even though hallucination taxonomies show
that compilation failures are its primary observable symptom [20,21]. Table 1 summarises
only those studies in which the evaluation was performed at the focal-method (function)
level, which makes the position of the research gap explicit.
Table 1. Related works comparison, where the evaluation was at the method level.
Research Measured Metrics Used Prompts Human Base- line/Alignment Programming Language
[6]
Compilation
success,
pass/execution,
assertion
correctness,
coverage,
readability
Default ChatGPT
prompt
Passing tests
vs. human
tests (coverage,
readability,
developer
preference)
Java
https://doi.org/10.3390/electronics15163694

---

## Trang 5

Electronics 2026, 15, 3694 5 of 24
Table 1. Cont.
Research Measured Metrics Used Prompts Human Base- line/Alignment Programming Language
[24]
Line coverage;
compilation and
pass
(validation-repair)
Zero-Shot with
context
augmentation
and iterative
repair
No human
baseline Java
[25]
Mutation score,
surviving mutants,
fault detection
Zero-Shot,
Few-Shot with
iterative
mutation
augmentations
No human
baseline Python
[37] Pass@, retry depth, convergence
Role-based agent
prompts and
iterative
refinement
No human-test
baseline Python
The T-UTG index proposed in this paper addresses these gaps and, in addition,
provides an MAS-based evaluation workflow. Recent agentic approaches to unit test
generation [36,37] improve results, but they do not compare them to a human baseline.
3. Trustworthiness Evaluation Model of the T-UTG Index
The trustworthiness evaluation model construct follows four design principles. The
first is that every dimension is composed of quality metrics gathered or computed from a
generation and verification pipeline. The second is that each primary measurement stream
feeds exactly one dimension as its direct value, which limits double-counting. Build repairs
and test-code repairs are kept separate, following the hallucination taxonomies [20,21]. The
third principle follows the definition of trust as accepted dependence [7]: one dimension
explicitly measures alignment with the human-written tests of the same focal method. To
make this precise, each primary quality metric, such as test-repair counts, build-repair
counts, code smells, and code coverage, feeds into exactly one dimension. In contrast,
test-suite scale quantities are used only as normalisers. For example, test counts and line
counts of test code may be shared across dimensions. The fourth principle is that the
dimensions are normalised to [0, 1] with higher values indicating greater trustworthiness.
Table 2 presents the mapping of the trustworthiness dimensions; the corresponding formal
indicator definitions are given in Equations (10)–(17).
The second principle, that each dimension is fed by a distinct primary quality met-
ric, applies strictly to the four intrinsic dimensions. Human-reference alignment is, by
definition, a comparison with the paired human suite, and the quantities on which such
a comparison is meaningful include the ratio of test-suite scale and smell density. HRA
is therefore computed not from the values of the other dimensions but from two capped
deviations from the paired human baseline. This preserves the relational meaning of the
dimension, but it does not make HRA statistically independent of maintainability, since
both are functions of the same underlying smell-density measurement.
https://doi.org/10.3390/electronics15163694

---

## Trang 6

Electronics 2026, 15, 3694 6 of 24
Table 2. Trustworthiness dimension mapping of the T-UTG index.
Dimension Quality Context Raw Quality Metric
Reliability (R)
Accepted dependence [7]; the
standard ISO/IEC 25010:2023
quality characteristic—reliability
Test-repair count per test
case (Equation (10))
Hallucination
resistance (HR)
Code hallucination occurs when
the generated test uses fabricated
method parameters or structure
elements, which are interpreted
as compilation failures [21–23].
Build-repair count per
100 lines of test code
(Equation (11))
Maintainability (M)
The standard ISO/IEC
25010:2023 quality
characteristic—maintainability;
test smells are established
maintainability threats in test
code [19]
Test-smell density
(Equation (12))
Functional
completeness (FC)
The standard ISO/IEC
25010:2023 quality
sub-characteristic—functional
completeness
Line and branch coverage
(Equation (13))
Human-reference
alignment (HRA)
Trust as accepted dependence
within the software context [7];
relational trust
Test-suite scale ratio and
test-smell density
deviation from the paired
human baseline
(Equations (14)–(17))
3.1. Index Sets and Experimental Units
The trustworthiness assessment framework treats each LLM-based unit test generator
as defined by the interaction between two primary factors: the underlying LLM generation
model and the prompting strategy used to elicit the test suite. This formulation reflects
the assumption that the trustworthiness of generated tests is not an intrinsic property of
the LLM alone, but an emergent property of the configuration acting within the controlled
generation and verification workflow. To preserve trust from a human perspective, each
generated test is evaluated against the human-written test for the same focal method. This
paired design is necessary because focal methods differ in complexity, size, branching
structure, and expected test volume. Therefore, comparison with the corresponding human
baseline anchors the trustworthiness assessment. The index sets and evaluation units used
throughout the model are introduced in Equations (1)–(8). Let the indexed set of focal
methods be denoted by
F = { fi : i ∈ I}, (1)
where each focal method is represented as fi, i ∈ I, and I is the corresponding index set.
The prompting strategy is represented by a finite indexed set S. Each element sp ∈ S,
indexed by p ∈ P, denotes a distinct prompting strategy used to guide the generation of
unit tests. Thus,
S =
{
sp : p ∈ P
}
. (2)
The LLM is represented by a finite indexed set M. Each element mq ∈ M, indexed by
q ∈ Q, denotes a distinct LLM used for unit test generation. Thus,
M =
{
mq : q ∈ Q
}
(3)
https://doi.org/10.3390/electronics15163694

---

## Trang 7

Electronics 2026, 15, 3694 7 of 24
The set of LLM-based unit test generators is defined as the Cartesian product of the
prompting-strategy set and the LLM-model set:
GL = S × M =
{
gpq =
(
sp, mq
)
: p ∈ P, q ∈ Q
}
(4)
Each element gpq ∈ GL therefore represents a distinct model–prompt configuration,
where sp denotes the prompting strategy, and mq denotes the LLM generation model. This
definition makes the generator the primary evaluation unit rather than treating the LLM or
the prompting strategy in isolation. The human-written test baseline is represented as an
additional evaluation unit, denoted by h. Therefore, the full set of evaluation units is:
G = GL ∪ {h} (5)
An evaluation unit is an element of G, that is, one of the 18 LLM-based model × prompt
sets GL and one of the human-written baselines h.
An evaluation unit configuration is then defined as the application of one evaluation
unit to one focal method:
c = (g, fi) ∈ C = G × F (6)
Thus, each configuration c corresponds either to an LLM-generated test suite produced
by a particular model–prompt configuration for a focal method fi, or to the human-written
test suite associated with the same focal method. For any configuration c = (g, fi), the
projection function:
πF (c) = fi (7)
returns the focal method associated with that configuration. This notation is useful because
several subsequent indicators require paired comparisons between generated and human-
written tests at the same focal method level.
Human-written values for the corresponding focal method are denoted using the
superscript H. For example,
nH t ( fi) = nt(h, fi), (8)
denotes the count of human-written test cases available for focal method fi. More generally,
the superscript H indicates that the value is taken from the human-written baseline for the
same focal method rather than from an LLM-generated configuration.
3.2. Trustworthiness Evaluation Pipeline
For each configuration c ∈ C, the multi-agent verification pipeline yields the ob-
served measurement vector τ(c) of the generated or human-written test suite, as defined in
Equation (9):
τ(c) =
(
nt(c), ℓ(c), φb(c), φt(c),
{
κr(c)}r ∈ R,
{
sj(c)}j∈J
)
(9)
where R denotes the index set of the measured coverage types, and J denotes the index set
of code-smell categories. The components of the observed measurement vector are defined
and presented in Table 3.
https://doi.org/10.3390/electronics15163694

---

## Trang 8

Electronics 2026, 15, 3694 8 of 24
Table 3. Components of the observed measurement vector τ(c).
Component Definition
nt(c) The number of test cases in the test suite
ℓ(c) The number of code lines of test code
φb(c), φt(c)
The build-repair and test-repair counts; a
configuration may require no repair or several
iterative repair actions before reaching a valid state
κr(c), r ∈ R The method-level coverage value of type r, expressed as a percentage
sj(c), j ∈ J For each code-smell category j ∈ J, the number of detected smell instances
φb(h,fi) = φt(h,fi) = 0, ∀I ∈ I For the human-written baseline, build-repair and test-repair interventions are fixed to zero
The observed measurement vector τ(c) includes the empirical measurements collected
by the MAS during the generation, verification, repair, and evaluation workflow. It includes
only directly observable pipeline outputs: test case suite, repair effort, focal method cover-
ages, and maintainability process indicators. This proposed design ensures that the T-UTG
index dimensions are grounded in measurable artefact evidence rather than in subjective
judgments about the generated tests.
3.3. Trustworthiness Dimension Definition
In the context of LLM-based unit test generation, reliability is the ability of a generator
to produce tests that successfully execute with minimal test repair iterations. The test’s
repair iterations impact the reliability of the generated tests. These repairs are typically
required when the generated tests contain incorrect assertions, unsuitable input types,
unstable execution assumptions, etc. [28,29]. The reliability xR(c) is a cost-type indicator
and is defined as:
xR(c) = γt
φt(c)
nt(c) (10)
where φt(c) denotes the number of test repair iterations required for configuration c, nt(c)
denotes the number of tests in the test suite, and γt > 0 is a scaling constant. Commonly, γt
is assigned 100, meaning the indicator is expressed as the test’s repair effort per 100 test
code lines. Lower values indicate that the generated test suite is closer to being directly
usable and requires less corrective effort.
Hallucination resistance is evaluated using the build-fix measure, as hallucinations in
code generation often manifest as artefact-level inconsistencies with related source code,
such as non-existent methods, invalid imports, incorrect type names, incompatible con-
structor calls, or incorrect method signatures. We should clarify that not every compilation
failure is a hallucination. Code hallucinations arise when generated tests reference method
elements that are absent or incompatible with the method under test, and they are usually
caught during compilation. The hallucination resistance xH(c) is a cost-type indicator and
is defined as follows:
xHR(c) = γℓ
φb(c)
ℓ(c) (11)
where φb(c) denotes the number of build-fix repair iterations required for configuration c,
ℓ(c) denotes the number of code lines of generated test code, and γℓ > 0 is a scaling constant.
When γℓ = 100, the indicator is expressed as build-repair effort per 100 lines of test code.
Higher values indicate a greater burden of build-level corrections and, consequently, weaker
resistance to hallucination.
https://doi.org/10.3390/electronics15163694

---

## Trang 9

Electronics 2026, 15, 3694 9 of 24
Maintainability is evaluated by assessing the structural quality of the generated test
code using the density of test smells. Test smells are used as artefact-level indicators of
maintainability risk because they degrade code readability, modifiability, and long-term
maintainability. Let J denote the index set of considered test-smell categories, and let qj ≥ 0
denote the severity or importance weight assigned to smell category j ∈ J. The xM(c) is a
cost-type indicator and is defined as the smell density:
xM(c) = γℓ
∑j∈J qj sj(c)
ℓ(c) (12)
where sj(c) denotes the number of smell instances of category j detected in configuration c,
ℓ(c) denotes the number of code lines of test code, and γℓ > 0 is a scaling constant. When
γℓ = 100, the indicator is expressed as the number of weighted smell instances per 100 lines
of test code.
Functional completeness evaluates the extent to which a set of functions (generated
test code) covers all specified tasks (focal method) [14]. In the proposed model, LLM-based
unit test generation assesses functional completeness by aggregating several coverage
adequacy signals into a single normalised benefit-type indicator:
xFC(c) = ∑r ∈ R ωr
κr(c)
κmax
, ωr ≥ 0 (13)
where R = {line, branch, condition, path} is the set of considered code-coverage types, κr(c) is
the coverage value of type r for configuration c, and κmax = 100 when coverage is expressed
in percentages. It follows that xFC(c) ∈ [0, 1]. In our research, the pipeline measures method-
level line and branch coverage, so the indicator is instantiated with R = {line, branch} and
equal weights ωline = ωbranch = 1/2; condition and path coverage are retained in the general
definition for tooling that provides them.
Trustworthiness is not only an intrinsic characteristic of a developed or generated
artefact, but also a relational judgement of whether the artefact is accepted within a given
software engineering context [8]. This does not imply that the human-written test suite is
the most accurate or correct benchmark, but it does indicate that LLM-generated tests align
with the software’s context and testing practices.
The proposed human-reference alignment measure is the extent to which an LLM-
generated test suite resembles the human-written test suite for the same focal method.
This dimension is included because trustworthiness is relational. For each configuration
c = (g, fi), the paired test-suite scale ratio is defined as
ρT(c) = nt(c) nH t (πF (c)) (14)
Here, nH t ( fi) = nt(h, fi) denotes the number of human-written test cases for the same
focal method fi. This ratio is well-defined under the assumption that nH t ( fi ) > 0. The capped
tests count deviation is defined as:
dT(c) = min(| log2ρT(c) |, λT) λT (15)
The logarithmic ratio penalises over-generation and under-generation symmetrically:
a suite containing twice as many tests as the human baseline and one containing half as
https://doi.org/10.3390/electronics15163694

---

## Trang 10

Electronics 2026, 15, 3694 10 of 24
many yield the same absolute log-ratio, and the cap λT bounds the influence of extreme
configurations. The smell-density deviation from the paired human baseline is defined as:
dM(c) = min
(
| xM(c) − xH M(πF (c)) |, λM )
λM
, λM > 0 (16)
where xH M (fi) = xM (h, fi) is the smell-density indicator computed for the human-written
test suite of the same focal method. The human-reference alignment indicator is then
defined as:
xHRA(c) = 1 − dT(c) + dM(c) 2 (17)
Since each deviation term is bounded in [0, 1], the alignment score satisfies
xHRA(c) ∈ [0, 1]. Both alignment (dT(c), dM(c)) are paired, human-relative deviations rather
than the indicator values used elsewhere: the scale-ratio term compares the test count with
the human baseline (nt/nH t ) as a capped logarithmic deviation, and the smell-density metric
is the deviation |xM − xH M| from the paired human suite. A configuration whose test vol-
ume and smell density match human practice, therefore attains a maximal alignment score
irrespective of its cohort-normalised reliability or maintainability score, so HRA measures
agreement with human testing practice rather than re-expressing those dimensions. In
the present study, the caps are instantiated as λT = 3 (an eight-fold volume deviation) and
λM = 20 smell instances per 100 lines of code. For the human-written baseline, alignment is
fixed to one by definition:
xHRA(h, fi) = 1, ∀i ∈ I (18)
The raw indicators are computed per configuration c = (g, fi). They are subsequently
aggregated to the unit level by averaging over the focal methods:
xk(g) = 1 | I |∑i ∈ I xk(g, fi), k ∈ {R, HR, M, FC, HRA} (19)
Because the raw indicators are measured on incommensurable scales and differ in
direction, they are mapped onto [0, 1] using direction-aware min–max normalisation over
the finite population G, which is the standard linear normalisation in multi-criteria evalua-
tion [38]. Benefit-type indicators are normalised by Equation (20) and cost-type indicators
by Equation (21); the cohort extrema used by both operators are given in Equation (22).
N+ G [z](g) = z(g) − zmin zmax − zmin (20)
N− G [ z ](g) = zmax − z(g) zmax − zmin (21)
The cohort extrema used by both operators are given in Equation (22):
zmin = minu∈G z(u), zmax = maxu∈G z(u) (22)
Cost-type indicators are thereby inverted, so that larger normalised values always in-
dicate greater trustworthiness; both operators are well-defined whenever z is non-constant
on G, which holds for every indicator in the data.
The five trustworthiness dimensions scores of a unit g ∈ G are defined by the follow-
ing equations:
DR(g) = N− G [xR](g) (23)
DHR(g) = N− G [xHR](g) (24)
https://doi.org/10.3390/electronics15163694

---

## Trang 11

Electronics 2026, 15, 3694 11 of 24
DM(g) = N− G [xM](g) (25)
DFC(g) = N+ G [xFC](g) (26)
DHRA(g) = xHRA(g) (27)
The HRA dimension is intentionally not min–max normalised: xHRA(c) is already
bounded in [0, 1] by construction, and the human baseline attains the value one
(Equation (18)). Direct use of the mean alignment, therefore, preserves the human-reference
semantics of the dimension—a score of one means exact agreement with human testing
practice, whereas cohort-relative rescaling would destroy this anchor and make the dimen-
sion dependent on the composition of the evaluated cohort.
Let the dimension index set be D = {R, HR, M, FC, HRA}. The equal-weight T-UTG
index is defined as:
TUTGeq(g) = 1 | D |∑d∈D Dd(g) (28)
If domain area experts or data-driven methods could determine the weights of each
dimension, the weighted T-UTG index can be calculated by Equation (29):
TUTG(g; w) = ∑d∈D wdDd(g), wd ≥ 0, ∑d∈D wd = 1 (29)
In addition to expert-specified weights, an objective weighting is obtained from Shan-
non’s information entropy [39] applied to the score matrix, so that dimensions on which
the evaluated units genuinely differ receive proportionally larger weights.
Each dimension score is first converted into a probability-like share over the evaluated
units by Equation (30):
pgd = Dd(g) ∑u ∈ G Dd(u) , g ∈ G, d ∈ D (30)
where Dd(g) is the score of evaluation unit g on dimension d (Equations (23)–(27)), so that
pgd ≥ 0 and ∑g ∈ G pgd = 1 for every d ∈ D. The entropy of each dimension and the
resulting objective weight are then defined by Equations (31) and (32):
Ed = − 1 ln | G |∑g ∈ G pgdln pgd (31)
went d = 1 − Ed ∑e ∈ D(1 − Ee) (32)
Normalisation by ln | G | bounds Ed ∈ [0, 1], and the weights of Equation (32)
therefore satisfy ∑d∈D went d = 1.
When the T-UTG index is closer to 1, it indicates greater trustworthiness within the
evaluated cohort. Since normalisation is cohort-relative, TUTG(g) should not be interpreted
as an absolute probability of trust. It expresses the relative position of an evaluation
unit within the specific experimental design. Accordingly, T-UTG is a relative cohort-
ranking index rather than an absolute measure of trustworthiness: Its values order the
evaluation units within a given experiment and are not directly comparable across studies
or model cohorts.
4. Experiment Methodology and Results
We propose an automated LLM-based unit test generation and trustworthiness eval-
uation process comprising three phases. First, the experiment preparation: dataset con-
struction (see Section 4.1), LLM selection (see Section 4.3), and design and development of
prompt strategies (see Section 4.2). Second, unit tests are generated via prompt engineering
using our developed multi-agent system (see Section 4.2). Third, the generated unit tests are
https://doi.org/10.3390/electronics15163694

---

## Trang 12

Electronics 2026, 15, 3694 12 of 24
evaluated using the proposed trustworthiness evaluation model. The high-level workflow
of these three phases is illustrated as a Business Process Model and Notation (BPMN)
diagram in Figure 1.
Figure 1. High-level BPMN diagram of the unit test generation research process.
4.1. Dataset
In this research, the ProtonVPN Windows application source code repository was
chosen because it contains C# core methods and a unit test base that enables comparison
between human-written and LLM-generated tests. It represents a real-world open-source
application with an established presence in the community, as reflected in approximately
2200 GitHub stars, 1851 commits, and monthly releases. Focusing on a single source
code repository enables comparisons without the influence of differences in architecture,
coding conventions, dependency structures, project size, or domain complexity, so that
the observed differences in the generated unit tests can be more directly associated with
the selected prompting strategies and LLM configurations. The focal method dataset was
constructed by applying five selection criteria: (1) only C# methods were selected to keep
the technological scope consistent; (2) focal methods with cyclomatic complexity above
one were required, because trivial methods would not require meaningful test generation;
(3) the number of lines had to be between 5 and 30, so that the selected methods were large
enough to contain meaningful logic but small enough to be understandable and testable in
a controlled experimental setting; (4) each method had to have existing human-written unit
tests, which made it possible to compare LLM-generated tests against a human baseline;
and the (5) each focal method had to include at least 6 human-written test cases to ensure
that the human baseline was large enough for a meaningful comparison. The focal method
counts remaining after each selection step are summarised in Table 4.
Table 4. Focal methods selection pipeline over the ProtonVPN Windows application repository.
Selection Criteria Count of focal Methods Removed Focal Methods
1 5710 0
2 2452 3258
3 2116 336
4 90 2026
5 25 65
The final data set is a complete factorial design: 450 LLM-generated test suites, in
which every LLM × prompt set (18 sets) covers all 25 focal methods exactly once, plus
25 human-written baseline records. The dataset is available in the GitHub repository (see
the Data Availability Statement).
https://doi.org/10.3390/electronics15163694

---

## Trang 13

Electronics 2026, 15, 3694 13 of 24
4.2. Multi-Agent System
MAS technology development over the past two years has offered a more efficient,
less subjective alternative to LLMs for several reasons. First, the MAS reduces dependence
on individual researcher skill, since the results rely mainly on the selected model and
its configuration, which can be reproduced more consistently than human-dependent
judgments. Second, the workflow can be divided into multiple subtasks with separate
contexts, enabling faster experimentation while supporting more predictable, consistent
code and test fixes. A key drawback of MASs is that, if they are not designed and configured
properly, their behaviour can become non-deterministic, leading to different results for the
same input, deadlocks, scope creep, and unreliable task completion [35]. Recent advances in
LLMs, together with emerging mitigation strategies, make it possible to reduce these risks
substantially [34]. For this research, we adopted an orchestration-based MAS structure, in
which the main agent does not perform coding tasks directly but coordinates the workflow
by delegating tasks to specialised sub-agents. Each sub-agent operates within its own
context and a distinct set of instructions, reducing scope creep and enabling the model to
perform more effectively on narrowly defined tasks. We preferred centralised orchestration
over decentralised and hybrid architectures because the experimental workflow consists
of fixed, dependent stages—test generation, build validation, test execution, repair, and
evaluation—for which decentralised coordination would introduce greater complexity,
reduced predictability, and a higher risk of inconsistent outputs [31,32]. The full architecture
is illustrated in Figure 2.
 
Figure 2. Layered architecture of the proposed multi-agent system (MAS).
To ensure that the sub-agents perform only the tasks assigned to them and do so
consistently, the MAS architecture applies the following: step-based task decomposition,
which mitigates non-deterministic behaviour and deadlocks; explicit role and respon-
sibility assignment for agents, which reduces context for interpretation; and response
examples, which specify the required format, level of detail, and response boundaries of
the final output.
The Orchestrator layer is responsible for two functions: serving as the main coordinator
between sub-agents and allocating tasks. These agents control the execution of each
task by breaking the overall workflow into a series of smaller, well-defined subtasks,
assigning each subtask to the appropriate sub-agent, and ensuring that the tasks are
executed synchronously in a predefined order, so that the outputs of earlier stages can
be reused in later stages. The Orchestrator also stores relevant intermediate information,
https://doi.org/10.3390/electronics15163694

---

## Trang 14

Electronics 2026, 15, 3694 14 of 24
collects metrics returned by the sub-agents, and, upon workflow completion, aggregates
the results into the experiment results database.
The test generation sub-agent is responsible for test development. Its main function is
to generate unit tests for a selected focal method, following the Orchestrator’s instructions
and using the prompting strategy to guide the language model. Each test-generation sub-
agent, using a different prompting strategy, operates only on source code, does not compile
or execute the generated tests, and saves the resulting test artefact in a structured output
location. The six prompting strategies were selected because each represented a distinct
type of prompting, based on its reasoning or structuring approach, and one Combined
includes all aspects of the others. Other prompting strategies, such as Tree-of-Thought and
Guided Tree-of-Thought, were not added because Chain-of-Thought and Self-Consistency
already cover them and including them would increase non-determinism. All prompting
strategies are defined to create deterministic, behaviour-oriented unit tests that cover
methods, happy paths, edge cases, invalid inputs, exception scenarios, and boundary
conditions. The six prompting strategies realised by the test generation sub-agents are
defined and compared in Table 5.
Table 5. Comparison of the six prompting strategies used, where symbol “+” indicates that the
feature is present (applied), whereas “−” indicates that it is absent.
Strategy Examples Reasoning/Analysis Multi- Candidates Template Structure Explanation
Zero-Shot (ZS) − − − − Direct prompt, only task description
Few-Shot (FS) + − − − Guided generation with examples and patterns
Chain-of-
Thought (CoT) − + − −
Deep analysis of focal method
identifies its main execution
paths, determines relevant input
conditions, and considers
expected outputs, edge cases, and
exception scenarios, and only
then generates the tests.
Self-Consistency
(SC) − + + −
Reasoning internally generates
multiple candidate solutions and
selects the most suitable result,
aiming to reduce the impact of a
single weak or incomplete
generation path.
Template-Based
(TB) − − − +
Follows a predefined unit test
Arrange–Act–Assert structure
with strict conventions for
naming
Combined
(Comb) + + + + Reasoning + variants + template + examples
In addition to these six prompt strategies, supporting prompt design components:
output specification, constraint prompting, role prompting, quality criteria prompting, and
deterministic workflow prompting, were applied uniformly across all evaluated strategies.
These techniques were not treated as separate experimental variables because their primary
function is not to change the model’s reasoning approach but to improve the structure, con-
sistency, and reproducibility of the generated tests, thereby establishing a more controlled
generation process and reducing unnecessary variation between experimental runs. The
Test generation sub-agents measure the line and test counts, which are supporting metrics
https://doi.org/10.3390/electronics15163694

---

## Trang 15

Electronics 2026, 15, 3694 15 of 24
that describe the size of the generated test suites and provide context for interpreting the
other results. A larger volume of generated code naturally creates more opportunities for
defects and structural problems, so these metrics are used to normalise other measurements
(for example, as fixes or code smells per 100 lines of code) and to enable fairer comparisons
between strategies that generate test suites of different lengths.
The Builder sub-agent is the build validation and correction component. It executes
the build process after test generation, analyses the resulting error output, and applies
repair actions iteratively until the test suite project compiles without errors. It addresses
only build failures and ignores warnings or unrelated issues. After a successful build, it
reports the number of attempted fixes to the Orchestrator, where this value is recorded as
an experimental value. As a result, this sub-agent’s capture ensures syntactic correctness
and executional reliability of the generated test code, including compilation errors, syntax
problems, incorrect imports, and other faults. This metric measures how often corrections
are required before the generated tests can be successfully built and executed, including
compilation errors, syntax errors, incorrect imports, and other faults.
The Test Runner sub-agent is responsible for test execution and repair. After a suc-
cessful build, it executes the generated tests in isolation. It evaluates failures to determine
whether they result from weaknesses in the generated test code or from implementation
process-based defects. When a failure is attributed to the generated test, the agent applies
repair changes, reruns the tests iteratively, and preserves the validity of the process. These
changes are constrained exclusively to the generated test file, while all implementation files
remain outside the agent’s scope. As a result, the Test Runner sub-agent measures the test
fixes to capture how often corrections are required before the generated tests can be built
and executed successfully.
The Code Smell sub-agent is responsible for evaluating code quality. Its responsibility
is limited to analysis: it does not correct, refactor, or otherwise modify the code under exam-
ination. It evaluates the generated test file against a predefined set of code smell categories.
It records the number of detected occurrences of each: Duplicated Code (repeated test
code blocks or fragments), Long Method (excessively long test methods), Large Class (test
classes with too many responsibilities), Assertion Roulette (test methods containing two or
more assertions, which obscures the source of a failure), Conditional Test Logic (conditional
statements such as if or switch inside test methods), Lack of Assert (test methods without
any assertions), and Type Obscurity (measured by counting each occurrence of implicit var
typing, which may reduce code clarity). This sub-agent recognises which code smell (of the
seven categories) was detected and quantifies the count. Code smells do not necessarily
cause immediate failures, but reduce readability, increase complexity, and make tests more
difficult to maintain.
The Coverage sub-agent is responsible for evaluating code coverage. It runs the
generated test suite with coverage instrumentation enabled, reads the resulting report, and
extracts line coverage and branch coverage for the specific focal method under test. The
analysis is performed at the method level rather than the class level, preventing unrelated
methods from influencing the reported values. This sub-agent quantifies the test suite’s
code coverage for a single focal method. Line coverage assesses the percentage of executed
code lines of the focal method, and branch coverage examines whether the alternative
decision outcomes created by conditional statements are exercised. Higher values indicate
more extensive code execution, although high coverage does not necessarily imply high
quality, as a test suite can achieve full coverage while failing to detect actual logic errors
or faults.
https://doi.org/10.3390/electronics15163694

---

## Trang 16

Electronics 2026, 15, 3694 16 of 24
4.3. LLM Selection
For the experiment, two separate sets of requirements were specified when selecting
LLMs for the multi-agent setup. For the test generation sub-agents, the requirements were:
a release date in 2024 or later, so that the evaluation reflects the current state of available
technology; an input context window larger than 100,000 tokens, to support detailed
prompting strategies, project context, requirements, and examples; an output limit above
10,000 tokens, so that the number and completeness of generated tests are not constrained.
For code analysis sub-agents, stricter requirements were applied: a release date of 2025
or later and an input context of more than 500,000 tokens, because these agents must
understand broader code bases, inspect dependencies, and reason about implementation
details. Based on these requirements, GPT-4o (GPT), Gemini-3-Flash (Gemini), and Claude-
Haiku-4.5 (Claude) were selected as the test generation models. Claude-Sonnet-4.6 was
selected for the Orchestrator, the Code Smell sub-agent, and the Coverage sub-agent, and
GPT-5.3-Codex for the Builder sub-agent and the Test Runner sub-agents.
4.4. Experiment Execution Design and Statistical Analysis
Each process that delegates action is a sub-agent process (see Figure 2), yielding
450 LLM-generated test suites, i.e., 18 LLMs × prompt sets (three LLMs × six prompting
strategies) executed across each of the 25 focal methods; together with the human-written
baseline, this gives 19 evaluation units in total. These stored interim results were used
to calculate the T-UTG dimension and evaluate trustworthiness. The Builder sub-agent
iteratively rebuilds the solution and fixes compilation errors until it compiles, with φb
denoting the number of rebuild iterations. The Test Runner sub-agents execute the tests
and attempt to repair the failing test file up to five times. If the test still fails, it is recorded
as a caught bug (contributing to the confirmed-defect count b), and φt is the number of
edits applied to the test file. The same repair configuration is used for all generations, so
the repair layer is constant across the 18 LLM × strategy configurations.
In total, the LLM × prompt sets executed 7564 test cases and 76,503 lines of test
code, required 356 build-fix and 132 test-fix iterations, detected 4996 smell instances, and
confirmed 27 code defects. The human baseline comprises 293 test cases, 2075 lines of
code, and 24 code smells. Each LLM model × prompt set was executed once per focal
method. To avoid stochastic variations, all sub-agents were queried with greedy decoding
(temperature = 0), except for the SC prompt strategy, to provide the diversity required in
the selection step. The entire experimental workflow was executed by the multi-agent
system (MAS) described in Section 4.2 in GithHub Copilot agent mode within Visual Studio
Code v1.12. The LLM models were used as cloud services. Both the focal methods and
the generated unit tests were written in C# using .NET 8 (as referenced in commits to the
ProtonVPN repository). All computations (MAS orchestration, project builds, test execution,
and coverage and code-smell analysis) were performed on a single workstation with an
AMD Ryzen 5 7500F CPU, 32 GB of RAM, and an Intel Arc B580 (12 GB). Table 6 summarises
the descriptive statistics of the analysis data set by prompting strategy; for the human
baseline, the raw quality metrics reported therein are the inputs of Equations (10)–(13).
Table 7 demonstrates the scores for the five dimensions and the equal-weight T-
UTG value for all 19 evaluation units, along with 95% bootstrap percentile intervals [40]
computed over the focal-method set. The last column displays the entropy-weighted index
(Equations (30)–(32)), whose role as a weight-sensitivity check is explained at the end of
this section.
https://doi.org/10.3390/electronics15163694

---

## Trang 17

Electronics 2026, 15, 3694 17 of 24
Table 6. Descriptive statistics of the analysis data set by prompt strategies (mean ± SD per configura-
tion) and for the human baseline.
Quality
Metric ZS FS CoT SC TB Comb Human
Test cases per
configuration 18.7 ± 20.9 16.3 ± 16.9 17.3 ± 18.5 15.9 ± 14.8 14.9 ± 15.4 17.9 ± 15.2 11.7 ± 11.2
Lines of tests
code 185.3 ± 165.4 186.6 ± 162.8 186.9 ± 162.2 150.8 ± 121.7 147.8 ± 131.8 162.7 ± 124.5 83.0 ± 49.3
Build-fix
iterations 1.12 0.53 0.67 0.99 0.89 0.55 0
Test-fix
iterations 0.35 0.31 0.19 0.24 0.33 0.35 0
Smell density
(γℓ = 100) 9.7 ± 6.0 5.6 ± 5.8 8.4 ± 6.3 7.0 ± 5.6 5.2 ± 5.5 5.2 ± 5.2 1.1 ± 1.3
Mean
coverage (%) 98.0 ± 5.7 96.9 ± 8.9 97.4 ± 6.7 98.1 ± 6.9 96.6 ± 10.6 97.9 ± 5.9 96.2 ± 12.1
Table 7. Dimension scores and T-UTG index values of the configurations.
Evaluation Unit DR DHR DM DFC DHRA T-UTGeq 95% PI T-UTGent
Human 1.000 1.000 1.000 0.519 1.000 0.904 [0.800, 1.000] 0.936
Comb × Gemini 0.931 0.737 0.684 0.845 0.742 0.788 [0.686, 0.875] 0.761
SC × Claude 0.930 0.779 0.485 1.000 0.606 0.760 [0.706, 0.832] 0.711
Comb × Claude 0.634 0.908 0.674 0.957 0.609 0.756 [0.696, 0.828] 0.772
TB × Claude 0.734 0.794 0.594 0.800 0.613 0.707 [0.672, 0.794] 0.702
FS × Gemini 0.830 0.604 0.404 0.933 0.710 0.696 [0.647, 0.791] 0.605
FS × Claude 0.658 0.909 0.574 0.663 0.589 0.678 [0.588, 0.797] 0.697
CoT × Claude 0.713 0.895 0.168 0.980 0.524 0.656 [0.604, 0.739] 0.580
CoT × Gemini 0.909 0.467 0.333 0.800 0.680 0.638 [0.566, 0.769] 0.531
ZS × Claude 0.794 0.824 0.055 0.980 0.442 0.619 [0.585, 0.699] 0.526
TB × Gemini 0.591 0.112 0.610 0.980 0.760 0.611 [0.520, 0.785] 0.514
SC × Gemini 0.723 0.158 0.279 0.980 0.689 0.566 [0.507, 0.707] 0.414
FS × GPT 0.215 0.653 0.487 0.321 0.732 0.482 [0.376, 0.714] 0.474
Comb × GPT 0.307 0.372 0.225 0.583 0.698 0.437 [0.314, 0.655] 0.337
CoT × GPT 0.557 0.582 0.005 0.375 0.620 0.428 [0.321, 0.606] 0.320
ZS × Gemini 0.634 0.000 0.008 0.836 0.634 0.422 [0.357, 0.602] 0.226
SC × GPT 0.251 0.209 0.217 0.457 0.665 0.360 [0.273, 0.566] 0.260
ZS × GPT 0.490 0.023 0.000 0.614 0.593 0.344 [0.267, 0.538] 0.176
TB × GPT 0.000 0.356 0.390 0.000 0.672 0.284 [0.253, 0.521] 0.271
The 95% bootstrap interval of the human-written baseline overlaps with the intervals
of the three strongest LLM-based evaluation units. The most trustworthy LLM-based
evaluation units are the Comb × Gemini (0.788), Self-Consistency × Claude (0.760) and
Comb × Claude (0.756). The human-written tests are not uniform across all dimensions:
the highest values are in reliability, maintainability and hallucination resistance, but only
0.519 in functional completeness. The dimension scores in Table 7 are cohort-relative
min–max normalisations (see Equations (20) and (21)), and the value of 0 denotes the
lowest value across the 19 evaluation units on that dimension, rather than an absolute zero.
For example, TB × GPT achieves 94.8% of line coverage and 91.0% of branch coverage,
although its normalised functional completeness score is 0 (Table 7). The raw quality
metrics are reported in Table 6. The normalised score of 0 reflects the lowest value within
this high-coverage cohort, whose functional completeness values span only 92.9–99.2%,
rather than absolute quality. Normalised scores should thus be read as within-cohort ranks,
and the raw quality metrics consulted for absolute interpretation.
https://doi.org/10.3390/electronics15163694

---

## Trang 18

Electronics 2026, 15, 3694 18 of 24
The bootstrap intervals (Table 7) quantified variation only across 25 focal methods.
But the run-to-run variation for the Test Generation sub-agents, Builder sub-agent, and
Test Runner sub-agent was not measured directly, and cross-run rank stability remains a
research question for future work.
For strategy-level aggregation, the mean equal-weight T-UTG index (Equation (28))
was computed across the three generation models for each prompting strategy (Table 8).
Table 8. Strategy-level aggregation of the T-UTG index.
Prompt Strategy Mean T-UTG SD Min Max Difference vs. Human
Combined 0.660 0.194 0.437 0.788 −0.244
Few-Shot 0.619 0.119 0.482 0.696 −0.285
Chain-of-Thought 0.574 0.127 0.428 0.656 −0.330
Self-Consistency 0.562 0.200 0.360 0.760 −0.342
Template-Based 0.534 0.222 0.283 0.707 −0.370
Zero-Shot 0.462 0.142 0.344 0.619 −0.442
At the strategy level (Table 8), the Combined (0.660) and Few-Shot (0.619) strategies
are the most effective, whereas Zero-Shot (0.462) is the least effective. The human baseline
achieves a T-UTG value of 0.904 (Table 7), which is 37.0% higher than the most effective
strategy (Combined) and 95.7% higher than the weakest (Zero-Shot).
In our experiment, the same 25 focal methods were evaluated under the same 19 con-
figurations. To prove the significance of the differences (Table 7) for each outcome, we
assess the Friedman test. This non-parametric repeated-measures procedure is applied
across the six prompt strategies (Table 9). When the Friedman test is significant, pairwise
Wilcoxon signed-rank tests with the Holm correction for multiple comparisons are used as
a post hoc procedure (Table 10).
Table 9. Friedman tests for each outcome, with the 25 focal methods (χ2 statistic; df = 5; p-value
in parentheses).
Quality
Metric
Line
Coverage
Branch
Coverage
Unique
Test Smells
Build-Fix
Iterations
Test-Fix
Iterations
Across
strategies
χ2 (p)
3.85 (0.571) 1.94 (0.857) 3.12 (0.681) 23.39 (<0.001) 4.70 (0.454)
Table 10. Wilcoxon signed rank.
Quality Metric Human Comb × Gemini SC × Claude FS × GPT
Line coverage (%) 97.6 98.4 (p > 0.05) 99.5 (p > 0.05) 96.4 (p > 0.05)
Branch coverage (%) 94.8 98.1 (p > 0.05) 99.0 (p > 0.05) 93.4 (p > 0.05)
Unique test smells 0.84 2.00 (p = 0.008) 2.32 (p < 0.001) 2.08 (p = 0.008)
Table 10 presents paired comparisons (Wilcoxon signed-rank test) between the 25 fo-
cal methods and the human-written baseline using the effective configurations of the
LLM × prompt set.
The paired tests identify and explain the differences between configurations. The
prompt strategy significantly affects only hallucination resistance: the strategies differ in
build-fix iteration counts (χ2 = 23.4, p < 0.001), and the Few-Shot and Combined strate-
gies require significantly fewer build-fix iterations than Zero-Shot, Self-Consistency and
https://doi.org/10.3390/electronics15163694

---

## Trang 19

Electronics 2026, 15, 3694 19 of 24
Template-Based (Wilcoxon with Holm correction, p < 0.05), whereas code coverage, unique
test smells, and test-fix iterations do not differ across strategies. The human-written base-
line is statistically indistinguishable from the effective unit of every LLM line and branch
coverage (all Holm-corrected p > 0.05). Still, it leaves significantly fewer unique test
smells than each of them (0.84 versus 2.00–2.32 per suite, with Holm-corrected p ≤ 0.008).
The advantage of the human-written test, therefore, lies in maintainability rather than
code coverage.
The equal-weight T-UTG index (see Equation (28)) assumes that all five trustwor-
thiness dimensions are equally important and does not reflect the extent to which each
dimension distinguishes the evaluated units. When the dimension’s scores differ little
across configurations, the dimension does not affect the ranking and is not strongly discrim-
inating. To examine whether this assumption affects the conclusions, a data-driven weight
is derived from Shannon’s information entropy (Equations (30) and (31)) [39] and com-
puted separately for each T-UTG dimension. The results are presented in Table 11. Table 11
ranks the five T-UTG dimensions by their discriminating power, along with 95% bootstrap
confidence intervals for the entropy weights and the probability (P) that each dimension
ranks first.
Table 11. The ranking of the T-UTG dimensions by discriminating power.
Rank Trustworthiness Dimension Entropy Ed wd (Entropy) 95% CI P, %
1 Maintainability 0.897 0.400 [0.239, 0.468] 78
2 Hallucination resistance 0.925 0.291 [0.142, 0.366] 12
3 Reliability 0.959 0.158 [0.105, 0.342] 6
4 Functional completeness 0.966 0.133 [0.108, 0.312] 4
5
Human-
reference
alignment
0.996 0.017 [0.013, 0.038] 0
According to Shannon entropy and weight results, maintainability has the largest
objective weight (0.400), followed by hallucination resistance (0.291). These are the dimen-
sions on which the LLM × prompt sets diverge most, and hence the dimensions that most
inform the trust ranking. More importantly, equal weights leave the induced ranking es-
sentially unchanged (Kendall’s τ = 0.906 between the equal-weight and entropy-weighted
orderings), indicating that the choice of weighting scheme has no material effect on the
conclusions drawn from this cohort.
Entropy weights reflect the LLM set strategy configurations’ variability of each dimen-
sion rather than its intrinsic importance to trustworthiness: HRA receives a low weight
(0.017) because human-relative alignment varies little across the evaluated units, even
though relational alignment is conceptually central to the construct, so its low entropy
weight does not affect its theoretical role. Kendall’s τ = 0.906 indicates agreement between
the equal and entropy-weighted rankings. This is therefore evidence of the robustness
of the T-UTG ranking with respect to the choice of weighting, rather than a validation of
either weighting scheme or the underlying construct.
In our research, the weighting has been examined from two perspectives: the equal
weights of Equation (28) and the entropy weights of Equations (30)–(32). These are two
weight vectors in the full space of admissible weights. To establish that the conclusions
drawn from the computed index values (Table 7) do not depend on this choice, and without
relying on any subjective weight choice, a rank-acceptability analysis is performed over the
https://doi.org/10.3390/electronics15163694

---

## Trang 20

Electronics 2026, 15, 3694 20 of 24
entire weight simplex using a simulation-based approach [41]. Weight vectors are sampled
uniformly from the five-dimensional weight simplex (a symmetric Dirichlet distribution).
A total of 20,000 vectors are constructed, and for each vector, the T-UTG index and the
induced ranking of the 19 evaluation units (Table 7) are recomputed. For every evaluation
unit, the probability of attaining the first rank and a top-three position, together with its
mean rank, is then estimated (Table 12).
Table 12. Rank-acceptability results for the four top-ranked evaluation units over 20,000 weight
vectors sampled uniformly from the five-dimensional weight simplex.
Evaluation Unit P (Rank 1) P (Top 3) Mean Rank
Human-written baseline 0.82 0.88 1.9
Combined × Gemini <0.01 0.81 2.8
Self-Consistency × Claude 0.12 0.53 3.6
Combined × Claude 0.06 0.55 3.8
The ranking is robust to the choice of weighting. Over the 20,000 sampled weight
vectors, the human-written baseline is the top-ranked unit under equal weights (Table 7).
The human-written baseline ranks first with probability 0.82 and places in the top three with
probability 0.88. The SC × Claude is ranked second by P (rank 1 = 0.12), and Comb × Gem-
ini ranks second by P (top 3 = 0.81). Our weight-sensitive analysis confirms that the human
baseline remains on top, and the conclusions do not depend on the specific weights. The
weight-sensitivity of the induced ranking of the evaluation units is stable with respect to
the weighting scheme. From another perspective, stability does not imply that the T-UTG
index is non-redundant, meaning that no single dimension can symmetrically reproduce
the index. The main research question is whether the aggregated T-UTG index provides
more than the separate observation of each dimension of reliability, hallucination resistance,
maintainability, functional completeness, and human-reference alignment. In Table 13,
we evaluate the following correlations: (1) Kendall’s τ, which quantifies how closely a
single dimension—used alone as a ranking criterion—reproduces the ordering produced
by the composite index (A value of 1 would indicate that the dimension and the index
order the cohort identically, so that aggregation adds nothing to the ranking (Kendall τ));
(2) between a single dimension and the T-UTG index (Pearson r); (3) the dimension score
and the leave-one-out composite (Pearson r LOO); (4) the square of the Pearson r LOO (r2
(LOO)), interpreted as the proportion of the variance of a dimension that is shared with the
remaining four dimensions of the construct (r2 (LOO)); and (5) the variance of a dimension
that is not captured by any other dimension of the construct (1 − r2), which represents the
quantity that justifies retaining the dimension as a separate component. When the (1 − r2)
value is close to zero, it indicates that the dimension is redundant and a candidate for
removal. In contrast, a substantial value would suggest that its removal would discard
measurable evidence of trustworthiness.
All correlation coefficients are computed over the complete set of 19 evaluation units,
which is the same cohort from which the dimension scores in Tables 7 and 13 are taken.
https://doi.org/10.3390/electronics15163694

---

## Trang 21

Electronics 2026, 15, 3694 21 of 24
Table 13. Non-redundancy of the T-UTG dimensions with respect to the T-UTG index, computed
over the 19 evaluation units of Table 7.
T-UTG Dimension Kendall τ (Rank) Pearson r Pearson r (LOO) r2 (LOO) 1 − r2
Reliability (R) 0.645 0.836 0.687 0.472 0.528
Maintainability (M) 0.579 0.718 0.497 0.247 0.753
Hallucination
resistance (HR) 0.544 0.730 0.455 0.207 0.793
Functional
completeness (FC) 0.311 0.585 0.303 0.092 0.908
Human-reference
alignment (HRA) 0.088 0.272 0.145 0.021 0.979
The results of Table 13 demonstrate that no single dimension reproduces the composite
index and, symmetrically, that no dimension duplicates the remaining ones. The result is
that the unique share exceeds 0.50 for every dimension, meaning that more than half of each
dimension’s variance is not captured by the remaining four dimensions. No dimension is
therefore redundant, and the index is not a re-expression of any single measurement. The
representative result is for functional completeness, the quality metric on which most of the
prior evaluations are summarised in Table 1. The code coverage agrees with the composite
ranking only weakly (τ = 0.311) and explains only 9.2% of its variance with the remaining
four dimensions (r2(LOO) = 0.092). Ranking the evaluation units by coverage alone would
therefore lead to substantively different conclusions. This is illustrated by SC × Claude,
which achieves the first rank in functional completeness, yet its maintainability score of
0.485 ranks only eighth, so it does not lead the composite index.
The added value of the T-UTG index over the separate dimensions is at the decision
level rather than the measurement level. Separately, the five dimensions order the cohort
in five conflicting ways, and no single one reproduces the composite ordering, since more
than half of each dimension’s variance is not explained by the remaining four (1 − r2 > 0.50
for all five).
5. Threats to Validity
The first threat to validity concerns T-UTG dimensions, which are investigated through
artefacts: the test’s repair count and build-fix repair counts are treated as symptoms of
reliability weaknesses and hallucinations, but not every repair is attributable solely to these
causes. From the human-written test case, we do not have data on how many times it
was repaired via refactoring, and these repairs could have influenced the reliability and
hallucination-resistance dimensions. The second concerns internal validity. The build
and test repairs are performed by LLM-based sub-agents, whose behaviour is inherently
non-deterministic [29]; repeated runs of the same configuration may therefore yield slightly
different results. This risk was mitigated by centralised orchestration, step-based task
decomposition, explicit role assignment, and fixed model versions [31,35], but cross-run
robustness remains an area for future work. The last threat to validity is that the experiment
covers a single real-world C# repository, 25 focal methods, three LLMs, and six prompting
strategies. According to that, our research conclusions may therefore not transfer to other
programming languages or LLMs. Moreover, the min–max normalisation is cohort-relative,
so the presented T-UTG index values are expressed relative to the evaluated cohort.
https://doi.org/10.3390/electronics15163694

---

## Trang 22

Electronics 2026, 15, 3694 22 of 24
6. Conclusions
Our paper proposed a formal construct of trustworthiness for LLM-based unit test
generation. Rather than assessing trustworthiness as a single quality metric or relying
on subjective expert views, the T-UTG index is evaluated as a multidimensional index
grounded in dependability theory and the well-known software product quality model
ISO/IEC 25010:2023. The proposed construct comprises five dimensions: reliability, halluci-
nation resistance, maintainability, functional completeness, and human-reference alignment.
Our developed multi-agent system automatically collects the values for these dimensions.
The empirical study provides a cohort-level evaluation of the construct, rather than ranking
a particular LLM. The empirical study of 18 LLM × prompt sets, together with the human-
written baseline (19 evaluation units), on 25 real-world C# focal methods shows that the
human-written tests remain the highest trustworthy value in this cohort (T-UTG = 0.904),
while the best LLM × prompt set (Comb × Gemini) reaches 0.788, and the Combined
prompt strategy attains the highest strategy-level mean (0.660). Based on the entropy
weighting of each T-UTG dimension, maintainability and hallucination resistance are the
most discriminating dimensions. This indicates that maintainability and hallucination
resistance are the dimensions on which the evaluated configurations differ most. Our eval-
uation allows us to conclude that the five dimensions are measurable from artefact-level
evidence, that none of them is redundant with respect to the remaining four, and that the
ranking is stable under bootstrap resampling, entropy weighting, and rank-acceptability
analysis over the whole weight simplex.
The proposed T-UTG index provides a reusable template for evaluating the trust-
worthiness of LLM-based test generation: it specifies how heterogeneous artefact-level
measurements are mapped onto direction-aligned trustworthiness dimensions, normalised
within a cohort and anchored to a paired human baseline.
Future work will extend the broader construct validation by providing validations for
multiple programming languages, independent expert judgments of the trustworthiness
of the same test suite, and convergence with other quality criteria. One more direction
for future work is to extend the T-UTG index using data-driven methods and, in turn, to
evaluate the impact of dimension weights.
Author Contributions: Conceptualisation, L.M. and A.S.; methodology, A.S.; software, L.M.; vali-
dation, L.M.; formal analysis, A.S.; investigation, L.M.; data curation, L.M.; writing—original draft
preparation, A.S.; writing—review and editing, A.S. and L.M.; supervision, A.S. All authors have
read and agreed to the published version of the manuscript.
Funding: This research received no external funding.
Institutional Review Board Statement: Not applicable.
Informed Consent Statement: Not applicable.
Data Availability Statement: The applied dataset and the sub-agent definitions of the multi-agent
system are publicly available at https://github.com/astaslotkiene/TrustworthinessofLLM (accessed
on 6 July 2026).
Acknowledgments: During the preparation of this work, generative artificial intelligence tools
(ChatGPT 5.0, OpenAI) were used for language, grammar, style and editing purposes.
Conflicts of Interest: The authors declare no conflicts of interest.
Abbreviations
The following abbreviations are used in this manuscript: LLM—large language model; MAS—
multi-agent system; T-UTG—Trustworthiness of Unit Test Generation; HRA—human-reference align-
https://doi.org/10.3390/electronics15163694

---

## Trang 23

Electronics 2026, 15, 3694 23 of 24
ment; ZS—Zero-Shot; FS—Few-Shot; CoT—Chain-of-Thought; SC—Self-Consistency; TB—Template-
Based; Comb—Combined; BPMN—Business Process Model and Notation; SD—standard deviation.
References
1. Nan, Z.; Guo, Z.; Liu, K.; Xia, X. Test Intention Guided LLM-Based Unit Test Generation. In Proceedings of the IEEE/ACM
47th International Conference on Software Engineering (ICSE 2025), Ottawa, ON, Canada, 27 April–3 May 2025; pp. 1026–1038.
[CrossRef]
2. Hou, X.; Zhao, Y.; Liu, Y.; Yang, Z.; Wang, K.; Li, L.; Luo, X.; Lo, D.; Grundy, J.; Wang, H. Large Language Models for Software
Engineering: A Systematic Literature Review. ACM Trans. Softw. Eng. Methodol. 2024, 33, 220. [CrossRef]
3. Zheng, Z.; Ning, K.; Zhong, Q.; Chen, J.; Chen, W.; Guo, L.; Wang, W.; Wang, Y. Towards an Understanding of Large Language
Models in Software Engineering Tasks. arXiv 2023, arXiv:2308.11396.
4. Shirafuji, A.; Oda, Y.; Suzuki, J.; Morishita, M.; Watanobe, Y. Refactoring Programs Using Large Language Models with Few-Shot
Examples. In Proceedings of the 30th Asia-Pacific Software Engineering Conference (APSEC 2023), Seoul, Republic of Korea, 4–7
December 2023; pp. 151–160. [CrossRef]
5. El Haji, K.; Brandt, C.; Zaidman, A. Using GitHub Copilot for Test Generation in Python: An Empirical Study. In Proceedings of
the 5th ACM/IEEE International Conference on Automation of Software Test (AST 2024), Lisbon, Portugal, 15–16 April 2024;
pp. 45–55. [CrossRef]
6. Yuan, Z.; Liu, M.; Ding, S.; Wang, K.; Chen, Y.; Peng, X.; Lou, Y. Evaluating and Improving ChatGPT for Unit Test Generation.
Proc. ACM Softw. Eng. 2024, 1, 1703–1726. [CrossRef]
7. Avižienis, A.; Laprie, J.-C.; Randell, B.; Landwehr, C. Basic Concepts and Taxonomy of Dependable and Secure Computing. IEEE
Trans. Dependable Secur. Comput. 2004, 1, 11–33. [CrossRef]
8. Bhatia, S.; Gandhi, T.; Kumar, D.; Jalote, P. Unit Test Generation Using Generative AI: A Comparative Performance Analysis of
Autogeneration Tools. In Proceedings of the 1st International Workshop on Large Language Models for Code (LLM4Code 2024),
Lisbon, Portugal, 20 April 2024; pp. 54–61. [CrossRef]
9. Siddiq, M.L.; Santos, J.C.S.; Tanvir, R.H.; Ulfat, N.; Al Rifat, F.; Carvalho Lopes, V. Using Large Language Models to Generate
JUnit Tests: An Empirical Study. In Proceedings of the 28th International Conference on Evaluation and Assessment in Software
Engineering (EASE 2024), Salerno, Italy, 18–21 June 2024; pp. 313–322. [CrossRef]
10. Ouédraogo, W.C.; Kaboré, A.K.; Li, Y.; Tian, H.; Koyuncu, A.; Klein, J.; Lo, D.; Bissyandé, T.F. Prompt Engineering in LLMs for
Automated Unit Test Generation: A Large-Scale Study. Empir. Softw. Eng. 2026, 31, 103. [CrossRef]
11. Huang, Y.; Sun, L.; Wang, H.; Wu, S.; Zhang, Q.; Li, Y.; Gao, C.; Huang, Y.; Lyu, W.; Zhang, Y.; et al. Position: TrustLLM:
Trustworthiness in Large Language Models. In Proceedings of the 41st International Conference on Machine Learning (ICML
2024), Vienna, Austria, 21–27 July 2024; PMLR 235, pp. 20166–20270.
12. Liu, Y.; Yao, Y.; Ton, J.-F.; Zhang, X.; Guo, R.; Cheng, H.; Klochkov, Y.; Taufiq, M.F.; Li, H. Trustworthy LLMs: A Survey and
Guideline for Evaluating Large Language Models’ Alignment. arXiv 2023, arXiv:2308.05374.
13. Ferdaus, M.M.; Abdelguerfi, M.; Ioup, E.; Niles, K.N.; Pathak, K.; Sloan, S. Towards Trustworthy AI: A Review of Ethical and
Robust Large Language Models. ACM Comput. Surv. 2026, 58, 176. [CrossRef]
14. ISO/IEC 25010:2023; Systems and Software Engineering—Systems and Software Quality Requirements and Evaluation (SQuaRE)—
Product Quality Model. ISO (International Organization for Standardization): Geneva, Switzerland, 2023.
15. ISO/IEC 25059:2023; Software Engineering—Systems and Software Quality Requirements and Evaluation (SQuaRE)—Quality
Model for AI Systems. ISO (International Organization for Standardization): Geneva, Switzerland, 2023.
16. Miliauskait˙e, J.; Slotkien˙e, A.; L˙everis, P. User-Aware Trust Evaluation of Web Services: A Fuzzy-Based MCDM Approach. Appl.
Sci. 2026, 16, 141. [CrossRef]
17. Schäfer, M.; Nadi, S.; Eghbali, A.; Tip, F. An Empirical Evaluation of Using Large Language Models for Automated Unit Test
Generation. IEEE Trans. Softw. Eng. 2024, 50, 85–105. [CrossRef]
18. Wang, J.; Huang, Y.; Chen, C.; Liu, Z.; Wang, S.; Wang, Q. Software Testing with Large Language Models: Survey, Landscape, and
Vision. IEEE Trans. Softw. Eng. 2024, 50, 911–936. [CrossRef]
19. Garousi, V.; Küçük, B. Smells in Software Test Code: A Survey of Knowledge in Industry and Academia. J. Syst. Softw. 2018, 138,
52–81. [CrossRef]
20. Liu, F.; Liu, Y.; Shi, L.; Yang, Z.; Zhang, L.; Lian, X.; Li, Z.; Ma, Y. Beyond Functional Correctness: Exploring Hallucinations in
LLM-Generated Code. IEEE Trans. Softw. Eng. 2026, 52, 1037–1055. [CrossRef]
21. Lee, Y.; Song, J.Y.; Kim, D.; Kim, J.; Kim, M.; Nam, J. Hallucination by Code Generation LLMs: Taxonomy, Benchmarks, Mitigation,
and Challenges. arXiv 2025, arXiv:2504.20799.
22. Zeng, C.; Li, M.; Liu, F.; Yang, X.; Liu, J.; Yan, S. A Logic-Guided and Explainable Approach to LLM-Based Unit Test Generation.
Appl. Sci. 2026, 16, 2542. [CrossRef]
https://doi.org/10.3390/electronics15163694

---

## Trang 24

Electronics 2026, 15, 3694 24 of 24
23. Agarwal, V.; Pei, Y.; Alamir, S.; Liu, X. CodeMirage: Hallucinations in Code Generated by Large Language Models. arXiv 2024,
arXiv:2408.08333.
24. Chen, Y.; Hu, Z.; Zhi, C.; Han, J.; Deng, S.; Yin, J. ChatUniTest: A Framework for LLM-Based Test Generation. In Proceedings
of the Companion Proceedings of the 32nd ACM International Conference on the Foundations of Software Engineering (FSE
Companion 2024), Porto de Galinhas, Brazil, 15–19 July 2024; pp. 572–576. [CrossRef]
25. Dakhel, A.M.; Nikanjam, A.; Majdinasab, V.; Khomh, F.; Desmarais, M.C. Effective Test Generation Using Pre-Trained Large
Language Models and Mutation Testing. Inf. Softw. Technol. 2024, 171, 107468. [CrossRef]
26. Alshahwan, N.; Chheda, J.; Finogenova, A.; Gokkaya, B.; Harman, M.; Harper, I.; Marginean, A.; Sengupta, S.; Wang, E.
Automated Unit Test Improvement Using Large Language Models at Meta. In FSE 2024: Companion Proceedings of the 32nd ACM
International Conference on the Foundations of Software Engineering; Association for Computing Machinery: New York, NY, USA,
2024; pp. 185–196. [CrossRef]
27. Zapkus, D.M.; Slotkien˙e, A. Quality Evaluation of Large Language Models Generated Unit Tests: Influence of Structured Output.
In Proceedings of the Conference “Lithuanian MSc Research in Informatics and ICT”; Vilnius University Press: Vilnius, Lithuania, 2025;
pp. 281–288. [CrossRef]
28. Tran, H.K.V.; Ali, N.b.; Unterkalmsteiner, M.; Börstler, J.; Chatzipetrou, P. Quality Attributes of Test Cases and Test Suites—
Importance and Challenges from Practitioners’ Perspectives. Softw. Qual. J. 2025, 33, 9. [CrossRef]
29. Ouyang, S.; Zhang, J.M.; Harman, M.; Wang, M. An Empirical Study of the Non-Determinism of ChatGPT in Code Generation.
ACM Trans. Softw. Eng. Methodol. 2025, 34, 42. [CrossRef]
30. Perry, N.; Srivastava, M.; Kumar, D.; Boneh, D. Do Users Write More Insecure Code with AI Assistants? In Proceedings of the 2023
ACM SIGSAC Conference on Computer and Communications Security (CCS 2023), Copenhagen, Denmark, 26–30 November
2023; pp. 2785–2799. [CrossRef]
31. Guo, T.; Chen, X.; Wang, Y.; Chang, R.; Pei, S.; Chawla, N.V.; Wiest, O.; Zhang, X. Large Language Model Based Multi-Agents: A
Survey of Progress and Challenges. In Proceedings of the 33rd International Joint Conference on Artificial Intelligence (IJCAI-24),
Jeju, Republic of Korea, 3–9 August 2024; pp. 8048–8057. [CrossRef] [PubMed]
32. Wang, L.; Ma, C.; Feng, X.; Zhang, Z.; Yang, H.; Zhang, J.; Chen, Z.; Tang, J.; Chen, X.; Lin, Y.; et al. A Survey on Large Language
Model Based Autonomous Agents. Front. Comput. Sci. 2024, 18, 186345. [CrossRef]
33. Liu, J.; Wang, K.; Chen, Y.; Peng, X.; Chen, Z.; Zhang, L.; Lou, Y. Large Language Model-Based Agents for Software Engineering:
A Survey. ACM Trans. Softw. Eng. Methodol. 2026, in press. [CrossRef]
34. Wu, Q.; Bansal, G.; Zhang, J.; Wu, Y.; Li, B.; Zhu, E.; Jiang, L.; Zhang, X.; Zhang, S.; Liu, J.; et al. AutoGen: Enabling Next-Gen
LLM Applications via Multi-Agent Conversation. In Proceedings of the 1st Conference on Language Modeling (COLM 2024),
Philadelphia, PA, USA, 7–9 October 2024.
35. Cemri, M.; Pan, M.Z.; Yang, S.; Agrawal, L.A.; Chopra, B.; Tiwari, R.; Keutzer, K.; Parameswaran, A.; Klein, D.; Ramchandran, K.;
et al. Why Do Multi-Agent LLM Systems Fail? In Advances in Neural Information Processing Systems 38 (NeurIPS 2025), Datasets and
Benchmarks Track; Curran Associates: Red Hook, NY, USA, 2025.
36. Ghosh, T.; Abbas, N. Retry and Refine: A Multi-Agent Framework for LLM-Based Reliable Unit Test Generation. In Artificial
Intelligence XLII, Proceedings of the 45th SGAI International Conference on Artificial Intelligence (AI-2025); Cambridge, UK, 16–18
December 2025; Bramer, M., Stahl, F., Eds.; Lecture Notes in Computer Science 16301; Springer: Cham, Switzerland, 2026;
pp. 92–105. [CrossRef]
37. Lops, A.; Ragone, A.; Di Penta, M.; Trizio, M.; Narducci, F. BenjiTest: An Agentic Framework for Evaluating LLM-Based Unit Test
Generation and Correction. SSRN 2026. [CrossRef]
38. Vafaei, N.; Ribeiro, R.A.; Camarinha-Matos, L.M. Assessing Normalization Techniques for Simple Additive Weighting Method.
Procedia Comput. Sci. 2022, 199, 1229–1236. [CrossRef]
39. Zhu, Y.; Tian, D.; Yan, F. Effectiveness of Entropy Weight Method in Decision-Making. Math. Probl. Eng. 2020, 2020, 3564835.
[CrossRef]
40. Efron, B.; Tibshirani, R.J. An Introduction to the Bootstrap; Chapman & Hall: New York, NY, USA, 1993.
41. Butler, J.; Jia, J.; Dyer, J. Simulation Techniques for the Sensitivity Analysis of Multi-Criteria Decision Models. Eur. J. Oper. Res.
1997, 103, 531–546. [CrossRef]
Disclaimer/Publisher’s Note: The statements, opinions and data contained in all publications are solely those of the individual
author(s) and contributor(s) and not of MDPI and/or the editor(s). MDPI and/or the editor(s) disclaim responsibility for any injury to
people or property resulting from any ideas, methods, instructions or products referred to in the content.
https://doi.org/10.3390/electronics15163694
