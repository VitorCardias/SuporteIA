# 🚀 Instalação e Configuração

Siga os passos abaixo para rodar o projeto localmente.

## 1. Pré-requisitos

Python 3.9 ou superior.

Uma chave de API do Google AI Studio (Gratuita).

## 2. Configuração do Ambiente

Abra seu terminal na pasta do projeto e execute:

Criar Ambiente Virtual:

**Windows**
```powershell
python -m venv venv
.\venv\Scripts\activate
```
**Linux/Mac**
```
python3 -m venv venv
source venv/bin/activate
```


Instalar Dependências:

pip install streamlit sentence-transformers pandas scikit-learn google-generativeai python-dotenv numpy



## 3. Configurar Credenciais

Crie um arquivo chamado .env na raiz do projeto e adicione sua chave:
```.env
GEMINI_API_KEY="SUA_CHAVE_AQUI"
```


## 4. Inicializar a Base de Conhecimento

Antes de rodar o app, é preciso criar o banco de dados e gerar os vetores matemáticos a partir do arquivo CSV.
```
python init_db.py
```

Aguarde a mensagem: "✅ Banco de dados pronto!"

## 5. Executar o Projeto

Inicie a interface web:
```
streamlit run app.py
```


O sistema abrirá automaticamente em: http://localhost:8501