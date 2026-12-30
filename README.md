# Praticando IA

Este repositório reúne estudos e projetos de inteligência artificial e aprendizagem automática. O primeiro material é o modelo final de um trabalho prático académico de Dados e Aprendizagem Automática, desenvolvido em grupo no mestrado.

O notebook representa a solução final escolhida pelo grupo para uma competição de classificação. Este repositório pessoal organiza apenas esse artefacto final para consulta e estudo; o modelo não é apresentado como trabalho individual. Os nomes dos participantes foram omitidos.

## Modelo final

O objetivo é prever `AGE_RANGE`, uma de 16 faixas etárias, usando respostas de um inquérito de saúde e perfil socioeconómico. A métrica principal é o Macro F1, que dá importância semelhante a cada faixa, mesmo quando algumas têm menos exemplos.

O notebook final combina cinco modelos com média simples das probabilidades:

- Frank & Hall com XGBoost, uma forma de transformar a classificação ordinal em decisões binárias ordenadas.
- Data Replication Method (DRM) com XGBoost.
- XGBoost multiclasse com suavização ordinal das faixas vizinhas.
- DRM com LightGBM.
- Uma rede neuronal pequena implementada com NumPy.

Antes do treino, o notebook trata respostas em falta e categorias, converte variáveis para formatos úteis e cria atributos derivados. A solução também usa relações do questionário e do agregado familiar para limitar previsões incompatíveis com algumas faixas etárias. A avaliação usa validação cruzada estratificada de cinco partes, com semente 42.

O relatório do trabalho de origem indica Macro F1 OOF de 0,5207 e pontuação pública de 0,52 para a submissão selecionada. Estes são resultados reportados pelo grupo, não uma execução feita neste repositório. A pontuação pública é calculada apenas numa parte dos dados de teste.

## Conteúdo

- `codigo/modelo_v4_final.ipynb`: notebook integrado do modelo final, incluindo preparação, comparação, combinação, avaliação e criação do ficheiro de submissão.
- `requirements.txt`: versões das bibliotecas Python usadas na reexecução documentada.

Os dados oficiais não estão incluídos. O notebook trabalha com `dataset_train.csv` e `dataset_test_X.csv`, disponíveis na competição [DAA no Kaggle](https://www.kaggle.com/competitions/DAA). Obtém os ficheiros através da competição e respeita os respetivos termos de utilização.

## Como executar

Requisitos: Python 3.13, Jupyter e os dois ficheiros CSV oficiais.

1. Na raiz do repositório, instala as dependências:

   ```bash
   python -m pip install -r requirements.txt
   ```

2. Cria `codigo/DAA/` e coloca nela os dois ficheiros da competição:

   ```text
   codigo/
     DAA/
       dataset_train.csv
       dataset_test_X.csv
     modelo_v4_final.ipynb
   ```

3. Inicia o Jupyter com `codigo/` como diretório de trabalho e abre `modelo_v4_final.ipynb`:

   ```bash
   cd codigo
   jupyter notebook modelo_v4_final.ipynb
   ```

4. Executa as células pela ordem apresentada. O treino completo pode demorar e os resultados podem variar com o hardware e o ambiente. A última parte cria `submissao_v4_final.csv`.

## Tecnologias

Python, pandas, NumPy, scikit-learn, XGBoost, LightGBM, matplotlib e seaborn. O SHAP é usado para uma visualização interpretável opcional.

## Origem do trabalho

Trabalho prático de grupo da unidade curricular de Dados e Aprendizagem Automática, mestrado, ano letivo 2026/2027. A implementação final foi integrada no repositório académico do grupo; este repositório contém apenas o notebook final e as dependências necessárias para o estudar.
