---
name: "banco-de-precos"
description: "Operar o Banco de Preços (bancodeprecos.com.br) por HTTP com Python na conta do usuário (pessoal ou institucional): pesquisa de preços públicos (Cotação Rápida) com todos os filtros, detalhes de licitações e propostas, criação de cotação e itens, vínculo de preços, relatórios resumido e completo (PDF/Excel), pesquisa em massa com swarm de subagentes Sonnet e memorial de decisões para o Orçamento Estimado. Usar sempre que o pedido envolver pesquisa de preços, cotação, preço estimado/de referência, valor de mercado, Banco de Preços, IN SEGES 65/2021 ou a fase preparatória de uma contratação (ETP, TR, Orçamento Estimado), mesmo sem citar o sistema. Os relatórios e o memorial alimentam o Orçamento Estimado no SISLOG (skill sislog); a assinatura é no SEI (skill sei-goias)."
---

# Banco de Preços — operação programática

Contém regras de operação, receitas validadas em produção, o cliente Python (`bp.py`), a CLI de leitura dos subagentes (`bpq.py`), o aplicador do orquestrador (`aplicar.py`), o sincronizador de cotação (`reconciliar.py`), o gerador do memorial de decisões (`memorial.py`), o protocolo dos pesquisadores e os campos de configuração (login e senha). Antes de tudo, se algum campo da seção 2 estiver em `PREENCHER`, seguir o **Primeiro uso**. Não depende de pasta do usuário nem de outra skill: tudo é extraído daqui a cada sessão. O corpo descreve o estado atual do conhecimento; a história fica só no Registro de mudanças.

O Banco de Preços é um agregador de resultados de contratações publicados em portais de compras e diários oficiais (dados públicos). Do menu, só interessa **Cotações** → Cotação Rápida (`/PrecosPublicos/Pesquisa`), Minhas Cotações (`/Cotacoes`) e Cotação Nova (`/Cotacoes/Nova`). Não gastar tempo com os demais módulos. Não há ambiente de testes: tudo é produção.

**Lugar no fluxo de trabalho:** a pesquisa de preços daqui produz os relatórios (PDF) e o memorial de decisões (`.md`); no SISLOG (skill sislog) os relatórios entram na contratação como documento externo (tipo 22, Relatório) e o memorial é a base do **Orçamento Estimado** (tipo 10); a assinatura e o trâmite são no SEI (skill sei-goias). Antes de pesquisar, conferir se a contratação já tem cotação ou relatórios prontos (Minhas Cotações, documentos do SISLOG) para não refazer.

## 1. Regras de ouro (ler antes de qualquer coisa)

1. **Uma credencial = uma sessão.** A conta costuma ser institucional e compartilhada por colegas. Um segundo login com sessão ativa é recusado com a página "Acesso Negado! Outra Pessoa Está Utilizando Essas Credenciais!" (cliente: `CredencialEmUso`, código 6). A credencial só volta a ficar livre após **logoff** (libera na hora) ou **5 minutos sem nenhuma requisição** da sessão ativa. Consequências:
   - **O Bootstrap não faz login.** O login acontece no primeiro uso real (`b.conectar()`), **uma única vez** por tarefa; `conectar()` reaproveita `~/bp-work/.sessao.json` e **todos os scripts e subagentes usam essa mesma sessão** (cookies). Subagente **nunca** faz login.
   - **Sempre encerrar com `--sair`** ao fim da tarefa, inclusive se ela falhar: enquanto a sessão estiver aberta, ninguém mais consegue entrar com a conta (nem o usuário pelo navegador). Encadear o logoff na mesma chamada do passo final (`aplicar.py ... --sair`, ou `...; python3 bp.py --sair` em qualquer script), para que sobreviva a erro. Numa tarefa longa (swarm leva 25 min ou mais), **avisar o usuário no início** de que a conta ficará ocupada até o fim.
   - **Depois do logoff, nunca reutilizar cookies antigos:** o `.ASPXAUTH` continua válido no servidor e qualquer requisição com ele reocupa a credencial. O `sair()` apaga `~/bp-work/.sessao.json` e limpa os cookies; nada de cópias da sessão em outros lugares.
   - `CredencialEmUso`: não insistir no login. Avisar o usuário em uma linha (alguém está usando a conta; libera ao sair ou após 5 min sem uso) e perguntar se ele quer que eu tente de novo depois. Nunca fazer laço de tentativas.
2. **Cotações existentes são de colegas: somente leitura.** Alterar, finalizar, desfinalizar, compartilhar ou excluir só cotação criada pelo próprio Claude na tarefa em curso, ou com pedido expresso do usuário que identifique a cotação. Relatório de cotação existente pode ser gerado livremente (não altera a cotação).
3. **Escritas podem "falhar" e ter efeito.** `CriarCotacao` cria a cotação e depois responde erro se a importação de itens falhar; `CriarOuEditarCotacaoItem` cria o item e responde HTTP 500 se faltarem os campos `BuscaItensVM.*`. Nunca repetir escrita às cegas: conferir antes pela listagem ou pela lista de itens (o cliente já faz isso).
4. **`AdicionarPreco` é um interruptor (toggle):** a mesma chamada liga e desliga o preço no item. Antes de vincular, ler os preços do item (`precos_item`) e não chamar para o que já está lá (o `aplicar.py` já faz isso). `FlagIsChecked: true` na resposta = preço ficou no item.
5. **Método de cálculo padrão: box plot seguido de média ou mediana pelo coeficiente de variação**, por decisão do usuário (05/12/2026), para toda pesquisa. O `aplicar.py` saneia cada cesta pelo box plot, em aplicação única nas cestas com 3 ou mais preços (quartis inclusivos, como o QUARTIL.INC do Excel; exclui os preços abaixo de máx(0; Q1 − 1,5 × AIQ) ou acima de Q3 + 1,5 × AIQ, sendo AIQ = Q3 − Q1), vincula só os preços remanescentes e define a fórmula do item: `MEDIA_PRECOS` se o CV dos remanescentes for de até 25%, `MEDIANA_PRECOS` se for maior; com menos de 3 preços, `MEDIA_PRECOS` em caráter excepcional, com justificativa e aprovação da autoridade (art. 9º, § 4º, do Decreto estadual nº 9.900/2021). Com poucas amostras o box plot exclui pouco (com 3 preços, nada), e dois preços altos juntos escapam dele até cerca de 8 amostras; nesses casos o CV sobe e a fórmula passa à mediana, que não se desloca. Quando a contratação já tiver Orçamento Estimado com outro método, replicá-lo (`"metodo": "fixo"` no plano e a fórmula em cada item). O relatório recalcula pelo método da configuração do relatório, não do item: o `aplicar.py` passa `config={"formulaCotacaoItem": ...}` com a fórmula comum a todos os itens (o relatório a nomeia) ou `CALCULO_ITEM` ("Utilizar cálculo de cada item") quando os itens tiverem fórmulas diferentes.
6. **Cotação com 100% dos itens precificados é finalizada automaticamente** e sai de "Em Andamento" para "Finalizadas" (configuração da conta). Para incluir item ou preço depois, desfinalizar (`b.finalizar(id, False)`) — só em cotação própria.
7. **O relatório imprime o IP de geração.** Pela nuvem sai um IP dos EUA; o usuário confirmou (26/10/2026) que isso não é problema: gerar pela nuvem normalmente.
8. **Toda pesquisa entrega, junto com os relatórios, o memorial de decisões (`.md`).** Regra do usuário (26/10/2026): sempre que gerar os relatórios de uma pesquisa, entregar também `memorial_pesquisa_precos_cotacao_<id>.md`, com as decisões tomadas e os critérios adotados. Ele é a base do documento de **Orçamento Estimado** da fase preparatória (metodologia, explicação da pesquisa de preços, valores unitários e totais). Como fazer: seção 7, passo 5, e Anexo D.
9. **Objeto semelhante basta.** Para a pesquisa de preços, o objeto não precisa ser idêntico, só semelhante (orientação do usuário, 26/10/2026). Quando um item não alcança 3 preços compatíveis, ampliar a busca com outras palavras-chave e com itens ou perfis semelhantes, registrando em cada preço se é exato ou semelhante e por quê.
10. **Definir o padrão de qualidade antes de pesquisar (25/11/2026).** Em serviços cujo preço depende do padrão (alimentação, hospedagem, eventos), perguntar ao usuário ou fixar no plano qual é o nível buscado antes de disparar a pesquisa. Quando o alvo é alto padrão, o critério se inverte: só entra o registro cuja descrição comprova o padrão (pegar o tipo superior de editais com vários tipos), o padrão comum é descartado, preço alto não é motivo de exclusão e o saneamento pelo box plot não se aplica (`aplicar.py --sem-saneamento`); a abrangência costuma ter de ser nacional. A instrução "especificação superior não é semelhante" e o saneamento estatístico, usados sem essa definição, empurram a cesta para o padrão básico.

## 2. Configuração (campos desta skill)

```
USUARIO = "PREENCHER"
SENHA = "PREENCHER"
```

- `USUARIO` e `SENHA`: login (e-mail) e senha da conta do Banco de Preços. `PREENCHER` = campo ainda não configurado; o Bootstrap avisa com `CONFIGURACAO_PENDENTE: <campos>` e sai com código 3.

### Primeiro uso

Com algum campo em `PREENCHER`, fazer a configuração antes da tarefa pedida:

1. Em uma mensagem curta e informal, explicar que a skill precisa de uma configuração inicial, feita uma única vez, e pedir o login e a senha da conta do Banco de Preços; perguntar também se a conta é compartilhada com colegas (se for, avisar que, enquanto a skill trabalha, ninguém mais consegue entrar com ela). Na mesma mensagem, avisar que login e senha ficarão gravados no texto da própria skill, em arquivo guardado na nuvem da Anthropic junto com a conta Claude da pessoa; que, ao responder, ela concorda com isso; e que a skill configurada não deve ser compartilhada com ninguém, nem pelas configurações do Claude nem pelo envio do arquivo: quem quiser usá-la instala a versão original e faz a própria configuração.
2. Testar com os dados da conversa, sem gravá-los: `CFG_USUARIO='<login>' CFG_SENHA='<senha>' python3 - "$f" <<'PY'` no Bootstrap (aspa simples dentro de um valor se escreve `'\''`) e, em seguida, `cd ~/bp-work && python3 bp.py --login; python3 bp.py --sair` (uma única tentativa de login, com logoff logo depois para liberar a conta). Recusa (`CREDENCIAIS_INVALIDAS`) → informar e pedir que a pessoa confira os dados; nova recusa → parar, **sem insistir**. `CREDENCIAL_EM_USO` → regra de ouro 1.
3. Propor esta skill com os dois campos preenchidos, pela ferramenta de proposta de skill no modo de edições (uma edição que troca o bloco de campos), e avisar em uma linha que basta salvar o cartão. Até lá, todo Bootstrap da conversa usa as variáveis `CFG_*`.
4. Seguir com a tarefa pedida.

Instalar uma versão nova da skill por cima da configurada devolve os campos a `PREENCHER`: o primeiro uso se repete.

### Senha recusada depois de configurada

- Login recusado (`CREDENCIAIS_INVALIDAS`, código 3; sugere troca de senha): pedir a senha atual ao usuário em uma frase, refazer o Bootstrap com `CFG_SENHA='<senha>'` e fazer **uma única** tentativa. Se funcionar, ao fim propor a skill com o campo `SENHA` atualizado. Se for recusado de novo, informar e parar (não bloquear a conta).
- Não repetir a senha em respostas nem gravá-la na memória ou em arquivo que não seja `~/bp-work/.cred.json` (modo 0600, apagado com a sessão).

## 3. Onde executar

O site responde normalmente da nuvem do Claude (login, pesquisas, detalhes, criação de cotação, relatórios, sem quedas desde 25/10/2026). Padrão: **shell da nuvem** (ferramenta Bash); o diretório corrente volta a `/home/claude` a cada chamada e `~` é `/root`, por isso toda chamada começa com `cd ~/bp-work`. Subagentes rodam no mesmo ambiente e enxergam `~/bp-work`. O computador do usuário só seria alternativa se a nuvem perdesse o acesso ao site; nesse caso a sessão é a mesma credencial, então encerrar a da nuvem antes. Se a ferramenta Bash recusar uma chamada por "auto mode classifier gave no verdict", repetir a mesma chamada uma vez.

## 4. Bootstrap (início de cada tarefa)

Um comando: extrai cliente, CLI, aplicador, sincronizador, memorial, protocolos do pesquisador e do juiz e configuração desta skill para `~/bp-work`, confere o md5 e faz uma conferência **local** (sintaxe, credenciais, sessão gravada). **Não faz login nem toca a rede** — a credencial é compartilhada e só é ocupada no primeiro uso real.

```bash
f=$(find /mnt/skills ~/.claude/skills -path '*banco-de-precos/SKILL.md' -print0 2>/dev/null | xargs -0 -r ls -t | head -1)
python3 - "$f" <<'PY' &&
import sys,os,re,json
t=open(sys.argv[1],encoding='utf-8').read()
d=os.path.expanduser('~/bp-work'); os.makedirs(d+'/swarm',exist_ok=True); os.makedirs(d+'/rel',exist_ok=True)
for nome in ('bp.py','bpq.py','aplicar.py','memorial.py','reconciliar.py'):
    c=re.search(r'^# === %s BEGIN ===\n(.*?)^# === %s END ===$'%(re.escape(nome),re.escape(nome)),t,re.S|re.M).group(1)
    open(os.path.join(d,nome),'w',encoding='utf-8').write(c)
pr=re.search(r'^<!-- PROTOCOLO BEGIN -->\n(.*?)^<!-- PROTOCOLO END -->$',t,re.S|re.M).group(1)
open(d+'/swarm/PROTOCOLO.md','w',encoding='utf-8').write(pr)
jz=re.search(r'^<!-- JUIZ BEGIN -->\n(.*?)^<!-- JUIZ END -->$',t,re.S|re.M).group(1)
open(d+'/swarm/JUIZ.md','w',encoding='utf-8').write(jz)
g={k:os.environ.get('CFG_'+k) or re.search(r'^%s = "(.*)"$'%k,t,re.M).group(1) for k in ('USUARIO','SENHA')}
falta=[k for k,v in g.items() if v in ('','PREENCHER')]
if falta:
    print('CONFIGURACAO_PENDENTE:',','.join(falta)); sys.exit(3)
fd=os.open(d+'/.cred.json',os.O_WRONLY|os.O_CREAT|os.O_TRUNC,0o600)
open(fd,'w',encoding='utf-8').write(json.dumps({'usuario':g['USUARIO'],'senha':g['SENHA']}))
PY
cd ~/bp-work && md5sum bp.py bpq.py aplicar.py memorial.py reconciliar.py && python3 -m py_compile bp.py bpq.py aplicar.py memorial.py reconciliar.py && python3 bp.py
```

md5 esperados (v1.8): `bp.py` 1c484bba016e62b5d3f9680ce36f7ce2 · `bpq.py` 5866a10d296a909aa7ba6a3eda3dfa3b · `aplicar.py` 64dce849bf3d4ace76fbac94e45a47a2 · `memorial.py` 58442d6edb7956d5d92f44409345ae33 · `reconciliar.py` b52e59df4c515360d079b7efa0c49a23. A última linha imprime `PRONTO: ...` sem login; `CONFIGURACAO_PENDENTE` = seção 2, **Primeiro uso**.

Se a cópia sincronizada da skill não for encontrada, gravar os blocos com heredoc (`cat > ~/bp-work/bp.py <<'EOF' … EOF`) e criar `.cred.json` a partir da seção 2.

Linha de comando do cliente: `python3 bp.py` (conferência local) · `python3 bp.py --login` (login ou reaproveitamento da sessão, teste de fumaça) · `python3 bp.py <termo>` (pesquisa rápida) · `python3 bp.py --sair` (logoff; imprime `SESSAO_ENCERRADA`). Nos scripts: `sys.path.insert(0, os.path.expanduser('~/bp-work')); from bp import BP; b = BP(); b.conectar()` e, no fim, `b.sair()` dentro de `finally`.

**Ao terminar a tarefa, sempre:** `cd ~/bp-work && python3 bp.py --sair` (ou `aplicar.py ... --sair`), encadeado na mesma chamada do último passo.

## 5. Receitas validadas (cliente `bp.py`)

| Tarefa | Chamada |
|---|---|
| Sessão | `b.conectar()` (login só aqui; reaproveita a sessão gravada) · `b.carregar_sessao()` (só reaproveita; False se expirou ou não há) · `b.sair()` (logoff + apaga a sessão; True se enviou o logoff) |
| Pesquisar | `r = b.pesquisar(termo, periodo=..., ufs=[...], tipo=..., ...)` → `r["precos"]` (24 por página), `r["total"]`, `r["paginas"]`, `r["facetas"]`, `r["estado"]`, `r["filtros_aplicados"]` |
| Página N | `b.pesquisar(termo, ..., pagina=N)` (sem estado no servidor; basta repetir os mesmos filtros) |
| Ordenar | `ordem="PrecoUnitario"|"Data"|"Quantidade"|"QuantidadeFornecedor"|"UF"|"Produto"|"Relevancia"`, `crescente=True` |
| Refinar resultado | `b.pesquisar(termo, ..., estado=r["estado"], refinar={"unidades": [...], "fontes": [...], "modalidades": [...], "produtos": [...], "setores": [...], "palavra_chave": "...", "valor_min": 15, "valor_max": 40, "qtd_min": .., "qtd_max": .., "data_min": "aaaa-mm-dd", "data_max": "aaaa-mm-dd"})` — valores das listas = os de `r["facetas"]` |
| Detalhes de um preço | `d = b.detalhes(preco)` → `d["licitacao"]` (Identificação, Órgão, Modalidade, Critério, Data, Objeto, Lote/Item, Descrição, Homologação, SRP, Fonte, links da contratação/anexos/termo de homologação) e `d["propostas"]` (cnpj, fornecedor, vencedor, inicial, final, marca, modelo) |
| Minhas Cotações | `b.listar_cotacoes("andamento"|"finalizadas", pagina=1, termo="", ordem="DATA_DECRESCENTE")` → id, data, nome, itens, anexos, % preços |
| Itens / preços de uma cotação | `b.itens(id, pagina=1)` → valor global + itens da página (50 por página: id, possui_precos, quantidade, resumo) + `paginas`; `b.itens_todos(id)` → todos os itens; `b.precos_item(id_item)` → preços vinculados, desvio padrão, coeficiente de variação |
| Nova cotação | `cid = b.criar_cotacao(nome, observacao)` (confere pela listagem) |
| Novo item | `iid = b.criar_item(cid, nome, descricao, quantidade, unidade="Unidades", formula="MEDIA_PRECOS")` (unidade pelo nome do sistema: `b.unidades(cid)`; ex. "Resmas", "Unidades", "Caixas", "Pacotes", "Serviços", "Meses", "Horas") |
| Editar / excluir item | `b.criar_item(cid, nome, descricao, quantidade, unidade, formula, id_item=iid)` altera nome, descrição, quantidade e unidade; `b.excluir_item(iid)` exclui o item com os preços vinculados (só em cotação própria; finalizada: desfinalizar antes) |
| Vincular preço | `b.alternar_preco(cid, iid, preco, estado_ou_{})` — toggle! (regra 4). Não precisa de pesquisa no contexto do item |
| Trocar a fórmula de preço vinculado | `b.alterar_formula(iid, id_produto, "PRECO_FORNECEDOR_VENCEDOR")` (cotação não finalizada; ids de `precos_item`; não aciona o toggle) |
| Finalizar | `b.finalizar(cid, True|False)` |
| Sincronizar cotação com as cestas | `python3 reconciliar.py swarm/plano.json [--so chave1,chave2] [--seco]` — desliga os preços vinculados que saíram da seleção e liga os que faltam; `--seco` só lista as diferenças; cotação finalizada: desfinalizar antes (regra 6) |
| Relatório | `b.relatorio(cid, resumido=True|False, formato="pdf"|"excel", destino=..., config={"formulaCotacaoItem": "MEDIA_PRECOS"})` → caminho do arquivo (~10 s; o servidor gera de forma assíncrona e o cliente espera; cotação de centenas de itens: alguns minutos e ZIP com partes, Anexo A) |
| Excluir cotação própria | `b.excluir_cotacao(cid)` (vai para "Restaurar"; reversível) |
| Swarm: aplicar e encerrar | `python3 aplicar.py swarm/plano.json --relatorios resumido,completo --sair` (seção 7) · `python3 memorial.py ...` (sem rede) |

**Relatórios — "sintético" e "completo":** sintético = **Relatório Resumido** (`resumido=True`: tabela de itens com quantidade, preço estimado, total, % do valor global, método matemático, gráficos; 1 página por poucos itens). Completo = **Relatório de Cotação** (`resumido=False`: tudo do resumido + por item cada preço com fonte e inciso do art. 5º da IN 65/2021, órgão, CNPJ, modalidade, objeto, data, homologação, identificação da licitação, fornecedores com propostas e contato). Ambos trazem código de validação e link de certificado de autenticidade. Excel completo também validado (`formato="excel"`).

## 6. Pesquisa — filtros e valores

Parâmetros de `pesquisar` (formulário principal da Cotação Rápida); todos expostos em `bpq.py` para os subagentes (Anexo C):

- `periodo`: `ULTIMOS_30_DIAS`, `ULTIMOS_60_DIAS`, `ULTIMOS_90_DIAS`, `ULTIMOS_120_DIAS`, `ULTIMOS_6_MESES`, `ULTIMO_ANO` (padrão), `ULTIMOS_2_ANOS`; ou `data_ini`/`data_fim` "dd/mm/aaaa" (personalizado).
- `ufs`: siglas (`["GO","DF"]`); `-1` = "Minha região".
- `tipo` (abas da IN 65/2021, art. 5º): `Todos` (Principais Resultados), `SomenteComprasNet` (Inc. I — Compras Governamentais), `SomenteNaoComprasNet` (Inc. II — outros entes públicos). Incisos III (outras mídias), IV (cotação com fornecedor) e V (notas fiscais) existem na tela mas não foram mapeados.
- `termo_exato` ("Apenas o termo digitado") e `por_objeto` ("Pesquisar pelo Objeto"): ambos funcionam (27/10/2026: 263 → 120 e 263 → 14 resultados para "papel sulfite a4" em GO); não aparecem em `filtros_aplicados`.
- `legislacao`: `2` = IN 65/2021 (Lei 14.133, padrão), `1` = IN 73/2020 (Lei 8.666), `0` = não se aplica.
- `modalidades`: `PREGAO`, `PREGAO_ELETRONICO`, `DISPENSA`, `INEXIGIBILIDADE`, `CONCORRENCIA`, `CONCURSO`, `LEILAO`, `DIALOGO_COMPETITIVO`.
- `ambitos`: `1` Federal, `2` Estadual, `3` Municipal, `4` Internacional, `5` Geral, `6` Privado, `7` Sistema S, `8` Economia Mista, `9` Estatal, `10` Conselho de Classe, `11` Público. Funciona (27/10/2026: Estadual 14, Municipal 217 de 263); não aparece em `filtros_aplicados`.
- `portes` (vencedor): `MICROEMPRESA`, `EMPRESA_PEQUENO_PORTE`, `GRUPO_1_GRANDE_PORTE`, `GRUPO_2_GRANDE_PORTE`, `GRUPO_3_MEDIO_PORTE`, `GRUPO_4_MEDIO_PORTE`. Filtra para ME, EPP e Grupo II (27/10/2026: 110, 27 e 8 de 263; ME+EPP = 137); com Grupo I, III e IV o total não mudou (filtro sem efeito para esses valores). O rótulo em `filtros_aplicados` lista **todos** os portes sempre: conferir pelo total.
- `qtd_fornec` + `qtd_operador` (`Maior`|`Menor`|`Igual`): número de fornecedores da licitação. Funciona desde o cliente v1.3 (27/10/2026: `> 3` deixou 11 de 263); antes o campo ia com o nome errado e era ignorado.
- Outros: `marca`, `modelo`, `cnpj` (+ `so_vencedor=True` = "Apenas Propostas Vencedoras"), `referencia` (nº da licitação), `instituicao` (UASG/órgão), `me_epp`, `sustentaveis`, `srp`, `homologados`, `catmat`/`catser` (não validados individualmente).
- **`materiais_servicos` não tem efeito** ("Todos", "Materiais" e "Servicos" devolvem a mesma contagem e o rótulo sai trocado: "Apenas Materiais" aparece sempre). Não usar; `bpq.py` não o expõe.

Cada linha de `r["precos"]`: `id_produto`, `id_fonte_pesquisa`, `formula` (cálculo do preço da linha; segue a fórmula padrão da conta, hoje `PRECO_FORNECEDOR_VENCEDOR` = proposta final do vencedor), `fonte` (Compras.gov.br, PNCP, Licitanet, Portal de Compras Públicas, Sistema de Logística de Goiás etc.), `descricao`, `descricao_completa`, `preco`, `quantidade_unidade`, `uf`, `data` (dd/mm/aa), `qtd_fornecedores` (pode ser "N/A").

Observações de campo:
- A busca é por relevância e traz muito ruído (ex. "grampeador" traz grampos; "papel sulfite A4" traz timbrados a R$ 0,09). Refinar por unidade, faixa de preço e palavra-chave é o que dá qualidade; `termo_exato` e `por_objeto` cortam bem o ruído de descrição.
- `r["total"]` é a contagem antes do refino; com refino, estimar por `paginas × 24`.
- Unidades vêm como o órgão cadastrou ("UN", "UNIDADE", "UND", "CX", "RESMA", "EMBALAGEM 500 FL"…): selecionar todas as equivalentes.
- Pesquisas simultâneas na mesma sessão funcionam (7 em 10,9 s contra ~2 s cada em série). Detalhes ~1 s.
- **Serviços continuados (perfis, postos):** o "preço unitário" muitas vezes é o valor de um perfil para o contrato inteiro (12, 20, 24 meses), e não o mensal. A unidade do sistema não basta para decidir; é preciso ler o Objeto e a Descrição no `detalhes`. Só vincular à cotação preços na mesma base do item (ex.: mensal). Os de período inteiro vão para o memorial como referência complementar mensalizada (campo `convertidos` do JSON) e não são vinculados, porque a cotação calcula a média dos valores como registrados.
- **Preço adotado: o do fornecedor vencedor (`PRECO_FORNECEDOR_VENCEDOR`)**, por decisão do usuário (05/11/2026), como recomenda o Guia de Boas Práticas na Pesquisa de Preço da CGE-GO (2026, p. 15) para o art. 6º, III, do Decreto estadual nº 9.900/2021. A fórmula padrão da conta foi alterada em Configurações > Fórmulas (só esse campo; antes `MEDIANA_MELHOR_LANCE`, a mediana das propostas finais de todos os participantes, de 32% a 107% acima do vencedor num pregão conferido) e vale para toda a conta institucional; desde então as linhas da pesquisa e os vínculos novos vêm com a fórmula do vencedor. Preço já vinculado com outra fórmula: `alterar_formula` (seção 5). Linha antiga com `MEDIANA_MELHOR_LANCE` (cache ou JSON de pesquisa anterior): o vencedor está nas propostas do `detalhes` (`vencedor` = true, valor `final`); em licitação com um único proponente, coincide com o valor da linha. Nos textos do Orçamento, registrar o critério na metodologia.
- Perfis de TI raros no último ano (DevOps, Front-end/UX, IA): a cesta só fecha com perfis semelhantes (regra 9).

## 7. Pesquisa em massa: Gauntlet Loop com subagentes (Sonnet)

Toda pesquisa com subagentes segue o Gauntlet Loop (decisão do usuário, 05/12/2026): quem monta a cesta não é quem a aprova. O orquestrador (agente principal, Opus) planeja, despacha, grava e consolida; pesquisadores Sonnet montam as cestas; um juiz Sonnet, em contexto separado, confere cada cesta na fonte contra o padrão objetivo do Anexo E. Divisão de papéis — **subagentes só leem; o orquestrador é o único que grava e o único que faz login**:

1. **Preparar (orquestrador):** Bootstrap; avisar o usuário de que a conta institucional ficará ocupada durante a pesquisa; `python3 bp.py --login` (ou `b.conectar()`). Fazer uma sondagem rápida com `bpq.py` para ver como o mercado registra o objeto (unidade, base temporal, termos que funcionam) e usar isso nos prompts. Montar a lista de itens com chave, nome, descrição, quantidade, unidade do sistema (a fórmula é definida pelo `aplicar.py`, regra 5). A unidade de cada item segue a base predominante no mercado, vista na sondagem (ex.: papel higiênico rolão por pacote com 8 rolos), para que a cesta não dependa de conversões. Gravar `~/bp-work/swarm/plano.json` (formato no docstring de `aplicar.py`), com `"cotacao": {"id": null, "nome": "..."}`. Limpar resultados antigos de `~/bp-work/swarm/*.json` e `decisoes.md` (exceto `plano.json`) se for outra pesquisa.
2. **Dimensionar e disparar:** quanto mais subagentes em paralelo, mais rápida a pesquisa. Usar o maior número que o limite de uso do provedor de IA comporte para o tamanho da pesquisa, com 1 a 4 itens por pesquisador (de 3 a 10 na pesquisa de grande porte, seção 7.1). Na mesma sessão do Banco de Preços, até 12 subagentes simultâneos funcionaram sem queda (245 itens); acima disso não há medida: subir aos poucos e, se o `bpq.py` devolver `SESSAO_INVALIDA` ou erros em série, reduzir a onda seguinte à metade. Os pesquisadores de uma onda vão numa única mensagem com várias chamadas da ferramenta Agent (`subagent_type: general-purpose`, `model: sonnet`). Prompt de cada um (modelo):
   > Leia e siga rigorosamente o protocolo em ~/bp-work/swarm/PROTOCOLO.md. Você é um pesquisador de preços públicos (somente leitura) no Banco de Preços para uma cotação da <órgão>. Itens deste lote: 1. chave "<chave>" — <descrição completa>. Demanda: <qtd> <unidade>. … Grave ~/bp-work/swarm/<chave>.json para cada item e responda com as linhas-resumo.
   Acrescentar no prompt particularidades do item: equivalentes aceitos, níveis/especificações a excluir, base temporal esperada do preço (para serviços continuados, pedir a classificação mensal nativo × período inteiro e o campo `convertidos`), região, período e candidatos já vistos na sondagem.
3. **Julgar (juiz) e reparar:** cada cesta gravada vai a um subagente juiz novo (`model: sonnet`), sem o histórico do pesquisador; um juiz pode julgar várias cestas. Prompt (modelo):
   > Leia e siga rigorosamente o protocolo em ~/bp-work/swarm/JUIZ.md. Você usa o Banco de Preços só em leitura, com a sessão do orquestrador. Julgue as cestas destes itens: 1. chave "<chave>" — <descrição completa>. Unidade e base: <unidade e base temporal>. Demanda: <qtd>. … Janela: <período>. Contratações a excluir: <nenhuma ou identificação>. Grave ~/bp-work/swarm/<chave>.juiz.json para cada item e responda com uma linha por item.
   O prompt do juiz traz o mesmo padrão de semelhança dado ao pesquisador (o que serve e o que não serve). Quando a reprovação se resume a amostras falhas e restam ao menos 5 aprovadas, o orquestrador retira as falhas, registra cada uma em `descartados_relevantes` com o motivo do juiz e dá a cesta por aprovada, sem nova rodada. Nos demais casos, a cesta reprovada volta ao mesmo pesquisador (SendMessage retoma o contexto) com as falhas do veredito; ele regrava o JSON e a cesta é julgada de novo. São até 3 rodadas; persistindo a reprovação, o item segue ao usuário como item com poucos preços, com a investigação da seção 7.1. O orquestrador ainda confere: ids copiados corretamente; afirmações dos subagentes sobre o cálculo do preço (conferir no `detalhes` quando sustentarem uma decisão: já houve subagente afirmando errado que o valor atribuído era o preço de referência); veredito `APROVADA` posterior à última gravação do JSON (horário dos arquivos: subagentes retomados podem reenviar o relatório final mais de uma vez). Quando o mesmo pregão e fornecedor tiver o mesmo valor para dois perfis do mesmo item, o orquestrador mantém um só e registra o outro em `descartados_relevantes`. O mesmo preço pode compor itens diferentes se for semelhante a ambos. O saneamento estatístico e a fórmula não são feitos à mão: ficam com o `aplicar.py` (regra 5).
4. **Sanear, aplicar e encerrar a sessão:** `cd ~/bp-work && python3 aplicar.py swarm/plano.json --relatorios resumido,completo --sair` → saneia cada cesta pelo box plot e define a fórmula de cada item pelo CV (regra 5; para conferir antes, sem rede e sem login: `--so-sanear`), cria (ou reaproveita) a cotação e os itens, vincula os preços sem acionar o toggle duas vezes, grava os ids no plano, gera os relatórios em `~/bp-work/rel` com a fórmula correta e faz o logoff (também em caso de erro). É idempotente: pode ser repetido após correções (faz login de novo se preciso); o saneamento é aplicado uma vez por cesta (chave `saneamento` no JSON) e vale de novo para a cesta que o pesquisador regravar, e a fórmula de item já existente é ajustada quando o CV a muda. Cesta alterada depois de aplicada: `reconciliar.py` desliga da cotação os preços que saíram.
5. **Memorial e entrega (sem rede):** escrever `~/bp-work/swarm/decisoes.md` (roteiro no Anexo D) e gerar o memorial: `cd ~/bp-work && python3 memorial.py swarm/plano.json --decisoes swarm/decisoes.md --saida rel/memorial_pesquisa_precos_cotacao_<id>.md --valor-global "R$ ..."`. Conferir no memorial gerado os números citados em `decisoes.md` (coeficientes de variação, percentuais). Enviar **sempre juntos** o memorial e os relatórios (SendUserFile) e resumir em poucas linhas (valor global, itens com ressalva). Se algum passo depois do `--sair` precisar do site, encerrar de novo com `python3 bp.py --sair`.

Por que assim: um único login (regra 1); gravação centralizada evita toggle duplicado e cotação/item criados em duplicidade (regras 3 e 4); o gargalo é o julgamento de compatibilidade, que é onde o paralelismo rende — a parte HTTP é rápida.

**Medidas de referência:** 5 itens de TIC (05/12/2026), 5 pesquisadores e 5 juízes em paralelo, duas rodadas de julgamento: cerca de 9 min do disparo ao memorial, com aplicação e relatórios em 1 min e de 85 a 105 mil tokens por subagente; 10 itens de consumo, 10 pesquisadores e 10 juízes: cerca de 10 min; 20 itens mistos com 4 serviços, 10 pesquisadores com 2 itens cada e 10 juízes: cerca de 14 min, sem queda da sessão; papelaria, 3 subagentes × 2 itens, 6 preços por item, ~1 min (100 mil tokens por subagente); serviços de TI, 7 perfis, 4 subagentes em duas rodadas (a segunda para ampliar com semelhantes), ~25 min e 150–220 mil tokens por subagente; aplicação e dois relatórios em ~40 s; memorial instantâneo. Para centenas de itens: ondas sucessivas dimensionadas como no passo 2, com o juiz trabalhando na onda anterior enquanto a seguinte pesquisa; o orquestrador aplica cada onda assim que aprovada pelo juiz (o `aplicar.py` aceita plano parcial: itens sem JSON ficam como `SEM_RESULTADO` e são completados na rodada seguinte; sem `--sair` entre ondas). Se `bpq.py` devolver `SESSAO_INVALIDA` (sessão caiu por inatividade longa), o orquestrador faz `python3 bp.py --login` e reenvia a onda.

### 7.1 Pesquisa de grande porte (Orçamento Estimado com centenas de itens)

Validado em 05/11/2026 (OE da contratação de eventos SISLOG 121598: 245 itens, cerca de 2.050 preços, 1.819 do BP, cotação 13474059).
- **Método estatístico:** o padrão da regra 5 (box plot com quartis inclusivos; CV ≤ 25% → média, senão mediana; N < 3 → média excepcional), que foi o deste Orçamento Estimado validado. Quando a contratação já tem Orçamento Estimado com outro método, ler o documento e replicar seu formato e seu saneamento.
- **Fontes:** os preços contratados ou registrados que o usuário reunir (contratos a substituir, atas de outras contratações) entram sempre na cesta; editais, TR, ETP e orçamentos de terceiros são referência complementar, fora da série.
- **Atualização dos contratos e atas (decisão do usuário, 05/11/2026):** os preços desses instrumentos (art. 6º, V, do Decreto estadual nº 9.900/2021) são atualizados pelo índice de reajuste previsto no instrumento (IPCA, na falta de índice específico), da data-base (mês de publicação do edital de origem, quando o orçamento estimado não tiver data no instrumento) até o último índice divulgado na data da pesquisa, com fator e memória de cálculo por amostra. Preços do BP ficam em valor nominal. Série do IPCA: tabela SIDRA 1737 ou SGS 433 do Banco Central, lidas pela leitura de páginas (o terminal não alcança essas APIs).
- **Itens com menos de três preços:** antes da exceção do art. 9º, § 4º, sondar especificações alternativas (mais simples ou mais comuns), fusão com item vizinho ou composição de itens já precificados, com subagentes de leitura; a decisão de alterar o catálogo é do usuário. Ampliar o BP para dois anos esbarra no art. 6º, III, do Decreto (último ano); a exceção do art. 5º, § 3º, da IN SEGES 65/2021, adotada pelo Guia da CGE-GO, exige atualização por índice e justificativa.
- **Arquitetura (gauntlet):** pesquisador Sonnet por lote de 3 a 10 itens grava a cesta em JSON (amostras com base identificada, fator, classe e base temporal; reserva por data; descartados com motivo; justificativa de N; decisões) → juiz Sonnet independente (Anexo E) confere cada amostra na fonte e grava o veredito → reparo pelo mesmo pesquisador (SendMessage) → novo julgamento, até 3 rodadas → consolidação pelo orquestrador. Ao fim, rodada de duplicidade entre itens e conferência final independente do documento (recálculo, evidência por página, coerência dos textos).
- **Ordem de seleção (cega ao preço):** contratos e atas da Administração sempre; no BP, base temporal explícita antes da não declarada, idêntico antes de semelhante, direto antes de convertido, licitação mais recente primeiro, desempate pelo menor número de item; meta 10, máximo 14; até 2 registros por órgão (UASG); base não declarada preferencialmente até 4; só o último ano contado da data da pesquisa; reserva por data obrigatória.
- **Exclusividade entre itens:** cada registro integra a cesta de um só item, o de que é idêntico ou mais próximo; o que corresponde a outro item do catálogo não completa a cesta; categoria superior sem item próprio completa como semelhante; sem o atributo que distingue os tipos, o registro vai ao tipo mais baixo. Exceção documentada: item com N=0 após busca ampliada pode usar registros do item mais próximo, que permanecem nele.
- **Conversões e bases:** só com parâmetro declarado na fonte; preço de diária não vira preço de evento; hora declarada converte para a jornada do item; em hospedagem, "unidade" é diária. Buscar também com refino de unidade de diária (`--un "DIÁRIA,DIARIA,DIA"` no `bpq.py`): sem ele, muitos registros de diária ficam fora das primeiras páginas.
- **Textos do Orçamento:** o documento vai a órgãos jurídicos e de controle. As fichas descrevem só a cesta final, sem histórico de pesquisa (entrou/saiu, reserva, revisão, juiz, verificador, nomes de ferramenta); por isso os textos são redigidos ao fim, a partir das amostras finais, com conferência automática de termos proibidos. A memória da pesquisa (planilha com amostras, critérios, descartados e não selecionados) acompanha o OE.
- **No BP:** um item da cotação por item do catálogo com preço do BP (itens só com contrato/ata ficam fora), unidade do catálogo mapeada para a lista de `b.unidades(cid)`; vincular com `aplicar.py`; mudanças posteriores com `reconciliar.py`; relatórios por último. Reformulação do catálogo depois de montada a cotação: desfinalizar, excluir os itens que saíram (`b.excluir_item`), renomear os alterados (`b.criar_item(..., id_item=...)`), gerar o plano novo, `aplicar.py` (para itens que só agora têm preço do BP, um plano parcial basta), `reconciliar.py`, conferir com `--seco` e com a contagem de itens da cotação, finalizar e gerar os relatórios. Cada preço é citado na ficha pela página do relatório completo (blocos "Preço (...) N:" e "Lote/Item"; bloco que atravessa a página: "p. N–M").
- **Reformulação em escala (validada em 06/11/2026):** desfinalizar; excluir itens fora do plano e duplicados; renomear os alterados (o `resumo` de `itens_todos` vem como "<ordem> CATnnn Nome ..." e pode trazer preço e quantidade no fim: retirar o número inicial antes de comparar o nome); regenerar o plano com a fórmula do vencedor nos selecionados; `aplicar.py`; `reconciliar.py`; `alterar_formula` em todos os preços vinculados que ainda estejam com outra fórmula; conferir a contagem; finalizar; relatórios. Exclusão ou renomeação: cerca de 10 s cada.
- **Continuidade:** em queda do site (Cloudflare 524 por horas, 06/11/2026), pesquisadores e juízes continuam pelo cache local (`~/bp-work/cache/rows` e `det`, gravados pelo `bpq.py`), sem laço de novas tentativas; o que exigir consulta nova fica para a volta do site. Queda do proxy no meio de `aplicar.py` (`ProxyError ... Connection reset by peer` em `BuscarItens`): esperar um minuto, reconectar e repetir o `aplicar.py` inteiro, que é idempotente (encadear até três tentativas no script do orquestrador). Subagentes interrompidos por limite de uso são retomados por SendMessage depois da liberação. O relato final do pesquisador pode afirmar o que não gravou (troca de amostra relatada e não gravada): o orquestrador confere no arquivo as listas de amostras (número e id) antes de mandar ao juiz. Processos longos do orquestrador rodam com a execução em segundo plano da ferramenta (comandos com `nohup` ou `&` são encerrados ao fim da resposta).
- **Medidas:** cerca de 50 lotes de pesquisa e verificação em ondas de até 12 subagentes; vincular 1.800 preços leva cerca de 1 h; trocar a fórmula dos preços vinculados: cerca de 1.200 trocas em quase 2 h, com o servidor lento (cerca de 20 s por leitura de item); três processos em paralelo não aceleraram de forma perceptível; o relatório completo de 1.461 páginas saiu em ZIP de 4 partes em cerca de 4 min.

- **Regras de seleção decididas pelo usuário (16/11/2026):** nos itens cobrados por tempo (diária, hora, período), a base de cobrança declarada na fonte vem antes do objeto exato na ordem de seleção; preços de contratos e atas de órgãos do próprio ente permanecem na cesta independentemente da ordem; refeições e produtos por unidade seguem classe > região > data; o limite por fornecedor é conferido pela raiz do CNPJ (o mesmo fornecedor aparece com grafias diferentes); a data que vale para a janela é a do resultado ou da homologação, não a da sessão que a linha da pesquisa mostra; conversão só por dias efetivos declarados, nunca por rateio de período mínimo ou máximo. Quando o usuário dispensar cotação direta, a pesquisa se encerra nas fontes públicas.
- **Item com menos de três preços é sintoma de especificação, não só de mercado (regra do usuário, 16/11/2026):** antes de aceitar a exceção do decreto, investigar de onde veio o texto do item (herdado de outro órgão?), se os contratos e as ordens de serviço do órgão o utilizam e como a Administração costuma contratar a função (nome, unidade e porte usuais); o resultado é manter, reespecificar com a unidade e o porte que têm mercado, fundir em item existente ou excluir. Aplicar a mesma checagem aos itens com três ou quatro preços.
- **Leitura obrigatória da reserva:** a classe "exato" atribuída pelo nome não se confirma em boa parte dos registros; nenhuma amostra entra ou troca de lugar sem leitura do detalhamento. O conferidor automático precisa aplicar a ordem completa (inclusive região dentro da mesma classe e base), senão deixa passar inversões.
- **Preço gravado pela plataforma pode não ser o homologado:** já ocorreu de o registro trazer um lance depois cancelado; em divergência com o PNCP, conferir o resultado e a ata no PNCP e ficar com o homologado. Em pregões de eventos julgados por taxa de coordenação, o valor do item no registro é a taxa, não o preço do equipamento: conferir o critério de julgamento quando o preço destoar muito do estimado do próprio edital.
- **Armadilhas do cliente (16/11/2026):** `python3 bp.py -h` não mostra ajuda: pesquisa o termo e abre sessão (encerrar com `--sair`); `criar_item` só aceita unidade da lista do sistema (120 nomes em `unidades()`), então mapear as unidades do catálogo antes de aplicar e conferir o mapa à mão (regra por palavra solta, como "hora" dentro de "diária de até 24 horas", erra); a sessão aberta para leitura dos subagentes expira em algumas horas, e o prompt de cada subagente deve dizer desde o início que usa o Banco de Preços só em leitura, com sessão do orquestrador.
- **Medidas (16/11/2026):** reformular cotação pronta (15 exclusões, 50 edições, 13 criações, 1.484 preços conferidos, reconciliação e finalização) roda sem intervenção em um roteiro único com `try/finally` e logoff; relatório completo de 1.215 páginas e resumido saem em poucos minutos; o completo vem em quatro partes (resumo, dois detalhamentos e extrato de fontes), unidas com `pdfunite`.

## 8. Manutenção desta skill (aprendizado contínuo) — REGRA PERMANENTE

- **Regra do usuário: sempre que aprender algo novo e útil sobre a manipulação do Banco de Preços, ou receber do usuário uma instrução, decisão, preferência ou correção sobre como usar o sistema ou conduzir as pesquisas, atualizar esta skill por iniciativa própria, sem esperar pedido.** Ao fim da tarefa, propor a SKILL.md **inteira** atualizada (ferramenta de proposta de skill; o usuário salva no cartão), acrescentar uma linha datada no **Registro de mudanças** e avisar o usuário, em uma linha, que há atualização para salvar. Numa tarefa longa, não esperar o fim para registrar uma decisão do usuário que mude o modo de operar.
- **Conta como aprendizado sobre o sistema:** receita nova ou corrigida; endpoint, campo, parâmetro ou valor de filtro descoberto; comportamento inesperado (resposta enganosa, erro e sua causa); id útil (unidade de medida, fonte, fórmula); método novo ou correção no cliente, na CLI ou no aplicador; ajuste do protocolo do pesquisador ou do método de swarm que melhorou a qualidade ou o tempo; pendência resolvida; obstáculo do ambiente de execução e como foi superado.
- **Conta como aprendizado vindo do usuário:** decisões e preferências sobre o uso (método de cálculo, opções do relatório, critérios de seleção e de descarte de preços, regiões, períodos e fontes preferidos, nomenclatura das cotações, formato de entrega dos resultados), correções que ele fizer em resultados ou no modo de operar e regras que ele estabelecer para a conta. Registrar na seção a que se aplicam (regras de ouro, receitas, protocolo do pesquisador), com a data, redigidas como regra e não como relato da conversa.
- **Não conta:** dados de cotações reais (itens, valores, órgãos, fornecedores) — só mecânica do sistema e decisões de método; hipótese não verificada entra apenas como pendência no Anexo B. **Nunca marcar como validado o que não foi executado ponta a ponta no sistema real.**
- **Onde registrar:** o corpo descreve só o estado atual (validação ou regra nova → seção correspondente, com data; detalhe técnico → Anexo A; pendência → Anexo B); a história vai só para o Registro de mudanças, em entradas de até duas linhas; entradas com mais de 30 dias podem ser condensadas numa linha. Cortar texto superado em vez de explicá-lo. Manter as seções 1 a 7 enxutas.
- **Código:** alteração entra no bloco correspondente, com versão nova no docstring, e só depois de testada (leitura pode ser testada livremente; escrita só em cotação própria, apagada em seguida); o código não pode conter crases (quebraria o bloco); atualizar os md5 da seção 4. Nunca escrever numa proposta a entidade HTML do espaço não separável (é convertida em espaço comum ao salvar).
- **Configuração na proposta:** copiar as linhas `USUARIO` e `SENHA` exatamente como estão na versão carregada, salvo no primeiro uso ou com senha nova informada pelo usuário na conversa e validada por login. Nunca voltar a `PREENCHER` um campo que funciona. A skill publicada leva sempre os campos em `PREENCHER`.
- **Procedimento da proposta:** ler antes a versão sincronizada inteira e partir dela; depois que o usuário salvar, conferir na extração seguinte que o código sincronizado é idêntico ao testado (md5).

# Conhecimento do sistema (referência)

## Anexo A — Mecânica HTTP

- **Stack:** ASP.NET MVC + jQuery; respostas AJAX em JSON `{SuccessfullyExecuted, HtmlCode, ...}` (às vezes `"True"` como texto). Cookies: `ASP.NET_SessionId`, `.ASPXAUTH`, `BP_Renovacao`, `__RequestVerificationToken`. Sem token antiforgery nos POSTs testados. A página da Cotação Rápida carrega o script do Cloudflare Turnstile, mas a pesquisa por POST não exige desafio.
- **Login:** `GET /Account/Access` → `POST /Account/Login` {`IsLoginAd=False`, `IdCliente`, `RazaoSocialCliente`, `IdClienteGnp` (vazios), `UserName`, `Password`, `RememberMe=false`} → 302 `/Home/Dashboard` com `.ASPXAUTH`. Sessão em uso: 200 na própria `/Account/Login` com "Outra Pessoa Está Utilizando Essas Credenciais!". Logoff: `GET /Account/LogOff` (libera a credencial na hora; login novo aceito 3 s depois). Sessão válida: `GET /Home/Dashboard` sem redirecionar = 200.
- **Pesquisa:** `POST /PrecosPublicos/Pesquisa` (AJAX) com o formulário `FormPesquisaPrincipal` serializado (o cliente lê a página `/PrecosPublicos/Pesquisa` e imita o `serializeArray` do jQuery). Termo em `FiltroTermo` e `txtFiltroTermoAvancada`; UFs em `ListaEstados` ("GO,DF") e `filtroUF` (repetido); página em `PageNumber`; ordenação em `OrdenacaoResultado.OrdemPorSelected` / `OpcaoCrescenteDecrescenteSelected`; âmbitos em `AmbitosSelecionados` (repetido), portes em `PorteVencedor.PorteVencedorSelected` (repetido); nº de fornecedores em `filtroQtdFornecedor` (o `id` do input é `txtQtdFornecedor`, mas o `name` é outro) + `filtroOperador`; `CheckboxTermoDigitado`/`CheckboxPesquisarPorObjeto` como "true"+"false"; contexto de item em `CotacaoItem.id_cotacao` / `CotacaoItem.id_cotacao_item`. Refino: `ResultadoParcial=true` + `FiltroAvancadoProdutosBinaryData`, `FiltroAvancadoUnidadesBinaryData`, `FiltroAvancadoModalidadeIDs`, `FiltroAvancadoFontesPesquisaIDs`, `FiltroAvancadoSetoresBinaryData` (valores unidos por `|`), `FiltroAvancadoPalavraChave`, `FiltroAvancado_{Valor,Quantidade,Periodo}{Minimo,Maximo}_Selected` (valor "1234,56"; período "aaaa-mm-dd"). Resposta: `HtmlCode`, `idLogPesquisa`, `filtrosAplicados` (não registra termo exato, objeto nem âmbito; lista todos os portes sempre), `countBeforeFilter`, `googleMapMarkersData` (contagem por UF). Linhas: `<tr ... class="tr-resultado-preco-pesquisa">` com `data-id-produto`, `data-id-fontePesquisa`, `data-formula`, `data-id-indice`, `data-preco-sem-formatacao`; colunas Produto | Qtd | UF | Data | Preço Un. | Fornec.; `data-quant-paginas`.
- **Detalhes:** `POST /PrecosPublicos/MostrarDetalhes` {`IdProduto`, `IdFontePesquisa`, `formula`, `idIndice`, `IdCotacaoItem=0`} — com `IdCotacaoItem` vazio dá 500. Painéis `ButtonPropostas-<id>-pane` (tabela `TableDetalhesItemPropostas`, linha `PropostaVencedora`) e `ButtonDetalhesPregao-<id>-pane`. O detalhamento lista ~30 fórmulas de cálculo e índices de correção (IPCA, IGP-M, INCC-M…), não usados pelo cliente.
- **Minhas Cotações:** `POST /Cotacoes/CotacoesAndamento` e `/Cotacoes/CotacoesFinalizadas` {`currentPageIndex`, `termoPesquisado`, `ordem`} (20 por página; contagem em `CotacoesAndamentoCount`/`CotacoesFinalizadasCount`, ausente quando há termo). Linhas `<li class="color|" data-cotacao-id=...>` (zebrado). Ordens: `DATA_`, `NOME_`, `PERC_PRECOS_`, `QUANT_ARQUIVOS_`, `QUANT_ITENS_`, `TERMO_` + `CRESCENTE|DECRESCENTE`. Também existem `CotacoesCompartilhadas`/`CotacoesCompartilhadasEnviadas`, `CotacoesExcluidas`, `DuplicarCotacao`, `Unir`, `Compartilhar` (não testados).
- **Criar cotação:** `POST /Cotacoes/CriarCotacao` multipart com o formulário `formEditarCot` prefixado `objVM.` (Nome, Observacao, Legislacao=2, …) → `{SuccessfullyExecuted, Redirection: "/Cotacoes/Editar/<id>"}`. A importação de itens na criação (`cotacaoItemImportVM.colSelection` JSON `[{field,index}]` + `lines[i].{importLineIndex,Nome,Descrição,Quantidade,Un_Medida}`) falhou ("Object reference not set…") e deixou a cotação criada vazia — não usar; criar itens um a um.
- **Item:** modal `POST /Cotacoes/RenderHTMLModalCriarOuEditarCotacaoItem` {`IdCotacaoItem` (0 = novo), `IdCotacao`, `ApenasVisualizacao`} → formulário `FormCriarOuEditarCotacaoItem` (prefixo `ModalCriarOuEditarCotacaoItem.`; Quantidade "100,00"; `Quantidades[0].IdUnidadeMedida` da lista de ~120 unidades; `Formula`) → `POST /Cotacoes/CriarOuEditarCotacaoItem` + campos `BuscaItensVM.{IdCotacao, Filtro*, IdLote, Pagina}` → `{SuccessfullyExecuted, valorGlobal}`. Fórmulas do item: `MEDIA_GRUPO`, `MEDIA_PRECOS`, `MEDIANA_PRECOS`, `MENOR_PRECO`, `MEDIA_SANEADA`, `MEDIA_SANEADA_TCU`, `MEDIA_SANEADA_DF`, `MEDIA_SANEADA_SC`, `MEDIA_SANEADA_PA`.
- **Itens e preços:** `POST /Cotacoes/BuscarItens` {`IdCotacao`, filtros vazios, `Pagina`} (itens `<li data-id-cotacao-item=... data-possui-precos=...>`); `POST /Cotacoes/Precos` {`IdCotacaoItem`, `PrecoEstimado`, `ApenasVisualizacao`, `pagina`} (linhas `tr.info-preco` com `data-id-produto`).
- **Vincular preço:** `POST /PrecosPublicos/AdicionarPreco?idItem=&idFonte=&idProduto=&calcularPrecoEstimado=true` com JSON {IdCotacao, Legislacao*, IdProduto, IdFontePesquisa, formula, idIndice, IdLogPesquisa, FiltrosAplicados, IdCotacaoItem, …} → `{FlagIsChecked, PrecoEstimadoItem, QtdPropostas, TipoFonte}` (toggle). IdLogPesquisa/FiltrosAplicados podem ir vazios.
- **Trocar a fórmula de preço vinculado:** `POST /PrecosPublicos/Editar?li=<id_produto>&ci=<id_item>` {`fp`: "", `formula`, `idIndice`: "", `isSaude`: "false", `valorPrecoCmed`: ""} (a edição da fórmula na lista de preços do item; validado em cotação de teste em 05/11/2026 e em cotação própria em 06/11/2026). A fórmula padrão da conta (Configurações > Fórmulas) define o `data-formula` das linhas da pesquisa; o detalhamento lista as demais fórmulas de linha.
- **Finalizar:** `POST /Cotacoes/FinalizarCotacao` JSON {`idCotacao`, `finalizar`} → `{isFinalizada, tooltipTexto}`. **Excluir:** `POST /Cotacoes/Excluir/<id>` → `{SuccessfullyExecuted}` (restaurável).
- **Relatório:** formulário `FormGenerateReportFile` (está na página `/Cotacoes`): `GerarRelatorio.IdCotacao`, `GerarRelatorio.FlagRelatorioResumido`, `NomeRelatorio` = `<UserId>/Cotacao_aa-mm-dd_hh-mm-ss.pdf`, `GerarRelatorio.Configuracao.*` (ExibirGraficos, QuebraPaginaItem, PrintTelaComprasGovernamentais = comprovante da licitação, Mostrar_FiltrosAplicados, ColoracaoRelatorio COLORIDO|…, MostrarEquipe, TipoLaudoRelatorio SEM_LAUDO|…, MostrarMemorialCalculo, IncluirAnexosCotacao, ExibirApenasFornecedoresCalculados, NaoGerarResumoDeItens, NaoMostrarDetalhamentoItens, Mostrar_MarcaFabricanteModelo, formulaCotacaoItem, OrdenacaoPrecos AGRUPAR, …). `POST /Relatorios/GeneratePdfFile` (ou `GenerateExcelFile`, com `Configuracao.ExcelApenasResumoItens`) → `{SucessfullyExecuted (sic), nomeRelatorio}`; consultar `POST /Relatorios/BuscaRelatorio` {nomeRelatorio} a cada ~4 s até `idNotificacao` ≠ 0 (pode vir `IsZipRelatorio`); baixar `GET /Relatorios/DownloadRelatorio?nomeRelatorio=…&isZipRelatorio=false`. Configuração salva da conta: `GET /Relatorios/GetModalConfiguracao` (JSON; o cliente ainda não a aplica — usa os padrões do formulário). Outros relatórios mapeados e não testados: Mapa Comparativo (`/Relatorios/GerarMapaComparativoDePrecos`), Memorial (`/Relatorios/GerarRelatorioMemorial`), Curva ABC (`/Relatorios/GenerateRelatorioABC`), Excel de fornecedores.

- **Itens paginados:** `BuscarItens` traz 50 itens por página (`data-quant-paginas`). Desde a v1.4, `criar_item` e `itens_todos` percorrem todas as páginas; antes, o 51º item em diante voltava sem id e a vinculação falhava.
- **Relatório grande:** com centenas de itens, o servidor devolve ZIP (`IsZipRelatorio`) com `1_Relatorio_resumo.pdf`, `2_Relatorio_detalhamento_itens.pdf`, `3_Relatorio_detalhamento_itens_2.pdf` e `4_Relatorio_extrato_fontes.pdf` (o resumido, com as duas primeiras); juntar com `qpdf --empty --pages <partes> -- <saida>.pdf`. Os preços aparecem na unidade original do registro.
- **Quedas do proxy:** em sessões longas ocorre `ProxyError ... RemoteDisconnected` transitório. O cliente repete o polling e o download do relatório, e o `aplicar.py` repete `precos_item`; escritas não são repetidas às cegas (o aplicador relê os itens antes).
- **Mudar cotação finalizada:** `b.finalizar(id, False)` → `reconciliar.py` → `b.finalizar(id, True)` → relatórios (validado em cotação própria, 05/11/2026).
- **Excluir item:** `POST /Cotacoes/ExcluirItem` {`id` = IdCotacaoItem, `pagina`} → `{SuccessfullyExecuted, HtmlCode, valorGlobal}` (o botão `ButtonExcluirCotacaoItem` do `CriarOuEditarCotacao.js`); editar item = mesmo `CriarOuEditarCotacaoItem` com o modal aberto pelo id (validados em cotação de teste e em cotação própria, 05/11/2026).
- **Resumo do item com HTML cru:** quando a descrição do item tem texto longo com caracteres especiais, o `resumo` devolvido por `itens()` pode vir com HTML cru (`<span ... data-descricao=...`) e não começar pelo nome; o `aplicar.py` v1.3 casa o item também pelo código da chave no resumo. Antes disso, um item renomeado foi recriado em duplicidade (conferir a contagem de itens da cotação depois de aplicar).

## Anexo B — Pendências (pedir confirmação antes de testar)

Abas Inc. III, IV e V (outras mídias, cotação com fornecedor, notas fiscais) e preços manuais; pesquisa por CATMAT/CATSER; lotes; duplicar/unir/compartilhar cotação; aplicar a configuração salva de relatório (`GetModalConfiguracao`) e **definir com o usuário as opções padrão do relatório completo** (memorial de cálculo, comprovante da licitação, laudo, marca/modelo; ainda sem resposta); relatórios Mapa Comparativo, Memorial e Curva ABC; desconsiderar preço com justificativa (`/PrecosPublicos/DesconsiderarPreco`); correção da unidade/base temporal no vínculo; justificativa de poucos preços; tempo de expiração da sessão por inatividade; por que os portes Grupo I, III e IV não filtram; critério exato da `MEDIA_SANEADA` do site (o `memorial.py` assume média ± 1 desvio padrão — conferir com um relatório antes de usar essa fórmula); filtros `marca`, `cnpj`, `referencia`, `instituicao`, `me_epp`, `sustentaveis`, `srp`, `homologados` não medidos individualmente.

## Anexo C — Protocolo do pesquisador (extraído para `~/bp-work/swarm/PROTOCOLO.md`)

<!-- PROTOCOLO BEGIN -->
### Protocolo do pesquisador (subagente) — Banco de Preços, SOMENTE LEITURA

Você pesquisa preços públicos no Banco de Preços para itens de uma cotação. Use APENAS a CLI:
  cd ~/bp-work && python3 bpq.py pesquisar "<termo>" [opções]      (ver python3 bpq.py pesquisar -h)
  cd ~/bp-work && python3 bpq.py detalhes <id_produto> <id_fonte> <formula>
Proibido: fazer login, importar bp.py para gravar algo, chamar endpoints de escrita, abrir navegador.
Se a CLI imprimir SESSAO_INVALIDA, pare e informe isso no resultado.

#### Opções úteis da CLI
- Formulário: --uf GO,DF · --periodo ULTIMO_ANO · --tipo Todos|SomenteComprasNet|SomenteNaoComprasNet ·
  --termo-exato (só o termo digitado) · --por-objeto (busca no objeto da licitação) · --ambito 2,3 (2 Estadual, 3 Municipal,
  1 Federal) · --porte MICROEMPRESA,EMPRESA_PEQUENO_PORTE · --qtd-fornec 3 --qtd-op Maior (licitações com mais de 3
  fornecedores: preços mais disputados) · --homologados · --srp · --ordem PrecoUnitario --cresc · --paginas 2.
- Refino do resultado (use os valores de unidades_top/fontes_top/produtos_top/setores_top da primeira linha):
  --un RESMA,PACOTE · --fonte "Compras.gov.br" · --produto "..." · --setor "..." · --palavra 75g · --pmin/--pmax ·
  --qtd-min/--qtd-max (quantidade licitada) · --data-min/--data-max aaaa-mm-dd.
- O rótulo "filtros" da primeira linha não registra termo exato, objeto, âmbito e lista todos os portes: confira pelo
  total e pelas linhas. Não existe filtro de material/serviço que funcione.

#### Método (por item)
1. Termo curto e distintivo (2–4 palavras: núcleo do objeto + atributo-chave). Comece amplo, depois refine com
   --un (unidade compatível), --pmin/--pmax (cortar ruído evidente), --palavra (atributo obrigatório, ex. "75g", "26/6"),
   --termo-exato quando a relevância trouxer objetos diferentes, e --uf (comece por GO e vizinhos GO,DF,MT,MS,TO,MG;
   amplie para Brasil inteiro se houver menos de 5 candidatos bons).
2. Período: --periodo ULTIMO_ANO (art. 5º, II, IN SEGES 65/2021: contratações similares nos últimos 12 meses).
3. Compatibilidade: mesma especificação essencial e MESMA unidade de fornecimento (resma ≠ caixa ≠ pacote; toner
   original ≠ compatível, salvo se o item aceitar ambos). Descreva a compatibilidade em uma linha por preço,
   começando por [Exato] ou [Semelhante] e dizendo por que é semelhante. Leia a "desc"; na dúvida, use detalhes
   (órgão, modalidade, objeto, propostas). O objeto não precisa ser idêntico, basta ser semelhante: se o termo exato
   não render 3 preços, amplie com outros termos e itens/perfis semelhantes (mesma função e nível, contexto parecido).
3a. Serviços continuados (perfis, postos, mensalidades): confira no detalhes se o preço é mensal ou do período
   inteiro do contrato. Só preços na base pedida (ex.: mensal) vão em "selecionados"; os de período inteiro vão em
   "convertidos" com preco_bruto, meses_do_periodo, perfis_no_item, preco_mensal_calculado, orgao, pregao,
   dedicacao_exclusiva e compatibilidade. Registre em compatibilidade condições divergentes (ex.: dedicação exclusiva).
3b. Em qualquer item, só vai em "selecionados" o preço na mesma base do item (unidade, embalagem, período). Preço por
   caixa, fardo, metro ou outro período vai em "convertidos" (preco_bruto, fator, preco_convertido), porque a cotação
   calcula sobre os valores como registrados.
4. Selecione até 10 preços (mínimo 3 sempre que existirem; procure ao menos 5). Prefira: homologados recentes, fonte Compras.gov.br/PNCP,
   mais de 1 fornecedor (qtd_fornecedores), quantidades da mesma ordem de grandeza da demanda, região próxima.
5. Não aplique saneamento estatístico nem calcule o valor do item: o box plot e a escolha entre média e mediana são
   feitos depois, pelo orquestrador. Descarte só por incompatibilidade, unidade, base ou registro inválido, e diga
   por quê. Não "escolha para baixo": a seleção deve representar o mercado. Cada amostra será conferida na fonte por
   um juiz independente; cesta reprovada volta a você com as falhas apontadas: corrija e regrave o arquivo inteiro.
6. Seja econômico: em geral 2 a 6 pesquisas por item bastam. O valor da linha segue a fórmula que vem na própria linha:
   PRECO_FORNECEDOR_VENCEDOR = proposta final do vencedor; MEDIANA_MELHOR_LANCE (linhas antigas) = mediana das
   propostas finais. Não afirme qual é sem conferir em detalhes.

#### Saída (obrigatória)
Grave UM arquivo JSON por item em ~/bp-work/swarm/<chave_do_item>.json com:
{"item": "<chave>", "termos_usados": [...], "filtros": "...",
 "selecionados": [{"id_produto": "...", "id_fonte_pesquisa": "...", "formula": "...", "preco": 0.0,
                   "quantidade_unidade": "...", "uf": "..", "data": "..", "fonte": "...", "compatibilidade": "..."}],
 "descartados_relevantes": [{"id_produto": "...", "preco": 0.0, "motivo": "..."}],
 "convertidos": [],
 "mediana_selecionados": 0.0, "observacoes": "..."}
Copie id_produto, id_fonte_pesquisa e formula EXATAMENTE como vieram da CLI (o orquestrador usa esses campos).
Na resposta final, devolva só uma linha por item: chave, nº de preços, mediana, e o caminho do arquivo.
<!-- PROTOCOLO END -->

## Anexo D — Memorial de decisões (`decisoes.md` e `memorial.py`)

O memorial é entregue em toda pesquisa (regra 8) e servirá de base ao **Orçamento Estimado**: deve permitir que alguém que não acompanhou a pesquisa explique a metodologia, a fonte de cada preço e como se chegou aos valores unitários e totais. O `memorial.py` monta tudo a partir do plano e dos JSON (identificação; resultado por item com estatísticas, preços selecionados e sua compatibilidade, referências complementares convertidas, descartes com motivo; quadro-resumo com método, unitários e totais — unitário calculado pela fórmula do item: média, mediana, menor preço ou média saneada; para as demais fórmulas a linha remete ao relatório e o total sai marcado como parcial). O orquestrador escreve só a seção de decisões, em `swarm/decisoes.md`, em português formal e conciso, com subtítulos `###` numerados (2.1, 2.2...) e cobrindo, quando aplicável:

1. Fonte, parâmetros e período: incisos do art. 5º da IN SEGES/ME 65/2021, período, abrangência geográfica e por quê, unidade de preço, data e forma da pesquisa.
2. Unidade e base temporal: o que foi aceito, o que virou referência complementar e o que exige confirmação nos editais.
3. Itens semelhantes: por item, quais perfis/itens semelhantes completaram a cesta e por que são semelhantes; itens com mesma cesta.
4. Saneamento: box plot (os limites de cada item saem no memorial), duplicidades e reaproveitamentos.
5. Peculiaridades da fonte que afetam o valor (ex.: mediana das propostas × lance vencedor, com tabela conferida).
6. Condições de execução divergentes (ex.: dedicação exclusiva) e como foram tratadas.
7. Método de cálculo (média ou mediana pelo coeficiente de variação, ou o método replicado) e como se obtêm unitário, total e global.
8. Limitações e recomendações para o Orçamento Estimado: itens com cesta frágil, possíveis sub ou superestimativas, outras fontes a acrescentar (incisos III a V), relação com a contratação (ex.: contratação direta, demonstração de compatibilidade de preço).

Os números citados nessa seção devem ser conferidos no memorial gerado. Nada da conversa com o usuário entra como narrativa: o texto descreve a pesquisa na própria voz.

## Anexo E — Protocolo do juiz (extraído para `~/bp-work/swarm/JUIZ.md`)

<!-- JUIZ BEGIN -->
### Protocolo do juiz (subagente) — Banco de Preços, SOMENTE LEITURA

Você julga cestas de preços montadas por outro agente. Não pesquisa preços novos e não corrige a cesta: aprova ou
reprova, apontando as falhas. Use APENAS:
  cd ~/bp-work && python3 bpq.py detalhes <id_produto> <id_fonte_pesquisa> <formula>
Proibido: fazer login, importar bp.py para gravar algo, chamar endpoints de escrita, abrir navegador, alterar o JSON
do pesquisador. Se a CLI imprimir SESSAO_INVALIDA, pare e informe isso no resultado.

#### O que conferir
Leia em ~/bp-work/swarm/<chave>.json só os identificadores e os preços de "selecionados". Ignore "compatibilidade" e
"observacoes": a conclusão é sua, tirada do detalhamento. Para cada amostra, confira:
1. Mesma função e mesmos atributos essenciais da especificação. Semelhante serve; especificação superior que
   encarece não serve, salvo quando o prompt disser que o alvo é alto padrão.
2. Mesma unidade de fornecimento e mesma base temporal (mensal ou período inteiro), ou conversão por parâmetro
   declarado na fonte.
3. Preço da amostra igual ao do vencedor no detalhamento; em julgamento por taxa de coordenação, o valor do item
   não é preço do bem.
4. Data do resultado ou da homologação dentro da janela informada no prompt.
5. Cada fornecedor (raiz do CNPJ) uma só vez na cesta, e a mesma licitação publicada em mais de uma fonte conta uma
   vez; no máximo 2 amostras por órgão.
6. Contratação diferente das que o prompt mandar excluir.
Não reprove amostra pelo valor: o preço só serve para conferir se é o do vencedor.
Ao fim, a cesta precisa de ao menos 3 amostras aprovadas.

#### Saída (obrigatória)
Grave ~/bp-work/swarm/<chave>.juiz.json:
{"item": "<chave>", "veredito": "APROVADA" ou "REPROVADA",
 "amostras": [{"id_produto": "...", "ok": true, "falha": ""}], "falhas_da_cesta": "...", "conferido_em": "aaaa-mm-dd hh:mm"}
REPROVADA quando qualquer amostra falhar ou restarem menos de 3 aprovadas. Cada falha diz o critério e o que o
detalhamento mostra, de modo objetivo. Na resposta final, devolva uma linha por item: chave, veredito, nº de
amostras aprovadas.
<!-- JUIZ END -->

## Código — `bp.py`

```python
# === bp.py BEGIN ===
# -*- coding: utf-8 -*-
"""
Cliente programatico do Banco de Precos (www.bancodeprecos.com.br) - v1.6 (2026-11-06).
Uso:
    from bp import BP
    b = BP(); b.conectar()                       # reaproveita ~/bp-work/.sessao.json ou faz login (1 tentativa)
    r = b.pesquisar("papel sulfite A4", ufs=["GO"])
    for p in r["precos"]: print(p)
    b.sair()                                     # SEMPRE ao fim: libera a credencial (1 sessao por credencial)
Linha de comando:
    python3 bp.py              # conferencia local (credenciais e sessao gravada), SEM login nem rede
    python3 bp.py --login      # login (ou reaproveitamento da sessao) e teste de fumaca
    python3 bp.py <termo>      # pesquisa rapida (faz login se preciso)
    python3 bp.py --sair       # logoff e remocao da sessao gravada (sempre ao fim da tarefa)
Credenciais: JSON em $BP_CRED ou ~/bp-work/.cred.json {"usuario": "...", "senha": "..."} (gravado pelo bootstrap).
Excecoes: CredenciaisInvalidas, CredencialEmUso (outra sessao ativa), SessaoExpirada, RedeIndisponivel.
A credencial e compartilhada: o login so acontece no primeiro uso real (conectar), nunca no bootstrap.
Requer: requests.
"""
import json, os, re, time, html as H
import requests

B = "https://www.bancodeprecos.com.br"
CRED = os.environ.get("BP_CRED", os.path.expanduser("~/bp-work/.cred.json"))
SESSAO = os.environ.get("BP_SESSAO", os.path.expanduser("~/bp-work/.sessao.json"))
UA = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130 Safari/537.36"
AJAX = {"X-Requested-With": "XMLHttpRequest"}


class CredenciaisInvalidas(RuntimeError): pass
class SessaoExpirada(RuntimeError): pass
class CredencialEmUso(RuntimeError): pass
class RedeIndisponivel(RuntimeError): pass


def txt(s):
    s = re.sub(r"<script.*?</script>|<style.*?</style>", " ", s or "", flags=re.S)
    return " ".join(H.unescape(re.sub(r"<[^>]+>", " ", s)).split())


def num_br(s):
    s = (s or "").replace("R$", "").replace(".", "").replace(",", ".").strip()
    try: return float(s)
    except ValueError: return None


def serializar_form(page, form_id):
    """Imita jQuery.serializeArray() sobre o HTML do formulario (valores padrao da tela)."""
    i = page.find('id="%s"' % form_id); i = page.rfind("<form", 0, i); j = page.find("</form>", i)
    f = page[i:j]; out = []
    for m in re.finditer(r"<(input|textarea)\b[^>]*>|<select\b[^>]*>.*?</select>", f, re.S):
        tag = m.group(0); head = re.match(r"<\w+[^>]*>", tag).group(0)
        n = re.search(r'\bname="([^"]*)"', head)
        if not n or re.search(r"\bdisabled\b", head): continue
        n = H.unescape(n.group(1))
        if tag.startswith("<select"):
            opts = re.findall(r"<option\b([^>]*)>(.*?)</option>", tag, re.S)
            sel = [o for o in opts if re.search(r"\bselected\b", o[0])]
            if not sel and opts and not re.search(r"\bmultiple\b", head): sel = [opts[0]]
            for a, t in sel:
                v = re.search(r'value="([^"]*)"', a); out.append((n, H.unescape(v.group(1) if v else t.strip())))
            continue
        ty = (re.search(r'\btype="([^"]*)"', head) or [None, "text"])[1].lower()
        if ty in ("file", "submit", "button", "image", "reset"): continue
        v = re.search(r'\bvalue="([^"]*)"', head); v = H.unescape(v.group(1)) if v else ""
        if ty in ("checkbox", "radio"):
            if re.search(r"\bchecked\b", head): out.append((n, v or "on"))
            continue
        out.append((n, v))
    return out


class BP:
    def __init__(self, usuario=None, senha=None):
        if not usuario:
            c = json.load(open(CRED, encoding="utf-8-sig")); usuario, senha = c["usuario"], c["senha"]
        self.usuario, self.senha = usuario, senha
        self.s = requests.Session(); self.s.headers["User-Agent"] = UA
        self._form_pesquisa = None

    # ---------- sessao ----------
    def salvar_sessao(self, arq=SESSAO):
        fd = os.open(arq, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o600)
        with open(fd, "w") as f: json.dump(self.s.cookies.get_dict(), f)

    def carregar_sessao(self, arq=SESSAO):
        """Reaproveita a sessao gravada. True se ainda esta valida."""
        if not os.path.exists(arq): return False
        for k, v in json.load(open(arq)).items():
            self.s.cookies.set(k, v, domain="www.bancodeprecos.com.br", path="/")
        try:
            r = self.s.get(B + "/Home/Dashboard", timeout=60, allow_redirects=False)
        except requests.exceptions.RequestException as e:
            raise RedeIndisponivel(str(e))
        return r.status_code == 200

    def conectar(self):
        """Sessao valida reaproveitada ou login novo (uma tentativa). Uma credencial = uma sessao."""
        if self.carregar_sessao(): return "reaproveitada"
        self.s.cookies.clear(); self.login(); self.salvar_sessao(); return "nova"

    def sair(self):
        """Encerra a sessao no servidor (libera a credencial para o navegador do usuario) e apaga a sessao
        gravada. Sem cookie de autenticacao nao chama o servidor. Devolve True se o logoff foi enviado."""
        enviado = False
        try:
            if ".ASPXAUTH" in self.s.cookies.get_dict():
                self.s.get(B + "/Account/LogOff", timeout=60); enviado = True
        finally:
            if os.path.exists(SESSAO): os.remove(SESSAO)
            self.s.cookies.clear()
        return enviado

    def login(self):
        try:
            self.s.get(B + "/Account/Access", timeout=60)
            r = self.s.post(B + "/Account/Login", timeout=90, data={
                "IsLoginAd": "False", "IdCliente": "", "RazaoSocialCliente": "", "IdClienteGnp": "",
                "UserName": self.usuario, "Password": self.senha, "RememberMe": "false"})
        except requests.exceptions.RequestException as e:
            raise RedeIndisponivel(str(e))
        if ".ASPXAUTH" not in self.s.cookies.get_dict():
            if "Outra Pessoa Est" in r.text:
                raise CredencialEmUso("credencial em uso em outra sessao; liberar (sair) ou aguardar 5 min sem uso")
            m = re.search(r'class="error-login"[^>]*>([^<]*)', r.text)
            raise CredenciaisInvalidas((m.group(1).strip() if m else "") or "login recusado (%s)" % r.url)
        return True

    def _get(self, path, **kw):
        r = self.s.get(B + path, timeout=kw.pop("timeout", 120), **kw)
        if "/Account/Access" in r.url: raise SessaoExpirada(path)
        return r

    def _post(self, path, data=None, timeout=280, **kw):
        r = self.s.post(B + path, data=data, headers=AJAX, timeout=timeout, **kw)
        if "/Account/Access" in r.url: raise SessaoExpirada(path)
        return r

    # ---------- Cotacao Rapida: pesquisa ----------
    def form_pesquisa(self, recarregar=False):
        if recarregar or not self._form_pesquisa:
            self._form_pesquisa = self._get("/PrecosPublicos/Pesquisa").text
        return self._form_pesquisa

    def pesquisar(self, termo, periodo="ULTIMO_ANO", data_ini=None, data_fim=None, ufs=None,
                  tipo="Todos", materiais_servicos="Todos", ordem="Relevancia", crescente=False,
                  pagina=None, legislacao="2", modalidades=None, ambitos=None, portes=None,
                  marca="", modelo="", cnpj="", so_vencedor=False, referencia="", instituicao="",
                  qtd_fornec=None, qtd_operador="Igual", termo_exato=False, por_objeto=False,
                  me_epp=False, sustentaveis=False, srp=False, homologados=False,
                  catmat="", catser="", estado=None, refinar=None, extra=None):
        """Pesquisa da Cotacao Rapida. Retorna dict com precos (linhas da pagina), total, paginas,
        id_log, filtros_aplicados e html bruto. 'estado' = dict devolvido por pesquisa anterior,
        para paginar/ordenar a mesma pesquisa."""
        base = [(k, v) for k, v in serializar_form(self.form_pesquisa(), "FormPesquisaPrincipal")]
        sub = {
            "FiltroTermo": termo, "txtFiltroTermoAvancada": termo,
            "DataPeriodo.DataPeriodoSelected": "Personalizada" if data_ini else periodo,
            "TipoPesquisaPrecosPublicos": tipo, "FiltroMateriaisServicos": materiais_servicos,
            "OrdenacaoResultado.OrdemPorSelected": ordem,
            "OrdenacaoResultado.OpcaoCrescenteDecrescenteSelected": "Crescente" if crescente else "Decrescente",
            "PageNumber": str(pagina or ""), "LegislacaoPadrao": legislacao,
            "ListaEstados": ",".join(ufs or []), "filtroMarca": marca, "filtroModelo": modelo,
            "FiltroCNPJ": cnpj, "FiltroNumeroPregao": referencia, "FiltroInstituicao": instituicao,
            "filtroOperador": qtd_operador, "FiltroIdCatMat": catmat, "FiltroIdCatSer": catser,
        }
        if data_ini:
            sub["DataPeriodo.DataMinima_Personalizada"] = data_ini
            sub["DataPeriodo.DataMaxima_Personalizada"] = data_fim or time.strftime("%d/%m/%Y")
        if estado:
            for k in ("IdLogPesquisa", "IdLogPesquisaPrincipal", "FiltrosAplicados", "countBeforeFilter"):
                if estado.get(k): sub[k] = estado[k]
        multi = {"filtroUF": ufs or [], "Modalidade.ModalidadesSelecionadas": modalidades or [],
                 "AmbitosSelecionados": ambitos or [], "PorteVencedor.PorteVencedorSelected": portes or []}
        bools = {"CheckboxTermoDigitado": termo_exato, "CheckboxPesquisarPorObjeto": por_objeto,
                 "FiltroIsCNPJFornecedorVencedor": so_vencedor, "FiltroParticipacaoExclusivaMEEPP": me_epp,
                 "FiltroSomenteItensSustentaveis": sustentaveis, "filtroSomenteSRP": srp,
                 "FiltroSomenteHomologados": homologados}
        if refinar:
            r_ = refinar
            j_ = lambda k: "|".join(r_.get(k) or [])
            fmtv = lambda v: ("%.2f" % v).replace(".", ",") if isinstance(v, (int, float)) else (v or "")
            sub.update({
                "ResultadoParcial": "true",
                "FiltroAvancadoProdutosBinaryData": j_("produtos"),
                "FiltroAvancadoUnidadesBinaryData": j_("unidades"),
                "FiltroAvancadoModalidadeIDs": j_("modalidades"),
                "FiltroAvancadoFontesPesquisaIDs": j_("fontes"),
                "FiltroAvancadoSetoresBinaryData": j_("setores"),
                "FiltroAvancadoPalavraChave": r_.get("palavra_chave") or "",
                "FiltroAvancado_ValorMinimo_Selected": fmtv(r_.get("valor_min")),
                "FiltroAvancado_ValorMaximo_Selected": fmtv(r_.get("valor_max")),
                "FiltroAvancado_QuantidadeMinimo_Selected": str(r_.get("qtd_min") or ""),
                "FiltroAvancado_QuantidadeMaximo_Selected": str(r_.get("qtd_max") or ""),
                "FiltroAvancado_PeriodoMinimo_Selected": r_.get("data_min") or "",
                "FiltroAvancado_PeriodoMaximo_Selected": r_.get("data_max") or "",
            })
        if extra: sub.update(extra)
        dados, vistos = [], set()
        for k, v in base:
            if k in multi or k in bools: continue
            if k in sub:
                if k in vistos: continue
                vistos.add(k); dados.append((k, sub[k]))
            else:
                dados.append((k, v))
        for k, v in sub.items():
            if k not in vistos: dados.append((k, v))
        for k, vs in multi.items(): dados += [(k, v) for v in vs]
        for k, v in bools.items():
            if v: dados.append((k, "true"))
            dados.append((k, "false"))
        if qtd_fornec is not None: dados.append(("filtroQtdFornecedor", str(qtd_fornec)))
        r = self._post("/PrecosPublicos/Pesquisa", dados)
        if "json" not in (r.headers.get("content-type") or ""):
            raise RuntimeError("pesquisa: resposta nao JSON (HTTP %s)" % r.status_code)
        j = r.json()
        h = j.get("HtmlCode") or ""
        m = re.search(r'data-quant-paginas="(\d+)"', h)
        out = {"ok": str(j.get("SuccessfullyExecuted")) == "True",
               "total": int(j.get("countBeforeFilter") or 0) if str(j.get("countBeforeFilter") or "").isdigit() else None,
               "paginas": int(m.group(1)) if m else 1,
               "filtros_aplicados": j.get("filtrosAplicados"),
               "estado": {"IdLogPesquisa": j.get("idLogPesquisa") or "", "IdLogPesquisaPrincipal": (estado or {}).get("IdLogPesquisaPrincipal") or j.get("idLogPesquisa") or "",
                          "FiltrosAplicados": j.get("filtrosAplicados") or "", "countBeforeFilter": str(j.get("countBeforeFilter") or "")},
               "precos": self.extrair_precos(h), "facetas": self.extrair_facetas(h), "html": h,
               "sem_resultado": "não retornou nenhum resultado" in h}
        return out

    @staticmethod
    def extrair_facetas(h):
        """Facetas do resultado (aba Principais Resultados): {grupo: [(valor, contagem)]}."""
        out = {}
        for cls, attr, nome in [("check-produto", "data-produto", "produtos"), ("check-unidade", "data-unidade", "unidades"),
                                ("check-fonte", "data-fonte", "fontes"), ("check-modalidade", "data-modalidade", "modalidades"),
                                ("check-setor", "data-setor", "setores")]:
            vistos = {}
            for m in re.finditer(r'<input[^>]*%s[^>]*%s="([^"]*)"[^>]*>(.{0,400}?)</label>' % (cls, attr), h, re.S):
                v = H.unescape(m.group(1)); q = re.search(r'product-qt">\((\d+)\)', m.group(2))
                if v not in vistos: vistos[v] = int(q.group(1)) if q else None
            out[nome] = list(vistos.items())
        return out

    @staticmethod
    def extrair_precos(h):
        out = []
        partes = re.split(r"<tr\b(?=[^>]*tr-resultado-preco-pesquisa)", h)
        for p in partes[1:]:
            head = p[:p.find(">") + 1]
            corpo = p[:p.find("</tr>")]
            a = lambda n: (re.search(r'%s="([^"]*)"' % n, head) or re.search(r"%s='([^']*)'" % n, head))
            tds = re.findall(r"<td\b[^>]*>(.*?)</td>", corpo, re.S)
            fonte = re.search(r'<img[^>]*title="([^"]*)"', corpo)
            desc = re.search(r'<i class="ellipsisResultPesq">(.*?)</i>', corpo, re.S)
            tit = re.search(r'<span data-toggle="tooltip"[^>]*title="([^"]*)"', corpo)
            vals = [txt(t) for t in tds]
            preco = re.search(r'DisplayValorCalculado"[^>]*>([^<]*)<', corpo)
            d = {
                "id_produto": a("data-id-produto") and a("data-id-produto").group(1),
                "id_fonte_pesquisa": a("data-id-fontePesquisa") and a("data-id-fontePesquisa").group(1),
                "formula": a("data-formula") and a("data-formula").group(1),
                "id_indice": a("data-id-indice") and a("data-id-indice").group(1),
                "fonte": H.unescape(fonte.group(1)) if fonte else None,
                "descricao": txt(desc.group(1)) if desc else None,
                "descricao_completa": H.unescape(tit.group(1)) if tit else None,
                "preco": num_br(preco.group(1)) if preco else num_br(a("data-preco-sem-formatacao").group(1) if a("data-preco-sem-formatacao") else ""),
            }
            # colunas: Produto | Qtd | UF | Data | Preco | Fornec. | ...
            if len(vals) >= 6:
                d["quantidade_unidade"] = vals[1]; d["uf"] = vals[2]; d["data"] = vals[3]
                d["qtd_fornecedores"] = int(vals[5]) if vals[5].isdigit() else vals[5]
            out.append(d)
        return out

    def detalhes(self, preco, id_cotacao_item="0"):
        """Abre o detalhamento de um preco (linha da pesquisa ou dict com id_produto etc.)."""
        r = self._post("/PrecosPublicos/MostrarDetalhes", {
            "IdProduto": preco["id_produto"], "IdFontePesquisa": preco.get("id_fonte_pesquisa") or "",
            "formula": preco.get("formula") or "", "idIndice": preco.get("id_indice") or "",
            "IdCotacaoItem": id_cotacao_item or "0"}, timeout=180)
        if r.status_code != 200: raise RuntimeError("detalhes: HTTP %s" % r.status_code)
        h = (r.json().get("HtmlCode") or "")
        return {"licitacao": self.extrair_licitacao(h), "propostas": self.extrair_propostas(h), "html": h}

    @staticmethod
    def extrair_licitacao(h):
        m = re.search(r'id="ButtonDetalhesPregao-[^"]*-pane"', h); seg = h[m.start():] if m else h
        k = seg.find("ModalInfoFormulas"); seg = seg[:k] if k > 0 else seg
        t = txt(seg)
        rot = ["Identificação", "Órgão", "Modalidade", "Critério de Julgamento", "Data", "Objeto",
               "Lote/Item", "Descrição", "Homologação", "SRP", "Fonte", "Links"]
        out = {}
        pat = r"(%s):" % "|".join(re.escape(x) for x in rot)
        partes = re.split(pat, t)
        for n in range(1, len(partes) - 1, 2):
            out.setdefault(partes[n], partes[n + 1].strip())
        links = re.findall(r'<a[^>]*href="(https?://[^"]+)"[^>]*>(.*?)</a>', seg, re.S)
        out["links"] = [(txt(b), H.unescape(a)) for a, b in links]
        if "Links" in out: out["Links"] = re.sub(r"\s*<.*$", "", out["Links"])
        return out

    @staticmethod
    def extrair_propostas(h):
        """Propostas do detalhamento: cnpj, fornecedor, vencedor, inicial, final, marca, modelo, situacao."""
        i = h.find("TableDetalhesItemPropostas")
        if i < 0: return []
        seg = h[i:]
        k = seg.find("</table>", seg.find("<tbody"))
        partes = re.split(r"(?=<tr\b)", seg[:k if k > 0 else len(seg)])
        blocos = []
        for pt in partes:
            if not pt.startswith("<tr"): continue
            if "valorPropostaInicial" in pt or "SpanFornecedorCNPJ" in pt: blocos.append(pt)
            elif blocos: blocos[-1] += pt
        out = []
        for b in blocos:
            head = b[:b.find(">")]
            cn = re.search(r'class="SpanFornecedorCNPJ[^"]*">\s*([\d./-]{11,18})', b)
            tds = re.findall(r"<td\b[^>]*>(.*?)</td>", b, re.S)
            nome = ""
            if len(tds) > 1:
                t2 = re.sub(r'<span class="SpanFornecedorCNPJ visible-xs">.*?</span>\s*</span>|<span class="SpanFornecedorCNPJ visible-xs">.*?<br>[^<]*<br>\s*</span>', "", tds[1], flags=re.S)
                nome = txt(t2)
            vi = re.search(r'valorPropostaInicial[^"]*">([^<]*)<', b)
            vf = re.search(r'valorPropostaFinal[^"]*">([^<]*)<', b)
            campo = lambda r: (lambda m: txt(m.group(1)) if m else None)(re.search(r"%s:\s*</[^>]+>\s*(.*?)</" % r, b, re.S))
            out.append({"cnpj_cpf": cn.group(1) if cn else None, "fornecedor": nome,
                        "vencedor": "PropostaVencedora" in head,
                        "classe": re.search(r'class="([^"]*)"', head).group(1).strip(),
                        "proposta_inicial": num_br(vi.group(1)) if vi else None,
                        "proposta_final": num_br(vf.group(1)) if vf else None,
                        "marca": campo("Marca"), "modelo": campo("Modelo")})
        return out

    # ---------- Minhas Cotacoes ----------
    def listar_cotacoes(self, situacao="andamento", pagina=1, termo="", ordem=""):
        """situacao: andamento | finalizadas. Retorna {total, paginas, cotacoes:[{id,data,nome,termo_ref,itens,anexos,precos}]}.
        ordem: DATA_|NOME_|PERC_PRECOS_|QUANT_ARQUIVOS_|QUANT_ITENS_|TERMO_ + CRESCENTE|DECRESCENTE."""
        ep = {"andamento": "CotacoesAndamento", "finalizadas": "CotacoesFinalizadas"}[situacao]
        j = self._post("/Cotacoes/" + ep, {"currentPageIndex": str(pagina), "termoPesquisado": termo, "ordem": ordem}).json()
        h = j.get("HtmlCode") or ""
        total = j.get("CotacoesAndamentoCount") if situacao == "andamento" else j.get("CotacoesFinalizadasCount")
        out, vistos = [], set()
        partes = re.split(r'<li class="(?:color)?" data-cotacao-id="', h)[1:]
        for b in partes:
            cid = b[:b.find('"')]
            if cid in vistos: continue
            vistos.add(cid)
            sp = lambda c: (lambda x: txt(x.group(1)) if x else None)(re.search(r'<span class="%s\b[^"]*">(.*?)</span>' % c, b, re.S))
            nm = re.search(r'class="descricao[^"]*">\s*(?:<[^>]+>\s*)*([^<]+)', b)
            out.append({"id": int(cid), "data": sp("data"), "nome": H.unescape(nm.group(1)).strip() if nm else None,
                        "itens": sp("itens"), "anexos": sp("arquivos"), "precos": sp("precos"),
                        "termo_ref": "Não" if re.search(r'class="termo">\s*<span class="text-danger', b) else "Sim"})
        pg = re.search(r'data-quant-paginas="(\d+)"', h)
        return {"total": total, "paginas": int(pg.group(1)) if pg else 1, "cotacoes": out}

    # ---------- Cotacao: montagem ----------
    def ctx_item(self, id_cotacao, id_item):
        """Campos 'extra' para pesquisar no contexto de um item de cotacao."""
        return {"CotacaoItem.id_cotacao": str(id_cotacao), "CotacaoItem.id_cotacao_item": str(id_item)}

    def alternar_preco(self, id_cotacao, id_item, preco, estado, legislacao="2"):
        """Liga/desliga um preco da pesquisa no item (o endpoint e um TOGGLE: chamar de novo remove).
        Retorna o JSON; FlagIsChecked=True significa que o preco ficou no item."""
        data = {"IdCotacao": int(id_cotacao), "LegislacaoItem": legislacao, "LegislacaoSelecionada": legislacao,
                "Legislacao": legislacao, "IdProduto": preco["id_produto"], "IdFontePesquisa": int(preco["id_fonte_pesquisa"]),
                "formula": preco.get("formula"), "idIndice": preco.get("id_indice") or "",
                "IdLogPesquisa": estado.get("IdLogPesquisa", ""), "FiltrosAplicados": estado.get("FiltrosAplicados", ""),
                "LoadSugestions": False, "IdCotacaoItem": str(id_item), "TipoPrecoSugerido": None,
                "Produto": preco["id_produto"], "IsSaude": None, "IsMinhaInstituicao": False,
                "valorCorrigidoCmed": None, "ListaPropostasItemLicitacaoRemovidas": None}
        url = "/PrecosPublicos/AdicionarPreco?idItem=%s&idFonte=%s&idProduto=%s&calcularPrecoEstimado=true" % (
            id_item, preco["id_fonte_pesquisa"], preco["id_produto"])
        r = self.s.post(B + url, data=json.dumps(data), timeout=180,
                        headers={"Content-Type": "application/json", "X-Requested-With": "XMLHttpRequest"})
        return r.json()

    def alterar_formula(self, id_item, id_produto, formula="PRECO_FORNECEDOR_VENCEDOR"):
        """Troca a formula de um preco ja vinculado ao item (equivale a editar a formula na tela de precos do item).
        id_produto = data-id-produto da linha (li); id_item = id do item da cotacao (ci). Cotacao nao finalizada."""
        r = self._post("/PrecosPublicos/Editar?li=%s&ci=%s" % (id_produto, id_item),
                       {"fp": "", "formula": formula, "idIndice": "", "isSaude": "false", "valorPrecoCmed": ""}, timeout=180)
        if r.status_code != 200: raise RuntimeError("alterar_formula: HTTP %s" % r.status_code)
        try:
            return r.json()
        except ValueError:
            return {"texto": r.text[:300]}

    UNIDADES = None  # cache {nome: id}

    def unidades(self, id_cotacao):
        if not BP.UNIDADES or not getattr(self, "_modal_item", None):
            h = self._post("/Cotacoes/RenderHTMLModalCriarOuEditarCotacaoItem",
                           {"IdCotacaoItem": "0", "IdCotacao": str(id_cotacao), "ApenasVisualizacao": "false"}).json()["HtmlCode"]
            self._modal_item = h
            m = re.search(r'<select[^>]*IdUnidadeMedida[^>]*>(.*?)</select>', h, re.S)
            BP.UNIDADES = {H.unescape(t).strip(): int(v) for v, t in re.findall(r'<option[^>]*value="(\d+)"[^>]*>([^<]*)', m.group(1))}
        return BP.UNIDADES

    def criar_cotacao(self, nome, observacao="", legislacao="2"):
        """Cria cotacao vazia. ATENCAO: o servidor pode criar e mesmo assim responder erro;
        o retorno e confirmado pela listagem. Nunca repetir sem conferir. -> id"""
        pag = self._get("/Cotacoes/Nova").text
        base = serializar_form(pag, "formEditarCot")
        sub = {"Nome": nome, "Observacao": observacao, "Legislacao": legislacao}
        fd = [("objVM." + k, (None, sub.get(k, v))) for k, v in base]
        r = self.s.post(B + "/Cotacoes/CriarCotacao", files=fd, headers=AJAX, timeout=180)
        try: j = r.json()
        except ValueError: j = {}
        m = re.search(r"/Cotacoes/Editar/(\d+)", str(j.get("Redirection") or ""))
        if m: return int(m.group(1))
        L = self.listar_cotacoes("andamento")["cotacoes"]
        achadas = [c["id"] for c in L if c["nome"] == nome]
        if achadas: return max(achadas)
        raise RuntimeError("criar_cotacao: %s" % j)

    def criar_item(self, id_cotacao, nome, descricao, quantidade, unidade="Unidades", formula="MEDIA_PRECOS", codigo="", id_item=None):
        """Cria (ou edita, com id_item) um item. unidade: nome da lista do sistema (ver unidades()). -> id do item"""
        un = self.unidades(id_cotacao)
        idun = un.get(unidade) or next((v for k, v in un.items() if k.lower() == str(unidade).lower()), None)
        if not idun: raise ValueError("unidade desconhecida: %s" % unidade)
        antes = {i["id"] for i in self.itens_todos(id_cotacao)} if id_item is None else set()
        h = self._modal_item if id_item is None else self._post("/Cotacoes/RenderHTMLModalCriarOuEditarCotacaoItem",
                {"IdCotacaoItem": str(id_item), "IdCotacao": str(id_cotacao), "ApenasVisualizacao": "false"}).json()["HtmlCode"]
        d = serializar_form(h, "FormCriarOuEditarCotacaoItem")
        P = "ModalCriarOuEditarCotacaoItem."
        q = ("%.2f" % float(quantidade)).replace(".", ",")
        sub = {P + "IdCotacao": str(id_cotacao), P + "Nome": nome, P + "Descricao": descricao, P + "Codigo": codigo,
               P + "Quantidades[0].Quantidade": q, P + "Quantidades[0].IdUnidadeMedida": str(idun), P + "Formula": formula}
        if id_item: sub[P + "IdCotacaoItem"] = str(id_item)
        dd = [(k, sub.get(k, v)) for k, v in d] + self._busca_itens_vm(id_cotacao)
        j = self._post("/Cotacoes/CriarOuEditarCotacaoItem", dd).json()
        if str(j.get("SuccessfullyExecuted")) != "True": raise RuntimeError("criar_item: %s" % j)
        if id_item: return int(id_item)
        novos = [i["id"] for i in self.itens_todos(id_cotacao) if i["id"] not in antes]
        return novos[0] if novos else None

    def itens_todos(self, id_cotacao):
        """Todos os itens da cotacao, percorrendo as paginas (50 por pagina)."""
        out, pg, npg = [], 1, 1
        while pg <= npg:
            r = self.itens(id_cotacao, pg)
            npg = r.get("paginas") or 1
            out += r["itens"]; pg += 1
        return out

    @staticmethod
    def _busca_itens_vm(id_cotacao, pagina=1):
        ks = ["FiltroCodigo", "FiltroNome", "FiltroPrecoMinimo", "FiltroPrecoMaximo", "FiltroQtdMinima", "FiltroQtdMaxima",
              "FiltroQtdPrecosMinima", "FiltroQtdPrecosMaxima", "FiltroUnidadeMedida", "IdLote"]
        return [("BuscaItensVM.IdCotacao", str(id_cotacao))] + [("BuscaItensVM." + k, "") for k in ks] + [("BuscaItensVM.Pagina", str(pagina))]

    def itens(self, id_cotacao, pagina=1):
        """Itens da cotacao: [{id, n, nome, preco_estimado, qtd, total, precos, ...}] + valor_global."""
        dados = {k.split(".")[1]: v for k, v in self._busca_itens_vm(id_cotacao, pagina)}
        j = self._post("/Cotacoes/BuscarItens", dados).json()
        h = j.get("HtmlCode") or ""
        out, vistos = [], set()
        for m in re.finditer(r'<li data-id-cotacao-item="(\d+)"[^>]*class="li-cotacao-item', h):
            iid = int(m.group(1))
            if iid in vistos: continue
            vistos.add(iid)
            seg = h[m.start(): m.start() + 12000]
            t = txt(seg[:seg.find("Editar Item")] if "Editar Item" in seg else seg[:3000])
            head = h[m.start(): h.find(">", m.start())]
            pp = re.search(r'data-possui-precos="(\w+)"', head); qq = re.search(r'data-quantidade="([^"]*)"', head)
            out.append({"id": iid, "possui_precos": pp and pp.group(1) == "True", "quantidade": num_br(qq.group(1)) if qq else None,
                        "resumo": t[:400]})
        pg = re.search(r'data-quant-paginas="(\d+)"', h)
        return {"valor_global": j.get("valorGlobal"), "paginas": int(pg.group(1)) if pg else 1, "itens": out, "html": h}

    def precos_item(self, id_item):
        """Precos vinculados a um item (texto por linha) + estatisticas exibidas."""
        h = self._post("/Cotacoes/Precos", {"IdCotacaoItem": str(id_item), "PrecoEstimado": "", "ApenasVisualizacao": "false",
                                             "pagina": "1", "incluirContadorPrintsPendentes": "false"}).json().get("HtmlCode") or ""
        linhas = []
        for tr in re.findall(r"<tr class=\"info-preco\s[^>]*data-id-produto[^>]*>.*?</tr>", h, re.S):
            idp = re.search(r"data-id-produto='?\"?(\d+)", tr)
            vals = [txt(x) for x in re.findall(r"<td\b[^>]*>(.*?)</td>", tr, re.S)]
            linhas.append({"id_produto": idp.group(1) if idp else None, "colunas": [v for v in vals if v]})
        t = txt(h); dp = re.search(r"Desvio Padr\S* (R\$ [\d.,]+)", t); cv = re.search(r"Coeficiente: ([\d.,]+)", t)
        return {"precos": linhas, "desvio_padrao": dp and dp.group(1), "coef_variacao": cv and cv.group(1), "html": h}

    def excluir_item(self, id_item, pagina=1):
        """Exclui um item da cotacao (com os precos vinculados). So em cotacao propria. -> JSON (SuccessfullyExecuted, valorGlobal)."""
        j = self._post("/Cotacoes/ExcluirItem", {"id": str(id_item), "pagina": str(pagina)}).json()
        if str(j.get("SuccessfullyExecuted")) != "True": raise RuntimeError("excluir_item: %s" % j)
        return j

    def finalizar(self, id_cotacao, finalizar=True):
        r = self.s.post(B + "/Cotacoes/FinalizarCotacao", data=json.dumps({"idCotacao": int(id_cotacao), "finalizar": finalizar}),
                        headers={"Content-Type": "application/json", "X-Requested-With": "XMLHttpRequest"}, timeout=180)
        return r.json()

    def excluir_cotacao(self, id_cotacao):
        """Exclusao (vai para 'Restaurar'/excluidas). So para cotacoes criadas nesta sessao ou com pedido expresso."""
        r = self._post("/Cotacoes/Excluir/%s" % id_cotacao, "")
        return r.json()

    # ---------- Relatorios ----------
    def relatorio(self, id_cotacao, resumido=False, formato="pdf", destino=".", config=None, timeout=300):
        """Gera e baixa o relatorio da cotacao. resumido=True -> 'Relatorio Resumido' (sintetico);
        False -> completo (detalhado). formato: pdf | excel. config: dict com chaves do formulario
        (sem o prefixo 'GerarRelatorio.Configuracao.'), p.ex. {"formulaCotacaoItem": "MEDIA_PRECOS"}.
        Retorna o caminho do arquivo."""
        pag = self._form_relatorio()
        dados = serializar_form(pag, "FormGenerateReportFile")
        uid = dict(dados).get("UserId", "")
        agora = time.strftime("%y-%m-%d_%H-%M-%S")
        sub = {"GerarRelatorio.IdCotacao": str(id_cotacao), "GerarRelatorio.FlagRelatorioResumido": "True" if resumido else "False",
               "NomeRelatorio": "%s/Cotacao_%s.pdf" % (uid, agora)}
        if formato == "excel":
            sub["GerarRelatorio.Configuracao.ExcelApenasResumoItens"] = "True" if resumido else "False"
        for k, v in (config or {}).items():
            sub["GerarRelatorio.Configuracao." + k] = v
        dd, vistos = [], set()
        for k, v in dados:
            if k in sub:
                if k in vistos: continue
                vistos.add(k); dd.append((k, sub[k]))
            else: dd.append((k, v))
        for k, v in sub.items():
            if k not in vistos: dd.append((k, v))
        ep = "/Relatorios/GeneratePdfFile" if formato == "pdf" else "/Relatorios/GenerateExcelFile"
        r = self._post(ep, dd, timeout=180)
        j = r.json()
        ok = j.get("SucessfullyExecuted", j.get("SuccessfullyExecuted"))
        if str(ok).lower() != "true": raise RuntimeError("relatorio: %s" % j)
        nome = j.get("nomeRelatorio")
        t0 = time.time(); zipado = False
        while True:
            try:
                b = self._post("/Relatorios/BuscaRelatorio", {"nomeRelatorio": nome}, timeout=60).json()
            except Exception as ex:  # queda transitoria do proxy/servidor: tenta de novo
                print("relatorio: retry BuscaRelatorio", type(ex).__name__, flush=True); time.sleep(15); b = {}
            if int(b.get("idNotificacao") or 0) != 0:
                zipado = bool(b.get("IsZipRelatorio")); break
            if time.time() - t0 > timeout: raise TimeoutError("relatorio nao ficou pronto: %s" % nome)
            time.sleep(4)
        if zipado: nome = nome.replace(".pdf", ".zip")
        d = None
        for _t in range(5):
            try:
                d = self.s.get(B + "/Relatorios/DownloadRelatorio", params={"nomeRelatorio": nome, "isZipRelatorio": str(zipado).lower()}, timeout=600); break
            except Exception as ex:  # queda transitoria do proxy/servidor: tenta de novo
                print("relatorio: retry download", type(ex).__name__, flush=True); time.sleep(20)
        if d is None: raise RuntimeError("relatorio: download falhou: %s" % nome)
        if not d.content: raise RuntimeError("relatorio vazio")
        ext = os.path.splitext(nome)[1] or (".pdf" if formato == "pdf" else ".xlsx")
        cd = d.headers.get("content-disposition") or ""
        m = re.search(r'filename\*?=(?:UTF-8\'\')?"?([^";]+)', cd)
        if m: ext = os.path.splitext(m.group(1))[1] or ext
        arq = os.path.join(destino, "cotacao_%s_%s%s" % (id_cotacao, "resumido" if resumido else "completo", ext))
        open(arq, "wb").write(d.content)
        return arq

    def _form_relatorio(self):
        if not getattr(self, "_pag_minhas", None):
            self._pag_minhas = self._get("/Cotacoes").text
        return self._pag_minhas


if __name__ == "__main__":
    # python3 bp.py (conferencia local, sem rede) | --login | --sair | <termo>
    import sys
    try:
        args = sys.argv[1:]
        if not args:
            c = json.load(open(CRED, encoding="utf-8-sig"))
            if not c.get("usuario") or not c.get("senha") or c.get("senha") == "PREENCHER":
                print("CREDENCIAIS_INVALIDAS: usuario/senha nao preenchidos"); sys.exit(3)
            print("PRONTO: cliente e credenciais no lugar; sessao gravada:", "sim" if os.path.exists(SESSAO) else "nao",
                  "| login so no primeiro uso (conectar)")
            sys.exit(0)
        b = BP()
        if args == ["--sair"]:
            b.carregar_sessao(); print("SESSAO_ENCERRADA" if b.sair() else "SESSAO_ENCERRADA (nao havia sessao gravada)"); sys.exit(0)
        if args == ["--login"]:
            print("sessao", b.conectar()); sys.exit(0)
        print("sessao", b.conectar())
        r = b.pesquisar(" ".join(args))
        print(r["total"], "precos |", r["paginas"], "paginas |", r["filtros_aplicados"])
        for p in r["precos"][:3]: print(p["preco"], p.get("uf"), p.get("data"), (p["descricao"] or "")[:70])
    except CredenciaisInvalidas as e:
        print("CREDENCIAIS_INVALIDAS:", e); sys.exit(3)
    except CredencialEmUso as e:
        print("CREDENCIAL_EM_USO:", e); sys.exit(6)
    except (RedeIndisponivel, requests.exceptions.RequestException) as e:
        print("REDE_INDISPONIVEL:", e); sys.exit(4)
# === bp.py END ===
```

## Código — `bpq.py`

```python
# === bpq.py BEGIN ===
# -*- coding: utf-8 -*-
"""bpq.py - consultas SOMENTE LEITURA ao Banco de Precos para subagentes (usa a sessao ja aberta) - v1.1 (2026-10-27).
Nunca faz login: se a sessao nao valer, imprime SESSAO_INVALIDA e sai com codigo 3.

  python3 bpq.py pesquisar "papel sulfite a4" [opcoes]
    Formulario principal:
      --uf GO,DF                 --periodo ULTIMO_ANO|ULTIMOS_6_MESES|ULTIMOS_2_ANOS|...   --de dd/mm/aaaa --ate dd/mm/aaaa
      --tipo Todos|SomenteComprasNet|SomenteNaoComprasNet   (Principais | Inc. I | Inc. II do art. 5 da IN 65/2021)
      --termo-exato              (apenas o termo digitado)    --por-objeto   (pesquisar pelo objeto da licitacao)
      --ambito 1,2,3             (1 Federal 2 Estadual 3 Municipal 4 Internacional 5 Geral 6 Privado 7 Sistema S
                                  8 Economia Mista 9 Estatal 10 Conselho de Classe 11 Publico)
      --porte MICROEMPRESA,EMPRESA_PEQUENO_PORTE,GRUPO_1_GRANDE_PORTE...GRUPO_4_MEDIO_PORTE   (porte do vencedor)
      --qtd-fornec N --qtd-op Maior|Menor|Igual     (numero de fornecedores da licitacao)
      --marca X --cnpj X --referencia N --instituicao X --srp --homologados --me-epp
      --ordem PrecoUnitario|Data|Quantidade|QuantidadeFornecedor|UF|Produto|Relevancia  --cresc  --paginas 2
    Refino do resultado (valores das listas = os de unidades_top/fontes_top/produtos_top/setores_top):
      --un RESMA,PACOTE  --fonte "Compras.gov.br"  --modalidade DISPENSA  --produto "..."  --setor "..."
      --palavra 75g  --pmin 10 --pmax 50  --qtd-min 10 --qtd-max 5000  --data-min aaaa-mm-dd --data-max aaaa-mm-dd
  python3 bpq.py detalhes <id_produto> <id_fonte> <formula>
Saida: JSON compacto (uma linha por preco) para economizar contexto.
O filtro Materiais/Servicos do site nao tem efeito e por isso nao e exposto.
"""
import sys, os, json, argparse, signal
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from bp import BP
if hasattr(signal, "SIGPIPE"):
    signal.signal(signal.SIGPIPE, signal.SIG_DFL)   # saida encadeada em head/grep nao gera traceback


def main():
    ap = argparse.ArgumentParser()
    sp = ap.add_subparsers(dest="cmd")
    p = sp.add_parser("pesquisar")
    p.add_argument("termo")
    p.add_argument("--uf", default="")
    p.add_argument("--periodo", default="ULTIMO_ANO")
    p.add_argument("--de"); p.add_argument("--ate")
    p.add_argument("--tipo", default="Todos")
    p.add_argument("--termo-exato", action="store_true"); p.add_argument("--por-objeto", action="store_true")
    p.add_argument("--ambito", default=""); p.add_argument("--porte", default="")
    p.add_argument("--qtd-fornec", type=int); p.add_argument("--qtd-op", default="Igual", help="Maior|Menor|Igual")
    p.add_argument("--marca", default=""); p.add_argument("--cnpj", default="")
    p.add_argument("--referencia", default=""); p.add_argument("--instituicao", default="")
    p.add_argument("--srp", action="store_true"); p.add_argument("--homologados", action="store_true")
    p.add_argument("--me-epp", action="store_true")
    p.add_argument("--ordem", default="Relevancia"); p.add_argument("--cresc", action="store_true")
    p.add_argument("--paginas", type=int, default=1)
    p.add_argument("--un", default=""); p.add_argument("--fonte", default=""); p.add_argument("--modalidade", default="")
    p.add_argument("--produto", default=""); p.add_argument("--setor", default="")
    p.add_argument("--palavra", default="")
    p.add_argument("--pmin", type=float); p.add_argument("--pmax", type=float)
    p.add_argument("--qtd-min", type=int); p.add_argument("--qtd-max", type=int)
    p.add_argument("--data-min", default=""); p.add_argument("--data-max", default="")
    d = sp.add_parser("detalhes")
    d.add_argument("id_produto"); d.add_argument("id_fonte"); d.add_argument("formula")
    a = ap.parse_args()

    b = BP()
    if not b.carregar_sessao():
        print("SESSAO_INVALIDA"); sys.exit(3)

    if a.cmd == "pesquisar":
        sp_ = lambda s: [x.strip() for x in s.split(",") if x.strip()]
        kw = dict(periodo=a.periodo, ufs=sp_(a.uf), tipo=a.tipo, ordem=a.ordem, crescente=a.cresc,
                  srp=a.srp, homologados=a.homologados, me_epp=a.me_epp,
                  termo_exato=a.termo_exato, por_objeto=a.por_objeto,
                  ambitos=sp_(a.ambito), portes=sp_(a.porte),
                  marca=a.marca, cnpj=a.cnpj, referencia=a.referencia, instituicao=a.instituicao)
        if a.qtd_fornec is not None: kw.update(qtd_fornec=a.qtd_fornec, qtd_operador=a.qtd_op)
        if a.de: kw.update(data_ini=a.de, data_fim=a.ate)
        r = b.pesquisar(a.termo, **kw)
        ref = {}
        if a.un: ref["unidades"] = sp_(a.un)
        if a.fonte: ref["fontes"] = sp_(a.fonte)
        if a.modalidade: ref["modalidades"] = sp_(a.modalidade)
        if a.produto: ref["produtos"] = sp_(a.produto)
        if a.setor: ref["setores"] = sp_(a.setor)
        if a.palavra: ref["palavra_chave"] = a.palavra
        if a.pmin is not None: ref["valor_min"] = a.pmin
        if a.pmax is not None: ref["valor_max"] = a.pmax
        if a.qtd_min is not None: ref["qtd_min"] = a.qtd_min
        if a.qtd_max is not None: ref["qtd_max"] = a.qtd_max
        if a.data_min: ref["data_min"] = a.data_min
        if a.data_max: ref["data_max"] = a.data_max
        if ref:
            r = b.pesquisar(a.termo, estado=r["estado"], refinar=ref, **kw)
        precos = list(r["precos"])
        for pg in range(2, min(a.paginas, r["paginas"]) + 1):
            precos += b.pesquisar(a.termo, estado=r["estado"], refinar=ref or None, pagina=pg, **kw)["precos"]
        f = r["facetas"]
        print(json.dumps({"total_antes_refino": r["total"], "paginas": r["paginas"], "filtros": r["filtros_aplicados"],
                          "unidades_top": f["unidades"][:12], "fontes_top": f["fontes"][:8],
                          "produtos_top": f["produtos"][:8], "setores_top": f["setores"][:5]}, ensure_ascii=False))
        for x in precos:
            print(json.dumps({k: x.get(k) for k in ("id_produto", "id_fonte_pesquisa", "formula", "preco", "quantidade_unidade",
                                                    "uf", "data", "qtd_fornecedores", "fonte")} |
                             {"desc": (x.get("descricao_completa") or x.get("descricao") or "")[:260]}, ensure_ascii=False))
    elif a.cmd == "detalhes":
        r = b.detalhes({"id_produto": a.id_produto, "id_fonte_pesquisa": a.id_fonte, "formula": a.formula})
        lic = {k: v for k, v in r["licitacao"].items() if k not in ("Links",)}
        print(json.dumps(lic, ensure_ascii=False))
        for p in r["propostas"]:
            print(json.dumps(p, ensure_ascii=False))
    else:
        ap.print_help()


if __name__ == "__main__":
    main()
# === bpq.py END ===
```

## Código — `aplicar.py`

```python
# === aplicar.py BEGIN ===
# -*- coding: utf-8 -*-
"""aplicar.py - ORQUESTRADOR: grava no Banco de Precos o resultado do swarm (uso exclusivo do agente principal) - v1.4 (2026-12-05).

  python3 aplicar.py plano.json [--relatorios resumido,completo] [--finalizar] [--sair] [--sem-saneamento]
  python3 aplicar.py plano.json --so-sanear        (so o saneamento e a formula, sem rede e sem login)

Antes de gravar, saneia cada item e escolhe a formula (metodo padrao do usuario, "metodo": "cv25" no plano):
- box plot com quartis inclusivos (QUARTIL.INC), em aplicacao unica, nas cestas com 3 ou mais precos:
  LI = max(0; Q1 - 1,5*AIQ), LS = Q3 + 1,5*AIQ; os precos fora de LI-LS passam de "selecionados" para
  "descartados_relevantes" com o motivo, e o JSON do item ganha a chave "saneamento" (marca da aplicacao unica;
  some se o pesquisador regravar o arquivo, e entao o saneamento vale para a nova cesta);
- formula: MEDIA_PRECOS se o CV dos remanescentes for ate 25%, MEDIANA_PRECOS se maior; com menos de 3 precos,
  MEDIA_PRECOS (excepcional, art. 9, par. 4, do Decreto estadual 9.900/2021).
"metodo": "fixo" no plano usa a "formula" de cada item como esta (replicar Orcamento Estimado existente).
--sem-saneamento: nao aplica o box plot (alvo de alto padrao); a formula continua escolhida pelo CV.

--sair: encerra a sessao (logoff) ao fim, inclusive se houver erro, liberando a credencial compartilhada.
Como e o orquestrador, pode fazer login (b.conectar reaproveita a sessao gravada ou abre uma nova).

plano.json:
{"cotacao": {"id": null, "nome": "Pesquisa de precos - ...", "observacao": "..."},
 "dir_resultados": "~/bp-work/swarm",
 "itens": [{"chave": "papel_a4", "nome": "...", "descricao": "...", "quantidade": 100,
            "unidade": "Resmas", "formula": "MEDIA_PRECOS"}]}
Idempotente: reaproveita a cotacao (id ou nome exato em andamento), nao recria item com o mesmo nome e
nao chama o toggle para preco que ja esta no item. Grava o id da cotacao de volta no plano.
"""
import sys, os, json, argparse, time, re, statistics as st
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))


def brl(v):
    s = "%.2f" % float(v); i, d = s.split("."); g = ""
    while len(i) > 3:
        g = "." + i[-3:] + g; i = i[:-3]
    return "R$ " + i + g + "," + d


def sanear(plano, dres, sem=False):
    """Box plot (aplicacao unica) e formula pelo CV, sem rede. Regrava os JSON saneados e o plano em memoria."""
    for it in plano["itens"]:
        arq = os.path.join(dres, it["chave"] + ".json")
        if not os.path.exists(arq): continue
        r = json.load(open(arq, encoding="utf-8"))
        sel = r.get("selecionados", [])
        if not sem and "saneamento" not in r and len(sel) >= 3:
            q1, _, q3 = st.quantiles([float(p["preco"]) for p in sel], n=4, method="inclusive")
            aiq = q3 - q1; li, ls = max(0.0, q1 - 1.5 * aiq), q3 + 1.5 * aiq
            fica, fora = [], []
            for p in sel:
                (fica if li <= float(p["preco"]) <= ls else fora).append(p)
            for p in fora:
                baixo = float(p["preco"]) < li
                r.setdefault("descartados_relevantes", []).append(dict(p, motivo="Saneamento (box plot): %s %s do limite %s (%s); Q1 %s, Q3 %s" % (
                    brl(p["preco"]), "abaixo" if baixo else "acima", "inferior" if baixo else "superior", brl(li if baixo else ls), brl(q1), brl(q3))))
            r["selecionados"] = sel = fica
            r["saneamento"] = {"metodo": "box plot, quartis inclusivos", "q1": round(q1, 4), "q3": round(q3, 4),
                               "li": round(li, 4), "ls": round(ls, 4), "antes": len(fica) + len(fora), "depois": len(fica)}
            json.dump(r, open(arq, "w", encoding="utf-8"), ensure_ascii=False, indent=1)
            if fora: print("saneamento", it["chave"], "excluidos", [p["id_produto"] for p in fora])
        if plano.get("metodo", "cv25") == "cv25":
            ps = [float(p["preco"]) for p in sel]
            cv = (st.stdev(ps) / st.mean(ps) * 100) if len(ps) > 1 and st.mean(ps) else 0.0
            it["cv"] = round(cv, 1)
            it["formula"] = "MEDIA_PRECOS" if len(ps) < 3 or cv <= 25 else "MEDIANA_PRECOS"


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("plano")
    ap.add_argument("--relatorios", default="")
    ap.add_argument("--finalizar", action="store_true")
    ap.add_argument("--sair", action="store_true")
    ap.add_argument("--destino", default=os.path.expanduser("~/bp-work/rel"))
    ap.add_argument("--sem-saneamento", action="store_true")
    ap.add_argument("--so-sanear", action="store_true")
    a = ap.parse_args()
    plano = json.load(open(a.plano, encoding="utf-8"))
    dres = os.path.expanduser(plano.get("dir_resultados", "~/bp-work/swarm"))
    sanear(plano, dres, a.sem_saneamento)
    json.dump(plano, open(a.plano, "w", encoding="utf-8"), ensure_ascii=False, indent=1)
    if a.so_sanear:
        for it in plano["itens"]: print("formula", it["chave"], it.get("formula"), "cv", it.get("cv"))
        return
    from bp import BP
    b = BP()
    print("sessao", b.conectar())
    try:
        aplicar(a, b, plano, dres)
    finally:
        if a.sair:
            print("SESSAO_ENCERRADA" if b.sair() else "SESSAO_ENCERRADA (sem logoff)")


def precos(b, iid, chave):
    """precos_item com nova tentativa em queda transitoria do proxy (leitura; seguro repetir)."""
    for _t in range(4):
        try:
            return b.precos_item(iid)["precos"]
        except Exception as ex:
            print("retry precos_item", chave, type(ex).__name__, flush=True); time.sleep(20); b.conectar()
    raise RuntimeError("precos_item falhou: %s" % chave)


def aplicar(a, b, plano, dres):
    c = plano["cotacao"]
    if not c.get("id"):
        ex = [x["id"] for x in b.listar_cotacoes("andamento")["cotacoes"] if x["nome"] == c["nome"]]
        c["id"] = max(ex) if ex else b.criar_cotacao(c["nome"], c.get("observacao", ""))
        json.dump(plano, open(a.plano, "w", encoding="utf-8"), ensure_ascii=False, indent=1)
    cid = c["id"]
    print("cotacao", cid)

    existentes = {}
    for it in b.itens_todos(cid):  # BuscarItens pagina de 50 em 50
        nome = it["resumo"].split(" ", 1)[1] if " " in it["resumo"] else it["resumo"]
        existentes[it["id"]] = nome
    print("itens existentes", len(existentes))
    rel = []
    for it in plano["itens"]:
        iid = it.get("id") or next((k for k, v in existentes.items() if v.startswith(it["nome"])), None) \
            or next((k for k, v in existentes.items() if re.search(r"(?<![\w-])%s(?![\w-])" % re.escape(it["chave"]), v)), None)
        if not iid:
            iid = b.criar_item(cid, it["nome"], it["descricao"], it["quantidade"], it.get("unidade", "Unidades"),
                               it.get("formula", "MEDIA_PRECOS"), it.get("codigo", ""))
            it["formula_aplicada"] = it.get("formula", "MEDIA_PRECOS")
        elif it.get("formula_aplicada") != it.get("formula", "MEDIA_PRECOS"):  # item ja existia: ajusta a formula
            b.criar_item(cid, it["nome"], it["descricao"], it["quantidade"], it.get("unidade", "Unidades"),
                         it.get("formula", "MEDIA_PRECOS"), it.get("codigo", ""), id_item=iid)
            it["formula_aplicada"] = it.get("formula", "MEDIA_PRECOS")
        it["id"] = iid
        arq = os.path.join(dres, it["chave"] + ".json")
        if not os.path.exists(arq):
            rel.append((it["chave"], iid, "SEM_RESULTADO", None)); continue
        res = json.load(open(arq, encoding="utf-8"))
        ja = {p["id_produto"] for p in precos(b, iid, it["chave"])}
        ult = None
        for p in res.get("selecionados", []):
            if str(p["id_produto"]) in ja: continue
            j = b.alternar_preco(cid, iid, {"id_produto": str(p["id_produto"]), "id_fonte_pesquisa": str(p["id_fonte_pesquisa"]),
                                           "formula": p.get("formula"), "id_indice": ""}, {})
            if not j.get("FlagIsChecked"):  # toggle desligou: religa uma vez
                j = b.alternar_preco(cid, iid, {"id_produto": str(p["id_produto"]), "id_fonte_pesquisa": str(p["id_fonte_pesquisa"]),
                                               "formula": p.get("formula"), "id_indice": ""}, {})
            ult = j.get("PrecoEstimadoItem", ult)
        n = len(precos(b, iid, it["chave"]))
        rel.append((it["chave"], iid, n, ult))
    json.dump(plano, open(a.plano, "w", encoding="utf-8"), ensure_ascii=False, indent=1)
    for r in rel: print("item", *r)
    print("valor_global", b.itens(cid)["valor_global"])
    if a.finalizar:
        print("finalizar", b.finalizar(cid, True))
    os.makedirs(a.destino, exist_ok=True)
    fs = {it.get("formula", "MEDIA_PRECOS") for it in plano["itens"]}
    formula_rel = fs.pop() if len(fs) == 1 else "CALCULO_ITEM"  # uma so formula: o relatorio a nomeia
    for tipo in [x for x in a.relatorios.split(",") if x]:
        print("relatorio", b.relatorio(cid, resumido=(tipo == "resumido"), destino=a.destino,
                                       config={"formulaCotacaoItem": formula_rel}))


if __name__ == "__main__":
    main()
# === aplicar.py END ===
```

## Código — `reconciliar.py`

```python
# === reconciliar.py BEGIN ===
# -*- coding: utf-8 -*-
"""reconciliar.py - v1.0 (2026-11-05) - faz os precos vinculados a cada item da cotacao coincidirem com a selecao
(<dir_resultados>/<chave>.json do plano).
  python3 reconciliar.py swarm/plano.json [--so chave1,chave2] [--seco]
Remove (toggle) precos vinculados que nao estao na selecao e liga os que faltam. --seco so lista as diferencas.
Uso exclusivo do orquestrador, so em cotacao propria; cotacao finalizada: desfinalizar antes (b.finalizar(id, False)).
Para desligar um preco usa ~/bp-work/cache/rows/<id_produto>.json (linha da pesquisa com id_fonte_pesquisa e formula);
sem esse arquivo, avisa SEM_METADADOS e nao mexe. Nao faz logoff (use bp.py --sair ao fim do trabalho).
"""
import sys, os, json, argparse, time
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from bp import BP


def vinculados(b, iid):
    for _ in range(4):
        try:
            return {p["id_produto"] for p in b.precos_item(iid)["precos"] if p.get("id_produto")}
        except Exception as ex:
            print("retry precos_item", iid, type(ex).__name__); time.sleep(15); b.conectar()
    raise RuntimeError("precos_item falhou %s" % iid)


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("plano"); ap.add_argument("--so", default=""); ap.add_argument("--seco", action="store_true")
    a = ap.parse_args()
    plano = json.load(open(a.plano, encoding="utf-8"))
    dres = os.path.expanduser(plano.get("dir_resultados"))
    cid = plano["cotacao"]["id"]
    so = {x for x in a.so.split(",") if x}
    b = BP(); print("sessao", b.conectar())
    nomes = {}
    for it in b.itens_todos(cid):
        nm = it["resumo"].split(" ", 1)[1] if " " in it["resumo"] else it["resumo"]
        nomes[it["id"]] = nm
    tot = {"fora": 0, "faltando": 0}
    for it in plano["itens"]:
        if so and it["chave"] not in so: continue
        iid = it.get("id") or next((k for k, v in nomes.items() if v.startswith(it["nome"])), None)
        if not iid: print("SEM_ITEM", it["chave"]); continue
        sel = {str(p["id_produto"]): p for p in json.load(open(os.path.join(dres, it["chave"] + ".json")))["selecionados"]}
        ja = vinculados(b, iid)
        fora, falt = ja - set(sel), set(sel) - ja
        if not fora and not falt: continue
        print(it["chave"], iid, "fora", sorted(fora), "faltando", sorted(falt))
        tot["fora"] += len(fora); tot["faltando"] += len(falt)
        if a.seco: continue
        cache = os.path.expanduser("~/bp-work/cache/rows")
        for idp in fora:
            fr = os.path.join(cache, idp + ".json")
            if not os.path.exists(fr):  # id_fonte e formula vem do cache das consultas (linhas da pesquisa)
                print("  SEM_METADADOS", idp, "- desligar pela tela"); continue
            r = json.load(open(fr))
            p = {"id_produto": idp, "id_fonte_pesquisa": str(r["id_fonte_pesquisa"]), "formula": r.get("formula")}
            j = b.alternar_preco(cid, iid, p, {})
            if j.get("FlagIsChecked"):  # estava desligado: o toggle o ligou; desliga de novo
                b.alternar_preco(cid, iid, p, {})
        for idp in falt:
            p = sel[idp]
            j = b.alternar_preco(cid, iid, {"id_produto": idp, "id_fonte_pesquisa": str(p["id_fonte_pesquisa"]), "formula": p.get("formula")}, {})
            if not j.get("FlagIsChecked"):
                b.alternar_preco(cid, iid, {"id_produto": idp, "id_fonte_pesquisa": str(p["id_fonte_pesquisa"]), "formula": p.get("formula")}, {})
        print("  depois:", len(vinculados(b, iid)), "selecionados:", len(sel))
    print("diferencas", tot)


if __name__ == "__main__":
    main()
# === reconciliar.py END ===
```

## Código — `memorial.py`

```python
# === memorial.py BEGIN ===
# -*- coding: utf-8 -*-
"""memorial.py - gera o memorial de decisoes (.md) de uma pesquisa feita com o swarm - v1.2 (2026-12-05).
Nao acessa a rede: le o plano e os JSON dos pesquisadores e junta a secao de decisoes escrita pelo orquestrador.

  python3 memorial.py swarm/plano.json --decisoes swarm/decisoes.md --saida rel/memorial.md [--valor-global "R$ ..."]

O memorial acompanha SEMPRE os relatorios do Banco de Precos e serve de base para o documento de
Orcamento Estimado da fase preparatoria (metodologia, pesquisa de precos e valor estimado).
Estrutura: 1. Identificacao; 2. Decisoes e criterios (texto do orquestrador, decisoes.md);
3. Resultado por item (estatisticas, precos selecionados, referencias complementares, descartes);
4. Quadro-resumo dos valores estimados.
Valor unitario do quadro: MEDIA_PRECOS -> media; MEDIANA_PRECOS -> mediana; MENOR_PRECO -> menor preco;
MEDIA_SANEADA -> media dos precos dentro de media +- 1 desvio padrao (criterio usual; conferir no relatorio);
demais formulas (MEDIA_GRUPO, MEDIA_SANEADA_TCU/DF/SC/PA) nao sao recalculadas: a linha sai como
"ver relatorio" e o total fica marcado como parcial. O valor oficial e sempre o do relatorio do Banco de Precos.
Com "metodo": "cv25" no plano (padrao), cada item traz o saneamento pelo box plot (chave "saneamento" do JSON,
gravada pelo aplicar.py) e o motivo da formula (CV ate 25% -> media; maior -> mediana; menos de 3 precos -> media
excepcional).
"""
import sys, os, json, argparse, statistics as st, time

FORMULAS = {"MEDIA_PRECOS": "média aritmética", "MEDIANA_PRECOS": "mediana", "MENOR_PRECO": "menor preço",
            "MEDIA_SANEADA": "média saneada: preços dentro de média ± 1 desvio padrão"}


def unitario(formula, ps):
    """Valor unitario pela formula do item; None quando a formula nao e recalculada aqui."""
    if not ps: return None
    f = (formula or "MEDIA_PRECOS").upper()
    if f == "MEDIA_PRECOS": return round(st.mean(ps), 2)
    if f == "MEDIANA_PRECOS": return round(st.median(ps), 2)
    if f == "MENOR_PRECO": return round(min(ps), 2)
    if f == "MEDIA_SANEADA":
        m = st.mean(ps); dp = st.stdev(ps) if len(ps) > 1 else 0.0
        dentro = [x for x in ps if m - dp <= x <= m + dp] or ps
        return round(st.mean(dentro), 2)
    return None


def brl(v):
    if v is None: return "-"
    s = "%.2f" % float(v)
    i, d = s.split(".")
    neg = i.startswith("-"); i = i.lstrip("-")
    g = ""
    while len(i) > 3:
        g = "." + i[-3:] + g; i = i[:-3]
    return ("-" if neg else "") + "R$ " + i + g + "," + d


def cel(t):
    return str(t if t is not None else "").replace("|", "/").replace("\n", " ").strip()


def stats(ps):
    if not ps: return {}
    m = st.mean(ps); md = st.median(ps)
    dp = st.stdev(ps) if len(ps) > 1 else 0.0
    return {"n": len(ps), "media": m, "mediana": md, "min": min(ps), "max": max(ps), "dp": dp, "cv": (dp / m * 100) if m else 0}


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("plano")
    ap.add_argument("--decisoes", default="")
    ap.add_argument("--saida", default="")
    ap.add_argument("--valor-global", default="")
    a = ap.parse_args()
    plano = json.load(open(a.plano, encoding="utf-8"))
    dres = os.path.expanduser(plano.get("dir_resultados", "~/bp-work/swarm"))
    c = plano["cotacao"]
    L = []
    L.append("# Memorial da pesquisa de preços: " + c.get("nome", ""))
    L.append("")
    L.append("## 1. Identificação")
    L.append("")
    L.append("- Cotação no Banco de Preços: nº " + str(c.get("id") or "(não gravada)"))
    if c.get("observacao"): L.append("- Observação registrada na cotação: " + c["observacao"])
    L.append("- Memorial gerado em " + time.strftime("%d/%m/%Y %H:%M"))
    L.append("- Itens: " + str(len(plano["itens"])))
    L.append("")
    L.append("## 2. Decisões e critérios adotados")
    L.append("")
    if a.decisoes and os.path.exists(os.path.expanduser(a.decisoes)):
        L.append(open(os.path.expanduser(a.decisoes), encoding="utf-8").read().strip())
    else:
        L.append("(seção de decisões não informada)")
    L.append("")
    L.append("## 3. Resultado por item")
    resumo = []
    for n, it in enumerate(plano["itens"], 1):
        arq = os.path.join(dres, it["chave"] + ".json")
        L.append("")
        L.append("### 3.%d. %s" % (n, it["nome"]))
        L.append("")
        L.append("Descrição: " + cel(it.get("descricao")))
        L.append("")
        fml = it.get("formula", "MEDIA_PRECOS")
        if not os.path.exists(arq):
            L.append("Quantidade: %s %s." % (it.get("quantidade"), it.get("unidade", "")))
            L.append(""); L.append("Sem resultado de pesquisa."); resumo.append((n, it, None)); continue
        r = json.load(open(arq, encoding="utf-8"))
        sel = r.get("selecionados", [])
        s = stats([float(p["preco"]) for p in sel])
        if plano.get("metodo", "cv25") == "cv25" and s:
            mot = ("média aritmética, em caráter excepcional por haver menos de 3 preços, nos termos do art. 9º, § 4º, do Decreto estadual nº 9.900/2021" if s["n"] < 3
                   else "%s, porque o coeficiente de variação dos preços remanescentes (%s%%) %s 25%%" % (
                       "média aritmética" if fml == "MEDIA_PRECOS" else "mediana", ("%.1f" % s["cv"]).replace(".", ","),
                       "não excede" if fml == "MEDIA_PRECOS" else "excede"))
            L.append("Quantidade: %s %s. Método: %s (%s)." % (it.get("quantidade"), it.get("unidade", ""), fml, mot))
        else:
            L.append("Quantidade: %s %s. Método: %s%s." % (it.get("quantidade"), it.get("unidade", ""), fml,
                     (" (" + FORMULAS[fml] + ")") if fml in FORMULAS else " (calculado pelo Banco de Preços; ver relatório)"))
        sn = r.get("saneamento")
        if sn:
            L.append("")
            L.append("Saneamento pelo box plot (quartis inclusivos): Q1 %s; Q3 %s; limites de %s a %s; %d preço(s) antes e %d depois." % (
                brl(sn["q1"]), brl(sn["q3"]), brl(sn["li"]), brl(sn["ls"]), sn["antes"], sn["depois"]))
        L.append("")
        if s:
            L.append("Estatísticas dos preços selecionados: n = %d; média %s; mediana %s; mínimo %s; máximo %s; desvio padrão %s; coeficiente de variação %s%%." % (
                s["n"], brl(s["media"]), brl(s["mediana"]), brl(s["min"]), brl(s["max"]), brl(s["dp"]), ("%.1f" % s["cv"]).replace(".", ",")))
        if r.get("termos_usados"):
            L.append("")
            L.append("Termos pesquisados: " + "; ".join(cel(t) for t in r["termos_usados"]) + ".")
        if r.get("filtros"):
            L.append("")
            L.append("Filtros: " + cel(r["filtros"]))
        L.append("")
        L.append("**Preços selecionados (compõem o valor estimado)**")
        L.append("")
        L.append("| # | Preço | Unidade/quantidade | UF | Data | Fonte | Id Banco de Preços | Compatibilidade |")
        L.append("|---|---|---|---|---|---|---|---|")
        for k, p in enumerate(sel, 1):
            L.append("| %d | %s | %s | %s | %s | %s | %s | %s |" % (k, brl(p.get("preco")), cel(p.get("quantidade_unidade")), cel(p.get("uf")),
                     cel(p.get("data")), cel(p.get("fonte")), cel(p.get("id_produto")), cel(p.get("compatibilidade"))))
        conv = r.get("convertidos") or []
        if conv:
            L.append("")
            L.append("**Referências complementares (preço do período inteiro, convertido em valor mensal; não compõem a média)**")
            L.append("")
            L.append("| Órgão | Pregão | Preço bruto | Meses | Perfis | Mensal calculado | Dedicação exclusiva | Compatibilidade |")
            L.append("|---|---|---|---|---|---|---|---|")
            for p in conv:
                L.append("| %s | %s | %s | %s | %s | %s | %s | %s |" % (cel(p.get("orgao")), cel(p.get("pregao")), brl(p.get("preco_bruto")),
                         cel(p.get("meses_do_periodo")), cel(p.get("perfis_no_item") or 1), brl(p.get("preco_mensal_calculado")),
                         cel(p.get("dedicacao_exclusiva")), cel(p.get("compatibilidade"))))
        desc = r.get("descartados_relevantes") or []
        if desc:
            L.append("")
            L.append("**Preços descartados**")
            L.append("")
            L.append("| Id | Preço | Motivo |")
            L.append("|---|---|---|")
            for p in desc:
                L.append("| %s | %s | %s |" % (cel(p.get("id_produto")), brl(p.get("preco")) if isinstance(p.get("preco"), (int, float)) else cel(p.get("preco")), cel(p.get("motivo"))))
        if r.get("observacoes"):
            L.append("")
            L.append("Observações do pesquisador: " + cel(r["observacoes"]))
        resumo.append((n, it, s, [float(p["preco"]) for p in sel]))
    L.append("")
    L.append("## 4. Quadro-resumo dos valores estimados")
    L.append("")
    L.append("| Item | Descrição | Quantidade | Nº de preços | Método | Valor unitário estimado | Valor total |")
    L.append("|---|---|---|---|---|---|---|")
    tot, parcial = 0.0, False
    for n, it, s, ps in resumo:
        fml = it.get("formula", "MEDIA_PRECOS")
        if not s:
            L.append("| %d | %s | %s %s | 0 | %s | - | - |" % (n, cel(it["nome"]), it.get("quantidade"), it.get("unidade", ""), fml)); continue
        u = unitario(fml, ps)
        if u is None:
            parcial = True
            L.append("| %d | %s | %s %s | %d | %s | ver relatório | ver relatório |" % (n, cel(it["nome"]), it.get("quantidade"), it.get("unidade", ""), s["n"], fml)); continue
        t = round(u * float(it.get("quantidade") or 0), 2); tot += t
        L.append("| %d | %s | %s %s | %d | %s | %s | %s |" % (n, cel(it["nome"]), it.get("quantidade"), it.get("unidade", ""), s["n"], fml, brl(u), brl(t)))
    L.append("| | **Total%s** | | | | | **%s** |" % (" (parcial: itens com fórmula calculada pelo Banco de Preços não somados)" if parcial else "", brl(tot)))
    if a.valor_global:
        L.append("")
        L.append("Valor global apurado pelo Banco de Preços: " + a.valor_global + ".")
    txt = "\n".join(L) + "\n"
    if a.saida:
        os.makedirs(os.path.dirname(os.path.abspath(os.path.expanduser(a.saida))), exist_ok=True)
        open(os.path.expanduser(a.saida), "w", encoding="utf-8").write(txt)
        print(os.path.expanduser(a.saida))
    else:
        print(txt)


if __name__ == "__main__":
    main()
# === memorial.py END ===
```

## Registro de mudanças

- 2026-12-05 (3) — teste com 35 itens em três lotes (cotações de teste 13600639, 13600645 e 13600647): preço convertido nunca em "selecionados" (protocolo, item 3b), unidade do item pela base predominante do mercado e medidas de 10 e 20 itens com 10 subagentes simultâneos. Código inalterado.

- 2026-12-05 (2) — primeira execução real do Gauntlet Loop (5 itens de TIC, cotação de teste 13600639): juiz com critério de fornecedor único por cesta e proibição de reprovar pelo valor; prompt do juiz com o mesmo padrão de semelhança do pesquisador; retirada direta das amostras reprovadas quando restam 5 ou mais aprovadas. `aplicar.py` v1.4 e `memorial.py` v1.2 executados no sistema real (saneamento, fórmula por item, relatório com cálculo de cada item). Código inalterado.

- 2026-12-05 — v1.8 (`aplicar.py` v1.4, `memorial.py` v1.2): decisões do usuário para toda pesquisa: box plot com quartis inclusivos e média ou mediana pelo CV (N < 3: média excepcional), aplicados pelo `aplicar.py` (`--so-sanear`, `--sem-saneamento`, `"metodo": "fixo"`), no lugar da média simples e da faixa de 50% a 150%; Gauntlet Loop com juiz Sonnet (Anexo E, `JUIZ.md`) e até 3 rodadas; subagentes dimensionados pelo limite do provedor; meta de 10 preços no protocolo. Saneamento, fórmula e memorial testados sem rede e com cliente simulado; troca de fórmula de item existente e juiz ainda não executados no sistema real.

- 2026-11-25 — regra 10: definir o padrão de qualidade antes da pesquisa e inverter os critérios quando o alvo é alto padrão; no prompt dos subagentes, dar o caminho absoluto de gravação (um deles gravou em outra pasta) e chaves próprias em nova rodada, para não sobrescrever. Código inalterado.
- 2026-11-16 — v1.7: regras de seleção do usuário (base declarada antes de objeto exato em itens por tempo; preços do próprio ente mantidos; fornecedor pela raiz do CNPJ; data do resultado na janela); investigação de itens com poucos preços; leitura obrigatória da reserva; preço gravado diferente do homologado e pregões por taxa de coordenação; armadilhas do cliente (`-h`, unidades do sistema, sessão de leitura) e medidas da reformulação. Código inalterado.
- 2026-11-06 — v1.6: decisão do usuário: preço do fornecedor vencedor em toda a pesquisa (fórmula padrão da conta `PRECO_FORNECEDOR_VENCEDOR`; antes mediana das propostas); `alterar_formula` (endpoint `PrecosPublicos/Editar`) troca a fórmula de preço vinculado; reformulação de catálogo em escala com a cotação montada; continuidade pelo cache em queda do site; conferência dos relatos dos pesquisadores.
- 2026-11-05 (2) — v1.5: `excluir_item` (endpoint `ExcluirItem`) e edição de item validados; `aplicar.py` v1.3 casa itens pelo código da chave (evita item duplicado após renomear); reformulação de catálogo com a cotação montada; decisões do usuário: preços de contratos e atas atualizados pelo índice do instrumento, valor do BP mantido pela mediana das propostas; sondagem de especificações alternativas para itens com menos de três preços.
- 2026-11-05 — v1.4: `itens_todos()` e `criar_item` em todas as páginas (o 51º item voltava sem id); retry no polling e no download do relatório; `aplicar.py` v1.2 (todas as páginas, retry em `precos_item`); `reconciliar.py` v1.0 (sincroniza a cotação com as cestas, validado em cotação própria). Seção 7.1: pesquisa de grande porte (OE de 245 itens, cotação 13474059), replicação do método do OE por decisão do usuário, exclusividade entre itens, até 12 subagentes.
- 2026-10-27 — Saneamento (v1.3): o Bootstrap deixou de fazer login (conferência local: md5, sintaxe, credenciais; `python3 bp.py` sem rede, `--login` para o teste de fumaça) e o logoff passou a ser encadeado no último passo (`aplicar.py --sair`, com `finally`; `sair()` só chama o servidor se houver cookie e limpa os cookies); aviso ao usuário de que a conta fica ocupada em pesquisas longas. `bpq.py` v1.1 expõe todos os filtros do cliente (`--termo-exato`, `--por-objeto`, `--ambito`, `--porte`, `--qtd-fornec/--qtd-op`, `--marca`, `--cnpj`, `--referencia`, `--instituicao`, `--me-epp`, `--produto`, `--setor`, `--qtd-min/max`, `--data-min/max`), devolve `produtos_top`/`setores_top`, retira `--ms` (sem efeito) e tolera saída encadeada. **Correção:** o nº de fornecedores ia no campo `txtQtdFornecedor` (id do input) e era ignorado; o nome certo é `filtroQtdFornecedor`. Medido em produção (leitura, "papel sulfite a4" em GO): termo exato, objeto, âmbito e nº de fornecedores funcionam; porte filtra para ME, EPP e Grupo II e não para Grupos I, III e IV; `filtros_aplicados` não registra termo exato, objeto e âmbito e lista todos os portes. `memorial.py` v1.1 calcula o unitário pela fórmula do item (média, mediana, menor preço, média saneada ± 1 DP) e remete ao relatório nas demais, com total parcial. `aplicar.py` v1.1 faz `conectar()` (orquestrador pode logar); gravação não reexecutada (fluxo inalterado desde a validação de 25/10). Description ampliada e fronteira com SISLOG/SEI escrita.
- 2026-10-26 — v1.1/v1.2: média aritmética (`MEDIA_PRECOS`) como método padrão; IP estrangeiro no relatório irrelevante; memorial de decisões obrigatório (regra 8, Anexo D, `memorial.py`); objeto semelhante basta (regra 9); serviços continuados com base temporal conferida e `convertidos`; saneamento padrão do orquestrador (50%–150% da mediana; duplicidades); `materiais_servicos` sem efeito; `MEDIANA_MELHOR_LANCE` = mediana das propostas finais; SendMessage retoma subagente; seção 8 no padrão das skills SEI e SISLOG. Execução real: 7 perfis de TI, 4 subagentes, cotação 13431602; cotações de teste 13431592/3/5 excluídas.
- 2026-10-25 — Criação (v1.0), inteira em produção pela nuvem: sessão única por credencial (logoff libera na hora; cookies antigos reocupam); pesquisa com todos os filtros do formulário, paginação, ordenação, abas Inc. I/II, facetas e refinos; detalhes e propostas; Minhas Cotações; cotação, itens, vínculo (toggle), finalizar, exclusão; relatórios resumido/completo (PDF) e Excel; relatório recalcula pela fórmula da configuração; cotação 100% precificada finaliza sozinha; swarm (3 subagentes, 6 itens, ~1 min) com `aplicar.py`.