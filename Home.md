# Bem-vindo ao wiki do PROJETO-WEBQUIZ!
## Tutorial para Configurar o Projeto.
### Ferramentas.
1. [Node.js](https://nodejs.org/en/download/).
1. [Composer](https://getcomposer.org/download/).
1. [Vs Code](https://code.visualstudio.com/download).

Após baixar e instalar essas ferramentas é só baixar o Projeto.

### Configuração. 
Execute no terminal da pasta os seguintes Code:
1. `composer install`.
1. Em caso de erro use: `composer update --ignore-platform-reqs`.
1. `npm install`.
1.  Clone o arquivo: `.env.exemple`. Renomeando a copia para: `.env`.

Essas configuração são importantes para a estrutura funcionar.

### Executando.
1. Para abrir o servidor web para visualizar o projeto, execute:`php artisan serve`.
1. Para carregar as paginas de estilos, execute:`npm run dev`.