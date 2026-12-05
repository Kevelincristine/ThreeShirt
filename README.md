# ThreeShirt

O ThreeShirt é uma aplicação para organizar a escolha coletiva da camiseta de
uma turma. Estudantes podem responder a uma pesquisa de preferências, enviar
ideias de estampas, votar em propostas aprovadas e consultar os resultados
quando a divulgação for autorizada. A equipe responsável acompanha essas
etapas e administra as contas.

O projeto busca reunir essas atividades em um só lugar, com regras claras para
participação e apuração, para estudantes e para a equipe responsável por
organizar a escolha. Foi desenvolvido como projeto escolar e feito para demonstrar e treinar habilidades tecnicas de front-end, back-end além de vercionamento em rede.;

## Neste README

- [O que o sistema faz](#o-que-o-sistema-faz)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Como executar localmente](#como-executar-localmente)
- [Como o sistema funciona](#como-o-sistema-funciona)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Testes](#testes)
- [Sobre a criadora](#sobre-a-criadora)

## O que o sistema faz

### Para estudantes

- Entrar com uma conta autorizada ou definir uma senha no primeiro acesso.
- Consultar o estado da pesquisa, do envio de propostas e da votação.
- Responder ou atualizar as próprias preferências enquanto a pesquisa estiver
  aberta.
- Enviar uma proposta de camiseta com descrição e imagem, quando o envio
  estiver aberto, e acompanhar sua análise.
- Ver propostas aprovadas e, durante a votação, registrar um voto em uma delas.
- Consultar resultados agregados depois que a votação for encerrada e a
  divulgação for autorizada por uma pessoa administradora.
- Ver a compatibilidade média entre as preferências respondidas e as propostas,
  apresentada junto aos resultados agregados.
- Alterar a própria senha após entrar.

### Para administradores

- Acompanhar a participação e o andamento das etapas.
- Analisar propostas e aprová-las ou rejeitá-las.
- Abrir ou encerrar a pesquisa, o envio de propostas e a votação.
- Administrar contas e consultar registros de atividade, conforme as
  permissões da conta.
- Autorizar a divulgação dos resultados.
- Remove e reinicia processos caso necessários.

As contas não são criadas por cadastro público. O sistema valida o acesso com
base nas contas existentes e nos endereços autorizados. As propostas ficam
pendentes até serem analisadas; a votação aceita um único voto válido por
participante e somente para propostas aprovadas. As imagens são servidas por
rotas protegidas, não como arquivos públicos.

## Tecnologias utilizadas

O backend e o frontend são aplicações separadas que se comunicam por uma API
HTTP. A relação abaixo resume as linguagens, ferramentas e dependências
declaradas nos arquivos do projeto.

### Linguagens, frameworks e bibliotecas

| Tecnologia | Onde é usada | Para que serve |
| --- | --- | --- |
| Python | `threeshirt/` | Linguagem do backend, das regras da eleição e dos testes Django. |
| Django 6.1 | Backend | Framework que fornece rotas, sessões, autenticação, acesso ao banco e painel administrativo. |
| TypeScript e JavaScript | `frontend/src/` e testes | TypeScript implementa a interface e seus tipos; JavaScript também é usado em testes Node. |
| React 19 e React DOM | Frontend | Montam a interface no navegador a partir de páginas e componentes. |
| React Router | Frontend | Organiza as páginas e protege áreas conforme a sessão e o perfil da pessoa usuária. |
| HTML, CSS e SQL | Frontend e persistência | HTML estrutura a página, CSS define o visual e SQL é a linguagem dos bancos relacionais usados pelo Django. |
| Vite e `@vitejs/plugin-react` | Frontend | Executam o servidor de desenvolvimento e preparam a versão de produção. |
| Pillow | Backend | Verifica e processa imagens enviadas nas propostas. |
| `python-dotenv` | Backend | Carrega configurações locais do arquivo `.env`. |
| `django-cors-headers` | Backend | Controla quais origens podem fazer chamadas à API. |
| `dj-database-url` e `psycopg` | Backend | Interpretam a configuração de conexão e permitem conectar ao PostgreSQL. |
| Gunicorn e WhiteNoise | Backend em container/produção | Servem a aplicação Django e os arquivos estáticos. |
| Vitest, Testing Library e jsdom | Testes do frontend | Executam testes de interface em um navegador simulado. |
| `@testing-library/user-event` | Testes do frontend | Simula interações de pessoas usuárias nos componentes. |
| `@types/react` e `@types/react-dom` | Frontend TypeScript | Fornecem as definições de tipos para React e React DOM. |
| `asgiref`, `sqlparse` e `tzdata` | Dependências Python | Bibliotecas de suporte declaradas junto ao Django. |

As versões e faixas de versão do backend estão em
[`threeshirt/requirements.txt`](threeshirt/requirements.txt). As dependências
do frontend estão em [`frontend/package.json`](frontend/package.json), e as
versões resolvidas estão registradas em `frontend/package-lock.json`.
Os manifests também incluem ferramentas de build e teste; o lockfile registra
as dependências indiretas instaladas por essas ferramentas.

### Banco de dados, arquivos e ferramentas

| Tecnologia | Uso no projeto |
| --- | --- |
| SQLite | Banco padrão para desenvolvimento local; o arquivo local é criado dentro de `threeshirt/`. |
| PostgreSQL | Banco selecionável para produção ou outros ambientes configurados. |
| Supabase Storage | Armazenamento privado de imagens quando o backend é configurado para usá-lo; no ambiente local, o padrão é armazenamento em disco. |
| Docker | O `Dockerfile` prepara uma imagem do backend Django. |
| Vercel | `frontend/vercel.json` configura o fallback da aplicação de página única e o encaminhamento da API no deploy do frontend. |
| Node.js e npm | Executam as ferramentas do frontend, instalam dependências e rodam os testes JavaScript. |
| `venv` e `pip` | Isolam o ambiente Python do projeto e instalam as dependências do backend. |
| Git | Registra e acompanha as alterações do código-fonte. |
| JSON e Markdown | JSON aparece nos manifests e configurações; este README é escrito em Markdown. |

O armazenamento Supabase e o PostgreSQL não são necessários para iniciar o
ambiente local. A API e o frontend não dependem de envio de e-mail para
autenticar uma pessoa usuária.

## Como executar localmente

Os comandos abaixo são para Windows com PowerShell. Mantenha um terminal para
o backend e outro para o frontend.

### 1. Preparar o ambiente

Instale Python 3.14 e Node.js 22.12 ou superior (o npm é instalado junto com
Node.js). Na raiz do repositório, crie e ative o ambiente Python:

```powershell
Set-Location .\threeshirt
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r .\requirements.txt
```

### 2. Configurar o backend

Crie o arquivo `threeshirt\.env` e preencha as configurações locais:

```dotenv
DJANGO_SECRET_KEY=cole-a-chave-gerada-localmente
THREESHIRT_ALLOWED_EMAILS=aluno@example.com,admin@example.com
THREESHIRT_ADMIN_EMAILS=admin@example.com
```

Gere uma chave para o seu ambiente com:

```powershell
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Copie o valor gerado para `DJANGO_SECRET_KEY`. Os endereços acima são apenas
exemplos: substitua-os pelos endereços autorizados para o seu ambiente. Separe
mais de um endereço com vírgulas. Uma conta administradora que fará login
também precisa estar em `THREESHIRT_ALLOWED_EMAILS`.

O backend carrega esse arquivo local e, por padrão, usa SQLite e
armazenamento de arquivos local. O arquivo `.env` e o banco local não devem
ser compartilhados nem adicionados ao controle de versão. A configuração de
origens locais para o Vite já existe no projeto; não é necessário preencher
`CSRF_TRUSTED_ORIGINS` para o acesso local padrão.

Antes de testar o login, é necessário que exista uma conta ativa no banco,
com perfil adequado e endereço autorizado. Não há cadastro público; o
procedimento de provisionamento de contas deve ser combinado com a pessoa
responsável pela administração do ambiente.

### 3. Iniciar o backend

Ainda na pasta `threeshirt`, aplique as migrações e inicie o servidor:

```powershell
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

O painel do Django Admin, para uma conta com acesso administrativo, fica em
`http://127.0.0.1:8000/admin/`.

### 4. Iniciar o frontend

Em outro terminal, volte à raiz do repositório e instale as dependências do
frontend:

```powershell
Set-Location ..
npm --prefix .\frontend ci
npm --prefix .\frontend run dev
```

Abra `http://127.0.0.1:5173/` no navegador. O Vite encaminha as chamadas a
`/api` e `/proposals` para o backend local em `http://127.0.0.1:8000`.
Assim, os dois servidores precisam continuar em execução durante o uso.

Para conectar o backend a PostgreSQL ou Supabase Storage, ou publicar o
sistema, são necessárias configurações adicionais de banco, armazenamento,
domínios e segurança. Consulte os nomes e validações dessas configurações em
[`threeshirt/backend/settings.py`](threeshirt/backend/settings.py). Nunca
coloque senhas, chaves ou outros segredos em variáveis `VITE_*` do frontend.

## Como o sistema funciona

1. A pessoa acessa o frontend e entra com uma conta já autorizada. No primeiro
   acesso, uma conta existente e ativa ainda sem senha pode definir uma senha.
2. O frontend consulta o backend Django, que verifica a sessão e o perfil antes
   de liberar as páginas correspondentes.
3. Estudantes acompanham as etapas, respondem à pesquisa e enviam propostas
   quando essas etapas estão abertas. O backend valida e registra os dados.
4. Uma pessoa administradora analisa as propostas e controla as etapas. Apenas
   propostas aprovadas aparecem para a votação.
5. Com a votação aberta, o backend verifica a elegibilidade, a proposta e a
   regra de voto único antes de registrar o voto.
6. Depois do encerramento da votação, os resultados só ficam disponíveis se
   a divulgação também tiver sido autorizada. A API apresenta contagens,
   percentuais e compatibilidade média entre as preferências e as propostas
   aprovadas, sem expor votos ou respostas individuais. A compatibilidade
   complementa a apuração e não substitui os votos.

### Como as partes do código se comunicam

- **Interface:** `frontend/src/pages/` contém as telas;
  `frontend/src/app/routes.tsx` liga cada endereço à tela e
  `frontend/src/app/AuthContext.tsx` acompanha a sessão.
- **Chamadas à API:** `frontend/src/services/api.ts` envia e recebe dados do
  backend. Durante o desenvolvimento, o proxy do Vite encaminha essas chamadas
  para o Django.
- **Backend:** `threeshirt/backend/urls.py`,
  `threeshirt/accounts/urls.py` e `threeshirt/election/urls.py` encaminham
  cada endereço para uma view. As views recebem a solicitação e verificam o
  acesso; `threeshirt/election/services.py` reúne as principais regras da
  pesquisa, das propostas, da votação e da apuração.
- **Dados e administração:** os `models.py` descrevem os dados guardados no
  banco. As áreas `accounts` e `election` também contêm controles
  administrativos; `threeshirt/election/storage.py` cuida do armazenamento
  privado de imagens.

```mermaid
flowchart TD
    A[Pessoa acessa o ThreeShirt] --> B[Interface React]
    B --> C[API Django consulta a sessão]
    C --> D{Sessão autenticada?}
    D -- Não --> E[Login ou primeiro acesso]
    E --> F{Conta existente, ativa e autorizada?}
    F -- Não --> G[Acesso não liberado]
    F -- Sim --> H[Backend cria sessão]
    D -- Sim --> I{Perfil da conta}
    H --> I

    I -- Estudante --> J[Responder pesquisa ou enviar proposta]
    J --> K{Etapa correspondente está aberta?}
    K -- Não --> L[Interface informa que a etapa está fechada]
    K -- Sim --> M[Django valida e registra a participação]
    M --> N[(Banco de dados)]

    I -- Administrador --> O[Revisar propostas e controlar etapas]
    O --> P[Propostas aprovadas e votação aberta]
    P --> Q[Estudante escolhe uma proposta]
    Q --> R[Django valida elegibilidade e voto único]
    R --> N

    O --> S[Encerrar votação e autorizar divulgação]
    S --> T{Votação encerrada e divulgação autorizada?}
    T -- Não --> U[Resultados permanecem indisponíveis]
    T -- Sim --> V[API calcula resultados agregados]
    V --> W[Estudantes consultam os resultados]
```

## Estrutura do projeto

```text
ThreeShirt/
├── README.md
├── Dockerfile                  # Imagem de container do backend
├── frontend/
│   ├── package.json            # Dependências e comandos do frontend
│   ├── vite.config.ts          # Servidor local e proxy para o backend
│   ├── vercel.json             # Regras de navegação e API no deploy
│   ├── public/                 # Arquivos públicos, como a marca
│   ├── src/
│   │   ├── app/                # Rotas, sessão e controle de acesso
│   │   ├── components/         # Elementos reutilizados nas páginas
│   │   ├── pages/              # Telas de estudante e administração
│   │   ├── services/           # Comunicação com a API
│   │   ├── styles/             # Estilos e tokens visuais
│   │   └── types/              # Formatos dos dados da API
│   └── tests/                  # Testes do frontend
└── threeshirt/
    ├── manage.py               # Comandos de gerenciamento Django
    ├── requirements.txt        # Dependências Python
    ├── backend/                # settings.py e rotas principais
    ├── accounts/               # Contas, perfis, views, permissões e migrations
    └── election/               # Dados, views, serviços, storage e migrations
```

Na aplicação Django, `accounts` concentra as regras de acesso e de contas.
`election` guarda os dados e regras da pesquisa, das propostas e da eleição.
As telas React chamam os serviços em `frontend/src/services/`; esses serviços
se comunicam com as rotas Django. O backend valida as operações antes de
salvá-las no banco ou disponibilizar os dados.

Arquivos locais como `.env`, o banco SQLite e imagens enviadas são dados de
execução, não parte das instruções ou do código-fonte a compartilhar.

## Testes

Com o ambiente Python ativado, dentro de `threeshirt`, execute:

```powershell
python manage.py check
python manage.py test
```

Na raiz do repositório, execute os testes e verificações do frontend:

```powershell
npm --prefix .\frontend run typecheck
npm --prefix .\frontend test
npm --prefix .\frontend run build
```

Os testes Django verificam regras e permissões do backend. Os testes do
frontend cobrem a comunicação com a API e jornadas da interface.

## Sobre a criadora

O ThreeShirt foi idealizado e desenvolvido por uma estudante e desenvolvedora
em formação, como parte de um projeto escolar. A proposta é usar o
desenvolvimento de software para organizar uma escolha coletiva e transformar
uma ideia em uma aplicação utilizável.

Os links de contato podem ser adicionados futuramente:

- LinkedIn: https://www.linkedin.com/in/kevelin-cristine-santos/
- Gmail: Kevelincristine82@gmail.com
