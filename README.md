# Specs-Vision Pro

Industrial safety vision system built for NVIDIA DeepStream and Jetson Orin.

## System Overview

Specs-Vision Pro is an Edge-Cloud computer vision system designed for real-time PPE enforcement and safety-zone monitoring in industrial environments.

### Architecture

- **Edge (Jetson Orin)**: Performs real-time inference using DeepStream, handles local alerts (GPIO/Audio), and buffers data locally (SQLite).
- **Cloud**: Ingests metadata via MQTT, provides long-term analytics, and manages the model lifecycle (TAO/OTA).

## Directory Structure

- `edge/`: Edge-side pipeline, logic, and alerting.
- `cloud/`: Ingestion, analytics, and model retraining.
- `shared/`: Configuration and protocol schemas common to both.
- `infra/`: Deployment (Docker, systemd) and provisioning.
- `configs/`: Centralized environment and application configuration.
