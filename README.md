# CattleVision RFID

Firmware de identificação RFID UHF e comunicação Bluetooth Low Energy (BLE) baseado em **ESP32 (ESP32-WROOM-32)**, responsável pela leitura de tags RFID por meio do módulo **R200** e pela transmissão dos identificadores em tempo real para um smartphone.

---

## Introdução

A identificação automatizada por radiofrequência (RFID UHF) aliada à comunicação sem fio permite coletar e visualizar identificadores em campo sem depender de infraestrutura de rede fixa. O projeto **CattleVision RFID** integra um leitor RFID UHF ao microcontrolador ESP32 atuando como servidor BLE, possibilitando que dispositivos móveis recebam os códigos das tags detectadas de forma imediata.

---

## Autor

- Pedro Guilherme Rosa Lutz (graduando em Engenharia de Computação pela UFSC)

## Créditos

- Código de leitura de RFID baseado no projeto [Leitor RFID R200 - Protótipo de Rastreamento Bovino Individual](https://github.com/repositorio-code/2025.2_DEC0013_LEITOR_RFID_R200).

## Descrição do Projeto

O firmware é executado no microcontrolador **ESP32-WROOM-32** e realiza a leitura periódica do módulo **R200** via interface serial **UART2** (`115200 baud`, polling a cada `200 ms`). Cada identificador RFID lido (12 bytes) é convertido para uma string ASCII de **24 caracteres hexadecimais** (ex.: `E28068940000501234567890`) e disponibilizado por meio de um servidor GATT BLE denominado **`CattleVision-RFID`**.

Principais funcionalidades implementadas:
* **Leitura RFID via UART:** comunicação direta com o módulo R200 utilizando os pinos `GPIO 16` (`RX2`) e `GPIO 17` (`TX2`).
* **Servidor BLE GATT:** disponibiliza o serviço `4fafc201-1fb5-459e-8fcc-c5c9c331914b` e a característica `beb5483e-36e1-4688-b7f5-ea07361b26a8` com suporte a leitura e notificações (`BLE2902`).
* **Debounce temporal de leitura:** transmite imediatamente quando uma tag diferente é detectada; caso a mesma tag permaneça no campo de leitura, novas notificações são enviadas somente após **3 segundos**, reiniciando o temporizador a cada envio.
* **Reconexão automática:** reinicia o *advertising* BLE automaticamente sempre que o cliente conectado se desconecta.
* **Monitoramento serial:** exibe logs de inicialização, status BLE, UIDs detectados e notificações enviadas pela porta serial principal em `115200 baud`.

O objetivo deste repositório é ser usado em conjunto com a [plataforma de cadastro de bovinos](https://github.com/Cattle-Vision/cattle-vision-frontend).

---

## Objetivos

* Integrar o leitor RFID UHF R200 ao ESP32-WROOM-32 por meio de comunicação serial UART.
* Transmitir identificadores de tags RFID em tempo real para smartphones via notificações Bluetooth Low Energy (BLE).
* Evitar redundância excessiva de transmissões de uma mesma tag próxima à antena utilizando lógica de debounce de 3 segundos.

---

## Diagrama Esquemático

Atenção: verifique os níveis lógicos (3,3 V no ESP32) e os requisitos de alimentação do módulo R200 antes de realizar as ligações. Não conecte diretamente sinais de tensão incompatíveis aos pinos do ESP32.

<img width="1038" height="681" alt="image" src="https://github.com/user-attachments/assets/15ab1e7c-555e-4c47-b3d2-0c480b25da46" />

## Diagrama de Comunicação

<img width="1188" height="651" alt="image" src="https://github.com/user-attachments/assets/52281870-05b2-430b-9de3-dcde8065f151" />

## Lista de Materiais

| Quantidade | Componente | Especificações |
| :---: | :--- | :--- |
| 1 | Microcontrolador ESP32 | Módulo ESP32-WROOM-32 |
| 1 | Leitor RFID UHF YPD-R200 | Módulo R200 (interface UART 115200 baud) |
| 1 | Antena RFID UHF YR40505| Compatível com o módulo R200 |
| — | Tags RFID UHF | Identificadores de 12 bytes (24 caracteres hexadecimais) |

## Lista de Pinagem

| Pino do ESP32 | Pino do YPD-R200 | Função |
| :---: | :---: | :--- |
| D17 | RXD | Recepção de Dados no Leitor |
| D16 | TXD | Transmissão de Dados do Leitor |
| 5V | 5V | Alimentação |
| GND | GND | Referência 0V |

## Dependências

- BLEDevice, BLEServer, BLEUtils, BLE2902: integradas ao ESP32 Arduino Core
- R200.cpp e R200.h: inclusos no repositório

## Montagem final do Circuito

<img width="800" height="600" alt="Untitled(1)" src="https://github.com/user-attachments/assets/8f3c990e-2b0e-4920-937f-b9c2a098d4e1" />
