
# Regras de Negócio — ArenaFlow

## 1. Jogadores

### RN01 - Nível do jogador
Todo jogador deve possuir um nível de experiência: iniciante, intermediário ou avançado.

### RN02 - Posição do jogador
Todo jogador deve informar sua posição preferida: esquerda, direita ou ambas.

## 2. Duplas

### RN03 - Composição da dupla
Uma dupla deve ser composta por exatamente dois jogadores distintos e previamente cadastrados.

### RN04 - Identificação da dupla
A combinação de dois jogadores deve identificar uma dupla, independentemente da ordem dos integrantes.

### RN05 - Alteração de integrantes
A alteração de um dos integrantes caracteriza uma nova dupla, que não deverá herdar o histórico da dupla anterior.

## 3. Torneios e categorias

### RN06 - Categorias
Um torneio poderá possuir categorias masculina, feminina e mista.

### RN07 - Composição por categoria
Duplas masculinas devem ser compostas por dois homens, duplas femininas por duas mulheres e duplas mistas por um homem e uma mulher.

### RN08 - Elegibilidade por nível
Os jogadores deverão respeitar os níveis permitidos na categoria do torneio, conforme a configuração estabelecida pelo organizador.

### RN09 - Participação em categorias
Um jogador poderá participar de mais de uma categoria no mesmo torneio, desde que respeite os critérios de elegibilidade.

## 4. Inscrições

### RN10 - Limite de inscrições
Cada categoria deverá possuir um limite de duplas definido pelo organizador.

### RN11 - Bloqueio de inscrições
Novas inscrições deverão ser bloqueadas quando a categoria atingir seu limite de participantes.

### RN12 - Inscrição duplicada
Um jogador não poderá integrar mais de uma dupla na mesma categoria de um torneio.

## 5. Partidas e pontuação

### RN13 - Elegibilidade para partida
Uma partida deve ocorrer entre duas duplas distintas, inscritas na mesma categoria do torneio.

### RN14 - Pontuação
A pontuação-alvo e a vantagem mínima necessárias para vencer uma partida deverão ser definidas pelo organizador.

### RN15 - Finalização da partida
Uma partida será finalizada quando uma dupla atingir ou ultrapassar a pontuação-alvo, respeitando a vantagem mínima estabelecida.

### RN16 - Validação do placar
Os pontos registrados em uma partida devem ser números inteiros não negativos.

## 6. Ranking

### RN17 - Classificação
As duplas deverão ser classificadas em ordem decrescente pela quantidade de vitórias.

### RN18 - Histórico
Os resultados conquistados por uma dupla deverão permanecer associados aos seus integrantes originais.

### RN19 - Critério de desempate
Em caso de empate na quantidade de vitórias, deverá ser
considerado o saldo de pontos de cada dupla.

### RN20 - Igualdade na classificação
Caso duas ou mais duplas possuam a mesma quantidade de
vitórias e o mesmo saldo de pontos, deverão compartilhar
a mesma posição no ranking.