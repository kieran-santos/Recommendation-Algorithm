# Recommendation Pipeline

Pipeline de recomendação de posts desenvolvido para o projeto de faculdade **Hiker**. O código gera recomendações de posts e grava os resultados em um banco de dados hospedado no Google Cloud Platform (GCP).

O pipeline possui dois modos de execução:

- **Local, com Apache Airflow e Docker:** usado para desenvolvimento e testes.
- **Nuvem, com Cloud Run Job e Cloud Scheduler:** usado na execução automatizada em produção.

## Sumário

- [Visão geral](#visão-geral)
- [Arquitetura](#arquitetura)
- [Tecnologias](#tecnologias)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Execução local com Airflow](#execução-local-com-airflow)
- [Execução em produção no GCP](#execução-em-produção-no-gcp)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Comandos úteis](#comandos-úteis)
- [Solução de problemas](#solução-de-problemas)
- [Contexto acadêmico](#contexto-acadêmico)

## Visão geral

A lógica de recomendação fica no diretório `src`. As DAGs do Airflow, em `dags`, orquestram as etapas do pipeline durante os testes locais. Em produção, o mesmo código é empacotado em uma imagem de contêiner e executado como um Cloud Run Job, disparado periodicamente pelo Cloud Scheduler.

## Arquitetura

Fluxo local (desenvolvimento e testes):

```
Airflow (Docker Compose) -> código em src -> banco de dados no GCP
```

Fluxo em produção:

```
Cloud Scheduler -> Cloud Run Job (imagem com o código de src) -> banco de dados no GCP
```

O Airflow não é usado em produção. Ele serve para validar a lógica e as etapas do pipeline antes da automação na nuvem.

## Tecnologias

- Python
- Apache Airflow (apenas ambiente local)
- PostgreSQL 16 (banco de metadados do Airflow local)
- Docker e Docker Compose
- Google Cloud Platform: Cloud Run Jobs, Cloud Scheduler e banco de dados gerenciado

## Estrutura do repositório

```
.
├── .vscode/              Configurações do editor
├── artefatos/            Artefatos gerados ou consumidos pelo pipeline
├── config/               Configuração do Airflow (airflow.cfg)
├── dags/                 DAGs do Airflow (ambiente local)
├── logs/                 Logs de execução do Airflow
├── src/                  Código-fonte do algoritmo e requirements.txt
├── .gitignore
├── docker-compose.yaml   Serviços do Airflow para testes locais
├── dockerfile            Imagem customizada do Airflow
└── README.md
```

## Execução local com Airflow

### Pré-requisitos

- Docker e Docker Compose
- Pelo menos 4 GB de memória, 2 CPUs e 10 GB de disco disponíveis para o Docker
- Acesso ao banco de dados do GCP a partir da sua máquina (por exemplo, com o seu IP autorizado ou por um proxy de conexão), ou um banco de testes

### Configuração

1. Clone o repositório:

   ```bash
   git clone https://github.com/kieran-santos/Recommendation-Algorithm.git
   cd Recommendation-Algorithm
   ```

2. Crie um arquivo `.env` na raiz do projeto, carregado por todos os serviços do Airflow:

   ```env
   AIRFLOW_UID=50000
   FERNET_KEY=<sua_chave_fernet>

   # Opcionais
   AIRFLOW__API_AUTH__JWT_SECRET=<segredo_jwt>
   _AIRFLOW_WWW_USER_USERNAME=airflow
   _AIRFLOW_WWW_USER_PASSWORD=airflow

   # Credenciais de conexão com o banco de dados, conforme exigido pelo código em src
   ```

3. Gere uma chave Fernet, caso ainda não tenha uma:

   ```bash
   python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
   ```

4. No Linux, defina o `AIRFLOW_UID` com o seu usuário:

   ```bash
   echo "AIRFLOW_UID=$(id -u)" >> .env
   ```

### Subindo o ambiente

```bash
docker compose build
docker compose up -d
docker compose ps
```

Na primeira execução, o serviço `airflow-init` migra o banco de metadados e cria o usuário administrador. Depois que os serviços estiverem saudáveis, acesse `http://localhost:8080`, entre com o usuário e a senha configurados (por padrão, `airflow` / `airflow`) e ative as DAGs desejadas. As DAGs são criadas pausadas.

Para encerrar:

```bash
docker compose down        # mantém o volume do banco de metadados
docker compose down -v     # remove também o volume
```

### Serviços

| Serviço | Função | Porta |
| --- | --- | --- |
| `postgres` | Banco de metadados do Airflow | interna |
| `airflow-apiserver` | API e interface web | 8080 |
| `airflow-scheduler` | Agendamento das execuções | interna |
| `airflow-dag-processor` | Leitura e processamento das DAGs | interna |
| `airflow-triggerer` | Tarefas assíncronas (deferrable) | interna |
| `airflow-init` | Inicialização e migração do banco | interna |
| `airflow-cli` | Linha de comando do Airflow (perfil `debug`) | interna |

## Execução em produção no GCP

Em produção, o pipeline roda como um Cloud Run Job acionado pelo Cloud Scheduler:

1. A imagem de contêiner com o código de `src` é publicada no Artifact Registry.
2. O Cloud Run Job executa a imagem, lê os dados, gera as recomendações e grava o resultado no banco de dados do GCP.
3. O Cloud Scheduler dispara o job na frequência configurada, sem intervenção manual.

As credenciais e os parâmetros de conexão são fornecidos ao job por variáveis de ambiente ou pelo Secret Manager, e não ficam no repositório.

## Variáveis de ambiente

Definidas no `docker-compose.yaml` para o ambiente local:

| Variável | Valor padrão | Descrição |
| --- | --- | --- |
| `DADOS_LOCAIS` | `/opt/airflow/dados` | Diretório de dados locais dentro do contêiner |
| `AIRFLOW__CORE__EXECUTOR` | `LocalExecutor` | Executor utilizado pelo Airflow |
| `AIRFLOW__CORE__DAGS_ARE_PAUSED_AT_CREATION` | `true` | DAGs novas iniciam pausadas |
| `AIRFLOW__CORE__LOAD_EXAMPLES` | `false` | Desativa as DAGs de exemplo |
| `AIRFLOW_CONFIG` | `/opt/airflow/config/airflow.cfg` | Caminho do arquivo de configuração |

Fornecidas pelo arquivo `.env`:

| Variável | Obrigatória | Descrição |
| --- | --- | --- |
| `FERNET_KEY` | Sim | Chave usada pelo Airflow para criptografar conexões e variáveis |
| `AIRFLOW_UID` | Recomendada | ID do usuário usado nos contêineres |
| `AIRFLOW__API_AUTH__JWT_SECRET` | Não | Segredo JWT da API (padrão: `airflow_jwt_secret`) |
| `_AIRFLOW_WWW_USER_USERNAME` | Não | Usuário administrador (padrão: `airflow`) |
| `_AIRFLOW_WWW_USER_PASSWORD` | Não | Senha do administrador (padrão: `airflow`) |

## Comandos úteis

```bash
# Acompanhar os logs de um serviço
docker compose logs -f airflow-scheduler

# Listar as DAGs
docker compose run --rm airflow-cli airflow dags list

# Reconstruir a imagem após alterar src/requirements.txt
docker compose build --no-cache
docker compose up -d
```

## Solução de problemas

**A interface não abre em localhost:8080.** Verifique se o `airflow-init` terminou com sucesso (`docker compose logs airflow-init`) e se o `airflow-apiserver` está saudável.

**Erro de permissão em `logs`, `dags` ou `config`.** Defina o `AIRFLOW_UID` no `.env` com o resultado de `id -u` e suba o ambiente novamente.

**Erro relacionado à chave Fernet.** Confirme que `FERNET_KEY` está definida no `.env` e é uma chave Fernet válida.

**Falha de conexão com o banco de dados do GCP.** Confirme que o seu IP está autorizado no banco, ou que o proxy de conexão está ativo, e que as credenciais do `.env` estão corretas.

## Contexto acadêmico

Este projeto foi desenvolvido para fins acadêmicos, como parte do trabalho de faculdade Hiker. O ambiente Docker descrito aqui destina-se apenas a desenvolvimento e testes locais.

## Autor

Kieran Santos Corrêa - [github.com/kieran-santos](https://github.com/kieran-santos)
