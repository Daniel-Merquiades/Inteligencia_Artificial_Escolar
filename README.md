
<div align="center">

# 🎓 Inteligência Artificial Escolar (I.A.E)

ESCOLHA O IDIOMA ---- CHOOSE LANGUAGUE      
[🇧🇷 Português](https://github.com/Daniel-Merquiades/Inteligencia_Artificial_Escolar) -- [🇺🇸 English](https://github.com/Daniel-Merquiades/IAE_Readme.us)


**Assistente de voz que automatiza tarefas básicas da rotina escolar**

![Python](https://img.shields.io/badge/Python-3.14-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2017+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![C++](https://img.shields.io/badge/C++-Arduino-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9.0-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-Uno_R3-00878F?style=flat-square&logo=arduino&logoColor=white)
[![Licença](https://img.shields.io/badge/Licen%C3%A7a-MIT-green?style=flat-square)](LICENSE)

🏆 Melhor projeto da escola na Feira de Ciências 2026

</div>

---

##  Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Documentação Técnica](#documentação-técnica-do-projeto)
- [Tecnologias](#-tecnologias)
- [Instalação](#-instalação)
- [Como usar](#-como-usar)
- [Estrutura do projeto](#-estrutura-do-projeto)
- [Limitações](#-limitações-conhecidas)
- [Licença](#-licença)

## 📖 Sobre o projeto

A **I.A.E** é uma inteligência artificial que entende comandos de voz em português e executa tarefas de uma escola: controla luzes, toca o Hino Nacional, informa o cardápio e as aulas do dia, consulta alunos e faz a chamada.

O projeto inclui o **Sala Além do Futuro**, uma recriação do site do governo *Sala do Futuro*, que exibe os dados do banco usado pela IA.

> [!NOTE]
> O Sala Além do Futuro é uma **demonstração educacional**. Ele não tem vínculo nem integração com o sistema oficial Sala do Futuro.


## Documentação Técnica do projeto

[Abrir documento em pdf](./Project_school/Documentacao_Tecnica_IAE_.pdf)


##  Funcionalidades

| Função | Exemplo de comando |
|---|---|
| 💡 Ligar e apagar luzes | "Liga a sala 1" |
| 🚪 Abrir e fechar portão e porta (sinalizados por LEDs) | "Abre o portão" |
| 🎵 Tocar o Hino Nacional (tecla `2` interrompe) | "Toca o hino" |
| 🍽️ Informar o cardápio | "Cardápio de hoje" |
| 📚 Informar as aulas do dia | "Aulas de hoje" |
| 📋 Fazer a chamada | "Faz a chamada" |
| 🔎 Consultar aluno | "Consulta o aluno" |

A IA também tem **aprendizado ativo**: no modo terminal, quando não entende um comando com confiança suficiente, ela pede a correção e retreina o modelo.

**No site:** página inicial, presença por turma, horário de aulas, cardápio, relatório do aluno e botão para ligar ou desligar a IA.

##  Tecnologias

| Tecnologia | Uso no projeto |
|---|---|
| **Python** | Núcleo da IA, banco de dados e servidor |
| **scikit-learn** | Classificação de intenções (TF-IDF + SVC) |
| **SpeechRecognition + sounddevice** | Captura e reconhecimento de voz |
| **gTTS + playsound** | Respostas faladas |
| **miniaudio + keyboard** | Reprodução e interrupção do hino |
| **SQLite** | Cadastro de alunos e registro de chamadas |
| **Flask + Flask-CORS** | API que conecta o site ao banco e à IA |
| **HTML, CSS e JavaScript** | Interface do Sala Além do Futuro |
| **C++ (Arduino) + pyserial** | Controle dos LEDs da maquete |

##  Instalação

### Pré-requisitos

- Windows
- [Python 3.14](https://www.python.org/downloads/) (marque **Add Python to PATH** ao instalar)
- [Git](https://git-scm.com/downloads)
- Microfone, caixa de som e conexão com a internet
- *Opcional:* Arduino Uno e [Arduino IDE](https://www.arduino.cc/en/software)

### 1. Clone o repositório

```bash
git clone https://github.com/Daniel-Merquiades/Inteligencia_Artificial_Escolar.git
cd Inteligencia_Artificial_Escolar/Project_school
```

### 2. Crie um ambiente virtual (recomendado)

```bash
python -m venv .venv
.venv\Scripts\activate
```

No PowerShell, caso a ativação seja bloqueada, use o Prompt de Comando (cmd).

### 3. Instale as bibliotecas

```bash
python -m pip install SpeechRecognition sounddevice numpy gTTS playsound==1.2.2 scikit-learn==1.9.0 pyserial miniaudio keyboard flask flask-cors
```

### 4. Configure o Arduino (opcional)

1. Abra `arduino/escola.ino` na Arduino IDE.
2. Selecione a placa **Arduino Uno** e a porta correta.
3. Clique em **Upload**.
4. Feche o Monitor Serial antes de iniciar a IA.

Placas compatíveis podem exigir o driver **CH340**. Sem Arduino, o sistema roda em **modo simulação** e mostra os comandos no terminal.

| Pino | Local |
|:---:|---|
| 2 | Sala 1 |
| 3 | Sala 2 |
| 4 | Coordenação |
| 5 | Quadra |
| 6 | Pátio |
| 7 | Portão principal |
| 8 | Porta da coordenação |

##  Como usar

Execute os comandos dentro da pasta `Project_school`, com o ambiente virtual ativado.

### Opção 1: pelo terminal

```bash
python main.py
```

Aguarde a mensagem **Escutando...** e fale o comando. Para encerrar, diga "encerrar" ou pressione `Ctrl+C`.

### Opção 2: pelo site

**1.** Inicie o servidor, que dá acesso ao banco de dados:

```bash
python site/site.py
```

**2.** Abra um **segundo terminal** na pasta `Project_school` e sirva o site:

```bash
python -m http.server 8000 --bind 127.0.0.1 --directory site
```

**3.** Acesse no navegador: <http://localhost:8000/saladofuturo.html>

**4.** Clique no botão **IA**, no canto superior direito, para ligar a assistente.

> [!TIP]
> A porta `5000` é da API (servidor Flask) e a porta `8000` é do site. Mantenha os dois terminais abertos.

### Banco de dados

O banco fica em `dados/escola.db`. **Somente se ele não existir**, crie os dados de teste:

```bash
python dados/popular_banco.py
```

Executar esse script novamente duplica os alunos.

##  Estrutura do projeto

```text
Project_school/
├── main.py                # Ponto de entrada da IA
├── ia/
│   ├── Cerebro.py         # Voz, intenções e ações
│   ├── treinamento.py     # Exemplos e treino do modelo
│   ├── aprendizado.py     # Aprendizado ativo
│   └── HIno_Nacional/     # Áudio do hino
├── dados/
│   ├── banco.py           # Acesso ao SQLite
│   ├── popular_banco.py   # Dados de teste
│   ├── horario.py         # Grade de aulas
│   └── cardapio.py        # Cardápio semanal
├── dispositivos/
│   └── controles.py       # Comunicação com o Arduino
├── arduino/
│   └── escola.ino         # Código dos LEDs
└── site/
    ├── site.py            # Servidor Flask
    └── saladofuturo.html  # Interface web
```

## ⚠ Limitações conhecidas

- O reconhecimento e a síntese de voz dependem de internet.
- As luzes são controladas apenas por voz, não pelo site.
- O botão do hino no site é apenas visual.
- O aprendizado ativo funciona apenas no modo terminal.
- A grade de aulas e os alunos são dados de exemplo.
- O site não tem autenticação. **Não use com dados reais de alunos.**

##  Licença

Este projeto está sob a licença **MIT**. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.
