### Conceitos

Das [(2009)](#1) explica que as propriedades de cursos d’água naturais de resistência ao escoamento causam a atenuação de hidrogramas de cheia durante sua passagem ao longo destes rios. Modelos de deslocamento, ou *routing*, servem para traçar hidrogramas de jusante atenuados a partir de hidrogramas de montante conhecidos. Um exemplo de modelo de translação e abatimento de cheias em canais hidráulicos é o método de Muskingum, desenvolvido por McCarthy [(1938)](#2) para estudar o Rio Muskingum em Ohio, Estados Unidos.

A equação hidrológica de continuidade é expressa por

```math
\begin{equation}
  I - O = \frac{dS}{dt}
\end{equation}
```

em que $`I`$ equivale ao hidrograma de entrada, $`O`$ ao de saída e $`S`$ ao armazenamento junto ao canal. Sua forma expressa em diferenças finitas corresponde a

```math
\begin{equation}
  S_{i + 1} - S_{i} = \left(\Delta t / 2\right) \left[\left(I_{i + 1} + I_{i}\right) - \left(O_{I + 1} + O_{I}\right)\right]
\end{equation}
```

O modelo linear de armazenamento de Muskingum, por outro lado, como apresentado por Das [(2009)](#1), equivale à relação

```math
\begin{equation}
  S = K \left[x \, I + \left(1 - x\right) Q\right]
\end{equation}
```

Nela, $`K`$ representa o tempo médio de deslocamento de uma onda de cheia entre seções de montante e jusante, enquanto $`X`$ representa um fator de peso, ou amortecimento. Unindo o modelo e a equação de continuidade discretizada, têm-se

```math
\begin{align}
  O_{j + 1} &= C_{1} \, I_{j + 1} + C_{2} \, I_{j} + C_{3} \, O_{j}
\end{align}
```

onde

```math
\begin{align}
  C_{1} &= \left(\Delta t - 2 K X\right) / \left[2 K \left(1 - X\right) + \Delta t\right] \\
  C_{2} &= \left(\Delta t + 2 K X\right) / \left[2 K \left(1 - X\right) + \Delta t\right] \\
  C_{3} &= \left[2 K \left(1 - X\right) - \Delta t\right] / \left[2 K \left(1 - X\right) + \Delta t\right]
\end{align}
```

Tradicionalmente, para aplicar o método é necessário calibrar os parâmetros $`K`$ e $`X`$ com séries de hidrogramas conhecidos. Cada um deles possui limites característicos de variação: $`0 \leq X \leq 0.5`$ e $`2X \leq \Delta t/K \leq 2\left(1 - X\right)`$. Para o problema exposto, tais variáveis são conhecidas de antemão, o que contorna a necessidade de uma calibração prévia e demanda a operação unicamente ao modelo SMAP.

#### Referências

<a id="1"><sub>DAS, A. Reverse stream flow routing by using Muskingum models. **Sadhana**, v.34, n.3, 2009.</sub></a><br/>
<a id="2"><sub>MCCARTHY, G. T. The unit hydrograph and flood routing. **Conference of North Atlantic Division**. U. S. Army Corps of Engineers, 1938.</sub></a><br/>
