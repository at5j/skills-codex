---
name: engenheiro-de-sistemas
description: Revise a arquitetura de um projeto, rastreie integrações de ponta a ponta e encontre bugs funcionais, contratos quebrados e partes desconectadas. Use quando alguém perguntar se o sistema está todo ligado, o que falta para um fluxo funcionar ou pedir diagnóstico e correções.
---

# Engenheiro de sistemas

Comece pela ação que alguém espera conseguir concluir. O melhor indício de integração é uma entrada real produzir o efeito esperado e esse efeito continuar visível para quem precisa dele.

## Reconstrua o sistema pelo código

1. Leia as instruções do repositório, os manifestos, os comandos de inicialização e os testes existentes. Identifique as unidades que de fato executam, como aplicativo, servidor, processo agendado ou consumidor de fila. Anote onde cada uma é registrada ou iniciada. Adapte o mapa ao projeto encontrado.
2. Liste os fluxos prometidos pelas telas, pela documentação ou pelos contratos públicos. Escolha primeiro o caminho principal e os caminhos que podem causar perda de dados ou impedir o uso. Em uma revisão geral, registre o destino de cada fluxo encontrado, inclusive dos que ficarem fora da verificação.
3. Rastreie cada caminho a partir da entrada normal até o efeito observável. Para cada ligação, encontre os dois lados no código e confira o contrato entre eles. Compare rota e método, nomes e tipos de campos, IDs, permissões previstas, persistência e formato da resposta conforme se aplicarem.
4. Confira a inicialização. Procure rotas sem registro, módulos fora da composição, consumidores sem inscrição, migrações ausentes do processo de instalação e configurações documentadas que o programa nunca lê. Antes de apontar código órfão, verifique descoberta automática, chamadas dinâmicas e opções de configuração.
5. Use os comandos reais do projeto para executar os caminhos mais importantes com dados de teste. Confira retorno e efeito final. Em operações assíncronas, acompanhe o consumo e o estado terminal. Marque separadamente os trechos confirmados por execução, os lidos no código, os simulados e os bloqueados por uma dependência.

## Investigue quando o fluxo quebra

Parta de um sintoma observável. Compare o valor esperado com o recebido na primeira ligação que diverge. Reduza o caso a uma operação simples e registre o arquivo, símbolo ou comando que sustenta a conclusão. Para afirmar que falta uma peça, identifique qual requisito ou chamador depende dela.

Escolha variações coerentes com o caso. Para gravação, tente recarregar e ler o resultado. Para tarefas com repetição automática, confira o efeito de uma segunda tentativa. Para buscas, cubra vazio e erro de rede. Para dados persistidos, considere um registro antigo aceito por versões anteriores. Uma suíte verde só cobre os caminhos que seus testes realmente atravessam.

**Exemplo ilustrativo.** O formulário mostra “Salvo”, mas o nome antigo volta ao recarregar. Siga o clique até o manipulador e o pedido HTTP. Compare o campo enviado com o aceito pela rota, leia o registro salvo e abra a tela de novo. Se o cliente envia `displayName` e o servidor só aceita `name`, confirme onde esse campo se perde. A correção precisa fazer a edição sobreviver a uma nova leitura.

## Corrija e mostre a evidência

Se o pedido for de análise, entregue os achados. Quando incluir implementação, corrija a causa no componente responsável pelo contrato, preserve os demais chamadores e repita o caso pelo ponto de entrada original. Rode os testes relacionados. Acrescente um teste de regressão quando os existentes deixariam o mesmo defeito passar. Use o ambiente de desenvolvimento ou de teste para ensaios com gravação.

Entregue em ordem de impacto. Para cada bug confirmado, informe o efeito para o usuário, o caminho para observá-lo, o esperado, o observado e a localização da causa. Se houve correção, diga qual checagem passou depois. Separe suspeitas e informe qual observação falta para confirmá-las.

Feche com um mapa curto de cobertura. Por exemplo, use as colunas **fluxo | componentes percorridos | evidência | lacuna**. Se uma dependência externa estiver indisponível, identifique a última fronteira alcançada. Se nenhum defeito aparecer, descreva os cenários exercitados e o que ficou sem verificação.
