# Software Patterns

Java examples for a software-patterns course: eight ways to implement the Singleton pattern, with tests that break it through reflection and serialization, and small programs that each show a code-analysis problem (cyclomatic complexity, a code smell, dead code, duplicated code, a security vulnerability, tight coupling).

## Index

| Folder | File | What it shows |
|---|---|---|
| [`src/Singleton/`](src/Singleton/) | [`EagerInitializedSingleton.java`](src/Singleton/EagerInitializedSingleton.java) | instance created when the class loads |
| | [`StaticBlockSingleton.java`](src/Singleton/StaticBlockSingleton.java) | eager creation in a static block, with exception handling |
| | [`LazyInitializedSingleton.java`](src/Singleton/LazyInitializedSingleton.java) | instance created on first use (not thread-safe) |
| | [`ThreadSafeSingleton.java`](src/Singleton/ThreadSafeSingleton.java) | synchronized access and double-checked locking |
| | [`BillPughSingleton.java`](src/Singleton/BillPughSingleton.java) | a static inner helper class holds the instance |
| | [`EnumSingleton.java`](src/Singleton/EnumSingleton.java) | a single-element enum |
| | [`ReflectionSingletonTest.java`](src/Singleton/ReflectionSingletonTest.java) | reflection creating a second instance |
| | [`SingletonSerializedTest.java`](src/Singleton/SingletonSerializedTest.java) | serialization and `readResolve`; [`filename.txt`](src/Singleton/filename.txt) is the serialized object it writes |
| [`src/CodeAnalysis/`](src/CodeAnalysis/) | [`CC.java`](src/CodeAnalysis/CC.java) | high cyclomatic complexity (nested conditions) |
| | [`CodeSmell.java`](src/CodeAnalysis/CodeSmell.java) | a code smell |
| | [`DeadCode.java`](src/CodeAnalysis/DeadCode.java) | unreachable and unused code |
| | [`DuplicatedCode.java`](src/CodeAnalysis/DuplicatedCode.java) | duplicated logic |
| | [`SecurityVulnerability.java`](src/CodeAnalysis/SecurityVulnerability.java) | plaintext passwords and unvalidated resets |
| | [`TightCoupling.java`](src/CodeAnalysis/TightCoupling.java) | classes bound to concrete implementations |
| [`src/`](src/) | [`Main.java`](src/Main.java) | IntelliJ project entry point (prints a greeting) |

The code-analysis files are deliberately flawed examples written for a presentation on code analysis; they are meant to be read, not reused.

## How to run

JDK 8 or later. From `src/`: `javac Singleton/*.java CodeAnalysis/*.java Main.java`, then run a class with a `main` method, for example `java Singleton.ReflectionSingletonTest`. Not compiled for this release (no JDK on this machine).

## Repository layout

- [`CREDITS.md`](CREDITS.md), [`THIRD_PARTY.md`](THIRD_PARTY.md): who made what.

<!-- licence:start -->
## Licence

- **Authorship:** Written and developed by the author.
- **Licence:** [GPL-3.0-only](LICENSE). Copyright © 2024-2025 Prem Dharshan D. “Prem Dharshan D™”, “DPD™” and “EWhizard™” are unregistered trademarks of Prem Dharshan D.
- Details: [`NOTICE.md`](NOTICE.md)
<!-- licence:end -->
