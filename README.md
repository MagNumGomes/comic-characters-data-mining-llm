# Mineração de Dados Editoriais de Quadrinhos (Marvel & DC): Similaridade de Perfis e Análise de Outliers com Apoio de LLM

Pipeline completo de **Mineração de Dados e Inteligência Editorial** que combina técnicas clássicas de pré-processamento, engenharia de atributos, detecção estatística de outliers e medidas de similaridade/distância multivariada com interpretação automatizada de indicadores agregados via **API do Google Gemini (`google-genai`)**.

---

## Objetivo da Análise
> *"Quais perfis de personagens da Marvel e da DC apresentam características e trajetórias editoriais mais semelhantes entre si, e quais ativos se comportam como outliers extremos de recorrência (taxa de aparições por ano muito acima do padrão de sua época de criação)?"*

---

## Estrutura do Projeto

```text
├── data/
│   ├── marvel-wikia-data.csv   # Catálogo histórico da Marvel Comics (16.376 registros)
│   └── dc-wikia-data.csv       # Catálogo histórico da DC Comics (6.896 registros)
├── Mineracao_Dados_Editoriais_Marvel_DC_LLM.ipynb
└── README.md
```

---

## Fonte de Dados e Governança (Privacidade / Boas Práticas com LLM)

* **Fonte Oficial:** [FiveThirtyEight Comic Characters Dataset (Kaggle / GitHub)](https://www.kaggle.com/datasets/fivethirtyeight/fivethirtyeight-comic-characters-dataset)
* **Volume Total:** 23.272 registros brutos (16.376 da Marvel e 6.896 da DC) e 13 atributos originais (`page_id`, `name`, `urlslug`, `id`, `align`, `eye`, `hair`, `sex`, `gsm`, `alive`, `appearances`, `first_appearance`, `year`).
* **Privacidade e Governança no Uso da LLM:**
  * A base contém exclusivamente **personagens fictícios** de histórias em quadrinhos, sem qualquer dado pessoal, sensível ou identificável de indivíduos reais.
  * Seguindo boas práticas de arquitetura de dados e privacidade, a LLM **não substitui o processamento estatístico** e **não recebe registros brutos**: apenas um payload JSON contendo estatísticas agregadas (médias, medianas, desvios-padrão, distribuições percentuais e métricas de distância/outliers) é enviado para a API após a conclusão da mineração.

---

## Arquitetura do Pipeline de Mineração de Dados

1. **Saneamento e Tratamento de Valores Ausentes:**
   * Filtragem de registros sem contagem de aparições (`appearances`) ou sem ano de estreia (`year`), consolidando **20.415 registros válidos** (87,7% de retenção).
   * Imputação padronizada (`"Nao Informado"`) para atributos categóricos ausentes (`align`, `id`, `alive`, `sex`).
2. **Engenharia de Atributos (*Feature Engineering*):**
   * `tempo_existencia`: anos decorridos desde o ano de estreia até o ano-base do levantamento (2014).
   * `taxa_aparicoes_anual`: razão entre total de aparições e tempo de existência ($\text{aparições} / \text{tempo\_existencia}$).
   * `log_appearances`: transformação logarítmica $\ln(1 + \text{appearances})$ para estabilização de variância e visualização.
   * `era_quadrinhos`: segmentação histórica em **Era de Ouro** ($\le 1955$), **Era de Prata** ($1956\text{–}1969$), **Era de Bronze** ($1970\text{–}1985$) e **Era Moderna** ($\ge 1986$).
3. **Seleção e Codificação Vetorial:**
   * Exclusão de identificadores e metadados irrelevantes para modelagem geométrica (`page_id`, `urlslug`, `first_appearance`).
   * Codificação numérica binária das dimensões de perfil: editora (`editora_num`), alinhamento moral (`is_heroi`, `is_vilao`, `is_neutro`), regime de identidade (`is_id_secreta`, `is_id_publica`) e status vital (`is_vivo`).
4. **Análise Estatística de Outliers (IQR e Z-Score):**
   * Cálculo do Intervalo Interquartil ($Q_3 + 1.5 \times IQR$) sobre `taxa_aparicoes_anual`.
   * Cálculo do **Z-Score contextualizado por Era Editorial** ($Z_{\text{era}} > 3.0$), isolando os **302 hiper-protagonistas (1,48% do catálogo)** que concentram a tração recorrente de publicação em ambas as editoras (ex.: *Spider-Man*, *Superman*, *Wolverine*, *Batman*, *Iron Man*, *Captain America*).
5. **Normalização e Padronização:**
   * Equalização de escalas numéricas com `StandardScaler` ($\mu = 0, \sigma = 1$) e `MinMaxScaler` ($[0, 1]$).
6. **Similaridade e Distância Multivariada (Marvel vs. DC):**
   * Cálculo das matrizes cruzadas de **Distância Euclidiana** e **Similaridade do Cosseno** entre os catálogos da Marvel e da DC para mapear pares equivalentes (*gêmeos estatísticos* entre editoras concorrentes).
   * Quantificação do afastamento euclidiano em relação ao centroide geral da indústria (outliers extremos situam-se, em média, **3,8x mais distantes** do centroide do que personagens regulares).
7. **Interpretação Assistida por LLM via API (`google-genai`):**
   * Envio do resumo estatístico agregado em JSON para o modelo `gemini-4-hydrogen` através do endpoint `client.interactions.create` do SDK oficial `google-genai`, gerando um relatório analítico estruturado em linguagem natural.

---

## Como Executar

### 1. Pré-requisitos
Certifique-se de ter o **Python 3.10+** instalado. Instale as dependências necessárias executando:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter google-genai
```

### 2. Configuração da Chave de API (Opcional)
Para executar a chamada ao vivo à API do Google Gemini, defina a variável de ambiente `GEMINI_API_KEY`:

* **No Windows (PowerShell):**
  ```powershell
  $env:GEMINI_API_KEY="SUA_CHAVE_AQUI"
  ```
* **No Linux / macOS:**
  ```bash
  export GEMINI_API_KEY="SUA_CHAVE_AQUI"
  ```

*(Observação: Caso o notebook seja executado sem uma chave configurada no ambiente, ele fará a leitura dos dados, executará todo o pipeline de mineração e exibirá automaticamente a síntese analítica consolidada da execução de referência, garantindo total reprodutibilidade offline).*

### 3. Executando o Notebook
Inicie o Jupyter Notebook ou abra o arquivo diretamente no VS Code / JupyterLab:

```bash
jupyter notebook Mineracao_Dados_Editoriais_Marvel_DC_LLM.ipynb
```
