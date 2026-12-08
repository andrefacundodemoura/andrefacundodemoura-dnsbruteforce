# DNS Subdomain Enumeration Prototype

[🇺🇸 English](README.md) | [🇧🇷 Português](README.pt-BR.md)

A legacy Python command-line prototype that checks candidate subdomain names from a text wordlist using DNS A-record lookups.

## Implementation

- Python command-line arguments for a domain and wordlist path
- DNS resolution through the `dnspython` package
- A bundled text wordlist (`sub.txt`)

## Requirements

- Python 3
- `dnspython`

Install the dependency with:

```bash
python -m pip install dnspython
```

## Usage and authorization

This code is a basic research/learning prototype, not a production security scanner. Only test domains and DNS infrastructure that you own or are explicitly authorized to assess. Review the source before running it; the current script contains a hard-coded domain suffix and should not be assumed to accept arbitrary targets safely.

## License

No explicit project license is currently documented.
