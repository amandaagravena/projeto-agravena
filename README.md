
<!-- README.md is generated from README.Rmd. Please edit that file -->

## INTEGRAÇÃO DE MODELOS DE APRENDIZADO DE MÁQUINA PARA ANÁLISE DE ANOMALIAS DE XCO<sub>2</sub> e XCH<sub>4</sub> NA ZONA COSTEIRA BRASILEIRA

<!-- badges: start -->

<!-- badges: end -->

### 👨‍🔬 Autores

- **Amanda de Oliveira Gravena**\
  Mestranda em Agronomia (Ciência do Solo) - FCAV/Unesp\
  Email: <amanda.gravena@unesp.br>

- **Ms. Witória de Oliveira Araújo**\
  Doutoranda em Agronomia (Ciência do Solo) - FCAV/Unesp\
  Email: <witoria.araujo@unesp.br>

- **Mr. Luís Miguel da Costa**\
  Doutorando em Agronomia (Ciência do Solo) - FCAV/Unesp\
  Email: <lm.costa@unesp.br>

- **Prof. Dr. Alan Rodrigo Panosso**\
  Coorientador — Departamento de Ciências Exatas - FCAV/Unesp\
  Email: <alan.panosso@unesp.br>

#### 🔗 Links para Download dos dados para processamento:

| Descrição do caminho | Link para Download |
|:--:|:--:|
| `data-raw/data-set-xco2-br-002.rds` | ⬇️ [Download](https://drive.google.com/file/d/18zySaPxGiftvGj7hjLvOQ9ZLlTae6RQI/view?usp=drive_link) |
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

# Verificando as primeiras linhas
head(base_agregada)

# Verificando as dimensões da base
dim(base_agregada)
```

``` r
# Verificando a quantidade de valores ausentes em cada variável
colSums(is.na(base_agregada))

# Verificando os anos disponíveis
sort(unique(base_agregada$year))

# Verificando os meses disponíveis
sort(unique(base_agregada$month))

# Verificando os nomes das variáveis
names(base_agregada)

# Verificando as estatísticas gerais das variáveis
summary(base_agregada)
```

``` r

# Contabilizando os valores iguais a zero em cada variável

sapply(
  base_agregada |> select(xco2, sif, ch4, xch4_1, xch4_2),
  function(x) sum(x == 0, na.rm = TRUE)
)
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
```

``` r
sort(unique(base_agregada$year))
```

``` r
# Carregando os arquivos originais
xco2_original <- read_rds("data/xco2-costeiro-terrestre-buffer.rds")

sif_original <- read_rds("data/sif-costeiro-terrestre-buffer.rds")

xch4_1_original <- read_rds("data/xch4-gosat1-costeiro-terrestre-buffer.rds")

xch4_2_original <- read_rds("data/xch4-gosat2-costeiro-terrestre-buffer.rds")

# Verificando os anos disponíveis em cada arquivo
range(xco2_original$year, na.rm = TRUE)
range(sif_original$year, na.rm = TRUE)
range(xch4_1_original$year, na.rm = TRUE)
range(xch4_2_original$year, na.rm = TRUE)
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
