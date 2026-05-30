# Leitor de QR Code — Câmera em tempo real

Lê QR Codes diretamente pela câmera do dispositivo, em tempo real, usando a biblioteca jsQR e a API `getUserMedia` do navegador.

## Tecnologias

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## Como funciona

Ao abrir a página, o navegador solicita permissão para acessar a câmera. O stream de vídeo é capturado frame a frame via `requestAnimationFrame`, cada frame é desenhado em um canvas e analisado pela biblioteca [jsQR](https://github.com/cozmo/jsQR). Quando um QR Code é detectado, o conteúdo é exibido na tela — sem reexibir caso o mesmo código seja lido repetidamente.

## Estrutura

```
read_qrcode/
└── qrcode_page.html
```

## Como visualizar

```bash
git clone https://github.com/WilliamBassedone/read-qrcode.git
cd read-qrcode
```

Abra o `qrcode_page.html` no navegador. Requer câmera disponível no dispositivo e conexão com internet para carregar jsQR via CDN.

> Para funcionar corretamente, pode ser necessário servir o arquivo via servidor local (ex: Live Server) por conta das restrições de `getUserMedia` em contextos não-HTTPS.
