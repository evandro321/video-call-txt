# VirtualCam — Extensão para WhatsApp Web
> **Prova de Conceito & Melhorias de Transmissão WebRTC (V2)**  
> Extensão para Google Chrome (Manifest V3) que permite utilizar qualquer ficheiro de vídeo local do computador como câmara numa videochamada do WhatsApp Web, com enquadramento vertical nativo de smartphone 9:16 (720 × 1280 @ 30 FPS) e preservação integral do microfone físico.

---

## 📋 Novidades da Versão 2 (Correções Baseadas em Testes Reais)

1. **Correção de Chamadas Efetuadas (Quando o utilizador liga pelo WhatsApp Web):**
   - No WhatsApp Web, chamadas de saída utilizam `pc.addTransceiver('video')` e `pc.createOffer()`, sem invocar `addTrack` inicialmente.
   - A versão 2 interceta `addTransceiver`, `createOffer`, `setLocalDescription` e `RTCRtpSender.prototype.replaceTrack`, garantindo que **as chamadas feitas a partir do computador transmitem o vídeo virtual com 100% de sucesso**.
2. **Correção do Tamanho de Telemóvel Padrão (Ecrã Total Vertical 9:16):**
   - O Chrome no desktop negocia por padrão restrições de webcam horizontal (1280 × 720).
   - A versão 2 bloqueia o forçamento horizontal através de `track.applyConstraints()` e protege os metadados `getSettings()` e `getCapabilities()` com `720 × 1280` nativo.
   - Adicionado seletor de enquadramento direto no painel:
     - **📱 Ecrã Total de Telemóvel (Sem barras pretas - Padrão):** O vídeo preenche 100% da altura e largura do telemóvel do destinatário via recorte inteligente (*Cover*).
     - **🖼️ Encaixar Vídeo Inteiro (Com barras):** Para quando o utilizador desejar exibir a totalidade de vídeos horizontais com barras letterbox.

---

## 🎯 Visão Geral e Objetivos

O **VirtualCam** resolve as limitações do WhatsApp Web no suporte a fontes de vídeo personalizadas:

1. **Substituir a câmara física por um vídeo local:** O utilizador escolhe um ficheiro do computador (MP4, WebM, MOV, etc.) e a sua imagem é transmitida na videochamada.
2. **Preservar o microfone físico:** O áudio captado durante a chamada é exclusivamente a voz real do utilizador através do microfone do computador. **O som do ficheiro de vídeo nunca é transmitido.**
3. **Simular câmara de smartphone real:** Formato vertical 9:16 com resolução nativa de **720 × 1280 a 30 FPS**.
4. **Sem deformação:** Recorte proporcional (*center-crop*), sem nunca esticar ou comprimir a imagem.
5. **Transmissão contínua em tempo real (Hot-Swap):** Suporte total a ativação prévia ou durante chamadas ativas via `RTCRtpSender.replaceTrack()`.

---

## 🛠 Arquitetura e Requisitos Técnicos

### 1. Manifest V3 & MAIN World
Injetado em `"world": "MAIN"` e `"run_at": "document_start"` para intercetar o ciclo de vida WebRTC antes de qualquer script do WhatsApp Web ser instanciado.

### 2. Suporte Completo a Chamadas Recebidas e Efetuadas
- **Chamadas Recebidas:** `navigator.mediaDevices.getUserMedia` intercetado para devolver a faixa virtual vertical e o microfone físico.
- **Chamadas Efetuadas (Saída):** Interceção de `pc.addTransceiver`, `pc.createOffer`, `pc.setLocalDescription` e `sender.replaceTrack`.

---

## 🚀 Instalação e Atualização no Google Chrome

1. Abra o navegador Google Chrome e vá para `chrome://extensions/`.
2. Ative o **Modo do programador** (*Developer mode*).
3. Se a extensão já estiver carregada, clique no ícone de **Atualizar (⟳)** no cartão da extensão **VirtualCam - WhatsApp Web**.
   *(Se for a primeira vez, clique em "Carregar expandida" e selecione a pasta `C:\Users\pc\Downloads\videocall ext`).*
4. Recarregue a página do WhatsApp Web ([https://web.whatsapp.com/](https://web.whatsapp.com/)).
5. Selecione o vídeo no painel flutuante, certifique-se de que o modo está em **"📱 Ecrã Total de Telemóvel"** e clique em **"🟢 Ativar câmara virtual"**.
