<div align="center">

  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:7f1d1d,50:1d4ed8,100:1e3a8a&height=170&section=header&text=Assistente%20Virtual%20por%20Voz&fontSize=36&fontColor=ffffff&fontAlignY=38&desc=Desenvolvido%20em%20Python&descAlignY=58&descSize=16"
    width="100%"
    alt="Assistente Virtual por Voz"
  />

  <img src="https://img.shields.io/badge/Python-1d4ed8?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SpeechRecognition-0d1117?style=for-the-badge&logoColor=60a5fa" alt="SpeechRecognition" />
  <img src="https://img.shields.io/badge/gTTS-0d1117?style=for-the-badge&logo=google&logoColor=60a5fa" alt="gTTS" />
  <img src="https://img.shields.io/badge/Requests-0d1117?style=for-the-badge&logoColor=60a5fa" alt="Requests" />
  <img src="https://img.shields.io/badge/BeautifulSoup-0d1117?style=for-the-badge&logoColor=60a5fa" alt="BeautifulSoup" />
  <img src="https://img.shields.io/badge/Windows-991b1b?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />

</div>

---

## 📖 Sobre o projeto

Neste projeto eu desenvolvi, em **Python**, um assistente virtual controlado por voz. O programa captura o áudio do microfone, converte a fala em texto, interpreta o comando em português e responde por voz ou executa uma ação no computador.

Eu organizei tudo em um único script (`assistente.py`) e combinei reconhecimento e síntese de voz, requisições HTTP a APIs públicas, web scraping e automação do sistema operacional.

---

## 🔄 Como eu estruturei o fluxo

```mermaid
flowchart LR
    A["🎤 Microfone<br/>speech_recognition"] --> B["📝 Fala → texto<br/>recognize_google (pt-BR)"]
    B --> C["🧭 executa_comandos()<br/>palavras-chave"]
    C --> D["🌐 APIs e web<br/>requests · BeautifulSoup"]
    C --> E["💻 Sistema<br/>os · webbrowser"]
    D --> F["🔊 Resposta por voz<br/>gTTS · playsound"]
    E --> F
```

1. Na função `main()`, eu toco uma saudação e entro em um loop de escuta.
2. Em `monitora_audio()`, eu ouço o microfone, transcrevo a fala com o reconhecimento do Google e envio o texto para `executa_comandos()`.
3. Em `executa_comandos()`, eu procuro palavras-chave na frase e chamo a função correspondente.
4. Em `cria_audio()`, eu gero um arquivo `.mp3` com o gTTS, toco com o playsound e apago o arquivo em seguida.

---

## 🎙️ Comandos que implementei

| Categoria | Exemplo de comando | O que acontece |
|:---|:---|:---|
| **Hora** | "que horas são" | Informa a hora atual por voz |
| **Pesquisa** | "pesquisar … no google" / "pesquisar … no youtube" | Abre a busca no navegador padrão |
| **Música** | "melhor música", "melhor banda", "melhor álbum" | Abre links do Spotify definidos no código |
| **Playlists** | "playlist de rock", "playlist eletronica", "playlist brasileira" | Abre a playlist correspondente no Spotify |
| **Cotação** | "dólar", "euro", "bitcoin" | Informa a cotação em reais (AwesomeAPI) |
| **Clima** | "clima em *cidade*" / "temperatura em *cidade*" | Informa temperatura e umidade (OpenWeatherMap) |
| **Filmes** | "filmes populares" | Lê os 5 filmes mais populares (TMDB) |
| **Notícias** | "notícias" | Busca as 5 primeiras manchetes do Google Notícias |
| **Tradutor** | "traduzir para inglês" / "traduzir para português" | Pergunta o que traduzir, traduz e fala o resultado |
| **Lembretes** | "novo lembrete" / "mostrar lembretes" | Cria ou exibe notas no Notezilla |
| **Programas** | "abrir google chrome", "abrir discord", "abrir notion"… | Abre o programa pelo caminho configurado |
| **Desligamento** | "desligar computador em uma hora" / "meia hora" / "cancelar desligamento" | Agenda ou cancela o desligamento do Windows |
| **Encerrar** | "fechar assistente" | Finaliza o programa |

---

## 🧰 Tecnologias e bibliotecas

| Função | Biblioteca |
|:---|:---|
| Captura e reconhecimento de voz | `SpeechRecognition` (+ `PyAudio` para o microfone) |
| Síntese de voz | `gTTS` |
| Reprodução de áudio | `playsound` |
| Requisições HTTP | `requests`, `urllib` |
| Web scraping | `BeautifulSoup` (`beautifulsoup4`) |
| Tradução | `translate` |
| Sistema e navegador | `os`, `sys`, `webbrowser`, `datetime` |

**APIs externas que integrei:** [AwesomeAPI](https://docs.awesomeapi.com.br/api-de-moedas) (câmbio), [OpenWeatherMap](https://openweathermap.org/api) (clima), [TMDB](https://developer.themoviedb.org/) (filmes) e Google Notícias (RSS).

---

## 🧠 Decisões de projeto

- **Windows:** eu escolhi usar `os.startfile` e o comando `shutdown` do Windows para abrir programas e agendar o desligamento.
- **Comandos por palavras-chave:** eu decidi interpretar a fala procurando termos na frase, usando uma cadeia de `if/elif` dentro de `executa_comandos()`.
- **Voz online:** eu usei o reconhecimento do Google e o gTTS, que dependem de conexão com a internet.
- **Configuração no código:** eu coloquei no próprio script os caminhos dos programas, os links do Spotify e os campos das chaves de API.
- **Lembretes:** eu integrei o Notezilla por linha de comando para criar e exibir notas.

---

## 🚀 Como executar

### Pré-requisitos

- Windows
- Python 3
- Microfone e conexão com a internet

### Instalação

```bash
git clone https://github.com/thiagosilvaventura/<nome-do-repositorio>.git
cd <nome-do-repositorio>

pip install SpeechRecognition PyAudio gTTS playsound requests beautifulsoup4 translate
```

> Se o `playsound` apresentar erro ao instalar ou tocar áudio, uma alternativa conhecida é instalar a versão `1.2.2` (`pip install playsound==1.2.2`).

### Configuração

No `assistente.py`, eu deixei valores de exemplo entre `< >` que precisam ser substituídos:

| Onde | O que colocar |
|:---|:---|
| `filmes()` → `token` | Sua chave da API do TMDB |
| `clima()` → `token` | Sua chave da API do OpenWeatherMap |
| `os.startfile("<caminho …>")` | Caminho do executável de cada programa na sua máquina |
| Links do Spotify | Suas músicas, álbuns e playlists preferidas |
| Comandos de lembrete | Caminho de instalação do Notezilla, se você usar |

> 🔒 Não publique suas chaves de API no GitHub. Prefira lê-las de variáveis de ambiente (`os.environ`) ou de um arquivo `.env` listado no `.gitignore`.

### Execução

```bash
python assistente.py
```

O assistente se apresenta por voz e passa a ouvir os comandos.

---

<div align="center">

  Desenvolvido por **Thiago Ventura** ·
  <a href="https://github.com/thiagosilvaventura">GitHub</a> ·
  <a href="https://linkedin.com/in/sventurathiago">LinkedIn</a>

</div>
