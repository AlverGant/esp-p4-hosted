# esp-p4-hosted

Exemplo mínimo de **Wi-Fi station** para o **ESP32-P4** usando um **ESP32-C6**
como co-processador de rádio via **ESP-Hosted**.

O ESP32-P4 não tem rádio próprio. O C6 roda o firmware *slave* (co-processador)
do ESP-Hosted e fornece Wi-Fi por um link **SDIO**. No lado do P4, os componentes
`esp_wifi_remote` + `esp_hosted` interceptam a API `esp_wifi_*` e encaminham
cada chamada para o C6 — por isso `main/app_main.c` é **idêntico** ao código que
você escreveria para um chip com rádio nativo. Toda a "mágica" está nos
componentes e no `sdkconfig`.

```
┌──────────────┐   esp_wifi_*        ┌──────────────┐
│   ESP32-P4   │  (host, sem rádio)  │   ESP32-C6    │
│ esp_wifi_    │ ─── SDIO 4-bit ───▶ │ ESP-Hosted    │ ))) Wi-Fi
│ remote +     │ ◀────────────────── │ slave fw      │
│ esp_hosted   │                     └──────────────┘
└──────────────┘
```

## Arquitetura

| Papel | Chip | Software |
|-------|------|----------|
| Host | ESP32-P4 | este firmware (`esp_wifi_remote` + `esp_hosted`) |
| Slave | ESP32-C6 | firmware ESP-Hosted-MCU (co-processador) |
| Transporte | — | SDIO 4-bit @ 40 MHz (padrão) |

## Pré-requisitos

- ESP-IDF **>= 5.4** (testado contra v5.5.x). `idf.py` no PATH.
- C6 gravado com o firmware slave do ESP-Hosted-MCU. Nas placas oficiais
  (ESP32-P4-Function-EV-Board) já vem pré-gravado; em hardware próprio grave
  via [esp-hosted-mcu](https://github.com/espressif/esp-hosted-mcu).

## Configuração

1. Credenciais de Wi-Fi:
   ```bash
   idf.py menuconfig
   # esp-p4-hosted example configuration -> WiFi SSID / WiFi Password
   ```

2. **Pinos SDIO (importante).** Os pinos em `sdkconfig.defaults` vieram da placa
   do esp32-doorbell e **provavelmente não batem com a sua**. Ajuste em:
   ```
   Component config -> ESP-Hosted -> SDIO Configuration
   ```
   Para a ESP32-P4-Function-EV-Board, selecione o preset da placa em
   `ESP-Hosted -> Premade development kit` (em vez dos pinos manuais).

## Build e flash (lado P4)

```bash
idf.py set-target esp32p4
idf.py build
idf.py -p /dev/ttyACM0 flash monitor
```

Saída esperada:

```
I (...) p4-hosted: ESP32-P4 host starting, Wi-Fi served by ESP32-C6 slave
I (...) p4-hosted: connecting to SSID "..." via C6 (ESP-Hosted)...
I (...) p4-hosted: got IP: 192.168.x.y
I (...) p4-hosted: connected.
```

## Estrutura

```
esp-p4-hosted/
├── CMakeLists.txt
├── sdkconfig.defaults        # alvo P4, esp_wifi_remote, esp_hosted, pinos SDIO
├── main/
│   ├── CMakeLists.txt
│   ├── idf_component.yml      # puxa esp_wifi_remote + esp_hosted (só no P4)
│   ├── Kconfig.projbuild      # SSID / senha / retries
│   └── app_main.c            # conexão STA padrão (esp_wifi_*)
└── README.md
```

## Troubleshooting

- **`esp_wifi_init()` falha / timeout no boot** → quase sempre o link P4↔C6:
  confira os pinos SDIO e se o C6 está com o firmware slave correto.
- **Conecta e cai** → confira `WIFI_AUTH_WPA2_PSK` em `app_main.c` (redes abertas
  ou WPA3 precisam de ajuste) e a intensidade do sinal.
- **Atualizar firmware do C6 sem desconectar** → use OTA do slave a partir do
  host (ver "Host Performs Slave OTA Example" no repo esp-hosted-mcu).

## Referências

- [espressif/esp-hosted-mcu](https://github.com/espressif/esp-hosted-mcu)
- [esp_wifi_remote (component registry)](https://components.espressif.com/components/espressif/esp_wifi_remote)
- [docs ESP32-P4-Function-EV-Board](https://github.com/espressif/esp-hosted-mcu/blob/main/docs/esp32_p4_function_ev_board.md)
