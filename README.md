# Agrosense

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white) ![Arduino](https://img.shields.io/badge/Arduino-BME280-00979D?logo=arduino&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-pronto-2496ED?logo=docker&logoColor=white) ![OpenAI](https://img.shields.io/badge/IA-OpenAI-412991?logo=openai&logoColor=white)

## I. CABEÇALHO E IDENTIFICAÇÃO

- **Nome do sistema:** Agrosense
- **Nicho temático:** Estufa
- **Versão:** v.0.1.1
- **Membros:**
  - Nathan Teixeira Pinheiro
  - João Alberto Peres Dias
  - Rodrigo Gonçalves Martins
  - Pedro Henrique Teles Cabral
  - Felipe Franco de Alcântara

## II. ESCOPO ARQUITETURAL

**Problema físico:** Temperatura de uma estufa, monitorada junto com a umidade do ar e a pressão atmosférica, que são medidas complementares do mesmo sensor (BME280).

**Métrica de acionamento lógico:** o sistema gera alerta quando:

| Canal | Condição de alerta |
|---|---|
| Temperatura | maior ou igual a 32 °C |
| Umidade do ar | maior ou igual a 85 % |
| Sensor travado | 12 leituras idênticas seguidas (24 s) |

A pressão é apenas informativa. Não há atuador: o acionamento é um alerta no software (painel web e laudo), não um comando a dispositivo físico.

**Fluxo de dados:**

```
BME280 -> Arduino Uno --serial 9600 bps--> server.py --> analisar_ia.py (regras, tendência, risco)
                                                     \-> openai_client.py (laudo e chat)
                                                     \-> dados/historico.json (últimos 10 testes)
                                                     \-> index.html (painel)
```

1. **Aquisição:** o firmware (`arduino/ecotech_multi/ecotech_multi.ino`) lê o BME280 a cada 2 s e envia pela serial, a 9600 bps, uma linha `temp,umidade_ar,pressao`. A constante `TEMP_OFFSET` permite calibrar a temperatura.
2. **Coleta:** cada teste reúne 24 leituras (ou gera leituras simuladas no modo demonstração).
3. **Análise:** o Python calcula tendência, previsão de cruzamento do limite, sensores suspeitos, correlações e risco de 0 a 100.
4. **Laudo:** a OpenAI gera o laudo e responde perguntas no chat.
5. **Painel:** a interface web exibe os resultados e o histórico.

## III. LISTA DE MATERIAIS (BOM)

| Item | Qtd. | Observação |
|---|---|---|
| Arduino Uno | 1 | Microcontrolador |
| Sensor BME280 | 1 | I2C, endereço `0x76` ou `0x77`; mede temperatura, umidade e pressão |
| Cabo USB | 1 | Alimentação e comunicação serial com o computador |
| Computador/servidor | 1 | Python 3.10+ ou Docker |

**Ligações (BME280 -> Arduino Uno):** VIN -> 5V, GND -> GND, SDA -> A4, SCL -> A5.

**Atuadores:** não há. O projeto não possui relé, ventoinha ou outro dispositivo de saída.

**Atenção:** o BMP280 não serve, pois não mede umidade.

---

## APÊNDICE (opcional, fora do padrão): COMO EXECUTAR

Requisitos: Python 3.10+ e uma chave da OpenAI.

**Configuração:** crie um arquivo `.env` na raiz com as variáveis `OPENAI_API_KEY` (obrigatória) e `OPENAI_MODEL` (opcional). Nunca publique o valor da chave.

**Executar localmente:**

```
./run.sh
```

Abre `http://localhost:3000`. Sem Arduino conectado, use a fonte Demonstração.

**Com Docker:**

```
docker compose up --build
docker compose -f docker-compose.yml -f docker-compose.serial.yml up --build
```

O segundo comando repassa a porta serial ao container. Defina `PORTA` (padrão `/dev/ttyACM0`) se a porta for outra, por exemplo `/dev/ttyUSB0`.

**Variáveis de ambiente:** `OPENAI_API_KEY`, `OPENAI_MODEL`, `OPENAI_URL`, `PORTA`, `HOST`, `PORT`, `DADOS`.

**Armazenamento:** não há banco de dados. O histórico fica em arquivo JSON local (últimos 10 testes).

**Testes:**

```
pytest test_projeto.py
```

Os testes usam um servidor HTTP local no lugar da OpenAI, sem chamadas à internet.
