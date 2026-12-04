---
name: motion-design-apple
description: Crie e revise motion design de produto inspirado em filmes e interfaces da Apple. Use para analisar vídeos do canal oficial no YouTube, desenhar storyboards, animar uma landing page ou implementar transições de interface com continuidade, hierarquia visual e movimento reduzido.
---

# Motion design de produto inspirado na Apple

Escreva em uma frase o que a pessoa precisa perceber ao fim do movimento. “O cartão que toquei se abriu e agora posso editar o conteúdo” orienta a animação de uma interface. “A luminária dobra até caber na bolsa” orienta a câmera de um filme. Use a identidade visual, as palavras e os materiais do projeto.

## Estude uma referência em vídeo

Comece pelo canal oficial. Escolha uma sequência que resolva um problema parecido com o do briefing. O estudo incluído mostra como transformar um trecho observado em decisões para outro produto. [Canal da Apple no YouTube](https://www.youtube.com/@Apple/videos) · [Estudo do filme do iPhone Air](references/estudo-iphone-air.md)

Use o leitor de vídeo disponível na sessão ou um navegador com reprodução e pausa. Veja a passagem em velocidade normal, pause antes e depois da mudança e compare o que ocupa a mesma posição. Para estudar uma curva ou um corte rápido, avance quadro a quadro. Se o player estiver inacessível, procure a versão oficial do filme no site da Apple. Com um arquivo acessível, extraia quadros e abra a sequência para inspeção visual. Uma transcrição serve para analisar palavras e narração. Só atribua escolhas de câmera, cor, ritmo ou sincronismo quando a mídia disponível permitir verificá-las.

Se a sessão tiver uma ferramenta de vídeo que aceite instruções, envie este pedido junto com o link do vídeo selecionado:

> Examine o trecho que melhor comunica a característica principal do produto. Identifique o título, o link e o intervalo. Descreva o primeiro e o último quadro, o foco do olhar, o elemento que conecta os planos e o que muda entre eles. Diferencie o que aparece na tela da sua interpretação. Proponha uma aplicação original para o meu briefing e diga como verificar se ela funciona.

Para cada trecho escolhido, anote **tempo | observação | interpretação | aplicação**. Registre intervalos aproximados quando estiver amostrando quadros. Uma curva exata exige medição ao longo do tempo.

## Decida o que animar

| Decisão | Como aplicar ao projeto |
| --- | --- |
| Enquadramento e escala | Escolha o ângulo que demonstra o benefício. De perfil se entende espessura. De frente se lê uma interface. Um plano aberto com mão ou objeto conhecido dá uma referência de tamanho. |
| Luz e cor | Ajuste o contraste onde o olhar deve pousar. Para mostrar uma borda sobre fundo claro, experimente uma luz lateral e confira a silhueta no tamanho final. Preserve as cores que identificam a marca do projeto. |
| Tipografia e composição | Escreva o título em seu comprimento real, defina uma linha de base e reserve espaço para a imagem. Deixe o texto estável durante a leitura. Procure uma relação entre o desenho das letras e a característica que o produto demonstra. |
| Continuidade e montagem | Escolha uma âncora entre estados, como o centro de uma miniatura, uma borda ou a direção de um gesto. Um corte direto funciona quando o novo plano já explica onde olhar. |
| Tempo e curvas | Marque quando a informação aparece, quando muda e quanto tempo permanece legível. Para chegada a um alvo, teste uma desaceleração perto do destino. Para arraste, acompanhe o dedo e use a velocidade de soltura na acomodação. |
| Som | Se houver áudio, escolha um evento visível que mereça um acento. Ouça e ajuste o sincronismo no arquivo final. Preserve o sentido da peça no mudo e legende a fala relevante. |

## Produza no formato solicitado

**Para filme ou peça de lançamento**, escreva um storyboard com tempo, enquadramento inicial e final, ação, texto e som por plano. Faça uma primeira montagem com imagens simples. Veja em tempo real onde a mensagem fica clara e encurte as passagens que repetem a mesma ideia. Quando o pedido for produzir a peça, avance até o render e confira o arquivo exportado.

**Para um site ou app**, identifique o gatilho, os estados de origem e destino e o que acontece se a pessoa interromper ou inverter a ação. Use os componentes e recursos de animação da plataforma. Na web, anime posição visual e escala com `transform` e use `opacity` quando fizer sentido. Evite recalcular o layout a cada quadro. Defina os estados funcionais mesmo com a animação desligada. Ao receber um pedido de implementação, conecte a transição à interação real e teste-a.

**Exemplo de protótipo para web.** Ao abrir a foto de um catálogo, parta dos limites da miniatura e termine nos limites da imagem ampliada. Experimente 240 ms com desaceleração na chegada. Ao fechar, devolva a imagem à miniatura e o foco ao botão que a abriu. Com `prefers-reduced-motion: reduce`, troque diretamente para a imagem ampliada. Os 240 ms são um ponto de partida desta proposta. Ajuste-os no dispositivo de destino.

## Confira a experiência

- No filme, reveja no tamanho final, com e sem som. Pause no primeiro quadro legível do título. Verifique se há tempo para lê-lo antes da próxima mudança e se o recorte vertical ainda contém a ação principal quando esse formato for solicitado.
- Na interface, teste o caminho de ida e volta, cliques repetidos durante a transição, teclado, tela estreita e a preferência por movimento reduzido. Confira se o conteúdo, o foco e os controles continuam disponíveis. A Apple orienta manter o feedback breve e permitir a interrupção do movimento. [Diretrizes de movimento](https://developer.apple.com/design/human-interface-guidelines/motion) · [Acessibilidade](https://developer.apple.com/design/human-interface-guidelines/accessibility)
- Entregue o artefato pedido e uma justificativa curta para as decisões mais importantes, indicando o trecho de referência e o que foi adaptado ao projeto.
