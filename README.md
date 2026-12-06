# 🛍️ Catálogo Digital Dinâmico — Projeto Vitrine (bugWare)

Solução de catálogo digital estilo e-commerce (Shopee/Mercado Livre) desenvolvida em WordPress, focada em vendas consultivas sem gateway de pagamento e com conversão direta para o WhatsApp.

🔗 **Demo Online:** [https://vitrinebugware.infy.click/](https://vitrinebugware.infy.click/)

## 📋 Sobre o Projeto
O sistema permite que empresas exponham produtos e serviços de forma dinâmica. Ao cadastrar um novo item no painel administrativo, o sistema gera automaticamente o card na vitrine, a página individual com especificações técnicas e o botão de conversão com mensagem personalizada para o WhatsApp.

## 🚀 Funcionalidades Implementadas
- **Modelagem Dinâmica (WooCommerce Modo Catálogo):** Estrutura dedicada no banco de dados (`post_type = product`) com preço base, prazo de execução, especificações técnicas, galeria de fotos e categorias.
- **Vitrine Dinâmica (Archive):** Grid responsivo alimentado automaticamente pelo banco de dados com ordenação por preço, popularidade e novidades.
- **Página Individual (Single Product):** Exibição detalhada de especificações técnicas e prazo de entrega sem checkout financeiro.
- **Conversão Inteligente para WhatsApp:** Captura dinâmica do nome e atributos do produto selecionado diretamente na URL da API do WhatsApp.
- **Filtros e Busca na Barra Lateral:** Pesquisa interna por palavras-chave e filtragem por categorias e faixa de preço.
- **Painel Administrativo Simplificado:** Fluxo intuitivo para cadastro e gestão de itens sem necessidade de mexer em código ou layout.

## 🛠️ Tecnologias e Plugins Utilizados
- **Core:** WordPress, PHP, MySQL
- **Tema:** Astra
- **Motor de Catálogo:** WooCommerce (adaptado sem gateway de pagamento)
- **Conversão WhatsApp:** Chat to Order / Code Snippets (PHP)
- **Interface de Filtros:** Classic Widgets (Pesquisa de Produtos, Categorias e Filtro de Preço)

## ⚙️ Como Rodar Localmente
1. Clone este repositório na pasta do seu servidor local (`htdocs` ou `www`).
2. Instale uma instância limpa do WordPress na mesma pasta.
3. Crie um banco de dados MySQL e importe o arquivo `/database/catalogo_populado.sql`.
4. Configure o arquivo `wp-config.php` com as credenciais do seu banco local.
5. Copie a pasta `/wp-content/` para a raiz da instalação e ative o tema **Astra** e os plugins no painel administrativo.

## 📚 Documentação Adicional
- [Arquitetura de Dados (Modelagem e Fluxo)](./docs/arquitetura-dados.md)
- [Manual do Usuário (Gestão do Catálogo)](./docs/manual-usuario.md)
