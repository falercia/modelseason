# Model Season

### [modelseason.com](https://modelseason.com)

Para onde vai o tráfego de tokens dos modelos de linguagem, semana a semana. Quem cresce, quem perde, quanto tempo um modelo dura no topo.

Atualizado todo dia. Em português na raiz e em inglês em [modelseason.com/en](https://modelseason.com/en).

---

## A tese

Modelos têm temporadas.

Nenhum modelo sustenta liderança por mais de dois trimestres neste dataset. A cadência de lançamento acelerou a ponto de cada geração ser canibalizada pela seguinte antes de amadurecer, e a janela útil de uma versão encolheu para cerca de um trimestre.

A consequência prática, para quem decide qual modelo colocar em produção: o ativo durável não é a escolha do modelo, é o método de avaliar e trocar. Quem investe em prompt acoplado a um modelo específico está construindo sobre algo com meia-vida medida em semanas. Quem investe em suíte de avaliação, em camada de abstração e em processo de troca, capitaliza cada temporada nova.

Esta página existe para sustentar esse argumento com série histórica, não com opinião de thread.

## O que a página mostra

A página tem duas partes, separadas por um divisor explícito.

**Agora.** Fora do filtro, de propósito. O retrato do mercado no último dia publicado pela fonte, com dado diário, sem esperar a semana fechar: uma manchete gerada por regra, o top 5 em 7 e em 30 dias, quem subiu e quem caiu, estreias, idade do topo e um termômetro com volume, preço efetivo, concentração e share chinês. Logo abaixo, **líderes por critério**, com rótulos separados para desempenho em avaliação, uso observado e adequação a um cenário, e **o que mudou desde a semana passada**, com a evidência de cada mudança.

**Histórico.** Tudo responde à janela, ao agrupamento e aos filtros de modelo:

1. **Para que o mercado usa.** Share do volume por finalidade (código, dados, agentes, uso geral e 29 tarefas) e os modelos que lideram cada tarefa. A fonte não guarda passado; a série existe porque o site arquiva uma foto por dia desde 10/09/2026.
2. **Tamanho e concentração.** Volume semanal e share dos cinco maiores, com o HHI.
3. **Share por laboratório** e o top 15 da semana.
4. **Origem, licença e cobrança**, e onde ficam os provedores que servem os modelos.
5. **Que carga o tráfego exige.** Janela de contexto, modalidade e raciocínio ao longo do tempo.
6. **Onde os modelos são usados.** Top apps por categoria e custo mediano por sessão em cada harness.
7. **Para onde vai o dinheiro.** Gasto estimado com faixa piso e teto, e share de tokens contra share do gasto.
8. **Qualidade contra adoção**, e custo por tarefa resolvida nas avaliações da fonte, com a fronteira de eficiência.
9. **Os três grandes: Anthropic, OpenAI e Google**, em abas: share contra concorrentes, volume por família de modelo e permanência no top 10.
10. **Ciclo de vida.** Rotatividade e idade do top 10, tempo até o pico, meia-vida e a forma de uma temporada. É a seção que sustenta a tese.
11. **O que mudou** em quatro semanas.
12. **Comparador** de dois modelos.
13. **O mapa da temporada**, com pesos ajustáveis.
14. **Sinais.** Achados por regra e extrapolação condicional, que não é previsão. O cartão de finalidade compara a foto de tarefas de hoje com a mais recente a sete dias ou mais de distância (`mercado.tarefas.comparacao`): tarefa que mais ganhou e mais perdeu share, e o modelo que mais avançou na que ganhou.
15. **Como ler cada indicador.**

Todo cartão tem um "?" com como ler, a pergunta que responde e o que **não** mostra. Todo gráfico temporal abre em tabela.

**Placar dos laboratórios.** Logo abaixo do Agora, um cartão para cada um dos dez laboratórios acompanhados (os três pagos dos EUA e os sete chineses que mais pesam no tráfego) com share de tokens e de gasto estimado da última semana completa, a variação em quatro semanas e a última novidade (nota de versão ou notícia de lançamento do Radar). Leva a [modelseason.com/labs](https://modelseason.com/labs).

**Página de modelo.** Cada modelo tem uma URL própria, `/m/<laboratório>/<modelo>`, com ficha, share semanal, para que ele é usado, onde rodar e a que preço, avaliações e a comparação com os maiores proprietários e de pesos abertos.

**Filtros.** Cobrança, licença dos pesos, país-sede do laboratório, faixa de preço, janela de contexto, modalidade e raciocínio. **Janela:** tudo, 52, 26, 13 ou 4 semanas, por semana ou por mês. Ao agrupar por mês, valores absolutos viram média semanal do mês. O recorte vai para a URL e pode ser compartilhado por link.

Com filtro ativo, os percentuais passam a ser calculados dentro do recorte, e a página diz quanto do volume ficou de fora.

## O que os dados já mostram

Números da semana de 31/08/2026, contra a primeira semana da série, 06/01/2025. A página tem sempre o número atual.

| | Jan 2025 | Ago 2026 |
|---|---|---|
| Volume semanal | 0,5T tokens | **115T** |
| Share dos 5 maiores modelos | 66,1% | **49,8%** |
| HHI | 1447 | **700** |
| Laboratórios chineses | 6,1% | **61,3%** |
| Pesos abertos | 23,2% | **65,7%** |
| Tráfego em endpoints gratuitos | 0,9% | **11,4%** |
| Anthropic | 48,1% | **4,5%** |

Quatro leituras que esses números permitem, e uma armadilha.

**O mercado desconcentrou enquanto crescia.** O HHI caiu de 1447 para 700, ou seja, saiu de "moderadamente concentrado" para "não concentrado" na escala antitruste convencional. Isso aconteceu com o volume total multiplicando por 231. Crescimento e pulverização vieram juntos.

**A virada de origem foi mais rápida do que qualquer narrativa acompanhou.** Laboratórios chineses saíram de 6% para 61% do tráfego em vinte meses. A curva de pesos abertos anda quase colada nessa, porque a maioria dos pesos abertos relevantes hoje é chinesa. São o mesmo fenômeno visto de dois ângulos, não duas tendências independentes.

**O topo é temporário por construção.** A cada quatro semanas, em torno de quatro ou cinco dos dez modelos mais usados são novos na lista. A idade mediana do top 10 gira em torno de seis semanas desde a estreia no ranking.

**Um em cada nove tokens é subsidiado.** O tráfego em endpoints gratuitos saiu de 1% para 11%. Parte relevante do crescimento agregado é demanda que ainda não foi testada contra preço.

**A armadilha.** O share da Anthropic caiu de 48% para 4,5%, mas em tokens absolutos o volume dela multiplicou por cerca de dezoito no mesmo período. O share caiu porque o denominador explodiu, não porque o uso encolheu. Ler share sem ler o absoluto produz a conclusão errada, e este é o exemplo mais limpo disso na série.

## Como ler estes dados

O que está aqui é share de **tokens**, não de receita, e vem de uma fonte com viés conhecido.

O OpenRouter concentra tráfego de desenvolvedores, agentes de código, roleplay e uso sensível a preço. Não representa consumo enterprise direto via API dos laboratórios, nem via Bedrock ou Vertex. Isso não invalida o retrato, delimita ele. Para acompanhar movimento de mercado em alta frequência, é o melhor sinal público disponível. Para dimensionar receita de laboratório, não serve.

Três limites que valem para qualquer número da página:

- A linha `other` agrega o volume fora do top 50 diário. Modelos que oscilam na fronteira do top 50 aparecem subcontados.
- Só semanas completas entram nos gráficos. Os dias 15/06/2025 e 15/07/2025 nunca foram publicados pela fonte, então as duas semanas que os contêm ficam de fora.
- Origem e licença dos pesos são atribuídas por laboratório e por padrão de nome. Casos ambíguos existem e estão listados no rodapé da página. Correção aqui é o tipo de contribuição mais útil: abra uma issue com o slug do modelo e a fonte.

## Radar

Em [modelseason.com/radar](https://modelseason.com/radar) sai uma edição por dia com o que mudou: modelo que entrou ou saiu do catálogo, preço que mudou de patamar, desativação anunciada, raciocínio que virou obrigatório, janela de contexto, apelido que passou a apontar para outro modelo, estreia no tráfego, troca de liderança e entrada no top 10. Cada fato vem com o que o histórico de uso diz sobre o modelo e o laboratório. Português e inglês, com feed RSS em `/radar/feed.xml` e `/en/radar/feed.xml`.

A parte do dado é gerada por regra (`pipeline/news.py`), sem texto escrito por IA, e gravada uma única vez em `data/news/AAAA-MM-DD.json`.

**Em pauta.** Na segunda, na quarta e na sexta, `pipeline/pauta.py` lê fontes externas (blogs da OpenAI, do Google e da Anthropic, notas de lançamento da DeepSeek, pesos novos de 16 laboratórios no Hugging Face, entre eles os chineses que lideram o tráfego, NIST, Comissão Europeia, a tramitação do PL 2338/2023 na Câmara, TechCrunch, MIT Technology Review, The Verge, Ars Technica, Simon Willison, Tecnoblog, South China Morning Post, TechNode, Techmeme e Hacker News), agrupa por assunto com IA e dá nota por fórmula: peso das fontes, pontos no Hacker News, categoria e share dos laboratórios citados. Os três assuntos de maior nota ganham resumo em português e inglês escrito só com o que as fontes publicaram, e número que não está nas fontes derruba o texto. A coleta cobre o período desde a edição anterior (54 horas na quarta e na sexta, 78 na segunda). O workflow `pauta.yml` abre um PR com `data/pauta/AAAA-MM-DD.json`, e só o merge publica. Antes do PR, um **editor automático** faz o papel de quem revisaria: barra fonte única sem reputação (sem fonte primária, sem veículo reconhecido e sem um segundo site), põe no máximo dois assuntos do mesmo laboratório, recusa resumo raso e passa os escolhidos por uma segunda chamada de IA, a revisora, que lê a página original e confere fato, acusação, atribuição à fonte primária, substância e repetição, devolvendo ok, correção ou retirada. Correção passa pelas mesmas travas da redação, e assunto retirado é reposto pelo seguinte da fila. Com a pauta aprovada, o PR sai com a etiqueta `editor-ok` e o `automerge.yml` mescla sozinho quando os Testes do PR passam; a etiqueta `segurar` impede. Se a revisora não responder ou nada for aprovado, o PR espera merge manual. `PAUTA_EDITOR=0` desliga o editor. Os avisos chegam por e-mail do GitHub: o `github-actions[bot]` comenta no PR mencionando o dono quando a pauta é publicada, quando o editor não aprova ou quando os Testes falham, e a issue de falha da pauta também o menciona. Na publicação, o título do PR vira "Publicada: Pauta do Radar AAAA-MM-DD", para o e-mail chegar com assunto próprio, e o comentário traz o que saiu: notícias, movimentos dos laboratórios e o resumo do editor (`pipeline/aviso.py`, só biblioteca padrão, com o JSON lido do commit testado e o código da `main`). Se o resumo falhar, o aviso sai com a linha simples. O comentário é do bot, e não do token do dono, porque o GitHub não avisa ninguém do que a própria pessoa fez. Ao abrir a edição nova, a anterior que ficou sem merge é fechada, então há uma pauta aberta por vez. Preço só vira notícia quando o novo valor se mantém por duas fotos, para não publicar oscilação de roteamento. A ordem segue uma fórmula fixa de relevância, declarada no próprio código. `data/pauta/destaques.json` lista temas que o editor está acompanhando (`termo`, `ate`, `bonus` opcional): assunto que cita o termo ganha o bônus na nota e sai marcado como destaque no JSON e no PR. Item que cita um destaque nunca cai no corte de itens enviados à IA. É um empurrão na ordem, não um furo nas travas: categoria, repetição e conferência de números continuam valendo.

**Estreia no top 5 é pauta obrigatória.** O próprio dado vira fonte (`fonte` = `dado`, veículo OpenRouter, link da página do modelo): modelo que estreou no ranking diário de tokens nos últimos 10 dias e chegou ao top 5, sem ter sido citado em assunto ou movimento das últimas três semanas, entra na pauta como item com posição de estreia, melhor posição, posição e tokens do último dia, preço e contexto do catálogo (`estreias_top`, `item_estreia`, `ja_coberta`). Pesos abertos só entram no texto quando a API do Hugging Face confirma o repositório público (`hf_publico`): o `hugging_face_id` do catálogo não prova nada, e o `tencent/Hy4` estava lá sem ser público. O item sempre vai para a IA, vira assunto sozinho se ela não o agrupar e soma 30 na nota, o que o põe na frente de qualquer nota da fórmula; o assunto sai com `estreia` no JSON e marcado no PR. As travas seguem valendo: link já publicado, repetição reconhecida pela IA, número só do trecho e a revisora do editor. Caso que motivou a regra: o Tencent Hy4 estreou em 4º em 04/11/2026, foi o 2º modelo mais usado a partir do dia seguinte e não saiu em nenhuma pauta. Dado ausente ou quebrado não derruba a pauta: a fonte `dado` aparece com falha no PR.

## Laboratórios

Em [modelseason.com/labs](https://modelseason.com/labs) fica o placar de dez laboratórios e o que cada um registrou nas próprias notas de versão. Entram os três pagos dos EUA (Anthropic, OpenAI e Google) e os sete chineses que mais pesam no tráfego: os cinco maiores em 90 dias (DeepSeek, Z.ai, Tencent, Xiaomi e MiniMax) mais Moonshot (Kimi) e Qwen (Alibaba). A lista é revista a cada trimestre pelo dado e mora em `pipeline/movimentos.py` (`LABS`).

**Placar.** `build_web.py` (`construir_labs`) grava `data/web/labs.json`: share de tokens e de gasto estimado por semana completa nas últimas 13, com a mesma conta da faixa "O dado" do Radar (tráfego com modelo identificado, gasto pelo preço misto do catálogo), o modelo mais usado de cada laboratório e os totais dos três pagos dos EUA e de todos os laboratórios chineses.

**Movimentos.** `pipeline/movimentos.py` lê as notas oficiais: release notes da Claude Platform, changelog da API da OpenAI, changelog da Gemini API e notas do app Gemini, notas da API da DeepSeek, release notes da Z.ai e da MiniMax, changelog da plataforma Kimi, tabela de lançamentos do Model Studio (só Qwen) e pesos novos no Hugging Face (a única fonte oficial legível por robô da Tencent e da Xiaomi). As release notes do ChatGPT recusam leitura automática (HTTP 403), então a OpenAI aparece pelo changelog da API. Quem escreve é só a pauta, na segunda, na quarta e na sexta: coleta olhando 14 dias para trás, tira o que já foi publicado ou ignorado em pauta anterior e manda o resto à IA, que decide o que é relevante para quem escolhe modelo e escreve título, versão simples e versão técnica em português e inglês. As travas são as da pauta: número que não está no trecho oficial derruba o texto, sem travessão, português com acento, inglês sem acento. No máximo três movimentos por laboratório por edição. Os movimentos vão no próprio `data/pauta/AAAA-MM-DD.json` (`movimentos`, `movimentos_ignorados`, `fontes_movimentos`) e aparecem no Radar, num bloco separado das notícias, e em `/labs`. Edição sem notícia aprovada mas com movimento que passou nas travas também publica sozinha. Falha nos movimentos nunca derruba a pauta: a edição sai sem o bloco, com o motivo no JSON e no PR. `data/movimentos/inicial.json` é o registro inicial, montado em 24/10/2026 com as mesmas regras, para a página estrear com conteúdo e a primeira pauta não republicar o que já estava lá.

Identidade de um movimento: o id vem do texto, mas fonte que reescreve nota antiga não pode trazê-la de volta. Por isso o item pode carregar `chaves` estáveis (endereço da nota na DeepSeek, um `hf:` por repositório no Hugging Face) e todo movimento publicado tem uma segunda identidade por laboratório, dia e link específico. `chaves_registradas` no registro inicial guarda o que foi visto antes dessas chaves existirem.

**Cartões.** Cada laboratório tem um cartão com placar, gráfico de 13 semanas, modelo mais usado, estreias no ranking e as novidades. Novidade é movimento oficial ou notícia de lançamento ou de preço do Radar que cita o laboratório (`lib/itens-labs.ts`): nem todo lançamento sai na nota de versão, e o Kimi K3.1 Pro só saiu no blog da Moonshot. A notícia que repete um movimento de modelo ou preço, ou outra notícia do mesmo lançamento, fica de fora (versão e palavra própria em comum no título em inglês, a até sete dias). O cartão mostra três novidades e guarda até sete em "Mais N", e diz a data da última e há quantos dias, contados até a última coleta (`diaReferencia` em `lib/data.ts`).

**Estreias, o efeito do lançamento.** `build_web.estreias_ranking` lê só o tráfego: modelos (variantes `:free` somadas) cuja primeira aparição no ranking diário, top 50, caiu nos últimos 42 dias, com a posição de estreia, a do último dia, a melhor e os dias até o top 10. Quem saiu do ranking sem passar do 20º é ruído e fica de fora; no máximo cinco por laboratório. No gráfico do cartão, um traço vertical marca a semana de cada lançamento (movimento de modelo ou notícia de lançamento).

**Linha do tempo.** Todos os movimentos das notas de versão, até 80, com filtro por tipo e os 20 mais novos à vista na vista "Todos". O filtro é CSS puro (`:has`); navegador sem `:has` mostra tudo.

`/labs/movimentos.json` entrega placar e movimentos em JSON, nos dois idiomas, e é a fonte do e-mail "Radar IA". Teste rápido da coleta, sem chave: `python3 pipeline/pauta.py --so-movimentos`.

## Os dados

`data/rankings_daily.csv` guarda o histórico bruto diário desde 01/01/2025, uma linha por dia e modelo, versionado a cada atualização. Mais de 31 mil linhas, crescendo todo dia. O dicionário de colunas está em [`data/README.md`](data/README.md).

Desde 10/09/2026, o repositório também arquiva uma foto diária das fontes que não guardam passado: para que a IA está sendo usada, custo por sessão em cada harness, benchmarks, preço por provedor, ranking de apps, país sede de cada provedor, oferta de retenção zero de dados, os catálogos de embeddings, imagem e vídeo e, desde 12/09/2026, o catálogo completo de modelos com preço, que vira o histórico de preço de cada modelo. Nenhuma delas tem histórico na origem, então essa série só existe aqui.

Em `data/backfill/` fica o passado das séries que a fonte ainda entrega com data: o ranking diário por modalidade, faixa de contexto, categoria de uso e tipo de linguagem, e o ranking semanal de apps desde janeiro de 2025. O ranking de apps é completado sozinho todo dia, gravando cada semana assim que ela fecha.

O catálogo de modelos (`data/models_catalog.csv`) é o estado atual de cada modelo, sobrescrito todo dia. Nas colunas de benchmark de terceiros, valor que some da fonte mantém o último conhecido. As versões do pipeline Python ficam travadas em `pipeline/requirements.txt`: atualizar o pandas é decisão, não efeito colateral.

Use à vontade, inclusive comercialmente. A licença exige apenas atribuição.

## Idiomas

O site é publicado em português, na raiz, e em inglês, em `/en`, com as mesmas páginas, os mesmos números e o seletor PT/EN no topo levando ao mesmo lugar no outro idioma. Nenhuma URL anterior ao inglês mudou. Números, moeda e datas seguem a convenção de cada idioma (`US$ 3,00` e `08 set 26`; `$3.00` e `Sep 8, 2026`), e o português é travado por teste contra a formatação da v1. Arquitetura, convenções e glossário em [`docs/i18n.md`](docs/i18n.md).

## Privacidade

A página não tem login, cookie próprio nem anúncio. Quando a variável `NEXT_PUBLIC_GA_ID` está configurada na Vercel, carrega o Google Analytics 4 para contar visitas e ver quais seções são lidas, com todos os sinais de publicidade negados, e o rodapé avisa. Detalhes em [`docs/pipeline.md`](docs/pipeline.md#google-analytics).

## Fonte e licença

Os dados vêm do endpoint público `rankings-daily` do [OpenRouter](https://openrouter.ai/rankings) e estão sob [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Ao republicar ou citar, a atribuição exigida é:

> Source: OpenRouter (openrouter.ai/rankings), as of {data}.

O campo `as_of` acompanha cada versão do dataset e aparece no rodapé da página.

**Model Season não é afiliado ao OpenRouter.** É um projeto independente de [Fabio Garcia](https://github.com/falercia).

O código deste repositório está sob [MIT](LICENSE). A licença dos dados é a do parágrafo acima, e vale mesmo para quem usar só o CSV.

---

Histórico de mudanças: [`CHANGELOG.md`](CHANGELOG.md). Detalhes de pipeline, front, operação e contribuição: [`docs/pipeline.md`](docs/pipeline.md).
