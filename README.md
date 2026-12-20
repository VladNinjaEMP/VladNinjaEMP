# Hi there, I'm Vlad 👋

Aspiring **DevSecOps & Infrastructure Engineer** passionate about Linux administration, configuration management, network security, container hardening, Infrastructure as Code, secret scanning, cryptography, and automated CI/CD pipelines.

### 🛠️ Tech Stack & Security Tools
`Linux (Ubuntu)` • `Bash Scripting` • `Python` • `Ansible` • `Terraform (IaC)` • `Docker & Docker Compose` • `Redis` • `Network Security (Raw Sockets)` • `Git & GitHub Actions`

### 🚀 Featured Security & DevOps Projects

1. **[Ansible Linux Security Baseline](https://github.com/VladNinjaEMP/ansible-linux-baseline)**
   * Idempotent **Ansible** playbook applying a restricted baseline directory and hardened SSH drop-in policy template, verified across repeat runs in CI.
2. **[Secret Leak Scanner](https://github.com/VladNinjaEMP/secret-leak-scanner)**
   * Lightweight **Python** scanner detecting hardcoded tokens, cloud access keys, private key headers, and passwords with automated CI verification.
3. **[Terraform Docker Lab (Infrastructure as Code)](https://github.com/VladNinjaEMP/terraform-docker-lab)**
   * Declarative HCL configuration provisioning an isolated Docker bridge network and `nginx:alpine` service, validated with `terraform fmt` and `validate` in CI.
4. **[Network Packet Guard — Raw Socket IDS & Port Scan Detector](https://github.com/VladNinjaEMP/network-packet-guard)**
   * Zero-dependency **Python** IDS parsing binary IPv4/TCP headers via raw sockets to detect TCP SYN port scans in real time, verified with **Bandit** CI.
5. **[Secure URL Guard — Multi-Container Phishing API](https://github.com/VladNinjaEMP/secure-url-guard)**
   * Microservice security API built with **Python (Flask)**, **Redis**, and **Docker Compose** over an isolated bridge network, featuring automated integration tests in GitHub Actions.
6. **[Linux Server Hardening Auditor (Pure Bash)](https://github.com/VladNinjaEMP/linux-hardening-auditor)**
   * Zero-dependency **Bash** compliance & security scanner auditing file permissions, firewall status, and SSH configuration with **ShellCheck** CI.
7. **[Containerized Security Log Analyzer](https://github.com/VladNinjaEMP/docker-log-analyzer)**
   * Python-based SSH brute-force detection engine packaged inside a hardened, non-root **Docker** container with automated CI verification.
8. **[Zero-Knowledge CLI File Vault](https://github.com/VladNinjaEMP/secure-file-vault)**
   * Command-line file encryption tool using **AES-256 (Fernet)** and **PBKDF2-HMAC-SHA256** (600,000 iterations + random 16-byte salts).
9. **[System Health & Port Security Monitor](https://github.com/VladNinjaEMP/system-health-monitor)**
   * Automated Linux host health auditor and TCP port scanner integrated with **Bandit SAST** security scanning in GitHub Actions.
