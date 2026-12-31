<p align="center">
  <a href="https://luispereiralabs.com/projetos/kll.html"><img src="https://luispereiralabs.com/assets/kll/page-cover.webp" alt="Capa do projeto KLL" width="100%"></a>
</p>

<h1 align="center">KLL</h1>

<p align="center">Uma rede social alternativa, só com texto.</p>

<p align="center">
  <a href="https://luispereiralabs.com/projetos/kll.html"><img src="https://img.shields.io/badge/Ver_no_portfolio-392358?style=for-the-badge" alt="Ver no portfolio"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-392358?logo=laravel&logoColor=03e9f4" alt="Laravel">
  <img src="https://img.shields.io/badge/PHP-392358?logo=php&logoColor=03e9f4" alt="PHP">
  <img src="https://img.shields.io/badge/MySQL-392358?logo=mysql&logoColor=03e9f4" alt="MySQL">
  <img src="https://img.shields.io/badge/HTML-392358?logo=html5&logoColor=03e9f4" alt="HTML">
  <img src="https://img.shields.io/badge/CSS-392358?logo=css&logoColor=03e9f4" alt="CSS">
  <img src="https://img.shields.io/badge/JavaScript-392358?logo=javascript&logoColor=03e9f4" alt="JavaScript">
</p>

## Sobre o projeto

KLL é uma rede social para a web, adaptada a qualquer dispositivo. Inspira-se nas primeiras versões do Reddit: partilhas as tuas ideias só com texto, sem imagens nem vídeos a atrapalhar, e votas a favor ou contra nos posts.

A primeira versão foi feita na universidade. Mais tarde, o projeto foi reconstruído com a framework Laravel.

| Ano | 2024 |
| :-- | :-- |
| **Plataforma** | Web |
| **Contexto** | Projeto universitário de Programação Web 2, TeSP em Desenvolvimento Web e Multimédia, Instituto Politécnico do Cávado e do Ave |
| **Equipa** | Francisca Costa, Lara Ribeiro, Luís Pereira |

## O que faz

- Criar conta, iniciar sessão e editar os dados do perfil.
- Escrever, editar e apagar posts e comentários.
- Votar a favor ou contra em posts e comentários.
- Pesquisar posts pelo título.

## Imagens

<p align="center">
  <img src="https://luispereiralabs.com/assets/kll/1.webp" alt="Página inicial" width="49%">
  <img src="https://luispereiralabs.com/assets/kll/2.webp" alt="Página de um post com comentários" width="49%">
  <img src="https://luispereiralabs.com/assets/kll/3.webp" alt="Perfil de um utilizador" width="49%">
  <img src="https://luispereiralabs.com/assets/kll/4.webp" alt="Início de sessão" width="49%">
</p>

## Como executar

Precisas do [XAMPP](https://www.apachefriends.org/download.html), com PHP 8.2 ou superior, e do [Composer](https://getcomposer.org/download).

1. Clona o repositório e instala as dependências:

   ```sh
   git clone https://github.com/luispereira1999/kll.git
   cd kll
   composer install
   ```

2. No XAMPP, inicia o Apache e o MySQL. Depois, cria uma base de dados chamada `kll` no [phpMyAdmin](http://localhost/phpmyadmin).
3. Copia o ficheiro `.env.example` para `.env` e gera a chave da aplicação:

   ```sh
   php artisan key:generate
   ```

4. Cria as tabelas, já com dados de exemplo:

   ```sh
   php artisan migrate --seed
   ```

5. Inicia o servidor e abre http://localhost:8000:

   ```sh
   php artisan serve
   ```

## Rotas

<details>
<summary>Ver todas as rotas</summary>

<br>

**Página inicial**

| Método | Rota | O que faz |
| :-- | :-- | :-- |
| `GET` | `/` | Ir para a página inicial. |
| `GET` | `/search/{searchText}` | Pesquisar posts pelo título na página inicial. |

**Autenticação**

| Método | Rota | O que faz |
| :-- | :-- | :-- |
| `GET` | `/auth` | Ir para a página de autenticação. |
| `POST` | `/auth/login` | Iniciar sessão de um utilizador. |
| `POST` | `/auth/signup` | Registar um utilizador. |
| `GET` | `/auth/logout` | Terminar sessão de um utilizador. |

**Utilizadores**

| Método | Rota | O que faz |
| :-- | :-- | :-- |
| `GET` | `/profile/{userId}` | Ir para a página do perfil do utilizador. |
| `GET` | `/account/{userId}` | Ir para a página de definições da conta. |
| `PATCH` | `/account/edit-data/{userId}` | Atualizar os dados básicos do utilizador com login. |
| `PATCH` | `/account/edit-password/{userId}` | Atualizar a palavra-passe do utilizador com login. |
| `DELETE` | `/account/delete/{userId}` | Remover o utilizador com login. |

**Posts**

| Método | Rota | O que faz |
| :-- | :-- | :-- |
| `GET` | `/posts/{postId}` | Ir para a página de um post específico. |
| `POST` | `/posts/create` | Criar um novo post. |
| `PATCH` | `/posts/edit/{postId}` | Atualizar um post. |
| `PATCH` | `/posts/vote/{postId}` | Atualizar um voto de um post. |
| `DELETE` | `/posts/delete/{postId}` | Remover um post. |

**Comentários**

| Método | Rota | O que faz |
| :-- | :-- | :-- |
| `POST` | `/comments/create/{postId}` | Criar um novo comentário. |
| `PATCH` | `/comments/edit/{commentId}` | Atualizar um comentário. |
| `PATCH` | `/comments/vote/{commentId}` | Atualizar um voto de um comentário. |
| `DELETE` | `/comments/delete/{commentId}/{postId}` | Remover um comentário. |

**Erros**

| Método | Rota | O que faz |
| :-- | :-- | :-- |
| `GET` | `/500` | Página de erro, quando a aplicação deixa de funcionar. |
| `GET` | `/404` | Página mostrada quando a rota não existe. |

</details>

## Base de dados

O modelo está em [`docs/er-model.png`](docs/er-model.png) e o script SQL em [`docs/database-script.sql`](docs/database-script.sql).

<p align="center">
  <img src="docs/er-model.png" alt="Modelo entidade-relação da base de dados" width="80%">
</p>

## Licença

Código disponível com a licença [MIT](LICENSE).
