# Calculator API Contract

**Version**: 1.0.0
**Date**: 2025-12-19

## Overview

This document defines the API contract for the Python Calculator functions. Since this is a library-style calculator with CLI interface, the "API" refers to the public functions that can be called programmatically.

## Core Functions

### validate_input(input: str) -> decimal.Decimal

**Purpose**: Validates and converts string input to Decimal
**Parameters**:
- `input` (str): String representation of number

**Returns**:
- `decimal.Decimal`: Validated decimal value

**Raises**:
- `ValueError`: If input cannot be parsed as a number
- `decimal.InvalidOperation`: If input contains invalid characters

**Examples**:
```python
validate_input("5")      # Returns Decimal('5')
validate_input("-3.14")  # Returns Decimal('-3.14')
validate_input("abc")    # Raises ValueError
```

### add(a: decimal.Decimal, b: decimal.Decimal) -> decimal.Decimal

**Purpose**: Adds two decimal numbers
**Parameters**:
- `a` (Decimal): First operand
- `b` (Decimal): Second operand

**Returns**:
- `Decimal`: Sum of a and b

**Constraints**: None (always succeeds for valid Decimal inputs)

### subtract(a: decimal.Decimal, b: decimal.Decimal) -> decimal.Decimal

**Purpose**: Subtracts b from a
**Parameters**:
- `a` (Decimal): Minuend
- `b` (Decimal): Subtrahend

**Returns**:
- `Decimal`: Result of a - b

**Constraints**: None (always succeeds for valid Decimal inputs)

### multiply(a: decimal.Decimal, b: decimal.Decimal) -> decimal.Decimal

**Purpose**: Multiplies two decimal numbers
**Parameters**:
- `a` (Decimal): First factor
- `b` (Decimal): Second factor

**Returns**:
- `Decimal`: Product of a and b

**Constraints**: None (always succeeds for valid Decimal inputs)

### divide(a: decimal.Decimal, b: decimal.Decimal) -> decimal.Decimal

**Purpose**: Divides a by b
**Parameters**:
- `a` (Decimal): Dividend
- `b` (Decimal): Divisor

**Returns**:
- `Decimal`: Result of a / b

**Raises**:
- `decimal.DivisionByZero`: If b is zero

**Constraints**:
- b must not be zero

## CLI Interface Contract

### Main Application Flow

1. **Start**: Display welcome message and instructions
2. **Input Loop**:
   - Prompt for first number
   - Validate and convert to Decimal
   - Prompt for operation (+, -, *, /)
   - Validate operation
   - Prompt for second number
   - Validate and convert to Decimal
   - Perform calculation
   - Display result or error
3. **Repeat**: Ask if user wants another calculation
4. **Exit**: Clean termination

### Input Formats

**Numbers**:
- Integers: `5`, `-42`, `0`
- Decimals: `3.14`, `-0.001`, `100.50`
- Scientific notation: `1.23e-4`, `1E10` (optional)

**Operations**:
- Symbols: `+`, `-`, `*`, `/`
- Text: `add`, `sub`, `mul`, `div` (case insensitive)

### Output Format

**Successful Calculation**:
```
Result: 8.14
```

**Error Messages**:
```
Error: Invalid number format. Please enter a valid number.
Error: Cannot divide by zero.
```

**Prompt Messages**:
```
Enter first number: 5
Enter operation (+, -, *, /): *
Enter second number: 2.5
Result: 12.50

Another calculation? (y/n): y
```

## Error Handling Contract

### Error Types

1. **Input Validation Errors**:
   - `ValueError`: Invalid number format
   - `KeyError`: Invalid operation symbol

2. **Calculation Errors**:
   - `decimal.DivisionByZero`: Division by zero attempt

3. **System Errors**:
   - `KeyboardInterrupt`: User aborts with Ctrl+C
   - `EOFError`: End of input stream

### Error Recovery

- All errors are caught and displayed as user-friendly messages
- After any error, user can retry the current step
- No error causes application termination except KeyboardInterrupt

## Performance Contract

### Response Time
- All operations must complete within 5 seconds
- Simple arithmetic typically completes in <1ms
- Even with Decimal precision, operations complete in <10ms

### Memory Usage
- Constant memory usage regardless of input size
- No memory leaks or growing memory footprint
- Each Decimal instance uses ~72 bytes

### Precision
- Default Decimal precision: 28 decimal places
- Configurable via `decimal.getcontext().prec`
- No floating-point rounding errors

## Testing Contract

### Unit Tests Coverage
- 100% line coverage for all public functions
- Edge case testing for all operations
- Error path testing
- Boundary value testing

### Test Categories
1. **Happy Path Tests**: Valid inputs and expected results
2. **Error Path Tests**: Invalid inputs and error handling
3. **Boundary Tests**: Extreme values (very large/small numbers)
4. **Precision Tests**: Verify decimal accuracy
5. **Integration Tests**: End-to-end CLI flows