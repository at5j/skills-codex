# Como o filme do iPhone Air mostra espessura e leveza

Os tempos abaixo são aproximados e se referem à versão “Watch the film” da página do iPhone Air. A análise visual foi feita com quadros do filme distribuídos ao longo de 2 min 24 s e com amostragem de meio em meio segundo em duas passagens. As interpretações são leituras de design. [Filme na Apple](https://www.apple.com/iphone-air/) · [Introducing iPhone Air no YouTube](https://www.youtube.com/watch?v=M0au92yebLQ)

| Tempo | O que aparece | O que essa escolha comunica | Como adaptar |
| --- | --- | --- | --- |
| 00:08–00:14 | Vemos o telefone de lado, bem grande no centro. Surge a ponta de um dedo. O plano abre mantendo o perfil vertical no mesmo eixo, e aparece espaço entre o dedo e o aparelho. | O dedo dá escala à espessura. O pequeno vão sugere leveza. Manter o eixo central ajuda o olhar a reconhecer a mesma borda depois da mudança de escala. | Para apresentar uma luminária dobrável, mostre sua articulação de perfil. Abra o plano até revelar a mão que a fecha. Mantenha a dobradiça na mesma região do quadro. |
| 01:33–01:42 | Um detalhe externo da câmera dá lugar à vista dos componentes internos. Em seguida aparecem uma fotografia de uma pessoa e uma paisagem, com cores mais quentes que as do aparelho. | A sequência liga uma peça física ao resultado que ela produz. A mudança de cor ajuda a perceber que agora estamos olhando imagens feitas com a câmera. | Para uma ferramenta de ilustração, vá da ponta da caneta ao traço e depois ao desenho completo. Mostre o resultado em escala suficiente para que se veja a textura. |
| 02:18–02:22 | Sobre fundo claro, o telefone permanece vertical entre os dedos. As letras estreitas “A” e “R” ganham contraste dos dois lados. O telefone completa “AIR” como o “I”. Em seguida aparece a marca sozinha. | O título conclui a demonstração de espessura. A pessoa lê o nome porque já aprendeu a reconhecer o perfil nas cenas anteriores. | Procure uma forma que seu produto realmente produz. Um estojo de fones pode se fechar sobre o último ponto de uma frase. Confira se a frase ainda é legível numa tela pequena. |

## Um storyboard original de seis segundos

Briefing de exemplo para mostrar que uma luminária de mesa se dobra e cabe numa bolsa. Os tempos são escolhas desta proposta.

| Tempo | Quadro e movimento | Decisão |
| --- | --- | --- |
| 0–1,2 s | Luminária acesa de perfil sobre a mesa. A articulação se destaca contra a parede. | Dá tempo de reconhecer a silhueta aberta. |
| 1,2–2,8 s | A mão dobra o braço. A câmera fica parada e o facho de luz desce com ele. | A trajetória da luz torna visível a rotação da peça. |
| 2,8–4,0 s | Corte para um plano mais aberto no mesmo eixo. A mão coloca a luminária dobrada no bolso lateral de uma bolsa. | O objeto conhecido dá escala e demonstra o benefício. |
| 4,0–6,0 s | A bolsa fica imóvel. No espaço livre à esquerda entra o título “Luz que cabe na bolsa”. | O movimento termina antes do período de leitura. |

## Repetir a leitura com um arquivo de vídeo

Com FFmpeg disponível, o comando abaixo usa seis segundos a partir de 00:08 de um arquivo local e monta doze imagens em ordem de leitura, da esquerda para a direita. Abra a imagem gerada. Se a ação mudar entre duas amostras, volte ao trecho com uma frequência maior. Para avaliar áudio, ouça a passagem no player.

```sh
ffmpeg -ss 8 -i filme.mp4 -vf "fps=2,scale=240:-1,tile=6x2" -frames:v 1 trecho-08s.jpg
```
