### Hi, I'm David 👋

DevOps Engineer Intern at CBN and Computer Science student at BINUS University, based in Greater Jakarta, Indonesia.

I build and run the platform our product teams ship on: how code gets built, scanned and deployed, the clusters it runs on, the servers outside them, and the secrets management.

- **CI/CD:** co-built the GitLab CI/CD component catalog used by 25+ services, so onboarding a new service takes under an hour
- **Security in the pipeline:** SAST, secret, dependency and image scanning, plus SBOMs, with results tracked in DefectDojo
- **Kubernetes:** build clusters with Kubespray, and run our GitLab runners on Kubernetes with dedicated nodes per job type
- **GitOps:** one cluster repo plus per-project manifests on Argo CD and Kustomize, each project isolated with its own namespaces, access rules, limits and secrets
- **Releases:** designed our canary flow with Argo Rollouts, with weighted traffic through kgateway and step-by-step promotion
- **Secrets:** replaced a shared admin token with per-workload authentication to OpenBao (JWT, Kubernetes, AppRole), plus TLS certificates delivered by Vault Agent
- **Servers outside Kubernetes:** Ansible roles for PostgreSQL, Valkey and RustFS, tested with Molecule and running in staging and production
- **Observability:** working with the team on metrics with Prometheus and Grafana, and designing logs and traces with OpenTelemetry and OpenSearch

That work lives in private company repositories, so I write about it instead: **[davidchristian.dev/blog](https://davidchristian.dev/blog)**

The repositories here are university, research and hackathon projects.

![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat&logo=gitlab&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat&logo=argo&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)
![OpenBao](https://img.shields.io/badge/OpenBao-2E3440?style=flat&logo=openbao&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat&logo=opentelemetry&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

[Portfolio](https://davidchristian.dev) · [LinkedIn](https://www.linkedin.com/in/david-christian-933545293/) · davidchr71@gmail.com
