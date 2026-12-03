# Projeto SDR – Semana 8

Sistema OFDM 802.11a

Grupo T01G01 – Comunicações Digitais

## 1. Ambiente e Objetivos

- Perceber a descodificação do payload (Secção 2.8 do artigo base [1]) com medições em sinal real: quantos erros chegam ao descodificador de Viterbi em tramas que passam o CRC-32, e em que tramas o descodificador em Python da semana 7 e o WiFi Decode MAC do GNU Radio discordam.

- Experimentar o recetor 802.11a/g com um ponto de acesso (AP) real e verificar se as tramas são recebidas, à luz da secção de interoperabilidade do artigo [1, Secção 3]. O AP usado foi o hotspot de um telemóvel a 2,4 GHz (canal 6), com um portátil como cliente.

- Ir além do guião com ensaios quantitativos: comparação do cliente em modo 802.11n vs modo legado 802.11g, varrimento do ganho do ADALM-PLUTO, varrimento da distância ao AP, identificação de emissores pelo desvio de frequência (CFO) e observação das rajadas no IQ bruto.

| **Item**             | **Valor**                                                                                                                                                                |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| GNU Radio            | 3.10.9.2, com gr-ieee802-11 e gr-iio (WSL Ubuntu)                                                                                                                        |
| Código de referência | gr-ieee802-11, commit ad0598e4a874f4b8e1f391a1e0323e80df2b34ff (lib/decode_mac.cc, lib/frame_equalizer_impl.cc) [2]                                                    |
| Hardware SDR         | ADALM-PLUTO (AD9363, firmware v0.39) por USB/WSL (usbipd), URI usb:, LO 2,437 GHz, 20 Msps, RF BW 20 MHz, ganho manual 40 dB (0–70 dB no varrimento), buffer 32768 [4] |
| Ponto de acesso      | Hotspot de iPhone, SSID "iPhone", WPA2-Personal (CCMP), canal 6, 802.11n; Basic rates 1, 2, 5,5 e 11 Mb/s; Other rates 6–54 Mb/s                                         |
| Cliente              | Portátil com Intel Wi-Fi 6 AX201 (MAC 84:7b:57:21:d4:a5), em 802.11n (144,4 Mb/s) ou em modo legado 802.11g (54 Mb/s)                                                    |
| Parâmetros de base   | samp_rate = 20 M, window_size = 48, threshold = 0,56, min_plateau = 2, sync_length = 320, chan_est = LS                                                                  |
| Flowgraph            | week_08_pluto_rx.grc (cópia do week_07_pluto_rx, com --tag/--g0 na linha de comandos e bloco WiFi MAC Telemetry v2)                                                      |

## 2. Descodificação do Payload (Secção 2.8) em Sinal Real

A cadeia do WiFi Decode MAC foi descrita na semana 7: desmodulação por decisão dura, desentrelaçamento em dois passos, depuncturing, Viterbi (K = 7, g0 = 133₈, g1 = 171₈), desbaralhamento a partir dos 7 primeiros bits do campo SERVICE e verificação do CRC-32 [1, Secção 2.8; 2]. Como as perguntas detalhadas da docente sobre esta secção ainda não foram publicadas, esta semana usou-se o descodificador em Python da semana 7 (payload_decoder.py, já com a correção da leitura do RATE) para medir dois aspetos da descodificação num sinal real captado pelo Pluto.

Para isso, a corrida hotspot_vet (20 s, ganho 40 dB) gravou os vetores de 64 subportadoras à saída da FFT (vetores_pluto_hotspot_vet.bin, 128 MB) e o índice de cada início de trama (bloco WiFi Frame Index Logger, inicios_pluto_hotspot_vet.csv).

### 2.1 Python vs. GNU Radio no mesmo conjunto de tramas

O script valida_pluto_py_vs_gr.py descodifica cada trama em Python e associa-a à PDU do GNU Radio com o mesmo desvio de frequência. Das 1402 tramas detetadas, 675 tinham SIGNAL válido em Python e 677 no GNU Radio. 416 tramas passaram o CRC-32 nos dois descodificadores, 103 só no GNU Radio e 3 só em Python; nas 416 comuns a FCS é idêntica. Todas as 103 tramas "só GNU Radio" são BPSK 1/2 da rede distante com SNR baixa, o que mostra que a cadeia do GNU Radio é mais robusta junto do limiar de sensibilidade. A causa exata (equalização, rastreio de fase ou decisão) fica por identificar.

![Figura 1 – Payload CRC-32 em Python e no GNU Radio na captura hotspot_vet e estados iniciais do scrambler deduzidos do SERVICE](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_python_vs_gr_pluto.png)

*Figura 1 – Payload CRC-32 em Python e no GNU Radio na captura hotspot_vet e estados iniciais do scrambler deduzidos do SERVICE (ficheiro: `week08_python_vs_gr_pluto.png`)*

### 2.2 Quantos erros corrige o Viterbi?

Numa trama com CRC-32 correto, os bits à saída do Viterbi são, com probabilidade esmagadora, os transmitidos. O script ber_pre_viterbi.py volta a codificá-los (código convolucional K = 7 e o mesmo puncturing) e compara-os com os bits desmodulados e desentrelaçados, obtendo a taxa de erros de bit antes do Viterbi (BER codificado). A SNR de cada trama é estimada pelo EVM dos símbolos de dados.

| **Sinal**           | **MCS**    | **Tramas CRC OK** | **Com erros antes do Viterbi** | **BER mediano** | **BER máximo** | **SNR (EVM) mediana** |
|---------------------|------------|-------------------|--------------------------------|-----------------|----------------|-----------------------|
| Simulação (week01)  | BPSK 1/2   | 771               | 0                              | 0               | 0              | 13,1 dB               |
| Canal 36 (gravação) | BPSK 1/2   | 332               | 59                             | 0               | 4,24 %         | 17,5 dB               |
| Canal 36 (gravação) | 16-QAM 1/2 | 293               | 105                            | 0               | 3,96 %         | 18,3 dB               |
| Pluto, hotspot_vet  | BPSK 1/2   | 411               | 363                            | 1,08 %          | 8,96 %         | 4,6 dB                |
| Pluto, hotspot_vet  | 64-QAM 3/4 | 4                 | 2                              | 0,21 %          | 0,64 %         | 23,2 dB               |

No Pluto, 363 das 411 tramas BPSK com CRC correto tinham erros antes do Viterbi, até 9 % dos bits codificados, e mesmo assim foram corrigidas. É o ganho de codificação do código convolucional em ação: com R = 1/2 e distância livre 10, o Viterbi corrige rajadas de erros espalhadas pelo desentrelaçamento. Em 64-QAM 3/4 (código mais puncturado) a margem é muito menor: bastam 0,6 % de erros para a trama estar perto do limite, e por isso estas taxas só são usadas com SNR alta (23 dB).

![Figura 2 – BER antes do Viterbi em função da SNR estimada pelo EVM, em tramas com CRC-32 correto (simulação, canal 36 e Pluto)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_ber_pre_viterbi.png)

*Figura 2 – BER antes do Viterbi em função da SNR estimada pelo EVM, em tramas com CRC-32 correto (simulação, canal 36 e Pluto) (ficheiro: `week08_ber_pre_viterbi.png`)*

## 3. Interoperabilidade (Secção 3 do Artigo [1])

Os autores usaram um USRP N210 com a placa XCVR2450 e verificaram o recetor com várias placas comerciais (Tabela 1 de [1]): numa rede ad hoc 802.11g em modo ERP-OFDM puro entre um MacBook Pro e um portátil com Intel Ultimate-N 6300, todas as tramas foram descodificadas (Beacons, dados e controlo, como RTS); o mesmo aconteceu numa rede 802.11a a 5 GHz e em 802.11p a 10 MHz (Cohda MK2 e Unex DCMA-86P2). Apontaram duas limitações: só BPSK e QPSK eram suportados, e a maioria dos CTS perdia-se porque o detetor ainda estava a copiar as amostras do RTS anterior. Não houve overruns a 20 Msps.

| **Aspeto**           | **Artigo [1]**                       | **Este trabalho**                                                         |
|----------------------|----------------------------------------|---------------------------------------------------------------------------|
| Frontend             | USRP N210 + XCVR2450, Gigabit Ethernet | ADALM-PLUTO (AD9363, 325 MHz–3,8 GHz) por USB 2.0 através do WSL          |
| Emissores            | Placas 802.11a/g/p em rede ad hoc      | Hotspot de iPhone (802.11n) e portátil Intel AX201                        |
| Bandas               | 2,4 GHz, 5 GHz e 5,9 GHz               | Só 2,4 GHz (o AD9363 de fábrica não chega a 5 GHz)                        |
| Modulações           | BPSK e QPSK                            | BPSK a 64-QAM (8 MCS), confirmado até 54 Mb/s                             |
| RTS → CTS            | Maioria dos CTS perdidos               | 110 de 136 RTS (81 %) seguidos do CTS dirigido ao emissor do RTS          |
| Desempenho a 20 Msps | Sem overruns                           | 18 a 33 overflows ("O") do Pluto por minuto, sem impedir a descodificação |

A diferença no RTS → CTS confirma que o código atual (sync_short.cc) já deteta uma nova trama enquanto copia a anterior, algo que o artigo listava como limitação.

## 4. Experiências com o Ponto de Acesso Real

### 4.1 Ligação do Pluto e identificação do AP

O Pluto foi ligado ao WSL com usbipd bind e usbipd attach --wsl e verificado com lsusb, iio_attr -u usb: -C fw_version (firmware v0.39) e iio_attr -u usb: -d, que lista o ad9361-phy (Figura 3). O AP foi identificado no Windows com netsh wlan show networks mode=bssid e netsh wlan show interfaces (Figura 4). As Basic rates do hotspot são 1, 2, 5,5 e 11 Mb/s, todas DSSS/CCK (802.11b): os Beacons e as tramas de gestão vão a 1 Mb/s e, por isso, são invisíveis para um recetor OFDM. Só as Other rates (6 a 54 Mb/s) são OFDM.

![Figura 3 – Pluto ligado ao WSL: lsusb, versão do firmware e dispositivos IIO](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_iio_info.png)

*Figura 3 – Pluto ligado ao WSL: lsusb, versão do firmware e dispositivos IIO (ficheiro: `week08_iio_info.png`)*

![Figura 4 – Hotspot visto pelo Windows: BSSID, canal 6, 802.11n e taxas básicas 802.11b](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_netsh_bssid.png)

*Figura 4 – Hotspot visto pelo Windows: BSSID, canal 6, 802.11n e taxas básicas 802.11b (ficheiro: `week08_netsh_bssid.png`)*

### 4.2 Cliente em 802.11n vs. cliente em modo legado 802.11g

Com o portátil ligado normalmente (802.11n, 144,4 Mb/s) e um ping -t para o gateway (172.20.10.1), a corrida hotspot_ht_g40 (60 s) teve 2214 tramas com SIGNAL válido e 1467 com CRC correto. Destas, só 61 envolviam o hotspot ou o portátil, todas de controlo ou sem dados: QoS Null, BlockAck, ACK e um CF-End (Figura 6). Nenhuma trama de dados foi descodificada. A razão é que os dados em 802.11n usam o formato HT: começam com um preâmbulo e um L-SIG legados, que o recetor deteta e lê, mas o resto da trama não é 802.11a e o CRC falha.

Desligando o 802.11n na placa (Set-NetAdapterAdvancedProperty ... "802.11n/ac/ax Wireless Mode" = "1. Disabled"), o portátil liga-se em 802.11g a 54 Mb/s (Figura 5), e o hotspot passa a falar com ele em ERP-OFDM, o mesmo modo que o artigo usou a 2,4 GHz. Na corrida hotspot_leg_g40 passaram 92 tramas do par hotspot/portátil, das quais **65 QoS Data** em 64-QAM 3/4 (54 Mb/s), 64-QAM 2/3 (48 Mb/s) e 16-QAM 1/2 (24 Mb/s), com SNR mediana de 38 dB (Figuras 7 a 9). O Wireshark mostra o cabeçalho MAC completo ("Frame from STA to DS via an AP", RA = BSSID) e a flag "Data is protected": o corpo vai cifrado com WPA2/CCMP, mas o recetor descodifica a camada física e a MAC sem erros. Ao religar em modo legado, o telemóvel mudou o BSSID de 8e:0c:fb:ad:33:ca para 7a:58:d6:87:bf:9d (endereço aleatório).

![Figura 5 – Portátil em modo legado: Radio type 802.11g, 54 Mb/s e o novo BSSID do hotspot](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_netsh_legado.png)

*Figura 5 – Portátil em modo legado: Radio type 802.11g, 54 Mb/s e o novo BSSID do hotspot (ficheiro: `week08_netsh_legado.png`)*

![Figura 6 – Corrida em 802.11n no Wireshark (filtro wlan.addr == 84:7b:57:21:d4:a5): só ACK, Block Ack e CF-End](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_wireshark_lista_hotspot_ht.png)

*Figura 6 – Corrida em 802.11n no Wireshark (filtro wlan.addr == 84:7b:57:21:d4:a5): só ACK, Block Ack e CF-End (ficheiro: `week08_wireshark_lista_hotspot_ht.png`)*

![Figura 7 – Corrida em modo legado 802.11g: aparecem as QoS Data nos dois sentidos](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_wireshark_lista_hotspot_leg.png)

*Figura 7 – Corrida em modo legado 802.11g: aparecem as QoS Data nos dois sentidos (ficheiro: `week08_wireshark_lista_hotspot_leg.png`)*

![Figura 8 – Trama QoS Data expandida: STA para DS através do AP, dados protegidos (WPA2)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_wireshark_dados_hotspot_leg.png)

*Figura 8 – Trama QoS Data expandida: STA para DS através do AP, dados protegidos (WPA2) (ficheiro: `week08_wireshark_dados_hotspot_leg.png`)*

![Figura 9 – Tipo de trama e MCS das tramas do hotspot e do portátil, em 802.11n e em modo legado](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_tipos_mcs_ht_vs_legado_hotspot.png)

*Figura 9 – Tipo de trama e MCS das tramas do hotspot e do portátil, em 802.11n e em modo legado (ficheiro: `week08_tipos_mcs_ht_vs_legado_hotspot.png`)*

### 4.3 Identificação dos emissores pelo CFO

O desvio de frequência estimado pelo recetor é a diferença entre os osciladores do emissor e do Pluto, e por isso cada emissor tem um valor próprio. Numa captura de 216 s (3798 tramas), o telemóvel aparece a 30,6 kHz (12,6 ppm de 2,437 GHz, desvio-padrão 0,45 kHz) e o portátil a 13,6 kHz (5,6 ppm, desvio-padrão 0,31 kHz), enquanto o AP da outra rede no canal 6 (d0:cf:0e:…) fica à volta de 13 kHz, com muito mais dispersão por ter SNR baixa (Figura 10). O valor do telemóvel coincide com a mediana da captura da semana 7 (30,9 kHz), o que indica que essa captura também era dominada por este hotspot.

![Figura 10 – CFO por emissor (addr2) em kHz e em ppm: rede vizinha, portátil e hotspot](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_cfo_por_emissor_hotspot_exec_g40.png)

*Figura 10 – CFO por emissor (addr2) em kHz e em ppm: rede vizinha, portátil e hotspot (ficheiro: `week08_cfo_por_emissor_hotspot_exec_g40.png`)*

### 4.4 Varrimento do ganho do Pluto

Com o portátil em modo legado e o ping ativo, o ganho manual foi variado de 0 a 70 dB em passos de 10 dB (45 s cada). No total de tramas (Figura 11), até 20 dB só se ouvem as estações muito próximas; a partir de 30 dB aparece a rede vizinha e o máximo é a 40 dB (2004 tramas/min com CRC correto). Contando só o hotspot e o portátil, a 0,5 m do Pluto e com RSSI de cerca de −26 dBm (Figura 12), o máximo também é a 40 dB (SNR mediana 32,5 dB), mas acima disso o número de tramas cai para 48, 47 e 3 tramas/min a 50, 60 e 70 dB, com a SNR a descer para 12 dB: os sinais fortes saturam o ADC, enquanto os fracos e distantes continuam a ser descodificados. A Figura 13 mostra a constelação e a autocorrelação c[n] a 70 dB, com o patamar de cerca de 0,75 de uma trama, o valor medido na semana 1.

| **Ganho (dB)**                      | **0** | **10** | **20** | **30** | **40** | **50** | **60** | **70** |
|-------------------------------------|-------|--------|--------|--------|--------|--------|--------|--------|
| Todas as tramas (CRC OK/min)        | 150   | 182    | 77     | 1634   | 2004   | 1788   | 1747   | 1845   |
| Hotspot + portátil (CRC OK/min)     | 135   | 147    | 28     | 97     | 204    | 48     | 47     | 3      |
| SNR mediana hotspot + portátil (dB) | 16,3  | 22,9   | 25,4   | 30,0   | 32,5   | 28,8   | 26,6   | 12,0   |

![Figura 11 – Varrimento de ganho: todas as tramas recebidas](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_varrimento_ganho_ganho.png)

*Figura 11 – Varrimento de ganho: todas as tramas recebidas (ficheiro: `week08_varrimento_ganho_ganho.png`)*

![Figura 12 – Varrimento de ganho: só as tramas do hotspot e do portátil (saturação acima de 40 dB)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_varrimento_ganho_ganho_hotspot.png)

*Figura 12 – Varrimento de ganho: só as tramas do hotspot e do portátil (saturação acima de 40 dB) (ficheiro: `week08_varrimento_ganho_ganho_hotspot.png`)*

![Figura 13 – Janela do flowgraph com ganho de 70 dB: patamar de c[n] durante uma trama e constelação](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_gui_constelacao_g70.png)

*Figura 13 – Janela do flowgraph com ganho de 70 dB: patamar de c[n] durante uma trama e constelação (ficheiro: `week08_gui_constelacao_g70.png`)*

### 4.5 Varrimento da distância ao AP

Com o Pluto e o portátil fixos (ligados por cabo), o telemóvel foi colocado a 0,5, 1, 3, 6 e 8 m do Pluto, este último noutra divisão. Em cada posição o portátil enviou 120 pings e o Pluto gravou 125 s com ganho de 40 dB. Mediu-se o que o telemóvel transmite: os ACK e BlockAck dirigidos ao portátil e a sua SNR. É uma versão da Figura 5 do artigo [1], em que a variável é a distância em vez da potência de emissão.

| **Distância**                         | **0,5 m** | **1 m** | **3 m** | **6 m** | **8 m (outra divisão)** |
|---------------------------------------|-----------|---------|---------|---------|-------------------------|
| Pings respondidos                     | 120/120   | 120/120 | 120/120 | 117/120 | 119/120                 |
| RTT médio do ping                     | 9 ms      | 10 ms   | 12 ms   | 22 ms   | 10 ms                   |
| ACK/BlockAck para o portátil por ping | 0,64      | 0,56    | 0,85    | 0,90    | 0,36                    |
| SNR mediana desses ACK                | 27,9 dB   | 33,7 dB | 21,8 dB | 15,9 dB | 10,5 dB                 |

A SNR cai de forma consistente com a distância, de 34 dB a 1 m até 10,5 dB a 8 m. A 0,5 m é menor do que a 1 m, coerente com a saturação vista no varrimento de ganho. A fração de ACK captados é irregular até 6 m, porque depende também de quantas tramas de dados o portátil envia e de quantas vão em BlockAck; a 8 m, noutra divisão, cai para 0,36, enquanto o ping quase não perde pacotes. O portátil, que está ao lado do AP, continua a recebê-los, mas o Pluto, mais longe e com uma parede pelo meio, já não. A Figura 14 resume a experiência.

![Figura 14 – ACK/BlockAck para o portátil por ping enviado e SNR desses ACK em função da distância telemóvel–Pluto](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_varrimento_distancia_distancia.png)

*Figura 14 – ACK/BlockAck para o portátil por ping enviado e SNR desses ACK em função da distância telemóvel–Pluto (ficheiro: `week08_varrimento_distancia_distancia.png`)*

### 4.6 Rajadas no IQ bruto

Ativando um File Sink à saída do PlutoSDR Source, gravou-se IQ bruto (~/capturas/iq_pluto_hotspot_iq.fc32, fora do repositório). O script rajada_iq.py calcula a potência média móvel (1 µs), deteta as rajadas 12 dB acima do ruído com pelo menos 16 µs e mede o intervalo entre o fim de uma rajada e o início da seguinte (Figura 15). Na janela analisada foram detetadas 118 rajadas, com duração mediana de 68 µs (mínimo 16 µs, máximo 1,6 ms) e potência entre 12 e 37 dB acima do ruído.

O painel de cima mostra a rajada mais forte: cerca de 410 µs de sinal OFDM, com a envolvente a variar 10 a 15 dB (o PAPR típico do OFDM) e uma queda abrupta para o ruído no fim. As 8 rajadas separadas por 2 a 3 µs são precisamente vales desta envolvente que o detetor cortou, e não intervalos reais entre tramas. Os intervalos reais concentram-se em três zonas: 28 a 34 µs, que coincide com o DIFS a 2,4 GHz com slot curto (SIFS 10 µs + 2 × 9 µs = 28 µs [3]); um pico de 16 intervalos em 64 a 66 µs, compatível com DIFS + 4 slots de backoff (28 + 4 × 9 = 64 µs); e valores dispersos acima de 95 µs, típicos de backoff aleatório maior ou de tráfego de redes diferentes.

Não aparece um pico claro no SIFS (10 µs) entre uma trama de dados e o seu ACK. A explicação mais provável é que o ACK vem do outro extremo da ligação (portátil ou telemóvel) com potência diferente e, quando é fraco, fica abaixo do limiar de 12 dB e a sequência DATA–SIFS–ACK é vista como uma única rajada seguida de um intervalo maior. Mesmo assim, a medida mostra diretamente no IQ os tempos do acesso ao meio (DCF) que o recetor tem de respeitar.

![Figura 15 – Rajadas 802.11 no IQ bruto: sequência de tramas e histograma dos intervalos entre rajadas](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week08/figures/week08_rajada_iq_hotspot_iq.png)

*Figura 15 – Rajadas 802.11 no IQ bruto: sequência de tramas e histograma dos intervalos entre rajadas (ficheiro: `week08_rajada_iq_hotspot_iq.png`)*

## 5. Conclusões

- O recetor recebe tramas de um AP real: com um hotspot de telemóvel no canal 6 foram descodificadas, sem erros de CRC, tramas de controlo, gestão sem dados e, com o cliente em modo legado, tramas de dados QoS a 24, 48 e 54 Mb/s, confirmadas byte a byte no Wireshark.

- A interoperabilidade depende do formato da camada física e não do AP: Beacons a 1 Mb/s (DSSS) e dados em 802.11n (HT) não são descodificáveis por um recetor 802.11a/g; ao forçar o cliente para 802.11g, reproduz-se o cenário ERP-OFDM do artigo.

- O ganho ótimo do Pluto foi 40 dB: abaixo disso perde-se a rede distante e acima disso saturam os emissores próximos, que a 70 dB quase desaparecem.

- A SNR das tramas do AP cai de 34 dB a 1 m para 10,5 dB a 8 m noutra divisão, e a partir daí o Pluto perde parte dos ACK, enquanto o cliente ainda os recebe.

- O CFO identifica os emissores: hotspot a 12,6 ppm e portátil a 5,6 ppm, valores estáveis entre capturas e coerentes com a semana 7.

- Na descodificação, o Viterbi corrige até cerca de 9 % de bits errados em BPSK 1/2 no sinal do Pluto, e o GNU Radio descodifica mais 103 tramas de SNR baixa do que o descodificador em Python.

- O código atual já resolve a perda de CTS apontada no artigo (81 % dos RTS seguidos do CTS correspondente) e suporta as 8 MCS, ao contrário do BPSK/QPSK do artigo.

## Referências

[1] B. Bloessl, M. Segata, C. Sommer e F. Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio," in Proc. ACM SIGCOMM SRIF'13, Hong Kong, 2013, pp. 9–16, doi: 10.1145/2491246.2491248.

[2] B. Bloessl, gr-ieee802-11 (branch maint-3.10), commit ad0598e4a874f4b8e1f391a1e0323e80df2b34ff, ficheiros lib/decode_mac.cc, lib/sync_short.cc e lib/frame_equalizer_impl.cc. Disponível: https://github.com/bastibl/gr-ieee802-11

[3] IEEE Std 802.11-2012, IEEE Standard for Information technology – Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications, 2012.

[4] Analog Devices, ADALM-PLUTO SDR Active Learning Module e gr-iio (PlutoSDR Source). Disponível: https://wiki.analog.com/university/tools/pluto

## Anexo

| **Ficheiro**                                                                                                                                                                                                                                                 | **Pasta no repositório** |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------|
| week_08_pluto_rx.grc / .py, week_08_pluto_rx_epy_block_0.py (WiFi MAC Telemetry v2)                                                                                                                                                                          | week08/flowgraphs        |
| analisa_pluto.py, valida_pluto_py_vs_gr.py, ber_pre_viterbi.py, rajada_iq.py                                                                                                                                                                                 | week08/scripts           |
| run_pluto\_\<tag\>.log, wifi_pluto\_\<tag\>.pcap (tags hotspot_ht_g40, hotspot_leg_g40, hotspot_exec_g40, hotspot_g0…g70, hotspot_d0p5m…d8m, hotspot_vet, hotspot_iq)                                                                                        | week08/data              |
| vetores_pluto_hotspot_vet.bin (128 MB, no .gitignore)                                                                                                                                                                                                        | week08/data              |
| telemetria_pluto\_\<tag\>.csv, inicios_pluto_hotspot_vet.csv, resumo_pluto\_\*.csv, varrimento\_\*.csv, cfo_por_emissor\_\*.csv, ber_pre_viterbi\*.csv, resumo_payload_pluto.csv, alinhamento_pluto_hotspot_vet.csv, rajadas_hotspot_iq.csv, plano_week08.md | week08/notes             |
| week08\_\*.png (figuras deste relatório)                                                                                                                                                                                                                     | week08/figures           |

## Declaração do uso de IA

Em cumprimento das guidelines da cadeira, declara-se o uso de IA na elaboração desta página.

**Ferramenta**: Claude (Anthropic), modelo Claude Opus 5.5, através da aplicação Claude, desde 30/11/2026 até 03/12/2026.

| **Tipo de uso**         | **Como foi usado**                                                                                                                                                                                              |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Planeamento             | Proposta do plano de experiências da semana (hotspot, modo legado, varrimentos de ganho e distância, CFO, IQ bruto, BER antes do Viterbi).                                                                      |
| Flowgraph e scripts     | Apoio na implementação do week_08_pluto_rx.grc a partir do da semana 7, do bloco WiFi MAC Telemetry v2 e dos scripts de análise (analisa_pluto.py, valida_pluto_py_vs_gr.py, ber_pre_viterbi.py, rajada_iq.py). |
| Comandos                | Comandos de usbipd, netsh, PowerShell e terminal para ligar o Pluto, mudar o modo da placa Wi-Fi e executar as corridas.                                                                                        |
| Revisão da documentação | Revisão do documento e deteção de erros.                                                                                                                                                                        |

A montagem, a ligação do hardware, a execução dos flowgraphs, as medições e as capturas do Wireshark foram realizadas pelo grupo, com o apoio da IA descrito acima. Todo o conteúdo gerado ou sugerido pela IA foi revisto e validado pelo grupo, que é responsável pelo rigor do que está nesta página.
