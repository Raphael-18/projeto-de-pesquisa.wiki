### Conceitos

Uma forma direta de calcular os despachos necessários para suprir as demandas hídricas a jusante de uma barragem após conhecer a contribuição incremental de chuvas futuras é identificar se a vazão prevista com a precipitação supre o mínimo atendimento estipulado em uma seção de controle e caso contrário, descarregar somente o volume de água excedente para o abastecimento. O hidrograma obtido com as previsões meteorológicas é calculável e então conhecido, assim como as mínimas médias diárias por ponto de interesse. Deste modo, o problema delineado envolve dimensionar qual hidrograma de montante, de despacho junto aos reservatórios, irá culminar naquele de jusante após deixar as barragens e atravessar o curso d'água (para suprir déficits hídricos, quando existirem). Em outras palavras, com um hidrograma de *output* em mãos, deseja-se obter o *input* que o gerou através de um *routing* inverso. Embora menos comum que o *routing* convencional de montante para jusante, muitos autores, como Das [(2009)](#3), Badfar *et al.* [(2021)](#1) e Haddad *et al.* [(2018)](#2), analisaram tal situação em estudos passados. Entretanto, entre eles Koussis *et al.* [(2012)](#4) alerta que a simples inversão de cálculo entre $I$ e $O$ não configura um problema bem definido de acordo com o método de Muskingum e, consequentemente, erros computacionais de arredondamento ou de dados de entrada são esperados e rapidamente amplificados e propagados entre iterações numéricas. Para o caso não-linear de primeira ordem, Badfar *et al.* [(2021)](#1) segue conforme Vatankhah [(2014)](#5) e propõe como técnica para inversão de *routing* o algoritmo FORK de Runge-Kutta. De acordo com o autor, após tomar valores para $K'$, $X'$ e $m'$, parte-se para o cálculo de um armazenamento $S_{n - 1}$ a partir de uma certa condição inicial, como $I_{n - 1} = O_{n - 1}$. Posteriormente, quatro parâmetros são necessários para estimar a taxa $dS/dt$:

```math
\begin{align}
  k_{1}' &= \left(\frac{1}{X'}\right) \left[\left(\frac{S_{t}}{K'}\right)^{m'^{-1}} - O_{t}\right] \\
  k_{2}' &= \left(\frac{1}{X'}\right) \left[\left(\frac{S_{t} + 0.5 \Delta t \, k_{1}'}{K'}\right)^{m'^{-1}} - \left(\frac{O_{t} + O_{t - 1}}{2}\right)\right] \\
  k_{3}' &= \left(\frac{1}{X'}\right) \left[\left(\frac{S_{t} + 0.5 \Delta t \, k_{2}'}{K'}\right)^{m'^{-1}} - \left(\frac{O_{t} + O_{t - 1}}{2}\right)\right] \\
  k_{4}' &= \left(\frac{1}{X'}\right) \left[\left(\frac{S_{t} + 1.0 \Delta t \, k_{3}'}{K'}\right)^{m'^{-1}} - O_{t - 1}\right]
\end{align}
```

Com eles, o armazenamento anterior é aferido com

```math
\begin{align}
  S_{t - 1} &= S_{t} - \Delta t \left(\frac{k_{1}' + 2 k_{2}' + 2 k_{3}' + k_{4}'}{6}\right)
\end{align}
```

Para concluir o passo de tempo e obter a ordenada de montante procurada, faz-se

```math
\begin{align}
  I_{t - 1} &= \frac{\left(S_{t} / K'\right)^{m'^{-1}} - (1 - X') O_{t}}{X'}
\end{align}
````

Mediante um hidrograma de saída de $n$ ordenadas, o método é aplicado de $t = n - 1$ a $1$.

#### Referências

<a id="1"><sub>BADFAR, M. *et al*. Reverse Flood Routing in Rivers Using Linear and Nonlinear Muskingum Models. **Journal of Hydrologic Engineering**, v.26, n.6, 2021.</sub></a><br/>
<a id="2"><sub>BOZORG-HADDAD, O. *et al*. Upstream flood pattern recognition based on downstream events. **Environmental Monitoring and Assessment**, v.190, n.5, 2018.</sub></a><br/>
<a id="3"><sub>DAS, A. Reverse stream flow routing by using Muskingum models. **Sadhana**, v.34, n.3, 2009.</sub></a><br/>
<a id="4"><sub>KOUSSIS, A. D. *et al*. Reverse flood routing with the inverted Muskingum storage routing scheme. **Natural Hazards and Earth System Sciences**, v.12, n.1, 2012.</sub></a><br/>
<a id="5"><sub>VATANKHAH, A. R. Evaluation of explicit numerical solution methods of the muskingum model. **Journal of Hydrologic Engineering**, v.19, n.8, 2014.</sub></a><br/>