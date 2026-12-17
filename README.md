# DevOps Technical Challenge

API simples em Django com um endpoint `/health`, containerizada com Docker e verificada por um pipeline de CI no GitHub Actions.

**Stack:** Python 3.13, Django 5.2, Gunicorn, Docker, Ruff, GitHub Actions, AWS (EC2, IAM, Parameter Store), Caddy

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

Primeiro, clone o repositório e crie o seu `.env`:

```bash
git clone https://github.com/samanta-bordallo/devops-technical-challenge.git
cd devops-technical-challenge
cp .env.example .env
```

Gere uma chave e cole o resultado no `.env`, como valor de `SECRET_KEY`:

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

Acesse http://127.0.0.1:8000/health. A resposta esperada é:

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

O pipeline está em [`.github/workflows/ci.yml`](.github/workflows/ci.yml) e roda no GitHub Actions a cada push e pull request.

```mermaid
flowchart LR
    A[push ou pull request] --> B[lint<br>Ruff]
    B -->|passou| C[test<br>testes do Django]
    C -->|passou| D[build<br>imagem Docker<br>+ smoke test]
    B -->|falhou| X[pipeline para]
    C -->|falhou| X
    D -->|falhou| X
```

| Etapa | O que faz | O que evita |
|---|---|---|
| `lint` | roda `ruff check .` | código fora do padrão ou com erros comuns |
| `test` | roda os testes, com a `SECRET_KEY` vinda do GitHub Secrets | uma mudança que quebre o `/health` |
| `build` | constrói a imagem, sobe o container e chama o `/health` | descobrir só no deploy que a imagem não constrói ou que a aplicação não inicia |

Cada etapa depende da anterior (`needs`): se o lint falha, os testes e o build não rodam.

O pipeline tem permissão somente de leitura no repositório (`contents: read`), seguindo o princípio do menor privilégio.

![Pipeline com as etapas lint, test e build concluídas com sucesso](docs/ci-pipeline.png)

Os logs de cada execução ficam na aba [Actions](https://github.com/samanta-bordallo/devops-technical-challenge/actions).

## Deploy

A aplicação está publicada na AWS (`eu-north-1`): https://56-228-168-77.sslip.io/health

```mermaid
flowchart LR
    U[internet] -->|HTTPS 443| C
    subgraph EC2[EC2 t3.micro]
        C[Caddy<br>TLS] -->|HTTP<br>127.0.0.1:8000| A[Gunicorn + Django<br>container non-root]
    end
    P[(Parameter Store<br>SECRET_KEY)] -.->|lida via IAM role| EC2
```

O ambiente fica no ar durante a avaliação, e os recursos serão apagados ao fim do processo seletivo para evitar custos.

O deploy foi feito manualmente, para entender cada peça:

1. **Secret:** a `SECRET_KEY` de produção fica no SSM Parameter Store, como `SecureString`. É diferente da local e da usada no CI.
2. **IAM:** a instância usa uma role, sem access keys. Além do Session Manager, ela só pode ler esse parâmetro. Como a policy gerenciada `AmazonSSMManagedInstanceCore` permite ler qualquer parâmetro, há um `Deny` explícito para todos os outros. Testei de dentro do servidor: ler outro parâmetro retorna `AccessDeniedException ... with an explicit deny`.
3. **Rede:** o security group só aceita as portas 80 e 443. Não há porta 22 nem chave SSH, o acesso à máquina é pelo Session Manager. A porta 8000 só escuta em `127.0.0.1`.
4. **Aplicação:** a imagem é construída a partir do repositório e recebe como tag o SHA do commit (`devops-challenge:128808f`). O container roda com `--restart unless-stopped`.
5. **HTTPS:** o Caddy termina o TLS com um certificado da Let's Encrypt, renovado automaticamente, e redireciona HTTP para HTTPS. O endereço usa um Elastic IP e o [sslip.io](https://sslip.io), sem precisar registrar um domínio.

Comandos no servidor:

```bash
SHA=$(git rev-parse --short HEAD)
docker build -t devops-challenge:$SHA .

export SECRET_KEY=$(aws ssm get-parameter --region eu-north-1 \
  --name /devops-challenge/SECRET_KEY --with-decryption \
  --query Parameter.Value --output text)

docker run -d --name app --restart unless-stopped \
  -p 127.0.0.1:8000:8000 \
  -e SECRET_KEY \
  -e ALLOWED_HOSTS=127.0.0.1,localhost,<hostname-publico> \
  devops-challenge:$SHA

docker run -d --name caddy --restart unless-stopped \
  --network host -v caddy_data:/data caddy:2 \
  caddy reverse-proxy --from <hostname-publico> --to 127.0.0.1:8000
```

## Rollback

Cada versão é uma imagem com o SHA do commit na tag, e a anterior continua no servidor. Voltar atrás é subir de novo o container com a tag anterior, sem rebuild e sem mexer no código:

1. Salvar os logs da versão com problema, porque se perdem ao remover o container: `docker logs app > /tmp/bug.log 2>&1`
2. Trocar o container:
   ```bash
   docker rm -f app
   docker run -d --name app --restart unless-stopped \
     -p 127.0.0.1:8000:8000 \
     -e SECRET_KEY \
     -e ALLOWED_HOSTS=127.0.0.1,localhost,<hostname-publico> \
     devops-challenge:<sha-anterior>
   ```
3. Confirmar que o `/health` responde `200`.
4. Só então investigar a causa, corrigir e passar a correção pelo CI.

**Testei esse processo no ambiente publicado:** fiz o deploy de uma imagem com um bug proposital (o `/health` passou a dar 500), encontrei a exceção nos logs e voltei para a `128808f`. Do comando de remover o container até o `/health` responder de novo foram **1,2 segundos**.

## Observabilidade

- A aplicação escreve em stdout/stderr: access log do Gunicorn e erros do Django, com traceback (configurado em `LOGGING`, porque com `DEBUG=False` o traceback não aparecia).
- No servidor, os logs são lidos com `docker logs app` (aplicação) e `docker logs caddy` (TLS e proxy).
- No CI, os logs do container são exibidos ao fim do job `build`, inclusive quando o smoke test falha.
- `/health` serve como verificação externa de que a aplicação está respondendo.

## Checklist de segurança

- [x] Nenhum secret no repositório: `.env` no `.gitignore` e no `.dockerignore`, só o `.env.example` é versionado
- [x] Um secret por ambiente: `.env` local, GitHub Secrets nos testes, Parameter Store em produção
- [x] `DEBUG=False` por padrão
- [x] `ALLOWED_HOSTS` restrito (outros hosts recebem `400`)
- [x] Rota `/admin` removida, por não ser usada
- [x] Container roda com usuário não-root, sobre imagem `slim`
- [x] CI com permissão somente de leitura
- [x] HTTPS com redirecionamento de HTTP
- [x] Porta da aplicação não exposta à internet
- [x] Sem SSH: acesso ao servidor pelo Session Manager
- [x] IAM role com leitura de um único parâmetro, testada

**CORS:** não se aplica por enquanto, já que não há frontend em outra origem consumindo a API. Se houver, liberaria somente o endereço desse frontend.

## Erros encontrados

| Problema | Causa | Solução |
|---|---|---|
| `address already in use` ao rodar o container | o `runserver` do Django estava aberto em outro terminal, ocupando a porta 8000 | parei o `runserver` |
| Ruff acusou `I001` | imports fora de ordem | `ruff check . --fix`, revisei o diff e rodei os testes antes do commit |
| Meu email pessoal aparecia como autor dos primeiros commits | configuração global do git | percebi antes de publicar, configurei o email `noreply` do GitHub e reescrevi os dois commits |
| Erro 500 sem traceback nos logs | com `DEBUG=False`, o Django não manda o traceback para o console por padrão | configurei o `LOGGING` e confirmei provocando uma exceção |
| Erro 500 em produção, com o container `Up` | colei um `sudo -s` junto com o `export` da chave, e a `SECRET_KEY` chegou vazia ao container | o `docker logs` mostrou `The SECRET_KEY setting must not be empty`; confirmei o tamanho da variável, busquei a chave de novo e recriei o container |

## Decisões técnicas

- **Gunicorn** em vez do `runserver`, que é só para desenvolvimento.
- **`python:3.13-slim`**, para uma imagem menor e com menos pacotes expostos.
- **Dependências separadas**: o Ruff fica no `requirements-dev.txt` e não entra na imagem de produção.
- **Sem Docker Compose**: a aplicação é um único serviço, sem banco de dados.
- **Smoke test no CI**: build concluído não significa que a aplicação inicia.
- **EC2 + Caddy** em vez de ECS com load balancer: para uma aplicação pequena, um servidor só é mais simples e mais barato. Se ela crescesse ou não pudesse cair, iria para o ECS, que mantém vários containers rodando.
- **Parameter Store** em vez de Secrets Manager: os dois guardam secrets. O Secrets Manager é pago e sabe trocar senhas automaticamente, o que não preciso aqui.
- **Session Manager** em vez de SSH: nenhuma porta de administração aberta e nenhuma chave para guardar.

## Melhorias futuras

- Infraestrutura como código com Terraform, no lugar da criação manual
- Deploy automático pelo GitHub Actions
- Enviar os logs para o CloudWatch, para não dependerem do servidor, e criar alarmes
- Falhar na inicialização se a `SECRET_KEY` vier vazia: hoje o container sobe e só dá 500 na primeira requisição
- `HEALTHCHECK` no Dockerfile
- `ruff format --check` no pipeline
- Fazer o `/health` verificar dependências, quando houver banco de dados

## Uso de IA e Refatoração

Usei o Claude Code (modelo Sonnet) desde o início, que é como costumo trabalhar: passo o contexto, peço um plano, leio e vejo se entendo tudo. O que não entendo, procuro entender com a ajuda dele ou fazendo passo a passo. Depois sigo o plano.

**Onde a IA entrou:** no planejamento, nas explicações, na sugestão de código, configurações e comandos, na investigação de erros e na redação desta documentação, a partir do que fui fazendo.

**O que eu fiz:** no dia a dia costumo deixar o Claude escrever o código, revisar, e pedir que ele faça o commit e o push. Neste desafio decidi fazer à mão: os arquivos da aplicação e do pipeline, os comandos, todos os commits, a criação dos recursos na AWS, o deploy e o teste de rollback.

Resolvi fazer o deploy à mão para praticar, mesmo sabendo que com Terraform seria muito mais rápido. No trabalho, a forma como eu faria seria pedir ao Claude para criar o `main.tf`, rodar o `terraform plan`, avaliar o plano, só então fazer o `terraform apply` e depois conferir na AWS se tudo está funcionando de acordo.

**Segunda opinião e refatoração:** não percebi a IA errando de forma significativa neste desafio, mas a primeira versão não estava completa. Gosto de ter uma segunda opinião, então pedi a outra instância do Claude (no Chrome) para avaliar o repositório no GitHub. Dessa revisão saíram três mudanças que apliquei:

- configurar o `LOGGING`, porque os erros 500 não deixavam traceback nos logs
- remover a rota `/admin`, que vinha por padrão e não era usada
- adicionar o smoke test no CI, porque o pipeline só provava que a imagem construía, não que a aplicação iniciava

**Uma limitação que encontrei:** o código sugerido exigia que a `SECRET_KEY` existisse, mas não que tivesse valor. No deploy, o container subiu com a chave vazia e parecia saudável, mas respondia 500. Descobri pelos logs, e deixei a correção nas melhorias futuras.

**O que aprendi:** nunca tinha trabalhado com o Ruff e gostei muito. Em experiências anteriores era comum me apontarem linhas a mais ou a menos, e eu não sabia que um `ruff check .`, ou um `--fix`, resolvia isso em segundos.

**Como vejo o uso de IA:** ela acelera muito o processo, o código hoje é escrito muito rápido. Mas continua precisando de olho humano: revisar, entender, saber explicar e garantir que não vazem dados sensíveis, ainda mais quando se trata de saúde.
