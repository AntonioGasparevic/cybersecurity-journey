# John the Ripper

John the Ripper cracks password **hashes**. A hash is one-way: you can compute it
from a password, but you cannot reverse it back to the password. So John
**guesses**: it hashes a guess and compares it to the target hash – if they
match, the guess was the password. (Same principle as cracking a captured
NetNTLMv2 hash.)

John can try to auto-detect the hash type, but that is only a guess; often better
to set it with `--format=` (e.g. `raw-md5`, `sha512crypt`).

> Only use this on systems you are authorised to test (TryHackMe, your own lab).

## Modes

**1. Wordlist / Dictionary**
```
john --wordlist=<wordlist> <hash-file>
```
Tries every word from a password list (e.g. `rockyou.txt`). Fast and effective
because many people use weak, known passwords.

**2. Single Crack**
```
john --single --format=<format> <file>
```
Uses information from the **username** to guess the password (people often build
passwords from their name: `mike` → `Mike123`). The file must be in
`username:hash` format so John knows the username. `--format=` sets the **hash
type**, not the file format.

**3. Incremental / Brute Force**
Tries **all** character combinations. Guaranteed to find the password eventually,
but impractically slow for long ones. Last resort.

## Unshadowing (Linux)

Linux stores credentials in two files:
- `/etc/passwd` – user accounts (readable by everyone)
- `/etc/shadow` – the password hashes (**root only**)

`unshadow` combines them so John has username + hash together:
```
unshadow /etc/passwd /etc/shadow > hashes.txt
```
`unshadow` only **prepares** the data (into `username:hash`); you then crack the
result with any mode. Reading `/etc/shadow` needs **root**, so this is a classic
**privilege escalation** step: get root, read shadow, crack the hashes offline to
recover users' plaintext passwords.

## Word mangling & custom rules

**Word mangling** = transforming words to create variants (capitalisation,
appending numbers, replacing letters with symbols). Single Crack does this with
the username.

**Custom rules** let you define the transformations yourself:
```
john --wordlist=<wordlist> --rule=<rule> <file>
```
Useful when you know a target's password habits.
