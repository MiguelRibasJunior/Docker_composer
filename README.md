# Projeto Final - Wiki.js com Docker Compose

## Descrição do Projeto 
Este projeto implementa uma infraestrutura de produção utilizando Docker e Docker Compose para implantar o Wiki.js com PostgresSQL como banco de dados.

A solução segue as melhores praticas de mercado, incluindo:
-Isolamento de rede
-Persistência de dados com volumes nomeados
-Zero hardcoding de credenciais
-Ordem de inicialização com healthcheck 

---

## Pré-requisitos

Antes de começar, certifique-se de ter instalado:

docker --version 
docker compose version

### Instalação do Docker

&&Windows&&
-Baixe o Docker Desktop em: https://www.docker.com/products/docker-desktop/
-Execute o instalador(Caso apareça que esta isntalando linux fique tranquilo )
-Reinicie o computador se necessário.