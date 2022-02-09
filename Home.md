**Microsoft Security DevOps (MSDO)** is a command line application which integrates static analysis tools into the development cycle. MSDO installs, configures and runs the latest versions of static analysis tools (including, but not limited to, SDL/security and compliance tools). MSDO is data-driven with portable configurations that enable deterministic execution across multiple environments. For tools that output results in or MSDO can convert their results to [SARIF](https://github.com/sarif-standard), MSDO imports into a normalized file database for seamlessly reporting and responding to results across tools, such as forcing build breaks.

**Run locally. Run remotely.**

# Install Locally

The [**Microsoft.Security.DevOps.Cli**](https://aka.ms/msdo-nuget) is available for download from [nuget.org](https://www.nuget.org).

To easily access it from the command line, add the `tools` directory of the nuget package to your path. It can then be accessed via it's codename `guardian` through either the shell or cmd launchers, decided by your operating system.

# Basic Commands

**Note:** `[..]` blocks indicate optional parameters.

**Initialize MSDO in your repo**  
```
guardian init
```

**Run MSDO with tools configured by the Microsoft policy (default experience)**  
```
guardian run [-p Microsoft]
```

**Run MSDO with tools configured specifically for GitHub**  
```
guardian run -p GitHub
```

**Run MSDO with only Infrastructure as Code analyzers**
```
guardian run --categories IaC
```

# Advanced Commands

Each stage of `guardian run` can be executed independently. To see what commands are available, check the command line help.

**See command line help**  
```
guardian
guardian help
guardian --help
```

**Interactively configure a tool**  
```
guardian configure -t binskim
```

**Run the tool with the custom configuration**  
```
guardian run -c binskim
```

# Setup analyzers

The [microsoft/security-devops-action](https://github.com/microsoft/security-devops-action) will run all applicable analyzers configured in the policy. By default, this action runs the `GitHub` policy. If a file is found that MSDO has an analyzer for, it runs the analyzer with default settings against the target.

## Creating a `.gdnconfig` file

To gain control over what and how the analyzers run, MSDO takes can take an input `config` json file (`*.gdnconfig`).