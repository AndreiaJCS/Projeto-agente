# DSA AI Coder --- Assistente de Programação Python

Aplicação web desenvolvida em **Python** com **Streamlit** e integração
à API da **Groq**. O agente foi configurado para ajudar pessoas
iniciantes com dúvidas relacionadas à programação, com foco principal em
Python.

> Projeto desenvolvido como parte do estudo de fundamentos da linguagem
> Python da Data Science Academy (DSA).

## Visão geral

O DSA AI Coder funciona como um assistente conversacional. A pessoa
usuária envia uma pergunta pelo chat e o aplicativo encaminha a conversa
à API da Groq. A resposta é exibida na interface e armazenada no
histórico da sessão.

O agente possui um prompt de sistema que orienta o comportamento e o
formato das respostas.

## Funcionalidades

-   Interface de chat criada com Streamlit.
-   Campo lateral para informar a chave de API da Groq, com caracteres
    ocultos.
-   Respostas direcionadas a programação, algoritmos, estruturas de
    dados, bibliotecas e frameworks.
-   Exemplos de código Python com comentários.
-   Explicações sobre a lógica e as funções utilizadas nos exemplos.
-   Indicação de documentação oficial relevante ao final das respostas.
-   Histórico de mensagens mantido durante a sessão do aplicativo.
-   Mensagens de aviso e tratamento de erros na inicialização do cliente
    e na comunicação com a API.

## Tecnologias utilizadas

  Tecnologia   Finalidade no projeto
  ------------ -----------------------------------------------------------
  Python       Linguagem utilizada para desenvolver a aplicação
  Streamlit    Construção da interface web e do chat
  Groq API     Acesso ao modelo de linguagem
  `os`         Módulo importado para interação com o sistema operacional

**Modelo configurado no código:** `openai/gpt-oss-20b`.

## Como o agente responde

O prompt de sistema define que o assistente deve:

1.  Responder apenas a perguntas relacionadas à programação.
2.  Começar com uma explicação conceitual clara e direta.
3.  Apresentar um ou mais exemplos de código Python, com comentários.
4.  Explicar o funcionamento das partes importantes do código.
5.  Encerrar com uma seção de documentação de referência, apontando para
    a documentação oficial do Python ou da biblioteca relacionada.

Se a pergunta estiver fora do tema de programação, o agente deve
informar educadamente que seu foco é auxiliar com código.

## Fluxo de funcionamento

1.  A aplicação configura a página e apresenta a interface.
2.  A pessoa informa sua chave da API Groq na barra lateral.
3.  O aplicativo inicializa o cliente Groq com a chave informada.
4.  A pessoa envia uma pergunta pelo campo de chat.
5.  A mensagem é adicionada ao histórico da sessão.
6.  O aplicativo monta a lista de mensagens com o prompt de sistema e o
    histórico da conversa.
7.  A solicitação é enviada ao modelo configurado na API Groq.
8.  A resposta é apresentada na interface e adicionada ao histórico.

O histórico utiliza `st.session_state`; portanto, o código apresentado
mantém as mensagens no estado da sessão do Streamlit, não implementando
um banco de dados ou armazenamento permanente de conversas.

## Estrutura do projeto

``` text
dsa-ai-coder/
├── dsa_assistente.py
├── README.md
└── .gitignore
```

Os nomes dos arquivos podem ser adaptados à organização do repositório.

## Pré-requisitos

-   Python instalado.
-   Acesso à internet.
-   Uma chave de API da Groq, obtida no portal oficial:
    https://console.groq.com/keys

## Instalação e execução

### 1. Clone o repositório

``` bash
git clone URL_DO_SEU_REPOSITORIO
cd NOME_DO_REPOSITORIO
```

Substitua os valores de exemplo pelo endereço e nome reais do seu
repositório.

### 2. (Recomendado) Crie e ative um ambiente virtual

No Linux ou macOS:

``` bash
python3 -m venv .venv
source .venv/bin/activate
```

No Windows:

``` powershell
python -m venv .venv
.venv\Scripts\activate
```

### 3. Instale as dependências

``` bash
pip install streamlit groq
```

### 4. Execute a aplicação

Na pasta em que está o arquivo `dsa_assistente.py`, execute:

``` bash
streamlit run dsa_assistente.py
```

O Streamlit disponibilizará o endereço local para abrir a aplicação no
navegador.

### 5. Informe a chave da Groq

Com a aplicação aberta, insira sua chave no campo **"Insira sua API Key
Groq"**, localizado na barra lateral. A chave é fornecida em tempo de
execução; não é necessário escrevê-la no código-fonte.

## Segurança

-   **Nunca publique sua chave da API** no repositório.
-   Não inclua tokens, senhas ou arquivos de configuração com
    credenciais.
-   Mantenha arquivos como `.env` e `.streamlit/secrets.toml` fora do
    Git, caso sejam utilizados futuramente.
-   O campo de chave do aplicativo utiliza `type="password"` para
    ocultar os caracteres digitados na interface. Isso não substitui
    boas práticas de proteção de credenciais.
-   Se uma chave for publicada acidentalmente, revogue-a no provedor e
    gere outra.

Exemplo de `.gitignore`:

``` gitignore
.env
.env.*
!.env.example
.streamlit/secrets.toml
__pycache__/
*.py[cod]
.venv/
venv/
```

## Limitações observadas na implementação

-   O foco e o formato das respostas são orientados pelo prompt de
    sistema; isso não garante que todas as respostas geradas estejam
    corretas.
-   O histórico é mantido em `st.session_state` e não há persistência em
    banco de dados no código apresentado.
-   A aplicação depende de conexão com a internet e da disponibilidade
    da API Groq.
-   O código utiliza o modelo `openai/gpt-oss-20b`; a disponibilidade e
    as condições de uso do modelo dependem do serviço externo.
-   O projeto não apresenta, no arquivo analisado, autenticação própria
    de usuários, controle de acesso ou registro persistente de
    conversas.

## Possíveis melhorias futuras

Estas são sugestões de evolução, não funcionalidades já implementadas:

-   Gerenciar a chave da API por meio de mecanismos de configuração
    seguros do ambiente de implantação.
-   Criar um arquivo `requirements.txt` para registrar as dependências.
-   Adicionar testes automatizados.
-   Melhorar a validação e o tratamento de erros da API.
-   Permitir seleção de modelos e parâmetros de geração.
-   Adicionar persistência opcional do histórico, com cuidados de
    privacidade.

## Créditos

Projeto baseado no estudo de fundamentos da linguagem Python da **Data
Science Academy (DSA)**.

-   Site: https://www.datascienceacademy.com.br
-   Suporte: suporte@datascienceacademy.com.br

------------------------------------------------------------------------

**Aviso:** este assistente utiliza inteligência artificial e pode gerar
respostas incorretas ou incompletas. Revise e teste o código sugerido
antes de utilizá-lo em projetos reais.
