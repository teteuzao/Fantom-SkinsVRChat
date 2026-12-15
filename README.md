# Fantom SkinsVRChat - repo de atualizacao

Repositorio de update do **Fantom SkinsVRChat**.

## Arquivos

- `FantomSkinsVRChat_1.0.0.exe` - build atual (a versao vale pelo nome do arquivo)
- `fantom-skins-version.txt` - manifesto de atualizacao (assinado Ed25519)
- `release/fantom-skins-version.txt` - alias para instalacoes antigas

## Ciclo de release

1. Rodar `build.bat` na raiz do projeto
2. Rodar `update-fantom/update_fantom.bat`
3. O bat publica o exe e o manifesto e confere API/raw

Quem abrir uma versao antiga recebe a atualizacao obrigatoria.