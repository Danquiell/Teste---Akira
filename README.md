#Teste---Akira
#Classificador de Mensagens para Triagem Automática (NLP)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Danquiell/Teste-Akira/blob/main/Teste_Akira.ipynb)
Este projeto apresenta uma solução eficiente e de baixo custo computacional para classificar mensagens de texto curtas em canais de atendimento, separando-as automaticamente em: Financeiro, Suporte e Vendas.


Objetivo
Uma equipe de atendimento recebe milhares de mensagens por dia. O objetivo deste projeto é reduzir o tempo humano gasto na triagem inicial, encaminhando automaticamente a demanda para o setor correto.

Estratégia Adotada:TF-IDF (Term Frequency-Inverse Document Frequency) + Naive Bayes.

#Por que esta escolha?
Eficiência: Treinamento instantâneo e inferência em milissegundos.
Explicabilidade:Fácil entender quais palavras determinaram a categoria.
Baixa Complexidade:Não requer GPUs ou infraestrutura pesada.

Tecnologias Utilizadas
Python
Scikit-Learn:Para o pipeline de Machine Learning.
Pandas: Manipulação do dataset.
Numpy:Operações matemáticas.


Como Executar
Google Colab
Clique no botão "Open in Colab" no topo deste arquivo para rodar interativamente no navegador.

Se der erro:
O projeto está hospedado no GitHub e pode ser executado no Google Colab.

1. Acesse o [Google Colab](https://colab.research.google.com).
2. Vá na aba GitHub.
3. Digite o repositório: `Danquiell/Teste-Akira`.
4. Selecione o arquivo `Teste_Akira.ipynb`.
