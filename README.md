# Sterling & Draper: quais categorias de vídeo ficam em alta no YouTube em cada região?

Análise do histórico de vídeos em alta no YouTube, com dashboard no Tableau Public, para apoiar o planejamento de anúncios em vídeo. Projeto do bootcamp de Análise de Dados da TripleTen.

**Dashboard:** [abrir no Tableau Public](https://public.tableau.com/app/profile/alexandre.de.carvalho.silva/viz/shared/FZSHQXCTY)

## Principais resultados
- **Entertainment** é a categoria mais frequente, com **27,9%** dos registros, seguida de People & Blogs, com **13,1%**.
- Nos Estados Unidos, **Music** tem **15,9%**, contra **8,3%** no conjunto das outras regiões.
- **Howto & Style** tem **10,3%** nos Estados Unidos, contra **4,6%** nas outras regiões.
- Na Rússia, quem lidera é **People & Blogs**, com **25,0%**.

## Dados
| Arquivo | Conteúdo |
|---|---|
| `trending_by_time.csv` | 12.343 linhas agregadas por região, data e categoria (`region`, `trending_date`, `category_title`, `videos_count`), de 14/11/2017 a 14/06/2018 |

## Metodologia
1. **Levantamento de requisitos:** o dashboard é destinado a gerentes de planejamento de anúncios em vídeo.
2. **Exploração:** no notebook, verificação de tipos, valores nulos, duplicatas, período, regiões e categorias.
3. **Visualização:** dashboard no Tableau Public a partir do arquivo agregado.
4. **Comparação:** participação de cada categoria na soma de `videos_count`, por região. Um vídeo conta em cada dia em que fica em alta.

## Resultados
![Participação das categorias nos EUA e nas outras regiões](images/categorias_eua_vs_outras.png)

| Região | Categoria líder | Participação | Segunda categoria | Participação |
|---|---|---|---|---|
| Estados Unidos | Entertainment | 24,3% | Music | 15,9% |
| França | Entertainment | 25,2% | People & Blogs | 12,4% |
| Índia | Entertainment | 44,9% | News & Politics | 14,1% |
| Japão | Entertainment | 31,9% | People & Blogs | 15,8% |
| Rússia | People & Blogs | 25,0% | Entertainment | 15,9% |

## Conclusão
Planejar os anúncios por região, em vez de usar uma única lista de categorias. Entertainment é um bom ponto de partida em quatro das cinco regiões; nos Estados Unidos, vale considerar também Music e Howto & Style.

## Limitações
- Os dados medem presença em alta, não visualizações, cliques ou retorno de anúncios.
- O Japão tem apenas 122 dos 205 dias, a partir de 07/02/2018.
- Não há dados de 10 e 11/01/2018 nem de 08 a 13/04/2018.

## Tecnologias
Python · pandas · Tableau Public · Jupyter Notebook

## Como executar
```bash
pip install -r requirements.txt
jupyter notebook analise_trending_youtube.ipynb
```

## Autor
**Alexandre de Carvalho Silva** · [GitHub](https://github.com/AleCS2002)
