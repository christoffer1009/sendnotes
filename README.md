# Sendnotes 📝

Webapp de gerenciamento de anotações feito em Laravel. Cada usuário cria suas notas, controla a visibilidade delas e pode compartilhá-las por link com token de acesso.

## Funcionalidades

- Autenticação completa (cadastro, login, recuperação de senha e verificação de e-mail, via Laravel Breeze)
- CRUD de notas: criar, listar, ver, editar e excluir
- Página "minhas notas" separando as notas do usuário logado
- Visibilidade por nota e compartilhamento por `access_token`
- Perfil do usuário editável

## Stack

- **PHP 8.1+ / Laravel 10** (Blade + Eloquent)
- **Tailwind CSS** e **Alpine.js** no front, com **Vite** para build
- **MySQL** como banco padrão (configurável no `.env`)

## Como rodar

```bash
git clone https://github.com/christoffer1009/sendnotes.git
cd sendnotes
composer install
npm install
cp .env.example .env   # ajuste as credenciais do banco
php artisan key:generate
php artisan migrate
npm run build
php artisan serve
```

Para desenvolvimento com hot reload dos assets, rode `npm run dev` em outro terminal.

## Status

Projeto de 2024, mantido como registro de portfólio. Um remake em Laravel Go + TypeScript está planejado; este repositório guarda a versão original em Laravel PHP.
