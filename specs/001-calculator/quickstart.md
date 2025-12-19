# Quick Start Guide: Python Calculator

**Purpose**: Get the Python Calculator running quickly
**Audience**: Developers setting up the calculator for the first time

## Prerequisites

- Python 3.8 or higher installed
- Basic understanding of command line
- Text editor or IDE

## Setup Instructions

### 1. Clone the Repository
```bash
git clone <repository-url>
cd simple_calc
```

### 2. Verify Python Version
```bash
python --version
# Should show Python 3.8.x or higher
# OR
python3 --version
```

### 3. No External Dependencies Required
This calculator uses only Python's standard library. No `pip install` needed!

### 4. Run the Calculator
```bash
python src/calculator.py
# OR
python3 src/calculator.py
```

## Basic Usage

### Interactive Mode
```bash
$ python src/calculator.py

Welcome to Python Calculator!
Enter 'quit' or 'exit' to stop.

Enter first number: 5
Enter operation (+, -, *, /): *
Enter second number: 3.5
Result: 17.50

Another calculation? (y/n): n

Goodbye!
```

### Example Calculations

1. **Basic Addition**:
   - First number: `10`
   - Operation: `+`
   - Second number: `25`
   - Result: `35`

2. **Decimal Division**:
   - First number: `7`
   - Operation: `/`
   - Second number: `2`
   - Result: `3.5`

3. **Negative Numbers**:
   - First number: `-10`
   - Operation: `+`
   - Second number: `5`
   - Result: `-5`

4. **Error Handling**:
   - First number: `abc`
   - Result: `Error: Invalid number format`

## Development Setup

### Running Tests
```bash
# Run all tests
python -m unittest tests/

# Run specific test file
python -m unittest tests.test_calculator

# Run with verbose output
python -m unittest -v tests/
```

### Code Structure
```
src/
├── calculator.py    # Main calculator implementation
└── utils.py         # Utility functions (if needed)

tests/
├── test_calculator.py    # Unit tests for calculator functions
├── test_edge_cases.py    # Tests for edge cases
└── test_integration.py   # End-to-end tests
```

## Making Changes

### Adding New Operations
1. Add function to `calculator.py`:
```python
def power(a: Decimal, b: Decimal) -> Decimal:
    """Calculate a to the power of b"""
    return a ** b
```

2. Add tests in `test_calculator.py`:
```python
def test_power(self):
    self.assertEqual(power(Decimal('2'), Decimal('3')), Decimal('8'))
```

3. Update CLI interface to support new operation

### Running Tests Before Committing
```bash
# Ensure all tests pass
python -m unittest tests/

# Check code style (optional)
python -m flake8 src/ tests/
```

## Troubleshooting

### Common Issues

1. **"python: command not found"**
   - Solution: Use `python3` instead of `python`
   - Or add Python to your system PATH

2. **"ModuleNotFoundError: No module named 'decimal'"**
   - This should never happen as `decimal` is a standard library module
   - If it occurs, reinstall Python properly

3. **Tests failing**
   - Ensure you're running from repository root
   - Check Python version is 3.8+
   - Verify all files are present

### Getting Help

1. Check the test files for example usage
2. Read the full specification in `specs/001-calculator/spec.md`
3. Review the implementation plan in `specs/001-calculator/plan.md`

## Configuration Options

### Changing Decimal Precision
```python
# In calculator.py, before calculations:
from decimal import getcontext
getcontext().prec = 50  # Increase to 50 decimal places
```

### Custom Error Messages
Edit error messages in `calculator.py` to match your application's tone and style.

## Performance Tips

- The calculator is already optimized for performance
- For bulk calculations, consider using functions directly instead of CLI
- Decimal operations are slightly slower than float but provide better accuracy

## Contributing

When contributing:
1. Follow the existing code style
2. Add tests for new functionality
3. Update documentation as needed
4. Ensure all tests pass before submitting