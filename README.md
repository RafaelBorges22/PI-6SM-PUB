# 🚗 Smart Parking — Sistema Inteligente de Estacionamento

| | |
|---|---|
| **Projeto** | Smart Parking — Sistema Inteligente de Estacionamento |
| **Grupo** | Grupo Smart Parking — Rafael Mascarenhas Borges e Guilherme Souza Alves |
| **Disciplina** | Laboratório de Desenvolvimento Multiplataforma — FATEC (DSM, 6º semestre) |
| **Repositório** | <https://github.com/RafaelBorges22/PI-6SM-PUB> |

---

## Integrantes e responsabilidades

Cada integrante ficou responsável por **duas entidades**, implementadas de ponta a ponta:
entidade JPA, repositório (com JPQL `LIKE`), DTOs, mapper, serviço, controller REST e a
tela de lista + formulário no frontend. A autoria de cada parte aparece no histórico Git.

| Integrante | Entidades | Também implementou |
|---|---|---|
| **Rafael Mascarenhas Borges** | `Usuario`, `Dispositivo` | Autenticação JWT (`/login`, `/register`, `AuthService`, `LoginScreen`), consumo das leituras MQTT (`LeituraSensorService`, entidade de apoio `Medicao`, `MedicoesScreen`), firmware do ESP32, infraestrutura Docker, testes unitários e relatório JaCoCo |
| **Guilherme Souza Alves** | `Bloco`, `Vaga` | Dashboard de ocupação (`DashboardService`, `DashboardScreen`) |

Arquivos de cada entidade:

| Entidade | Backend (`backend/src/main/kotlin/br/com/smartparking/api/`) | Frontend (`frontend/composeApp/src/commonMain/kotlin/br/com/smartparking/app/`) |
|---|---|---|
| `Usuario` (Rafael) | `domain/Usuario.kt`, `repository/UsuarioRepository.kt`, `web/dto/UsuarioDtos.kt`, `mapper/UsuarioMapper.kt`, `service/UsuarioService.kt`, `web/UsuarioController.kt` | `model/DispositivoUsuarioModels.kt`, `ui/UsuariosScreen.kt` |
| `Dispositivo` (Rafael) | `domain/Dispositivo.kt`, `repository/DispositivoRepository.kt`, `web/dto/DispositivoDtos.kt`, `mapper/DispositivoMapper.kt`, `service/DispositivoService.kt`, `web/DispositivoController.kt` | `model/DispositivoUsuarioModels.kt`, `ui/DispositivosScreen.kt` |
| `Bloco` (Guilherme) | `domain/Bloco.kt`, `repository/BlocoRepository.kt`, `web/dto/BlocoDtos.kt`, `mapper/BlocoMapper.kt`, `service/BlocoService.kt`, `web/BlocoController.kt` | `model/BlocoVagaModels.kt`, `ui/BlocosScreen.kt` |
| `Vaga` (Guilherme) | `domain/Vaga.kt`, `repository/VagaRepository.kt`, `web/dto/VagaDtos.kt`, `mapper/VagaMapper.kt`, `service/VagaService.kt`, `web/VagaController.kt` | `model/BlocoVagaModels.kt`, `ui/VagasScreen.kt` |

---

## O que a aplicação faz

Em estacionamentos de shoppings, faculdades e empresas, o motorista perde tempo
circulando atrás de uma vaga livre, e a administração não sabe em tempo real quantas
vagas estão ocupadas, quais setores lotam primeiro ou se algum sensor parou de responder.

O Smart Parking resolve isso com um sensor ultrassônico (HC-SR04) ligado a um ESP32 em
cada vaga. O ESP32 mede a distância até o veículo e publica o estado da vaga
(livre/ocupada) via MQTT. O backend consome essas mensagens, atualiza a vaga e guarda o
histórico de medições. Os aplicativos Mobile, Web e Desktop, feitos com um único código em
Kotlin Multiplatform, mostram o mapa de vagas por bloco e o dashboard de ocupação, e
permitem administrar blocos, vagas, dispositivos e usuários.

Melhorias que a solução traz:

- ocupação visível em tempo real, por bloco e por tipo de vaga (normal, PCD, idoso, moto);
- detecção de sensores offline pela data da última comunicação;
- controle de acesso por perfil (ADMIN administra, USER apenas consulta);
- histórico de medições para analisar o uso do estacionamento.

```text
Veículo → HC-SR04 → ESP32 → MQTT → Broker → Spring Boot → PostgreSQL → API REST → Mobile / Web / Desktop
```

---

## Tecnologias utilizadas

| Camada | Tecnologias |
|---|---|
| Backend | Kotlin 2.2, Spring Boot 3.5 (Spring Web, Spring Data JPA, Validation, Spring Security), JWT (jjwt 0.12), Flyway, springdoc-openapi (Swagger), Eclipse Paho (cliente MQTT) |
| Banco de dados | PostgreSQL 16 (H2 em memória nos testes) |
| Frontend | Kotlin Multiplatform + Compose Multiplatform (Android, Desktop/JVM e Web/Wasm), Ktor Client, kotlinx.serialization |
| IoT | ESP32 DevKit V1 em C++ (Arduino IDE), sensor HC-SR04, bibliotecas PubSubClient e ArduinoJson, broker MQTT (Mosquitto ou HiveMQ público) |
| Testes | JUnit 5, Spring Boot Test, Spring Security Test, JaCoCo (cobertura) |
| Infra | Docker Compose, Gradle (wrapper incluído) |

---

## Camadas da arquitetura

### Backend — `backend/src/main/kotlin/br/com/smartparking/api/`

| Camada | Pasta | Conteúdo |
|---|---|---|
| Entidades (modelo JPA) | `domain/` | `Bloco`, `Vaga`, `Dispositivo`, `Usuario`, `Medicao` e enums |
| Repositórios | `repository/` | interfaces `JpaRepository` com consultas JPQL `LIKE` (`buscarPorNome`, `buscarPorObservacao`, `buscarPorNomeDoDispositivo`) |
| DTOs | `web/dto/` | `XxxRequest` (entrada, com Bean Validation) e `XxxResponse` (saída) |
| Mappers | `mapper/` | `BlocoMapper`, `VagaMapper`, `DispositivoMapper`, `UsuarioMapper` (DTO ↔ entidade) |
| Serviços | `service/` | regras de negócio e CRUD (criar, listar, buscar por id, atualizar, remover), dashboard e monitor de sensores offline |
| Controllers REST | `web/` | `BlocoController`, `VagaController`, `DispositivoController`, `UsuarioController`, `AuthController`, `DashboardController` |
| Segurança | `security/` | `JwtUtil` (gera e valida o token), `JwtAuthenticationFilter`, `SecurityConfig` (PasswordEncoder, SecurityFilterChain, regras de autorização) |
| Integração IoT | `mqtt/` | assinante MQTT (`MqttSubscriber`) e processamento das leituras (`LeituraSensorService`) |
| Configuração | `config/` | seed de usuários (`DataSeeder`), OpenAPI, agendamento |
| Erros | `common/` + `web/GlobalExceptionHandler.kt` | corpo padrão de erro |
| Migrations | `backend/src/main/resources/db/migration/` | scripts Flyway (schema e dados iniciais) |

### Frontend — `frontend/composeApp/src/`

| Camada | Pasta | Conteúdo |
|---|---|---|
| Modelos (entidades) | `commonMain/kotlin/br/com/smartparking/app/model/` | `BlocoVagaModels.kt`, `DispositivoUsuarioModels.kt` (entidades e DTOs) |
| Dados / API | `commonMain/kotlin/br/com/smartparking/app/data/` | `SmartParkingApi` (cliente REST com Ktor), `AppStore` (estado da aplicação) |
| Telas (UI) | `commonMain/kotlin/br/com/smartparking/app/ui/` | login, dashboard e telas de lista + formulário de cada entidade (botões **Gravar** e **Limpar Campos**) |
| Plataformas | `androidMain/`, `desktopMain/`, `wasmJsMain/` | ponto de entrada e endereço padrão da API de cada alvo |

### IoT — `iot/arduino-ide/esp32-vaga/`

| Arquivo | Conteúdo |
|---|---|
| `esp32-vaga.ino` | leitura do HC-SR04, conexão Wi-Fi e MQTT, envio da leitura em JSON e LED de status |
| `config.h` | o que muda de uma instalação para outra: Wi-Fi, broker, tópico, pinos e limite de distância |

---

## Atendimento à avaliação (AV1)

| Item | Onde |
|---|---|
| 1a — 2 entidades por integrante, ≥ 5 campos, ≥ 3 tipos, `@Column(length)` | `domain/` — ex.: `Bloco` (String, Int, Boolean), `Vaga` (Int, Double, String), `Dispositivo` (String, LocalDate, LocalDateTime), `Usuario` (String, Boolean, LocalDateTime) |
| 1b — JPQL com `LIKE` em cada repositório | `repository/BlocoRepository.kt`, `VagaRepository.kt`, `DispositivoRepository.kt`, `UsuarioRepository.kt`, `MedicaoRepository.kt`; rotas `GET /api/<recurso>/buscar` |
| 1c — Serviços com CRUD | `service/` |
| 1d — Controllers GET (todos / por id), POST, PUT, DELETE | `web/` |
| 1e — `/login` e `/register` com JWT | `web/AuthController.kt` → `POST /api/auth/login`, `POST /api/auth/register` |
| 1f — Utilitário JWT + Spring Security | `security/JwtUtil.kt`, `security/JwtAuthenticationFilter.kt`, `security/SecurityConfig.kt` |
| 1g — DTO de request e response + mapper | `web/dto/`, `mapper/` |
| 1h — ≥ 2 regras de Bean Validation por DTO de request | `web/dto/` (`@NotBlank`, `@Size`, `@Email`, `@Min`, `@PositiveOrZero`, `@DecimalMin`, `@PastOrPresent`, `@Pattern`...) |
| 2a — Entidades no frontend (≥ 5 propriedades, ≥ 2 tipos) | `frontend/.../model/BlocoVagaModels.kt`, `DispositivoUsuarioModels.kt` |
| 2b — Formulário por entidade com **Gravar** e **Limpar Campos** | `frontend/.../ui/BlocosScreen.kt`, `VagasScreen.kt`, `DispositivosScreen.kt`, `UsuariosScreen.kt` (componente `DialogoFormulario` em `Componentes.kt`) |

---

## Estrutura do repositório

```text
PI-6SM-PUB/
├── backend/                   API REST em Spring Boot + Kotlin (CRUDs, JWT, consumidor MQTT)
├── frontend/                  Kotlin Multiplatform: um código-fonte para Mobile, Web e Desktop
├── iot/arduino-ide/esp32-vaga/  Firmware do ESP32 com o sensor HC-SR04 (Arduino IDE)
├── infra/mosquitto/           Configuração do broker MQTT
├── scripts/                   Simulador de sensor, ponte HTTP→MQTT e subida do app Mobile
├── documentation/             Collections do Postman
├── docker-compose.yml         PostgreSQL + Mosquitto (+ API e frontend Web com --profile app)
├── .env.example               Portas e variáveis do docker compose
└── ROTEIRO-TESTES.md          Roteiro dos testes
```

---

## Instalação, execução e acesso

### Pré-requisitos

| Ferramenta | Versão | Para quê |
|---|---|---|
| Docker Desktop | atual | PostgreSQL, Mosquitto e, na opção A, também a API e o frontend Web |
| JDK | 21 | Backend fora do Docker e frontends Desktop/Mobile |
| Android Studio / SDK | API 35+ | Aplicativo Mobile (o AVD usado no projeto é API 36) |
| Arduino IDE | 2.x | Gravar o firmware no ESP32 |

O Gradle não precisa ser instalado: cada projeto traz o seu wrapper (`gradlew`).

```bash
git clone https://github.com/RafaelBorges22/PI-6SM-PUB.git
cd PI-6SM-PUB
```

### Portas usadas

| Porta | Serviço | Onde muda |
|---|---|---|
| **8085** | API REST do backend | `API_PORT` no `.env` (Docker) ou `SERVER_PORT` (fora do Docker) |
| 8080 | Frontend Web (Docker) | `WEB_PORT` no `.env` |
| 5432 | PostgreSQL | `POSTGRES_PORT` no `.env` |
| 1883 | Mosquitto (MQTT) | `MQTT_PORT` no `.env` |
| 5554 / 5555 | Console e adb do emulador Android | fixas, do emulador |

O `.env` é opcional: sem ele valem os padrões acima. Para mudar algo, copie o modelo
(`copy .env.example .env` no Windows, `cp .env.example .env` no Linux/macOS) e edite.

### Opção A — Tudo no Docker (mais rápida)

```bash
docker compose --profile app up -d --build
```

Sobe PostgreSQL, Mosquitto, a API e o frontend Web. A primeira execução compila o
projeto dentro dos containers e leva de 10 a 15 minutos; as próximas, segundos.

| Serviço | Endereço |
|---|---|
| Frontend Web | <http://localhost:8080> |
| API REST | <http://localhost:8085> |
| Swagger (documentação interativa) | <http://localhost:8085/swagger-ui.html> |

Para parar: `docker compose --profile app down` (mantém os dados) ou
`docker compose --profile app down -v` (apaga o banco e volta ao estado inicial).

### Opção B — Backend e frontends pelo Gradle

**1. Infraestrutura**

```bash
docker compose up -d
```

Sem `--profile app` sobem só o PostgreSQL (`localhost:5432`, banco/usuário/senha
`smartparking`) e o Mosquitto (`localhost:1883`).

**2. Backend**

```bash
cd backend
./gradlew bootRun          # Windows: .\gradlew.bat bootRun
```

A API sobe em <http://localhost:8085>. Na primeira execução o Flyway cria o schema e
insere 3 blocos, 12 vagas e 4 dispositivos.

Se a porta 5432 já estiver ocupada por um PostgreSQL local, suba o banco na 5433 e
aponte o backend para ela (use `127.0.0.1`, não `localhost`; veja
[Solução de problemas](#solução-de-problemas)):

```bash
POSTGRES_PORT=5433 docker compose up -d
DB_URL=jdbc:postgresql://127.0.0.1:5433/smartparking ./gradlew bootRun
```

**3. Frontends** — todos partem do mesmo código em `frontend/composeApp/src/commonMain`:

```bash
cd frontend
./gradlew :composeApp:run                          # Desktop
./gradlew :composeApp:wasmJsBrowserDevelopmentRun  # Web (abre no navegador)
./gradlew :composeApp:assembleDebug                # Mobile: gera o APK em composeApp/build/outputs/apk/debug
./gradlew :composeApp:installDebug                 # Mobile: instala no emulador já aberto
```

### Mobile no emulador, em um comando (Windows)

O script `scripts/subir-mobile.ps1` faz a sequência inteira: acha o Android SDK, escolhe
o AVD, avisa se a API não está no ar, sobe o emulador, espera o Android iniciar, compila,
instala o APK e abre o app. A API precisa estar no ar antes (opção A ou B).

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\subir-mobile.ps1
```

| Parâmetro | Para quê |
|---|---|
| `-Avd SmartParking_API36` | Escolhe o emulador. Sem ele, usa o primeiro da lista (`emulator -list-avds`). |
| `-PortaBackend 8080` | Porta que o script checa antes de instalar. Padrão: 8085. |
| `-PularBackendCheck` | Instala sem reclamar que a API está fora do ar. |
| `-ReaproveitarSnapshot` | Sobe pelo snapshot (quick boot), ~30 s mais rápido. |
| `-TimeoutBootSegundos 300` | Aumenta a espera do boot em máquina lenta. |

O SDK precisa ter os pacotes **platform-tools** (`adb`) e **emulator** e pelo menos um AVD
criado em *Tools > Device Manager*. O script procura o SDK em `ANDROID_HOME`, depois em
`ANDROID_SDK_ROOT` e por último em `%LOCALAPPDATA%\Android\Sdk`. É seguro reexecutar: um
emulador saudável é reaproveitado, e um travado em `offline` é derrubado e sobe de novo.

Para abrir o emulador à mão (no PowerShell, não no `cmd`):

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\emulator\emulator.exe" -avd SmartParking_API36
```

Confira com `adb devices`: precisa aparecer `emulator-5554  device`. Se vier `offline`, o
Android ainda está iniciando.

### Acesso

Usuários criados na primeira execução pelo `DataSeeder`:

| Email | Senha | Perfil |
|---|---|---|
| `admin@smartparking.com` | `123456` | ADMIN (administra tudo) |
| `user@smartparking.com` | `123456` | USER (apenas consulta) |

> Essas senhas são de laboratório. Troque-as antes de qualquer uso real.

A tela de login tem o campo **Endereço da API**, que já vem preenchido para cada plataforma:

| Onde o app roda | Endereço da API |
|---|---|
| Desktop e Web | `http://localhost:8085` |
| Emulador Android | `http://10.0.2.2:8085` (o host visto de dentro do emulador) |
| Celular físico na mesma rede | `http://SEU-IP:8085` (veja com `ipconfig`; libere a porta 8085 no firewall) |

O endereço vai **sem** `/api` no final: o cliente já monta os caminhos, e com `/api` a
chamada vira `/api/api/...` e responde 404. Logo após o boot do emulador, o primeiro login
pode dar `Socket timeout` enquanto a rede do Android sobe; espere alguns segundos e tente
de novo.

### ESP32 (kit físico)

1. Na Arduino IDE, instale a placa **esp32 by Espressif Systems** e as bibliotecas
   **PubSubClient** e **ArduinoJson** (7.x).
2. Abra `iot/arduino-ide/esp32-vaga/esp32-vaga.ino` (o `config.h` precisa estar na mesma pasta).
3. Edite `config.h`: Wi-Fi 2,4 GHz (`WIFI_SSID`, `WIFI_PASSWORD`), broker (`MQTT_BROKER`) e
   `DEVICE_ID`/`VAGA_ID`/`MQTT_TOPIC` iguais ao dispositivo cadastrado na API.
4. Monte o circuito: `TRIG` no GPIO 5, `ECHO` no GPIO 18 **pelo divisor de tensão 1 kΩ/2 kΩ**
   (o ECHO sai em 5 V e o GPIO aceita 3,3 V), LED com resistor de 100 Ω no GPIO 19,
   `VCC` do sensor em 5 V (VIN) e `GND` no comum.
5. Escolha a placa **ESP32 Dev Module** e a porta COM do kit em *Ferramentas*, grave e abra
   o Monitor Serial (115200).

Distância até o limite (`LIMITE_OCUPADA_CM`) → vaga **OCUPADA** (LED apagado); acima dele
→ **LIVRE** (LED aceso).

**Esquema no Wokwi:** [ESP32 - Smart Parking (Versão Física)](https://wokwi.com/projects/482321454821377025)
mostra a mesma montagem (ESP32 + HC-SR04 + divisor de tensão + LED) e também permite
simular o firmware sem a placa. Fotos do dispositivo montado na protoboard:
[`iot/referencia IOT/`](<iot/referencia IOT/>).

Rede do ESP32:

- O ESP32 é outro dispositivo na rede e não enxerga o `localhost` do PC. Com o Mosquitto
  local, use em `MQTT_BROKER` o IPv4 do PC (`ipconfig`), deixe PC e ESP32 na mesma rede
  2,4 GHz e libere a porta 1883 no firewall (PowerShell como administrador):
  `New-NetFirewallRule -DisplayName "Mosquitto MQTT 1883" -Direction Inbound -Protocol TCP -LocalPort 1883 -Action Allow`.
- Sem permissão para o firewall, use o broker público `broker.hivemq.com`: no `.env`,
  `MQTT_BROKER=tcp://broker.hivemq.com:1883`, `MQTT_TOPICO=spk-SEUPREFIXO/vaga/+` e
  `MQTT_CLIENT_ID=spk-SEUPREFIXO-backend`; no `config.h`, `MQTT_BROKER "broker.hivemq.com"` e
  `MQTT_TOPIC "spk-SEUPREFIXO/vaga/01"`. ESP32 e API passam a fazer só conexões de saída.
- O tópico do ESP32 precisa casar com o `MQTT_TOPICO` assinado pela API.

### Sem a placa em mãos

O simulador publica no Mosquitto local o mesmo payload que o ESP32 publicaria:

```bash
./scripts/simular-sensor.sh              # alterna LIVRE/OCUPADA na vaga 01 a cada 5 s
./scripts/simular-sensor.sh ocupada      # uma única leitura OCUPADA
```

No Windows: `.\scripts\simular-sensor.ps1`.

---

## Decisões de implementação

**O vínculo vaga ↔ dispositivo tem uma única coluna.** A especificação (seção 21) lista
`vagas.dispositivo_id` e `dispositivos.vaga_id`. Manter as duas colunas permitiria que elas
se contradissessem. A implementação mantém apenas `vagas.dispositivo_id` (com `UNIQUE`), e a
API continua aceitando e devolvendo `vagaId` no dispositivo — o backend sincroniza o outro
lado. Nenhum contrato da especificação mudou.

**Vaga em MANUTENÇÃO não é sobrescrita pelo sensor.** `MANUTENCAO` é um estado
administrativo; se o sensor pudesse alterá-lo, bastaria um carro estacionar para a vaga
voltar a ser considerada utilizável. A medição continua sendo registrada no histórico.

**Os usuários iniciais são criados em código, não em migration.** O hash BCrypt precisa vir
do mesmo `PasswordEncoder` usado no login, então o `DataSeeder` cria o ADMIN e o USER na
primeira execução, apenas se a tabela estiver vazia.

**O backend sobe mesmo sem o broker.** Se o Mosquitto estiver fora do ar, a falha é
registrada em log e a API REST continua atendendo; o cliente Paho reconecta sozinho e
reassina o tópico.

**`dispositivos.ultima_comunicacao` é um campo a mais.** Não estava na especificação, mas
é o que permite o monitoramento de dispositivos offline citado na seção 44.

---

## Testes

```bash
cd backend && ./gradlew test          # Windows: .\gradlew.bat test
```

76 casos de teste (`@Test`) entre testes de integração e de unidade: os 4 CRUDs, `/login` e
`/register`, as buscas `LIKE`, autenticação e autorização JWT, o consumo das mensagens MQTT e o
monitor de sensores offline. Rodam sobre H2 em memória e não precisam de Docker. Ao final, o
JaCoCo gera o relatório de cobertura em `backend/build/reports/jacoco/test/html/index.html`.

As collections do Postman usadas nos testes da API estão em `documentation/`, e o roteiro
dos testes está em [`ROTEIRO-TESTES.md`](ROTEIRO-TESTES.md).

---

## Solução de problemas

**`ERROR: JAVA_HOME is set to an invalid directory`**

O `JAVA_HOME` precisa apontar para a *pasta* do JDK, não para o `java.exe`. No PowerShell:

```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-21"   # vale só para a janela atual
setx JAVA_HOME "C:\Program Files\Java\jdk-21"     # permanente (reabra o terminal)
```

**`Bind for 0.0.0.0:5432 failed: port is already allocated`**

Já existe um PostgreSQL usando a porta. Suba na 5433 e aponte o backend para ela:

```powershell
$env:POSTGRES_PORT = "5433"
docker compose up -d
$env:DB_URL = "jdbc:postgresql://127.0.0.1:5433/smartparking"
```

**Frontend não conecta na API**

Confira o endereço na tela de login — na esmagadora maioria das vezes é a **porta**: o
campo e o backend precisam bater na **8085**. Desktop e Web usam
`http://localhost:8085`; o emulador Android precisa de `http://10.0.2.2:8085`; celular
físico precisa do IP da máquina (`ipconfig`), da porta liberada no firewall e do backend
acessível na mesma rede. E o endereço vai **sem** `/api` no final.

**`.ps1 não pode ser carregado porque a execução de scripts foi desabilitada`**

Política padrão do Windows (`Restricted`). Rode o script pelo executável:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\subir-mobile.ps1
```

Ou libere de uma vez para o seu usuário: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

**Emulador fica em `device offline` e o app nunca instala**

Sintoma: a janela do emulador abre, mas o terminal repete sem parar
`adb command '... getprop sys.boot_completed' failed: 'adb.exe: device offline'`.

O emulador (a VM) subiu, mas o Android dentro dele não — o `adbd` do sistema convidado
nunca responde. A causa quase sempre é o snapshot de quick boot (`default_boot`)
corrompido, salvo de um emulador que foi fechado à força.

O script já trata isso: ele sobe em boot frio por padrão e derruba emulador travado antes
de tentar de novo. Se mesmo assim acontecer, apague o snapshot com o emulador **fechado**:

```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.android\avd\SEU_AVD.avd\snapshots"
```

Reiniciar o adb (`adb kill-server`) **não** resolve este caso: o problema está no
convidado, não no adb. Para conferir o estado real: `adb devices` deve mostrar `device`,
não `offline`.

**Backend trava ao conectar no PostgreSQL (Windows + Docker Desktop)**

Use `127.0.0.1` em vez de `localhost` na `DB_URL`. No Windows, `localhost` resolve `::1`
primeiro e cai no `wslrelay` do Docker Desktop, que trava o handshake. É por isso que o
`application.yml` já vem com `jdbc:postgresql://127.0.0.1:5432/smartparking`.

**`Connection refused` no broker ao subir o backend**

O Mosquitto não está no ar. A API sobe assim mesmo (só o consumo MQTT fica inativo);
rode `docker compose up -d` e reinicie o backend.

---

## Documentação adicional

- Swagger da API (com a aplicação no ar): <http://localhost:8085/swagger-ui.html>
- [`ROTEIRO-TESTES.md`](ROTEIRO-TESTES.md): roteiro dos testes
- [`Smart_Parking_PI.md`](Smart_Parking_PI.md): especificação do projeto
