---
name: "pncp-precos"
description: "Pesquisar preços no PNCP (pncp.gov.br) por HTTP com Python, sem login nem chave: preços unitários homologados de itens de contratações públicas, com filtros de UF, esfera, modalidade e período, swarm de subagentes, planilha de amostras e memorial para o Orçamento Estimado. Usar quando o pedido citar PNCP, para complementar ou conferir a cesta do Banco de Preços, quando a conta do Banco de Preços estiver ocupada ou fora do ar, ou para consultar itens e resultados de uma contratação do PNCP. Sem menção ao PNCP, a skill banco-de-precos é a principal."
---

# PNCP — pesquisa de preços por HTTP

Contém regras de operação, receitas validadas, o cliente Python (`pncp.py`), o consolidador (`consolidar.py`) e o protocolo dos pesquisadores. Os dados do PNCP são públicos: a skill não pede login nem configuração e funciona desde o primeiro uso. Não depende de pasta do usuário nem de outra skill: tudo é extraído daqui a cada sessão. O corpo descreve o estado atual do conhecimento; a história fica só no Registro de mudanças.

O PNCP publica, em endpoints JSON abertos (os mesmos que a página consome), as contratações, seus itens e o resultado de cada item: valor unitário homologado, quantidade, fornecedor e data. Não há login, chave, cookie nem sessão; tudo é leitura.

**Lugar no fluxo de trabalho:** a pesquisa produz a planilha de amostras (`.xlsx`) e o memorial (`.md`), que servem de base ao **Orçamento Estimado** no SISLOG (skill sislog); a assinatura é no SEI (skill sei-goias). Os preços do PNCP são contratações similares da Administração Pública (art. 5º, II, da IN SEGES/ME nº 65/2021; no Estado, Decreto nº 9.900/2021) e podem compor a mesma cesta dos preços do Banco de Preços (skill banco-de-precos). Como o Banco de Preços agrega também o PNCP, ao juntar as duas fontes conferir duplicidade pela contratação (órgão, número, item e fornecedor).

## 1. Regras de ouro

1. **A busca do portal acha a contratação, não o item.** O termo é procurado no objeto da contratação; o item certo é filtrado depois, na lista de itens, por expressões regulares (`--inc`, `--exc`). Sem `--inc`, o cliente exige que todas as palavras do primeiro termo apareçam na descrição do item.
2. **Filtro por palavra não garante similaridade.** No teste de validação passaram monitor "de 21 a 24 polegadas", monitor com webcam, switch PoE e de camada 3 e nobreak senoidal. Todo preço que entra na cesta tem a descrição lida contra a especificação (protocolo do Anexo B), com a compatibilidade registrada em uma linha.
3. **O objeto não precisa ser idêntico, basta ser semelhante** (regra do usuário). Se faltarem amostras, ampliar com outros termos, sinônimos e itens semelhantes antes de aceitar cesta com menos de 3 preços. Em serviços cujo preço depende do padrão (alimentação, hospedagem, eventos), definir com o usuário o nível buscado antes de pesquisar; quando o alvo é alto padrão, só entra o registro cuja descrição comprova o padrão, o padrão comum é descartado, preço alto não é motivo de exclusão, o saneamento da regra 8 não se aplica (`consolidar.py --sem-saneamento`) e a abrangência costuma ter de ser nacional (25/11/2026).
4. **Mínimo de 3 preços por item; meta de 10.** Procurar ao menos 5: abaixo disso o box plot da regra 8 quase não exclui valores.
5. **Período padrão: resultado nos 12 meses anteriores à data da pesquisa** (`--desde`/`--ate` sobre a data do resultado). A busca do portal não filtra por data: o cliente restringe pelos anos de publicação (`anos`) e corta pela data do resultado.
6. **Unidade de fornecimento é texto livre** ("UN", "Unidade", "PC", "caixa com 10 resmas"). Conferir a unidade em cada amostra; preço em unidade diferente só entra com conversão por parâmetro declarado na descrição, registrada na compatibilidade.
7. **Método de cálculo padrão: média ou mediana pelo coeficiente de variação** (`--metodo cv25`, padrão do `consolidar.py`; decisão do usuário de 05/12/2026, para toda pesquisa, igual à skill banco-de-precos). Sobre os preços que restam do saneamento: média se o CV for de até 25%, mediana se for maior. Com menos de 3 preços, média em caráter excepcional, com justificativa e aprovação da autoridade (art. 9º, § 4º, do Decreto estadual nº 9.900/2021). Quando a contratação já tiver Orçamento Estimado com outro método, replicá-lo (`media`, `mediana`, `menor`).
8. **Saneamento padrão: box plot**, em aplicação única, nas cestas com 3 ou mais preços: excluir os preços abaixo de máx(0; Q1 − 1,5 × AIQ) ou acima de Q3 + 1,5 × AIQ, sendo AIQ = Q3 − Q1 e os quartis calculados pelo método inclusivo (QUARTIL.INC do Excel). Antes dele, manter um só preço quando a mesma contratação e fornecedor tiver o mesmo valor em mais de um item (cotas, lotes repetidos). O `consolidar.py` faz os dois e registra o motivo. Com poucas amostras o box plot exclui pouco (com 3 preços, nada), e dois preços altos juntos escapam dele até cerca de 8 amostras; nesses casos o CV sobe e a regra 7 passa à mediana, que não se desloca. Preço de especificação diferente é barrado antes, na conferência do juiz (seção 5), não pela estatística.
9. **Ser comedido com o servidor:** o cliente usa 5 conexões, cache em disco (itens e resultados por 24 h, busca por 1 h) e nova tentativa com espera. Não aumentar o paralelismo nem fazer laço de tentativas; `PNCP_INDISPONIVEL` (código 4) = parar e avisar o usuário.
10. **Toda pesquisa entrega juntos a planilha e o memorial** (SendUserFile), com resumo em poucas linhas (valor global, itens com ressalva).
11. **Navegador só como último recurso**, se os endpoints deixarem de responder por HTTP; registrar o fato no Anexo A e propor a atualização da skill.

## 2. Onde executar

Shell da nuvem (ferramenta Bash). O diretório corrente volta ao inicial a cada chamada, por isso toda chamada começa com `cd ~/pncp-work`. Subagentes rodam no mesmo ambiente e enxergam `~/pncp-work`. Validado da nuvem em 12/11/2026, sem bloqueio.

## 3. Bootstrap (início de cada tarefa)

```bash
f=$(find /mnt/skills ~/.claude/skills -path '*pncp-precos/SKILL.md' -print0 2>/dev/null | xargs -0 -r ls -t | head -1)
python3 - "$f" <<'PY'
import sys,os,re
t=open(sys.argv[1],encoding='utf-8').read()
d=os.path.expanduser('~/pncp-work')
for s in ('swarm','rel','cache'): os.makedirs(os.path.join(d,s),exist_ok=True)
for nome in ('pncp.py','consolidar.py'):
    c=re.search(r'^# === %s BEGIN ===\n(.*?)^# === %s END ===$'%(re.escape(nome),re.escape(nome)),t,re.S|re.M).group(1)
    open(os.path.join(d,nome),'w',encoding='utf-8').write(c)
pr=re.search(r'^<!-- PROTOCOLO BEGIN -->\n(.*?)^<!-- PROTOCOLO END -->$',t,re.S|re.M).group(1)
open(d+'/swarm/PROTOCOLO.md','w',encoding='utf-8').write(pr)
jz=re.search(r'^<!-- JUIZ BEGIN -->\n(.*?)^<!-- JUIZ END -->$',t,re.S|re.M).group(1)
open(d+'/swarm/JUIZ.md','w',encoding='utf-8').write(jz)
PY
cd ~/pncp-work && python3 -m py_compile pncp.py consolidar.py && python3 pncp.py && python3 pncp.py --teste
```

Esperado: `PRONTO: ...` e `TESTE_OK: ...`. Se a cópia sincronizada não for encontrada, gravar os blocos de código com heredoc. Dependências: `requests` e `openpyxl` (instalar com `pip install --break-system-packages` se faltarem).

## 4. Receitas validadas

- **Sondagem de um item:** `cd ~/pncp-work && python3 pncp.py buscar "ssd 480gb" --inc "ssd|estado solido" --inc "480 ?gb" --exc "notebook|externo|nvme" --uf GO,DF`. A primeira linha é o resumo (totais da busca, contratações e itens lidos, nº de preços, estatísticas, `unidades_top`, `ufs_top`); as demais, um preço por linha, do mais recente ao mais antigo.
- **Mais de um termo:** `--termo "<outro>"` (repetível) soma as contratações de cada termo antes de filtrar os itens. Termos curtos (2 a 4 palavras) acham mais contratações; aspas no termo exigem a expressão exata.
- **Regex:** aplicadas à descrição do item sem acentos e em minúsculas. `--inc` é repetível e todas devem casar; `^\W*monitor` exige que a descrição comece pelo objeto (afasta "suporte para monitor"). `--exc` afasta acessórios, locação e variantes.
- **Região:** começar por `--uf GO` ou GO e vizinhos (`GO,DF,MT,MS,TO,MG,BA`); ampliar para o Brasil (sem `--uf`) se houver menos de 5 candidatos bons. `--esfera E,M,F,D`; `--modalidade 6,7` (pregões) quando convier afastar dispensas.
- **Refino:** `--un "resma|pacote"` (regex sobre a unidade), `--pmin/--pmax` (cortar ruído evidente), `--ordem preco`, `--limite N`, `--desc 0` (descrição inteira), `--max-compras N` (padrão 120 por termo).
- **Detalhes:** `python3 pncp.py detalhes "<id>"` com o id da linha (`<cnpj>-1-<seq>/<ano>#<item>`): contratação (objeto, modalidade, SRP, processo, link do sistema de origem), arquivos (edital, TR), item completo e todos os resultados. Sem `#item`, lista os itens.
- **Consolidação:** `python3 consolidar.py swarm/plano.json --decisoes swarm/decisoes.md --saida rel/pesquisa_pncp_<nome>` gera `<saida>.xlsx` (Resumo, Amostras, Descartados) e `<saida>_memorial.md`. Formatos de `plano.json` e dos JSON por item no docstring do `consolidar.py`. Os dados de cada preço vêm do cache gravado pelo `pncp.py`, não do JSON do pesquisador; id fora do cache ou preço divergente gera `AVISO`.
- **Em scripts:** `sys.path.insert(0, os.path.expanduser('~/pncp-work')); import pncp; resumo, linhas = pncp.pesquisar(["termo"], inc=[...], exc=[...], ufs=["GO"])`.

**Medidas de referência (12/11/2026):** 10 itens de TIC, Brasil, 12 meses: 2.660 requisições em cerca de 3 min, sem erro; de 19 a 138 preços por item antes da leitura de compatibilidade; todos com ao menos um preço em Goiás. Um item em GO e DF: cerca de 17 s e 240 requisições.

- **Contratação de lote único: os preços unitários estão nos arquivos (validado em 16/11/2026).** Quando o julgamento é por lote ou global, o PNCP mostra um único item com o valor total e a busca por item não acha nada. Os preços unitários contratados ficam nos arquivos da contratação: `detalhes "<id>"` lista os arquivos (título, tipo e URL `https://pncp.gov.br/pncp-api/v1/orgaos/{cnpj}/compras/{ano}/{seq}/arquivos/{n}`); baixar os de título "planilha orçamentária", "proposta" e "análise de proposta" (PDF ou xlsx, às vezes sem extensão: conferir com `file`), extrair a tabela e conferir que a soma dos itens fecha com o valor homologado. A "análise de proposta" traz estimado e contratado lado a lado. Sempre verificar isso antes de concluir que um contrato não tem preço unitário.
- **Localizar contratação de um órgão conhecido:** buscar pelo objeto com `ufs` e `anos` e filtrar pelo CNPJ; órgãos de um mesmo ente podem publicar sob o CNPJ do ente, com o número da compra igual ao número do sistema de compras de origem.
- **Conferências que evitaram erro (16/11/2026):** a mesma licitação pode estar publicada duas vezes com valores diferentes (ficar com a publicação cujo total homologado fecha com quantidade × preço); o número do item anotado pode apontar para outro objeto (conferir pela descrição em `detalhes`); item com situação anulada, revogada ou cancelada pode ter resultado informado e não serve; em pregão julgado por taxa de coordenação, o valor do item é a taxa, não o preço do bem; o campo de data a usar na janela é o do resultado.
- **Como investigar item sem mercado (regra do usuário, 16/11/2026):** quando um item não chega a três preços, levantar como a Administração contrata a função (nomes, unidades e portes usuais, o que vem embutido em outros itens ou em pacotes), contar os registros por forma de contratar e só então decidir entre manter, reespecificar, fundir ou excluir. Faixas de capacidade e dimensões atípicas (herdadas de um edital específico) são a causa mais comum.

## 5. Pesquisa em massa: Gauntlet Loop com subagentes (Sonnet)

Toda pesquisa com subagentes segue o Gauntlet Loop (decisão do usuário, 05/12/2026): quem monta a cesta não é quem a aprova. O orquestrador (agente principal, Opus) planeja, despacha e consolida; pesquisadores Sonnet montam as cestas; um juiz Sonnet, em contexto separado, confere cada cesta na fonte contra o padrão objetivo do Anexo D antes da consolidação.

1. **Preparar (orquestrador):** Bootstrap; sondar um ou dois itens com `pncp.py buscar` para ver como o mercado descreve o objeto e a unidade; gravar `~/pncp-work/swarm/plano.json`; limpar `swarm/*.json` e `decisoes.md` de pesquisa anterior (exceto `plano.json`).
2. **Dimensionar e disparar:** quanto mais subagentes em paralelo, mais rápida a pesquisa. Usar o maior número que o limite de uso do provedor de IA comporte para o tamanho da pesquisa, com 1 a 4 itens por pesquisador. Cada processo do cliente abre 5 conexões; esta fonte já rodou com 8 subagentes sem bloqueio, e acima disso não há medida: subir aos poucos e, ao primeiro `PNCP_INDISPONIVEL` ou HTTP 429 persistente, reduzir a onda seguinte à metade. Pesquisa maior que uma onda: ondas sucessivas, com o juiz trabalhando na onda anterior enquanto a seguinte pesquisa. Os pesquisadores de uma onda vão numa única mensagem com várias chamadas da ferramenta Agent (`subagent_type: general-purpose`, `model: sonnet`). Prompt (modelo):
   > Leia e siga rigorosamente o protocolo em ~/pncp-work/swarm/PROTOCOLO.md. Você é um pesquisador de preços públicos no PNCP para uma pesquisa da <órgão>. Itens deste lote: 1. chave "<chave>" — <descrição completa>. Demanda: <qtd> <unidade>. … Grave ~/pncp-work/swarm/<chave>.json para cada item e responda com as linhas-resumo.
   Acrescentar particularidades: equivalentes aceitos, especificações a excluir, região, termos e regex que funcionaram na sondagem.
3. **Julgar (juiz):** cada cesta gravada vai a um subagente juiz novo (`model: sonnet`), sem o histórico do pesquisador; um juiz pode julgar várias cestas. Prompt (modelo):
   > Leia e siga rigorosamente o protocolo em ~/pncp-work/swarm/JUIZ.md. Julgue as cestas destes itens: 1. chave "<chave>" — <descrição completa>. Unidade: <unidade>. Demanda: <qtd>. … Janela do resultado: <desde> a <até>. Contratações a excluir: <nenhuma ou números de controle>. Grave ~/pncp-work/swarm/<chave>.juiz.json para cada item e responda com uma linha por item.
4. **Reparar:** o prompt do juiz traz o mesmo padrão de semelhança dado ao pesquisador. Quando a reprovação se resume a amostras falhas e restam ao menos 5 aprovadas, o orquestrador retira as falhas, registra cada uma em `descartados_relevantes` com o motivo do juiz e dá a cesta por aprovada, sem nova rodada. Nos demais casos, a cesta reprovada volta ao mesmo pesquisador (SendMessage retoma o contexto) com as falhas do veredito; ele regrava o JSON e a cesta é julgada de novo. São até 3 rodadas; persistindo a reprovação, o item segue ao usuário como item sem mercado suficiente, com o roteiro de investigação da seção 4.
5. **Consolidar e entregar (orquestrador):** conferir que toda cesta tem veredito `APROVADA` posterior à última gravação do JSON (horário dos arquivos: pesquisadores retomados podem regravar); escrever `swarm/decisoes.md` (roteiro no Anexo C); rodar `consolidar.py` (box plot e CV, regras 7 e 8); conferir os avisos e os números citados nas decisões; enviar planilha e memorial juntos.

Para poucos itens (até 3 ou 4), o próprio agente principal pode pesquisar seguindo o protocolo, mas o julgamento continua com um juiz em contexto separado.

## 6. Manutenção desta skill (aprendizado contínuo) — REGRA PERMANENTE

- **Sempre que aprender algo novo e útil sobre o PNCP, ou receber do usuário instrução, decisão, preferência ou correção sobre como conduzir as pesquisas, atualizar esta skill por iniciativa própria**, ao fim da tarefa: propor a alteração (ferramenta de proposta de skill; o usuário salva no cartão), acrescentar uma linha datada no Registro de mudanças e avisar o usuário, em uma linha, que há atualização para salvar.
- **Conta como aprendizado:** endpoint, parâmetro ou valor de filtro descoberto; comportamento inesperado e sua causa; limite de taxa observado; mudança nos endpoints; ajuste do protocolo ou do swarm que melhorou qualidade ou tempo; decisões do usuário sobre método de cálculo, saneamento, regiões, períodos e formato de entrega, redigidas como regra, com data, na seção a que se aplicam.
- **Não conta:** dados de pesquisas reais (itens, valores, órgãos, fornecedores). Hipótese não verificada entra só como pendência no Anexo A. Nunca marcar como validado o que não foi executado ponta a ponta.
- **Código:** alteração entra no bloco correspondente, com versão nova no docstring, depois de testada; o código não pode conter crases (quebraria o bloco).
- **Onde registrar:** o corpo descreve só o estado atual; a história vai para o Registro de mudanças, em entradas de até duas linhas. Cortar texto superado em vez de explicá-lo.

---

# Referência

## Anexo A — Mecânica HTTP

Sem autenticação. Cabeçalhos: `User-Agent` de navegador e `Accept: application/json`.

- **Busca do portal:** `GET https://pncp.gov.br/api/search/` com `q`, `tipos_documento` (`edital`, `ata`, `contrato`), `ordenacao` (`-data`, `data`, `relevancia`, `valor`, `-valor`), `pagina`, `tam_pagina` (até 500), `status` (`encerradas`, `recebendo_proposta`; qualquer outro valor equivale a todos). Filtros, com vários valores separados por `|`: `ufs`, `esferas` (F, E, M, D), `poderes`, `modalidades`, `tipos`, `orgaos` e `municipios` (ids internos da busca: `orgao_id`, `municipio_id`), `anos`, `fontes_orcamentarias`. Resposta: `items` e `total`. `pagina × tam_pagina` não pode passar de 10.000 (HTTP 400): buscas amplas são fatiadas por UF, ano ou modalidade. Parâmetros de data são ignorados em silêncio. Campos úteis de cada item: `numero_controle_pncp`, `orgao_cnpj`, `ano`, `numero_sequencial`, `description`, `uf`, `municipio_nome`, `esfera_nome`, `modalidade_licitacao_nome`, `tem_resultado`, `cancelado`, `data_publicacao_pncp`.
- **Itens:** `GET https://pncp.gov.br/api/pncp/v1/orgaos/{cnpj}/compras/{ano}/{seq}/itens?pagina=1&tamanhoPagina=500` → lista com `numeroItem`, `descricao`, `unidadeMedida`, `quantidade`, `valorUnitarioEstimado`, `situacaoCompraItemNome`, `temResultado`, `materialOuServico`.
- **Resultados do item:** `.../itens/{n}/resultados` → `valorUnitarioHomologado`, `quantidadeHomologada`, `niFornecedor`, `nomeRazaoSocialFornecedor`, `porteFornecedorNome`, `dataResultado`, `dataCancelamento`, `ordemClassificacaoSrp`, `sequencialResultado`. O cliente descarta cancelados e fica com o primeiro classificado de cada item.
- **Outros:** `.../compras/{ano}/{seq}/arquivos` (PDFs), `.../compras/{ano}/{seq}/atas`, `/api/pncp/v1/orgaos/{cnpj}/contratos/{ano}/{seq}`, `/api/pncp/v1/modalidades`, `https://pncp.gov.br/api/consulta/v1/orgaos/{cnpj}/compras/{ano}/{seq}` (dados da contratação; API de consulta oficial, sem busca por palavra-chave).
- **Modalidades:** 1 leilão eletrônico, 4 concorrência eletrônica, 5 concorrência presencial, 6 pregão eletrônico, 7 pregão presencial, 8 dispensa, 9 inexigibilidade, 12 credenciamento.
- **Página pública da contratação:** `https://pncp.gov.br/app/editais/{cnpj}/{ano}/{seq}`.
- **Limite de taxa:** 60 chamadas seguidas de itens e 40 de busca sem bloqueio (12/11/2026). Há relato de terceiro de HTTP 429 em rajadas na API de consulta; o cliente espera e tenta de novo.
- **Estabilidade:** a busca e os endpoints `/api/pncp/v1` de leitura são internos do portal, sem documentação pública, e podem mudar sem aviso.

### Pendências (não verificadas)

- Se a busca indexa também a descrição dos itens ou só o objeto da contratação.
- Pesquisa por atas de registro de preços vigentes (`tipos_documento=ata`) e leitura dos itens pela ata.
- Módulo de pesquisa de preços do Dados Abertos Compras (`dadosabertos.compras.gov.br/modulo-pesquisa-preco`, por código CATMAT/CATSER, sem chave): devolveu 404 no único teste.
- Atualização monetária das amostras e deduplicação automática contra a cesta do Banco de Preços.

## Anexo B — Protocolo do pesquisador (extraído para `~/pncp-work/swarm/PROTOCOLO.md`)

<!-- PROTOCOLO BEGIN -->
### Protocolo do pesquisador (subagente) — PNCP, somente leitura

Você pesquisa preços homologados no PNCP para itens de uma pesquisa de preços. Use APENAS a CLI:
  cd ~/pncp-work && python3 pncp.py buscar "<termo>" [opções]      (ver python3 pncp.py buscar -h)
  cd ~/pncp-work && python3 pncp.py detalhes "<id>"
Proibido: abrir navegador, alterar pncp.py, aumentar paralelismo, fazer laço de tentativas.
Se a CLI imprimir PNCP_INDISPONIVEL, pare e informe isso no resultado.

#### Como a busca funciona
O termo acha CONTRATAÇÕES pelo objeto; os itens são filtrados depois por regex sobre a descrição (sem acento,
minúsculas). --inc é repetível e todas devem casar; --exc exclui. Sem --inc, exige todas as palavras do termo.
A primeira linha da saída é o resumo (use unidades_top e ufs_top para refinar); cada linha seguinte é um preço.

#### Método (por item)
1. Termo curto e distintivo (2 a 4 palavras). Use --termo para sinônimos ("pen drive" / "pendrive"; "nobreak" / "no-break").
2. Regex: núcleo do objeto no começo (ex.: --inc "^\W*monitor") e um --inc por atributo essencial (capacidade, tamanho,
   potência), com variações de grafia ("480 ?gb", "23[.,]8|\b24\b"). --exc para acessórios, locação, kits e variantes
   fora da especificação.
3. Região: comece por --uf GO,DF,MT,MS,TO,MG,BA; amplie para o Brasil (sem --uf) se houver menos de 5 candidatos bons.
4. Período: o padrão já é resultado nos últimos 12 meses. Não altere sem instrução.
5. Compatibilidade: LEIA a descrição de cada candidato (--desc 0 para a descrição inteira; detalhes "<id>" na dúvida)
   e compare com a especificação: mesma função, mesmos atributos essenciais e MESMA unidade de fornecimento.
   Descreva em uma linha por preço, começando por [Exato] ou [Semelhante] e dizendo por que é semelhante.
   O objeto não precisa ser idêntico, basta ser semelhante; mas especificação superior que encarece (PoE, senoidal,
   camada 3, tela maior, kit com acessórios) NÃO é semelhante: descarte e diga por quê.
6. Unidade: "UN", "Unidade", "PC", "Peça" equivalem. Caixa, pacote, kit, rolo, metro: só com conversão por parâmetro
   declarado na descrição, registrada na compatibilidade.
7. Selecione até 10 preços (mínimo 3 sempre que existirem; procure ao menos 5), na ordem: idêntico antes de semelhante, mais recente
   primeiro, região próxima, no máximo 2 por órgão, quantidade da mesma ordem de grandeza da demanda. Não escolha
   pelo valor: a seleção deve representar o mercado. Mesmo fornecedor, mesma contratação e mesmo valor em itens
   repetidos contam uma vez só.
8. Se não chegar a 3, amplie com outros termos e itens semelhantes antes de desistir, e registre o que tentou.
9. Seja econômico: em geral 2 a 5 buscas por item bastam.
10. Não aplique saneamento estatístico nem calcule o valor do item: o box plot e a escolha entre média e mediana são
   feitos depois, pelo consolidar.py. Descarte só por incompatibilidade, unidade, data ou registro inválido.
11. Cada amostra será conferida na fonte por um juiz independente, com os critérios acima. Cesta reprovada volta a
   você com as falhas apontadas: corrija o que ele apontou e regrave o arquivo inteiro.

#### Saída (obrigatória)
Grave UM arquivo JSON por item em ~/pncp-work/swarm/<chave_do_item>.json:
{"item": "<chave>", "termos_usados": [...], "filtros": "...",
 "selecionados": [{"id": "...", "preco": 0.0, "compatibilidade": "[Exato] ..."}],
 "descartados_relevantes": [{"id": "...", "preco": 0.0, "motivo": "..."}],
 "observacoes": "..."}
Copie o id EXATAMENTE como veio da CLI (o consolidador busca os dados por ele). Em descartados_relevantes vão só os
que pareciam bons e foram recusados após a leitura. Na resposta final, devolva uma linha por item: chave, nº de
preços, mediana e o caminho do arquivo.
<!-- PROTOCOLO END -->

## Anexo C — Memorial (`decisoes.md`)

O memorial deve permitir que alguém que não acompanhou a pesquisa explique a metodologia, a fonte de cada preço e como se chegou aos valores. O `consolidar.py` monta identificação, resultado por item e quadro-resumo; o orquestrador escreve só a seção de decisões, em `swarm/decisoes.md`, em português formal e conciso, com subtítulos `###` numerados (2.1, 2.2...), cobrindo quando aplicável: fonte, parâmetro normativo e período; abrangência geográfica e por quê; unidade e conversões; itens semelhantes que completaram a cesta e por que são semelhantes; saneamento e duplicidades; método de cálculo; limitações e recomendações para o Orçamento Estimado (itens com cesta frágil, outras fontes a acrescentar). Nada da conversa entra como narrativa: o texto descreve a pesquisa na própria voz. Conferir no memorial gerado os números citados.

## Anexo D — Protocolo do juiz (extraído para `~/pncp-work/swarm/JUIZ.md`)

<!-- JUIZ BEGIN -->
### Protocolo do juiz (subagente) — PNCP, somente leitura

Você julga cestas de preços montadas por outro agente. Não pesquisa preços novos e não corrige a cesta: aprova ou
reprova, apontando as falhas. Use APENAS:
  cd ~/pncp-work && python3 pncp.py detalhes "<id>"      (o id da amostra, como está no JSON)
Proibido: abrir navegador, alterar pncp.py ou o JSON do pesquisador, fazer laço de tentativas.
Se a CLI imprimir PNCP_INDISPONIVEL, pare e informe isso no resultado.

#### O que conferir
Leia em ~/pncp-work/swarm/<chave>.json só os ids e os preços de "selecionados". Ignore "compatibilidade" e
"observacoes": a conclusão é sua, tirada do registro de origem. Para cada amostra, abra o detalhes e confira:
1. Mesma função e mesmos atributos essenciais da especificação. Semelhante serve; especificação superior que
   encarece (PoE, senoidal, camada 3, tela maior, kit com acessórios) não serve.
2. Mesma unidade de fornecimento, ou conversão por parâmetro declarado na descrição.
3. Preço igual ao valor unitário homologado do resultado; resultado não cancelado; item não anulado, revogado ou
   cancelado; em julgamento por taxa, o valor do item não é preço do bem.
4. Data do resultado dentro da janela informada no prompt.
5. Cada fornecedor (CNPJ) uma só vez na cesta; no máximo 2 amostras por órgão.
6. Contratação diferente das que o prompt mandar excluir.
Não reprove amostra pelo valor: o preço só serve para conferir se é o homologado.
Ao fim, a cesta precisa de ao menos 3 amostras aprovadas.

#### Saída (obrigatória)
Grave ~/pncp-work/swarm/<chave>.juiz.json:
{"item": "<chave>", "veredito": "APROVADA" ou "REPROVADA",
 "amostras": [{"id": "...", "ok": true, "falha": ""}], "falhas_da_cesta": "...", "conferido_em": "aaaa-mm-dd hh:mm"}
REPROVADA quando qualquer amostra falhar ou restarem menos de 3 aprovadas. Cada falha diz o critério e o que o
registro mostra, de modo objetivo. Na resposta final, devolva uma linha por item: chave, veredito, nº de amostras
aprovadas.
<!-- JUIZ END -->

## Código — `pncp.py`

```python
# === pncp.py BEGIN ===
# -*- coding: utf-8 -*-
"""pncp.py v1.0 - pesquisa de precos homologados no PNCP por HTTP (sem login, sem chave).

Uso:
  python3 pncp.py                       conferencia local (sem rede)
  python3 pncp.py --teste               teste de fumaca (1 busca)
  python3 pncp.py buscar "<termo>" [--termo "<outro>"] [opcoes]   (ver -h)
  python3 pncp.py detalhes <id>         id = numero de controle PNCP, com ou sem #item

Saida do buscar: 1a linha = resumo JSON; demais = um preco por linha (JSON).
Cada preco tem id "<numeroControlePNCP>#<item>.<seqResultado>" e e gravado em
~/pncp-work/cache/rows para o consolidar.py.
"""
import sys, os, re, json, time, hashlib, argparse, unicodedata, threading, statistics, datetime
from concurrent.futures import ThreadPoolExecutor
import requests

VERSAO = "1.0"
DIR = os.path.expanduser(os.environ.get("PNCP_DIR", "~/pncp-work"))
BUSCA = "https://pncp.gov.br/api/search/"
API = "https://pncp.gov.br/api/pncp/v1"
UA = "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0 Safari/537.36"
_loc = threading.local()
_lock = threading.Lock()
CONT = {"req": 0, "cache": 0, "erros": {}}


class Bloqueado(Exception):
    pass


def norm(s):
    s = unicodedata.normalize("NFKD", s or "").encode("ascii", "ignore").decode().lower()
    return re.sub(r"\s+", " ", s).strip()


def _sessao():
    if not hasattr(_loc, "s"):
        _loc.s = requests.Session()
        _loc.s.headers.update({"User-Agent": UA, "Accept": "application/json"})
    return _loc.s


def get(url, params=None, ttl=86400):
    """GET com cache em disco (ttl em segundos; 0 = sem cache). Devolve JSON ou None (204/404)."""
    chave = hashlib.md5((url + "?" + json.dumps(params or {}, sort_keys=True)).encode()).hexdigest()
    arq = os.path.join(DIR, "cache", "http", chave + ".json")
    if ttl and os.path.exists(arq) and time.time() - os.path.getmtime(arq) < ttl:
        with _lock:
            CONT["cache"] += 1
        return json.load(open(arq, encoding="utf-8"))
    ult = None
    for i in range(5):
        try:
            r = _sessao().get(url, params=params, timeout=45)
            with _lock:
                CONT["req"] += 1
            ult = r.status_code
            if r.status_code == 200:
                j = r.json()
                if ttl:
                    os.makedirs(os.path.dirname(arq), exist_ok=True)
                    json.dump(j, open(arq, "w", encoding="utf-8"), ensure_ascii=False)
                return j
            if r.status_code in (204, 404):
                return None
            if r.status_code == 400:
                raise ValueError("HTTP 400: " + r.text[:200])
        except (requests.RequestException, json.JSONDecodeError) as e:
            ult = type(e).__name__
        with _lock:
            CONT["erros"][str(ult)] = CONT["erros"].get(str(ult), 0) + 1
        time.sleep(3 * (i + 1) if ult != 429 else 15 * (i + 1))
    raise Bloqueado("PNCP_INDISPONIVEL: %s em %s" % (ult, url))


def buscar_compras(termo, ufs=None, esferas=None, modalidades=None, anos=None, max_compras=120, status="encerradas"):
    """Busca textual do portal (editais). Devolve (compras com resultado, total da busca)."""
    out, pg, total = [], 1, 0
    while len(out) < max_compras and pg <= 100:
        p = dict(q=termo, tipos_documento="edital", ordenacao="-data", pagina=pg, tam_pagina=100, status=status)
        for k, v in (("ufs", ufs), ("esferas", esferas), ("modalidades", modalidades), ("anos", anos)):
            if v:
                p[k] = "|".join(str(x) for x in v)
        j = get(BUSCA, p, ttl=3600) or {}
        itens = j.get("items") or []
        total = j.get("total") or 0
        out += [c for c in itens if c.get("tem_resultado") and not c.get("cancelado")]
        if len(itens) < 100:
            break
        pg += 1
    return out[:max_compras], total


def base_compra(cnpj, ano, seq):
    return "%s/orgaos/%s/compras/%s/%s" % (API, cnpj, ano, int(seq))


def itens_compra(cnpj, ano, seq):
    out, pg = [], 1
    while pg <= 40:
        its = get(base_compra(cnpj, ano, seq) + "/itens", dict(pagina=pg, tamanhoPagina=500)) or []
        out += its
        if len(its) < 500:
            break
        pg += 1
    return out


def resultados_item(cnpj, ano, seq, n):
    return get("%s/itens/%s/resultados" % (base_compra(cnpj, ano, seq), n)) or []


def _linha(c, x, r):
    cid = c["numero_controle_pncp"]
    return dict(
        id="%s#%s.%s" % (cid, x["numeroItem"], r.get("sequencialResultado") or 1),
        preco=r.get("valorUnitarioHomologado"), un=(x.get("unidadeMedida") or "").strip(),
        qtd=r.get("quantidadeHomologada"), estimado=x.get("valorUnitarioEstimado"),
        data=r.get("dataResultado"), uf=c.get("uf"), municipio=c.get("municipio_nome"),
        esfera=c.get("esfera_nome"), orgao=c.get("orgao_nome"), modalidade=c.get("modalidade_licitacao_nome"),
        srp=None, ordem=r.get("ordemClassificacaoSrp"), fornecedor=r.get("nomeRazaoSocialFornecedor"),
        cnpj_fornecedor=r.get("niFornecedor"), porte=r.get("porteFornecedorNome"),
        objeto=re.sub(r"\s+", " ", c.get("description") or "")[:300],
        desc=re.sub(r"\s+", " ", x.get("descricao") or ""),
        link="https://pncp.gov.br/app/editais/%s/%s/%s" % (c["orgao_cnpj"], c["ano"], c["numero_sequencial"]))


def colher(c, aceita, desde, ate):
    """Itens de uma compra cuja descricao passa em aceita(desc_normalizada), com resultado no periodo."""
    linhas, lidos = [], 0
    try:
        its = itens_compra(c["orgao_cnpj"], c["ano"], c["numero_sequencial"])
    except Bloqueado:
        return linhas, lidos
    lidos = len(its)
    for x in its:
        if not x.get("temResultado") or not aceita(norm(x.get("descricao"))):
            continue
        try:
            res = resultados_item(c["orgao_cnpj"], c["ano"], c["numero_sequencial"], x["numeroItem"])
        except Bloqueado:
            continue
        res = [r for r in res if not r.get("dataCancelamento") and r.get("valorUnitarioHomologado")
               and desde <= (r.get("dataResultado") or "") <= ate]
        if res:
            res.sort(key=lambda r: (r.get("ordemClassificacaoSrp") or 1, r["valorUnitarioHomologado"]))
            linhas.append(_linha(c, x, res[0]))
    return linhas, lidos


def gravar_rows(linhas):
    d = os.path.join(DIR, "cache", "rows")
    os.makedirs(d, exist_ok=True)
    for l in linhas:
        nome = re.sub(r"[^0-9A-Za-z#.-]", "_", l["id"]) + ".json"
        json.dump(l, open(os.path.join(d, nome), "w", encoding="utf-8"), ensure_ascii=False)


def ler_row(id_):
    arq = os.path.join(DIR, "cache", "rows", re.sub(r"[^0-9A-Za-z#.-]", "_", id_) + ".json")
    return json.load(open(arq, encoding="utf-8")) if os.path.exists(arq) else None


def pesquisar(termos, inc=None, exc=None, ufs=None, esferas=None, modalidades=None, anos=None,
              desde=None, ate=None, max_compras=120, un=None, pmin=None, pmax=None):
    hoje = datetime.date.today()
    ate = ate or hoje.isoformat()
    desde = desde or (hoje - datetime.timedelta(days=365)).isoformat()
    anos = anos or sorted({int(desde[:4]), int(ate[:4])})
    inc = [re.compile(p) for p in (inc or [])]
    exc = [re.compile(p) for p in (exc or [])]
    if not inc:
        pal = [w for w in norm(termos[0]).split() if len(w) > 1]
        inc = [re.compile(re.escape(w)) for w in pal]

    def aceita(d):
        return all(p.search(d) for p in inc) and not any(p.search(d) for p in exc)

    compras, totais = {}, []
    for t in termos:
        cs, tot = buscar_compras(t, ufs, esferas, modalidades, anos, max_compras)
        totais.append(tot)
        for c in cs:
            compras.setdefault(c["numero_controle_pncp"], c)
    linhas, lidos = [], 0
    with ThreadPoolExecutor(5) as ex:
        for ls, n in ex.map(lambda c: colher(c, aceita, desde, ate), list(compras.values())):
            linhas += ls
            lidos += n
    gravar_rows(linhas)
    if un:
        ru = re.compile(un)
        linhas = [l for l in linhas if ru.search(norm(l["un"]))]
    linhas = [l for l in linhas if (pmin is None or l["preco"] >= pmin) and (pmax is None or l["preco"] <= pmax)]
    linhas.sort(key=lambda l: l["data"], reverse=True)

    def top(campo, k=8):
        d = {}
        for l in linhas:
            v = norm(l[campo]) if campo == "un" else l[campo]
            d[v] = d.get(v, 0) + 1
        return sorted(d.items(), key=lambda x: -x[1])[:k]
    v = sorted(l["preco"] for l in linhas)
    resumo = dict(termos=termos, total_busca=totais, compras_lidas=len(compras), itens_lidos=lidos, precos=len(linhas),
                  periodo=[desde, ate], anos=anos, ufs=ufs, esferas=esferas, modalidades=modalidades,
                  unidades_top=top("un"), ufs_top=top("uf"), http=dict(CONT))
    if v:
        resumo.update(min=v[0], mediana=round(statistics.median(v), 2), media=round(statistics.mean(v), 2), max=v[-1])
    return resumo, linhas


def detalhes(id_):
    m = re.match(r"(\d{14})-1-(\d+)/(\d{4})(?:#(\d+))?", id_)
    if not m:
        raise SystemExit("id invalido: use <cnpj>-1-<seq>/<ano>[#item]")
    cnpj, seq, ano, n = m.group(1), int(m.group(2)), m.group(3), m.group(4)
    c = get("https://pncp.gov.br/api/consulta/v1/orgaos/%s/compras/%s/%s" % (cnpj, ano, seq)) or {}
    out = dict(compra={k: c.get(k) for k in ("numeroControlePNCP", "objetoCompra", "modalidadeNome", "srp", "processo",
               "numeroCompra", "situacaoCompraNome", "valorTotalEstimado", "valorTotalHomologado",
               "dataPublicacaoPncp", "dataEncerramentoProposta", "linkSistemaOrigem", "informacaoComplementar")},
               orgao=(c.get("orgaoEntidade") or {}).get("razaoSocial"), unidade=c.get("unidadeOrgao"),
               link="https://pncp.gov.br/app/editais/%s/%s/%s" % (cnpj, ano, seq))
    arqs = get(base_compra(cnpj, ano, seq) + "/arquivos") or []
    out["arquivos"] = [dict(titulo=a.get("titulo"), tipo=a.get("tipoDocumentoNome"), url=a.get("url")) for a in arqs]
    its = itens_compra(cnpj, ano, seq)
    out["n_itens"] = len(its)
    if n:
        for x in its:
            if str(x["numeroItem"]) == n:
                out["item"] = x
                out["resultados"] = resultados_item(cnpj, ano, seq, n)
    else:
        out["itens"] = [dict(n=x["numeroItem"], desc=re.sub(r"\s+", " ", x["descricao"])[:160], un=x["unidadeMedida"],
                             qtd=x["quantidade"], estimado=x["valorUnitarioEstimado"], situacao=x["situacaoCompraItemNome"])
                        for x in its[:200]]
    return out


def main():
    a = sys.argv[1:]
    if not a:
        os.makedirs(os.path.join(DIR, "cache"), exist_ok=True)
        print("PRONTO: pncp.py v%s em %s (sem login; --teste para o teste de fumaca)" % (VERSAO, DIR))
        return
    if a[0] == "--teste":
        cs, tot = buscar_compras("notebook", max_compras=5)
        print("TESTE_OK: busca total=%s, compras com resultado=%s" % (tot, len(cs)))
        return
    ap = argparse.ArgumentParser(prog="pncp.py")
    sub = ap.add_subparsers(dest="cmd", required=True)
    b = sub.add_parser("buscar", help="precos homologados de itens de contratacoes encerradas")
    b.add_argument("termo", help="termo de busca do portal (acha a contratacao pelo objeto)")
    b.add_argument("--termo", dest="mais", action="append", default=[], help="termo adicional (repetivel)")
    b.add_argument("--inc", action="append", default=[], help="regex que a descricao do item DEVE casar (repetivel, todas); texto sem acento e minusculo. Padrao: todas as palavras do termo")
    b.add_argument("--exc", action="append", default=[], help="regex que a descricao do item NAO pode casar (repetivel)")
    b.add_argument("--uf", help="UFs separadas por virgula (GO,DF)")
    b.add_argument("--esfera", help="F,E,M,D (federal, estadual, municipal, distrital)")
    b.add_argument("--modalidade", help="ids: 6 pregao eletronico, 7 pregao presencial, 8 dispensa, 4 concorrencia eletronica, 9 inexigibilidade")
    b.add_argument("--anos", help="anos de publicacao (2025,2026). Padrao: anos do periodo")
    b.add_argument("--desde", help="data minima do resultado aaaa-mm-dd (padrao: 365 dias atras)")
    b.add_argument("--ate", help="data maxima do resultado aaaa-mm-dd (padrao: hoje)")
    b.add_argument("--un", help="regex sobre a unidade de fornecimento (ex.: 'resma|pacote')")
    b.add_argument("--pmin", type=float)
    b.add_argument("--pmax", type=float)
    b.add_argument("--max-compras", type=int, default=120, help="contratacoes lidas por termo (padrao 120)")
    b.add_argument("--limite", type=int, default=60, help="linhas impressas (padrao 60; todas ficam no cache)")
    b.add_argument("--ordem", choices=["data", "preco"], default="data")
    b.add_argument("--desc", type=int, default=260, help="caracteres da descricao impressos (0 = inteira)")
    d = sub.add_parser("detalhes", help="contratacao, arquivos e item com todos os resultados")
    d.add_argument("id")
    o = ap.parse_args(a)
    lista = lambda s: [x.strip() for x in s.split(",") if x.strip()] if s else None
    try:
        if o.cmd == "detalhes":
            print(json.dumps(detalhes(o.id), ensure_ascii=False, indent=1))
            return
        resumo, linhas = pesquisar([o.termo] + o.mais, o.inc, o.exc, lista(o.uf), lista(o.esfera), lista(o.modalidade),
                                   lista(o.anos), o.desde, o.ate, o.max_compras, o.un, o.pmin, o.pmax)
    except Bloqueado as e:
        print(str(e))
        sys.exit(4)
    if o.ordem == "preco":
        linhas.sort(key=lambda l: l["preco"])
    print(json.dumps(resumo, ensure_ascii=False))
    for l in linhas[:o.limite]:
        l = dict(l)
        if o.desc:
            l["desc"] = l["desc"][:o.desc]
        for k in ("objeto", "municipio", "srp", "cnpj_fornecedor", "link", "ordem"):
            l.pop(k, None)
        print(json.dumps(l, ensure_ascii=False))


if __name__ == "__main__":
    main()
# === pncp.py END ===
```

## Código — `consolidar.py`

```python
# === consolidar.py BEGIN ===
# -*- coding: utf-8 -*-
"""consolidar.py v1.1 - consolida a pesquisa PNCP: saneamento, estatisticas, planilha e memorial.

Uso: python3 consolidar.py swarm/plano.json [--metodo cv25|media|mediana|menor] [--sem-saneamento]
                           [--decisoes swarm/decisoes.md] [--saida rel/pesquisa_pncp]

plano.json: {"pesquisa": {"nome": "...", "orgao": "...", "data": "aaaa-mm-dd"},
             "itens": [{"chave": "...", "nome": "...", "descricao": "...", "unidade": "...", "quantidade": 0}]}
Por item, swarm/<chave>.json (gravado pelo pesquisador):
  {"item": "<chave>", "termos_usados": [...], "filtros": "...",
   "selecionados": [{"id": "<id da linha do pncp.py>", "preco": 0.0, "compatibilidade": "[Exato] ..."}],
   "descartados_relevantes": [{"id": "...", "preco": 0.0, "motivo": "..."}], "observacoes": "..."}
Os dados de cada preco vem de ~/pncp-work/cache/rows (gravados pelo pncp.py), nunca do JSON do pesquisador.
Saneamento: box plot, em aplicacao unica, com quartis inclusivos (QUARTIL.INC do Excel):
LI = max(0; Q1 - 1,5*AIQ), LS = Q3 + 1,5*AIQ, AIQ = Q3 - Q1; ficam os precos de LI a LS.
Metodo cv25 (padrao), sobre os precos remanescentes: media se CV <= 25%, senao mediana; com menos de
3 precos, media em carater excepcional (art. 9, par. 4, do Decreto estadual 9.900/2021).
Gera <saida>.xlsx (Resumo, Amostras, Descartados) e <saida>_memorial.md. Sem rede.
"""
import sys, os, json, argparse, statistics
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from pncp import ler_row

VERSAO = "1.1"


def brl(v):
    return ("%.2f" % v).replace(".", ",") if v is not None else ""


def brl_m(v):
    if v is None:
        return ""
    s = "%.2f" % v
    i, d = s.split(".")
    g = ""
    while len(i) > 3:
        g = "." + i[-3:] + g
        i = i[:-3]
    return i + g + "," + d


def boxplot(vals):
    """Limites do box plot com quartis inclusivos: (q1, q3, li, ls). Exige 2 ou mais valores."""
    q1, _, q3 = statistics.quantiles(vals, n=4, method="inclusive")
    aiq = q3 - q1
    return q1, q3, max(0.0, q1 - 1.5 * aiq), q3 + 1.5 * aiq


def calcular(vals, metodo):
    n = len(vals)
    if not n:
        return dict(n=0)
    media = statistics.mean(vals)
    med = statistics.median(vals)
    dp = statistics.stdev(vals) if n > 1 else 0.0
    cv = dp / media * 100 if media else 0.0
    if metodo == "media":
        u, usado = media, "média"
    elif metodo == "mediana":
        u, usado = med, "mediana"
    elif metodo == "menor":
        u, usado = min(vals), "menor preço"
    elif n < 3:
        u, usado = media, "média, excepcional (menos de 3 preços)"
    else:
        u, usado = (media, "média (CV ≤ 25%)") if cv <= 25 else (med, "mediana (CV > 25%)")
    return dict(n=n, min=min(vals), max=max(vals), media=media, mediana=med, dp=dp, cv=cv, unitario=round(u, 2), usado=usado)


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("plano")
    ap.add_argument("--metodo", choices=["cv25", "media", "mediana", "menor"], default="cv25")
    ap.add_argument("--sem-saneamento", action="store_true")
    ap.add_argument("--decisoes")
    ap.add_argument("--saida", default="rel/pesquisa_pncp")
    o = ap.parse_args()
    plano = json.load(open(o.plano, encoding="utf-8"))
    pasta = os.path.dirname(os.path.abspath(o.plano))
    resumo, amostras, descartes, avisos = [], [], [], []
    for it in plano["itens"]:
        arq = os.path.join(pasta, it["chave"] + ".json")
        if not os.path.exists(arq):
            resumo.append(dict(it=it, st=dict(n=0), status="SEM_RESULTADO"))
            continue
        r = json.load(open(arq, encoding="utf-8"))
        linhas, vistos = [], set()
        for s in r.get("selecionados", []):
            row = ler_row(s["id"])
            if not row:
                avisos.append("%s: id %s não está no cache (preço ignorado)" % (it["chave"], s["id"]))
                continue
            if s.get("preco") is not None and abs(float(s["preco"]) - row["preco"]) > 0.005:
                avisos.append("%s: preço informado %s difere do cache %s em %s (usado o do cache)" % (it["chave"], s["preco"], row["preco"], s["id"]))
            dup = (row["id"].split("#")[0], row["cnpj_fornecedor"], row["preco"])
            if row["id"] in vistos or dup in vistos:
                descartes.append(dict(row, chave=it["chave"], motivo="Duplicidade: mesma contratação, fornecedor e valor de outra amostra do item"))
                continue
            vistos.update([row["id"], dup])
            linhas.append(dict(row, chave=it["chave"], compatibilidade=s.get("compatibilidade", "")))
        bx = None
        if len(linhas) >= 3 and not o.sem_saneamento:
            q1, q3, li, ls = boxplot([l["preco"] for l in linhas])
            bx = dict(q1=q1, q3=q3, li=li, ls=ls, antes=len(linhas))
            fica = []
            for l in linhas:
                if li <= l["preco"] <= ls:
                    fica.append(l)
                else:
                    descartes.append(dict(l, motivo="Saneamento (box plot): R$ %s %s do limite %s (R$ %s); Q1 R$ %s, Q3 R$ %s" % (brl_m(l["preco"]), "abaixo" if l["preco"] < li else "acima", "inferior" if l["preco"] < li else "superior", brl_m(li if l["preco"] < li else ls), brl_m(q1), brl_m(q3))))
            linhas = fica
        for d in r.get("descartados_relevantes", []):
            row = ler_row(d.get("id", "")) or {}
            descartes.append(dict(row, id=d.get("id"), preco=d.get("preco", row.get("preco")), chave=it["chave"], motivo=d.get("motivo", "")))
        linhas.sort(key=lambda l: l["data"], reverse=True)
        st = calcular([l["preco"] for l in linhas], o.metodo)
        status = "OK" if st["n"] >= 3 else ("INSUFICIENTE" if st["n"] else "SEM_RESULTADO")
        resumo.append(dict(it=it, st=st, status=status, r=r, bx=bx))
        amostras += linhas
    os.makedirs(os.path.dirname(os.path.abspath(o.saida)) or ".", exist_ok=True)
    glob = sum((x["st"].get("unitario") or 0) * (x["it"].get("quantidade") or 0) for x in resumo)
    parcial = any(x["st"]["n"] == 0 for x in resumo)

    # planilha
    import openpyxl
    from openpyxl.styles import Font, Alignment
    wb = openpyxl.Workbook()
    ws = wb.active
    ws.title = "Resumo"
    ws.append(["Item", "Descrição", "Unidade", "Quantidade", "Nº de preços", "Mínimo", "Máximo", "Média", "Mediana", "Desvio padrão", "CV (%)", "Critério", "Valor unitário", "Valor total", "Situação"])
    for x in resumo:
        it, st = x["it"], x["st"]
        q = it.get("quantidade")
        ws.append([it.get("nome"), it.get("descricao"), it.get("unidade"), q, st["n"]] + ([st["min"], st["max"], round(st["media"], 2), round(st["mediana"], 2), round(st["dp"], 2), round(st["cv"], 1), st["usado"], st["unitario"], round(st["unitario"] * q, 2) if q else None] if st["n"] else [None] * 9) + [x["status"]])
    cab = ["Item", "Preço unitário", "Unidade", "Quantidade", "Data do resultado", "UF", "Município", "Esfera", "Órgão", "Modalidade", "Fornecedor", "CNPJ/CPF", "Porte", "Valor estimado", "Descrição na contratação", "Objeto", "Compatibilidade", "Identificação PNCP", "Link"]
    cam = ["chave", "preco", "un", "qtd", "data", "uf", "municipio", "esfera", "orgao", "modalidade", "fornecedor", "cnpj_fornecedor", "porte", "estimado", "desc", "objeto", "compatibilidade", "id", "link"]
    wa = wb.create_sheet("Amostras")
    wa.append(cab)
    for l in amostras:
        wa.append([l.get(k) for k in cam])
    wd = wb.create_sheet("Descartados")
    wd.append(cab[:16] + ["Motivo", "Identificação PNCP", "Link"])
    for l in descartes:
        wd.append([l.get(k) for k in cam[:16]] + [l.get("motivo"), l.get("id"), l.get("link")])
    for w in (ws, wa, wd):
        for c in w[1]:
            c.font = Font(bold=True)
            c.alignment = Alignment(wrap_text=True, vertical="top")
        w.freeze_panes = "B2"
        for col in w.columns:
            w.column_dimensions[col[0].column_letter].width = min(60, max(12, max(len(str(c.value or "")) for c in col[:50]) + 2))
    wb.save(o.saida + ".xlsx")

    # memorial
    p = plano.get("pesquisa", {})
    m = ["# Memorial da pesquisa de preços no PNCP — %s" % p.get("nome", ""), ""]
    m += ["## 1. Identificação", "",
          "- Órgão: %s" % p.get("orgao", ""), "- Data da pesquisa: %s" % p.get("data", ""),
          "- Fonte: Portal Nacional de Contratações Públicas (pncp.gov.br), preços unitários homologados de itens de contratações públicas, com identificação da contratação, do item e do fornecedor.",
          "- Critério de cálculo: %s." % {"media": "média aritmética dos preços válidos", "mediana": "mediana dos preços válidos", "menor": "menor dos preços válidos", "cv25": "média dos preços remanescentes do saneamento quando o coeficiente de variação não excede 25%, e mediana quando o excede; com menos de 3 preços, média em caráter excepcional (art. 9º, § 4º, do Decreto estadual nº 9.900/2021)"}[o.metodo],
          "- Saneamento: %s." % ("não aplicado" if o.sem_saneamento else "box plot, em aplicação única nas cestas com 3 ou mais preços: excluídos os preços abaixo de Q1 − 1,5 × AIQ (limitado a zero) ou acima de Q3 + 1,5 × AIQ, sendo AIQ = Q3 − Q1 e os quartis calculados pelo método inclusivo (função QUARTIL.INC)"), ""]
    m += ["## 2. Decisões da pesquisa", ""]
    m += [open(o.decisoes, encoding="utf-8").read().strip() if o.decisoes and os.path.exists(o.decisoes) else "[PREENCHER: decisões da pesquisa]", ""]
    m += ["## 3. Resultado por item", ""]
    for i, x in enumerate(resumo, 1):
        it, st = x["it"], x["st"]
        m += ["### 3.%d %s" % (i, it.get("nome", it["chave"])), "", "Especificação: %s. Unidade: %s. Quantidade: %s." % ((it.get("descricao") or "").rstrip("."), it.get("unidade", ""), it.get("quantidade", "")), ""]
        if not st["n"]:
            m += ["Sem preços válidos.", ""]
            continue
        if x.get("bx"):
            b = x["bx"]
            m += ["Saneamento (box plot): Q1 R$ %s; Q3 R$ %s; limites de R$ %s a R$ %s; %d preço(s) antes e %d depois." % (brl_m(b["q1"]), brl_m(b["q3"]), brl_m(b["li"]), brl_m(b["ls"]), b["antes"], st["n"]), ""]
        m += ["Preços válidos: %d. Mínimo R$ %s; máximo R$ %s; média R$ %s; mediana R$ %s; desvio padrão R$ %s; coeficiente de variação %s%%. Valor unitário (%s): **R$ %s**." % (st["n"], brl_m(st["min"]), brl_m(st["max"]), brl_m(st["media"]), brl_m(st["mediana"]), brl_m(st["dp"]), ("%.1f" % st["cv"]).replace(".", ","), st["usado"], brl_m(st["unitario"])), ""]
        r = x.get("r", {})
        if r.get("termos_usados"):
            m += ["Termos de busca: %s. %s" % ("; ".join(r["termos_usados"]), r.get("filtros", "")), ""]
        m += ["| Nº | Preço (R$) | Unidade | Data | UF | Órgão | Fornecedor | Identificação PNCP | Compatibilidade |", "|---|---|---|---|---|---|---|---|---|"]
        for k, l in enumerate([a for a in amostras if a["chave"] == it["chave"]], 1):
            m.append("| %d | %s | %s | %s | %s | %s | %s | [%s](%s) | %s |" % (k, brl_m(l["preco"]), l["un"], l["data"], l["uf"], l["orgao"], l["fornecedor"], l["id"], l["link"], (l.get("compatibilidade") or "").replace("|", "/")))
        m.append("")
        ds = [d for d in descartes if d["chave"] == it["chave"]]
        if ds:
            m += ["Preços descartados:", ""] + ["- R$ %s (%s): %s" % (brl_m(d.get("preco")), d.get("id"), d.get("motivo")) for d in ds] + [""]
        if r.get("observacoes"):
            m += [r["observacoes"], ""]
    m += ["## 4. Quadro-resumo", "", "| Item | Unidade | Quantidade | Nº de preços | CV (%) | Critério | Unitário (R$) | Total (R$) |", "|---|---|---|---|---|---|---|---|"]
    for x in resumo:
        it, st = x["it"], x["st"]
        q = it.get("quantidade") or 0
        m.append("| %s | %s | %s | %d | %s | %s | %s | %s |" % (it.get("nome"), it.get("unidade", ""), q, st["n"], ("%.1f" % st["cv"]).replace(".", ",") if st["n"] else "", st.get("usado", ""), brl_m(st.get("unitario")), brl_m(st["unitario"] * q) if st["n"] else ""))
    m += ["", "Valor global%s: **R$ %s**." % (" parcial (há item sem preço)" if parcial else "", brl_m(glob)), ""]
    open(o.saida + "_memorial.md", "w", encoding="utf-8").write("\n".join(m))
    for x in resumo:
        st = x["st"]
        print("%-28s %-13s n=%-3d unit=%s cv=%s" % (x["it"]["chave"][:28], x["status"], st["n"], brl(st.get("unitario")), ("%.1f" % st["cv"]) if st["n"] else ""))
    for a in avisos:
        print("AVISO:", a)
    print("GLOBAL%s: R$ %s | %s.xlsx | %s_memorial.md" % (" PARCIAL" if parcial else "", brl_m(glob), o.saida, o.saida))


if __name__ == "__main__":
    main()
# === consolidar.py END ===
```

## Registro de mudanças

- 2026-12-05 (2) — ajustes do juiz após a primeira execução real do Gauntlet Loop na banco-de-precos: fornecedor único por cesta, proibição de reprovar pelo valor, mesmo padrão de semelhança do pesquisador e retirada direta das amostras reprovadas quando restam 5 ou mais aprovadas. Código inalterado.

- 2026-12-05 — v1.2 (`consolidar.py` v1.1): decisões do usuário para toda pesquisa: saneamento pelo box plot com quartis inclusivos no lugar da faixa de 50% a 150% da mediana; método padrão `cv25` (média até 25% de CV, mediana acima; média excepcional abaixo de 3 preços), igual ao da banco-de-precos; Gauntlet Loop com juiz Sonnet (Anexo D, `JUIZ.md`) e até 3 rodadas; subagentes dimensionados pelo limite do provedor. `consolidar.py` testado com cestas sintéticas; juiz ainda não executado em pesquisa real.

- 2026-11-25 — regra 3 ampliada: definir o padrão de qualidade antes da pesquisa e inverter os critérios quando o alvo é alto padrão; swarm executado nesta fonte (8 subagentes em duas rodadas); no prompt, dar o caminho absoluto de gravação (/root/pncp-work/swarm) e chaves próprias em nova rodada. Cesta que combina PNCP e Banco de Preços: duplicidade conferida só entre fontes (mesmo preço e UF), nunca dentro da mesma fonte. Código inalterado.
- 2026-11-16 — v1.1: preços unitários de contratações de lote único pelos arquivos do PNCP (planilha, proposta, análise de proposta); localização por CNPJ do ente; conferências de publicação duplicada, número de item, item anulado e taxa de coordenação; roteiro de investigação de item sem mercado. Indisponibilidade observada em 15/11/2026 (HTTP 503 por horas): parar e avisar, como na regra 9. Código inalterado.
- 2026-11-12 — v1.0: criação. Viabilidade verificada por HTTP sem chave (busca do portal, itens e resultados); teste com 10 itens de TIC (2.660 requisições, cerca de 3 min, de 19 a 138 preços por item); `pncp.py` e `consolidar.py` testados ponta a ponta. Swarm ainda não executado nesta fonte.