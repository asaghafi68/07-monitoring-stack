# Architecture

## Monitoring Server

Services running on monitoring-server:

* Prometheus
* Grafana
* Alertmanager
* Node Exporter

## Staging Node

Services running on staging-01:

* Application Container
* Node Exporter

## Monitoring Flow

Node Exporter → Prometheus → Alertmanager → Grafana

## Collected Metrics

* CPU Usage
* Memory Usage
* Disk Usage
* Network Usage
* Docker Metrics

