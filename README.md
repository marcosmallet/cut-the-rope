# Cabo & Núcleo

Jogo de física em HTML5, CSS e JavaScript.

## Sobre

Cabo & Núcleo é um game simples onde o jogador deve cortar cabos para guiar um núcleo brilhante até a meta. O jogo apresenta diferentes temas visuais e níveis com desafios de física, como gravidade, rebatedores, ventiladores e bolhas.

## Como jogar

1. Abra o arquivo `index.html` em um navegador moderno.
2. No menu, escolha um tema e um nível.
3. Ao iniciar, o jogo solicita tela cheia quando o navegador oferece esse recurso.
4. Use mouse ou toque para arrastar e cortar cabos na tela.
5. Recolha faíscas e leve o núcleo até a área de destino.

## Controles

- Mouse ou toque: deslize sobre os cabos para cortá-los
- `P` ou `Esc`: pausar / retomar a partida
- `Enter` ou `Espaço` no botão de retomada: voltar ao jogo pelo teclado
- `R`: reiniciar o nível
- `M`: ativar / desativar som
- `H`: ativar / desativar vibração
- `1`, `2`, `3`: cortar cabos rápidos (quando disponíveis)
- `A`: alternar o modo assistido durante a partida (física mais lenta e área de corte ampliada)
- `Espaço`: estourar uma bolha capturada
- Gamepad opcional: direcional/analógico navega no menu; `A`/`Start` confirma; durante a partida, `X`/`Y`/`RB` cortam os cabos 1/2/3 e `B`/`Start` pausa ou retoma

## Recursos

- 9 níveis com objetivos variados, incluindo uma convergência final de mecânicas
- Três temas: Oficina Celeste, Copa do Canarinho e Mundo da Luma
- Rotas, obstáculos e movimentos próprios em cada campanha temática
- Progresso, estrelas e recordes separados por tema, com migração compatível do armazenamento antigo
- Mostra a campanha ativa, o progresso de cada tema e um encerramento explícito ao concluir a última fase
- Permite rejogar a campanha concluída desde o primeiro nível, preservando estrelas e recordes
- Rebatedores móveis com transferência de impulso e combinações de vento, bolhas e zonas perigosas nas fases avançadas
- Cabos com tensão progressiva e segmentos Verlet acoplados: a física começa a frear e puxar suavemente o núcleo antes do limite, enquanto a curva, o brilho e o HUD respondem juntos
- Cada corte confirma o gesto com impacto direcional, anel expansivo, partículas, vibração opcional e feedback adaptado ao tema
- Cada corte também recebe um micro hit-stop de 40 ms, sem consumir tempo de recorde e desativado para movimento reduzido
- Apresenta cada fase com um cartão breve de identidade e objetivo, sem pausar a física nem consumir tempo de recorde
- O objetivo do cartão inicial usa quebra natural em telas estreitas, mantendo a instrução completa legível
- Cortes consecutivos ativam um combo visual temático, com ritmo, contador, janela de sequência e anúncio acessível sem alterar a pontuação
- O combo também sobe levemente o tom dos cortes consecutivos para criar uma assinatura sonora de ritmo
- Destaca a aproximação da meta com feedback visual, distância aproximada e anúncio acessível antes da entrega
- Palcos próprios para retrato e paisagem em celulares e tablets
- Tela cheia com fallback automático para toda a viewport disponível
- Suporte a safe areas, barras móveis do navegador e telas de alta densidade
- Salva progresso e tema escolhido usando `localStorage`
- Exibe tempo, cortes, coletáveis e novo recorde ao concluir uma fase
- Informa quantos coletáveis ainda faltam para a pontuação máxima da fase
- Mostra o cronômetro da tentativa diretamente no HUD para facilitar a busca por recordes
- Mostra a tensão máxima dos cabos em um medidor visual, rotulado e acessível durante a partida
- Sinaliza perigos próximos com halo visual, aviso sonoro contextual e mensagem acessível antes da falha
- Reforça a dica de uma fase avançada uma única vez quando o jogador permanece sem cortar, sem alterar a dificuldade
- Após a vitória, resume a tentativa e antecipa o nome da próxima fase antes do próximo corte
- Revela vitória ou falha em uma sequência cinematográfica escalonada, com fallback imediato para movimento reduzido
- Mantém o foco de teclado no resultado até a ação visual ficar disponível, sem atrasar o fallback de movimento reduzido
- Isola HUD e controles do diálogo de resultado com `inert`, recupera foco perdido e permite sair com `Esc` ou avançar com `Enter`
- Emite um aviso sonoro curto quando um cabo entra em tensão alta, com timbre adaptado ao tema
- Inclui ambiente sonoro procedural sutil por tema, iniciado apenas por gesto, com mute persistente e redução automática na pausa
- Recupera o ambiente sonoro após falhas do `AudioContext` sem interromper a física ou o corte
- Respeita preferências de movimento reduzido: ambiente, partículas e alertas repetitivos ficam mais discretos, sem remover cortes, vitória ou falha
- Pausa acessível durante a partida com botão, `P` ou `Esc`, incluindo pausa automática ao trocar de aba ou perder o foco da janela
- A pausa automática informa que a aba foi deixada e, ao retornar, orienta o jogador a retomar; o foco volta ao diálogo
- Pede confirmação antes de abandonar uma tentativa em andamento pelo menu
- HUD e controles rápidos com rótulos dinâmicos de tempo, movimento, apoio e direção da meta
- Controles rápidos de cabo usam alvos de toque de 44 px e mostram cortes no formato realizado/total
- Botões rápidos de cabo mostram uma prévia visual do cabo focado ou sob o ponteiro antes do corte, sem interferir na física
- Gestos de mouse, toque e caneta filtram contatos secundários, ignoram botões não primários e limpam captura perdida sem travar o próximo gesto
- Cartões de tema mantêm nomes, progresso e seleção legíveis em desktop, retrato e paisagem ultracompacta
- O estado selecionado dos cartões acompanha a paleta ativa de cada campanha, incluindo contraste e indicador de seleção
- No menu, Tab entra na campanha ativa; setas/Home/End percorrem temas e níveis, com foco roving, fase atual marcada e botão de continuidade sincronizado
- A dica inicial evita a zona da meta e dos controles, com reposicionamento responsivo e ocultação durante o cartão de apresentação da fase
- Modo assistido opcional, persistente e sem alterar recordes competitivos
- Gamepad é progressivo e não substitui os controles existentes: sem suporte do navegador ou sem controle conectado, mouse, toque e teclado continuam sendo o fallback completo

## Observações

- O jogo é executado inteiramente no navegador.
- Para QA local, `?test=1` expõe o contrato versionado `schemaVersion: 2` em `canvas[data-game-state]`, incluindo invariantes de física, áudio, foco, modais e pausa; o harness é habilitado somente em hosts de loopback.
- Em `?test=1`, o harness não conecta gamepads reais; `window.__gameTest.gamepad({ buttons, directions })` injeta estados sintéticos com detecção de borda para validar menu, pausa, resultado e cortes sem depender de hardware.
- O contrato de QA também informa substeps, acumulador e tempo truncado pelo limitador do loop, além de manter `step()` congelado durante a pausa.
- Não há necessidade de servidor ou instalação adicional.
- O jogo funciona em retrato e paisagem. Se o aparelho for girado durante uma partida, a tentativa atual é preservada e remapeada para a nova orientação.
- Em navegadores que não permitem fullscreen, o jogo continua ocupando toda a área útil disponível.
- Em retrato estreito, o jogo preserva a viewport útil em vez de forçar uma expansão de fullscreen que comprometa a composição móvel.
- Em paisagem ultracompacta, o painel de pausa reduz o conteúdo auxiliar para manter ações e foco visíveis.
- Em alturas extremas, menus, pausa e resultado usam rolagem interna quando necessário; ações primárias e controles acionáveis preservam alvos mínimos de 44 px, sem overflow horizontal.
- Em paisagem ultracompacta, o seletor de tema, o botão de início e a grade de níveis se reorganizam para permanecerem acessíveis sem overflow interno.
