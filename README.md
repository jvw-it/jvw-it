# Hi, I'm Jens

I'm an IT administrator from Wuppertal, Germany. I look after identity and security in an international
company, and I use AI to automate the work around it.

> **Auf Deutsch:** Ich bin ausgebildeter Fachinformatiker für Systemintegration und arbeite als
> IT-Administrator mit Schwerpunkt Identität und Sicherheit. Mit PowerShell und KI automatisiere ich
> Abläufe und helfe Kollegen, KI sinnvoll einzusetzen.

## What I automate

- **Security audits:** risky users, sign-ins from unusual locations, missing MFA and inactive accounts,
  connected to monitoring
- **Joiners and leavers:** accounts, groups, licenses and permissions in Active Directory and Entra ID
- **IT service:** a language model in a service app, and tickets that AI summarizes, sorts and answers in draft
- **Manuals:** documentation written with a language model that runs locally
- **Daily work:** e-mail handling and task planning

## How I build with AI

- **My own Claude Code environment:** rules, skills, hooks and MCP servers that work together
- **Local models:** LM Studio and Ollama, for data that should not leave the building
- **People:** I help colleagues use AI in their own work

## Featured project

**[squid-egress-guard](https://github.com/jvw-it/squid-egress-guard):** a Debian home server that reaches the internet
only through Squid, with a block list, a lock that undoes itself, and an n8n report in which a local model explains
blocked sites.

## What I work with

- **Main workspace:** Visual Studio Code, where I run PowerShell, Claude Code and my other tools
- **Identity and security:** Active Directory, Microsoft Entra ID, Conditional Access, MFA, least privilege
- **Platforms:** Microsoft 365, Azure, Windows Server, Linux, Zabbix
- **Automation:** PowerShell, Bash, Microsoft Graph, n8n, Git

## How I work

I test before I automate and give scripts only the rights they need. How AI work gets checked depends on the risk:

- **Routine:** Claude Code runs in auto mode, which often spots dangerous steps better than a manual check.
- **Second opinion:** for important code, I also have OpenAI Codex review what Claude has written.
- **High severity:** I review the code myself.
- **Changes in Entra ID or Microsoft 365:** always reviewed by me before anything is written.

**Learning now:** Python and AI agents

## Certifications and training

- Microsoft Certified: Azure Administrator Associate
- LPIC-1: Linux Administrator
- Claude Code Masterclass
