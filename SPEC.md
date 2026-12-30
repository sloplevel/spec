# Slop-Level Specification (v1)

## Definitions

- **LLM involvement:** Any use of an LLM in producing the work, including discussion, ideation, research, planning, implementation, debugging, testing, or review, regardless of whether its output was incorporated.

- **Substantive authorship:** The origination of decisions that materially affect the design, implementation, or behavior of the work. Mechanical transformations and trivial completions do not constitute substantive authorship.

- **Human understanding:** The ability to independently explain, justify, and defend the substantive design and implementation decisions underlying the work.

- **Human validation:** The independent evaluation and acceptance of the resulting work against its intended requirements. The work may be evaluated as a black box. Delegating validation entirely to an LLM does not constitute human validation.

## Classification criteria

All listed criteria for a classification must be satisfied.

### Slop-Level 0 - No LLM involvement whatsoever

- **LLM involvement:** None
- **Substantive authorship:** Exclusively human
- **Human understanding:** Present
- **Human validation:** Present

### Slop-Level 1 - Human-authored, LLM-assisted

- **LLM involvement:** Present
- **Substantive authorship:** Exclusively human
- **Human understanding:** Present
- **Human validation:** Present

### Slop-Level 2 - Human-LLM collaboration

- **LLM involvement:** Present
- **Substantive authorship:** Shared between humans and LLMs
- **Human understanding:** Present
- **Human validation:** Present

### Slop-Level 3 - LLM-authored, human-owned

- **LLM involvement:** Present
- **Substantive authorship:** Exclusively LLM
- **Human understanding:** Present
- **Human validation:** Present

### Slop-Level 4 - LLM-led, human-approved

- **LLM involvement:** Present
- **Substantive authorship:** Partially or entirely LLM
- **Human understanding:** Absent
- **Human validation:** Present

### Slop-Level 5 - End-to-end LLM execution

- **LLM involvement:** Present
- **Substantive authorship:** Partially or entirely LLM
- **Human understanding:** Absent
- **Human validation:** Absent
