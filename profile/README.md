# CCSP Project

**Correct C Systems Programming**

A C17 library stack for building secure, auditable systems software.

This should have existed in 1987. We are fixing that now.

## What We're Building

The primitives every serious C program needs — done right, with forty years of CVE hindsight:

- Types that don't lie about their size
- Strings that aren't null-terminated traps
- An allocator you can replace for testing
- An error type that tells you where things went wrong
- UTF-8 everywhere
- IPv6 native
- DANE for TLS where possible

We use what's good and wrap it. We don't rewrite working code for the sake of rewriting it.

## Repositories

| Repo | Description |
|------|-------------|
| [ccsp](https://github.com/ccsp-project/ccsp) | Design documents and implementation |

## Links

- Documentation: https://ccsys.org/book

## License

- Documentation: CC-BY-SA-4.0
- Code: MIT
