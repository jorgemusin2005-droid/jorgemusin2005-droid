# Jorge Pérez

[English](#english) · [Español](#español)

## English

**DevSecOps · Infrastructure, Security & Applied AI**

I build and automate systems that bring infrastructure, data, and security together. My background in Networked Systems Administration (ASIR) and specialization in AI and Big Data help me turn telemetry into actionable signals. I am currently pursuing a master’s degree in Cybersecurity and use that training to design and verify security controls.

| Layer | Technologies and focus |
| --- | --- |
| **Systems & cloud** | Linux, Windows Server, TCP/IP, virtualization, Docker, Kubernetes, Bash, PowerShell, and GitHub Actions |
| **Cybersecurity** | Hardening, vulnerability management, SIEM/SOAR, threat intelligence, cloud security, and AI security. Blue Team and Red Team training. |
| **AI & data** | Python, SQL, Apache Spark, ETL, machine learning, LLMs, and artifact validation |

### From telemetry to containment

```mermaid
flowchart LR
    A["Syslog / Suricata"] --> B["Normalize alerts"]
    B --> C["Classify locally"]
    C --> D{"Confidence and scope"}
    D --> E["Review and audit trail"]
    D --> F["Containment playbook"]
    F --> G["Log the outcome"]
```

### Featured projects

| Project | Release | Problem and architecture | Evidence |
| --- | --- | --- | --- |
| **[ai-soc-triage-engine](https://github.com/jorgemusin2005-droid/ai-soc-triage-engine)** | [![Release v1.0.0](https://img.shields.io/badge/release-v1.0.0-blue.svg)](https://github.com/jorgemusin2005-droid/ai-soc-triage-engine/releases/tag/v1.0.0) | Prioritizes alerts from Syslog and Suricata EVE through a local Naive Bayes classifier and a SOAR decision. | 4 of 4 alerts classified correctly in a synthetic test set. |
| **[hardened-mlops-pipeline](https://github.com/jorgemusin2005-droid/hardened-mlops-pipeline)** | [![Release v1.0.0](https://img.shields.io/badge/release-v1.0.0-blue.svg)](https://github.com/jorgemusin2005-droid/hardened-mlops-pipeline/releases/tag/v1.0.0) | Verifies the model artifact and screens inputs before offline inference in a distroless container. | 1 valid input and 2 expected rejections in the test batch. |
| **[automated-infra-auditor](https://github.com/jorgemusin2005-droid/automated-infra-auditor)** | [![Release v1.0.0](https://img.shields.io/badge/release-v1.0.0-blue.svg)](https://github.com/jorgemusin2005-droid/automated-infra-auditor/releases/tag/v1.0.0) | Converts Linux and Docker evidence into reports and supports targeted remediation with Ansible. | 6 checks run on the sample and 1 finding detected. |
| **[Data ETL Pipeline](https://github.com/jorgemusin2005-droid/Pipeline-de-Datos-ETL)** | — | Processes NYC Taxi trips with Spark across Bronze, Silver, and Gold layers before loading MySQL. | 3 data layers and 5 output tables defined in the pipeline. |

### Run the v1.0.0 images

**ai-soc-triage-engine**

```bash
docker pull ghcr.io/jorgemusin2005-droid/ai-soc-triage-engine:v1.0.0
docker run --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges ghcr.io/jorgemusin2005-droid/ai-soc-triage-engine:v1.0.0
```

Runs the simulation on four synthetic alerts and emits decisions as JSONL. [Container package on GHCR](https://github.com/jorgemusin2005-droid/ai-soc-triage-engine/pkgs/container/ai-soc-triage-engine)

**hardened-mlops-pipeline**

```bash
docker pull ghcr.io/jorgemusin2005-droid/hardened-mlops-pipeline:v1.0.0
docker run --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges ghcr.io/jorgemusin2005-droid/hardened-mlops-pipeline:v1.0.0 --input examples/clean.jsonl
```

Processes the bundled clean batch and emits a prediction and a JSON summary. [Container package on GHCR](https://github.com/jorgemusin2005-droid/hardened-mlops-pipeline/pkgs/container/hardened-mlops-pipeline)

**automated-infra-auditor**

```bash
docker pull ghcr.io/jorgemusin2005-droid/automated-infra-auditor:v1.0.0
docker run --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges ghcr.io/jorgemusin2005-droid/automated-infra-auditor:v1.0.0 --format markdown
```

Writes a Markdown report from the sample. Exit code `1` is expected because one of six checks fails. [Container package on GHCR](https://github.com/jorgemusin2005-droid/automated-infra-auditor/pkgs/container/automated-infra-auditor)

[LinkedIn](https://www.linkedin.com/in/jorgeperez2523) · [GitHub](https://github.com/jorgemusin2005-droid)

## Español

**DevSecOps · Infraestructura, seguridad e IA aplicada**

Diseño y automatizo sistemas que conectan infraestructura, datos y seguridad. Mi base en ASIR me permite operar redes y servicios, mi especialización en IA y Big Data me permite convertir telemetría en decisiones y mi formación actual en Ciberseguridad orienta esas decisiones hacia controles verificables.

| Capa | Áreas de trabajo |
| --- | --- |
| **Sistemas y cloud** | Linux, Windows Server, redes TCP/IP, virtualización, Docker, Kubernetes, Bash, PowerShell y GitHub Actions |
| **Ciberseguridad** | Hardening, gestión de vulnerabilidades, SIEM/SOAR, Threat Intelligence, seguridad cloud y de IA. Formación en Blue Team y Red Team. |
| **IA y datos** | Python, SQL, Apache Spark, ETL, Machine Learning, LLMs y validación de artefactos |

### De la telemetría a la contención

```mermaid
flowchart LR
    A["Syslog / Suricata"] --> B["Normalización de alertas"]
    B --> C["Clasificación local"]
    C --> D{"Confianza y alcance"}
    D --> E["Revisión y trazabilidad"]
    D --> F["Playbook de contención"]
    F --> G["Registro del resultado"]
```

### Proyectos destacados

| Proyecto | Release | Problema y arquitectura | Evidencia |
| --- | --- | --- | --- |
| **[ai-soc-triage-engine](https://github.com/jorgemusin2005-droid/ai-soc-triage-engine)** | [![Release v1.0.0](https://img.shields.io/badge/release-v1.0.0-blue.svg)](https://github.com/jorgemusin2005-droid/ai-soc-triage-engine/releases/tag/v1.0.0) | Prioriza alertas con Syslog/EVE → Naive Bayes → decisión SOAR. | 4/4 clasificaciones correctas en el conjunto sintético de prueba. |
| **[hardened-mlops-pipeline](https://github.com/jorgemusin2005-droid/hardened-mlops-pipeline)** | [![Release v1.0.0](https://img.shields.io/badge/release-v1.0.0-blue.svg)](https://github.com/jorgemusin2005-droid/hardened-mlops-pipeline/releases/tag/v1.0.0) | Verifica el artefacto y filtra entradas antes de la inferencia en un contenedor distroless. | 1 entrada válida y 2 rechazos esperados en el lote de prueba. |
| **[automated-infra-auditor](https://github.com/jorgemusin2005-droid/automated-infra-auditor)** | [![Release v1.0.0](https://img.shields.io/badge/release-v1.0.0-blue.svg)](https://github.com/jorgemusin2005-droid/automated-infra-auditor/releases/tag/v1.0.0) | Convierte evidencia de Linux y Docker en informes y permite remediar con Ansible. | 6 controles evaluados en la muestra y 1 incumplimiento detectado. |
| **[Pipeline de Datos ETL](https://github.com/jorgemusin2005-droid/Pipeline-de-Datos-ETL)** | — | Procesa viajes de NYC Taxi con Spark → Bronze/Silver/Gold → MySQL. | 3 capas de datos y 5 tablas de salida definidas en el pipeline. |

### Ejecutar las imágenes v1.0.0

#### ai-soc-triage-engine

```bash
docker pull ghcr.io/jorgemusin2005-droid/ai-soc-triage-engine:v1.0.0
docker run --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges ghcr.io/jorgemusin2005-droid/ai-soc-triage-engine:v1.0.0
```

Ejecuta la simulación con cuatro alertas sintéticas y emite decisiones JSONL. [Paquete en GHCR](https://github.com/jorgemusin2005-droid/ai-soc-triage-engine/pkgs/container/ai-soc-triage-engine)

#### hardened-mlops-pipeline

```bash
docker pull ghcr.io/jorgemusin2005-droid/hardened-mlops-pipeline:v1.0.0
docker run --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges ghcr.io/jorgemusin2005-droid/hardened-mlops-pipeline:v1.0.0 --input examples/clean.jsonl
```

Procesa el lote limpio incluido y emite una predicción y su resumen JSON. [Paquete en GHCR](https://github.com/jorgemusin2005-droid/hardened-mlops-pipeline/pkgs/container/hardened-mlops-pipeline)

#### automated-infra-auditor

```bash
docker pull ghcr.io/jorgemusin2005-droid/automated-infra-auditor:v1.0.0
docker run --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges ghcr.io/jorgemusin2005-droid/automated-infra-auditor:v1.0.0 --format markdown
```

Genera un informe Markdown de la muestra. Sale con código `1` porque detecta un incumplimiento entre seis controles. [Paquete en GHCR](https://github.com/jorgemusin2005-droid/automated-infra-auditor/pkgs/container/automated-infra-auditor)

[LinkedIn](https://www.linkedin.com/in/jorgeperez2523) · [GitHub](https://github.com/jorgemusin2005-droid)
