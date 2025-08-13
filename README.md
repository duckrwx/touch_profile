# ⚡ Botões e Páginas para Touch Portal

<img width="205" height="413" alt="image" src="https://github.com/user-attachments/assets/b2f7389b-fe22-4afa-91d0-3a73d2d92e88" />


## 🚀 Sobre o Projeto

Este repositório contém uma coleção de botões e páginas customizadas para o [Touch Portal](https://www.touch-portal.com/), um poderoso software de controle e automação para PCs. O objetivo é fornecer designs e funcionalidades úteis para controle de áudio, streaming, e outras tarefas diárias, de forma simples e visualmente agradável.

Cada botão e página foi projetado com um foco em **usabilidade** e **estética**, permitindo que você personalize sua experiência no Touch Portal de acordo com suas necessidades.



---



## ✨ Exemplo: Slider de RGB

Este slider permite o controle de cores RGB, ideal para automação de fitas de LED, lâmpadas inteligentes ou periféricos de computador. A funcionalidade depende do uso de um plugin específico, como o **Plugin RGB** do Touch Portal.

**Funcionalidades:**
- **Controle de Cores:** Ajusta a intensidade de uma cor (vermelho, verde ou azul).
- **Integração:** Funciona com dispositivos que suportam o controle RGB via plugin.
- **Feedback visual:** O texto do slider pode exibir o valor atual da intensidade da cor.

  **Instale o plugin apropriado para o seu hardware (OpenRGB).**

---

## ✨ Exemplo: Speed Test

Este botão inicia um teste de velocidade da internet e exibe os resultados de download e upload em uma variável global, que pode ser mostrada em qualquer outro botão. Ele utiliza um plugin para fazer a medição.

**Funcionalidades:**
- **Início do Teste:** Um simples clique no botão inicia um teste de velocidade.
- **Exibição de Resultados:** Armazena os valores de download e upload em variáveis globais.
- **Automação:** Pode ser usado para monitorar a velocidade da sua conexão.

**Ações no Touch Portal:**
1.  **Instale o plugin de teste de velocidade.** (Existem vários plugins de terceiros para isso).
2.  Na seção `On Press`, adicione a seguinte ação:
    - **`Speedtest Plugin`**: Adicione a ação para iniciar o teste.
    - **`Wait for results`**: Ação para aguardar a finalização do teste.
    - **`Set State`**: Use esta ação para armazenar os resultados em variáveis globais. Por exemplo:
        - `State ID`: `download_speed`
        - `Value`: `[variável do plugin para velocidade de download]`
        - `State ID`: `upload_speed`
        - `Value`: `[variável do plugin para velocidade de upload]`
3.  Em outro botão, você pode exibir os resultados usando a sintaxe de variáveis globais: `${download_speed} Mbps / ${upload_speed} Mbps`.

---


---

## 📧 Contato

Se você tiver alguma dúvida ou sugestão, pode entrar em contato comigo em [vilarins.unb@gmail.com).

