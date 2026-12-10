# Security Policy

This policy covers every Start9Labs repository that has no `SECURITY.md` of its own. Start9's vulnerability disclosure policy is published at <https://start9.com/security>. That page is authoritative.

The `*-startos` repositories package other projects for StartOS. For those, this policy covers the package: the code in the repository, any patches it carries, and how it configures and runs the service. A vulnerability in the service itself belongs with its upstream project; follow that project's own security policy.

## Reporting a vulnerability

Email [security@start9.com](mailto:security@start9.com). Report privately, never in a public issue, pull request or discussion.

Include:

- The repository, and the version you tested. For a service package, quote it exactly as StartOS shows it, such as `1.2.3:0`.
- What an attacker gains, and what access they need to start.
- Steps to reproduce, ideally from a fresh install.
- Whether you want credit in the release notes, and the name to use.

To keep an exploit out of plaintext mail, encrypt it to Start9's OpenPGP key:

```
Start9 <security@start9.com>
5456 DBFF 1B9D F905 041F  A776 5259 ADFC 2D63 C217
```

```
gpg --fetch-keys https://start9.com/start9.gpg
gpg --encrypt --armor --recipient 5456DBFF1B9DF905041FA7765259ADFC2D63C217 report.txt
```

Machine-readable contact details are at <https://start9.com/.well-known/security.txt>, per RFC 9116.
