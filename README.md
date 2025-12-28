# password_strength_checker
A Python-based password strength checker that evaluates passwords using basic security rules. It checks length and character variety (uppercase, lowercase, numbers, and symbols) and reports whether a password is weak, medium, or strong to help improve security

## Description
This is a simple Python program that checks the strength of a password based on common security rules. It assigns a score depending on the password’s length and the variety of characters used, then classifies the password as Weak, Average, or Strong.

## Features
- Checks minimum password length (8 and 12 characters)
- Detects lowercase letters
- Detects uppercase letters
- Detects numbers
- Detects special characters
- Identifies common weak passwords
- Outputs a clear strength rating

## How It Works
The program calculates a score by analyzing the password:
- Longer passwords earn more points
- Using different character types increases strength
- Common passwords are automatically rated as weak
- The final score determines the strength level

## Requirements
- Python 3.x
- No external libraries required (uses Python’s built-in `string` module)

## Usage
1. Run the script:
