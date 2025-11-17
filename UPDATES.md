# Repository Status Report: Proactive T2I Agents

**Last Updated:** November 17, 2025
**Status:** Pre-Alpha (v0.0.1)
**Branch:** claude/document-repo-status-01ScMpdvSmdq8Sfck3RXrd6a

---

## Executive Summary

This repository implements the research presented in "Proactive Agents for Multi-Turn Text-to-Image Generation Under Uncertainty" (arXiv:2412.06771). The system addresses prompt underspecification in text-to-image generation by using proactive AI agents that ask clarification questions when uncertain about user intent. The codebase is functionally complete for research purposes, with a few identified areas for enhancement.

**Key Achievement:** 2x higher VQAScore than single-turn generation across three benchmarks (DesignBench, COCO, ImageInWords), with 90%+ user satisfaction.

---

## Repository Purpose

### Primary Objectives

1. **Solve Prompt Underspecification**: Enable users to create precise images without mastering complex prompting techniques
2. **Multi-Turn Dialog**: Implement agents that proactively ask clarifying questions about ambiguous aspects
3. **Interpretable Belief Graphs**: Provide visual scene graph representations that users can edit directly
4. **Research Validation**: Demonstrate effectiveness across multiple benchmarks and user studies

### Target Use Cases

- Interactive text-to-image workflows where user intent is initially unclear
- Design applications requiring iterative refinement
- Accessibility tools for users unfamiliar with prompt engineering
- Research on human-AI collaboration in creative tasks

---

## Repository Contents

### Code Structure (2,964 lines of Python)

```
proactive_t2i_agents/
├── agent/                          # Core implementation (10 modules)
│   ├── agent_classes.py            # 4 agent types (1,094 lines)
│   ├── data_classes.py             # Data structures (262 lines)
│   ├── llm_parser.py               # LLM output parsing (364 lines)
│   ├── prompts.py                  # Prompt templates (760 lines)
│   ├── utility_classes.py          # LLM/ImageGen wrappers (99 lines)
│   ├── belief_utils.py             # Belief operations (243 lines)
│   ├── belief_metrics.py           # Evaluation metrics (78 lines)
│   └── image_utils.py              # Image processing (63 lines)
├── designbench/                    # Benchmark dataset (30 images)
├── agent_demo.ipynb                # Interactive Colab demo
└── setup.py                        # Package configuration
```

### Key Components

1. **Agent Implementations** (agent_classes.py)
   - `AttributeAgent`: Heuristic-based question selection
   - `BinaryAgent`: Yes/no questions with probability updates
   - `BeliefAgent`: LLM-driven action selection
   - `LLMAgent`: Extended agent with full conversation history

2. **Data Structures** (data_classes.py)
   - `Entity`: Objects in the scene (explicit/implicit/background)
   - `Attribute`: Properties with probability distributions
   - `Relation`: Spatial relationships between entities
   - `BeliefState`: Complete scene graph representation
   - `Candidate`: Possible values with probabilities

3. **LLM Parsers** (llm_parser.py)
   - `EntityParser`: Extract entities from prompts
   - `AttributeParser`: Identify entity attributes
   - `RelationParser`: Parse spatial relationships
   - `ActionParser`: Decide next question
   - `AnswerParser`: Simulate user responses

4. **Infrastructure**
   - Vertex AI integration (Gemini 1.5 Pro, Imagen 3.0)
   - JSON serialization for state persistence
   - Tenacity-based retry logic for robustness
   - Comprehensive prompt engineering system

---

## What's Been Done

### Completed Features (December 2024 - May 2025)

#### ✅ Core Agent System
- [x] Multiple agent strategies implemented (heuristic, binary, LLM-based)
- [x] Belief state construction from natural language prompts
- [x] Multi-turn dialog management with history tracking
- [x] Importance scoring for entities, attributes, and relations
- [x] Probability distribution tracking and updates
- [x] Entity type classification (explicit/implicit/background)

#### ✅ LLM Integration
- [x] Google Vertex AI integration (Gemini 1.5 Pro)
- [x] Imagen 3.0 image generation support
- [x] Sophisticated prompt templates (760 lines)
- [x] LLM output parsing with robust error handling
- [x] Retry logic for API failures

#### ✅ Belief State Management
- [x] Scene graph representation (entities + attributes + relations)
- [x] JSON serialization/deserialization
- [x] State updates based on user answers
- [x] Confidence checking (is_confident function)
- [x] Sample generation from distributions
- [x] Deterministic state extraction (most likely values)

#### ✅ Evaluation Framework
- [x] Automated answer simulation
- [x] Negative log-likelihood metrics
- [x] DesignBench dataset with 30 curated examples
- [x] Support for COCO and ImageInWords benchmarks

#### ✅ Documentation & Distribution
- [x] Apache 2.0 license for code
- [x] CC-BY 4.0 for data and documentation
- [x] Interactive Colab demo notebook
- [x] Comprehensive README with examples
- [x] setup.py for pip installation
- [x] CONTRIBUTING.md guidelines

### Development Timeline

| Date | Milestone |
|------|-----------|
| Dec 27, 2024 | Initial repository setup, license, prompt data |
| Jan 3, 2025 | Major agent code implementation |
| Jan 6-7, 2025 | README documentation |
| Jan 20, 2025 | Agent demo Colab added |
| May 21, 2025 | Package infrastructure (setup.py, __init__.py) |

---

## What's Worked

### Technical Successes

1. **Modular Architecture**: Clean separation between agents, parsers, data structures, and prompts enables easy experimentation
2. **Multiple Agent Strategies**: Provides flexibility for different use cases (speed vs. quality)
3. **Type Safety**: Comprehensive type hints improve code maintainability
4. **State Persistence**: JSON serialization enables pausing/resuming conversations
5. **Robust LLM Handling**: Tenacity retry logic handles API failures gracefully
6. **Interpretability**: Belief graphs provide transparent view of agent understanding

### Research Validation

1. **Performance Gains**: 2x VQAScore improvement over single-turn baselines
2. **User Satisfaction**: 90%+ of users found agents and belief graphs helpful
3. **Multi-Dataset Success**: Validated on DesignBench, COCO, and ImageInWords
4. **Paper Publication**: Successfully published on arXiv (2412.06771)

### Engineering Quality

1. **Dataclass Design**: Clean, serializable data structures
2. **Comprehensive Prompting**: 760 lines of carefully engineered prompts
3. **Error Handling**: Graceful degradation with LLM parsing failures
4. **Extensibility**: Easy to add new agent types or parser strategies

---

## What's Not Working

### Known Issues

#### 1. Relation Regeneration (Priority: Medium)
**Location:** agent_classes.py:67
**Issue:** `TODO: Regenerate relations based on the new information.`

```python
# In get_belief_state_from_prompt_and_info()
# Currently only regenerates entity attributes, not relations
```

**Impact:** When belief state is updated with new information, spatial relationships between entities remain static even though entity properties may have changed.

**Workaround:** Initial relation parsing is complete; issue only affects dynamic updates during conversation.

#### 2. Hardcoded Project ID (Priority: High)
**Location:** utility_classes.py:20
**Issue:** Test project ID `515501733151` is hardcoded in production code

```python
# Current:
vertexai.init(project='515501733151', location='us-central1')

# Should be:
# vertexai.init(project='<YOUR_PROJECT_ID>', location='us-central1')
```

**Impact:** Users must manually edit code to use their own Google Cloud project.

**Fix Required:** Make project_id a required parameter or environment variable.

#### 3. Parallel Processing Disabled (Priority: Low)
**Location:** llm_parser.py:358
**Issue:** `raise ValueError('Parallel processing is not supported in third party.')`

**Impact:** Attribute generation runs sequentially, slower than potential parallel execution.

**Context:** Feature exists in config but throws error when enabled. Likely a trade-off for code simplification in public release.

#### 4. Relation Handling in Agent Selection (Priority: Low)
**Issue:** Relations not fully integrated into AttributeAgent.select_action() logic

**Impact:** Agent may not ask optimal questions about spatial relationships between entities.

**Scope:** Primarily affects AttributeAgent; other agent types handle this differently.

#### 5. Agent Termination Logic (Priority: Low)
**Issue:** `self_termination` config exists but appears underutilized

**Impact:** Agents typically require external stopping rather than self-determining when conversation is complete.

**Potential Enhancement:** Could implement confidence-based stopping criteria.

---

## What's Left To Do

### Critical (Pre-Release)

1. **[ ] Parameterize Project ID**
   - Remove hardcoded project ID from utility_classes.py
   - Accept as initialization parameter or environment variable
   - Update demo notebook to show configuration
   - Add validation for missing credentials

2. **[ ] Complete Relation Regeneration**
   - Implement relation updates in get_belief_state_from_prompt_and_info()
   - Test with scenarios where spatial relationships change
   - Add unit tests for relation update logic

### High Priority (Enhancement)

3. **[ ] Add Configuration Management**
   - Create config.py or use environment variables
   - Support multiple LLM backends (not just Vertex AI)
   - Allow custom model IDs without code changes
   - Add configuration validation

4. **[ ] Improve Error Handling**
   - Add specific exception types for parser failures
   - Provide better error messages for common misconfigurations
   - Handle edge cases in entity/attribute parsing
   - Add logging for debugging

5. **[ ] Expand Testing**
   - Add unit tests for core components
   - Test serialization/deserialization edge cases
   - Validate parser robustness with adversarial inputs
   - Add integration tests for full dialog flows

### Medium Priority (Usability)

6. **[ ] Enhanced Documentation**
   - Add API reference documentation
   - Create architecture diagrams
   - Provide more code examples
   - Document common troubleshooting scenarios

7. **[ ] Parallel Processing Support**
   - Either fully implement parallel attribute generation
   - Or remove the config option and error message
   - Document performance implications

8. **[ ] Self-Termination Logic**
   - Implement confidence-based stopping criteria
   - Add configurable turn limits
   - Detect when user intent is fully specified
   - Provide clear termination signals to calling code

### Low Priority (Nice-to-Have)

9. **[ ] Multi-Backend Support**
   - Support OpenAI, Anthropic, or other LLM providers
   - Abstract away Vertex AI dependencies
   - Allow mixing different models for different tasks

10. **[ ] Visualization Tools**
    - Generate visual belief graph diagrams
    - Interactive HTML visualization of scene graphs
    - Diff viewer for belief state changes

11. **[ ] Performance Optimization**
    - Cache LLM responses for identical inputs
    - Batch API calls where possible
    - Profile and optimize parser performance

12. **[ ] Extended Datasets**
    - Expand DesignBench with more examples
    - Add specialized domain datasets (medical, architecture, etc.)
    - Include benchmark scripts for automated evaluation

---

## What To Do Next

### Immediate Actions (Next 1-2 Weeks)

#### 1. Fix Critical Issues
**Goal:** Make repository immediately usable by external users

- [ ] **Day 1-2:** Parameterize project ID
  - Create `AgentConfig` or `SystemConfig` class
  - Update utility_classes.py to accept config
  - Modify demo notebook to show proper setup
  - Add validation and helpful error messages

- [ ] **Day 3-4:** Complete relation regeneration
  - Implement TODO in agent_classes.py:67
  - Add relation parser call in get_belief_state_from_prompt_and_info()
  - Test with complex spatial relationship scenarios

- [ ] **Day 5:** Update documentation
  - Add setup instructions with credential configuration
  - Document all required environment variables
  - Create troubleshooting section in README

#### 2. Improve Developer Experience
**Goal:** Lower barrier to entry for researchers

- [ ] **Week 2:** Add comprehensive examples
  - Create examples/ directory with common scenarios
  - Add "Getting Started" tutorial
  - Document typical usage patterns
  - Include error handling examples

#### 3. Quality Assurance
**Goal:** Ensure reliability for research use

- [ ] **Week 2:** Add basic testing
  - Unit tests for data_classes serialization
  - Parser validation tests
  - Mock LLM tests for agent behavior
  - CI/CD setup (if applicable)

### Short-Term Goals (Next 1-2 Months)

1. **Expand Testing Coverage**
   - Achieve 80%+ code coverage
   - Add edge case tests
   - Test with diverse prompt types

2. **Performance Benchmarking**
   - Measure latency for different agent types
   - Document API cost implications
   - Optimize prompt lengths where possible

3. **Community Feedback Integration**
   - Monitor GitHub issues
   - Address common user problems
   - Consider feature requests

4. **Documentation Expansion**
   - Add architecture decision records (ADRs)
   - Create video walkthrough
   - Write technical blog post

### Long-Term Vision (3-6 Months)

1. **Multi-Backend Support**
   - Abstract LLM provider interface
   - Support local models (LLaMA, Mistral)
   - Add support for other cloud providers

2. **Advanced Features**
   - Streaming responses for real-time interaction
   - Multi-modal input (image + text prompts)
   - User preference learning across sessions

3. **Production Readiness**
   - Add comprehensive logging
   - Implement telemetry (optional)
   - Create deployment guides (Docker, K8s)
   - Security audit

4. **Research Extensions**
   - Support for video generation
   - 3D scene generation
   - Multi-image consistency

---

## Recommended Workflow

### For New Contributors

1. **Setup Environment**
   ```bash
   git clone https://github.com/sphilius/proactive_t2i_agents.git
   cd proactive_t2i_agents
   pip install -e .
   ```

2. **Configure Credentials**
   - Set up Google Cloud project
   - Enable Vertex AI API
   - Update project_id in utility_classes.py (temporary until parameterization)

3. **Run Demo**
   - Open agent_demo.ipynb in Colab
   - Follow interactive examples
   - Experiment with different prompts

4. **Make Changes**
   - Create feature branch
   - Implement changes with tests
   - Update documentation
   - Submit PR with clear description

### For Researchers

1. **Baseline Experiment**
   - Use DesignBench dataset
   - Run AttributeAgent with default config
   - Measure VQAScore, conversation length, user satisfaction

2. **Custom Dataset**
   - Create JSON with prompts following designbench format
   - Add reference images if available
   - Define evaluation metrics

3. **Agent Experimentation**
   - Try different agent types (Attribute, Binary, Belief, LLM)
   - Adjust importance scoring weights
   - Modify parser prompts for domain-specific vocabulary

4. **Analysis**
   - Use belief_metrics.py for quantitative evaluation
   - Serialize conversation logs for qualitative analysis
   - Compare against single-turn baselines

---

## Success Metrics

### Technical Metrics
- [ ] Zero hardcoded credentials in repository
- [ ] All TODOs resolved or documented as future work
- [ ] 80%+ code coverage with tests
- [ ] <2s average response time for agent actions

### Research Metrics
- [ ] Reproducible results matching paper (2x VQAScore improvement)
- [ ] Successfully run on all three benchmarks
- [ ] Clear documentation of hyperparameters

### Community Metrics
- [ ] 10+ external contributors
- [ ] 100+ GitHub stars
- [ ] 5+ research papers citing this work
- [ ] Active community discussions/issues

---

## Contact & Resources

**Repository:** https://github.com/sphilius/proactive_t2i_agents
**Paper:** https://arxiv.org/abs/2412.06771
**Email:** quest-for-agency@google.com
**License:** Apache 2.0 (code), CC-BY 4.0 (data)

**Key Contributors:**
- Meera Hahn (Google DeepMind)
- Zi Wang (Google DeepMind)
- Nithish Kannen (Google DeepMind)
- Wenjun Zeng, Rich Galt, Kartikeya Badola, Been Kim

---

## Conclusion

This repository represents a significant contribution to human-AI collaboration in creative tasks. The core functionality is complete and validated through peer-reviewed research. The primary next steps involve configuration improvements for easier adoption and completing minor TODOs. The codebase is well-structured, maintainable, and ready for community contributions.

The proactive agent approach demonstrates how AI systems can move beyond passive generation to active collaboration, reducing user frustration and improving output quality. With the recommended enhancements, this codebase can become the standard reference implementation for multi-turn text-to-image generation.
