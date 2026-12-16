# Ficha D&D 3.5e — Gerar APK via GitHub Actions

Este projeto já inclui o workflow `.github/workflows/build-apk.yml` configurado para compilar o arquivo `.apk` automaticamente na nuvem do GitHub.

## Passo a passo para gerar seu APK:
1. Crie um repositório novo no GitHub (pode ser **Público** ou **Privado**).
2. Envie todos os arquivos extraídos deste `.zip` para a raiz do repositório (incluindo a pasta oculta `.github`).
3. No repositório do GitHub, clique na aba **Actions**.
4. Aguarde o workflow **Gerar APK Android** finalizar (fica com um ícone verde ✔ em ~2 a 3 minutos).
5. Clique no workflow concluído, role até a seção **Artifacts** no final da página e baixe **Ficha-DnD-3.5-APK**.
6. Extraia o arquivo baixado para obter o `app-debug.apk` e instale diretamente no seu celular Android.
