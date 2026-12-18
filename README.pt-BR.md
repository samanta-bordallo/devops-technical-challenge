# DevOps Technical Challenge

[English](README.md) | **Português**

API simples em Django com um endpoint `/health`, containerizada com Docker, verificada por um pipeline de CI no GitHub Actions e publicada na AWS.

**Stack:** Python 3.13, Django 5.2, Gunicorn, Docker, Ruff, GitHub Actions, AWS (EC2, IAM, Parameter Store, CloudWatch, SNS), Caddy

**Ambiente publicado:** https://56-228-168-77.sslip.io/health

## Índice

- [Estrutura do projeto](#estrutura-do-projeto)
- [Como rodar](#como-rodar)
- [CI/CD](#cicd)
- [Deploy](#deploy)
- [Rollback](#rollback)
- [Observabilidade](#observabilidade)
- [Checklist de segurança](#checklist-de-segurança)
- [Erros encontrados](#erros-encontrados)
- [Decisões técnicas](#decisões-técnicas)
- [Melhorias futuras](#melhorias-futuras)
- [Uso de IA e Refatoração](#uso-de-ia-e-refatoração)
- [Para agentes de IA](#para-agentes-de-ia)

## Estrutura do projeto

```
.
├── .github/workflows/ci.yml   # pipeline: lint, testes e build
├── config/
│   ├── __init__.py            # marca a pasta como pacote Python
│   ├── asgi.py                # entrada ASGI, gerada pelo Django (não usada)
│   ├── wsgi.py                # entrada WSGI, é por aqui que o Gunicorn inicia a aplicação
│   ├── settings.py            # configuração, lida de variáveis de ambiente
│   ├── urls.py                # rotas
│   ├── views.py               # endpoint /health
│   └── tests.py               # teste do /health
├── docs/                      # imagens desta documentação
├── .dockerignore
├── .env.example               # modelo das variáveis de ambiente
├── .gitignore
├── Dockerfile
├── manage.py
├── requirements.txt           # dependências para rodar a aplicação
└── requirements-dev.txt       # + ferramentas de desenvolvimento (Ruff)
```

## Como rodar

Pré-requisitos: Git, e Docker (com permissão para usar) ou Python 3.13.

Clone o repositório e crie o seu `.env`:

```bash
git clone https://github.com/samanta-bordallo/devops-technical-challenge.git
cd devops-technical-challenge
cp .env.example .env
```

Gere uma chave e cole no `.env`, como valor de `SECRET_KEY`:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(50))"
```

### Com Docker

```bash
docker build -t devops-challenge .
docker run --rm -p 8000:8000 --env-file .env devops-challenge
```

### Localmente

```bash
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
set -a; source .env; set +a
python manage.py runserver
```

### Verificar

Acesse http://127.0.0.1:8000/health. Resposta esperada:

```json
{"status": "ok"}
```

### Testes e lint

Com o ambiente local ativado:

```bash
python manage.py test -v 2
ruff check .
```

## CI/CD

O pipeline está em [`.github/workflows/ci.yml`](.github/workflows/ci.yml) e roda a cada push e pull request.

```mermaid
flowchart LR
    A[push ou pull request] --> B[lint<br>Ruff]
    B -->|passed| C[test<br>testes do Django]
    C -->|passed| D[build<br>imagem Docker<br>+ smoke test]
    B -->|failed| X[pipeline para]
    C -->|failed| X
    D -->|failed| X
```

| Etapa | O que faz | O que evita |
|---|---|---|
| `lint` | roda `ruff check .` | código fora do padrão ou com erros comuns |
| `test` | roda os testes, com a `SECRET_KEY` vinda do GitHub Secrets | uma mudança que quebre o `/health` |
| `build` | constrói a imagem, sobe o container e chama o `/health` | descobrir só no deploy que a imagem não constrói ou que a aplicação não inicia |

Cada etapa depende da anterior (`needs`). O pipeline tem acesso somente de leitura ao repositório (`contents: read`).

![Pipeline com as etapas lint, test e build concluídas com sucesso](docs/ci-pipeline.png)

## Deploy

A aplicação está publicada na AWS (`eu-north-1`): https://56-228-168-77.sslip.io/health

O ambiente fica no ar durante a avaliação. Vou apagar os recursos ao fim do processo seletivo, para evitar custos.

```mermaid
flowchart LR
    U[internet] -->|HTTPS 443| C
    subgraph EC2[EC2 t3.micro]
        C[Caddy<br>TLS] -->|HTTP<br>127.0.0.1:8000| A[Gunicorn + Django<br>container non-root]
    end
    P[(Parameter Store<br>SECRET_KEY)] -.->|lida via IAM role| EC2
```

Fiz o deploy à mão, para entender cada peça:

1. **Secret:** a `SECRET_KEY` de produção fica no SSM Parameter Store, como `SecureString`. É diferente da local e da do CI.
2. **IAM:** a instância usa uma role, sem access keys. Além do Session Manager, ela só pode ler esse parâmetro e escrever em um log group. A policy gerenciada `AmazonSSMManagedInstanceCore` permite ler qualquer parâmetro, então adicionei um `Deny` explícito para todos os outros e testei de dentro do servidor.
3. **Rede:** o security group só aceita as portas 80 e 443. Não há porta 22 nem chave SSH, acesso o servidor pelo Session Manager. A porta 8000 só escuta em `127.0.0.1`.
4. **Aplicação:** a imagem recebe como tag o SHA do commit (`devops-challenge:128808f`) e o container roda com `--restart unless-stopped`.
5. **HTTPS:** o Caddy termina o TLS com um certificado da Let's Encrypt e redireciona HTTP para HTTPS. O endereço é um Elastic IP com o [sslip.io](https://sslip.io), sem precisar de domínio.

No servidor (Amazon Linux 2023, pelo Session Manager):

```bash
sudo dnf install -y docker git
sudo systemctl enable --now docker
git clone https://github.com/samanta-bordallo/devops-technical-challenge.git
cd devops-technical-challenge
```

Depois, como root (rode o `sudo -s` sozinho, antes dos comandos abaixo):

```bash
SHA=$(git rev-parse --short HEAD)
docker build -t devops-challenge:$SHA .

export SECRET_KEY=$(aws ssm get-parameter --region eu-north-1 \
  --name /devops-challenge/SECRET_KEY --with-decryption \
  --query Parameter.Value --output text)

docker run -d --name app --restart unless-stopped \
  --log-driver awslogs \
  --log-opt awslogs-region=eu-north-1 \
  --log-opt awslogs-group=/devops-challenge/app \
  --log-opt awslogs-stream=app \
  -p 127.0.0.1:8000:8000 \
  -e SECRET_KEY \
  -e ALLOWED_HOSTS=127.0.0.1,localhost,<hostname-publico> \
  devops-challenge:$SHA

docker run -d --name caddy --restart unless-stopped \
  --network host -v caddy_data:/data caddy:2 \
  caddy reverse-proxy --from <hostname-publico> --to 127.0.0.1:8000
```

## Rollback

Cada versão é uma imagem com o SHA do commit na tag, então fazer rollback é subir a anterior. Sem rebuild.

```bash
docker logs app > /tmp/bug.log 2>&1   # guarda os logs, eles somem com o container
echo ${#SECRET_KEY}                   # tem que ser > 0, senão busque de novo (ver Deploy)

docker rm -f app
docker run -d --name app --restart unless-stopped \
  --log-driver awslogs \
  --log-opt awslogs-region=eu-north-1 \
  --log-opt awslogs-group=/devops-challenge/app \
  --log-opt awslogs-stream=app \
  -p 127.0.0.1:8000:8000 \
  -e SECRET_KEY \
  -e ALLOWED_HOSTS=127.0.0.1,localhost,<hostname-publico> \
  devops-challenge:<sha-anterior>
```

Testei no ambiente publicado, com uma versão quebrada de propósito: o `/health` voltou a responder em **1,2 segundos**.

## Observabilidade

- Aplicação: access log do Gunicorn e erros do Django com traceback, em stdout/stderr (`docker logs app`)
- CloudWatch: o driver `awslogs` do Docker envia esses logs para o log group `/devops-challenge/app` (retenção de 1 semana), então eles sobrevivem ao container e ao servidor
- Alerta: um metric filter conta `Internal Server Error`, e um alarme do CloudWatch me avisa por email, via SNS, quando dispara e quando normaliza
- Proxy e TLS: `docker logs caddy`
- Pipeline: [aba Actions](https://github.com/samanta-bordallo/devops-technical-challenge/actions), incluindo os logs do container no smoke test

Testei o alerta com uma versão quebrada de propósito: o email chegou cerca de **1 minuto** depois do primeiro erro, e o de recuperação chegou depois do rollback.

![Gráfico do alarme no CloudWatch: o erro às 16:28 UTC, e o estado indo de ALARM (vermelho) de volta a OK (verde)](docs/cloudwatch-alarm.png)

## Checklist de segurança

- [x] Nenhum secret no repositório, só o `.env.example`
- [x] Um secret diferente por ambiente (local, CI, produção)
- [x] `DEBUG=False` por padrão e `ALLOWED_HOSTS` restrito
- [x] Rota `/admin` removida, por não ser usada
- [x] Container non-root, sobre imagem `slim`
- [x] CI com permissão somente de leitura
- [x] HTTPS, com redirecionamento de HTTP
- [x] Porta da aplicação não exposta, sem SSH
- [x] IAM role limitada a ler um parâmetro (testado) e escrever em um log group
- [x] CORS: não é necessário, nenhum frontend chama esta API. Se houvesse, liberaria só a origem dele

## Erros encontrados

| Problema | Causa | Solução |
|---|---|---|
| `address already in use` | o `runserver` ainda estava rodando na porta 8000 | parei o `runserver` |
| Ruff `I001` | imports fora de ordem | `ruff check . --fix` |
| Email pessoal nos primeiros commits | configuração global do git | troquei para o `noreply` do GitHub e reescrevi os commits antes de publicar |
| 500 sem traceback | com `DEBUG=False` o Django não imprime o traceback | configurei o `LOGGING` |
| 500 em produção, com o container `Up` | a `SECRET_KEY` chegou vazia ao container | achei no `docker logs`, busquei a chave de novo e recriei o container |

## Decisões técnicas

- **Gunicorn**, porque o `runserver` é só para desenvolvimento
- **Sem Docker Compose**: é um único serviço, sem banco de dados
- **Smoke test no CI**: uma imagem que constrói não é necessariamente uma aplicação que inicia
- **EC2 em vez de ECS**: mais simples e mais barato para uma aplicação pequena. Se crescesse ou não pudesse cair, iria para o ECS
- **Parameter Store em vez de Secrets Manager**: não preciso de rotação automática, então não há motivo para pagar
- **Session Manager em vez de SSH**: nenhuma porta de administração aberta, nenhuma chave para perder

## Melhorias futuras

- Infraestrutura como código com Terraform
- Deploy automático pelo GitHub Actions
- Verificação externa de disponibilidade: o alarme atual só vê erros 500, não uma aplicação fora do ar
- Falhar na inicialização se a `SECRET_KEY` vier vazia
- `HEALTHCHECK` no Dockerfile
- `ruff format --check` no pipeline
- Fazer o `/health` verificar dependências, quando houver banco de dados

## Uso de IA e Refatoração

Usei o Claude Code desde o início, como par, que é como gosto de trabalhar: passo o contexto, peço um plano, leio e vejo se entendo tudo. O que não entendo, aprendo com a ajuda dele ou fazendo passo a passo. Ele ajudou no planejamento, nas explicações, nas sugestões de código e comandos, no debug e no rascunho desta documentação.

No dia a dia costumo deixar o Claude escrever o código, depois reviso e peço para ele fazer o commit e o push. Neste desafio escolhi fazer à mão: escrevi os arquivos no projeto, fiz todos os commits, criei os recursos na AWS, fiz o deploy e testei o rollback. No trabalho eu pediria ao Claude um `main.tf`, avaliaria o `terraform plan` e só então faria o apply e conferiria o resultado na AWS. Aqui eu quis praticar.

O que identifiquei e mudei:

- **CI e código:** gosto de ter uma segunda opinião, então pedi a outra instância do Claude para revisar o repositório. Apliquei três mudanças dessa revisão: `LOGGING` para os tracebacks, remoção do `/admin` e o smoke test.
- **Configuração:** o settings sugerido exigia que a `SECRET_KEY` existisse, mas não que tivesse valor. Em produção o container parecia saudável e respondia 500. Rastreei pelos logs; a correção definitiva está nas melhorias futuras.
- **Documentação:** o rascunho da IA parecia completo. Eu tinha anotado à mão cada passo durante o deploy, então comparei com as minhas anotações: faltavam a preparação do servidor e uma verificação da chave no rollback. Pedi para incluir.

O que levo daqui: nunca tinha usado o Ruff e gostei muito. Era comum me apontarem uma linha a mais ou a menos, e agora um `ruff check . --fix` resolve isso em segundos.

A IA torna escrever código muito mais rápido. Revisar, entender, saber explicar e garantir que não vazem dados sensíveis continua sendo o meu trabalho, ainda mais em saúde.

## Para agentes de IA

Para verificar este projeto:

1. `cp .env.example .env` e defina `SECRET_KEY` com qualquer valor aleatório não vazio
2. `docker build -t devops-challenge .`
3. `docker run -d --name app -p 8000:8000 --env-file .env devops-challenge`
4. `curl http://127.0.0.1:8000/health` deve retornar `{"status": "ok"}`

O código está em `config/`, o pipeline em `.github/workflows/ci.yml`. Não há banco de dados e `/health` é a única rota.
