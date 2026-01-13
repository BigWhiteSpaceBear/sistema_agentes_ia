# RAGFlow + Ollama + CrewAI - Configuração Integrada

Este projeto integra o **RAGFlow** (motor RAG de código aberto) com **Ollama** (LLM local) e **CrewAI** (framework de agentes) em uma configuração Docker unificada.

## Pré-requisitos

- **Docker Desktop** >= 24.0.0
- **Docker Compose** >= v2.26.1
- **RAM** >= 16 GB (recomendado 32 GB)
- **Disco** >= 50 GB livres
- **Windows com WSL2** ou Linux

## Instalação Rápida

### 1. Configurar WSL2 (Windows)

Abra o **PowerShell como Administrador** e execute:

```powershell
wsl -d docker-desktop -u root
sysctl -w vm.max_map_count=262144
exit
```

Para tornar permanente, adicione ao arquivo `/etc/sysctl.conf` dentro do WSL:
```
vm.max_map_count=262144
```

### 2. Iniciar os Serviços

```bash
# Entre no diretório do projeto
cd ragflow-integrado

# Inicie todos os serviços
docker-compose up -d

# Aguarde a inicialização (pode levar 3-5 minutos)
docker logs -f ragflow
```

### 3. Verificar Status

Aguarde até ver a seguinte mensagem nos logs:

```
     ____   ___    ______ ______ __
    / __ \ /   |  / ____// ____// /____  _      __
   / /_/ // /| | / / __ / /_   / // __ \| | /| / /
  / _, _// ___ |/ /_/ // __/  / // /_/ /| |/ |/ /
 /_/ |_|/_/  |_|\____//_/    /_/ \____/ |__/|__/

 * Running on all addresses (0.0.0.0)
```

### 4. Acessar os Serviços

| Serviço | URL | Descrição |
|---------|-----|-----------|
| **RAGFlow** | http://localhost | Interface principal do RAGFlow |
| **RAGFlow API** | http://localhost:9380 | API REST do RAGFlow |
| **CrewAI App** | http://localhost:8501 | Aplicação Streamlit com CrewAI |
| **MinIO Console** | http://localhost:9001 | Console de armazenamento |
| **Ollama** | http://localhost:11434 | API do Ollama |

## Configuração do RAGFlow

### 1. Criar Conta

1. Acesse http://localhost
2. Clique em "Sign Up" para criar uma conta
3. Faça login com suas credenciais

### 2. Configurar LLM (Ollama)

1. No RAGFlow, vá em **Settings** > **Model Providers**
2. Adicione o Ollama:
   - **Provider**: Ollama
   - **Base URL**: `http://ollama:11434`
   - **Model**: `llama3.1` (ou outro modelo instalado)

### 3. Instalar Modelo no Ollama

```bash
# Acesse o container do Ollama
docker exec -it ollama ollama pull llama3.1

# Ou outros modelos
docker exec -it ollama ollama pull mistral
docker exec -it ollama ollama pull codellama
```

### 4. Criar Dataset

1. No RAGFlow, vá em **Knowledge Base** > **Create Dataset**
2. Faça upload dos seus documentos (PDF, Word, TXT, etc.)
3. Aguarde o processamento

### 5. Obter API Key

1. Vá em **Settings** > **API Keys**
2. Crie uma nova API Key
3. Copie a chave gerada

### 6. Configurar CrewAI App

1. Acesse http://localhost:8501
2. Na barra lateral, insira:
   - **API Key**: A chave obtida no passo anterior
   - **Dataset ID**: O ID do dataset criado
3. Comece a fazer perguntas!

## Comandos Úteis

```bash
# Ver logs de todos os serviços
docker-compose logs -f

# Ver logs de um serviço específico
docker logs -f ragflow
docker logs -f ollama

# Reiniciar um serviço
docker-compose restart ragflow

# Parar todos os serviços
docker-compose down

# Parar e remover volumes (CUIDADO: apaga dados!)
docker-compose down -v

# Verificar status dos containers
docker-compose ps
```

## Solução de Problemas

### Página "Welcome to nginx"

Se aparecer a página padrão do Nginx:
1. Aguarde mais tempo (pode levar até 5 minutos na primeira execução)
2. Verifique os logs: `docker logs ragflow`
3. Certifique-se de que `vm.max_map_count >= 262144`

### Erro de conexão com MySQL

```bash
# Remova o volume do MySQL e reinicie
docker-compose down
docker volume rm ragflow-integrado_mysql_data
docker-compose up -d
```

### Erro de conexão com Redis

Verifique se o Redis está saudável:
```bash
docker exec -it redis redis-cli -a infini_rag_flow ping
```

### Ollama não responde

```bash
# Verifique se o Ollama está rodando
docker logs ollama

# Verifique se há modelos instalados
docker exec -it ollama ollama list
```

## Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│                        Usuário                               │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    CrewAI App (:8501)                        │
│                      Streamlit UI                            │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
┌─────────────────────────┐     ┌─────────────────────────┐
│    RAGFlow (:80/:9380)  │     │    Ollama (:11434)      │
│      Motor RAG          │     │      LLM Local          │
└─────────────────────────┘     └─────────────────────────┘
              │
    ┌─────────┼─────────┬─────────────┐
    ▼         ▼         ▼             ▼
┌───────┐ ┌───────┐ ┌───────┐   ┌───────────┐
│ ES01  │ │ MySQL │ │ MinIO │   │   Redis   │
│:9200  │ │:3306  │ │:9000  │   │   :6379   │
└───────┘ └───────┘ └───────┘   └───────────┘
```

## Licença

Este projeto utiliza componentes de código aberto:
- RAGFlow: Apache 2.0
- Ollama: MIT
- CrewAI: MIT
