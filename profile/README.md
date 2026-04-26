# 3ncr.org

A standard for string encryption / decryption — algorithms plus a storage
format — designed for encrypting tokens in configuration files, but usable
for any UTF-8 string.

Version 1 uses **AES-256-GCM** for authenticated encryption with a 12-byte
random IV and a 16-byte GCM tag:

```
3ncr.org/1#<base64(iv[12] || ciphertext || tag[16])>
```

Example:

```
3ncr.org/1#GBNhVAcPC83EgKB+TnH1cZbJbkMhbP0GsJ1ctSZZXTErnScw
```

The envelope is **KDF-agnostic** — it does not prescribe how the 32-byte AES
key is obtained. Libraries accept a raw 32-byte key and expose Argon2id
convenience factories for low-entropy secrets (passwords). A legacy
PBKDF2-SHA3 constructor survives in Go, Node, and PHP for decrypting data
produced before the Argon2id decision; new-language implementations ship
only the three recommended tiers (raw key, SHA3-256, Argon2id).

**Full specification + canonical test vectors:** <https://3ncr.org/1/>
**Browser demo:** <https://3ncr.org/1/demo/>

## Official implementations

| Language | Repo | CI | Registry | Min toolchain |
|----------|------|----|----------|---------------|
| Go | [tokencrypt](https://github.com/3ncr/tokencrypt) | [![CI](https://github.com/3ncr/tokencrypt/actions/workflows/test.yml/badge.svg)](https://github.com/3ncr/tokencrypt/actions/workflows/test.yml) | [![Go Reference](https://pkg.go.dev/badge/github.com/3ncr/tokencrypt.svg)](https://pkg.go.dev/github.com/3ncr/tokencrypt) | Go 1.25 |
| Node.js | [nodencrypt](https://github.com/3ncr/nodencrypt) | [![CI](https://github.com/3ncr/nodencrypt/actions/workflows/test.yml/badge.svg)](https://github.com/3ncr/nodencrypt/actions/workflows/test.yml) | [![npm](https://img.shields.io/npm/v/nodencrypt.svg)](https://www.npmjs.com/package/nodencrypt) | Node 20 |
| PHP | [tokencrypt-php](https://github.com/3ncr/tokencrypt-php) | [![CI](https://github.com/3ncr/tokencrypt-php/actions/workflows/lint-and-test.yml/badge.svg)](https://github.com/3ncr/tokencrypt-php/actions/workflows/lint-and-test.yml) | [![Packagist](https://poser.pugx.org/3ncr/tokencrypt-php/v/stable)](https://packagist.org/packages/3ncr/tokencrypt-php) | PHP 8.1 |
| Python | [tokencrypt-python](https://github.com/3ncr/tokencrypt-python) | [![CI](https://github.com/3ncr/tokencrypt-python/actions/workflows/test.yml/badge.svg)](https://github.com/3ncr/tokencrypt-python/actions/workflows/test.yml) | [![PyPI](https://img.shields.io/pypi/v/3ncr.svg)](https://pypi.org/project/3ncr/) | Python 3.9 |
| Rust | [tokencrypt-rust](https://github.com/3ncr/tokencrypt-rust) | [![CI](https://github.com/3ncr/tokencrypt-rust/actions/workflows/test.yml/badge.svg)](https://github.com/3ncr/tokencrypt-rust/actions/workflows/test.yml) | [![crates.io](https://img.shields.io/crates/v/threencr.svg)](https://crates.io/crates/threencr) | Rust 1.85 |
| Java | [tokencrypt-java](https://github.com/3ncr/tokencrypt-java) | [![CI](https://github.com/3ncr/tokencrypt-java/actions/workflows/test.yml/badge.svg)](https://github.com/3ncr/tokencrypt-java/actions/workflows/test.yml) | [![Maven Central](https://img.shields.io/maven-central/v/org._3ncr/tokencrypt.svg)](https://central.sonatype.com/artifact/org._3ncr/tokencrypt) | JDK 17 |
| C# / .NET | [tokencrypt-csharp](https://github.com/3ncr/tokencrypt-csharp) | [![CI](https://github.com/3ncr/tokencrypt-csharp/actions/workflows/test.yml/badge.svg)](https://github.com/3ncr/tokencrypt-csharp/actions/workflows/test.yml) | [![NuGet](https://img.shields.io/nuget/v/ThreeNcr.TokenCrypt.svg)](https://www.nuget.org/packages/ThreeNcr.TokenCrypt) | .NET 8 |
| Ruby | [tokencrypt-ruby](https://github.com/3ncr/tokencrypt-ruby) | [![CI](https://github.com/3ncr/tokencrypt-ruby/actions/workflows/test.yml/badge.svg)](https://github.com/3ncr/tokencrypt-ruby/actions/workflows/test.yml) | [![Gem](https://img.shields.io/gem/v/3ncr.svg)](https://rubygems.org/gems/3ncr) | Ruby 3.1 |

### Quick install

```bash
go get github.com/3ncr/tokencrypt
npm install nodencrypt
composer require 3ncr/tokencrypt-php
pip install 3ncr           # imports as `threencr` (PyPI dist names accept digits, Python identifiers don't)
cargo add threencr          # crates.io rejects digit-first names, so the Rust crate is `threencr`
gem install 3ncr           # imports as `Threencr::TokenCrypt`
```

Java (Maven Central) and C# / .NET (NuGet) coordinates are pending first publish.

### API

Every library exposes the same two-method API:

- `encrypt3ncr(plaintext) -> string` — returns a `3ncr.org/1#…` envelope.
- `decryptIf3ncr(input) -> string` — decrypts `3ncr.org/1#…` input; returns
  any other input unchanged.

Exact naming varies per language (`TokenCrypt`, `NodenCrypt`, etc.); see each
README for constructor details.

All libraries are MIT-licensed.

## Reporting a vulnerability

Every 3ncr repository has **Private Vulnerability Reporting** enabled — use
the **Security** tab on the repo and click *Report a vulnerability* to open a
private draft advisory visible only to maintainers. Please do not file public
issues for suspected security problems. See each repo's `SECURITY.md` for the
disclosure policy and response-time expectations.

## Maintainer

Maintained by [Andrian Budantsov](https://github.com/AndrianBdn).
