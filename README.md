# Random Password Generator

A simple Python project that generates secure random passwords using letters, numbers, and symbols.

## Features
- User chooses password length
- Input validation with error handling
- Warns against insecure passwords shorter than 8 characters
- Uses uppercase, lowercase, digits, and special characters
- Loop-based interface until user exits

## Technologies Used
- Python 3
- `random`
- `string`

## How It Works
The program:
1. Asks the user for a password length
2. Validates the input
3. Combines:
   - uppercase letters
   - lowercase letters
   - numbers
   - punctuation symbols
4. Randomly generates a password of the requested length
5. Displays the result

## Example Output

```bash
=== WELCOME TO DECODELABS SECURITY PHASE ===
Project 3: Random Password Generator Engine

Enter the desired password length (or type 'exit' to stop): 12

Generated Secure Password: A$7k!pQ2@Lm#
----------------------------------------
