 Relatório Final — Projeto 06: Catálogo Digital Dinâmico (bugWare)

   1. Resumo Executivo
O **Projeto Vitrine** foi desenvolvido para atender à demanda de exposição dinâmica de produtos e serviços em formato de e-commerce moderno (estilo Shopee/Mercado Livre), operando sem gateway de pagamento e direcionando o fechamento comercial de forma consultiva para o WhatsApp da empresa.

* **Ambiente de Produção (Demo):** [https://vitrinebugware.infy.click/](https://vitrinebugware.infy.click/)
* **Repositório Oficial:** [https://github.com/maria-eduarda-borges/bugware-catalogo-digital-wp](https://github.com/maria-eduarda-borges/bugware-catalogo-digital-wp)



   2. Solução Técnica Implementada
Para garantir escalabilidade e autonomia ao cliente final sem necessidade de edição manual de páginas, foi adotada a seguinte arquitetura:

1. **Banco de Dados e Modelagem Dinâmica:** Utilização do WordPress integrado ao WooCommerce configurado em **Modo Catálogo**, isolando os produtos/serviços na tabela `wp_posts` (`post_type = product`) com metadados estruturados (`_price`, `_sku`, `_product_image_gallery`).
2. **Vitrine Responsiva (Archive):** Grid automático configurado com o tema **Astra**, exibindo foto principal, categoria, título, preço base e botão de ação.
3. **Página Individual (Single Product):** Template dinâmico apresentando galeria de fotos, preço, prazo de execução e especificações técnicas detalhadas.
4. **Filtros e Busca Interna:** Barra lateral configurada com pesquisa por palavras-chave, filtro hierárquico por categorias (*Projetos Web*, *Projetos Mobile*, *Automação & IoT*, *Sistemas Corporativos*) e filtro por faixa de preço.
5. **Conversão Consultiva via WhatsApp:** Remoção do fluxo de checkout financeiro dos menus e implementação de botão dinâmico que captura automaticamente o nome do item visualizado e inicia o atendimento no WhatsApp com mensagem pré-formatada.

 

   3. Entregáveis Produzidos
* Ambiente web funcional hospedado e populado com **10 produtos/serviços** categorizados.
* Exportação completa do banco de dados MySQL (`database/catalogo_populado.sql`).
* Documentação técnica de arquitetura (`docs/arquitetura-dados.md`)[cite: 4].
* Manual operacional para o usuário/lojista (`docs/manual-usuario.md`)[cite: 4].
* Apresentação de Pitch e Relatório Final[cite: 4].

 

   4. Conclusão e Critérios de Sucesso
O sistema atinge integralmente o critério de padronização exigido: qualquer operador sem conhecimento técnico consegue cadastrar um novo produto pelo painel administrativo e, automaticamente, o card na vitrine, a página individual e o link personalizado do WhatsApp são gerados sem intervenção em design ou código[cite: 4].
