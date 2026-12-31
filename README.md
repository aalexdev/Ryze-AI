# RYZE — Assistente Virtual Neural         

Assistente virtual de desktop em Python inspirado no JARVIS, equipado com interface HUD futurista em tela cheia, malha neural 3D interativa em tempo real, reconhecimento facial 100% local e síntese de voz neural em streaming.                                              
                            
## Principais Recursos                                                         
                          
- **Interface HUD Futurista (CustomTkinter + Canvas 60 FPS):**                       
  - Tela cheia sem bordas com painel de telemetria em tempo real (gráfico de histórico de CPU e medidor circular animado de memória RAM).                                                         
  - Esfera neural 3D interativa que reage dinamicamente aos estados do assistente (`STAND-BY`, `OUVINDO`, `PROCESSANDO` e `FALANDO`) e à amplitude real da voz.                                                     
  - Terminal de conversa com respostas exibidas em streaming.                       
                               
- **Reconhecimento Facial Local e Controle de Acesso:**                              
  - Processamento 100% offline usando OpenCV (`Haar Cascade` + `LBPH`), sem dependência de bancos externos ou nuvem.                                     
  - Autenticação sob demanda ao iniciar o sistema e troca rápida de perfil pelo botão **Trocar Usuário** no cabeçalho, economizando recursos de CPU.                                
  - Cadastro silencioso de novos usuários e matriz de permissões por nível (`Administrador`, `Cadastrado` e `Visitante`) para proteger ações sensíveis no computador.                              
          
- **Voz Neural & Reconhecimento de Fala (STT / TTS):**           
  - Escuta contínua por voz com detecção automática de atividade vocal (VAD) e filtro de ruído ambiente.       
  - Voz neural masculina em português (`pt-BR-AntonioNeural` via `edge-tts` + `miniaudio` + `sounddevice`) com pipeline paralelo de baixa latência e dicionário fonético integrado.               

- **Automação e Inteligência Artificial:**
  - Suporte flexível a múltiplos provedores de LLM (**Google Gemini**, **OpenAI** ou **Ollama** local).     
  - Execução de programas, pesquisas na web e geração automática de scripts de programação.   

## Estrutura do Projeto 

```text
ryze/
├── core/
│   ├── assistant.py       # Cérebro do assistente, roteamento e permissões
│   ├── face_manager.py    # Reconhecimento facial local (OpenCV LBPH)
│   ├── voice_engine.py    # STT contínuo e TTS neural em streaming
│   ├── llm_client.py      # Integração com Gemini, OpenAI e Ollama
│   └── system_tools.py    # Telemetria (CPU/RAM) e ações no sistema
├── ui/
│   ├── main_window.py     # Janela principal HUD em tela cheia
│   ├── ryze_orb.py        # Malha neural 3D animada
│   ├── hud_widgets.py     # Cards, botões neon, gráfico de CPU e gauge de RAM
│   └── theme.py           # Paleta de cores e utilitários visuais
├── config.py              # Configurações, permissões e variáveis de ambiente
├── register_owner.py      # Script para cadastrar o rosto do Administrador
└── main.py                # Ponto de entrada da aplicação
```

## Instalação e Configuração

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/seu-usuario/ryze.git
   cd ryze
   ```

2. **Crie e ative um ambiente virtual:**
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # Linux/macOS:
   source .venv/bin/activate
   ```

3. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure as variáveis de ambiente:**
   Crie um arquivo `.env` na raiz do projeto com a chave do provedor de IA desejado:
   ```env
   LLM_PROVIDER=gemini
   GEMINI_API_KEY=sua_chave_aqui
   GEMINI_MODEL=gemini-3.1-flash-lite
   ```

5. **Cadastre o Administrador e inicie o RYZE:**
   ```bash
   python register_owner.py
   python main.py
   ```

## Tecnologias Utilizadas

- **Interface Gráfica:** Python, `customtkinter`, `tkinter`
- **Visão Computacional:** `opencv-contrib-python`, `numpy`
- **Áudio e Voz:** `edge-tts`, `miniaudio`, `sounddevice`, `SpeechRecognition`
- **Sistema:** `psutil`, `python-dotenv`
