# 🛍️ Catálogo Digital Dinâmico — Projeto Vitrine (bugWare)

Solução de catálogo digital estilo e-commerce (Shopee/Mercado Livre) desenvolvida em WordPress, focada em vendas consultivas sem gateway de pagamento e com conversão direta para o WhatsApp[cite: 1].

## 📋 Sobre o Projeto
O sistema permite que empresas exponham produtos e serviços de forma dinâmica. Ao cadastrar um novo item no painel administrativo, o sistema gera automaticamente o card na vitrine, a página individual com especificações técnicas e o botão de conversão com mensagem personalizada para o WhatsApp[cite: 1, 3, 4].

## 🚀 Funcionalidades Implementadas
- **Modelagem Dinâmica (CPT & Custom Fields):** Estrutura dedicada no banco de dados para Produtos/Serviços com preço base, prazo, especificações técnicas, galeria de fotos e categorias[cite: 2].
- **Vitrine Dinâmica (Archive):** Grid responsivo alimentado automaticamente pelo banco de dados[cite: 2].
- **Página Individual (Single):** Exibição detalhada de especificações e simulação de orçamento/prazo[cite: 2].
- **Conversão Inteligente para WhatsApp:** Captura dinâmica do nome e atributos do produto selecionado diretamente na URL da API do WhatsApp[cite: 3].
- **Filtros AJAX e Busca em Tempo Real:** Filtragem por categoria/preço e busca sem recarregamento de página[cite: 3].
- **Painel Administrativo White-Label:** Interface simplificada para cadastro rápido por usuários leigos[cite: 3].

## 🛠️ Tecnologias Utilizadas
- **Core:** WordPress, PHP, MySQL, JavaScript (AJAX)[cite: 4]
- **Modelagem & Front-end:** [Substitua pelos plugins que você usou, ex: ACF, Elementor Pro, JetEngine / WooCommerce][cite: 4]
- **Customização Admin:** [Ex: Adminimize / White Label CMS][cite: 4]

## ⚙️ Como Rodar Localmente
1. Clone este repositório na pasta do seu servidor local (`htdocs` ou `www`).
2. Instale uma instância limpa do WordPress na mesma pasta.
3. Crie um banco de dados MySQL e importe o arquivo `/database/catalogo_populado.sql`[cite: 4].
4. Configure o arquivo `wp-config.php` com as credenciais do seu banco local.
5. Ative o tema e os plugins listados na pasta `/wp-content/`.

## 📚 Documentação Adicional
- [Arquitetura de Dados (CPT e Campos)](./docs/arquitetura-dados.md)[cite: 4]
- [Manual do Usuário (Painel Administrativo)](./docs/manual-usuario.md)[cite: 4]
