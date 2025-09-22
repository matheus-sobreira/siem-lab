# Instalação e Primeiros Passos

## 1) Pré-requisitos
- Docker e Docker Compose instalados.
- IP fixo ou reservado para a máquina host.
- Rede Docker dedicada: `docker network create siem_net`

## 2) Configurar variáveis
- Copie `.env.example` para `.env`.
- Edite o arquivo `.env` e defina as versões (nunca use `latest`).
- Confirme que `HOST_IP=192.168.1.47`.

## 3) Subir a stack
- Execute `docker compose up -d`.
- Verifique com `docker compose ps`.

## 4) Acessos
- Wazuh Dashboard: http://192.168.1.47:5601  
- Shuffle: http://192.168.1.47:8000  

## 5) Próximos passos
- Enrolar o agent no Wazuh (Dashboard → Agents → Deploy new agent).  
- Configurar saída de alertas do Wazuh para o Shuffle (via webhook/HTTP).  
- Criar workflow no Shuffle: receber alerta → enriquecer → consultar IA → mitigar.  
