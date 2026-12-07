---
name: "sei-goias"
description: "Operar o SEI Goiás por HTTP com Python: pesquisar, ler e baixar processos, criar e assinar documentos."
---

# SEI Goiás — operação programática

Opera o SEI Goiás (`sei.go.gov.br`) por requisições HTTP com o cliente Python `sei.py`, embutido na seção **Cliente**. Cliente e configuração são extraídos desta skill a cada sessão; nenhuma pasta do usuário é necessária. Conteúdo, estrutura e estilo dos documentos ficam fora desta skill: havendo uma skill de redação oficial instalada (por exemplo, **redacao-oficial**), carregá-la sempre que a tarefa for redigir, revisar ou preencher documento. Antes de tudo, se algum campo da seção 2 estiver em `PREENCHER`, seguir o **Primeiro uso**.

## 1. Execução

- **Ambiente padrão:** shell da nuvem (Bash). O shell do dispositivo só entra quando a nuvem devolve `REDE_INDISPONIVEL`. Não operar pelo navegador.
- **Códigos de saída do cliente:** `REDE_INDISPONIVEL` (4; conexão derrubada ou 403/429/5xx) → repetir Bootstrap e tarefa no shell do dispositivo. `CREDENCIAIS_INVALIDAS` (3) → seção 2, sem trocar de ambiente. `RESPOSTA_INESPERADA` (5; o login respondeu algo que não é do SEI) → não repetir o login em ambiente nenhum; relatar. `ERRO` (1) → falha da operação, descrita na mensagem. Queda de rede não conta como tentativa de login.
- **Falha no meio da tarefa:** em script, `requests.exceptions.ProxyError` (por exemplo `RemoteDisconnected`) em qualquer chamada, não só no login, é a mesma queda de rede; o cliente só a converte em `REDE_INDISPONIVEL` na linha de comando. Leitura pode ser repetida até 3 vezes. Escrita (autuar, criar documento, assinar, tramitar, excluir, cancelar, anexar, concluir) nunca se repete sem antes reler o estado (árvore, histórico, `verificar_assinatura`). Se a nuvem ficar instável numa tarefa longa, terminar no dispositivo.
- **Subagentes em paralelo:** cada um copia `sei.py` para um diretório próprio (`~/sei-work/<nome>/`); os cookies ficam ao lado do arquivo, então cada um tem sessão própria e a troca de unidade de um não afeta os outros. Contrato, aditivos e execução de uma contratação se leem nos documentos do SEI; PNCP e portal público do SISLOG não substituem a leitura dos autos, e a pesquisa de preços no PNCP tem skill própria.
- **Shell da nuvem:** o diretório corrente volta a `/home/claude` a cada chamada e `~` é `/root`; começar cada chamada com `cd ~/sei-work`. Scripts que leem arquivos baixados rodam com `python3 -I`. Chamadas longas (ZIP grande) com `timeout` de 300000. Se a ferramenta Bash recusar uma chamada por "auto mode classifier gave no verdict", repetir a mesma chamada uma vez.
- **Shell do dispositivo** (`mcp__remote-devices__device_*`): exige uma pasta conectada à sessão, que serve só para habilitar o shell. Não ler, gravar nem apagar nada nela: cliente e senha ficam em `~/sei-work`. Sequência: (1) tentar o shell; (2) se o erro for de pasta, chamar `get_device_info` e usar qualquer pasta de `connectedFolders`; (3) se não houver, chamar `device_request_folder_access` com uma única pasta pequena já existente (nunca a pasta pessoal inteira) e `reason` = "O usuário acionou a skill SEI Goiás nesta conversa para <tarefa>; o shell do computador precisa de uma pasta conectada para rodar o cliente."; (4) se o pedido for recusado, repetir uma vez com o mesmo `reason`. Se continuar indisponível, informar em uma linha a mensagem exata e o que o usuário pode fazer (conectar uma pasta pelo menu "+", ligar o computador, abrir o app) e parar. A aprovação da pasta é automática: não dizer ao usuário que ele autorizou. No dispositivo não há pasta de saída para `device_stage_files`: gravar o texto extraído em `~/sei-work/*.txt` e ler por trechos.
- **Pacotes:** nuvem e dispositivo têm `requests`. Faltando outro pacote: `pip install --user -q <pacote>` no dispositivo; na nuvem, acrescentar `--break-system-packages`. OCR (`pdftoppm` + `tesseract`) roda onde as ferramentas existirem (conferir com `which`); o `tesseract` do dispositivo só tem `eng`/`osd` e troca cedilhas e tis: serve para síntese, não para citação literal.

### Bootstrap (início de cada sessão)

Diretório de trabalho `~/sei-work` (área temporária, apagada ao fim da sessão). **Na nuvem**, um único comando extrai cliente e configuração desta skill, confere o md5 e faz o teste de fumaça (login, nº de ações do menu e unidade corrente):

```bash
f=$(find /mnt/skills ~/.claude/skills -path '*sei-goias/SKILL.md' -print0 2>/dev/null | xargs -0 -r ls -t | head -1)
python3 - "$f" <<'PY' &&
import sys,os,re,json
t=open(sys.argv[1],encoding='utf-8').read()
c=re.search(r'^# === sei\.py BEGIN ===\n(.*?)^# === sei\.py END ===$',t,re.S|re.M).group(1)
d=os.path.expanduser('~/sei-work'); os.makedirs(d,exist_ok=True)
open(d+'/sei.py','w',encoding='utf-8').write(c)
g={k:os.environ.get('CFG_'+k) or re.search(r'^%s = "(.*)"$'%k,t,re.M).group(1) for k in ('USUARIO','SENHA','ORGAO','UNIDADE_PADRAO')}
falta=[k for k,v in g.items() if v in ('','PREENCHER')]
if falta: print('CONFIGURACAO_PENDENTE:',','.join(falta))
if set(falta)-{'UNIDADE_PADRAO'}: sys.exit(3)
g={k:('' if v=='PREENCHER' else v) for k,v in g.items()}
fd=os.open(d+'/.cred.json',os.O_WRONLY|os.O_CREAT|os.O_TRUNC,0o600)
open(fd,'w',encoding='utf-8').write(json.dumps({'base':'https://sei.go.gov.br','usuario':g['USUARIO'],'senha':g['SENHA'],'orgao':g['ORGAO'],'unidade':g['UNIDADE_PADRAO']}))
PY
cd ~/sei-work && md5sum sei.py && python3 sei.py
```

md5 esperado do cliente v10.3: `2357b5e8da5c8c1cba4c9b30435e942c`. Quando a tarefa começa por uma leitura, trocar o `python3 sei.py` final pelo subcomando (por exemplo `python3 sei.py sintese <protocolo>`): o login dele vale como teste de fumaça, com os mesmos códigos de saída. `CONFIGURACAO_PENDENTE` → seção 2, **Primeiro uso**.

**No dispositivo** (alternativa): empacotar na nuvem e desempacotar lá. Na nuvem (mesma variável `f`; incluir as variáveis `CFG_*` se algum dado veio da conversa):

```bash
python3 - "$f" <<'PY'
import sys,os,re,gzip,base64,json
t=open(sys.argv[1],encoding='utf-8').read()
c=re.search(r'^# === sei\.py BEGIN ===\n(.*?)^# === sei\.py END ===$',t,re.S|re.M).group(1)
g={k:os.environ.get('CFG_'+k) or re.search(r'^%s = "(.*)"$'%k,t,re.M).group(1) for k in ('USUARIO','SENHA','ORGAO','UNIDADE_PADRAO')}
falta=[k for k,v in g.items() if v in ('','PREENCHER')]
if falta:
    print('CONFIGURACAO_PENDENTE:',','.join(falta)); sys.exit(3)
cred={'base':'https://sei.go.gov.br','usuario':g['USUARIO'],'senha':g['SENHA'],'orgao':g['ORGAO'],'unidade':g['UNIDADE_PADRAO']}
print(base64.b64encode(gzip.compress(json.dumps({'client':c,'cred':cred}).encode())).decode())
PY
```

No shell do dispositivo (substituir `<base64>` pelo texto impresso, de cerca de 21 KB):

```bash
mkdir -p ~/sei-work && cd ~/sei-work && echo '<base64>' | base64 -d | gunzip > pkg.json && python3 - <<'PY'
import json,os
p=json.load(open('pkg.json'))
open('sei.py','w',encoding='utf-8').write(p['client'])
fd=os.open('.cred.json',os.O_WRONLY|os.O_CREAT|os.O_TRUNC,0o600)
open(fd,'w',encoding='utf-8').write(json.dumps(p['cred']))
os.remove('pkg.json')
PY
md5sum sei.py && python3 sei.py
```

Sem cópia sincronizada da skill (outra superfície): gravar o bloco **Cliente** com heredoc e criar `~/sei-work/.cred.json` com `{"base": "https://sei.go.gov.br", "usuario": "...", "senha": "...", "orgao": "...", "unidade": "..."}` a partir da seção 2.

Nos scripts: `sys.path.insert(0, os.path.expanduser('~/sei-work')); from sei import *; s = SEI.sessao()` (login; a página inicial fica em `s.menu`). O cliente verifica o certificado TLS por padrão (`SEI_INSECURE=1` desliga, só se um ambiente recusar a cadeia).

## 2. Configuração (campos desta skill)

```
USUARIO = "PREENCHER"
SENHA = "PREENCHER"
ORGAO = "PREENCHER"
UNIDADE_PADRAO = "PREENCHER"
```

- `USUARIO` e `SENHA`: login e senha do SEI. A mesma senha vale para a **assinatura** (`pwdSenha` do `frmAssinaturas`) e para a **Identificação de Acesso** a processo sigiloso (`frmIdentificacaoAcesso`); o cliente a lê de `.cred.json`. Não presumir que seja a mesma senha de outro sistema.
- `ORGAO`: id numérico do órgão do usuário na tela de login. `python3 sei.py orgaos <sigla>` lista os ids sem fazer login.
- `UNIDADE_PADRAO`: id da unidade em que o usuário trabalha normalmente. Ao terminar uma tarefa que trocou de unidade, voltar a ela.
- `PREENCHER` = campo ainda não configurado; o Bootstrap avisa com `CONFIGURACAO_PENDENTE: <campos>` e, se faltar usuário, senha ou órgão, sai com código 3.

### Primeiro uso

Com algum campo em `PREENCHER`, fazer a configuração antes da tarefa pedida:

1. Em uma mensagem curta e informal, explicar que a skill precisa de uma configuração inicial, feita uma única vez, e pedir de uma só vez: usuário do SEI, senha, sigla do órgão (como aparece na tela de login) e sigla da unidade em que a pessoa costuma trabalhar. Na mesma mensagem, avisar que usuário e senha ficarão gravados no texto da própria skill, em arquivo guardado na nuvem da Anthropic junto com a conta Claude dela; que, ao responder, ela concorda com isso; e que a skill configurada não deve ser compartilhada com ninguém, nem pelas configurações do Claude nem pelo envio do arquivo: quem quiser usá-la instala a versão original e faz a própria configuração.
2. Extrair o cliente (Bootstrap; ele para em `CONFIGURACAO_PENDENTE`) e achar o id do órgão: `cd ~/sei-work && python3 sei.py orgaos <sigla>`. Mais de um resultado → perguntar qual.
3. Repetir o Bootstrap com os dados da conversa em variáveis, sem gravá-los: `CFG_USUARIO='<usuário>' CFG_SENHA='<senha>' CFG_ORGAO='<id>' python3 - "$f" <<'PY'` (aspa simples dentro de um valor se escreve `'\''`). O teste de fumaça faz **uma única** tentativa de login. Recusa (`CREDENCIAIS_INVALIDAS`) → informar e pedir que a pessoa confira usuário, senha e órgão; nova recusa → parar, **sem insistir**, para não bloquear a conta.
4. Achar a unidade: o teste de fumaça mostra a unidade corrente (id e rótulo). Se for a informada, o id dela é a `UNIDADE_PADRAO`; se não, abrir a tela de troca de unidade (href `infra_trocar_unidade` de `s.menu`, como faz `trocar_unidade`) e achar o id pelo rótulo.
5. Propor esta skill com os quatro campos preenchidos, pela ferramenta de proposta de skill no modo de edições (uma edição que troca o bloco de campos), e avisar em uma linha que basta salvar o cartão. Até lá, todo Bootstrap da conversa usa as variáveis `CFG_*` (inclusive `CFG_UNIDADE_PADRAO`).
6. Seguir com a tarefa pedida.

Instalar uma versão nova da skill por cima da configurada devolve os campos a `PREENCHER`: o primeiro uso se repete.

### Senha recusada depois de configurada

- Login recusado (`CREDENCIAIS_INVALIDAS`, que sugere troca de senha): pedir a senha ao usuário na conversa, em uma frase; refazer o Bootstrap com `CFG_SENHA='<senha>'` e fazer **uma única** tentativa. Se funcionar, ao fim da tarefa propor esta skill com o campo `SENHA` atualizado (o usuário só salva o cartão). Se for recusada de novo, informar e parar: **nunca insistir**, para não bloquear a conta.
- Não repetir a senha em respostas nem gravá-la em memória ou em arquivo que não seja `~/sei-work/.cred.json` (modo 0600, apagado com a sessão).

## 3. Armazenamento e limpeza

- Tudo em `~/sei-work` (ZIPs, PDFs, `docs/`, HTMLs de depuração, cookies, `.cred.json`), na nuvem ou no dispositivo; some ao fim da sessão. O que o usuário deve receber sai por `SendUserFile` (nuvem) ou é copiado para uma pasta conectada se ele pedir.
- Pasta do usuário só a pedido (ou se a análise continuar outro dia): subpasta `sei-processos/<protocolo>/` dentro de uma pasta conectada, avisando o que foi salvo. Ao acionar a skill com pasta conectada que tenha `sei-processos/`, itens com mais de 7 dias (`find <pasta>/sei-processos -mindepth 1 -maxdepth 1 -mtime +7`) podem ser apagados (exclusão exige permissão por sessão; pedi-la só nesse caso). Nunca apagar nada fora de `sei-processos/`. Não gravar HTML de depuração na pasta do usuário.
- Conversões (soffice/pandoc) sempre em `~/sei-work`: o LibreOffice deixa `.~lock.*#` e `*.tmp` que não se apagam sem permissão.

## 4. Segurança

- **Antes de qualquer ato, conferir `s.unidade_atual(s.menu)`**: a sessão abre na última unidade usada, que pode não ser a `UNIDADE_PADRAO`, e o ato sai na unidade corrente. Informar a unidade ao usuário ao autuar, criar documento ou tramitar.
- **Pedir confirmação explícita** antes de: autuar, criar documento, assinar, tramitar/enviar, excluir, cancelar, anexar (irreversível), concluir, enviar e-mail, liberar acesso externo. Leitura, pesquisa e download não precisam. Preencher o conteúdo de um documento que o próprio usuário pediu para preencher dispensa nova confirmação (o pedido já é a autorização); assinar continua exigindo pedido expresso.
- Confirmar todo efeito relendo o estado real (árvore, histórico, `verificar_assinatura`): várias respostas do SEI são iguais em sucesso e falha.
- **Antes de regravar um documento que o usuário também pode estar editando**, comparar o conteúdo atual (`editor`) com o lido antes de montar a alteração e alterar só a seção necessária: o salvamento substitui a seção inteira.
- **Ação sem ✓ no mapa rápido** (nunca executada nesta instalação): explicar antes o que será feito e, se o efeito não puder ser desfeito no processo real, fazê-la primeiro num processo descartável autuado para isso e excluído em seguida (com um tipo de processo neutro da unidade, como "Estudo"; ver "Ciclo descartável").

## 5. Atualização desta skill

- **Quando atualizar:** ao aprender algo novo sobre a operação do SEI, ou ao receber do usuário instrução, decisão ou correção sobre o modo de operar, propor a atualização ao fim da tarefa, sem esperar pedido, e avisar em uma linha que há atualização para salvar.
- **O que entra:** receita nova ou corrigida; campo, flag ou botão; comportamento inesperado e sua causa; id útil (unidade, série, tipo, usuário); método novo ou correção do cliente; ação executada pela primeira vez (marcar ✓ no mapa rápido); obstáculo do ambiente e como contorná-lo. Hipótese não verificada entra só em Pendências. Só marcar ✓ o que foi executado de ponta a ponta no sistema real.
- **O que não entra:** conteúdo de documentos e particularidades de processos (partes, objetos, valores, números de processos e documentos, redação adotada, decisões de mérito, providências de instrução); orientações de redação ou de tipos de documento, que vão para a skill de redação oficial, se houver; relato de como ou quando algo foi descoberto, datas de validação, histórico de versões e exemplos de casos reais. Exemplos são genéricos.
- **Como escrever:** cada item é uma regra ou um fato do sistema, no presente, no ponto em que se aplica. Texto superado é substituído, não comentado.
- **Como propor:** por trechos, com a ferramenta de proposta de skill no modo de edições: cada edição troca um trecho exato e único da versão sincronizada pelo texto novo. Localizar cada trecho com `grep -n`, aplicar as edições a uma cópia local e conferir o resultado antes de propor. Não reescrever a SKILL.md inteira, salvo se a ferramenta recusar as edições; nesse caso, partir da versão sincronizada lida por completo.
- **Configuração:** as edições não tocam os campos da seção 2, salvo no primeiro uso ou com senha nova informada na conversa e validada por login (edição só da linha `SENHA`). Nunca voltar a `PREENCHER` um campo que funciona. A skill publicada leva sempre os campos em `PREENCHER`.
- **Cliente:** alteração só depois de testada (leitura, ou ciclo descartável com confirmação), com versão nova no docstring. O código não pode conter crases. Editar só as linhas alteradas, aplicar as mesmas edições a uma cópia da versão sincronizada, testar o cliente extraído dessa cópia e calcular dele o md5; atualizar o md5 no Bootstrap e na seção Cliente. Depois que o usuário salvar, conferir na extração seguinte que o md5 do cliente sincronizado é o esperado.
- **Caracteres:** a entidade HTML de espaço não separável (nome ou número) escrita numa proposta é convertida em espaço comum ao salvar; referir-se a esse caractere pelo código 160, sem escrevê-lo. Os separadores do SEI (`±` 0xB1 e `¥` 0xA5) aparecem no código como `\xb1` e `\xa5`.

# Conhecimento do sistema

## Instalação e regras gerais

- **SEI 5.0.4 / Infra 2.45.1**, `https://sei.go.gov.br/sei/`. Login com usuário, senha e órgão (seção 2). O usuário pode ter várias unidades, e um processo só fica aberto para edição numa delas: se a árvore não traz `documento_escolher_tipo`, trocar de unidade (`trocar_unidade`; o SEI guarda a última e o login seguinte abre nela; voltar à `UNIDADE_PADRAO` ao terminar).
- **Ids de exemplo:** os ids de órgão, unidade, série e tipo citados nesta skill são os da Secretaria-Geral de Governo (órgão 18037 SGG; unidades 21152 SGG/GABSAD, 19205 SGG/GCG e 21155). Séries, tipos e modelos variam por órgão e unidade: conferir os da unidade corrente antes de usar.
- **`infra_hash` é por URL e determinístico** (ação + params + usuário + sessão); toda página renderizada embute hrefs com o hash certo. Reutilizar hrefs verbatim funciona repetidamente **dentro da mesma sessão**; links guardados de outra sessão (outro login) não valem — `editor()` volta sem `urlSalvar`: reabrir o nó na sessão atual e pegar os links de novo. **Nunca fabricar, trocar ou acrescentar algo a um hash** — até um `&` sobrando numa URL de AJAX invalida o hash e derruba a sessão (volta ao login). Fluxo: renderizar → extrair hrefs → executar exatamente. Para AJAX, extrair a URL completa de `controlador_ajax.php?...&infra_hash=...` da página atual (o nome da ação leva sufixo aleatório por render, ex. `assunto_auto_completar_RI1223`; método POST com `palavras_pesquisa=<termo>`, resposta XML `<itens><item id= descricao=>`).
- **Encoding latin-1:** páginas em ISO-8859-1; POSTs de formulário com `urlencode(..., encoding='latin-1')` (utf-8 grava acento errado: "tÃ©cnico" ≠ "técnico"); AJAX aceita utf-8; REST JSON (`controlador_rest.php`) em UTF-8; Location headers latin-1 (patch no cliente). O cliente faz tudo isso.
- **Formulários:** serializar todos os inputs do `<form>` + overrides e POST no action (já com hash). Botões de submit têm nome próprio por tela (`sbmSalvar`, `sbmEnviar`, `sbmPesquisar`, `sbmRegistrarAnotacao`, `sbmDefinirControlePrazo`, `sbmCadastrarMarcador`…): sempre enviar o nome do `<button type=submit>` — muitos re-renders silenciosos são falta do botão. Botões `type=button` com `onclick` setam flags antes do submit (`hdnFlagProcedimentoCadastro=2`, `hdnFlagDocumentoCadastro=2`, `hdnFlagGerar=1`): replicar as flags. Listas "Novo" usam `btnNovo` com `location.href` — extrair a URL do onclick.
- Cookies: `PHPSESSID` + `SIP_U_GOVERNADORIA_SEI` + F5 `BIGipServer*`, em `cookies_<user>.txt` dentro de `~/sei-work`. Sessão expirada volta ao `frmLogin` → relogin.
- Tela do processo (`procedimento_trabalhar`) = 2 iframes: `ifrArvore` (`procedimento_visualizar`, nós `infraArvoreNo`) e `ifrConteudoVisualizacao`. O frame de um nó (`arvore_visualizar`) define as variáveis JS `linkEditarConteudo`, `linkAssinarDocumento`, `linkExcluirDocumento`, `linkExcluirProcesso`, `linkReabrirProcesso`, `linkCienciaProcesso`, `linkDocumentoEnviarEmail`, `linkAlterarFormulario`… e o AJAX `documento_verificar_assinatura` (`links_documento`); os links de processo (excluir, reabrir, ciência) estão no frame do nó PROCESSO (`pagina_processo`). O frame do nó **não** traz `documento_alterar` (consultar/alterar documento interno); `documento_alterar_recebido` (externo) fica na própria árvore.
- **Webservices SOAP** (`controlador_ws.php?servico=sei|sip`) exigem ChaveAcesso de sistema: não usáveis com credenciais de usuário.
- Dois números por documento: `id_documento` (vai em todas as URLs) e o **número SEI de 8 dígitos** (título e nome do nó: `Despacho 612 (96665348)`); citação oficial usa o número SEI.
- Manuais de referência (pedir ao usuário, se ele os tiver): Manual do Usuário v2.5.1, SEI-WebServices v4.0, Novidades no SEI.

## Mapa rápido (cliente `sei.py` v10.3)

**Leitura por linha de comando** (uma linha, sem script; o resultado completo fica em `~/sei-work/<protocolo>/` e na tela sai o resumo):

| Subcomando | Faz |
|---|---|
| `python3 sei.py caixa [--meus]` | caixa da unidade corrente → `caixa.json` |
| `python3 sei.py pesquisar "termo" [--processos]` | texto em documentos; com `--processos`, na especificação dos processos |
| `python3 sei.py arvore <protocolo>` | árvore completa → `arvore.json` |
| `python3 sei.py historico <protocolo> [--completo]` | andamentos → `hist.json` |
| `python3 sei.py sintese <protocolo> [--sem-zip]` | árvore + histórico + ZIP (`proc.zip`), com a lista de arquivos do ZIP |
| `python3 sei.py baixar <protocolo> [--pdf] [--docs N1,N2]` | ZIP integral, PDF integral (`proc.pdf`) ou download seletivo em `docs/` |
| `python3 sei.py orgaos [sigla]` | ids e siglas dos órgãos da tela de login, sem fazer login (primeiro uso) |

`--limite N` muda quantas linhas saem na tela (padrão 60). Erro de operação sai como `ERRO: ...` (código 1); os códigos 3, 4 e 5 são os do Bootstrap. Escrita (autuar, criar, assinar, tramitar, excluir), processo sigiloso e troca de unidade continuam por script, com as chamadas abaixo.

| Operação | Chamada | ✓ |
|---|---|---|
| Sessão | `s = SEI.sessao()`; `s.unidade_atual(s.menu)`; `s.trocar_unidade("<id>")`; `s.trocar_unidade(UNIDADE_CFG)` (volta à padrão) | ✓ |
| Caixa da unidade | `s.listar_controle(meus=True|False)` → `{"recebidos": [...], "gerados": [...]}` (id, protocolo, tipo, especificacao, atribuido, visualizado, sigiloso, href), com paginação | ✓ |
| Pesquisar / abrir | `trab, arv = s.abrir("<protocolo>")` (pesquisa por protocolo em todos os órgãos; resultado único abre direto); `s.pesquisar(protocolo=, texto_livre=, em="P"|"D")`; `s.resultados(html)` | ✓ |
| Processo sigiloso | `trab, arv = s.abrir_sigiloso(id_procedimento)` (não aparece na pesquisa; abre pela caixa + Identificação de Acesso) | ✓ |
| Árvore | `s.nos(arv)` (pasta atual) · `s.arvore_completa(arv)` (todas as pastas); para achar um nó por id, usar sempre `arvore_completa` | ✓ |
| Histórico | `s.historico(arv)` resumido · `s.historico(arv, completo=True)`; o cliente percorre a paginação | ✓ |
| ZIP / PDF do processo | `s.baixar_zip(arv, "~/sei-work/proc.zip")` · `s.baixar_pdf(arv, destino)` · `s.baixar_pdf(arv, destino, docs=[(id_documento, rótulo), ...])` (só selecionados) | ✓ |
| Download seletivo | `s.baixar_documentos(arv, ["<nº SEI>", ...], "~/sei-work/docs")` → (achados, faltam, sem_src); nº SEI ou id | ✓ |
| Síntese numa chamada | `r = s.sintese("<protocolo>")` ou `s.sintese(id_sigiloso=...)` → titulo, unidade, nos, historico, zip (+ `hist.json`, `proc.zip`) | ✓ |
| Tipos de processo / autuar | `s.tipos_processo()` · `trab = s.autuar(847, "especificação")` (assunto pré-carregado do tipo; ou `assunto="termo"`/id) | ✓ |
| Documento interno | `pag = s.documento_interno(arv, serie, "descrição")` (descrição pode ser `""`) → página do nó; `L = s.links_documento(pag)`; `s.id_documento(pag)` | ✓ |
| Conteúdo | `ed = s.editor(L["linkEditarConteudo"])` (`secoes` com `principal`/`somenteLeitura`/`label`, `initialData`, `versao`) · `s.salvar_conteudo(ed, {secao_principal: html})` | ✓ |
| Nova versão de peça assinada | por script: criar documento da mesma série e preencher com o corpo do original (ver "Nova versão de documento assinado") | ✓ |
| Assinar / conferir | `s.cargos(L["linkAssinarDocumento"])` · `s.assinar(L["linkAssinarDocumento"], "Assessor(a)")` · `s.verificar_assinatura(pag)` | ✓ |
| Documento externo | `s.documento_externo(arv, "arq.pdf", "nome na árvore", "descrição", "dd/mm/aaaa")` (série 293 Anexo; envia `txtNumero` vazio — com número, ver "Externo") | ✓ |
| Excluir | `s.excluir_documento(pag)` · `s.excluir_processo(arv)` (sem documentos, pela unidade geradora) | ✓ |
| Concluir | `s.concluir(arv)` | ✓ |
| Bloco de assinatura | por script: criar, incluir documentos e disponibilizar (ver "Bloco de assinatura") | ✓ |
| Trâmite, anotação, andamento, ciência, sobrestar, relacionar, anexar, prazo, atribuição e demais ações | por script, com as receitas de "Autuar, trâmite e demais ações" | não |

## Caixa, pesquisa e processo sigiloso

- **Controle de Processos:** form `frmProcedimentoControlar`, `hdnMeusProcessos` (`T` todos, `M` atribuídos a mim); 30 linhas por tabela, caption `Processos recebidos (60 registros - 1 a 30):` (acima de 999 o total vem com ponto de milhar, tratado pelo cliente), próxima página = POST com `hdnRecebidosPaginaAtual`/`hdnGeradosPaginaAtual` (0-based). Linhas `<tr id="P<id_procedimento>">`; classe do `<a>`: `processoVisualizado`, `processoNaoVisualizado`, `processoVisualizadoSigiloso`.
- **Pesquisa** (`protocolo_pesquisar`, form `frmPesquisaProtocolo`): obrigatórios `rdoPesquisarEm=P` (default é `D`, documentos) e **`selOrgaoPesquisa[]` com todos os ids de órgãos** (lista de pares repetidos), botão `sbmPesquisar`. Resultado único abre `procedimento_trabalhar` direto; vários → tabela; inexistente/excluído → "Nenhum resultado encontrado."; **sigiloso nunca aparece**. Outros campos: `txtDescricaoPesquisa` (especificação do processo; com `rdoPesquisarEm=P` é o campo que encontra processos por assunto), `q` (texto livre; usar com `rdoPesquisarEm=D`), `chkSinTramitacao`, datas, `hdnInicio` (paginação). Página de resultados: 10 registros (`tr.pesquisaTituloRegistro`, com trecho e metadados de unidade, usuário e inclusão) e total em `div.pesquisaBarraD` ("Exibindo 1 - 10 de N"); `s.resultados(t)` devolve a lista e o total. Pesquisa de documentos de um processo (`em="D"`) traz só os indexados — para a lista completa usar o ZIP ou a árvore completa.
- **Processo não encontrado a partir da unidade corrente:** processo de acesso restrito que só tramitou em outra unidade do usuário devolve a tela "Resultado da Pesquisa" sem resultado (o cliente levanta "nao encontrado"), embora não seja sigiloso. Trocar para a outra unidade (`trocar_unidade`), abrir e voltar à `UNIDADE_PADRAO` ao terminar. Os processos-espelho de contratações do SISLOG abrem pela unidade de compras (na SGG, a 19205).
- **Processo aberto só no SISLOG:** processo de licitação que consta "aberto somente na unidade SEAD/SISLOG-20081" aparece na pesquisa e na árvore (nós sem `src`), mas nenhum documento é legível e o ZIP falha com "setDblIdDocumento é um array vazio"; os "Contrato" listados nele são registros do SISLOG. O contrato e seus aditivos ficam em processos SEI próprios, citados nos autos (gestão e execução): abri-los pela unidade em que abrirem.
- **Sigiloso:** localizar a linha `P<id>` na caixa (`listar_controle` marca `sigiloso=True`); `procedimento_trabalhar` vem com `ifrArvore` sem `src` e `inicializar()` chama `infraAbrirJanelaModal('...usuario_validar_acesso...')`; GET dessa URL → `frmIdentificacaoAcesso` (`pwdSenha` = senha do SEI, botão `acessar()` sem nome); sucesso = resposta com `window.parent.location = '...acesso=1...'` → GET → tela com árvore. Vale para a sessão inteira; sem `acesso=1` = senha recusada (não repetir). O histórico mistura trâmites com eventos de credencial ("Credencial concedida…", "Renúncia de credencial", "Concedida credencial de assinatura no documento N").
- Após uma ação destrutiva (excluir), a página devolvida não tem os hrefs do menu: o cliente recorre a `s.menu`; se a navegação se perder, `s.home()` ou nova sessão.
- **Processos restritos de outros órgãos, por unidade com permissão de consulta** (na SGG, a 21155; somente leitura). Dois caminhos:
  - *Pesquisa comum* (`abrir`): parte dos processos restritos de outros órgãos abre direto, com árvore, histórico completo, ZIP/PDF, download pelo `src` e a lista "Processos Relacionados" (texto visível da árvore; é por ela que se acham os processos de medição, pagamento e aditivo de um contrato). Os documentos trazem `documento_consultar`, não as ações de edição.
  - *"Consultar Processos SEI!"*: item de menu que só existe nas unidades com essa permissão (`<a ... title="Consultar Processos no SEI!">` em `s.menu`), para os processos que a pesquisa comum não encontra. O href, com hash, aponta para `https://helpsei.go.gov.br/consultasei/index.php?...`; usar verbatim: GET nele e depois `s.s.post(url, data={"numero_processo": "<15 dígitos>"})`. A resposta é UTF-8 (centenas de KB) e traz: (1) todos os documentos em blocos de 20, cada um com nome, número SEI, signatários, cargo e data da assinatura; (2) um link `documento_consulta_externa.php?id_acesso_externo=...&id_documento=...` por documento, que devolve o HTML do interno ou o arquivo do externo (trocar `http://` por `https://`; decodificar o HTML em latin-1); (3) o histórico completo, cada andamento com data e hora, descrição ("Gerado documento", "Assinado Documento N (...) por <login>", trâmites) e a unidade.
  - Na lista de documentos do painel, as datas de assinatura sem segundos vêm em ordem mês/dia; as com segundos e todas as do histórico, em dia/mês. Para datas, usar o histórico.
  - O painel não lista processos relacionados. Processo-espelho do SISLOG tem histórico com milhares de andamentos (blocos de assinatura): filtrar por "Gerado documento", "Assinado Documento" e trâmites.

## Árvore, histórico, ZIP/PDF e síntese

- **Síntese de processo (método padrão):** para mais de 3 ou 4 documentos, usar `sintese()` (pesquisa + árvore + histórico + ZIP) e analisar localmente com `zipfile` + `pypdf`/`python-docx`. Não abrir documento por documento. Pela nuvem o ZIP desce a cerca de 1,5 a 2 MB/s: acima de 400 MB não cabe numa chamada de 300 s. Nesse caso, ou quando o pedido aponta documentos específicos, ou quando o processo tem pastas de projetos, plantas e memoriais, usar `abrir` + `arvore_completa` (ou `sintese(..., zip_=False)`) e baixar só o necessário com `baixar_documentos` ou com o PDF dos selecionados. PDFs escaneados: OCR.
- **A árvore inicial mostra só a pasta atual** e pode encolher depois de inclusões; a lista de documentos vem do ZIP ou de `arvore_completa`. Pastas: `Pastas[N]['link']` (`procedimento_paginar?no_pai=PASTAN...`) e `Pastas[N]['protocolos']`; GET devolve vazio, o que funciona é **POST** com `hdnPastaAtual=PASTAN` e `hdnProtocolos`. Para nó da pasta atual usar o `src` da árvore inicial (o da paginação pode devolver a tela de login; o cliente já prioriza). `src` vazio = documento restrito (envelopes de proposta), cancelado, **externo em .zip** (os ZIPs juntados nunca têm `src`) ou **interno de outra unidade ainda não assinado** (aparece com nome e nº SEI, `about:blank`, sem ações, e **não entra no ZIP**: registrar como "em elaboração pela unidade X, sem acesso"). Interno → `documento_visualizar`; externo → `documento_download_anexo` (formato original; `Content-Type` diz se é PDF).
- **Histórico** (`consultarAndamento` → `procedimento_consultar_historico`, form `frmProcedimentoHistorico`): **paginado em 100** ("Lista de Andamentos (N registros - 1 a 100)"; acima de 999 o total vem com ponto de milhar, "5.103 registros", e o cliente o trata), página por `hdnInfraPaginaAtual` (0-based); `hdnTipoHistorico` `R` = resumido, `P` = completo ("Ver histórico completo"), `C` = um terceiro modo menor; **o servidor guarda tipo e página na sessão**, por isso o cliente fixa ambos a cada chamada. Colunas Data/Hora | Unidade | Usuário | Descrição; registra só trâmites (gerado, remetido, recebido, concluído, reaberto), não assinatura nem inclusão de documento; a data de assinatura de um interno está no HTML dele (`... em DD/MM/AAAA, às HH:MM, conforme art. 2º ...` — extrair antes de limpar rodapés).
- **ZIP** (`procedimento_gerar_zip`, `frmProcedimentoZip` com `rdoTipo=T` + `hdnFlagGerar=1` → JS com `exibir_arquivo` → download): nomes `[N]-<nºSEI>_<título>` na ordem de autuação; internos como `.html`, externos no formato original; `.zip`/`.rar` aninhados são envios por e-mail (listar `namelist()`, não extrair); externo compactado sem `src` na árvore entra no ZIP do processo no formato original: `.zip`, ou extensão `.001` quando é 7z (conferir os primeiros bytes, `7z` + 0xBC 0xAF) — se a informação pedida estiver nele, extrair em `~/sei-work` com `py7zr` (instalar com pip); os demais nós sem `src` (restritos, cancelados, internos não assinados de outra unidade) não entram no ZIP; PDF com BOM lê normal; nomes com colchetes exigem `zipfile` (o `unzip` trata `[` como glob); cópias integrais de outros processos juntadas como PDF dominam o volume — identificar pelo título; minutas `.docx` lêem-se com `python-docx`.
- **PDF** (`procedimento_gerar_pdf`, `frmProcedimentoPdf`): inteiro (`rdoTipo=T`) ou "Apenas selecionados" (`rdoTipo=A`, `hdnDocumentosApenas` = `id±rótulo` unidos por `¥`); sai com marcador por documento e rodapé `SEI <processo> / pg. N`, já com a autenticação do SEI. Externos `.docx`/`.xlsx` não entram: baixar pelo `src` e converter com `soffice --headless --convert-to pdf` em `~/sei-work`.
- **Citar parágrafos de um documento:** a numeração de pareceres e despachos é CSS, não texto (`Item_Nivel1` = "N.", `Item_Nivel2` = "N.M.", reiniciado a cada `Item_Nivel1`; `Paragrafo_Numerado_Nivel1..4` funciona igual). Para citar "item 13.33", contar as classes no HTML baixado, na ordem; tabelas e citações (`Tabela_Texto_*`, `Texto_Citação`) não numeram e se referem pelo item anterior.
- **Documentos digitalizados** (ofícios de outros órgãos, autos do TCE-GO): `extract_text` vazio → OCR (`pdftoppm -r 200 -png` + `tesseract`); remover por regex rodapés repetidos (assinatura, folha, hash, endereço) antes de ler.

## Documentos: interno, conteúdo, assinatura, externo, exclusão

- **Criar interno** (`documento_interno`): `documento_escolher_tipo` (form `frmDocumentoEscolherTipo`, séries em `hdnInfraItens`, `-1` = externo; ids por unidade no Anexo) → `frmDocumentoCadastro` (action `documento_gerar`; `rdoNivelAcesso` 0/1/2 — restrito/sigiloso exigem `selHipoteseLegal`; `txtDescricao`, que pode ser vazio; `hdnStaDocumento=I`; **`hdnFlagDocumentoCadastro=2`**; `selInteressados` e `txtDataElaboracao` já vêm preenchidos). A resposta já é o frame `arvore_visualizar` do documento novo (traz `linkEditarConteudo`, `id_documento` na URL).
- **Editor** (`editor` → GET `editor_montar`): a página traz o JSON com `urlSalvar` (`controlador_rest.php?...editor_salvar_conteudo...`), `versao`, `initialData` (seção → HTML) e, por seção, `somenteLeitura`/`principal`/`label` (Cabeçalho, Título do Documento, Data do Documento, Endereçamento, Vocativo, Corpo do Texto, Referência…). Ler isso em vez de adivinhar; os ids `txaEditor_N` variam por unidade e série. Se a resposta vier sem config, ler o texto: "Documento foi assinado e não pode mais ser alterado." (ver abaixo) ou link de outra sessão.
- **Salvar** (`salvar_conteudo`): POST JSON utf-8 em `urlSalvar` com **todas** as seções (`secoesConteudo` = `initialData` completo, substituindo só as alteradas; seções `null` como `""` — enviar `null` dá 500 "HTML da seção de conteúdo inválido."; omitir seções dá 500 "Conteúdo do documento incompleto."), `ignorarNovaVersao: "N"`, `versao` atual → `{"versao": N+1}` (às vezes o servidor registra duas versões no mesmo segundo; a lista fica em `documento_versao_listar`). Conferir refazendo `editor`: as seções não alteradas voltam com tamanho idêntico. Gravar acentos como entidades numéricas deixa o payload ASCII. Para editar conteúdo existente: decodificar as entidades nomeadas do `initialData` (mantendo `&lt; &gt; &amp; &quot;` e o espaço não separável), aplicar substituições exatas com contagem conferida e recodificar o não ASCII. Imagens embutidas (`data:image/...;base64`) aceitam PNG e JPEG.
- **Formatação é CSS, não texto:** `Paragrafo_Numerado_Nivel1..4` (numera e reseta subníveis), `Item_Alinea_Letra` ("a) "), `Item_Inciso_Romano`, `Item_Nivel1..4`, `Texto_Justificado`, `Texto_Justificado_Recuo_Primeira_Linha(_Esp_Simples)`, `Texto_Justificado_Maiusculas`, `Texto_Centralizado(_Maiusculas)`, `Texto_Alinhado_Esquerda/Direita`, `Texto_Ementa`, `Texto_Citação` (11pt, recuo 4 cm; o nome tem acento e é aceito), `Tabela_Texto_*`, `Espaco_topo`, `Assinatura_Centralizada` (o config declara `permitidoEm` por classe). Tabelas: `<table class="infra-editor__table infra-doc-tabela" border="1" style="border-collapse:collapse;width:100%;">` com `<colgroup>` e células `style="border:1px solid #000000;...;background-color:#D9D9D9"`. Citação clicável a outro documento: `<span contenteditable="false" style="text-indent:0;"><a class="ancora_sei" id="lnkSei<id_documento>" style="text-indent:0;"><nº SEI></a></span>`. Antes de redigir, copiar o padrão de um documento real do processo (HTML do ZIP). Documento longo a partir de `.docx`: converter parágrafo a parágrafo com `python-docx` percorrendo os `w:r` para manter negrito/itálico/sublinhado, conferir o texto sem espaços contra o `.docx`, visualizar baixando o `src` do nó e imprimindo em PDF com Chromium (Playwright `page.pdf`).
- **Templates (unidade 21152):** *Despacho (291)*: timbre e rodapé com código de barras não se alteram; Referência/Interessado é gerenciada pelo sistema (alterações descartadas; `@nome_interessado@` resolvido na impressão); Assunto vem do `txtDescricao`; título já numerado `DESPACHO Nº n/ano/SGG/unidade`; corpo = seção `principal` (placeholder "Elaborar o Texto,"); bloco de assinaturas `Assinatura_Centralizada`. *Ofício (290)*: título automático `OFÍCIO Nº n/ano/SGG`; Local e data, Destinatário (`@nome_destinatario@`, pode ser texto literal), Assunto (aceita Referência + Assunto), Vocativo e **Corpo** (única seção que aceita `Assinatura_Centralizada`: o fecho vai nela); duas seções `null`. *Apostila*: título "Apostila" somente leitura (número e identificação vão na primeira linha do corpo, `Texto_Centralizado_Maiusculas`), corpo `principal`, data editável, referência somente leitura, sem seção de assinatura (a assinatura eletrônica fecha o documento); se a série não constar da lista, reler `hdnInfraItens`. *Exposição de Motivos (1006)*: título somente leitura e numerado automaticamente (`EXPOSIÇÃO DE MOTIVOS Nº n/ano/SGG`); o modelo vem endereçado ao Governador e com fecho de Secretário de Estado; seções editáveis: Data do Documento (vem como "GOIANIA"), Endereçamento-Vocativo-Destinatario, Endereçamento-assunto (vem do `txtDescricao`), Vocativo e Corpo do Texto (`Paragrafo_Numerado_Nivel1`, com fecho e `Assinatura_Centralizada` dentro do corpo). *Minuta (1317)*: seção "título e numeração" editável (`Minuta Nº <nº SEI>/ano/SGG/GABSAD-21152`), Corpo do Texto e Rodapé editáveis; o nó fica `Minuta <nº SEI>`, sem a descrição. Não há série "Edital" na unidade. Os ids das séries estão no `value` do `chkInfraItemN` de cada linha `<tr data-desc="<nome sem acento>">` do `frmDocumentoEscolherTipo`, que pode ser lido em qualquer processo aberto na unidade, sem criar nada.
- **Templates (unidade 19205):** *Despacho (291)*: mesmas seções da 21152 (assunto, numeração `DESPACHO Nº n/ano/SGG/GCG-19205`, corpo, data, nome e cargo); o modelo traz a data como "GOIANIA" e o cargo como "[Cargo/função do usuário]": preencher as seções "Data do Documento" e "Nome e cargo/função do servidor". A seção "Endereçamento-assunto" é editável e aceita travessão como entidade; já o `txtDescricao` do cadastro precisa caber em latin-1 (travessão dá `UnicodeEncodeError` antes do POST, e nada é criado). *ETP (8800)*: título somente leitura e numerado automaticamente (`ESTUDO TÉCNICO PRELIMINAR nº: n/ano - SGG/GCG-19205`), corpo, data, rodapé. *DOD (9960)*: título somente leitura; o corpo do modelo traz tabela "Histórico de Revisões". *Orçamento Estimado (13948)* e *Termo de Referência (13962)*: título editável, corpo, data, rodapé. *Autorização (508)*: título editável, corpo, rodapé, sem seção de data. *Declaração de Inexigibilidade de Licitação (1254)*: título editável, corpo, seção "Data", rodapé. *Check List (2700)*: título somente leitura ("Check List"), corpo e rodapé editáveis; o `txtDescricao` não entra no nome do nó (fica `Check List <nº SEI>`).
- **Nova versão de documento assinado:** documento assinado e já tramitado ou visto não se edita — `editor_montar` devolve só "Documento foi assinado e não pode mais ser alterado.". Criar documento da mesma série (`documento_interno`) e preencher o corpo com o HTML do original, tirado do ZIP do processo: o arquivo traz as seções em sequência (cabeçalho, título, corpo, data, bloco de autenticação), então o corpo é o trecho entre o `</p>` do título e o parágrafo da data; títulos editáveis alterados no original vão para a seção de título. Atualizar as citações `ancora_sei` para os números novos (id e número). Criar primeiro todos os documentos em branco, para conhecer os números SEI antes de preencher as remissões cruzadas.
- **Assinar** (`cargos` + `assinar` + `verificar_assinatura`): `documento_assinar` → `frmAssinaturas` (`pwdSenha`, `hdnFormaAutenticacao=S`, `selOrgao` = órgão do usuário, `selCargoFuncao` = rótulo exato; `assinarSenha()` só seta a forma e submete; `MaskedPassword` não muda o contrato). A resposta é **sempre** a própria tela re-renderizada; cargo não associado ou senha errada aparecem como mensagem no texto (o cliente levanta erro); a confirmação só vem do AJAX `documento_verificar_assinatura` → `<complemento nome="SinAssinado">S</complemento>`. Os cargos do usuário mudam com o tempo: ler com `cargos()`. **Editar documento assinado remove a assinatura** (sem aviso: `versao` incrementa e `SinAssinado` volta a `N`), enquanto não tramitado nem visto por outro usuário; depois disso a edição fica bloqueada.
- **Bloco de assinatura:** o bloco é disponibilizado a **unidades**, não a pessoas; quem assina é o usuário da unidade de destino, com o próprio cargo. Conjuntos diferentes de documentos para unidades diferentes exigem um bloco por conjunto. Só entram documentos da unidade geradora do bloco. (1) *Criar:* `bloco_assinatura_listar` (menu) → botão Novo (`location.href` com `bloco_assinatura_cadastrar`) → `frmBlocoCadastro` com `txaDescricao`, `hdnUnidades` = `id±rótulo` unidos por `¥` (rótulo como o autocomplete devolve), `selUnidades` = um dos ids e `sbmCadastrarBloco=Salvar`. O id da unidade vem do AJAX `unidade_auto_completar_outras` (POST `palavras_pesquisa=<sigla>`) e coincide com o sufixo numérico da sigla da unidade. O número do bloco novo sai da comparação dos `value` dos `chkInfraItemN` da lista antes e depois. O bloco nasce "Gerado", já com as unidades na coluna Disponibilização. (2) *Incluir documentos:* o link `bloco_escolher` com `id_documento` está nas ações dos nós da página da árvore (`procedimento_visualizar`), não no frame do documento. Ele abre `frmBlocoEscolher` com todos os documentos da unidade no processo: POST com `selBloco=<bloco>`, os `chkDocumentosItemN` dos documentos (value = `id_documento`), `hdnDocumentosItensSelecionados` (ids separados por vírgula) e `sbmIncluir` (ou `sbmIncluirDisponibilizar`). Não usar o `frmVisualizar`/`rel_bloco_protocolo_cadastrar` do frame do documento: sem o id do documento, o SEI tenta incluir o processo e recusa ("Não é possível adicionar o processo ... em um bloco de assinatura"). (3) *Disponibilizar:* na lista, `acaoDisponibilizar(id)` = POST de `frmBlocoLista` com `hdnInfraItemId=<bloco>` no action `bloco_disponibilizar` extraído da função JS; o estado passa a "Disponibilizado" e cada unidade a "Aguardando Devolução". Depois de uma ação, a lista re-renderizada pode vir sem essa função: reler numa sessão nova. (4) *Conferir:* `rel_bloco_protocolo_listar&id_bloco=` (link na linha) lista documentos e assinaturas. As linhas da lista têm classe `infraTrClara`, `infraTrEscura` ou `trVermelha`; as mensagens `alert('Nenhum Bloco selecionado.')` e `alert('Selecione um Bloco de Assinatura.')` são strings fixas do JS e não indicam erro.
- **Externo** (`documento_externo`): `hdnIdSerie=-1` → "Registrar Documento Externo" (`frmDocumentoCadastro`, action `documento_receber`, `hdnStaDocumento=X`); upload multipart `filArquivo` em `documento_upload_anexo` → `hash#nome#mime#tamanho#data_hora#` (só sobe, nada cria; limite 100 MB; `.docx` sobe igual ao PDF, com o MIME do Word no multipart; `.zip` sobe com mime vazio na resposta e fica sem `src` na árvore); cadastro com `hdnIdSerie` **e** `selSerie` = tipo (lista própria de 1.882 tipos; **293 = Anexo**, 308 = E-mail, 290 = Ofício, **1317 = Minuta**, 1258 = Minuta de Contrato), `txtDataElaboracao`, `txtNumero`, `txtNomeArvore` (≤ 50), `txtDescricao` (≤ 250), `rdoFormato=N` (nato-digital; `D` exige `selTipoConferencia`), `rdoNivelAcesso` + `hdnStaNivelAcessoLocal`, `hdnAnexos` = `hash±nome±data_hora±tamanho±tamanho_formatado±usuário±rótulo da unidade` e `hdnFlagDocumentoCadastro=2`. Nó: `<Série> <txtNumero> <txtNomeArvore> (<nº SEI>)` (ex.: série 1317 Minuta + número `do Contrato` + nome `- <descrição>` → `Minuta do Contrato - <descrição> (<nº SEI>)`). `documento_externo` envia `txtNumero` vazio; para seguir o padrão de um nó já existente, abrir o `documento_alterar_recebido` dele (href na árvore; o GET só exibe o form) e repetir série, número, nome, nível e formato — com número, fazer o upload e o cadastro no script, como dentro do método, acrescentando `txtNumero` aos overrides. Conferir baixando o `src` (`baixar_documentos`) e comparando o md5 com o arquivo local.
- **Excluir ≠ cancelar:** `documento_excluir` e `procedimento_excluir` são GET (o hash autoriza) e devolvem um **shell** (`SEI - Excluir Documento/Processo`) cujo `inicializar()` só atualiza a árvore — **a exclusão já aconteceu**; confirmar relendo a árvore e a pesquisa. Cancelar mantém o documento com tarja. Documento assinado só se exclui depois de editar (remove a assinatura); processo só pela unidade geradora, sem andamento em outras unidades e sem documentos.
- **Ciclo descartável:** `autuar(<tipo neutro, como Estudo>, "Teste … (apagar)")` → `documento_interno(arv, SERIE_OFICIO, …)` → `salvar_conteudo` → `assinar` → `verificar_assinatura` True → `salvar_conteudo` de novo → False → `documento_externo` → `baixar_documentos` idêntico → `excluir_documento` ×2 → `excluir_processo` → pesquisa "Nenhum resultado" e caixa sem o processo. Serve de teste de fumaça para qualquer alteração do cliente.

## Autuar, trâmite e demais ações

- **Autuar** (`tipos_processo` + `autuar`): `procedimento_escolher_tipo` (tipos via `escolher(<id>)`; variam por unidade — na 21152: Atestado 1190, Contratação 588, Declaração 148, Dispensa 175, Escala de Serviço 927, **Estudo 847**, Evolução Funcional 1259, Exoneração 214, Férias 217, Fundo Rotativo 222, Grupo de Trabalho 589, Lotação 267, Movimentação 280, Ofício 657, Parecer 295, Relatório de Frequência 220, Requerimento 384, Requisição 385, Requisição de Equipamento 508, Solicitação 411, Substituição 415; a 19205 tem 43, com Processo Administrativo 319 e Licitação 265) → `frmProcedimentoCadastro` (action `procedimento_gerar`): `rdoNivelAcesso`, `txtDescricao` (≤ 50), `selTipoProcedimento=<id>` (nunca `null`), `hdnAssuntos` e `selAssuntos` coerentes (id puro; `id±descricao` multi por `¥`; `id|desc` dá "Valor numérico inválido"; o form já traz um assunto sugerido do tipo), **`hdnFlagProcedimentoCadastro=2`**, `rdoProtocolo`/`selTipoPrioridade` como o form trouxer (inventar valores dá "Erro cadastrando registro em procedimento"). Assunto por autocomplete (`assuntos("administrativo")`; termo genérico demais volta vazio).
- **Enviar processo (trâmite)** (mapeado, sem ✓): árvore → `procedimento_enviar` → POST `frmAtividadeListar` com `sbmEnviar=Enviar`, `selOrgao=<órgão>`, `selUnidades=<id>`, `hdnUnidades=<id>±<id>`, demais do form; autocomplete `unidade_auto_completar_envio_processo`. O processo some da unidade e aparece na destino como "Não recebido"; o recebimento se registra ao renderizar a cadeia completa (trabalhar → visualizar → nó → `arvore_processar_html`).
- **Demais ações** (mapeadas, sem ✓, exceto *Concluir*): *Concluir* (`procedimento_concluir` → `frmDesentranharDocumento` com `rdoConcluir=S` + `sbmSalvar`; some da lista da unidade); *Reabrir* (`procedimento_reabrir&atualizar_arvore=1`, já reabre no GET); *Anotação* (`anotacao_registrar`, `txaDescricao` + `sbmRegistrarAnotacao`, opcional `chkSinPrioridade`); *Atualizar andamento* (`procedimento_atualizar_andamento`, `txaDescricao` + `sbmSalvar`); *Ciência* (`procedimento_ciencia` no frame de conteúdo); *Sobrestar* (`procedimento_sobrestar`, `rdoSobrestar=S` + `txaMotivo` obrigatório; some da home → "Processos Sobrestados"; remover por `procedimento_remover_sobrestamento` com `hdnInfraItemId`); *Relacionar* (`procedimento_relacionar` abre `frmProcedimentoListarRelacionamentos`; AJAX `protocolo_RI####` por POST com corpo `idProcedimento=<protocolo>`, que devolve os complementos `IdProcedimento`, `ProtocoloProcedimentoFormatado` e `NomeTipoProcedimento`; depois POST do form com `hdnIdProtocolo`, `txtProtocolo`, `txtIdentificacaoProtocolo` + `sbmAdicionar`. O AJAX responde `<erro descricao="Processo não encontrado.">` quando o processo de destino é restrito e nunca tramitou na unidade corrente, e nada é gravado. A ação só aparece na árvore de processo aberto na unidade: processo apenas consultável não a traz. Para relacionar, o processo de origem precisa estar aberto numa unidade que enxergue o de destino); *Anexar* (irreversível: `procedimento_anexar`, AJAX `procedimento_anexacao_verificar`, `hdnIdProtocolo` + `hdnAnexacao=S` + `sbmAnexar`; sobrestado e sem documentos são recusados); *Controle de prazo* (`controle_prazo_definir`, `rdoPrazo` 1 data/2 dias/3 sem + `sbmDefinirControlePrazo`; excluir `controle_prazo_excluir`); *Atribuição* (`procedimento_atribuicao_cadastrar`, `selAtribuicao` = id do usuário + `sbmSalvar`); *Acompanhamento especial* (`acompanhamento_gerenciar`, `txaObservacao` + `sbmCadastrarAcompanhamento`); *Blocos interno e de reunião* (`bloco_interno|reuniao_listar` → Novo → `frmBlocoCadastro` + `sbmCadastrarBloco`); *Textos padrão* (`texto_padrao_interno_listar` → `frmTextoPadraoInternoCadastro` + `sbmCadastrarTextoPadraoInterno`); *Marcadores* (`marcador_listar` → `frmMarcadorCadastro` com `hdnStaIcone` **e** `selStaIcone` + `sbmCadastrarMarcador`); *Base de conhecimento* (`base_conhecimento_pesquisar` → `frmBaseConhecimentoCadastro` + `sbmCadastrarBaseConhecimento`); *Acesso externo* (`acesso_externo_gerenciar`, `frmAcessoExternoGerenciar`: destinatário, e-mail, `hdnProtocolos`/`hdnSeries` multi `id±desc`, dias, `pwdSenha`, `txaMotivo`; AJAX `contato_auto_completar_acesso_externo`); *Estatísticas* (`gerar_estatisticas_unidade`, `gerar_estatisticas_desempenho_processos`; sigilosos não entram); *Goiás* (`md_goias_acesso_processo` "Ver Acessos", `md_goias_relatorio_processo`, `md_coordenador_unidade_relatorio`, `atividade_unidade_pesquisar`, `md_utl_*`). Outras ações da árvore: `acesso_federacao_gerenciar`, `andamento_marcador_gerenciar`, `andamento_situacao_gerenciar`, `comentario_listar`, `procedimento_alterar`, `procedimento_duplicar` (flag `hdnFlagDuplicarProcesso` re-renderiza, mapear de novo), `procedimento_escolher_tipo_relacionado`, `protocolo_modelo_gerenciar`.

## Pendências (pedir confirmação antes de testar)

- Confirmar a versão do SEI (os arquivos de estilo trazem `5.0.5-3.1.8`).
- Validar o cliente pelo shell do dispositivo.
- Resposta do SEI a credencial recusada, no login e na Identificação de Acesso (o cliente assume `Location` fora de `inicializar.php` ou página com `pwdSenha`).
- Processo sigiloso fora da primeira página da caixa.
- Modo `C` do histórico.
- Cliente: parâmetro `numero` em `documento_externo`; método para nova versão de documento assinado; link `documento_alterar` de documento interno.
- Ações mapeadas e não executadas: trâmite, reabrir, anotação, andamento, ciência, sobrestar, relacionar, anexar, prazo, atribuição, acompanhamento, textos padrão, marcadores, base de conhecimento, acesso externo, relatórios.
- Bloco de assinatura: cancelar disponibilização, retirar documento, concluir, assinar documento vindo do SISLOG.
- Mover documento para outro processo; comparação de versões; grupos de e-mail; publicação e arquivamento.

## Anexo — séries e tipos por unidade (SEI 5.0.4)

Os ids variam por unidade: reler `hdnInfraItens` do `frmDocumentoEscolherTipo` (séries) e a tela Iniciar Processo (tipos, `tipos_processo()`) antes de usar. Usados: **21152** — séries 290 Ofício, 291 Despacho, 295 Requerimento, 310 Informação, 452 Parecer, 565 Manifestação, 808 ANEXO, 823 Ata de Reunião, 1317 Minuta, 9340 Parecer Técnico, 6080 Portaria SGG, 13833 Relatório (46 séries; Apostila pode não constar da lista); externos 293 Anexo, 308 E-mail, 290 Ofício (1.882 tipos). **19205** — 128 séries internas, entre elas 291 Despacho, 1273 Despacho do Gabinete Nº Automático, 8800 Estudo Técnico Preliminar, 13948 Orçamento Estimado, 13962 Termo de Referência, 9960 Documento de Oficialização de Demanda - DOD, 508 Autorização, 1254 Declaração de Inexigibilidade de Licitação, 1255 Declaração de Dispensa de Licitação, 457 Declaração, 9620 Ato Declaratório, 290 Ofício; externos 293 Anexo, 1317 Minuta, 1258 Minuta de Contrato, 1314 Minuta de Aditivo, 1253 Minuta de Edital; tipos de processo 319 Processo Administrativo, 265 Licitação, 588 Contratação, 68 Aquisição, 454 Diligência, 940 Adesão a ARP, 857 Chamamento Público, 807 Aditivo Contratual, 973 Contrato (43 tipos). Na 19205 o form de autuação traz `rdoProtocolo=A`; na 21152 não tem o campo.

## Cliente — `sei.py` (fonte única)

Extrair conforme o Bootstrap (seção 1). Não editar a cópia em `~/sei-work`: corrigir aqui e propor a skill atualizada. Versão 10.3, md5 esperado 2357b5e8da5c8c1cba4c9b30435e942c.

```python
# === sei.py BEGIN ===
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""Cliente programatico do SEI Goias (sei.go.gov.br) - v10.3 (2026-12-07).

Linha de comando (so leitura; -h lista as opcoes; sem argumentos = teste de fumaca):
    python3 sei.py caixa | pesquisar TERMO | arvore PROT | historico PROT | sintese PROT | baixar PROT
    python3 sei.py orgaos [SIGLA]   (ids dos orgaos da tela de login, sem login)

Uso tipico como biblioteca:
    from sei import SEI
    s = SEI.de_credenciais(); s.login(); print(s.unidade_atual())
    trab, arv = s.abrir("<protocolo>")          # pesquisa por protocolo -> tela do processo + arvore
    s.nos(arv)                                  # nos da pasta atual (tipo, id, href, nome, desc, src)
    s.arvore_completa(arv)                      # todas as pastas
    s.historico(arv)                            # [[data/hora, unidade, usuario, descricao], ...]
    s.baixar_zip(arv, "~/sei-work/proc.zip")    # ZIP integral do processo
    s.sintese("<protocolo>")                    # tudo acima numa chamada (arvore, historico, zip)

Credenciais: JSON em $SEI_CRED ou ~/sei-work/.cred.json (gravado pelo bootstrap a partir da skill)
    {"base": "https://sei.go.gov.br", "usuario": "...", "senha": "...", "orgao": "<id>", "unidade": "<id>"}
Excecoes: CredenciaisInvalidas (senha ausente/PREENCHER/recusada), RedeIndisponivel (queda, 403/429/5xx),
RespostaInesperada (login respondeu algo que nao e do SEI: nao repetir, relatar).
TLS: verificado por padrao (o certificado de sei.go.gov.br e valido); SEI_INSECURE=1 desliga, se preciso.
Cookies ficam ao lado deste arquivo (area temporaria da sessao), nunca na pasta do usuario.

NAVEGACAO: controlador.php exige infra_hash por URL, deterministico para (acao + params + usuario +
sessao) e embutido em todo href renderizado. Reutilizar hrefs verbatim funciona; NUNCA fabricar ou trocar
hash (hash invalido derruba a sessao). Fluxo: renderizar pagina -> extrair hrefs -> executar exatamente.
Formularios: serializar todos os inputs do <form> + overrides, POST no action (ja traz hash valido).
Encoding: paginas e POSTs em ISO-8859-1 (latin-1); Location headers latin-1 (patch abaixo).
"""
import os, re, json, html, time, urllib.parse
from urllib.parse import urlencode
import requests, http.cookiejar, urllib3

BASE = os.environ.get("SEI_BASE", "https://sei.go.gov.br")
DIR = os.path.dirname(os.path.abspath(__file__))
CRED = os.environ.get("SEI_CRED", os.path.expanduser("~/sei-work/.cred.json"))
VERIFY = os.environ.get("SEI_INSECURE", "") != "1"
if not VERIFY:
    urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)



def _config():
    """Campos da skill gravados pelo bootstrap em .cred.json ({} se ainda nao houver)."""
    try:
        with open(CRED, encoding="utf-8-sig") as f:
            return json.load(f)
    except (OSError, ValueError):
        return {}


_CFG = _config()
ORGAO_CFG = str(_CFG.get("orgao") or "")      # campo ORGAO da skill
UNIDADE_CFG = str(_CFG.get("unidade") or "")  # campo UNIDADE_PADRAO da skill
TIPO_PROCESSO_ADM = "319"  # Processo Administrativo (id da SGG; varia por unidade)
SERIE_OFICIO = "290"
SERIE_DESPACHO = "291"
SERIE_EXTERNO = "-1"
TIPO_EXTERNO_ANEXO = "293"

# SEI sends latin-1 Location headers; requests decodes them as UTF-8 and crashes even with
# allow_redirects=False (r._next probe). Patch redirect target resolution to be latin-1 tolerant.
import requests.sessions as _rs
_orig_grt = _rs.Session.get_redirect_target
def _grt_latin1(self, resp):
    try:
        return _orig_grt(self, resp)
    except UnicodeDecodeError:
        loc = resp.headers.get("location")
        if loc is None:
            return None
        return loc.encode("latin-1").decode("utf-8", "replace")
_rs.Session.get_redirect_target = _grt_latin1


class CredenciaisInvalidas(RuntimeError):
    """Credenciais ausentes, com senha PREENCHER ou recusadas pelo SEI."""


class RedeIndisponivel(RuntimeError):
    """Sem conexao com o SEI: queda de conexao ou bloqueio do firewall (403/429/5xx)."""


class RespostaInesperada(RuntimeError):
    """O login respondeu algo que nao e do SEI. Nao repetir o login: relatar ao usuario."""


RX_NO = re.compile(r'Nos\[(\d+)\]\s*=\s*new infraArvoreNo\("([A-Z]+)","([^"]*)",(?:"([^"]*)"|null),"([^"]*)","([^"]*)","([^"]*)","([^"]*)"')


def fmt_tam(n):
    if n >= 1024 * 1024: return "%.2f Mb" % (n / 1024 / 1024)
    if n >= 1024: return "%.2f Kb" % (n / 1024)
    return "%d bytes" % n


class SEI:
    def __init__(self, user, pwd, orgao=None, jar=None, base=BASE):
        self.base = base
        self.user = user
        self.pwd = pwd
        self.s = requests.Session(); self.s.verify = VERIFY
        self.s.headers["User-Agent"] = "Mozilla/5.0 (Windows NT 10.0) SEI-client/10.0"
        self.jar = http.cookiejar.MozillaCookieJar(jar or os.path.join(DIR, "cookies_%s.txt" % user))
        if os.path.exists(self.jar.filename):
            try: self.jar.load(ignore_discard=True, ignore_expires=True)
            except Exception: pass
        self.s.cookies = self.jar
        self.last = ""
        self.last_url = ""
        self.menu = ""      # pagina inicial (Controle de Processos): fonte dos hrefs do menu
        self._orgao = str(orgao or ORGAO_CFG)
        self.logged = False

    @classmethod
    def de_credenciais(cls, arquivo=None):
        """Cria o cliente a partir do arquivo de credenciais (ver docstring do modulo)."""
        arquivo = arquivo or CRED
        if not os.path.exists(arquivo):
            raise CredenciaisInvalidas("arquivo de credenciais nao encontrado: %s" % arquivo)
        with open(arquivo, encoding="utf-8-sig") as f:
            c = json.load(f)
        falta = [k for k in ("usuario", "senha", "orgao") if c.get(k) in (None, "", "PREENCHER")]
        if falta:
            raise CredenciaisInvalidas("campos nao preenchidos na skill: %s" % ", ".join(falta))
        return cls(user=c["usuario"], pwd=c["senha"], orgao=str(c["orgao"]),
                   base=c.get("base", BASE).rstrip("/"))

    @classmethod
    def sessao(cls):
        """de_credenciais() + login() em uma chamada."""
        s = cls.de_credenciais(); s.login(); return s

    # ---------- baixo nivel ----------
    def _fetch(self, method, url, **kw):
        kw.setdefault("allow_redirects", False)
        r = getattr(self.s, method)(url, **kw)
        r.encoding = "ISO-8859-1"
        return r

    def _abs(self, u):
        if u.startswith("http"): return u
        if u.startswith("/"): return self.base + u
        return self.base + "/sei/" + u

    def _save(self):
        try: self.jar.save(ignore_discard=True, ignore_expires=True)
        except Exception: pass

    def _capture(self, r):
        self.last, self.last_url = r.text, str(r.url)
        self._save()

    def _follow(self, r, maxh=6):
        """Segue a cadeia de Location manualmente (headers latin-1)."""
        loc = r.headers.get("Location")
        while loc and maxh > 0:
            r = self._fetch("get", self._abs(loc))
            loc = r.headers.get("Location")
            maxh -= 1
        return r

    def _senha(self):
        return self.pwd

    # ---------- autenticacao ----------
    def login(self, force=False):
        if self.logged and not force:
            return self.last
        # Da nuvem o firewall derruba parte das conexoes novas: repete so o GET (idempotente).
        for i in range(4):
            try:
                self.s.get(self.base + "/sei/", timeout=60)
                break
            except requests.exceptions.RequestException as e:
                if i == 3:
                    raise RedeIndisponivel("sem conexao com %s: %s" % (self.base, e))
                time.sleep(1.5)
        # O POST do login nao e repetido: so ele pode contar como tentativa de senha.
        try:
            r = self._fetch("post", self.base + "/sei/modulos/goias/login-sei/login.php"
                            "?sigla_orgao_sistema=GOVERNADORIA&sigla_sistema=SEI&infra_url=L3NlaS8=",
                            data={"txtUsuario": self.user, "pwdSenha": self.pwd,
                                  "selOrgao": self._orgao, "hdnAcao": "2",
                                  "hdnInfraPrefixoCookie": "LOGIN-SEI", "sbmAcessar": "Acessar"},
                            cookies={"SIP_U_GOVERNADORIA_SEI": self._orgao},
                            timeout=60)
        except requests.exceptions.RequestException as e:
            raise RedeIndisponivel("conexao caiu durante o login: %s" % e)
        if r.status_code in (403, 429) or r.status_code >= 500:
            raise RedeIndisponivel("login: HTTP %s (bloqueio ou indisponibilidade)" % r.status_code)
        loc = r.headers.get("Location", "")
        if "inicializar.php" not in loc:
            if loc or "pwdSenha" in r.text:
                raise CredenciaisInvalidas("login refused for %s: %s" % (self.user, loc[:200]))
            raise RespostaInesperada("login: resposta inesperada (sem redirecionamento nem formulario)")
        r2 = self._fetch("get", self._abs(loc))
        r3 = self._follow(r2)
        self._capture(r3)
        if "frmLogin" in r3.text:
            raise CredenciaisInvalidas("login failed (back to form) for " + self.user)
        self.logged = True
        self.menu = r3.text
        return r3.text

    # ---------- mapa de links ----------
    def hrefs(self, text=None):
        """acao -> lista de hrefs exatos encontrados na pagina (na ordem)."""
        t = html.unescape(text if text is not None else self.last)
        out = {}
        for m in re.finditer(r'href="([^"]*controlador[^"]*?acao=([A-Za-z_0-9]+)[^"]*)"', t):
            u, a = m.group(1), m.group(2)
            out.setdefault(a, []).append(u)
        return out

    def link(self, acao, nth=0, contains=None, text=None):
        """Href da acao na pagina dada (ou na ultima); se nao houver, procura no menu da sessao."""
        us = self.hrefs(text).get(acao, [])
        if not us and text is None and self.menu:
            us = self.hrefs(self.menu).get(acao, [])
        if contains:
            us = [u for u in us if contains in u]
        if not us or nth >= len(us):
            raise RuntimeError("no href acao=%s contains=%s nth=%s on current page" % (acao, contains, nth))
        return us[nth]

    def go(self, acao, contains=None, nth=0, text=None, params=None):
        u = self.link(acao, nth, contains, text)
        if params:
            u += "".join("&%s=%s" % kv for kv in params.items())
        return self.raw(u)

    def raw(self, u):
        r = self._fetch("get", self._abs(u))
        r = self._follow(r)
        self._capture(r)
        return r.text

    def ajax(self, acao, qs=None, in_text=None):
        """Chama controlador_ajax.php com a URL (e o hash) recuperada da pagina. Devolve o corpo."""
        t = in_text if in_text is not None else self.last
        m = re.search(r'["\']([^"\']*controlador_ajax\.php\?[^"\']*acao_ajax=' + re.escape(acao) + r'[^"\']*)["\']', t)
        if not m:
            raise RuntimeError("no ajax url for " + acao)
        u = html.unescape(m.group(1))
        if qs:   # nada e acrescentado sem qs: um '&' sobrando invalida o infra_hash e derruba a sessao
            u = u + ("&" if "?" in u else "?") + qs
        r = self._fetch("get", self._abs(u))
        return r.text

    def home(self):
        """Controle de Processos renderizado de novo (fonte dos hrefs do menu)."""
        self.login()
        if "procedimento_controlar" not in (self.last or ""):
            try:
                t = self.go("procedimento_controlar")
            except RuntimeError:
                t = self.login(force=True)
            self.menu = t
            return t
        return self.last

    # ---------- formularios ----------
    def form_fields(self, form_id, text=None):
        t = text if text is not None else self.last
        m = re.search(r'<form[^>]*id="%s".*?</form>' % re.escape(form_id), t, re.S)
        if m: t = m.group(0)
        fields = {}
        for mm in re.finditer(r'<input[^>]*>', t):
            tag = mm.group(0)
            ty = re.search(r'type="([^"]+)"', tag)
            if not ty: continue
            n = re.search(r'name="([^"]+)"', tag)
            if not n: continue
            v = re.search(r'value="([^"]*)"', tag)
            v = html.unescape(v.group(1)) if v else ""
            if ty.group(1) == "hidden":
                fields[n.group(1)] = v
            elif ty.group(1) in ("text", "password", "file"):
                fields.setdefault(n.group(1), v)
            elif ty.group(1) in ("radio", "checkbox"):
                if "checked" in tag:
                    fields[n.group(1)] = v
        for mm in re.finditer(r'<select[^>]*name="([^"]+)"[^>]*>(.*?)</select>', t, re.S):
            body = mm.group(2)
            sel = None
            for o in re.finditer(r"<option\b([^>]*)>", body):   # 'selected' pode vir antes ou depois de value=
                if re.search(r"\bselected\b", o.group(1)):
                    sel = re.search(r'value="([^"]*)"', o.group(1)); break
            if sel is None:
                sel = re.search(r'<option[^>]*value="([^"]*)"', body)
            fields[mm.group(1)] = sel.group(1) if sel else ""
        for mm in re.finditer(r'<textarea[^>]*name="([^"]+)"[^>]*>(.*?)</textarea>', t, re.S):
            fields[mm.group(1)] = html.unescape(re.sub(r"<[^>]+>", "", mm.group(2)))
        return fields

    def form_action(self, form_id, text=None):
        t = text if text is not None else self.last
        m = re.search(r'<form[^>]*id="%s"[^>]*>' % re.escape(form_id), t) or \
            re.search(r'<form[^>]*name="%s"[^>]*>' % re.escape(form_id), t)
        if not m: return None
        a = re.search(r'action="([^"]+)"', m.group(0))
        return html.unescape(a.group(1)) if a else self.last_url

    def submit_form(self, form_id, overrides=None, text=None, extra=None):
        """Serializa <form id=form_id> (defaults) + overrides e faz POST no action, em latin-1.
        extra: lista de pares (nome, valor) acrescentados ao corpo (campos repetidos, ex. selOrgaoPesquisa[])."""
        fields = self.form_fields(form_id, text)
        for k, v in (overrides or {}).items():
            fields[k] = v
        url = self.form_action(form_id, text)
        if not url:
            raise RuntimeError("form action not found: " + form_id)
        # Percent-escapes no charset da pagina (latin-1): urlencode utf-8 grava acento errado no servidor.
        body = urlencode(list(fields.items()) + list(extra or []), encoding="latin-1").encode("latin-1")
        r = self._fetch("post", self._abs(url), data=body,
                        headers={"Content-Type": "application/x-www-form-urlencoded"})
        r = self._follow(r)
        self._capture(r)
        return r.text

    # ---------- utilidades ----------
    def unidade_atual(self, t=None):
        """(id, rotulo) da unidade corrente - CONFERIR antes de qualquer ato."""
        t = t if t is not None else self.last
        m = re.search(r"infra_unidade_atual=(\d+)", t)
        r = re.search(r"\b([A-Z]{2,}/[A-Z0-9/]+-\d{4,6})\b", html.unescape(t))
        return (m.group(1) if m else None, r.group(1) if r else None)

    def trocar_unidade(self, id_unidade):
        """Troca a unidade corrente (infra_trocar_unidade -> frmInfraSelecaoUnidade). O SEI lembra a ultima
        unidade: o login seguinte ja abre nela. Se ja estiver nela, nao faz nada (reenviar perde a navegacao)."""
        self.login()
        if self.unidade_atual(self.menu)[0] == str(id_unidade):
            return self.unidade_atual(self.menu)
        u = html.unescape(re.search(r"window\.location\.href='(controlador\.php\?acao=infra_trocar_unidade[^']+)'", self.menu).group(1))
        t = self.raw(u)
        t2 = self.submit_form("frmInfraSelecaoUnidade", {"selInfraUnidades": str(id_unidade),
                                                        "hdnInfraItensSelecionados": str(id_unidade)}, text=t)
        self.menu = t2
        return self.unidade_atual(t2)

    def title(self, t=None):
        t = t if t is not None else self.last
        m = re.search(r"<title>([^<]*)</title>", t)
        return html.unescape(m.group(1)) if m else "?"

    def visible(self, t=None):
        t = t if t is not None else self.last
        t = re.sub(r"<script.*?</script>|<style.*?</style>", " ", t, flags=re.S | re.I)
        t = re.sub(r"<[^>]+>", " ", t)
        return re.sub(r"\s+", " ", html.unescape(t)).strip()

    def table(self, t=None, table_id=None):
        """Linhas da (primeira) tabela infra como listas de texto das celulas."""
        t = t if t is not None else self.last
        m = re.search(r'<table[^>]*%s.*?</table>' % (re.escape('id="%s"' % table_id) if table_id else r'[^>]*infraTabela[^>]*'), t, re.S)
        if not m: return []
        rows = []
        for tr in re.finditer(r'<tr[^>]*>(.*?)</tr>', m.group(0), re.S):
            cells = [re.sub(r"<[^>]+>|\s+", " ", html.unescape(td)).strip()
                     for td in re.findall(r'<t[dh][^>]*>(.*?)</t[dh]>', tr.group(1), re.S)]
            if cells: rows.append(cells)
        return rows

    def download(self, u, destino, chunk=1 << 20):
        """GET binario em streaming (ex.: exibir_arquivo do ZIP/PDF). Devolve bytes gravados."""
        destino = os.path.expanduser(destino)
        r = self.s.get(self._abs(u), stream=True, allow_redirects=False, timeout=600)
        r.raise_for_status()
        ct = r.headers.get("Content-Type", "")
        if "text/html" in ct and "attachment" not in r.headers.get("Content-Disposition", ""):
            raise RuntimeError("esperava binario, veio HTML (sessao expirada ou hash invalido?)")
        n = 0
        os.makedirs(os.path.dirname(os.path.abspath(destino)), exist_ok=True)
        with open(destino, "wb") as f:
            for b in r.iter_content(chunk):
                f.write(b); n += len(b)
        return n

    # ---------- caixa da unidade ----------
    def listar_controle(self, meus=False):
        """Controle de Processos da unidade corrente -> {"recebidos": [...], "gerados": [...]}.
        meus=True = "Ver atribuidos a mim" (hdnMeusProcessos=M; T = todos). Percorre a paginacao (30/pagina).
        Item: id, protocolo, tipo, especificacao, atribuido, visualizado, sigiloso."""
        self.login()
        if 'id="frmProcedimentoControlar"' not in self.last:
            self.go("procedimento_controlar")
        t = self.submit_form("frmProcedimentoControlar", {"hdnMeusProcessos": "M" if meus else "T"})
        out = {}
        for tab, chave in (("Recebidos", "recebidos"), ("Gerados", "gerados")):
            itens, pag, vistos = [], 0, set()
            while True:
                novos = [x for x in self._linhas_controle(t, "tblProcessos" + tab) if x["id"] not in vistos]
                for x in novos: vistos.add(x["id"])
                itens += novos
                cap = re.search(r'<table[^>]*id="tblProcessos%s".*?<caption[^>]*>(.*?)</caption>' % tab, t, re.S)
                tot = re.search(r"\(([\d.]+) registro", re.sub("<[^>]+>", "", cap.group(1))) if cap else None
                if not novos or not tot or len(itens) >= int(tot.group(1).replace(".", "")):
                    break
                pag += 1
                t = self.submit_form("frmProcedimentoControlar", {"hdn%sPaginaAtual" % tab: str(pag)}, text=t)
            out[chave] = itens
        return out

    @staticmethod
    def _linhas_controle(t, tabela):
        m = re.search(r'<table[^>]*id="%s".*?</table>' % tabela, t, re.S)
        if not m: return []
        out = []
        for tr in re.finditer(r'<tr[^>]*id="P(\d+)"[^>]*>(.*?)</tr>', m.group(0), re.S):
            idp, row = tr.group(1), tr.group(2)
            a = re.search(r'<a[^>]*procedimento_trabalhar[^>]*>(.*?)</a>', row, re.S)
            tag = a.group(0) if a else ""
            tip = re.search(r"infraTooltipMostrar\('((?:[^'\\]|\\.)*)'\s*,\s*'((?:[^'\\]|\\.)*)'\)", tag)
            at = re.search(r'title="Atribu[^"]*para ([^"]+)"', row)
            cls = re.search(r'class="([^"]*)"', tag)
            cls = cls.group(1) if cls else ""
            hr = re.search(r'href="([^"]*procedimento_trabalhar[^"]*)"', tag)
            out.append(dict(id=idp,
                            protocolo=re.sub("<[^>]+>", "", a.group(1)).strip() if a else None,
                            tipo=html.unescape(tip.group(2)) if tip else "",
                            especificacao=html.unescape(tip.group(1)) if tip else "",
                            atribuido=html.unescape(at.group(1)) if at else None,
                            visualizado="NaoVisualizado" not in cls and "naoVisualizado" not in cls,
                            sigiloso="Sigiloso" in cls,
                            href=html.unescape(hr.group(1)) if hr else None))
        return out

    # ---------- abrir processo ----------
    def _arvore_de(self, trab):
        m = re.search(r'id="ifrArvore"[^>]*src="([^"]*)"', trab)
        if not m or not m.group(1):
            raise RuntimeError("ifrArvore sem src (processo sigiloso sem Identificacao de Acesso?): " + self.title(trab))
        return self.raw(html.unescape(m.group(1)))

    def pesquisar(self, protocolo=None, texto_livre=None, em="P", **campos):
        """Pesquisa (protocolo_pesquisar) com TODOS os orgaos selecionados. em: P processos | D documentos.
        Resultado unico abre o processo direto (titulo "SEI - <protocolo>"); varios -> tabela. Devolve o HTML."""
        self.login()
        t = self.go("protocolo_pesquisar", text=self.menu)
        orgs = re.findall(r'value="([^"]*)"', re.search(r'<select[^>]*name="selOrgaoPesquisa\[\]"[^>]*>(.*?)</select>', t, re.S).group(1))
        ov = {"rdoPesquisarEm": em, "sbmPesquisar": "Pesquisar"}
        if protocolo: ov["txtProtocoloPesquisa"] = protocolo
        if texto_livre: ov["q"] = texto_livre
        ov.update(campos)
        f = self.form_fields("frmPesquisaProtocolo", t); f.update(ov); f.pop("selOrgaoPesquisa[]", None)
        body = urlencode(list(f.items()) + [("selOrgaoPesquisa[]", o) for o in orgs], encoding="latin-1").encode("latin-1")
        r = self._fetch("post", self._abs(self.form_action("frmPesquisaProtocolo", t)), data=body,
                        headers={"Content-Type": "application/x-www-form-urlencoded"})
        r = self._follow(r); self._capture(r)
        return r.text

    @staticmethod
    def resultados(t):
        """Registros de uma pagina de 'Resultado da Pesquisa' (10 por pagina) -> (lista, 'Exibindo 1 - 10 de N').
        Item: titulo, numero (numero SEI do documento), trecho, meta (unidade, usuario, data), id_procedimento."""
        def limpa(x):
            return re.sub(r"\s+", " ", html.unescape(re.sub(r"<[^>]+>", " ", x))).strip()
        out = []
        for blk in re.split(r'<tr class="pesquisaTituloRegistro">', t)[1:]:
            def td(classe):
                m = re.search(r'class="%s"[^>]*>(.*?)</td>' % classe, blk, re.S)
                return limpa(m.group(1)) if m else ""
            idp = re.search(r"id_procedimento=(\d+)", blk)
            out.append(dict(titulo=td("pesquisaTituloEsquerda"), numero=td("pesquisaTituloDireita"),
                            trecho=td("pesquisaSnippet"),
                            meta=[limpa(x) for x in re.findall(r'class="pesquisaMetatag"[^>]*>(.*?)</td>', blk, re.S)[:3]],
                            id_procedimento=idp.group(1) if idp else None))
        tot = re.search(r'class="pesquisaBarraD"[^>]*>(.*?)</div>', t, re.S)
        return out, (limpa(tot.group(1)) if tot else "")

    def abrir(self, protocolo):
        """Abre o processo pela pesquisa por protocolo. -> (tela do processo, arvore da pasta atual).
        Processo sigiloso nao aparece na pesquisa: usar abrir_sigiloso."""
        trab = self.pesquisar(protocolo)
        if "Nenhum resultado" in trab or "ifrArvore" not in trab:
            raise RuntimeError("processo %s nao encontrado na pesquisa (sigiloso? ver abrir_sigiloso)" % protocolo)
        return trab, self._arvore_de(trab)

    def abrir_sigiloso(self, id_procedimento):
        """Processo sigiloso: localiza a linha P<id> na caixa da unidade (ou em 'atribuidos a mim'), responde a
        Identificacao de Acesso (frmIdentificacaoAcesso, senha do SEI; uma unica tentativa) e devolve (trab, arv)."""
        self.login()
        rx = r'<tr[^>]*id="P%s".*?</tr>' % id_procedimento
        t = self.home()
        m = re.search(rx, t, re.S)
        if not m:
            t = self.submit_form("frmProcedimentoControlar", {"hdnMeusProcessos": "M"}, text=t)
            m = re.search(rx, t, re.S)
        if not m:
            raise RuntimeError("processo %s nao esta na caixa da unidade (paginar ou trocar de unidade)" % id_procedimento)
        trab = self.raw(html.unescape(re.search(r'href="([^"]*procedimento_trabalhar[^"]*)"', m.group(0)).group(1)))
        u = re.search(r"infraAbrirJanelaModal\('([^']*usuario_validar_acesso[^']*)'", trab)
        if u:
            v = self.raw(html.unescape(u.group(1)))
            r = self.submit_form("frmIdentificacaoAcesso", {"pwdSenha": self._senha()}, text=v)
            loc = re.search(r"window\.parent\.location = '([^']+acesso=1[^']+)'", r)
            if not loc:
                raise CredenciaisInvalidas("identificacao de acesso recusada: " + self.visible(r)[:300])
            trab = self.raw(html.unescape(loc.group(1)))
        return trab, self._arvore_de(trab)

    # ---------- arvore e documentos ----------
    @staticmethod
    def nos(h, pasta="ATUAL"):
        """Nos de uma pagina da arvore: tipo, id, href, nome, desc, src (vazio = sem acesso/cancelado/nao assinado)."""
        out = {}
        for m in RX_NO.finditer(h):
            out[m.group(1)] = dict(pasta=pasta, tipo=m.group(2), id=m.group(3), href=html.unescape(m.group(5)),
                                   nome=html.unescape(m.group(7)), desc=html.unescape(m.group(8)), src="")
        for m in re.finditer(r"Nos\[(\d+)\]\.src\s*=\s*'([^']*)'", h):
            if m.group(1) in out: out[m.group(1)]["src"] = html.unescape(m.group(2))
        return list(out.values())

    def arvore_completa(self, arv):
        """Todos os nos, pastas antigas incluidas (POST em procedimento_paginar com hdnPastaAtual/hdnProtocolos).
        Para no da pasta atual prevalece o src da arvore inicial (o da paginacao pode devolver a tela de login)."""
        pastas = {}
        for m in re.finditer(r"Pastas\[(\d+)\]\['link'\]\s*=\s*'([^']+)'", arv): pastas.setdefault(int(m.group(1)), {})["link"] = html.unescape(m.group(2))
        for m in re.finditer(r"Pastas\[(\d+)\]\['protocolos'\]\s*=\s*'([^']*)'", arv): pastas.setdefault(int(m.group(1)), {})["prot"] = m.group(2)
        todos = self.nos(arv, "ATUAL")
        for k in sorted(pastas):
            p = pastas[k]
            r = self._fetch("post", self._abs(p["link"]), data={"hdnPastaAtual": "PASTA%d" % k, "hdnProtocolos": p.get("prot", "")})
            todos += self.nos(r.content.decode("latin-1"), "PASTA%d" % k)
        vist = set(); res = []
        for n in todos:
            if n["id"] in vist: continue
            vist.add(n["id"]); res.append(n)
        return res

    def historico(self, arv_ou_trab, completo=False):
        """'Historico do Processo' (consultarAndamento) -> [[data/hora, unidade, usuario, descricao], ...].
        A lista e PAGINADA (100 por pagina; caption 'Lista de Andamentos (N registros - 1 a 100)'): percorre todas
        as paginas pelo form frmProcedimentoHistorico (hdnInfraPaginaAtual, 0-based). completo=True = 'Ver historico
        completo' (hdnTipoHistorico=P; R = resumido; C = um terceiro modo, menor, nao identificado). O servidor guarda
        tipo e pagina na sessao, por isso ambos sao fixados a cada chamada."""
        a = re.search(r"consultarAndamento\('([^']+)'\)", arv_ou_trab) or re.search(r"consultarAndamento\('([^']+)'\)", self.last)
        if not a:
            raise RuntimeError("link do historico (consultarAndamento) nao encontrado")
        h = self.raw(html.unescape(a.group(1)))
        # O SEI guarda na sessao o tipo e a pagina da ultima consulta: fixar sempre tipo e pagina 0 antes de ler.
        h = self.submit_form("frmProcedimentoHistorico", {"hdnTipoHistorico": "P" if completo else "R",
                                                         "hdnInfraPaginaAtual": "0"}, text=h)
        rows, pag = [], 0
        while True:
            novos = self._linhas_historico(h)
            rows += novos
            tot = re.search(r"\(([\d.]+) registros? - [\d.]+ a ([\d.]+)\)", h)
            if not novos or not tot or int(tot.group(2).replace(".", "")) >= int(tot.group(1).replace(".", "")):
                break
            pag += 1
            h = self.submit_form("frmProcedimentoHistorico", {"hdnInfraPaginaAtual": str(pag)}, text=h)
        return rows

    @staticmethod
    def _linhas_historico(h):
        rows = []
        for tr in re.findall(r"<tr[^>]*>(.*?)</tr>", h, re.S):
            tds = [re.sub(r"\s+", " ", html.unescape(re.sub("<[^>]+>", " ", x))).strip() for x in re.findall(r"<td[^>]*>(.*?)</td>", tr, re.S)]
            if len(tds) >= 3: rows.append(tds)
        return rows

    def _exibir_arquivo(self, t):
        m = re.search(r"(controlador\.php\?acao=exibir_arquivo[^'\"]+)", t)
        if not m:
            raise RuntimeError("sem exibir_arquivo na resposta: " + self.visible(t)[:300])
        return html.unescape(m.group(1))

    def baixar_zip(self, arv, destino):
        """ZIP integral do processo (procedimento_gerar_zip, rdoTipo=T). Devolve bytes gravados."""
        self.go("procedimento_gerar_zip", text=arv)
        t = self.submit_form("frmProcedimentoZip", {"rdoTipo": "T", "hdnFlagGerar": "1"})
        return self.download(self._exibir_arquivo(t), destino)

    def baixar_pdf(self, arv, destino, docs=None):
        """PDF do processo: inteiro (docs=None) ou 'apenas selecionados' (docs = [(id_documento, rotulo), ...]).
        Sai com marcador por documento e rodape 'SEI <processo> / pg. N'; externos .docx/.xlsx nao entram."""
        self.go("procedimento_gerar_pdf", text=arv)
        ov = {"hdnFlagGerar": "1"}
        if docs:
            ov["rdoTipo"] = "A"
            ov["hdnDocumentosApenas"] = "\xa5".join("%s\xb1%s" % (i, r) for i, r in docs)
        else:
            ov["rdoTipo"] = "T"
        t = self.submit_form("frmProcedimentoPdf", ov)
        return self.download(self._exibir_arquivo(t), destino)

    def baixar_documentos(self, arv, chaves, pasta):
        """Download seletivo pelo src dos nos (interno -> HTML; externo -> arquivo original). chaves: numeros SEI
        (8 digitos) ou ids de documento. Grava <chave>.<ext> em pasta; devolve (achados, faltam, sem_src)."""
        pasta = os.path.expanduser(pasta); os.makedirs(pasta, exist_ok=True)
        chaves = {str(c) for c in chaves}
        idx = {}
        for n in self.arvore_completa(arv):
            if n["tipo"] != "DOCUMENTO": continue
            num = re.findall(r"\d{8}", n["nome"]); key = num[-1] if num else n["id"]
            if key in chaves or n["id"] in chaves:
                idx[key if key in chaves else n["id"]] = n
        achados, sem_src = [], []
        for key, n in idx.items():
            if not n["src"]:
                sem_src.append((key, n["nome"])); continue
            r = self._fetch("get", self._abs(n["src"])); r = self._follow(r)
            if "frmLogin" in r.text[:3000]:
                raise RuntimeError("src devolveu a tela de login (abrir nova sessao e tentar de novo): " + key)
            ct = r.headers.get("Content-Type", ""); data = r.content
            cd = r.headers.get("Content-Disposition", "")
            ext = ".pdf" if "pdf" in ct else (".html" if "html" in ct else os.path.splitext(re.sub(r'.*filename="?([^";]+)"?.*', r"\1", cd))[1] or ".bin")
            if ext == ".html":
                hh = data.decode("latin-1", "replace"); mi = re.search(r'<iframe[^>]*src="([^"]+)"', hh)
                if mi and "documento_visualizar" not in mi.group(1):
                    data = self._fetch("get", self._abs(html.unescape(mi.group(1)))).content
            arq = os.path.join(pasta, key + ext)
            open(arq, "wb").write(data)
            achados.append((key, arq, len(data), n["nome"]))
        return achados, sorted(chaves - set(idx)), sem_src

    def sintese(self, protocolo=None, id_sigiloso=None, pasta="~/sei-work", zip_=True):
        """Pesquisa + arvore (pasta atual) + historico + ZIP numa chamada. Grava <pasta>/hist.json e proc.zip.
        Devolve dict: titulo, unidade, nos, historico, zip (caminho ou None), trab, arv."""
        pasta = os.path.expanduser(pasta); os.makedirs(pasta, exist_ok=True)
        trab, arv = self.abrir_sigiloso(id_sigiloso) if id_sigiloso else self.abrir(protocolo)
        nos = self.nos(arv)
        hist = self.historico(arv)
        json.dump(hist, open(os.path.join(pasta, "hist.json"), "w"), ensure_ascii=False)
        z = None
        if zip_:
            z = os.path.join(pasta, "proc.zip"); self.baixar_zip(arv, z)
        return {"titulo": self.title(trab), "unidade": self.unidade_atual(trab), "nos": nos, "historico": hist,
                "zip": z, "trab": trab, "arv": arv}

    # ---------- documentos: criar / editar / assinar ----------
    def documento_externo(self, arv, caminho, nome_arvore, descricao, data, serie=TIPO_EXTERNO_ANEXO, nivel="0"):
        """Inclui documento externo (upload + cadastro). data 'dd/mm/aaaa'; nome_arvore ate 50 caracteres.
        Devolve (resposta do upload 'hash#nome#mime#tamanho#data_hora#', pagina da arvore)."""
        self.go("documento_escolher_tipo", text=arv)
        t = self.submit_form("frmDocumentoEscolherTipo", {"hdnIdSerie": SERIE_EXTERNO})
        if "documento_receber" not in t:
            raise RuntimeError("form de documento externo nao veio: " + self.title(t))
        u = html.unescape(re.search(r"(controlador\.php\?acao=documento_upload_anexo[^'\"]+)", t).group(1))
        caminho = os.path.expanduser(caminho)
        with open(caminho, "rb") as fh:
            r = self.s.post(self._abs(u), files={"filArquivo": (os.path.basename(caminho), fh)}, allow_redirects=False, timeout=600)
        r.encoding = "ISO-8859-1"
        resp = r.text.strip()
        parts = resp.split("#")
        if len(parts) < 5:
            raise RuntimeError("upload falhou: " + resp[:300])
        hashu, nome, mime, tam, dh = parts[:5]
        rot = self.unidade_atual(self.menu)[1] or self.unidade_atual(t)[1] or ""
        linha = "\xb1".join([hashu, nome, dh, tam, fmt_tam(int(tam)), self.user, rot])
        ov = {"hdnIdSerie": serie, "selSerie": serie, "txtDataElaboracao": data, "txtNumero": "",
              "txtNomeArvore": nome_arvore, "txtDescricao": descricao, "rdoFormato": "N",
              "rdoNivelAcesso": nivel, "hdnStaNivelAcessoLocal": nivel, "hdnAnexos": linha,
              "hdnFlagDocumentoCadastro": "2"}
        return resp, self.submit_form("frmDocumentoCadastro", ov, text=t)

    def documento_interno(self, arv, serie, descricao, nivel="0", observacoes=""):
        """Cria documento interno (Gerar Documento -> frmDocumentoCadastro com hdnFlagDocumentoCadastro=2).
        Devolve a pagina arvore_visualizar do documento novo (traz linkEditarConteudo/linkAssinarDocumento)."""
        self.go("documento_escolher_tipo", text=arv)
        t = self.submit_form("frmDocumentoEscolherTipo", {"hdnIdSerie": str(serie)})
        if "frmDocumentoCadastro" not in t:
            raise RuntimeError("form de cadastro nao veio: " + self.title(t))
        return self.submit_form("frmDocumentoCadastro", {"rdoNivelAcesso": nivel, "txtDescricao": descricao,
                                                         "txaObservacoes": observacoes, "hdnFlagDocumentoCadastro": "2"}, text=t)

    @staticmethod
    def links_documento(pag):
        """Variaveis JS linkEditarConteudo, linkAssinarDocumento, linkExcluirDocumento etc. de arvore_visualizar."""
        return {m.group(1): html.unescape(m.group(2)) for m in re.finditer(r"var (link\w+)\s*=\s*'([^']+)'", pag)}

    @staticmethod
    def id_documento(pag):
        m = re.search(r"id_documento=(\d+)", pag)
        return m.group(1) if m else None

    def editor(self, link_editar):
        """GET editor_montar -> (config do editor: urlSalvar, versao, secoes {nome: {somenteLeitura, principal, label}},
        initialData {nome: html|None}, html da pagina)."""
        e = self.raw(link_editar)
        us = re.search(r'urlSalvar["\']?\s*[:=]\s*["\']([^"\']+)["\']', e)
        ver = re.search(r'["\']?versao["\']?\s*:\s*["\']?(\d+)', e)
        j = e.find("{", e.find('"initialData"'))
        ini = json.JSONDecoder().raw_decode(e[j:])[0] if j > 0 else {}
        secoes = {}
        for m in re.finditer(r'"(txaEditor_\d+)"\s*:\s*\{([^{}]*)\}', e):
            d = m.group(2)
            secoes[m.group(1)] = {"somenteLeitura": '"somenteLeitura":true' in d.replace(" ", ""),
                                  "principal": '"principal":true' in d.replace(" ", ""),
                                  "label": json.loads('"' + (re.search(r'"label"\s*:\s*"([^"]*)"', d) or [None, ""])[1] + '"')}
        return {"urlSalvar": html.unescape(us.group(1)) if us else None, "versao": int(ver.group(1)) if ver else 1,
                "secoes": secoes, "initialData": ini, "html": e}

    def salvar_conteudo(self, editor, alteracoes):
        """POST JSON em urlSalvar com TODAS as secoes (initialData completo; null -> ""), substituindo as de
        'alteracoes' {nome_secao: html}. Devolve o JSON de resposta ({"versao": ...})."""
        ini = {k: (v or "") for k, v in editor["initialData"].items()}
        ini.update(alteracoes)
        body = {"secoesConteudo": [{"nome": k, "html": v} for k, v in ini.items()],
                "ignorarNovaVersao": "N", "versao": editor["versao"]}
        r = self.s.post(self._abs(editor["urlSalvar"]), data=json.dumps(body, ensure_ascii=False).encode("utf-8"),
                        headers={"Content-Type": "application/json; charset=utf-8"}, allow_redirects=False, timeout=120)
        r.encoding = "utf-8"
        if r.status_code != 200:
            raise RuntimeError("editor_salvar_conteudo HTTP %s: %s" % (r.status_code, r.text[:300]))
        return r.json()

    def cargos(self, link_assinar):
        """Cargos/funcoes associados ao usuario na tela de assinatura (value == rotulo). Variam com o tempo."""
        t = self.raw(link_assinar)
        sel = re.search(r'<select[^>]*name="selCargoFuncao"[^>]*>(.*?)</select>', t, re.S)
        return [html.unescape(v) for v in re.findall(r'<option[^>]*value="([^"]*)"', sel.group(1)) if v != "null"]

    def assinar(self, link_assinar, cargo, orgao=None):
        """Assina com senha (frmAssinaturas: pwdSenha, hdnFormaAutenticacao=S, selOrgao, selCargoFuncao). A resposta
        e a propria tela re-renderizada tanto no sucesso quanto na falha: confirma-se so com verificar_assinatura.
        cargo = rotulo exato do select (ver cargos()). Levanta RuntimeError se a tela voltar com mensagem de erro
        (cargo nao associado, senha invalida)."""
        t = self.raw(link_assinar)
        ov = {"pwdSenha": self._senha(), "hdnFormaAutenticacao": "S", "selCargoFuncao": cargo,
              "selOrgao": str(orgao or self._orgao)}
        r = self.submit_form("frmAssinaturas", ov, text=t)
        v = self.visible(r)
        m = re.search(r"(Cargo/Fun\S+ \"[^\"]*\" n\S+o est\S+ associado[^.]*\.|Senha inv\S+lida[^.]*\.|Usu\S+rio ou senha[^.]*\.)", v)
        if m:
            raise RuntimeError("assinatura recusada: " + m.group(1))
        return r

    def verificar_assinatura(self, pag_documento):
        """AJAX documento_verificar_assinatura (URL extraida do frame do documento) -> True se assinado."""
        x = self.ajax("documento_verificar_assinatura", in_text=pag_documento)
        return '<complemento nome="SinAssinado">S</complemento>' in x

    def excluir_documento(self, pag_documento):
        """GET linkExcluirDocumento: exclui no GET (a pagina devolvida e so um shell 'SEI - Excluir Documento').
        Confirmar relendo a arvore. Documento assinado precisa ter a assinatura removida antes (editar o conteudo)."""
        return self.raw(self.links_documento(pag_documento)["linkExcluirDocumento"])

    def pagina_processo(self, arv):
        """Frame de conteudo do no PROCESSO (arvore_visualizar sem documento): traz linkExcluirProcesso,
        linkReabrirProcesso, linkCienciaProcesso, linkProcedimentoEnviarEmail etc."""
        no = [n for n in self.nos(arv) if n["tipo"] == "PROCESSO"][0]
        return self.raw(no["href"])

    def excluir_processo(self, arv):
        """GET linkExcluirProcesso (frame do no PROCESSO): exclui no GET e a pagina devolvida e so um shell
        'SEI - Excluir Processo'. So pela unidade geradora, sem andamento em outras unidades e sem documentos
        (excluir antes os documentos). Confirmar pela pesquisa ('Nenhum resultado encontrado.')."""
        return self.raw(self.links_documento(self.pagina_processo(arv))["linkExcluirProcesso"])

    # ---------- autuar / concluir ----------
    def tipos_processo(self):
        """Tipos de processo da unidade corrente (tela Iniciar Processo) -> [(id, nome)]. Variam por unidade."""
        self.login()
        t = self.go("procedimento_escolher_tipo", text=self.menu)
        return re.findall(r'escolher\((\d+)\)[^>]*>\s*(?:<[^>]+>\s*)*([^<]{3,80})', t)

    def autuar(self, tipo, especificacao, assunto=None, nivel="0", observacoes=""):
        """Iniciar Processo: escolher tipo -> frmProcedimentoCadastro com hdnFlagProcedimentoCadastro=2 (obrigatorio;
        1 so re-renderiza). assunto: id numerico, ou termo para o autocomplete (primeiro resultado), ou None = o assunto
        pre-carregado do tipo. rdoProtocolo/selTipoPrioridade ficam como o form trouxe. Devolve a tela do processo novo."""
        self.login()
        self.go("procedimento_escolher_tipo", text=self.menu)
        t = self.submit_form("frmProcedimentoEscolherTipo", {"hdnIdTipoProcedimento": str(tipo)})
        f = self.form_fields("frmProcedimentoCadastro", t)
        if assunto is None:
            assunto = f.get("hdnAssuntos") or f.get("selAssuntos")
        elif not str(assunto).isdigit():
            r = self.assuntos(str(assunto), pagina=t)
            if not r: raise RuntimeError("nenhum assunto para o termo: %s" % assunto)
            assunto = r[0][0]
        assunto = str(assunto).split("\xb1")[0]
        ov = {"rdoNivelAcesso": nivel, "txtDescricao": especificacao, "selTipoProcedimento": str(tipo),
              "hdnAssuntos": assunto, "selAssuntos": assunto, "txaObservacoes": observacoes,
              "hdnFlagProcedimentoCadastro": "2"}
        return self.submit_form("frmProcedimentoCadastro", ov, text=t)

    def assuntos(self, termo, pagina=None):
        """Autocomplete de assunto (assunto_auto_completar_RI####, POST utf-8 palavras_pesquisa=termo) -> [(id, descricao)]."""
        t = pagina if pagina is not None else self.last
        m = re.search(r'["\']([^"\']*controlador_ajax\.php\?[^"\']*acao_ajax=assunto_auto_completar[^"\']*)["\']', t)
        if not m: raise RuntimeError("URL do autocomplete de assunto nao esta na pagina atual")
        r = self.s.post(self._abs(html.unescape(m.group(1))), data=("palavras_pesquisa=" + urllib.parse.quote(termo)).encode("utf-8"),
                        headers={"Content-Type": "application/x-www-form-urlencoded"}, allow_redirects=False, timeout=60)
        r.encoding = "ISO-8859-1"
        return re.findall(r'<item id="(\d+)" descricao="([^"]*)"', r.text)

    def concluir(self, arv):
        """Concluir processo na unidade (frmDesentranharDocumento com rdoConcluir=S + sbmSalvar)."""
        self.go("procedimento_concluir", text=arv)
        return self.submit_form("frmDesentranharDocumento", {"rdoConcluir": "S", "sbmSalvar": "Salvar"})


# ---------- linha de comando: subcomandos de LEITURA ----------
def _pasta_proc(protocolo):
    d = os.path.join(DIR, re.sub(r"\D", "", str(protocolo)) or "proc")
    os.makedirs(d, exist_ok=True)
    return d


def _grava(caminho, dados):
    with open(caminho, "w", encoding="utf-8") as f:
        json.dump(dados, f, ensure_ascii=False, indent=1)
    return caminho


def _resumo_nos(nos, pasta, limite, listar=True):
    docs = [n for n in nos if n["tipo"] == "DOCUMENTO"]
    sem = [n for n in docs if not n["src"]]
    arq = _grava(os.path.join(pasta, "arvore.json"),
                 [dict(pasta=n["pasta"], tipo=n["tipo"], id=n["id"], nome=n["nome"], desc=n["desc"], acesso=bool(n["src"])) for n in nos])
    print("arvore: %d documentos (%d sem src) em %d pasta(s) -> %s" % (len(docs), len(sem), len({n["pasta"] for n in nos}), arq))
    for n in (docs if listar else sem)[:limite]:
        print("  %s%s" % (n["nome"], "" if n["src"] else "  [sem src]"))
    if listar and len(docs) > limite:
        print("  ... mais %d (ver arvore.json ou --limite)" % (len(docs) - limite))


def orgaos_login(base=BASE):
    """[(id, sigla)] dos orgaos do select selOrgao da tela de login. Nao faz login (primeiro uso)."""
    try:
        r = requests.get(base + "/sei/", timeout=60, verify=VERIFY)
    except requests.exceptions.RequestException as e:
        raise RedeIndisponivel("sem conexao com %s: %s" % (base, e))
    if r.status_code in (403, 429) or r.status_code >= 500:
        raise RedeIndisponivel("tela de login: HTTP %s" % r.status_code)
    t = r.content.decode("latin-1")
    sel = re.search(r'<select[^>]*id="selOrgao"[^>]*>(.*?)</select>', t, re.S)
    if not sel:
        raise RespostaInesperada("tela de login sem a lista de orgaos")
    return [(v, html.unescape(r_).strip()) for v, r_ in re.findall(r'<option[^>]*value="(\d+)"[^>]*>([^<]*)', sel.group(1))]


def _cli(argv):
    import argparse, zipfile
    ap = argparse.ArgumentParser(prog="sei.py", description="Subcomandos de LEITURA; sem argumentos, teste de fumaca. "
                                 "Na tela sai o resumo; o resultado completo fica em arquivo na pasta de trabalho.")
    sub = ap.add_subparsers(dest="cmd")
    p = sub.add_parser("caixa", help="Controle de Processos da unidade corrente")
    p.add_argument("--meus", action="store_true", help="so os atribuidos a mim")
    p = sub.add_parser("pesquisar", help="texto em documentos (padrao) ou na especificacao de processos")
    p.add_argument("termo")
    p.add_argument("--processos", action="store_true", help="procura na especificacao dos processos")
    p = sub.add_parser("arvore", help="arvore completa, todas as pastas")
    p.add_argument("protocolo")
    p = sub.add_parser("historico", help="andamentos do processo")
    p.add_argument("protocolo")
    p.add_argument("--completo", action="store_true", help="historico completo em vez do resumido")
    p = sub.add_parser("sintese", help="arvore + historico + ZIP numa chamada")
    p.add_argument("protocolo")
    p.add_argument("--sem-zip", action="store_true", help="nao baixa o ZIP (processo grande)")
    p = sub.add_parser("baixar", help="ZIP integral (padrao), PDF integral ou documentos escolhidos")
    p.add_argument("protocolo")
    p.add_argument("--pdf", action="store_true", help="PDF integral em vez do ZIP")
    p.add_argument("--docs", help="numeros SEI ou ids separados por virgula (download seletivo)")
    p = sub.add_parser("orgaos", help="ids e siglas dos orgaos da tela de login (sem login)")
    p.add_argument("sigla", nargs="?", help="filtra pela sigla (trecho, sem distincao de caixa)")
    for p in sub.choices.values():
        p.add_argument("--limite", type=int, default=60, help="linhas listadas na tela (padrao 60)")
    a = ap.parse_args(argv)
    if not a.cmd:
        ap.error("informe um subcomando (-h lista)")
    if a.cmd == "orgaos":
        lista = [(i, sg) for i, sg in orgaos_login() if not a.sigla or a.sigla.upper() in sg.upper()]
        for i, sg in lista:
            print(i, sg)
        if not lista:
            print("nenhum orgao com essa sigla")
        return
    s = SEI.sessao()
    print("unidade:", s.unidade_atual(s.menu)[1])
    if a.cmd == "caixa":
        c = s.listar_controle(meus=a.meus)
        for chave in ("recebidos", "gerados"):
            print("%s: %d" % (chave, len(c[chave])))
            for x in c[chave][:a.limite]:
                marcas = ("" if x["visualizado"] else " [nao visualizado]") + (" [sigiloso id=%s]" % x["id"] if x["sigiloso"] else "")
                print("  %s | %s | %s | %s%s" % (x["protocolo"], x["tipo"][:40], x["especificacao"][:70], x["atribuido"] or "-", marcas))
            if len(c[chave]) > a.limite:
                print("  ... mais %d" % (len(c[chave]) - a.limite))
        print("completo:", _grava(os.path.join(DIR, "caixa.json"), c))
        return
    if a.cmd == "pesquisar":
        t = s.pesquisar(em="P", txtDescricaoPesquisa=a.termo) if a.processos else s.pesquisar(texto_livre=a.termo, em="D")
        if "ifrArvore" in t:
            print("resultado unico, processo aberto:", s.title(t))
            return
        regs, total = s.resultados(t)
        print(total or "Nenhum resultado encontrado.")
        for r in regs[:a.limite]:
            print("  %s | %s | %s" % (r["titulo"], r["numero"], " | ".join(r["meta"])))
            if r["trecho"]:
                print("      " + r["trecho"][:200])
        return
    pasta = _pasta_proc(a.protocolo)
    if a.cmd == "sintese":
        r = s.sintese(a.protocolo, pasta=pasta, zip_=not a.sem_zip)
        trab, arv, hist = r["trab"], r["arv"], r["historico"]
    else:
        trab, arv = s.abrir(a.protocolo)
        hist = s.historico(arv, completo=a.completo) if a.cmd == "historico" else None
    print(s.title(trab))
    if a.cmd in ("arvore", "sintese"):
        _resumo_nos(s.arvore_completa(arv), pasta, a.limite, listar=(a.cmd == "arvore" or a.sem_zip))
    if hist is not None:
        arq = _grava(os.path.join(pasta, "hist.json"), hist)
        print("historico: %d andamentos -> %s" % (len(hist), arq))
        for h in hist[:min(a.limite, 60 if a.cmd == "historico" else 10)]:
            print("  " + " | ".join(h[:4])[:260])
    if a.cmd == "sintese" and r["zip"]:
        with zipfile.ZipFile(r["zip"]) as z:
            inf = z.infolist()
        print("zip: %s (%s, %d arquivos)" % (r["zip"], fmt_tam(os.path.getsize(r["zip"])), len(inf)))
        for i in inf[:a.limite]:
            print("  %s (%s)" % (i.filename, fmt_tam(i.file_size)))
        if len(inf) > a.limite:
            print("  ... mais %d" % (len(inf) - a.limite))
    if a.cmd == "baixar":
        if a.docs:
            ach, faltam, sem = s.baixar_documentos(arv, [c.strip() for c in a.docs.split(",") if c.strip()], os.path.join(pasta, "docs"))
            for chave, arq, n, nome in ach:
                print("  %s -> %s (%s) %s" % (chave, arq, fmt_tam(n), nome))
            if faltam:
                print("nao encontrados na arvore:", ", ".join(faltam))
            if sem:
                print("sem src (sem acesso, cancelado ou .zip):", ", ".join(k for k, _ in sem))
        else:
            arq = os.path.join(pasta, "proc.pdf" if a.pdf else "proc.zip")
            n = s.baixar_pdf(arv, arq) if a.pdf else s.baixar_zip(arv, arq)
            print("%s (%s)" % (arq, fmt_tam(n)))


if __name__ == "__main__":
    # sem argumentos: teste de fumaca; com argumentos: subcomandos de leitura (_cli)
    import sys
    try:
        if len(sys.argv) > 1:
            _cli(sys.argv[1:])
            sys.exit(0)
        s = SEI.de_credenciais()
        s.login()
        print("tela:", s.title(), "| acoes no menu:", len(s.hrefs()), "| unidade:", s.unidade_atual())
    except CredenciaisInvalidas as e:
        print("CREDENCIAIS_INVALIDAS:", e)
        sys.exit(3)
    except RespostaInesperada as e:
        print("RESPOSTA_INESPERADA:", e)
        sys.exit(5)
    except (RedeIndisponivel, requests.exceptions.RequestException) as e:
        print("REDE_INDISPONIVEL:", e)
        sys.exit(4)
    except RuntimeError as e:
        print("ERRO:", e)
        sys.exit(1)
# === sei.py END ===
```