# Monitor de Mangás

App web para rodar no seu servidor caseiro: você cadastra as páginas dos
mangás que acompanha e ele te avisa no Discord quando detectar capítulo
novo.

## Rodando com Docker (recomendado)

Pré-requisito: Docker e Docker Compose instalados no servidor.

```bash
docker compose up -d --build
```

Acesse: `http://IP_DO_SERVIDOR:5050`

Os dados (contas, mangás, configurações) ficam salvos no volume
`manga-data`, sobrevivem a reinícios e atualizações do container.

**Nota sobre o build:** a imagem inclui um navegador Chromium (usado pra
sites com JavaScript — veja mais abaixo), então fica bem maior que um app
Flask comum (~300-400MB a mais) e a primeira vez que você rodar
`docker compose up -d --build` vai demorar mais, porque ele baixa e
instala o navegador.

## Rodando sem Docker (Python direto)

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

Acesse: `http://localhost:5050`
Para rodar em segundo plano de forma permanente, crie um serviço `systemd`
ou use `tmux`/`screen`/`pm2`.

## Porta usada

O app sobe por padrão na porta **5050**. Dá pra trocar definindo a variável
de ambiente `PORT` e ajustando o mapeamento no `docker-compose.yml`
(ex: `"5051:5051"` + `PORT=5051`), caso essa porta já esteja em uso em algum
outro serviço do servidor.

## Banco de dados: SQLite (padrão) ou Postgres

Por padrão o app usa SQLite (arquivo salvo no volume `/data`), não precisa
configurar nada. Se preferir usar um Postgres que já existe no servidor,
defina a variável de ambiente `DATABASE_URL` no `docker-compose.yml`:

```yaml
environment:
  - DATABASE_URL=postgresql://usuario:senha@HOST:5432/manga_monitor
```

- Peça pro dono do servidor a string de conexão (usuário, senha, host, porta,
  nome do banco). Se o Postgres estiver rodando no host (fora de um
  container), use `host.docker.internal` no lugar de `HOST` (ou o IP do
  host na rede docker, dependendo de como está configurado).
- Crie o banco `manga_monitor` antes de subir o app (o app cria as tabelas
  sozinho na primeira execução, mas o banco em si precisa já existir).
- Quando `DATABASE_URL` está definida, ela tem prioridade e o SQLite não é
  usado.

## Contas de usuário

O app tem login. Cada pessoa cria sua própria conta (usuário e senha) e só
vê e gerencia os mangás/fontes que ela mesma cadastrou — inclusive o
webhook do Discord é configurado por conta, então cada um recebe aviso no
canal que quiser.

- Acesse `/register` pra criar a primeira conta.
- Depois é só entrar por `/login`.

**Chave secreta (SECRET_KEY):** se a variável `SECRET_KEY` não estiver
definida (ou ainda tiver o valor de exemplo `troque-esta-chave-em-producao`),
o app gera uma chave aleatória sozinho e guarda em `/data/secret_key`, pra
ela sobreviver a reinícios. Com o valor de exemplo qualquer pessoa que
conhecesse a chave conseguiria forjar um login. Se quiser controlar a
chave você mesmo, defina `SECRET_KEY` com um texto longo e aleatório no
Portainer/compose.

**Aviso importante:** essa autenticação é simples (usuário/senha com hash,
sessão via cookie) — boa o suficiente pra uso pessoal/doméstico, mas **não**
tem proteção contra ataques de força bruta, recuperação de senha, nem CSRF
token. Se for expor esse app pra fora da sua rede local (internet), o ideal
é colocar atrás de HTTPS (reverse proxy tipo Nginx/Caddy com certificado) ou
acessar só via VPN, em vez de abrir a porta direto pra internet.

## Interface mais compacta

Pra não deixar a tela gigante quando você tem vários mangás/fontes
cadastrados, cada grupo agora tem duas camadas:

- **Sempre visível:** nome do mangá, quantas fontes tem, e selos de resumo
  (último capítulo notificado, se tem webhook próprio, se alguma fonte
  está com problema) — e logo abaixo, **"+ Adicionar fonte a este
  grupo"**, que abre com um clique só (sem precisar abrir mais nada) e
  pede só **nome da fonte e link**. O intervalo de checagem fica no padrão
  de 5h; se quiser mudar isso ou configurar seletor/regex/horário fixo,
  edite a fonte depois de criada.
- **Atrás de um segundo clique ("Ver fontes e configurações"):** a tabela
  completa (intervalo, última checagem, capítulo detectado, status, ações)
  e o campo de webhook do grupo.

Isso deixa o fluxo mais comum — "quero adicionar mais um site pra um mangá
que já acompanho" — em um clique e dois campos, sem precisar abrir a
tabela toda pra chegar lá.

O formulário completo do topo ("+ Cadastrar mangá novo") segue fechado por
padrão, só necessário pra mangá que ainda não tem grupo.

## Adicionar fonte mais rápido a um mangá já cadastrado

Se o mangá já tem grupo criado, não precisa usar o formulário completo do
topo de novo. Dentro da seção de cada grupo (mais abaixo na tela inicial)
tem um formulário compacto — só **nome da fonte** e **link** — que já usa
o nome do grupo e o webhook daquele grupo automaticamente, sem precisar
redigitar ou colar de novo. O intervalo padrão vem preenchido com 5h, mas
dá pra mudar ali mesmo.

Pra configurações mais específicas daquela fonte (seletor CSS, regex,
horário fixo, forçar navegador), cadastre por esse formulário rápido e
depois clique em "Editar" na fonte pra ajustar os detalhes — ou use o
formulário completo do topo desde o início.

No formulário completo do topo, o campo **Grupo** agora sugere os grupos
que você já tem (autocomplete) assim que você começa a digitar, pra evitar
erro de digitação criando um grupo novo por engano.

## Como cadastrar um mangá

Depois de entrar na conta, na página inicial tem o formulário **"Adicionar
fonte de mangá"** com estes campos:

- **Nome da fonte** (obrigatório): identifica essa fonte específica, ex:
  "One Piece (SiteA)".
- **Grupo**: o nome do mangá em si. Deixe em branco pra usar o próprio nome
  da fonte, ou preencha com o mesmo valor em várias fontes pra agrupar (veja
  a seção "Várias fontes pro mesmo mangá" abaixo).
- **URL da página de capítulos** (obrigatório): o link da página que lista
  os capítulos.
- **Seletor CSS** (opcional): restringe a checagem a um trecho da página
  (ex: só a lista de capítulos), evitando avisos falsos por causa de
  banners, contador de visitas etc. Exemplos comuns: `.chapter-list`,
  `#chapters ul`, `.eplister`. Pra achar o seletor certo, clique com o
  botão direito no elemento da lista de capítulos no navegador →
  Inspecionar.
- **Regex do número do capítulo** (opcional): sobrescreve o padrão usado
  pra identificar o número do capítulo no texto da página (veja a seção de
  dedup abaixo).
- **Forçar uso de navegador** (checkbox avançado): normalmente não precisa
  mexer — veja a seção "Sites com JavaScript".
- **Checar a cada (horas)** OU **horário fixo diário**: escolha uma das
  duas. Preenchendo "Checar a cada", o app conta a partir da última
  checagem (padrão: 5h). Preenchendo o horário fixo (ex: `17:00`), ele
  ignora o campo de intervalo e passa a checar essa fonte uma vez por dia,
  sempre nesse horário (com margem de até 15 min).
- **Webhook do Discord deste grupo** (opcional): veja a seção de
  notificações abaixo.

Depois de cadastrado, o app checa automaticamente respeitando a
configuração da fonte. Também dá pra forçar uma checagem manual clicando em
"Checar agora", e editar qualquer campo depois clicando em "Editar" — sem
precisar apagar e recadastrar (o que faria perder o histórico e o progresso
daquele grupo).

**Quanto tempo até notificar:** o app varre as fontes a cada 15 minutos,
mas só checa cada fonte quando ela vence: no modo intervalo (padrão 5h),
a notificação pode levar até ~5h depois do lançamento, dependendo de
quando foi a última checagem daquela fonte; no modo horário fixo, só
naquele horário do dia (se o capítulo sair 1h depois, o aviso vem no dia
seguinte). Se uma checagem **falhar** — erro de rede/timeout ou "nenhum
número de capítulo encontrado" — o app tenta de novo em **30 minutos**,
em vez de esperar o intervalo inteiro ou o dia seguinte (antes, uma
única falha logo depois do lançamento empurrava o aviso pra 5h depois,
em silêncio). Depois de 5 falhas seguidas ele manda um aviso de falha
no Discord e volta pro ritmo normal, pra não ficar batendo num site que
bloqueou de vez. Pra capítulo que você quer saber rápido, diminua o
intervalo da fonte (ex: 1h) em vez do padrão de 5h.

Se o capítulo for detectado mas o **Discord recusar a notificação**
(webhook apagado/inválido, erro HTTP, ou nenhum webhook configurado),
o app **não** marca o grupo como notificado: ele registra o motivo no
diagnóstico da fonte e tenta avisar de novo na próxima checagem (retry
em 30min, como nas outras falhas), até o webhook voltar a aceitar — o
capítulo não se perde. E quando um capítulo detectado não gera aviso
porque o "último capítulo notificado" do grupo já está maior ou igual
a ele, o diagnóstico da fonte diz isso explicitamente, com os dois
números.

## Várias fontes pro mesmo mangá (sem notificação duplicada)

Se você acompanha o mesmo mangá em sites diferentes (porque um pode
atualizar antes do outro), cadastre uma fonte pra cada site e coloque o
**mesmo nome no campo "Grupo"** em todas — ex: `One Piece` nas duas.

Como funciona o dedup:

- O app tenta extrair automaticamente o número do capítulo do texto da
  página (reconhece padrões como "Capítulo 1120", "Chapter 1120",
  "Cap. 1120", "Episódio 45"). Se o site tiver um padrão diferente, dá pra
  sobrescrever isso no campo **Regex do número do capítulo** daquela fonte.
- Quando o número do capítulo é identificado, a comparação é exata: o
  grupo guarda "o último capítulo notificado foi o X". Assim que qualquer
  fonte do grupo detectar um capítulo com número maior que X, ela notifica
  e atualiza esse valor — as outras fontes do mesmo grupo não avisam de
  novo sobre esse mesmo capítulo, só quando surgir um número ainda maior.
- Se o app não conseguir identificar o número do capítulo em nenhuma fonte
  (site sem numeração clara no texto), ele cai num modo de reserva: detecta
  mudança de conteúdo comum, mas respeita um **cooldown por grupo**
  (configurável em Configurações, padrão 2h) pra evitar que duas fontes do
  mesmo grupo notifiquem quase ao mesmo tempo pelo mesmo evento. Esse modo
  é menos preciso que a comparação por número — se puder, ajuste o seletor
  CSS/regex pra garantir que o número seja capturado.

## Detecção automática de seletor (sem precisar configurar nada)

Além de detectar sozinho quando precisa de navegador, o app também tenta
achar sozinho **qual link da página é o capítulo mais recente**, sem você
precisar inspecionar o HTML e preencher o campo "Seletor CSS" manualmente:

- Ele varre todos os links (`<a>`) da página procurando quais têm texto que
  bate com o padrão de capítulo (ex: "Cap. 1190", "Capítulo 1190"), e usa só
  esses links pra checagem — ignorando o resto da página (comentários,
  curtidas, contador de visitas), mesmo que essas partes também mencionem
  números.
- Se além disso a página não retornar **nenhum** número de capítulo em
  lugar nenhum (nem nos links, nem no resto do texto), isso é tratado como
  sinal forte de bloqueio/verificação anti-bot ou página que não carregou
  direito — e o app já cai automaticamente pro navegador headless pra
  tentar de novo, mesmo que o texto recebido pareça "normal" em tamanho.

Isso cobre a maioria dos sites automaticamente. O campo **"Seletor CSS"**
continua existindo pra quando você quiser mais precisão manual, ou pra
sites onde a detecção automática não acerte de primeira — nesse caso ele
tem prioridade sobre a detecção automática.

## Como o app acha o capítulo sozinho (várias estratégias)

Pra cada fonte o app tenta, em ordem, da pista mais confiável pra menos
confiável, e para na primeira que der resultado:

1. **Seletor CSS manual**, se você preencheu (se ele não achar nada, o app
   não desiste: segue pras próximas).
2. **Texto dos links** parecido com "Cap. 45", "Capítulo 45", "Chapter 45".
   Links com bastante texto (título, data, curtidas) também valem: o app lê
   só o começo deles. Com o regex padrão, ele também lê **rótulos curtos
   fora de links** ("Capítulo 222" numa linha que não é link, como capítulo
   bloqueado ou de acesso antecipado), desde que apareçam pelo menos 3
   capítulos diferentes e não estejam numa área de comentários.
   Com o regex padrão, só vale a **maior sequência de capítulos colados**
   (ex: 215 a 222): números soltos longe dela, de outros títulos na mesma
   página (recomendados, atualizações recentes), são ignorados. Se a
   página só tiver números soltos assim (3 ou mais sem sequência), o app
   entende que a lista real ainda não apareceu: continua tentando (aba,
   rolagem, navegador) e, se não achar, registra "não achei" em vez de
   chutar o maior número.
3. **Abrir a aba "Capítulos"** (modo navegador): se a lista não está na
   página, clica sozinho em abas/botões com nomes tipo "Capítulos",
   "Capítulos (120)", "Chapters", "Episódios".
4. **Rolar a página**, pra listas que só carregam quando você desce.
   Em **listas virtualizadas** (as que só desenham no HTML as linhas que
   aparecem na tela, comuns em sites feitos em React), o app vai ao **topo e
   ao fim** da lista e fica com o maior capítulo visto nos dois extremos e na
   posição inicial. Assim o resultado não depende de onde a lista estava
   rolada nem de ela vir do mais novo pro mais antigo ou o contrário. O
   "Último diagnóstico" mostra o que cada ponto da varredura enxergou.
5. **Endereço dos links**: `/capitulo-45`, `/chapter/45`, ou vários links
   numerados dentro da própria página do mangá (`.../one-piece/1191`,
   `.../one-piece/1190`...). Só conta link que pertence ao mangá, pra não
   confundir com a barra lateral de "últimas atualizações" de outros
   mangás, e paginação (`/page/2`) é ignorada.
   Se nenhum rótulo conhecido funcionar, o app tenta as abas da página
   (`role=tab`) uma a uma até a lista aparecer.
6. **Dados JSON**: lista de capítulos embutida na página (`__NEXT_DATA__`
   e parecidos) ou carregada em segundo plano pelo site (XHR/fetch),
   que o navegador do app observa durante a carga.

Nos dados JSON também vale a regra da sequência: uma lista com números
espalhados (ex: o capítulo mais recente de cada título recomendado) não é
uma lista de capítulos e é ignorada. E o JSON só vale se for **deste
mangá**: uma lista global (ex: `/api/mangas?limit=50` do NexusToons, que
traz os capítulos recentes de várias obras) é ignorada quando os itens
trazem o slug de outra obra — antes disso o app podia pegar o capítulo
de um recomendado qualquer (ex: 197) e achar que era o da obra.

**Número da aba "Capítulos N" (NexusToons e parecidos):** quando a lista
de capítulos é virtualizada (só uma fatia dela existe no HTML, e a fatia
muda conforme a rolagem), ler a lista pode devolver qualquer capítulo
do meio (197, 120, 30...). Nesses sites o app usa o número da própria
aba — "Capítulos 224" — ou da estatística "224 CAPÍTULOS", que é o
total da obra segundo o site. Isso também evita o problema do JSON
global acima: com o número da aba já conhecido, o app nem precisa
clicar na aba nem confiar no JSON.

> Se um grupo já tiver o "último capítulo notificado" travado num número
> errado e alto demais por causa de uma leitura antiga (ex: 261 num
> manhwa que está no 224), corrigir a detecção sozinha não basta: o app
> só avisa de capítulos **maiores** que esse número. Ajuste o número do
> grupo na mão (Início → Ver fontes e configurações → 🔢 Último
> capítulo notificado) pro capítulo atual de verdade.

**Sakura Mangás (lista que demora pra aparecer):** a página é um
aplicativo JavaScript — o HTML inicial vem quase vazio e a lista só
aparece depois de ~15-20s (Cloudflare + tela de carregamento própria).
Antes o app lia a página assim que não via a lista e concluía que não
havia capítulo nenhum. Agora, antes de clicar em qualquer aba ou rolar,
ele espera a lista aparecer por até 20s (checando 1x/s, e saindo na
hora que ela aparece — site rápido não paga nada por isso). A lista vem
em ordem do mais recente pro mais antigo, com o "Cap. 255" no topo, e
o número está no texto do item e na URL (`/obras/dandadan/255`; o
decimal vira hífen na URL: 252.5 é `/252-5`). Dois cuidados: os botões
"Recentes"/"Antigos" são da seção de **comentários**, não dos
capítulos, e o app não clica mais em abas sem nome de capítulo por
isso (antes ele clicava nesses botões às cegas e a lista continuava
sumida). E a Cloudflare do site varia conforme o ambiente: num acesso
ela passou sozinha, noutro bloqueou tudo ("Sorry, you have been
blocked") sem nem ter captcha pra resolver — nesse caso não é o app
que falha, é o site bloqueando o servidor do monitor; o jeito é tentar
de novo mais tarde. Quando a tela é a de verificação ("Um momento...
Executando verificação de segurança"), o app espera ela liberar por
até 30s, recarrega a página uma vez se ela continuar presa (às vezes
a Cloudflare já liberou e deixou o cookie, mas a tela não redireciona
sozinha) e, se o primeiro navegador ficar preso nela, tenta de novo
com **perfil persistente** guardado na pasta do banco
(`/data/browser-profile-patchright` e depois
`/data/browser-profile-playwright`), pra reter o cookie de liberação
da Cloudflare entre checagens e rebuilds em vez de começar do zero
toda vez, e com o User-Agent padrão do navegador instalado (o UA
fixo do app anuncia um Chrome antigo, e essa divergência é sinal de
automação pra Cloudflare). Esse caminho só é acionado quando a página
fica presa na verificação — na prática, hoje só o Sakura cai nele;
site normal continua renderizando uma vez só, sem perfil. Antes ele
esperava só ~10s, desistia ainda na tela de
verificação e o diagnóstico virava "nenhum número encontrado" com a
prévia da tela da Cloudflare. Se mesmo assim não liberar, o
diagnóstico diz isso com todas as letras e a fonte tenta de novo em
30min. Se a Cloudflare estiver bloqueando o IP do servidor de vez
(como já fez em outros ambientes, com "Sorry, you have been
blocked"), nenhuma espera resolve: o jeito é deixar tentando (às
vezes ela relaxa), desativar essa fonte, ou sair por outro IP
(proxy/VPN/conexão de casa). As outras fontes da mesma obra seguem
cobrindo a notificação enquanto isso.

**MangaFire ("Ch. 255"):** esse site escreve o capítulo como "Ch. 255
Official - Vol 26 - ..." e o link não traz o número na URL (só um
código, ex: `/chapter/605j517`), então o número tem que ser lido do
texto do link. O padrão do app não conhecia a abreviação "Ch.", então
ignorava todos os links e dizia que não achou nada — agora ele lê
"Ch. 255", "Ch 255", "Ch.255" (o texto visível às vezes vem sem espaço)
e decimais como "Ch.23.5". A lista já vem visível com a aba "Chapters"
selecionada, sem precisar clicar; o mesmo número se repete em vários
idiomas (255 em português, francês, espanhol e inglês), mas o maior
número é o mesmo em todos. Detalhe: clicar na aba pode abrir um
popunder de anúncio e roubar o clique, e é por isso que o diagnóstico
antigo dizia "lista apareceu: não" mesmo com a lista já na tela — com
a detecção funcionando, o app nem precisa clicar.

**Por que uma checagem com navegador demorava tanto (e o que foi
otimizado):** cada vez que o app perguntava "a lista já apareceu?" ele
baixava o HTML inteiro e re-analisava a página toda (links, rótulos,
hrefs, JSON) — e perguntava de 500 em 500ms, por vários segundos, em
cada tentativa de aba. Uma fonte lenta segurava o navegador (só um roda
por vez) e atrasava as outras. Agora: a pergunta é feita no máximo 1x
por segundo; se o HTML não mudou desde a última pergunta, a resposta é
reaproveitada sem re-analisar; o teste da aba "Capítulos N" (só olha
botões, bem mais barato) vem antes da varredura de todos os links; se
o total já é conhecido pela aba, a varredura da lista virtualizada é
pulada; e o diagnóstico final reusa o HTML já analisado em vez de
re-analisar 2x. O resultado detectado não muda — só o tempo e a CPU
por checagem, principalmente nas fontes que caem no modo navegador.
Se uma fonte continuar com problema depois disso, o motivo está no
"Último diagnóstico" dela (tela Editar da fonte): copie e mande pra
quem estiver ajudando, que é lá que dá pra ver se o site mudou, bloqueou
ou a lista mudou de lugar.

**Navegação lenta / timeout do navegador (ex: MangaDash):** antes o app
tentava `networkidle` primeiro (30s) e só depois `domcontentloaded`
(mais 30s) — e se o segundo também estourasse, a checagem falhava
inteira e a fonte acumulava falhas, mesmo com a página já carregada.
Agora vai direto pro `domcontentloaded` com 45s (é o evento que importa;
`networkidle` quase nunca chega em sites com analytics/polling e `load`
esperaria até imagens travadas, como a capa quebrada do MangaDash). Se
nem assim o evento chegar, o app **segue com o HTML parcial** em vez de
falhar, e registra no diagnóstico "Navegação lenta: domcontentloaded
não chegou em 45s..." — só desiste de verdade se não houver conteúdo
aproveitável. Na prática, a página do MangaDash carrega rápido num
navegador normal (lista completa, último cap. 255), então o timeout de
30s era do ambiente do monitor (navegador headless / rede dele, ou uma
requisição travada segurando o evento), não da página em si. Detalhe:
o botão dela diz "Capítulos (259)", mas o capítulo mais recente é o
255 — total de itens da lista não é o número do último capítulo, por
isso a lista em si (quando aparece) vale mais que o total da aba.

**Página navegando na hora de ler ("Page.content: Unable to retrieve
content..."):** se a página estiver redirecionando bem no momento em
que o app tenta ler o HTML (redirect da Cloudflare, do próprio site,
anúncio...), o navegador recusa a leitura com esse erro. É transitório:
agora o app espera a navegação assentar e tenta ler de novo algumas
vezes, em vez de derrubar a checagem inteira e mostrar o erro cru em
inglês no diagnóstico. Só se a página nunca parar de navegar é que a
checagem conta como falha (e tenta de novo em 30min), com o motivo
registrado em português no diagnóstico.

As estratégias 5 e 6 só valem com o regex padrão: se você definiu um regex
próprio numa fonte, o app respeita e não adivinha nada além disso.

**Diagnóstico completo quando a lista não aparece no HTML:** mesmo que o
app consiga um número por outro caminho (ex: JSON), se a lista de capítulos
não estava no HTML da página, o "Último diagnóstico" traz também a visão do
navegador: abas e botões, títulos, textos com "cap/chap/epis", links com
número e as requisições internas (JSON) que a página fez.

**Diagnóstico automático:** a cada checagem o app guarda como chegou no
número (quais números viu e de onde vieram) e, se nenhuma estratégia achar o
capítulo, um resumo do que viu (abas e botões, links com número, requisições
JSON, se tentou clicar numa aba). Ele aparece na tela **Editar** da fonte,
em "Último diagnóstico", e também ao passar o mouse no traço (—) da coluna
"Cap. detectado". É só copiar e mandar pra quem estiver ajudando, sem
precisar abrir o Inspecionar.

## Sites com JavaScript ou bloqueio de bot — detecção automática de navegador

Alguns sites só mostram a lista de capítulos depois de rodar JavaScript no
navegador (MangaPlus é um exemplo comum) — uma requisição HTTP simples não
retorna esse conteúdo. **Isso já é resolvido automaticamente**, não precisa
saber disso na hora de cadastrar:

1. O app tenta primeiro o jeito simples (requisição HTTP direta, mais
   rápido e mais leve).
2. Se o conteúdo voltar muito curto, vazio, com sinais de "ative o
   JavaScript", **ou se não achar nenhum número de capítulo em lugar
   nenhum da página** (sinal de bloqueio anti-bot, por exemplo), ele refaz
   a checagem automaticamente usando um navegador Chromium headless (via
   Playwright), que executa o JavaScript da página antes de extrair o
   conteúdo — e costuma passar por esse tipo de verificação melhor que uma
   requisição simples.
3. Assim que detecta que uma fonte precisa do navegador, ele **memoriza**
   isso (aparece o selo "JS detectado" na lista) e vai direto pro modo
   navegador nas próximas checagens dessa fonte.

O navegador headless só roda durante os poucos segundos de cada checagem —
não fica em segundo plano consumindo recursos o resto do tempo, e só é
usado pelas fontes que realmente precisam (as demais continuam no modo
simples, mais leve).

Se por algum motivo a detecção automática errar pra um site específico, o
checkbox avançado **"Forçar uso de navegador"** (no cadastro ou na edição
da fonte) pula a detecção e sempre usa o navegador headless pra aquela
fonte.

## Sites com proteção anti-bot mais forte

Alguns sites usam proteção que detecta especificamente quando é um
navegador automatizado (mesmo com Playwright/Chromium headless) — não só
"tem JavaScript ou não". Pra aumentar a chance de passar por isso, o
app usa o **patchright** (uma versão do Playwright com várias correções
nos detalhes que costumam entregar que é automação) em vez do Playwright
puro, além de:

- Esconder sinais adicionais de automação (`navigator.webdriver`,
  plugins vazios, etc.)
- Usar um idioma e tamanho de tela mais realistas
- Tentar esperar a rede ficar quieta, mas se a página nunca "sossega"
  (sites com comentários/analytics que ficam fazendo requisições sem
  parar), tenta de novo só esperando o HTML carregar, com uma pausa extra

Isso ajuda bastante, mas alguns sites com proteção muito agressiva
(Cloudflare em modo mais estrito, por exemplo) podem continuar
bloqueando mesmo assim — não é algo que dá pra garantir 100% de contorno.
A instalação do navegador do patchright no build é **opcional** — se
falhar por qualquer motivo (ou se o patchright não estiver disponível em
tempo de execução), o app detecta isso automaticamente e usa o
Playwright normal no lugar, sem travar nem quebrar nada.

**Nota sobre o build:** quando a instalação do patchright dá certo, a
imagem baixa um segundo navegador Chromium (além do que o Playwright já
baixava), deixando o build ainda mais demorado na primeira vez — é o
preço de ter mais chance de passar por proteções mais chatas.

**Espera extra pra telas de verificação:** alguns sites mostram uma tela
tipo "Um momento... verificando seu navegador" por alguns segundos antes
de liberar o conteúdo de verdade (comum em proteções tipo Cloudflare). O
app detecta esse tipo de tela e espera um pouco (até 10 segundos no
total, em 2 tentativas de 5s), em vez de desistir na hora que vê essa
tela. Esperar mais que isso só segura o navegador à toa: como só um
navegador roda por vez, uma fonte travada atrasaria todas as outras
checagens que precisam dele. Proteções mais sofisticadas (que analisam
comportamento do navegador, não só tempo de espera) podem continuar
bloqueando — não é algo que dá pra garantir 100% de contorno.

**Lista de capítulos atrás de uma aba:** alguns sites só mostram os
capítulos depois de clicar numa aba ou botão (ex: "Capítulos"). No modo
navegador, se a lista não estiver na página, o app procura sozinho abas e
botões com textos como "Capítulos", "Capítulos (120)", "Lista de
capítulos", "Chapters" ou "Episódios", clica (no máximo 2 de cada tipo, em
até 8 segundos) e só então lê a lista. Se a lista já está visível, ele não
clica em nada. Abas com só um ícone ou com nome fora do comum não são
reconhecidas — nesses casos o seletor CSS manual continua sendo o plano B.

**Diagnóstico:** quando o app não consegue achar nenhum número de
capítulo (mesmo com seletor e navegador), a coluna "Cap. detectado" fica
com traço (—) e passa a guardar uma prévia do que foi recebido — passe o
mouse em cima do traço pra ver. Isso ajuda a identificar se o problema é
bloqueio, seletor errado, ou site fora do ar, sem precisar ficar
adivinhando.

## Notificações no Discord

### Configurar

1. No Discord: vá no canal onde quer receber os avisos.
2. Configurações do Canal → Integrações → Webhooks → Novo Webhook.
3. Copie a URL do Webhook.
4. Cole no app: em **Configurações**, no campo "Webhook do Discord"
   (webhook geral, usado por padrão por todos os grupos), ou no campo de
   webhook de um grupo específico (veja abaixo). Salvar.

Cada notificação inclui o nome do grupo, o número do capítulo (quando
identificado) e o link direto da fonte que detectou a mudança.

### Um canal por mangá

Dá pra ter um canal do Discord diferente pra cada mangá (ex: `#one-piece`,
`#dandadan`, `#gachiakuta`). Crie um webhook em cada canal e:

- Cole no campo **"Webhook do Discord deste grupo"** ao cadastrar a
  primeira fonte daquele grupo, ou
- Edite depois: cada grupo já cadastrado mostra um campo de webhook próprio
  no topo da seção dele na tela inicial — colar e clicar em "Salvar
  webhook".

Grupos sem webhook próprio caem no webhook geral configurado em
"Configurações".

### Testar

Tanto em Configurações (webhook geral) quanto em cada grupo na tela
inicial tem um botão **"Enviar teste"** / **"Testar"**, que manda uma
mensagem de exemplo pro Discord na hora — não precisa esperar um capítulo
de verdade sair pra confirmar que a URL está certa.

## Avisos só com número confirmado

Por padrão o app só manda aviso no Discord quando consegue **confirmar o
número do capítulo**. Se a página mudar mas nenhum número for encontrado
(banner, contador de visitas, tela de verificação anti-bot...), ele não
avisa e escreve o motivo em "Último diagnóstico" da fonte. Quem preferir o
comportamento antigo (aviso "sem número confirmado") pode ligar a opção em
Configurações, mas isso costuma gerar alertas falsos.

## Trava contra números absurdos

Se uma fonte de repente indica um capítulo mais de 40 acima do último
notificado do grupo (ex: o grupo está no 222 e a página "leu" 299), o app
desconfia de leitura errada: não avisa no Discord, não muda a referência do
grupo e escreve o motivo em "Último diagnóstico" da fonte. Se o salto for
real (lançamento em lote), ajuste o último capítulo do grupo na mão.

## Corrigir o último capítulo notificado

Dentro de cada grupo, em "Ver fontes e configurações", o item **🔢 Último
capítulo notificado** mostra o número que o app usa como referência e
permite ajustá-lo. O app só avisa de capítulos maiores que ele; se uma
fonte leu um número errado e alto demais, os capítulos de verdade ficam
sem aviso até passarem dele. Coloque ali o último capítulo que realmente
saiu.

## Histórico de capítulos

Na aba **"Histórico"** (menu do topo) fica registrado, pra cada capítulo
novo detectado: quando foi, de qual mangá/grupo, qual o número do capítulo
(quando identificado) e o link direto da fonte. Só o registro do evento —
não guarda o conteúdo do capítulo em si. Mostra os últimos 200 eventos, e
ocupa muito pouco espaço (é só texto, sem imagens).

## Minha Lista (em qual capítulo você está)

Na aba **"Minha Lista"** (menu do topo, ao lado de "Início") fica, pra
cada mangá cadastrado: em qual capítulo você está, o status (Lendo,
Concluído, Pausado, Dropado ou Quero ler) e quantos capítulos faltam
até o último capítulo notificado — com uma barrinha de progresso. Dá
pra filtrar a lista por status.

- O progresso é salvo **por mangá (grupo)**, não por fonte: tanto faz por
  qual site você lê, o capítulo atual é o mesmo.
- **+1 capítulo** avança um capítulo de uma vez, sem digitar o número.
- **Marcar em dia** coloca seu capítulo atual igual ao último capítulo
  notificado (útil quando você lê tudo que saiu de uma vez).
- Na tela inicial, cada grupo que já tem progresso salvo mostra "📖 você:
  cap. X" e quantos faltam, também com o botão "+1 cap.".
- Se você apagar as fontes de um mangá uma a uma, ele some da Minha Lista,
  mas o progresso fica guardado no banco e volta se você cadastrar o
  grupo de novo com o mesmo nome. Já apagar o **grupo inteiro** (abaixo)
  apaga o progresso junto, de propósito.
- **Excluir grupo:** tem um botão "🗑 Excluir grupo inteiro" em cada grupo
  na tela inicial e um "Excluir grupo" no card da Minha Lista. Ele apaga
  o grupo com todas as fontes, o webhook próprio, o último capítulo
  notificado, o histórico de capítulos daquele grupo e o progresso da
  Minha Lista. Pede confirmação antes e não dá pra desfazer.
- Atualizar o app não apaga o progresso: na primeira inicialização depois
  da atualização, o banco existente ganha as colunas novas sozinho
  (funciona em SQLite e em Postgres).

## Aviso de fonte com problema

Se uma fonte falhar 5 checagens seguidas (site fora do ar, mudou de
estrutura, bloqueou o acesso etc.):

- Aparece um selo **⚠️ com o número de falhas** ao lado do nome da fonte na
  tela inicial (passe o mouse pra ver a última mensagem de erro).
- O app manda um aviso automático no Discord (no canal daquele grupo)
  dizendo que a fonte está falhando.

Isso avisa só uma vez — não repete a cada checagem que falha. Assim que a
fonte voltar a funcionar, o contador zera e o aviso some sozinho.

## Dashboard rápido

No topo da tela inicial tem um resumo com: quantos mangás (grupos) você
tem cadastrados, quantas fontes estão ativas, quantos capítulos foram
detectados na última semana, e quantas fontes estão com problema no
momento.

## Versão no rodapé

No rodapé de todas as páginas aparece, bem discreto, algo como
`v2026.11.25 · a1b2c3d`. A data é a da última atualização entregue e o
código depois do ponto muda sozinho sempre que qualquer arquivo do app
mudar. Se o número não mudou depois de uma atualização, o servidor ainda
está rodando a versão antiga (falta o `git pull` e o rebuild da stack).

Além do rodapé, na **primeira página que você abrir depois de uma
atualização** aparece uma faixa azul: "✓ App atualizado para vX (antes:
vY)". Ela aparece uma vez só por usuário e some nas páginas seguintes. Se a
faixa não apareceu, o servidor ainda não está com a versão nova.

## Observações importantes

- Não configure intervalos muito curtos (ex: minutos) — isso pode
  sobrecarregar o site de origem e correr o risco de ser bloqueado por IP.
- Baixar/armazenar o conteúdo dos capítulos não é um recurso desse app (é
  uma questão de direitos autorais) — as notificações sempre levam pro link
  original da fonte.
