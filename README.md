# Estação Inteligente de Ergonomia e Postura (IoT + MQTT + ESP32)

## Integrantes

-   **Kevin Carvalho Venancio -- RM: 561459**
-   **Guilherme Moura Badia -- RM: 561568**

## 1. Visão Geral

A Estação Inteligente de Ergonomia e Postura é uma solução IoT que
monitora, em tempo real, fatores que influenciam a saúde e produtividade
no ambiente de trabalho. O sistema utiliza sensores conectados a um
ESP32, enviando dados via MQTT para um servidor Flask, que exibe tudo em
um dashboard web.

## 2. Objetivo do Projeto

O objetivo é ajudar pessoas que trabalham ou estudam por longos períodos
a manterem: - Postura correta\
- Boa iluminação\
- Conforto térmico\
- Ambiente silencioso\
- Pausas ergonômicas programadas

## 3. Componentes Utilizados

  Componente            Função
  --------------------- ----------------------------
  ESP32                 Microcontrolador principal
  DHT22                 Temperatura e umidade
  LDR                   Iluminação
  Microfone analógico   Ruído
  Sensor Ultrassônico   Detecta postura
  Botão                 Ativa "Modo Pausa"
  LEDs RGB              Alertas
  Buzzer                Alertas sonoros
  LCD I2C 16x2          Informações locais

## 4. Conexões do Circuito

  Componente          Pino ESP32
  ------------------- ------------
  DHT22               GPIO 4
  LDR                 GPIO 34
  Microfone           GPIO 33
  Botão               GPIO 27
  Ultrassônico TRIG   GPIO 32
  Ultrassônico ECHO   GPIO 35
  LED Vermelho        GPIO 17
  LED Verde           GPIO 18
  LED Azul            GPIO 5
  Buzzer              GPIO 26
  LCD SDA             GPIO 21
  LCD SCL             GPIO 22

## 5. Arquitetura do Sistema

    Sensores → ESP32 → MQTT Broker (44.223.43.74) → Flask API → Dashboard Web

## 6. Tópicos MQTT

### Publicação (ESP32 → Servidor)

-   ergonomia/temperatura\
-   ergonomia/umidade\
-   ergonomia/luminosidade\
-   ergonomia/ruido\
-   ergonomia/postura\
-   ergonomia/pausa

### Assinatura (Servidor → ESP32)

-   ergonomia/comandos

## 7. Backend Flask

Estrutura:

    backend/
     ├── app.py
     ├── templates/
     │     └── index.html
     └── static/
           └── chart.js

## 8. Dashboard Web

O dashboard exibe: - Gráficos em tempo real\
- Indicadores de iluminação, ruído e postura\
- Alertas ergonômicos

## 9. Simulação Wokwi

Adicione o link público da sua simulação aqui.

## 10. Conclusão

A solução melhora ergonomia, reduz dores, aumenta foco e cria um
ambiente de trabalho saudável usando IoT + nuvem.
