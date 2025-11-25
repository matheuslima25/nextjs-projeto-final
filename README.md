# Avaliação da 3ª Unidade – Desenvolvimento Web II

## 🎯 Desafio: Aplicação Fullstack com Next.js

Desenvolver uma aplicação **Fullstack (Frontend + Backend)** completa com tema livre **em trios**. O projeto deve integrar interface moderna, autenticação de usuários e persistência de dados em banco NoSQL.

Você tem liberdade para escolher o tema (ex: Gerenciador de Tarefas, Mini E-commerce, Blog, Sistema de Agendamento, Catálogo de Filmes, etc.), desde que atenda aos requisitos técnicos abaixo.

## ✅ Requisitos Obrigatórios

### 1. Arquitetura e Roteamento (Next.js App Router)

* Utilizar o **App Router** (`src/app`).
* Uso correto de **Server Components** (padrão) e **Client Components** (`use client`).
* Implementar arquivos especiais de UI: `layout.tsx`, `loading.tsx` e `not-found.tsx`.

### 2. Interface e UX (HeroUI + Tailwind)

* Estilização utilizando **Tailwind CSS**.
* Interface construída com componentes da biblioteca **HeroUI (NextUI)** (ex: Navbar, Cards, Inputs, Modals, Dropdowns).
* Design responsivo (funcional em mobile e desktop).

### 3. Backend e Banco de Dados (Mongoose + MongoDB Atlas)

* Criação de API própria utilizando **Route Handlers** (`app/api/.../route.ts`) ou **Server Actions**.
* Conexão com banco de dados **MongoDB Atlas** na nuvem.
* Uso do **Mongoose** para modelagem de dados (Schemas) e operações de banco.
* Implementar **CRUD Completo** (Create, Read, Update, Delete) em pelo menos uma entidade do sistema (além de usuários).

### 4. Autenticação (Auth)

* Sistema de Login e Cadastro de usuários.
* Proteção de rotas (páginas privadas que só podem ser acessadas logado).
* *Sugestão:* Uso de NextAuth.js (Auth.js) ou implementação via JWT/Cookies.

### 5. Deploy

* Aplicação funcional hospedada na **Vercel**.
* Banco de dados conectado e operante no MongoDB Atlas (configuração correta das Variáveis de Ambiente).

## 🕓 Entrega

* 🗓️ **Prazo Final:** 08/12 (Segunda)
* 📌 **Formato:** Envio pelo AVA.
* 📦 **O que enviar:** Link do repositório GitHub + Link da aplicação rodando na Vercel.
* 👥 **Equipe:** Trabalho em **trios**.

## 📁 Estrutura do README (Obrigatório)

Seu repositório deve conter um `README.md` seguindo este modelo:

```markdown
# {Nome do Projeto} - Web II

## Equipe
- Nome Completo do Aluno 1
- Nome Completo do Aluno 2
- Nome Completo do Aluno 3

## Descrição
Descrição concisa do que o sistema faz e qual problema resolve.

## Tecnologias
- Next.js 14+ (App Router)
- MongoDB Atlas & Mongoose
- HeroUI (NextUI) & Tailwind CSS
- {Biblioteca de Auth usada}

## Funcionalidades
- [x] Cadastro e Login de Usuários
- [x] CRUD de {Entidade Principal}
- [x] Funcionalidade X...

## Configuração
Instruções para rodar o projeto localmente:
1. Clone o repositório
2. Configure o arquivo `.env` com a STRING DE CONEXÃO DO MONGO.
3. `npm install`
4. `npm run dev`

## Deploy
[Acesse o projeto aqui](https://link-da-vercel.com)
````

## 📝 Critérios de Avaliação (Nota 0 a 10)

| Critério | Detalhamento | Peso |
| :--- | :--- | :---: |
| **Backend & Banco de Dados** | Conexão com Atlas, Schemas do Mongoose bem definidos, funcionamento correto do CRUD (Create, Read, Update, Delete). | **3.0** |
| **Autenticação & Segurança** | Fluxo de Login/Registro funcional e proteção de rotas (impedir acesso anônimo a áreas restritas). | **2.0** |
| **Frontend & UI (HeroUI)** | Uso criativo dos componentes HeroUI, responsividade, feedback visual (loading states) e organização visual. | **2.0** |
| **Recursos Next.js** | Uso correto de Server vs Client Components, App Router, metadata dinâmico e organização de pastas. | **1.5** |
| **Deploy & Boas Práticas** | Aplicação rodando sem erros na Vercel, código limpo, tratamento de erros (Try/Catch) e README completo. | **1.5** |

-----

## 💡 Dicas para o sucesso

1. **Comece pelo Banco:** Defina quais dados você vai salvar (ex: Produtos, Tarefas, Agendamentos) e crie o Schema no Mongoose.
2. **Váriaveis de Ambiente:** Jamais suba sua senha do banco para o GitHub\! Use o arquivo `.env.local` e configure as Environment Variables no painel da Vercel.
3. **Componentes:** Não construa tudo em um arquivo só. Quebre a interface em pequenos componentes reutilizáveis dentro de `src/components`.
4. **Trate os erros:** O que acontece se o banco cair? Use blocos `try/catch` nas suas rotas de API para evitar que o site quebre na cara do usuário.

-----

## 🤝 **Dúvidas?**

Caso tenha dúvidas, entre em contato pelo **Discord** ou pelo e-mail do professor. Bons estudos e divirta-se! 🐍
