<!-- Copyright (c) Microsoft Corporation.
Licensed under the MIT License. -->

# Contributing

This project welcomes contributions and suggestions. Most contributions require
you to agree to a Contributor License Agreement (CLA) declaring that you have
the right to, and actually do, grant us the rights to use your contribution.
For details, visit [Contributor License Agreements](https://cla.opensource.microsoft.com).

When you submit a pull request, a CLA bot will automatically determine whether
you need to provide a CLA and decorate the PR appropriately (for example, with
a status check or comment). Follow the instructions provided by the bot. You
will only need to do this once across all repositories using our CLA.

## Issues and pull requests

Search existing issues and pull requests before opening a new one. For a bug,
include reproduction steps and relevant versions; don't include credentials or
private deployment data. Report security vulnerabilities as described in
[SECURITY.md](SECURITY.md), not in a public issue.

Submit changes in a pull request with a description of the change and its
validation. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Development

See the [README](README.md) for prerequisites, local development, and deployment
guidance. Run the offline tests from the repository root:

```bash
python -m unittest discover -s tests -v
```

The tests use mocked agent dependencies and a fake Azure CLI; they don't deploy
or validate Azure resources.
