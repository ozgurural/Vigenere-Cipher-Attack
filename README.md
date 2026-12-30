# Breaking the Vigenère cipher

**Reads a message without knowing the key.**

The Vigenère cipher shifts every letter by a different amount, following a keyword that repeats. For three centuries it was called the unbreakable cipher. Its weak spot is the repetition, and this small C++ program uses it.

## How it works

1. **Find the length of the key.** The program lays the text over a shifted copy of itself and counts the letters that match. When the shift is a multiple of the key length, there are clearly more matches.
2. **Find the key.** Now every tenth letter, say, was shifted by the same amount. For each of these groups, the program picks the shift that makes the letters look most like English, where E is common and Z is rare.
3. **Undo the shifts.**

## Build and run

```bash
cmake -B build
cmake --build build
./build/cs538_hw1 < cipher.txt
```

[`cipher.txt`](cipher.txt) holds 1,877 encrypted letters that begin with `rimqessfntwpwtelqdee`. The program finds the key and prints the text:

```text
Key: problemone
Decrypted text: cryptographyisthepracticeandstudyoftechniquesforsecurecommunication...
```

To try your own text, use English in lower case, without spaces or punctuation. The longer it is, the better it works.

Course work in cryptography, 2021.
