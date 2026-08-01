# Observabilidade

A aplicação já está preparada para ser observada em um cluster Kubernetes com ferramentas comuns.

- Logs: `kubectl logs`
- Métricas: Prometheus
- Traces: Jaeger/OpenTelemetry
- Visualização: Grafana

## Fluxo sugerido

1. Exporte métricas da aplicação com Prometheus.
2. Colete traces com OpenTelemetry/Jaeger.
3. Use Grafana para visualizar dashboards.
