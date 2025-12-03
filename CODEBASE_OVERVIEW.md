# Codebase Overview for Newcomers

## What This Project Does

This is a **Jupyter Notebook-based prompt engineering framework** that combines two powerful concepts:

1. **Metaprompt Technology** - Anthropic's approach to generating optimized prompt templates
2. **Bionic Reading** - A text formatting technique that enhances readability through strategic emphasis

The end result: You describe a task in plain English, get a professional-grade prompt template, execute it via the HeyData API, and receive output formatted for maximum readability.

---

## Project Structure

```
HeyDATA-Metaprompt-plus-BionicReading/
├── meta-prompt-anyLLM-BionicAnswer.ipynb   # Main implementation (all code lives here)
├── README.md                                # Setup instructions
├── LICENSE                                  # MIT License
└── CODEBASE_OVERVIEW.md                     # This file
```

---

## Part 1: The Metaprompt System

### What Problem Does It Solve?

The "blank page problem" - when you need to write a prompt for an AI but don't know where to start. The metaprompt generates structured, professional prompts from simple task descriptions.

### How It Works (3 Stages)

**Stage 1: The Metaprompt Template** (Cell 8)

The metaprompt is a ~460-line prompt that teaches Claude how to write good prompts. It contains 6 detailed examples covering:

| Example | Task Type | Key Technique |
|---------|-----------|---------------|
| 1 | FAQ Customer Support | Rule-based constraints, `<thinking>` tags |
| 2 | Sentence Comparison | Binary classification with clear format |
| 3 | Document Q&A | Quote extraction with citations |
| 4 | Math Tutoring | Socratic method with inner monologue |
| 5 | Function Calling | Structured API interaction |
| 6 | Code Transformation | Multi-step reasoning with tags |

**Stage 2: Task Processing** (Cells 11-14)

```python
TASK = "Your task description here"
VARIABLES = []  # Optional: specify variable names

# The task gets inserted into the metaprompt
prompt = metaprompt.replace("{{TASK}}", TASK)

# Claude generates a structured prompt template
message = CLIENT.messages.create(
    model="claude-3-opus-20240229",
    max_tokens=4096,
    messages=[...],
    temperature=0  # Deterministic output
)
```

**Stage 3: Extraction and Testing** (Cells 18-23)

The system extracts:
- Variable names using regex: `{[^}]+}`
- Instructions section from `<Instructions>` tags
- Clean prompt template ready for use

### Key Heuristics in the Metaprompt

1. **Variable Placement**: Long inputs (documents, code) should come BEFORE instructions
2. **Structured Output**: Use XML tags (`<thinking>`, `<answer>`, `<code>`) to organize responses
3. **Ask for Reasoning First**: Request justification before the final answer
4. **Minimal Variables**: Use the fewest, non-overlapping inputs needed
5. **Examples Over Rules**: Concrete examples teach better than abstract rules

---

## Part 2: Bionic Reading Implementation

### What Problem Does It Solve?

Information overload. When reading AI-generated text, your eyes can lose focus. Bionic reading emphasizes key portions of words to guide eye movement and improve comprehension.

### The Algorithm (Cell 24)

```python
class TextFormatters:
    class MarkDownFormatter:
        def bionic_reading(self, input_text):
            important_combinations = ["sh", "th", "ph", "qu", "ch", "ll", "rr", "ñ"]
            words = re.findall(r'\b[\w\'-]+\b|\S', input_text)

            formatted_words = []
            for word in words:
                if len(word) > 3:
                    if any(comb in word for comb in important_combinations):
                        # Rule 1: Emphasize phonetic combinations
                        formatted_word = re.sub(
                            r'(' + '|'.join(important_combinations) + r')',
                            r'**\1**', word
                        )
                    else:
                        # Rule 2: Emphasize first two + last letter
                        formatted_word = f"**{word[:2]}**{word[2:-1]}**{word[-1]}**"
                else:
                    # Rule 3: Emphasize entire short word
                    formatted_word = f"**{word}**"

                formatted_words.append(formatted_word)

            return " ".join(formatted_words)
```

### The Three Rules

| Rule | Condition | Action | Example |
|------|-----------|--------|---------|
| 1 | Word > 3 chars AND contains special combo | Bold the combo | "philosophy" → "**ph**iloso**ph**y" |
| 2 | Word > 3 chars, no special combo | Bold first 2 + last char | "reading" → "**re**adin**g**" |
| 3 | Word ≤ 3 chars | Bold entire word | "the" → "**the**" |

### Special Phonetic Combinations

```python
["sh", "th", "ph", "qu", "ch", "ll", "rr", "ñ"]
```

These are linguistically significant combinations that represent single phonemes or have special pronunciation rules across languages (English, Spanish).

---

## Part 3: The Integration Layer (HeyData API)

### Architecture (Cells 25-26)

```
┌─────────────────────────────────────────────────────────────────┐
│                      User Input                                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Metaprompt Generator                          │
│  • Takes task description                                        │
│  • Generates optimized prompt template                           │
│  • Uses Claude 3 Opus for generation                             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      HeyData API                                 │
│  • Executes prompts via https://heydata.org/api/v1/coreDATA     │
│  • Supports multiple LLMs (Claude Haiku default)                 │
│  • Provides DATA Skills (10 predefined capabilities)             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Bionic Reading Formatter                       │
│  • Transforms raw output to enhanced readability                 │
│  • Outputs Markdown for Jupyter display                          │
│  • Saves both versions to chatlog.txt                            │
└─────────────────────────────────────────────────────────────────┘
```

### Key Classes

| Class | Purpose | Key Methods |
|-------|---------|-------------|
| `HeyDataAPI` | API communication | `call_heydata_api()`, `execute_skill()` |
| `DataSkill` | Skill representation | Constructor with name + function |
| `UserProfile` | User preferences | `add_to_favorites()`, `get_favorites()` |
| `OutputProcessor` | Output handling | `process_user_input()`, `save_to_file()` |
| `TextFormatters.MarkDownFormatter` | Text formatting | `bionic_reading()` |

### Supported DATA Skills

```python
DATA_SKILLS = (
    "Email Campaign Generator",
    "Flexible Document Editor",
    "Get Webpage",
    "List Elaborator",
    "Make An Image",
    "Make Data Skill w/ Next Request",
    "Make Document",
    "Make Mindmap",
    "Produce Video",
    "Qualification Call Evaluator"
)
```

---

## Part 4: Overlap and Heuristics

### How Metaprompt and Bionic Reading Complement Each Other

| Aspect | Metaprompt | Bionic Reading | Synergy |
|--------|------------|----------------|---------|
| **Focus** | Input quality | Output quality | End-to-end UX |
| **Problem** | How to ask | How to read | Complete workflow |
| **Stage** | Before API call | After API response | Pipeline stages |
| **Technique** | Few-shot examples | Visual emphasis | Cognitive enhancement |

### Shared Design Philosophy

1. **Structure Matters**: Both use structured formats (XML tags / bold markers) to guide processing
2. **Chunking Information**: Metaprompt breaks tasks into steps; Bionic breaks text into visual anchors
3. **Cognitive Load Reduction**: Both reduce mental effort - one for writing prompts, one for reading responses
4. **Pattern Recognition**: Metaprompt uses pattern examples; Bionic uses visual patterns

### Practical Heuristics for Users

**When Using the Metaprompt:**
- Keep task descriptions under 2-3 sentences
- Let Claude infer variables unless you need specific names
- Use the generated prompt as a starting point, not final version
- Temperature=0 ensures reproducible outputs

**When Reading Bionic Output:**
- Don't focus on individual bold sections
- Let your eyes "flow" across the emphasized points
- Works best for longer text passages
- Rendered in Jupyter with `display(Markdown(...))`

**When Combining Both:**
1. Generate prompt template with metaprompt
2. Test with sample inputs
3. Execute via HeyData API
4. Read bionic-formatted response
5. Iterate on prompt template if needed

---

## Quick Start for Developers

### Running the Notebook

1. Open in Google Colab or Jupyter
2. Add your Anthropic API key in Cell 2:
   ```python
   ANTHROPIC_API_KEY = "your-key-here"
   ```
3. Define your task in Cell 11:
   ```python
   TASK = "Your task description"
   VARIABLES = []  # or specify: ["VAR1", "VAR2"]
   ```
4. Run all cells (`Runtime → Run all`)

### Key Code Locations

| Concept | Cell | Lines to Focus On |
|---------|------|-------------------|
| Metaprompt text | Cell 8 | Full metaprompt string |
| Task input | Cell 11 | `TASK` and `VARIABLES` |
| API call to generate prompt | Cell 14 | `CLIENT.messages.create()` |
| Prompt extraction | Cell 18 | `extract_between_tags()` |
| Bionic reading algorithm | Cell 24 | `bionic_reading()` method |
| HeyData API class | Cell 25 | `HeyDataAPI` class |
| Output processing | Cell 26 | `OutputProcessor` class |

### Extending the Code

**To add a new phonetic combination:**
```python
important_combinations = ["sh", "th", "ph", "qu", "ch", "ll", "rr", "ñ", "your_combo"]
```

**To change the LLM model:**
```python
# In Cell 2 for prompt generation:
MODEL_NAME = "claude-3-opus-20240229"  # or "claude-3-sonnet-..."

# In Cell 25 for API execution:
"model": "claude-3-haiku-20240229"  # change in data dict
```

**To modify emphasis rules:**
Edit the conditionals in `bionic_reading()` method - the `if len(word) > 3` threshold can be adjusted.

---

## Summary

This project creates a **closed-loop prompt engineering system**:

1. **Metaprompt** solves "what should I ask?" by generating professional prompts
2. **HeyData API** solves "how do I execute?" by providing LLM access
3. **Bionic Reading** solves "how do I read efficiently?" by enhancing output readability

The three components work together to lower the barrier for non-technical users to leverage AI effectively while maintaining high-quality interactions and readable outputs.
