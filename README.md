# 📝 Workspace Integrado — Sistema de Inscrições & Avaliação

<p align="center">
  <a href="https://forms-oficina.vercel.app/">
    <img src="https://img.shields.io/badge/Acessar%20Formul%C3%A1rio-forms--oficina.vercel.app-2148C8?style=for-the-badge&logo=vercel&logoColor=white" alt="Formulário Online" />
  </a>
  <a href="https://materiaisosm.vercel.app/">
    <img src="https://img.shields.io/badge/Portal%20de%20Materiais-materiaisosm.vercel.app-0F2D5F?style=for-the-badge" alt="Materiais da Oficina" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/HTML5-Sem%C3%A2ntico-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-Glass%20UI-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+%20Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/PostgreSQL-Neon%20Serverless-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Node.js-Dev%20Server-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Vercel-Serverless%20%2B%20Cron-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
</p>

> Aplicação de inscrição e avaliação da oficina **"Workspace Integrado: Organizando Projetos e Alinhando Negócios com o Notion"**, desenvolvida na disciplina de **Organização, Sistemas e Métodos (OSM)** por estudantes de **Sistemas de Informação do IFBA** para estudantes da **UESB** (Vitória da Conquista - BA).

---

## 🎯 O Problema e a Solução

Em oficinas acadêmicas, o uso de formulários improvisados ou planilhas abertas costuma gerar inscrições duplicadas, CPFs inválidos na emissão de certificados e exposição acidental de dados pessoais.

Esta aplicação substitui a planilha intermediária por um fluxo **serverless auditável, seguro e livre de duplicatas**, trabalhando em par com o **[Portal de Materiais (`MateriaisOsm`)](https://github.com/jpedro-io/MateriaisOsm)**.

```mermaid
flowchart LR
    A[Participante no Celular / PC<br/>Validação Instantânea no Front] -->|POST /api/inscricoes| B[Função Serverless TypeScript<br/>Revalida Dígitos Verificadores do CPF]
    B --> C{HMAC-SHA256 do IP<br/>dentro do Rate Limit?}
    C -- Excedeu --> D[HTTP 429<br/>Bloqueio Temporário]
    C -- OK --> E[(PostgreSQL Neon<br/>UNIQUE CPF + ON CONFLICT)]
    E -->|Novo Registro| F[HTTP 201 ✅<br/>Inscrição Confirmada]
    E -->|CPF já inscrito| G[HTTP 409 ⚠️<br/>Aviso Amigável sem Duplicar]
```

---

## ✨ Funcionalidades e Engenharia de Segurança

- 🛡️ **Dupla Validação Matemática de CPF:** valida o formato e os dois dígitos verificadores tanto no navegador (`app.js`) quanto na rota de API (`api/inscricoes.ts`), rejeitando sequências inválidas (`111.111.111-11`, etc.) mesmo em chamadas HTTP diretas.
- 🚫 **Limite Estrito de 1 Inscrição por CPF no Banco:** garantido por constraint `UNIQUE` no PostgreSQL e inserção atômica (`ON CONFLICT DO NOTHING`), devolvendo `HTTP 409` amigável em vez de duplicar linhas.
- ⏱️ **Rate Limiting Privado (Zero Armazenamento de IP Puro):** controla o número máximo de tentativas por minuto gravando apenas um **`HMAC-SHA256`** do endereço na janela de tempo (`node:crypto`), com limpeza diária automatizada via **Vercel Cron** (`api/cron/cleanup-rate-limits.ts`).
- 🔒 **Cabeçalhos de Segurança Declarativos (`vercel.json`):** `Content-Security-Policy` restritiva (`default-src 'self'`), `X-Content-Type-Options: nosniff`, `Referrer-Policy` e bloqueio explícito de câmera, microfone e geolocalização.
- 📱 **Interface Responsiva e Acessível:** formulário claro para uso rápido via QR Code em sala de aula, com máscaras automáticas de CPF e celular e mensagens de erro que nunca vazam detalhes internos do banco.

---

## 🛠️ Linguagens, Ferramentas e Tecnologias Utilizadas

Cada linguagem e ferramenta foi aplicada onde entrega maior segurança e simplicidade operacional:

| Linguagem / Ferramenta | Categoria | Para que foi usada no projeto |
| :--- | :--- | :--- |
| **TypeScript (`5.9`)** | Linguagem Backend / API | Escrita tipada das rotas serverless (`api/inscricoes.ts`, `api/status.ts` e `api/cron/cleanup-rate-limits.ts`), validação estrita do payload recebido e verificação estática com `tsc --noEmit`. |
| **HTML5 Semântico** | Marcação Front-end | Estrutura acessível do formulário (`index.html`), associação correta de `<label>`, atributos de autocompletar, estados `aria-*` e retorno claro de status. |
| **CSS3** | Estilização | Identidade visual azul institucional (`styles.css`), cartões translúcidos, estados de foco nítidos e adaptação fluida para telas de smartphone e desktop. |
| **JavaScript (ES6+ Vanilla)** | Front-end | Máscaras de entrada em tempo real (CPF e telefone), pré-validação no cliente, envio assíncrono (`fetch`) e controle de estados de carregamento/confirmação (`app.js`) sem frameworks pesados. |
| **SQL / PostgreSQL (Neon)** | Banco de Dados | Modelagem relacional (`db/schema.sql`) das tabelas de inscrições e janelas de *rate limit*, conectada via driver HTTP serverless `@neondatabase/serverless`. |
| **Node.js (`node:http` & `node:crypto`)** | Runtime & Dev Local | Geração de hashes `HMAC-SHA256` na API e execução do servidor local de desenvolvimento (`dev-server.mjs` + `clean-local-build.mjs`) que emula as rotas da Vercel na máquina local. |
| **Vercel (Serverless + Cron)** | Infraestrutura & Deploy | Publicação estática do front-end, execução sob demanda das funções TypeScript em `/api` e agendamento diário (`0 0 * * *`) da limpeza da tabela de *rate limits*. |

---

## 🚀 Como Rodar Localmente

### Pré-requisitos
- **Node.js 20+** instalado;
- Uma instância PostgreSQL (ex.: banco gratuito no [Neon](https://neon.tech/)).

### Passo a passo

1. **Clone o repositório e instale as dependências:**
   ```bash
   git clone https://github.com/jpedro-io/FormsOficina.git
   cd FormsOficina
   npm install
   ```

2. **Crie as tabelas no banco PostgreSQL:**  
   Execute o script SQL contido em **`db/schema.sql`** no console SQL do Neon (ou via `psql`).

3. **Configure as variáveis de ambiente:**  
   Defina `DATABASE_URL` (connection string do PostgreSQL) e uma chave secreta `RATE_LIMIT_SECRET` no seu ambiente ou arquivo `.env`.

4. **Inicie o servidor local de desenvolvimento:**
   ```bash
   npm run dev
   ```
   *(Esse comando compila as rotas TypeScript para `.cache/local-build` e sobe o `dev-server.mjs` local).*

5. **Checagem de tipos TypeScript:**
   ```bash
   npm run typecheck
   ```

---

## 📂 Estrutura do Projeto

```text
FormsOficina/
├── index.html                      # Página do formulário de inscrição e avaliação
├── styles.css                      # Identidade visual responsiva (em par com o site MateriaisOsm)
├── app.js                          # Máscaras, validação cliente de CPF e integração com a API
├── api/
│   ├── inscricoes.ts               # Endpoint principal: validação dupla, rate limit e gravação única
│   ├── status.ts                   # Endpoint de verificação de disponibilidade do serviço
│   └── cron/cleanup-rate-limits.ts # Rotina agendada para expurgo de janelas antigas de rate limit
├── db/
│   └── schema.sql                  # Estrutura SQL das tabelas e índices de unicidade no PostgreSQL
├── dev-server.mjs                  # Servidor HTTP local para testar front-end + rotas da API juntos
├── clean-local-build.mjs           # Limpeza de artefatos temporários de build local
├── tsconfig.json                   # Configuração estrita do TypeScript
└── vercel.json                     # Cabeçalhos de segurança (CSP) e agendamento do Vercel Cron
```

---

## 👤 Autor

Desenvolvido por **João Pedro Campos Rocha** ([`@jpedro-io`](https://github.com/jpedro-io)) · Bacharelado em Sistemas de Informação — **IFBA Campus Vitória da Conquista**.
