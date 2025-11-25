# CLAUDE.md - AI Assistant Guide for PythonLearning

## Repository Overview

**Purpose**: A repository for learning Python programming, containing exercises, examples, and projects for educational purposes.

**Current State**: Early stage - repository structure is being established

**Main Branch**: `main`

## Repository Structure

As this repository grows, it should follow this recommended structure:

```
PythonLearning/
├── README.md                 # Repository introduction
├── CLAUDE.md                 # This file - AI assistant guidelines
├── basics/                   # Python fundamentals
│   ├── variables/
│   ├── data_types/
│   ├── control_flow/
│   └── functions/
├── intermediate/             # Intermediate topics
│   ├── oop/
│   ├── file_handling/
│   ├── modules/
│   └── error_handling/
├── advanced/                 # Advanced topics
│   ├── decorators/
│   ├── generators/
│   ├── context_managers/
│   └── metaclasses/
├── projects/                 # Practice projects
├── exercises/                # Coding exercises
├── solutions/                # Exercise solutions
├── notes/                    # Learning notes and documentation
├── resources/                # Additional learning resources
└── tests/                    # Unit tests for exercises
```

## Development Workflows

### Adding New Learning Content

1. **Create topic directory** in the appropriate level (basics/intermediate/advanced)
2. **Include README.md** in each topic directory explaining:
   - Learning objectives
   - Prerequisites
   - Key concepts
   - Additional resources
3. **Add example code** with clear comments and docstrings
4. **Create exercises** that reinforce the concepts
5. **Provide solutions** in the solutions/ directory
6. **Add tests** where applicable to verify solutions

### Git Workflow

- **Development Branch**: Always work on feature branches starting with `claude/`
- **Commit Messages**: Use clear, descriptive messages
  - `add: [topic] introduction and examples`
  - `update: [topic] exercises with additional challenges`
  - `fix: [topic] correct syntax error in example`
  - `docs: update [topic] README with clarifications`
- **Before Committing**: Review all changes for accuracy and clarity
- **Push**: Use `git push -u origin <branch-name>` for new branches

### Code Review Checklist

Before committing Python learning content:

- [ ] Code follows PEP 8 style guidelines
- [ ] Examples are correct and tested
- [ ] Comments explain the "why" not just the "what"
- [ ] Docstrings follow Google or NumPy style
- [ ] No sensitive information or credentials
- [ ] Exercises have clear instructions
- [ ] Solutions are in the correct directory
- [ ] README files are updated

## Python Coding Conventions

### Style Guidelines

- **Follow PEP 8**: Python's official style guide
- **Line length**: Maximum 79 characters for code, 72 for comments
- **Indentation**: 4 spaces (no tabs)
- **Naming conventions**:
  - `snake_case` for functions and variables
  - `PascalCase` for classes
  - `UPPER_CASE` for constants
  - `_leading_underscore` for internal/private

### Documentation Standards

**Module Docstrings**:
```python
"""Brief description of module.

Longer description if needed, explaining the purpose
and usage of this module.
"""
```

**Function Docstrings**:
```python
def example_function(param1, param2):
    """Brief description of function.

    Args:
        param1 (type): Description of param1
        param2 (type): Description of param2

    Returns:
        type: Description of return value

    Examples:
        >>> example_function(1, 2)
        3
    """
```

**Class Docstrings**:
```python
class ExampleClass:
    """Brief description of class.

    Longer description explaining the purpose and usage.

    Attributes:
        attr1 (type): Description of attr1
        attr2 (type): Description of attr2
    """
```

### Comments for Learning Content

Since this is a learning repository, comments should be:

- **Educational**: Explain concepts clearly for learners
- **Detailed**: More verbose than production code
- **Progressive**: Start simple, add complexity gradually
- **Inclusive**: Assume minimal prior knowledge for basics

Example:
```python
# List comprehension - a concise way to create lists
# Format: [expression for item in iterable if condition]
# This is more Pythonic than using a for loop
squares = [x**2 for x in range(10) if x % 2 == 0]
# Result: [0, 4, 16, 36, 64] - squares of even numbers from 0-9
```

## AI Assistant Guidelines

### When Creating New Content

1. **Research First**: Check existing content to avoid duplication
2. **Plan Structure**: Use TodoWrite to plan multi-step content creation
3. **Progressive Complexity**: Start simple, build incrementally
4. **Include Examples**: Every concept should have working examples
5. **Add Exercises**: Reinforce learning with practice problems
6. **Provide Solutions**: Include well-documented solutions
7. **Test Everything**: Run all code to ensure it works

### When Updating Content

1. **Read Existing Files**: Always read before modifying
2. **Maintain Consistency**: Match existing style and structure
3. **Preserve Intent**: Understand the learning objective
4. **Improve Clarity**: Make explanations clearer, not just different
5. **Version Awareness**: Note Python version requirements if applicable

### When Answering Questions

1. **Locate Relevant Content**: Search existing materials first
2. **Provide Context**: Reference specific files and line numbers
3. **Suggest Exercises**: Point to related practice problems
4. **Explain Thoroughly**: Remember this is for learning
5. **Offer Resources**: Link to additional materials when helpful

### Code Quality Standards

- **Correctness**: All code must run without errors
- **Best Practices**: Demonstrate Pythonic idioms
- **Security**: Never include vulnerable code patterns
- **Simplicity**: Prefer clarity over cleverness
- **Comments**: Explain concepts, not obvious syntax

### Common Pitfalls to Avoid

- Don't use deprecated Python features
- Don't assume advanced knowledge in basics/
- Don't create exercises without solutions
- Don't commit untested code
- Don't mix Python 2 and Python 3 syntax
- Don't include overly complex examples for beginners
- Don't forget to update README files

## Testing Standards

### For Exercise Solutions

```python
# Use unittest or pytest
import unittest

class TestSolution(unittest.TestCase):
    def test_basic_case(self):
        """Test basic functionality."""
        result = function_to_test(input_value)
        self.assertEqual(result, expected_value)

    def test_edge_case(self):
        """Test edge cases."""
        result = function_to_test(edge_input)
        self.assertEqual(result, edge_expected)
```

### Test Organization

- Place tests in `tests/` directory
- Name test files: `test_[topic].py`
- Include docstrings explaining what is tested
- Test both success and failure cases
- Test edge cases and boundary conditions

## File Organization Best Practices

### Topic Directories

Each topic should include:

```
topic_name/
├── README.md           # Topic introduction and objectives
├── 01_introduction.py  # Basic introduction with examples
├── 02_examples.py      # Additional examples
├── 03_exercises.py     # Practice exercises
└── notes.md            # Additional notes or theory
```

### README Template for Topics

```markdown
# [Topic Name]

## Learning Objectives

- Objective 1
- Objective 2
- Objective 3

## Prerequisites

- Prerequisite 1
- Prerequisite 2

## Key Concepts

Brief explanation of main concepts

## Examples

See `01_introduction.py` for basic examples

## Exercises

Practice problems in `03_exercises.py`

## Solutions

Solutions available in `/solutions/[topic_name]/`

## Additional Resources

- [Resource 1](url)
- [Resource 2](url)
```

## Python Version

- **Target Version**: Python 3.8+ (specify in code if using newer features)
- **Compatibility**: Note any version-specific features in comments
- **Type Hints**: Encourage use of type hints for educational value

## Resource Management

### External Dependencies

- Prefer standard library when possible
- Document any required packages in requirements.txt
- Explain why external packages are needed
- Pin versions for reproducibility

### Data Files

- Store sample data in `resources/data/`
- Use relative paths in examples
- Keep file sizes small (< 1MB)
- Document data sources and licenses

## Common Learning Patterns

### Concept Introduction Pattern

1. Explain the concept clearly
2. Show syntax and basic usage
3. Provide simple examples
4. Demonstrate practical applications
5. Highlight common mistakes
6. Offer exercises for practice

### Example Code Pattern

```python
"""
Topic: [Topic Name]
Concept: [Specific Concept]

This example demonstrates [what it demonstrates]
"""

# Step 1: Basic usage
# [Explanation]
basic_example = "code here"

# Step 2: More complex usage
# [Explanation]
complex_example = "code here"

# Step 3: Practical application
# [Explanation]
practical_example = "code here"

# Common mistakes to avoid:
# - Mistake 1
# - Mistake 2
```

## Commit Workflow for AI Assistants

When making changes:

1. **Plan**: Use TodoWrite for multi-step changes
2. **Explore**: Read existing content first
3. **Implement**: Make changes following conventions
4. **Test**: Run code to verify correctness
5. **Review**: Check all changes meet quality standards
6. **Commit**: Use clear, descriptive commit messages
7. **Push**: Push to the designated branch

## Questions to Ask Before Changes

- Is this appropriate for the target skill level?
- Does this follow Python best practices?
- Are explanations clear for learners?
- Have I tested this code?
- Does this duplicate existing content?
- Are there exercises to reinforce learning?
- Is documentation updated?

## Additional Notes

- This is a **learning repository** - prioritize clarity over brevity
- Code should be **exemplary** - demonstrate best practices
- **Mistakes are teaching opportunities** - document common errors
- **Encourage exploration** - suggest variations and experiments
- **Build confidence** - start simple and progress gradually

## Useful Commands

```bash
# Run a Python file
python3 filename.py

# Run tests
python3 -m pytest tests/

# Check code style
python3 -m pycodestyle filename.py

# Run interactive Python
python3

# Check Python version
python3 --version
```

## Future Considerations

As the repository grows:

- Add `requirements.txt` for dependencies
- Consider adding `.gitignore` for Python
- Add `CONTRIBUTING.md` for contributors
- Consider GitHub Actions for automated testing
- Create a `setup.py` if developing packages
- Add `.editorconfig` for consistent formatting

---

**Last Updated**: 2025-11-25
**Repository Status**: Initial setup phase
**Python Version**: 3.8+
