<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Projeto SDR – Semana 1</h1>
<p><strong>Sistema OFDM 802.11a</strong> · Grupo T01G01 – Comunicações Digitais</p>
<p><strong>Índice:</strong> <a href="https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#1-ambiente-e-objetivos">1. Ambiente e objetivos</a> · <a href="https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#2-par%C3%A2metros-do-sistema-80211a">2. Parâmetros 802.11a</a> · <a href="https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#3-sec%C3%A7%C3%A3o-21-do-artigo">3. Secção 2.1 do artigo</a> · <a href="https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#4-sec%C3%A7%C3%A3o-22-dete%C3%A7%C3%A3o-das-frames">4. Secção 2.2: deteção das frames</a> · <a href="https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#5-experi%C3%AAncias">5. Experiências</a> · <a href="https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#6-conclus%C3%B5es">6. Conclusões</a> · <a href="https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#7-refer%C3%AAncias">7. Referências</a> · <a href="https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#anexo">Anexo</a></p>
<hr>
<h2>1. Ambiente e objetivos</h2>
<ul>
<li>Pesquisar os parâmetros do sistema OFDM 802.11a e perceber porque existem subportadoras não utilizadas.</li>
<li>Ler e compreender a secção 2.1 do artigo.</li>
<li>Explorar a secção 2.2 do artigo, identificando os blocos que calculam a autocorrelação e a potência, obter o gráfico apresentado na Figura 2 do artigo e explorar o efeito da variável $N_{win}$.</li>
</ul>

Recurso | Detalhe
-- | --
GNU Radio | 3.10.9.2 (gnuradio-config-info --version)
Código de referência | https://github.com/bastibl/gr-ieee802-11/tree/maint-3.10/examples, commit ad0598e4a874f4b8e1f391a1e0323e80df2b34ff (usado só para consulta, não foi alterado) [5]
Sinal utilizado nas experiências | week01_signal.bin: 12 481 536 bytes = 1 560 192 amostras complexas (≈ 78 ms a 20 Msps), gerado em simulação (loopback)


&lt;!-- Imagens: se algum nome de ficheiro em week01/figures/ for diferente, corrige só aqui. --&gt;
</body></html><!--EndFragment-->
</body>
</html># Projeto SDR – Semana 1

**Sistema OFDM 802.11a** · Grupo T01G01 – Comunicações Digitais

**Índice:** [[1. Ambiente e objetivos](https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#1-ambiente-e-objetivos)](#1-ambiente-e-objetivos) · [[2. Parâmetros 802.11a](https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#2-par%C3%A2metros-do-sistema-80211a)](#2-parâmetros-do-sistema-80211a) · [[3. Secção 2.1 do artigo](https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#3-sec%C3%A7%C3%A3o-21-do-artigo)](#3-secção-21-do-artigo) · [[4. Secção 2.2: deteção das frames](https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#4-sec%C3%A7%C3%A3o-22-dete%C3%A7%C3%A3o-das-frames)](#4-secção-22-deteção-das-frames) · [[5. Experiências](https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#5-experi%C3%AAncias)](#5-experiências) · [[6. Conclusões](https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#6-conclus%C3%B5es)](#6-conclusões) · [[7. Referências](https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#7-refer%C3%AAncias)](#7-referências) · [[Anexo](https://claude.ai/chat/7d6c039b-bb4a-471b-8b61-3f4e714786c4#anexo)](#anexo)

---

## 1. Ambiente e objetivos

- Pesquisar os parâmetros do sistema OFDM 802.11a e perceber porque existem subportadoras não utilizadas.
- Ler e compreender a secção 2.1 do artigo.
- Explorar a secção 2.2 do artigo, identificando os blocos que calculam a autocorrelação e a potência, obter o gráfico apresentado na Figura 2 do artigo e explorar o efeito da variável $N_{win}$.

| Recurso | Detalhe |
|---|---|
| GNU Radio | 3.10.9.2 (`gnuradio-config-info --version`) |
| Código de referência | <https://github.com/bastibl/gr-ieee802-11/tree/maint-3.10/examples>, commit `ad0598e4a874f4b8e1f391a1e0323e80df2b34ff` (usado só para consulta, não foi alterado) [5] |
| Sinal utilizado nas experiências | `week01_signal.bin`: 12 481 536 bytes = 1 560 192 amostras complexas (≈ 78 ms a 20 Msps), gerado em simulação (loopback) |

## 2. Parâmetros do sistema 802.11a

### 2.1 Parâmetros OFDM

| Parâmetro | Valor | Obter valor | Fonte |
|---|---|---|---|
| Largura de banda do canal | 20 MHz | Canal 802.11a/g | Artigo, sec. 1 e 3 |
| Taxa de amostragem ($f_s$) | 20 Msps | Amostras I/Q complexas | Artigo, sec. 2.1 |
| Tamanho FFT/IFFT | 64 | 64 amostras | Artigo, sec. 2.4 e 2.6 |
| Espaçamento ($\Delta f$) | 312,5 kHz | $\Delta f = f_s / N_{FFT}$ | Derivado de cálculo |
| Tempo útil $T_{FFT}$ | 3,2 µs | $T_{FFT} = 1 / \Delta f$ | Derivado de cálculo |
| Subportadoras usadas | 52 | 64 − 12 <sup>(1)</sup> | Código `lib/equalizer/ls.cc` |
| Subportadoras de dados | 48 | 52 − 4 <sup>(2)</sup> | Artigo, sec. 2.6 |
| Subportadoras piloto | 4 | $k = \pm 7,\ \pm 21$ <sup>(2)</sup> | Artigo, sec. 2.5; código `lib/equalizer/ls.cc` |
| Subportadoras nulas | 12 | 6 + 5 + 1 <sup>(3)</sup> | Código `lib/equalizer/ls.cc` |
| Banda ocupada | 16,25 MHz | $52 \times \Delta f$ <sup>(4)</sup> | Derivado de cálculo |
| Símbolo OFDM (amostras) | 80 | 16 (CP) + 64 | Artigo, sec. 2.4 |
| Prefixo cíclico | 16 amostras = 0,8 µs | $16 / f_s$ | Artigo, sec. 2.4; derivado de cálculo |
| Duração do símbolo | 4 µs | $80 / f_s$ | Derivado de cálculo |

**Notas:**

1. **Subportadoras usadas = 64 − 12 = 52.** No código o ciclo salta as posições com `(i == 32) || (i < 6) || (i > 58)`. Sobram as posições 6 a 58, que são 53, e uma delas é o DC (i = 32), excluído pelo `continue`. Assim sendo, 53 − 1 = 52, o valor obtido.
2. **Subportadoras de dados = 52 − 4 = 48.** O código trata à parte as posições i = 11, 25, 39 e 53, que são os pilotos. Com k = i − 32 dão k = −21, −7, +7, +21. O artigo dá os totais (48 dados na sec. 2.6 e 2.8, 4 pilotos na sec. 2.5), mas não dá as posições, essas vêm do código.
3. **Subportadoras nulas = 6 + 5 + 1 = 12.** Vêm do `if` do código `lib/equalizer/ls.cc`, onde 6 e 5 eram o número de posições ocupadas pelas bandas de guarda, esquerda e direita, respetivamente, e 1 é a posição da frequência zero (DC), com a posição i = 32. O artigo (sec. 2.6) apenas diz que o bloco remove as subportadoras DC, a guarda e os pilotos. A diferença entre 6 e 5 vem de k ir de −32 a +31: existe k = −32 mas não +32.
4. **Banda ocupada = $52 \times \Delta f$.** As subportadoras com sinal vão de k = −26 a k = +26, que são 52 intervalos de $\Delta f$, onde no meio é vazio devido ao DC.

### 2.2 Subportadoras usadas e não usadas

| Tipo de subportadora | Quantidade | k | Função |
|---|---|---|---|
| Dados | 48 | −26, …, +26 (sem pilotos e DC) | Transportam a informação |
| Pilotos | 4 | −21, −7, +7, +21 | Referência de fase (artigo, sec. 2.5) |
| DC (nula) | 1 | 0 | Evita o offset |
| Guardas (nulas) | 11 | −32, …, −27 e +27, …, +31 | Banda de guarda contra canais vizinhos |

*Fonte: bloco equalizador, código `lib/equalizer/ls.cc` [5].*

As subportadoras não usadas são de dois tipos. As **bandas de guarda**, as posições mais à esquerda e mais à direita da FFT, existem porque o filtro de reconstrução não é ideal e a máscara espectral impõe atenuação fora do canal; sem estas guardas haveria interferência com os canais adjacentes. A **frequência zero (DC)** não é utilizada porque o oscilador local e o conversor geram um offset nessa frequência, que interferiria com a subportadora aí alocada.

### 2.3 Preâmbulo

| Sequência | Duração | Estrutura | Função |
|---|---|---|---|
| STS | $160 / (20 \times 10^6) = 8\ \mu s$ | 16 amostras × 10 repetições | Deteta a frame e o offset de frequência |
| LTS | $160 / (20 \times 10^6) = 8\ \mu s$ | 64 amostras × 2,5 repetições | Alinhamento do símbolo e estimação do canal |

*Fonte: artigo (sec. 2.2 e 2.4), durações derivadas de cálculos.*

## 3. Secção 2.1 do artigo

### 3.1 Estrutura geral

O receptor divide-se em duas partes funcionais: a deteção de tramas (metade superior do flowgraph da Figura 1) e a descodificação de tramas (metade inferior) [1].

### 3.2 Stream tags

O GNU Radio foi concebido inicialmente para processar apenas fluxos de amostras, o que funciona bem para amostras e bits, mas é pouco adequado para transportar informação de controlo e metadados [2]. As *stream tags* foram introduzidas para resolver este problema: anotam o fluxo de amostras com metadados, como a taxa de amostragem, a frequência da portadora ou timestamps [1].

Cada tag está associada a uma amostra concreta, acompanha-a ao longo do flowgraph (apenas no sentido da frente) e é um par chave:valor, em que o valor pode ser de qualquer tipo PMT [2]. A tag é isossíncrona com os dados, ou seja, chega sempre junto da amostra a que se refere. No receptor, as tags sinalizam o início de uma trama OFDM e, mais tarde, o seu comprimento e esquema de codificação [1].

### 3.3 Message passing

O GNU Radio é muito usado para sistemas baseados em pacotes (por exemplo IEEE 802.11 e 802.15), cuja implementação é complexa num ambiente só de fluxos. Por isso foi introduzida a troca de mensagens assíncrona: os blocos trabalham sobre pacotes completos e só passam a processamento por fluxo em etapas específicas da cadeia [1]. Ao contrário das tags, as mensagens não estão ligadas a uma amostra, não têm garantia de quando chegam relativamente aos dados e podem circular também para blocos anteriores (*upstream*) [3].

### 3.4 Tags vs. mensagens

| | Stream tags | Message passing |
|---|---|---|
| Associação | A uma amostra concreta | A nenhuma amostra |
| Direção | Só para a frente | Qualquer direção |
| Uso no receptor | Início, comprimento e codificação do frame | Entrega do payload, descodificação |

Esta distinção justifica as escolhas do receptor: o início da trama é uma tag porque tem de apontar para a amostra exata, enquanto o payload final é uma mensagem porque já é um pacote completo e não depende de posições no fluxo.

### 3.5 Onde estão as tags: previsão pelo artigo

| Bloco | Função | Fonte |
|---|---|---|
| OFDM Sync Short | Marca o início do frame | Artigo, sec. 2.1 e 2.2 |
| OFDM Sync Long | Marca o primeiro símbolo e o índice | Artigo, sec. 2.4 e 2.5 |
| OFDM Equalize Symbols | Usa o índice do símbolo para os pilotos | Artigo, sec. 2.5 |
| OFDM Decode Signal | Cria a tag com codificação e comprimento | Artigo, sec. 2.7 |
| OFDM Decode MAC | Usa essa tag para descodificar | Artigo, sec. 2.7 |

### 3.6 Onde estão as tags: confirmação no código

No código (commit `ad0598e`, pasta `lib/`) usou-se `grep -rn "add_item_tag"`, `grep -rn "get_tags_in"` e `grep -n "pmt::mp\|string_to_symbol"`. Resultados completos nos anexos: [`[tags_criadas.txt](https://github.com/up202304464/SDRProject_T01G01/blob/main/week01/notes/tags_criadas.txt)`](https://github.com/up202304464/SDRProject_T01G01/blob/main/week01/notes/tags_criadas.txt) e [`[tags_lidas.txt](https://github.com/up202304464/SDRProject_T01G01/blob/main/week01/notes/tags_lidas.txt)`](https://github.com/up202304464/SDRProject_T01G01/blob/main/week01/notes/tags_lidas.txt).

| Bloco | Cria | Lê | Tags |
|---|---|---|---|
| `sync_short.cc` | Sim (l. 146) | Não | Cria `wifi_start` (l. 143) |
| `sync_long.cc` | Sim (l. 132) | Sim (l. 77) | Cria `wifi_start` (l. 134) |
| `frame_equalizer_impl.cc` | Sim (l. 241) | Sim (l. 137) | Lê `wifi_start`; cria `frame bytes`, `encoding`, `snr`, `nominal frequency`, `frequency offset`, `beta`, `csi` (l. 222–236) |
| `decode_mac.cc` | Não | Sim (l. 64) | Usa `frame bytes` e `encoding` (l. 82, 84); publica uma mensagem na porta `out` (l. 159) |

### 3.7 VOLK

Para suportar taxas de amostragem de 20 Msps (802.11a/g) e 10 Msps (802.11p) em tempo real, o receptor usa a VOLK (*Vector-Optimized Library of Kernels*) [1], [4]. Esta biblioteca disponibiliza as funções de processamento de sinal mais comuns usando instruções SIMD, que operam sobre vetores de dados em vez de valores isolados, acelerando o processamento de forma considerável [1].

A VOLK escolhe automaticamente a implementação mais rápida para o processador onde corre. O utilitário `volk_profile` testa todas as implementações disponíveis e guarda a melhor em `~/.volk/volk_config` [4].

**Experiência:** correu-se `volk_profile` no sistema (WSL). Kernels correspondentes aos blocos da cadeia de deteção (associação por nome, a confirmar):

| Função VOLK | Alinhada / não alinhada | Bloco do flowgraph |
|---|---|---|
| `volk_32fc_x2_multiply_32fc` | `u_avx2_fma` / `u_avx2_fma` | Multiply |
| `volk_32fc_conjugate_32fc` | `a_sse3` / `u_sse3` | Complex Conjugate |
| `volk_32fc_magnitude_32f` | `a_sse` / `u_sse3` | Complex to Mag |
| `volk_32fc_magnitude_squared_32f` | `a_sse` / `u_avx` | Complex to Mag^2 |
| `volk_32f_x2_divide_32f` | `a_avx` / `u_avx` | Divide |

Ganho da melhor versão face à genérica, com três funções do [`[volk_profile.txt](https://github.com/up202304464/SDRProject_T01G01/blob/main/week01/notes/volk_profile.txt)`](https://github.com/up202304464/SDRProject_T01G01/blob/main/week01/notes/volk_profile.txt):

| Função | Generic | Melhor | Ganho |
|---|---|---|---|
| `volk_32fc_index_max_16u` | 223,6 ms | 39,7 ms (`a_avx2_variant_1`) | ≈ 5,6× |
| `volk_32fc_32f_dot_prod_32fc` | 233,1 ms | 65,5 ms (`a_avx`) | ≈ 3,6× |
| `volk_32fc_x2_dot_prod_32fc` | 171,0 ms | 107,8 ms (`a_avx`) | ≈ 1,6× |

## 4. Secção 2.2: deteção das frames

### 4.1 Equações

As equações (1) a (3) são as da secção 2.2 do artigo [1], que adota o algoritmo de deteção [6]. Usam o período da STS (*lag* de 16 amostras) e uma janela de $N_{win}$ amostras:

$$
a[n] = \sum_{k=0}^{N_{win}-1} s[n+k]\,\overline{s[n+k+16]} \qquad (1)
$$

$$
p[n] = \sum_{k=0}^{N_{win}-1} s[n+k]\,\overline{s[n+k]} \qquad (2)
$$

$$
c[n] = \frac{\lvert a[n] \rvert}{p[n]} \qquad (3)
$$

Em que $s[n]$ é a amostra complexa (I/Q) na posição $n$, $\bar{s}$ o seu conjugado e $N_{win}$ o comprimento da janela. O somatório é uma média móvel (sem dividir por $N_{win}$) e funciona como filtro passa-baixo; corresponde ao bloco Moving Average com *Scale* = 1. A divisão por $p[n]$ torna $c[n]$ independente do nível do sinal.

Durante a STS o sinal repete-se de 16 em 16 amostras, por isso $s[n+k]\,\overline{s[n+k+16]}$ é real e positivo e os termos da janela somam-se no mesmo sentido, dando $c[n] \approx 1$. Fora da STS as fases são aleatórias e cancelam-se, e $c[n]$ fica perto de 0. Um patamar de $c[n]$ perto de 1 indica, portanto, o início de uma trama.

### 4.2 Blocos que calculam a autocorrelação e a potência

| Cálculo | Blocos (pela ordem do sinal) | Equação |
|---|---|---|
| Autocorrelação $a[n]$ | Delay (16) → Complex Conjugate → Multiply (com o sinal original) → Moving Average (48) | (1) |
| Módulo de $a[n]$ | Complex to Mag | $\lvert a[n] \rvert$ em (3) |
| Potência $p[n]$ | Complex to Mag^2 → Moving Average (`window_size + 16` = 64) | (2) |
| Coeficiente $c[n]$ | Divide (in0 = $\lvert a \rvert$, in1 = $p$) | (3) |
| Decisão | WiFi Sync Short (entrada `cor`; limiar 560m, Min Plateau 2) | Limiar / estabilização |

![[Figura 1 – Cadeia de deteção de frames em wifi_phy_hier.grc](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/blocos_deteccao.png)][fig-deteccao]

*Figura 1 – Cadeia de deteção de frames em `wifi_phy_hier.grc`.*

Como podemos ver na Figura 1, nos blocos Delay 16, Complex Conjugate, Multiply, Moving Average (48) e Complex to Mag temos a autocorrelação $a[n]$. A potência $p[n]$ está no Complex to Mag^2 e no Moving Average (64). O Divide dá o coeficiente $c[n]$ e o WiFi Sync Short decide se começou uma frame.

### 4.3 Diferença entre o artigo [1] e o código atual

| | Artigo | Código atual |
|---|---|---|
| Fonte do sinal | USRP Source | Pad Source |
| Média | Decimating FIR Filter | Moving Average |
| Janela de autocorrelação | 48 | 48 |
| Janela de potência | Igual ($N_{win}$, eq. 2) | `window_size + 16` |
| Limiar | 800m (Figura 1 [1]) | 560m |
| Delay do Sync Long | 240 | 320 |
| Nome dos blocos | OFDM Sync Short/Long | WiFi Sync Short/Long |

## 5. Experiências

### 5.1 Montagem

- `wifi_loopback_copy.grc`, cópia do exemplo `wifi_loopback.grc`. Alterações: *bandwidth* do WiFi PHY Hier = 20e6, *interval* = 10 ms; a saída do Polyphase Arbitrary Resampler também vai para Head (2 000 000 amostras) → File Sink (complex) → `week01_signal.bin`.
- `week_01_autocorr.grc`, cópia da cadeia de deteção com File Source (repeat) → Throttle (20 Msps) → ramos de autocorrelação e potência → Divide → QT GUI Time Sink (512 pontos ≈ 25,6 µs, Y de 0 a 1,2).
- A linha tracejada a 0,5 nos gráficos é o nível de *trigger* do Time Sink, não o limiar 560m do WiFi Sync Short.

![[Figura 2 – Flowgraph week_01_autocorr.grc](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/autocorr_flowgraph.png)][fig-autocorr]

*Figura 2 – Flowgraph `week_01_autocorr.grc`.*

### 5.2 Obter a Figura 2 do artigo: $N_{win} = 48$

![[Figura 2 do artigo reproduzida com N_win = 48](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/Fig2_Nwin48.png)][fig-nwin48]

Observa-se o patamar de $c \approx 1$ durante a STS (cerca de 8 µs), uma subida gradual no início (efeito da janela) e $c \approx 0{,}05$–$0{,}2$ fora do patamar, abaixo do limiar de 0,56.

### 5.3 Efeito de $N_{win}$

É sempre a mesma gravação e a mesma escala; apenas muda o `window_size` (em ambos os Moving Average). A gravação é `week01_signal.bin` e a escala é Y de 0 a 1,2 e ≈ 25,6 µs. Quanto maior a janela, mais amostras entram na média, o que reduz o ruído de $c[n]$ fora da frame, mas torna a subida e a descida do patamar mais lentas (em $N_{win}$ amostras: 0,4 µs com 8 e 4,8 µs com 96).

| $N_{win} = 8$ | $N_{win} = 16$ | $N_{win} = 32$ |
|:-:|:-:|:-:|
| ![[N_win = 8](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/Nwin08.png)][fig-nwin08] | ![[N_win = 16](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/Nwin16.png)][fig-nwin16] | ![[N_win = 32](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/Nwin32.png)][fig-nwin32] |

| $N_{win} = 64$ | $N_{win} = 96$ |
|:-:|:-:|
| ![[N_win = 64](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/Nwin64.png)][fig-nwin64] | ![[N_win = 96](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/Nwin96.png)][fig-nwin96] |

Observações lidas nos gráficos:

- **$N_{win} = 8$:** patamar irregular e ruído elevado fora dele, com picos acima de 0,5 antes e depois do patamar; risco claro de falsas deteções.
- **$N_{win} = 16$:** patamar mais limpo, mas ainda com picos de ruído (até cerca de 0,65) fora dele.
- **$N_{win} = 32$ a $48$:** patamar quase plano em $c \approx 1$; ruído baixo (abaixo de cerca de 0,27 em 32 e de 0,2 em 48).
- **$N_{win} = 64$ e $96$:** ruído ainda menor, mas a subida é mais lenta e o patamar fica mais "arredondado" (em 96 só atinge $c \approx 1$ durante um intervalo curto).

Com uma janela pequena a resposta é mais rápida, mas também mais ruidosa; com uma janela maior o ruído é mais baixo, mas o início do patamar é mais atrasado.

### 5.4 Janelas diferentes: 48 (autocorrelação) e 64 (potência)

O código original não usa uma janela fixa de 64 para a potência: em `wifi_phy_hier.grc` o Moving Average da potência tem comprimento `window_size + 16`, que dá 64 com `window_size = 48`. Esta experiência reproduz esse valor manualmente (autocorrelação 48, potência 64).

![[N_win = 48 (autocorrelação) e 64 (potência)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/Nwin48_64.png)][fig-nwin48-64]

O patamar fica em $c \approx 0{,}73$, próximo de $48/64 = 0{,}75$: com um sinal periódico, a soma da autocorrelação vale $48 \cdot P$ e a da potência $64 \cdot P$. O patamar fica abaixo de 1 por construção, e não por perda de sinal. Uma explicação possível para o $+16$ é que a janela da potência cobre as $48 + 16$ amostras envolvidas no cálculo da autocorrelação. O limiar do código (560m) está abaixo de 0,75 e acima do ruído ($c \approx 0{,}08$ fora do patamar), pelo que é coerente com este valor.

## 6. Conclusões

Nesta semana estudou-se o sistema OFDM do 802.11a e a deteção de tramas do receptor do artigo [1]. A 20 Msps e com uma FFT de 64 pontos, as subportadoras estão separadas por 312,5 kHz. Das 64 posições, 52 transportam sinal (48 de dados e 4 pilotos) e 12 ficam vazias (guardas e DC). Cada símbolo dura 4 µs, dos quais 0,8 µs são prefixo cíclico, e o preâmbulo dura 16 µs.

Percebeu-se a diferença entre *stream tags* e mensagens e confirmou-se no código onde são criadas e lidas as tags do receptor. A execução do `volk_profile` mostrou que a VOLK escolhe a implementação mais rápida para o processador.

Reproduziu-se a Figura 2 do artigo: $c[n]$ fica perto de 1 durante a STS e baixo fora dela. Uma janela $N_{win}$ maior reduz o ruído, mas torna a subida do patamar mais lenta, e $N_{win} = 48$ é um bom compromisso. No código atual a janela da potência é `window_size + 16`, o que baixa o patamar para cerca de 0,73.

Os valores derivados não foram confrontados com a norma IEEE 802.11. Como próximo passo, propõe-se repetir a análise com as gravações reais fornecidas.

## 7. Referências

[1] B. Bloessl, M. Segata, C. Sommer, F. Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio", SRIF'13, 2013.

[2] GNU Radio Wiki, "Stream Tags", <https://wiki.gnuradio.org/index.php/Stream_Tags> (acedido em 24/10/2026).

[3] GNU Radio Wiki, "Message Passing", <https://wiki.gnuradio.org/index.php/Message_Passing> (acedido em 24/10/2026).

[4] GNU Radio Wiki, "VOLK", <https://wiki.gnuradio.org/index.php/Volk> (acedido em 24/10/2026).

[5] B. Bloessl, gr-ieee802-11, <https://github.com/bastibl/gr-ieee802-11>, commit `ad0598e`.

[6] L. Chia-Horng, "On the design of OFDM signal detection algorithms for hardware implementation", IEEE GLOBECOM 2003, pp. 596–599, San Francisco, CA, dezembro de 2003.

## Anexo

| Ficheiro | Secção | Pasta no repositório |
|---|---|---|
| `wifi_loopback_copy.grc`, `week_01_autocorr.grc` | 5.1 | [`[week01/flowgraphs/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/flowgraphs)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/flowgraphs) |
| `week01_signal.bin` | 1, 5.1 e 5.3 | no `.gitignore` |
| `Fig2_Nwin48.png` | 5.2 | [`[week01/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/figures)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/figures) |
| `Nwin08.png` … `Nwin96.png` | 5.3 | [`[week01/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/figures)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/figures) |
| `Nwin48_64.png` | 5.4 | [`[week01/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/figures)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/figures) |
| `blocos_deteccao.png` | 4.2 | [`[week01/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/figures)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/figures) |
| `autocorr_flowgraph.png` | 5.1 | [`[week01/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/figures)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/figures) |
| `tags_criadas.txt`, `tags_lidas.txt` | 3.6 | [`[week01/notes/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/notes)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/notes) |
| `volk_profile.txt` | 3.7 | [`[week01/notes/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/notes)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week01/notes) |

<!-- Imagens: se algum nome de ficheiro em week01/figures/ for diferente, corrige só aqui. -->

[fig-deteccao]: https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/blocos_deteccao.png
[fig-autocorr]: https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/autocorr_flowgraph.png
[fig-nwin48]: https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/Fig2_Nwin48.png
[fig-nwin08]: https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/Nwin08.png
[fig-nwin16]: https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/Nwin16.png
[fig-nwin32]: https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/Nwin32.png
[fig-nwin64]: https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/Nwin64.png
[fig-nwin96]: https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/Nwin96.png
[fig-nwin48-64]: https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week01/figures/Nwin48_64.png

Declaração de uso de IA

Em cumprimento das guidelines da cadeira, declara-se o uso de IA na elaboração desta página.

Ferramenta: Claude (Anthropic), modelo Claude Sonnet 5.5, através da aplicação web, entre 19 e 26/10/2026.

<html>
<body>
<!--StartFragment-->
Tipo de uso | Como foi usado
-- | --
Brainstorming | Planeamento da semana e da estrutura da wiki; perguntas teóricas para orientar a pesquisa e a exploração (parâmetros OFDM, autocorrelação, efeito de $N_{win}$); sugestões de experiências adicionais
Melhoria de texto | Revisão do rascunho: deteção de citações desfasadas, gralhas e erros de numeração; correção de uma frase imprecisa e acertos de pontuação
Discussões | Discussão dos resultados das experiências com perguntas orientadoras (ruído fora do patamar, largura do patamar, janelas 48/64)
Código e comandos | Ajuda com comandos e na resolução de problemas do GNU Radio; conversão do Word para Markdown (tabelas, equações em LaTeX, ligações às imagens) e instruções para publicar na Wiki do GitHub
Pesquisa bibliográfica | Apoio na localização de um artigo de referência através do IEEE Xplore

<!--EndFragment-->
</body>
</html>

<p dir="ltr">A pesquisa das fontes, a análise do código, a execução dos flowgraphs e as experiências foram realizadas pelo grupo, com o apoio da IA descrito acima. Todo o conteúdo gerado ou sugerido pela IA foi revisto e validado pelo grupo, que é responsável pelo rigor do que está nesta página.</p><!--EndFragment-->
</body>
</html>
