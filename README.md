# dio-copilot-studio

Neste módulo aprendi como fazer a criação de uma conta Microsoft 365 para utilização do Copilot Studio e outras ferramentas da Microsoft, como o Power Platform, Power Apps, etc.

Dentro do Power Platform aprendi como fazer a criação dos ambientes (DEV, UAT (Avaliação), e PROD), e como criar um pipeline para transferência das soluções de um ambiente para o outro.

Por fim, aprendi como criar um agente a partir de um modelo, a partir de um prompt (descrevendo a solução) e também como criar um agente do zero, sem utilizar nenhuma predefinição nem prompt.

Alterei o idioma de todos os agentes para Português (pt-BR) e testei, obtendo resultados satisfatórios.

# Criando um Copiloto com Fluxo de Conversa Personalizado no Microsoft Copilot Studio

Nesta etapa foi criado um copiloto do zero, sem utilização de prompt ou modelos.

Nele foi configurado um tópico de Informações Gerais com IA, utilizando respostas generativas.

Também foi aplicado um site da web específico como base de conhecimento, para que todas as respostas fossem embasadas nele, e não sobre conteúdo geral da web.

Criado dentro do Conversational Boosting uma saída de erro, quando uma resposta não é obtida, direcionando o usuário para outro canal, como um telefone ou email.

Testadas variações de calibração da moderação, entre baixa, média e alta.
