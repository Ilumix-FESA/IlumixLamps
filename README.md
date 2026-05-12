# Ilumix — Firmware ESP32

Firmware para o dispositivo físico do sistema Ilumix. Controla um LED RGB via MQTT, com suporte a sensor de luminosidade (LDR) e AutoDimmer automático.

---

## Hardware necessário

| Componente | Quantidade |
|---|---|
| ESP32 (qualquer variante com WiFi) | 1 |
| LED RGB (ânodo comum ou cátodo comum) | 1 |
| Resistores 220Ω | 1 |
| LDR (fotoresistor) | 1 |
| Protoboard e jumpers | — |

---

## Dependências

Instale as bibliotecas abaixo pela Arduino IDE (Gerenciador de Bibliotecas):

- **PubSubClient** — Nick O'Leary (MQTT client)
- **WiFi** — inclusa no pacote ESP32 para Arduino

Pacote ESP32 para Arduino IDE:
```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

---

## Configuração

Edite as constantes no topo do arquivo antes de gravar:

```cpp
const char* default_SSID       = "SUA_REDE_WIFI";
const char* default_PASSWORD   = "SUA_SENHA_WIFI";
const char* default_BROKER_MQTT = "seu-broker.compute-1.amazonaws.com";
const int   default_BROKER_PORT = 1883;
```

O `topicPrefix` é o **ID único da lâmpada** no sistema. Deve bater exatamente com o ID cadastrado no backend Ilumix:

```cpp
const char* topicPrefix = "ID_DA_LAMPADA_NO_BANCO";
```

Os tópicos MQTT são derivados automaticamente desse prefixo:

| Variável | Tópico |
|---|---|
| `TOPICO_SUBSCRIBE` | `/TEF/{id}/cmd` |
| `TOPICO_PUBLISH_1` | `/TEF/{id}/attrs` |
| `TOPICO_PUBLISH_2` | `/TEF/{id}/attrs/l` |

---

## Comandos MQTT

O dispositivo escuta no tópico `/TEF/{id}/cmd`. Cada mensagem segue o formato:

```
{id}@{comando}|{valor}
```

### Comandos disponíveis

| Comando | Valor | Exemplo |
|---|---|---|
| `on` | `on` | `abc123@on|on` |
| `off` | `off` | `abc123@off|off` |
| `setColor` | `R,G,B` (0–255) | `abc123@setColor|255,0,128` |
| `setBrightness` | `0–100` (%) | `abc123@setBrightness|75` |
| `setColorTemperature` | Kelvin (1000–10000) | `abc123@setColorTemperature|4000` |
| `autoDimmer` | `on` / `off` / `min,max` | `abc123@autoDimmer|20,80` |

> Para o AutoDimmer com limites: `abc123@autoDimmer|20,80` ativa o modo e define brilho mínimo 20% e máximo 80%.

---

## Publicações de estado (attrs)

O dispositivo publica no tópico `/TEF/{id}/attrs` para reportar seu estado ao backend:

| Payload | Significado |
|---|---|
| `s|on` | Lâmpada ligada |
| `s|off` | Lâmpada desligada |
| `c|255,0,128` | Cor atual (RGB) |
| `b|75` | Brilho atual (%) |
| `ad|on` / `ad|off` | AutoDimmer ativo/inativo |
| `mind|20` | Brilho mínimo do AutoDimmer |
| `maxd|80` | Brilho máximo do AutoDimmer |

A luminosidade ambiente é publicada a cada 5 segundos no tópico `/TEF/{id}/attrs/l` como um valor de 0 a 100.

---

## Funcionalidades

### AutoDimmer
Quando ativado, o LDR lê a luminosidade ambiente (GPIO 34) e ajusta o brilho do LED automaticamente dentro da faixa `[minDim, maxDim]`. O valor é suavizado com filtro exponencial (α = 0.5) para evitar flickering.

Se um brilho manual (`setBrightness`) for definido enquanto o AutoDimmer estiver ativo, o valor manual passa a ser o teto dinâmico do dimmer.

### Temperatura de cor (Kelvin → RGB)
O comando `setColorTemperature` converte o valor em Kelvin para RGB usando o algoritmo de aproximação de Tanner Helland. Valores típicos:

| Kelvin | Aparência |
|---|---|
| 2200 K | Vela — laranja quente |
| 2700 K | Incandescente |
| 4000 K | Neutro / branco natural |
| 5000 K | Luz do dia |
| 6500 K | Frio / azulado |

### Reconexão automática
O dispositivo verifica a conexão WiFi e MQTT a cada ciclo do `loop()`. Em caso de queda, tenta reconectar automaticamente. Ao reconectar ao broker, o backend Ilumix detecta o evento via `s|off` e restaura o último estado salvo (cor, brilho, modo) automaticamente.

---

## Fluxo de inicialização

```
setup()
  ├─ InitOutput()        → pisca o LED 5x como sinal de boot
  ├─ initSerial()        → Serial 115200 baud
  ├─ initWiFi()          → conecta ao WiFi
  ├─ initMQTT()          → configura broker e callback
  └─ publish "s|off"     → notifica o backend que o dispositivo ligou
```

---

## Integração com o backend Ilumix

Este firmware foi desenvolvido para funcionar com a API Ilumix (ASP.NET Core + MongoDB). O backend:

1. Recebe `s|off` via `MqttSyncService` ao detectar reconexão
2. Consulta o MongoDB para o último estado salvo
3. Reenvia os comandos de restauração na ordem: temperatura → brilho/dimmer → cor → ligar

Isso garante que a lâmpada sempre inicie com o estado exato em que estava antes de perder energia ou conexão.

---

## Estrutura do código

```
firmware.ino
├── Configuração WiFi/MQTT       (initWiFi, initMQTT, reconectWiFi, reconnectMQTT)
├── Callback de comandos         (mqtt_callback)
│   ├── on / off
│   ├── setColor
│   ├── setBrightness
│   ├── setColorTemperature
│   └── autoDimmer
├── Sensor IR                    (checkIRSensor)
├── Leitura do LDR               (readAndDimLED)
├── Atualização do LED           (updateSmartLED, setColor)
└── Publicação de estado         (EnviaEstadoOutputMQTT, publishDadosSensores)
```
