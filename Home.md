### Bem-vindos ao projeto de pesquisa!

Veja os fluxogramas elaborados abaixo:

<div align="center">[[/images/Fluxograma.jpg| height = 700px]]</div>
<div align="center"><sup>Fluxogramas de projeto</sup></div>

Os métodos são descritos em:

- [Calibração de variáveis](https://github.com/Raphael-18/projeto-de-pesquisa/wiki/Calibra%C3%A7%C3%A3o-de-vari%C3%A1veis)
- [Dados utilizados](https://github.com/Raphael-18/projeto-de-pesquisa/wiki/Dados-utilizados)
- [Muskingum (downstream)](https://github.com/Raphael-18/projeto-de-pesquisa/wiki/Muskingum-(downstream))
- [Muskingum (upstream)](https://github.com/Raphael-18/projeto-de-pesquisa/wiki/Muskingum-(upstream))
- [SMAP](https://github.com/Raphael-18/projeto-de-pesquisa/wiki/SMAP)

### Contextualização

A fim de identificar as descargas necessárias para atender as mínimas vazões estipuladas em cada ponto de controle, o modelo inicialmente registra os despachos pretéritos de cada barragem (a partir de uma série histórica pré-definida) e translada tais hidrogramas até a primeira seção de controle encontrada, conforme o método de Muskingum não-linear de escoamento em rios (*downstream*). A partir de vazões e captações observadas, uma separação de parcelas é feita para que os parâmetros de Muskingum sejam calibrados conjuntamente com o módulo hidrológico chuva-vazão SMAP, que utiliza chuvas observadas para ajuste de suas variáveis. A técnica empregada para minimizar as diferenças entre as incrementais de cada processo corresponde a um algoritmo de evolução diferencial. O mesmo procedimento então repete-se entre a primeira e segunda seções; agora, vazões observadas salvas para o primeiro ponto são transladadas até o segundo, onde será feita uma nova separação e calibração de variáveis mediante incrementos de vazão calculados via Muskingum e SMAP. Com o modelo chuva-vazão devidamente ajustado, é necessário adequar os parâmetros de retrocesso de hidrogramas para aplicação junto ao esquema de *routing* reverso de Muskingum (*upstream*). Posteriormente, emprega-se séries de previsões meteorológicas de 7 dias para alimentar o módulo chuva-vazão, retroceder até os reservatórios de origem e comparar os hidrogramas obtidos com as demandas estipuladas via outorga. O despacho necessário que garantirá segurança hídrica a jusante corresponde à maior diferença positiva entre previsto futuro e mínima diária. Para complementar os fluxogramas e traduzir visualmente os processos, segue uma ilustração explicativa:

<div align="center">[[/images/Esquema.jpg| height = 700px]]</div>
<div align="center"><sup>Diagrama-resumo do modelo</sup></div>
