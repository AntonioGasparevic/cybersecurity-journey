# Metasploit

The most-used penetration testing framework. Covers almost the whole workflow:
information gathering → exploitation → post-exploitation. Think of it as a huge
toolbox of ready-made attack and helper tools, all driven the same way.

## Versions

- **Metasploit Pro** – commercial, has a GUI, paid.
- **Metasploit Framework** – free, open-source, command-line. Launch it with:
```bash
msfconsole
```

## Modules (the core concept)

| Type | What it is |
|------|------------|
| **exploit** | Code that **abuses a vulnerability** to gain access (the lockpick) |
| **payload** | What runs on the target **after** the exploit succeeds (reverse shell, Meterpreter) |
| **auxiliary** | Non-exploit tools: scanners, fuzzers, etc. |
| **post** | Post-exploitation modules (run once you have access) |
| **encoder** | Obfuscate payloads to evade antivirus |

Analogy: the **exploit** is the lockpick that opens the door; the **payload** is
what you send through it to run.

## Typical workflow

```
search <term>      # find a module
use <module>       # select it
show options       # see what must be set
set RHOSTS <ip>    # set the target
set LHOST <my-ip>  # set your IP (for reverse payloads)
exploit   (or run) # launch
```

## Common options

- **RHOSTS** – the **target** host(s)/IP (Remote HOSTS)
- **Ports** – which ports to scan/attack
- **Threads** – more threads = faster
- **Concurrency** – how many targets at once
- **LHOST / LPORT** – **your** IP and port, so a **reverse shell** knows where to
  call back (the same idea done by hand with netcat in Vulnversity). Metasploit's
  built-in *handler* catches the callback.

## Meterpreter

An advanced **payload** that runs on the target and acts as an **agent** you
remote-control with special commands.

- **Runs in RAM, not on disk** → evades antivirus, which mainly scans files on
  disk. It injects into a running **process**, so it shows up as a process
  ("fileless").
- **Encrypts its communication** with the attacker → evades network **IDS**
  (Intrusion Detection System / NIDS), which only sees noise instead of readable
  traffic.

Useful commands:
- `sysinfo` – target system info
- `getuid` – which user am I running as
- `hashdump` – dump the system's password hashes (then crack with John)
- `download` / `upload` – move files
- `migrate` – move into another process (more stable, stealthier)

## Note

Metasploit removes a lot of manual work, which is why it is so popular. But learn
the basics by hand first (like netcat in Vulnversity) – only then do you
understand what Metasploit does under the hood. The tool speeds up understanding,
it doesn't replace it.
