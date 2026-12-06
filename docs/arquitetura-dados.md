# Arquitetura de Dados — Catálogo Digital Dinâmico (bugWare)

Este documento detalha a modelagem do banco de dados, a estrutura de tipos de post, taxonomias, metadados e o fluxo de conversão utilizados na implementação do **Projeto Vitrine** em WordPress.

---

## 1. Visão Geral da Modelagem
Conforme previsto no escopo técnico do projeto, utilizou-se a estrutura transacional do **WooCommerce configurada em Modo Catálogo** (sem checkout financeiro), isolando os itens comerciais dos posts comuns de blog na tabela `wp_posts`.

* **Post Type Slug:** `product`
* **Nome de Exibição:** Produtos / Serviços
* **Suporte Nativo:** Título (`post_title`), Descrição Completa (`post_content`), Resumo/Descrição Curta (`post_excerpt`), Imagem Destacada (`_thumbnail_id`).
* **Vitrine Pública (Archive):** Configurada como página inicial da aplicação (`/`), renderizando automaticamente o grid de produtos publicados.

---

## 2. Taxonomias (Classificação e Filtros)
Para organizar os itens e alimentar os widgets de filtragem na barra lateral esquerda da vitrine, foram utilizadas as taxonomias estruturadas do catálogo:

| Taxonomia | Slug no Banco | Tipo | Finalidade |
| :--- | :--- | :--- | :--- |
| **Categorias de Produto** | `product_cat` | Hierárquica | Agrupamento principal dos serviços/produtos (ex: *Projetos Web*, *Projetos Mobile*, *Automação & IoT*, *Sistemas Corporativos*). |
| **Tags de Produto** | `product_tag` | Não-hierárquica | Palavras-chave para indexação na barra de pesquisa interna. |

---

## 3. Campos e Metadados do Produto (`wp_postmeta`)
Cada item cadastrado armazena seus atributos técnicos e comerciais na tabela `wp_postmeta`, permitindo a renderização padronizada nos cards e na página individual:

| Dado no Painel | Meta Key / Estrutura | Tipo | Descrição / Uso no Front-end |
| :--- | :--- | :--- | :--- |
| **Preço Base / Estimado** | `_regular_price` / `_price` | Decimal | Valor base exibido no card da vitrine, na página interna e usado no filtro de faixa de preço. |
| **Prazo de Entrega / Execução** | Descrição Curta / Atributo | Texto | Estimativa de prazo exibida logo abaixo do título na página individual do produto. |
| **Especificações Técnicas** | `post_content` / Atributos | HTML / Texto | Detalhamento de tecnologias utilizadas, escopo incluso e requisitos técnicos. |
| **Galeria de Fotos** | `_product_image_gallery` | Lista de IDs | Imagens secundárias exibidas na galeria interativa da página individual. |
| **Código / SKU** | `_sku` | Texto | Identificador único opcional para referência rápida durante o atendimento consultivo. |
| **Status de Estoque** | `_stock_status` | String | Define a disponibilidade (`instock` / `outofstock`). |

---

## 4. Fluxo de Renderização e Conversão via WhatsApp

1. **Cadastro no Painel (`wp_posts` + `wp_postmeta`):** O administrador preenche o formulário padrão de produto no `/wp-admin`.
2. **Vitrine Dinâmica (`archive-product.php` - Tema Astra):** Consulta automaticamente todos os registros publicados de `product` e exibe o grid com foto principal, categoria, título e preço.
3. **Busca e Filtros Laterais:** Os widgets clássicos (*Pesquisa de Produtos*, *Categorias de Produto* e *Filtrar por Preço*) filtram os resultados exibidos na vitrine.
4. **Página Individual (`single-product.php`):** Carrega o template único do item com galeria, preço, prazo e especificações técnicas.
5. **Redirecionamento Dinâmico para WhatsApp:** O fluxo padrão de pagamento/checkout foi removido dos menus e substituído pelo botão de ação integrado via plugin (**Chat to Order** / **Code Snippets**), que captura dinamicamente o título do item atual e monta o link da API do WhatsApp:
   ```text
   [https://wa.me/5534999999999?text=Olá!%20Vi%20no%20catálogo%20e%20tenho%20interesse%20no%20produto/serviço:%20](https://wa.me/5534999999999?text=Olá!%20Vi%20no%20catálogo%20e%20tenho%20interesse%20no%20produto/serviço:%20)[TÍTULO_DO_PRODUTO]
