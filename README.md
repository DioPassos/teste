# API REST com Node.js + Express

Esta aplicação expõe dois endpoints em JSON:

- `GET /users` → retorna a lista de usuários
- `POST /users` → adiciona um novo usuário

## Executar localmente

1. Instale as dependências:

```bash
npm install
```

2. Inicie a API:

```bash
node server.js
```

3. Teste os endpoints:

```bash
curl http://localhost:3000/users
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Carol"}'
```

## Executar com o runtime local do workspace

Se o ambiente não tiver Node instalado globalmente, use o runtime portátil já baixado no projeto:

```bash
export PATH="$PWD/.runtime/node-v18.19.1-linux-x64/bin:$PATH"
node server.js
```

## Container (Docker)

```bash
docker build -t express-rest-api .
docker run -p 3000:3000 express-rest-api
```

## Kubernetes (Minikube)

```bash
kubectl apply -f k8s-deployment.yaml
kubectl apply -f k8s-service.yaml
kubectl get pods
kubectl get svc
```

## Observabilidade

A API agora expõe um endpoint de métricas em `GET /metrics` para coleta por Prometheus.

- Logs: `kubectl logs`
- Métricas: Prometheus
- Traces: Jaeger/OpenTelemetry
- Visualização: Grafana

Exemplo:

```bash
curl http://localhost:3000/metrics
```
