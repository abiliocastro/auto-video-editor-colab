# Auto Video Editor — Google Colab + Google Drive

Notebook em Python para automatizar o primeiro corte de vídeos para o YouTube **diretamente na nuvem (Google Colab)** usando **FFmpeg**, sem precisar baixar arquivos pesados para o seu computador.

## O que ele faz

1. **Conecta ao Google Drive** pelo link (ou ID) da pasta com os vídeos brutos (`.MOV` ou `.mp4`).
2. **Detecta momentos-chave** analisando a energia RMS do áudio por segundo (picos de fala, ação e comemorações) para cortar tempos mortos.
3. **Monta um teaser inicial** (`"NESSE VÍDEO"`) com os melhores picos de áudio.
4. **Encaixa a abertura do canal** (opcional) logo após o teaser.
5. **Trata vídeos verticais automaticamente** aplicando fundo desfocado no padrão `16:9` (com opção de rotacionar arquivos específicos em `90°`, `-90°` ou `180°`).
6. **Adiciona barra de inscrição** (opcional) na borda inferior nos segundos finais do vídeo.
7. **Exporta em CFR (Constant Frame Rate)** — `30` ou `60 fps` fixos — pronto para abrir direto no **Kdenlive** (ou outros editores) sem precisar transcodificar.

---

## Como usar

1. Abra o arquivo [`Auto_Video_Editor_Colab.ipynb`](Auto_Video_Editor_Colab.ipynb) no **Google Colab** (clicando no botão **Open in Colab** ou fazendo upload do `.ipynb` para o seu Google Drive).
2. Na **Célula 1**, preencha os campos do formulário:
   - **`LINK_OU_ID_DA_PASTA`** *(obrigatório)*: link ou ID da pasta do Google Drive onde estão os vídeos brutos.
   - **`ABERTURA_LINK_OU_ID`** *(opcional)*: link ou ID do arquivo de abertura do canal.
   - **`SUBSCRIBE_LINK_OU_ID`** *(opcional)*: link ou ID da barra de inscrição (overlay inferior nos segundos finais).
3. Na **Célula 2**, ajuste as configurações desejadas:
   - **`DURACAO_ALVO_MIN`**: duração aproximada do vídeo final (5 a 30 min).
   - **`RESOLUCAO`**: `1920x1080` (Full HD) ou `3840x2160` (4K).
   - **`FPS`**: `30` ou `60` (exportado em taxa fixa CFR).
   - **`FUNDO_DESFOCADO_EM_VERTICAIS`**: preenche as laterais de vídeos verticais com o próprio vídeo desfocado.
   - **`ROTACIONAR_ARQUIVOS`**: rotação manual por arquivo, ex.: `IMG_0065.MOV:90, IMG_0067.MOV:-90`.
   - **`TRECHOS_OBRIGATORIOS`**: garante a inclusão de momentos específicos no corte final, ex.: `IMG_0064.MOV@01:20-02:05, IMG_0073.MOV@45-70, IMG_0067.MOV` (aceita `MM:SS`, `HH:MM:SS`, segundos ou apenas o nome do arquivo inteiro).
   - **`NUM_TEASERS`** / **`DURACAO_CADA_TEASER`** / **`TEXTO_TEASER`**: configura o bloco inicial `"NESSE VÍDEO"`.
   - **`USAR_BARRA_INSCRICAO`** / **`SEGUNDOS_ANTES_DO_FIM`** / **`REMOVER_FUNDO_VERDE_BARRA`**: configura a barra final.
4. No menu do Colab, clique em **Ambiente de execução → Executar tudo** (`Ctrl+F9`).
5. Autorize o acesso ao seu Google Drive quando solicitado.
6. Ao final, o vídeo pronto (`<Nome_da_Pasta>_EDITADO.mp4`) será salvo automaticamente dentro da mesma pasta no Google Drive.

---

## Requisitos

- Conta Google com acesso ao **Google Drive** e **Google Colab** (versão gratuita já funciona).
- Os vídeos brutos ordenados pelo nome do arquivo (caso tenha clipes vindos de outros apps como WhatsApp, renomeie-os para seguir a ordem desejada).
