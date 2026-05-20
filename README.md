# INICIANDO A APLICAÇÃO

Antes de iniciarmos nossa aplicação, temos que fazer um passo importante, habilitar o ambiente virtual, para que o python consiga enxergar nossas dependências instaladas. O poetry tem um comando específico para isso:

$ Execução no terminal!

'''poetry shell'''

Agora com o ambiente virtual ativo, podemos iniciar nosso servidor FastAPI para iniciar nossa aplicação:

$ Execução no terminal!

'''fastapi dev fast_zero/app.py'''

Esse comando diz ao FastAPI para iniciar o servidor de desenvolvimento (dev) usando o arquivo fast_zero/app.py

Executar de fora do ambiente virtual
Também é possível executar os comandos sem entrar no shell do ambiente virtual. É mais verboso, mas funciona bem:

$ Execução no terminal!

'''poetry run fastapi dev fast_zero/app.py'''

Isso evita rodar a combinação de comandos:

$ Execução no terminal!

'''poetry shell

fastapi dev fast_zero/app.py'''

# Swagger UI
Ao acessarmos o endereço http://127.0.0.1:8000/docs, nos deparamos com a interface do Swagger UI.

# Redoc
Se acessarmos o endereço http://127.0.0.1:8000/redoc, podemos ver os endpoints e suas respostas de forma mais detalhada.

# Ruff
O Ruff é uma ferramenta moderna em python, escrita em rust, compatível com os projetos de análise estática escritos e mantidos originalmente pela comunidade no projeto PYCQA4 e tem duas funções principais:

1. Analisar o código de forma estática (Linter): Efetuar a verificação se estamos programando de acordo com boas práticas do python.
2. Formatar o código (Formatter): Efetuar a verificação do código para padronizar um estilo de código pré-definido.

# Taskipy
A ideia do Taskipy é ser um executor de tarefas (task runner) complementar em nossa aplicação. No lugar de ter que lembrar comandos como o do fastapi, que vimos na execução da aplicação, que tal substituir ele simplesmente por task run?

Para executar um comando, é bem mais simples, precisando somente passar a palavra '''task <comando>'''. 
Os comandos definidos fazem o seguinte:

1. '''lint''': faz a checagem de boas práticas do código python.

2. '''format''': executa a formatação do código em relação às convenções de estilo de código.

3. '''run''': executa o servidor de desenvolvimento do FastAPI. (Caso esteja fora de um ambiente virtual, o código ficaria '''poetry run task run''')

4. '''test''': executa os testes com pytest de forma verbosa (-vv) e adiciona nosso código como base de cobertura.

5. '''pre_test''': executa a camada de lint antes de executar os testes.

6. '''post_test''': gera um report de cobertura após os testes.

7. '''pre_format''': faz algumas correções de boas práticas automaticamente.


