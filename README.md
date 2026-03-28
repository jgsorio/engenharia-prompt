# Engenharia de Prompt

Este repositorio contem materiais praticos sobre Engenharia de Prompt, com foco em tecnicas para melhorar a qualidade de respostas de modelos de linguagem.

## O que e Engenharia de Prompt?

Engenharia de Prompt e a pratica de projetar instrucoes (prompts) de forma clara, estruturada e orientada a objetivo para obter melhores resultados de IA.

Nestes exemplos, voce vai poder praticar temas como:

- papeis (roles)
- parametros de geracao
- formatos de saida
- condicionais
- few-shot prompting
- sumarizacao

## Estrutura dos Notebooks

- `01-roles.ipynb`
- `02-parameters.ipynb`
- `03-outputs.ipynb`
- `04-condicionais.ipynb`
- `05-fewshots.ipynb`
- `06-sumarizacao.ipynb`

Cada notebook traz exemplos progressivos para voce aprender a escrever prompts mais eficazes.


## Como instalar e usar

### 1. Pre-requisitos

- Python 3.10+
- pip

### 2. Clone o projeto

```bash
git clone https://github.com/jgsorio/engenharia-prompt
cd engenharia-prompt
```

### 3. Crie e ative ambiente virtual

Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 4. Instale as dependencias

```bash
pip install -r requirements.txt
```

### 5. Configure variaveis de ambiente

Crie um arquivo `.env` na raiz do projeto com sua chave:

```env
GROQ_API_KEY=sua_chave_aqui
```

### 6. Execute os notebooks

```bash
jupyter notebook
```

Abra os arquivos `.ipynb` em ordem para acompanhar a progressao do conteudo.

## Dicas rapidas para bons prompts

- Seja especifico no objetivo.
- Defina o papel da IA (ex.: "voce e um editor tecnico").
- Informe formato de saida esperado (lista, JSON, resumo, tabela).
- Inclua contexto suficiente para reduzir ambiguidades.
- Itere e ajuste com base na resposta.

## Licenca

Use este material para estudo e experimentacao. Ajuste este bloco com a licenca oficial do seu projeto, se desejar.
