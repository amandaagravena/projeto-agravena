
<!-- README.md is generated from README.Rmd. Please edit that file -->

## INTEGRAÇÃO DE MODELOS DE APRENDIZADO DE MÁQUINA PARA ANÁLISE DE ANOMALIAS DE XCO<sub>2</sub> e XCH<sub>4</sub> NA ZONA COSTEIRA BRASILEIRA

<!-- badges: start -->

<!-- badges: end -->

### 👨‍🔬 Autores

- **Amanda de Oliveira Gravena**  
  Mestranda em Agronomia (Ciência do Solo) - FCAV/Unesp  
  Email: <amanda.gravena@unesp.br>

- **Ms. Witória de Oliveira Araújo**  
  Doutoranda em Agronomia (Ciência do Solo) - FCAV/Unesp  
  Email: <witoria.araujo@unesp.br>

- **Mr. Luís Miguel da Costa**  
  Doutorando em Agronomia (Ciência do Solo) - FCAV/Unesp  
  Email: <lm.costa@unesp.br>

- **Prof. Dr. Alan Rodrigo Panosso**  
  Coorientador — Departamento de Ciências Exatas - FCAV/Unesp  
  Email: <alan.panosso@unesp.br>

#### 🔗 Links para Download dos dados para processamento:

| Descrição do caminho | Link para Download |
|:--:|:--:|
| `data-raw/data-set-xco2-br-002.rds` | ⬇️ [Download](https://drive.google.com/file/d/1uqWGbahdfezYqhgOYzdCfFN6cB6mnCm_/view?usp=drive_link) |
| `data-raw/df_gosat1_br.rds` | ⬇️ [Download](https://drive.google.com/file/d/1DeSfw9_8bBdmhDuiAJFnRLzoCN3lkKPB/view?usp=sharing) |
| `data-raw/df_gosat2_br.rds` | ⬇️ [Download](https://drive.google.com/file/d/1-fvAQ4ypDF9Umszgg6OZ7Wz25WBD80h4/view?usp=sharing) |
| `data/xco2-brasil-biomas.rds` | ⬇️ [Download](https://drive.google.com/file/d/14Gg3c4tDM_GFOiTgKuXStH8Xrh_Bqbku/view?usp=sharing) |
| `data/xco2-costeiro-terrestre-buffer.rds` | ⬇️ [Download](https://drive.google.com/file/d/11n_b_b-Jto6aV7kGwZxotUuLcG5twk9x/view?usp=sharing) |
| `data/xco2-costeiro-mar.rds` | ⬇️ [Download](https://drive.google.com/file/d/1fBuds1mJ6PiItguulIavZ0G_k_IsfpIr/view?usp=sharing) |
| `data/xco2-costeiro.rds` | ⬇️ [Download](https://drive.google.com/file/d/1mUQ0z-UdIrFAS_mXMdnGcNkkIsl8w4dw/view?usp=sharing) |
| `data/sif-costeiro-terrestre.rds` | ⬇️ [Download](https://drive.google.com/file/d/1c5BOe_qAVX4CVZqvSLB31cnsA74U1HdL/view?usp=sharing) |
| `data/xch4-gosat1-costeiro-terrestre-buffer.rds` | ⬇️ [Download](https://drive.google.com/file/d/1RO0AOZebAYy17I0g1NLBce2hjpqnsjXf/view?usp=sharing) |
| `data/xch4-gosat2-costeiro-terrestre-buffer.rds` | ⬇️ [Download](https://drive.google.com/file/d/15djifMr41HJ15tu4XnzQ4rNCXBWc_URw/view?usp=sharing) |
| `data-raw/base-agregada.rds` | ⬇️ [Download](https://drive.google.com/file/d/1NylTjjzWxVt_E8xhmROd_BNzT8pAbuEN/view) |

#### [Preparo Mapas](https://arpanosso.github.io/projeto-agravena/Docs/preparo-mapas.html)

#### [Dados XCO2](https://arpanosso.github.io/projeto-agravena/Docs/dados-xco2.html)

#### [Dados SIF](https://arpanosso.github.io/projeto-agravena/Docs/SIF.html)

#### [Dados Metano - Gosat1](https://arpanosso.github.io/projeto-agravena/Docs/gosat1.html)

#### [Dados Metano - Gosat2](https://arpanosso.github.io/projeto-agravena/Docs/gosat2.html)

#### [Dados Agregação de Bases](https://arpanosso.github.io/projeto-agravena/Docs/preparo-mapas.html)

``` r

# Carregando os pacotes utilizados no trabalho

library(tidyverse)  # Manipulação, organização e visualização dos dados
library(ggpubr)     # Criação e organização de gráficos
library(terra)     # Manipulação de dados espaciais
library(geobr)     # Dados geográficos do Brasil
library(vegan)     # Análises estatísticas e ecológicas
library(sf)        # Manipulação de dados espaciais vetoriais
library(ggplot2)   # Construção de gráficos
library(rnaturalearth) # Dados geográficos mundiais
library(moments)   # Cálculo de assimetria e curtose
library(lubridate) # Manipulação de datas
library(readr)     # Leitura e gravação de arquivos
```

``` r

# Carregando a base agregada

base_agregada <- read_rds("data-raw/base-agregada.rds")

# Visualizando a estrutura da base
glimpse(base_agregada)
#> Rows: 740,880
#> Columns: 9
#> $ lon    <dbl> -53.5363, -53.5363, -53.5363, -53.5363, -53.5363, -53.5363, -53…
#> $ lat    <dbl> -32.43583, -32.43583, -32.43583, -32.43583, -32.43583, -32.4358…
#> $ year   <int> 2020, 2020, 2020, 2020, 2020, 2020, 2020, 2020, 2020, 2020, 202…
#> $ month  <int> 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 1, 2, 3, 4, 5, 6, 7, 8, …
#> $ xco2   <dbl> 410.4482, 410.6158, 411.6215, 409.7788, 409.2709, 409.3962, 408…
#> $ sif    <dbl> 0.81914934, 0.93163919, 0.54268273, 0.41378042, 0.15505355, 0.1…
#> $ ch4    <dbl> 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, …
#> $ xch4_1 <dbl> 1.704720, 1.724804, 1.730142, 1.683557, 1.696171, 1.723972, 1.6…
#> $ xch4_2 <dbl> NaN, NaN, NaN, NaN, 1.791789, 1.772607, 1.771138, 1.790166, 1.7…

# Verificando as primeiras linhas
head(base_agregada)
#> # A tibble: 6 × 9
#>     lon   lat  year month  xco2   sif   ch4 xch4_1 xch4_2
#>   <dbl> <dbl> <int> <int> <dbl> <dbl> <dbl>  <dbl>  <dbl>
#> 1 -53.5 -32.4  2020     1  410. 0.819     0   1.70 NaN   
#> 2 -53.5 -32.4  2020     2  411. 0.932     0   1.72 NaN   
#> 3 -53.5 -32.4  2020     3  412. 0.543     0   1.73 NaN   
#> 4 -53.5 -32.4  2020     4  410. 0.414     0   1.68 NaN   
#> 5 -53.5 -32.4  2020     5  409. 0.155     0   1.70   1.79
#> 6 -53.5 -32.4  2020     6  409. 0.152     0   1.72   1.77

# Verificando as dimensões da base
dim(base_agregada)
#> [1] 740880      9
```

``` r
# Verificando a quantidade de valores ausentes em cada variável
colSums(is.na(base_agregada))
#>    lon    lat   year  month   xco2    sif    ch4 xch4_1 xch4_2 
#>      0      0      0      0      0   1164      0  74088 259308

# Verificando os anos disponíveis
sort(unique(base_agregada$year))
#> [1] 2020 2021 2022 2023 2024

# Verificando os meses disponíveis
sort(unique(base_agregada$month))
#>  [1]  1  2  3  4  5  6  7  8  9 10 11 12

# Verificando os nomes das variáveis
names(base_agregada)
#> [1] "lon"    "lat"    "year"   "month"  "xco2"   "sif"    "ch4"    "xch4_1"
#> [9] "xch4_2"

# Verificando as estatísticas gerais das variáveis
summary(base_agregada)
#>       lon              lat               year          month      
#>  Min.   :-53.54   Min.   :-33.736   Min.   :2020   Min.   : 1.00  
#>  1st Qu.:-49.14   1st Qu.:-23.736   1st Qu.:2021   1st Qu.: 3.75  
#>  Median :-44.49   Median :-12.886   Median :2022   Median : 6.50  
#>  Mean   :-44.23   Mean   :-13.941   Mean   :2022   Mean   : 6.50  
#>  3rd Qu.:-39.34   3rd Qu.: -2.986   3rd Qu.:2023   3rd Qu.: 9.25  
#>  Max.   :-34.84   Max.   :  4.464   Max.   :2024   Max.   :12.00  
#>                                                                   
#>       xco2             sif                ch4        xch4_1     
#>  Min.   :  0.00   Min.   :-1.20771   Min.   :0   Min.   :1.670  
#>  1st Qu.:  0.00   1st Qu.: 0.00000   1st Qu.:0   1st Qu.:1.705  
#>  Median :  0.00   Median : 0.00000   Median :0   Median :1.720  
#>  Mean   : 12.88   Mean   : 0.01319   Mean   :0   Mean   :1.718  
#>  3rd Qu.:  0.00   3rd Qu.: 0.00000   3rd Qu.:0   3rd Qu.:1.730  
#>  Max.   :415.49   Max.   : 2.70787   Max.   :0   Max.   :1.765  
#>                   NA's   :1164                   NA's   :74088  
#>      xch4_2      
#>  Min.   :1.743   
#>  1st Qu.:1.778   
#>  Median :1.787   
#>  Mean   :1.786   
#>  3rd Qu.:1.790   
#>  Max.   :1.822   
#>  NA's   :259308
```

``` r

# Contabilizando os valores iguais a zero em cada variável

sapply(
  base_agregada |> select(xco2, sif, ch4, xch4_1, xch4_2),
  function(x) sum(x == 0, na.rm = TRUE)
)
#>   xco2    sif    ch4 xch4_1 xch4_2 
#> 717605 717604 740880      0      0
```

``` r
# Definindo as faixas de latitude (baseado no arquivo dados-xco2 de agrupamento)

base_agregada <- base_agregada |>
  mutate(
    class_latitude = cut(lat, 115),
    
    latitude_media = (
      as.numeric(sub("\\(([-0-9.]+),.*", "\\1", class_latitude)) +
      as.numeric(sub(".*[,]([-0-9.]+)\\]", "\\1", class_latitude))
    ) / 2
  ) |>
  mutate(
    grupo = case_when(
      latitude_media > 0.37 ~ 1,
      latitude_media > -5.5 ~ 2,
      latitude_media > -20 ~ 3,
      latitude_media > -23.25 ~ 4,
      latitude_media > -28.6 ~ 5,
      TRUE ~ 6
    )
  )

# Conferindo os grupos criados
table(base_agregada$grupo)
#> 
#>      1      2      3      4      5      6 
#>  52020 220980 185820  77640  92160 112260
```

``` r
# Visualizando a distribuição dos grupos latitudinais
ggplot(base_agregada, aes(x = lon, y = lat, color = factor(grupo))) +
  geom_point(size = 0.5) +
  scale_color_discrete(name = "Grupo") +
  labs(
    x = "Longitude",
    y = "Latitude",
    title = "Distribuição espacial dos grupos latitudinais"
  ) +
  theme_minimal()
```

![](README_files/figure-gfm/unnamed-chunk-7-1.png)<!-- -->

``` r
# Função para calcular as estatísticas descritivas
calcular_estatisticas <- function(x) {
  x <- x[!is.na(x)]

  tibble(
    n = length(x),
    media = mean(x),
    mediana = median(x),
    maximo = max(x),
    minimo = min(x),
    desvio_padrao = sd(x),
    variancia = var(x),
    assimetria = moments::skewness(x),
    curtose = moments::kurtosis(x),
    Q1 = quantile(x, 0.25),
    Q2 = quantile(x, 0.50),
    Q3 = quantile(x, 0.75)
  )
}

# Calculando as estatísticas para cada variável
estatisticas_gerais <- base_agregada |>
  summarise(
    across(
      c(xco2, sif, xch4_1, xch4_2),
      list(
        n = ~sum(!is.na(.x)),
        media = ~mean(.x, na.rm = TRUE),
        mediana = ~median(.x, na.rm = TRUE),
        maximo = ~max(.x, na.rm = TRUE),
        minimo = ~min(.x, na.rm = TRUE),
        desvio_padrao = ~sd(.x, na.rm = TRUE),
        variancia = ~var(.x, na.rm = TRUE),
        assimetria = ~moments::skewness(.x, na.rm = TRUE),
        curtose = ~moments::kurtosis(.x, na.rm = TRUE),
        Q1 = ~quantile(.x, 0.25, na.rm = TRUE),
        Q2 = ~quantile(.x, 0.50, na.rm = TRUE),
        Q3 = ~quantile(.x, 0.75, na.rm = TRUE)
      )
    )
  )

estatisticas_gerais
#> # A tibble: 1 × 48
#>   xco2_n xco2_media xco2_mediana xco2_maximo xco2_minimo xco2_desvio_padrao
#>    <int>      <dbl>        <dbl>       <dbl>       <dbl>              <dbl>
#> 1 740880       12.9            0        415.           0               71.5
#> # ℹ 42 more variables: xco2_variancia <dbl>, xco2_assimetria <dbl>,
#> #   xco2_curtose <dbl>, xco2_Q1 <dbl>, xco2_Q2 <dbl>, xco2_Q3 <dbl>,
#> #   sif_n <int>, sif_media <dbl>, sif_mediana <dbl>, sif_maximo <dbl>,
#> #   sif_minimo <dbl>, sif_desvio_padrao <dbl>, sif_variancia <dbl>,
#> #   sif_assimetria <dbl>, sif_curtose <dbl>, sif_Q1 <dbl>, sif_Q2 <dbl>,
#> #   sif_Q3 <dbl>, xch4_1_n <int>, xch4_1_media <dbl>, xch4_1_mediana <dbl>,
#> #   xch4_1_maximo <dbl>, xch4_1_minimo <dbl>, xch4_1_desvio_padrao <dbl>, …
```

``` r
# Criando uma cópia para as análises estatísticas
base_estatistica <- base_agregada |>
  mutate(
    xco2 = na_if(xco2, 0),
    sif = na_if(sif, 0)
  )

# Organizando as variáveis em formato longo
estatisticas_gerais <- base_estatistica |>
  select(xco2, sif, xch4_1, xch4_2) |>
  pivot_longer(
    cols = everything(),
    names_to = "variavel",
    values_to = "valor"
  ) |>
  group_by(variavel) |>
  group_modify(~ calcular_estatisticas(.x$valor)) |>
  ungroup()

# Exibindo a tabela
print(estatisticas_gerais, n = Inf)
#> # A tibble: 4 × 13
#>   variavel      n   media mediana maximo minimo desvio_padrao variancia
#>   <chr>     <int>   <dbl>   <dbl>  <dbl>  <dbl>         <dbl>     <dbl>
#> 1 sif       22112   0.441   0.408   2.71  -1.21        0.266   0.0708  
#> 2 xch4_1   666792   1.72    1.72    1.76   1.67        0.0164  0.000267
#> 3 xch4_2   481572   1.79    1.79    1.82   1.74        0.0110  0.000121
#> 4 xco2      23275 410.    410.    415.   405.          0.982   0.964   
#> # ℹ 5 more variables: assimetria <dbl>, curtose <dbl>, Q1 <dbl>, Q2 <dbl>,
#> #   Q3 <dbl>
```

``` r
sort(unique(base_agregada$year))
#> [1] 2020 2021 2022 2023 2024
```

``` r
# Carregando os arquivos originais
xco2_original <- read_rds("data/xco2-costeiro-terrestre-buffer.rds")

sif_original <- read_rds("data/sif-costeiro-terrestre-buffer.rds")

xch4_1_original <- read_rds("data/xch4-gosat1-costeiro-terrestre-buffer.rds")

xch4_2_original <- read_rds("data/xch4-gosat2-costeiro-terrestre-buffer.rds")

# Verificando os anos disponíveis em cada arquivo
range(xco2_original$year, na.rm = TRUE)
#> [1] 2014 2024
range(sif_original$year, na.rm = TRUE)
#> [1] 2014 2024
range(xch4_1_original$year, na.rm = TRUE)
#> [1] 2015 2026
range(xch4_2_original$year, na.rm = TRUE)
#> [1] 2019 2024
```

``` r
## Ver com o professor: O gosat 2 é muito novo, pegando dados apenas de 2020 para frente. Como fazemos a comparação?
# 
# Se sim, vou substituir no script da base agregada o seguinte: 
#   
#   # Criando a estrutura espacial e temporal da base agregada
# 
# base_agregada <- grid_am_cut |>
#   filter(flag_am) |>
#   select(-flag_am) |>
#   group_by(lon, lat) |>
#   reframe(year = 2014:2026) |>
#   group_by(lon, lat, year) |>
#   reframe(month = 1:12) |>
#   mutate(
#     xco2 = NA_real_,
#     sif = NA_real_,
#     ch4 = NA_real_,
#     xch4_1 = NA_real_,
#     xch4_2 = NA_real_
#   )
```
