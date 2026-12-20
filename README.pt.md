<p align="center"><a href="README.md">English</a> · <b>Português</b> · <a href="README.ru.md">Русский</a></p>

<h1 align="center">CS2 Clips</h1>

<p align="center">
  <b>Transforme suas demos do CS2 em clipes das suas kills, vistas dos dois lados.</b><br>
  Grátis para Windows. Escolha a partida, escolha os momentos, e os clipes saem prontos para compartilhar.
</p>

<p align="center">
  <a href="https://github.com/CS2Clips/cs2clips/releases/latest/download/CS2Clips.exe"><b>⬇ Baixar o CS2Clips.exe</b></a>
  &nbsp;·&nbsp; <a href="https://github.com/CS2Clips/cs2clips/releases">Versões</a>
  &nbsp;·&nbsp; <a href="https://github.com/CS2Clips/cs2clips/issues/new/choose">Relatar um problema ou sugerir algo</a>
</p>

## O que é?

O Counter-Strike 2 guarda suas partidas em **demos**: arquivos que reproduzem a partida inteira. O CS2 Clips lê
uma demo, encontra as kills, os clutches e as granadas, e grava em **vídeo** os momentos que você escolher.
Não precisa editar nada, nem estar gravando enquanto joga.

E como a demo guarda a visão de todo mundo, a mesma kill pode ser mostrada **pelos seus olhos, pelos olhos da
vítima e por uma câmera fixa no mapa**.

![Uma kill em três visões, e as três formas de juntar as visões](docs/pt/views.jpg)

## Como funciona, em três passos

### 1. Escolha a partida

Baixe uma partida no CS2 (**Assistir → Suas partidas**) e ela aparece aqui sozinha, com o placar e as suas estatísticas.

![A tela de partidas](docs/pt/matches.jpg)

### 2. Escolha os momentos

Cada kill, multikill, clutch e granada está na lista. Clique nos que você quer, ou deixe o botão **★ Destaques** escolher os melhores. À direita, escolha as visões e como elas se juntam.

![Os momentos de uma partida, com quatro destaques escolhidos](docs/pt/moments.jpg)

### 3. Receba os clipes

Clique em **Criar clipes**. O CS2 abre, reproduz a demo e grava cada momento sozinho. Depois os vídeos abrem no próprio app, e o que junta todos os momentos tem capítulos.

![Os clipes prontos no player do app](docs/pt/clips.jpg)

<sub>As partidas e os jogadores destas imagens são inventados, e o jogo gravado aparece como desenho.</sub>

## Tudo o que ele faz

Os clipes são gravados no próprio CS2, então ficam iguais ao jogo, na sua resolução e a 60 fps:

- **Sua visão**: o momento pelos olhos de quem fez a jogada.
- **Visão da vítima**: o mesmo momento do outro lado.
- **Câmera do mapa**: um ponto fixo, como uma câmera de segurança, que enxerga a ação. Ele é escolhido pelas
  linhas de visão das suas demos naquele mapa e evita smokes. O visual de câmera de segurança é opcional.
- **Momentos próximos viram uma tomada só**: kills no mesmo round, com poucos segundos entre elas, são gravadas
  de uma vez. Sua visão continua, enquanto a da vítima e a câmera do mapa cortam para a próxima vítima.
- **Formatos**: uma visão depois da outra, lado a lado, ou **vertical 9:16** para TikTok, Shorts e Reels (duas
  visões empilhadas). Se quiser, tudo também é juntado em um vídeo só.
- **HUD**: completo, só o kill feed, ou nenhum.

Os destaques são encontrados para você: **clutches vencidos** (de 1v1 a 1v5) vão do momento em que o jogador ficou
sozinho até o round ganho, e rounds de **4K e ACE** viram um clipe cada. Os cartões das partidas já mostram isso, e o
botão **★ Destaques** escolhe os melhores momentos com um clique: clutches vencidos, 3K ou mais, e kills
especiais (wallbang, no-scope, cego ou no ar).

Filtre por kills, multikills, clutches, headshots, smokes, flashes, HEs e molotovs, ou só granadas que acertaram um
inimigo. Escolha no placar de quem são os clipes: seus, de um colega ou de um inimigo.

<a name="requirements"></a>
## O que você precisa

- Windows 10 ou 11 (64 bits), com o Microsoft Edge WebView2. Ele já vem no Windows 11 e na maioria dos PCs com
  Windows 10; se faltar, o app oferece a página de download da Microsoft.
- CS2 instalado pela Steam
- Uma demo: no CS2, vá em **Assistir → Suas partidas** e baixe uma partida. Downloads compactados também
  funcionam: FACEIT (`.dem.zst`) e links de replay da Valve (`.dem.bz2`, `.dem.gz`). Deixe na pasta Downloads ou
  abra com **Abrir demo…**

<a name="how-to-use"></a>
## Como usar

1. **Baixe** o `CS2Clips.exe` e abra. Não há nada para instalar.
   - O Windows pode dizer *"O Windows protegeu o computador"*, porque o app é novo e não é assinado.
     Clique em **Mais informações → Executar assim mesmo**.
   - Na primeira vez, ele baixa as ferramentas de gravação, [HLAE](https://www.advancedfx.org/) e
     [FFmpeg](https://www.gyan.dev/ffmpeg/builds/) (uns 50 MB), das páginas oficiais no GitHub.
2. **Escolha a partida.** Suas demos recentes aparecem sozinhas, com o placar e suas estatísticas. Você pode
   buscar, filtrar por mapa ou resultado e ordenar. Clique com o botão direito em uma partida para abri-la com os
   destaques escolhidos, mostrar a demo na pasta ou mandá-la para a Lixeira.
3. **Escolha os momentos.** Defina de quem são os clipes e que tipo de momento quer, e clique nas linhas (Ctrl/Shift
   para várias), ou deixe o **★ Destaques** escolher. Sem nenhuma escolhida, todos os momentos mostrados são gravados.
4. **Escolha as visões e o formato** e clique em **Criar clipes**.
   - Feche o CS2 antes. O CS2 Clips abre o jogo pelo HLAE e grava cada visão enquanto a demo roda, com o CS2
     encostado na borda da tela. Você pode continuar usando o PC.
   - A gravação é em tempo real: um momento de 10 segundos leva uns 10 segundos por visão, mais o carregamento.
5. **Pronto.** Os clipes abrem no player do app e ficam em **Vídeos\CS2 Clips**, em uma pasta com o nome da
   demo. **Meus clipes**, na barra lateral, mostra todos a qualquer hora.
   - O vídeo com todos os momentos tem **capítulos**: a barra é dividida em uma parte por momento, como no
     YouTube. Passe o mouse para ver o round e a kill, ou clique em um capítulo. VLC e MPC-HC também mostram.
   - Teclas: Espaço reproduz/pausa, ←/→ 5 s, J/L 10 s, ↑/↓ anterior/próximo, F tela cheia, M mudo.

## Bom saber

- **VAC e `-insecure`**: o HLAE abre o CS2 com a opção `-insecure`. Nesse modo o CS2 não entra em servidores
  protegidos por VAC, o que mantém as ferramentas de gravação longe da sua conta. Deixe a gravação terminar e o
  CS2 fechar sozinho, e depois abra o CS2 normalmente para jogar.
- **Idiomas**: English, Português e Русский. O app começa no idioma do Windows; o botão no canto inferior esquerdo troca.
- **Privacidade**: tudo acontece no seu PC. O app só usa a internet para baixar o HLAE e o FFmpeg uma vez, ver se há
  versão nova nesta página e ler para onde o botão Doar leva ([links.json](links.json)). Ele não envia nada sobre
  você nem sobre suas partidas.
- **Demos antigas**: o CS2 só reproduz demos de versões recentes do jogo. Depois de algumas atualizações, demos mais
  antigas param de abrir no CS2, e no CS2 Clips também: o cartão mostra isso. Grave suas partidas favoritas logo.
- **Atualizações**: quando sai uma versão nova, aparece um botão **Atualizar** na barra lateral.
- **Arquivos**: configurações, cache e log ficam em `%LOCALAPPDATA%\CS2Clips`. Para desinstalar, apague o
  `CS2Clips.exe` e essa pasta.

<a name="troubleshooting"></a>
## Problemas comuns

| Problema | Tente isto |
| --- | --- |
| Nenhuma partida na tela inicial | Baixe uma partida no CS2 (**Assistir → Suas partidas**) ou use **Abrir demo…** |
| O CS2 não é encontrado | O app procura o CS2 pela Steam. Se não achar, ele pede que você mostre o `cs2.exe`, em `...\steamapps\common\Counter-Strike Global Offensive\game\bin\win64` |
| A gravação não começa | Feche o CS2 por completo e tente de novo. Veja se o antivírus não está bloqueando o HLAE |
| O CS2 não conseguiu abrir a demo | A demo é de uma versão mais antiga do CS2. Partidas recentes funcionam |
| O CS2 parou de gravar | Tente de novo. Se continuar, veja se a demo abre no próprio CS2 e relate o problema com o log |
| O CS2 fechou antes do fim | Ele travou ou foi fechado. Tente de novo, talvez com menos momentos por vez |
| Um clipe ficou sem câmera do mapa | Ainda não há um ponto de câmera que veja aquela área. Mais demos do mapa trazem mais pontos |
| O antivírus bloqueia o `CS2Clips.exe` | Apps novos e sem assinatura às vezes são bloqueados por engano. Confira se o SHA-256 do arquivo é o da página da versão e então libere |
| Outra coisa | Abra uma [issue](https://github.com/CS2Clips/cs2clips/issues/new/choose) e anexe `%LOCALAPPDATA%\CS2Clips\work\log.txt`. No app, **Ajuda → Relatar um problema** abre os dois |

<a name="support-cs2-clips"></a>
## Apoie o CS2 Clips

O CS2 Clips é grátis e sem anúncios. Ele é feito por uma pessoa, no tempo livre, e cada atualização do CS2 pode dar
trabalho para mantê-lo gravando.

- **[♥ Doe com Pix pela LivePix](https://livepix.gg/cs2clips)**: qualquer valor a partir de R$ 1.
- **[♥ Doe com cartão ou PayPal no itch.io](https://cs2clips.itch.io/cs2clips/purchase)**: de qualquer lugar do mundo.

Também ajuda: ⭐ dar uma estrela nesta página, compartilhar seus clipes e o app com amigos, e
[relatar problemas](https://github.com/CS2Clips/cs2clips/issues/new/choose).

## Sugestões

Problemas e ideias são bem-vindos nas [Issues](https://github.com/CS2Clips/cs2clips/issues/new/choose), em português
também. Procure antes para ver se alguém já pediu.

## Licença

O CS2 Clips é grátis para usar, mas não é código aberto: veja a [LICENSE](LICENSE). Ele usa os programas de código
aberto listados em [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

O CS2 Clips não é afiliado à Valve Corporation nem endossado por ela. Counter-Strike e CS2 são marcas da Valve
Corporation.
