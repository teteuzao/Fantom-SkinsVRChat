# Fantom SkinsVRChat — PC (Windows)

Repositório de distribuição e atualização do **Fantom SkinsVRChat para Windows**.
Aqui ficam apenas o executável, o manifesto assinado, o alias de compatibilidade e
este README. O código-fonte do programa é privado e não fica neste repositório.

## O que o app faz

O Fantom SkinsVRChat é um aplicativo para Windows que procura, mostra, salva e usa
avatares/skins públicos do VRChat. Tudo roda no seu PC: o servidor local só escuta
em `127.0.0.1` (porta 8321) e a interface abre em uma janela app do Edge/Chrome com
perfil dedicado. Não precisa de conta para pesquisar; a conta VRChat é opcional e
serve para ver amigos e aplicar um avatar na sua sessão.

## Tudo que o app tem

### Busca de avatares

- **8 fontes**: **Todas as fontes** (agregado global), **AviSeek** (catálogo completo),
  **VRCDB**, **NekoSuneVR**, **PAW** (Puppy's Avatar World), **avtr.icu**, **avtrDB** e
  **Prismic** (base pública do mundo Prismic's Avatar Search).
- **Filtros**: plataforma (`PC`, `Quest`, `iOS`), tag, autor e ordenação
  (relevância, recentes, populares, nome) — valem em todas as fontes e na busca
  inteligente, com termo ou sem termo.
- **Paginação**: botão "carregar mais" com os itens seguintes; o agregado tem limite
  de tempo por fonte (6 s) para uma fonte lenta não travar o resto.
- **Prismic**: base pública com cerca de 1,2 milhão de avatares (base principal +
  listas de Quest e iOS); baixa uma vez, fica em cache no PC e busca localmente,
  inclusive sem termo e com filtro de plataforma.
- **Busca inteligente (IA local)**: entende sinônimos em português/inglês e erros de
  digitação (similaridade fuzzy), reordena por nome/tags/autor/descrição e respeita
  plataforma, tag, autor e ordenação.
- **Sem termo**: o botão buscar mostra avatares aleatórios nas fontes selecionadas
  (com os filtros preenchidos); ao abrir o programa são exibidos os recentes.
- **Miniaturas**: proxy local com cache em disco e lista de hosts permitidos;
  com a conta logada, os cards do Prismic também puxam a imagem pela API oficial.
- **Cards**: imagem, nome, autor, descrição, tags/plataformas e ações
  **COPIAR ID**, **LINK**, **DETALHES** e favorito (estrela).
- **Resiliência**: rede de proteção para fonte fora do ar (cai para "todas as fontes"),
  retry em erros temporários e aviso de resultados antigos quando necessário.
- **Botão recarregar** no topo para reiniciar a página.

### Catálogo local (offline)

- Aba **Catálogo**: sincroniza os avatares para armazenamento local no PC e permite
  filtrar o que já foi salvo por nome/texto e plataforma, com paginação — funciona
  sem internet.

### Favoritos

- Estrela em qualquer card salva nos favoritos do PC.
- Exportar favoritos em **JSON** e **CSV**, e copiar os links de uma vez.

### Conta VRChat (opcional)

- **Login** com usuário/e-mail e senha direto na API oficial do VRChat, com suporte a
  **2FA (TOTP)**.
- **Lembrar de mim**: só o cookie de sessão é salvo em
  `%LOCALAPPDATA%\fantom-skins\vrchat-session.json`; a senha nunca é gravada.
  Sem marcar, a sessão fica apenas em memória.
- **Meu avatar**: mostra o avatar atual da conta com o status real (público/privado)
  e plataformas.
- **Amigos**: lista completa de amigos (online/active + offline, via API oficial),
  com imagem do avatar em uso, status, plataforma, tags e filtro "só online".
- **Buscar amigo** na lista (por nome, status e tags).
- **Botão SKIN** em cada amigo: procura o avatar público em uso pelo arquivo da
  imagem (avtrDB/avtr.icu), confirma o status na API oficial e abre o avatar; se for
  privado ou não estiver nos bancos, abre a busca inteligente com avatares semelhantes.
- **Usar avatar**: com a conta logada, aplica um avatar encontrado na busca à sua
  sessão do VRChat.

### Configurações e sobre

- Cor de destaque (roxo, azul, verde, rosa, laranja), tamanho dos cards
  (pequeno/médio/grande) e itens por página (30/60/100), salvos no PC.
- Tela **Sobre** com versão, criador **Teteuzao**, Discord **teteuzao_**, GitHub e
  passo a passo de uso.

### Janela de entrada, atualização automática e fechamento

- O executável é um **launcher único** com o motor (servidor + interface) embutido.
- Ao abrir, uma janela mostra logo, versão e o status da checagem de atualização;
  o botão **ENTRAR** só libera depois da checagem (gate obrigatório enquanto em exe).
- O **manifesto** de atualização é assinado com **Ed25519** e o exe é conferido por
  MZ/PE + `sha256` antes de aplicar; o canal é o GitHub (`raw` da raiz + alias em
  `release/`). O app recheca sozinho a cada 10 minutos e também pelo botão
  "verificar atualização".
- Ao atualizar, instala o motor novo no cache local, reabre o launcher novo, apaga a
  versão antiga e segue. Nada é publicado sem o dono.
- Fechar a janela do site encerra o servidor e o launcher juntos (presença por SSE/
  alive/bye + health check + watchdog).
- O botão "Abrir site"/ENTRAR abre o site em janela app (Edge/Chrome com perfil
  dedicado em `%LOCALAPPDATA%\fantom-skins\browser`); aba comum só como fallback.

### Contador de uso silencioso e painel

- O app envia um ping anônimo ao Worker Cloudflare
  `fantom-telemetry.mateusdeabreu084.workers.dev` (o mesmo do app Android; o PC
  aparece como `PC x64` na mesma lista): id aleatório `dev-`+32 hex guardado em
  `%LOCALAPPDATA%\fantom-skins\device-id.json`, versão do app, arquitetura (`PC x64`
  ou `PC arm64`) e sistema (`Windows 11/10` + release). Um ping ao abrir e depois no
  máximo 1 por hora; falha é ignorada. Sem Worker configurado, cai no contador
  diário do abacus (`teteuzao-fantom-pc`).
- Painel nativo opcional no PC (`PainelFantomPC.exe`, WinForms, feito na pasta do
  projeto, fora do repo público): cards de aparelhos/ativos 5 min, 1h, 24h, 7 dias,
  30 dias e lista por aparelho (status online/ativo/recente/offline, dispositivo,
  sistema, versão, última/primeira vez, pings e id).

### Privacidade e segurança

- Servidor só em loopback (`127.0.0.1`), com validação de `Host`/`Origin`.
- A senha do VRChat nunca é gravada; sessão em memória por padrão e só o cookie com
  "lembrar de mim".
- Nenhum dado pessoal no contador: apenas id aleatório, versão, arquitetura e
  nome/release do sistema.
- O publicador nunca envia código-fonte: o repo e o GitHub Release recebem somente o
  exe, o manifesto, o alias e o README.

## Arquivos neste repositório

- `__EXE__` — launcher da versão atual, com o motor embutido
  (a versão vale pelo nome do arquivo).
- `fantom-skins-version.txt` — manifesto de atualização assinado
  (`version=`, `exe=`, `notes=`, `sha256=`, `sig=`).
- `release/fantom-skins-version.txt` — alias para instalações antigas.
- `README.md` — este texto.

## Como usar

1. Baixe o `__EXE__` da raiz (ou o asset do GitHub Release correspondente).
2. Abra o arquivo. A janela de entrada mostra a versão e confere a atualização.
3. Quando aparecer "tudo atualizado", clique em **ENTRAR**: o site abre em janela app.
4. Pesquise na barra (ou deixe vazio e clique buscar para aleatórios). Ligue **IA**
   para a busca inteligente; use os filtros de plataforma, tag, autor e ordenação.
5. Salve nos favoritos com a estrela, ou sincronize o catálogo para uso offline.
6. Para a conta VRChat, faça login (com 2FA se a conta tiver) na aba **Conta VRChat**.
7. Feche a janela do site para encerrar tudo.

## Requisitos

- Windows 10 ou 11 (x64; há também build arm64).
- Microsoft Edge ou Google Chrome instalado (para a janela app; sem eles abre no
  navegador padrão).

## Atualização

O manifesto e o exe são conferidos (Ed25519 + `sha256`) antes de aplicar. Quem abrir
uma versão antiga recebe a atualização obrigatória pelo próprio app.

## Contato

- Criador: **Teteuzao**
- Discord: **teteuzao_**
- GitHub: **github.com/teteuzao**
