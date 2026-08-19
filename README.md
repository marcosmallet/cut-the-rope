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
- `R`: reiniciar o nível
- `M`: ativar / desativar som
- `1`, `2`, `3`: cortar cabos rápidos (quando disponíveis)

## Recursos

- 8 níveis com objetivos variados
- Três temas: Oficina Celeste, Copa do Canarinho e Mundo da Luma
- Palcos próprios para retrato e paisagem em celulares e tablets
- Tela cheia com fallback automático para toda a viewport disponível
- Suporte a safe areas, barras móveis do navegador e telas de alta densidade
- Salva progresso e tema escolhido usando `localStorage`
- Pausa acessível durante a partida com botão, `P` ou `Esc`, incluindo pausa automática ao trocar de aba

## Observações

- O jogo é executado inteiramente no navegador.
- Não há necessidade de servidor ou instalação adicional.
- O jogo funciona em retrato e paisagem. Se o aparelho for girado durante uma partida, a tentativa atual é reiniciada no mesmo nível para preservar a física.
- Em navegadores que não permitem fullscreen, o jogo continua ocupando toda a área útil disponível.
