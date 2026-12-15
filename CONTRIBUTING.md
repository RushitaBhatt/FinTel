# Contributing to FinTel

Thanks for your interest in improving FinTel! Bug reports, ideas and pull requests are all welcome.

## Getting set up

You need JDK 17 or newer.

```bash
javac -d out src/FinTelServer.java
java -cp out FinTelServer
```

Then open http://localhost:8080.

## Running the checks

There is no automated test suite yet. Before opening a PR, make sure it compiles (`javac -d out src/*.java`, which is also what CI runs) and try the search, prediction and analysis pages by hand.

Adding tests would be a very welcome contribution.

## Making a change

1. Fork the repository and create a branch from `main` (for example `fix/short-description`).
2. Keep each pull request focused on one change.
3. Run the checks above and make sure they pass.
4. Open a pull request and fill in the template. Explain *what* changed and *why*.

## Reporting bugs and requesting features

Use the issue templates. For bugs, include the steps to reproduce, what you expected and what actually happened.

## Code of conduct

Be respectful and constructive. Everyone is here to learn.
