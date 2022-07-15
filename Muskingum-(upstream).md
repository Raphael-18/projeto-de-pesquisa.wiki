### Conceitos

Uma forma direta de calcular os despachos necessários para suprir as demandas hídricas a jusante de uma barragem após conhecer a contribuição incremental de chuvas futuras é identificar se a vazão prevista com a precipitação supre o mínimo atendimento estipulado em uma seção de controle e caso contrário, descarregar somente o volume de água excedente para o abastecimento. Neste caso, identifica-se uma situação em que o hidrograma de excessos de água necessários, chamados aqui de déficits, é calculado e conhecido a jusante em cada ponto de controle e, a partir dele, deseja-se dimensionar qual hidrograma de montante, de despacho junto aos reservatórios, irá culminar nestes excessos após deixar as barragens e atravessar o curso d’água. Este problema, embora menos comum que o *routing* convencional de montante para jusante, é conhecido e explorado por diversos autores, como Das [(2009)](#4), Badfar *et al*. [(2021)](#1) e Bozorg-Haddad *et al*. [(2018)](#2). Entretanto, Koussis *et al*. [(2012)](#5) alerta que esta inversão de cálculo não constitui um problema bem definido e, consequentemente, erros computacionais de arredondamento ou de dados de entrada são rapidamente amplificados e propagados entre iterações. De fato, Budiawan [(1990)](#3) exemplifica o fenômeno e inclusive justifica seu motivo. Ao tomar o modelo de Muskingum tradicional e rearranjar a igualdade em função de $`I`$, hidrograma de montante, têm-se

```math
\begin{equation}
  I_{i+1} = \frac{O_{i+1}}{C_{1}} - \frac{C_{2}}{C_{1}} \, I_{i} - \frac{C_{3}}{C_{1}} \, O_{i}
\end{equation}
```

Como $`O_{i}`$ e $`O_{i+1}`$ são conhecidos e fixos, seus termos não perpetuam erros. Por outro lado, $`I_{i}`$ e $`I_{i+1}`$ provêm de sucessivos cálculos e estão suscetíveis à herança de erros computacionais. Digamos que $`-C_{2}/C_{1} = x > 1`$. Se em $`t`$ o erro de $`I`$ é $`\Delta I`$,

- em $`t + \Delta t`$ o erro torna-se $`x \Delta t`$
- em $`t + 2 \Delta t`$ o erro torna-se $`x^{2} \Delta t`$
- em $`t + n \Delta t`$ o erro torna-se $`x^{n} \Delta t`$

Budiawan [(1990)](#3) prova que não é possível escolher um passo $`\Delta t`$ em função de $`K`$ e $`X`$ tal que $`\left\lvert-C_{2}/C_{1}\right\rvert \leq 1`$ (exceto para $`X = 0`$, valor pouco provável fisicamente). Em sua tese, ele propõe uma forma alternativa de formular este *routing* para montante: o autor descreve uma técnica de diferenças finitas de primeira ordem que contorna a dificuldade inerente ao problema inicial e produz resultados satisfatórios e coerentes. Primeiramente, é necessário reescrever a equação de continuidade hidrológica como

```math
\begin{equation}
  I_{i} = O_i + \frac{dS}{dt}\rvert_{i}
\end{equation}
```

Por meio de diferenças finitas e um esquema central de dois pontos, a taxa de variação de armazenamento equivale a

```math
\begin{equation}
  \frac{dS}{dt}\rvert_{i}= \frac{\left(S_{i+1} - S_{i-1}\right)}{2 \Delta t}
\end{equation}
```

em que, como é conhecido de Muskingum, $`S = K \left[XI + \left(1 - X \right) O\right]`$. A equação diferencial de continuidade impõe ao problema a formulação de condições de contorno. Deste modo, em $`t = 0`$ assume-se $`I_{0} = O_{0}`$ e $`dS/dt\rvert_{0} = 0`$. De modo semelhante, em $`t =  n-1`$ faz-se

```math
\begin{equation}
  \frac{dS}{dt}\rvert_{n-1} = \frac{S_{n-1} - S_{n-2}}{2 \Delta t}
\end{equation}
```

Dado que o método proposto por Budiawan [(1990)](#3) é iterativo, o autor sugere a fixação de $`I_{0} = O_{0}`$ ao longo de toda a rotina computacional, com um chute inicial de $`I = O`$ para iniciar o algoritmo. Para aprimorar os resultados calculados, incorpora-se ao procedimento um passo de suavização de derivadas, de $`i = 1`$ até $`n - 2`$. Com ele, calcula-se o hidrograma de jusante para os pontos intermediários com uma taxa $`dS/dt^{*}`$, em que

```math
\begin{equation}
  \frac{dS}{dt}\rvert_{i}^{*} = \left(\frac{dS}{dt}\rvert_{i-1}^{*} + 2 \frac{dS}{dt}\rvert_{i} + \frac{dS}{dt}\rvert_{i+1}\right) / 4
\end{equation}
```

O critério de parada deste método é a precisão escolhida pelo programador frente às diferenças entre hidrogramas $`I`$ de uma para outra iteração. Conforme Budiawan [(1990)](#3) sugere, termina-se quando em um passo $`k`$,

```math
\begin{equation}
  d_{i} = \left\lvert I_{i}^{k} - I_{i}^{k-1}\right\rvert / I_{I}^{k} \leq 0.001
\end{equation}
```

Por último, a fim de acelerar a estimativa, ou chutes, de hidrogramas de entrada, o mesmo autor introduz um fator de peso $`\alpha`$ que reduz a quantidade de iterações de uma rotina e permite relaxar o passo temporal escolhido ainda respeitando os intervalos de convergência de resultados. Depois de calcular um novo vetor $`I`$ ao final de uma rodada e após confirmar a necessidade de uma repetição, antes de supor um novo valor $`I_{a_{i}}`$ para o hidrograma de entrada pondera-se que

```math
\begin{equation}
  I_{a_{i}} = I_{i}^{k-1} + \left(I_{i}^{k} - I_{i}^{k-1}\right) \alpha
\end{equation}
```

em que $`\alpha`$ é calibrável por tentativa e erro (a adoção de $`\alpha = 0.4`$ leva o método de routing por diferenças finitas a um ótimo com até 20 iterações). O fluxograma de Budiawan [(1990)](#3) elucida a nomenclatura de variáveis e o passo a passo de computação:

<div align="center">[[/images/UR.jpg| height = 1200px]]</div>
<div align="center"><sup><i>Upstream routing</i> por diferenças finitas</sup></div>

#### Referências

<a id="1"><sub>BADFAR, M. *et al*. Reverse Flood Routing in Rivers Using Linear and Nonlinear Muskingum Models. **Journal of Hydrologic Engineering**, v.26, n.6, 2021.</sub></a><br/>
<a id="2"><sub>BOZORG-HADDAD, O. *et al*. Upstream flood pattern recognition based on downstream events. **Environmental Monitoring and Assessment**, v.190, n.5, 2018.</sub></a><br/>
<a id="3"><sub>BUDIAWAN, D. **Numerical approaches to flood routing in rivers**. Master's degree thesis presented to the University of Wollongong, 1990.</sub></a><br/>
<a id="4"><sub>DAS, A. Reverse stream flow routing by using Muskingum models. **Sadhana**, v.34, n.3, 2009.</sub></a><br/>
<a id="5"><sub>KOUSSIS, A. D. *et al*. Reverse flood routing with the inverted Muskingum storage routing scheme. **Natural Hazards and Earth System Sciences**, v.12, n.1, 2012.</sub></a><br/>