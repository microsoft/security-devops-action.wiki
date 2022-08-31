## How does MSDO determine what tools to run?

Each tool integrated into MSDO comes with a file-based applicability filter. When MSDO sees files that match the applicability filter, the tool will automatically be installed and ran. For instance, if you have ARM Template files in your repository, [Template Analyzer](https://github.com/Azure/template-analyzer) will run.

## How can get I get support?

Please [file a GitHub issue](https://github.com/microsoft/security-devops-action/issues/new) in this repo. To help us investigate the issue, please include a description of the problem, a link to your workflow run (if public), and/or logs from the MSDO's action output.

## Can I recommend an Open Source Software (OSS) tool to run?

YES. MSDO is a configuration-driven tool execution engine. Please [file a GitHub issue](https://github.com/microsoft/security-devops-action/issues/new) in this repo requesting the tool be on onboarded. Your request helps us prioritize customer demand.
