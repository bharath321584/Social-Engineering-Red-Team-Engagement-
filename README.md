# Social Engineering Red Team Engagement

## Project Overview

The **Social Engineering Red Team Engagement** is a hands-on cybersecurity project designed to understand, simulate, and analyze social engineering attack techniques in an authorized and controlled laboratory environment.

The project explores how attackers may exploit human behavior through social engineering techniques and how organizations can identify, assess, and reduce these risks through security awareness and defensive practices.


## Project Architecture

The following diagram illustrates the local lab environment, simulation components, reconnaissance tools, and reporting workflow.

```mermaid
flowchart TB
    A["Security Operator"] --> B["Windows Host"]
    B --> C["Ubuntu WSL2<br/>Project: se-engagement"]

    C --> D["Docker Compose<br/>Local Lab Environment"]

    D --> E["Meridian Target<br/>127.0.0.1:8081"]
    D --> F["GoPhish<br/>Admin: 3333<br/>Landing: 8080"]
    D --> G["MailHog<br/>SMTP: 1025<br/>Web UI: 8025"]

    F -->|"Test email via SMTP"| G
    A -->|"Manage simulation"| F
    A -->|"Review test email"| G
    A -->|"Lab reconnaissance"| E

    C --> H["Reconnaissance & Analysis Tools"]
    H --> I["theHarvester"]
    H --> J["ExifTool"]
    H --> K["Python Scripts"]

    E --> L["Evidence & Lab Observations"]
    G --> L
    I --> L
    J --> L
    K --> L

    L --> M["Analysis & Reporting"]
    M --> N["Final Project Documentation"]
    M --> O["Findings & Remediation Recommendations"]
```

## Project Objectives

- Understand the social engineering attack lifecycle.
- Perform reconnaissance and analyze publicly available lab information.
- Develop threat models and simulated social engineering scenarios.
- Configure a controlled phishing simulation environment.
- Analyze campaign events and user interaction metrics.
- Perform statistical analysis of simulated campaign results.
- Design a vishing awareness playbook and response workflow.
- Document findings, limitations, and remediation recommendations.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| GoPhish | Controlled phishing simulation |
| MailHog | Local email testing and inspection |
| Docker | Isolated lab environment |
| Python | Data processing and automation |
| theHarvester | Reconnaissance practice |
| ExifTool | File metadata analysis |
| Graphviz | Kill-chain visualization |
| MITRE ATT&CK | Adversary technique reference |
| Linux / Ubuntu WSL2 | Lab environment |

## Project Workflow

The project covers the following activities:

1. Lab environment setup and authorization.
2. Rules of Engagement and scope definition.
3. Threat modeling and attack-surface understanding.
4. Reconnaissance and information gathering.
5. Persona analysis and information protection.
6. Social engineering pretext development.
7. Controlled phishing simulation.
8. Campaign event analysis and A/B testing.
9. Vishing awareness playbook and kill-chain design.
10. Final reporting, remediation recommendations, and project documentation.

## Analysis & Results

The project includes simulated campaign analysis, interaction metrics, statistical comparisons, and documented observations.

The analysis distinguishes observed lab events from synthetic modeled data. Statistical results are interpreted with appropriate limitations rather than assuming that a campaign variant is successful based on a numerical difference alone.

## Security & Ethical Considerations

- Conducted within an authorized and controlled lab environment.
- No unauthorized systems or real external targets were involved.
- Synthetic identities and test data were used.
- Credential capture was disabled.
- No real passwords, MFA codes, or authentication tokens were collected.
- Vishing activities were limited to tabletop design; no real calls were placed.
- Sensitive information and credentials must not be published in this repository.

## Key Learnings

- Social engineering attack lifecycle and threat modeling.
- Reconnaissance and information analysis.
- Phishing simulation and campaign management.
- Email security testing and event monitoring.
- Security metrics and statistical analysis.
- MITRE ATT&CK mapping.
- Security awareness and remediation planning.
- Technical documentation and evidence management.

## Project Documentation

The final project report is available in this repository.

Refer to the uploaded PDF and Word document for the detailed methodology, implementation, evidence, analysis, and conclusions.

## Disclaimer

This project was developed strictly for educational purposes in an authorized laboratory environment. The techniques and scenarios are intended for security awareness, defensive learning, and controlled cybersecurity assessment only.
