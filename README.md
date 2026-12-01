# Cyber Security

My cyber security projects, notes and learning path. Every project lives in its own repository and appears here as a folder inside [`projects/`](projects).

## Projects

| Project | What it is | Skills | Links |
|---|---|---|---|
| **Intrusion Detector** | Reads network/web access logs and detects attacks in one streaming pass: DoS floods, login brute force, port scans, blacklisted IPs and botnet networks. HTML report with alerts ranked by severity. Detected 26 of 26 planted attacks in the demo with no false positives. | Intrusion detection, log analysis, threat blacklists, Java, probabilistic data structures | [Code](https://github.com/Rabia-Nasir31/intrusion-detector) |

[![Intrusion Detector report](assets/intrusion-detector.png)](https://github.com/Rabia-Nasir31/intrusion-detector)

### Attacks the Intrusion Detector recognises

| Attack | How it is detected |
|---|---|
| Request flood / DoS | More than 100 requests from one IP in 10 seconds (sliding window) |
| Login brute force | 10 or more failed logins from one IP in 60 seconds |
| Port scan | More than 15 different ports from one IP in 10 seconds |
| Known-bad IP | Bloom filter + exact blacklist lookup, with an LRU cache |
| Botnet / bad network | Longest-prefix match of the IP against blacklisted CIDR ranges (trie) |
| Heavy hitter | One IP sending more than 5% of all traffic (Count-Min Sketch + heap) |

## Learning path

- [x] Log analysis and intrusion detection basics
- [ ] Networking: TCP/IP, ports, DNS, HTTP, Wireshark
- [ ] Linux command line and permissions
- [ ] Web security: OWASP Top 10 (SQL injection, XSS, broken authentication)
- [ ] Cryptography: hashing, salting, symmetric and public-key encryption
- [ ] Capture The Flag (CTF) practice and write-ups

## Planned projects

| Idea | Main techniques |
|---|---|
| Password security toolkit | Strength checker, salted hashing, leaked-password check with a Bloom filter |
| Malware signature scanner | Aho-Corasick multi-pattern matching, rolling hashes |
| Phishing URL detector | URL features, domain blacklists, simple classifier |

## How this repository is organised

```
Cyber-Security/
├── projects/
│   └── intrusion-detector/    → github.com/Rabia-Nasir31/intrusion-detector
├── assets/                    screenshots for this page
└── README.md
```

The folders in `projects/` are git submodules. To download everything:

```bash
git clone --recurse-submodules https://github.com/Rabia-Nasir31/Cyber-Security.git
```

## Author

**Rabia Nasir** · [GitHub](https://github.com/Rabia-Nasir31) · See also my [Data Structures](https://github.com/Rabia-Nasir31/Data-Structures) and [Artificial Intelligence](https://github.com/Rabia-Nasir31/Artifical-Intelligence) work.
