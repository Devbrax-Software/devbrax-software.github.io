# DevBrax Software — Portfólio de Projetos

![HTML](https://img.shields.io/badge/HTML-5-orange)
![CSS](https://img.shields.io/badge/CSS-3-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow)
![GitHub Pages](https://img.shields.io/badge/hosting-GitHub%20Pages-green)

**DevBrax Software** é um site institucional e portfólio para apresentação de projetos e soluções de software desenvolvidos pela DevBrax.

O site reúne informações sobre as aplicações publicadas, suas funcionalidades, tecnologias utilizadas e links para acesso aos respectivos repositórios e downloads.

**Acesse o site:** https://devbrax-software.github.io/

---

## Objetivo

O repositório mantém o conteúdo do site público da DevBrax Software. Sua finalidade é apresentar os projetos de forma centralizada, permitindo que visitantes conheçam cada solução e acessem suas páginas específicas, seus códigos-fonte e, quando disponível, seus arquivos de distribuição.

---

## Projetos publicados

### FindIn

Aplicativo desktop para Windows que permite localizar arquivos e pesquisar termos em seus conteúdos. Oferece busca em diretórios e subdiretórios, suporte a diferentes formatos de documentos e processamento concorrente.

- **Página do projeto:** https://devbrax-software.github.io/projetos/findin.html
- **Repositório:** https://github.com/Fabiorsc/FindIn
- **Downloads:** https://github.com/Fabiorsc/FindIn/releases

### Bank Statement Manager (BSM)

Aplicativo desktop para importar, organizar e consultar movimentações de extratos bancários. Utiliza uma base de dados SQLite local e oferece recursos para gerenciamento de contas, importação de planilhas, controle de duplicidades, consultas e exportação.

- **Página do projeto:** https://devbrax-software.github.io/projetos/bsm.html
- **Repositório:** https://github.com/Fabiorsc/bank-statement-manager
- **Downloads:** https://github.com/Fabiorsc/bank-statement-manager/releases

---

## Estrutura do repositório

| Caminho | Descrição |
|---|---|
| `index.html` | Página inicial e vitrine de projetos da DevBrax Software. |
| `projetos/` | Páginas individuais com a apresentação de cada projeto. |
| `projetos/findin.html` | Página de apresentação do FindIn. |
| `projetos/bsm.html` | Página de apresentação do Bank Statement Manager. |
| `imagens/` | Diretório reservado para imagens utilizadas pelo site. |
| `css/` | Diretório reservado para folhas de estilo externas. |

As páginas atuais concentram seus estilos CSS diretamente nos próprios arquivos HTML. A página inicial também utiliza JavaScript para montar dinamicamente a lista de projetos.

---

## Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| HTML5 | Estrutura e conteúdo das páginas. |
| CSS3 | Apresentação visual, layout e responsividade. |
| JavaScript | Montagem dinâmica da vitrine de projetos na página inicial. |
| GitHub Pages | Publicação e hospedagem do site. |
| Git / GitHub | Versionamento e gerenciamento do código-fonte. |

O site utiliza tecnologias nativas da plataforma web, sem dependência de frameworks JavaScript ou bibliotecas externas para sua estrutura principal.

---

## Organização e manutenção

### Página inicial

A lista de projetos exibida na página inicial é definida no próprio arquivo `index.html`, em uma lista JavaScript chamada `projetos`.

Cada item contém:

- `nome`: nome do projeto.
- `resumo`: descrição curta exibida no cartão.
- `detalhes`: apresentação complementar.
- `pagina`: endereço da página individual do projeto.

Para adicionar ou remover um projeto da vitrine, edite essa lista no arquivo `index.html`. A página individual correspondente deve estar disponível no diretório `projetos/`.

### Páginas individuais

Cada projeto possui uma página HTML própria, responsável por apresentar sua finalidade, funcionalidades, tecnologias e links relevantes.

Ao atualizar informações de um projeto, mantenha os endereços de repositório, páginas e downloads alinhados com os respectivos projetos.

---

## Executar localmente

O site utiliza HTML, CSS e JavaScript nativos. Não é necessário instalar Python, Node.js, gerenciadores de pacotes ou dependências adicionais para visualizar as páginas.

### Pré-requisitos

- Navegador web atualizado.
- Git, caso deseje clonar o repositório.

### Instalação

1. Clone o repositório:

~~~bash
git clone https://github.com/Devbrax-Software/devbrax-software.github.io.git
~~~

2. Acesse a pasta:

~~~bash
cd devbrax-software.github.io
~~~

3. Abra o arquivo `index.html` em um navegador.

As páginas individuais também podem ser abertas diretamente a partir do diretório `projetos/`.

---

## Publicação

O site é publicado pelo **GitHub Pages**, utilizando este repositório como origem.

O endereço público é:

https://devbrax-software.github.io/

As páginas e os arquivos do site são mantidos no branch principal (`main`). Após atualizar o conteúdo no repositório, a publicação é realizada pelo GitHub Pages conforme a configuração de publicação do projeto.

---

## Contato e suporte

Desenvolvido por **DevBrax Software**.

- E-mail: devbrax.software@gmail.com
- Organização no GitHub: https://github.com/Devbrax-Software
- Repositório do site: https://github.com/Devbrax-Software/devbrax-software.github.io
- Perfil GitHub: https://github.com/Fabiorsc
