# Praticando IA

Este repositório pessoal é um espaço para reunir estudos, exercícios, trabalhos académicos e projetos de inteligência artificial e aprendizagem automática. Poderá incluir notebooks, código, modelos, experiências e documentação de diferentes temas e disciplinas.

## Organização

Cada projeto deve ficar numa pasta própria, com uma explicação do objetivo, dependências, dados necessários, instruções para executar e limitações conhecidas. Os dados ou ficheiros que não possam ser redistribuídos devem ser obtidos na respetiva fonte oficial, em vez de serem adicionados ao repositório.

## Primeiro projeto: modelo final de DAA

O material inicial é o notebook final de um trabalho prático de grupo de Dados e Aprendizagem Automática, desenvolvido no mestrado durante o ano letivo de 2026/2027. Foi um trabalho académico colaborativo; este repositório pessoal organiza o artefacto final para consulta e estudo, sem o apresentar como autoria individual. Os nomes dos participantes foram omitidos.

O modelo prevê `AGE_RANGE`, uma de 16 faixas etárias, a partir de respostas de um inquérito de saúde e perfil socioeconómico. A solução final combina cinco componentes: Frank & Hall com XGBoost, DRM com XGBoost, XGBoost multiclasse com suavização ordinal, DRM com LightGBM e uma rede neuronal implementada com NumPy. Também prepara variáveis e aplica algumas restrições relacionadas com as regras do questionário e do agregado familiar.

O relatório do trabalho original indica Macro F1 OOF de 0,5207 e pontuação pública de 0,52 para a submissão selecionada. São resultados reportados pelo grupo e não foram recalculados neste repositório.

## Ficheiros do projeto inicial

- `codigo/modelo_v4_final.ipynb`: notebook integrado com preparação, avaliação e treino final.
- `requirements.txt`: versões das bibliotecas Python usadas na reexecução documentada.

Os dados oficiais não estão incluídos. Para reproduzir este projeto, obtém `dataset_train.csv` e `dataset_test_X.csv` na competição [DAA no Kaggle](https://www.kaggle.com/competitions/DAA) e respeita os respetivos termos de utilização.

## Executar o notebook inicial

Requisitos: Python 3.13, Jupyter e os dois ficheiros CSV oficiais.

1. Instala as dependências a partir da raiz:

   ```bash
   python -m pip install -r requirements.txt
   ```

2. Coloca os CSVs em `codigo/DAA/` e inicia o Jupyter com `codigo/` como diretório de trabalho:

   ```bash
   cd codigo
   jupyter notebook modelo_v4_final.ipynb
   ```

3. Executa as células pela ordem apresentada. O treino pode demorar; a última parte cria `submissao_v4_final.csv`.

## Tecnologias do primeiro projeto

Python, pandas, NumPy, scikit-learn, XGBoost, LightGBM, matplotlib e seaborn. O SHAP é usado numa visualização interpretável opcional.

## Fonte académica

O notebook final foi integrado no repositório do trabalho de grupo, na [branch Bottari](https://github.com/mateusrmatos/DAAGR40/tree/Bottari). Este link regista a origem do material; este repositório pretende crescer com novos projetos de IA.
