// Sentence Analyzer

This project reads a sentence "character by character" (ending with a period `.`)
and computes:

- The "length" of the sentence
- The "number of words" (words separated by a single space)
- The "number of vowels"

// ✔ How It Works

The algorithm reads each character until it reaches the final period.
For each character:

- Increase `length`
- Increase `words` when a space is found
- Increase `vowels` when the character is a vowel
