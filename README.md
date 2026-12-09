# Projeto Integrador em Ciência de Dados IV-B: modelo de aprovação de empréstimo com Orange

Modelo preditivo para decidir a aprovação ou a rejeição de solicitações de empréstimo a partir do perfil de clientes, construído no Orange Data Mining **sem programação**, com fluxo visual de *widgets*.

> **Referência do trabalho:** relatório do Projeto Integrador em Ciência de Dados IV-B, dezembro de 2023. Os valores deste README foram transcritos do relatório original.

## Pergunta

Quais características do cliente mais influenciam a aprovação de um empréstimo, e qual modelo prevê melhor essa decisão?

## Dados

- **Origem:** base simulada de clientes de um banco fictício, com variáveis como renda, histórico de crédito, idade e tipo de imóvel, segundo o relatório.
- **Tamanho:** 614 registros na matriz de confusão do relatório.
- **Variáveis:** Gender, Married, Education, Self_Employed, ApplicantIncome, CoapplicantIncome, LoanAmount, Loan_Amount_Term, Credit_History, Property_Area, e a variável-alvo Loan_Status.
- **Arquivo:** não está neste repositório.

## Metodologia

O fluxo foi montado no Orange, seguindo as etapas do relatório:

1. **Exploração:** *File*, *Distributions*, *Scatter Plot*, *Box Plot*, *Feature Statistics* e *Data Table*.
2. **Preparação:** *Select Columns* e *Preprocess*, com tratamento de valores ausentes e transformação de variáveis.
3. **Modelagem:** *Tree* e *Tree Viewer*, e depois *Random Forest* para comparação.
4. **Avaliação:** *Test and Score* e *Confusion Matrix*.

## Principais resultados

- A **árvore de decisão** do relatório atingiu uma taxa de acerto de cerca de 71,7%.
- A matriz de confusão da árvore (Figura 19 do relatório) mostra 98 previsões corretas de recusa e 342 de aprovação, num total de 614 casos.
- O relatório compara a árvore com o **Random Forest** e conclui que a combinação de modelos melhorou a acurácia em relação à árvore.

Capturas das telas do Orange:

![Fluxo de widgets no Orange para análise exploratória](imagens/01-orange-widgets-analise-exploratoria.png)

![Árvore de decisão no Tree Viewer](imagens/02-orange-arvore-de-decisao.png)

![Matriz de confusão do modelo](imagens/03-orange-matriz-de-confusao.png)

> **Observação:** o texto do relatório cita 436 empréstimos concedidos, enquanto a matriz da Figura 19 soma 440 acertos (98 + 342). Os valores foram mantidos como aparecem no relatório, sem nova conferência.

## Limitações

- Os dados são simulados, por isso os resultados não representam decisões de crédito reais.
- Os modelos foram avaliados com um único fluxo de teste, sem validação cruzada.
- O fluxo foi feito sem código, o que limita a reprodução automática.

## Referências

- BATISTA, Bruno. *Machine Learning sem código*. Ensina.AI, Medium. Disponível em: https://medium.com/ensina-ai/machine-learning-sem-c%C3%B3digo-636d1a8f9081. Acesso em 30 de novembro de 2023.
- DOCUMENTATION. *Orange Data Mining*. Widget catalog. Disponível em: https://orangedatamining.com/widget-catalog/. Acesso entre 27 de novembro e 6 de dezembro de 2023.
- ORANGE. *Data Mining*. Disponível em: https://orangedatamining.com/download/. Acesso entre 27 de novembro e 6 de dezembro de 2023.
- WIKIPEDIA. *Orange (software)*. Disponível em: https://en.wikipedia.org/wiki/Orange_(software). Acesso em 1 de dezembro de 2023.

## Tecnologias

Orange Data Mining 3.

## Status

Experimentos concluídos no trabalho original. Repositório publicado com as capturas de tela.
