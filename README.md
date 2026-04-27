# ⚽ Scouting de Jogadores — Corinthians

Projeto de análise de dados simulando um processo de scouting para identificar oportunidades de contratação para o Sport Club Corinthians Paulista.

---

## 🎯 Objetivo

Identificar jogadores com perfil técnico adequado às necessidades do time — zagueiros com boa saída de bola e pontas dribladores — dentro de uma faixa de valor de mercado acessível (abaixo de €15 milhões), utilizando dados estatísticos da temporada 2023/24.

> **Nota:** O cenário é fictício e foi criado com fins educacionais para prática de análise de dados.

---

## 🛠️ Ferramentas Utilizadas

- **Python** — linguagem principal
- **Pandas** — manipulação e filtragem dos dados
- **Matplotlib** — visualização dos resultados
- **Google Colab** — ambiente de desenvolvimento
- **Claude (Anthropic)** — assistência no aprendizado e desenvolvimento do projeto

---

## 📁 Estrutura do Projeto

```
scouting-corinthians/
│
├── README.md
├── data/
│   └── football_database_500.xlsx   # Base com 500 jogadores
└── notebooks/
    └── scouting_corinthians.ipynb   # Análise completa
```

---

## 🔍 Metodologia

### 1. Carregamento e Limpeza dos Dados
- Base com **500 jogadores** de 10 ligas diferentes
- Tratamento de valores nulos com preenchimento pela média da coluna

### 2. Critérios de Scouting

**Zagueiros**
| Critério | Valor |
|---|---|
| Valor de mercado | Abaixo de €15 milhões |
| Precisão de passes | Acima de 90% |
| Partidas na temporada | Mínimo de 30 |

**Pontas**
| Critério | Valor |
|---|---|
| Valor de mercado | Abaixo de €15 milhões |
| Média de dribles completos por partida | Acima de 4.5 |
| Partidas na temporada | Mínimo de 30 |

### 3. Visualização
Gráficos de barras comparativos separados por posição, destacando as métricas relevantes para cada função em campo.

---

## 📊 Resultados

A análise retornou **5 jogadores** dentro dos critérios estabelecidos.

### Zagueiros
![Gráfico Zagueiros](imagens/zagueiros.png)

**Jogadores indicados para observação:**
- **Ahmed Hoffmann (20 anos | €9,5M)** — Zagueiro jovem e titular, com 93% de precisão de passes e contrato encerrando em junho de 2024. Possível contratação sem taxa de transferência.
- **Felipe Park (37 anos | €2,5M)** — Perfil de jogador experiente para rotação, com bom aproveitamento de passes mas idade avançada.

### Pontas
![Gráfico Pontas](imagens/pontas.png)

**Jogadores indicados para observação:**
- **Leon Ito (19 anos | €13,5M)** — O mais equilibrado dos três: segundo em dribles, segundo em participações em gols e maior precisão de passe. Alto potencial de valorização.
- **Marcus Sánchez (34 anos | €13,5M)** — Maior número de participações diretas em gols. Jogador mais decisivo do grupo, vale investigação em campo.
- **Tariq Jones (37 anos | €7,5M)** — Líder em dribles completos (128 na temporada), porém com participação mais discreta em gols e assistências. Perfil muito individualista.

---

## ⚠️ Limitações da Análise

- Dados gerados sinteticamente para fins de estudo
- Análise estatística não substitui observação em campo — variáveis como comportamento em vestiário, histórico de lesões e adaptação tática não estão contempladas
- Recomenda-se encaminhar os perfis a um olheiro antes de qualquer decisão

---

## 📈 Próximos Passos

- Adicionar análise de custo-benefício (desempenho por euro investido)
- Incluir dados de partidas para cruzar desempenho individual com resultado coletivo
- Expandir para outras posições de necessidade do elenco

---

## 👤 Autor

Desenvolvido como projeto de portfólio durante aprendizado em análise de dados.
