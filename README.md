# Dia de Sorte RAG

Adaptação do analisador RAG da Mega-Sena para uma aposta simples do Dia de Sorte: 7 dezenas de 1 a 31 e 1 Mês da Sorte. O sistema consulta concursos anteriores, calcula frequências e atrasos, sugere uma combinação heurística e gera um painel HTML.

## Funcionalidades

- Consulta o histórico pelo endpoint de resultados da CAIXA.
- Mantém um cache local dos concursos.
- Calcula frequência, atraso, tendência, soma, pares, repetidas e temperatura das dezenas.
- Calcula frequência histórica e atraso para cada Mês da Sorte.
- Gera 7 dezenas e um mês, usando filtros configuráveis no arquivo.
- Compara o jogo com concursos anteriores e com concursos de perfil semelhante.
- Projeta resultados históricos para 4, 5, 6 e 7 acertos e para o Mês da Sorte.
- Gera index.html com tabelas, gráficos e relatório analítico opcional via OpenAI.

> **Importante:** os sorteios são independentes. Frequências, atrasos, RAG e backtesting descrevem o histórico; não predizem nem garantem resultados futuros.

## Requisitos

- Python 3.10 ou superior
- Acesso à internet
- requests

## Instalação no PowerShell

~~~powershell
cd "C:\Users\darkn\OneDrive\Documentos\New project 2\dia_de_sorte"
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
~~~

## Executar

~~~powershell
python .\dia_de_sorte.py
~~~

Na primeira execução, o script pode levar alguns minutos para baixar o histórico. Ele salva o cache em historico_dia_de_sorte.json e o painel em index.html, na pasta atual.

## Comentário opcional com OpenAI

O restante do painel funciona sem OpenAI. Para habilitar o parecer, instale a biblioteca:

~~~powershell
python -m pip install openai
~~~

Configure OPENAI_API_KEY só na sessão atual do PowerShell:

~~~powershell
$env:OPENAI_API_KEY = "sua-chave"
python .\dia_de_sorte.py
~~~

Não inclua a chave no código nem em arquivos enviados ao GitHub.

## Regras usadas pelo script

A CAIXA sorteia 7 dezenas entre 01 e 31 e um mês entre os 12 meses. Este script gera uma aposta simples com 7 dezenas e um mês. As projeções mostram separadamente 4, 5, 6 e 7 dezenas certas e o acerto do Mês da Sorte.

Para uma combinação simples exata, a referência uniforme é 1 em 31.554.900 (combinação das 7 dezenas e o mês), sem considerar estratégias ou dados históricos.

## Arquivos locais

O .gitignore exclui o cache historico_dia_de_sorte.json, o painel index.html, ambientes virtuais, caches Python e .env.

## Publicar no GitHub

Crie um repositório vazio no GitHub e, nesta pasta, execute:

~~~powershell
git add .
git commit -m "Adiciona análise RAG do Dia de Sorte"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
git push -u origin main
~~~

Troque a URL de exemplo pelo endereço do seu repositório. Não foi incluída licença de uso.
