# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). Versionamento semântico.

O projeto foi construído em uma única sessão, então todas as versões abaixo carregam a mesma data. A separação em versões é lógica, não cronológica: cada uma marca um estado em que o site estava publicado e funcionando.

## [Não lançado]

### Adicionado

- **Imprensa chinesa em inglês na pauta** (10/11/2026): os cartões dos laboratórios chineses pareciam parados porque as notas oficiais deles estão de fato paradas (Z.ai desde 26/08, DeepSeek desde 17/10, MiniMax desde 19/10), mas as novidades saem na imprensa: o Hy4 da Tencent saiu na TechNode e no South China Morning Post em 04/11, e o Harness da DeepSeek, o Ling-3.2-flash da Ant e o gasto empresarial com o Kimi também, sem chegar a nenhuma fonte da pauta. Entram o SCMP Tech e a TechNode (peso 2, filtrados por tema e reconhecidos pelo editor), e o filtro de tema passa a pegar Hunyuan/Hy, MiMo, StepFun, Doubao, ByteDance Seed e ERNIE.

- **Estreia no top 5 vira pauta obrigatória** (10/11/2026): o Tencent Hy4 estreou em 4º no ranking diário em 04/11, foi o 2º modelo mais usado a partir de 05/11 e não saiu em nenhuma pauta, porque nenhuma fonte de notícia coletada falou dele. `pipeline/pauta.py` passa a ler o ranking (`estreias_top`): modelo que estreou nos últimos 10 dias e chegou ao top 5, sem citação em assunto ou movimento das últimas três semanas nem no registro inicial (`ja_coberta`), entra como item da fonte `dado` (veículo OpenRouter, oficial para o editor) com posições, tokens do último dia, preço e contexto do catálogo, sem datas. O item nunca cai no corte enviado à IA, vira assunto sozinho se ela não o agrupar e soma 30 na nota; repetição, números do trecho e revisora continuam valendo. No histórico, a regra teria pego o Space Bunny Alpha (16º → 1º), o Step 5 Preview (9º → 2º) e o Hy4, e reconhecido como já cobertos o DeepSeek V4.1 Flash 1017, o MiniMax M3.1 Flash e o MiMo-V2.6-Flash.

- **E-mail de pauta publicada com o que saiu** (10/11/2026): os avisos de sucesso chegavam na conversa do PR, com assunto genérico e uma linha só, e ficavam sem ler. O `automerge.yml` agora troca o título do PR para "Publicada: Pauta do Radar AAAA-MM-DD" antes de comentar e o comentário lista notícias, movimentos dos laboratórios e o resumo do editor (`pipeline/aviso.py`). O JSON vem do commit testado e o código da `main`; falha no resumo mantém o aviso simples.

- **Efeito do lançamento e cartões mais úteis em `/labs`** (03/11/2026): cada cartão ganha a tabela "Estreias no ranking", com os modelos do laboratório que entraram no ranking diário de tokens (top 50) nas últimas seis semanas, a posição de estreia, a do último dia, a melhor e quantos dias levaram até o top 10 (`build_web.estreias_ranking`, `estreias` e `dia_ranking` em `data/web/labs.json`; quem saiu do ranking sem passar do 20º fica de fora). O gráfico do cartão marca com um traço a semana de cada lançamento. Notícias de lançamento e de preço do Radar entram no cartão do laboratório citado (`lib/itens-labs.ts`), porque nem todo lançamento sai na nota de versão: o Kimi K3.1 Pro e o Gemini 4 Carbon estavam fora dos cartões. Notícia que repete movimento de modelo ou preço, ou outra notícia do mesmo lançamento, fica de fora (versão e palavra própria em comum, a até sete dias). Cada cartão diz a data da última novidade e há quantos dias, contados até a última coleta. A faixa da home passa a mostrar a última novidade, nota de versão ou notícia. `tests/labs.test.ts` roda junto com `npm run test:format`, checagens novas em `test_movimentos.py` e no e2e.

- **Rodada diária dos Testes no `main`** (`tests.yml`, `schedule`): os commits do bot não disparam os Testes, e um `main` quebrado pelo dado só aparecia no PR da pauta. Falha na rodada diária abre a issue "Testes do main falharam na rodada diária" mencionando o dono, uma só enquanto estiver aberta.

- **Laboratórios (`/labs`) e movimentos oficiais** (24/10/2026): placar dos três pagos dos EUA e dos sete chineses que mais pesam no tráfego (DeepSeek, Z.ai, Tencent, Xiaomi, MiniMax, mais Moonshot e Qwen), com share de tokens e de gasto estimado por semana nas últimas 13 (`build_web.construir_labs`, `data/web/labs.json`, mesma conta do `volume_vs_dinheiro`) e o que cada um registrou nas próprias notas de versão. `pipeline/movimentos.py` coleta release notes da Claude Platform, changelog da API da OpenAI, changelog da Gemini API, notas do app Gemini, notas da DeepSeek, Z.ai, MiniMax, Kimi, Model Studio (Qwen) e Hugging Face; a pauta de segunda, quarta e sexta manda os itens novos à IA, que escreve título, versão simples e técnica em português e inglês com as mesmas travas da pauta, até três por laboratório por edição, olhando 14 dias para trás para que pauta perdida não perca movimento. Os movimentos entram no JSON da pauta, aparecem num bloco próprio do Radar e do RSS e em `/labs`; edição só com movimentos também publica sozinha; falha nos movimentos não derruba a pauta. Faixa "Placar dos laboratórios" na home, abaixo do Agora, link "Labs" no topo, `/labs` no sitemap e `/labs/movimentos.json` para o e-mail "Radar IA". Registro inicial em `data/movimentos/inicial.json` (36 movimentos). `pipeline/test_movimentos.py` no `tests.yml` e 31 checagens novas no e2e.

- **Aviso por e-mail da pauta**: o `github-actions[bot]` comenta no PR mencionando o dono quando a pauta é publicada (com o link), quando o editor não aprova e quando os Testes do PR falham; a issue de falha da pauta também menciona o dono. Com o `PAUTA_TOKEN`, PR e merge saem no nome do dono, e o GitHub não manda e-mail sobre a própria atividade; a menção feita pelo bot manda.

- **Pauta publicada sem ninguém clicar**: editor automático em `pipeline/pauta.py` (`editar`) e merge automático em `.github/workflows/automerge.yml`. O editor aplica regras que não dependem de IA, cada uma vinda de um caso real: fonte única sem reputação não publica (21/09, 23/09, 28/09), no máximo dois assuntos do mesmo laboratório (05/10, três da OpenAI), resumo com menos de 120 caracteres não publica (17/09, 25/09). Depois, uma revisora de IA lê o texto, as fontes e a página original (até 4 mil caracteres das duas fontes mais confiáveis) e decide ok, corrigir ou retirar, conferindo fato, acusação contra empresa ou pessoa, atribuição à fonte primária (07/10, Wikimedia citada por tabela), substância e repetição. Correção passa por `checar_texto`, a mesma trava da redação, com a página contando como fonte para os números. Assunto retirado é reposto pelo seguinte da fila, em até três rodadas. O parecer vai no JSON (`editor`) e no corpo do PR. Pauta aprovada sai com a etiqueta `editor-ok`, e o `automerge.yml` mescla quando os Testes do commit atual do PR passam e não há a etiqueta `segurar`. Revisora fora do ar ou nenhum assunto aprovado: o PR espera merge manual, como antes.

- **Token do bot na pauta (opcional)**: com o secret `PAUTA_TOKEN`, o `pauta.yml` faz o push e abre o PR com um token fino do dono, e os Testes do PR rodam sozinhos, sem o clique em "Approve workflows to run". Em 02/10 a pauta ficou o fim de semana sem esse clique e foi fechada sem publicar. Sem o secret, o workflow segue com o `GITHUB_TOKEN`.

- **Sinais de finalidade calculados**: `build_web.py` compara a foto de tarefas mais recente com a mais recente a `janela_dias` ou mais de distância (`foto_tarefas_anterior`, `comparar_tarefas`) e publica `mercado.tarefas.comparacao`: tarefa que mais ganhou e mais perdeu share de tokens, em pontos percentuais, e o modelo que mais avançou dentro da que ganhou. O cartão da seção 14 mostra a comparação e só volta ao estado de espera se o arquivo encurtar. O contador de fotos deixou de passar do total necessário ("11 de 8 fotos").

- **Destaques do editor na pauta**: `data/pauta/destaques.json` lista temas em acompanhamento (`termo`, `ate`, `bonus`). Assunto que cita o termo soma o bônus na nota e sai com `destaque` no JSON e no corpo do PR, e item que cita o termo nunca cai no corte de 80 itens enviados à IA (em 21/09 o único item do Jev tinha peso 1 e foi cortado antes do agrupamento). Motivo: a nota premia laboratório com tráfego no roteador, e um entrante sem volume, como o Jev da TypeSafe em 18/09, ficava fora dos três primeiros mesmo sendo a notícia mais relevante da janela.

### Alterado

- **`/labs` mais curta**: o cartão mostra três itens e guarda o resto em "Mais N"; a linha do tempo abre com 20 movimentos, filtra por tipo (modelo, preço, desativação, API, app) e mostra os anteriores num clique, só com CSS (`:has`), sem JavaScript. A página caiu de cerca de 10,4 mil para 7,5 mil pixels de altura no desktop.

- **Radar, cartão "Notícia × dado" em coluna única**: a notícia fica em cima e o dado vira uma faixa compacta embaixo (laboratório, share de tokens, share de gasto, modelo mais usado), no lugar da coluna lateral que ocupava 43% do cartão para dois números e ficava vazia quando o assunto não tinha laboratório medido. Fontes em uma linha só (data, veículo e pontos no Hacker News, com o título completo no `title` do link). Só a primeira notícia é destaque, com título maior e filete na cor de destaque; um rótulo por cartão. A grade de eventos de dado usa `auto-fit`, então evento sozinho ocupa a largura toda em vez de meio cartão com buraco ao lado.

- **Pauta na segunda, na quarta e na sexta**, em vez de todo dia. A coleta passa a cobrir o período desde a edição anterior (54 horas na quarta e na sexta, 78 na segunda, `--janela` para forçar outro valor), e a edição nova fecha a anterior que ficou sem merge, no lugar da regra de 48 horas: com duas pautas abertas ao mesmo tempo, a segunda repetia a primeira, porque o filtro de repetição só lê pautas já mescladas.

### Corrigido

- **Atualização diária parada de 19/11 a 30/11/2026**: o runner passou a instalar o pandas 3.1.2, que recusa gravar `None` numa coluna numérica, e `fetch_models.py` quebrava depois da coleta do ranking, então nada era commitado. O ranking em si estava salvo: `fetch.py` sempre busca a partir do último dia gravado, e a primeira rodada que passar preenche de 18/11 em diante sem buraco. O catálogo agora grava coluna por coluna, com saída idêntica no pandas 2.3 e no 3.1, e o `requirements.txt` trava o pandas em `3.1.2` para que uma versão nova não mude o pipeline sem aviso.
- **Índices de código e de agentes apagados pela fonte**: desde o fim de novembro o catálogo traz `coding_index` e `agentic_index` nulos para todos os modelos. Nas colunas de benchmark (`aa_*`, `da_*`), valor vazio na fonte mantém o último conhecido em vez de apagar; valor novo sempre ganha. O catálogo bruto de cada dia segue arquivado em `data/catalogs/models/`.
- **Manchete "há 1 dias"**: `build_web.py` escrevia o plural fixo e o site mostrava "há 1 dia"; o e2e comparava os dois e barrou as pautas de 18, 20, 23, 25 e 27/11. O Python agora usa o mesmo plural do front, também em "1 modelo estreou".
- **Estreia afirmava pesos abertos pelo catálogo**: o `hugging_face_id` do catálogo do Hy4 aponta para `tencent/Hy4`, que não é público (a API do Hugging Face devolve 401). A notícia de estreia só fala em pesos abertos quando a API confirma o repositório público (`hf_publico`). Corrigido antes da primeira pauta com a regra.

- **Pautas de 26, 28 e 30/10 barradas por uma trava de cor (resgatadas em 01/11)**: `tests/engine.test.ts` exigia que as quatro cores de laboratório fossem dos quatro maiores em volume acumulado, e Tencent (208,2T), Z.ai (207,4T) e Google (207,3T) empataram no 4º lugar. Os commits do bot não rodam os Testes, então a quebra só aparecia no PR da pauta, que foi barrado três vezes. A checagem virou aviso (`::warning::`), disparado só quando um laboratório sem cor passa o menor com cor por mais de 10%; trocar cor é decisão de produto, não motivo para segurar publicação. As três pautas, aprovadas pelo editor, foram publicadas direto a partir dos PRs fechados: movimentos repetidos entre elas ficaram na primeira edição, e o assunto do prospecto do IPO da Anthropic em 28/10 perdeu a fonte da SEC, já publicada em 26/10, e ganhou título de desdobramento.

- **Movimento repetido por texto reescrito na fonte**: a DeepSeek reescreveu o começo da nota de 17/10, a MiniMax trocou o formato dos cartões (`[card]`, sem negrito) e um repositório novo no Hugging Face mudava o texto do lote do dia; nos três casos o id por texto mudou e o movimento voltava como novo (a pauta de 30/10 trouxe de volta o DeepSeek-V4.1-Flash-1017). Agora cada item pode ter `chaves` estáveis (endereço da nota da DeepSeek, um `hf:` por repositório, com lote parcialmente registrado voltando só com o repositório novo), movimento publicado tem uma segunda identidade por laboratório, dia e link específico (`chave_pub`, fora links genéricos como a página de notas inteira) e `limpar_md` tira marcadores de componente. `chaves_registradas` em `data/movimentos/inicial.json` migra 179 repositórios e 13 notas da DeepSeek vistos até 30/10.

- **Pauta de 16/10 barrada por empate**: dois modelos caíram exatamente −0,56 pp na semana e a lista `cairam` do `agora.json` saía numa ordem diferente a cada processo, porque `build_web.py` percorria um `set` (a ordem muda com o `PYTHONHASHSEED`). O teste "data/web bate com o pipeline" falhou no PR e o dia saiu só com o dado. O universo agora é ordenado e o desempate é pelo slug; o `data/web` sai igual com qualquer semente.

- **Título "English" nas notas da DeepSeek**: o mesmo endereço aparece em vários links da página, e o primeiro é o seletor de idioma, então a nota mais recente chegava à pauta com o título "English". O leitor (`movimentos.noticias_deepseek`), usado agora pela pauta e pelos movimentos, pula seletor e navegação e pega o h1 e o começo do texto da nota aberta.

- **Topo no celular**: abaixo de 420 px a busca encolhe até o ícone em vez de passar por cima dos links Radar e Labs.

- **Pauta de 23/10 barrada pelo feed em inglês**: o link do Tecnoblog traz palavras em português no endereço, e o e2e lia o endereço como texto vazado. A checagem do feed `/en` ignora URLs.

- **Acento no inglês da pauta**: a redação da IA pode trazer palavra emprestada com acento no texto em inglês ("cliché" na pauta de 05/10), e o e2e trata acento no `/en` como português que vazou. O texto em inglês passa por `en_ascii` antes de ser gravado; a pauta de 05/10 foi corrigida no arquivo.

- **Fontes da pauta que não traziam o essencial**: a coleta da Anthropic só aceitava links em `/news/`, mas lançamento de modelo mora na raiz do site (`/claude-sonnet-5-5`), então Opus 5.5 e Sonnet 5.5 só chegaram por tabela via Techmeme; agora entram pela fonte oficial, com peso 3. O Ars Technica lia o feed "Biz & IT", que quase não publica sobre IA e voltava vazio; passou a ler o feed principal com o mesmo filtro de assunto.

- **Pauta que para por limite de saída**: quando a resposta da IA para em `max_tokens`, a tentativa seguinte dobra o limite (16 mil, 32 mil, 64 mil), no lugar de repetir o mesmo pedido. Em 28/09 o agrupamento de 96 itens gastou os 16 mil tokens raciocinando nas três tentativas e a pauta não saiu. Tempo limite da chamada foi para 900 s e o do job para 45 minutos, para caber a resposta maior.

- **Pauta**: título vindo do Techmeme trazia a assinatura "(Autor / Veículo)" e, sem `charset` no cabeçalho do feed, chegava em latin-1 ("MarÃ­a"). A assinatura é cortada e a resposta sem charset é lida em UTF-8. O acento quebrado derrubou o e2e da página em inglês na pauta de 20/09, corrigida no arquivo.

### Adicionado

- **Fontes novas na pauta**: pesos novos de 16 laboratórios no Hugging Face (DeepSeek, Qwen, Z.ai, Moonshot, MiniMax, Tencent, Xiaomi, ByteDance e outros), sem quantizações e rascunhos; notas de lançamento da DeepSeek; NIST e Comissão Europeia; tramitação do PL 2338/2023 na Câmara, sem as apensações de rotina; Simon Willison e Tecnoblog. O laboratório informado pela fonte entra no cruzamento mesmo que o agrupamento o omita. Termos de IA em português reconhecidos no filtro de tema.

### Corrigido

- **Pauta**: o resumo não comenta mais a própria fonte (a segunda pauta disse que "o site não deu mais detalhes", sem ter lido a matéria), fonte só com título vira uma frase só, e veículos que chegam só pelo domínio ganham nome legível (The Next Web, Wired, 404 Media e outros).
- **Pauta sem notícia repetida**: a coleta olha 30 horas e roda a cada 24, então matéria da véspera voltava. Agora link já publicado nas últimas 10 pautas sai antes da IA, e o agrupamento recebe os títulos já publicados e marca o assunto que é o mesmo fato sem desdobramento novo, que vai para os descartados do PR com a data em que saiu.
- **Notícia × dado**: cada assunto da pauta vira um bloco em duas colunas, a notícia à esquerda (o título abre a matéria original) e, à direita, o painel "O que o dado diz" com share de tokens, share de gasto e o modelo mais usado de cada laboratório citado, com link para a página dele. Nas mudanças do dado, o título deixou de abrir a página do modelo; o link agora é explícito ("Ver … no Model Season").
- **Radar**: o cartão de destaque usava a classe `top`, a mesma do cabeçalho fixo, e grudava no alto da página por cima do topo. Renomeado para `rd-destaque`, com checagem no e2e. Frases de preço mais curtas, com casas decimais iguais nos dois lados da variação e data sem o ano; títulos sem sublinhado fixo e o quadro "O que o dado diz" mais leve nos cartões menores.
- **Pauta com data da fonte**: cada fonte guarda a data e a hora de publicação informadas pelo veículo, e cada assunto a primeira publicação entre as fontes (`publicado_em`). O site mostra a data em Brasília ao lado de cada fonte e no cabeçalho do assunto; o RSS e o corpo do PR também.
- **Pauta**: a primeira pauta real saiu com o português inteiro sem acento, porque os prompts estavam sem acento e o modelo espelhou. Prompts reescritos com acentuação, texto em português com palavra sem acento é recusado, o agrupamento separa fatos diferentes do mesmo tema e o resumo usa o artigo certo do veículo.
- **Pauta**: a etapa de redação ainda fixava 3 mil tokens de saída, e o modelo gastava tudo raciocinando. O limite agora tem piso de 16 mil em qualquer chamada.
- **Pauta**: resposta da IA sem JSON derrubava o run. O limite de saída subiu para 16 mil tokens (os modelos recentes podem raciocinar antes de responder e gastar o limite nisso), resposta sem JSON ganha até duas novas tentativas e o log registra tempo, motivo de parada e tokens de cada chamada. Servidor que não aceita conexão do runner (a API da Câmara, no segundo run) desiste na segunda tentativa, em vez de consumir três minutos.
- **Pauta**: a chamada à API deixou de enviar `temperature`, que os modelos recentes recusam com HTTP 400. Foi o que derrubou o primeiro run.

### Adicionado (continuação)

- **Em pauta, no Radar**: assuntos de fora do catálogo e do tráfego (lançamentos, preços, regulação, segurança, mercado), com fontes linkadas e o cruzamento com o share dos laboratórios citados. `pipeline/pauta.py` coleta 10 fontes sem IA, agrupa e classifica com IA em categorias fixas, calcula a nota por fórmula e redige os três primeiros em PT e EN com trava de números e de travessão, tratando o conteúdo das fontes como dado. `pauta.yml` roda às 07:00 de Brasília e abre um PR diário para aprovação; PR sem merge em 48 horas é fechado. O site junta `data/pauta/` no build, sem passar por `data/web`, para o PR nunca conflitar com os commits do bot. Checagens offline em `pipeline/test_pauta.py` e checagens da pauta no e2e.
- **Radar** (`/radar` e `/en/radar`): uma edição por dia com as mudanças do catálogo (modelo novo e removido, preço, desativação, raciocínio obrigatório, contexto, apelidos) e do tráfego (estreia, troca de líder, entrada no top 10, alta de 3 pp ou mais), cada uma cruzada com o share do modelo e do laboratório. Página por edição (`/radar/AAAA-MM-DD`), feed RSS por idioma, link no topo e chamada na home. `pipeline/news.py` grava edições imutáveis em `data/news/`; `build_web.py` gera o índice `data/web/radar.json`. Preço só entra quando o patamar novo se mantém por duas fotos e difere 10% ou mais do último patamar estável. Roda no `snapshots.yml`, com issue em caso de falha. Checagens offline em `pipeline/test_news.py` e 32 checagens novas no e2e.
- **Versão em inglês** em `/en`, com todas as páginas, painéis do "?", filtros, tooltips, rótulos de eixo e textos gerados por regra. Português continua na raiz sem nenhuma URL alterada; `/pt/...` redireciona para a raiz e o 404 sai no idioma certo. Seletor PT/EN no topo preserva recorte e âncora. `hreflang` nos dois sentidos, sitemap com as duas línguas e card social próprio (`og-en.png`). Arquitetura e glossário em `docs/i18n.md`.
- **Formatação por idioma** (`lib/format.ts`, `formatadores(lang)`): vírgula e ponto decimal, `US$ 3,00` e `$3.00`, `1,2 mi` e `1.2M`, `08 set 26` e `Sep 8, 2026`, ordinal `15º` e `15th`. O português é comparado, saída por saída, com a foto da formatação da v1 (`tests/format.test.ts`).
- **Rótulos do dado por idioma** (`lib/rotulos.ts`): origem, licença, cobrança, faixas, famílias, tarefas, categorias de app e países. A chave do dado não muda; o teste falha se o `data.json` trouxer valor sem rótulo em inglês.
- Conteúdo editorial em `content/*/en`, com paridade exigida pelo `scripts/conteudo.mjs` (mesmos gráficos, tipos e indicadores) e recusa de marca de português no inglês.

### Alterado

- **Estreias na home cobrem 30 dias.** O card "Estrearam nos últimos 7 dias" virou "Estrearam nos últimos 30 dias", ordenado pelo share dos últimos sete dias e com a posição no ranking. Um lançamento de volume baixo, como o GPT-6 Astra (27º, 0,6%), sumia da home uma semana depois de estrear e parecia falha do dado. O pipeline publica `estreias_30d` em `data/web/agora.json`; a lista de 7 dias continua alimentando o termômetro e a manchete.
- "O que mudou" não repete na estreia o mesmo modelo já citado como maior alta da semana.
- O pipeline passou a publicar os números da manchete e de "o que mudou" (campo `dados` em `data/web/agora.json`), e o motor passou a devolver os sinais da seção 14 como tipo e números. As frases são montadas no front, em cada idioma. Os textos em português do pipeline continuam no JSON como referência.
- Pequenas correções no português encontradas na revisão: plural de "1 modelo estreou", "1 tarefa", "1 modelo" nos turnos de sessão, concordância de "requisições classificadas" e de "nas últimas N semanas"; data de estreia em "o que mudou" agora formatada (`10 set 26`, antes `2026-09-10`); sinal de menos tipográfico nas variações em pp.
- **Google Analytics 4**, inerte até existir `NEXT_PUBLIC_GA_ID` na Vercel (só Production). Consent Mode com publicidade negada por padrão e aviso no rodapé quando ativo. Testado com e sem a variável: sem ela, nenhum script de terceiro é carregado e o e2e passa inteiro.
- **Foto diária do catálogo completo de modelos** (`/models?output_modalities=all`) em `data/catalogs/models/`. O `fetch_models.py` guarda só o preço de hoje e sobrescreve o de ontem; sem essa foto, o preço de cada dia se perde e o gasto histórico continua calculado com o preço atual. É a base da tabela de versões de preço do banco. Uma chamada pública por dia, sem consumir a cota da chave. Falha se a lista vier menor que o `total_count` ou abaixo de 250 modelos.

### Alterado (infraestrutura)

- **Retroativo de apps agendado todo dia** (`backfill.yml`, 08:00 UTC). Semana já gravada é pulada, então custa zero chamadas em seis dias e cinco no dia em que uma semana fecha. `rankings` segue sob demanda, porque cada execução regrava o histórico inteiro.
- **Autor dos commits do bot** passou a usar o e-mail da conta dona do repositório, mantendo `modelseason-bot` como nome exibido. A Vercel só cria deploy quando o autor do commit tem acesso ao projeto, e em repositório privado no plano Hobby isso significa ser o dono da conta. Sem essa troca, fechar o repositório pararia o deploy diário em silêncio, servindo build velho sem nenhum erro visível.

### Corrigido

- **Textos sobre raciocínio obrigatório**, nos dois idiomas. O indicador "Modalidade e raciocínio declarados" e o gráfico "Raciocínio" afirmavam que o catálogo não diz se o raciocínio é obrigatório. A foto diária de `/models` mostrou que diz: o bloco `reasoning` traz `mandatory`, `default_enabled`, `default_effort` e `supported_efforts`, e parte dos modelos do catálogo não deixa desligar o raciocínio. Os textos passaram a dizer o que de fato acontece, que a série usa só a presença do bloco e ainda junta obrigatório e opcional no mesmo grupo.

## [2.0.0] — 2026-09-11

A página foi reescrita em **Next.js 16, React 19 e TypeScript**, com D3 só para escala e geometria. O pipeline Python continua o mesmo e o site continua sem banco: tudo sai de arquivo versionado. O `index.html` monolítico da v1 (2.200 linhas de JavaScript) foi aposentado.

### Adicionado

- **Bloco "Agora"** com dado **diário** até o último dia publicado. A v1 mostrava a última semana fechada, com até dez dias de atraso. Manchete por regra, top 5 em 7 e 30 dias, quem subiu e caiu, estreias, idade do topo e termômetro. Gerado por `pipeline/build_web.py` em `data/web/agora.json`.
- **Líderes por critério**: seis destaques separando desempenho em avaliação (geral, programação, agentes), uso observado (uso e ganho de participação) e adequação a um cenário (opção econômica). Empate no valor publicado vira grupo de líderes.
- **O que mudou desde a semana passada**: até três mudanças, cada uma com evidência e o que observar, sem causa inventada.
- **Seção 01, Para que o mercado usa**, a partir do arquivo diário de `/classifications/task`.
- **Seção 05, Que carga o tráfego exige**: contexto, modalidade e raciocínio, filtráveis.
- **Seção 06, Onde os modelos são usados**: apps por categoria e custo mediano por sessão por harness.
- **Seção 09, Os três grandes**: Anthropic, OpenAI e Google em abas, com famílias de modelo para os três. Na v1 a seção era só da Anthropic.
- **Custo por tarefa resolvida**, com fronteira de eficiência, e **onde ficam os provedores** de inferência.
- **Página por modelo** em `/m/<slug>`: uma rota só, os 30 maiores pré-gerados e o resto renderizado no primeiro acesso e guardado em cache. Ficha, share semanal, finalidade, provedores e preços, avaliações e comparação com os maiores. Sitemap com todas.
- Busca de modelo no topo (atalho `/`), índice lateral, tema claro e escuro, recorte na URL.
- `pipeline/backfill.py` e o workflow manual `backfill.yml`, para retroagir o ranking por modalidade, contexto, categoria e tipo de linguagem, e o ranking semanal de apps.
- Testes: `tests/engine.test.ts` compara o motor da página com o pipeline; `tests/e2e.mjs` confere a página rodando (todo "?" com texto próprio, nenhum NaN, sem rolagem lateral em 400px, links de modelo, 404, sitemap).

### Mudou

- **As quatro cores de laboratório** passaram a ser dos quatro maiores em volume acumulado desde jan/2025 (DeepSeek, Google, Anthropic e OpenAI). A lista anterior dizia isso e não era verdade. Um teste falha quando a lista deixar de bater com o dado.
- Os textos de gráfico saíram do código para `content/`, validados no build: gráfico sem "o que não mostra" não vai ao ar.
- Fontes hospedadas no próprio site.
- Workflows nas versões das actions que rodam em Node 24 (`checkout@v5`, `setup-python@v6`, `setup-node@v5`, `github-script@v8`). O Node 20 sai dos runners do GitHub neste outono.

### Corrigido

- **Teste de reprodutibilidade do `data.json` falhava em qualquer dia diferente do último commit do bot.** O `as_of` é a data do relógio no build, então muda todo dia sem dado nenhum mudar. O teste agora compara todas as chaves menos essa. O defeito existia desde a v1 e apareceu no primeiro push feito num dia sem commit do bot.

- **Botão Voltar do navegador.** Depois de abrir a página de um modelo, Voltar mudava a URL e deixava o modelo na tela. O recorte do Histórico trocava a URL apagando o estado que o roteador guarda no histórico. Agora preserva, e Voltar devolve à home com o mesmo recorte e a mesma posição de rolagem. Teste de ponta a ponta cobre o caso.
- **Seleção de laboratório da seção 09 parecia texto, não botão.** Virou três cartões clicáveis com a cor do laboratório, o share, a variação na janela, a curva e as famílias, e o cartão escolhido aponta para o painel de baixo.

- **Run verde com três anotações de erro.** Os testes negativos do `test_snapshots.py` fazem o arquivador imprimir `::error::` de propósito, e o GitHub exibia cada um como falha. Os testes agora pausam os comandos de workflow enquanto rodam.

### Removido

- `public/index.html`, `public/vendor/`, `public/sitemap.xml`, `public/robots.txt` e os testes da v1 (`tests/e2e.js`, `tests/fuzz.js`).

### Limites conhecidos

- O gasto histórico ainda usa o preço de tabela de hoje para todo o passado. A correção depende do histórico de preços.
- Só existe uma foto de tarefas; a série de finalidade e os sinais de finalidade aparecem com o arquivo.
- Edição em inglês ainda não existe.

---

## [1.5.0] — 2026-09-10

### Adicionado

- **Arquivo diário das fontes sem histórico.** `pipeline/snapshots.py` grava a resposta bruta de `/classifications/task`, `/datasets/session-cost`, `/benchmarks`, `/models/{id}/endpoints` dos 50 maiores modelos e `/datasets/app-rankings` por categoria e subcategoria, em `data/*/AAAA-MM-DD.json.gz`. Quatro dessas fontes apagam o passado a cada atualização, então cada dia sem coleta era perdido para sempre. O arquivo leva a data da fonte no nome, nunca sobrescreve (revisão vira `.r2`) e deixa fora da comparação os campos de saúde de provedor, que mudam a cada minuto.
- Workflow próprio, `snapshots.yml`, às 07:15 UTC, separado do diário para que uma falha na coleta nova não afete a página. Abre issue com label `pipeline` quando alguma fonte falha e commita o que deu certo.
- **Cinco fontes públicas no arquivo diário**, sem consumir a cota da chave: `/providers` (país sede de cada provedor), `/endpoints/zdr` (endpoints com retenção zero de dados, de todos os modelos) e os catálogos de embeddings, imagem e vídeo, em `data/providers/`, `data/zdr/` e `data/catalogs/`.
- `pipeline/test_snapshots.py`, com 34 checagens offline: nome pela data da fonte, paginação, orçamento de chamadas, chave fora dos arquivos, revisão sem sobrescrita, resposta vazia tratada como falha e tolerância a 429. Roda no workflow de testes.

### Corrigido

- **Revisão falsa em `apps`.** A primeira execução no Actions gravou um `.r2` em que só o `app_name` de 7 apps mudava, alternando entre apelidos do mesmo app, com posição, id e tokens idênticos. O nome saiu da comparação, e a comparação passou a usar o hash recalculado pela regra atual. O `.r2` já gravado continua no repositório, porque arquivo bruto não se apaga. O `.r2` de `sessions` do mesmo dia é revisão legítima: a fonte entregou dois cálculos da mesma janela.

---

## [1.4.0] — 2026-09-09

### Adicionado

- **Explicação própria para cada um dos 23 gráficos.** A correção anterior fez o painel abrir com o título certo, mas o conteúdo continuava sendo a definição genérica do indicador: clicar em "Share da Anthropic vs. concorrentes" e ler o verbete de "share de tokens" não explica aquele gráfico. Cada um passou a ter três blocos escritos para ele, **como ler** (o que é cada eixo, cada marca, cada modo), **a pergunta que responde** (a decisão que o gráfico apoia) e **o que não mostra** (o limite honesto, na cor de alerta). A definição formal do indicador continua abaixo, para quem quiser conferir a conta.
- O comparador ganhou o "?", que antes não tinha.
- Duas travas no `tests/e2e.js`: uma exige que todo "?" traga título, texto próprio de pelo menos 200 caracteres e o indicador correspondente; outra falha se dois gráficos exibirem a mesma explicação, que é como um mapa com entrada repetida volta a mostrar o texto errado com o título certo.

---

## [1.3.1] — 2026-09-09

### Corrigido

- **O "?" abria um verbete com outro nome.** O mapa de gráfico para indicador era um para um contra um glossário de 17 verbetes, então 19 dos 22 gráficos abriam um painel com título diferente do que foi clicado: "Tração contra capacidade" abria "Share de tokens". Agora o painel abre com o título **do gráfico** e mostra o conjunto de indicadores que aquele gráfico usa, com um caminho de volta para a lista completa. Verbete continua morando num lugar só: três gráficos falam de rotatividade do top 10 e o texto não é duplicado.
- **Painel sem formatação.** Os rótulos "o que é", "como é calculado" e "o que não conclui" ficavam colados no texto, lendo "o que éSe os pesos do modelo…". As regras de estilo estavam presas ao seletor da seção, e o conteúdo clonado no painel caía fora dele. O painel passou a herdar o mesmo bloco de estilo, e o rótulo virou linha própria, em maiúsculas, com o "o que não conclui" na cor de alerta.
- Três gráficos apontavam para o indicador errado por descuido do mapa: `anfam` para "Share de tokens" quando mostra volume absoluto, `board` e `mudou` sem o verbete que de fato explica o que está na tela.

---

## [1.3.0] — 2026-09-09

### Adicionado

- **Busca própria no comparador.** O `datalist` nativo só casa prefixo do valor, e como todo slug começa pelo laboratório, digitar "sonnet" não trazia nada e o campo parecia quebrado. A lista agora casa em qualquer posição, aceita várias palavras soltas, navega por teclado, mostra o share de cada modelo e avisa quando não há resultado.
- **O "?" de cada gráfico abre o painel de metodologia no verbete daquele indicador**, em vez de arrastar o leitor até o fim da página e devolvê-lo perdido. Escape fecha e devolve o foco ao ponto de origem.
- **A leitura do ciclo de vida nomeia os 10 modelos** que ela usa. Falar de "os 10 mais usados" sem dizer quais deixa o número inauditável.
- Sete travas novas no `tests/e2e.js`, entre elas a que falha se algum eixo de tempo não mostrar o ano e a que falha se o "?" rolar a página.

### Corrigido

- **Eixo de tempo sem ano.** O ano só aparecia em janeiro, então uma série de 20 meses exibia dois "fev" e dois "abr" sem distinção; em tela estreita janeiro nem virava marca e o ano sumia da tela inteira. Agora o ano entra na primeira marca e sempre que ele vira.
- **`US$ 0,450`** no comparador. O corte de zero sobrando rodava depois da troca de ponto por vírgula, então a expressão procurava um ponto que já não existia. Acima de um dólar o preço passa a ter sempre duas casas.
- **"Mix Anthropic na última semana"** virou "na semana de 31 ago 26". Com o cabeçalho dizendo que os dados vão até ontem, "última semana" era ambíguo e não dava para conferir.
- **Ordenação por "Lançamento"** renomeada para "Estreia", com a ressalva de que é a primeira aparição no ranking e não a data de lançamento: modelos que já existiam quando a série começa aparecem todos na primeira semana.

---

## [1.2.0] — 2026-09-09

### Adicionado

- **Botão "Como ler esta página"** no topo à direita, abrindo um painel lateral com os 17 indicadores documentados. O conteúdo não é duplicado: é clonado da seção 12 na primeira abertura, então existe uma fonte de verdade só. Fecha com Escape ou clique fora, prende o foco enquanto aberto e devolve o foco ao botão.
- **Selo de variação nos tiles.** O número grande é sempre a última semana, que está em toda janela, então trocar a janela quase não mudava o que se via. Agora cada tile mostra ao lado quanto aquilo variou dentro da janela escolhida.
- **Rótulo de período dinâmico.** A palavra "semanal" e o cabeçalho "Semana" viraram elementos marcados com `data-per`, trocados num lugar só quando o agrupamento muda para mês. Rótulo novo nasce correto.
- Quatro travas novas no `tests/e2e.js`, entre elas a que falha se qualquer número aparecer na tela com ponto decimal, e a que falha se um gráfico continuar rotulado como semanal no modo mensal.

### Corrigido

- **Números em inglês espalhados pela página.** O eixo do gráfico principal mostrava `0.00T`, a leitura do ciclo de vida dizia `8.79 semanas`, e havia `2.5`, `0.11` e `53.4` em tabelas, tooltips e eixos. A correção estrutural está no helper `table()`, que agora formata qualquer célula numérica, e no `fmtNum`, usado por todos os rótulos de eixo. Tabela nova já nasce em português.
- **Concordância** em "do último semana", que aparecia na barra de filtros no modo semanal.
- **Cor com juízo de valor nos tiles.** A linha de apoio era verde fixo para China e pesos abertos, vermelha fixa para Anthropic e concentração. Isso é torcida, não dado. O selo agora usa seta para direção e cor neutra, e o leitor decide se aquilo é bom para ele.
- Painel lateral com `display:flex` sobrescrevendo o atributo `hidden`, o que o deixava invisível mas ainda interceptando cliques na página inteira.

---

## [1.1.0] — 2026-09-09

### Adicionado

- **Seção "Sinais da temporada".** Duas partes. *Achados* aplica cinco regras de anomalia sobre o recorte visível, sem curadoria manual: aceleração acima de dois desvios da própria oscilação, modelo ganhando share apesar de custar acima da mediana, sobrevivente no top 10 muito além da idade mediana do topo, inversão da tendência de concentração, e descolamento entre pesos abertos e China. *Se o ritmo atual se mantiver* estende a inclinação observada por mínimos quadrados, com aviso explícito de que não é previsão.
- **`tests/e2e.js`** ganhou seis verificações sobre a seção nova, entre elas a de que a janela muda a base do estimador e a de que nenhuma linha publica taxa que arredonda para zero.

### Corrigido

- **A janela passou a fazer parte do dado, não do desenho.** Os painéis de leitura repetiam o mesmo texto em todas as janelas porque cada gráfico recortava a série por conta própria e os textos liam a série inteira. Agora `W`, `N` e `SERIES` já saem recortados, e o índice 0 é o início da janela para todo mundo. É uma correção estrutural: painel novo nasce correto sem precisar lembrar da regra.
- **A projeção ignorava a janela.** A base do estimador era fixa em oito períodos, então "tudo", "52", "26" e "13" produziam a mesma reta até a casa decimal, e o chip de janela não mudava nada naquele cartão. Base e horizonte passaram a sair da própria janela, com o horizonte limitado a um quarto do que foi observado.
- **Reta que fura o piso não publica mais o valor de chegada.** Extrapolar oito pontos por treze períodos levava qualquer série pequena a zero, e a página exibia "Anthropic 4,5% → 0,0%" como manchete, com a ressalva embaixo. Agora a informação publicada é o rompimento, em vermelho, com uma nota única explicando que ele é a prova de que a taxa não se sustenta.
- Linhas de projeção com taxa que arredondava para zero, exibindo "caindo 0,0pp por semana".
- Gráfico de idade gerando NaN na janela de quatro semanas. A censura dos primeiros doze pontos vivia no desenho, com índice absoluto, e não sobrevivia ao recorte.
- Leituras que citavam laboratório por nome fixo e quebravam a página quando o filtro removia aquele laboratório.
- Legendas dos gráficos passaram a ser clicáveis, com estado de série oculta e botão de restaurar.
- Busca digitável e ordem alfabética no comparador de modelos; barras e linhas ordenadas por valor.

---

## [1.0.0] — 2026-09-09

### Adicionado

- **O mapa da temporada.** Os 19 laboratórios com volume posicionados por percentil: tração no eixo vertical, capacidade no horizontal, com rastro de onde cada um dos oito maiores estava doze semanas antes. Quatro quadrantes: Líderes, Desafiantes, Promessas e Nichados. Dois modos de eixo horizontal, capacidade declarada e Índice de Inteligência, e pesos ajustáveis pelo leitor.
- **Granularidade semanal ou mensal**, e janelas de tudo, ano corrente, 52, 26, 13 e 4 semanas.
- **Seção "Como ler cada indicador"**, com 16 indicadores documentados. Cada um responde o que é, como é calculado, e o que **não** conclui.
- **`tests/fuzz.js`**, varredura que aplica cada opção de filtro isolada, todos os pares entre dimensões e recortes degenerados, e falha em erro de JavaScript, número inválido, gráfico em branco ou painel vazio.
- Atalho "pular para o conteúdo", marco `<main>`, `role="img"` e rótulo em todos os SVGs, `caption` nas tabelas.

### Corrigido

- Frase "0 de 0 modelos têm o índice" em nove recortes de filtro, encontrada pela varredura automática.
- Contraste de texto abaixo de 4,5:1 em `--ink-3` (3,79:1) e no acento (3,41:1) no tema claro.
- Eixo de meses colidindo em telas estreitas. A causa era `d3.timeMonth.every(n)`, que filtra por mês do ano e faz novembro e janeiro caírem colados na virada.

### Notas de método

Ao agrupar por mês, valores absolutos passam a ser a **média semanal do mês**, não a soma. Sem isso, um mês de cinco semanas apareceria 25% maior que um de quatro sem nada ter acontecido no mercado. Percentuais não mudam, porque share é razão de somas.

---

## [0.6.0] — 2026-09-09

### Adicionado

- **Seção "Para onde vai o dinheiro"**: gasto semanal estimado com faixa piso-teto, e share de tokens contra share do gasto por laboratório.
- **Seção "Qualidade contra adoção"**: dispersão do Índice de Inteligência contra share, com alternância para preço em escala logarítmica.
- **Seção "O que mudou esta semana"**: entradas e saídas do top 10, estreias no ranking e maiores variações de share em quatro semanas.
- **Comparador de dois modelos**, com onze atributos lado a lado e a curva de share dos dois.

### Corrigido

- Faixa piso-teto do gasto colapsada, porque a matriz só carregava o preço misto.
- Preço exibido como `US$ 1.251` para um dólar e vinte e cinco.
- Contexto exibido como `1.05M`, precisão que a diferença entre 1048576 e 1050000 não sustenta.

---

## [0.5.0] — 2026-09-09

### Adicionado

- **Motor de filtros**: cobrança, licença dos pesos, país-sede, faixa de preço, janela de contexto, modalidade e raciocínio. Todos os gráficos respondem ao mesmo recorte, e o estado vai para a URL.
- **Matriz modelo × semana** esparsa no `data.json`, 403 modelos e 85 semanas em cerca de 17 KB comprimidos. É o que torna filtro possível: sem os números por modelo, o navegador não consegue reagregar.
- **`pipeline/selftest.py`**, invariantes do `data.json`, no pipeline diário.
- **`tests/e2e.js`**, verificações em navegador real, incluindo a comparação entre o que a página calcula no cliente e o que o pipeline calculou em Python.
- **`.github/workflows/tests.yml`**, que também valida que o `data.json` commitado é exatamente o que o `build.py` gera a partir dos CSVs versionados.
- `window.MS`, ponto de inspeção público para auditar os números no console.

### Corrigido

- Linha `other` da fonte entrando no leaderboard como se fosse um modelo.
- `top5` com semântica divergente entre Python e JavaScript, 6,8 pontos percentuais de desvio numa semana.
- Fatia "Outros" contada duas vezes no gráfico por laboratório, 10,7 pontos percentuais faltando.
- Painéis de leitura com nome de laboratório escrito no código, que derrubavam a página inteira quando o filtro removia o laboratório do top 8.
- Multiplicador absurdo nos tiles sob filtro (`×66716 desde 06 jan 25`), quando a base de comparação era próxima de zero.

---

## [0.4.0] — 2026-09-09

### Adicionado

- **"A forma de uma temporada"**: 126 modelos alinhados na semana de estreia e normalizados pelo próprio pico, com mediana e faixa interquartil. Segunda visão em small multiples por trimestre de lançamento.
- **Legenda clicável** em todos os gráficos, para ligar e desligar séries.
- Layout para telas abaixo de 600px.

### Alterado

- **Paleta reduzida de oito para quatro cores categóricas.** Busca por script mostrou que quatro é o máximo que passa em todos os testes de daltonismo e de visão normal, nos temas claro e escuro. A quinta cor sempre viola algum piso, porque o tema escuro exige luminância numa faixa estreita.
- Gráfico da Anthropic passou a usar ênfase em tinta em vez de uma cor de categoria: o sujeito do gráfico não é um item da lista.

### Corrigido

- Paleta anterior falhava em `--pairs all`: verde escuro contra laranja com ΔE 3,2 sob protanopia, e vermelho contra laranja com ΔE 7,1 em visão normal.

---

## [0.3.0] — 2026-09-09

### Adicionado

- **`data/models_catalog.csv`**, catálogo acumulativo de 347 modelos com preço, contexto, data de lançamento, modalidade, pesos, raciocínio, Índice de Inteligência e Elo. Linhas nunca são removidas: modelo descontinuado some da API e levaria os metadados junto.
- **`pipeline/enrich.py`**, junção do ranking com o catálogo. Cobertura de 99,9% do volume da última semana.
- Dimensões novas no `data.json`: gasto estimado, preço efetivo, faixas de preço e contexto, modalidade, raciocínio, contexto mediano e qualidade cruzada com adoção.
- Guard de duplicatas no catálogo e de cobertura mínima de metadado.

### Corrigido

- Sufixo `:free` tratado como modelo distinto. É um endpoint gratuito do mesmo modelo, e sete modelos apareciam duplicados.
- `hugging_face_id` como string vazia contando como preenchido, inflando a cobertura de pesos abertos em 65%.
- Deduplicação de variantes dependente da ordenação da API.

---

## [0.2.0] — 2026-09-09

### Adicionado

- Domínio `modelseason.com` na Vercel, com DNS na Cloudflare, apex como primário e `www` redirecionando com 308.
- Card social gerado pelo pipeline a cada execução, com os números do dia.
- Tags Open Graph e Twitter, `robots.txt`, `sitemap.xml`, canonical e favicon.
- README orientado ao produto; conteúdo técnico movido para `docs/pipeline.md`.
- `LICENSE` separando MIT no código de CC BY 4.0 nos dados.

### Corrigido

- Atribuição ao OpenRouter fora do formato exigido pela licença. A frase canônica com `as_of` dinâmico passou a constar no rodapé.
- `daily_first` e `daily_last` saindo do dataframe já filtrado por semanas completas, fazendo a página anunciar dois dias a menos de cobertura do que o repositório publica.

---

## [0.1.0] — 2026-09-09

### Adicionado

- Estrutura do repositório, pipeline diário no GitHub Actions e deploy na Vercel.
- Guard de integridade com duplicatas, frescor em dois níveis e buracos catalogados.
- Alerta por issue do GitHub, com fechamento automático quando o pipeline volta a funcionar.
