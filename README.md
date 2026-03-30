# 🛡️ IP Reputation Scanner API

## 📌 Sobre o projeto
Consiste em um scanner de reputação de IPs, pensado para mapear o nível de risco e vulnerabilidade de um sistema ou aplicação.

A ideia surgiu a partir de um projeto anterior de automação de auditoria de logs, onde a aplicação conseguia localizar IPs maliciosos tentando conexão com o sistema cliente. Diante disso surgiu a necessidade de um novo passo: mapear esses IPs e entender o nível de risco e as informações sobre eles — e assim nasceu esse projeto.

## 🚀 Tecnologias utilizadas
- **JavaScript** com **Node.js**
- **Express** — criação das rotas e servidor HTTP
- **Axios** — consumo da API externa AbuseIPDB
- **PostgreSQL** — armazenamento local dos resultados
- **dotenv** — gerenciamento de variáveis de ambiente

## ⚙️ Como funciona

| Método | Rota | O que faz |
|---|---|---|
| POST | `/scan/ip` | Consulta um IP na AbuseIPDB e salva no banco |
| GET | `/scan/history` | Retorna todos os IPs já verificados |

## 🕹️ Como rodar

1. Configure as variáveis de ambiente no arquivo `.env`:
```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ip_monitor
DB_USER=postgres
DB_PASSWORD=sua_senha
ABUSEIPDB_KEY=sua_chave
```

2. Instale as dependências:
```bash
npm install
```

3. Suba o servidor:
```bash
node src/index.js
```

4. Use o **Insomnia** ou **Postman** para consumir a API. Exemplo de body para o POST:
```json
{
    "ip": "118.25.6.39"
}
```

## 🧠 O que aprendi

Esse projeto foi meu primeiro contato prático com desenvolvimento backend em Node.js. O maior desafio foi entender a arquitetura do `index.js` — como o servidor sobe, registra as rotas e começa a escutar requisições, e como todas as peças se conectam.

O que mais me surpreendeu foi perceber o potencial de escalabilidade do projeto — com a estrutura criada, é possível adicionar novas rotas, integrar outras APIs de threat intelligence e até construir um sistema completo de monitoramento de rede, evoluindo naturalmente a partir do projeto de análise de logs.