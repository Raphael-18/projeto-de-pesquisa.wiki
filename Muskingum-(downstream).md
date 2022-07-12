### Conceitos

O método de Muskingum, segundo Collischonn e Dornelles [(2015)](#2), combina a equação de continuidade a uma equação simplificada referente ao armazenamento em um trecho de rio e às vazões de entrada e saída neste trecho. Sucintamente, dado um hidrograma de entrada $`I`$, para obter o de saída $`O`$, faz-se

```math
\begin{align}
	O_{(j + 1)} &= C_{1} \, I_{(j + 1)} + C_{2} \, I_{(j)} + C_{3} \, O_{(j)}
\end{align}
```

onde $`j + 1`$ refere-se a um certo dia, ou passo, e $`j`$ a seu antecessor. Em (1), os coeficientes que acompanham as vazões são

```math
\begin{align}
	C_{1} &= \left(\Delta t - 2 K X\right) / \left[2 K \left(1 - X\right) + \Delta t\right] \\
	C_{2} &= \left(\Delta t + 2 K X\right) / \left[2 K \left(1 - X\right) + \Delta t\right] \\
	C_{3} &= \left[2 K \left(1 - X\right) - \Delta t\right] / \left[2 K \left(1 - X\right) + \Delta t\right]
\end{align}
```

De (2) a (4), $`\Delta t`$ é igual à discretização diária, enquanto $`K`$ estima o tempo de viagem de um pico de cheia (específico para o trecho fluvial analisado) e $`X`$ seu amortecimento. Esta formulação tradicional é chamada neste trabalho de Muskingum de jusante, ou de _downstream_. A diferenciação é necessária pois outro método de Muskingum também foi considerado para a metodologia de projeto, a ser apresentada a seguir. A fim de aferir a melhor regra de operação de barragens que atenda os limites outorgados em portaria, verificou-se que uma possibilidade seria minimizar uma função objetivo que envolvesse o melhor conjunto de despachos para o problema:

```math
\begin{align}
	f &= \min \left\{\sum \left[Q_{\text{prev.} (i)} - Q_{\text{lim.}}\right]^{2} + \sum \left[D_{\text{prev.} (i)} - D_{\text{prev.} (i + 1)}\right]^{2}\right\} \\
	&\text{sujeito a } Q_{\text{prev.}} \geq Q_{\text{lim.}} \text{ e } D_{\text{prev.}} \geq D_{\text{min.}}
\end{align}
```

Entretanto, feito um estudo prévio, esta solução mostrou-se computacionalmente custosa e fortemente limitada ao uso de planilhas eletrônicas. Outra forma de tratar o problema é calcular um conjunto de vazões previstas com o modelo SMAP para cada posto de controle, verificar o atendimento a vazões mínimas e, havendo deficits de atendimento, utilizar uma técnica que possibilite retroceder os hidrogramas de diferenças identificadas. Embora pouco explorada junto à literatura, esta abordagem existe e equivale a um método de Muskingum de jusante para montante, ou de _upstream_. Notavelmente mais simples, ele foi estudado por Budiawan [(1990)](#1) e corresponde a um algoritmo de diferenças finitas de fácil compreensão. A formulação que o autor apresenta para obter hidrogramas de entrada $`I`$ a partir daqueles de saída $`O`$ é dada por

```math
\begin{equation}
	I_{(i)} = Q_{(i)} + dS/dt \rvert_{(i)}
\end{equation}
```

em que cada taxa de variação de armazenamento $`dS/dt`$ é calculada conforme

```math
\begin{equation}
	dS/dt \rvert_{(i)} = \left[S_{(i + 1)} - S_{(i)}\right] / 2 \Delta t
\end{equation}
```

e os armazenamentos $`S`$ passo-a-passo correspondem a

```math
\begin{equation}
	S = K \left[x \, I + \left(1 - x\right) Q\right]
\end{equation}
```

#### Referências

<a id="1"><sub>BUDIAWAN, D. **Numerical approaches to flood routing in rivers**. Tese de mestrado apresentada à Universidade de Wollongong, 1990.</sub></a><br/>
<a id="2"><sub>COLLISCHONN, W.; DORNELLES, F. **Hidrologia para engenharia e ciências ambientais**. ABRH, 2015.</sub></a><br/>
