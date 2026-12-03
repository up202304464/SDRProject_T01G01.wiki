<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Projeto SDR – Semana 7</h1>
<p>Sistema OFDM 802.11a</p>
<p>Grupo T01G01 – Comunicações Digitais</p>
</body>

## 1. Ambiente e Objetivos

- Analisar a Secção 2.8 do artigo base [1] (OFDM Decode MAC), compreendendo a cadeia completa de processamento do payload após a equalização: desmodulação por decisão dura (*hard decision*) e desentrelaçamento (*de-interleaving*), descodificação convolucional de Viterbi (K = 7, polinómios g0 = 133₈ e g1 = 171₈), sincronização e desbaralhamento (*descrambling*) deduzindo o estado inicial do LFSR através dos primeiros 7 bits do campo SERVICE, e verificação de integridade CRC-32 (FCS).
- Desenvolver e integrar um bloco personalizado em Python (Embedded Python Block – WiFi MAC Telemetry) no flowgraph `week_07_rx.grc` para registar estatísticas das tramas MAC validadas, realizar um estudo de sensibilidade aos parâmetros de deteção (`threshold` e `window_size` no Canal 36) e validar de forma independente a descodificação do payload em Python (`payload_decoder.py`).
- Adaptar o recetor para a receção em tempo real *over-the-air* com o hardware SDR ADALM-PLUTO (`week_07_pluto_rx.grc`) sintonizado na banda de 2,4 GHz (Canal 6, 2,437 GHz), captando tráfego Wi-Fi real (IEEE 802.11g ERP-OFDM) e inspecionando os pacotes descodificados no Wireshark.

| Item                 | Descrição |
| -------------------- | --------- |
| GNU Radio            | 3.10.9.2 (`gnuradio-config-info --version`) |
| Hardware SDR         | ADALM-PLUTO ligado via USB/WSL (`usbipd`), bloco PlutoSDR Source (URI: `usb:`, LO: 2,437 GHz, Manual Gain: 45 dB, Buffer: 32768) [6] |
| Código de Referência | gr-ieee802-11, commit ad0598e4a874f4b8e1f391a1e0323e80df2b34ff, ficheiros `lib/decode_mac.cc`, `lib/parse_mac.cc`, `lib/utils.cc`, `lib/sync_short.cc`, `lib/frame_equalizer_impl.cc` e `lib/equalizer/ls.cc` (só para consulta, não foi alterado) [2] |
| Parâmetros de base   | `samp_rate` = 20 M, `window_size` = 48, `threshold` = 560m (0,56), `min_plateau` = 2, `sync_length` = 320, `chan_est` = LS (`Equalizer.LS`) |
| Sinal utilizado      | `week01_signal.bin` e as gravações `Sample1_20MHz_Channel36`, `Sample2_20MHz_Channel6`, `Sample3_20MHz_Channel100` (complex64, 20 Msps) |

## 2. Descodificação do Payload e Camada MAC (Secção 2.8 do Artigo [1])

### 2.1 Cadeia de Processamento do Bloco WiFi Decode MAC

Após a equalização dos símbolos de dados e a descodificação do cabeçalho físico SIGNAL, o bloco WiFi Frame Equalizer toma a decisão dura sobre as 48 subportadoras de dados de cada símbolo OFDM (`lib/equalizer/ls.cc`, l. 58) e envia para o WiFi Decode MAC (`lib/decode_mac.cc` [2]) um vetor de 48 bytes por símbolo, em que cada byte é o índice do ponto da constelação, acompanhado das tags `encoding` (0 a 7) e `frame bytes` (LENGTH). As mensagens PDU só aparecem à saída do Decode MAC.

Para recuperar a unidade de dados da camada MAC (MPDU), o recetor executa cinco etapas sequenciais [1, Secção 2.8 e 3]:

- **Desmodulação (Hard Decision Demapping):** no código atual a decisão é tomada no Frame Equalizer, que escolhe o ponto da constelação mais próximo de cada símbolo complexo equalizado; o Decode MAC apenas separa o índice recebido nos N_BPSC bits codificados correspondentes ao esquema indicado no SIGNAL (1 bit/símbolo em BPSK, 2 em QPSK, 4 em 16-QAM e 6 em 64-QAM), utilizando decisão por limiares retangulares segundo o mapeamento de Gray definido na norma IEEE 802.11 [3] (`lib/decode_mac.cc`, l. 130–134). No artigo, esta etapa era feita no Decode MAC e produzia *soft-bits* [1, Secção 2.8].
- **Desentrelaçamento (De-interleaving):** reverte a permutação de dois passos efetuada no transmissor sobre blocos de N_CBPS bits por símbolo OFDM (48, 96, 192 ou 288 bits). Este passo espalha ao longo da sequência codificada eventuais rajadas de erros provocadas por subportadoras afetadas por desvanecimento seletivo em frequência [1, Secção 2.8; 3].
- **Depuncturing e Descodificação de Viterbi (K = 7):** nas taxas de código superiores a 1/2 (R = 2/3 e R = 3/4), o transmissor suprime periodicamente bits codificados (*puncturing*) para aumentar o débito útil. O recetor reinsere bits nulos (*erasure bits* que não contribuem para a métrica de distância de Hamming) nas posições omitidas e aplica o algoritmo de Viterbi com polinómios geradores g0 = 133₈ e g1 = 171₈, recuperando os 16 + 8 × LENGTH + 6 bits úteis (terminados no estado 0 pelos 6 *tail bits*) [2, 3].
- **Sincronização e Desbaralhamento (Descrambling pelo Campo SERVICE):** no transmissor IEEE 802.11a, o campo SERVICE (16 bits) e a PSDU passam por um baralhador (*scrambler*) aditivo de comprimento 127 baseado no polinómio gerador $S(x) = x^7 + x^4 + 1$, inicializado em cada trama com um estado pseudoaleatório não nulo entre 1 e 127 para evitar longas sequências de zeros ou uns no domínio do tempo [1, Secção 2.8; 3]. Como todos os 16 bits do campo SERVICE são transmitidos a 0 (7 bits de sincronização do baralhador seguidos de 9 bits reservados a zero), os primeiros 7 bits entregues pelo descodificador de Viterbi correspondem diretamente aos primeiros 7 bits de saída do LFSR. A partir deles, o recetor deduz univocamente o estado inicial de 7 bits do registo e gera a sequência pseudoaleatória exata para desbaralhar toda a trama por operação XOR [1, 2].
- **Verificação de Integridade CRC-32 (FCS):** por fim, o bloco WiFi Decode MAC calcula o código de redundância cíclica CRC-32 (norma IEEE 802.3) sobre toda a PSDU, incluindo os 4 bytes finais de FCS (*Frame Check Sequence*), e verifica se o resultado é o resíduo fixo 558161692 (0x2144DF1C), o que equivale a comparar o CRC do cabeçalho MAC e do Frame Body com a FCS (`lib/decode_mac.cc`, l. 141–146). Caso a verificação seja bem-sucedida, os 4 bytes de FCS são removidos e a trama MAC é publicada na porta de saída `out`; caso contrário, a trama é descartada.

### 2.2 Artigo Base vs. Implementação do Código atual (maint-3.10)

| Aspeto Técnico | Artigo Base [1] | Código Atual (gr-ieee802-11 maint-3.10) [2] |
| -------------- | --------------- | ------------------------------------------- |
| Descodificação do Payload | Bloco OFDM Decode MAC ligado à biblioteca externa IT++ para Viterbi [1, Secção 2.8]. | Descodificador de Viterbi nativo (`viterbi_decoder`) em C++ integrado no módulo, sem dependências externas [2]. |
| Modulações Suportadas | Apenas BPSK e QPSK (4 esquemas MCS) devido à equalização de amplitude fixa [1, Secção 2.6]. | Suporta os 8 esquemas MCS IEEE 802.11a/g (BPSK, QPSK, 16-QAM e 64-QAM) com decisão por constelação normalizada. |
| Desmodulação | O Decode MAC recebe vetores de 48 pontos complexos e converte-os em *soft-bits* [1, Secção 2.8]. | Decisão dura no Frame Equalizer (`lib/equalizer/ls.cc`, l. 58); o Decode MAC recebe 48 índices de constelação por símbolo e só extrai os bits (`lib/decode_mac.cc`, l. 130–134). |
| Inspeção e Exportação MAC | Saída de mensagens para o bloco OFDM Parse MAC e exportação PCAP para Wireshark [1, Figura 1]. | Encadeamento modular: o WiFi Decode MAC alimenta simultaneamente o WiFi Parse MAC, o Wireshark Connector (Radiotap) e blocos Python personalizados. |
| Consecutividade RTS / CTS | Perda frequente de tramas CTS enviadas logo após um RTS devido à janela fixa do Sync Short [1, Secção 2.2]. | O Sync Short continua a monitorizar a autocorrelação durante a cópia e inicia uma nova trama se aparecer outro patamar após `MIN_GAP` = 480 amostras (`lib/sync_short.cc`, l. 99–105), a solução proposta em [1, Secção 2.2]. |

## 3. Bloco Python Personalizado (WiFi MAC Telemetry) e Variação de Parâmetros

### 3.1 Implementação do Embedded Python Block no `week_07_rx.grc`

Para extrair métricas quantitativas de todas as tramas que superam a verificação CRC-32 sem depender exclusivamente de logs textuais ou inspeção manual no Wireshark, criou-se o flowgraph `week_07_rx.grc` (Figuras 1 e 2) integrando um Embedded Python Block denominado WiFi MAC Telemetry, ligado em paralelo à saída de mensagens `out` do WiFi Decode MAC.

A cada mensagem PDU recebida (`pmt.cons(meta, data)`), o bloco lê o dicionário de metadados (`encoding`, `frame bytes`, `snr` e `frequency offset`) e converte o vetor `u8vector` da MPDU (já sem os 4 bytes de FCS) para inspecionar os dois primeiros bytes do campo *Frame Control* IEEE 802.11 [3]: bits 2–3 para o tipo de trama (0: Management, 1: Control, 2: Data) e bits 4–7 para o subtipo (Beacon, RTS, CTS, ACK, BlockAck, Data, etc.). Cada trama válida é registada imediatamente em ficheiro CSV (`pkt_id, encoding, frame_bytes, mac_len_no_fcs, frame_type, subtype, snr_db, freq_offset_hz`).

![Figura 1 – Flowgraph week_07_rx.grc (Parte 1)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week07/figures/flowgraph_week_07_rx_pt1.png)

*Figura 1 – Flowgraph `week_07_rx.grc` (Parte 1): cadeia de receção física, sincronização STS/LTS e equalização, ficheiro: `flowgraph_week_07_rx_pt1.png`.*

![Figura 2 – Flowgraph week_07_rx.grc (Parte 2)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week07/figures/flowgraph_week_07_rx_pt2.png)

*Figura 2 – Flowgraph `week_07_rx.grc` (Parte 2): WiFi Decode MAC, bloco personalizado WiFi MAC Telemetry, WiFi Parse MAC e exportação PCAP, ficheiro: `flowgraph_week_07_rx_pt2.png`.*

### 3.2 Variação de Parâmetros no Canal 36

Utilizando o bloco WiFi MAC Telemetry sobre a gravação real de 5 GHz (`Sample1_20MHz_Channel36.bin`), realizou-se uma campanha de testes variando o limiar de deteção de autocorrelação (`threshold` no bloco WiFi Sync Short) e o tamanho da janela de média móvel (`window_size`), mantendo os restantes parâmetros constantes. Os resultados obtidos nos ficheiros CSV gerados encontram-se resumidos na tabela seguinte:

| Configuração Testada | `threshold` | `window_size` | Linhas CSV | Tramas Válidas (CRC-32) |
| -------------------- | ----------- | ------------- | ---------- | ----------------------- |
| Configuração Base [2] | 0,56 | 48 | 649 | 648 |
| Threshold Baixo | 0,45 | 48 | 645 | 644 |
| Threshold Alto | 0,70 | 48 | 643 | 642 |
| Janela Curta | 0,56 | 32 | 647 | 646 |
| Janela Longa | 0,56 | 64 | 645 | 644 |

**Interpretação dos resultados:** a configuração base (valores por omissão de [2], `threshold` = 0,56 e `window_size` = 48) atinge exatamente o máximo global de tramas descodificadas (648 tramas), demonstrando elevada robustez (variação inferior a 1% em toda a vizinhança testada). Com `threshold` = 0,45, picos esporádicos de ruído provocam falsos disparos no WiFi Sync Short; enquanto o bloco copia a janela fixa de amostras associada ao falso alarme, tramas legítimas que chegam imediatamente a seguir são ignoradas [1, Secção 2.2]. Com `threshold` = 0,70, pacotes com menor relação sinal-ruído (SNR) apresentam um *plateau* de autocorrelação normalizada ligeiramente inferior ao limiar, falhando a deteção inicial. Quanto à janela de filtragem, `window_size` = 32 aumenta a variância da estimativa de potência e autocorrelação, enquanto `window_size` = 64 alarga as rampas de subida/descida da STS (160 amostras) e atrasa o instante de disparo, reduzindo a margem de alinhamento da LTS no WiFi Sync Long. Estas explicações não foram medidas diretamente: com diferenças de 2 a 6 tramas em 648, devem ser lidas como hipóteses.

### 3.3 Execução do Flowgraph `week_07_rx.grc` nas quatro amostras

Com os parâmetros nominais (`threshold` = 0,56 e `window_size` = 48), executou-se o `week_07_rx.py` sobre a simulação e as três gravações reais (Figuras 3 a 6), obtendo-se os ficheiros `telemetria_sim.csv` (771 tramas), `telemetria_s36.csv` (648 tramas), `telemetria_s100.csv` (411 tramas) e `telemetria_s6.csv` (174 tramas).

![Figura 3 – GUI do week_07_rx com week01_signal.bin (simulação)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week07/figures/Wifi_sim.png)

*Figura 3 – GUI do `week_07_rx` com `week01_signal.bin` (simulação): constelação BPSK limpa em I = ±1 (771 tramas), ficheiro: `Wifi_sim.png`.*

![Figura 4 – GUI do week_07_rx com Sample1_20MHz_Channel36.bin](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week07/figures/Wifi_s36.png)

*Figura 4 – GUI do `week_07_rx` com `Sample1_20MHz_Channel36.bin`: constelação mista BPSK, QPSK e 16-QAM (648 tramas), ficheiro: `Wifi_s36.png`.*

![Figura 5 – GUI do week_07_rx com Sample3_20MHz_Channel100.bin](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week07/figures/Wifi_s100.png)

*Figura 5 – GUI do `week_07_rx` com `Sample3_20MHz_Channel100.bin`: tráfego de 5 GHz (411 tramas), ficheiro: `Wifi_s100.png`.*

![Figura 6 – GUI do week_07_rx com Sample2_20MHz_Channel6.bin](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week07/figures/Wifi_s6.png)

*Figura 6 – GUI do `week_07_rx` com `Sample2_20MHz_Channel6.bin`: tráfego heterogéneo de 2,4 GHz (174 tramas), ficheiro: `Wifi_s6.png`.*

## 4. Validação do Payload em Python (`payload_decoder.py`)

### 4.1 Arquitetura do Descodificador e Dedução do Scrambler

Para validar de forma autónoma toda a cadeia descrita na Secção 2.8 do artigo [1], implementou-se o script `payload_decoder.py`. Partindo dos vetores pós-FFT (`vetores_*.bin`), o programa deteta os preâmbulos LTS, estima o canal LS, descodifica o campo SIGNAL para determinar o esquema MCS (N_BPSC, N_CBPS, N_DBPS, taxa de código) e o número de símbolos OFDM (`n_sym`), e executa a descodificação completa da PSDU:

- **Demapping Gray e De-interleaving:** desmodula por decisão dura as 48 subportadoras de dados de cada símbolo OFDM (suportando BPSK, QPSK, 16-QAM e 64-QAM) e aplica a permutação inversa de dois passos para cada símbolo.
- **Depuncturing e Treliça de Viterbi Vetorizada:** reinsere bits `None` nas posições suprimidas para taxas 2/3 e 3/4 e descodifica a sequência através de uma implementação vetorizada em NumPy do algoritmo de Viterbi de 64 estados (K = 7, terminação forçada no estado 0).
- **Tabela de Consulta do Scrambler (127 estados):** pré-calcula os primeiros 7 bits de saída do LFSR $x^7 + x^4 + 1$ para todos os estados iniciais possíveis (1..127). Ao comparar os primeiros 7 bits entregues pelo Viterbi (correspondentes ao início do campo SERVICE nulo) com esta tabela, o script identifica instantaneamente a semente utilizada pelo transmissor, desbaralha o pacote completo e verifica se todos os 16 bits do campo SERVICE resultam iguais a zero.
- **Validação CRC-32:** empacota os bits desbaralhados em bytes (ordem LSB-primeiro definida pela norma IEEE 802.11 [3]) e compara `zlib.crc32(psdu[:-4])` com os 4 bytes finais de FCS.

### 4.2 Resultados Obtidos e Análise de Desempenho (Python vs. GNU Radio)

Na primeira versão, o `payload_decoder.py` encontrava as tramas com a sua própria deteção, uma correlação com a LTS acima de 0,72 nos vetores pós-FFT. Por isso não analisava as mesmas tramas que o GNU Radio: por exemplo, no canal 100 apenas via 147 tramas com SIGNAL válido contra 673 no GNU Radio. A comparação misturava, assim, erros de deteção com erros de descodificação. Essa versão lia também o campo RATE do SIGNAL com a ordem de bits invertida, o que escolhia a modulação errada para o payload; o erro foi corrigido antes de todos os resultados apresentados.

Para comparar só a descodificação, acrescentámos ao `week_07_rx.grc` um epy block, "WiFi Frame Index Logger", ligado à saída da FFT. Para cada tag `wifi_start` do WiFi Sync Long, este bloco regista o índice do vetor onde começa a trama (LTS1) e o desvio de frequência em Hz, calculado como no `frame_equalizer_impl.cc` (l. 145–146). O Frame Equalizer copia esse mesmo valor para o campo `frequency offset` das PDU do WiFi Decode MAC (l. 229–231). Assim, cada PDU com CRC correto fica associada à sua trama. O Python passou a descodificar exatamente as tramas que o GNU Radio recebeu, a partir dos vetores gravados na mesma execução. O bloco de telemetria passou também a registar a FCS de cada trama. Em todas as amostras, nenhuma PDU ficou sem trama associada e, nas tramas com CRC correto nos dois lados, a FCS calculada em Python foi sempre igual à do GNU Radio.

| Amostra | Tramas (tags `wifi_start`) | SIGNAL Válido GR / Py | CRC-32 OK GR / Py | CRC-32 OK em ambos | Só GR | Só Py |
| ------- | -------------------------- | --------------------- | ----------------- | ------------------ | ----- | ----- |
| sim (Simulação) | 772 | 772 / 772 | 771 / 771 | 771 | 0 | 0 |
| s36 (Canal 36 – 5,18 GHz) | 1440 | 768 / 766 | 648 / 642 | 640 | 8 | 2 |
| s100 (Canal 100 – 5,50 GHz) | 1367 | 673 / 659 | 411 / 250 | 225 | 186 | 25 |
| s6 (Canal 6 – 2,437 GHz) | 4890 | 1212 / 1149 | 174 / 134 | 129 | 45 | 5 |

Com as mesmas tramas, o número de campos SIGNAL válidos em Python é quase igual ao do GNU Radio: 99,7 % no canal 36, 97,9 % no canal 100 e 94,8 % no canal 6. A diferença da versão anterior vinha, portanto, quase toda da deteção, e não do descodificador. No canal 36, o Python recupera 98,8 % das tramas que o GNU Radio aceita (640 de 648), e só 10 tramas não coincidem (Figura 7). No canal 100 desce para 54,7 % (225 de 411). Das 186 tramas que só o GNU Radio aceita, 151 são 16-QAM 1/2 e 29 são QPSK 3/4. Em quase todas o Python leu bem o SIGNAL e falhou apenas no payload. No canal 6, o Python recupera 74,1 % (129 de 174), e as falhas são sobretudo tramas BPSK 1/2 (33 de 45). É o canal com SNR mais baixo, como já se tinha visto na semana 6. Os dois descodificadores usam decisão dura e o mesmo tipo de descodificador de Viterbi (K = 7), por isso as diferenças restantes devem vir da equalização. O GNU Radio corrige o desvio de amostragem símbolo a símbolo e filtra a estimativa do CFO residual ao longo da trama. O nosso script estima uma rampa de fase só com os 4 pilotos de cada símbolo, o que é mais sensível ao ruído nas modulações densas. Esta explicação é uma hipótese e não foi testada isoladamente. Há também algumas tramas (2, 25 e 5) em que só o Python obtém CRC correto, o que mostra que as duas equalizações erram em tramas diferentes.

![Figura 7 – Tramas com CRC-32 correto em ambos, só no GNU Radio e só no Python](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week07/figures/week07_validacao_crc_alinhada.png)

*Figura 7 – Tramas com CRC-32 correto em ambos, só no GNU Radio e só no Python, no mesmo conjunto de tramas, ficheiro: `week07_validacao_crc_alinhada.png`.*

Muitas tags `wifi_start` não dão trama válida em nenhum dos descodificadores: 790 no canal 36, 931 no canal 100 e 4 711 no canal 6. A maioria são falsos alarmes do Sync Short/Long e tramas com SIGNAL corrompido (no canal 36, cerca de 670 tags nem chegam a ter SIGNAL válido no GNU Radio); as restantes têm SIGNAL válido, mas o payload falha o CRC-32 nos dois descodificadores. O canal 6, com mais tráfego e interferência a 2,4 GHz, é o que tem mais.

A Figura 8 mostra os estados iniciais do scrambler deduzidos dos 7 primeiros bits do campo SERVICE, nas tramas com CRC correto em Python. Nos canais 36 e 100 os estados espalham-se por quase toda a gama 1–127, como a norma pede (um estado pseudoaleatório diferente de zero). No canal 6 concentram-se em duas zonas, perto de 1–8 e de 56–72. Isto é consistente com poucos emissores cujo estado muda pouco de trama para trama. Não identificámos os emissores, por isso fica como observação. Em todos os casos o recetor desbaralha corretamente sem conhecer o estado à partida, porque o deduz dos bits do SERVICE, que são transmitidos a zero.

![Figura 8 – Estados iniciais do scrambler deduzidos do campo SERVICE](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week07/figures/week07_scrambler_estados.png)

*Figura 8 – Estados iniciais do scrambler deduzidos do campo SERVICE, canais 36, 100 e 6, ficheiro: `week07_scrambler_estados.png`.*

## 5. Over-The-Air com ADALM-PLUTO e Wireshark

### 5.1 Configuração de Hardware e Flowgraph `week_07_pluto_rx.grc`

Para validar o recetor completo em condições reais de propagação rádio (*over-the-air*), construiu-se o flowgraph `week_07_pluto_rx.grc` (Figuras 9 e 10) substituindo o File Source pelo bloco PlutoSDR Source (gr-iio [6]). O dispositivo ADALM-PLUTO foi encaminhado da interface USB do Windows para o ambiente WSL2 Ubuntu através do utilitário `usbipd` (`usbipd bind` e `usbipd attach --wsl`) e validado com `iio_info -s`.

Como a versão de fábrica do ADALM-PLUTO cobre a gama de 325 MHz a 3,8 GHz, sintonizou-se o oscilador local no Canal 6 da banda ISM de 2,4 GHz (LO Frequency = 2,437 GHz), com taxa de amostragem `samp_rate` = 20 Msps, ganho manual Manual Gain (RX1) = 45 dB, correção de DC ativa e Buffer size = 32768. Nesta banda, os equipamentos Wi-Fi modernos (IEEE 802.11g/n/ac) transmitem as tramas de controlo e difusão em modo legado ERP-OFDM, cuja estrutura física (preâmbulo STS/LTS, SIGNAL e subportadoras OFDM de 20 MHz) é idêntica à do IEEE 802.11a [3].

![Figura 9 – Flowgraph week_07_pluto_rx.grc (Parte 1)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week07/figures/flowgraph_week_07_pluto_rx_pt1.png)

*Figura 9 – Flowgraph `week_07_pluto_rx.grc` (Parte 1): aquisição em tempo real via PlutoSDR Source (2,437 GHz, 20 Msps) e sincronização OFDM, ficheiro: `flowgraph_week_07_pluto_rx_pt1.png`.*

![Figura 10 – Flowgraph week_07_pluto_rx.grc (Parte 2)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week07/figures/flowgraph_week_07_pluto_rx_pt2.png)

*Figura 10 – Flowgraph `week_07_pluto_rx.grc` (Parte 2): equalização LS, descodificação MAC, registo telemétrico CSV e gravação PCAP em tempo real, ficheiro: `flowgraph_week_07_pluto_rx_pt2.png`.*

### 5.2 Estatísticas da Captura em Tempo Real (600 tramas válidas)

Durante a sessão de captura *over-the-air*, o barramento USB 2.0 do ADALM-PLUTO operou próximo do seu débito máximo a 20 Msps (originando *overflows* periódicos 'O' entre rajadas), mas o recetor sincronizou e validou por CRC-32 exatamente 600 tramas Wi-Fi reais, registadas em simultâneo no ficheiro `telemetria_pluto_600pkts.csv` e no `wifi_pluto.pcap`. A tabela seguinte sintetiza a distribuição obtida:

| Tipo / Subtipo MAC | Tramas Captadas | Percentagem | Tamanho MAC (s/ FCS) | Tamanho PCAP (c/ Radiotap 17 B) | Esquemas MCS Observados |
| ------------------ | --------------- | ----------- | -------------------- | ------------------------------- | ----------------------- |
| Control / CTS | 324 | 54,0% | 10 bytes | 27 bytes | BPSK 1/2 (enc. 0), 16-QAM 1/2 (enc. 4) |
| Control / RTS | 144 | 24,0% | 16 bytes | 33 bytes | BPSK 1/2 (enc. 0), 16-QAM 1/2 (enc. 4) |
| Control / BlockAck | 71 | 11,8% | 28 bytes | 45 bytes | 16-QAM 1/2 (enc. 4) |
| Control / ACK | 55 | 9,2% | 10 bytes | 27 bytes | BPSK 1/2 (enc. 0), 16-QAM 1/2 (enc. 4) |
| Data / Data (Multicast) | 6 | 1,0% | 121–381 bytes | 138–398 bytes | QPSK 1/2 (enc. 2) |
| **Total Geral** | **600** | **100,0%** | **10–381 bytes** | **27–398 bytes** | **enc. 4 (56,8%), enc. 0 (42,2%), enc. 2 (1,0%)** |

**Métricas físicas (SNR e assinatura de CFO):** as 600 tramas válidas apresentaram uma relação sinal-ruído média de 32,87 dB (mediana de 36,11 dB, mínimo de 13,33 dB e máximo de 44,07 dB). A análise da coluna `freq_offset_hz` revelou desvios de frequência da portadora agrupados em torno de +32 a +33 kHz e +13 a +14 kHz (média global de 25,5 kHz). Os dois grupos indicam pelo menos dois emissores com osciladores diferentes. O valor absoluto inclui também o erro do oscilador do próprio ADALM-PLUTO, que é comum a todas as tramas.

### 5.3 Análise Protocolar no Wireshark (`wifi_pluto.pcap`)

A abertura do ficheiro `wifi_pluto.pcap` no Wireshark (Figura 11) confirmou a presença de todos os 600 pacotes IEEE 802.11 encapsulados com um cabeçalho Radiotap Header v0 de 17 bytes inserido pelo bloco Wireshark Connector. Somando esses 17 bytes aos valores de `mac_len_no_fcs` registados pelo WiFi MAC Telemetry, verifica-se concordância exata ao byte em todos os pacotes (por exemplo, trama 10 Data com 130 B MAC + 17 B Radiotap = 147 bytes, correspondente à linha `pkt_id` = 10 do CSV com `frame_bytes` = 134).

![Figura 11 – Inspeção do ficheiro wifi_pluto.pcap no Wireshark](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week07/figures/Wifi_pluto_pcap.png)

*Figura 11 – Inspeção do ficheiro `wifi_pluto.pcap` no Wireshark (600 pacotes captados em tempo real no Canal 6): trocas RTS → CTS → BlockAck, tramas CTS-to-self e pacote multicast IPv4/mDNS, ficheiro: `Wifi_pluto_pcap.png`.*

A análise das tramas captadas na Figura 11 permite extrair três conclusões protocolares relevantes sobre o funcionamento real da camada MAC IEEE 802.11:

- **Trocas completas RTS → CTS → BlockAck:** nas tramas 3 a 5 (e novamente nas tramas 7 a 9), observa-se o dispositivo ca:63:fb:9e:58:33 (endereço MAC administrado localmente) a enviar um pedido Request-to-send (RTS) para Intel_21:d4:a5 em t = 0,978631 s, recebendo a resposta Clear-to-send (CTS) em t = 0,979070 s e encerrando com a confirmação 802.11 Block Ack em t = 0,981383 s. Os tempos do `.pcap` são os da chegada das PDU ao software e não os tempos no ar (no ar, o CTS segue o fim do RTS após um SIFS). A captura destes pares mostra que a versão maint-3.10 supera a limitação de tramas consecutivas apontada na Secção 2.2 do artigo original [1]: o Sync Short continua a vigiar a autocorrelação durante a cópia e inicia uma nova trama após `MIN_GAP` = 480 amostras (`lib/sync_short.cc`, l. 99–105).
- **Retrocompatibilidade entre normas IEEE 802.11g/n/ac:** as rajadas de dados *unicast* trocadas entre o CTS e o Block Ack são transmitidas em modos de alto débito HT/VHT (802.11n/ac), não sendo descodificadas pelo recetor OFDM legado. Contudo, todas as tramas de controlo (RTS, CTS, BlockAck, incluindo mecanismos *CTS-to-self* de dispositivos Broadcom_08:9b:72 e tráfego IoT ImilabTechno → HuaweiTechno) são transmitidas em modo legado OFDM (6 ou 24 Mb/s) para garantir que todos os nós no canal atualizam os seus vetores de alocação de rede (NAV) [3].
- **Tráfego Multicast IPv4/mDNS em modo legado:** na trama 10 (Data, SN=3027, FN=0, Flags=.p....F.), o ponto de acesso reencaminha um pacote protegido (Protected Frame = 1, From DS = 1) com origem no computador Intel_21:d4:a5 para o endereço *multicast* IPv4mcast_fb (01:00:5e:00:00:fb, protocolo mDNS/Bonjour). Por ser dirigido a múltiplos destinatários simultaneamente, o ponto de acesso transmite-o numa taxa legada (aqui QPSK 1/2, 12 Mb/s) e sem confirmação ACK.

## 6. Conclusões

Nesta semana estudou-se a última etapa do recetor, a descodificação do payload (Secção 2.8 de [1]). No código atual a desmodulação por decisão dura já é feita no WiFi Frame Equalizer, que entrega ao WiFi Decode MAC um vetor de 48 índices de constelação por símbolo OFDM. O Decode MAC guarda os `n_sym` símbolos da trama e só depois converte os índices em bits, desentrelaça cada símbolo, reinsere os bits suprimidos pelo *puncturing*, descodifica com o algoritmo de Viterbi (K = 7), desbaralha e verifica o CRC-32. A decisão é feita em blocos de 48 pontos porque o entrelaçamento é definido sobre um símbolo OFDM completo, e a trama inteira tem de estar disponível porque o Viterbi termina nos *tail bits* e o CRC-32 cobre toda a PSDU. O recetor não precisa de conhecer o estado inicial do scrambler: como os 7 primeiros bits do campo SERVICE são transmitidos a zero, os bits recebidos nessas posições são a própria saída do LFSR e dão diretamente o estado inicial.

A implementação independente em Python confirmou esta cadeia. Na simulação foram validadas pelo CRC-32 as 771 tramas, tal como no GNU Radio. Depois de alinhar as tramas dos dois recetores com o bloco WiFi Frame Index Logger, a comparação passou a medir apenas a descodificação: no Canal 36 o Python valida 642 tramas contra 648 no GNU Radio (640 em comum), no Canal 6 valida 134 contra 174 e no Canal 100 valida 250 contra 411. O número de campos SIGNAL válidos é praticamente igual nos dois, por isso as diferenças que restam estão no payload e concentram-se nas modulações mais densas e nos canais com SNR mais baixo. Isto aponta para a equalização ao longo da trama, onde o GNU Radio corrige o desvio de amostragem e filtra o CFO residual, mas esta hipótese não foi isolada. Nas tramas aceites pelos dois, a FCS é sempre igual, e os estados iniciais deduzidos do SERVICE espalham-se por quase toda a gama 1–127.

O bloco WiFi MAC Telemetry permitiu medir, sem recorrer ao Wireshark, o número de tramas, a modulação e o tipo MAC de cada trama validada. No Canal 36, os valores por omissão (`threshold` = 0,56 e `window_size` = 48) deram o máximo de tramas, 648, e as variações testadas alteraram o resultado em menos de 1 %. Com o ADALM-PLUTO, o recetor descodificou em tempo real 600 tramas no Canal 6 (2,437 GHz), quase todas de controlo (CTS, RTS, BlockAck e ACK) transmitidas em modo legado ERP-OFDM a 6 ou 24 Mb/s, e o Wireshark confirmou os tamanhos ao byte. A presença de pares RTS → CTS mostra que o Sync Short atual deteta uma trama nova durante a cópia da anterior, uma limitação que o artigo apontava e que o código já resolve.

Na próxima semana falta testar o recetor com um ponto de acesso 802.11a a 5 GHz e ler a Secção 8 do artigo. No script Python, ficam por experimentar decisões *soft* no Viterbi e o rastreio do canal ao longo da trama, para perceber que parte da diferença no Canal 100 vem de cada uma.

## 7. Referências

[1] B. Bloessl, M. Segata, C. Sommer, F. Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio", SRIF'13, Hong Kong, agosto de 2013, doi: 10.1145/2491246.2491248.

[2] B. Bloessl, gr-ieee802-11 (branch maint-3.10), https://github.com/bastibl/gr-ieee802-11, ficheiros `lib/decode_mac.cc`, `lib/parse_mac.cc`, `lib/utils.cc`, `lib/sync_short.cc`, `lib/frame_equalizer_impl.cc` e `lib/equalizer/ls.cc`.

[3] IEEE Std 802.11-2012, "Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications", IEEE, 2012.

[4] B. Bloessl, M. Segata, C. Sommer, F. Dressler, "Performance Assessment of IEEE 802.11p with an Open Source SDR-based Prototype", IEEE Transactions on Mobile Computing, vol. 17, n.º 5, pp. 1162–1175, maio de 2018, doi: 10.1109/TMC.2017.2751474.

[5] A. S. Tanenbaum, D. J. Wetherall, *Computer Networks*, 5.ª ed., Pearson, 2011, secção 3.1.2 (Framing).

[6] Analog Devices, "ADALM-PLUTO Active Learning Module & GNU Radio gr-iio Source Documentation", https://wiki.analog.com/university/tools/pluto.

## 8. Anexo

| Ficheiro | Pasta no repositório |
| -------- | -------------------- |
| `week_07_rx.grc`, `week_07_rx.py`, `week_07_rx_epy_block_0.py`, `week_07_rx_epy_block_1.py` (WiFi Frame Index Logger) | [week07/flowgraphs/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week07/flowgraphs) |
| `week_07_pluto_rx.grc`, `week_07_pluto_rx.py`, `week_07_pluto_rx_epy_block_0.py` | [week07/flowgraphs/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week07/flowgraphs) |
| `payload_decoder.py` | [week07/scripts/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week07/scripts) |
| `inicios_sim.csv`, `inicios_s36.csv`, `inicios_s100.csv`, `inicios_s6.csv`, `alinhamento_sim.csv`, `alinhamento_s36.csv`, `alinhamento_s100.csv`, `alinhamento_s6.csv` | [week07/notes/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week07/notes) |
| `run_decode_sim.log`, `run_decode_s36.log`, `run_decode_s100.log`, `run_decode_s6.log`, `vetores_sim.bin` (os `vetores_s*.bin` das gravações reais não são versionados por causa do tamanho) | [week07/data/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week07/data) |
| `wifi_sim.pcap`, `wifi_s36.pcap`, `wifi_s100.pcap`, `wifi_s6.pcap` | [week07/data/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week07/data) |
| `wifi_pluto.pcap` (captura de 600 tramas), `run_pluto.log` | [week07/data/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week07/data) |
| `telemetria_sim.csv`, `telemetria_s36.csv`, `telemetria_s100.csv`, `telemetria_s6.csv` | [week07/notes/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week07/notes) |
| `telemetria_s36_th045.csv`, `telemetria_s36_th070.csv`, `telemetria_s36_w32.csv`, `telemetria_s36_w64.csv` | [week07/notes/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week07/notes) |
| `telemetria_pluto.csv`, `telemetria_pluto_600pkts.csv`, `resumo_payload_sec28.csv`, `resumo_payload_sec28_alinhado.csv` | [week07/notes/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week07/notes) |
| `flowgraph_week_07_rx_pt1.png`, `flowgraph_week_07_rx_pt2.png` | [week07/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week07/figures) |
| `flowgraph_week_07_pluto_rx_pt1.png`, `flowgraph_week_07_pluto_rx_pt2.png` | [week07/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week07/figures) |
| `Wifi_sim.png`, `Wifi_s36.png`, `Wifi_s100.png`, `Wifi_s6.png`, `Wifi_pluto_pcap.png` | [week07/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week07/figures) |
| `week07_scrambler_estados.png`, `week07_validacao_crc_alinhada.png` | [week07/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week07/figures) |

## Declaração do uso de IA

Em cumprimento das guidelines da cadeira, declara-se o uso de IA na elaboração desta página.

**Ferramenta**: Claude (Anthropic), modelo Claude Sonnet 5.5, através da aplicação web, desde 30/11/2026 até 03/12/2026.

| Tipo de uso                | Como foi usado |
| -------------------------- | -------------- |
| Leitura de código          | Apoio na análise da Secção 2.8 do artigo base [1], da cadeia de descodificação em `decode_mac.cc` [2] e da estrutura de cabeçalhos MAC/Radiotap no Wireshark. |
| Planeamento                | Estruturação do plano experimental da Semana 7 (variação de parâmetros no Canal 36, validação do payload em Python e ensaio over-the-air com ADALM-PLUTO). |
| Scripts                    | Apoio na implementação do Embedded Python Block (WiFi MAC Telemetry e WiFi Frame Index Logger) e do script de validação independente (`payload_decoder.py`). |
| Revisão da documentação    | Comandos de encaminhamento USB do ADALM-PLUTO para WSL2 (`usbipd`, `iio_info`), execução dos flowgraphs e organização das pastas do repositório. |
| Comandos de terminal e git | Comandos para execução e envio para o repositório |

A pesquisa das fontes, a análise do código, a execução dos flowgraphs e as experiências foram realizadas pelo grupo, com o apoio da IA descrito acima. Todo o conteúdo gerado ou sugerido pela IA foi revisto e validado pelo grupo, que é responsável pelo rigor do que está nesta página.
