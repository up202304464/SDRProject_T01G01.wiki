<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Projeto SDR – Semana 5</h1>
<p>Sistema OFDM 802.11a</p>
<p>Grupo T01G01 – Comunicações Digitais</p>
<h2>1. Ambiente e Objetivos</h2>
<ul>
<li>Perceber porque é que é preciso corrigir a fase depois da FFT e que erro a estimativa de canal da LTS não consegue compensar [1].</li>
<li>Encontrar no código o ponto onde a fase é estimada e apresentar os valores que entram, que grandezas se estimam e que valores são alterados.</li>
<li>Estudar a fase dos 4 pilotos em função de k, fazer uma regressão linear por símbolo e comparar a constelação com e sem correção, na simulação e nas gravações reais.</li>
</ul>

Item | Descrição
-- | --
GNU Radio | 3.10.9.2 (gnuradio-config-info --version)
Código de Referência | gr-ieee802-11, commit ad0598e4a874f4b8e1f391a1e0323e80df2b34ff, ficheiro lib/frame_equalizer_impl.cc (só para consulta, não foi alterado) [2]
Parâmetros de base | samp_rate = 20 M, window_size = 48, threshold = 560m (0,56), min_plateau = 2, sync_length = 320, chan_est = LS (Equalizer.LS)
Sinal utilizado | week01_signal.bin (o mesmo das semanas 1, 2 e 3) e as gravações Sample1_20MHz_Channel36, Sample2_20MHz_Channel6, Sample3_20MHz_Channel100 (complex64, 20 Msps; analisados os primeiros 100 ms de cada)
</body>

## 2. Porque é que é preciso corrigir a fase

### 2.1 O que a LTS já faz e o que não faz

A estimativa de canal do bloco WiFi Frame Equalizer (algoritmo LS) usa os dois símbolos da LTS, que estão no início da trama. É uma estimativa estática que assume que o canal e a fase não mudam durante o resto da trama. No artigo [4], os autores descrevem esta estimação com símbolos de treino como adequada a canais que variam devagar, e os pilotos intercalados como a forma de acompanhar a variação durante os dados.

O artigo [1, secção 2.5] explica o problema do lado do recetor: os instantes de amostragem de emissor e recetor não estão sincronizados e o alinhamento de símbolo não é perfeito, o que introduz um desvio de fase que é linear em frequência e que se corrige com os quatro pilotos de cada símbolo. Outra situação é quando o desvio de frequência é estimado pelo Sync Long só com o preâmbulo curto [1, secção 2.3], por isso fica um erro residual diferente em cada trama. Esse erro roda a fase de símbolo para símbolo e a LTS, medida só no início, não o vê.

### 2.2 Evidência na simulação

Na simulação (771 tramas, 14 símbolos de dados) o EVM dos dados desce de 0,110 sem correção para 0,044 com a fase dos pilotos, e os arcos da constelação (Figura 9) desaparecem. A Figura 8 mostra a ordenada da fase ao longo da trama: todas as tramas começam perto de 0 no símbolo SIGNAL (desvio padrão ≈ 0,08 rad) e afastam-se como retas, com média nula e desvio padrão de ≈ 0,43 rad no 14.º símbolo. Isso dá cerca de 0,03 rad por símbolo, equivalente a ≈ 1,2 kHz (0,03 rad em 4 µs). A tag `frequency offset` do `run_sim.log` tem desvio padrão de 1,1 kHz ao longo das 772 tramas. A ordem de grandeza é a mesma, o que é compatível com um erro de estimação do desvio de frequência diferente em cada trama; não conseguimos separar este efeito de um desvio de amostragem.

## 3. Onde se estima a fase no código

### 3.1 Linhas relevantes de `frame_equalizer_impl.cc`

| Linhas   | O que fazem |
| -------- | ----------- |
| 163      | Antes da estimação, cada subportadora é multiplicada por uma exponencial complexa `exp(j * ângulo de rotação)`. |
| 170–176  | `beta` = fase (`arg`) da soma dos 4 pilotos, nos índices 11, 25, 39 e 53 do vetor de 64. O ramo da linha 172 usa os sinais (+, −, +, +); o da linha 176 multiplica por uma polaridade `p`, com `-p` no piloto 53. |
| 180–183  | `er` = `arg` da soma de `conj(d_prev_pilots[i])` · piloto_i · `p`, ou seja, a diferença de fase dos pilotos entre símbolos consecutivos. |
| 188–196  | Guarda os pilotos do símbolo atual em `d_prev_pilots` para o símbolo seguinte. |
| 201      | `current_symbol[i] *= exp(gr_complex(0, -beta))` para todas as subportadoras. |
| 232, 241 | `beta` é escrito num dicionário e anexado ao fluxo com `add_item_tag`: uma tag por trama. |

### 3.2 Estimação

As subportadoras piloto k = ±7 e ±21 (índices 11, 25, 39 e 53 depois da FFT com shift), multiplicadas pelo valor piloto conhecido (+1, +1, +1, −1) e pela polaridade da sequência de 127 elementos definida na norma [3], indexada pelo número do símbolo, são os valores que entram na estimação.

A grandeza que é estimada é a fase comum `beta` de cada símbolo e a variação de fase entre símbolos `er`. A tag `beta` tem um valor por trama: o log da simulação tem 772 valores de `beta` para 771 tramas. Os valores que mudam são as 64 subportadoras do símbolo atual, rodadas por exp(−j·`beta`) (linha 201), antes de chegarem ao desmapeador. A multiplicação da linha 163 também altera o símbolo, mas ainda não confirmámos o seu efeito.

### 3.3 Artigo vs. Código

|                    | Artigo [1, sec. 2.5] | Código [2] |
| ------------------ | -------------------- | ---------- |
| Estimador          | Regressão linear da fase dos 4 pilotos. | Fase da soma complexa dos 4 pilotos (`beta`, comum a todo o símbolo) e diferença de fase entre símbolos (`er`). |
| Correção           | Desvio de fase linear em frequência, compensado com a regressão. | Rotação exp(−j·`beta`) igual para todas as subportadoras (linha 201); a linha 163 não está confirmada. |
| Símbolos de treino | Não mencionado. | O ramo da linha 172 usa os sinais (+, −, +, +), que coincidem com o sinal de L_k nos pilotos (L₋₂₁ = +1, L₋₇ = −1, L₇ = +1, L₂₁ = +1). Sugere que é usado nas LTS; por confirmar. |
| Uso dos pilotos    | Utilizados para calcular correção de fase e frequência residual detalhada por subportadora. | Utilizados para extrair a tag `beta` por símbolo OFDM e alimentar o equalizador dinâmico. |

## 4. Experiências

### 4.1 Flowgraph `week_05_rx.grc`

O flowgraph parte do `wifi_rx.grc` do repositório [2]. Um File Source (variável `sinal`, sem repetição) alimenta a cadeia de deteção (autocorrelação com atraso 16, médias móveis de 48 e 64 amostras) e o WiFi Sync Short (`threshold` 560 m, `min_plateau` 2). Segue-se Delay 320, WiFi Sync Long (`sync_length` 320), Stream to Vector (64), FFT (64, forward, shift sim, janela retangular) e WiFi Frame Equalizer (algoritmo escolhido por `chan_est`, frequência por `freq`, largura 20 M). O equalizador alimenta o Tag Debug, o WiFi Decode MAC e o WiFi Parse MAC, e o QT GUI Constellation Sink mostra as constelações. Um File Sink ligado à saída da FFT (vetores de 64, em modo Overwrite) grava os vetores que `comparacao_constelacao.py` lê. O Wireshark Connector e o File Sink do pcap estão no flowgraph mas desativados; ficam para a próxima semana.

![[Figura 1 – Flowgraph week_05_rx.grc: deteção, sincronização e FFT (parte 1)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_rx_flowgraph_pt1.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_rx_flowgraph_pt1.png)

*Figura 1 – Flowgraph `week_05_rx.grc`: deteção, sincronização e FFT (parte 1), ficheiro: `week05_rx_flowgraph_pt1.png`.*

![[Figura 2 – Flowgraph week_05_rx.grc: equalizador, descodificação, constelação e File Sink dos vetores (parte 2)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_rx_flowgraph_pt2.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_rx_flowgraph_pt2.png)

*Figura 2 – Flowgraph `week_05_rx.grc`: equalizador, descodificação, constelação e File Sink dos vetores (parte 2), ficheiro: `week05_rx_flowgraph_pt2.png`.*

Para os vetores e o log virem da mesma corrida, cada amostra é executada com:

```bash
python3 week_05_rx.py 2>&1 | tee ../data/run_<amostra>.log
```

O File Sink sobrescreve o ficheiro em cada execução, por isso o nome do ficheiro é mudado por amostra (`vetores_sim.bin`, `vetores_s36.bin`, `vetores_s100.bin`, `vetores_s6.bin`).

### 4.2 Constelação na GUI

A Figura 3 mostra a simulação na GUI: o plateau de c[n] está perto de 0,75, acima do threshold de 0,56, e a constelação tem dois aglomerados em I = ±1. As Figuras 4 a 6 mostram as três gravações. O seletor `freq` só altera o valor nominal escrito nas tags (o log da simulação mostra `nominal frequency` = 5,2e9, valor escolhido no seletor e não o do sinal), não o ficheiro.

![[Figura 3 – GUI do week_05_rx com o week01_signal.bin: plateau de c[n] (cima) e constelação (baixo)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/simulacao_week01.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/simulacao_week01.png)

*Figura 3 – GUI do `week_05_rx` com o `week01_signal.bin`: plateau de c[n] (cima) e constelação (baixo), ficheiro: `simulacao_week01.png`.*

![[Figura 4 – GUI do week_05_rx com o Sample1_20MHz_Channel36.bin: plateau de c[n] (cima) e constelação (baixo)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/simulacao_sample36.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/simulacao_sample36.png)

*Figura 4 – GUI do `week_05_rx` com o `Sample1_20MHz_Channel36.bin`: plateau de c[n] (cima) e constelação (baixo), ficheiro: `simulacao_sample36.png`.*

![[Figura 5 – GUI do week_05_rx com o Sample2_20MHz_Channel6.bin: plateau de c[n] (cima) e constelação (baixo)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/simulacao_sample6.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/simulacao_sample6.png)

*Figura 5 – GUI do `week_05_rx` com o `Sample2_20MHz_Channel6.bin`: plateau de c[n] (cima) e constelação (baixo), ficheiro: `simulacao_sample6.png`.*

![[Figura 6 – GUI do week_05_rx com o Sample3_20MHz_Channel100.bin: plateau de c[n] (cima) e constelação (baixo)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/simulacao_sample100.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/simulacao_sample100.png)

*Figura 6 – GUI do `week_05_rx` com o `Sample3_20MHz_Channel100.bin`: plateau de c[n] (cima) e constelação (baixo), ficheiro: `simulacao_sample100.png`.*

- Simulação: BPSK limpo, dois aglomerados em I = ±1 (Figura 3).
- Canal 36: BPSK com pontos dispersos fora dos aglomerados. Não identificámos a causa; podem ser tramas QPSK ou ruído (Figura 4).
- Canal 6: nuvem sem estrutura, com mistura de tramas e modulações (Figura 5).
- Canal 100: grelha 16-QAM nítida, com níveis em cerca de ±0,32 e ±0,95 (Figura 6).

Estas imagens são instantâneas e o sumidouro mistura todas as tramas, por isso servem de ilustração e não de medida. Sobre o canal 100: o artigo [1, secção 2.6] diz que o equalizador só suporta BPSK e QPSK, mas esta versão do código tem quatro estimadores de canal (LS, LMS, Linear Comb, STA) e a Figura 6 mostra a grelha 16-QAM com o LS.

### 4.3 Análise dos vetores gravados após a FFT

O script `comparacao_constelacao.py` lê os vetores de 64 valores e processa cada trama, que no ficheiro aparece como LTS1, LTS2, SIGNAL e N símbolos de dados. Os passos são:

**1. Deteção das tramas:** rajadas de energia (simulação, canais 36 e 100) ou correlação entre LTS1 e LTS2 acima de 0,9 (canal 6, onde a potência das tramas varia muito). Na simulação foram detetadas 771 tramas, o mesmo número do log.

**2. Estimativa de canal:** $H_k = \tfrac{1}{2}(\mathrm{LTS}_1 + \mathrm{LTS}_2)\,L_k$, com $L_k = \pm 1$ a sequência conhecida.

**3. Pilotos equalizados e desmodulados:** $z_k = (X_k / H_k)\,P_k\,p_n$, com $P_k = (+1,\,+1,\,+1,\,-1)$ e $p_n$ a polaridade do símbolo n. A fase comum, o resíduo por piloto, o declive, a ordenada e a fase total aplicada a cada subportadora k são:

$$\varphi_{ref} = \arg \sum_k z_k \qquad (1)$$

$$r_k = \arg\!\left(z_k \, e^{-j\varphi_{ref}}\right) \qquad (2)$$

$$a = \frac{\sum_k k \, r_k}{\sum_k k^2} \qquad (3)$$

$$b = \frac{1}{4}\sum_k r_k \qquad (4)$$

$$\varphi(k) = \varphi_{ref} + b + a\,k \qquad (5)$$

**4. Três versões da constelação:** sem correção (só LTS), fase constante $\left(e^{-j\varphi_{ref}}\right)$ e regressão linear $\left(e^{-j\varphi(k)}\right)$.

**5. EVM** em relação ao ponto ideal mais próximo. Só se aceitam as tramas com EVM do SIGNAL abaixo de 0,5, já que o SIGNAL é sempre BPSK.

Como validação, o teste da polaridade (média de cos da fase dos pilotos, 0,96 na simulação) só dá valores altos com o índice de polaridade certo.

### 4.4 Fase dos pilotos em função de k e regressão por símbolo (simulação)

A fase dos 4 pilotos (Figura 7) é praticamente plana em k, com dispersão de cerca de ±0,3 rad entre pilotos do mesmo símbolo. Os resíduos e as retas de regressão têm declives de ambos os sinais. O declive tem média nula e desvio padrão (rms) de 0,0044 rad/subportadora, constante ao longo da trama (Figura 8). Com o EVM medido, o ruído de fase por piloto é cerca de $\sqrt{\mathrm{EVM}/2} \approx 0{,}14$ rad, o que dá um ruído do declive de $0{,}14/\sqrt{980} \approx 0{,}0045$ ($980 = \sum k^2$ dos 4 pilotos). O declive medido é, portanto, ruído. O |Σ pilotos|/4 fica em 1,00 ± 0,07 em todos os símbolos e nunca se aproxima de 0.

![[Figura 7 – Simulação: fase dos 4 pilotos em função de k (esquerda) e resíduo com a reta de regressão (direita)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_fase_pilotos_vs_k_sim.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_fase_pilotos_vs_k_sim.png)

*Figura 7 – Simulação: fase dos 4 pilotos em função de k (esquerda) e resíduo com a reta de regressão (direita), ficheiro: `week05_fase_pilotos_vs_k_sim.png`.*

![[Figura 8 – Simulação (771 tramas): ordenada total, declive e |Σ pilotos|/4 por símbolo (0 = SIGNAL)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_regressao_por_simbolo_sim.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_regressao_por_simbolo_sim.png)

*Figura 8 – Simulação (771 tramas): ordenada total, declive e \|Σ pilotos\|/4 por símbolo (0 = SIGNAL), ficheiro: `week05_regressao_por_simbolo_sim.png`.*

### 4.5 Constelação com e sem correção (simulação)

Na Figura 9 a correção por pilotos junta os arcos em dois aglomerados, como podemos observar. A fase constante dá EVM 0,044 e a regressão 0,048. No SIGNAL a correção não melhora, sendo 0,040 sem correção contra 0,043 e 0,048. Isto deve-se à proximidade com a LTS: o símbolo quase não tem erro de fase acumulado.

![[Figura 9 – Simulação: constelação dos dados (cima) e do SIGNAL (baixo), sem correção, com fase constante e com regressão](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_comparacao_correcao_pilotos_sim.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_comparacao_correcao_pilotos_sim.png)

*Figura 9 – Simulação: constelação dos dados (cima) e do SIGNAL (baixo), sem correção, com fase constante e com regressão, ficheiro: `week05_comparacao_correcao_pilotos_sim.png`.*

### 4.6 Gravações com os canais 36, 6 e 100

#### Canal 36 (BPSK, 190 tramas, 8 símbolos de dados)

Na Figura 10, a correção por pilotos baixa o EVM dos dados de 0,0185 para 0,0132 com fase constante e para 0,0142 com regressão linear. Sem correção, os dois aglomerados estão alongados na direção de Q. Com a correção ficam achatados e mais largos em I do que em Q, ou seja, o erro que resta é sobretudo de amplitude. No SIGNAL os três valores são quase iguais (0,023; 0,023; 0,024), como na simulação, porque este símbolo está logo a seguir à LTS e quase não acumula erro de fase.

![[Figura 10 – Canal 36: constelação dos dados (cima) e do SIGNAL (baixo), sem correção, com fase constante e com regressão](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_comparacao_correcao_pilotos_s36.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_comparacao_correcao_pilotos_s36.png)

*Figura 10 – Canal 36: constelação dos dados (cima) e do SIGNAL (baixo), sem correção, com fase constante e com regressão, ficheiro: `week05_comparacao_correcao_pilotos_s36.png`.*

Na Figura 11, a ordenada total começa perto de 0,02 rad no SIGNAL, com dispersão de ≈ 0,02 rad. A dispersão entre tramas abre até ≈ 0,1 rad no símbolo 8, e a média sobe de ≈ 0,02 para ≈ 0,05 rad. A deriva é bastante menor do que na simulação (≈ 0,43 rad no símbolo 14), o que é coerente com o EVM sem correção também ser menor. O declive tem média positiva em todos os símbolos, entre ≈ 0,0011 e ≈ 0,0022 rad/subportadora, com dispersão de ≈ 0,001 (rms de 0,0022). Com 190 tramas, uma média desta ordem está acima do erro de estimação, por isso é uma componente sistemática, mas pequena. A regressão não melhora o EVM em relação à fase constante. Uma razão possível é o ruído de estimar um declive por símbolo com só 4 pilotos.

![[Figura 11 – Canal 36: ordenada total, declive e |Σ pilotos|/4 por símbolo](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_regressao_por_simbolo_s36.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_regressao_por_simbolo_s36.png)

*Figura 11 – Canal 36: ordenada total, declive e \|Σ pilotos\|/4 por símbolo, ficheiro: `week05_regressao_por_simbolo_s36.png`.*

Na Figura 12, a fase dos pilotos é pequena (entre ≈ −0,1 e +0,25 rad). Nos quatro exemplos da direita todas as retas têm declive positivo, e o resíduo em k = +21 é positivo em três deles (≈ +0,05 a +0,1 rad), o que é coerente com a média positiva do declive. A dispersão dos pontos em torno das retas (até ≈ 0,07 rad) é comparável à do declive, por isso a linearidade só se vê na média das tramas e não símbolo a símbolo.

![[Figura 12 – Canal 36: fase dos 4 pilotos em função de k (esquerda) e resíduo com a reta de regressão (direita)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_fase_pilotos_vs_k_s36.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_fase_pilotos_vs_k_s36.png)

*Figura 12 – Canal 36: fase dos 4 pilotos em função de k (esquerda) e resíduo com a reta de regressão (direita), ficheiro: `week05_fase_pilotos_vs_k_s36.png`.*

#### Canal 6 (misto, 133 tramas, 2 símbolos de dados)

Na Figura 13, a linha do SIGNAL mostra dois aglomerados em I = ±1, com EVM de 0,100 sem correção, 0,106 com fase constante e 0,112 com regressão. Como no canal 36 e na simulação, a correção não melhora o SIGNAL. Na linha dos dados vários aglomerados aparecem em posições compatíveis com BPSK, QPSK e 16-QAM, e há um aglomerado extra junto da origem. Os EVM de 0,792; 0,798 e 0,804 não são representativos, porque os dados foram avaliados como BPSK num conjunto de tráfego com várias modulações. Visualmente, os aglomerados parecem mais compactos com a correção por pilotos, mas o EVM não o mede nesta amostra. O aglomerado junto da origem vem provavelmente de tramas com menos de 2 símbolos de dados, onde o vetor seguinte é ruído.

![[Figura 13 – Canal 6: constelação dos dados (cima) e do SIGNAL (baixo), sem correção, com fase constante e com regressão](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_comparacao_correcao_pilotos_s6c.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_comparacao_correcao_pilotos_s6c.png)

*Figura 13 – Canal 6: constelação dos dados (cima) e do SIGNAL (baixo), sem correção, com fase constante e com regressão, ficheiro: `week05_comparacao_correcao_pilotos_s6c.png`.*

Na Figura 14, a média da ordenada total fica entre ≈ −0,03 e −0,05 rad. A dispersão entre tramas é de ≈ 0,1 rad no SIGNAL e de ≈ 0,2 rad nos dois símbolos de dados. O declive tem média próxima de 0 e dispersão de ≈ 0,007 no SIGNAL e ≈ 0,01 nos dados (rms de 0,0093), da mesma ordem do ruído esperado para um SIGNAL com EVM de 0,10 (≈ 0,007). O |Σ pilotos|/4 passa de 1,02 no SIGNAL para 0,97 nos dados, e algumas tramas caem para perto de 0, o que é coerente com a hipótese do vetor de ruído. Com apenas dois símbolos de dados não se consegue avaliar a evolução ao longo da trama.

![[Figura 14 – Canal 6: ordenada total, declive e |Σ pilotos|/4 por símbolo](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_regressao_por_simbolo_s6c.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_regressao_por_simbolo_s6c.png)

*Figura 14 – Canal 6: ordenada total, declive e \|Σ pilotos\|/4 por símbolo, ficheiro: `week05_regressao_por_simbolo_s6c.png`.*

Na Figura 15, nos quatro exemplos da direita, dois têm resíduos abaixo de ≈ 0,05 rad e retas quase planas. Os outros dois chegam a ≈ ±0,2 e ≈ −0,4 rad (trama 3901, declive de ≈ −0,012 rad/subportadora). Na figura da esquerda há pilotos com fase de até ≈ ±0,6 rad; é de esperar num conjunto de tramas com SNR e modulações diferentes.

![[Figura 15 – Canal 6: fase dos 4 pilotos em função de k (esquerda) e resíduo com a reta de regressão (direita)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_fase_pilotos_vs_k_s6c.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_fase_pilotos_vs_k_s6c.png)

*Figura 15 – Canal 6: fase dos 4 pilotos em função de k (esquerda) e resíduo com a reta de regressão (direita), ficheiro: `week05_fase_pilotos_vs_k_s6c.png`.*

#### Canal 100 (16-QAM, 147 tramas, primeiros 14 símbolos de dados)

Na Figura 16, sem correção a grelha 16-QAM aparece em anéis, porque cada símbolo está rodado de forma diferente. Com a fase dos pilotos separam-se nitidamente os 16 pontos, com níveis em ≈ ±0,32 e ±0,95. O EVM dos dados baixa de 0,063 para 0,052 com fase constante e fica em 0,055 com regressão. No SIGNAL a regressão é a pior das três (0,051 sem correção, 0,067 com fase constante e 0,087 com regressão), e os aglomerados ficam mais alongados em Q.

![[Figura 16 – Canal 100: constelação dos dados (cima) e do SIGNAL (baixo), sem correção, com fase constante e com regressão](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_comparacao_correcao_pilotos_s100.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_comparacao_correcao_pilotos_s100.png)

*Figura 16 – Canal 100: constelação dos dados (cima) e do SIGNAL (baixo), sem correção, com fase constante e com regressão, ficheiro: `week05_comparacao_correcao_pilotos_s100.png`.*

Na Figura 17, a média da ordenada total é ≈ 0 no SIGNAL e desce para ≈ −0,14 rad no símbolo 14. A dispersão entre tramas cresce de ≈ 0,12 para ≈ 0,4 rad. Ao contrário da simulação, onde a média ficava em 0, aqui há um sentido preferencial da deriva; não identificámos a causa. O declive tem média próxima de 0 e dispersão de ≈ 0,012 constante ao longo da trama (rms de 0,0133, cerca de três vezes o da simulação). O |Σ pilotos|/4 fica em ≈ 1,0 com dispersão de ≈ 0,15 a 0,2, e algumas tramas chegam a valores entre 2,4 e 3,1.

![[Figura 17 – Canal 100: ordenada total, declive e |Σ pilotos|/4 por símbolo](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_regressao_por_simbolo_s100.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_regressao_por_simbolo_s100.png)

*Figura 17 – Canal 100: ordenada total, declive e \|Σ pilotos\|/4 por símbolo, ficheiro: `week05_regressao_por_simbolo_s100.png`.*

Na Figura 18, os pilotos em k = −21, −7 e +7 ficam dentro de ≈ ±0,4 rad, mas o piloto k = +21 tem dispersão muito maior (de ≈ −0,8 a +1,25 rad), com ambos os sinais. No painel da direita, o resíduo em k = +21 chega a ≈ +0,65 rad em três dos quatro exemplos. A fase não é, por isso, linear em k neste canal, e o declive da regressão é arrastado por esse piloto. Uma explicação possível é um desvanecimento seletivo perto de k = +21, que tornaria esse piloto mais ruidoso; não a verificámos.

![[Figura 18 – Canal 100: fase dos 4 pilotos em função de k (esquerda) e resíduo com a reta de regressão (direita)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_fase_pilotos_vs_k_s100.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week05/figures/week05_fase_pilotos_vs_k_s100.png)

*Figura 18 – Canal 100: fase dos 4 pilotos em função de k (esquerda) e resíduo com a reta de regressão (direita), ficheiro: `week05_fase_pilotos_vs_k_s100.png`.*

### 4.7 Resumo dos resultados

EVM calculado como potência (média de \|x − ref\|²), com o ponto de referência da modulação indicada.

| Sinal     | Dados  | Frames | EVM dos dados<br>(sem / constante / regr.) | EVM do SIGNAL<br>(sem / constante / regr.) | Declive rms<br>(rad/subport.) |
| --------- | ------ | ------ | ------------------------------------------ | ------------------------------------------ | ----------------------------- |
| sim       | BPSK   | 771    | 0,110 / 0,044 / 0,048                      | 0,040 / 0,043 / 0,048                      | 0,0044                        |
| canal 36  | BPSK   | 190    | 0,0185 / 0,0132 / 0,0142                   | 0,023 / 0,023 / 0,024                      | 0,0022                        |
| canal 100 | 16-QAM | 147    | 0,063 / 0,052 / 0,055                      | 0,051 / 0,067 / 0,087                      | 0,0133                        |
| canal 6   | misto  | 133    | não aplicável                              | 0,100 / 0,106 / 0,112                      | 0,0093                        |

## 5. Conclusões

Os resultados demonstram a importância da correção de fase através dos pilotos, com melhorias no EVM dos dados de aproximadamente 2,5 vezes na simulação, 1,4 vezes no canal 36 e 1,2 vezes no canal 100. No canal 100, a correção permitiu também uma melhor separação da constelação 16-QAM.

Relativamente aos métodos de correção, verificou-se que a regressão linear da fase dos pilotos não apresentou melhores resultados do que a correção baseada numa fase constante nas quatro fontes analisadas.

A análise dos pilotos revelou uma fase aproximadamente constante ao longo das subportadoras na simulação e no canal 36, enquanto no canal 100 se observou um comportamento menos linear, particularmente no piloto k = +21. A deriva da ordenada ao longo da trama é compatível com um erro residual de frequência do Sync Long, com um desvio padrão de aproximadamente 1 kHz.

No canal 6, devido ao tráfego misto, a deteção por energia não produziu tramas com SIGNAL válido. A deteção por correlação permitiu selecionar 133 tramas válidas entre 4972 candidatas, com um EVM médio do SIGNAL de 0,10. Contudo, o EVM dos dados não é conclusivo, uma vez que foram avaliados com uma única modulação BPSK, apesar da diversidade de modulações presente no canal.

Como limitações, destacam-se a utilização de um número fixo de símbolos de dados por execução, a dependência da deteção relativamente ao tipo de tráfego e a utilização de apenas quatro pilotos por símbolo na estimação da fase.

## 6. Referências

[1] B. Bloessl, M. Segata, C. Sommer, F. Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio", SRIF'13, Hong Kong, agosto de 2013, doi: [[10.1145/2491246.2491248](https://doi.org/10.1145/2491246.2491248)](https://doi.org/10.1145/2491246.2491248).

[2] B. Bloessl, gr-ieee802-11, <https://github.com/bastibl/gr-ieee802-11>, commit ad0598e, ficheiro `lib/frame_equalizer_impl.cc`.

[3] IEEE Std 802.11-2012, "Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications", IEEE, 2012.

[4] S. Coleri, M. Ergen, A. Puri, A. Bahai, "Channel estimation techniques based on pilot arrangement in OFDM systems", IEEE Transactions on Broadcasting, vol. 48, n.º 3, pp. 223–229, setembro de 2002, doi: [[10.1109/TBC.2002.804034](https://doi.org/10.1109/TBC.2002.804034)](https://doi.org/10.1109/TBC.2002.804034).

## 7. Anexo

| Ficheiro | Pasta no repositório |
| -------- | -------------------- |
| `week_05_rx.grc`, `week_05_rx.py` | [[week05/flowgraphs/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/flowgraphs)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/flowgraphs) |
| `comparacao_constelacao.py` (deteção de tramas, equalização, regressão dos pilotos, EVM e figuras) | [[week05/scripts/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/scripts)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/scripts) |
| `pilotos.py`, `ver_vetores.py` (scripts exploratórios de arranque, substituídos por `comparacao_constelacao.py`; não geram resultados deste relatório) | [[week05/scripts/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/scripts)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/scripts) |
| `vetores_sim.bin`, `vetores_s6.bin`, `vetores_s36.bin`, `vetores_s100.bin` e `run_<amostra>.log` | [[week05/data/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/data)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/data) |
| `pilotos_por_trama_<amostra>.csv` | [[week05/notes/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/notes)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/notes) |
| `week05_rx_flowgraph_pt1.png`, `week05_rx_flowgraph_pt2.png` | [[week05/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/figures)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/figures) |
| `simulacao_week01.png`, `simulacao_sample36.png`, `simulacao_sample6.png`, `simulacao_sample100.png` | [[week05/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/figures)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/figures) |
| `week05_fase_pilotos_vs_k_sim.png`, `_s36.png`, `_s6c.png`, `_s100.png` | [[week05/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/figures)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/figures) |
| `week05_regressao_por_simbolo_sim.png`, `_s36.png`, `_s6c.png`, `_s100.png` | [[week05/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/figures)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/figures) |
| `week05_comparacao_correcao_pilotos_sim.png`, `_s36.png`, `_s6c.png`, `_s100.png` | [[week05/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/figures)](https://github.com/up202304464/SDRProject_T01G01/tree/main/week05/figures) |

## Declaração do uso de IA

Em cumprimento das guidelines da cadeira, declara-se o uso de IA na elaboração desta página.

**Ferramenta**: Claude (Anthropic), modelo Claude Sonnet 5.5, através da aplicação web, desde 17/11/2026 até 20/11/2026.

| Tipo de uso                | Como foi usado |
| -------------------------- | -------------- |
| Leitura de código          | Explicação do código de `frame_equalizer_impl.cc`. |
| Planeamento                | Sugestão da estrutura do relatório e do plano de experiências. |
| Scripts                    | Script em Python (`comparacao_constelacao.py`) e comandos para executar os flowgraphs. |
| Revisão da documentação    | Revisão do documento e deteção de erros. |
| Comandos de terminal e git | Comandos para execução e envio para o repositório. |

A pesquisa das fontes, a análise do código, a execução dos flowgraphs e as experiências foram realizadas pelo grupo, com o apoio da IA descrito acima. Todo o conteúdo gerado ou sugerido pela IA foi revisto e validado pelo grupo, que é responsável pelo rigor do que está nesta página.