# Jorge Pérez

**DevSecOps · Infraestructura, seguridad e IA aplicada**

Diseño y automatizo sistemas que conectan infraestructura, datos y seguridad. Mi base en ASIR me permite operar redes y servicios, mi especialización en IA y Big Data me permite convertir telemetría en decisiones y mi formación actual en Ciberseguridad orienta esas decisiones hacia controles verificables.

| Capa | Áreas de trabajo |
| --- | --- |
| **Sistemas y cloud** | Linux, Windows Server, redes TCP/IP, virtualización, Docker, Kubernetes, Bash, PowerShell y GitHub Actions |
| **Ciberseguridad** | Hardening, gestión de vulnerabilidades, SIEM/SOAR, Threat Intelligence, seguridad cloud y de IA. Formación en Blue Team y Red Team. |
| **IA y datos** | Python, SQL, Apache Spark, ETL, Machine Learning, LLMs y validación de artefactos |

## De la telemetría a la contención

```mermaid
flowchart LR
    A["Syslog / Suricata"] --> B["Normalización de alertas"]
    B --> C["Clasificación local"]
    C --> D{"Confianza y alcance"}
    D --> E["Revisión y trazabilidad"]
    D --> F["Playbook de contención"]
    F --> G["Registro del resultado"]
```

## Proyectos destacados

| Proyecto | Problema y arquitectura | Evidencia |
| --- | --- | --- |
| **[ai-soc-triage-engine](https://github.com/jorgemusin2005-droid/ai-soc-triage-engine)** | Prioriza alertas con Syslog/EVE → Naive Bayes → decisión SOAR. | 4/4 clasificaciones correctas en el conjunto sintético de prueba. |
| **[hardened-mlops-pipeline](https://github.com/jorgemusin2005-droid/hardened-mlops-pipeline)** | Verifica el artefacto y filtra entradas antes de la inferencia en un contenedor distroless. | 1 entrada válida y 2 rechazos esperados en el lote de prueba. |
| **[automated-infra-auditor](https://github.com/jorgemusin2005-droid/automated-infra-auditor)** | Convierte evidencia de Linux y Docker en informes y permite remediar con Ansible. | 6 controles evaluados en la muestra y 1 incumplimiento detectado. |
| **[Pipeline de Datos ETL](https://github.com/jorgemusin2005-droid/Pipeline-de-Datos-ETL)** | Procesa viajes de NYC Taxi con Spark → Bronze/Silver/Gold → MySQL. | 3 capas de datos y 5 tablas de salida definidas en el pipeline. |

[LinkedIn](https://www.linkedin.com/in/jorgeperez2523) · [GitHub](https://github.com/jorgemusin2005-droid)
