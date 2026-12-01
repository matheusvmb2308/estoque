# Controle de Estoque — Projeto Final de Desenvolvimento Web II

API REST em **Django** e **Django REST Framework**, com front-end em **React**. Banco **SQLite** local e **Postgres** (Neon) em produção.

Alunos: Matheus Bernardes e Josué Xavier

## Aplicação publicada

| O que é | Endereço |
|---|---|
| Front-end | https://apiestoque.vercel.app/ |
| API | https://apiestoque.vercel.app/api/ |
| Swagger | https://apiestoque.vercel.app/api/docs/ |
| Redoc | https://apiestoque.vercel.app/api/redoc/ |

**Usuário de teste:** `demo` / `demo123`

## Domínio

Controle de estoque de uma loja de informática: cadastro de produtos e categorias, e registro das entradas e saídas de mercadoria, com identificação de quem fez cada movimentação.

## Entidades (3 tabelas)

| Modelo | Campos | Relacionamentos |
|---|---|---|
| `Categoria` | `nome` (único) | tem vários produtos |
| `Produto` | `nome`, `preco`, `marca`, `estoque`, `descricao` | pertence a uma categoria (opcional) |
| `Movimentacao` | `tipo` (`ENTRADA` ou `SAIDA`), `quantidade`, `criado_em` | pertence a um produto e a um usuário |

A autenticação usa o `User` do Django e o `Token` do Django REST Framework, que não contam como tabelas do projeto.

## Regras de negócio

1. Uma **entrada** soma a quantidade ao estoque do produto.
2. Uma **saída** subtrai do estoque e é **rejeitada** se for maior que o disponível.
3. A atualização do estoque e o registro da movimentação acontecem na mesma transação.
4. A API não permite editar nem excluir movimentações.
5. Excluir um produto apaga as movimentações dele.
6. Excluir uma categoria mantém os produtos, que ficam sem categoria.
7. Não é possível cadastrar um nome de usuário já em uso, mesmo mudando maiúsculas e minúsculas.

## Requisitos atendidos

| Requisito | No projeto | Onde está |
|---|---|---|
| API REST e CRUD | CRUD de produtos e categorias; movimentações só criam e consultam | `loja/views/`, `loja/urls.py` |
| Persistência em banco | SQLite local, Postgres (Neon) em produção | `loja/models.py`, `loja/migrations/`, `config/settings.py` |
| Validação | regras por campo e erros em `detail` | `loja/serializers/`, `loja/exceptions.py` |
| Regra de negócio | entrada e saída atualizam o estoque | `loja/serializers/movimentacao.py` |
| Filtro, busca e ordenação | parâmetros em `/api/produtos/` | `loja/filters.py`, `loja/views/produto.py` |
| Paginação | `page` e `page_size` | `loja/pagination.py` |
| Apresentação | este README e demonstração com Thunder Client e interface web | `README.md` |
| Opcional: front-end | React com Vite | `frontend/` |
| Opcional: 3 ou mais models | `Categoria`, `Produto`, `Movimentacao` | `loja/models.py` |
| Opcional: publicação | Vercel | `vercel.json`, `config/settings.py` |
| Opcional: autenticação | cadastro, login e logout com token | `loja/views/autenticacao.py`, `loja/serializers/usuario.py` |
| Documentação da API | Swagger (`/api/docs/`) e Redoc (`/api/redoc/`) | `config/urls.py` |

## API: endpoints

| Operação | Método | Endpoint | Sucesso | Erros |
|---|---|---|---|---|
| Listar produtos | GET | `/api/produtos/` | 200 | 400 |
| Buscar produto | GET | `/api/produtos/{id}/` | 200 | 404 |
| Criar produto | POST | `/api/produtos/` | 201 | 400, 401 |
| Atualizar produto (completo) | PUT | `/api/produtos/{id}/` | 200 | 400, 401, 404 |
| Excluir produto | DELETE | `/api/produtos/{id}/` | 204 | 401, 404 |
| Listar categorias | GET | `/api/categorias/` | 200 | 400 |
| Buscar categoria | GET | `/api/categorias/{id}/` | 200 | 404 |
| Criar categoria | POST | `/api/categorias/` | 201 | 400, 401 |
| Atualizar categoria | PUT | `/api/categorias/{id}/` | 200 | 400, 401, 404 |
| Excluir categoria | DELETE | `/api/categorias/{id}/` | 204 | 401, 404 |
| Listar movimentações | GET | `/api/movimentacoes/` | 200 | 400, 401 |
| Buscar movimentação | GET | `/api/movimentacoes/{id}/` | 200 | 401, 404 |
| Registrar movimentação | POST | `/api/movimentacoes/` | 201 | 400, 401 |
| Cadastrar usuário | POST | `/api/registro/` | 201 | 400 |
| Entrar | POST | `/api/login/` | 200 | 400 |
| Sair | POST | `/api/logout/` | 204 | 401 |

O método `PATCH` não está disponível (405).

## API: autenticação

A leitura de produtos e categorias é pública. A escrita e as movimentações exigem o token no cabeçalho:

```
Authorization: Token <token>
```

O cadastro e o login recebem usuário e senha:

```json
{ "username": "demo", "password": "demo123" }
```

E devolvem o token:

```json
{ "token": "<token>", "username": "demo" }
```

No Swagger, clique em **Authorize** e informe `Token <token>`.

## API: corpos das requisições

Produto (`POST` e `PUT`):

```json
{
  "nome": "Monitor Ultra",
  "preco": 1200.5,
  "marca": "Dell",
  "estoque": 8,
  "descricao": "Painel IPS",
  "categoria": 1
}
```

A resposta inclui também `id` e `categoria_nome`.

Categoria:

```json
{ "nome": "Informática" }
```

Movimentação:

```json
{ "produto": 1, "tipo": "SAIDA", "quantidade": 3 }
```

A resposta inclui também `id`, `produto_nome`, `usuario` e `criado_em`.

## API: validação

| Campo | Regra |
|---|---|
| `nome` do produto | texto obrigatório, de 2 a 100 caracteres, sem espaços nas pontas |
| `preco` | número obrigatório (aceita também em texto, como `"12.50"`), maior que zero, até 2 casas decimais |
| `marca` | texto obrigatório, de 2 a 50 caracteres |
| `estoque` | inteiro obrigatório, zero ou maior |
| `descricao` | opcional (pode ser omitida, `null` ou `""`), até 500 caracteres |
| `categoria` | opcional, id de uma categoria existente |
| `nome` da categoria | obrigatório, único (diferencia maiúsculas), até 60 caracteres |
| `quantidade` | inteiro obrigatório, maior que zero |
| `username` | de 3 a 150 caracteres, único |
| `password` | de 6 a 128 caracteres |

## API: erros

Os erros vêm no campo `detail`, como texto ou com uma mensagem por campo:

```json
{ "detail": "Produto não encontrado." }
```

```json
{ "detail": { "quantidade": "Estoque insuficiente (disponível: 8)." } }
```

## API: filtros, busca, ordenação e paginação

Em `GET /api/produtos/`:

| Parâmetro | Exemplo | Efeito |
|---|---|---|
| `marca` | `?marca=dell` | igualdade exata, sem diferenciar maiúsculas |
| `categoria` | `?categoria=2` | pelo id da categoria |
| `preco_minimo`, `preco_maximo` | `?preco_minimo=100&preco_maximo=1000` | faixa de preço |
| `estoque_minimo`, `estoque_maximo` | `?estoque_maximo=5` | faixa de estoque |
| `search` | `?search=monitor ips` | busca parcial em `nome`, `marca` e `descricao`; cada palavra precisa aparecer em um desses campos |
| `ordering` | `?ordering=-preco` | `nome`, `preco`, `marca`, `estoque` ou `descricao`; com `-`, decrescente |
| `page`, `page_size` | `?page=2&page_size=20` | padrão 1 e 10; máximo 100 |

A paginação vale também para categorias e movimentações. Valores inválidos devolvem 400. A ordem de aplicação é **filtro → busca → ordenação → paginação**. Formato da resposta:

```json
{ "page": 1, "page_size": 10, "total_pages": 6, "results": [] }
```

Exemplo completo: `/api/produtos/?marca=Dell&preco_minimo=1000&search=notebook&ordering=-preco&page=1&page_size=5`

## Como executar localmente

Pré-requisitos: **Python 3.12** ou mais novo e **Node.js 22.12** ou mais novo. A instalação precisa de internet; depois disso o sistema roda sem ela.

1. Na pasta do projeto, crie e ative o ambiente virtual:

```bash
python -m venv .venv
.venv\Scripts\activate
```

No Linux ou macOS, ative com `source .venv/bin/activate`.

2. Instale as dependências e gere o front-end:

```bash
pip install -r requirements.txt
npm install --prefix frontend
npm run build --prefix frontend
```

3. Prepare o banco e inicie o servidor:

```bash
python manage.py migrate
python manage.py seed
python manage.py runserver
```

Nas próximas vezes, basta ativar o ambiente virtual e rodar `python manage.py runserver`.

### Endereços locais

| Endereço | O que é |
|---|---|
| http://localhost:8000/ | Front-end |
| http://localhost:8000/api/ | API |
| http://localhost:8000/api/docs/ | Documentação interativa (Swagger) |
| http://localhost:8000/api/redoc/ | Documentação em Redoc |
| http://localhost:8000/admin/ | Administração do Django (crie um acesso com `python manage.py createsuperuser`) |

**Usuário de teste:** `demo` / `demo123`

### Banco de dados local

O banco é o SQLite: um único arquivo, `db.sqlite3`, criado na pasta do projeto pelo comando `migrate`. Não é preciso instalar um servidor de banco.

- Os dados continuam salvos depois de desligar e religar o servidor.
- O arquivo não vai para o Git. Em outro computador, rode `migrate` e `seed` para criar o banco.
- O comando `seed` cria o usuário de teste e, se não houver produtos, cadastra 60 em 5 categorias.

### Desenvolvimento do front-end

Para alterar o front-end com atualização automática, rode em outro terminal, com o Django ligado:

```bash
npm run dev --prefix frontend
```

Abra http://localhost:5173/. Em http://localhost:8000/ a tela só muda depois de um novo `npm run build`.

## Como testar

Para rodar os 42 testes automáticos:

```bash
python manage.py test
```

### Thunder Client

1. Use a base `http://localhost:8000/api` ou `https://apiestoque.vercel.app/api` e mantenha a `/` no fim dos endereços.
2. Faça `POST /login/` com o usuário de teste e copie o `token`.
3. Nas escritas e nas movimentações, envie o cabeçalho `Authorization: Token <token>`.

### Interface web

| Aba | Sem login | Com login |
|---|---|---|
| Produtos | listar, filtrar (inclusive por categoria), buscar, ordenar e paginar | criar, editar, excluir e movimentar |
| Categorias | listar e paginar | criar, editar e excluir |
| Movimentações | não aparece | consultar as 50 mais recentes |

## Publicação na Vercel

O `vercel.json` publica o front-end (`frontend/`) e a API Django como dois serviços do mesmo projeto. Na Vercel o SQLite não persiste, então a API usa Postgres quando existe a variável `DATABASE_URL`.

1. Crie um banco Postgres (por exemplo, no Neon) e copie a URL de conexão.
2. Com a URL, crie as tabelas e os dados de teste a partir do seu computador:

```powershell
$env:DATABASE_URL = "postgresql://usuario:senha@host/banco?sslmode=require"
python manage.py migrate
python manage.py seed
```

3. Na Vercel, importe o repositório e cadastre as variáveis `DATABASE_URL` e `SECRET_KEY` (uma chave aleatória longa).
4. Faça o deploy. O front fica em `/`, a API em `/api/` e o Swagger em `/api/docs/`.

## Estrutura: back-end e raiz

```
estoque/
├── config/                          configuração do projeto Django
│   ├── __init__.py
│   ├── settings.py                  configurações gerais e banco
│   ├── urls.py                      rotas principais e documentação
│   └── wsgi.py                      ponto de entrada do servidor
├── loja/                            aplicação com a API
│   ├── management/
│   │   ├── __init__.py
│   │   └── commands/
│   │       ├── __init__.py
│   │       └── seed.py              cria o usuário de teste e os produtos
│   ├── migrations/
│   │   ├── __init__.py
│   │   └── 0001_initial.py          criação das tabelas
│   ├── serializers/                 conversão e validação dos dados
│   │   ├── __init__.py
│   │   ├── campos.py                tipos de campo com validação rígida
│   │   ├── categoria.py
│   │   ├── movimentacao.py          regra de negócio do estoque
│   │   ├── produto.py
│   │   └── usuario.py               cadastro e token
│   ├── tests/                       testes automáticos
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── test_autenticacao.py
│   │   ├── test_categorias.py
│   │   ├── test_documentacao.py
│   │   ├── test_listagem.py
│   │   ├── test_movimentacoes.py
│   │   ├── test_produtos.py
│   │   └── test_validacao.py
│   ├── views/                       endpoints
│   │   ├── __init__.py
│   │   ├── autenticacao.py          cadastro, login e logout
│   │   ├── base.py                  CRUD sem PATCH
│   │   ├── categoria.py
│   │   ├── movimentacao.py
│   │   └── produto.py
│   ├── __init__.py
│   ├── admin.py                     tabelas no painel administrativo
│   ├── exceptions.py                formato dos erros
│   ├── filters.py                   filtros e ordenação
│   ├── models.py                    tabelas
│   ├── pagination.py                paginação
│   └── urls.py                      rotas da API
├── .gitignore
├── README.md
├── manage.py                        comandos do Django
├── requirements.txt                 dependências do back-end
└── vercel.json                      serviços e rotas na Vercel
```

## Estrutura: front-end

```
frontend/                            interface em React
├── src/
│   ├── componentes/
│   │   ├── categorias/
│   │   │   ├── Categorias.jsx
│   │   │   ├── ModalCategoria.jsx
│   │   │   └── TabelaCategorias.jsx
│   │   ├── movimentacoes/
│   │   │   ├── ModalMovimentacao.jsx
│   │   │   ├── Movimentacoes.jsx
│   │   │   └── TabelaMovimentacoes.jsx
│   │   ├── produtos/
│   │   │   ├── FiltrosProdutos.jsx
│   │   │   ├── ModalProduto.jsx
│   │   │   ├── Produtos.jsx
│   │   │   └── TabelaProdutos.jsx
│   │   ├── sessao/
│   │   │   └── ModalLogin.jsx
│   │   ├── Cabecalho.jsx
│   │   ├── Mensagem.jsx         aviso de sucesso ou erro
│   │   ├── ModalFormulario.jsx  base das janelas
│   │   └── Paginacao.jsx
│   ├── css/
│   │   ├── base/
│   │   │   ├── base.css
│   │   │   └── variaveis.css    cores e temas
│   │   ├── componentes/
│   │   │   ├── abas.css
│   │   │   ├── botoes.css
│   │   │   ├── formularios.css
│   │   │   ├── mensagens.css
│   │   │   ├── modal.css
│   │   │   └── tabela.css
│   │   ├── layout/
│   │   │   └── layout.css
│   │   └── utilitarios.css
│   ├── App.jsx                  monta a tela
│   ├── api.js                   comunicação com a API
│   ├── main.jsx                 início do React
│   └── sessao.js                token do usuário
├── index.html
├── package-lock.json
├── package.json                 dependências do front-end
└── vite.config.js
```

Criados na instalação e fora do Git: `.venv/`, `db.sqlite3`, `frontend/node_modules/` e `frontend/dist/`.
