Documentação Técnica — Vitrine bugWare

Projeto: Catálogo Digital Dinâmico em WordPress (Projeto 06)

Endereço de Acesso: https://vitrinebugware.infy.click/

Responsável: Equipe bugWare — Uberaba, MG (bugWare@iftm.edu.br)

1. Arquitetura Geral e Estrutura do Sistema

A Vitrine bugWare foi desenvolvida sobre o ecossistema WordPress integrado ao WooCommerce, operando em modo de catálogo consultivo. O objetivo central da arquitetura é oferecer a experiência de navegação e filtragem de um comércio eletrônico moderno, mas substituindo o processamento financeiro tradicional (gateways de pagamento e cartão de crédito) por um fluxo de orçamento direcionado diretamente para o atendimento humano no WhatsApp.

Toda a aplicação roda em servidor web com suporte a PHP e banco de dados relacional MySQL. Para a camada visual, adotou-se o tema Astra em conjunto com o construtor Elementor, garantindo carregamento leve, responsividade nativa em dispositivos móveis e aderência à identidade visual da empresa (baseada nos tons de roxo institucional #6C2BD9 e fundo limpo em branco).

A principal vantagem dessa estrutura é a independência entre conteúdo e layout: nenhum produto ou página de serviço foi construído de forma estática. Todo o catálogo é gerado dinamicamente a partir das consultas ao banco de dados, permitindo que a equipe comercial adicione ou atualize itens sem nunca precisar alterar códigos ou mexer no design do site.

2. Modelagem de Dados e Campos Personalizados

No banco de dados do WordPress, os itens do catálogo são armazenados sob o tipo de post customizado product, gerenciado pelo WooCommerce nas tabelas wp_posts e wp_postmeta. Cada registro publicado cria automaticamente um cartão na página principal da loja e uma rota individual própria no formato /produto/nome-da-solucao/. Atualmente, o ambiente encontra-se populado com 10 soluções digitais completas.

Para organizar o portfólio e permitir a navegação segmentada, os produtos foram classificados na taxonomia de categorias (product_cat) em quatro frentes de atuação: Projetos Web, Projetos Mobile, Sistemas Corporativos e Automação & IoT.

Além das informações básicas de título, descrição detalhada, preço de referência (_regular_price), imagem de capa (_thumbnail_id) e galeria de capturas de tela (_product_image_gallery), foram estruturados atributos técnicos personalizados para atender às exigências de transparência comercial do catálogo. Na página individual de cada solução, sob a aba "Informação adicional", o sistema exibe automaticamente o Prazo de Entrega estimado (como "30 dias úteis", por exemplo) e as Tecnologias empregadas no desenvolvimento (como PHP, Laravel, PostgreSQL, entre outras). Todos os itens são mantidos com status de estoque sempre disponível para que múltiplos clientes possam solicitar orçamentos simultaneamente sem bloqueios.

3. Funcionamento do Catálogo, Busca e Filtros em Tempo Real

O cabeçalho da aplicação foi estruturado pelo construtor visual do tema Astra contendo a marca da Vitrine bugWare, o menu principal de navegação (Loja, Carrinho e Sobre) e uma barra de pesquisa integrada no topo. Essa busca permite que o visitante localize soluções por palavras-chave diretamente a partir do título ou da descrição dos serviços cadastrados.

Na página principal da vitrine, os produtos são listados em grade responsiva com opção de ordenação por padrão, popularidade, novidades ou faixa de valor. Na barra lateral esquerda, implementou-se um painel de filtragem dinâmica que opera sem a necessidade de recarregar a página por completo (via requisições assíncronas AJAX). O usuário pode deslizar a barra de preço mínimo e máximo ou marcar uma ou mais categorias simultaneamente, visualizando os resultados atualizados na tela em tempo real e contando com um botão rápido para limpar os filtros aplicados.

Ao acessar a página individual de um produto, o visitante encontra o caminho de navegação (breadcrumb), a galeria de fotos com recurso de ampliação (zoom), o resumo comercial, as abas de descrição funcional e ficha técnica, além de uma vitrine automática de produtos relacionados pertencentes à mesma categoria.

4. Fluxo de Orçamento e Conversão pelo WhatsApp

Para viabilizar o fechamento consultivo sem gateway de pagamento, o carrinho do WooCommerce foi adaptado como um consolidador de orçamento. O cliente pode navegar pelo catálogo, selecionar diferentes soluções e ajustar as quantidades desejadas.

Na tela do carrinho (/carrinho), o sistema lista todos os itens escolhidos, exibe os subtotais individuais e calcula o valor total estimado do projeto. Logo abaixo do resumo financeiro, encontra-se o botão de ação "Complete a compra através do WhatsApp!".

Quando acionado, um script captura dinamicamente os dados da sessão atual do carrinho — incluindo os nomes exatos dos produtos, quantidades selecionadas e o valor total — e monta uma mensagem estruturada. Essa mensagem é codificada e anexada a um link de redirecionamento direto para a API oficial do WhatsApp (wa.me), abrindo a conversa com o consultor da bugWare já preenchida e pronta para o envio, eliminando atritos no atendimento.

5. Manutenção, SEO e Portabilidade do Ambiente

Pensando na operação diária por colaboradores sem conhecimento técnico em programação, o painel administrativo do WordPress (/wp-admin) centraliza o cadastro de novos itens em um formulário único dentro da seção de Produtos. Basta preencher os campos de texto, definir o preço, anexar as imagens e selecionar a categoria para que o novo item entre no ar já formatado e integrado aos filtros e ao WhatsApp.

Do ponto de vista de desempenho e indexação, o site utiliza URLs amigáveis, carregamento otimizado de imagens e scripts assíncronos que reduzem o consumo de banda do servidor. Para fins de backup e entrega completa do ambiente (arquivos da aplicação mais banco de dados populado), utiliza-se a exportação via plugin de migração (All-in-One WP Migration), gerando um pacote único que permite restaurar integralmente a Vitrine bugWare em qualquer outro servidor WordPress em poucos minutos.
