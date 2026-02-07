# Monitoramento Flask (Heroku) com Grafana e Prometheus

Este repositório contém a infraestrutura necessária para monitorar uma aplicação Flask hospedada no Heroku utilizando Prometheus e Grafana via Docker.

## 🚀 Como Iniciar

Siga os passos abaixo para subir a stack de monitoramento:

### 1. Configuração do Target

Abra o arquivo "prometheus.yml" e altere a URL para o endereço da sua aplicação:

```yaml
static_configs:
- targets: ["your-app-url.com"]
```

### 2. Subir os Containers

No terminal, dentro da pasta raiz do projeto, execute:

```bash
docker-compose up -d
```

### 3. Acesso às Ferramentas

* **Grafana:** Acesse http://localhost:3000
* **Usuário:** admin
* **Senha:** admin


* **Prometheus (Status):** Acesse http://localhost:9090/targets para verificar se a aplicação está sendo coletada corretamente (Status: UP).

---

## 📊 Configuração do Dashboard no Grafana

Após logar no Grafana, siga estes passos para visualizar os dados:

1. Vá em "Connections" > "Data Sources" > "Add Data Source".
2. Selecione "Prometheus".
3. No campo "URL", utilize: "http://prometheus:9090".
4. Clique em "Save & Test".

### Query para Endpoints mais lentos (Latência)

Para criar um gráfico de latência média, utilize a seguinte query PromQL no seu painel:

```promql
topk(5, sum by (endpoint) (rate(flask_http_request_duration_seconds_sum[5m])) / sum by (endpoint) (rate(flask_http_request_duration_seconds_count[5m])))
```

---

## 📁 Estrutura do Projeto

* "docker-compose.yml": Definição dos serviços Grafana e Prometheus.
* "prometheus.yml": Configuração de scrape (coleta) das métricas no Heroku.
* "grafana_data/": Pasta ignorada pelo Git (contém os dados persistentes do Grafana).
* "prometheus_data/": Pasta ignorada pelo Git (contém o histórico de métricas).

---

## ⚠️ Requisitos na Aplicação Flask

Para que a coleta funcione, a aplicação no Heroku deve possuir o pacote "prometheus-flask-exporter" configurado com "group_by='endpoint'".
