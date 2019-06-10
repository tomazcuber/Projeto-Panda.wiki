## Descrição
O _Avatar_ é o personagem que deve ser levado até o Objetivo em cada Level. 

## Funcionamento
No começo de cada Level, o Avatar estará parado no Ponto de Partida. Após o jogador tocar no Botão de Partida, o avatar se moverá em linha reta um Tile de cada vez até o próximo Tile ser:
* **Um Obstáculo -** nesse caso, o _Avatar_ mostrará uma animação referente ao tipo de obstáculo (choque contra uma parede, cair numa lava ou sei lá etc.) e interromperá seu percurso. O Level acaba, mostrando uma mensagem de _Game Over"_ com a opção do Jogador refazê-lo.
* **Uma Peça -** nesse caso, o _Avatar_ altera sua trajetória baseado no funcionamento da Peça (ex.: gira noventa graus em caso de Peça Ortogonal) e continua o caminho linear no Tile seguinte a ela. Se o _Avatar_ tentar interagir com uma peça por uma direção que não a de entrada da mesma, ela será tratada como um Obstáculo.
* **O Objetivo -** nesse caso, a animação de vitória será mostrada e aparecerá uma mensagem dizendo que o jogador completou aquela fase e tem as opções de refazê-la, ir para a próxima fase ou voltar para o menu inicial. 

## Visual
Atualmente ele é apenas uma seta, pois as bases temáticas do jogo ainda não foram decididas. A representação de seta é importante pois o Avatar deve expor claramente para qual direção está olhando, já que é nessa direção que ele (normalmente) estará se movendo.

![Seta representando o Avatar](https://raw.githubusercontent.com/tomazcuber/Projeto-Panda/master/Sprites/Pawns/character.png)

**Animações**
* Bump
* Walk
* Idle
* Win