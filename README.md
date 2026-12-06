# vetra.

Editor vetorial para celular, no estilo Illustrator/CorelDRAW, feito para telas pequenas.

## Como baixar o APK

1. Abra a aba **Releases** deste repositório.
2. Baixe o arquivo `vetra-N.apk` da versão mais nova.
3. No celular Android, abra o arquivo e permita "instalar apps desconhecidos" quando pedir.

Cada vez que algo é enviado para a branch `main`, o GitHub gera um APK novo sozinho
(aba **Actions** → "Gerar APK").

## Onde fica cada coisa

- `app/src/main/assets/index.html` — o app inteiro (editor, telas, vetorização).
- `app/src/main/java/com/vetra/app/MainActivity.java` — a "casca" Android que abre o app,
  escolhe arquivos e salva em **Downloads/Vetra**.
- `.github/workflows/build-apk.yml` — a receita que gera o APK no GitHub.

## Observações

- O APK é assinado com a chave de teste (debug). Serve para instalar e testar; para publicar
  na Play Store é preciso uma chave própria.
- Arquivos salvos pelo app (.vetra, PDF, SVG, PNG) vão para a pasta **Downloads/Vetra**.
