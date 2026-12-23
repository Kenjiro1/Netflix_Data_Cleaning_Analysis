## Dicionário de Dados - Netflix

Este dicionário de dados apresenta a descrição das variáveis presentes
no conjunto de dados da Netflix, incluindo seus tipos, significados
e exemplos de valores.

| Coluna | Tipo de dado | Descrição | Exemplos |
|---|---|---|---|
| `show_id` | String | Identificador único de cada registro no conjunto de dados. | s1, s3, s6 |
| `type` | String | Tipo de conteúdo disponibilizado na plataforma. | Movie, TV Show |
| `title` | String | Título do filme ou série. | Midnight Mass, Ganglands |
| `director` | String | Nome do diretor ou dos diretores responsáveis pela produção. | Mike Flanagan |
| `country` | String | País ou países associados à produção do conteúdo. | Brazil, United States |
| `date_added` | String (Data) | Data em que o conteúdo foi adicionado ao catálogo da Netflix. | 9/25/2021 |
| `release_year` | Inteiro | Ano de lançamento original do conteúdo. | 2020, 2021, 1993 |
| `rating` | String | Classificação indicativa do conteúdo. | PG-13, TV-MA, R |
| `duration` | String | Duração dos filmes em minutos ou quantidade de temporadas das séries. | 90 min, 1 Season |
| `listed_in` | String | Gêneros ou categorias associados ao conteúdo. | Documentaries, Comedies |

### Observações

- **Valores ausentes:** algumas colunas, como `director` e `country`,
  apresentam o valor `Not Given`, indicando informações não fornecidas.

- **Datas:** a coluna `date_added` está armazenada como String,
  sendo recomendada sua conversão para o formato datetime.

- **Duração:** a coluna `duration` possui unidades diferentes:
  minutos para filmes e temporadas para séries.

- **Categorias:** a coluna `listed_in` pode apresentar múltiplas
  categorias em um mesmo registro, separadas por vírgulas.

- **Identificadores:** a coluna `show_id` possui 8.790 valores únicos,
  enquanto `title` apresenta 8.787 títulos distintos.


## Negócios
### Dicionário de Classificações - Rating

A coluna `rating` representa a classificação indicativa dos conteúdos
disponibilizados na Netflix.

Essas classificações indicam a adequação dos filmes e séries
a diferentes faixas etárias, considerando fatores como violência,
linguagem, conteúdo sexual e outros temas sensíveis.

| Classificação | Significado | Descrição |
|---|---|---|
| `G` | General Audiences | Conteúdo apropriado para todas as idades. |
| `PG` | Parental Guidance Suggested | Recomenda-se orientação dos responsáveis. |
| `PG-13` | Parents Strongly Cautioned | Alguns conteúdos podem ser inadequados para menores de 13 anos. |
| `R` | Restricted | Menores de 17 anos precisam estar acompanhados por um responsável adulto. |
| `NC-17` | Adults Only | Não admite espectadores de 17 anos ou menos. |
| `TV-Y` | All Children | Conteúdo destinado a crianças pequenas. |
| `TV-Y7` | Directed to Older Children | Conteúdo destinado a crianças a partir de 7 anos. |
| `TV-Y7-FV` | Fantasy Violence | Conteúdo para crianças a partir de 7 anos, com violência fantasiosa. |
| `TV-G` | General Audience | Conteúdo televisivo adequado ao público geral. |
| `TV-PG` | Parental Guidance Suggested | Recomenda-se orientação dos responsáveis. |
| `TV-14` | Parents Strongly Cautioned | Conteúdo que pode ser inadequado para menores de 14 anos. |
| `TV-MA` | Mature Audience Only | Conteúdo destinado ao público adulto. |
| `NR` | Not Rated | Conteúdo não classificado. |
| `UR` | Unrated | Conteúdo sem classificação atribuída. |

## Observações

- As classificações `G`, `PG`, `PG-13`, `R` e `NC-17`
  são utilizadas principalmente para filmes.

- As classificações iniciadas por `TV-` são utilizadas
  principalmente para programas e séries de televisão.

- `NR` e `UR` indicam conteúdos sem classificação indicativa
  atribuída ou informada.

- As classificações seguem sistemas utilizados nos Estados Unidos
  e não correspondem diretamente às classificações indicativas brasileiras.

- A coluna possui 14 classificações distintas no conjunto de dados analisado.
## Meta-análise


## Análise Exploratoria


## Data Cleaning

## Preprocessing

## Model training

## Model evaluation

## Interface