# IoT Catalog Hub: Project Overview

## Summary

IoT Catalog Hub is a microservice catalog of IoT devices with telemetry ingestion, trigger rules, and message routing. The platform allows registering devices, receiving and storing telemetry in real time, defining business rules that react to events, and routing messages to appropriate consumers, such as alerts, automation logic, or archival storage.

## Architecture

Django serves as the API Gateway and provides an admin UI.
Python agents collect and send telemetry using MQTT or HTTP.
A Java service processes and applies trigger rules.
A Scala service performs streaming processing and metric aggregation.

## Storage

PostgreSQL stores metadata and configuration.
For time-series telemetry storage use TimescaleDB or a separate PostgreSQL table with partitioning.
Use Kafka or RabbitMQ as the messaging broker or queue.

## Containers and infrastructure

Docker Compose is used for the local monolith and for the dev environment.
When splitting into microservices, package each service in Docker. CI builds .deb packages for services and publishes them to an internal APT repository.
For demos, use Debian or Ubuntu as the base Linux inside each container, and provide a separate orchestration container based on `docker:dind` for scenarios where `docker-compose` is brought up from inside a container via script.

## Plan

### Month 1. MVP as a monolith

#### Week 1. Project design and setup

Define requirements, API endpoints, and DB schema. Prepare a repository with a Django project template, PostgreSQL configuration, a basic UI (Django admin or a simple React app), Dockerfile and `docker-compose.yml` for the monolith. Document minimal use cases: device registration, telemetry submission, viewing recent metrics, creating a simple rule such as threshold → alert. Assign team roles.

#### Week 2. Core API and data models

Create Device, Telemetry, Rule, and Event models. Support telemetry ingestion via HTTP POST and a simple MQTT endpoint. Store telemetry in PostgreSQL with proper indexes. Write unit tests for models and endpoints.

#### Week 3. Background tasks and first integrations

Add Celery and Redis for rule processing and asynchronous jobs. Implement a simple Rule Processor inside the monolith that periodically checks new telemetry records and generates events. Set up basic logging and metrics with a Prometheus exporter or a `/metrics` endpoint.

#### Week 4. MVP demo and evaluation

Run a demo and gather feedback. Fix critical bugs and prepare a checklist for splitting into microservices. Produce initial documentation: architecture diagram, Postman or Swagger API spec, and docker-compose launch instructions.

### Month 2. Split into microservices

#### Week 5. Splitting plan and contracts

Define services. Recommended set includes Auth & API Gateway (Django), Device Registry (Python), Telemetry Ingestor (Python agent plus lightweight HTTP/MQTT receiver), Rule Engine (Java Spring Boot), Stream Aggregator (Scala with Akka Streams or Spark Streaming), Worker (Celery), and Notification Service (Python or Java). Specify API contracts and message schemas such as JSON or Avro if using Kafka. Prepare separate repositories or a monorepo layout.

#### Week 6. Extract Auth & Gateway, Device Registry

Move authentication and basic device CRUD into a separate Django service. Configure a reverse proxy such as NGINX and API Gateway rules. Begin implementing Python agents to simulate devices. Create CI jobs that run unit tests for each service.

#### Week 7. Telemetry Ingestor and Stream Aggregator

Deploy the Scala streaming service. Configure telemetry flow through Kafka or RabbitMQ. The Telemetry Ingestor validates messages and pushes them to the broker. Implement simple aggregations such as rolling averages and windowed counts.

#### Week 8. Rule Engine in Java

Implement a service that subscribes to events or streams, evaluates rules including thresholds, rate and composite conditions, and publishes results to the Notification Service or an Event Store. Package the Java service as a `.deb` using FPM or dpkg-tools and add a CI job to build the `.deb` artifact.

#### Week 8 addendum. Docker and Linux-inside workflow

Create an example Dockerfile based on `debian:bookworm` showing how image build installs an internal package from your APT repo. Prepare an orchestration container based on `docker:dind` with a simple script that runs `docker-compose` for demonstrations.

### Month 3. Refactoring, tuning, integration, CI/CD

#### Week 9. CI/CD for .deb and Docker images

Set up GitHub Actions or GitLab CI. Pipeline steps include linting, unit tests, building `.deb`, pushing to an internal APT repository such as reprepro or aptly, Docker build where the Dockerfile runs `apt-get install <package>`, and pushing images to a registry. Add a job for integration tests in an ephemeral environment.

#### Week 10. Automated integration tests and staging

Configure a test environment using docker-compose or k3s/minikube. Execute end-to-end scenarios by simulating devices, verifying streaming, triggering rules, and delivering notifications. Implement smoke tests for each service.

#### Week 11. Performance and reliability optimization

Configure connection pooling for PostgreSQL with pgbouncer, optimize indexes and partitioning for telemetry tables, and profile Python code. Tune JVM and Scala parameters. Add retry with backoff for inter-service communication and a circuit breaker pattern where appropriate.

#### Week 12. Monitoring, security, and final demo

Set up Prometheus and Grafana dashboards with metrics for latency, throughput, queue lag, and error rates. Add alerting rules. Perform basic security checks including authentication, rate limiting, and TLS for external connections. Prepare demo scenarios, deployment instructions, and an evaluation checklist.

## Technical notes and practical tips

Use FPM or standard `dpkg` methods for packaging services into `.deb`. Host an internal APT repository with reprepro or aptly. CI uploads `.deb` and updates the repo index. Dockerfiles can install packages from that repo during image build.

For Docker-in-Docker demos use `docker:dind` or a Debian-based container with the Docker CLI and access to the Docker socket. Explain risks of exposing the Docker socket and limit this practice to controlled labs.

Choose Kafka for streaming and scalability, or RabbitMQ for simplicity. When using Kafka consider Avro schemas and a schema registry for robust message contracts.

Implement TLS for external endpoints, use JWT for authentication, enable rate limiting, and add basic access controls to the internal APT repository. Back up PostgreSQL and rotate logs.

## Expected artifacts on completion

A working MVP and microservice stack in staging.
CI/CD pipelines that automate `.deb` builds and Docker image deployment.
An internal APT repository with packaged services.
An orchestration container demo using `docker:dind` with a startup script.
Test scripts for device simulation and end-to-end integration tests.
Documentation including an architecture diagram, OpenAPI specs, and deployment instructions.
