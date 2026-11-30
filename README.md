# Muniz Maps — canal de atualização

Só os binários. O código do app fica no computador do Muniz.

## Como o app se atualiza

1. O app lê o `updates.json` deste repositório:
   <https://raw.githubusercontent.com/tenmuniz/munizmaps-app/main/updates.json>
2. Compara `versao` com a versão instalada.
3. Se a de cá for maior, baixa o APK da release e abre o instalador do Android.

## Publicar uma versão nova

Na pasta do projeto:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\publicar-atualizacao.ps1
```

O script lê a versão do `android/app/build.gradle`, sobe o APK como release deste
mesmo número, grava o `updates.json` no `main` e mostra o link.
