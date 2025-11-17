# CLAUDE.md - AI Assistant Guide for Proactive T2I Agents Codebase

**Last Updated:** November 17, 2025
**Purpose:** Comprehensive guide for AI assistants working with this codebase
**Target Audience:** Claude, GPT, and other AI coding assistants

---

## Quick Reference

**Repository:** Proactive Agents for Multi-Turn Text-to-Image Generation
**Language:** Python 3.9+ (uses modern type hints)
**Framework:** Google Vertex AI (Gemini 1.5 Pro + Imagen 3.0)
**Architecture:** Agent-based dialog system with belief state management
**Status:** Pre-Alpha (v0.0.1) - Research code, production-quality structure

---

## Table of Contents

1. [Codebase Structure](#codebase-structure)
2. [Core Concepts](#core-concepts)
3. [Key Classes and Their Interactions](#key-classes-and-their-interactions)
4. [Development Workflows](#development-workflows)
5. [Code Conventions](#code-conventions)
6. [Common Tasks](#common-tasks)
7. [Testing Guidelines](#testing-guidelines)
8. [Known Issues & Gotchas](#known-issues--gotchas)
9. [Making Changes Safely](#making-changes-safely)

---

## Codebase Structure

### Directory Layout

```
proactive_t2i_agents/
├── agent/                          # Main package (all core code)
│   ├── __init__.py                 # Package initialization
│   ├── agent_classes.py            # 4 agent implementations
│   ├── data_classes.py             # Data structures & serialization
│   ├── llm_parser.py               # LLM output → structured data
│   ├── prompts.py                  # LLM prompt templates
│   ├── utility_classes.py          # LLM & ImageGen wrappers
│   ├── belief_utils.py             # Belief state operations
│   ├── belief_metrics.py           # Evaluation metrics
│   └── image_utils.py              # Image processing utilities
├── designbench/                    # Benchmark dataset
│   ├── prompts_and_classes.json    # 30 image descriptions
│   └── images.zip                  # Reference images
├── figures/                        # Documentation assets
├── agent_demo.ipynb                # Colab demo notebook
├── setup.py                        # Package configuration
├── README.md                       # User-facing documentation
├── UPDATES.md                      # Current status report
├── CLAUDE.md                       # This file
├── CONTRIBUTING.md                 # Contribution guidelines
└── LICENSE                         # Apache 2.0 license

Total: ~3,000 lines of Python code across 10 modules
```

### Module Dependency Graph

```
utility_classes.py (LLM, ImageGenerator)
    ↓
prompts.py (template strings)
    ↓
llm_parser.py (EntityParser, AttributeParser, etc.)
    ↓
data_classes.py (Entity, Attribute, Relation, BeliefState)
    ↓
belief_utils.py (state operations)
    ↓
agent_classes.py (AttributeAgent, BinaryAgent, BeliefAgent, LLMAgent)
    ↓
belief_metrics.py (evaluation)
    ↓
image_utils.py (image processing)
```

**Import Rule:** Higher modules can import from lower modules. Avoid circular dependencies.

---

## Core Concepts

### 1. Belief State

**Purpose:** Structured representation of scene graph with uncertainty

**Components:**
- **Entities:** Objects in the scene (explicit/implicit/background)
- **Attributes:** Properties of entities with probability distributions
- **Relations:** Spatial relationships between entities
- **Prompt:** Natural language description

**Lifecycle:**
1. Parse user prompt → initial belief state
2. Agent asks clarifying questions
3. Update belief state with new information
4. Repeat until confident
5. Generate deterministic prompt for image generation

**Key Files:** data_classes.py (definitions), belief_utils.py (operations)

### 2. Agents

**Purpose:** Decide what questions to ask to reduce uncertainty

**Types:**
- **AttributeAgent** (agent_classes.py:19-198)
  - Heuristic-based action selection
  - Scores: importance × uncertainty
  - Best for efficiency

- **BinaryAgent** (agent_classes.py:201-322)
  - Yes/no questions
  - Updates probabilities with binary answers
  - Best for structured refinement

- **BeliefAgent** (agent_classes.py:325-420)
  - LLM-driven question generation
  - More flexible, computationally expensive
  - Best for open-ended exploration

- **LLMAgent** (agent_classes.py:423-531)
  - Extended conversation history
  - Full dialog context
  - Best for complex multi-turn interactions

**Lifecycle:**
1. Initialize with prompt or belief state
2. `select_action()` → choose next question
3. `step(action, answer)` → update state
4. Repeat until termination criteria met

### 3. Parsers

**Purpose:** Convert LLM text outputs → structured Python objects

**Types:**
- **EntityParser** (llm_parser.py:28-130)
  - Prompt → list of entities
  - Assigns importance scores, probabilities
  - Classifies as explicit/implicit/background

- **AttributeParser** (llm_parser.py:133-221)
  - Entity → list of attributes with candidate values
  - Probability distributions over candidates
  - Importance scoring

- **RelationParser** (llm_parser.py:224-303)
  - Entities → spatial relationships
  - Directional (above/below, left/right, front/behind)
  - Bidirectionality flags

- **ActionParser** (llm_parser.py:306-341)
  - Belief state + history → next question
  - Used by BeliefAgent and LLMAgent

- **AnswerParser** (llm_parser.py:344-380)
  - Simulates user answers for evaluation
  - Ground truth prompt → realistic responses

**Parsing Pattern:**
```python
parser = EntityParser(llm=llm_client)
entities = parser.parse(prompt="a cat on a mat")
# entities is List[Entity] with structured data
```

### 4. Prompt Engineering

**Location:** prompts.py (760 lines)

**Key Templates:**
- `entity_parser_prompt`: Extract entities from text
- `attribute_parser_prompt`: Generate attributes for entity
- `relation_parser_prompt`: Identify spatial relationships
- `action_parser_prompt`: Decide next question
- `answer_parser_prompt`: Simulate user response
- `merge_prompt_with_info`: Integrate new information

**Convention:** All prompts use f-strings with clear variable names
**Note:** Prompts are carefully engineered - changes may significantly affect performance

---

## Key Classes and Their Interactions

### Data Classes (data_classes.py)

All use `@dataclass` decorator with JSON serialization support.

#### Candidate
```python
@dataclass
class Candidate:
    name: str
    probability: float

    def to_json_dict(self) -> dict
    @classmethod
    def from_json_dict(cls, json_dict: dict) -> Candidate
```
**Usage:** Possible values for attributes (e.g., color candidates: "red" 0.6, "blue" 0.4)

#### Attribute
```python
@dataclass
class Attribute:
    name: str                           # e.g., "color"
    value: list[Candidate]              # probability distribution
    importance_score: float | None

    def to_json_dict(self) -> dict
    @classmethod
    def from_json_dict(cls, json_dict: dict) -> Attribute
```
**Usage:** Properties of entities with uncertainty
**Invariant:** sum(candidate.probability for candidate in value) should ≈ 1.0

#### Entity
```python
@dataclass
class Entity:
    name: str                           # e.g., "cat"
    importance_score: float | None      # for question prioritization
    attributes: list[Attribute]
    descriptions: list[str]             # text descriptions
    entity_type: str                    # "explicit", "implicit", "background"
    probability: float | None           # probability of appearing

    def to_json_dict(self) -> dict
    @classmethod
    def from_json_dict(cls, json_dict: dict) -> Entity
```
**Usage:** Main objects in the scene
**Entity Types:**
- `explicit`: Directly mentioned in prompt
- `implicit`: Suggested by context
- `background`: Environmental context

#### Relation
```python
@dataclass
class Relation:
    name: str                           # e.g., "above"
    description: str                    # human-readable
    name_entity_1: str
    name_entity_2: str
    is_bidirectional: bool
    importance_score: float | None
    value: list[Candidate] | None       # probability distribution

    def to_json_dict(self) -> dict
    @classmethod
    def from_json_dict(cls, json_dict: dict) -> Relation
```
**Usage:** Spatial relationships between entities
**Note:** Directional by default (A above B ≠ B above A unless is_bidirectional=True)

#### BeliefState
```python
@dataclass
class BeliefState:
    all_entities: list[Entity]
    all_relations: list[Relation]
    prompt: str

    def to_json_dict(self) -> dict
    @classmethod
    def from_json_dict(cls, json_dict: dict) -> BeliefState
```
**Usage:** Complete scene graph representation
**Serialization:** Full state can be saved/loaded from JSON for conversation persistence

### Agent Configurations

#### AttributeAgentConfig
```python
@dataclass
class AttributeAgentConfig:
    use_implicit_entities: bool = False      # Include implicit entities
    verbose: bool = True                     # Print actions
    parallelize: bool = False                # Parallel attribute gen (disabled)
    self_termination: bool = False           # Auto-stop when confident
```

**Usage:**
```python
config = AttributeAgentConfig(verbose=True, use_implicit_entities=True)
agent = AttributeAgent.from_prompt_and_parsers(
    prompt="a dog in a park",
    entity_parser=entity_parser,
    attribute_parser=attribute_parser,
    relation_parser=relation_parser,
    config=config
)
```

---

## Development Workflows

### Typical Agent Interaction Flow

```python
from agent.utility_classes import LLM
from agent.llm_parser import EntityParser, AttributeParser, RelationParser
from agent.agent_classes import AttributeAgent

# 1. Initialize LLM client
llm = LLM(model_id='gemini-1.5-pro-002')

# 2. Create parsers
entity_parser = EntityParser(llm=llm)
attribute_parser = AttributeParser(llm=llm)
relation_parser = RelationParser(llm=llm)

# 3. Create agent from user prompt
agent = AttributeAgent.from_prompt_and_parsers(
    prompt="a cat sitting on a windowsill",
    entity_parser=entity_parser,
    attribute_parser=attribute_parser,
    relation_parser=relation_parser
)

# 4. Multi-turn interaction loop
for turn in range(5):  # or until confident
    # Agent selects next question
    action = agent.select_action()

    # Verbalize question for user
    question = agent.verbalize_action(action)
    print(f"Agent: {question}")

    # Get user answer (from human or simulator)
    answer = input("User: ")

    # Update belief state
    agent.step(action, answer)

    # Check confidence
    from agent.belief_utils import is_confident
    if is_confident(agent.belief_state):
        break

# 5. Generate final prompt
from agent.belief_utils import most_likely_deterministic_state
final_state = most_likely_deterministic_state(agent.belief_state)
final_prompt = final_state.prompt

# 6. Generate image (not shown - uses ImageGenerator)
```

### Adding a New Agent Type

**Template:**
```python
class MyCustomAgent:
    def __init__(self, belief_state: BeliefState, config: MyConfig):
        self.belief_state = belief_state
        self.config = config
        self.conversation_log = []

    @classmethod
    def from_prompt_and_parsers(
        cls,
        prompt: str,
        entity_parser: EntityParser,
        attribute_parser: AttributeParser,
        relation_parser: RelationParser,
        config: MyConfig | None = None
    ) -> 'MyCustomAgent':
        # Parse initial belief state
        entities = entity_parser.parse(prompt)
        # ... (see AttributeAgent for full pattern)
        return cls(belief_state=belief_state, config=config or MyConfig())

    def select_action(self) -> Action:
        # Your custom action selection logic
        pass

    def verbalize_action(self, action: Action) -> str:
        # Convert action to natural language question
        pass

    def step(self, action: Action, answer: str) -> None:
        # Update belief state based on answer
        self.conversation_log.append({'action': action, 'answer': answer})
        # ... update self.belief_state
```

**Key Requirements:**
1. Maintain `self.belief_state: BeliefState`
2. Track `self.conversation_log: list`
3. Implement `select_action()`, `verbalize_action()`, `step()`
4. Provide `from_prompt_and_parsers()` classmethod

### Adding a New Parser

**Template:**
```python
class MyCustomParser:
    def __init__(self, llm: LLM):
        self.llm = llm

    def parse(self, input_data: str, **kwargs) -> MyOutputType:
        # 1. Build prompt from template
        prompt = my_custom_prompt.format(input=input_data, **kwargs)

        # 2. Call LLM
        response = self.llm.predict(prompt)

        # 3. Parse LLM output (use regex, JSON parsing, etc.)
        try:
            parsed_output = self._parse_llm_output(response)
        except Exception as e:
            # Fallback or raise informative error
            raise ValueError(f"Failed to parse LLM output: {e}")

        return parsed_output

    def _parse_llm_output(self, llm_output: str) -> MyOutputType:
        # Your parsing logic
        pass
```

**Testing Pattern:**
```python
# Mock LLM for testing
class MockLLM:
    def predict(self, prompt: str) -> str:
        return "mocked response"

parser = MyCustomParser(llm=MockLLM())
result = parser.parse("test input")
assert isinstance(result, MyOutputType)
```

---

## Code Conventions

### Type Hints

**Requirement:** All public functions must have type hints

**Good:**
```python
def process_entities(entities: list[Entity], threshold: float = 0.5) -> list[Entity]:
    return [e for e in entities if e.probability >= threshold]
```

**Bad:**
```python
def process_entities(entities, threshold=0.5):  # Missing type hints
    return [e for e in entities if e.probability >= threshold]
```

### Dataclass Serialization

**Pattern:** All dataclasses must implement `to_json_dict()` and `from_json_dict()`

**Example:**
```python
@dataclass
class MyData:
    name: str
    values: list[float]

    def to_json_dict(self) -> dict:
        return {
            'name': self.name,
            'values': self.values
        }

    @classmethod
    def from_json_dict(cls, json_dict: dict) -> 'MyData':
        return cls(
            name=json_dict['name'],
            values=json_dict['values']
        )
```

**For nested objects:**
```python
def to_json_dict(self) -> dict:
    return {
        'entities': [e.to_json_dict() for e in self.entities],
        'count': self.count
    }

@classmethod
def from_json_dict(cls, json_dict: dict) -> 'MyClass':
    return cls(
        entities=[Entity.from_json_dict(e) for e in json_dict['entities']],
        count=json_dict['count']
    )
```

### Probability Distributions

**Convention:** Probabilities should sum to ~1.0 (allow small floating point error)

**Validation:**
```python
def validate_probabilities(candidates: list[Candidate]) -> None:
    total = sum(c.probability for c in candidates)
    assert 0.99 <= total <= 1.01, f"Probabilities sum to {total}, expected ~1.0"
```

**Normalization:**
```python
def normalize_candidates(candidates: list[Candidate]) -> list[Candidate]:
    total = sum(c.probability for c in candidates)
    if total == 0:
        # Equal distribution
        prob = 1.0 / len(candidates)
        return [Candidate(c.name, prob) for c in candidates]
    return [Candidate(c.name, c.probability / total) for c in candidates]
```

### LLM Interaction

**Pattern:** Always use tenacity retry logic

**Good:**
```python
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=2, max=10))
def call_llm(llm: LLM, prompt: str) -> str:
    return llm.predict(prompt)
```

**Error Handling:**
```python
try:
    response = llm.predict(prompt)
except Exception as e:
    # Log error with context
    print(f"LLM call failed for prompt: {prompt[:100]}...")
    print(f"Error: {e}")
    # Provide fallback or re-raise
    raise
```

### Prompt Engineering

**Convention:** Store all prompts in prompts.py, not inline

**Good:**
```python
# In prompts.py
my_task_prompt = """
Given the following input: {input}
Please generate: {desired_output}
"""

# In code
from agent.prompts import my_task_prompt
prompt = my_task_prompt.format(input=user_input, desired_output="entity list")
```

**Bad:**
```python
# Inline prompt (hard to maintain)
prompt = f"Given {user_input} please generate entity list"
```

### Logging and Verbosity

**Convention:** Use `verbose` config parameter for debug output

**Pattern:**
```python
@dataclass
class MyConfig:
    verbose: bool = False

class MyAgent:
    def __init__(self, config: MyConfig):
        self.config = config

    def process(self, data):
        if self.config.verbose:
            print(f"Processing: {data}")
        # ... actual processing
```

**Avoid:** Direct `print()` calls without verbosity checks in production code

---

## Common Tasks

### Task 1: Modify Question Selection Strategy

**File:** agent_classes.py
**Function:** `AttributeAgent.select_action()` (line ~130)

**Current Logic:**
```python
# Score = importance × (1 - probability)
score = attribute.importance_score * (1 - max_prob)
```

**To Change:**
```python
# Example: Add entropy weighting
import math

def entropy(candidates: list[Candidate]) -> float:
    return -sum(c.probability * math.log2(c.probability + 1e-10)
                for c in candidates)

# New scoring
ent = entropy(attribute.value)
score = attribute.importance_score * ent
```

**Test Impact:**
```python
# Run agent_demo.ipynb with your changes
# Compare conversation length and final prompt quality
```

### Task 2: Add New Attribute Type

**File:** llm_parser.py
**Function:** `AttributeParser.parse()` (line ~160)

**Steps:**
1. Update `attribute_parser_prompt` in prompts.py to include new attribute type
2. Ensure parser handles new output format
3. Update `Attribute` dataclass if needed
4. Test with example entity

**Example:**
```python
# In prompts.py, add to attribute_parser_prompt:
# - emotional_state (for animate entities)

# Test parsing
entity = Entity(name="person", entity_type="explicit", ...)
attributes = attribute_parser.parse(entity)
# Should now include emotional_state attribute
```

### Task 3: Implement Custom Confidence Metric

**File:** belief_utils.py
**Add new function:**

```python
def is_confident_custom(
    belief_state: BeliefState,
    min_probability: float = 0.8,
    min_entities: int = 3
) -> bool:
    """
    Custom confidence: Check if top entities have high-probability attributes.
    """
    # Sort entities by importance
    sorted_entities = sorted(
        belief_state.all_entities,
        key=lambda e: e.importance_score or 0,
        reverse=True
    )

    # Check top N entities
    for entity in sorted_entities[:min_entities]:
        for attr in entity.attributes:
            if not attr.value:
                return False
            max_prob = max(c.probability for c in attr.value)
            if max_prob < min_probability:
                return False

    return True
```

**Usage in agent:**
```python
from agent.belief_utils import is_confident_custom

if is_confident_custom(agent.belief_state):
    break  # Stop asking questions
```

### Task 4: Serialize/Deserialize Conversation

**Save state:**
```python
import json

# Save belief state
with open('belief_state.json', 'w') as f:
    json.dump(agent.belief_state.to_json_dict(), f, indent=2)

# Save conversation log
with open('conversation.json', 'w') as f:
    json.dump(agent.conversation_log, f, indent=2)
```

**Load state:**
```python
from agent.data_classes import BeliefState

# Load belief state
with open('belief_state.json', 'r') as f:
    state_dict = json.load(f)
    belief_state = BeliefState.from_json_dict(state_dict)

# Recreate agent
agent = AttributeAgent(belief_state=belief_state, config=config)

# Load conversation log
with open('conversation.json', 'r') as f:
    agent.conversation_log = json.load(f)
```

### Task 5: Batch Process Multiple Prompts

**Pattern:**
```python
prompts = [
    "a cat on a mat",
    "a dog in a park",
    "a bird in a tree"
]

results = []
for prompt in prompts:
    agent = AttributeAgent.from_prompt_and_parsers(
        prompt=prompt,
        entity_parser=entity_parser,
        attribute_parser=attribute_parser,
        relation_parser=relation_parser
    )

    # Run for fixed number of turns
    for _ in range(3):
        action = agent.select_action()
        # Simulate answer or use AnswerParser
        answer = "blue"  # or get from AnswerParser
        agent.step(action, answer)

    results.append({
        'prompt': prompt,
        'belief_state': agent.belief_state.to_json_dict(),
        'conversation': agent.conversation_log
    })

# Save all results
with open('batch_results.json', 'w') as f:
    json.dump(results, f, indent=2)
```

---

## Testing Guidelines

### Unit Testing Pattern

**Location:** Create `tests/` directory (not currently present)

**Example test file: `tests/test_data_classes.py`**

```python
import pytest
from agent.data_classes import Candidate, Attribute, Entity

def test_candidate_serialization():
    candidate = Candidate(name="red", probability=0.8)
    json_dict = candidate.to_json_dict()

    assert json_dict == {'name': 'red', 'probability': 0.8}

    restored = Candidate.from_json_dict(json_dict)
    assert restored.name == "red"
    assert restored.probability == 0.8

def test_attribute_probability_sum():
    candidates = [
        Candidate("red", 0.6),
        Candidate("blue", 0.4)
    ]
    attr = Attribute(name="color", value=candidates, importance_score=0.9)

    total_prob = sum(c.probability for c in attr.value)
    assert 0.99 <= total_prob <= 1.01

def test_entity_types():
    valid_types = ["explicit", "implicit", "background"]
    for entity_type in valid_types:
        entity = Entity(
            name="test",
            entity_type=entity_type,
            importance_score=0.5,
            attributes=[],
            descriptions=[],
            probability=1.0
        )
        assert entity.entity_type in valid_types
```

### Mock LLM for Testing

```python
class MockLLM:
    """Deterministic LLM for testing"""

    def __init__(self, responses: dict[str, str]):
        self.responses = responses
        self.call_count = 0

    def predict(self, prompt: str) -> str:
        self.call_count += 1
        # Return based on prompt content
        for key, response in self.responses.items():
            if key in prompt:
                return response
        return "default response"

# Usage
mock_llm = MockLLM({
    'entity': '{"entities": [{"name": "cat", "type": "explicit"}]}',
    'attribute': '{"attributes": [{"name": "color", "values": ["orange"]}]}'
})

parser = EntityParser(llm=mock_llm)
# Test parser behavior without actual LLM calls
```

### Integration Testing

```python
def test_full_agent_workflow():
    """Test complete agent interaction"""
    mock_llm = MockLLM({
        'entities': '[{"name": "cat", "importance": 0.9, "type": "explicit"}]',
        'attributes': '[{"name": "color", "candidates": [{"name": "orange", "prob": 0.7}]}]',
        'relations': '[]'
    })

    entity_parser = EntityParser(llm=mock_llm)
    attribute_parser = AttributeParser(llm=mock_llm)
    relation_parser = RelationParser(llm=mock_llm)

    agent = AttributeAgent.from_prompt_and_parsers(
        prompt="a cat",
        entity_parser=entity_parser,
        attribute_parser=attribute_parser,
        relation_parser=relation_parser
    )

    # Agent should be created successfully
    assert agent.belief_state is not None
    assert len(agent.belief_state.all_entities) > 0

    # Should be able to select action
    action = agent.select_action()
    assert action is not None

    # Should be able to step
    agent.step(action, "orange")
    assert len(agent.conversation_log) == 1
```

### Running Tests

```bash
# Install pytest
pip install pytest pytest-cov

# Run all tests
pytest tests/

# Run with coverage
pytest tests/ --cov=agent --cov-report=html

# Run specific test file
pytest tests/test_data_classes.py

# Run specific test
pytest tests/test_data_classes.py::test_candidate_serialization
```

---

## Known Issues & Gotchas

### 1. Relation Regeneration Not Implemented

**Location:** agent_classes.py:67
**Issue:** When updating belief state with new information, relations are not regenerated

**Impact:**
```python
# Initial: "cat on mat"
# Relations: [cat above mat]

# User adds: "the mat is hanging on the wall"
# Relations: still [cat above mat] ← WRONG, should update

# Workaround: Manually regenerate relations
new_relations = relation_parser.parse(
    belief_state.all_entities,
    additional_info="the mat is hanging on the wall"
)
belief_state.all_relations = new_relations
```

**TODO:** Implement automatic relation regeneration in `get_belief_state_from_prompt_and_info()`

### 2. Hardcoded Project ID

**Location:** utility_classes.py:20

**Issue:**
```python
# Current (WRONG for production)
vertexai.init(project='515501733151', location='us-central1')

# Should be
vertexai.init(project=os.getenv('VERTEX_PROJECT_ID'), location='us-central1')
```

**Workaround:** Edit file before running
**Fix:** Accept project_id as parameter

### 3. Parallel Processing Disabled

**Location:** llm_parser.py:358

**Issue:**
```python
if config.parallelize:
    raise ValueError('Parallel processing is not supported in third party.')
```

**Impact:** Attribute generation is sequential, slower than potential parallel execution

**Workaround:** Set `config.parallelize = False` (default)

### 4. Probability Normalization

**Gotcha:** LLM-generated probabilities may not sum to 1.0

**Always normalize:**
```python
def normalize_candidates(candidates: list[Candidate]) -> list[Candidate]:
    total = sum(c.probability for c in candidates)
    if total == 0:
        n = len(candidates)
        return [Candidate(c.name, 1.0/n) for c in candidates]
    return [Candidate(c.name, c.probability / total) for c in candidates]

# Use after parsing
attr.value = normalize_candidates(attr.value)
```

### 5. Entity Name Matching

**Gotcha:** Entity matching is case-sensitive string comparison

**Issue:**
```python
# These are treated as different entities:
entity1 = Entity(name="Cat", ...)
entity2 = Entity(name="cat", ...)
```

**Best Practice:** Lowercase entity names during parsing
```python
entity = Entity(name=parsed_name.lower(), ...)
```

### 6. LLM Response Variability

**Gotcha:** Same prompt may yield different parses

**Impact:** Non-deterministic test failures, inconsistent behavior

**Mitigation:**
```python
# Option 1: Use temperature=0 for deterministic output
llm = LLM(model_id='gemini-1.5-pro-002', temperature=0.0)

# Option 2: Seed random number generator (if supported)
# Option 3: Use mock LLMs for testing
```

### 7. Memory Usage with Long Conversations

**Gotcha:** Conversation log grows unbounded

**Issue:**
```python
# After 100 turns
len(agent.conversation_log) == 100
# Each entry contains full action + answer strings
```

**Mitigation:**
```python
# Limit history in prompts
recent_history = agent.conversation_log[-10:]  # Last 10 turns only

# Or clear old entries
if len(agent.conversation_log) > 50:
    agent.conversation_log = agent.conversation_log[-30:]  # Keep last 30
```

### 8. Vertex AI Rate Limits

**Gotcha:** Excessive API calls may hit rate limits

**Symptoms:**
```
google.api_core.exceptions.ResourceExhausted: 429 Quota exceeded
```

**Mitigation:**
```python
from tenacity import retry, wait_exponential, stop_after_attempt

@retry(
    stop=stop_after_attempt(5),
    wait=wait_exponential(multiplier=2, min=4, max=60)
)
def call_with_retry(llm, prompt):
    return llm.predict(prompt)
```

---

## Making Changes Safely

### Pre-Change Checklist

- [ ] Understand the current behavior by reading relevant code
- [ ] Check for existing TODOs or FIXMEs related to your change
- [ ] Identify all files that need modification
- [ ] Consider backward compatibility (JSON serialization)
- [ ] Plan how to test your changes

### Change Implementation Pattern

1. **Create a branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make minimal changes**
   - Change one thing at a time
   - Preserve existing functionality unless explicitly changing it
   - Maintain type hints

3. **Test locally**
   ```python
   # Run agent_demo.ipynb with your changes
   # Verify no errors
   # Compare output quality
   ```

4. **Check serialization**
   ```python
   # If you modified dataclasses, test serialization
   obj = YourClass(...)
   json_dict = obj.to_json_dict()
   restored = YourClass.from_json_dict(json_dict)
   assert obj == restored  # or check key fields
   ```

5. **Update documentation**
   - Update docstrings
   - Update CLAUDE.md if workflow changed
   - Update UPDATES.md if status changed

6. **Commit with clear message**
   ```bash
   git add -A
   git commit -m "Add entropy-based scoring to AttributeAgent

   - Modified select_action() to use entropy instead of max probability
   - Added entropy() helper function in belief_utils.py
   - Tested with agent_demo.ipynb, improves question diversity"
   ```

### Code Review Checklist

When reviewing your own changes (or someone else's):

- [ ] All functions have type hints
- [ ] Dataclasses have to_json_dict() and from_json_dict()
- [ ] No hardcoded credentials or project IDs
- [ ] Probabilities are normalized where appropriate
- [ ] LLM calls have retry logic
- [ ] Prompts are in prompts.py, not inline
- [ ] Verbose output uses config.verbose flag
- [ ] Changes are backward compatible or migration path is documented
- [ ] New functionality has test coverage (or plan to add)
- [ ] Documentation is updated

### Debugging Tips

**Enable verbose mode:**
```python
config = AttributeAgentConfig(verbose=True)
agent = AttributeAgent(..., config=config)
# Will print all actions and state updates
```

**Inspect belief state:**
```python
import json
print(json.dumps(agent.belief_state.to_json_dict(), indent=2))
```

**Check LLM prompts:**
```python
# Add temporary logging in parser
class DebugEntityParser(EntityParser):
    def parse(self, prompt: str) -> list[Entity]:
        print(f"=== PROMPT ===\n{prompt}\n=== END PROMPT ===")
        result = super().parse(prompt)
        print(f"=== RESULT ===\n{result}\n=== END RESULT ===")
        return result
```

**Validate data structures:**
```python
def validate_belief_state(state: BeliefState) -> None:
    for entity in state.all_entities:
        assert entity.name, "Entity must have name"
        for attr in entity.attributes:
            total = sum(c.probability for c in attr.value)
            assert 0.99 <= total <= 1.01, f"Bad probabilities in {entity.name}.{attr.name}"
    print("✓ Belief state is valid")

validate_belief_state(agent.belief_state)
```

### Performance Profiling

**Time LLM calls:**
```python
import time

class TimedLLM(LLM):
    def predict(self, prompt: str) -> str:
        start = time.time()
        result = super().predict(prompt)
        elapsed = time.time() - start
        print(f"LLM call took {elapsed:.2f}s")
        return result
```

**Profile parsing:**
```python
import cProfile
import pstats

profiler = cProfile.Profile()
profiler.enable()

# Your code here
agent = AttributeAgent.from_prompt_and_parsers(...)
for _ in range(5):
    action = agent.select_action()
    agent.step(action, "test answer")

profiler.disable()
stats = pstats.Stats(profiler)
stats.sort_stats('cumulative')
stats.print_stats(20)  # Top 20 functions by time
```

---

## Advanced Topics

### Custom Belief State Operations

**Location:** belief_utils.py

**Add custom sampling:**
```python
def sample_diverse_states(
    belief_state: BeliefState,
    n_samples: int = 5,
    diversity_threshold: float = 0.3
) -> list[BeliefState]:
    """
    Sample N diverse belief states (different attribute combinations).
    """
    samples = []
    attempts = 0
    max_attempts = n_samples * 10

    while len(samples) < n_samples and attempts < max_attempts:
        candidate = sample_from_belief_state(belief_state)

        # Check diversity
        is_diverse = all(
            state_distance(candidate, existing) > diversity_threshold
            for existing in samples
        )

        if is_diverse:
            samples.append(candidate)

        attempts += 1

    return samples

def state_distance(state1: BeliefState, state2: BeliefState) -> float:
    """Compute distance between two belief states."""
    # Example: count different attribute values
    differences = 0
    total = 0

    for e1 in state1.all_entities:
        e2 = next((e for e in state2.all_entities if e.name == e1.name), None)
        if not e2:
            continue

        for a1 in e1.attributes:
            a2 = next((a for a in e2.attributes if a.name == a1.name), None)
            if not a2:
                continue

            # Get most likely values
            val1 = max(a1.value, key=lambda c: c.probability).name
            val2 = max(a2.value, key=lambda c: c.probability).name

            total += 1
            if val1 != val2:
                differences += 1

    return differences / total if total > 0 else 0
```

### Multi-Agent Collaboration

**Concept:** Use multiple agent types in sequence

```python
# Phase 1: Use LLMAgent for broad exploration
llm_agent = LLMAgent.from_prompt_and_parsers(...)
for _ in range(3):
    action = llm_agent.select_action()
    answer = get_user_answer(action)
    llm_agent.step(action, answer)

# Phase 2: Use BinaryAgent for refinement
binary_agent = BinaryAgent(
    belief_state=llm_agent.belief_state,
    config=BinaryAgentConfig()
)
for _ in range(5):
    action = binary_agent.select_action()
    answer = get_user_answer(action)
    binary_agent.step(action, answer)

# Final state has both broad coverage and precise details
final_state = binary_agent.belief_state
```

### Prompt Optimization

**Experiment with prompt variations:**
```python
# In prompts.py, create variations
entity_parser_prompt_v1 = "..."  # Original
entity_parser_prompt_v2 = "..."  # Experiment

# A/B test
class ExperimentalEntityParser(EntityParser):
    def __init__(self, llm: LLM, prompt_version: int = 1):
        super().__init__(llm)
        self.prompt_version = prompt_version

    def parse(self, prompt: str) -> list[Entity]:
        if self.prompt_version == 2:
            # Use experimental prompt
            parser_prompt = entity_parser_prompt_v2
        else:
            parser_prompt = entity_parser_prompt_v1

        # ... rest of parsing logic
```

---

## Quick Reference: File Responsibility

| File | Primary Responsibility | Modify When |
|------|----------------------|-------------|
| `agent_classes.py` | Agent behavior | Changing question selection, agent types |
| `data_classes.py` | Data structures | Adding fields, new data types |
| `llm_parser.py` | LLM output parsing | Changing LLM interactions, output formats |
| `prompts.py` | Prompt templates | Tuning LLM behavior, new tasks |
| `utility_classes.py` | LLM/ImageGen wrappers | Changing model IDs, API integration |
| `belief_utils.py` | State operations | Adding state manipulation functions |
| `belief_metrics.py` | Evaluation | Adding new metrics |
| `image_utils.py` | Image processing | Adding image manipulation functions |
| `setup.py` | Package config | Changing dependencies, metadata |

---

## Getting Help

### Internal Documentation
1. Read docstrings in source files (most functions have them)
2. Check UPDATES.md for current status and known issues
3. Review agent_demo.ipynb for working examples
4. See README.md for high-level overview

### External Resources
- **Paper:** https://arxiv.org/abs/2412.06771
- **Repository:** https://github.com/sphilius/proactive_t2i_agents
- **Contact:** quest-for-agency@google.com

### Debugging Workflow
1. Enable verbose mode
2. Print belief state JSON
3. Check LLM prompts and responses
4. Validate data structures
5. Use mock LLMs for isolated testing

---

## Summary for AI Assistants

**When working with this codebase:**

1. **Understand the flow:** Prompt → Parser → BeliefState → Agent → Action → Update → Repeat
2. **Respect serialization:** All dataclasses must remain JSON-serializable
3. **Type everything:** Use comprehensive type hints
4. **Test with mocks:** Create MockLLM for testing parser logic
5. **Watch for gotchas:** Normalize probabilities, lowercase entity names, handle LLM variability
6. **Follow conventions:** Prompts in prompts.py, verbose flag for debugging
7. **Check TODOs:** Known issues in agent_classes.py:67, utility_classes.py:20

**Most common modifications:**
- Changing question selection: agent_classes.py → select_action()
- Adding attributes: prompts.py → attribute_parser_prompt
- New agent type: Create new class following AttributeAgent pattern
- Evaluation metrics: belief_metrics.py

**Before making changes:**
- Read relevant code section
- Understand current behavior
- Plan backward compatibility
- Test with agent_demo.ipynb

This is a research codebase with production-quality structure. Treat it with respect for its architectural decisions while being unafraid to experiment and improve it.
