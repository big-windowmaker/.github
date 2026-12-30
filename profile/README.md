<p align="center">
  <img src="https://raw.githubusercontent.com/big-windowmaker/big-wm/main/themes/logo/big-wm.svg" width="130" alt="Logo do Big WindowMaker">
</p>

<h1 align="center">Big WindowMaker</h1>

<p align="center">
  <b>O Window Maker como desktop completo, sobre o <a href="https://www.biglinux.com.br">BigLinux</a> / <a href="https://communitybig.org">BigCommunity</a>.</b><br>
  A elegância do NeXTSTEP, a integração de um sistema atual e duas sessões:<br>
  <b>X11</b> (Window Maker) e <b>Wayland</b> (wlmaker).
</p>

<p align="center">
  <a href="https://github.com/big-windowmaker/build-iso/releases"><img src="https://img.shields.io/badge/ISO-RC%204-2d85c6" alt="ISO RC 4"></a>
  <img src="https://img.shields.io/badge/arquitetura-x86__64-555" alt="x86_64">
  <img src="https://img.shields.io/badge/boot-UEFI%20e%20BIOS-2d85c6" alt="UEFI e BIOS">
  <img src="https://img.shields.io/badge/Wayland-experimental-orange" alt="Wayland experimental">
</p>

<p align="center">
  <a href="#-baixar-a-iso">Baixar</a> ·
  <a href="#-gravar-no-pendrive">Gravar</a> ·
  <a href="#-iniciar-pelo-pendrive">Iniciar</a> ·
  <a href="#-instalar-passo-a-passo">Instalar</a> ·
  <a href="#-primeiros-passos">Primeiros passos</a> ·
  <a href="#-problemas-comuns">Problemas comuns</a> ·
  <a href="#-informações-técnicas">Técnico</a> ·
  <a href="#-repositórios">Repositórios</a> ·
  <a href="#in-english">English</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/rc1-x11-menu.png" width="100%" alt="Big WindowMaker na sessão X11: menu raiz com Aplicativos e Internet abertos, terminal com o fastfetch mostrando Big WindowMaker, Window Maker 0.96.0 e o tema OneStepBack, o Dock à direita com o Relógio e Calendário, a bandeja, o volume, a música, CPU, memória e rede, o Clip à esquerda e o Dock com Abas embaixo">
</p>

> [!IMPORTANT]
> **RC 4: a candidata à versão final.** O Big WindowMaker já serve para o dia
> a dia na sessão X11, e é isso que a RC 4 quer confirmar com mais pessoas e
> mais computadores. Instale num computador com **backup** (ou
> experimente antes no modo live ou numa máquina virtual) e conte o que
> encontrou pelo menu **Sessão > Relatar problema**. O sistema instalado recebe
> as correções pelo `pacman`, do repositório assinado
> [`[big-wm]`](https://github.com/big-windowmaker/repo).

## ✨ Destaques

| | |
|---|---|
| **Duas sessões, a mesma cara** | Window Maker no X11 (padrão, estável) e wlmaker no Wayland (experimental), com o mesmo tema, menus, papel de parede e atalhos. Você escolhe na tela de login. |
| **Dock, Clip e dockapps** | Dock com relógio, CPU, memória, rede, música, volume e bandeja; Clip com navegador, arquivos, terminal e aplicativos, na mesma ordem nas duas sessões; cerca de 30 dockapps clássicos (wmcube, wmglobe, wmweather, wmmoonclock...) já instalados e outros na **Central de DockApps**, 190 ao todo, que também instala um arquivo baixado e põe várias cópias do mesmo ([big-wm-dockapp-center](https://github.com/big-windowmaker/big-wm-dockapp-center); [catálogo com 399](https://big-windowmaker.github.io/dockapps/)). |
| **Gerenciador de arquivos** | O **Big WM FileViewer**, com as colunas e a prateleira do NeXTSTEP, a árvore de pastas, visualização de arquivos e os plugins do Thunar ([big-wm-fileviewer](https://github.com/big-windowmaker/big-wm-fileviewer)). |
| **Zonas, mosaico e Rolagem** | [wmake-zones](https://github.com/big-windowmaker/wmake-zones): zonas de encaixe ao arrastar (já vêm ligadas) e mosaico automático (Super+Shift+Z), também em vários monitores; no Wayland, a **Rolagem contínua**: as janelas em colunas numa faixa que rola, com visão geral e áreas de trabalho que aparecem conforme o uso. |
| **Relógio e Calendário** | No Dock, a hora, a data e o próximo compromisso; parar o ponteiro em cima abre a agenda, e o calendário junta calendários locais, ICS e CalDAV ([big-wm-clock-calendar](https://github.com/big-windowmaker/big-wm-clock-calendar)). |
| **Claro ou escuro** | *Aparência > Tema claro / Tema escuro* muda janelas, menus, Dock, GTK 2/3/4, libadwaita e Qt de uma vez. |
| **Tudo no estilo NeXTSTEP** | Barras de título do Window Maker em GTK, Qt, Firefox e VSCodium; ícones redesenhados; GRUB, Plymouth, tela de login e de bloqueio no mesmo estilo. |
| **Área de transferência** | **Super+V** abre o histórico de textos, imagens, arquivos e links, com busca, favoritos, edição e modo privado, nas duas sessões. O menu **Recentes** traz os aplicativos, arquivos e pastas usados por último. |
| **Dock com Abas** | Uma prateleira horizontal com abas, inspirada no OPENSTEP 4.0 beta, com os aplicativos abertos e os favoritos ([tabbed-dock](https://github.com/big-windowmaker/tabbed-dock)). |
| **Acessibilidade** | Leitor de tela Orca com **Super+Alt+S**; teclado na tela, digitação pelo controle e controle na tela ([big-keyboard](https://github.com/big-windowmaker/big-keyboard), em português e inglês); lupa em *Configurações > Lupa* ou com Ctrl+Alt+roda. |
| **Monitores** | *Configurações > Monitores*: resolução, disposição, perfis e volta automática em 15 s se algo der errado; na aba *Inatividade*, quando bloquear, suspender e (no X11) desligar o monitor ([big-wm-display-resolution](https://github.com/big-windowmaker/big-wm-display-resolution)). |
| **Recuperação do sistema** | Quando a área de trabalho não abre, a tela de login oferece uma sessão que procura o defeito (disco cheio, sem internet, atualização interrompida, placa de vídeo) e leva ao conserto ([big-recovery](https://github.com/big-windowmaker/big-recovery)). |
| **Atualizações assinadas** | Os pacotes do Big WindowMaker vêm do repositório `[big-wm]`, assinado e conferido pelo `pacman`; um pacote adulterado é recusado. |
| **Leve** | A sessão X11 usa cerca de 300 MiB de memória (PSS), e o sistema todo cerca de 950 MiB, cinco minutos depois do login numa máquina de 4 GiB. |

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/x11-mosaico.png" alt="Mosaico automático do wmake-zones no X11: terminal com wmake-zones status (mode=tiling, autotile=on, layout=halves) ao lado de duas janelas do gerenciador de arquivos, uma sobre a outra"><br><b>Mosaico automático</b> com o wmake-zones (X11)</td>
<td width="50%"><img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/x11-tema-escuro.png" alt="Modo escuro na sessão X11: terminal com o fastfetch mostrando o tema OneStepBack-Dark e os ícones escuros, o gerenciador de arquivos escuro e o Dock com Abas em cinza-escuro"><br><b>Tema escuro</b> em todos os toolkits (X11)</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/rc1-wayland-area-de-trabalho.png" alt="Sessão Wayland (wlmaker): menu raiz com o submenu Aplicativos, terminal com o fastfetch mostrando wlmaker (Wayland), o Dock e o Clip do wlmaker com os mesmos dockapps do X11 e o Dock com Abas embaixo"><br><b>Sessão Wayland</b> com o wlmaker</td>
<td><img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/monitores.png" alt="Configurações > Monitores com três monitores desenhados em escala, resolução, frequência, orientação e informações do EDID"><br><b>Monitores</b>: várias telas, perfis e reversão segura</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/relogio-agenda.png" alt="Agenda do Relógio e Calendário aberta ao parar o ponteiro sobre o ladrilho do Dock: sábado, 12 de dezembro de 2026, o mês, o compromisso de agora (22:00 às 23:00) e o de mais tarde (Backup semanal às 23:30), com os botões Novo evento e Abrir calendário"><br><b>Relógio e Calendário</b>: a agenda ao parar o ponteiro</td>
<td><img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/area-de-transferencia.png" alt="Janela Área de transferência: Histórico de cópias, botão Modo privado, busca, filtro por tipo e a lista com texto, link e comando, cada um com a hora da cópia, e os botões Limpar, Preferências, Fechar e Copiar"><br><b>Super+V</b>: o histórico da área de transferência</td>
</tr>
</table>

## 💻 Requisitos

| | Mínimo | Recomendado |
|---|---|---|
| Processador | x86_64 (64 bits) | 2 núcleos ou mais |
| Memória | 2 GiB | 4 GiB ou mais |
| Disco | 20 GB (o sistema recém-instalado ocupa cerca de 6 GiB) | 40 GB ou mais |
| Firmware | UEFI ou BIOS (Legacy) | UEFI |
| Pendrive | 8 GB | 8 GB ou mais, USB 3 |
| Vídeo | qualquer placa com driver no Linux | Intel, AMD ou NVIDIA com aceleração 3D (para o Wayland) |

> [!NOTE]
> **Desligue o Secure Boot.** A ISO traz o GRUB sem o *shim* assinado, então
> um firmware com Secure Boot ativo recusa o boot.

## 📥 Baixar a ISO

**Versão atual:** Big WindowMaker **RC 4** (30/12/2026, kernel 6.18).

<p align="center">
  <a href="https://github.com/big-windowmaker/build-iso/releases/tag/big-windowmaker_RC4_2026-12-30_k618-r123"><img src="https://img.shields.io/badge/Baixar-RC%204%20de%2030%2F12%2F2026-2d85c6?style=for-the-badge" alt="Baixar a RC 4 de 30/12/2026"></a>
</p>

A ISO tem 5,0 GiB (5,4 GB) e o GitHub limita cada arquivo a 2 GiB (2,15 GB), por isso ela vem em
**três partes `.7z`**. Baixe as três para a mesma pasta, junto com o
`SHA256SUMS`:

| Arquivo | Tamanho |
|---|---|
| [`big-windowmaker_RC4_2026-12-30_k618-r123.iso.7z.001`](https://github.com/big-windowmaker/build-iso/releases/download/big-windowmaker_RC4_2026-12-30_k618-r123/big-windowmaker_RC4_2026-12-30_k618-r123.iso.7z.001) | 2,10 GB |
| [`big-windowmaker_RC4_2026-12-30_k618-r123.iso.7z.002`](https://github.com/big-windowmaker/build-iso/releases/download/big-windowmaker_RC4_2026-12-30_k618-r123/big-windowmaker_RC4_2026-12-30_k618-r123.iso.7z.002) | 2,10 GB |
| [`big-windowmaker_RC4_2026-12-30_k618-r123.iso.7z.003`](https://github.com/big-windowmaker/build-iso/releases/download/big-windowmaker_RC4_2026-12-30_k618-r123/big-windowmaker_RC4_2026-12-30_k618-r123.iso.7z.003) | 1,18 GB |
| [`SHA256SUMS`](https://github.com/big-windowmaker/build-iso/releases/download/big-windowmaker_RC4_2026-12-30_k618-r123/SHA256SUMS) | somas de verificação |

> [!TIP]
> As ISOs saem como *pre-release*, e o atalho "latest" do GitHub ignora
> pre-releases. Para ver se há uma versão mais nova, abra a
> [**lista de releases**](https://github.com/big-windowmaker/build-iso/releases).

### Juntar as partes e conferir

O 7-Zip junta as partes; o SHA-256 prova que nada veio corrompido no
download. Não pule a conferência: um arquivo corrompido é a causa mais comum
de "o pendrive não dá boot".

<details open>
<summary><b>Linux</b></summary>

```sh
# Arch/Manjaro/BigLinux: sudo pacman -S 7zip   ·   Debian/Ubuntu: sudo apt install 7zip
grep '\.7z\.' SHA256SUMS | sha256sum -c         # confere as três partes; falha se faltar uma
7z x big-windowmaker_RC4_2026-12-30_k618-r123.iso.7z.001
grep '\.iso$' SHA256SUMS | sha256sum -c          # confere a .iso
```

Cada arquivo deve aparecer como `OK` (ou `SUCESSO`). Se algum falhar, baixe-o
de novo.

</details>

<details>
<summary><b>Windows</b></summary>

1. Instale o [7-Zip](https://www.7-zip.org/).
2. Clique com o botão direito em `...iso.7z.001` > **7-Zip > Extrair aqui**
   (ele junta as três partes sozinho).
3. Confira a ISO no PowerShell, na pasta dos arquivos:

   ```powershell
   Get-FileHash .\big-windowmaker_RC4_2026-12-30_k618-r123.iso -Algorithm SHA256
   ```

4. O resultado precisa ser igual a:

   ```text
   37157CA2FA2A387CFAD1BB44099F1987BE8E8DCD2EFA8577241F39898E097686
   ```

</details>

<details>
<summary><b>macOS</b></summary>

```sh
brew install sevenzip
grep '\.7z\.' SHA256SUMS | shasum -a 256 -c
7zz x big-windowmaker_RC4_2026-12-30_k618-r123.iso.7z.001
shasum -a 256 big-windowmaker_RC4_2026-12-30_k618-r123.iso
```

</details>

SHA-256 da ISO:
`37157ca2fa2a387cfad1bb44099f1987be8e8dcd2efa8577241f39898e097686`

## 💾 Gravar no pendrive

> [!CAUTION]
> Gravar a ISO **apaga tudo** que está no pendrive.

| Ferramenta | Sistema | Como |
|---|---|---|
| [**balenaEtcher**](https://etcher.balena.io/) | Linux, Windows, macOS | *Flash from file* > a `.iso` > o pendrive > *Flash!* |
| [**Rufus**](https://rufus.ie/) | Windows | Escolha a `.iso` e *Iniciar*; quando ele perguntar, escolha **Gravar em modo Imagem DD** |
| [**Ventoy**](https://www.ventoy.net/) | Linux, Windows | Instale o Ventoy no pendrive uma vez e copie a `.iso` para ele (cabem várias ISOs) |
| `dd` | Linux | Veja abaixo |

<details>
<summary><b>Gravar com <code>dd</code> no Linux</b></summary>

Descubra o nome do pendrive **antes** de gravar: rode `lsblk` sem o pendrive,
conecte-o e rode de novo; o dispositivo novo (por exemplo `/dev/sdb`) é ele.
Use o disco inteiro (`/dev/sdb`), não uma partição (`/dev/sdb1`).

```sh
lsblk -o NAME,SIZE,MODEL,TRAN
sudo dd if=big-windowmaker_RC4_2026-12-30_k618-r123.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

> [!WARNING]
> Troque `/dev/sdX` pelo seu pendrive. O `dd` não pede confirmação: com o
> dispositivo errado ele apaga o seu disco.

</details>

## 🚀 Iniciar pelo pendrive

1. Com o pendrive conectado, ligue o computador e abra o **menu de boot**
   (geralmente F12, F11, F10, F8 ou Esc, conforme o fabricante).
2. Escolha o pendrive. Em computadores novos, prefira a entrada **UEFI**.
3. No menu da ISO, deixe **1 - Start Big WindowMaker (recommended)** (ele
   entra sozinho em alguns segundos). Se a tela ficar preta com placa NVIDIA,
   tente **2 - Start without proprietary drivers**; outras opções ficam em
   **3 - More boot options and hardware fixes**.
4. O modo live **entra direto**, sem tela de login, e um assistente faz três
   perguntas: **idioma**, **teclado** e **tema** (claro ou escuro). Clique na
   sua escolha em cada uma; a área de trabalho abre logo depois.

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-grub.png" alt="Menu de boot da ISO: Big WindowMaker Live, com as opções Start Big WindowMaker (recommended), Start without proprietary drivers, More boot options and hardware fixes, Language, Detect EFI bootloaders e Restart computer"> | <img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-assistente-idioma.png" alt="Assistente do modo live na etapa Idioma: busca e a lista de idiomas com bandeiras, Português do Brasil em primeiro"> |
| **1.** Menu de boot da ISO | **2.** Assistente: idioma |
| <img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-assistente-teclado.png" alt="Assistente do modo live na etapa Teclado: botões BR e US e o desenho do teclado"> | <img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-assistente-tema.png" alt="Assistente do modo live na etapa Escolha um estilo de tema: Tema claro e Tema escuro, e a opção Áudio JamesDSP"> |
| **3.** Teclado: **BR** para o ABNT2 | **4.** Tema claro ou escuro |

<p align="center">
  <img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-sessao-live.png" width="80%" alt="Sessão live: Clip à esquerda, Dock com os dockapps à direita e o Dock com Abas embaixo com Instalar o sistema, Big WM FileViewer, Terminal, Navegador, Anotações, Calculadora e Adicionar/remover programas"><br>
  <b>5.</b> A sessão live, pronta para experimentar ou instalar
</p>

No modo live o usuário é **`bigwindowmaker`** e a senha é **`big`** (para o
`sudo`, e na tela de login se você encerrar a sessão). Nada é gravado no
disco até você instalar.

## 🧰 Instalar passo a passo

> [!CAUTION]
> **Faça backup antes.** A opção *Apagar disco* apaga o disco inteiro que você
> escolher. Para instalar ao lado do Windows ou de outro Linux, veja
> [*Instalar ao lado do Windows*](#-problemas-comuns).

A instalação leva de 5 a 15 minutos e **não precisa de internet**. Ligue o
notebook na tomada.

**1. Abra o instalador.** Na sessão live, clique em **Instalar o sistema**,
o primeiro ícone do Dock com Abas, embaixo. Num disco novo, sem partição
EFI, ele pergunta *"Deseja prosseguir com a instalação em modo EFI?"*: clique
em **Continuar**. Um clique basta: clicar de novo no mesmo ícone do Dock com
Abas minimiza a janela que acabou de abrir.

<p align="center">
  <img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-instalar-efi.png" width="70%" alt="Sessão live com a janela Instalar o sistema: Deseja prosseguir com a instalação em modo EFI? A inicialização atual está usando o modo EFI, mas não encontrei uma partição EFI neste computador. Botões Fechar e Continuar">
</p>

**2. Escolha "Instalação".** A tela seguinte tem três opções: *Manutenção*
(conserta um sistema já instalado), **Instalação** e *Mínima* (instala sem
alguns programas). Clique em **Instalar**. A tela *Dicas de instalação* explica
as escolhas automáticas (Btrfs, `/boot` dentro da raiz, swap em zram, sem
partição de swap): clique em **Continuar**.

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-instalacao-inicio.png" alt="Tela Instalação do Big WindowMaker com as opções Manutenção, Instalação e Mínima"> | <img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-calamares-dicas.png" alt="Dicas de instalação: use Btrfs, mantenha /boot dentro da partição raiz e não crie partição de swap"> |
| Escolha **Instalação** | *Dicas de instalação*: **Continuar** |

**3. Siga o instalador (Calamares).** A lista à esquerda mostra onde você
está. Em cada etapa, confira e clique em **Próximo**, embaixo à direita:

| Etapa | O que fazer |
|---|---|
| **Início** | Já vem no idioma escolhido no assistente do live; confira. |
| **Localização** | Região e fuso horário. O mapa já sugere pelo idioma (Brasil: *America / Sao Paulo*). |
| **Teclado** | Para teclado brasileiro, *Portuguese (Brazil)* > *Padrão* (ABNT2). Teste digitando no campo de baixo (ç, acentos). |
| **Partições** | **Apagar disco** usa o disco inteiro (Btrfs e, em UEFI, uma partição EFI). Confira o disco no alto: o nome e o tamanho precisam ser os do disco certo. *Particionamento manual* é para manter outro sistema. *Criptografar sistema* é opcional: a senha não pode ter acentos nem ç. |
| **Usuários** | Seu nome; o instalador sugere o nome de usuário (minúsculas, sem espaço) e o do computador, que você pode trocar; a senha duas vezes. Com *Entrar automaticamente* marcado, o computador liga direto na área de trabalho, sem a senha; marque só onde ninguém mais tem acesso a ele. |
| **Resumo** | A página *Revisão* mostra tudo o que vai acontecer: **até aqui nada foi alterado**. Clicar em **Instalar** começa a gravar no disco. |
| **Instalar** | A barra mostra o andamento. Enquanto isso, dá para jogar o **NeuroDefender**, um arcade retrô no próprio instalador. |
| **Concluir** | *Instalação concluída*: clique em **Reiniciar o sistema** e retire o pendrive quando a tela apagar. |

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-calamares-inicio.png" alt="Calamares na etapa Início: logo do BigLinux e Escolha o idioma: português (Brasil)"><br><b>Início</b>: o idioma</td>
<td width="50%"><img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-calamares-localizacao.png" alt="Calamares na etapa Localização: mapa com o fuso horário, região e zona"><br><b>Localização</b>: fuso horário</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-calamares-teclado.png" alt="Calamares na etapa Teclado: modelo, layout Portuguese (Brazil), variante e o campo para testar"><br><b>Teclado</b>: layout e teste</td>
<td><img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-calamares-particoes.png" alt="Calamares na etapa Partições com Apagar disco selecionado, o disco escolhido no alto, a opção Criptografar sistema e as barras Atual e Depois"><br><b>Partições</b>: Apagar disco ou manual</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-calamares-usuario.png" alt="Calamares na etapa Conta de usuário com nome, usuário, nome do computador e senha preenchidos e a prévia da conta"><br><b>Usuários</b>: conta e senha</td>
<td><img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-calamares-resumo.png" alt="Calamares na etapa Resumo, página Revisão: nada será alterado até você confirmar; localização, teclado e o plano de partições antes de instalar"><br><b>Resumo</b>: confira antes de instalar</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-calamares-neurodefender.png" alt="Calamares instalando, com o jogo NeuroDefender em modo demonstração no lugar dos slides e a barra de progresso em 51%"><br><b>Instalar</b>: o NeuroDefender enquanto copia</td>
<td><img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-calamares-concluida.png" alt="Calamares na etapa Concluir: Instalação concluída, com o botão Reiniciar o sistema"><br><b>Concluir</b>: reinicie no sistema novo</td>
</tr>
</table>

> [!NOTE]
> **Sem internet também funciona.** O instalador avisa que não há conexão,
> mas a internet não é obrigatória. Se o relógio do computador estiver
> atrasado (bateria da placa-mãe fraca, por exemplo), ele é adiantado até a
> data das chaves dos pacotes antes da instalação; a hora se acerta sozinha
> quando o computador conectar à internet. O registro da instalação fica em
> `/var/log/installation.log`.

**4. Primeiro login.** Se você marcou *Entrar automaticamente*, a área de
trabalho abre sozinha depois de reiniciar. Senão, a tela de login (wdm) já mostra
o seu usuário: tecle **Enter**, digite a senha e tecle **Enter** de novo. A
sessão padrão é a **X11**; para trocar, veja abaixo. No primeiro login abre a
janela de **Boas-vindas**, um tour pelo Menu, Dock, Clip e atalhos.

## 👋 Primeiros passos

**Escolha a sessão na tela de login (wdm).** Tecle **F2** até o campo
**Sessão** mostrar a que você quer e entre normalmente: **Big WindowMaker
(X11)** é a padrão, mais completa; **Big WindowMaker (Wayland)** é a
experimental. A escolha fica guardada para o próximo login. A lista tem também
a **Recuperação do sistema**, para quando a área de trabalho não abre
(veja [Problemas comuns](#-problemas-comuns)).

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-login-sessao.png" alt="Tela de login wdm do sistema instalado: Bem-vindo ao ana-standardpc, usuário Ana Souza (anas) e Sessão (F2) em Big WindowMaker (Wayland)"> | <img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-instalado-x11.png" alt="Primeiro login na sessão X11: a janela Boas-vindas do Big WindowMaker com as abas Bem-vindo, Primeiros Passos, Window Maker e Comunidade, sobre o Clip, o Dock com o Relógio e Calendário e o Dock com Abas"> |
| Login (wdm): F2 escolhe a sessão | Primeiro login (X11), com as Boas-vindas |
| <img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/iso-instalado-wayland.png" alt="Primeiro login na sessão Wayland: a janela Boas-vindas ao lado do Clip à esquerda, com os olhos, o navegador, os arquivos, o terminal e dockapps, o Dock à direita com o Relógio e Calendário e o Dock com Abas embaixo"> | <img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/relatar-problema.png" alt="Janela Relatar problema: o texto do relatório com sistema, kernel, sessão, versões dos pacotes e placa de vídeo, e os botões Copiar, Abrir no GitHub e Fechar"> |
| Primeiro login (Wayland), com as Boas-vindas | **Sessão > Relatar problema** |

**O básico do Window Maker**

- **Clique direito na área de trabalho** (ou **F12**) abre o menu principal:
  Aplicativos, Recentes, Aparência (tema claro ou escuro, estilos, ícones,
  papel de parede), Configurações (organização de janelas, dockapps,
  monitores, tela de bloqueio) e Sessão.
- **Dock** (direita) e **Clip** (canto de cima, à esquerda): clique duplo
  abre o programa; arraste o ícone de um aplicativo aberto para lá para
  fixá-lo.
- **Dock com Abas** (embaixo): lançadores e janelas abertas em abas, como no
  OPENSTEP 4.0.
- **WPrefs** (*Configurações*, só no X11) ajusta foco, janelas, menus, teclado
  e mouse.
- O [**guia do usuário**](https://github.com/big-windowmaker/big-wm/blob/main/docs/guia-do-usuario.md)
  explica Dock, Clip, zonas, aparência, bloqueio e atualizações.

**Atalhos principais**

| Ação | Atalho |
|---|---|
| Menu principal | clique direito na área de trabalho / F12 |
| Buscar aplicativos | Alt+Espaço (no Wayland também Super+Espaço) |
| Terminal | Ctrl+Alt+T |
| Arquivos | Super+E |
| Histórico da área de transferência | Super+V |
| Bloquear a tela | Super+L |
| Captura: tela / janela / área | Print / Alt+Print / Shift+Print |
| Alternar janelas | Alt+Tab |
| Fechar a janela | Alt+F4 |
| Leitor de tela (Orca) liga/desliga | Super+Alt+S |
| Ampliar a tela | Ctrl+Alt+roda do mouse |
| Escolher a zona pelo teclado | Super+Z |
| Mosaico automático liga/desliga | Super+Shift+Z |
| Rolagem de janelas | Super+Shift+R |
| Mover a janela para a zona ao lado | Super+Ctrl+setas |

Lista completa no [README do big-wm](https://github.com/big-windowmaker/big-wm#-atalhos-de-teclado).

## 🔄 Atualizar o sistema

O sistema-base (kernel, Firefox, LibreOffice, drivers...) vem dos repositórios
do BigLinux/BigCommunity, e os pacotes do Big WindowMaker (`big-wm-*`,
`windowmaker`, `wlmaker`, `wmake-zones`, dockapps) vêm do repositório assinado
[`[big-wm]`](https://github.com/big-windowmaker/repo), que já vem configurado.
Tudo é atualizado junto, por **Adicionar/remover programas** ou pelo terminal:

```sh
sudo pacman -Syu
```

Se uma atualização do Big WindowMaker trouxer um problema, o README do
repositório explica
[como voltar à versão anterior](https://github.com/big-windowmaker/repo#voltar-atrás-um-pacote-com-problema).

> [!IMPORTANT]
> **Instalou de uma ISO anterior à de 26/11?** Ela não tem o `[big-wm]` e
> segura o `windowmaker` com `IgnorePkg`. Ative o repositório uma vez, com os
> passos do [README do repositório](https://github.com/big-windowmaker/repo#ativar);
> depois disso, o `pacman -Syu` traz as correções.

## 🐞 Relatar um problema

O jeito mais fácil é o menu **Sessão > Relatar problema**: ele monta um
relatório com as versões, a placa de vídeo, os monitores e os erros recentes,
**sem nome de usuário, nome do computador, pastas, IPs ou e-mails**, mostra o
texto inteiro para você conferir e abre o formulário da issue já preenchido no
GitHub. Nada é enviado sem você. Você também pode abrir uma issue direto no
repositório da parte afetada (lista em [Repositórios](#-repositórios); na
dúvida, no [big-wm](https://github.com/big-windowmaker/big-wm/issues)) com o
modelo do computador, a sessão (X11 ou Wayland) e o que aconteceu.

## 🧪 Testar numa máquina virtual

| Programa | Ajustes |
|---|---|
| **virt-manager** / **GNOME Boxes** (QEMU/KVM) | 4 GiB de RAM, 2 CPUs, disco de 40 GB, vídeo *Virtio*, firmware UEFI (OVMF) ou BIOS. É assim que cada ISO é testada antes de sair. |
| **VirtualBox** | Tipo *Linux / Arch Linux (64-bit)*, 4 GiB, 2 CPUs, vídeo **VMSVGA** com 128 MB; *Ativar EFI* é opcional. |

- A ISO já traz `spice-vdagent`, `qemu-guest-agent` e
  `virtualbox-guest-utils` (área de transferência e ajuste de resolução).
- A sessão **Wayland** funciona sem aceleração 3D (desenho por software, mais
  lento). No virt-manager, ligar *3D acceleration* (virgl) a deixa mais fluida.
- Na VM o Secure Boot também precisa estar desligado (no virt-manager, use o
  firmware `OVMF_CODE.4m.fd`, não o `secboot`).

## 🩺 Problemas comuns

<details>
<summary><b>O computador não inicia pelo pendrive</b></summary>

Desligue o **Secure Boot** no firmware. Confira se escolheu o pendrive no menu
de boot (com o prefixo UEFI, se houver). Se gravou com o Rufus, grave de novo
em **modo Imagem DD**. Confira o SHA-256 da ISO: um download corrompido dá
exatamente esse sintoma.
</details>

<details>
<summary><b>Tela preta depois do menu de boot</b></summary>

Tente **2 - Start without proprietary drivers** ou as opções de **3 - More
boot options and hardware fixes**. Com placas NVIDIA, prefira a sessão X11.
</details>

<details>
<summary><b>A área de trabalho não abre depois do login</b></summary>

Na tela de login, aperte **F2** até aparecer **Recuperação do sistema** (ou
escolha essa opção na lista **Sessão**) e entre com a sua senha. A recuperação
mostra o que está errado, na ordem em que convém consertar, e abre a página de
cada conserto: a tela, a área de trabalho, voltar a um ponto de restauração ou
pedir ajuda. **Voltar ao login** sai dela, e o login volta a oferecer a sessão
que você usava.

<img src="https://raw.githubusercontent.com/big-windowmaker/.github/main/profile/images/recuperacao-do-sistema.png" width="100%" alt="Recuperação do sistema: a verificação de disco, internet, atualização e placa de vídeo, os quatro problemas mais comuns e as ferramentas">
</details>

<details>
<summary><b>O 7-Zip diz que o arquivo está incompleto</b></summary>

Faltou uma das três partes, ou uma delas veio com tamanho errado. As três
precisam estar na mesma pasta, com os nomes originais. Rode a verificação do
`SHA256SUMS` e baixe de novo a que falhar.
</details>

<details>
<summary><b>A sessão Wayland não abre ou fica lenta</b></summary>

O Wayland ainda é experimental na RC 4. Volte para **Big WindowMaker (X11)** na
lista **Sessão (F2)** da tela de login. Em máquina virtual, ligue a aceleração
3D ou use o X11. Limites conhecidos do wlmaker 0.8: sem métodos de entrada
(IME), compartilhamento de tela só com GPU e o Orca sem os comandos da tecla
Orca.
</details>

<details>
<summary><b>Qual a senha do modo live?</b></summary>

Usuário `bigwindowmaker`, senha `big`. O live entra sem pedir; a senha serve
para o `sudo` e para entrar de novo se você encerrar a sessão.
</details>

<details>
<summary><b>Instalar ao lado do Windows</b></summary>

Faça backup antes. Reduza a partição do Windows pelo *Gerenciamento de
disco* do próprio Windows. No instalador, em **Partições**, escolha
**Particionamento manual**: crie a raiz (`/`) do Big WindowMaker no espaço
livre (Btrfs) e use a partição EFI que já existe, montada em `/boot/efi`,
**sem formatar**. O menu do GRUB passa a oferecer os dois sistemas.

Isso vale para o Windows instalado em **UEFI** (o normal desde 2012). Se o
Windows está em **BIOS/Legacy** (disco MBR, sem partição EFI), inicie o
pendrive também pela entrada **sem** UEFI no menu de boot; em
**Particionamento manual**, crie só a raiz (`/`) no espaço livre, e o GRUB é
gravado no início do disco. Não misture os dois modos: um sistema em UEFI e
outro em BIOS não aparecem no mesmo menu.
</details>

<details>
<summary><b>Firewall</b></summary>

O firewall (`ufw`) vem **ligado** no sistema instalado e só aceita conexões
de fora para o compartilhamento de arquivos (Samba), a descoberta de
impressoras e compartilhamentos (mDNS) e o SSH, que só responde se você ligar
o `sshd`. Para liberar outro programa, ou desligar o firewall:

```sh
sudo ufw allow 8080/tcp   # exemplo: libera uma porta
sudo ufw status           # mostra as regras
sudo ufw disable          # desliga (sudo ufw enable liga de novo)
```

Instalado de uma ISO anterior a 24/11? Lá o firewall vem desligado e
`sudo ufw enable` falha com `UnicodeEncodeError` (um acento no comentário do
`/etc/ufw/ufw.conf`). Apague o comentário e ligue:

```sh
sudo sed -i '/^# Big WindowMaker/,/^ENABLED/{/^#/d}' /etc/ufw/ufw.conf
sudo ufw allow SSH        # se acessar este computador por SSH
sudo ufw enable
```

</details>

<details>
<summary><b>Computador com Intel antiga (G45, GM45, Q45) travando</b></summary>

A ISO já usa o driver `intel` nessas placas, sem *page flip*, porque o driver
padrão travava a GPU ("GPU HANG" no `journalctl -k`). Se ainda travar na
sessão Wayland, acrescente `WLR_RENDERER=pixman` ao `/etc/environment` e
reinicie.
</details>

## 🆕 Novidades da RC 4

Desde a RC 3 (25/12), com o big-wm 1.6.1. Quem já instalou recebe tudo pelo
`sudo pacman -Syu`; saia e entre de novo na sessão depois de atualizar.

A ISO da RC 4 foi refeita. Em relação à primeira, de 29/12 (`r121`):

- **Entrar automaticamente** funciona: com a opção marcada no instalador, o
  computador abre direto na última sessão usada, X11 ou Wayland. A senha não
  fica guardada, e o chaveiro pede a dele no primeiro uso.
- **Idioma:** os tipos de arquivo e os pedidos de senha aparecem no idioma
  escolhido na instalação, também em português do Brasil e em chinês.
- **Clip no Wayland:** as janelas não cobrem mais os ícones que passaram da
  primeira coluna.
- **Primeira inicialização:** um computador lento não fica mais com o pacman
  travado.

O que mudou desde a RC 3:

- **Telas de 1024×768:** nenhuma janela abre atrás do Dock, do Clip ou do Dock
  com Abas, e os botões ficam à vista já na primeira abertura, também com o
  teclado virtual na tela, na sessão live e no instalador.
- **Instalador:** *Apagar disco* volta a usar **Btrfs**, com pontos de
  restauração; a RC 2 e a RC 3 instalavam em ext4 sem avisar. Para saber o seu,
  rode `findmnt -no FSTYPE /`: em ext4 o sistema funciona e continua recebendo
  atualizações, e só uma instalação nova muda para Btrfs. O instalador também
  para se uma partição escolhida não montar.
- **Big WM FileViewer** (novo na ISO), no lugar do Thunar: prateleira, caminho
  de ícones, colunas e pré-visualização, com a árvore de pastas e a barra de
  status ligadas. Os plugins e as ações personalizadas do Thunar continuam
  valendo.
- **Central de DockApps** (nova na ISO): procura, testa, instala e põe no Dock
  ou no Clip 190 dockapps, também um arquivo baixado da internet e várias
  cópias do mesmo.
- **Atalhos no menu:** o menu raiz mostra, nas duas sessões, a tecla de cada
  item, escrita como no teclado (Super+E, Ctrl+Alt+T). No X11, o menu aberto
  pelo F12 não fecha mais ao clicar num item com submenu.
- **Lupa:** *Configurações > Lupa* abre o `wmagnify` no X11 e no Wayland, onde
  ele amplia a tela inteira.
- **Dock e Clip do X11** na mesma ordem do Wayland. Numa conta que já existia,
  só muda o que ainda estava como veio.
- **Diálogos:** um diálogo que bloqueia o programa abre centralizado na janela
  dele e vem para a frente quando ela é clicada.
- **Vários monitores:** no Wayland, cada Dock com Abas mostra as janelas do seu
  monitor, e um monitor religado volta com o modo que ele anuncia.
- **Teclado virtual:** programas X11 na sessão Wayland recebem a letra tocada;
  alguns recebiam números no lugar.
- **Live no Wayland:** a tela não bloqueia mais sozinha.
- **Gerenciador de impressão:** abre as Configurações da impressão quando a
  página do CUPS está desligada, em vez de uma página de erro.

## 🆕 Novidades da RC 3

Desde a RC 2 (20/12), com o big-wm 1.4.2. Quem já instalou recebe tudo pelo `sudo pacman -Syu`.

- **Recuperação do sistema** (refeita para o Big WindowMaker): a sessão da tela
  de login agora conhece o Window Maker e o wlmaker. Devolve ao padrão a tela, o
  Dock, o menu e as preferências de cada um, guarda o que troca para você poder
  desfazer e segue o visual do sistema. Antes, várias ferramentas respondiam
  "não instalado", porque só as do KDE, do GNOME e do BigDesktop eram procuradas.
- **Instalação assistida:** se faltar um programa de que a recuperação precisa,
  ela diz qual é e pergunta antes de instalar, sem atualização parcial.
- **Pontos de restauração e Liberar espaço** com a mesma aparência, e os pontos
  continuam compatíveis com o Timeshift e o Pamac.
- **Tela de login** (wdm 1.28-19): depois de usar a recuperação, o login volta a
  oferecer a sua sessão de sempre, e a lembrança dela não depende mais do
  relógio do computador.
- **`labwc` corrigido** (0.20.3-2.1): janelas de programas do X11 que às vezes
  não apareciam na recuperação voltaram a aparecer.
- **Gerenciador de arquivos** (Thunar 4.21.9+r21): já dá para arrastar arquivos
  para programas isolados, como os Flatpaks, e os nomes e submenus das ações
  personalizadas foram corrigidos.
- **Notificações:** os balões respondem ao clique mesmo com o disco ocupado.
- **Tela de bloqueio (X11):** acordar o monitor mostra direto a tela de
  bloqueio, sem piscar com um aviso em inglês.
- **Sessão Wayland** (wlmaker `1:0.8.r96.g5576886-30`): o relógio não aparece
  mais fora do lugar logo depois do login, um dockapp que se desenha cedo
  demais não derruba mais a sessão, e janelas de programas do X11 que às vezes
  não apareciam aparecem sempre.
- **Terminal:** o AshyTerm não diz mais, na primeira abertura, que a
  configuração estava corrompida.

## 🆕 Novidades da RC 2

Desde a RC 1 (13/12), com o big-wm 1.4.0 e o wlmaker `1:0.8.r96.g5576886-29`.
Quem já instalou recebe os pacotes novos pelo `sudo pacman -Syu`; a mudança na
lista de pacotes da ISO vale só para instalações novas.

- **Narrador** (novo): Alt+V lê em voz alta o texto selecionado, nas duas
  sessões, com o BigLinux TTS; Alt+V de novo para a leitura. Também em
  **Configurações**. Quem já usava o Alt+V para outra coisa continua com o
  atalho dele.
- **Dock e Clip arrastáveis no Wayland**: segure e arraste o Dock ou o Clip,
  com tudo o que está acoplado, para qualquer monitor. Como no Window Maker, o
  Clip fica onde for solto e o Dock vai para o lado mais próximo. Soltar um em
  cima do outro troca os dois de lugar, e os dois lugares ficam guardados
  juntos; a gaveta do Dock abre para o lado oposto ao da borda em que ele está.
- **Teclado Sun Type 6 USB**: Help, Stop, Again, Props, Undo, Front, Copy,
  Open, Paste, Find e Cut fazem a ação do aplicativo em foco, e a lua bloqueia
  a tela em vez de desligar o computador (pacote opcional `big-wm-sun-type6`,
  que a sessão oferece quando o teclado é conectado). As teclas de volume e
  brilho de qualquer teclado mostram o valor na tela.
- **Sessão protegida de testes**: um compositor de teste ou aninhado do mesmo
  usuário (wlmaker sem monitor, Xephyr) não toma nem encerra mais o Dock, a
  bandeja, as notificações e o bloqueio da sessão em uso.
- **ISO**: o `zensu`, que saiu dos repositórios, não faz mais parte da lista
  de pacotes.

## 🆕 Novidades da RC 1

Desde a Beta 3 (07/12), com o big-wm 1.3.1. Quem já instalou recebe tudo pelo
`sudo pacman -Syu`; o Relógio e Calendário toma o lugar do relógio antigo
(`wmclock`) no Dock no próximo login, e `/usr/lib/big-wm/big-wm-dock-clock --undo`
devolve o `wmclock` no login seguinte.

- **Relógio e Calendário** (novo): no Dock das duas sessões, a hora, a data e
  o próximo compromisso. Parar o ponteiro em cima abre a agenda do dia; o
  calendário tem as vistas Dia, Semana, Mês, Ano e Agenda e junta calendários
  locais, assinaturas ICS/WebCal e contas CalDAV.
- **Rolagem contínua no Wayland** (Super+Shift+R, wmake-zones 0.6.1): as
  janelas em colunas numa faixa que rola, visão geral das áreas de trabalho,
  áreas que aparecem conforme o uso, gestos de três e quatro dedos no
  touchpad e, com vários monitores, uma faixa por monitor ou uma só passando
  por todos. No X11, a Rolagem continua mostrando só colunas inteiras.
- **Menu Recentes** no menu raiz: aplicativos abertos por último, os mais
  usados, arquivos e pastas (também em montagens de rede).
- **Área de transferência** (Super+V): guarda também imagens, arquivos e
  HTML, edita um item e tem o **Modo privado**, que para de gravar as cópias.
- **Tela de bloqueio:** no X11, avisa quando a conta foi bloqueada por senhas
  erradas e mostra o nome do teclado traduzido; no Wayland, bloquear fecha o
  menu que estava aberto e o foco fica na tela de bloqueio.
- **Window Maker 28:** o papel de parede não fica preto no primeiro login nem
  ao reiniciar o Window Maker; o balão de um dockapp some quando o menu dele
  abre; o histórico da área de transferência volta ao Dock depois de
  reiniciar; o balão dos ícones mostra o nome inteiro.
- **Sessão Wayland mais estável** (wlmaker -25): ela não cai mais ao abrir um
  menu gerado depois de trocar o tema; os cliques não se perdem ao voltar de
  outra área de trabalho; os dockapps do X11 mantêm a forma.
- **Correções menores:** o editor do controle na tela tem a barra arrastável
  e deixa LT, RT, Select e Start à vista (big-keyboard 0.3.1); importar ou
  restaurar as configurações do wmake-zones respeita um arquivo que é link
  (dotfiles); o AshyTerm e outros programas com ajustes próprios de janela
  mostram o próprio ícone, não o cubo genérico; o sininho não mostra a dica
  com a central de notificações aberta.

<details>
<summary><b>Novidades da Beta 3 (07/12)</b></summary>

Desde a Beta 2 (02/12), com a revisão completa da sessão (big-wm 1.2.0). Quem
já instalou recebe tudo pelo `sudo pacman -Syu`, que também troca o filtro de
ruído antigo do microfone pelo `bigsound`.

- **Tela de bloqueio mais robusta:** no X11, a tela continua bloqueada se o
  serviço de inatividade ou o do bloqueio (xss-lock) cair ou for reiniciado;
  controles virtuais (Sunshine, Steam Input) não mexem mais no bloqueio nem
  impedem a inatividade; em *Configurações > Tela de bloqueio*, o tema do
  teclado na tela ganhou a opção **Automático**, o padrão, que segue o modo
  claro ou escuro.
- **Notificações e área de transferência:** uma imagem ou arquivo estranho
  numa notificação não trava mais o servidor; o *Não perturbe* não apaga o que
  você editou no `notifications.conf`; o histórico do Super+V não some num erro
  passageiro nem ao mudar a opção *Manter o histórico depois de reiniciar o
  computador*.
- **Menus e Dock:** programas cujo atalho tem espaço no nome (como os jogos
  do Steam) abrem pelo menu e pelo Dock; as migrações de menu funcionam
  também num menu salvo pelo WPrefs; *Restaurar volume e música no Dock* usa a
  ordem padrão de cada sessão.
- **Convive melhor com outros desktops:** o picom do Plasma e do GNOME não é
  mais alterado; a tela de login de reserva só troca o wdm ou o lightdm.
- **AirPlay:** *Configurar rede...* abre as portas só para a rede local em que
  o computador está, não mais para a internet inteira, e *Fechar as portas* as
  fecha de novo. Numa rede em que você não confia (Wi-Fi público), feche as
  portas. Quem as abriu numa versão anterior clica uma vez em *Configurar
  rede...* ou *Fechar as portas*: a janela do AirPlay avisa.
- **Forçar o fechamento** encerra o aplicativo Flatpak travado (não o proxy do
  D-Bus dele), pede para fechar a janela de um programa da sessão e não recusa
  mais um programa só por ele ter aberto um arquivo com nome da sessão.
- **Relatar problema** sem IPs nem números de série dos monitores.
- **Boas-vindas:** desmarcar *Mostrar ao iniciar o sistema* vale de verdade.
- **Bandeja do microfone** sem o aviso falso com o bigsound.

</details>

<details>
<summary><b>Novidades da Beta 2 (02/12)</b></summary>

Desde a Beta 1 (27/11). Quem já instalou recebe tudo pelo `sudo pacman -Syu`,
menos as mudanças do instalador e da lista de programas da ISO.

- **Inatividade** (*Configurações > Monitores*, aba *Inatividade*, big-wm
  1.1.0): quando desligar o monitor (só no X11), bloquear a tela e suspender
  o computador, cada um com o seu tempo, ou nunca. A tela escurece aos poucos
  antes, e mexer o mouse, digitar ou usar o controle traz o brilho de volta.
  Vídeos e jogos que pedem a tela ligada não são interrompidos. Vale nas duas
  sessões.
- **Sessão Wayland mais estável:** ela não cai mais para a tela de login ao
  abrir o diálogo *Nova partição* do GParted, nem ao reconectar um monitor com
  a tela bloqueada; um jogo aberto pelo Steam Big Picture aparece na frente,
  não atrás dele.
- **Log da sessão que caiu:** se a sessão Wayland cair, o log dela fica em
  `~/.cache/big-wm-crash` (os 5 últimos), para anexar ao relato.
- **Menu do Wayland com acentos certos** (big-wm 1.0.1): depois de editar o
  menu no WPrefs, a sessão Wayland mostrava "SessÃ£o" e "ConfiguraÃ§Ãµes".
- **Dock com Abas 0.3.3:** um programa aberto sem atalho (`.desktop`) aparece
  com o ícone dele, não com o ícone genérico.
- **Live e instalador:** o idioma escolhido no assistente do live continua
  depois de sair e entrar de novo (ou trocar para a sessão Wayland); o
  instalador vem nesse idioma (não no do país) e com os tamanhos das partições
  legíveis; menu do GRUB da ISO sem número pulado.
- **Relatar problema** lista os travamentos pelo nome do programa.
- **Programas:** Filelight (uso do disco); miniaturas de documentos do
  LibreOffice, EPUB e fotos RAW no Thunar.

</details>

<details>
<summary><b>Novidades da Beta 1 (27/11)</b></summary>

- **Drivers proprietários na instalação:** o instalador passa a instalar os
  drivers da placa de vídeo (NVIDIA), de Wi-Fi (Broadcom) e de máquina virtual
  com o `big-driver-manager-cli`, do repositório offline da ISO. Antes, esse
  passo falhava em silêncio e o sistema instalado ficava só com os drivers
  livres.
- **Relatar problema** voltou a abrir (o menu não mostrava nada).
- **Espelhos só por HTTPS**, também nos que o instalador e o pamac escolhem.
- **Leitor de tela:** **Super+Alt+S** liga e desliga o Orca nas duas sessões
  (também em *Configurações*). Ele lê os aplicativos (GTK, Qt, Firefox,
  terminal); no Wayland, os comandos da tecla Orca ainda não funcionam.
- **Teclado na tela em inglês e português** (big-keyboard 0.3.0), e as
  boas-vindas usam o mesmo teclado nas duas sessões.
- **Abertura da sessão mais robusta:** cada etapa tem limite de tempo, então
  um programa travado no login não segura mais a área de trabalho; um
  programa que falta no início automático do Wayland não derruba a sessão.
- **Thunar** com duas correções de travamento do upstream (diálogo de
  propriedades).
- **Repositório `[big-wm]`:** assinatura feita num ambiente protegido e
  [como voltar atrás](https://github.com/big-windowmaker/repo#voltar-atrás-um-pacote-com-problema)
  com um pacote que deu problema.
- **Testes:** cada build da ISO abre as sessões X11 e Wayland pelos lançadores
  de verdade, instala pelo Calamares em BIOS e UEFI e atualiza o sistema
  instalado pelo `[big-wm]`.

</details>

<details>
<summary><b>Histórico das Alphas (06/11 a 26/11)</b></summary>

- **26/11:** repositório assinado `[big-wm]` configurado no sistema
  instalado; *Sessão > Relatar problema*; travamentos registrados
  (`coredumpctl`); tela de bloqueio do X11 sem piscar; guia do usuário; versão
  semântica (`1:1.0.0`).
- **24/11:** tela de bloqueio com a cara do wdm nas duas sessões; Dock e Clip
  organizados e Clip em grade no Wayland; microfone da bandeja e captura de
  tela reescritos em C (mais leves); chaveiro do GNOME; firewall ligado (Samba,
  mDNS e SSH); sem dnsmasq; espelhos em HTTPS; Intel G45/Q45 sem *page flip*.
- **21/11:** área de transferência nova (Super+V) com histórico e favoritos;
  central de notificações; Sair, Reiniciar e Desligar com confirmação no
  Wayland; jogos em tela cheia sem tela preta; Dock com Abas 0.3.2.
- **17/11:** mais leve em computadores antigos; *Configurações > Efeitos
  visuais*; relógio certo (NTP); modo live direto na sessão; resolução do GRUB
  ajustada ao monitor.
- **15/11:** teclado virtual com controle na tela e o celular como controle;
  boas-vindas e lupa; Steam e jogos no monitor certo no Wayland.
- **14/11:** tela de login wdm; instalação sem internet mesmo com o relógio
  atrasado; o NeuroDefender no instalador; Window Maker 26; Thunar 4.21.
- **06/11 e 12/11:** primeiras ISOs de teste.

</details>

## 🔧 Informações técnicas

| | |
|---|---|
| **Base** | [BigCommunity](https://communitybig.org) (edição `bigcommunity/wmaker`), sobre o BigLinux e o Manjaro; pacotes do ramo *testing* da BigCommunity/BigLinux. Kernel 6.18 LTS. |
| **Sessão X11** | [Window Maker](https://www.windowmaker.org/) 0.96.0 (git `558e67f` + 48 patches), compositor `picom` opcional (*Configurações > Efeitos visuais*). |
| **Sessão Wayland** | [wlmaker](https://github.com/phkaeser/wlmaker) 0.8 (git `5576886` + 248 patches; os que servem a todos são enviados ao autor) e XWayland para programas X11. |
| **Login e bloqueio** | wdm (Window Maker Display Manager); bloqueio pelo `xsecurelock` no X11 e `gtklock` no Wayland, com a mesma aparência. |
| **Componentes próprios** | big-wm 1.6.1 (sessões, temas, menus, integração), Big WM FileViewer 0.4.2, Central de DockApps 0.2.1, wmake-zones 0.6.2, Relógio e Calendário 0.3.2, Dock com Abas 0.4.5, big-recovery (do BigLinux, adaptado), big-keyboard 0.3.2, big-wm-display-resolution, Big Trust Alt 0.2.1, cerca de 30 dockapps. |
| **Drivers** | `big-driver-manager-cli` (do BigLinux): na live e na instalação, conforme a opção do boot (`driver=nonfree` na entrada recomendada, `driver=free` na 2). |
| **Disco** | Btrfs com subvolumes `@` e `@home` (pontos de restauração), `/boot` dentro da raiz, memória virtual em zram e arquivo de swap (sem partição de swap). |
| **Segurança** | Firewall `ufw` ligado; repositório `[big-wm]` assinado com a chave `2F36 D64F 633B BA80 052F 4893 4AF5 FC29 61C2 E4AF` (pacote `big-wm-keyring`); `SigLevel = Required`. |
| **Memória** (ISO de 26/11, 5 min depois do login, VM de 4 GiB) | Sessão X11: ~295 MiB (PSS); Wayland: ~340 MiB; sistema todo: ~950 MiB em uso. |
| **Testes de cada ISO** | Boot em QEMU (BIOS e UEFI) até a sessão live; instalação pelo Calamares com o openQA (BIOS e UEFI); login no sistema instalado; atualização pelo `[big-wm]` com a assinatura conferida. |

Documentação técnica:
[arquitetura (ADR-0001)](https://github.com/big-windowmaker/.github/blob/main/docs/adr/0001-arquitetura.md) ·
[plano e estado do projeto](https://github.com/big-windowmaker/.github/blob/main/docs/PLANEJAMENTO-ESTRATEGICO.md) ·
[como a ISO é gerada e testada](https://github.com/big-windowmaker/build-iso#readme) ·
[documentação do big-wm](https://github.com/big-windowmaker/big-wm/blob/main/docs/README.md).

## 📦 Repositórios

| Repositório | Função | Estado |
|---|---|---|
| [big-wm](https://github.com/big-windowmaker/big-wm) | Sessões, configuração padrão, temas e integração do desktop | [![CI](https://github.com/big-windowmaker/big-wm/actions/workflows/ci.yml/badge.svg)](https://github.com/big-windowmaker/big-wm/actions/workflows/ci.yml) |
| [packages](https://github.com/big-windowmaker/packages) | PKGBUILDs: Window Maker, wlmaker, wmake-zones, dockapps | [![build](https://github.com/big-windowmaker/packages/actions/workflows/build.yml/badge.svg)](https://github.com/big-windowmaker/packages/actions/workflows/build.yml) |
| [big-wm-display-resolution](https://github.com/big-windowmaker/big-wm-display-resolution) | Monitores: resolução, disposição, perfis e reversão segura (X11 e Wayland) | [![CI](https://github.com/big-windowmaker/big-wm-display-resolution/actions/workflows/ci.yml/badge.svg)](https://github.com/big-windowmaker/big-wm-display-resolution/actions/workflows/ci.yml) |
| [big-keyboard](https://github.com/big-windowmaker/big-keyboard) | Teclado virtual, digitação pelo controle e controle na tela (X11 e Wayland) | [![CI](https://github.com/big-windowmaker/big-keyboard/actions/workflows/ci.yml/badge.svg)](https://github.com/big-windowmaker/big-keyboard/actions/workflows/ci.yml) |
| [big-trust-alt](https://github.com/big-windowmaker/big-trust-alt) | Abrir programas do Windows com segurança: análise do arquivo e alternativas para Linux | |
| [tabbed-dock](https://github.com/big-windowmaker/tabbed-dock) | Dock horizontal com abas e o controlador no Dock (X11 e Wayland) | [![CI](https://github.com/big-windowmaker/tabbed-dock/actions/workflows/ci.yml/badge.svg)](https://github.com/big-windowmaker/tabbed-dock/actions/workflows/ci.yml) |
| [big-wm-clock-calendar](https://github.com/big-windowmaker/big-wm-clock-calendar) | Relógio e Calendário: dockapp com hora, data e próximo compromisso, e agenda com calendários locais, ICS e CalDAV | [![CI](https://github.com/big-windowmaker/big-wm-clock-calendar/actions/workflows/ci.yml/badge.svg)](https://github.com/big-windowmaker/big-wm-clock-calendar/actions/workflows/ci.yml) |
| [big-wm-fileviewer](https://github.com/big-windowmaker/big-wm-fileviewer) | Gerenciador de arquivos no estilo do FileViewer do NeXTSTEP (X11 e Wayland) | [![CI](https://github.com/big-windowmaker/big-wm-fileviewer/actions/workflows/ci.yml/badge.svg)](https://github.com/big-windowmaker/big-wm-fileviewer/actions/workflows/ci.yml) |
| [big-wm-dockapp-center](https://github.com/big-windowmaker/big-wm-dockapp-center) | Central de DockApps: procurar, instalar, configurar e pôr dockapps no Dock (X11 e Wayland) | [![CI](https://github.com/big-windowmaker/big-wm-dockapp-center/actions/workflows/ci.yml/badge.svg)](https://github.com/big-windowmaker/big-wm-dockapp-center/actions/workflows/ci.yml) |
| [wmake-zones](https://github.com/big-windowmaker/wmake-zones) | Zonas de encaixe, mosaico e Rolagem de janelas (X11 e Wayland) | [![CI](https://github.com/big-windowmaker/wmake-zones/actions/workflows/ci.yml/badge.svg)](https://github.com/big-windowmaker/wmake-zones/actions/workflows/ci.yml) |
| [big-recovery](https://github.com/big-windowmaker/big-recovery) | Fork do [big-recovery](https://github.com/biglinux/big-recovery) do BigLinux: recuperação do sistema, pontos de restauração e liberação de espaço | [![CI](https://github.com/big-windowmaker/big-recovery/actions/workflows/ci.yml/badge.svg)](https://github.com/big-windowmaker/big-recovery/actions/workflows/ci.yml) |
| [repo](https://github.com/big-windowmaker/repo) | Repositório pacman assinado `[big-wm]` | [![publicar](https://github.com/big-windowmaker/repo/actions/workflows/publicar.yml/badge.svg)](https://github.com/big-windowmaker/repo/actions/workflows/publicar.yml) |
| [build-iso](https://github.com/big-windowmaker/build-iso) | Geração da ISO, boot em VMs e teste de instalação (BIOS e UEFI) | [![Build ISO](https://github.com/big-windowmaker/build-iso/actions/workflows/build-iso.yml/badge.svg)](https://github.com/big-windowmaker/build-iso/actions/workflows/build-iso.yml) |
| [iso-profiles](https://github.com/big-windowmaker/iso-profiles) | Perfil da edição `bigcommunity/wmaker` | |
| [biglinux-livecd](https://github.com/big-windowmaker/biglinux-livecd) | Sessão live e integração com o instalador | |
| [wmaker](https://github.com/big-windowmaker/wmaker) | Fork do [Window Maker](https://www.windowmaker.org/) para correções enviadas ao upstream | |
| [wlmaker](https://github.com/big-windowmaker/wlmaker) | Fork do [wlmaker](https://github.com/phkaeser/wlmaker) para correções enviadas ao upstream | |
| [keyboard-sun-microsystem-model-type-6](https://github.com/big-windowmaker/keyboard-sun-microsystem-model-type-6) | Teclado Sun Type 6 USB: a lua bloqueia a tela em vez de desligar, Copy, Paste, Undo e as outras teclas especiais (X11 e Wayland) | [![CI](https://github.com/big-windowmaker/keyboard-sun-microsystem-model-type-6/actions/workflows/ci.yml/badge.svg)](https://github.com/big-windowmaker/keyboard-sun-microsystem-model-type-6/actions/workflows/ci.yml) |
| [.github](https://github.com/big-windowmaker/.github) | Este perfil, decisões de arquitetura e planejamento | |

## 🤝 Contribuir

- **Testar a RC 4** é a contribuição que mais ajuda agora: instale, use por
  alguns dias e relate o que encontrar (*Sessão > Relatar problema*).
- **Código:** leia o [guia de contribuição](https://github.com/big-windowmaker/.github/blob/main/CONTRIBUTING.md).
  Correções no Window Maker e no wlmaker também seguem para os projetos originais.
- **Segurança:** não abra issue pública; veja a
  [política de segurança](https://github.com/big-windowmaker/.github/blob/main/SECURITY.md)
  (relato privado pelo GitHub).

## Créditos e licença

**Mantenedores do Big WindowMaker**

- **Rafael Ruscher** — <rruscher@gmail.com>
- **Barnabé Di Kartola** — <barnabedikartola@gmail.com>

**Agradecimentos especiais**

- **Alfredo Kojima** — pelo desenvolvimento original do
  [Window Maker](https://www.windowmaker.org/) e pelo legado que inspirou
  este projeto.
- **Philipp Kaeser** — pelo [wlmaker](https://github.com/phkaeser/wlmaker) e
  pelo trabalho de levar a inspiração do Window Maker ao Wayland.
- **Bruno Gonçalves** — pelo [BigLinux](https://www.biglinux.com.br/) e por
  suas contribuições ao ecossistema Linux.
- **Tales A. Mendonça** — pelas contribuições ao desenvolvimento e
  fortalecimento da [BigCommunity](https://communitybig.org).

O Window Maker, o wlmaker e os demais projetos continuam com os seus
autores e mantenedores; o Big WindowMaker integra, empacota e corrige.

Software livre: cada repositório traz a sua licença (big-wm, wmake-zones,
tabbed-dock, big-wm-display-resolution, big-wm-fileviewer, big-wm-dockapp-center e
este perfil (.github): GPL-2.0-or-later; build-iso e biglinux-livecd: GPL-3.0;
PKGBUILDs do packages: 0BSD).

## In English

**Big WindowMaker** turns Window Maker into a complete desktop on
[BigLinux](https://www.biglinux.com.br) / [BigCommunity](https://communitybig.org),
with two sessions that share one look: **X11** with Window Maker (default,
stable) and **Wayland** with [wlmaker](https://github.com/phkaeser/wlmaker)
(experimental). It brings a Dock with classic dockapps, a tabbed dock,
snap zones and tiling, light and dark themes across GTK, libadwaita and Qt,
clipboard history, the Orca screen reader (Super+Alt+S), an on-screen
keyboard and gamepad in English and Portuguese, and a monitor manager, all in
the NeXTSTEP style. **RC 4** is the release candidate for the final release: download
it from the [build-iso releases](https://github.com/big-windowmaker/build-iso/releases)
(three `.7z` parts plus `SHA256SUMS`, see [Baixar a ISO](#-baixar-a-iso)),
try it live or in a virtual machine, and install it with the Calamares
installer (UEFI or BIOS, Secure Boot off). Installed systems get updates
through the signed [`[big-wm]`](https://github.com/big-windowmaker/repo)
pacman repository; report problems from the *Session* menu (*Relatar problema*).
Maintainers: Rafael Ruscher and Barnabé Di Kartola. Special thanks to Alfredo
Kojima (Window Maker), Philipp Kaeser (wlmaker), Bruno Gonçalves (BigLinux)
and Tales A. Mendonça (BigCommunity).
