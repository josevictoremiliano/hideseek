# Hide and Seek - Minecraft Mod
A multiplayer Hide and Seek mod for Minecraft 1.21.1 using NeoForge 21.1.213.

---
# English

## 🎮 Features
- **Command System**: Full control over the game via commands.
- **Game States**: Lobby, Starting, Hiding, Seeking, and Ending states.
- **Team System**: Hiders, Seekers, and Spectators.
- **User Interface**: BossBar and Scoreboard for real-time information.
- **Effects System**: Special effects for Seekers during the hiding phase.
- **Persistent Configuration**: Save all your settings.
- **Chat System**: Custom messages for all game events.
- **Statistics and Rankings**: Track player stats and view leaderboards.
- **Spectator System**: Captured players can watch the rest of the match.

## 🚀 How to Use
### Initial Setup (OP only)
1. **Set the lobby**: `/hns set lobby`
2. **Set the Seekers' spawn**: `/hns set seekerspawn`
3. **Set map boundaries**: `/hns set mapboundary <pos1> <pos2>`
4. **Check configuration**: `/hns checkconfig`

### Playing
1. **Join the game**: `/hns join`
2. **Start the game (OP)**: `/hns start` (requires at least 2 players)
3. **Hiders**: Hide during the HIDING phase.
4. **Seekers**: Find and attack Hiders to capture them.

## 📝 Commands
- `/hns join`: Join the game queue.
- `/hns leave`: Leave the game.
- `/hns start`: Start the game (OP).
- `/hns stop`: Stop the game (OP).
- `/hns set lobby`: Set the lobby spawn (OP).
- `/hns set seekerspawn`: Set the Seekers' spawn (OP).
- `/hns set mapboundary <pos1> <pos2>`: Set the map boundaries (OP).
- `/hns checkconfig`: Check the configuration (OP).
- `/hns scoreboard show/hide`: Show or hide the scoreboard (OP).
- `/hns stats [player]`: View your or another player's stats.
- `/hns leaderboard [category]`: View the leaderboard.
- `/hns globalstats`: View global server statistics.

## 📋 Requirements
- **Minecraft**: 1.21.1
- **NeoForge**: 21.1.209 or higher
- **Java**: 21 or higher

## 📄 License
All Rights Reserved.

---
# Português

Um mod multiplayer de Esconde-Esconde para Minecraft 1.21.1 usando NeoForge 21.1.213.

## 🎮 Funcionalidades Implementadas

### ✅ Sistema de Comandos
- `/hns join` - Entrar na fila do jogo
- `/hns leave` - Sair do jogo
- `/hns start` - Iniciar jogo (OP)
- `/hns stop` - Parar jogo (OP)
- `/hns set lobby` - Definir spawn do lobby (OP)
- `/hns set seekerspawn` - Definir spawn dos Seekers (OP)
- `/hns set mapboundary <pos1> <pos2>` - Definir limites do mapa (OP)
- `/hns checkconfig` - Verificar configurações (OP)
- `/hns scoreboard show` - Mostrar scoreboard (OP)
- `/hns scoreboard hide` - Ocultar scoreboard (OP)
- `/hns leaveall` - Remove todos os jogadores do jogo (OP)
- `/hns stats [player]` - Ver estatísticas (próprias ou de outro jogador)
- `/hns leaderboard [category]` - Ver ranking dos melhores jogadores
- `/hns globalstats` - Ver estatísticas globais do servidor

### ✅ Estados do Jogo
O jogo segue o fluxo: **LOBBY → STARTING → HIDING → SEEKING → ENDING → LOBBY**

- **LOBBY**: Aguardando jogadores
- **STARTING**: Contagem regressiva (10s padrão)
- **HIDING**: Hiders se escondem, Seekers imobilizados (60s padrão)
- **SEEKING**: Seekers procuram Hiders (300s padrão)
- **ENDING**: Anúncio do vencedor e retorno ao lobby

### ✅ Sistema de Times
- **Hiders** (Verde): Se escondem e tentam sobreviver
- **Seekers** (Vermelho): Procuram e capturam Hiders
- **Espectadores** (Cinza): Hiders capturados

### ✅ Interface do Usuário
- **BossBar**: Mostra contagem regressiva e tempo restante
- **Scoreboard**: Exibe estado do jogo e contagem de times (só durante partidas)
- **Teams**: Cores diferentes para identificar jogadores
- **Controle de UI**: Scoreboard oculto por padrão, aparece apenas durante jogos

### ✅ Sistema de Efeitos
- **Seekers durante HIDING**: Slowness 255 + Cegueira + Jump Boost negativo
- **Teleportes seguros** com verificação de posições válidas
- **Verificação de limites** do mapa

### ✅ Configuração Persistente
Todas as configurações são salvas no arquivo `hideseek-common.toml`:
- Tempos das fases
- Pontos de spawn
- Limites do mapa
- Número de jogadores por time

## 🚀 Como Usar

### Configuração Inicial
1. Defina o lobby: `/hns set lobby`
2. Defina spawn dos Seekers: `/hns set seekerspawn`
3. (Opcional) Defina limites do mapa: `/hns set mapboundary <pos1> <pos2>`
4. Verifique configurações: `/hns checkconfig`

### Jogando
1. Jogadores entram com `/hns join`
2. Admin inicia com `/hns start` (mín. 2 jogadores)
3. Hiders se escondem durante fase HIDING
4. Seekers são liberados na fase SEEKING
5. Seekers capturam Hiders atacando eles
6. Vitória: Seekers capturam todos OU tempo esgota (Hiders vencem)

### Visualizando Estatísticas
- **Suas stats**: `/hns stats`
- **Stats de outro jogador**: `/hns stats NomeDoJogador`
- **Ranking geral**: `/hns leaderboard`
- **Rankings específicos**: 
  - `/hns leaderboard wins` - Mais vitórias
  - `/hns leaderboard winrate` - Melhor taxa de vitória
  - `/hns leaderboard hider` - Melhores Hiders
  - `/hns leaderboard seeker` - Melhores Seekers  
  - `/hns leaderboard captures` - Mais capturas feitas
  - `/hns leaderboard survival` - Maior tempo de sobrevivência
  - `/hns leaderboard streak` - Maior sequência de vitórias
- **Estatísticas do servidor**: `/hns globalstats`

## 📋 Requisitos
- Minecraft 1.21.1
- NeoForge 21.1.209
- Java 21+

## 📄 Licença
All Rights Reserved.
