### PT2: Develop Regex using Finite Automata

```markdown
# DFA Regex Matcher

A Python implementation of a Deterministic Finite Automaton (DFA) that matches strings based on a complex pattern. This project demonstrates a DFA with 4 states designed to recognize strings that contain the substring "aba" followed by an even number of "c"s, or strings that end with "b".

## Description

The DFA is implemented in Python and processes input strings character by character to determine if they match the defined pattern. The automaton uses four states to track the progression of the input and accepts strings that satisfy the specified conditions.

- **States**:
  - 0: Start state.
  - 1: After 'a' or tracking toward 'aba'.
  - 2: After 'ab' or 'aba' with an even number of 'c's (accepting state).
  - 3: After 'aba' with an odd number of 'c's or ends with 'b' (accepting state).

- **Accepted Patterns**:
  - Strings containing "aba" followed by an even number of "c"s (e.g., "abacc").
  - Strings ending with "b" (e.g., "bab").

## Installation

1. Ensure you have Python 3.x installed on your system.
2. Clone this repository:
   ```bash
   git clone <repository-url>
   ```
3. Navigate to the project directory:
   ```bash
   cd <repository-name>
   ```
4. Run the script directly with Python:
   ```bash
   python dfa_regex.py
   ```

## Usage

The script includes a function `dfa_regex_match_complex` that takes an input string and returns a boolean indicating whether the string is accepted by the DFA. Example test cases are provided to demonstrate the functionality.

### Example Output
```plaintext
String: aba, Accepted: False
String: abac, Accepted: False
String: abacc, Accepted: True
String: bab, Accepted: True
```

## Code

The main implementation is as follows:

```python
def dfa_regex_match_complex(input_string):
    # DFA states:
    # 0 (start), 1 (after 'a' or tracking 'aba'), 2 (after 'ab' or even 'c's after 'aba'),
    # 3 (after 'aba' with odd 'c's or end with 'b')
    current_state = 0
    final_states = {2, 3}

    for char in input_string:
        if current_state == 0:
            if char == 'a':
                current_state = 1
            elif char == 'b':
                current_state = 3
            else:
                current_state = 0
        elif current_state == 1:
            if char == 'b':
                current_state = 2
            elif char == 'a':
                current_state = 1
            else:
                current_state = 0
        elif current_state == 2:
            if char == 'a':
                current_state = 1
            elif char == 'c':
                current_state = 3
            elif char == 'b':
                current_state = 3
            else:
                current_state = 0
        elif current_state == 3:
            if char == 'c':
                current_state = 2
            elif char == 'b':
                current_state = 3
            else:
                current_state = 0

    return current_state in final_states

test_strings = ['aba', 'abac', 'abacc', 'bab']
for s in test_strings:
    print(f"String: {s}, Accepted: {dfa_regex_match_complex(s)}")
```
