# Data Model: Python Calculator

**Date**: 2025-12-19
**Feature**: 001-calculator

## Core Entities

### 1. Number (CalculationInput)

**Purpose**: Represents numeric input for calculations
**Type**: `decimal.Decimal`
**Attributes**:
- value: Decimal value with precision up to 28 places (Python default)
- is_valid: Boolean indicating if input is numeric

**Validation Rules**:
- Must be convertible from string representation
- Accepts integers, decimals, and negative numbers
- Rejects alphabetic characters and special symbols
- Multiple decimal points are invalid

**Examples**:
- Valid: "5", "-3.14", "0.001", "1000000"
- Invalid: "abc", "5.5.5", "", "1,000" (comma as decimal separator)

### 2. Operation

**Purpose**: Represents arithmetic operation type
**Type**: Enum (String)
**Values**:
- `+` or "add": Addition
- `-` or "subtract": Subtraction
- `*` or "multiply": Multiplication
- `/` or "divide": Division

**Validation Rules**:
- Must be one of the four supported operations
- Case insensitive for string inputs
- Symbol form preferred for brevity

### 3. CalculationResult

**Purpose**: Represents the output of a calculation
**Type**: Union[Decimal, str]
**Attributes**:
- value: Decimal result for successful calculations
- error: String error message for failed calculations
- success: Boolean flag indicating operation success

**Error Types**:
- Division by zero: "Cannot divide by zero"
- Invalid input: "Invalid number format"
- Overflow: "Number too large" (though Decimal handles very large numbers)

### 4. CalculationState

**Purpose**: Tracks current state in interactive mode
**Type**: Object
**Attributes**:
- current_result: Decimal value of last calculation
- awaiting_operand: Boolean indicating if next input should be second operand
- pending_operation: Operation to apply when second operand received

## Data Flow

```mermaid
graph TD
    A[User Input] --> B[validate_input]
    B --> C{Valid?}
    C -->|No| D[Error Message]
    C -->|Yes| E[Parse to Decimal]
    E --> F{Has pending operation?}
    F -->|No| G[Store as first operand]
    F -->|Yes| H[Execute calculation]
    H --> I{Success?}
    I -->|No| J[Display error]
    I -->|Yes| K[Store result]
    G --> L[Get operation from user]
    L --> M[Get second operand]
    M --> H
    K --> N[Display result]
```

## Precision Management

**Decimal Context Configuration**:
```python
from decimal import Decimal, getcontext
getcontext().prec = 28  # Default precision
getcontext().traps[DivisionByZero] = True
getcontext().traps[Overflow] = True
getcontext().traps[Underflow] = True
```

**Rounding Strategy**:
- Use `ROUND_HALF_EVEN` (banker's rounding) for financial accuracy
- Default Python Decimal rounding is appropriate

## Input Parsing

**Number Formats Supported**:
- Standard decimal notation: "123.456"
- Negative numbers: "-42"
- Whole numbers: "7"
- Scientific notation: "1.23e-4" (optional extension)

**Operation Formats**:
- Symbolic: "+", "-", "*", "/"
- Textual: "add", "sub", "mul", "div" (lowercase)

## Error Handling

**Validation Errors**:
- Empty input
- Non-numeric characters
- Invalid operation symbols
- Malformed numbers

**Calculation Errors**:
- Division by zero
- Precision overflow (extremely unlikely with Decimal)
- Invalid state (should not occur with proper validation)

## Memory Management

Since this is a stateless calculator with no persistence:
- No memory cleanup required
- Decimal objects are garbage collected when out of scope
- No memory leaks expected with proper implementation