# Projeto SDR – Semana 4

Sistema OFDM 802.11a

Grupo T01G01 – Comunicações Digitais

## 1. Ambiente e objetivos

- Perceber como o bloco OFDM Sync Long faz o alinhamento de símbolo (secção 2.4 de [1]): lógica do algoritmo e equações (6) e (7).
- Justificar o porquê de se usar um filtro adaptado no alinhamento de símbolo e não na deteção de frame.
- Explicar o "+64" da equação (7) e relacioná-lo com o código que implementa a equação (6).
- Explicar o que faz o bloco Stream to Vector e verificá-lo na prática.
- Testar o alinhamento com o sinal da Semana 1 e com as três gravações em banda base fornecidas pela cadeira.

| Elemento | Descrição |
|---|---|
| GNU Radio | 3.10.9.2 (`gnuradio-config-info --version`) |
| Código de referência | gr-ieee802-11, commit `ad0598e4a874f4b8e1f391a1e0323e80df2b34ff`, ficheiro `lib/sync_long.cc` (só para consulta, não foi alterado) [2] |
| Parâmetros de base | `samp_rate` = 20 M, `window_size` = 48, `threshold` = 560m (0,56), `min_plateau` = 2, `sync_length` = 320 |
| Sinal utilizado | `week01_signal.bin` (o mesmo das semanas 1, 2 e 3) e as gravações `Sample1_20MHz_Channel36`, `Sample2_20MHz_Channel6`, `Sample3_20MHz_Channel100` (complex64, 20 Msps; analisados os primeiros 100 ms de cada) |

## 2. Alinhamento de símbolo no Sync Long

### 2.1 O que se segue depois do Sync Short

O Sync Short só diz que existe uma frame a começar por aqui, a decisão assenta no plateau de c[n], que dura cerca de 130 amostras (Semana 2). Um plateau largo não nos consegue apresentar uma posição precisa, a fronteira de decisão vai depender do limiar e do ruído. Em [3] afirma-se que o plateau da autocorrelação não pode determinar com exatidão o início da frame, e em [4] que o plateau da métrica de tempo do método de Schmidl e Cox causa uma variância elevada na estimativa do instante de início. É por isso que o alinhamento é refinado depois, com o filtro adaptado sobre a LTS.

A FFT precisa de receber exatamente 64 amostras de cada símbolo OFDM, sem prefixo cíclico, por isso é preciso saber o início do primeiro símbolo ao nível da amostra. Usa-se o preâmbulo longo (LTS), que o recetor conhece. Segundo o artigo [1], o preâmbulo começa por um padrão de 16 amostras repetido 10 vezes (STS, 160 amostras), seguido de um padrão de 64 amostras repetido 2,5 vezes (LTS, 160 amostras), ou seja, 320 amostras no total, que correspondem a `sync_length` = 320 no Sync Long. A LTS é constituída por um prefixo cíclico de 32 amostras e duas cópias de 64 amostras, valor que se confirma nas medições (secção 5: picos do filtro adaptado a 64 amostras, o primeiro com cerca de metade da amplitude).

| Segmento do preâmbulo | Amostras (20 Msps) | Duração |
|---|---|---|
| STS: 10 repetições de 16 amostras | 160 | 8,0 µs |
| GI2: prefixo cíclico da LTS (L½ na Figura 2 de [3]) | 32 | 1,6 µs |
| LTS: 2 cópias de 64 amostras | 128 | 6,4 µs |
| Total do preâmbulo | 320 | 16,0 µs |

### 2.2 Lógica do algoritmo

1. O Sync Short deteta a frame, insere a tag `wifi_start` e envia as amostras com o desvio de frequência já corrigido (Semana 2). Um excerto do `sync_short.cc` [2] mostra que, enquanto copia, multiplica cada amostra por uma exponencial complexa com o desvio estimado, e insere a tag. Isto difere do artigo, que descreve a correção no Sync Long (Sec. 2.3 de [1]), tal como difere o 240 do delay.
2. O Sync Long tem duas entradas, `in` e `in_delayed`. A segunda é a mesma sequência atrasada de `sync_length` = 320 amostras (bloco Delay de 320 no flowgraph, diferente da figura do artigo onde aparece 240, porque o código foi entretanto alterado). Em `in` corre um filtro FIR de 64 coeficientes, `LONG`, que é a LTS conjugada e invertida no tempo. A saída é a correlação da equação (6), calculada em cada amostra, e guarda-se o seu módulo.
3. Quando `d_offset` atinge `sync_length` = 320 (`sync_long.cc`) [2], `search_frame_start()` escolhe os maiores picos da correlação (3 no artigo [1]; no código consultado guardam-se 4) e procura entre eles um par separado por 64 amostras, as duas cópias da LTS (o código aceita 63, 64 ou 65, l. 217–226).
4. O início dos dados é a posição do 2.º pico do par, mais 1 (secção 2.3). O atraso de 320 amostras em `in_delayed` serve para que as amostras desde o início da frame ainda estejam disponíveis quando a decisão é tomada.
5. A partir daí o bloco copia as amostras para a saída (l. 139–140): as primeiras 128, as duas cópias da LTS, seguem sem corte, e em cada símbolo de 80 amostras ignora as 16 primeiras (prefixo cíclico) e copia as 64 restantes, como na equação (8) de [1]. Cada amostra é ainda rodada por `exp(j·n·d_freq_offset)`, onde `d_freq_offset` é o desvio fino estimado com os dois picos da LTS (l. 217–226). Isto vai além de [1], que na secção 2.3 só usa a STS para o desvio. A saída fica alinhada a múltiplos de 64 e segue para o Stream to Vector; na experiência C, os vetores 0 e 1 de cada trama são as duas cópias da LTS (ρ ≈ 0,97).

### 2.3 Equações (6) e (7) do artigo [1] e a componente "+64"

A equação (6) de [1] calcula os índices dos três maiores valores da correlação com a LTS conhecida (LT), numa janela de 64 amostras que começa em n:

$$N_{P} = \underset{n}{\arg\max{}_{3}} \left| \sum_{k=0}^{63} s[n+k]\,\overline{LT[k]} \right| \qquad (6)$$

A equação (7) dá o início do primeiro símbolo de dados:

$$n_{P} = \max(N_{P}) + 64 \qquad (7)$$

**Porquê +64.** Em (6), n é o primeiro índice da janela de 64 amostras. O maior índice de `N_P`, o pico mais tardio, corresponde à janela que coincide com a 2.ª cópia da LTS, que ocupa as amostras n … n+63. Essa cópia é o fim do preâmbulo longo, por isso o primeiro símbolo de dados começa em n+64: soma-se o comprimento da janela (uma cópia da LTS) [1].

No código o FIR é causal: a saída no instante i usa as amostras i−63 … i. O pico aparece, assim, no índice do **fim** da janela (n+63) e o início dos dados fica em (índice do pico) + 1. É o mesmo resultado que (7), com outra origem de índices. Na prática, nos dados reais do canal 36 os picos estão em 217 e 281 (amostras desde a deteção) e os dados começam em 282 (Figura 7).

**Verificação com os tempos do preâmbulo.** O preâmbulo tem 320 amostras e 282 = 320 − 38, ou seja, a deteção ocorre cerca de 38 amostras depois do início do preâmbulo. É compatível com o tempo que a janela de 48 amostras leva a ultrapassar 0,56 (≈ 75 % do patamar de 0,75), embora isto seja uma interpretação nossa.

**O 3.º pico.** Das três posições de (6), duas são as cópias da LTS (picos dominantes) e a terceira vem do GI2: o GI2 repete as últimas 32 amostras da LTS, por isso a janela que termina logo antes da 1.ª cópia só coincide em metade das amostras e dá um pico a cerca de metade da altura. Nos dados do canal 36 esse pico mede ≈ 0,78 contra ≈ 1,47 (razão ≈ 0,53). Este pico é o que leva a procurar o par a 64 amostras (o código) em vez de tomar simplesmente o último pico de (6) (secção 5.4).


## 3. Porquê a utilização de um filtro adaptado no alinhamento e não na deteção

O artigo reconhece que um filtro adaptado também seria mais robusto para detetar a frame, mas exigiria 16 multiplicações complexas por amostra, em vez de uma [1]. Em [3] a deteção por autocorrelação custa duas multiplicações complexas por amostra (uma para a autocorrelação e outra para a potência) e o filtro adaptado 16 vezes mais. As razões reúnem-se na tabela:

| | Deteção (Sync Short) | Alinhamento (Sync Long) |
|---|---|---|
| Operação | Autocorrelação com atraso 16, normalizada pela potência | Correlação com a LTS conhecida (FIR de 64 coeficientes) |
| Custo por amostra | ≈ 2 multiplicações complexas [3] | 64 multiplicações complexas (16 para uma sequência de 16 amostras [1]) |
| Amostras processadas | Todas, a 20 Msps | Só a janela de 320 amostras após a deteção |
| Dependência do nível do sinal | Nenhuma (c[n] é normalizado) | \|saída\| proporcional à amplitude (≈ 360 no sinal da Semana 1, ≈ 1,5 no canal 36), por isso decide-se por picos relativos |
| Forma de saída | Plateau largo, ≈ 135 amostras | Picos estreitos, de poucas amostras |
| Resultado | Há uma frame, com incerteza de dezenas de amostras | Posição ao nível da amostra |

**Custo.** O Sync Short tem de processar o fluxo de amostras à velocidade total do rádio, por isso a eficiência é decisiva [1], [3]. O Sync Long só corre sobre uma janela curta, depois de a frame ter sido detetada, e pode usar um algoritmo mais caro [3].

**Precisão.** A correlação com atraso 16 é, por construção, tão larga como a STS, e o resultado é um plateau [4]. Já a correlação com uma sequência longa e conhecida (a LTS tem um espetro de 52 subportadoras e é quase impulsiva na autocorrelação) dá picos muito estreitos, o que permite determinar as fronteiras do símbolo com exatidão [1], [3].

**Ordem na cadeia.** O filtro adaptado é sensível ao desvio de frequência (a correlação soma 64 amostras com uma fase que roda). Usando a soma de 64 fasores, com um desvio de 100 kHz o pico cai para ≈ 0,84 do máximo e com 200 kHz para ≈ 0,45 (cálculo nosso, aproximação para módulo constante). O Sync Short, que corrige primeiro o desvio grosseiro, justifica assim a ordem Sync Short → Sync Long.

## 4. O bloco Stream to Vector

O Stream to Vector converte um fluxo de itens num fluxo de vetores, juntando itens consecutivos do fluxo de entrada num único vetor de saída [6]. O comprimento de cada vetor de saída é Vec Length × Num items, onde Vec Length é o comprimento do item de entrada [6]. Neste receptor a entrada são amostras complexas (Vec Length = 1) e Num items = 64, por isso cada item de saída é um vetor de 64 amostras. O bloco não altera nenhum valor nem a ordem das amostras: só muda a forma como o fluxo está organizado. Em consequência, o ritmo de itens à saída é o da entrada dividido por 64. É o bloco que prepara os dados para a FFT (FFT Size = 64), que recebe um vetor de 64 amostras por cada símbolo OFDM [1], [5].

Na cadeia do receptor, a ordem é Sync Long → Stream to Vector → FFT → Equalize Symbols (Figura 1 de [1]).

O Stream to Vector apenas conta amostras, e não sabe onde começa um símbolo. A passagem só funciona porque o Sync Long entrega as amostras já alinhadas: por cada frame saem as 128 amostras da LTS e depois 64 amostras por símbolo, sem prefixo cíclico (l. 139–140 do `sync_long.cc` [2]). O total por frame é, por isso, múltiplo de 64, e o agrupamento fica alinhado também de uma trama para a seguinte. Se o alinhamento estivesse errado, cada vetor conteria partes de dois símbolos e a FFT misturá-los-ia.

## 5. Experiências

### 5.1 Filtro adaptado no GNU Radio

O `week_04_mf.grc` é a cópia do `week_02_sweep.grc` (File Source de `week01_signal.bin`, com Repeat = Yes → Throttle 20 Msps → autocorrelação e potência → Divide → WiFi Sync Short). Acrescentou-se: o import `numpy as np`; a variável `taps_lts`, com os 64 coeficientes `LONG` extraídos de `sync_long.cc` pelo `extrai_lts.py` (expressão regular sobre o código, guardados em `week04/data/lts_taps.npy`); e, à saída do Sync Short, um Decimating FIR Filter (decimation 1, taps = `taps_lts`) → Complex to Mag → QT GUI Time Sink (512 pontos, autoscale, trigger em Tag `"wifi_start"`). A saída do Divide deixou de ir ao Time Sink.

<p align="center">
  <img src="https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week04/figures/week04_mf_flowgraph.png" alt="Figura 1 – Flowgraph week_04_mf.grc" width="800">
</p>

*Figura 1 – Flowgraph `week_04_mf.grc`, ficheiro: `week04_mf_flowgraph.png`.*

O Time Sink apresenta (Figura 2) três picos em ≈ 8 µs, ≈ 11,4 µs e ≈ 14,6 µs. Os dois últimos são dominantes (≈ 365 e ≈ 358) e estão separados por ≈ 3,2 µs = 64 amostras a 20 Msps, como a teoria prevê para as duas cópias da LTS. O primeiro, a ≈ 190, é o pico a meia altura do GI2 (secção 2.3). A escala de aproximadamente 360 deve-se à amplitude do sinal (≈ 5,6, ver Semana 2).

<p align="center">
  <img src="https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week04/figures/fig3_mf_correlacao.png" alt="Figura 2 – Saída do filtro adaptado no GNU Radio" width="450">
</p>

*Figura 2 – Saída do filtro adaptado no GNU Radio, ficheiro: `fig3_mf_correlacao.png`.*

### 5.2 c[n] e filtro adaptado lado a lado

O script `fig_week04_comparacao.py` lê o ficheiro, calcula c[n] (janelas 48 e 64, como no flowgraph), localiza os plateaus acima de 0,56, aplica o filtro adaptado às 320 amostras seguintes à deteção e marca os três maiores picos. Com `week01_signal.bin` obtêm-se 772 plateaus com pelo menos 100 amostras, e as 300 primeiras têm a LTS confirmada.

Na primeira frame o plateau dura 136 amostras e a deteção está em n0 = 546. Os três maiores picos estão em 154, 218 e 282 (amostras desde a deteção), com espaçamento [64, 64], e o início dos dados fica em 283. A Figura 3 compara as duas curvas: o plateau de c[n] ocupa ≈ 136 amostras, enquanto cada pico do filtro adaptado ocupa poucas, e o instante exato de início dos dados só se obtém da segunda.

<p align="center">
  <img src="https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week04/figures/comparacao_c_vs_mf.png" alt="Figura 3 – c[n] e saída do filtro adaptado" width="700">
</p>

*Figura 3 – c[n] (em cima) e saída do filtro adaptado (em baixo), `week01_signal.bin`, ficheiro: `comparacao_c_vs_mf.png`.*

### 5.3 Stream to Vector e FFT

O `week_04_s2v.grc` acrescenta ao anterior a cadeia: Sync Long (`in` ← saída do Sync Short, `in_delayed` ← Delay 320, `sync_length` = 320) → Stream to Vector (Num Items = 64) → FFT (64, Forward, Shift = Yes) → File Sink (Vector Length = 64). O File Source passa a Repeat = No.

<p align="center">
  <img src="https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week04/figures/week04_s2v_flowgraph.png" alt="Figura 4 – Flowgraph week_04_s2v.grc" width="800">
</p>

*Figura 4 – Flowgraph `week_04_s2v.grc`, ficheiro: `week04_s2v_flowgraph.png`.*

O `fig_week04_fft_lts.py` lê `fft_lts.bin`, identifica as cópias da LTS como vetores consecutivos com correlação ρ > 0,9 e desenha o módulo e a fase da FFT da 1.ª cópia (Figura 5).

<p align="center">
  <img src="https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week04/figures/fft_lts.png" alt="Figura 5 – FFT da 1.ª cópia da LTS" width="700">
</p>

*Figura 5 – FFT da 1.ª cópia da LTS à saída do Stream to Vector, ficheiro: `fft_lts.png`.*

O resultado confirma o alinhamento: há 52 subportadoras com \|X[k]\| ≈ 36 a 64 (de −26 a +26, sem a DC) e 12 nulas (k = 0, os 5 índices k = 27 … 31 e os 6 índices k = −32 … −27). As fases estão em 0 ou ±π, como convém a uma sequência BPSK (±1).

O módulo da FFT não bastaria para provar o alinhamento, porque um deslocamento no tempo só altera as fases. É a fase que o prova: um desvio de 1 amostra introduziria uma rampa de fase de 2π·k/64 (≈ ±2,5 rad para k = ±26), que não aparece.

### 5.4 Gravações reais com as amostras disponibilizadas pela cadeira

Aplicou-se o `fig_week04_comparacao.py` aos três ficheiros de amostras disponibilizados pela cadeira. Um plateau longo tem pelo menos 100 amostras acima de 0,56. Considera-se a LTS confirmada se, nas 320 amostras seguintes, existe um par de picos a 64 (±1) amostras, ambos pelo menos 5 vezes acima da mediana da saída do filtro adaptado. O `verifica_amostras.py` confirmou previamente o formato dos ficheiros.

| Sinal | Frequência | Plateaus ≥ 100 amostras | Com LTS confirmada | 1.ª frame confirmada: plateau; picos; espaçamentos; início dos dados |
|---|---|---|---|---|
| `week01_signal.bin` | – | 772 | 300 de 300 (verificados) | 136; [154, 218, 282]; [64, 64]; 283 |
| Channel36 | 5180 MHz | 88 | 2 | 135; [153, 217, 281]; [64, 64]; 282 |
| Channel6 | 2437 MHz | 79 | 3 | 103; [190, 254, 289]; [64, 35]; 255 (par a 64) ou 290 (eq. 7) |
| Channel100 | 5500 MHz | 50 | 0 | – |

**Canal 6.** O sinal é mais fraco: o plateau dura 103 amostras (contra 135) e c[n] fica em ≈ 0,62 (contra ≈ 0,75). Com o modelo da Semana 2, `c_patamar` ≈ 0,75 · SNR/(1 + SNR), isso corresponde a um SNR da ordem de 7 dB. O limiar é atravessado mais tarde, num patamar mais baixo e mais curto, e por isso o par de picos aparece mais cedo em relação à deteção (190 e 254, contra 217 e 281 no canal 36, ≈ 27 amostras de diferença, da mesma ordem que as 32 amostras a menos do plateau). O filtro adaptado mede a posição da LTS e não a da deteção, por isso não é afetado: é a razão por que o plateau não serve para alinhar.

O 3.º maior pico (289, altura ≈ 0,05) está a 35 amostras do 2.º, e não a 64, e é apenas um pouco maior do que os picos de ruído. O par a 64 é (190, 254), portanto o início dos dados é 255 (linha verde da Figura 6). Tomar o último dos três picos, a equação (7) à letra, daria 290 (linha laranja da Figura 6), 35 amostras tarde. É um caso real em que a regra do par a 64 do código evita um erro de alinhamento. Não o validámos com uma descodificação.

<p align="center">
  <img src="https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week04/figures/real_ch6.png" alt="Figura 6 – Canal 6" width="700">
</p>

*Figura 6 – Canal 6: c[n] e filtro adaptado na 1.ª frame confirmada, ficheiro: `real_ch6.png`.*

**Canal 36.** Reproduz o caso do sinal simulado: picos em 153, 217 e 281, início dos dados em 282, uma amostra antes de 283 da simulação. A frame confirmada tem um plateau de 135 amostras, praticamente igual ao de 136 da simulação, e uma segunda frame confirmada surge 1333 amostras depois (≈ 67 µs). A saída é ≈ 1,5 contra ≈ 360, porque as gravações têm amplitude ≈ 0,02 e o sinal da Semana 1 ≈ 5,6 (secção 3).

<p align="center">
  <img src="https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week04/figures/real_ch36.png" alt="Figura 7 – Canal 36" width="700">
</p>

*Figura 7 – Canal 36: c[n] e filtro adaptado na 1.ª frame confirmada, ficheiro: `real_ch36.png`.*

**Canal 100.** Nenhum dos 50 plateaus longos tem a LTS confirmada nos primeiros 100 ms. Só se analisaram 100 ms de cada gravação. O desvio de frequência foi estimado na STS e corrigido antes do filtro adaptado (47,3 kHz no canal 6, 7,6 kHz no canal 36), mas só com uma estimativa por frame, sem a estimativa fina da LTS que o Sync Long faz [2]. Além disso, o critério exige dois picos a 64 amostras, ambos ≥ 5 vezes acima da mediana, o que um sinal fraco pode não cumprir.

O resultado não permite concluir que não há tramas OFDM neste canal, nem que os plateaus são falsos: só se leram 100 ms e c[n] mede apenas a periodicidade a 16 amostras. O ruído branco não explica plateaus tão longos (no sinal simulado, o limiar de 0,56 dá exatamente as 772 tramas, sem deteções a mais), pelo que as causas possíveis são tramas com LTS abaixo do critério, interferência periódica ou desvio DC da gravação.

## 6. Conclusões

O alinhamento de símbolo é feito pelo Sync Long com um filtro adaptado de 64 coeficientes (a LTS conjugada e invertida no tempo). Na janela de `sync_length` = 320 amostras que se segue à deteção, `search_frame_start()` escolhe os maiores picos da correlação e procura entre eles o par separado por 64 amostras (as duas cópias da LTS). O início dos dados é a posição do 2.º pico do par, mais 1 [1], [2].

O filtro adaptado é usado no alinhamento e não na deteção por duas razões. Custa 64 multiplicações complexas por amostra, contra cerca de 2 na deteção por autocorrelação, por isso não poderia correr sobre todas as amostras a 20 Msps [1], [3], e só corre na janela curta que se segue à deteção. E dá picos estreitos, ao passo que o plateau de c[n] (≈ 135 amostras) é largo e, tal como o plateau do método de Schmidl e Cox, não localiza o início com exatidão [4]. No canal 6, o plateau é 32 amostras mais curto e o par de picos surge ≈ 27 amostras mais cedo em relação à deteção do que no canal 36, enquanto o filtro adaptado continua a fixar a LTS.

O "+64" da equação (7) é o comprimento da janela de (6): n é o início da janela, o pico mais tardio corresponde à 2.ª cópia da LTS (amostras n … n+63) e os dados começam em n+64 [1]. No código, o FIR é causal e o pico surge no fim da janela (n+63), pelo que o início dos dados é o índice do pico mais 1. No canal 36, os picos estão em 217 e 281 e os dados começam em 282, ou seja, 320 amostras de preâmbulo menos as ≈ 38 já decorridas até à deteção.

O Stream to Vector agrupa 64 amostras consecutivas num vetor para a FFT e só funciona porque o Sync Long entrega as amostras já alinhadas. A FFT da 1.ª cópia da LTS tem 52 subportadoras ativas e 12 nulas, com fases em 0 ou ±π (BPSK) e sem rampa de fase, o que confirma o alinhamento com erro inferior a 1 amostra.

Nas gravações reais, o canal 36 repete o caso simulado (início em 282). O canal 6 tem um plateau mais curto (103 amostras) e mais baixo (SNR estimado ≈ 7 dB) e um 3.º pico espúrio a 35 amostras do 2.º: a equação (7) à letra daria 290, mas a regra do par a 64 dá 255, que é a que o código usa. Nos três ficheiros só 5 dos 217 plateaus longos têm a LTS confirmada, e a correção do desvio de frequência não alterou estas contagens. Como só se analisaram 100 ms de cada gravação, isto não prova que não existam frames OFDM nos restantes plateaus.

## 7. Referências

[1] B. Bloessl, M. Segata, C. Sommer, F. Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio", SRIF'13, Hong Kong, agosto de 2013, doi: [[10.1145/2491246.2491248].

[2] B. Bloessl, gr-ieee802-11, <https://github.com/bastibl/gr-ieee802-11>, commit ad0598e, ficheiro `lib/sync_long.cc`.

[3] B. Bloessl, M. Segata, C. Sommer, F. Dressler, "Performance Assessment of IEEE 802.11p with an Open Source SDR-based Prototype", IEEE Transactions on Mobile Computing, 2018, doi: [[10.1109/TMC.2017.2751474].

[4] H. Minn, M. Zeng, V. K. Bhargava, "On Timing Offset Estimation for OFDM Systems", IEEE Communications Letters, vol. 4, n.º 7, pp. 242–244, julho de 2000.

[5] B. Bloessl, M. Segata, C. Sommer, F. Dressler, "Towards an Open Source IEEE 802.11p Stack: A Full SDR-based Transceiver in GNU Radio", 2013 IEEE Vehicular Networking Conference (VNC), pp. 143–149, 2013.

[6] GNU Radio Wiki, "Stream to Vector", <https://wiki.gnuradio.org/index.php/Stream_to_Vector>.

## Anexo

| Ficheiro | Secção | Pasta no repositório |
|---|---|---|
| `week_04_mf.grc`, `week_04_s2v.grc` | 5.1, 5.3 | `week04/flowgraphs/` |
| `lts_taps.npy` | 5.1 | `week04/data/` |
| `extrai_lts.py` | 5.1 | `week04/scripts/` |
| `verifica_amostras.py` | 5.4 | `week04/scripts/` |
| `fig_week04_comparacao.py` | 5.2, 5.4 | `week04/scripts/` |
| `fig_week04_fft_lts.py` | 5.3 | `week04/scripts/` |
| `week04_mf_flowgraph.png`, `week04_s2v_flowgraph.png` | 5.1, 5.3 | `week04/figures/` |
| `fig3_mf_correlacao.png` | 5.1 | `week04/figures/` |
| `comparacao_c_vs_mf.png` | 5.2 | `week04/figures/` |
| `fft_lts.png` | 5.3 | `week04/figures/` |
| `real_ch36.png`, `real_ch6.png` | 5.4 | `week04/figures/` |
| `comparacao_sim.txt`, `real_ch36.txt`, `real_ch6.txt`, `real_ch100.txt` | 5.2, 5.4 | `week04/notes/` |

## Declaração do uso de IA

Em cumprimento das guidelines da cadeira, declara-se o uso de IA na elaboração desta página.

**Ferramenta**: Claude (Anthropic), modelo Claude Sonnet 5.5, através da aplicação web, desde 9/11/2026 até 15/11/2026.

| Tipo de uso | Como foi usado |
|---|---|
| Leitura de código | Explicação do funcionamento de `sync_long.cc` (FIR com os coeficientes `LONG`, `search_frame_start`) e da relação com as equações (6) e (7), com base no código |
| Planeamento | Sugestão da estrutura do relatório e do plano de experiências |
| Scripts | Scripts em Python (`extrai_lts.py`, `verifica_amostras.py`, `fig_week04_comparacao.py`, `fig_week04_fft_lts.py`) e indicações para montar os flowgraphs |
| Revisão da documentação | Revisão do documento e deteção de erros. |
| Comandos de terminal e git | Comandos para execução e envio para o repositório |

A pesquisa das fontes, a análise do código, a execução dos flowgraphs e as experiências foram realizadas pelo grupo, com o apoio da IA descrito acima. Todo o conteúdo gerado ou sugerido pela IA foi revisto e validado pelo grupo, que é responsável pelo rigor do que está nesta página.