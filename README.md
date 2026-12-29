# Streamer persistente de veículos estacionados do GTA SA

Um script CLEO Redux ( `car_exit_logger[fs].sa.js` ) para Grand Theft Auto: San Andreas. O sistema registra, salva e transmite automaticamente todos os veículos que o jogador sai, mantendo localização, orientação, cores, danos visuais, pneus estourados, atualizações de ajuste, pinturas, saúde e placas personalizadas durante as sessões de jogo e recargas.

---

## Características

- **Persistência de saída automática**: salva automaticamente o estado do veículo quando o jogador sai do veículo e para de se mover.
- **Marcação de placas de veículos**: Marca automaticamente veículos salvos/estacionados com uma placa personalizada (por exemplo, `PARKED `, ` GARAGE` ) para identificar facilmente os veículos armazenados no jogo.
- **Transmissão Dinâmica Baseada em Distância**: Aparece e desaparece veículos dentro de um raio configurável ao redor do jogador ( `streamRadius ` ) sem exceder os limites de memória ( ` maxStreamed` ).
- **Atualização automática de estado**: detecta quando um veículo estacionado é movido ou danificado enquanto está parado, atualizando dinamicamente sua entrada no armazenamento em disco.
- **Sistema de recuperação de veículos**: Quando o jogador entra novamente em um veículo estacionado persistentemente, seu registro é reivindicado e removido do disco para que ele se torne um veículo padrão do jogador novamente.
- **Menu de gerenciamento F6 interativo**: GUI na tela para listar veículos estacionados, teletransportar-se para qualquer veículo, reparar, desbloquear ou limpar registros persistentes.
- **Suporte para Hot-Reload (F7)**: Recarregue as configurações e retransmita todos os veículos estacionados instantaneamente no jogo, sem reiniciar.
- **Cheat `PACKER ` integrado**: Digite ` PACKER` no teclado para gerar um caminhão utilitário Packer (modelo 443) posicionado 2 metros na frente de CJ.
- **Zero listas de modelos codificados**: classifica dinamicamente os tipos de veículos (barcos, aeronaves, bicicletas, automóveis) por meio de opcodes de motor GTA SA nativos ( `IsThisModelABoat `, ` IsThisModelAHeli `, ` IsThisModelAPlane `, ` IsThisModelACar` ), suportando totalmente modelos de veículos modificados e complementares personalizados sem modificação de script.

---

## Configuração ( `car_exit_logger.ini` )

O script lê suas configurações de `cleo\car_exit_logger.ini`. Abaixo estão as chaves configuráveis:

| Contexto | Padrão | Descrição |
| :--- | :--- | :--- |
| `MaxEntries` | `20` | Número máximo de veículos estacionados persistentemente salvos no disco simultaneamente. |
| `StreamRadius` | `150.0` | Distância máxima (em metros) ao redor de CJ dentro da qual os veículos persistentes são gerados. |
| `MaxStreamed` | `10` | Número máximo de veículos persistentes que podem existir na memória do jogo ao mesmo tempo. |
| `UnlockDoors` | `1` | Desbloqueia automaticamente as portas do veículo ao aparecer ( `1 ` = ativado, `0` = bloqueado). |
| `SaveHealth` | `1` | Salva a integridade exata do motor do veículo ( `1 ` = ativado, `0` = força 1000 HP). |
| `SaveTires` | `1` | Salva estados de pneus estourados ( `1 ` = habilitado, `0` = pneus intactos padrão). |
| `TagLicensePlates` | `1` | Marca automaticamente os veículos armazenados com placas personalizadas (`1 ` = ativado, `0` = desativado). |
| `CustomPlateText` | `PARKED` | Texto da placa aplicado a veículos armazenados (máximo de 8 caracteres, por exemplo, `PARKED` ). |
| `PauseDuringMissions` | `1` | Levanta (suspende) operações de script durante uma missão ( `1 ` = habilitado, `0` = desabilitado). |
| `Tooltips` | `1` | Exibe caixas de texto de notificação do HUD no canto superior direito para ações ( `1 ` = ativado, `0` = desativado). |

---

## Formato de dados ( `vehicles.parked` )

Entradas persistentes são gravadas em `cleo\vehicles.parked` usando um formato ultraminificado delimitado por barras verticais:

```text
modelId|x,y,z|heading|primaryColor,secondaryColor,extraColor1,extraColor2|paintjob|health|tires|panels|doors|upgrades
```

### Especificação de formato
1. `modelId `: ID do modelo do veículo (por exemplo, `443` para Packer).
2. `x,y,z`: Coordenadas de ponto flutuante formatadas com 2 casas decimais.
3. `heading`: Ângulo de rotação 2D em graus formatado com 1 casa decimal.
4. `colors`: IDs de cores primárias, secundárias e opcionais separadas por vírgula.
5. `paintjob `: Índice de pintura ( `0 ` - `3` ) ou vazio se for pintura padrão.
6. `health `: Valor de integridade do motor ( `251 ` - `1000` ).
7. `tires `: Matriz separada por vírgula de índices de pneus estourados ( `0 ` - `5` ).
8. `panels`: Matriz separada por vírgula de estados de painel danificado.
9. `doors`: Matriz separada por vírgula de estados de portas danificadas.
10. `upgrades `: Matriz separada por vírgula de IDs de componentes de ajuste instalados ( `1000 ` - `1193` ).

---

## Arquitetura do sistema e fluxo técnico

```mermaid
flowchart TD
 A[Player Exits Vehicle] --> B{Vehicle Usable & Health > 250?}
 B -- No --> C[Discard Handle]
 B -- Yes --> D[Add to Pending Exit Queue]
 D --> E{Speed < 0.05 m/s?}
 E -- No --> D
 E -- Yes --> F[saveCarExit Execution]
 F --> G[Extract Pos, Heading, Colors, Mods, Damage]
 G --> H[Write to cleo/vehicles.parked]
 H --> I[Streamer Loop]
 I --> K{Player within Stream Radius?}
 K -- Yes --> L[spawnCarAt & Apply Attributes]
 K -- No --> M[Despawn Vehicle Handle]
 L --> N{Player Re-Enters Vehicle?}
 N -- Yes --> O[tryClaimCar: Remove from Disk]
```

---

## Referência abrangente de funções

Abaixo está uma referência técnica detalhada para todas as funções em `car_exit_logger[fs][mem].sa.js`:

### Utilitários de registro e interface

#### `log(msg)`
Acrescenta um carimbo de data/hora de string formatado e uma mensagem a `cleo_redux.log` e à saída padrão.

#### `showTextBox(str)`
Renderiza uma caixa de notificação de texto do HUD no canto superior direito usando formatação de texto nativa do jogo.

#### `drawBox(x, y, w, h, r, g, b, a)`
Desenha um retângulo de espaço de tela 2D para o menu F6 GUI usando opcodes gráficos primitivos.

#### `drawHeader(title)`
Renderiza o banner do cabeçalho superior e o texto do título para a IU do menu F6.

#### `drawFooter(text)`
Renderiza instruções de navegação e legendas principais na parte inferior da IU do menu F6.

#### `drawMenuItem(idx, selectedIdx, label, valueText, isHeader)`
Desenha um único item de linha interativo no menu F6 com cores de destaque de seleção.

#### `drawMenuBackground(itemCount)`
Calcula dimensões de layout e desenha painéis de fundo translúcidos para o menu F6.

#### `drainKeys()`
Libera os buffers de entrada e espera brevemente até que as teclas (por exemplo, F6, F7, Return, Espaço) sejam liberadas, evitando o vazamento de teclas entre os menus e o jogo.

---

### E/S de configuração e armazenamento

#### `loadConfig()`
Lê `cleo\vehicles.ini` do disco, analisa pares de valores-chave e preenche as configurações globais.

#### `saveConfig()`
Serializa os parâmetros de configuração global ativos de volta para `cleo\vehicles.ini`.

#### `writeDisk(entries)`
Grava a matriz de strings reduzidas de veículos estacionados em `cleo\vehicles.parked ` sob o cabeçalho `[Vehicles]` INI.

#### `readDisk()`
Lê `cleo\vehicles.parked `, analisa todas as chaves ` EntryX` e retorna uma matriz de strings minificadas válidas.

#### `parseIniLine(line)`
Divide uma linha INI pelo delimitador `=` e retorna strings de chave e valor.

#### `formatIniLine(key, val)`
Formata uma chave e um valor em uma string de linha `Key=Value` INI padronizada.

#### `formatMinifiedEntry(d)`
Constrói uma única string de entrada delimitada por barra vertical a partir de um objeto de estado de veículo `d`.

#### `parseEntry(line)`
Analisa uma string de entrada delimitada por barra vertical em um objeto de dados de veículo JavaScript estruturado `d`.

---

### Classificação de veículos e invólucros de entidades

#### `isBoatModel(mid)`
Consulta o opcode do mecanismo de jogo nativo `Car.IsThisModelABoat(mid)` para identificar dinamicamente embarcações sem listas de modelos estáticos.

#### `isAircraftModel(mid)`
Consulta os códigos de operação do motor nativo `Car.IsThisModelAHeli(mid)` e ` Car.IsThisModelAPlane(mid)` para identificar dinamicamente helicópteros e aviões sem listas de modelos estáticos.

#### `isAutomobileModel(mid)`
Consultas `Car.IsThisModelACar(mid)` para identificar dinamicamente carros, caminhões e vans sem listas de modelos estáticos.

#### `isBikeModel(mid)`
Avalia consultas de classificação de veículos nativos para identificar motocicletas e bicicletas sem listas estáticas de modelos.

#### `toCar(c)`
Garante que uma determinada entrada `c ` (identificador ou objeto) seja agrupada em um wrapper de objeto CLEO Redux ` Car` válido.

#### `getCarHandle(c)`
Extrai o valor inteiro do identificador de um objeto `Car` ou referência de identificador.

#### `isCarValid(c)`
Verifica se a instância do veículo existe na memória do jogo e não é um ponteiro nulo.

#### `isCarDestroyed(c)`
Retorna `true` se o veículo explodir, pegar fogo ou se a integridade do motor for <= 250 HP.

#### `isCarUsable(c)`
Verifica se o veículo é válido e não destruído.

#### `getCarModelId(c)`
Recupera o ID do modelo GTA SA ( `400 ` - `611` ) para o veículo especificado.

#### `getCarPos(c)`
Retorna coordenadas espaciais 3D `{ x, y, z }` para o veículo especificado.

#### `getCarHdg(c)`
Retorna a rotação z 2D (ângulo de direção em graus) para o veículo especificado.

#### `getCarHealth(c)`
Recupera os pontos atuais de integridade do motor ( `0 ` - `1000` ).

#### `setCarHealth(c, hp)`
Define pontos de integridade do motor para a instância de veículo especificada.

#### `getCarColors(c)`
Recupera IDs de cores primárias ( `c1 ` ) e secundárias ( ` c2` ).

#### `setCarColors(c, c1, c2)`
Aplica IDs de cores primárias e secundárias a um veículo.

#### `getCarExtraColors(c)`
Recupera IDs de cores extras terciárias ( `c3 ` ) e quaternárias ( ` c4` ).

#### `setCarExtraColors(c, c3, c4)`
Aplica IDs de cores extras a uma instância de veículo.

#### `getCarPaintjob(c)`
Recupera o índice de pintura ativo ( `0 ` - `3 ` ) ou `-1` se nenhum for aplicado.

#### `setCarPaintjob(c, pj)`
Aplica um índice de textura de pintura a um veículo.

#### `getCarMods(c, modelId)`
Consulta slots de componentes de ajuste de veículos e retorna uma matriz de IDs de modelos de mod instalados ( `1000 ` - `1193` ).

#### `probeAndCacheTunability(c, modelId)`
Pré-carrega e verifica a compatibilidade dos componentes de ajuste para um modelo de veículo na entrada.

#### `getCarPoppedTires(c)`
Inspeciona o status das rodas e retorna uma série de índices de pneus estourados ( `0 ` - `5` ).

#### `setCarPoppedTires(c, tires)`
Aplica estados popped a índices de pneus especificados em um veículo.

#### `getCarDamage(c)`
Inspeciona estruturas com danos visuais e retorna conjuntos de painéis e portas danificados.

#### `applyStoredDamage(c, panels, doors)`
Aplica estados de dano por deformação de painel e porta a um veículo recém-gerado.

#### `getCarSpd(c)`
Calcula a magnitude dos vetores de velocidade 3D para determinar a velocidade de movimento em m/s.

#### `getVehicleName(modelId)`
Converte IDs de modelo de veículo em nomes de texto GXT legíveis por humanos (por exemplo, `443 ` -> `"Packer"` ).

---

### Streamer e mecanismo de geração

#### `spawnCarAt(modelId, x, y, z)`
Carrega o modelo do veículo na memória de forma síncrona ( `loadModelSync ` ), cria a entidade veículo sem deslocamentos de segurança de altura ( ` setCoordinatesNoOffset` ), marca o modelo como não mais necessário e retorna a alça do veículo.

#### `loadModelSync(id)`
Solicita um ID de modelo na memória de streaming e executa `LoadAllModelsNow` para garantir disponibilidade imediata.

#### `deleteCarHandle(c)`
Exclui uma entidade de veículo com segurança da memória do jogo.

#### `clearNearbyNonTracked(x, y, z, r, playerCar)`
Pesquisa uma esfera de raio `r` (2,0 metros) em torno das coordenadas de surgimento e desaparece veículos ambientais não rastreados para evitar colisões sobrepostas.

#### `teleportTo(d)`
Teleporta CJ e o veículo ativo de CJ diretamente para as coordenadas de um veículo estacionado persistentemente.

#### `getUniqueKey(d)`
Gera uma chave de string exclusiva ( `modelId_x_y_z` ) para identificar veículos persistentes em tabelas de rastreamento de memória ativa.

#### `runStreamer(char)`
Loop de streaming principal. Itera através de todos os registros do disco persistente, calcula a distância ao quadrado em relação às coordenadas do jogador, gera entradas ausentes dentro de `streamRadius ` e desaparece entradas fora de ` streamRadius`.

#### `updateParkedCarStateIfNeeded(h, d, i, entries)`
Verifica os veículos estacionários transmitidos em relação às suas coordenadas armazenadas. Se um veículo estacionado for movido >= 0,5 m ou girado >= 5,0 graus, ele atualizará seu registro em `vehicles.parked`.

#### `gatherAndUpdateAllOnStart()`
Verifica entradas de veículos estacionados existentes na inicialização/recarga do script e verifica a integridade estrutural.

---

### Mecanismo de rastreamento de eventos e saídas

#### `tryClaimCar(car, char)`
Verifica se o jogador entrou em um veículo estacionado persistentemente. Se correspondido, remove a entrada de `vehicles.parked` e devolve a propriedade ao jogador.

#### `runPending(char)`
Monitora os veículos na fila após a saída do jogador. Quando a velocidade do veículo cair abaixo de `0.05 m/s `, aciona ` saveCarExit`.

#### `saveCarExit(car)`
Extrai o estado completo de um veículo que saiu, formata uma linha de entrada reduzida, anexa a `vehicles.parked`, atualiza o cache e adiciona identificador ao rastreamento do streamer ativo.

#### `checkCheatCodes(player, char)`
Monitora a entrada do teclado do usuário usando `Pad.TestCheat("PACKER")`. Gera um caminhão Packer (modelo 443) 6,0 metros à frente de CJ (colocando seu para-choque a 2 metros de distância).

#### `runMenu(player, char)`
Executa o loop interativo do menu de gerenciamento da GUI F6, fornecendo opções para listar, teletransportar, reparar, desbloquear ou limpar entradas de veículos estacionados.

---

## Licença

Distribuído sob a licença MIT. Gratuito para modificação e distribuição em projetos de modding do GTA San Andreas.
