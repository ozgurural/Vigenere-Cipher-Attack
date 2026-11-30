# Vigenere Cipher Attack

A C++ program that breaks a Vigenere cipher without the key. It works out the key length, then recovers each key letter by comparing letter frequencies in the ciphertext against standard English letter frequencies (2021 cryptography coursework).

## Build

```sh
mkdir build && cd build
cmake .. && make
```

## Usage

Run the binary and paste the ciphertext when prompted. `cipher.txt` has a sample ciphertext.