# 📊 Resultados

Esta pasta reúne os resultados obtidos durante os experimentos de classificação da qualidade de dormentes de concreto nas classes **GOOD** e **POOR**.

Os resultados incluem métricas dos modelos clássicos de Machine Learning e das arquiteturas de Redes Neurais Convolucionais avaliadas no projeto.

## 🤖 Modelos avaliados

### Machine Learning clássico

- Random Forest
- Support Vector Machine (SVM)
- XGBoost

Os modelos clássicos utilizam características extraídas das imagens por meio de **HOG**, seguidas de redução de dimensionalidade com **PCA**.

### Redes Neurais Convolucionais

Foram avaliadas as seguintes arquiteturas:

- MobileNetV2
- ResNet50
- InceptionV3
- DenseNet121
- EfficientNetB0

## 📈 Principais resultados

### Modelos Clássicos

| Modelo | Acurácia | Precisão | Recall | F1-score |
| :--- | :---: | :---: | :---: | :---: |
| **Random Forest** | 94,17% | 94,48% | 94,17% | 94,16% |
| **SVM** | 95,00% | 95,05% | 95,00% | 95,00%|
| **XGBoost** | 93,33% | 93,33% | 93,33% | 93,33% |

### Modelos de Deep Learning

| Modelo | Acurácia | Precisão | Recall | F1-score |
| :--- | :---: | :---: | :---: | :---: |
| **InceptionV3** | 99,17% | 99,18% | 99,17% | 99,17% |
| **DenseNet121** | 96,67% | 96,88% | 96,67% | 96,66% |
| **MobileNetV2** | 98,33% | 98,33% | 98,33% | 98,33% |
| **ResNet50** | 98,33% | 98,33% | 98,33% | 98,33% |
| **EfficientNetB0** | 99,17% | 99,18% | 99,17% | 99,17% |


## 📌 Observação

As métricas apresentadas nos arquivos correspondem aos experimentos realizados no notebook principal do projeto.

Para reprodução completa dos resultados, consulte o notebook:

`notebooks/03_pipeline_classificacao_dormentes.ipynb`
