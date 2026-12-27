# SentinelFlow

SentinelFlow is an open-source project aiming to build an explainable
AI-powered network intrusion detection and incident response platform. Its
goal is to combine network traffic analysis and machine learning to address
alerts from traditional intrusion detection systems that lack sufficient
explanation, making potential threats more understandable, accessible, and
actionable.

## Project Status

SentinelFlow is in its initial planning and foundation stage. This repository
currently contains project documentation and issue templates; it does not yet
contain application source code, dependency manifests, or commands for
installing, running, or testing an application.

The features and technologies described below are planned or proposed, not
implemented functionality.

## Planned Capabilities

- Network traffic monitoring and suspicious-pattern analysis
- AI-powered threat detection
- Explainable alerts that identify factors behind a classification
- Classification of activities such as port scanning and denial-of-service
  patterns
- A security dashboard for activity, alerts, and threat statistics
- Incident investigation and reporting

## Proposed Technology Stack

These technologies are proposed by the existing project documentation and are
not currently installed dependencies:

| Area | Proposed technology |
| --- | --- |
| Backend | Python, Flask or FastAPI |
| Frontend | React, TypeScript, Recharts |
| Machine learning | Python, scikit-learn, Pandas, NumPy |
| Traffic analysis | Scapy |
| Storage | SQLite or PostgreSQL |
| Deployment | Docker |

## Repository Structure

- [`.github/`](.github/) - Issue templates.
- [`backend/`](backend/README.md) - Planned backend services and REST APIs.
- [`datasets/`](datasets/README.md) - Dataset sourcing and handling guidance.
- [`docs/`](docs/) - Architecture and project roadmap documentation.
  - [`architecture.md`](docs/architecture.md) - Proposed system architecture.
  - [`roadmap.md`](docs/roadmap.md) - Planned project phases.
- [`frontend/`](frontend/README.md) - Planned web dashboard.
- [`ml/`](ml/README.md) - Planned machine-learning components.
- [`tests/`](tests/README.md) - Planned automated tests.
- [`.gitignore`](.gitignore) - Git ignore rules.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) - Contribution workflow and guidelines.
- [`LICENSE`](LICENSE) - MIT license.

The module directories currently contain planning documentation, not runnable
implementations.

## Getting Started

To browse the repository documentation locally:

```sh
git clone https://github.com/codewithsinchana/SentinelFlow.git
cd SentinelFlow
```

## Development Roadmap

The original roadmap has seven planned phases:

1. Foundation and Architecture
2. Network Traffic Analysis
3. AI-Based Intrusion Detection
4. Explainable AI
5. Security Dashboard
6. Incident Management
7. Testing and Deployment

See [docs/roadmap.md](docs/roadmap.md) for the full phase details. All phases
remain planned and may evolve based on community feedback.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the
contributor guide and the
[open issues](https://github.com/codewithsinchana/SentinelFlow/issues) to find
work.

## License

SentinelFlow is distributed under the [MIT License](LICENSE).
