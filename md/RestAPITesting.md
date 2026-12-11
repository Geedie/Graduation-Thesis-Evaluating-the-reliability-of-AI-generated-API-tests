# RestAPITesting


---

## Trang 1

REST API Testing with Verified LLM-Inferred
Dependencies and Response-Driven Refinement
Tu Nguyen
University of Science, VNU-HCM
Ho Chi Minh City, Vietnam
23C15017@student.hcmus.edu.vn
Thanh Nguyen
University of Science, VNU-HCM
Ho Chi Minh City, Vietnam
22127389@student.hcmus.edu.vn
Huy Nguyen
University of Science, VNU-HCM
Ho Chi Minh City, Vietnam
22127154@student.hcmus.edu.vn
Viet Nguyen
University of Science, VNU-HCM
Ho Chi Minh City, Vietnam
21C11045@student.hcmus.edu.vn
Tien N. Nguyen
University of Texas at Dallas
Richardson, TX, USA
tien.n.nguyen@utdallas.edu
Vu Nguyen*
University of Science, VNU-HCM; Katalon LLC.
Ho Chi Minh City, Vietnam
nvu@fit.hcmus.edu.vn
Abstract—Testing RESTful APIs requires generating sequences
of API calls that satisfy dependencies among operations, pa-
rameters, and runtime-created resources. Recent LLM-based
approaches infer such dependencies and generate test sequences
from OpenAPI specifications, but they often treat LLM-inferred
relationships as correct without execution-based validation. This
can introduce spurious dependencies, miss feasible operation
chains, and produce infeasible tests. In this paper, we propose
APIPILOT, an execution-validated framework for REST API
testing. APIPILOT first derives candidate producer-consumer
dependencies from OpenAPI specifications using structural
heuristics and LLM-based semantic reasoning. It then treats these
dependencies as hypotheses and validates them through concrete
API executions before using them for test generation. The validated
dependencies are organized into a dependency graph from which
APIPILOT constructs coverage-aware workflows via bounded top-
k graph traversal, separating semantic dependency inference from
sequence construction. To improve subsequent tests, APIPILOT
further performs response-driven refinement: runtime responses
are analyzed to update resource pools, adjust input-generation
constraints, and prune or revise invalid dependency mappings.
Empirical evaluation on 16 real-world REST API services shows
that APIPILOT achieves 92.3% operation coverage, up to 58.6%
code coverage, and an 88.1% workflow execution success rate,
outperforming both LLM-based and traditional REST API testing
baselines. APIPILOT also detects 197 unique 5xx failures and
specification–execution mismatches, demonstrating the benefit of
grounding dependency inference in execution feedback.
I. INTRODUCTION
RESTful APIs become the dominant architectural style for
web services [1], [2]. Because serving as interfaces between
independently developed components, their correctness, robust-
ness, and security are critical to modern software reliability.
Automated test generation for RESTful APIs has thus received
substantial attention [3], [4]. Existing techniques include
black-box and white-box approaches [4]. Black-box tools
generate requests from API specifications such as OpenAPI,
often using specification analysis, dynamic feedback, fuzzing,
or search-based exploration [5], [6]. White-box techniques
instead analyze server-side code, e.g., via symbolic execution
*Corresponding author.
or static analysis, to guide test generation [7]. Despite this
progress, REST API testing remains difficult because many
APIs expose stateful usage protocols: operations must be
invoked in appropriate orders, and values produced by one
operation are often required by later operations [8], [9].
These dependencies arise at several levels. At the operation
level, one endpoint may need to precede another, such as
creating a resource before retrieving, updating, or deleting it.
At the parameter level, inputs may need to satisfy constraints
involving identifiers, tokens, foreign keys, enum values, or
domain-specific formats [10]. Across operations, response fields
produced by one operation may serve as required inputs to
another. Accurately exercising such producer–consumer rela-
tionships is vital for constructing executable API workflows and
reaching meaningful server-side behavior [11], [9]. However,
existing techniques often rely on heuristics, partial dynamic
feedback, or search-based exploration, which can miss implicit
dependencies or retain spurious ones.
Recent work has explored large language models (LLMs) for
REST API testing [12], [13], [14]. KAT [15] uses LLMs to infer
operation and inter-parameter dependencies and to generate
test sequences from OpenAPI specifications. AutoRestTest [13]
constructs a dependency graph from the specification and
uses LLM-guided agents to produce test sequences. These
techniques show that LLMs can help interpret natural-language
endpoint descriptions, parameter names, and schema informa-
tion that are difficult to capture using purely syntactic rules.
However, directly trusting LLM-inferred dependencies can
make REST API testing fragile. An LLM may infer a depen-
dency between two operations because their names or desc-
riptions appear related, even when values produced by the
first operation cannot actually satisfy the second operation at
runtime. Conversely, it may miss feasible operation chains
when the dependency is implicit in the API behavior rather
than explicitly documented in the specification. Such errors
can lead to hallucinated dependency edges, infeasible request
chains, and repeated 4xx responses that provide little coverage
of meaningful server-side behavior [16]. Generally, an LLM
1
arXiv:2608.17546v2  [cs.SE]  20 Aug 2026

---

## Trang 2

prediction should be treated as a candidate hypothesis rather
than as evidence that a dependency is useful for testing.
This paper proposes APIPILOT, an execution-validated
framework for REST API testing. APIPILOT first infers
candidate producer–consumer dependencies from OpenAPI
specifications using structural heuristics and LLM-based se-
mantic reasoning. Rather than directly relying on these inferred
dependencies, APIPILOT validates them through concrete API
executions and retains only dependencies that can support
executable request chains under the current testing context. The
validated dependencies are organized into a dependency graph,
which is then used to construct coverage-aware workflows via
bounded top-k graph traversal. This design separates semantic
dependency inference from sequence construction: LLMs help
propose candidate dependencies, while workflow generation is
performed systematically over execution-validated evidence.
APIPILOT further improves testing through response-driven
refinement. During execution, APIPILOT records status codes,
response bodies, and extracted resource values in a contextual
resource pool. Runtime responses are then used to refine subse-
quent testing by updating (in)valid value pools, adjusting input-
generation constraints, and pruning or revising dependency
mappings that lead to repeated failures. Deterministic checks
derived from the schema are used for syntactic constraints, e.g.,
required fields, types, formats, enums, and documented status
codes, while LLM reasoning is reserved for under-specified
semantic constraints and treated as refinement guidance rather
than as an oracle. A successful 2xx response is thus interpreted
as evidence that a dependency is executable in current context.
We evaluate APIPILOT on 16 REST API services against
four baseline tools: DeepREST [17], a state-of-the-art non-LLM
approach, and three recent LLM-based tools: AutoRestTest,
RESTifAI, and KAT. APIPILOT achieves the highest aver-
age operation coverage (92.3%), outperforming DeepREST
(60.4%), AutoRestTest (70.4%), RESTifAI (79.0%), and KAT
(68.1%). It also obtains the best average code coverage among
the instrumented services (47.0% branch coverage, 58.6% line
coverage, and 58.6% method coverage), the highest workflow
execution success rate (88.1%), and a competitive token
cost of 155 tokens per generated test case. APIPILOT also
detects 197 unique 5xx failures and specification–execution
mismatches, demonstrating the benefit of grounding LLM-
guided dependency inference in execution feedback.
In summary, this paper makes the following contributions:
• We propose an execution-validated dependency infer-
ence framework for REST API testing that treats LLM-
inferred producer–consumer relationships as hypotheses
and validates them through concrete API executions.
• We design a coverage-aware workflow construction
algorithm that derives bounded top-k executable work-
flows from validated dependencies, separating semantic
dependency inference from test sequence generation.
• We introduce response-driven refinement that uses run-
time feedback to update resource pools, input-generation
constraints, and revise invalid dependency mappings.
• We conduct extensive empirical evaluation on APIPILOT.
1 openapi: 3.0.1
2 info :
3 title : GitLab Commit API
4 paths :
5 "/ projects ":
6 get :
7 summary: Get a list of all visible projects ...
8 post :
9 summary: Create a project owned by the authenticated user .
10 "/ projects /{ id }/ repository /commits":
11 get :
12 summary: Get a list of repository commits in a project .
13 post :
14 summary: Create a commit by posting a JSON payload.
15 "/ projects /{ id }/ repository /commits/{sha}":
16 get :
17 summary: Get a specific commit identified ...
18 ...
19 components: ...
Fig. 1: Endpoints of GitLab’s Repository Commits API
II. MOTIVATION
A. Motivating Example
We use GitLab’s Repository Commits API [18] to illustrate
the challenges of dependency-aware REST API testing. In
Fig. 1, we have API operations for listing projects, commits in
a project, creating commits, and retrieving a commit. To test the
endpoint GET /projects/{id}/repository/commits/{sha},
a tool must construct an executable workflow that supplies both
the project id and commit identifier sha. A feasible workflow:
GET /projects →
GET /projects/{id}/repository/commits →
GET /projects/{id}/repository/commits/{sha}.
In this workflow, GET /projects produces a project id,
which can be used as the path parameter of GET /projects/
{id}/repository/commits. The latter operation returns commit
objects containing a sha, which can then be used to retrieve a
specific commit. This shows that useful REST API tests require
producer-consumer reasoning across multiple operations.
However, dependency inference from an OpenAPI specifica-
tion is error-prone. First, an approach may infer unnecessary
ordering constraints. For example, RESTifAI [14] and KAT [15]
may require POST /projects before testing GET /projects,
although GET /projects can be executed independently and
can already provide valid project identifiers. Such a dependency
unnecessarily lengthens the workflow and may make later
operations unreachable if project creation fails.
Second, similarity-based dependency inference may re-
tain spurious edges. For example, AutoRestTest [13] con-
structs a Semantic Property Dependency Graph using em-
bedding similarity. This may incorrectly map short_id from
GET /projects/{id}/repository/commits to the unrelated
id_after parameter of GET /projects, while missing the
more useful dependency from commit sha to GET /projects/
{id}/repository/commits/{sha}. Such edges can produce
syntactically valid but semantically ineffective request chains.
Third, failed requests require more precise feedback than
a status code alone. For example, a 404 response may be
2

---

## Trang 3

caused by an invalid project id, a missing commit sha, or a
faulty dependency mapping that injects a value from the wrong
source. Treating all 404 responses as generic invalid-input
failures can lead a tool to repeatedly mutate values without
correcting the underlying dependency. Similarly, required fields
and schema formats can often be checked deterministically from
the OpenAPI specification, whereas under-specified semantic
constraints require additional runtime evidence.
These observations motivate a design principle: LLMs should
help propose candidate dependencies, but their outputs should
not be trusted as final test logic. Instead, candidate dependencies
should be treated as hypotheses, validated through concrete
API execution, and refined using runtime feedback.
B. Key Ideas
We design APIPILOT around the following key ideas.
Key Idea 1: Validate LLM-inferred dependencies by con-
crete execution. Instead of directly accepting dependencies in-
ferred from names, descriptions, or embeddings, APIPILOT rep-
resents each dependency as an executable candidate producer-
consumer mapping. In our example, the candidate edge
from GET /projects to GET /projects/{id}/repository
/commits records that the response field id may supply the path
parameter id. Each edge thus carries not only an operation pair,
but also the specific source field, target parameter, dependency
type, and evidence used to infer it. A candidate dependency is
retained only when it can support an executable request chain.
Key Idea 2: Generate coverage-aware workflows by graph
traversal, not by LLM sequence synthesis. After dependency
validation, APIPILOT organizes verified dependencies into an
Operation Dependency Graph (ODG) and derives executable
workflows through bounded top-k graph traversal.
It can also avoid unnecessary workflows that start with
POST /projects when GET /projects already provides valid
project identifiers. The workflow construction rather than API
execution is deterministic. Given the same validated graph,
ranking function, depth bound, top-k value, random seed, and
initial service state, APIPILOT produces the same workflow
set. However, the actual API responses may still vary if the
black-box service state changes outside APIPILOT’s control.
Key Idea 3: Refine values and dependencies from runtime
responses. During execution, APIPILOT records response
values in a contextual resource pool and updates this pool
using runtime feedback. Successful responses add validated
resources, such as project ids and commit shas, to a whitelist
for later reuse. Repeated failures add invalid values or mappings
to a blacklist. For example, if a workflow repeatedly produces
404 responses when a value extracted from one field is injected
into an unrelated parameter, APIPILOT can suppress that value
source or revise the corresponding dependency edge.
APIPILOT refines test generation through a layered feedback
process, instead of delegating all response analysis to LLM.
First, deterministic OpenAPI validation checks schema-level
properties, e.g., required fields, primitive types, formats, enums,
ranges, documented status codes, and response schemas.
Second, execution evidence from status codes, response bodies,
Fig. 2: APIPilot Architecture
extracted resources, and repeated successes or failures is
used to update whitelists, blacklists, parameter constraints,
and dependency-edge statuses. Third, LLM is invoked only
for under-specified semantic constraints or ambiguous root-
cause hypotheses that cannot be directly resolved from the
specification. Its output is treated as refinement guidance, not as
an oracle, and is applied only when validated by later execution.
III. APIPILOT WORKFLOW
Fig. 2 displays APIPILOT’s workflow. The design prinple
is to validate inferred dependencies: it first proposes producer-
consumer dependencies from the specification, validates them
through concrete executions, constructs coverage-aware work-
flows from the validated dependencies, and refines input
generation and dependency mappings via runtime responses.
We use the GitLab Commit API in Fig. 1 as a running
example. To test GET /projects/{id}/repository/commits/
{sha}, a tool must obtain a valid project id and a commit sha.
One feasible workflow is as the one in the motivating example.
Here, GET /projects produces a project id; the commit-
listing operation consumes this id and produces commit objects
containing sha; the final operation consumes both values to
retrieve a specific commit. APIPILOT is designed to discover,
validate, and exploit such workflows without blindly trusting
either heuristic matches or LLM-inferred dependencies.
A. Overview
Algorithm 1 summarizes the end-to-end procedure of APIP-
ILOT. Details on each component are given later.
1) Candidate dependency inference: APIPILOT parses the
OpenAPI specification to extract operations, path/query/body
parameters, request schemas, response schemas, status codes,
and textual descriptions. It then constructs candidate producer–
consumer dependencies using two complementary sources of
evidence. Structural heuristics capture common REST patterns,
such as identifier propagation, shared path templates, resource
hierarchies, lifecycle patterns, and hypermedia links. LLM-
based semantic reasoning is used to analyze cases that are
difficult to resolve from syntax alone, such as when parameter
names and response fields are semantically related but not
3

---

## Trang 4

Algorithm 1 APIPILOT Overview
1: Input: Specification S, testing budget B, depth limit dmax, top-k
2: Output: Executed tests, validated dependencies, detected failures
3: Parse S to obtain operations, parameters, schemas, and responses
4: Infer candidate dependencies with structural heuristics and LLM reasoning
5: Initialize the Contextual Resource Pool and per-field test configurations
6: for each testing iteration within budget B do
7: Validate candidate dependencies through concrete executions
8: Update the ODG with validated, rejected, and refined dependencies
9: Construct top-k workflows from the validated ODG using bounded
traversal
10: for each workflow do
11: Generate request inputs using schema rules, mutation, and resource-
pool values
12: Execute the request sequence, record status codes and responses
13: Extract reusable resource values into the Contextual Resource Pool
14: Refine value pools, parameter constraints, and dependency mappings
from responses
15: end for
16: end for
17: return executed tests, refined ODG, and detected failures
lexically identical. For example, in the GitLab API, structural
analysis can identify that the response field id from GET
/projects is a plausible source for the path parameter id in
GET /projects/{id}/repository/commits. Similarly, seman-
tic reasoning can help identify that the sha field returned by the
commit-listing operation is the appropriate value for the sha pa-
rameter in GET /projects/{id}/repository/commits/{sha}.
2) Execution validation: Candidate dependencies are
not immediately used as final test logic. Instead, APIPI-
LOT validates them by executing concrete API calls and
checking whether the produced values can support the con-
sumer operation. In our example, APIPILOT executes GET
/projects, extracts a concrete project id, injects it into GET
/projects/{id}/repository/commits, and observes whether
the operation can execute under the generated context. If
successful, the dependency from project id to the path
parameter id is promoted from a candidate dependency to
a validated dependency. In contrast, a spurious mapping such
as using commit short_id as the id_after parameter of GET
/projects is not promoted unless execution supports it.
3) Coverage-aware workflow construction: After val-
idation, APIPILOT organizes the validated dependencies
into an ODG. Each node is an API operation, and each
edge records a validated producer–consumer relationship
between a response field and a target parameter. APIPI-
LOT then constructs executable workflows by traversing this
graph backward from each target operation and retaining
the top-k shortest and most feasible workflows under a
depth bound. This separates dependency inference from se-
quence generation: LLMs help propose candidate dependencies,
but workflows are generated systematically from validated
graph evidence. In our example, the workflow targeting GET
/projects/{id}/repository/commits/{sha} is derived by
resolving its required inputs. The sha parameter can be sup-
plied by GET /projects/{id}/repository/commits, whose
id parameter can in turn be supplied by GET /projects. Thus,
APIPILOT constructs the workflow as in the motivation section.
If GET /projects already provides valid project IDs, it does not
need to force an unnecessary prefix such as POST /projects.
4) Response-driven refinement: During execution, APIP-
ILOT records responses and uses them to refine both value
generation and dependency mappings. Successful responses
contribute reusable values, such as project ids and commit
shas, to a contextual resource pool. Repeated failures are used
to blacklist invalid values, deprioritize unreliable sources, or
prune faulty dependency edges. For example, a 404 response
from GET /projects/{id}/repository/commits/{sha} may
indicate that the project id is invalid, the commit sha does not
belong to that project, or the dependency mapping injected a
value from the wrong response field. APIPILOT distinguishes
these cases using the request, response, specification constraints,
and dependency provenance, and updates subsequent tests.
B. Dependency Representation
The ODG is not intended to introduce a new graph abstrac-
tion; rather, it is the internal representation used by APIPILOT
to store dependency evidence. Let O be the set of operations
extracted from the OpenAPI specification. Each operation
o ∈ O has input parameters Po and response fields Ro. A
dependency edge is represented as:
e = ⟨os, ot, r, p, type, evidence, status⟩,
where os is the source operation, ot is the target operation,
r ∈ Ros is the producer response field, p ∈ Pot is the consumer
parameter, type records the dependency category, evidence
records how the dependency was inferred, and status records
whether the edge is candidate, validated, rejected, or refined.
This representation is more precise than a plain operation-
level edge. For example, the edge
⟨ GET /projects, GET /projects/{id}/repository/commits,
id, id, identifier, heuristic+execution, validated ⟩
states that the response field id produced by GET /projects
supplies the path parameter id of the commit-listing operation.
It does not claim that every value produced by GET /projects
can be used by the target operation.
A candidate dependency is created only when the producer
field and consumer parameter are compatible with evidence:
cand(e) ⇐⇒ compatible(r, p) ∧ evidence(os, ot, r, p).
Here, compatible(r, p) checks schema compatibility (type, for-
mat, enum, path context, and identifier structure). The predicate
evidence(os, ot, r, p) captures structural, semantic, lifecycle,
hypermedia, or LLM-based evidence showing that r supplies p.
A candidate dependency becomes validated only after
execution provides evidence that a value produced by os can
support the execution of ot, that is, valid(e) ⇐⇒
∃v ∈ V al(os, r) : Exec(ot[p ← v]) ∈ Success ∪ Progress.
V al(os, r) denotes values extracted from field r in responses of
os. Success usually corresponds to documented 2xx responses.
Progress captures cases where the injected value moves the
request beyond a missing-resource or missing-parameter failure,
even if another independent constraint still causes the request
4

---

## Trang 5

to fail. Thus, validation provides evidence that a dependency
is executable in the current testing context; it is not a proof of
full business-level correctness.
We further distinguish validated dependencies as "required"
or "optional". A validated dependency is required if the
target parameter p is required by the OpenAPI specification
or if repeated executions show that omitting or replacing p
prevents progress. It is optional if the produced value can
improve realism or coverage but the target operation can still
execute through another value source or without that parameter.
Lifecycle evidence is never treated as required by itself; it
only prioritizes candidate orderings until a concrete producer-
consumer mapping is validated by execution.
We consider four dependency types. An identifier dependency
connects a created resource ID to a required input ID. A schema
dependency connects a response attribute to a compatible input
field. A lifecycle dependency captures REST ordering evidence,
e.g., POST before GET, PUT, or DELETE on the same resource; it
is treated as candidate evidence rather than sufficient proof of
a valid dependency. A hypermedia dependency is derived from
explicit links in responses when available.
C. Candidate Dependency Inference
APIPILOT infers candidate dependencies using structural and
semantic evidence. The structural phase applies deterministic
rules over paths, methods, parameters, and schemas. It matches
response fields to target parameters using exact and normalized
names, such as id, project_id, and projectId; checks type
compatibility between producer fields and consumer parameters;
identifies hierarchical path relationships, such as /projects
and /projects/{id}/repository/commits; and records REST
lifecycle patterns and hypermedia links when present. To avoid
excessive dependencies, generic fields such as name, text,
description, etc. are not retained unless supported by stronger
evidence, e.g., type compatibility, schema, or execution.
The semantic phase targets dependencies that structural rules
may miss. APIPILOT first uses an embedding model to retrieve
semantically similar parameter–field pairs from the specifi-
cation. The LLM then examines the operation descriptions,
parameter descriptions, schema context, and candidate pair
to decide whether the pair plausibly represents a producer–
consumer relationship. The LLM output is constrained to a
structured format that identifies the source operation, target
operation, source field, target parameter, dependency type, and
explanation (the prompt templates provided in the replication
package [19]). Importantly, this output only creates a candidate
edge; it does not by itself validate the dependency.
D. Execution Validation and Resource Pool
The Contextual Resource Pool stores values extracted from
successful API responses. Each stored value is associated with
its source operation, response field, schema context, observed
status code, and dependency provenance. During execution,
dependency-based generators retrieve values from this pool
and inject them into parameters of downstream operations.
To validate a candidate edge ⟨os, ot, r, p, type, evidence,
candidate⟩, APIPILOT executes the source operation os, ex-
tracts concrete values from field r, and uses them to instantiate
parameter p of the target operation ot. If the operation succeeds
under schema-valid inputs, or if the injected value enables
progress beyond a previous missing-resource/parameter failure,
the edge is marked as validated. If the same mapping repeatedly
causes failures, the edge is rejected or deprioritized.
A successful 2xx response is treated as evidence that the
dependency is executable in the current testing context, not
as proof of full business-level correctness. Conversely, a 4xx
response does not automatically invalidate an edge: it may
result from an unrelated missing parameter, an invalid optional
field, authorization, or an inconsistent resource state. Therefore,
APIPILOT records the response together with the request and
dependency provenance for later refinement.
E. Executable Workflow Graph (EWG) Construction
Once candidate dependencies are validated, APIPILOT
constructs workflows from the validated ODG. For each target
operation, it performs a bounded backward traversal to resolve
required inputs. Candidate predecessor operations are ranked
by dependency status, dependency type, source reliability, path
specificity, and workflow length. The traversal avoids cycles
and retains only the top-k workflows per target operation. We
define the ranking of a workflow W lexicographically as:
rank(W)=⟨ unresolved(W), |W|, -validated(W), failed(W) ⟩.
Here, unresolved(W) is the number of required inputs that
remain unresolved, |W| is the workflow length, validated(W)
is the number of validated dependency edges used in the
workflow, and failed(W) is the number of edges or values pre-
viously associated with failures. APIPILOT prefers workflows
with fewer unresolved inputs, shorter length, more validated
dependencies, and fewer failure-prone mappings. This ranking
avoids introducing additional weighting parameters and makes
the top-k selection deterministic.
Here, “deterministic” refers to workflow construction rather
than API execution. Given the same validated graph, ranking
function, depth bound, top-k value, random seed, and initial
service state, APIPILOT produces the same workflow set.
However, the actual API responses may still vary if the black-
box service state changes outside its control. If several validated
sources are available, APIPILOT ranks them and retains the
top-k shortest workflows that cover the target operation.
F. Test Data Generation
For each operation in a workflow, APIPILOT generates
request inputs from a per-field test configuration. This configu-
ration is derived from the OpenAPI specification and records the
generation strategy for each parameter or request body field.
Schema-level constraints, such as required fields, primitive
types, formats, enums, array bounds, and numeric ranges,
are handled deterministically. For fields with well-defined
constraints, APIPILOT uses rule-based, boundary, or mutation-
based generators. For fields that depend on prior responses,
it uses the Dependency Generator to retrieve values from the
5

---

## Trang 6

Contextual Resource Pool. For under-specified fields that cannot
be instantiated from schema rules or resource values, APIPILOT
may use an LLM value generator, but these generated values are
treated as candidates and refined through execution feedback.
The generator does not enumerate all possible values, which
would be infinite. Instead, it samples a finite set of field-
presence combinations and value strategies under a testing
budget. For example, it can generate required-only requests,
required-plus-one-optional requests, all-field requests, boundary
cases, and intentionally invalid variants. A request is expected
to succeed when required fields are present, schema-level
constraints are satisfied, and dependency-sourced values are
drawn from validated resource pools. A request is expected
to fail when APIPILOT intentionally removes required fields,
violates schema constraints, mutates values outside allowed
domains, or uses blacklisted resource values.
In the GitLab workflow, APIPILOT uses the resource pool to
fill the path parameter id with a validated project identifier and
sha with a validated commit hash. Optional query parameters
are then varied according to their schema constraints and
mutation budget. This allows APIPILOT to exercise both
nominal scenarios and error-handling behavior without relying
on an LLM to synthesize entire requests from scratch.
G. Response-driven Refinement
After each request, we analyze the response and updates
its testing state. From Key Idea 3, response-driven refinement
follows a three-layer design. First, deterministic OpenAPI
validation checks schema-level properties, including required
fields, primitive types, formats, enums, ranges, documented
status codes, and response schemas. Second, execution evi-
dence from status codes, response bodies, extracted resources,
and repeated successes or failures is used to update resource
whitelists, blacklists, parameter constraints, and dependency-
edge statuses. Third, LLM reasoning is invoked only for
under-specified semantic constraints or ambiguous root-cause
hypotheses that are not directly recoverable from the schema.
LLM output is treated only as a candidate explanation.
• Schema violation: the request violates a documented type,
format, enum, range, or required-field constraint.
• Invalid resource value: a dependency-sourced value, e.g.,
a project id or commit sha, is rejected by the operation.
• Faulty dependency mapping: the source field is incom-
patible with the target parameter, even if their names or
descriptions appear similar.
• Missing or inconsistent context: the target operation
requires a resource state not established by the workflow.
• Specification–execution mismatch: the observed status
code or response is inconsistent with the specification.
The resulting feedback is used to update both data generation
and the ODG. Successful values are added to whitelists and
prioritized in later requests. Values repeatedly associated with
failures are blacklisted or deprioritized. Parameter generators
are tightened or relaxed based on observed constraints. Candi-
date edges that repeatedly produce invalid requests are pruned,
while new producer–consumer relationships discovered from
response bodies can be added as candidates for validation.
In the GitLab example, suppose GET /projects/{id}/
repository/commits/{sha} returns 404. APIPILOT does not
immediately treat the request as a generic invalid input. If
the project id was previously validated but sha came from a
different project, the refinement module attributes the failure
to an inconsistent resource pairing and records that sha values
must be reused with the project id from which they were
obtained. If the sha came from an unrelated response field, the
corresponding dependency edge is deprioritized or rejected. If
the response reveals a new reusable identifier or constraint, the
resource pool and test configuration are updated for later.
IV. EMPIRICAL EVALUATION
We conduct experiments to answer the following questions:
1) RQ1 (Effectiveness and Efficiency). How effective and
efficient is APIPILOT in comparison with the baselines?
2) RQ2 (Workflow Exploration). How effectively does APIP-
ILOT generate and execute API request sequences to explore
API workflows compared to the baselines?
3) RQ3 (Error Detection). How effective is APIPILOT in
generating tests to detect API faults?
4) RQ4 (Token and Cost Efficiency). How does APIPILOT
achieve a balance between token efficiency and effectiveness?
Experiment Setup: APIPILOT runs in fully automated mode
without any user-supplied configuration overrides, ensuring
a fair comparison with the fully automated baselines. All
experiments are conducted on two machines, each equipped
with an AMD Ryzen 7 3700X processor (3.6 GHz, 8 cores,
16 logical processors), 16 GB of RAM, and a GPU. To
ensure consistent testing conditions, services are restarted
and their databases restored at the beginning of each session,
preventing state carryover across runs. All services run under
default configurations and database settings. To avoid resource
interference, each service and testing tool is allocated dedicated
resources and executed sequentially.
Baselines: We compare APIPILOT against 4 state-of-the-art
REST API testing tools: AutoRestTest [13], RESTifAI [14],
KAT [15], and DeepREST [17]. While DeepREST is a state-
of-the-art non-LLM approach, the others are LLM-based
approaches to REST API testing that collectively cover the pri-
mary paradigms: KAT uses GPT-based prompting to construct
dependency graphs and generate test scripts; AutoRestTest
combines LLMs with a semantic property dependency graph
and multi-agent reinforcement learning; and RESTifAI employs
LLMs to generate reusable, CI/CD-ready test workflows with
error-driven retry. Moreover, their datasets are publicly available
to enable a rigorous and reproducible comparison. To ensure
a fair comparison, all tools are configured to use the same
underlying LLM, OpenAI GPT-4.1-mini, with temperature set
to 0 to minimize hallucinations and ensure deterministic output.
Each experiment is repeated five times, and we report the
average results to mitigate potential randomness.
6

---

## Trang 7

Datasets: We evaluate APIPILOT on a diverse benchmark of
16 real-world RESTful API services. The core dataset is drawn
from established benchmarks used in prior work, including
AutoRestTest, KAT and RESTifAI. We use these services
because they already subsume the baselines’ benchmarks, al-
lowing direct and fair comparison under identical experimental
conditions used in these studies. To assess structural code
coverage, we augment the benchmark with two open-source
applications, jhipster-app [20] and petclinic-rest [21], for
white-box coverage via JaCoCo [22], which was reported only
for the locally instrumentable open-source services.
Evaluation Metrics: We use metrics in three dimensions:
Operation Coverage (OC) measures the percentage of API
operations successfully invoked, i.e., those yielding at least
one 2xx response, relative to the total number of operations
defined in the specification. It serves as the primary black-box
indicator of a tool’s ability to construct valid request sequences.
To evaluate response diversity beyond successful invocations,
we measure 2xx Coverage and 4xx Coverage. Following the
evaluation criteria in KAT [15], 2xx Coverage captures the
proportion of unique documented 2xx status codes triggered
by the test suite, reflecting the breadth of happy-path scenario
coverage. 4xx Coverage measures the proportion of documented
4xx codes triggered, assessing the ability to exercise client-side
error handling, e.g., invalid inputs and constraint violations.
For white-box evaluation on our open-source services, we
collect Line Coverage (LC), Branch Coverage (BC), and
Method Coverage (MC) using JaCoCo, with all coverage
metrics expressed as percentages. To measure test generation
efficiency, we define the Test Efficiency (Eff ) metric as:
Eff = #TC (OC/100 × #Ops)
where #TC is the total number of generated test cases, OC
is the achieved operation coverage percentage, and #Ops is
the total number of operations in a service. A lower Eff value
indicates a more compact and less redundant test suite.
To assess fault detection capability, we monitor 5xx error
responses, specification–execution mismatches, and undoc-
umented status codes. Unlike 2xx and 4xx codes, which
reflect expected API behaviors, 5xx errors indicate unhandled
server-side crashes or critical logical flaws. normalized failure
key. This key combines the API operation, HTTP method,
status code, normalized error response, and response structure.
Normalization removes volatile values such as identifiers,
timestamps, random strings, etc. Such mismatches capture
discrepancies between the status codes listed in the specification
and those observed at runtime, reflecting either execution
failures or outdated specifications. Undocumented status codes
are those from execution but not in the specification.
A. Effectiveness and Efficiency (RQ1)
Operation Coverage. As seen in Table I, APIPILOT achieves
the highest average operation coverage at 92.3%, significantly
outperforming AutoRestTest (70.4%), RESTifAI (79.0%), KAT
(68.1%), and DeepREST (60.4%). At the service level, APIP-
ILOT reaches near-full coverage on Genome Nexus, Language-
tool, Restcountries, FDIC, and multiple GitLab services such as
Branch and Issues. In more complex, interdependent APIs such
as GitLab Groups and GitLab Issues, APIPILOT substantially
outperforms all competing tools, demonstrating its ability to
handle diverse and deeply nested operation dependencies.
A closer look reveals that APIPILOT achieves high op-
eration coverage through its ability to identify flexible ex-
ecution paths via the ODG and the Executable Workflow
Graph. Unlike approaches that rely on rigid, linearly or-
dered dependency chains, APIPILOT systematically discovers
alternative paths to reach target operations. For example,
RESTifAI relies on strict dependency chains such as POST
/projects → POST /projects/{id}/repository/commits
→ GET /projects/{id}/repository/commits/{sha}, where
a failure at any step renders the target endpoint unreachable.
AutoRestTest similarly struggles with such stateful scenarios,
often incurring high test case counts or failing to construct
valid parameter combinations for deeply nested endpoints. In
contrast, APIPILOT discovers alternative paths, such as GET-
based sequences that bypass resource creation prerequisites,
enabling robust and accessible coverage for several operations.
Among the baselines, RESTifAI achieves a competitive aver-
age operation coverage of 79.0% but has unstable performance,
with notably low coverage on several GitLab services (e.g.,
29.3% for GitLab Commit and 45.2% for GitLab Issues). This
instability stems from its heavy reliance on LLM-generated
sequences without any verification, making it sensitive to hal-
lucinated dependencies. AutoRestTest, while more consistent,
generally achieves lower coverage than APIPILOT, particularly
on large-scale or complex APIs. KAT, despite occasionally
performing well on individual services, records the lowest
average operation coverage overall (68.1%), struggling most
on APIs with complex multi-operation dependencies. Finally,
the non-LLM baseline DeepREST lag behind other approaches.
Status Code Coverage. For successful responses, APIPILOT
leads with an average 2xx coverage of 92.3%, reflecting
effective exploration of valid API behaviors and happy-path
scenarios. It also achieves competitive 4xx coverage at 67.8%,
demonstrating its ability to trigger client-side error conditions
essential for robustness testing. The combination of high 2xx
and 4xx coverage indicates that APIPILOT exercises both the
nominal and error-handling behavior of each API, rather than
focusing exclusively on one code.
Source Code Coverage. A key observation from Table II
is that higher operation coverage does not always translate
to higher code coverage. AutoRestTest slightly surpasses
APIPILOT in operation coverage on certain services, yet yields
consistently lower branch, line, and method coverage. This
discrepancy stems from its fuzzing strategy, which generates
large numbers of semi-random inputs that predominantly trigger
4xx responses without penetrating deeper execution paths.
APIPILOT achieves the highest average method coverage
at 58.6%, outperforming DeepREST (42.7%), AutoRestTest
(56.3%), KAT (53.2%), and RESTifAI (52.2%). It also leads in
7

---

## Trang 8

TABLE I: Operation coverage (2xx) and efficiency comparison. 2xx/4xx: status code coverage(%); Eff: test generation efficiency.
GN: Genome Nexus, LT: Languagetool, RC: Restcountries, JA: jhipster-app, PR: petclinic-rest.(RQ1)
Service #Ops LOC DeepREST AutoRestTest RESTifAI KAT APIPILOT
#TC 2xx 4xx Eff. #TC 2xx 4xx Eff. #TC 2xx 4xx Eff. #TC 2xx 4xx Eff. #TC 2xx 4xx Eff.
GN 23 20k 2,554 82.6 4.3 111.0 4,000 100 100 173.9 211 64.3 12.6 14.3 287 87.0 62.6 14.3 2,374 100 100 103.2
LT 2 241k 200 0.0 0.0 100.0 100,000 100 100 50000.0 33 100 100 16.5 9 100 100 4.5 218 100 100 109.0
RC 22 2.4k 3,912 86.4 90.9 177.8 150,000 100 100 6818.2 211 91.0 92.7 10.5 134 80.8 86.9 7.5 3,745 100 100 170.2
JA 38 6.3k 18,070 2.6 21.1 475.5 200,000 90.0 100 5848.0 379 80.0 100 12.5 530 61.6 86.8 22.7 5,550 89.5 100 163.3
PR 35 5.9k 12,570 34.3 41.9 359.1 200,000 69.7 66.8 8205.5 401 93.7 61.5 12.2 387 66.3 48.5 16.7 6,864 82.9 54.3 236.7
Canada.H. 4 – 800 100 75.0 200.0 13,000 100 100 3250.0 46 100 100 11.5 51 100 100 12.8 350 100 100 87.5
Bills API 21 – 264 38.1 41.2 12.6 8,000 77.2 80.9 493.8 200 76.0 57.4 12.5 199 76.2 78.7 12.5 2,620 85.7 64.3 145.6
GLCom 15 – 11,250 26.7 100 750.0 25,000 73.3 100 2273.6 81 29.3 30.7 18.4 444 16.5 100 179.4 1,878 73.3 100 170.9
GLGrps 17 – 14,450 76.5 94.1 850.0 30,000 70.6 100 2500.0 86 45.9 51.8 11.0 429 50.1 100 50.5 1,593 80.0 100 117.1
GLIss 27 – 36,450 77.8 96.3 1350.0 20,000 94.1 100 787.9 204 45.2 51.1 16.7 816 37.8 100 80.0 3,617 96.3 100 139.1
GLBr 9 – 4,050 66.7 66.7 450.0 10,000 100 100 1111.1 101 71.1 100 15.8 196 53.3 100 40.8 803 100 100 89.2
GLPro 31 – 14,450 70.6 100 466.1 30,000 91.0 100 1063.8 215 50.3 62.6 13.8 815 64.7 100 40.7 4,030 90.3 100 143.8
GLRepo 10 – 3,200 50.0 87.5 320.0 15,000 68.0 100 2205.9 92 66.0 93.3 13.9 230 37.2 100 61.8 1,056 80.0 100 132.0
FDIC 6 – 1,800 100 100 300.0 5,000 100 100 833.3 111 90.0 93.3 20.6 152 100 100 25.3 321 100 100 53.5
PetStore 19 – 2,450 85.7 13.3 128.9 100,000 87.4 73.8 6024.1 208 84.2 64.9 13.0 185 66.3 68.4 14.7 2,391 85.2 29.8 147.8
OhSome 134 – 5,539 67.9 18.7 41.3 2,518 37.2 22.4 50.6 2,245 95.4 49.5 17.5 2,355 79.6 27.0 22.1 4,141 98.1 29.3 31.5
Average 413 – 8,250.6 60.4 59.4 380.8 912,518 70.4 68.2 5323.4 4,824 79.0 69.2 14.6 7,219 68.1 65.5 36.5 41,551 92.3 67.8 129.8
TABLE II: Branch(BC)/line(LC)/method(MC) Coverage (RQ1).
Ser. DeepREST AutoRestTest RESTifAI KAT APIPilot
BC LC MC BC LC MC BC LC MC BC LC MC BC LC MC
GN 21.1 32.4 27.6 44.5 56.9 51.2 34.5 43.8 34.1 34.9 42.6 34.7 49.4 62.5 59.7
LT 0.1 2.9 4.3 4.5 21.4 15.1 1.7 22.6 13.9 4.2 20.0 16.2 5.4 30.3 16.9
RC 84.5 76.4 84.7 91.7 78.0 84.7 81.4 74.2 83.5 81.4 74.2 83.5 86.8 77.3 84.6
JA 29.3 42.5 45.0 54.5 74.8 74.6 47.5 72.2 71.1 46.4 70.5 73.4 55.2 77.3 75.7
PR 34.4 40.3 51.9 38.0 44.2 55.7 40.5 48.4 58.2 39.8 48.1 58.0 38.0 45.5 56.0
Avg. 33.9 38.9 42.7 46.6 55.1 56.3 41.1 52.2 52.2 41.3 51.1 53.2 47.0 58.6 58.6
average line coverage at 58.6%, compared to 55.1%, 51.1%, and
52.2% for the other tools respectively. For branch coverage, it
reaches 47.0% on average, exceeding DeepREST (33.9%), RES-
TifAI (41.1%) and KAT (41.3%), and AutoRestTest (46.6%).
These gains are largely attributable to two complementary
mechanisms. First, APIPILOT employs a systematic, algorithm-
driven data generation strategy (Algorithm 1, line 11) that
explores both required and optional parameter combinations,
including edge cases and incomplete inputs. For instance,
GET /projects in the GitLab Commit API supports optional
parameters such as id_after for pagination, i.e. cases that
LLM-based approaches like RESTifAI and KAT frequently
overlook, limiting their input diversity and code coverage.
Second, APIPILOT’s response-driven refinement continuously
refines input constraints based on observed runtime failures.
For example, although min_access_level in GET /projects
accepts values in {0, 10, 20, 30, 40, 50}, values such as 0
may still produce invalid responses; APIPILOT detects and
suppresses such patterns over successive iterations. Similarly,
erroneous LLM-inferred dependencies such as misusing id
from GET /projects as namespace_id in POST /projects, are
identified and corrected, preventing repeated 404 failures.
Test Generation Efficiency. Test generation efficiency is
measured as the number of test cases required per successfully
covered operation. As shown in Table I, APIPILOT requires
129.8 test cases per covered operation on average, higher
than RESTifAI (14.6) and KAT (36.5), but significantly lower
than DeepREST(380.8), AutoRestTest (5323.4). RESTifAI and
KAT achieve lower Eff values primarily due to conservative
exploration strategies that rely on LLM-guided generation
or localized mutations, producing inputs close to previously
observed patterns. While this reduces test suite size, it also
limits coverage of complex or less obvious behaviors, as
reflected in KAT’s near-zero 5xx error count and its operation
coverage 23.3 percentage points below APIPILOT, despite
comparable token cost per test case (160.8 vs. 154.7). RESTifAI
similarly generates fewer test cases but consumes approximately
19,602.9 tokens per test case, roughly 128 times more than
APIPILOT making it the least token-efficient approach by a
wide margin. In both cases, the apparent efficiency of these
tools comes at the cost of substantially reduced coverage.
B. Workflow Exploration (RQ2)
Table III reports the number of successfully executed and
total generated workflow sequences for each tool, along with
their execution success rates. APIPILOT generates substantially
more execution sequences (875 in total) than RESTifAI (413),
reflecting its ability to construct multi-step workflows that
capture dependencies across operations rather than mapping
each test to a single endpoint. Despite this broader explo-
ration, APIPILOT maintains a high execution success rate of
88.1%, outperforming RESTifAI (83.1%), and KAT (86.6%).
DeepREST is excluded from this comparison because it tests
operations independently rather than constructing multi-step
dependency workflows. This indicates that the additional
sequences generated by APIPILOT are not speculative, but they
are semantically validated and consistent with API constraints.
The advantage is most pronounced on complex, state-
dependent services. In GitLab Projects, APIPILOT successfully
8

---

## Trang 9

TABLE III: Workflow Execution (RQ2). Total/Succ/Rate: the
total and successful numbers, and success rate.
Service RESTifAI KAT APIPILOT
Succ. Total Rate Succ. Total Rate Succ. Total Rate
GN 22 23 95.7 28 31 90.3 52 71 73.2
LT 2 2 100 2 2 100 2 2 100
RC 20 22 90.9 22 22 100 22 22 100
JA 32 38 84.2 45 56 80.4 103 119 86.6
PR 31 35 88.6 34 49 69.4 43 54 79.6
Canada.H. 4 4 100 4 4 100 12 12 100
Bills API 18 21 85.7 24 30 80.0 43 48 89.6
GLCom 4 15 26.7 26 28 92.9 30 41 73.2
GLGrps 8 17 47.1 30 32 93.8 42 47 89.4
GLIss. 13 27 48.2 48 48 100 90 94 95.7
GLBr. 9 9 100 16 16 100 23 23 100
GLPro. 17 31 54.8 48 59 81.4 112 124 90.3
GLRepo 7 10 70.0 10 18 55.6 15 24 62.5
FDIC 6 6 100 6 6 100 6 6 100
PetStore 16 19 84.2 20 24 83.3 43 54 79.6
OhSome 134 134 100 121 134 90.3 133 134 99.3
Total 343 413 83.1 484 559 86.6 771 875 88.1
executes 112 workflow sequences compared to only 17 by
RESTifAI, and in GitLab Issues and jhipster-app, APIPILOT’s
test suites are 3X-4X larger while maintaining comparable or
higher success rates. RESTifAI, by contrast, constructs its test
suite in direct correspondence with the number of API opera-
tions, limiting it to validating individual endpoints or simple
transitions rather than exploring multi-step dependency chains.
As an example, in the GitLab Commit service, where
RESTifAI achieves only 29.3% operation coverage, consider
testing GET /projects/{id}/repository/commits/{sha}
/discussions. RESTifAI generates a single path: POST
/projects → POST /projects/id/repository/commits →
GET /projects/id/repository/commits/sha/discussions.
This sequence is infeasible in practice: no endpoint
supports creating discussions for a commit in this manner.
Thus, the path fails and the target operation cannot be
tested. APIPILOT infers a valid alternative: GET /projects
→ GET /projects/{id}/repository/commits → GET
/projects/{id}/repo-sitory/commits/{sha}/discussions.
This GET-based sequence successfully retrieves existing
discussions, allowing the target endpoint to be exercised. More
broadly, since RESTifAI generates only a single execution
path per operation, any path failure renders that operation
untestable. APIPILOT mitigates this by retaining the top-k
valid workflows per operation, ensuring that intermediate
failures do not block coverage of downstream operations.
C. Error Detection (RQ3)
Table IV reports 5xx errors and undocumented status codes
detected by each tool across all 16 services.
5xx Errors. APIPILOT detects 197 unique 5xx errors, outper-
forming DeepREST (45), AutoRestTest (178), RESTifAI (151),
and KAT (8). This advantage is mainly due to APIPILOT’s
ability to expose unhandled faults in the OhSome service. On
the other services, APIPILOT still detects more 5xx errors than
TABLE IV: Error detection (5xx, Undocumented) (RQ3).
Service DeepREST AutoRestTest RESTifAI KAT APIPilot 5xx Undoc 5xx Undoc 5xx Undoc 5xx Undoc 5xx Undoc
GN 0 15 0 34 0 32 0 19 0 16
LT 0 0 1 2 0 2 0 1 0 2
RC 1 1 1 61 0 14 0 24 0 19
JA 3 45 13 178 10 52 3 61 25 58
PR 32 21 35 23 29 19 5 14 29 4
Canada. 0 1 0 8 0 2 0 2 0 2
Bills API 0 0 1 32 1 0 0 2 0 3
GLCom. 1 1 15 3 0 6 0 17 1 38
GLGrps. 1 1 17 2 2 10 0 24 6 18
GLIss. 5 10 27 5 2 20 0 44 4 27
GLBr. 0 16 9 28 0 12 0 12 1 24
GLPro. 0 5 31 5 2 19 0 48 7 35
GLRepo 0 10 10 24 0 10 0 11 1 23
FDIC 0 6 6 12 3 0 0 0 1 1
PetStore 2 2 11 39 6 0 0 8 12 1
OhSome 0 0 1 16 96 0 0 0 110 0
Total 45 134 178 472 151 198 8 287 197 271
DeepREST, RESTifAI, and KAT, but fewer than AutoRestTest.
This is expected as APIPILOT prioritizes dependency-valid
workflows and avoids repeatedly exploring invalid or blacklisted
values, whereas AutoRestTest’s aggressive mutation strategy
generates a large volume of inputs that can reveal more raw
5xx errors. However, on OhSome, AutoRestTest requires sub-
stantially more time to fuzz effective inputs and detects fewer
5xx errors before timeout. Overall, APIPILOT’s strength lies
in achieving higher operation and workflow coverage through
deeper dependency-valid sequences, rather than maximizing
raw 5xx exploration. We plan to improve its 5xx detection by
adding more targeted exploration heuristics.
Undocumented Status Codes. APIPILOT detects 271 un-
documented responses, fewer than AutoRestTest (472) and
slightly below KAT (287), while remaining higher than
RESTifAI (198). The reduction relative to AutoRestTest is
consistent with APIPILOT’s ability to suppress previously
failing inputs via the Contextual Resource Pool and refine
parameter constraints through its feedback mechanism, reducing
the generation of requests that trigger specification-undefined
behavior. RESTifAI’s lower count reflects its more conservative
operation-level generation, which explores a narrower range
of input combinations.
The pattern is consistent across complex APIs. On GitLab
services and petclinic-rest, APIPILOT maintains moderate 5xx
detection while keeping undocumented responses low, suggest-
ing that its workflow-driven exploration reaches meaningful
fault-triggering paths without excessive specification deviation.
Overall, APIPILOT achieves a better balance between fault
detection and specification adherence than all three baselines.
D. Token and Cost Efficiency (RQ4)
Table V reports input tokens, output tokens, and tokens per
test case (Tt) for each tool across all 16 services. DeepREST
is a non-LLM approach, thus, does not have LLM costs.
Token Consumption. AutoRestTest achieves the lowest token
consumption per test case (3), owing to its minimal reliance
9

---

## Trang 10

TABLE V: Cost–Efficiency Based on Token Usage (RQ4)
Service AutoRestTest RestifAI KAT APIPILOT
Tin Tout Tt Tin Tout Tt Tin Tout Tt Tin Tout Tt
Genome. 59 9 17 6055 36 28,864 57 54 387 414 230 271
Lang. 6 2 0 175 4 5409 4 4 877 17 13 139
Rest. 44 5 0 1858 27 8,934 4 27 226 92 88 48
jhipster. 81 20 1 1,729 59 4,718 85 70 292 361 341 127
petclinic. 150 13 1 4,048 52 10,226 65 30 245 412 372 114
Canada. 16 1 1 1,773 7 38,693 9 3 223 17 12 84
Bills 51 8 7 3,851 39 19,453 28 10 192 122 76 75
GLCom. 63 19 3 1,980 94 25,607 32 11 97 117 70 100
GLGrps 64 16 3 1,393 36 16,616 49 17 153 126 101 143
GLIss. 101 32 7 5,912 118 29,560 93 30 151 330 237 157
GLBr. 36 11 5 1,545 47 15,760 22 8 152 85 64 185
GLPro. 106 34 5 5,747 183 27,579 94 31 154 391 269 164
GLRepo 39 13 3 1,633 64 18,445 29 10 172 226 52 263
FDIC 24 9 6 5,007 16 45,248 23 6 194 60 26 268
PetStore 42 10 1 607 31 3,066 13 5 95 199 195 165
OhSome 1,133 314 575 50,148 291 22,468 178 61 102 70 62 317
Total 2,013 514 3 93,461 1,104 19,603 785 376 161 3,664 2,764 155
Tin: Input tokens (thousands), Tout: Output tokens (thousands), Tt: Tokens
per test case.
on LLMs as it generates test cases at scale through mutation
and evolutionary search rather than LLM prompting. At the
opposite end, RESTifAI consumes 19,603 tokens per test case,
reflecting its heavy dependence on LLM-based generation for
every request sequence. APIPILOT requires 155 tokens per
test case, significantly below RESTifAI and comparable to
KAT (161), while generating substantially more tests than both,
41,551 versus 7,219 for KAT and 4,824 for RESTifAI.
Monetary Cost. KAT incurs the lowest total cost ($0.54),
followed by AutoRestTest ($1.11) and APIPILOT ($3.12), while
RESTifAI is much more expensive ($38.05) ($0.4 per 1M input
tokens, $0.1 if cached; $1.6 per 1M output tokens). APIPILOT’s
higher absolute cost relative to KAT and AutoRestTest is
directly attributable to its broader test suite. It generates roughly
6X more test cases than KAT as it utilizes LLM more.
Cost-Effectiveness. Despite its higher absolute cost, APIPI-
LOT achieves the best coverage outcomes across all dimensions.
It attains the highest average operation coverage (92.3%), the
best code coverage (47.0% BC, 58.6% LC, and 58.6% MC), and
the highest execution success rate (88.1%). KAT and RESTifAI,
while cheaper per test case, achieve 23.3 and 13.3 percentage
points lower operation coverage respectively, meaning their
apparent token efficiency comes at the cost of much reduced
effectiveness. AutoRestTest, despite low per-test-case token
cost, requires over 40X more test cases per percentage point
of operation coverage than APIPILOT (Eff =5323.4 vs. 129.8).
V. THREATS TO VALIDITY
Internal Validity. Results may be influenced by implemen-
tation differences across APIPILOT and the baselines. All
LLM-based tools use the same model with temperature 0,
but differences in prompts may affect outcomes. Dependency
validation and refinement also introduce additional heuristics.
Multiple runs and averaging reduce the risk, but residual non-
determinism in LLM outputs and API responses may remain.
External Validity. Our benchmark includes 16 real-world
APIs from diverse domains, but may not represent all API
styles, especially highly stateful, event-driven, or non-RESTful
services. Since APIPILOT and the baselines rely on OpenAPI
specifications, the results may not generalize to poorly docu-
mented or specification-inconsistent APIs.
Conclusion Validity. Baseline selection may affect the
observed gains. We compare our tool with recent LLM-based
and non-LLM REST API testing approaches closest to ours.
VI. RELATED WORK
The exist several surveys on RESTful API testing [9], [4],
[3], [23], [24], [25], [26]. Existing approaches can generally
be categorized into two directions: black-box testing [27], [28],
[11], [5], [29], [30], [31] and white-box testing [32], [33], [34],
[35], [36], [37], [38], [39]. Black-box approaches typically
rely on API specifications such as OpenAPI to derive request
structures and dependencies, whereas white-box techniques
analyze server-side code to guide test generation.
Operation dependencies. Modeling dependencies among
API operations is essential for generating meaningful request
sequences. Viglianisi et al. introduced the Operation Depen-
dency Graph to model data dependencies among operations
from OpenAPI specifications [27]. Liu et al. proposed the
RESTful-service Property Graph (RPG) to represent producer–
consumer relationships among operations and dynamically
refine dependencies using execution feedback [11]. RESTler [5]
infers dependencies using a grammar-based approach. Other
studies explored structural models such as linkage model
trees [40] and API forests [41]. We did not compare with
RESTler and EvoMaster as DeepREST is a more recent tool.
Several works investigate dependencies among parameters
within API operations. Martin-Lopez et al. proposed the Inter-
parameter Dependency Language (IDL) to specify parameter
constraints explicitly [10], which is used by RESTest to
support constraint-based testing [28]. Wu et al. extracted inter-
parameter constraints from API documentation using pattern-
based NLP [30]. While formalizing parameter dependencies,
these approaches often require manual annotations or predefined
patterns. Recent work explored learning-based approaches,
including reinforcement learning [42] and deep learning mod-
els [43]. In contrast, we leverage LLMs to automatically infer
such dependencies directly from OpenAPI specifications.
NLP in API testing. Classic NLP methods extract testing
knowledge from documentation. NLP2REST [44] augments
OpenAPI specifications with rules inferred from natural lan-
guage descriptions. Wanwarang et al. [45] and ARTE [46]
generate realistic inputs by querying knowledge bases using
semantic concepts extracted from parameter labels and API
structure. RESTInfer [47] infers parameter constraints from
API descriptions through a two-phase analysis.
LLM-based RESTful API Testing. Recent work leverages
LLMs to exploit semantic information in OpenAPI specifi-
cations. A first line enriches or infers specifications: REST-
SPECIT [48] infers OpenAPI specifications with minimal user
input, while RESTGPT [12] augments existing ones with
10

---

## Trang 11

machine-interpretable rules and example values. A second
line uses LLMs for test generation: KAT [15] constructs
an ODG and generates test scripts via GPT prompting;
AUTORESTTEST [13] combines LLMs with a semantic
dependency graph and multi-agent reinforcement learning;
LLAMARESTTEST [49] fine-tunes small language models using
server responses as feedback; and RESTIFAI [14] generates
reusable CI/CD-ready tests emphasising happy-path workflows.
Our work differs in that it treats LLM reasoning as a candidate
inference step, verifies inferred dependencies through concrete
executions, and generates test sequences deterministically over
the verified dependency graph.
VII. CONCLUSION
We presented APIPILOT, an execution-grounded framework
for REST API testing. APIPILOT treats inferred dependencies
as hypotheses, validates them through concrete API executions,
and constructs coverage-aware workflows from the validated
dependency graph rather than relying on LLM-generated
sequences. It further uses runtime responses to refine resource
pools, input constraints, and dependency mappings across
testing iterations. Our results show that grounding LLM-guided
dependency inference in execution feedback improves workflow
success, operation coverage, code coverage, and fault-revealing
capability over LLM-based REST API testing approaches.
VIII. DATA AVAILABILITY STATEMENT
Our data and code are publicly available at our website [19].
REFERENCES
[1] R. T. Fielding, “Architectural styles and the design of network-based
software architectures,” Ph.D. dissertation, University of California, Irvine,
2000.
[2] A. Neumann, N. Laranjeiro, and J. Bernardino, “An analysis of public
rest web service apis,” IEEE Transactions on Services Computing, vol. 14,
no. 4, pp. 957–970, 2018.
[3] A. Ehsan, M. A. M. Abuhaliqa, C. Catal, and D. Mishra, “RESTful API
testing methodologies: Rationale, challenges, and solution directions,”
Applied Sciences, vol. 12, no. 9, p. 4369, 2022.
[4] A. Golmohammadi, M. Zhang, and A. Arcuri, “Testing RESTful APIs: A
Survey,” ACM Transactions on Software Engineering and Methodology,
2022.
[5] V. Atlidakis, P. Godefroid, and M. Polishchuk, “Restler: stateful rest
api fuzzing,” in Proceedings of the 41st International Conference on
Software Engineering, ser. ICSE ’19. IEEE Press, 2019, p. 748–758.
[Online]. Available: https://doi.org/10.1109/ICSE.2019.00083
[6] A. Arcuri, “Evomaster: Evolutionary multi-context automated system test
generation,” in 2018 IEEE 11th International Conference on Software
Testing, Verification and Validation (ICST), 2018, pp. 394–397.
[7] P. Godefroid, M. Y. Levin, and D. Molnar, “Sage: whitebox fuzzing for
security testing,” Commun. ACM, vol. 55, no. 3, p. 40–44, Mar. 2012.
[Online]. Available: https://doi.org/10.1145/2093548.2093564
[8] M. Zhang and A. Arcuri, “Open problems in fuzzing RESTful APIs: A
comparison of tools,” ACM Transactions on Software Engineering and
Methodology (TOSEM), vol. 32, no. 6, pp. 1–40, 2023.
[9] M. Kim, Q. Xin, S. Sinha, and A. Orso, “Automated test generation for
rest apis: No time to rest yet,” in Proceedings of the 31st ACM SIGSOFT
International Symposium on Software Testing and Analysis, 2022, pp.
289–301.
[10] A. Martin-Lopez, “Automated analysis of inter-parameter dependencies
in web APIs,” in Proceedings of the ACM/IEEE 42nd International
Conference on Software Engineering: Companion Proceedings, 2020, pp.
140–142.
[11] Y. Liu, Y. Li, G. Deng, Y. Liu, R. Wan, R. Wu, D. Ji, S. Xu,
and M. Bao, “Morest: model-based restful api testing with execution
feedback,” in Proceedings of the 44th International Conference on
Software Engineering, 2022, pp. 1406–1417.
[12] M. Kim, T. Stennett, D. Shah, S. Sinha, and A. Orso, “Leveraging large
language models to improve rest api testing,” in Proceedings of the 2024
ACM/IEEE 44th International Conference on Software Engineering:
New Ideas and Emerging Results, ser. ICSE-NIER’24. New York, NY,
USA: Association for Computing Machinery, 2024, p. 37–41. [Online].
Available: https://doi.org/10.1145/3639476.3639769
[13] M. Kim, T. Stennett, S. Sinha, and A. Orso, “A multi-agent approach
for rest api testing with semantic graphs and llm-driven inputs,”
in Proceedings of the IEEE/ACM 47th International Conference on
Software Engineering, ser. ICSE ’25. IEEE Press, 2025, p. 1409–1421.
[Online]. Available: https://doi.org/10.1109/ICSE55347.2025.00179
[14] L. Kogler, M. Ehrhart, B. Dornauer, and E. P. Enoiu, “Restifai:
Llm-based workflow for reusable rest api testing,” 2025. [Online].
Available: https://arxiv.org/abs/2512.08706
[15] T. Le, T. Tran, D. Cao, V. Le, T. N. Nguyen, and V. Nguyen, “Kat:
Dependency-aware automated api testing with large language models,” in
2024 IEEE Conference on Software Testing, Verification and Validation
(ICST), 2024, pp. 82–92.
[16] Zhang, “LLM Hallucinations in Practical Code Generation: Phenomena,
Mechanism, and Mitigation,” in Proceedings of the ACM on Software
Engineering (ISSTA). ACM, 2025, identifies API Knowledge Conflicts
as a specific hallucination type.
[17] D. Corradini, Z. Montolli, M. Pasqua, and M. Ceccato, “Deeprest:
Automated test case generation for rest apis exploiting deep reinforcement
learning,” in Proceedings of the 39th IEEE/ACM International Conference
on Automated Software Engineering, ser. ASE ’24. New York, NY,
USA: Association for Computing Machinery, 2024, p. 1383–1394.
[Online]. Available: https://doi.org/10.1145/3691620.3695511
[18] GitLab Inc., “Gitlab community edition,” https://gitlab.com/gitlab-
org/gitlab.
[19] “APIPilot Replication package,” https://anonymous.4open.science/r/APIPilot,
2026, jun 2026.
[20] JHipster Contributors, “Jhipster: A development platform to quickly
generate, develop, and deploy modern web applications and microser-
vice architectures,” https://github.com/jhipster/generator-jhipster, 2026,
accessed: 2026-03-22.
[21] Spring Community, “Spring petclinic sample application,”
https://github.com/spring-projects/spring-petclinic, 2026, accessed:
2026-03-22.
[22] “Jacoco,” 2026. [Online]. Available: https://github.com/jacoco/jacoco
[23] A. Martin-Lopez, S. Segura, and A. Ruiz-Cortés, “Online testing of
RESTful APIs: Promises and challenges,” in Proceedings of the 30th
ACM Joint European Software Engineering Conference and Symposium
on the Foundations of Software Engineering, 2022, pp. 408–420.
[24] A. Sharma, M. Revathi et al., “Automated API testing,” in 2018 3rd
International Conference on Inventive Computation Technologies (ICICT).
IEEE, 2018, pp. 788–791.
[25] B. Marculescu, M. Zhang, and A. Arcuri, “On the faults found in rest
APIs by automated test generation,” ACM Transactions on Software
Engineering and Methodology (TOSEM), vol. 31, no. 3, pp. 1–43, 2022.
[26] A. Martin-Lopez, A. Arcuri, S. Segura, and A. Ruiz-Cortés, “Black-box
and white-box test case generation for RESTful APIs: Enemies or allies?”
in 2021 IEEE 32nd International Symposium on Software Reliability
Engineering (ISSRE). IEEE, 2021, pp. 231–241.
[27] E. Viglianisi, M. Dallago, and M. Ceccato, “RestTestGen: automated
black-box testing of restful APIs,” in 2020 IEEE 13th International
Conference on Software Testing, Validation and Verification (ICST).
IEEE, 2020, pp. 142–152.
[28] A. Martin-Lopez, S. Segura, and A. Ruiz-Cortés, “RESTest: Automated
Black-Box Testing of RESTful Web APIs,” in Proceedings of the
30th ACM SIGSOFT International Symposium on Software Testing and
Analysis, ser. ISSTA ’21. Association for Computing Machinery, 2021.
[29] N. Laranjeiro, J. Agnelo, and J. Bernardino, “A black box tool for
robustness testing of rest services,” IEEE Access, vol. 9, pp. 24 738–
24 754, 2021.
[30] H. Wu, L. Xu, X. Niu, and C. Nie, “Combinatorial testing of restful
APIs,” in Proceedings of the 44th International Conference on Software
Engineering, 2022, pp. 426–437.
[31] D. Corradini, A. Zampieri, M. Pasqua, E. Viglianisi, M. Dallago, and
M. Ceccato, “Automated black-box testing of nominal and error scenarios
in RESTful APIs,” Software Testing, Verification and Reliability, vol. 32,
no. 5, p. e1808, 2022.
11

---

## Trang 12

[32] O. Sahin and B. Akay, “A discrete dynamic artificial bee colony with
hyper-scout for RESTful web service API test suite generation,” Applied
Soft Computing, vol. 104, p. 107246, 2021.
[33] A. Arcuri, “Automated black-and white-box testing of restful APIs with
evomaster,” IEEE Software, vol. 38, no. 3, pp. 72–78, 2020.
[34] A. Arcuri and J. P. Galeotti, “Enhancing search-based testing with
testability transformations for existing APIs,” ACM Transactions on
Software Engineering and Methodology (TOSEM), vol. 31, no. 1, pp.
1–34, 2021.
[35] ——, “Handling sql databases in automated system test generation,”
ACM Transactions on Software Engineering and Methodology (TOSEM),
vol. 29, no. 4, pp. 1–31, 2020.
[36] M. Zhang and A. Arcuri, “Adaptive hypermutation for search-based
system test generation: A study on rest APIs with EvoMaster,” ACM
Transactions on Software Engineering and Methodology (TOSEM),
vol. 31, no. 1, pp. 1–52, 2021.
[37] ——, “Enhancing resource-based test case generation for RESTful APIs
with SQL handling,” in International Symposium on Search Based
Software Engineering. Springer, 2021, pp. 103–117.
[38] M. Zhang, B. Marculescu, and A. Arcuri, “Resource-based test case
generation for RESTful web services,” in Proceedings of the genetic and
evolutionary computation conference, 2019, pp. 1426–1434.
[39] ——, “Resource and dependency based test case generation for restful
web services,” Empirical Software Engineering, vol. 26, no. 4, p. 76,
2021.
[40] D. Stallenberg, M. Olsthoorn, and A. Panichella, “Improving test case
generation for rest APIs through hierarchical clustering,” in 2021 36th
IEEE/ACM International Conference on Automated Software Engineering
(ASE). IEEE, 2021, pp. 117–128.
[41] J. Lin, T. Li, Y. Chen, G. Wei, J. Lin, S. Zhang, and H. Xu, “foREST:
A Tree-based Approach for Fuzzing RESTful APIs,” arXiv preprint
arXiv:2203.02906, 2022.
[42] M. Kim, S. Sinha, and A. Orso, “Adaptive REST API Testing with
Reinforcement Learning,” arXiv preprint arXiv:2309.04583, 2023.
[43] A. G. Mirabella, A. Martin-Lopez, S. Segura, L. Valencia-Cabrera, and
A. Ruiz-Cortés, “Deep learning-based prediction of test input validity
for restful APIs,” in 2021 IEEE/ACM Third International Workshop on
Deep Learning for Testing and Testing for Deep Learning (DeepTest).
IEEE, 2021, pp. 9–16.
[44] M. Kim, D. Corradini, S. Sinha, A. Orso, M. Pasqua, R. Tzoref-Brill,
and M. Ceccato, “Enhancing REST API Testing with NLP Techniques,”
in Proceedings of the 32nd ACM SIGSOFT International Symposium on
Software Testing and Analysis, 2023, pp. 1232–1243.
[45] T. Wanwarang, N. P. Borges Jr, L. Bettscheider, and A. Zeller, “Testing
apps with real-world inputs,” in Proceedings of the IEEE/ACM 1st
International Conference on Automation of Software Test, 2020, pp.
1–10.
[46] J. C. Alonso, A. Martin-Lopez, S. Segura, J. M. Garcia, and A. Ruiz-
Cortes, “ARTE: Automated Generation of Realistic Test Inputs for Web
APIs,” IEEE Transactions on Software Engineering, vol. 49, no. 1, pp.
348–363, 2022.
[47] Y. Liu, “RESTInfer: automated inferring parameter constraints from
natural language RESTful API descriptions,” in Proceedings of the 30th
ACM Joint European Software Engineering Conference and Symposium
on the Foundations of Software Engineering, 2022, pp. 1816–1818.
[48] A. Decrop, X. Devroey, M. Papadakis, P.-Y. Schobbens, and
G. Perrouin, “You can rest now: Automated rest api documentation and
testing via llm-assisted request mutations,” 2025. [Online]. Available:
https://arxiv.org/abs/2402.05102
[49] M. Kim, S. Sinha, and A. Orso, “Llamaresttest: Effective rest api testing
with small language models,” Proc. ACM Softw. Eng., vol. 2, no. FSE,
Jun. 2025. [Online]. Available: https://doi.org/10.1145/3715737
12
