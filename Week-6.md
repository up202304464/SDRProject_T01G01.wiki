<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Projeto SDR – Semana 6</h1>
<p>Sistema OFDM 802.11a</p>
<p>Grupo T01G01 – Comunicações Digitais</p>
</body>

## 1. Ambiente e Objetivos

- Compreender o funcionamento do módulo OFDM Equalize Symbols (bloco WiFi Frame Equalizer), o que realiza no domínio da frequência, porque é que a implementação original do artigo [1] se limitava às modulações BPSK e QPSK, e como a versão atual suporta 16-QAM e 64-QAM.
- Analisar a Secção 2.7 do artigo [1], as estruturas das tramas IEEE 802.11a (a camada física PLCP e a camada MAC), delimitação de tramas com ligação aos conceitos de Redes de Computadores, composição e finalidade dos 24 bits do campo SIGNAL e o respetivo processo de codificação.
- Validar a descodificação do campo SIGNAL de forma independente em Python (`signal_field.py` e `compara_signal.py`) e no GNU Radio (`week_06_rx.grc` com Tag Debug e a captura `.pcap`), comparando os resultados obtidos na simulação e nas gravações reais dos canais 36, 6 e 100. Foi realizada também a medição do EVM dos símbolos de dados de cada trama com a modulação descodificada do SIGNAL (`evm_por_trama.py`).

| Item                 | Descrição |
| -------------------- | --------- |
| GNU Radio            | 3.10.9.2 (`gnuradio-config-info --version`) |
| Código de Referência | gr-ieee802-11, commit ad0598e4a874f4b8e1f391a1e0323e80df2b34ff, ficheiro `lib/frame_equalizer_impl.cc` (só para consulta, não foi alterado) [2] |
| Parâmetros de base   | `samp_rate` = 20 M, `window_size` = 48, `threshold` = 560m (0,56), `min_plateau` = 2, `sync_length` = 320, `chan_est` = LS (`Equalizer.LS`) |
| Sinal utilizado      | `week01_signal.bin` (o mesmo das semanas 1, 2 e 3) e as gravações `Sample1_20MHz_Channel36`, `Sample2_20MHz_Channel6`, `Sample3_20MHz_Channel100` (complex64, 20 Msps) |

## 2. Módulo OFDM Equalize Symbols (WiFi Frame Equalizer)

### 2.1 O que faz o módulo

O bloco OFDM Equalize Symbols, WiFi Frame Equalizer na versão atual do GNU Radio Companion, é o primeiro módulo a operar no domínio da frequência, imediatamente logo após a FFT de 64 pontos [1, Secção 2.5]. Recebe vetores de 64 subportadoras complexas por símbolo OFDM e executa três operações fundamentais.

- **Equalização de canal:** Utiliza os dois símbolos de treino longos (LTS1 e LTS2) no início da trama para estimar o ganho complexo Hk em cada subportadora e compensar a atenuação e rotação de fase introduzidas pelo canal rádio [1, Secção 2.6].
- **Rastreio piloto símbolo a símbolo:** Recorre às 4 subportadoras piloto (k = ±7 e k = ±21, índices 11, 25, 39 e 53) para estimar e compensar o erro residual de frequência e o desvio de frequência de amostragem ao longo da trama [1, secção 2.5].
- **Extração das 48 portadoras de dados:** Filtragem de subportadoras úteis: remove a subportadora DC central (k = 0), as 11 subportadoras de guarda nos extremos da banda e as 4 subportadoras piloto, reduzindo o vetor de entrada de 64 subportadoras para as 48 subportadoras de dados [1, secção 2.6].

### 2.2 Porque é que a implementação do artigo estava limitada a BPSK e QPSK

No artigo [1, secção 2.6], os autores referem que o recetor suportava apenas modulações BPSK e QPSK (correspondentes a 4 esquemas de codificação). Esta restrição deve-se ao facto de, em BPSK e QPSK, toda a informação residir na fase dos símbolos, sendo pouco sensível a erros residuais na amplitude das subportadoras.

Pelo contrário, em constelações de ordem superior como 16-QAM e 64-QAM, a informação é transportada simultaneamente na fase e na amplitude. Os filtros analógicos e digitais do hardware introduzem distorções não lineares na magnitude ao longo da largura de banda de 20 MHz. Como a implementação original do artigo assumia uma resposta em amplitude teórica fixa em forma de sinc (varia consoante o fabricante do transmissor), a igualização da amplitude degradava as constelações QAM [1].

No código atual (maint-3.10) [2], o algoritmo LS (`lib/equalizer/ls.cc`) não assume nenhum modelo de amplitude, guarda a primeira LTS (linha 32), calcula Hk = (LTS1 + LTS2) / (2·Lk) em cada subportadora útil (linhas 43–44) e divide cada símbolo recebido por esse valor (linha 57), pelo que amplitude e fase são normalizadas com o canal medido na própria trama. A decisão é feita sobre a constelação configurada (`decision_maker`, linha 58), que pode ser BPSK, QPSK, 16-QAM ou 64-QAM. O suporte a estas quatro modulações está também descrito em [4] (secção 3.2, Tabela 3). Nos dados desta semana, o 16-QAM é descodificado nos canais 36 e 6 com EVM mediano de 12,2% e 10,3% (secção 6); o 64-QAM está suportado no código (linhas 348 e 354 de `frame_equalizer_impl.cc`), mas não ocorre em nenhuma das gravações.

### 2.3 Outras funções desempenhadas pelo bloco

- **Gestão da polaridade dos pilotos:** lê a stream tag inserida pelo WiFi Sync Long para identificar o início da trama e indexar a sequência pseudoaleatória de 127 valores de polaridade pn da norma IEEE 802.11 [3] em cada símbolo OFDM [1, secção 2.5].
- **Descodificação integrada do campo SIGNAL:** enquanto no artigo base existia um bloco separado (OFDM Decode Signal) [1, Figura 1], no código maint-3.10 o equalizador descodifica internamente o símbolo SIGNAL (`d_current_symbol == 2`) para configurar dinamicamente a constelação do desmodulador (`d_frame_mod`) e o número total de símbolos esperados na trama (`d_frame_symbols`), evitando processar ruído após o fim do pacote [2].

## 3. Formato de Trama 802.11a, Delimitação e Campo SIGNAL

### 3.1 Formato de Tramas IEEE 802.11a (Camadas PHY e MAC)

Uma trama IEEE 802.11a encapsula a unidade de dados da camada MAC (MPDU) dentro de uma trama da camada física (PPDU), composta por um preâmbulo de sincronização, um cabeçalho PLCP e os dados úteis [1, 3]:

| Camada          | Campo                | Duração / Tamanho   | Função |
| --------------- | -------------------- | ------------------- | ------ |
| PHY (Preâmbulo) | STS                  | 8 µs (160 amostras) | 10 repetições de 16 amostras, deteção de trama e estimação de CFO [1] |
| PHY (Preâmbulo) | LTS                  | 8 µs (160 amostras) | GI2 (32 amostras) + 2 símbolos de 64 amostras, alinhamento e estimação do canal Hk [1] |
| PHY (Header)    | SIGNAL               | 4 µs (24 amostras)  | Sempre BPSK 1/2 (6 Mb/s em 20 MHz), transporta RATE e LENGTH [1] |
| PHY / MAC       | SERVICE              | 16 bits             | Modulado à taxa definida em RATE, os primeiros 7 bits (zeros) sincronizam o descrambler [1] |
| MAC (Header)    | Cabeçalho MAC        | 10 a 30 bytes       | Frame Control (2 B), Duration/ID (2 B), Address 1 (6 B), Address 2 (6 B, ausente em ACK/CTS), Address 3 (6 B), Seq. Control (2 B) [3]. |
| MAC (Payload)   | Frame Body           | 0 a 2312 bytes      | Carga útil da camada superior [1] |
| MAC (Trailer)   | Frame Check Sequence | 4 bytes (32 bits)   | Código CRC-32 calculado sobre o cabeçalho MAC e o Frame Body para deteção de erros [1] |

### 3.2 Delimitação da Trama (ligação aos conceitos de Redes de Computadores)

Nos protocolos de ligação de dados estudados em Redes de Computadores (como HDLC, Ethernet ou PPP), a delimitação de tramas recorre tipicamente a contagem de bytes no cabeçalho, sequências especiais (flags) acompanhadas de byte stuffing ou bit stuffing, ou violações de codificação na camada física [5, secção 3.1.2].

No IEEE 802.11a, o recetor utiliza uma abordagem híbrida em duas fases:

- **Início da trama (assinatura física):** realizada pela deteção do plateau de autocorrelação da STS no WiFi Sync Short e pelos dois picos estreitos do filtro adaptado da LTS no WiFi Sync Long [1, secções 2.2 e 2.4].
- **Fim da trama (contagem de bytes):** realizada através do campo LENGTH (12 bits) do símbolo SIGNAL, que especifica o comprimento exato da PSDU em octetos. Combinando LENGTH com o número de bits de dados por símbolo OFDM (NDBPS, determinado por RATE), o recetor calcula o número total de símbolos OFDM da trama [2, 3]:

$$N_{SYM} = \left\lceil \frac{16 + 8 \times LENGTH + 6}{NDBPS} \right\rceil$$

Nesta expressão, os 16 bits iniciais correspondem ao campo SERVICE e os 6 bits finais correspondem aos bits de cauda (Tail) do codificador convolucional [2, 3].

### 3.3 Estrutura do campo SIGNAL (24 bits)

O campo SIGNAL ocupa o primeiro símbolo OFDM após a LTS (4 µs) e é sempre transmitido com a modulação mais robusta da norma (BPSK, taxa de codificação 1/2, correspondente a 6 Mb/s em canais de 20 MHz), garantindo que qualquer recetor na rede consegue descodificá-lo mesmo em condições de baixa relação sinal-ruído (SNR) [1, secção 2.7; 3].

| Bits   | Campo    | Largura | Descrição |
| ------ | -------- | ------- | --------- |
| 0 – 3  | RATE     | 4 bits  | Identifica o esquema de modulação e a taxa de codificação dos símbolos de dados seguintes (8 códigos válidos). Sem este campo, o recetor não sabe como desmodular nem desentrelaçar o payload. |
| 4      | Reserved | 1 bit   | Bit reservado para uso futuro pela norma IEEE 802.11, deve estar sempre a 0. |
| 5 – 16 | LENGTH   | 12 bits | Comprimento da trama MAC (PSDU) em bytes (1 a 4095, transmitido com o bit menos significativo primeiro). Permite determinar onde termina a trama. |
| 17     | Parity   | 1 bit   | Bit de paridade par calculado sobre os bits 0 a 16. Permite rejeitar falsos disparos de deteção provocados por ruído. |
| 18 – 23 | Tail    | 6 bits  | Seis zeros (000000) que forçam o registo de deslocamento do codificador convolucional (K = 7) a regressar ao estado 0 no final do símbolo. |

| Código RATE | Valor Decimal | Encoding | Modulação | Taxa Codificação | NDBPS (bits/símbolo) | Débito (20 MHz) |
| ----------- | ------------- | -------- | --------- | ---------------- | -------------------- | --------------- |
| 1101        | 11            | 0        | BPSK      | 1/2              | 24                   | 6 Mb/s          |
| 1111        | 15            | 1        | BPSK      | 3/4              | 36                   | 9 Mb/s          |
| 0101        | 10            | 2        | QPSK      | 1/2              | 48                   | 12 Mb/s         |
| 0111        | 14            | 3        | QPSK      | 3/4              | 72                   | 18 Mb/s         |
| 1001        | 9             | 4        | 16-QAM    | 1/2              | 96                   | 24 Mb/s         |
| 1011        | 13            | 5        | 16-QAM    | 3/4              | 144                  | 36 Mb/s         |
| 0001        | 8             | 6        | 64-QAM    | 2/3              | 192                  | 48 Mb/s         |
| 0011        | 12            | 7        | 64-QAM    | 3/4              | 216                  | 54 Mb/s         |

### 3.4 Como é codificada a informação do campo SIGNAL

- **Ausência de scrambling:** ao contrário do campo SERVICE e dos dados MAC, os 24 bits do SIGNAL não passam pelo scrambler, permitindo que o recetor os descodifique antes de conhecer o estado inicial pseudoaleatório do scrambler [1, secção 2.8; 3].
- **Codificação convolucional (R = 1/2, K = 7):** os 24 bits são codificados com os polinómios geradores g0 = 133 (octal) e g1 = 171 (octal), produzindo exatamente 48 bits codificados [3].
- **Mapeamento BPSK e IFFT:** os 48 bits entrelaçados são mapeados em símbolos BPSK (0 → −1, 1 → +1) nas 48 subportadoras de dados, inserem-se os 4 pilotos com polaridade inicial p0 = +1, aplica-se a IFFT de 64 pontos e adiciona-se o prefixo cíclico de 16 amostras [3].

## 4. Onde se descodifica o SIGNAL no código (`frame_equalizer_impl.cc`)

O estudo do ficheiro `lib/frame_equalizer_impl.cc` [2] confirma que o módulo organiza o processamento interno de cada trama segundo o índice do símbolo `d_current_symbol`: os índices 0 e 1 correspondem às sequências de treino longas (LTS1 e LTS2), o índice 2 corresponde ao campo SIGNAL e os índices superiores a 2 correspondem aos símbolos de dados da camada MAC.

| Linhas               | Bloco                      | Função |
| -------------------- | -------------------------- | ------ |
| 161–166              | `general_work` (SFO)       | Compensa o desvio de frequência de amostragem (SFO) multiplicando cada subportadora i por `exp(j·2π·d_current_symbol·80·(d_epsilon0 + d_er)·(i − 32)/64)`. |
| 180–185, 205–209     | `general_work` (`d_er`)    | Calcula a variação de fase entre pilotos consecutivos (`er`), converte-a em erro residual de frequência e atualiza `d_er` através de um filtro passa-baixo (α = 0,1) a partir de `d_current_symbol ≥ 2`. |
| 212–213              | `general_work` (equalize)  | Equaliza amplitude/fase, extrai as 48 portadoras de dados (`symbols`) e decide os bits para `out + o * 48` usando a constelação `d_frame_mod`, que é reposta a `d_bpsk` no início de cada trama (linha 143) e atualizada em `parse_signal` (linhas 312–354). |
| 216–218              | `general_work` (SIGNAL)    | Identifica o símbolo SIGNAL (`d_current_symbol == 2`) e invoca `decode_signal_field(out + o * 48)`. |
| 220–247              | `general_work` (Stream Tags) | Se `decode_signal_field` devolver `true`, cria um dicionário PMT com `frame bytes`, `encoding`, `snr`, `nominal frequency`, `frequency offset`, `beta` e `csi`, anexando-os como stream tags na saída 0 (`add_item_tag`). |
| 250–256              | `general_work` (Saída)     | Incrementa o ponteiro de saída `o++` e publica na porta PDU `symbols` apenas quando `d_current_symbol > 2`. O símbolo SIGNAL é consumido internamente e não segue para o WiFi Decode MAC. |
| 266–276              | `decode_signal_field`      | Configura `ofdm_param(BPSK_1_2)` e `frame_param(ofdm, 0)` (24 bits úteis), chama `deinterleave(rx_bits)`, descodifica com Viterbi (`d_decoder.decode`) e valida os bits em `parse_signal(decoded_bits)`. |
| 278–283, 369–373     | `deinterleave`             | Reordena os 48 bits recebidos através da tabela fixa `interleaver_pattern[48]` (π(i) = 3(i mod 16) + ⌊i/16⌋). |
| 285–306              | `parse_signal` (Extração)  | Extrai RATE e LENGTH com `r` e `d_frame_bytes`, respetivamente, calcula a paridade par dos bits 0 a 16 e rejeita a trama se `parity != decoded_bits[17]`. |
| 308–360              | `parse_signal` (switch)    | Converte os 8 códigos válidos de `r` (11, 15, 10, 14, 9, 13, 8, 12) em `d_frame_encoding` (0..7), atualiza a constelação `d_frame_mod` (`d_bpsk`, `d_qpsk`, `d_16qam`, `d_64qam`) e calcula `d_frame_symbols`. |
| 362–366              | `parse_signal` (Log)       | Imprime no log o registo `encoding: {} - length: {} - symbols: {}` e devolve `true`. |

### 4.1 Fluxo de dados

As entradas, as grandezas estimadas e os valores alterados entram no bloco através dos vetores de 64 subportadoras vindos da FFT (com o símbolo SIGNAL na posição `d_current_symbol == 2`). São extraídos e estimados o código RATE (`r`), o comprimento da PSDU (`d_frame_bytes`), o bit de paridade par, o índice `d_frame_encoding` (0 a 7) e o número total de símbolos `d_frame_symbols`. Os estados internos são alterados, `d_frame_mod` para desmodular os símbolos de dados seguintes e o fluxo de saída, ao qual são anexadas as stream tags no primeiro símbolo de dados (`o = 0`).

### 4.2 Artigo vs. Código

| Aspeto                    | Artigo base [1] | Código (`frame_equalizer_impl.cc`) [2] |
| ------------------------- | --------------- | -------------------------------------- |
| Arquitetura dos blocos    | Dois blocos distintos: OFDM Equalize Symbols e OFDM Decode Signal [1, Figura 1]. | Descodificação do SIGNAL integrada dentro do WiFi Frame Equalizer (`decode_signal_field` e `parse_signal`). |
| Estimativa de canal       | Assume resposta em amplitude teórica fixa em forma de sinc [1]. | LS (`lib/equalizer/ls.cc`): estima Hk = (LTS1 + LTS2) / (2·Lk) por subportadora, sem modelo de amplitude, e divide os símbolos por Hk. Existem ainda as opções LMS, Linear Comb e STA (não analisadas). |
| Modulações suportadas     | Limitado a BPSK e QPSK (4 MCS) por falta de compensação de amplitude [1] | Suporta as 8 combinações IEEE 802.11a (BPSK, QPSK, 16-QAM e 64-QAM) [2, 4]; nos dados desta semana observam-se BPSK, QPSK e 16-QAM. |
| Descodificador de Viterbi | Recorre à biblioteca externa IT++ [1]. | Chamada a `d_decoder.decode`, descodificador de Viterbi do repositório do módulo. |
| Validação e controlo      | Verifica RATE válido e paridade; emite tag com (encoding, length) [1]. | Valida RATE e paridade par em `parse_signal()`; anexa dicionário PMT completo de stream tags ao primeiro símbolo de dados. |

## 5. Experiências no GNU Radio (`week_06_rx.grc`) e camada MAC

### 5.1 Flowgraph `week_06_rx.grc`

Partindo do flowgraph utilizado na semana 5, desativou-se o File Sink que gravava os vetores à saída do FFT e ativou-se a cadeia de análise da camada MAC no canto inferior direito da Figura 1, a saída de mensagens do bloco WiFi Decode MAC (com Log: Enable) alimenta em paralelo o bloco WiFi Parse MAC (Debug: Enable) e o bloco Wireshark Connector (Technology: WiFi, DLTs Radiotap 127), ligado a um File Sink em modo Overwrite (`wifi_<amostra>.pcap`). Adicionalmente, o bloco Tag Debug ligado à saída do WiFi Frame Equalizer (Key Filter vazio) regista no terminal todas as stream tags geradas por trama (`encoding`, `frame bytes`, `beta`, `frequency offset`).

Cada amostra foi executada pelo terminal com redirecionamento para ficheiro de log (`python3 week_06_rx.py 2>&1 | tee ../data/run_mac_<amostra>.log`), garantindo que o ficheiro `.pcap` e o registo das tags provêm exatamente da mesma execução.

![[Figura 1 – Flowgraph week_06_rx.grc: WiFi Frame Equalizer, Tag Debug, cadeia de descodificação MAC e captura Wireshark (.pcap)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_rx_flowgraph_pt2.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_rx_flowgraph_pt2.png)

*Figura 1 – Flowgraph `week_06_rx.grc`: WiFi Frame Equalizer, Tag Debug, cadeia de descodificação MAC e captura Wireshark (.pcap), ficheiro: `week06_rx_flowgraph_pt2.png`.*

### 5.2 Constelações e execução da GUI

As Figuras 2 a 5 ilustram o estado final da GUI do `week_06_rx.py` para as quatro fontes analisadas. Na simulação (Figura 2) observa-se uma constelação BPSK limpa em I = ±1. No Canal 36 (Figura 3) predominam dois aglomerados BPSK acompanhados de pontos dispersos associados a tramas 16-QAM e QPSK. Nos Canais 100 e 6 (Figuras 4 e 5) a janela instantânea sobrepõe múltiplas modulações e tramas de diferentes potências.

![[Figura 2 – GUI do week_06_rx com week01_signal.bin (simulação): constelação BPSK](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/Wifi_sim.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/Wifi_sim.png)

*Figura 2 – GUI do `week_06_rx` com `week01_signal.bin` (simulação): constelação BPSK, ficheiro: `Wifi_sim.png`.*

![[Figura 3 – GUI do week_06_rx com Sample1_20MHz_Channel36.bin: mistura de tramas BPSK, QPSK e 16-QAM](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/Wifi_s36.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/Wifi_s36.png)

*Figura 3 – GUI do `week_06_rx` com `Sample1_20MHz_Channel36.bin`: mistura de tramas BPSK, QPSK e 16-QAM, ficheiro: `Wifi_s36.png`.*

![[Figura 4 – GUI do week_06_rx com Sample3_20MHz_Channel100.bin: sobreposição de tramas QPSK 3/4 e 16-QAM 1/2](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/Wifi_s100.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/Wifi_s100.png)

*Figura 4 – GUI do `week_06_rx` com `Sample3_20MHz_Channel100.bin`: sobreposição de tramas QPSK 3/4 e 16-QAM 1/2, ficheiro: `Wifi_s100.png`.*

![[Figura 5 – GUI do week_06_rx com Sample2_20MHz_Channel6.bin: tráfego misto](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/Wifi_s6.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/Wifi_s6.png)

*Figura 5 – GUI do `week_06_rx` com `Sample2_20MHz_Channel6.bin`: tráfego misto, ficheiro: `Wifi_s6.png`.*

### 5.3 Análise dos ficheiros .pcap e ligação à camada MAC

A inspeção dos quatro ficheiros `.pcap` gerados pelo Wireshark Connector mostra que o número de pacotes no Wireshark coincide exatamente com o número de tramas com SIGNAL válido registadas nos respetivos logs (771 na simulação, 648 no Canal 36, 411 no Canal 100 e 174 no Canal 6), o que é consistente com todas essas tramas terem passado a verificação de integridade CRC-32 (FCS) no bloco WiFi Decode MAC [1, secção 4].

Observa-se ainda uma diferença sistemática de menos 4 bytes entre o valor LENGTH descodificado no campo SIGNAL (comprimento total da PSDU) e o comprimento da trama MAC registado no `.pcap`: por exemplo, tramas CTS/ACK com LENGTH = 14 bytes surgem com 10 bytes no `.pcap`, tramas RTS com LENGTH = 20 bytes surgem com 16 bytes, e as tramas da simulação com LENGTH = 38 bytes surgem com 34 bytes. Isto ocorre porque o bloco WiFi Decode MAC verifica e remove os 4 bytes finais de FCS antes de encapsular o pacote para o Wireshark.

| Amostra (.pcap) | Total Tramas | Distribuição por Tipo de Trama MAC (e tamanho sem FCS) |
| --------------- | ------------ | ------------------------------------------------------ |
| `wifi_sim.pcap` (Simulação) | 771 | 771× Data (34 B) |
| `wifi_s36.pcap` (Canal 36, 5,18 GHz) | 648 | 179× RTS (16 B), 114× CTS (10 B), 104× BlockAck (28 B), 80× ACK (10 B), 119× Beacon (237–335 B), 21× QoS Null (26 B), 16× Null (24 B), 8× Probe Resp, 5× Probe Req, 2× Data/QoS Data |
| `wifi_s100.pcap` (Canal 100, 5,50 GHz) | 411 | 99× CTS (10 B), 66× ACK (10 B), 53× BlockAck (28 B), 144× Beacon (282–323 B), 30× VHT/HE NDP Announcement [Type1/Sub5] (19 B), 12× RTS (16 B), 4× Probe Resp, 3× QoS Null |
| `wifi_s6.pcap` (Canal 6, 2,437 GHz) | 174 | 51× CTS (10 B), 47× ACK (10 B), 34× BlockAck (28 B), 16× RTS (16 B), 15× Action (33–621 B), 11× Data (133–294 B) |

## 6. Validação com scripts de Python (`signal_field.py` e `compara_signal.py`)

### 6.1 Implementação dos scripts de Python

Para validar de forma independente o funcionamento do bloco WiFi Frame Equalizer, implementou-se o módulo `signal_field.py`, que replica em Python a cadeia física de descodificação do símbolo SIGNAL a partir dos vetores pós FFT gravados na Week 05:

- Equalização pela LTS e correção de fase pelos 4 pilotos (k = ±7, ±21) com polaridade inicial p0 = +1.
- Desmodulação BPSK por decisão (parte real > 0) e desentrelaçamento segundo a permutação `PERM[i]` = 3(i mod 16) + ⌊i/16⌋.
- Descodificação convolucional de Viterbi de decisão dura (K = 7, polinómios g0 = 133 (octal) e g1 = 171 (octal), taxa 1/2) com terminação forçada no estado 0 devido aos 6 tail bits a zero.
- Validação da paridade par (bits 0..16 vs. bit 17) e mapeamento do campo RATE (bits 0..3) na tabela de 8 esquemas válidos. O script inclui um auto-teste que verifica a resposta ao impulso da norma (1011011 e 1111001) e valida 100% de descodificação a 30 dB de SNR.

### 6.2 Comparação entre o script de Python e os logs do GNU Radio

O script `compara_signal.py` aplicou esta descodificação aos quatro ficheiros `vetores_*.bin` e cruzou os resultados (`encoding`, `length` e `symbols`) com os respetivos logs do GNU Radio (`run_*.log`), analisemos as seguintes figuras:

- **Simulação (sim – Figura 6):** Concordância total nas 771 tramas do log (encoding = 0, LENGTH = 38 bytes, 14 símbolos OFDM). A trama adicional encontrada pelo script é a última do ficheiro: o símbolo SIGNAL está completo, mas o ficheiro de vetores termina antes dos 14 símbolos de dados (o `evm_por_trama.py` reporta 771 tramas completas e 1 truncada), o que é consistente com não constar do log.
- **Canal 36 (s36 – Figura 7):** Tráfego misto composto por 357 tramas BPSK 1/2 (6 Mb/s), 17 tramas QPSK 1/2 (12 Mb/s) e 291 tramas 16-QAM 1/2 (24 Mb/s), com reservado = 0 e cauda = 0 em todas as tramas válidas. O script reproduz 627 das 648 tramas do log (96,8%). Este resultado é consistente com a dispersão observada na constelação do Canal 36 na Semana 5 ser devida à mistura de modulações e não apenas a ruído.
- **Canal 100 (s100 – Figura 8):** Dominado por tramas de ritmo mais elevado — 368 tramas 16-QAM 1/2 (24 Mb/s) e 104 tramas QPSK 3/4 (18 Mb/s) — com tamanhos concentrados em torno de 14–32 bytes (controlo) e 300–320 bytes (Beacons). O script reproduz 388 das 411 tramas do log (94,4%).
- **Canal 6 (s6 – Figura 9):** Tráfego heterogéneo em 2,4 GHz e menor qualidade de sinal (EVM médio do SIGNAL de 0,130, em potência). Aqui o script só reproduz 98 das 174 tramas do log (56,3%). As divergências nos três canais reais («só no script» / «só no log»: 38 / 21 em s36, 94 / 23 em s100 e 46 / 76 em s6) não foram totalmente explicadas. O bloco WiFi Sync Short copia uma janela fixa de amostras após cada deteção [1, secções 2.2 e 3], pelo que tramas muito próximas podem ser perdidas pelo GNU Radio, ou o script descarta tramas mais ruidosas que o GNU Radio ainda sincroniza.

![[Figura 6 – Simulação (sim): constelação do SIGNAL (772 tramas), histograma de encoding (0) e distribuição de LENGTH (38 bytes)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_signal_sim.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_signal_sim.png)

*Figura 6 – Simulação (sim): constelação do SIGNAL (772 tramas), histograma de encoding (0) e distribuição de LENGTH (38 bytes), ficheiro: `week06_signal_sim.png`.*

![[Figura 7 – Canal 36 (s36): constelação do SIGNAL (665 tramas), encodings (0, 2, 4) e distribuição de LENGTH](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_signal_s36.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_signal_s36.png)

*Figura 7 – Canal 36 (s36): constelação do SIGNAL (665 tramas), encodings (0, 2, 4) e distribuição de LENGTH, ficheiro: `week06_signal_s36.png`.*

![[Figura 8 – Canal 100 (s100): constelação do SIGNAL (482 tramas), encodings (0, 2, 3, 4) e distribuição de LENGTH](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_signal_s100.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_signal_s100.png)

*Figura 8 – Canal 100 (s100): constelação do SIGNAL (482 tramas), encodings (0, 2, 3, 4) e distribuição de LENGTH, ficheiro: `week06_signal_s100.png`.*

![[Figura 9 – Canal 6 (s6): constelação do SIGNAL (144 tramas), encodings (0, 2, 3, 4) e distribuição de LENGTH](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_signal_s6.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_signal_s6.png)

*Figura 9 – Canal 6 (s6): constelação do SIGNAL (144 tramas), encodings (0, 2, 3, 4) e distribuição de LENGTH, ficheiro: `week06_signal_s6.png`.*

### 6.3 EVM dos dados por modulação (`evm_por_trama.py`)

Para quantificar a qualidade da equalização nos símbolos de dados, e não apenas no SIGNAL, o script `evm_por_trama.py` usa, em cada trama, o encoding e o número de símbolos (nsym) descodificados do SIGNAL, eliminando o `--nsym` e o `--mod` fixos da Semana 5. Cada símbolo é equalizado pelas LTS (LS), a fase é corrigida pelos pilotos de duas formas, fase constante (como no bloco) e regressão linear em k e decide-se o ponto de constelação mais próximo. O EVM rms é calculado com constelações de potência média unitária e a tabela mostra a mediana por encoding. A decisão é dura, pelo que o EVM subestima o erro quando há muitos símbolos errados, as tramas truncadas no fim do ficheiro são ignoradas.

| Amostra | Encoding | Modulação  | Tramas | EVM const. [%] | EVM regr. [%] | EVM regr. [dB] |
| ------- | -------- | ---------- | ------ | -------------- | ------------- | -------------- |
| sim     | 0        | BPSK 1/2   | 771    | 20,8           | 21,8          | −13,2          |
| s36     | 0        | BPSK 1/2   | 357    | 13,0           | 13,6          | −17,4          |
| s36     | 2        | QPSK 1/2   | 17     | 13,4           | 14,3          | −16,9          |
| s36     | 4        | 16-QAM 1/2 | 291    | 11,5           | 12,2          | −18,3          |
| s100    | 0        | BPSK 1/2   | 3      | 143,0          | 143,3         | 3,1 (excluído) |
| s100    | 2        | QPSK 1/2   | 7      | 43,6           | 45,7          | −6,8           |
| s100    | 3        | QPSK 3/4   | 104    | 37,1           | 40,9          | −7,8           |
| s100    | 4        | 16-QAM 1/2 | 368    | 23,9           | 24,0          | −12,4          |
| s6      | 0        | BPSK 1/2   | 47     | 58,7           | 60,4          | −4,4           |
| s6      | 2        | QPSK 1/2   | 44     | 42,7           | 42,5          | −7,4           |
| s6      | 3        | QPSK 3/4   | 2      | 155,4          | 154,7         | 3,8 (excluído) |
| s6      | 4        | 16-QAM 1/2 | 51     | 9,7            | 10,3          | −19,8          |

Análise das Figuras 10 a 13 do EVM por encoding para a simulação e os três canais 36, 6 e 100:

- **Simulação (Figura 10):** EVM de 20,8% (−13,2 dB) em BPSK, valor de referência para o sinal sintético, coerente com o EVM do SIGNAL (0,043 em potência, isto é, 0,21 rms).
- **Canal 36 (Figura 11):** EVM semelhante em todas as modulações (≈12–14%); o 16-QAM atinge 12,2% (−18,3 dB), o que mostra que o equalizador LS lida com constelações de amplitude múltipla.
- **Canal 100 (Figura 12):** EVM mais elevado (16-QAM 24%, QPSK 3/4 41%), indicando menor SNR neste registo; este canal não é usado como evidência da qualidade do equalizador.
- **Canal 6 (Figura 13):** o 16-QAM tem EVM de 10,3% (−19,8 dB), mas o BPSK e o QPSK 1/2 têm 60% e 43%. Isto reflete provavelmente a diferença de SNR entre transmissores e não uma diferença entre modulações, o EVM mede a qualidade da ligação, não a modulação.

As 3 tramas BPSK do Canal 100 e as 2 tramas QPSK 3/4 do Canal 6 têm EVM superior a 100%, correspondem provavelmente a SIGNAL falsos positivos e não entram na interpretação. A regressão linear não melhora o EVM (por exemplo, 13,0% → 13,6% e 11,5% → 12,2% no Canal 36), o que é coerente com o declive residual reduzido observado na Semana 5, a correção de fase constante do bloco é suficiente para estas tramas, maioritariamente curtas.

![[Figura 10 – Simulação (sim): EVM rms dos dados por encoding, com fase constante (esquerda) e regressão linear (direita)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_evm_por_encoding_sim.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_evm_por_encoding_sim.png)

*Figura 10 – Simulação (sim): EVM rms dos dados por encoding, com fase constante (esquerda) e regressão linear (direita), ficheiro: `week06_evm_por_encoding_sim.png`.*

![[Figura 11 – Canal 36 (s36): EVM rms dos dados por encoding (BPSK 1/2, QPSK 1/2 e 16-QAM 1/2)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_evm_por_encoding_s36.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_evm_por_encoding_s36.png)

*Figura 11 – Canal 36 (s36): EVM rms dos dados por encoding (BPSK 1/2, QPSK 1/2 e 16-QAM 1/2), ficheiro: `week06_evm_por_encoding_s36.png`.*

![[Figura 12 – Canal 100 (s100): EVM rms dos dados por encoding](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_evm_por_encoding_s100.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_evm_por_encoding_s100.png)

*Figura 12 – Canal 100 (s100): EVM rms dos dados por encoding, ficheiro: `week06_evm_por_encoding_s100.png`.*

![[Figura 13 – Canal 6 (s6): EVM rms dos dados por encoding](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_evm_por_encoding_s6.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week06/figures/week06_evm_por_encoding_s6.png)

*Figura 13 – Canal 6 (s6): EVM rms dos dados por encoding, ficheiro: `week06_evm_por_encoding_s6.png`.*

## 7. Conclusões

O estudo teórico, a inspeção do código C++ e a validação experimental permitiram compreender integralmente o papel do bloco WiFi Frame Equalizer e a transição da camada física para a camada MAC através do campo SIGNAL.

O artigo [1] atribui a restrição às modulações BPSK e QPSK à utilização de uma curva teórica fixa em forma de sinc para compensar a amplitude das subportadoras. No código atual (maint-3.10), o algoritmo LS (`ls.cc`) estima diretamente Hk = (LTS1 + LTS2) / (2·Lk) em cada subportadora e divide cada símbolo por esse valor, sem modelo de amplitude, e a decisão é feita sobre a constelação indicada pelo SIGNAL (BPSK, QPSK, 16-QAM ou 64-QAM). Nos dados, o 16-QAM foi descodificado nos canais 36 e 6 com EVM mediano de 12,2% (−18,3 dB) e 10,3% (−19,8 dB), o 64-QAM está suportado no código mas não ocorre nas gravações. A análise de `frame_equalizer_impl.cc` esclareceu também que o símbolo SIGNAL ocupa o índice `d_current_symbol == 2` (logo após LTS1 e LTS2), que a linha 163 compensa o desvio de amostragem (SFO) e que o símbolo SIGNAL é consumido internamente pelo equalizador para configurar a desmodulação e anexar stream tags ao primeiro símbolo de dados.

A descodificação independente em Python (`signal_field.py`) apresentou concordância total com os logs do GNU Radio na simulação e validou a estrutura de codificação do SIGNAL (BPSK 1/2, código convolucional K = 7 com polinómios 133 e 171 em octal, entrelaçamento de 48 bits e verificação de paridade par). Nas gravações reais, revelou que o Canal 36 contém tráfego misto de BPSK 1/2 e 16-QAM 1/2, e que o Canal 100 opera maioritariamente em 16-QAM 1/2 e QPSK 3/4. A concordância com o log foi de 100% na simulação, 96,8% no Canal 36, 94,4% no Canal 100 e 56,3% no Canal 6.

Por fim, o cruzamento dos tamanhos LENGTH do SIGNAL com os ficheiros `.pcap` abertos no Wireshark evidenciou a remoção dos 4 bytes de FCS (CRC-32) pelo bloco WiFi Decode MAC e mostrou que, nas gravações de 5 GHz (Canais 36 e 100), as tramas descodificadas pelo recetor 802.11a correspondem maioritariamente a tramas de controlo e gestão (RTS, CTS, ACK, BlockAck, Beacons e NDP Announcements) enviadas em modo legado para compatibilidade entre normas IEEE 802.11.

## 8. Referências

[1] B. Bloessl, M. Segata, C. Sommer, F. Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio", SRIF'13, Hong Kong, agosto de 2013, doi: 10.1145/2491246.2491248.

[2] B. Bloessl, gr-ieee802-11 (branch maint-3.10), https://github.com/bastibl/gr-ieee802-11, commit ad0598e, ficheiro `lib/frame_equalizer_impl.cc`.

[3] IEEE Std 802.11-2012, "Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications", IEEE, 2012.

[4] B. Bloessl, M. Segata, C. Sommer, F. Dressler, "Performance Assessment of IEEE 802.11p with an Open Source SDR-based Prototype", IEEE Transactions on Mobile Computing, vol. 17, n.º 5, pp. 1162–1175, maio de 2018, doi: 10.1109/TMC.2017.2751474.

## 9. Anexo

| Ficheiro | Pasta no repositório |
| -------- | -------------------- |
| `week_06_rx.grc`, `week_06_rx.py` | [[week06/flowgraphs/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/flowgraphs)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/flowgraphs) |
| `signal_field.py`, `compara_signal.py`, `evm_por_trama.py` | [[week06/scripts/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/scripts)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/scripts) |
| `vetores_sim.bin`, `vetores_s36.bin`, `vetores_s100.bin`, `vetores_s6.bin` | [[week06/data/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/data)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/data) |
| `run_sim.log`, `run_s36.log`, `run_s100.log`, `run_s6.log` | [[week06/data/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/data)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/data) |
| `run_mac_sim.log`, `run_mac_s36.log`, `run_mac_s100.log`, `run_mac_s6.log` | [[week06/data/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/data)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/data) |
| `wifi_sim.pcap`, `wifi_s36.pcap`, `wifi_s100.pcap`, `wifi_s6.pcap` | [[week06/data/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/data)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/data) |
| `signal_por_trama_sim.csv`, `signal_por_trama_s36.csv`, `signal_por_trama_s100.csv`, `signal_por_trama_s6.csv`; `evm_por_trama_sim.csv`, `evm_por_trama_s36.csv`, `evm_por_trama_s100.csv`, `evm_por_trama_s6.csv` | [[week06/notes/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/notes)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/notes) |
| `week06_rx_flowgraph_pt2.png` | [[week06/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/figures)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/figures) |
| `Wifi_sim.png`, `Wifi_s36.png`, `Wifi_s100.png`, `Wifi_s6.png` | [[week06/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/figures)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/figures) |
| `week06_signal_sim.png`, `week06_signal_s36.png`, `week06_signal_s100.png`, `week06_signal_s6.png` | [[week06/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/figures)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/figures) |
| `week06_evm_por_encoding_sim.png`, `week06_evm_por_encoding_s36.png`, `week06_evm_por_encoding_s100.png`, `week06_evm_por_encoding_s6.png` | [[week06/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/figures)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week06/figures) |

## Declaração do uso de IA

Em cumprimento das guidelines da cadeira, declara-se o uso de IA na elaboração desta página.

**Ferramenta**: Claude (Anthropic), modelo Claude Sonnet 5.5, através da aplicação web, desde 23/11/2026 até 29/11/2026.

| Tipo de uso                | Como foi usado |
| -------------------------- | -------------- |
| Leitura de código          | Explicação do código de `frame_equalizer_impl.cc` |
| Planeamento                | Sugestão da estrutura do relatório e do plano de experiências |
| Scripts                    | Script em Python (`compara_signal.py`, `evm_por_trama.py` e `signal_field.py`) e comandos para executar os flowgraphs |
| Revisão da documentação    | Revisão do documento e deteção de erros. |
| Comandos de terminal e git | Comandos para execução e envio para o repositório |

A pesquisa das fontes, a análise do código, a execução dos flowgraphs e as experiências foram realizadas pelo grupo, com o apoio da IA descrito acima. Todo o conteúdo gerado ou sugerido pela IA foi revisto e validado pelo grupo, que é responsável pelo rigor do que está nesta página.