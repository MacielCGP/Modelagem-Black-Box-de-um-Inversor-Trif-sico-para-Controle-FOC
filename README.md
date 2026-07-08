---

# ⚡ Modelagem da Tensão de Saída de um Inversor Trifásico via Aprendizado de Máquina

## 📖 Sobre o Projeto
Este repositório contém a formulação, implementação e comparação de modelos de aprendizado de máquina supervisionado para a estimação da tensão de saída em inversores trifásicos de dois níveis. 

Em sistemas de controle vetorial (Field-Oriented Control - FOC) aplicados a motores de indução, a tensão é a variável de controle fundamental. No entanto, o uso de sensores físicos de tensão encarece o projeto. Abordagens analíticas (white-box) possuem alto custo computacional e dificuldade de parametrização devido a não linearidades em escala de nanossegundos. Este projeto propõe o uso de métodos baseados em dados (black-box) como uma alternativa viável.

## 🎯 Motivação e Desafios Físicos
Modelar inversores de forma precisa exige lidar com diversos efeitos não lineares acoplados, tais como:
* **Tempos Mortos e Atrasos (Dead-time):** Inseridos para evitar curto-circuito fase-terra, causando distorções na tensão.
* **Quedas de Tensão nos Semicondutores:** Resistência e tensão de condução não nulas nos IGBTs e Diodos.
* **Capacitâncias Parasitas:** Afetam os tempos de transição de tensão, especialmente em correntes baixas.
* **Clampeamento em Corrente Zero (Zero Current Clamp):** Falhas na reversão da polaridade da compensação próximo ao cruzamento por zero da corrente.

## 🗄️ Conjunto de Dados (Dataset)
* Os dados foram extraídos do Kaggle (Stender et al., 2020).
* Sistema composto por um inversor trifásico de dois níveis (baseado em IGBTs) alimentando um motor de indução.
* Frequência de chaveamento de 10 kHz.
* A base final contém aproximadamente 235 mil amostras cobrindo diferentes condições operacionais.

## 🧠 Modelos e Arquiteturas Desenvolvidas

Foram testadas duas abordagens principais de roteamento de dados: **Modelo Global** (todos os dados concatenados) e **Modelos Individuais/Especialistas** (divisão do problema por regimes de operação temporal).

Os algoritmos avaliados incluem:
1. **Regressão Linear Múltipla:** Avaliação da relação linear direta entre variáveis exógenas e a tensão.
2. **Regressão Não Linear (Polinomial de 2º Grau):** Captura de dinâmicas não lineares aliada à redução de dimensionalidade (PCA) e regularização (Ridge/Lasso).
3. **Florestas Aleatórias (Random Forest Regressor):** Utilizado como um esquema de compensação física, modelando exclusivamente o erro (resíduo) da equação física clássica do inversor ideal.

## 📊 Resultados e Desempenho

A avaliação foi feita utilizando o Erro Médio Absoluto (MAE), uma métrica customizada baseada na física ($R^R$) e o custo de inferência computacional. 

O projeto demonstrou um forte compromisso (trade-off) entre acurácia preditiva e viabilidade de implementação em hardwares com restrições de tempo real.

| Modelo | Erro MAE (V) | Tempo de Inferência | Consumo de Memória |
| :--- | :--- | :--- | :--- |
| **Regressão Linear (Global)** | 4.655 V | 1.00x (Baseline) | 1.00x (Baseline) |
| **Regressão Não Linear (Global)** | 3.936 V | 2.79x | 12.43x |
| **Regressão Linear (Individual)** | 2.765 V | - | - |
| **Random Forest (Compensação)** | 0.419 V | 18.16x | 63995.06x |

**Conclusão dos Resultados:**
* O **Random Forest** reduziu o erro em aproximadamente 91% em relação ao modelo linear global, alcançando uma precisão de 0,419 V (próximo à incerteza da instrumentação de 0,2 V).
* Contudo, este ganho exige cerca de 64 mil vezes mais memória e 18 vezes mais tempo de inferência, o que pode ser um gargalo para microcontroladores de controle contínuo.

## 🚀 Como utilizar este repositório

*(Nota: Edite esta seção com as instruções reais de como rodar os seus scripts Python/Jupyter Notebooks)*

**Pré-requisitos:**
```bash
pip install -r requirements.txt
