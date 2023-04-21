### Conceitos

Um exemplo de modelo de translação e abatimento de cheias em canais hidráulicos é o método de Muskingum, desenvolvido por McCarthy [(1938)](#2). Para elaborá-lo melhor, seguem algumas considerações.

A equação hidrológica de continuidade é expressa por

```math
\begin{equation}
  I - O = \frac{dS}{dt}
\end{equation}
```

em que $I$ equivale ao hidrograma de entrada, $O$ ao de saída e $S$ ao armazenamento junto ao canal. Sua forma expressa em diferenças finitas corresponde a

```math
\begin{equation}
  S_{i + 1} - S_{i} = \left(\Delta t / 2\right) \left[\left(I_{i + 1} + I_{i}\right) - \left(O_{i + 1} + O_{i}\right)\right]
\end{equation}
```

Vatankhah [(2014)](#3) ressalta que a relação numérica entre um dado escoamento ponderado e o armazenamento fluvial junto ao canal hidráulico é não-linear. De fato, em problemas práticos trabalha-se com hidrogramas de $n$ picos de vazão, notadamente diferentes daqueles estudados em textos didáticos que recomendam o método de Muskingum simplificado, ou linear. Deste modo, o modelo de armazenamento de Muskingum mais apropriado para a pesquisa, apresentado por Chow [(1959)](#1), embora menos tradicional, equivale à relação

```math
\begin{equation}
  S = K \left[X I + \left(1 - X\right) O\right]^{m}
\end{equation}
```

Nela $K$ representa o tempo médio de deslocamento de uma onda de cheia entre seções de montante e jusante, enquanto $X$ equivale a um fator de peso, ou amortecimento, e $m$ é um expoente real não nulo.
    
A fim de obter um hidrograma de saída a partir de um de entrada e, calibradas e devidamente conhecidas as três variáveis $K$, $X$ e $m$ que compõem o modelo, é necessário utilizar uma abordagem numérica que aproxime a equação diferencial de continuidade de primeira ordem. Uma possibilidade neste caso é utilizar o método de Runge-Kutta de quarta ordem, ou FORK (*fourth-order Runge-Kutta method*) Vatankhah [(2014)](#3). Nele primeiramente são assumidos valores para $K$, $X$ e $m$ e, em seguida, um armazenamento $S_{0}$ é calculado a partir de uma condição inicial imposta ($O_{0} = I_{0}$, por exemplo). Então, para obter o armazenamento seguinte $S_{t + 1}$, toma-se a derivada $dS/dt$ por uma inclinação estimada com quatro parâmetros:

```math
\begin{align}
  k_{1} &= -\left(\frac{1}{1 - X}\right) \left[\left(\frac{S_{t}}{K}\right)^{m^{-1}} - I_{t}\right] \\
  k_{2} &= -\left(\frac{1}{1 - X}\right) \left[\left(\frac{S_{t} + 0.5 \Delta t \, k_{1}}{K}\right)^{m^{-1}} - \left(\frac{I_{t} + I_{t + 1}}{2}\right)\right] \\
  k_{3} &= -\left(\frac{1}{1 - X}\right) \left[\left(\frac{S_{t} + 0.5 \Delta t \, k_{2}}{K}\right)^{m^{-1}} - \left(\frac{I_{t} + I_{t + 1}}{2}\right)\right] \\
  k_{4} &= -\left(\frac{1}{1 - X}\right) \left[\left(\frac{S_{t} + 1.0 \Delta t \, k_{3}}{K}\right)^{m^{-1}} - I_{t + 1}\right]
\end{align}
```

Calculados os quatro coeficientes, têm-se que

```math
\begin{align}
  S_{t + 1} &= S_{t} + \Delta t \left(\frac{k_{1} + 2 k_{2} + 2 k_{3} + k_{4}}{6}\right)
\end{align}
```

Para concluir o passo de tempo e obter a ordenada de jusante procurada, faz-se

```math
\begin{align}
  O_{t + 1} &= \frac{\left(S_{t + 1} / K\right)^{m^{-1}} - X I_{t + 1}}{1 - X}
\end{align}
```

Mediante um hidrograma de entrada de $n$ ordenadas, o método é aplicado de $t = 1$ a $n - 1$.

#### Referências

<a id="1"><sub>CHOW, V. T. **Open channel hydraulics**. New York: McGraw-Hill, 1959.</sub></a><br/>
<a id="2"><sub>MCCARTHY, G. T. The unit hydrograph and flood routing. **Conference of North Atlantic Division**. U. S. Army Corps of Engineers, 1938.</sub></a><br/>
<a id="3"><sub>VATANKHAH, A. R. Evaluation of explicit numerical solution methods of the muskingum model. **Journal of Hydrologic Engineering**, v.19, n.8, 2014.</sub></a><br/>