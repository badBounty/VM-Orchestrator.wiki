Welcome to the VM-Orchestrator wiki!

# General Description

Django based application with Celery backend task management.

VM-Orchestrator is a tool for facilitating project creation and management.

The idea is to automate all the steps we follow when a new project arrives, this includes:

- Scope recongnition based on a domain / ip
- Alerts when scope definition finishes, as well as notifications when new assets are found
- Self-monitoring projects. Scan periodicity can be set up which will allow scans to run whenever the user wants.
- Baseline vulnerability scans.
- Alerts when new vulnerabilities are found (Redmine, slack, etc).
- Dashboards that show the state of the project and assets

The project follows this general structure

![](https://github.com/badBounty/VM-Orchestrator/blob/vm-devops/Images/VM%20Orchestrator.png)