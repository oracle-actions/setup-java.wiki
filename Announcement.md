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
      - name: 'Check out repository'
        uses: actions/checkout@v2
      - name: 'Set up JDK'
        id: setup
        uses: oracle-actions/setup-java@v1
        with:
          website: oracle.com
          feature: 17
          version: latest
      - name: 'Print Java version'
        run: java --version
```

Find detailed information at <https://github.com/oracle-actions/setup-java>
