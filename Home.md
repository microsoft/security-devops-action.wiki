**Microsoft Security DevOps (MSDO)** is a command line application which integrates static analysis tools into the development cycle. MSDO installs, configures and runs the latest versions of static analysis tools (including, but not limited to, SDL/security and compliance tools). MSDO is data-driven with portable configurations that enable deterministic execution across multiple environments. For tools that output results in or MSDO can convert their results to [SARIF](https://github.com/sarif-standard), MSDO imports into a normalized file database for seamlessly reporting and responding to results across tools, such as forcing build breaks.

**Run locally. Run remotely.**

# Setup analyzers

The [microsoft/security-devops-action](https://github.com/microsoft/security-devops-action) will run all applicable analyzers configured in the policy. By default, this action runs the `GitHub` policy. If a file is found that MSDO has an analyzer for, it runs the analyzer with default settings against the target.

## Creating a `.gdnconfig` file

To gain control over what and how the analyzers run, MSDO takes can take an input `config` json file (`*.gdnconfig`).