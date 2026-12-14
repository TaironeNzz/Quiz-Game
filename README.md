# 🎮 Ask Me — Quiz Configurável

Jogo dinâmico de perguntas e respostas em Python, criado para testar conhecimentos, estimular a curiosidade e promover momentos de interação entre amigos e familiares.

Projeto desenvolvido para o **Problema 3 (Quiz Configurável)** da disciplina de Algoritmos — **UEFS (Universidade Estadual de Feira de Santana)**, semestre 2024.2.

**Autor:** Tairone Lima — taironejw@gmail.com

---

## 📑 Sumário

- [Sobre o jogo](#-sobre-o-jogo)
- [Funcionalidades](#-funcionalidades)
- [Modos de jogo](#-modos-de-jogo)
- [Pontuação](#-pontuação)
- [Ajudas](#-ajudas)
- [Hall da Fama](#-hall-da-fama)
- [Requisitos](#-requisitos)
- [Estrutura de arquivos](#-estrutura-de-arquivos)
- [Como executar](#-como-executar)
- [Controles](#-controles)
- [Formato das perguntas](#-formato-das-perguntas-configuráveis)
- [Estrutura do código](#-estrutura-do-código)
- [Testes realizados](#-testes-realizados)
- [Limitações conhecidas](#-limitações-conhecidas)
- [Melhorias futuras](#-melhorias-futuras)
- [Referências](#-referências)

---

## 📖 Sobre o jogo

O **Ask Me** tem como objetivo melhorar a base de conhecimentos do jogador em assuntos como cultura pop, matemática, física, química, filmes, séries, animes, português, astronomia, história, geografia, entre outros.

O jogo incentiva a competitividade saudável por meio do Hall da Fama e da disputa para saber quem tem mais conhecimento e quem responde corretamente mais rápido. É especialmente útil para despertar o interesse de aprender no público infantil e adolescente.

---

## ✨ Funcionalidades

- 3 modos de jogo (perguntas fixas, tempo limitado e "não erre uma");
- Sorteio aleatório de perguntas de temas diferentes;
- Pontuação baseada no nível de dificuldade de cada pergunta;
- Cronômetro para medir o tempo gasto nas respostas;
- Hall da Fama com os **10 melhores jogadores** em cada modo, persistido em arquivo JSON (os dados são mantidos mesmo após reiniciar o computador);
- 3 tipos de ajuda durante a partida;
- Ajudas extras desbloqueadas a cada 6 acertos seguidos;
- Explicação exibida após cada resposta;
- Nome do jogador com no máximo 15 caracteres;
- Menu principal e menu do Hall da Fama para acesso rápido.

---

## 🕹️ Modos de jogo

| # | Modo | Descrição |
|---|------|-----------|
| 1 | **Perguntas fixas** | O jogador responde a uma quantidade determinada de perguntas, sem se preocupar em errar. A pontuação é a soma dos pontos das perguntas acertadas. |
| 2 | **Modo de tempo** | O jogador responde às perguntas com um limite de **5 minutos**. O ranking é definido pelo tempo gasto: quem fizer o menor tempo fica em primeiro. |
| 3 | **Não erre uma** | O jogador não pode errar nenhuma pergunta: ao errar, perde. A pontuação é a soma dos pontos das perguntas acertadas. |

---

## 🎯 Pontuação

A pontuação de cada pergunta depende do nível de dificuldade:

| Dificuldade | Pontos |
|-------------|:------:|
| Fácil | 2 |
| Média | 4 |
| Difícil | 8 |

---

## 🆘 Ajudas

O jogo oferece três ajudas, com quantidade limitada por partida:

- **Dica (tecla 7):** mostra uma dica relacionada à pergunta;
- **Pular (tecla 8):** pula a pergunta atual. A pergunta pulada **não é removida**: ela passa a ser a última a ser respondida;
- **Remover alternativas (tecla 9):** elimina 3 alternativas erradas, deixando apenas a correta e uma errada.

Quando o jogador acerta **6 perguntas seguidas**, o jogo escolhe aleatoriamente uma ajuda e a concede ao jogador. A quantidade inicial de ajudas é configurável.

---

## 🏆 Hall da Fama

Cada modo possui seu próprio Hall da Fama, com os 10 melhores resultados:

- **Modo fixo e modo "não erre uma":** ordenado por **pontos** (maior primeiro);
- **Modo de tempo:** ordenado por **tempo** (menor primeiro).

Os dados são salvos em `halldafama.JSON`, preservando o histórico entre execuções.

---

## 📋 Requisitos

- **Python 3.13.0**
- **Sistema operacional Windows** (recomendado). O jogo foi desenvolvido no Windows e deve funcionar no Linux, mas para evitar erros de execução (por exemplo, o uso de `os.system('cls')` para limpar o terminal) recomenda-se o Windows.
- Bibliotecas utilizadas (todas da biblioteca padrão do Python): `json`, `random`, `time`, `os`.

---

## 📁 Estrutura de arquivos

Os arquivos abaixo **devem estar na mesma pasta**, pois o jogo usa caminhos relativos:

```
📂 Quiz-Game/
├──📂Jogo/
|   ├──📂Perguntas/
|   |  └── quiz1.JSON          # Banco de perguntas configurável
|   ├──📂Util
|   |   ├── Funcoes.py         # Funções auxiliares importadas pelo QuizGame.py         
|   |   └── halldafama.JSON    # Armazenamento persistente do Hall da Fama
|   └── QuizGame.py            # Arquivo principal (menus e lógica dos modos de jogo)
├── README.md                  # Readme com os detalhes do jogo
└── LICENSE                     
```

---

## 🚀 Como executar

1. Baixe os 4 arquivos listados acima;
2. Coloque todos na **mesma pasta**;
3. Instale o **Python 3.13.0**;
4. Utilize o sistema operacional **Windows**;
5. Execute o arquivo principal:
   ```bash
   python QuizGame.py
   ```
6. Insira seu nome (máximo de 15 caracteres);
7. Escolha o modo desejado;
8. Divirta-se! 🎉

---

## ⌨️ Controles

### Menu principal

| Tecla | Ação |
|:-----:|------|
| `1` | Entrar no modo livre (perguntas fixas) |
| `2` | Entrar no modo tempo |
| `3` | Entrar no modo não errar |
| `4` | Entrar no menu do Hall da Fama |
| `5` | Sair do jogo |

### Durante o jogo

| Tecla | Ação |
|:-----:|------|
| `1` a `5` | Escolher a alternativa correspondente (informa se a resposta está correta ou não) |
| `6` | Sair do modo escolhido |
| `7` | Pedir uma dica |
| `8` | Pular a pergunta |
| `9` | Remover 3 alternativas erradas |

### Menu do Hall da Fama

| Tecla | Ação |
|:-----:|------|
| `1` | Hall da Fama do modo livre |
| `2` | Hall da Fama do modo tempo |
| `3` | Hall da Fama do modo não errar |
| `4` | Sair do menu e voltar ao menu principal |

---

## 🧩 Formato das perguntas configuráveis

As perguntas são definidas em um arquivo JSON, seguindo o modelo de dados proposto no enunciado do problema:

```
Questions = [
  {
    category:     "<grupo representativo da questão>",
    value:        "<valor numérico para o acerto da questão>",
    questionPath: "<informação multimídia opcional para complementar a questão>",
    questionText: "<texto descritivo da questão>",
    option1:      "<texto da opção 1>",
    option2:      "<texto da opção 2>",
    option3:      "<texto da opção 3>",
    option4:      "<texto da opção 4>",
    option5:      "<texto da opção 5>",
    answer:       "<texto ou número indicando a opção correta>",
    explanation:  "<explicação final para a escolha do jogador>",
    hint:         ["<possível dica para facilitar a escolha>"]
  },
  ...
]
```

> A quantidade de questões nos modos 1 e 2 e a quantidade inicial de ajudas são configuráveis pelo projetista do quiz.

---

## 🧱 Estrutura do código

| Componente | Descrição |
|------------|-----------|
| `verificar_entrada()` | Valida com `try/except` se o usuário digitou um número entre 1 e 9; caso contrário, pede a entrada novamente. Usada na resposta às perguntas. |
| `carregar_hall()` | Lê o arquivo JSON do Hall da Fama e armazena em `hall_fama`, usando `with open` para fechar o arquivo automaticamente. |
| `carregar_perguntas()` | Lê o arquivo JSON das perguntas e armazena em `questões`, também com `with open`. |
| `editar_hall()` | Recebe `hall_fama_ordenado` e atualiza o Hall da Fama se os pontos forem superiores a algum já registrado (no modo tempo, se o tempo for menor que algum registrado). |
| Menu do jogo | Laço `while` com `if/elif/else` que direciona para o modo escolhido, o Hall da Fama ou a saída; `try/except` valida a entrada. |
| Menu do Hall da Fama | Mesma estrutura do menu principal, direcionando para o Hall da Fama de cada modo. Qualquer opção diferente de 1, 2 ou 3 sai do menu. |
| `dicas()` | Executa a ajuda conforme a tecla digitada (7, 8 ou 9). |
| `dicas_aleatorias()` | Verifica se o jogador acertou 6 perguntas seguidas e, se houver ajuda disponível, sorteia uma e a concede ao jogador. |
| `os.system('cls')` | Limpa o terminal para manter a interface organizada. |
| `time.sleep()` | Pausa a execução para o jogador ler a explicação da resposta. |
| Ordenação do Hall | `dict(sorted(modo["livre"].items(), key=lambda x: x[1], reverse=True))` ordena o dicionário por valor. Para ordem crescente (modo tempo), usa-se `reverse=False`. |

---

## 🧪 Testes realizados

O código foi depurado e testado diversas vezes, seguindo estas etapas:

1. Leitura correta dos arquivos JSON, imprimindo as perguntas no terminal;
2. Sorteio da quantidade de perguntas de cada modo com `random.sample`;
3. Exibição de cada pergunta com suas opções usando laço `for`;
4. Exibição do Hall da Fama conforme o modo, manipulando o dicionário;
5. Atualização do Hall da Fama em diferentes cenários: empate com outro jogador, pontuação insuficiente para entrar no ranking, aumento da pontuação de um jogador já existente, etc.

---

## ⚠️ Limitações conhecidas

- No **modo de tempo**, o jogador só pode entrar no Hall da Fama se acertar **no mínimo 10 perguntas**. Atingido esse mínimo, é feita a verificação do tempo para definir se ele entra ou sobe no ranking.
- Recomenda-se o Windows, devido ao uso do comando `cls` para limpar o terminal.

---

---

## 🔮 Melhorias futuras

- Implementar a opção de **jogar novamente**;
- Melhorar a interface das ajudas;
- Criar **modos de jogo mais difíceis**;
- Melhorar a função que define o Hall da Fama pelo tempo restante no modo de tempo.

---

## 📚 Referências

- Hashtag Programação. (2024). *Curso Básico de Python 2024 - Aula 6 - Dicionários e Estruturas de Dados*. https://youtu.be/fYEQ1hH87Io
- Programação Dinâmica. (2024). *Listas e Tuplas: o que são e como usar estes tipos de agregados | Python de jeito Certo 2.0*. https://youtu.be/qqeZpKFjS5M
- Tavares, Prof. Luis. (2020). *Python - Aula 20 - Fatiamento em Strings*. https://youtu.be/UFhYerQpSho
- Programação Dinâmica. (2024). *Tratamento de dados do tipo `string` | Manipulação de Strings | Python do jeito Certo 2.0*. https://youtu.be/pvDSA25vTVw
- Programação Dinâmica. (2024). *Diferença entre Função e Programa | Python do jeito Certo 2.0*. https://youtu.be/V-qAbrotKqE
- Programação Dinâmica. (2024). *Domine o Módulo OS em Python: Caminhos Relativos e Absolutos | FileNotFoundError*. https://youtu.be/vHe4vvzDuMA
- Programação Dinâmica. (2024). *Como Manipular Arquivos em Python | Python do jeito Certo 2.0*. https://youtu.be/yo03paxXV10

---

## 📝 Declaração

Este trabalho foi desenvolvido individualmente, conforme exigido no enunciado do Problema 3.
