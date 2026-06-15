# Lithic Hidden Challenge — Joshua Teller

## How I found the hidden challenge

While reading the job description for the Technical Support Lead role, I noticed the hyperlink on the word "problem-solving" didn't point to a normal URL. Instead, its `href` ended in a long, clearly non-standard string:

```
https://job-boards.greenhouse.io/lithic/jobs/IyEvdXNyL2Jpbi9lbnYgcHl0aG9uMw…
```

That pattern — a long alphanumeric string — is a textbook base64 encoding. I fetched the page source to extract the full string and decoded it.

## How I decoded it

I base64-decoded the string from the URL path using the command:

```bash
echo 'IyEvdXNyL2Jpbi9lbnYgcHl0aG9uMw...' | base64 -d
```

This produced a complete Python script (`puzzle.py`), which is the file in this repository.

## What this script does

`puzzle.py` XOR-decrypts a two-byte ciphertext (`password`) against a key (`_key`) to produce a plaintext answer. It then takes a `--candidate` name argument, normalizes it, and generates a candidate-specific 12-character proof code by SHA-256 hashing the string `{name}:{answer}:so-long-and-thanks`. The `DONT_PANIC=1` environment variable is required to run — a nod to *The Hitchhiker's Guide to the Galaxy*, as is the answer itself.

## The command I ran

```bash
DONT_PANIC=1 python3 puzzle.py --candidate "Joshua Teller"
```

## Exact output

```
Decrypted password: 42
Candidate: Joshua Teller
Proof code: 03f977fdb3ca
```

## The final decrypted answer

**42**

(The answer to life, the universe, and everything — per Douglas Adams. The `DONT_PANIC` env var, `so-long-and-thanks` salt, and answer of `42` are all Hitchhiker's Guide references.)

## Tools used

- **Claude (Anthropic)** — I shared the job posting URL with Claude, which fetched the page, extracted the base64 string from the hidden link, decoded it, ran the XOR decryption, and generated the proof code. The README was drafted collaboratively.
- **bash (`base64 -d`)** to decode
- **Python 3** to run the script
