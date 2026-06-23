# Harpia 🦅

Software de **código aberto** para controle de um **drone de vigilância autônomo**, capaz de
realizar varreduras de uma área por conta própria e detectar invasores (pessoas ou animais),
notificando o operador.

> ⚠️ **Status:** projeto em fase inicial / pesquisa. O foco atual é a **engenharia reversa
> do protocolo de comunicação** do drone. A aplicação .NET ainda está em esqueleto
> (ver [Estado atual](#estado-atual)).

---

## 🎯 Objetivos

- **Voo autônomo** com varredura de uma região definida.
- **Detecção** de pessoas e animais na área vigiada.
- **Notificação** ao controlador e **transmissão** da detecção.
- **Desvio de obstáculos** durante o voo.

> Em aberto: definir se a IA de detecção roda no **hardware do drone** ou no **controlador**.

## 🛩️ Hardware

- Drone **L600 ProMax**.
- Controle originalmente feito por aplicativo Android (usado como referência para o sniffing).

---

## 📡 Protocolo de comunicação

Portas e funções identificadas até agora a partir das capturas em [`sniffing/`](sniffing/).
São resultados **preliminares** da engenharia reversa e podem mudar.

| Porta  | Protocolo | Função                                                    |
| ------ | --------- | --------------------------------------------------------- |
| 8060   | TCP       | Handshake inicial e controle de parâmetros                |
| 7060   | TCP       | Stream de vídeo + telemetria injetada                     |
| 50000  | UDP       | Comandos de voo em tempo real (Roll, Pitch, Yaw, Throttle)|
| 40000  | UDP       | Telemetria                                                |
| 554    | RTSP      | Preview de vídeo                                          |

> Nas capturas, o drone responde no IP `192.168.0.1` e o controlador em `10.215.173.1`.

---

## 📂 Estrutura do repositório

```
Harpia/
├── Harpia/                 # Solução .NET (C#) — software de controle
│   ├── Harpia.sln
│   ├── workspace.code-workspace
│   └── Harpia/
│       ├── Program.cs          # Ponto de entrada (a implementar)
│       └── DroneController.cs  # Lógica de controle do drone (a implementar)
├── sniffing/               # Engenharia reversa do protocolo do drone
│   ├── *.pcap                  # Capturas Wireshark/PCAPdroid
│   ├── *.txt                   # Dumps hexadecimais dos pacotes
│   └── *.csv                   # Dados exportados (ex.: bussola.csv)
├── docs/                   # Documentação (a preencher)
├── scripts/                # Scripts auxiliares (a preencher)
└── planejamento.txt        # Notas de planejamento
```

### Dados de sniffing

| Arquivo                          | Conteúdo                                            |
| -------------------------------- | --------------------------------------------------- |
| `calibrateComand.pcap` / `.txt`  | Captura do comando de calibração                    |
| `comandosMovimentação.pcap`      | Captura de comandos de movimento                    |
| `movimentos.txt` / `foward5s.txt`| Dumps hex de sequências de movimento                |
| `bussola.csv`                    | Leituras da bússola                                 |
| `PCAPdroid_08_abr._09_14_20.csv` | Exportação de captura via PCAPdroid                 |

---

## 🚀 Como executar

Pré-requisitos: **[.NET SDK 10](https://dotnet.microsoft.com/download)** (testado com `10.0.300`).

```bash
cd Harpia
dotnet build
dotnet run --project Harpia
```

> **Nota:** a solução referencia `Harpia/Harpia.csproj`, que ainda **não foi criado**.
> Antes do primeiro build é preciso gerar o projeto, por exemplo:
> ```bash
> cd Harpia/Harpia
> dotnet new console
> ```

---

## 🗺️ Roadmap

- [ ] Mapear por completo o protocolo de comunicação do drone (sniffing).
- [ ] Criar o projeto .NET (`Harpia.csproj`) e o ponto de entrada.
- [ ] Implementar o `DroneController` (handshake, comandos de voo, telemetria).
- [ ] Receber/decodificar o stream de vídeo.
- [ ] Voo autônomo com varredura de área.
- [ ] Detecção de pessoas/animais (IA) + notificação.
- [ ] Desvio de obstáculos.

---

## ⚖️ Uso responsável

Este repositório é destinado a **pesquisa e interoperabilidade com hardware próprio**.
A análise do protocolo foi feita sobre um drone do próprio autor. Utilize respeitando a
legislação local de aviação/drones e de radiofrequência, e não o empregue contra
equipamentos de terceiros sem autorização.
