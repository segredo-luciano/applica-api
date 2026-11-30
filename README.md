# Applica API

<strong>API backend da plataforma Applica</strong>

Backend desenvolvido com Node.js e Express, integrando Supabase, autenticação e gerenciamento de arquivos.

---

## Sobre o projeto

O **Applica API** é o serviço backend responsável por fornecer funcionalidades, processamento de requisições e integração entre a aplicação Applica e sua camada de dados.

Desenvolvido utilizando Node.js e Express, o projeto oferece uma estrutura para construção de APIs REST, integração com banco de dados, autenticação e gerenciamento de arquivos.

A aplicação foi estruturada visando facilitar a manutenção, evolução e integração de novas funcionalidades.

## Tecnologias utilizadas

| Tecnologia | Descrição                                                 |
| ---------- | --------------------------------------------------------- |
| Node.js    | Ambiente de execução JavaScript no servidor               |
| Express 5  | Framework para construção da API e gerenciamento de rotas |
| Supabase   | Plataforma de backend e gerenciamento de dados            |
| JWT        | Autenticação baseada em tokens                            |
| Multer     | Gerenciamento de upload de arquivos                       |
| CORS       | Controle de acesso entre diferentes origens               |
| dotenv     | Gerenciamento de variáveis de ambiente                    |

## Funcionalidades

- Desenvolvimento de endpoints REST.
- Integração com Supabase.
- Autenticação utilizando JWT.
- Gerenciamento de uploads de arquivos.
- Configuração de acesso entre diferentes origens (CORS).
- Configuração por variáveis de ambiente.
- Estrutura preparada para expansão de funcionalidades.

## Arquitetura

A API atua como intermediária entre a aplicação cliente, as regras de negócio e os serviços de persistência de dados.

```mermaid
flowchart TD
    A[Aplicação Cliente] --> B[API REST - Express]
    B --> C[Autenticação - JWT]
    B --> D[Rotas da Aplicação]
    D --> E[Regras de Negócio]
    E --> F[Supabase]
    D --> G[Upload de Arquivos - Multer]
```

## Como executar o projeto

### Pré-requisitos

Antes de iniciar, é necessário ter instalado:

- [Node.js](https://nodejs.org/)
- npm
- Uma conta e projeto configurado no [Supabase](https://supabase.com/)

### Instalação

Clone o repositório:

```bash
git clone https://github.com/segredo-luciano/applica-api.git
```

Entre na pasta do projeto:

```bash
cd applica-api
```

Instale as dependências:

```bash
npm install
```

### Configuração das variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto e configure as variáveis necessárias:

```env
PORT=3000

SUPABASE_URL=sua_url_supabase
SUPABASE_KEY sua_chave_supabase

JWT_SECRET=sua_chave_secreta
```

> Substitua os valores pelas credenciais correspondentes ao seu ambiente.

### Executando a aplicação

Inicie a API com o comando:

```bash
node src/index.js
```

Após inicializada, a aplicação estará disponível em:

```text
http://localhost:3000
```

## Endpoints

Os endpoints da API serão documentados nesta seção, incluindo seus métodos HTTP, parâmetros, requisitos de autenticação e exemplos de utilização.

| Método | Endpoint | Descrição               |
| ------ | -------- | ----------------------- |
| `GET`  | `/`      | Endpoint inicial da API |

> A tabela deverá ser atualizada de acordo com os endpoints implementados no projeto.

## Autenticação

A aplicação utiliza **JWT (JSON Web Token)** para autenticação, permitindo validar a identidade do usuário e controlar o acesso a recursos protegidos.

Para endpoints que exigem autenticação, o token deverá ser enviado no cabeçalho da requisição:

```http
Authorization: Bearer <seu_token>
```

## Upload de arquivos

O projeto utiliza o Multer para processar requisições de upload de arquivos por meio do formato `multipart/form-data`.

Essa funcionalidade permite integrar o envio e processamento de arquivos aos fluxos da aplicação.

## Estrutura do projeto

```text
applica-api/
├── src/
│   └── ...
├── .env
├── .gitignore
├── package.json
└── package-lock.json
```

A estrutura está organizada para facilitar a manutenção do código e a implementação de novos módulos e funcionalidades.

## Segurança

Algumas práticas adotadas e recomendadas para o projeto:

- Utilização de variáveis de ambiente para configurações sensíveis.
- Não versionamento de credenciais ou tokens.
- Autenticação de endpoints protegidos.
- Separação de configurações por ambiente.
- Controle de acesso por meio de CORS.

## Próximos passos

- [ ] Documentar todos os endpoints disponíveis.
- [ ] Expandir validações de entrada.
- [ ] Implementar e ampliar testes automatizados.
- [ ] Aprimorar o tratamento de erros.
- [ ] Melhorar a documentação da API.
- [ ] Implementar melhorias de logging e monitoramento.

## Autor

**Luciano Segredo**

[GitHub](https://github.com/segredo-luciano)

---

\<p align="center">   Desenvolvido como parte do projeto Applica. \</p>
