# SIEM Lab — Wazuh (single-node) + Shuffle (SOAR)

Ambiente experimental de SIEM orquestrado em Docker Compose para estudo e demonstração:
- Wazuh (manager + indexer + dashboard) em modo single-node.
- Shuffle (SOAR) para automação e orquestração de resposta.
- Agente Wazuh e um container "attacker" para simular brute-force.
- Fluxo para enviar alertas do Wazuh ao Shuffle, acionar um modelo de IA e executar mitigação (ex.: bloqueio de IP).

> **Importante:** este repositório **não usa** `:latest`. As versões são parametrizadas via `.env` e devem ser fixadas manualmente.

## Estrutura
- `docker-compose.yml` — composição principal dos serviços.
- `.env.example` — variáveis (IP do host e versões das imagens); copie para `.env`.
- `scripts/` — scripts de simulação, mitigação e utilitários.
- `playbooks/` — export de workflows do Shuffle (JSON).
- `docs/` — documentação (instalação, testes, guia de vídeo).

## Como começar (resumo)
1. Copie `.env.example` para `.env` e preencha as tags de versão:
   ```bash
   cp .env.example .env
   ```
   Confirme `HOST_IP=192.168.1.47`.
2. Crie a network:
   ```bash
   docker network create siem_net
   ```
3. Suba a stack:
   ```bash
   docker compose up -d
   ```
4. Acesse Wazuh Dashboard em `http://HOST_IP:5601` e Shuffle em `http://HOST_IP:8000`.
5. Siga `docs/INSTALLATION.md` para enrolar agente, configurar o webhook com o Shuffle e simular o brute-force.

## Entregáveis (para a apresentação)
- Link do GitHub.
- Vídeo (3–5 min) demonstrando subida, alerta, análise por IA e mitigação.
- Slides (15 min) com problema, solução, arquitetura, fluxo, resultados e próximos passos.

## Licença
MIT
