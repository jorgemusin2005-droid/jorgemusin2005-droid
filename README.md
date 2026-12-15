<p>
  <a href="https://jorgeperezdelrey.github.io/en.html"><picture>
    <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/jorgeperezdelrey/jorgeperezdelrey/main/assets/banner-compact.svg">
    <img src="assets/banner.svg" width="100%" alt="Jorge Pérez del Rey · Junior DevOps / Cloud &amp; Systems · Open to work · Guadalajara, Spain · Linux, Docker, Python, GitHub Actions, PostgreSQL and Git">
  </picture></a>
</p>

I started in IT support and backend development. Now I use Terraform, Docker and Python to automate deployments and test how services recover after an update.

<p align="center">
  <a href="https://jorgeperezdelrey.github.io/en.html"><img src="assets/portfolio.svg" alt="Portfolio"></a>&nbsp;&nbsp;<a href="CV.md"><img src="assets/cv.svg" alt="View CV"></a>
  <a href="https://www.linkedin.com/in/jorgeperez2523/"><img src="assets/linkedin.svg" alt="LinkedIn"></a>&nbsp;&nbsp;<a href="mailto:jorgemusin.2005@gmail.com"><img src="assets/email.svg" alt="Email"></a>
</p>

<p>
  <a href="https://github.com/jorgeperezdelrey?tab=repositories"><picture>
    <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/jorgeperezdelrey/jorgeperezdelrey/main/assets/projects-compact.svg">
    <img src="assets/projects.svg" width="100%" alt="01 / Portfolio · Selected projects · See all repositories on GitHub">
  </picture></a>
</p>

<p>
  <a href="https://github.com/jorgeperezdelrey/terraform-docker-infrastructure"><picture>
    <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/jorgeperezdelrey/jorgeperezdelrey/main/assets/terraform-compact.svg">
    <img src="assets/terraform.svg" width="100%" alt="Terraform + Docker · Five application containers and three monitoring containers. Prometheus evaluates four alerts. All 12 tasks survived the frontend upgrade. Open the repository.">
  </picture></a>
</p>

<p>
  <a href="https://jorgeperezdelrey.github.io/active-directory/en.html"><picture>
    <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/jorgeperezdelrey/jorgeperezdelrey/main/assets/active-directory-compact.svg">
    <img src="assets/active-directory.svg" width="100%" alt="Active Directory Lab · Try five Windows support tickets in the browser, covering DNS, DHCP, Group Policy and file permissions.">
  </picture></a>
</p>

<p align="center">
  <a href="https://github.com/jorgeperezdelrey/active-directory-lab"><strong>Active Directory Lab on GitHub</strong></a> · <a href="https://jorgeperezdelrey.github.io/active-directory/en.html">Try the simulator</a> · <a href="https://jorgeperezdelrey.github.io/active-directory/">Simulador en español</a>
</p>

<p align="center">
  <a href="https://github.com/jorgeperezdelrey/docker-compose-task-manager"><img width="406" src="assets/project-board.webp" alt="Docker Compose Task Manager · A Kanban board with five services, live health checks and integration tests through Nginx."></a>
  <a href="https://github.com/jorgeperezdelrey/automated-infra-auditor"><img width="406" src="assets/project-audit.webp" alt="Linux &amp; Docker Auditor · A Python CLI checks six settings and reports missing evidence separately from failed checks."></a>
  <a href="https://github.com/jorgeperezdelrey/hardened-mlops-pipeline"><img width="406" src="assets/project-mlops.webp" alt="Model &amp; Input Validation · An offline MLOps pipeline checks the model digest and validates each record before inference."></a>
  <a href="https://github.com/jorgeperezdelrey/erp-obras-demo"><img width="406" src="assets/project-erp.webp" alt="Construction ERP · Four screens show estimates, project costs and supplier invoices with fictional data."></a>
</p>

<details>
<summary><strong>Project walkthroughs, test results and CI runs</strong></summary>

[![Docker deployment checked by GitHub Actions](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure/actions/workflows/verify.yml)

- **[Terraform + Docker](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure)** · A second Terraform plan proposed no changes. [Grafana](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure/blob/main/docs/grafana.png) shows service recovery after the upgrade.<br>
  [Architecture](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure#architecture) · [Terraform code](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure/blob/main/infra/main.tf) · [20 test results](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure/blob/main/docs/test-run.txt) · [Linux troubleshooting notes](https://github.com/jorgeperezdelrey/terraform-docker-infrastructure/blob/main/docs/linux-provider-lock.md)
- **[Active Directory Lab](https://github.com/jorgeperezdelrey/active-directory-lab)** · Compare share permissions with NTFS permissions to investigate why a sales user can read an order but cannot save it.<br>
  [PowerShell scripts](https://github.com/jorgeperezdelrey/active-directory-lab/tree/main/scripts) · [Test runs](https://github.com/jorgeperezdelrey/active-directory-lab/actions/workflows/check.yml) · [English simulator](https://jorgeperezdelrey.github.io/active-directory/en.html) · [Simulador en español](https://jorgeperezdelrey.github.io/active-directory/)
- **[Docker Compose Task Manager](https://github.com/jorgeperezdelrey/docker-compose-task-manager)** · The API tests retry a request and check that stale edits return HTTP 409.<br>
  [Kanban board](assets/board.jpg) · [CI runs](https://github.com/jorgeperezdelrey/docker-compose-task-manager/actions/workflows/devsecops.yml)
- **[Linux & Docker Auditor](https://github.com/jorgeperezdelrey/automated-infra-auditor)** · The sample flags one of six checks by design.<br>
  [Example report](assets/audit.jpg) · [CI runs](https://github.com/jorgeperezdelrey/automated-infra-auditor/actions/workflows/devsecops.yml)
- **[Model & Input Validation](https://github.com/jorgeperezdelrey/hardened-mlops-pipeline)** · The sample batch accepts one record and rejects two.<br>
  [Batch results](assets/mlops.jpg) · [CI runs](https://github.com/jorgeperezdelrey/hardened-mlops-pipeline/actions/workflows/devsecops.yml)
- **[Construction ERP](https://github.com/jorgeperezdelrey/erp-obras-demo)** · [Follow an estimate through to job costs, margins and supplier invoices](https://github.com/jorgeperezdelrey/erp-obras-demo/tree/main/docs/capturas).

</details>

<p>
  <a href="https://jorgeperezdelrey.github.io/assets/Jorge-Perez-del-Rey-CV.pdf"><picture>
    <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/jorgeperezdelrey/jorgeperezdelrey/main/assets/experience-compact.svg">
    <img src="assets/experience.svg" width="100%" alt="02 / Work history · Experience · View CV as PDF">
  </picture></a>
</p>

**Cloud & Software Developer** · Overelec · Feb–May 2026<br>
I built REST APIs, automated financial workflows in an ERP and optimised MySQL queries. I used Docker to give the team a consistent development environment.

**IT Systems & Support Technician Intern** · Kualum Technologies · Mar–Jun 2025<br>
I resolved L1/L2 support incidents, administered systems and deployed TCP/IP networks for business clients.

<p>
  <a href="https://jorgeperezdelrey.github.io/en.html#formacion"><picture>
    <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/jorgeperezdelrey/jorgeperezdelrey/main/assets/education-compact.svg">
    <img src="assets/education.svg" width="100%" alt="03 / Studies · Education · View in portfolio">
  </picture></a>
</p>

**Professional Master’s in Cybersecurity Management, Ethical Hacking and Offensive Security**<br>
EIP International Business School · Nov 2026–present

**Specialisation Programme in Artificial Intelligence and Big Data**<br>
IES Arcipreste de Hita · 2025–2026

**Higher Technician Diploma in Network Systems Administration (ASIR)**<br>
IES Brianda de Mendoza · 2023–2025

<p>
  <a href="mailto:jorgemusin.2005@gmail.com"><picture>
    <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/jorgeperezdelrey/jorgeperezdelrey/main/assets/contact-compact.svg">
    <img src="assets/contact.svg" width="100%" alt="04 / Contact · Let’s talk · Email Jorge">
  </picture></a>
</p>

I’m looking for a junior role in DevOps, cloud or systems administration. [Email me](mailto:jorgemusin.2005@gmail.com) · [LinkedIn](https://www.linkedin.com/in/jorgeperez2523/)

**ES** · Busco un puesto junior en DevOps, cloud o sistemas. [Ver el portfolio en español](https://jorgeperezdelrey.github.io/#proyectos).
