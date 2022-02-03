# Use Oracle's JDK Builds in GitHub Actions

The `oracle-actions/setup-java` action downloads a JDK built by Oracle and installs it ready-to-use in your project's workflows.
For example:

```yaml
on:
  workflow_dispatch:

jobs:
  test:
    name: 'Use latest Oracle JDK 17'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: oracle-actions/setup-java@v1
        with:
          website: oracle.com
          feature: 17
          version: latest
      - run: java --version
```

The three main inputs accepted by this action are `website`, `feature`, and `version`.
They control which JDK build is downloaded.

| Input Name | Default Value | Description                                                     |
|------------|--------------:|-----------------------------------------------------------------|
| `website`  |  `oracle.com` | From where the JDK should be download from.                     |
| `feature`  |          `17` | Java feature release number or name of an Early-Access project. |
| `version`  |      `latest` | An explicit version of a Java release.                          |

Find more information about inputs at <https://github.com/oracle-actions/setup-java>

_"Happy coding!"_
