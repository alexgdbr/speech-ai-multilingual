# speech-ai-multilingual
Código para gravação de voz, transcrição de áudio para texto, captar a pergunta e gerar uma repostas e transformar em áudio e reproduz.

Speech-to-Text e Text-to-Speech com Whisper, ChatGPT e gTTS

Este projeto demonstra como integrar captura de áudio, transcrição de voz, geração de resposta inteligente e síntese de fala em um pipeline completo. Utilizamos as seguintes tecnologias:

Whisper (OpenAI) para transcrição de áudio em múltiplos idiomas.

ChatGPT (OpenAI) para geração de respostas inteligentes.

gTTS (Google Text-to-Speech) para converter texto em áudio.

Python + JavaScript para gravação de voz no Google Colab.



Gravação de voz diretamente no navegador (via Colab).

Transcrição automática do áudio com Whisper.

Envio da transcrição para o ChatGPT e obtenção de resposta.

Conversão da resposta em áudio com gTTS.

Suporte a múltiplos idiomas.



├── src/
│   ├── record_audio.py       # Função de gravação de áudio
│   ├── transcribe.py         # Transcrição com Whisper
│   ├── chatgpt_response.py   # Integração com ChatGPT
│   ├── tts.py                # Conversão de texto em fala
├── notebooks/
│   └── demo_pipeline.ipynb   # Notebook de demonstração
├── docs/
│   └── README.md             # Documentação do projeto



Clone o repositório e instale as dependências:

pip install git+https://github.com/openai/whisper.git
pip install openai gtts



Gravação de áudio

Execute a função record() para capturar voz.

Transcrição com Whisper

import whisper
model = whisper.load_model("small")
result = model.transcribe("request_audio.wav", fp16=False)
print(result["text"])

Integração com ChatGPT

import openai
openai.api_key = "SUA_CHAVE_OPENAI"

response = openai.ChatCompletion.create(
    model="gpt-3.5-turbo",
    messages=[
        {"role": "system", "content": "Você é uma assistente que responde de forma clara e amigável."},
        {"role": "user", "content": result["text"]}
    ]
)

reply_text = response["choices"][0]["message"]["content"]
print(reply_text)

Conversão em áudio com gTTS

from gtts import gTTS
from IPython.display import Audio

tts = gTTS(reply_text, lang="pt")
tts.save("response.mp3")
display(Audio("response.mp3", autoplay=True))



Detecção automática de idioma com Whisper.

Respostas multilíngues adaptadas ao idioma do usuário.

Possibilidade de integração com Streamlit ou Gradio para criar uma interface web.



Adicionar tradução automática (ex.: fala em português, resposta em inglês).

Criar interface gráfica simples para uso fora do Colab.

Publicar exemplos de uso no README com prints ou GIFs.



Este projeto é open-source e pode ser utilizado para fins educacionais e de portfólio.
