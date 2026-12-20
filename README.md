# Fupii · Cadastro de motoristas

Página de apresentação da Fupii em Goiânia. Reúne os benefícios da plataforma, um comparador de imagens e o formulário de cadastro de motoristas.

[Interface](index.html) · [Interações](js/scripts.js) · [Estilos](css/styles.css)

## Execução local

Com PHP instalado, execute os comandos abaixo para visualizar a página.

```sh
git clone https://github.com/tavaresgmg/fupii-landing-page.git
cd fupii-landing-page
php -S 127.0.0.1:8080
```

Abra [localhost:8080](http://127.0.0.1:8080/). O servidor local permite conferir o layout e as interações. Antes de testar o envio de dados, revise a configuração do [processamento em PHP](save_motorista.php) e use apenas dados de teste.

## Guia do código

| Arquivo | Responsabilidade |
| --- | --- |
| [index.html](index.html) | Apresentação, carrossel de benefícios, comparador e formulário |
| [css/styles.css](css/styles.css) | Estilos e layout responsivo |
| [js/scripts.js](js/scripts.js) | Interações da página |
| [save_motorista.php](save_motorista.php) | Recebimento do cadastro |
| [sucess.html](sucess.html) | Página de confirmação |

A interface usa Bootstrap, Bootstrap Icons, Juxtapose e AOS.
