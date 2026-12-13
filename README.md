# Predição de Doença Cardíaca — KNN vs. Gradient Boosting (AV3)

**Universidade Federal do Maranhão (UFMA)**  
**Disciplina:** Introdução à Inteligência Artificial (2026.2)  
**Docente:** Prof. Dr. Ítalo Francyles Santos da Silva  
**Equipe:** Gabriel Ordonez & Lucas Anchieta  

---

## Escopo do Trabalho
Avaliação comparativa entre o algoritmo baseline **KNN (*K-Nearest Neighbors*)** e o algoritmo sorteado **Gradient Boosting** na predição de doença coronariana/infarto do miocárdio (`HeartDiseaseorAttack`) utilizando a base balanceada **Heart Disease Health Indicators (BRFSS 2015 · CDC)** com `47.434` registros e `22` colunas.

1. **Parte Comum (Validação Cruzada Estratificada de 5 Folds):**
   - Pré-processamento sem vazamento de dados (*data leakage*) via `Pipeline(StandardScaler + KNN)` e partições idênticas (`StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`).
   - Comparativo de Acurácia, Precisão, Recall, F1-Score, Matrizes de Confusão e Curva ROC-AUC.
2. **Estudo de Caso dos Falsos Negativos:**
   - Cruzamento dos erros entre KNN e Gradient Boosting (`74,4%` de interseção nos falsos negativos do GB) e caracterização clínica/demográfica dos pacientes cardiopatas classificados como saudáveis.
3. **Cenário B — *"O modelo generaliza para quem não viu?"* (Mulheres com 50+ anos: `Sex == 0` e `Age >= 7`):**
   - Experimento controlado avaliando **Modelo A** (com 70% das mulheres 50+ no treino) vs. **Modelo B** (zero mulheres 50+ no treino) sobre o mesmo conjunto de teste fixo (30% = `5.730` pacientes).

---

## Estrutura do Repositório

| Arquivo | Descrição |
| :--- | :--- |
| `av3.ipynb` | Notebook Jupyter completo com EDA, validação cruzada (5-Fold), estudo dos Falsos Negativos e experimento do Cenário B |
| `df.xlsx` | Dataset balanceado *Heart Disease Health Indicators* (BRFSS 2015 — `47.434 × 22`) |
| `Apresentacao_AV3_Gabriel_Lucas.pptx` | Apresentação executiva dos métodos, resultados e conclusões da equipe |
| `[Introducao IA] Trabalho Final.pdf` | Documento orientador oficial do Trabalho Final (AV3) |
| `Dicionário de Dados – Heart Disease Health Indicators (BRFSS 2015).pdf` | Dicionário oficial das 22 variáveis e escalas codificadas |
