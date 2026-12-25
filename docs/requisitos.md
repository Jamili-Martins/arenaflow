# Especificação de Requisitos - ArenaFlow

## 1. Introdução

O ArenaFlow tem como objetivo facilitar a organização e o gerenciamento de torneios de futevôlei, centralizando informações e automatizando processos para organizadores e jogadores.

O sistema pretende auxiliar no gerenciamento de inscrições, formação de duplas, organização de partidas e acompanhamento de resultados. Sua primeira versão será voltada às funcionalidades essenciais, permitindo a expansão gradual do sistema.

## 2. Atores do sistema

- **Jogador:** atleta que poderá participar de torneios,
  acompanhar partidas e consultar classificações.

- **Organizador:** responsável pelo gerenciamento de
  torneios, categorias, duplas, partidas e resultados.

## 3. Requisitos funcionais

### 3.1. Gerenciamento de jogadores

#### RF01 - Cadastrar jogador
O sistema deve permitir o cadastro de jogadores, contendo nome, idade, sexo, nível e posição preferida.

#### RF02 - Consultar jogadores
O sistema deve permitir a consulta dos jogadores cadastrados.

#### RF03 - Atualizar jogador
O sistema deve permitir a atualização dos dados dos jogadores cadastrados.

#### RF04 - Excluir jogador
O sistema deve permitir a exclusão de jogadores, respeitando a integridade dos registros existentes.

### 3.2. Gerenciamento de arenas

#### RF05 - Cadastrar arena
O sistema deve permitir o cadastro de arenas, informando nome e localização.

#### RF06 - Consultar arenas
O sistema deve permitir a consulta das arenas cadastradas.

#### RF07 - Atualizar arena
O sistema deve permitir a atualização dos dados das arenas.

#### RF08 - Excluir arena
O sistema deve permitir a exclusão de arenas, respeitando a integridade dos registros existentes.

### 3.3. Gerenciamento de duplas

#### RF09 - Cadastrar dupla
O sistema deve permitir a formação manual de duplas compostas por dois jogadores cadastrados.

#### RF10 - Consultar duplas
O sistema deve permitir a consulta das duplas e de seus integrantes.

### 3.4. Gerenciamento de torneios

#### RF11 - Cadastrar torneio
O sistema deve permitir o cadastro de torneios, informando nome, data e arena responsável.

#### RF12 - Configurar categorias
O sistema deve permitir a definição das categorias, níveis permitidos e limite de inscrições de um torneio.

#### RF13 - Inscrever dupla
O sistema deve permitir a inscrição de duplas em torneios, respeitando as regras de elegibilidade e disponibilidade de vagas.

### 3.5. Gerenciamento de partidas

#### RF14 - Cadastrar partida
O sistema deve permitir o cadastro de confrontos entre duplas inscritas em uma mesma categoria.

#### RF15 - Configurar pontuação
O sistema deve permitir a configuração da pontuação necessária e da vantagem mínima para vencer uma partida.

#### RF16 - Registrar resultado
O sistema deve permitir o registro dos placares e determinar a dupla vencedora conforme as regras estabelecidas.

### 3.6. Ranking

#### RF17 - Consultar ranking
O sistema deve disponibilizar a classificação das duplas de acordo com a quantidade de vitórias.


## 4. Requisitos não funcionais

### RNF01 - Desempenho
A API deve responder a pelo menos 95% das requisições em até 2 segundos, considerando testes locais com até 1.000 registros e 5 usuários simultâneos.

### RNF02 - Segurança
O sistema não deve armazenar senhas, credenciais ou informações sensíveis diretamente no código-fonte ou no repositório.

### RNF03 - Integridade dos dados
O sistema deve garantir a consistência dos dados armazenados, utilizando restrições de integridade e transações quando necessário.

### RNF04 - Manutenibilidade
O sistema deve adotar uma arquitetura monolítica em camadas, garantindo a separação de responsabilidades.

### RNF05 - Tratamento de erros
A API deve retornar mensagens de erro padronizadas e códigos de status HTTP apropriados, sem expor informações internas da aplicação.

### RNF06 - Testabilidade
As principais regras de negócio devem possuir testes unitários automatizados.

### RNF07 - Documentação
Os endpoints da API devem ser documentados utilizando Swagger/OpenAPI.

### RNF08 - Interoperabilidade
O sistema deve disponibilizar uma API REST utilizando o protocolo HTTP e o formato JSON para troca de dados.

### RNF09 - Persistência
Os dados devem permanecer armazenados após o encerramento ou reinicialização da aplicação.


## 5. Restrições tecnológicas

- Linguagem: Java 21.
- Framework: Spring Boot.
- Banco de dados: PostgreSQL.
- Persistência: Spring Data JPA.
- Gerenciamento de dependências: Maven.
- Testes automatizados: JUnit e Mockito.
- Versionamento: Git e GitHub.
