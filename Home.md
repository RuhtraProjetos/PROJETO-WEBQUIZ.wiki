# Bem-vindo ao wiki do PROJETO-WEBQUIZ!
## Tutorial para Configurar o Projeto.
### Ferramentas.
1. [PHP](https://windows.php.net/download#php-8.1)
1. [Node.js](https://nodejs.org/en/download/).
1. [Composer](https://getcomposer.org/download/).
1. [Vs Code](https://code.visualstudio.com/download) ou um editor de projeto de preferencia.

Após baixar e instalar essas ferramentas é só baixar o Projeto pelo github, recomendo usar o vinculo Desktop.

### Configuração. 
Execute no terminal dentro da pasta do projeto os seguintes Code:
1. **`composer install`**.
1. Em caso de erro use: **`composer update --ignore-platform-reqs`**.
1. **`npm install`**.
1.  Clone o arquivo na pasta raiz chamado: **_.env.exemple_** e renomeando a copia para: _**.env**_.

Nota: É importante essas configuração para a estrutura funcionar.

### Executando.
1. Para abrir o servidor web para visualizar o projeto, execute:**`php artisan serve`**.
1. Para carregar as paginas de estilos, execute:**`npm run dev`**.

Nota: Importante frisar que o projeto usa como base a estrutura [Laravel](https://laravel.com/) e a biblioteca de estilos [Tailwindcss](https://tailwindcss.com/), importante usar as regras de ambos para a estrutura funcionar.