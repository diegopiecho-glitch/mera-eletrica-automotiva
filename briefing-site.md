# Briefing do site da Mera Elétrica Automotiva

## Objetivo

Apresentar a oficina em Araricá, comunicar que ela atende a parte elétrica de carros e caminhões e facilitar o contato pelo WhatsApp e a chegada ao endereço. O resultado esperado é que a pessoa consiga identificar o atendimento e escolher como entrar em contato pelo celular.

## Informações fornecidas

| Dado | Valor | Origem |
|---|---|---|
| Nome | Mera Elétrica Automotiva | Cartão e arquivo de dados |
| Atuação | Elétrica de carros e caminhões | Pedido e cartão |
| Slogan | Energia certa para seguir em frente | Cartão |
| Telefone e WhatsApp indicado | (51) 99596-4460 | Cartão e arquivo de dados |
| Horário de funcionamento | Segunda a sexta, das 7h30 às 17h. Sábado, das 8h às 11h. | Informado pelo usuário |
| Endereço | RS-239, km 35 - Azaléia, Araricá - RS, 93880-000 | Cartão e arquivo de dados |

Materiais disponíveis para desenvolvimento. [Cartão de visitas](cartao%20de%20visitas.png) e [dados da mecânica](Dados%20Mecanica.txt).

## Estrutura proposta

| Seção | Mensagem e conteúdo | Ação |
|---|---|---|
| Abertura | Arte original inspirada na paleta e no emblema do cartão, com carro, caminhão, nome da oficina e slogan. | — |
| Atendimento | Apresentar os dois tipos de veículos com peso visual semelhante. Incluir serviços específicos conforme confirmação da oficina. | Falar sobre o veículo |
| Oficina e localização | Mostrar o endereço por extenso e um mini mapa. Incluir fotos reais ou casos documentados quando fornecidos. | Abrir no Google Maps |
| Contato | Exibir o número legível e oferecer uma alternativa de ligação. | WhatsApp ou ligar |

O formato proposto é uma página em português do Brasil. A [direção de arte](site-direcao-de-arte/references/exemplos.md) detalha como traduzir o cartão para desktop e celular.

## Contato e localização

- O botão “Chamar no WhatsApp” deve abrir a conversa com `+5551995964460`. Sugestão de mensagem inicial “Olá! Gostaria de falar sobre o atendimento elétrico para meu veículo.”
- O link “Ligar” deve usar `tel:+5551995964460`.
- O mini mapa e o link “Abrir no Google Maps” usam o endereço informado. Confira se o mapa aponta para a entrada correta antes de divulgar um ponto como confirmado.
- O contato direto atende à proposta inicial. Formulário, agenda e orçamento automático podem ser avaliados se forem solicitados.

## Hospedagem e domínio

O portfólio será estático e publicado pelo GitHub Pages a partir da pasta `/docs` da branch principal. O domínio será registrado separadamente e apontado via DNS diretamente para o GitHub Pages. Siga a [skill de publicação](site-publicacao/SKILL.md) para conectar o domínio e ativar HTTPS.

## Pendências

| Dado | Origem esperada | Impacto |
|---|---|---|
| Lista de serviços e condições de atendimento | Oficina | Completar a descrição comercial quando os dados forem fornecidos. |
| Logo em arquivo separado, fotos e exemplos reais de trabalhos | Oficina | Facilitar a aplicação da marca e acrescentar evidências ao portfólio. |
| Ponto no mapa ou link oficial da ficha da empresa | Oficina ou verificação do endereço | Confirmar a rota antes de destacar o ponto exato. |
| Repositório e nome do domínio | Responsável pelo site | Identificar o destino no GitHub, registrar o domínio escolhido e configurar o DNS. |

## Critérios de aceite para a implementação

- A abertura apresenta carro, caminhão, emblema, nome e slogan. O nome, o slogan e os dados de contato ficam em texto selecionável.
- A composição retoma grafite, azul elétrico, prata e o motivo de engrenagem e raio do cartão. Em tela estreita, os veículos continuam reconhecíveis.
- O WhatsApp aponta para o número fornecido, a ligação usa o mesmo telefone e o endereço visível corresponde ao material da oficina.
- A navegação funciona com toque e teclado, os focos ficam visíveis e o conteúdo pode ser lido em telas estreitas sem rolagem lateral.
- Serviços, fotos da oficina, horários, garantias e depoimentos só aparecem como fatos quando houver informação que os sustente.
