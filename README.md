![Jorge Pérez del Rey · Junior DevOps / Cloud & Systems · Linux, Terraform, Docker, Python and GitHub Actions](assets/banner.svg)

**Open to junior DevOps, cloud and systems roles** · Guadalajara, Spain

[![Portfolio](assets/portfolio.svg)](https://jorgeperezdelrey.github.io/) [![LinkedIn](assets/linkedin.svg)](https://www.linkedin.com/in/jorgeperez2523/) [![Email](assets/email.svg)](mailto:jorgemusin.2005@gmail.com) [![View CV](assets/cv.svg)](CV.md)

I started in IT support, troubleshooting TCP/IP networks and resolving L1/L2 incidents. I later built REST APIs and optimised SQL queries. Now I use Terraform, Docker and Python to make deployments repeatable and check what happens when services restart.

## [Terraform + Docker infrastructure](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure)

I deployed a task board with **five application containers and three monitoring containers**. Prometheus evaluates four alerts, and [Grafana shows how the board recovered after a frontend update](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure/blob/main/docs/grafana.png). A second Terraform plan proposed no changes. All 12 tasks survived the upgrade.

[![Docker deployment checked by GitHub Actions](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure/actions/workflows/verify.yml)

[Architecture](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure#architecture) · [Terraform code](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure/blob/main/infra/main.tf) · [20 test results](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure/blob/main/docs/test-run.txt) · [Linux troubleshooting notes](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure/blob/main/docs/linux-provider-lock.md)

## More projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/jorgeperezdelrey/automated-infra-auditor"><img width="100%" src="assets/audit.jpg" alt="Example report"/></a>
      <p><strong><a href="https://github.com/jorgeperezdelrey/automated-infra-auditor">Linux & Docker auditor</a></strong></p>
      <p>A Python CLI distinguishes missing evidence from failed controls. The sample flags one of six checks by design.</p>
      <a href="assets/audit.jpg">Example report</a> · <a href="https://github.com/jorgeperezdelrey/automated-infra-auditor/actions/workflows/devsecops.yml">CI runs</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/jorgeperezdelrey/docker-compose-task-manager"><img width="100%" src="assets/board.jpg" alt="Kanban board"/></a>
      <p><strong><a href="https://github.com/jorgeperezdelrey/docker-compose-task-manager">Docker Compose Task Manager</a></strong></p>
      <p>The original task board. API tests retry a request and check that stale edits return HTTP 409.</p>
      <a href="assets/board.jpg">Kanban board</a> · <a href="https://github.com/jorgeperezdelrey/docker-compose-task-manager/actions/workflows/devsecops.yml">CI runs</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/jorgeperezdelrey/hardened-mlops-pipeline"><img width="100%" src="assets/mlops.jpg" alt="Batch results"/></a>
      <p><strong><a href="https://github.com/jorgeperezdelrey/hardened-mlops-pipeline">Offline MLOps pipeline</a></strong></p>
      <p>The pipeline checks the model digest before scoring. The sample batch accepts one record and rejects two.</p>
      <a href="assets/mlops.jpg">Batch results</a> · <a href="https://github.com/jorgeperezdelrey/hardened-mlops-pipeline/actions/workflows/devsecops.yml">CI runs</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/jorgeperezdelrey/erp-obras-demo"><img width="100%" src="assets/erp.jpg" alt="Visual walkthrough"/></a>
      <p><strong><a href="https://github.com/jorgeperezdelrey/erp-obras-demo">Construction ERP</a></strong></p>
      <p>Four screens follow an estimate through to job costs, margins and supplier invoices. All records are fictional.</p>
      <a href="https://github.com/jorgeperezdelrey/erp-obras-demo/tree/main/docs/capturas">All four screenshots</a>
    </td>
  </tr>
</table>

## Education

- **Professional Master’s in Cybersecurity Management, Ethical Hacking and Offensive Security** · EIP International Business School · Nov 2026–present
- **Specialisation Programme in Artificial Intelligence and Big Data** · IES Arcipreste de Hita · 2025–2026
- **Higher Technician Diploma in Network Systems Administration (ASIR)** · IES Brianda de Mendoza · 2023–2025

**ES** · Busco un puesto junior en DevOps, cloud o sistemas. [Ver el portfolio en español](https://jorgeperezdelrey.github.io/#proyectos).
