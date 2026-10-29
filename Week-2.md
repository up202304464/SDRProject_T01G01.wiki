<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Projeto SDR – Semana 2</h1>
<p><strong>Sistema OFDM 802.11a</strong> · Grupo T01G01 – Comunicações Digitais</p>
<hr>

## 1. Ambiente e objetivos

- Perceber o que faz o bloco OFDM Sync Short e como integra com o cálculo c[n] da Semana 1.
- Compreender o significado dos limiares (`threshold` e `min_plateau`) e das constantes internas do bloco.
- Explorar o efeito de variar os limiares sobre o número de deteções.
- Identificar as limitações da abordagem adotada e demonstrar um caso em que falha (ruído).

| Recurso              | Detalhe                                                                                                                                                              |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| GNU Radio            | 3.10.9.2 (`gnuradio-config-info --version`)                                                                                                                          |
| Código de referência | gr-ieee802-11, commit `ad0598e4a874f4b8e1f391a1e0323e80df2b34ff`, ficheiro `lib/sync_short.cc` (só para consulta, não foi alterado) [2]                              |
| Parâmetros de base   | `samp_rate` = 20 M, `window_size` = 48, `threshold` = 560m (0,56), `min_plateau` = 2                                                                                 |
| Sinal utilizado      | `week01_signal.bin`, o mesmo da semana 1                                                                                                                             |

## 2. Bloco OFDM Sync Short

O artigo descreve o bloco como válvula, recebendo as amostras e os coeficientes de autocorrelação normalizado c[n], se detetar um patamar, deixa passar um número fixo de amostras para o resto da cadeia, caso contrário descarta-as [1]. No código o bloco chama-se `sync_short` e no GNU Radio aparece como WiFi Sync Short.

### 2.1 Entradas e saídas do bloco OFDM Sync Short

| Porta | Tipo    | Ligada a (flowgraph)         | Função                                                                              |
|-------|---------|------------------------------|-------------------------------------------------------------------------------------|
| `in`  | complex | Saída do Delay 16            | Amostras que, estando no estado Copy, são copiadas para a saída                     |
| `abs` | complex | Saída do Moving Average (48) | a[n] complexo, o argumento apenas é utilizado para estimar o desvio da frequência   |
| `cor` | float   | Saída do Divide              | c[n] = \|a[n]\|/p[n], a partir daqui decide-se quando se começa uma frame           |
| `out` | complex | Null Sink                    | Amostras da frame detetada, já com a correção de frequência aplicada                |

O bloco OFDM Sync Short apresenta quatro parâmetros, que se definem no GNU Radio e que o código guarda no início [2]:

| Parâmetro     | Valores nos flowgraphs | Função                                                                                                             |
|---------------|------------------------|--------------------------------------------------------------------------------------------------------------------|
| `threshold`   | 0,56                   | Valor que c[n] tem de ultrapassar para contar como elevado                                                         |
| `min_plateau` | 2                      | Amostras seguidas acima do limiar necessárias antes de declarar uma frame                                          |
| `log`         | Disable                | Estando ativo, regista no logger do GNU Radio uma mensagem por cada deteção [2]                                    |
| `debug`       | Enable                 | Escreve “SHORT Frame!” a cada deteção e “SHORT copied N” a cada chamada do bloco em que copia as amostras [2]      |

### 2.2 Algoritmo: estados Search e Copy

Este bloco é uma máquina de estados que decide amostra a amostra com a entrada `cor`, através do contador `d_plateau`, que conta as amostras seguidas acima do limiar [2].

| Estado | O que faz                                                                                                                                                                                                                                                                                                                                                                                  | Saída                                                   |
|--------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| Search | Cada amostra com `cor` > `threshold` soma 1 a `d_plateau`, uma amostra com `cor` ≤ `threshold` repõe-no a 0. Quando o contador já vale `min_plateau` e chega mais uma amostra acima do limiar (`min_plateau` + 1 seguidas), declara uma frame, e passa a COPY, põe `d_copied` a 0, calcula `d_freq_offset` = arg(`abs`)/16, repõe `d_plateau` a 0 e insere a tag `wifi_start`. | Descarta todas as amostras                              |
| Copy   | Copia cada amostra para a saída, multiplicada por exp(−j · `d_freq_offset` · `d_copied`) (l. 119), e incrementa `d_copied`. Em cada amostra continua a vigiar `cor`, se surgir um novo patamar com `d_copied` > MIN_GAP (l. 105), começa uma nova frame (nova tag, novo desvio, `d_copied` a 0)                                                                                              | Amostras da frame, com o desvio de frequência corrigido |

### 2.3 Saídas: tag `wifi_start` e correção de frequência

**Tag `wifi_start`:** criada em `insert_tag` (Semana 1, secção 3.6). O valor da tag é o desvio de frequência estimado (double) e fica associada à primeira amostra da frame na saída. Como em Search o bloco apenas consome as amostras anteriores às que enviou, a cópia começa nessa amostra, a 3ª acima do limiar, o que é compatível com o “3 sample lag to frame” da Figura 2 do artigo [1].

**Estimação do desvio de frequência:** df = arg(a[n]) / 16. É a mesma ideia da equação (4) do artigo [1], durante a STS, s[n] e s[n+16] só diferem na rotação causada pelo desvio de frequência, por isso o argumento da autocorrelação vale 16 vezes a rotação por amostra. No artigo, a correção da frequência faz-se no Sync Long (sec. 2.3), no código atual faz-se no sync short. Como o `abs` é um Moving Average de 48 amostras, o desvio estima-se com essa janela, e não com toda a STS como na equação (4) do artigo [1].

**Correção:** Em COPY cada amostra é multiplicada por exp(-j · df · `d_copied`), em que `d_copied` conta as amostras desde a deteção. A frame sai, assim, com o desvio de frequência já compensado (equação (5) do artigo [1]).

## 3. Significado dos limiares

### 3.1 Threshold

É o valor acima do qual c[n] é considerado elevado. Como c[n] é normalizado pela potência, não depende do nível absoluto do sinal e o limiar é adimensional. Tem de ficar acima do nível de c[n] fora da frame e abaixo do patamar durante a STS.

Na Semana 1 viu-se que, com a janela da potência a `window_size` + 16 = 64, o patamar fica em c ≈ 0,73–0,75 (≈ 48/64). Isso explica a diferença para o artigo, o limiar de 800m da Figura 1 de [1] estaria acima do patamar do nosso flowgraph, por isso usa-se 560m.

Como a estatística de decisão é normalizada, o limiar não depende da energia do sinal recebido [3]. O desempenho do método de atraso e correlação degrada-se com o SNR baixo [3], o que é compatível com o que se observa na secção 5.3.

### 3.2 Min_plateau

É o número de amostras consecutivas acima do limiar que têm de ser vistas antes de declarar a frame. No código, a frame só é declarada na amostra seguinte, pelo que `min_plateau` = 2 exige 3 amostras seguidas acima de `threshold`, tal como o artigo ("três amostras consecutivas") [1]. Serve para ignorar picos isolados de c[n] causados por ruído, com `min_plateau` = 0 basta uma amostra.

Há também um limite máximo útil, se `min_plateau` for maior do que a duração do patamar acima do limiar, nunca há deteção o que se observa na secção 4.3.

### 3.3 Min_gap e Max_samples

Min_gap e Max_samples não são parâmetros do bloco, ao contrário de `threshold` e `min_plateau` que podem ser mudados sem recompilar, estas são constantes escritas no código (`static const int`) [2], por isso só mudam se editarmos os ficheiros e recompilarmos, daí serem constantes.

| Constante     | Valor            | A 20 Msps |
|---------------|------------------|-----------|
| Min_gap       | 480 amostras     | 24 µs     |
| Max_samples   | 540 × 80 amostras | 2,16 ms   |

**Min_Gap:** Durante a cópia o bloco permanece a olhar para c[n], se aparecer outro patamar, só o aceita como nova frame se já tiverem passado mais de 480 amostras desde a deteção anterior. Sem isto, o próprio patamar da frame atual, que dura cerca de 130 amostras, tal como podemos observar na Figura 6, que é representada com o parâmetro `noise` = 0, podia ser tomado por uma frame nova.

**Max_samples:** Depois de detetar uma frame, o bloco copia sempre 540 × 80 = 43200 amostras para a saída. Considerando a frame mais longa possível, com 540 símbolos, cada um com 80 amostras, dividindo-se em 16 de prefixo cíclico + 64 de dados. A 20 Msps são 2,16 ms, como o bloco não sabe o tamanho exato da frame, e uma frame curta arrasta muito ruído, é imposta uma limitação.

## 4. Efeito dos limiares

### 4.1 Montagem

![[Figura 1 – Flowgraph Sweep](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/sweep_flowgraph.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/sweep_flowgraph.png)

*Figura 1 – Flowgraph Sweep, ficheiro: `sweep_flowgraph.png`.*

O `week_02_sweep.grc` é a cadeia de deteção da Semana 1 (File Source sem repeat → Throttle 20 Msps → autocorrelação e potência → Divide → WiFi Sync Short → Null Sink), com `threshold` e `min_plateau` definidos como blocos Parameter, para os variar sem editar o flowgraph. Corre-se até ao fim do ficheiro e, como o `debug` está ativo, conta-se o número de linhas "SHORT Frame!" escritas no terminal. O QT GUI Time Sink está desativado, é possível observar a montagem na Figura 1.

Todas as medidas usam o mesmo sinal (`week01_signal.bin`). Com o limiar de 560m e `min_plateau` = 2 obtêm-se 772 deteções, valor que se toma como referência nas secções seguintes. O número é apenas um indicador, este não verifica as posições, por exemplo, a `noise` = 4 e 0,4 dá 772, mas podem ser frames perdidas compensadas por falsas.

### 4.2 Threshold Sweep

| Threshold | Nº de deteções | Face à referência (772) |
|-----------|----------------|-------------------------|
| 0,1       | 3074           | × 3,98                  |
| 0,2       | 1677           | × 2,17                  |
| 0,3       | 785            | × 1,02                  |
| 0,4       | 772            | × 1,00                  |
| 0,5       | 772            | × 1,00                  |
| 0,56      | 772            | × 1,00                  |
| 0,65      | 772            | × 1,00                  |
| 0,7       | 772            | × 1,00                  |
| 0,75      | 23             | × 0,03                  |
| 0,8       | 0              | × 0                     |

![[Figura 2 – Nº de deteções em função de threshold](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/gr%C3%A1fico_threshold.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/gr%C3%A1fico_threshold.png)

*Figura 2 – Nº de deteções em função de `threshold` (`min_plateau` = 2), ficheiro: `gráfico_threshold.png`.*

Como podemos observar, através do gráfico da Figura 2, no limiar baixo de 0,1 a 0,3, há mais deteções do que o esperado, até quase 4 vezes o valor de referência. Com o limiar tão baixo o c[n] fora do patamar e durante os dados passa a ultrapassá-lo, e cada frame pode ser declarada várias vezes. Em 0,3 já só há 13 deteções a mais.

Na zona mais estável no gráfico, de 0,4 a 0,7, o número de deteções mantém-se em 772, como é uma margem larga, torna a escolha de 0,56 segura para este sinal sem ruído. Quando o limiar se torna a partir de 0,75, não passa quase nada, o patamar de c[n] sem ruído ronda 0,74 (Figura 6), por isso um limiar acima disso nunca será ultrapassado de forma consistente.

Em [4] as janelas de correlação e de energia têm o mesmo comprimento e, a SNR alto, c[n] ≈ 1. No código, a janela da potência tem `window_size` + 16, o que reduz o patamar para N/(N+16) = 0,75, e daí o limiar de 0,56 e não de 0,8. Que seja essa a razão da escolha dos autores continua a ser uma hipótese.

### 4.3 Min_plateau Sweep

| min_plateau | threshold a 0,2 | threshold a 0,3 | threshold a 0,56 |
|-------------|-----------------|-----------------|------------------|
| 0           | 1960            | 802             | 772              |
| 2           | 1677            | 785             | 772              |
| 5           | 1406            | 777             | 772              |
| 10          | 1130            | 774             | 772              |
| 20          | 878             | 773             | 772              |
| 50          | 772             | 772             | 772              |
| 130         | 772             | 772             | 741              |
| 140         | 772             | 772             | 0                |

![[Figura 3 – Nº de deteções em função de min_plateau](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/gr%C3%A1fico_min_plateau.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/gr%C3%A1fico_min_plateau.png)

*Figura 3 – Nº de deteções em função de `min_plateau` para `threshold` = 0,2, 0,3 e 0,56, ficheiro: `gráfico_min_plateau.png`.*

Como podemos observar na Figura 3, com `threshold` = 0,2, exigir um plateau mais longo remove as deteções falsas, onde descem de 1960 (`min_plateau` = 0) para 878 (20) e chegam a 772 com 50. Um limiar baixo pode, assim, ser compensado por um `min_plateau` maior.

Para `threshold` = 0,3, o efeito é pequeno (802 → 772), porque já há poucas deteções a mais, mas para `threshold` = 0,56, a curva é plana até 50. Com 130 há 741 deteções e com 140 há 0. O patamar acima de 0,56 dura cerca de 130-140 amostras (Figura 6), por isso exigir mais do que isso faz perder as frames, primeiro algumas (741) e depois todas (0).

O `min_plateau` e o `threshold` são, portanto, complementares, mas `min_plateau` tem um teto dado pela duração do patamar acima do limiar. Num sinal limpo e com 0,56, o valor 2 não é crítico (0 a 50 dão o mesmo). A sua utilidade deve aparecer com ruído.

## 5. Limitações e caso de falha

### 5.1 Limitações do desenho

**Limiar fixo e compromisso entre dois erros:** O patamar de c[n] desce com o SNR (secção 5.3), mas o limiar é um valor absoluto. Com ruído suficiente o patamar fica abaixo do limiar e a frame nunca é vista, baixar o limiar recupera frames mas passa a admitir deteções a mais, e o intervalo de limiares que funciona encolhe com o ruído. No artigo [3], é referido que este tipo de método piora com o SNR baixo.

**Patamar limitado pela janela da potência:** Com a janela da potência a `window_size` + 16, o patamar fica em N/(N+16), que é aproximadamente 0,75. Isso impede usar limiares altos, como o 800m do artigo [1] e reduz a margem face ao ruído.

**Decisão só com c[n]:** O bloco testa se a autocorrelação com atraso de 16 é alta, mas não confirma que o padrão seja a STS. Em teoria, um sinal com forte correlação a 16 amostras, como uma portadora contínua, tem o mesmo efeito. O artigo reconhece que um filtro adaptado seria mais robusto, mas custaria 16 multiplicações complexas por amostra, pelo que só o usa mais tarde, no Sync Long [1].

**A cópia não depende do tamanho da frame:** Depois de detetar uma frame, o bloco copia até surgir outra ou até MAX_SAMPLES = 43 200 amostras (540 símbolos), continuando a copiar depois de a frame acabar. O limite de 540 símbolos é superior ao MAX_SYM = 511 de `utils.h`, pelo que o corte de frames longas não é um problema prático.

**Frames sobrepostas:** O artigo apontava que o bloco não detetava uma frame que chegasse durante a cópia, como um CTS logo após um RTS, e sugeria vigiar a autocorrelação durante a cópia [1]. O código atual fá-lo, aceitando uma nova frame após Min_gap = 480 amostras.

### 5.2 Montagem do caso de falha

O `week_02_noise.grc` acrescenta ruído gaussiano ao sinal gravado antes do Throttle: Noise Source (complexa, gaussiana, Amplitude = parâmetro `noise`) → Head → Add, com o File Source na outra entrada. O Head limita o ruído a 1 560 192 amostras (o tamanho do ficheiro), porque a Noise Source não termina sozinha. O resto é igual ao `week_02_sweep.grc` (limiar 560m, `min_plateau` 2). As medições são reproduzíveis: com `noise` = 3,5, mais do que duas execuções deram 608 deteções, pois a seed é fixe (igual a 0).

![[Figura 4 – Flowgraph Noise](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/noise_flowgraph.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/noise_flowgraph.png)

*Figura 4 – Flowgraph Noise, ficheiro: `noise_flowgraph.png`.*

O SNR de cada ponto calcula-se através da seguinte forma:

$$ \text{SNR (dB)} = 10 \cdot \log_{10}\left( \frac{31{,}62}{1 + \text{noise}^2} \right) $$

O 31,62 vem dos parâmetros do loopback usado para gravar o sinal: o slider `snr` estava em 15 dB, o Fast Multiply Const é 5,623 (= 10^(15/20), ganho em amplitude) e o Channel Model tem Noise Voltage = 1. Se a trama transmitida tiver potência 1, a potência do sinal é 5,623² = 31,62 e a do ruído da gravação é 1. Segundo a documentação do GNU Radio, a potência do ruído complexo da Noise Source é amplitude², por isso o ruído somado vale `noise`². É o SNR por amostra a 20 Msps, com ruído branco em toda a banda.

As figuras de c[n] foram geradas em Python sobre o mesmo ficheiro, com ruído complexo gaussiano de potência `noise`² e os parâmetros do flowgraph (janela 48 para a autocorrelação, 64 para a potência, atraso 16, limiar 0,56). O gerador de números aleatórios é diferente do GNU Radio, por isso as curvas são ilustrativas e não coincidem amostra a amostra com a simulação. O script está no Anexo.

### 5.3 Resultado: deteções contra SNR

| noise | SNR (dB) | Nº de deteções |
|-------|----------|----------------|
| 0     | 15,00    | 772            |
| 1     | 11,99    | 772            |
| 1,5   | 9,88     | 772            |
| 2     | 8,01     | 772            |
| 2,5   | 6,40     | 772            |
| 3     | 5,00     | 765            |
| 3,5   | 3,78     | 608            |
| 4     | 2,70     | 256            |
| 5     | 0,85     | 6              |
| 6     | −0,68    | 0              |

![[Figura 5 – Nº de deteções em função do SNR](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/gr%C3%A1fico_noise%28SNR%29.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/gr%C3%A1fico_noise%28SNR%29.png)

*Figura 5 – Nº de deteções em função do SNR (`threshold` = 0,56) ficheiro: `gráfico_noise_SDR.png`.*

Até ao SNR de 6,4 dB o bloco funciona como sem ruído (772). A queda é rápida entre 5 dB (765) e 2,7 dB (256) e com 0,85 dB só se deteta uma fração residual. É o caso de falha: com o mesmo sinal, a mesma configuração e apenas mais ruído, o bloco deixa de ver a maioria das frames.

As figuras de c[n] mostram porquê. Sem ruído, o patamar fica em ≈ 0,74, bem acima do limiar. Com `noise` = 3,5 o pico é ≈ 0,6 e c[n] oscila à volta do limiar. Com `noise` = 4 só toca no limiar no máximo, ≈ 0,56. Já nada o ultrapassa de forma sustentada, e o `min_plateau` exige 3 amostras seguidas.

![[Figura 6 – c[n] com noise = 0](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/c_noise0.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/c_noise0.png)

*Figura 6 – c[n] com `noise` = 0 (SNR = 15 dB): patamar ≈ 0,74, acima do limiar, ficheiro: `c_noise0.png`.*

![[Figura 7 – c[n] com noise = 3,5](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/c_noise3.5.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/c_noise3.5.png)

*Figura 7 – c[n] com `noise` = 3,5 (SNR = 3,78 dB): patamar ≈ 0,6, oscila à volta do limiar, ficheiro: `c_noise3.5.png`.*

![[Figura 8 – c[n] com noise = 4](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/c_noise4.png)](https://raw.githubusercontent.com/up202304464/SDRProject_T01G01/main/week02/figures/c_noise4.png)

*Figura 8 – c[n] com `noise` = 4 (SNR = 2,70 dB): patamar apenas toca no limiar, ficheiro: `c_noise4.png`.*

Estimativa simples (dedução própria). Durante a STS, a autocorrelação com atraso de 16 tem valor médio $N_{win} \cdot P_s$, porque o ruído não se correlaciona, e a janela da potência ($N_{win} + 16$ amostras no código) tem valor médio $(N_{win} + 16) \cdot (P_s + P_n)$.

Substituindo na equação (3) obtém-se

$$ c_{patamar} \approx \left[ \frac{N_{win}}{N_{win} + 16} \right] \cdot \frac{SNR}{1 + SNR} $$

com $SNR = P_s/P_n$ em escala linear. Para janelas iguais, reduz-se a $SNR/(1 + SNR)$, o valor esperado dado em [4]. O modelo usa valores esperados e supõe a STS perfeitamente periódica, por isso não descreve as flutuações de c[n].

| noise | SNR (dB) | Patamar estimado | Deteções | % da referência (772) |
|-------|----------|------------------|----------|-----------------------|
| 0     | 15,00    | 0,73             | 772      | 100 %                 |
| 3     | 5,00     | 0,57             | 765      | 99,1 %                |
| 3,5   | 3,78     | 0,53             | 608      | 78,8 %                |
| 4     | 2,70     | 0,49             | 256      | 33,2 %                |
| 5     | 0,85     | 0,41             | 6        | 0,8 %                 |

A transição ocorre à volta de 4,7 dB (entre 5,0 e 2,7 dB nos dados), e sem ruído dá 0,73, perto dos 0,74 lidos na Figura 6. Com `noise` = 3,5 e 4 o patamar médio estimado já fica abaixo do limiar, mas as flutuações de c[n] fazem com que parte das frames ainda o ultrapasse, o que explica as deteções parciais (608 e 256). É um modelo simplificado, que não tem em conta a estrutura da STS nem o ruído da gravação para além do SNR de 15 dB.

### 5.4 Mitigação: limiar contra ruído

| noise | 0,2  | 0,3 | 0,4 | 0,5 | 0,56 |
|-------|------|-----|-----|-----|------|
| 0     | 1677 | 785 | 772 | 772 | 772  |
| 4     | 1779 | 793 | 772 | 721 | 256  |
| 5     | 1855 | 791 | 751 | 235 | 6    |

Sem ruído, o limiar do código (0,56) está dentro da zona estável (0,4 a 0,7). Com `noise` = 4 (SNR ≈ 2,7 dB), o limiar de 0,56 deteta só 256 das 772 tramas, mas baixá-lo para 0,4 recupera as 772 (721 com 0,5). Com `noise` = 5 (SNR ≈ 0,9 dB), o melhor valor é 751 (0,4), e já nenhum limiar dá 772. Baixar mais não ajuda: com 0,3 o número volta a subir (793 e 791) e com 0,2 chega a 1779 e 1855, mais do dobro das tramas, porque o ruído passa a ultrapassar o limiar.

O intervalo de limiares que dá a contagem igual à de referência, entre os valores testados, sem ruído, estreita-se com o ruído (apenas 0,4 com `noise` = 4) e desaparece com `noise` = 5. Isto é o compromisso do limiar fixo: o ruído desce o patamar e sobe o fundo, e a janela entre os dois fecha-se.

## 6. Conclusões

O OFDM Sync Short é uma válvula de dois estados. Em SEARCH descarta amostras até c[n] ultrapassar `threshold` durante `min_plateau` + 1 amostras seguidas. Em COPY deixa passar MAX_SAMPLES = 43 200 amostras, com o desvio de frequência estimado já corrigido e marcado na tag `wifi_start` [1], [2].

Com o sinal da Semana 1 e `min_plateau` = 2 há uma zona estável de `threshold` entre 0,4 e 0,7 (772 deteções), e o valor de 0,56 fica bem dentro dela. Abaixo de 0,3 surgem deteções a mais e acima de 0,75 o limiar fica acima do patamar de c[n] (≈ 0,74, devido à janela da potência com `window_size` + 16). O `min_plateau` compensa limiares baixos, mas não pode exceder a duração do patamar (≈ 130 amostras com 0,56).

A abordagem falha com ruído: o limiar é fixo e o patamar de c[n] desce com o SNR. Com 0,56 e `min_plateau` = 2, as deteções caem de 772 para 256 com SNR = 2,7 dB e para 6 com 0,85 dB, e uma estimativa simples prevê a transição perto de 4,7 dB.

## 7. Referências

[1] B. Bloessl, M. Segata, C. Sommer, F. Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio", SRIF'13, Hong Kong, agosto de 2013.

[2] B. Bloessl, gr-ieee802-11, [https://github.com/bastibl/gr-ieee802-11](https://github.com/bastibl/gr-ieee802-11), commit `ad0598e`, ficheiro `lib/sync_short.cc`.

[3] S. Wensheng, Z. Yuanyuan, "A Frame Synchronization and Symbol Timing Synchronization Algorithm in Burst OFDM Communication Based on IEEE802.11a", *2009 International Forum on Information Technology and Applications (IFITA)*, pp. 190–193, 2009, doi: 10.1109/IFITA.2009.308.

[4] T. M. Schmidl, D. C. Cox, "Low-overhead, low-complexity [burst] synchronization for OFDM", *IEEE ICC 1996*, vol. 3, pp. 1301–1306, 1996.

## Anexo

| Ficheiro                                                      | Secção        | Pasta no repositório                                                                                  |
|---------------------------------------------------------------|---------------|-------------------------------------------------------------------------------------------------------|
| `week_02_threshold.grc`, `week_02_sweep.grc`                  | 4.1           | [`[week02/flowgraphs/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/flowgraphs)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/flowgraphs)  |
| `week_02_noise.grc`, `week_02_noise_gui.grc`                  | 5.2           | [`[week02/flowgraphs/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/flowgraphs)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/flowgraphs)  |
| `varrimento_threshold.csv`                                    | 4.2           | [`[week02/notes/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/notes)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/notes)            |
| `varrimento_minplateau.csv`                                   | 4.3           | [`[week02/notes/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/notes)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/notes)            |
| `varrimento_noise.csv`                                        | 5.3           | [`[week02/notes/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/notes)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/notes)            |
| `varrimento_noise_thr.csv`, `grelha_noise_thr.csv`            | 5.4           | [`[week02/notes/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/notes)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/notes)            |
| `saida_thr056_mp2.txt`, `sync_short_linhas.txt`               | 4.1, 2.2      | [`[week02/notes/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/notes)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/notes)            |
| `c_noise0.png`, `c_noise3.5.png`, `c_noise4.png`              | 5.3           | [`[week02/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/figures)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/figures)        |
| Gráficos do Excel (threshold, min_plateau, SNR)               | 4.2, 4.3, 5.3 | [`[week02/figures/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/figures)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/figures)        |
| Script Python das figuras de c[n] (`fig_c_noise.py`)          | 5.2, 5.3      | [`[week02/scripts/](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/scripts)`](https://github.com/up202304464/SDRProject_T01G01/tree/main/week02/scripts)        |

## Declaração do uso de IA

Em cumprimento das guidelines da cadeira, declara-se o uso de IA na elaboração desta página.

**Ferramenta**: Claude (Anthropic), modelo Claude Sonnet 5.5, através da aplicação web, desde 26/10/2026 até 29/10/2026.

| Tipo de uso                 | Como foi usado                                                                                                                                                         |
|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Leitura de código           | Explicação do funcionamento de `sync_short.cc`, `utils.h` e `ls.cc` com base no código que o grupo colou, incluindo a máquina de estados SEARCH/COPY                  |
| Planeamento                 | Sugestão da estrutura do relatório e do plano de experiências (varrimentos de limiar e `min_plateau`, caso de falha por ruído)                                        |
| Scripts                     | Script em Python (figuras de c[n]) sugeridos pela IA e adaptados pelo grupo.                                                                                           |
| Revisão da documentação     | Revisão do documento e deteção de erros.                                                                                                                               |
| Comandos de terminal e git  | Comandos para execução, contagem de deteções e envio para o repositório                                                                                                |

A pesquisa das fontes, a análise do código, a execução dos flowgraphs e as experiências foram realizadas pelo grupo, com o apoio da IA descrito acima. Todo o conteúdo gerado ou sugerido pela IA foi revisto e validado pelo grupo, que é responsável pelo rigor do que está nesta página.