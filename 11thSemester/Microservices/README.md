## Інтеграція застосувань на основі мікросервісного підходу

[![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=black)](#)
[![Rust](https://img.shields.io/badge/Rust-fde7d5?style=for-the-badge&logo=rust&logoColor=black)](#)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=OpenTelemetry&logoColor=F5A800)](#)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=Grafana&logoColor=FFFFFF)](#)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=Docker&logoColor=FFFFFF)](#)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=GitHubActions&logoColor=FFFFFF)](#)
[![OpenTofu](https://img.shields.io/badge/OpenTofu-FFDA18?style=for-the-badge&logo=OpenTofu&logoColor=000000)](#)

- **Викладачі**: Волокита А. М., Зоткін К. В., Коровій О. С.
- **Варіант**: *HiveMind Emulator*
- **Оцінка**: 100

### Лабораторні роботи
  1. [Опис рішення і WBS](./Lab1/)
  2. [Реалізація каркасу застосунку](./Lab2/)
  3. [Реалізація механізму отримання і обробки команд від Communication Control](./Lab3/)
  4. [Реалізація механізму телеметрії](./Lab4/)
  5. [Розгортання застосунку на сторонньому сервері](./Lab5/)

Репозиторій з кодом доступний за [посиланням](https://github.com/xairaven/KPI-MBAI) та у форматі **submodule** *(директорія [\*project\*](./project/))*.<br>

### Технічний стек
- Rust *(axum, tokio, tonic, prost, serde, reqwest, rustls, figment)*
- gRPC, Protocol Buffers
- mTLS *(rcgen)*
- OpenTelemetry
- Grafana LGTM *(Loki, Tempo, Prometheus)*
- Docker, Docker Compose
- GitHub Actions, GHCR
- OpenTofu
- AWS *(EC2)*
- Azure *(Container Apps)*
- Caddy
- PlantUML

Використовуйте розміщені матеріали **виключно** для самоперевірки. <br>
Усі права на навчальні матеріали належать викладачу.