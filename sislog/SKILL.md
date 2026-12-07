---
name: "sislog"
description: "Operar o SISLOG Goiás por HTTP com Python: ler contratações e documentos, criar e editar documentos, enviar ao SEI e à assinatura."
---

# SISLOG Goiás — operação programática

Opera o SISLOG Goiás (`sislog.go.gov.br`) por requisições HTTP com o cliente Python `sislog.py`, embutido na seção **Cliente**. Cliente e configuração são extraídos desta skill a cada sessão; nenhuma pasta do usuário é necessária. Conteúdo, estrutura e estilo dos documentos ficam fora desta skill: havendo uma skill de redação oficial instalada (por exemplo, **redacao-oficial**), carregá-la sempre que a tarefa for redigir, revisar ou preencher documento. Antes de tudo, se algum campo da seção 2 estiver em `PREENCHER`, seguir o **Primeiro uso**.

## 1. Execução

- **Ambiente padrão:** shell da nuvem (Bash). O shell do dispositivo só entra quando a nuvem devolve `REDE_INDISPONIVEL`. Não operar pelo navegador.
- **Códigos de saída do cliente:** `REDE_INDISPONIVEL` (4; conexão derrubada ou 403/429/5xx) → repetir Bootstrap e tarefa no shell do dispositivo. `CREDENCIAIS_INVALIDAS` (3) → seção 2, sem trocar de ambiente. `RESPOSTA_INESPERADA` (5; o login respondeu algo que não é do SISLOG) → não repetir o login em ambiente nenhum; relatar. `ERRO` (1) → falha da operação, descrita na mensagem. Queda de rede não conta como tentativa de login.
- **Falha no meio da tarefa:** leitura pode ser repetida até 3 vezes. Escrita (criar, alterar, fechar, enviar, cancelar, excluir) nunca se repete sem antes reler o estado (tabela de documentos, editor). Se a nuvem ficar instável numa tarefa longa, terminar no dispositivo.
- **Shell da nuvem:** o diretório corrente volta a `/home/claude` a cada chamada e `~` é `/root`; começar cada chamada com `cd ~/sislog-work`. Scripts que leem arquivos baixados rodam com `python3 -I`. Se a ferramenta Bash recusar uma chamada por "auto mode classifier gave no verdict", repetir a mesma chamada uma vez.
- **Shell do dispositivo** (`mcp__remote-devices__device_*`): exige uma pasta conectada à sessão, que serve só para habilitar o shell. Não ler, gravar nem apagar nada nela: cliente e senha ficam em `~/sislog-work`. Sequência: (1) tentar o shell; (2) se o erro for de pasta, chamar `get_device_info` e usar qualquer pasta de `connectedFolders`; (3) se não houver, chamar `device_request_folder_access` com uma única pasta pequena já existente (nunca a pasta pessoal inteira) e `reason` = "O usuário acionou a skill SISLOG nesta conversa para <tarefa>; o shell do computador precisa de uma pasta conectada para rodar o cliente."; (4) se o pedido for recusado, repetir uma vez com o mesmo `reason`. Se continuar indisponível, informar em uma linha a mensagem exata e o que o usuário pode fazer (conectar uma pasta pelo menu "+", ligar o computador, abrir o app) e parar. A aprovação da pasta é automática: não dizer ao usuário que ele autorizou.
- **Pacotes:** nuvem e dispositivo têm `requests`. Faltando outro pacote: `pip install --user -q <pacote>` no dispositivo; na nuvem, acrescentar `--break-system-packages`.

### Bootstrap (início de cada sessão)

Diretório de trabalho `~/sislog-work` (área temporária, apagada ao fim da sessão). **Na nuvem**, um único comando extrai cliente e configuração desta skill, confere o md5 e faz o teste de fumaça (login + perfil; com um Id, abre também a contratação):

```bash
f=$(find /mnt/skills ~/.claude/skills -path '*sislog/SKILL.md' -print0 2>/dev/null | xargs -0 -r ls -t | head -1)
python3 - "$f" <<'PY' &&
import sys,os,re,json
t=open(sys.argv[1],encoding='utf-8').read()
c=re.search(r'^# === sislog\.py BEGIN ===\n(.*?)^# === sislog\.py END ===$',t,re.S|re.M).group(1)
d=os.path.expanduser('~/sislog-work'); os.makedirs(d,exist_ok=True)
open(d+'/sislog.py','w',encoding='utf-8').write(c)
g={k:os.environ.get('CFG_'+k) or re.search(r'^%s = "(.*)"$'%k,t,re.M).group(1) for k in ('USUARIO','SENHA','ORGAO','PERFIL','UNIDADE','UNIDADE_ASSINATURA','PESSOA','CONTRATACAO_TESTE')}
falta=[k for k,v in g.items() if v=='PREENCHER']
if falta: print('CONFIGURACAO_PENDENTE:',','.join(falta))
if set(falta)&{'USUARIO','SENHA'}: sys.exit(3)
fd=os.open(d+'/.cred.json',os.O_WRONLY|os.O_CREAT|os.O_TRUNC,0o600)
open(fd,'w',encoding='utf-8').write(json.dumps({k.lower():('' if v=='PREENCHER' else v) for k,v in g.items()}))
PY
cd ~/sislog-work && md5sum sislog.py && python3 sislog.py
```

md5 esperado do cliente v4.2: `679d26c8d33009a9267f59fe0eb9a351`. Quando a tarefa começa por uma leitura, trocar o `python3 sislog.py` final pelo subcomando (por exemplo `python3 sislog.py contratacao <Id>`): o login dele vale como teste de fumaça, com os mesmos códigos de saída. `CONFIGURACAO_PENDENTE` → seção 2, **Primeiro uso**.

**No dispositivo** (alternativa): empacotar na nuvem e desempacotar lá. Na nuvem (mesma variável `f`; incluir as variáveis `CFG_*` se algum dado veio da conversa):

```bash
python3 - "$f" <<'PY'
import sys,os,re,gzip,base64,json
t=open(sys.argv[1],encoding='utf-8').read()
c=re.search(r'^# === sislog\.py BEGIN ===\n(.*?)^# === sislog\.py END ===$',t,re.S|re.M).group(1)
g={k:os.environ.get('CFG_'+k) or re.search(r'^%s = "(.*)"$'%k,t,re.M).group(1) for k in ('USUARIO','SENHA','ORGAO','PERFIL','UNIDADE','UNIDADE_ASSINATURA','PESSOA','CONTRATACAO_TESTE')}
falta=[k for k,v in g.items() if v=='PREENCHER']
if falta:
    print('CONFIGURACAO_PENDENTE:',','.join(falta)); sys.exit(3)
cred={k.lower():v for k,v in g.items()}
print(base64.b64encode(gzip.compress(json.dumps({'client':c,'cred':cred}).encode())).decode())
PY
```

No shell do dispositivo (substituir `<base64>` pelo texto impresso, de cerca de 16 KB):

```bash
mkdir -p ~/sislog-work && cd ~/sislog-work && echo '<base64>' | base64 -d | gunzip > pkg.json && python3 - <<'PY'
import json,os
p=json.load(open('pkg.json'))
open('sislog.py','w',encoding='utf-8').write(p['client'])
fd=os.open('.cred.json',os.O_WRONLY|os.O_CREAT|os.O_TRUNC,0o600)
open(fd,'w',encoding='utf-8').write(json.dumps(p['cred']))
os.remove('pkg.json')
PY
md5sum sislog.py && python3 sislog.py
```

Sem cópia sincronizada da skill (outra superfície): gravar o bloco **Cliente** com heredoc e criar `~/sislog-work/.cred.json` com os campos da seção 2 em minúsculas (`{"usuario": "...", "senha": "...", "orgao": "...", "perfil": "...", "unidade": "...", "unidade_assinatura": "...", "pessoa": "...", "contratacao_teste": ""}`).

Nos scripts: `sys.path.insert(0, os.path.expanduser('~/sislog-work')); from sislog import *; s = SISLOG().conectar()` (login + órgão, perfil e unidade da seção 2).

## 2. Configuração (campos desta skill)

```
USUARIO = "PREENCHER"
SENHA = "PREENCHER"
ORGAO = "PREENCHER"
PERFIL = "PREENCHER"
UNIDADE = "PREENCHER"
UNIDADE_ASSINATURA = "PREENCHER"
PESSOA = "PREENCHER"
CONTRATACAO_TESTE = ""
```

- `USUARIO` e `SENHA`: login e senha do SISLOG. Não presumir que a senha seja a mesma do SEI.
- `ORGAO`, `PERFIL`, `UNIDADE`: ids escolhidos logo após o login (`SelecionarOrgao`). Perfis conhecidos: 957 Agente de Contratação, 731 Agente de Contratação Direta.
- `UNIDADE_ASSINATURA`: código da unidade do SEI em que o usuário recebe os documentos para assinar (`listar_unidade_envio`).
- `PESSOA`: `idPessoa` do próprio usuário, signatário padrão de `enviar_assinatura_sei` (`buscar_servidor`).
- `CONTRATACAO_TESTE`: Id de uma contratação de teste em que o usuário admite experimentos (opcional; vazio = não há, e cada experimento depende de contratação indicada pelo usuário).
- `PREENCHER` = campo ainda não configurado; o Bootstrap avisa com `CONFIGURACAO_PENDENTE: <campos>` e, se faltar usuário ou senha, sai com código 3. Sem órgão, perfil ou unidade, o login funciona, mas `conectar()` sai com `CREDENCIAIS_INVALIDAS` (campos não preenchidos).

### Primeiro uso

Com algum campo em `PREENCHER`, fazer a configuração antes da tarefa pedida:

1. Em uma mensagem curta e informal, explicar que a skill precisa de uma configuração inicial, feita uma única vez, e pedir de uma só vez: usuário e senha do SISLOG, perfil com que a pessoa trabalha (por exemplo, Agente de Contratação), órgão e unidade, nome completo e a unidade do SEI em que ela assina documentos; perguntar também, como opcional, se há uma contratação de teste para experimentos. Na mesma mensagem, avisar que usuário e senha ficarão gravados no texto da própria skill, em arquivo guardado na nuvem da Anthropic junto com a conta Claude dela; que, ao responder, ela concorda com isso; e que a skill configurada não deve ser compartilhada com ninguém, nem pelas configurações do Claude nem pelo envio do arquivo: quem quiser usá-la instala a versão original e faz a própria configuração. Se a skill do SEI tiver sido configurada na mesma conversa, não reaproveitar a senha dela sem a pessoa dizer que é a mesma.
2. Fazer o login com os dados da conversa, sem gravá-los: `CFG_USUARIO='<usuário>' CFG_SENHA='<senha>' python3 - "$f" <<'PY'` (aspa simples dentro de um valor se escreve `'\''`) e, em seguida, `cd ~/sislog-work && python3 sislog.py acesso`, que faz **uma única** tentativa de login, grava a tela inicial em `inicio.html` e lista as opções de órgão, perfil e unidade que encontrar. Recusa (`CREDENCIAIS_INVALIDAS`) → informar e pedir que a pessoa confira usuário e senha; nova recusa → parar, **sem insistir**, para não bloquear a conta.
3. Escolher `ORGAO`, `PERFIL` e `UNIDADE` pelas opções listadas e pelo que a pessoa informou. Se a lista vier vazia, ler `inicio.html` (é a tela em que o usuário escolhe órgão, perfil e unidade no navegador). Os ids de órgão e unidade do SISLOG costumam coincidir com os do SEI (`python3 sei.py orgaos <sigla>` na skill do SEI). Conferir com `CFG_ORGAO=... CFG_PERFIL=... CFG_UNIDADE=...` no Bootstrap e o teste de fumaça (`python3 sislog.py`), que imprime perfil e unidade.
4. Já conectado, achar `PESSOA` com `s.buscar_servidor("<nome completo sem acentos>")` e `UNIDADE_ASSINATURA` com `s.listar_unidade_envio("<sigla ou código da unidade do SEI>")`; resultado ambíguo → perguntar.
5. Propor esta skill com os campos preenchidos, pela ferramenta de proposta de skill no modo de edições (uma edição que troca o bloco de campos), e avisar em uma linha que basta salvar o cartão. Até lá, todo Bootstrap da conversa usa as variáveis `CFG_*`.
6. Seguir com a tarefa pedida.

Instalar uma versão nova da skill por cima da configurada devolve os campos a `PREENCHER`: o primeiro uso se repete.

### Senha recusada depois de configurada

- Login recusado (`CREDENCIAIS_INVALIDAS`, que sugere troca de senha): pedir a senha ao usuário na conversa, em uma frase; refazer o Bootstrap com `CFG_SENHA='<senha>'` e fazer **uma única** tentativa. Se funcionar, ao fim da tarefa propor esta skill com o campo `SENHA` atualizado (o usuário só salva o cartão). Se for recusada de novo, informar e parar: **nunca insistir**, para não bloquear a conta.
- Não repetir a senha em respostas nem gravá-la em memória ou em arquivo que não seja `~/sislog-work/.cred.json` (modo 0600, apagado com a sessão).

## 3. Armazenamento

- Tudo em `~/sislog-work` (HTML de contratações e documentos, extrações, `docs/`, `.cred.json`), na nuvem ou no dispositivo; some ao fim da sessão. O que o usuário deve receber sai por `SendUserFile` (nuvem) ou é copiado para uma pasta conectada se ele pedir.
- Pasta do usuário só a pedido (ou se a análise continuar outro dia): subpasta `sislog-<id_contratacao>/` dentro de uma pasta conectada, avisando o que foi salvo. Itens `sislog-*` com mais de 7 dias criados por esta skill podem ser apagados na sessão seguinte (exclusão exige permissão por sessão; pedi-la só nesse caso). Nunca apagar nada fora de `sislog-*`.
- Conversões (soffice/pandoc) sempre em `~/sislog-work`: o LibreOffice deixa `.~lock.*#` e `*.tmp` que não se apagam sem permissão.

## 4. Segurança (produção, sem ambiente de testes)

- **Executar direto o que já está validado** (marca ✓ no mapa rápido). **Pedir confirmação antes de qualquer etapa nova.**
- Atos irreversíveis ou com efeito externo — **excluir, cancelar no Sei, fechar, enviar p/ o Sei, enviar para assinatura** — só com pedido explícito do usuário que identifique o documento; conferir o id e a descrição antes de executar. Documentos "Em Digitação" de outras pessoas são inacessíveis (`SemPermissao`): não insistir.
- Confirmar o efeito pela resposta da API (`Sucesso`) e relendo a contratação ou o editor.
- Disponibilização para assinatura: só os passos fechar → enviar p/ o Sei → enviar para assinatura, confirmando pelas respostas e pelo status "Gerado no Sei"; **não abrir o SEI** nem fazer conferências cruzadas, salvo troubleshooting a pedido.
- Experimentos só na contratação de teste (`CONTRATACAO_TESTE`; vazio = perguntar ao usuário em qual contratação), com descrição que identifique o teste e exclusão ao final.

## 5. Atualização desta skill

- **Quando atualizar:** ao aprender algo novo sobre a operação do SISLOG, ou ao receber do usuário instrução, decisão ou correção sobre o modo de operar, propor a atualização ao fim da tarefa, sem esperar pedido, e avisar em uma linha que há atualização para salvar.
- **O que entra:** receita nova ou corrigida; endpoint, campo ou parâmetro; comportamento inesperado e sua causa; id útil (tipo de documento, perfil, unidade, pessoa); método novo ou correção do cliente; ação executada pela primeira vez (marcar ✓ no mapa rápido); obstáculo do ambiente e como contorná-lo. Hipótese não verificada entra só em Pendências. Só marcar ✓ o que foi executado de ponta a ponta no sistema real.
- **O que não entra:** conteúdo de documentos e particularidades de contratações (objetos, valores, números de processos e documentos, redação adotada, requisitos legais de conteúdo, critérios de revisão); orientações de redação ou de tipos de documento, que vão para a skill de redação oficial, se houver; relato de como ou quando algo foi descoberto, datas de validação, histórico de versões e exemplos de casos reais. Exemplos são genéricos.
- **Como escrever:** cada item é uma regra ou um fato do sistema, no presente, no ponto em que se aplica. Texto superado é substituído, não comentado.
- **Como propor:** por trechos, com a ferramenta de proposta de skill no modo de edições: cada edição troca um trecho exato e único da versão sincronizada pelo texto novo. Localizar cada trecho com `grep -n`, aplicar as edições a uma cópia local e conferir o resultado antes de propor. Não reescrever a SKILL.md inteira, salvo se a ferramenta recusar as edições; nesse caso, partir da versão sincronizada lida por completo.
- **Configuração:** as edições não tocam os campos da seção 2, salvo no primeiro uso ou com senha nova informada na conversa e validada por login (edição só da linha `SENHA`). Nunca voltar a `PREENCHER` um campo que funciona. A skill publicada leva sempre os campos em `PREENCHER`.
- **Cliente:** alteração só depois de testada (leitura, ou ciclo na contratação de teste com confirmação), com versão nova no docstring. O código não pode conter crases. Editar só as linhas alteradas, aplicar as mesmas edições a uma cópia da versão sincronizada, testar o cliente extraído dessa cópia e calcular dele o md5; atualizar o md5 no Bootstrap e na seção Cliente. Depois que o usuário salvar, conferir na extração seguinte que o md5 do cliente sincronizado é o esperado.
- **Caracteres:** a entidade HTML de espaço não separável (nome ou número) escrita numa proposta é convertida em espaço comum ao salvar; referir-se a esse caractere pelo código 160, sem escrevê-lo.

# Conhecimento do sistema

## Ambiente e regras gerais

- **URLs:** portal público `https://sislog.go.gov.br/` (login por `/Login/Logar`; a consulta pública de contratações tem receita própria, na seção "Consulta pública de contratações"); aplicação interna `https://sislog.sistemas.go.gov.br/`. Stack ASP.NET MVC (IIS 10), jQuery + DataTables, TinyMCE 6; encoding UTF-8.
- **Padrão pós-login:** órgão, perfil e unidade da seção 2. Outro perfil ou unidade só a pedido (`s.selecionar_orgao_perfil(id_orgao, codigo_perfil, id_unidade)`). Os ids citados como exemplo nesta skill são os da Secretaria-Geral de Governo (órgão 18037 SGG, unidade 19205 GCG, unidade SEI 21152 SGG/GABSAD).
- **O framework navega por POST:** menus e grades fazem POST; GET direto em tela interna devolve 503 "Algo deu errado!". Id de contratação inexistente no `Editar` também devolve 503, com a sessão válida: não é queda de rede (o subcomando `contratacao` responde `ERRO`). POST sem corpo precisa de `data=""` (sem Content-Length o IIS responde 411).
- **Login é máquina de estados:** Logar → GET `controlportal?d=<token>` (302) → **GET `/Principal/InicioIntranet` obrigatório** (pular = próximo POST dá 503) → POST SelecionarOrgao → POST InicioAposSelecionarOrgao. Credencial recusada: `{sucesso:false, mensagem:"Login/Senha Inválidos"}`. Sessão expira → relogin sob demanda.
- **JSON duplo:** os controllers devolvem string JSON dentro de JSON (`parse_json` decodifica até virar dict/list); o HTML das telas vem como string JSON no campo `Mensagem` (o cliente já trata).
- **Num. Contratação ≠ Num. Processo:** a contratação tem Id próprio (6 dígitos); "Processo" é o número SEI (15 dígitos). O filtro da listagem usa `numeroProcesso`; não há filtro por Id — abrir direto. **Nunca** chamar `FiltrarListagem` sem filtro (~47 MB; o cliente recusa).
- Em contratação direta o HTML traz `editprocess(<id>, 'CONTRATACAO_DIRETA')`; em licitação, `'LICITACAO'`.

## Mapa rápido (cliente `sislog.py` v4.2)

**Leitura por linha de comando** (uma linha, sem script; o resultado completo fica em `~/sislog-work/<Id>/` e na tela sai o resumo):

| Subcomando | Faz |
|---|---|
| `python3 sislog.py localizar <processo SEI>` | Ids das contratações do processo |
| `python3 sislog.py contratacao <Id> [--config]` | painel e tabela de documentos → `contratacao.json`; `--config` acrescenta modalidade, amparo legal, valor solicitado e equipe |
| `python3 sislog.py ler <Id> [--ids A,B]` | baixa os documentos fechados (todos ou os indicados) em `docs/` e grava o texto de cada um em `<id>.txt` |
| `python3 sislog.py acesso` | só login: lista as opções de órgão, perfil e unidade e grava a tela inicial em `inicio.html` (primeiro uso) |

`--limite N` muda quantas linhas saem na tela (padrão 80). Erro de operação sai como `ERRO: ...` (código 1); os códigos 3, 4 e 5 são os do Bootstrap. `python3 sislog.py [Id]` é o teste de fumaça. Criação, edição, fechamento, envio ao SEI, assinatura, cancelamento e exclusão são feitos por script, com as chamadas abaixo.

| Operação | Chamada | ✓ |
|---|---|---|
| Sessão | `s = SISLOG().conectar()` | ✓ |
| Localizar contratação pelo processo SEI | `s.filtrar_processos(numeroProcesso="<processo SEI>")` → `[{id, tipo}]` | ✓ |
| Abrir e ler painel | `h = s.abrir_contratacao(id)`; `s.dados_contratacao(h)` ("Status Contratação" = status atual) | ✓ |
| Tabela de documentos | `s.documentos_contratacao(h)` → id, classe, status, data, tipo, descricao, criado_por, alterado_por, publico, sigiloso, pncp, token_view, token_edit | ✓ |
| Configuração (modalidade, amparo, valor solicitado, equipe) | `s.resumo_configuracao(id)`; aba crua: `s.tela(id, "dados"/1000)` | ✓ |
| Ler documento fechado | `s.ler_documento(token_view)` → ("html", str) ou ("pdf", bytes) | ✓ |
| Ler em lote (HTML e PDF) | `s.ler_documentos(h, ids=None, destino="~/sislog-work/docs")` → grava `<id>.html/.pdf` e devolve `texto` | ✓ |
| HTML do viewdoc → PDF | `s.html_para_pdf(html, "~/sislog-work/x.pdf")` (soffice; imagens embutidas; acentos como entidades) | ✓ |
| Tipos de documento | `s.tipos_documento("DOCUMENTO_INTERNO"|"DOCUMENTO_EXTERNO")`; constantes `TIPOS`, `TIPOS_EXTERNOS` | ✓ |
| Criar documento interno | `s.novo_documento(h, TIPOS["DOD"], "descrição", modo="tags"|"padrao"|"branco")` → id | ✓ |
| Anexar arquivo externo | `s.anexar_externo(h, "arquivo.pdf", TIPOS_EXTERNOS["ANEXO"], "descrição")` → id (nasce Fechado; se o upload for barrado, ver "Externo") | ✓ |
| Editor e seções | `d = s.editar(id)` → `cripto`, `tipo_id`, `secoes` [id, titulo, html, ordem, liberada, titulo_visivel] | ✓ |
| Seções | `s.adicionar_secao(id, titulo, html, ordem, titulo_visivel=True)`; `s.alterar_secao(id, secao, html=, titulo=, ordem=, titulo_visivel=)`; `s.remover_secao(id, id_secao)`; `s.substituir_secao(id, secao_travada, html)` | ✓ |
| Fechar / reabrir | `s.fechar_documento(id)`; `s.reabrir_documento(id)` (status "Reaberto"; o `viewdoc` continua abrindo) | ✓ |
| Enviar p/ o Sei | `s.enviar_sei(id)` (status "Gerado no Sei") | ✓ |
| Enviar para assinatura | `s.enviar_assinatura_sei(id)` (padrão: `UNIDADE_ASSINATURA` e `PESSOA`, o próprio usuário) | ✓ |
| Conferir assinaturas | `s.consultar_assinaturas(id)` → [(nome, data)]: lista a quem o documento foi disponibilizado; a data pode vir vazia mesmo depois de assinado, então quem assinou se confere no histórico do SEI | ✓ |
| Cancelar no Sei | `s.cancelar_sei(id, "motivo")` | ✓ |
| Excluir documento | `s.excluir_documento(token_edit)` (não fechado, ou fechado sem assinatura) | ✓ |
| Signatário / unidade | `s.buscar_servidor("<nome sem acentos>")`; `s.listar_unidade_envio("<código ou sigla>")` | ✓ |
| Alterar descrição | `s.salvar_descricao(id, "nova")` (`SalvarDados`) | não |
| Edital da aba "1. Publicação": criar, cancelar | por script, receita em "Edital de publicação (tela 1002)" | ✓ |

## Contratação: painel, documentos e configuração

- **Abrir:** `POST /CadastroLicitacao/Editar` {`objetoGrid={"Id":"<n>"}`} → página de ~1,5 MB: painel Informações (Número, Sequencial/Ano, Resumo do Objeto, Modalidade, Órgão, Processo SEI, PNCP, Status Contratação), abas (Processo: Documentos/Tramitação; Configuração: Funções Essenciais/Dados/Itens e Orçamento/Documentos Adicionais/Status; Seleção de Fornecedor), tabela de documentos e o JS com o token do novo documento.
- **Tabela `#tblListaDocumentos`:** colunas Código | Documento (tipo) | Descrição | Status | Público? | Sigiloso? | Doc. no PNCP? | Ações. Cada `<tr data-trid="<id>" class="linha?">` traz no dropdown do código os links `/pcg/editdoc?d=<token>` e `/pcg/viewdoc?d=<token>` (token por documento, pode vir URL-encoded). Status = "dd/mm/aaaa HH:MM:SS - <status>", com "Criado por"/"Alteração feita por" num popover. Classes: `linhaD` Em Digitação, `linhaF` Fechado, `linhaA` Gerado no Sei, `linhaR` Reaberto, `linhaC` Cancelado no Sei, `linhaB` Cancelado, `linhaP` Público, `linhaX` Privado, `linhaE` Arquivo Excluído no Sei. Os "Gerado no Sei" têm espelho no processo SEI indicado no próprio documento (campo "Número do Processo - SEI", que pode ser outro que o da gestão do contrato); ETP/TR que ficaram só no SISLOG têm de ser extraídos daqui.
- **Consulta de Processo** (`/TramitacaoProcesso`): filtros `numeroProcesso` (SEI), `numeroLicitacao`, `sequencial` (ex. 059/2019), `idModalidade` (2 Concorrência, 10 Concorrência-SRP, 7 Dispensa, 8 Dispensa Eletrônica…), `status` (141 Em Andamento, 261 Revogada, 101 Anulada, 144 Suspensa, 243 Encerrada Parcial, 866 Arquivado), `acessos` (C criados por mim, U enviados p/ minha unidade, A atribuídos p/ mim, E faço parte da equipe), `descricaoObjeto`/`palavraChave` (mín. 2 palavras ou 20 caracteres), `idMarcador`, datas de trâmite. O cliente valida (`ValidaFiltrarListagem`) e depois filtra.
- **Abas de configuração:** `POST /CadastroLicitacao/ResultadoRenderTelaHtml` {`pagina`, `idOfertaCompra`=Id da contratação, `idItemLote`=""} → HTML. Ids: 1 Documentos, 12 Tramitação, 13 Marcadores, 11 Credenciamento, 3 Propostas, 6 Habilitação, 34 Diligência, 8 Encerramento, 9 Status Item/Lote, **1000 Dados** (selects `ModalidadeLicitacao.Id`, `LeiLicitacao.Id` = amparo legal, prazos, modo de disputa, item/lote…; `<option selected>` = valor atual), **1001 Itens e Orçamento** ("Valor Total Solicitado: R$ 0,00" = nada cadastrado; alimenta `[itensQtdPreco]`, `[itensPrecificacao]`, `[valorTotalEstimado]`), **1003 Funções Essenciais** (`MembrosEquipeOfertaCompra[i].PessoaFisica.NomePessoa`…; alimenta `[equipe]`, `[equipePlanejamento]`, `[equipeComContatoVinculo]`), 1004 Docs Adicionais, 1005 Status.
- **Tela de configuração (edição):** `POST /CadastroLicitacao/ConfiguracaoLicitacao?idLicitacao=<Id>` (corpo vazio) abre o assistente com as abas 1000 Dados, 1001 Itens/Lotes, 1002 Prazos (no menu da contratação, "Seleção de Fornecedor > 1. Publicação": campos `PrazoOfertaCompra.*` com datas e horários de publicação, sessão e lances, e a lista do documento de edital de publicação, que não aparece na tabela geral de documentos e se edita por `editar`/`adicionar_secao` com o id mostrado nessa tela), 1003 Funções Essenciais, 1004 Documentos Adicionais e 1005 Status; cada aba é carregada pelo mesmo `ResultadoRenderTelaHtml`. Dados salvam por `POST /CadastroLicitacao/SalvarAlteracoesDados` (formulário inteiro + `nome`). Contratação em Fase Preparatória tem página `Editar` menor (~170 KB).
- **Edital de publicação (tela 1002):** a tabela de editais vem em `s.tela(id, 1002)`; cada linha traz código, tipo, descrição, data de publicação e status (as linhas não têm o id em `data-trid`: ler pelas células). O documento não aparece em `documentos_contratacao` e não tem `token_view`; o texto se lê por `s.editar(id)`.
  - **Criar:** `POST /CadastroLicitacao/VerificaExisteEditalPublicado` {`idLicitacao`}. `Sucesso` verdadeiro → `POST /CadastroLicitacao/NovoDocumentoEdital` {`d`: `s.token_novo_documento(h)`} (tipo 1 Edital); "Já existe edital cadastrado" (vale mesmo com todos os anteriores cancelados) → `POST /CadastroLicitacao/NovoDocumentoEditalRetificado` (tipo 58 Edital - Retificado; no SEI o documento sai como "Edital"). Em seguida `POST /DocumentoGeral/Novo`, `campos_form(html, "formularioPadrao")`, acrescentar `Id=Novo`, `DescDocumentoGeral`, `OrigemDocumento=DOCUMENTO_INTERNO`, `TipoDocumento.Id` (o único `<option>` do formulário) e `fluxo=Novo`, `POST /DocumentoGeral/SalvarPadraoContinuar` e `s._id_cadastrado()`. O documento nasce sem seções: `adicionar_secao(id, "Cabeçalho", html, 0, titulo_visivel=False)`; depois fechar, enviar ao SEI e à assinatura como qualquer documento.
  - **Estados:** "Fechado" admite `reabrir_documento`; "Gerado no Sei" não admite reabrir (a tela só oferece Cancelar). `alterar_secao` grava mesmo em edital cancelado: conferir o status antes de alterar.
  - **Cancelar edital "Gerado no Sei":** `POST /CadastroLicitacao/CancelarDocumento` com os campos do `formularioPadrao` da tela 1002 mais `idDocumentoGeral` muda o status para "Cancelado" só no SISLOG; o documento continua válido no SEI e no bloco de assinatura. Completar com `s.cancelar_sei(id, motivo)`, que cancela o documento no SEI e o retira do bloco, e conferir no histórico do SEI que o bloco continua disponibilizado.
- **Funções Essenciais (1003):** cada membro traz `MembrosEquipeOfertaCompra[i].{Id, PessoaFisica.Id, PessoaFisica.NomePessoa, FuncaoMembro.Id, TipoEquipe.Id}`. `FuncaoMembro`: 1 Agente de Contratação, 4 Fiscal de contrato, 5 Integrante Requisitante, 7 Integrante Técnico, 8 Gestor de Contrato. `TipoEquipe`: 1 Equipe de Planejamento, 2 Equipe de Fiscalização de Contrato. Quem cria a contratação entra automaticamente com a função do seu perfil. Nos perfis 957 e 731 a aba é somente leitura (sem botões; `AdicionarMembro` e `RemoverMembro` vêm vazias), mesmo com Dados e Itens editáveis: a inclusão de membros não é possível por estes perfis e o caminho de inclusão não está mapeado.
- **Tags abertas (`[...]`) em documento fechado** costumam refletir configuração vazia na data em que ele foi gerado: conferir `resumo_configuracao` (equipe, itens, amparo) antes de atribuí-las à redação.
- **Menu principal:** Contratações → Consulta de Processo (`/TramitacaoProcesso`), Marcador (`/Marcador`), Licitação (`/CadastroLicitacao`); Banco de Especificações; Produto; Fornecedores; Documentos; Help Desk; Perfis. Sair = `POST /Login/DeslogarPortal`.

## Documentos: criação, seções, texto e leitura

- **Criar interno** (`novo_documento`): `POST /CadastroLicitacao/NovoDocumento` {`d` = **token longo** da função `onclick_btnNovoDocumento` no JS da contratação; o token curto de IdCripto dá 503} → `POST /DocumentoGeral/Novo` (form `formularioPadrao`: `Id=Novo`, `IdCripto`, `IdLicitacaoVinculada`) → `POST /DocumentoGeral/SalvarComDocPadraoComTags` (modo `tags`; ou `SalvarComDocPadrao`, `SalvarPadraoContinuar` = em branco) com `OrigemDocumento=DOCUMENTO_INTERNO`, `TipoDocumento.Id`, `DescDocumentoGeral`, `fluxo=Novo` → `BuscarIdCadastrado` devolve o id. Nasce "Em Digitação". Tipo **sem modelo** (ex. Mapa de Riscos, 76) recusa `SalvarComDocPadrao*` ("não possui documento padrão modelo vinculado"): usar `modo="branco"` e criar as seções uma a uma. Tipos internos na SGG: 118 (`TIPOS` tem os principais); externos: 46 (`TIPOS_EXTERNOS`); listar com `tipos_documento`. Outros ids internos úteis: 124 Despacho, 112 Check List Pregão, 171 Check List - Concorrência, 159 Check List Dispensa, 160 Check List Inexigibilidade, 148 Diligência, 176 Solicitação de Diligência.
- **Modelo do Despacho (124), modo `tags`:** Cabeçalho (órgão, lotação e números SISLOG e SEI por tag, título "DESPACHO"), Conteúdo (só `[???]`), Assinaturas (nome, cargo e lotação do usuário logado por tag, sem data) e Rodapé travado na ordem 4, todos com título oculto. Basta substituir o Conteúdo com `alterar_secao`; data e fecho entram no fim do Conteúdo.
- **Tags:** substituídas na geração com modelo ([nomeOrgao], [siglaNomeOrgao], [codContratacao], [numeroProcesso], [nomeUsuarioLogado], [cpfUsuarioLogado], [emailUsuarioLogado], [lotacaoUsuarioLogado], [descObjeto], [decretoEstadualPca], [itens] → tabela do PCA, [equipe] → tabela das Funções Essenciais…). Viram `<span id='init<tag>'>valor</span>` no HTML; o valor vem da aba Dados no momento da geração — se a aba estiver errada, corrigir a aba primeiro (ou reescrever sem a tag), porque reaplicar tags reintroduz o valor da aba. `[???]` = sem fonte de dado (preencher). Em TR ficam literais `[criterioJulgamento]` e `[ETP - Estudo Técnico Preliminar ]` (normal).
- **Editor** (`editar`, `POST /DocumentoGeral/Editar` {`objetoGrid`}): página de ~2,7 MB com inputs ocultos `SessaoDocumentoGerals[n].{Id, DescTituloSessao, DescSessaoDocumento (HTML escapado uma vez), IndiLiberadoEdicao, IndiTituloVisivel, NumrOrdenacaoSessao}`, `IdCripto` (= token `d` do `editdoc`), `TipoDocumento.Id`, `DescDocumentoGeral`. Documento "Em Digitação" de outra pessoa (perfil 957) devolve "Você não possui permissão para visualizar esse documento!" — conteúdo inacessível até fechar ou compartilhar.
- **Seções:** `AdicionarSessao` {idDocumento, tituloSessaoNova, ordenacaoSessaoNova, liberarEdicao=SIM, descricaoSessaoNova=HTML, tituloVisivel}; `AlterarSessao` = mesmos campos + `idSessaoDocumentoEdicao` (reenviar o HTML **inteiro**; serve para reordenar, renomear e mostrar/ocultar título); `RemoverSessao` {idDocumento, idSessaoDocumentoEdicao}. **Ordens únicas**: empate dá posição imprevisível; rodapé sempre por último; conferir reabrindo o editor. **Seção travada** (`liberada=False`; "A seção não é liberada para edição.", também para só mudar a ordem): `substituir_secao` recria igual, editável, na mesma ordem e remove a original. Os modelos de ETP/TR trazem **seções alternativas** e seções só com "."; seções de cabeçalho e assinatura costumam ter o título não visível (`titulo_visivel=False`).
- **Seção travada cujo texto precisa mudar** (tag que não resolve, como `[itens]`; cláusula que não se aplica ao caso): nunca deixá-la intacta e escrever o conteúdo correto ou uma ressalva na seção vizinha. Se as tags forem substituídas depois, o documento fica com conteúdo em dobro (tabela do sistema e tabela manual), e cláusula inaplicável ao lado de ressalva é contradição. Duas saídas: (i) copiar o texto da travada para uma seção nova editável, ajustar, remover a travada e pôr a nova na mesma ordem (`substituir_secao`); ou (ii) copiar o texto da travada para o início da seção editável imediatamente abaixo, ajustar, remover a travada e dar a essa seção a ordem e a visibilidade de título da removida. `remover_secao` funciona em seção travada. Ao remover cláusulas numeradas, renumerar as seguintes e ajustar as remissões nos outros tópicos. Antes de entregar, listar as seções travadas de cada documento e conferir tags literais e conflito com as seções editadas.
- **Tags resolvem na criação e viram texto fixo:** o HTML passa a trazer `<span id='init{tag}'>valor</span>` ou `<div id='init{equipe}'>` com a tabela pronta. Mudança posterior no cadastro (equipe, itens, objeto) não se propaga ao documento já criado: editar o trecho à mão em cada peça. A tag que não resolveu na criação fica literal (`[itens]`, `[tipoObjeto]`).
- **Texto é HTML puro** (TinyMCE 6, botão "Código fonte"; `forced_root_block: p`; fonte Calibri). Gravado **verbatim** (round-trip byte a byte, inclusive tabelas com `thead`, `colspan` e listas `<ol>` dentro de células); UTF-8 puro ou entidades (`&aacute;`, `&ordm;`, `&ndash;`), ambos aceitos. Escrever o HTML diretamente, sem simular a toolbar. O editor aceita HTML sem classes CSS, com estilos inline (`<p style="text-align: justify;">`, `<strong>`, `<em>`, `<u>`, `<ul>/<ol>`, `<br>`, `<div>`); tabelas `<table border="1" style="border-collapse: collapse; width: 100%;">` com `<colgroup><col style="width: X%;">`. Texto colado do Word nos modelos vem com `<span class="normaltextrun">`, estilos inline e espaços não separáveis (código 160): localizar o trecho exato no HTML cru antes de substituir e conferir que ocorre uma só vez.
- **Prévia de documento em digitação:** o `viewdoc` só abre fechados; para conferir o layout antes de fechar, juntar o HTML das seções (exceto o rodapé) e imprimir em PDF com o Chromium do ambiente (Playwright, `page.set_content` + `page.pdf`).
- **Modelo do Orçamento Estimado (tipo 10, versão 0.01):** Cabeçalho; "TABELA DE ITENS E METODOLOGIA ADOTADA" (texto padrão sobre "cesta de preços aceitáveis"); "Tabela" (título oculto, só `[itensPrecificacao]`); "JUSTIFICATIVA DE METODOLOGIA UTILIZADA" (`[???]` + instrução entre `< >`); "PREÇO TOTAL ESTIMADO DA CONTRATAÇÃO" (`[valorTotalEstimado]`); "RESPONSÁVEL(IS) PELA PESQUISA DE PREÇOS" (`[equipePlanejamento]`, da tela 1003); Rodapé travado na ordem 6 (para mais seções, recriá-lo numa ordem alta). As tags de itens só se resolvem com itens e orçamento na tela 1001; com "R$ 0,00", escrever as tabelas em HTML.
- **Modelo do ETP Simplificado (tipo 14, versão 0.02), modo `tags`:** Título (ordem 0, oculto, com órgão, lotação e números SISLOG e SEI por tag); cerca de quinze seções de Introdução e Tópicos 1 a 5, com alternativas (objeto contínuo e não contínuo na mesma ordem 6) e duas seções só com "." nas ordens 60 e 61; "AVALIAÇÃO DA VIABILIDADE DA CONTRATAÇÃO"; Assinatura (ordem 14, tabela de `[equipePlanejamento]`, vazia se a tela 1003 não tiver equipe de planejamento); Rodapé travado na ordem 15. Para sumário próprio: remover as seções do corpo, levar a Assinatura a uma ordem alta com `alterar_secao`, recriar o Rodapé depois dela com `substituir_secao` e adicionar as seções novas em ordens únicas. O título visível da seção é impresso como digitado.
- **Externo** (`anexar_externo`): mesmo `NovoDocumento`+`Novo`; `POST /DocumentoGeral/UploadArquivoExterno` multipart campo **`arquivos`** (um arquivo, ~99 MB; o servidor sufixa o nome) → `POST /DocumentoGeral/ListaArquivos` {`conteudo` = a string JSON **interna** da resposta do upload (o texto cru dá 503), `nomePropriedade=ArquivoAnexoExterno`} → inputs `ArquivoAnexoExterno[0].{Caminho, Id, Nome, Removido}` → `SalvarPadraoContinuar` com `OrigemDocumento=DOCUMENTO_EXTERNO`. Nasce **"Fechado"**; o `viewdoc` devolve o arquivo idêntico. Upload e vínculo sem o salvar não criam nada. **Upload barrado:** o `UploadArquivoExterno` pode responder HTTP 200 com uma página HTML "Acesso Negado" (filtro de borda) em vez do JSON; o `ListaArquivos` seguinte dá 503 e nada é criado. Ocorre com o multipart sem tipo de conteúdo; com o tipo explícito (`files={"arquivos": (nome, fh, "application/pdf")}`) o upload passa. O método `anexar_externo` envia sem tipo: se o upload for barrado, refazer os passos dele no script com o tipo explícito e abortar se a resposta contiver "Acesso Negado".
- **Manuais e fluxos da página inicial** (aba "Documentação, Manuais e Help Desk"): o HTML devolvido por `POST /Principal/InicioAposSelecionarOrgao` traz, em cada botão, `imprimirDocumento('<chave>')`; `GET /pcg/viewdoc?d=<chave>` na aplicação interna devolve o documento. O botão "Fluxos" abre "Fluxos do Sistema – SISLOG", HTML com os fluxogramas-padrão por modalidade como imagens PNG embutidas (`data:image/png`), que se extraem do próprio HTML.
- **Ler** (`ler_documento`/`ler_documentos`): `GET /pcg/viewdoc?d=<token>` → HTML completo (documento interno) ou **PDF** (`Content-Type: application/pdf`, documento anexado/importado); testar o content-type. Só documentos **fechados** (e Reabertos): em elaboração → "Documento Não está fechado!"; cancelado no Sei → "Documento Está cancelado!". Funciona com o perfil padrão em contratações antigas de outros processos da SGG. Texto: `texto(html)`. Pareceres colados do Word trazem a numeração dos parágrafos como texto (`<span style="mso-list: Ignore">2.21. </span>`): para citar por item, separar o HTML por `<p>`/`<li>` e remover as âncoras de nota de rodapé (`_ftnref`).
- **viewdoc → PDF** (`html_para_pdf`): embutir como `data:` as imagens de caminho relativo (brasão), remover `<script>` (Dynatrace), gravar o arquivo em ASCII com os acentos como entidades numéricas (o LibreOffice lê o fragmento como latin-1 mesmo com meta charset: caracteres UTF-8 literais saem corrompidos) e converter com `soffice --headless --convert-to pdf:writer_web_pdf_Export` em `~/sislog-work`.
- **Documento longo pronto em HTML (ETP, TR, minutas, Orçamento Estimado):** criar com `novo_documento(..., modo="branco")` e gravar o corpo com `adicionar_secao`, com título oculto. Uma seção única ("Cabeçalho", ordem 1) comporta documentos de centenas de KB; conteúdo maior é dividido em seções de até 2,5 MB cada, em ordens seguidas e únicas, cortadas entre blocos completos (nunca no meio de tabela). O conteúdo vai sem o invólucro de visualização (`<html>`, `<head>`, `<style>`, brasão) e sem atributos `class`; os estilos inline permanecem. Conferir relendo com `editar` e comparando o HTML de cada seção com o enviado (a gravação é byte a byte). Para não duplicar em caso de repetição, verificar antes na tabela de documentos se já existe documento com a mesma descrição.
- **Anexos externos com tipo de conteúdo explícito:** PDF de cerca de 11 MB e planilha `.xlsx` (tipo Planilha, com o tipo MIME `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`) sobem pelos passos de `anexar_externo` refeitos no script com `files={"arquivos": (nome, fh, tipo)}`.
- **Excluir** (`excluir_documento`): `POST /DocumentoGeral/ExcluirDocumento` {`idCripto` = token do `editdoc`} — some da tabela sem deixar registro (diferente de cancelar). Pré-condição: não fechado, ou fechado sem assinatura (também Reaberto e externo recém-criado).
- **Mapeado, não executado:** Importar Documento (`FiltrarDocumentoGeral` {codDocumento, numeroLicitacao, descricaoDocumento, padrao SIM|NAO} → ~93 padrões do Estado, nenhum de Mapa de Riscos; `BuscarDocumentoCopiar` {idDoc, idDocumentoPesquisa}; `CopiarSessoes` com o `formularioPadrao` inteiro); "Substituir no Documento" (`BuscarDocumentoCopiarItens` → tags e valores; `POST /upload` {id} com `listaJsonAlterarTag`); `Reordenar` (a ordem já se ajusta pelo `AlterarSessao`); `SalvarDados` (descrição).

## Assinatura via SEI e cancelamento

O SEI atua como assinador: o SISLOG cria um espelho e o usuário assina lá. Rotina: só os três primeiros passos abaixo, confirmando pela API, sem abrir o SEI.

1. **Fechar:** `FecharDocumento` {idDocumentoGeral} → Sucesso; o editor passa a exibir "Reabrir" (`ReabrirDocumento` → status "Reaberto", deixa de ser público).
2. **Enviar p/ o Sei:** `SalvarArquivoSei` {idDocumentoGeral, idEmendaVinculada "", idBeneficiarioVinculado "", veioEmenda "false"} → status "Gerado no Sei". (`VerificaUnidadesSei` {idTipoDocumento} diz se o tipo exige escolher unidade; DOD não exige.)
3. **Enviar para assinatura:** `EnviarAssinaturaSei` {idDocumentoGeral, idUnidadeDisponibilizar (`UNIDADE_ASSINATURA`), idPessoa (`PESSOA`, o próprio usuário), ordemAssinatura ""}. Signatário por `ListarServidorAtivo` {termo sem acentos, qntMax}; unidade por `ListarUnidadeEnvio` {termo = código ou sigla} (para o próprio usuário, manter a `UNIDADE_ASSINATURA` mesmo que outra unidade venha junto ao nome). No SEI o documento entra no bloco "SISLOG - BLOCO DE ASSINATURA CONTRATAÇÃO - 21152".
   **Vários signatários, de outras unidades:** uma chamada de `enviar_assinatura_sei` por pessoa, com o `idPessoa` devolvido por `buscar_servidor` (conferir o nome exato) e o código da unidade SEI em que cada um assina. O `idLotacao` que `buscar_servidor` devolve junto ao nome (o mesmo código que a tela "Confirmar Assinatura" mostra entre parênteses) é a lotação no SISLOG e serve só como sugestão: a pessoa pode assinar no SEI por outra unidade (por exemplo, a superintendência, e não a gerência em que está lotada). Apresentar ao usuário a lista pessoa → unidade e pedir confirmação antes de enviar, sobretudo quando a pessoa for a única signatária daquela unidade; havendo homônimos, escolher o registro cuja lotação é a do signatário; em `listar_unidade_envio` o `id` da unidade é o próprio código. Cada unidade tem um bloco próprio no SEI: documento enviado à unidade errada fica invisível para o signatário, e a correção é nova chamada de `enviar_assinatura_sei` com a unidade certa (o envio anterior permanece no outro bloco, sem efeito). Antes de enviar, reler o status do documento (o usuário pode já tê-lo enviado ao Sei pela tela) e conferir que `consultar_assinaturas` está vazio.
   **Substituir documento já "Gerado no Sei":** não se edita nem se exclui; criar o documento novo (modo "branco" + `adicionar_secao` para peças montadas fora; modo "tags" + `alterar_secao` copiando as seções do anterior para os de modelo, como DOD, Portaria, Autorização e Retorno de Diligência), conferir que o conteúdo gravado é idêntico ao pretendido, fechar, enviar ao Sei, disponibilizar para assinatura e só então `cancelar_sei` no anterior, depois de confirmar pelo histórico do processo no SEI (andamentos "Assinado Documento <nº> ... por <login>") que ninguém assinou; `consultar_assinaturas` não serve para isso. O `cancelar_sei` retira o documento dos blocos e, para isso, cancela a disponibilização de cada bloco, que nem sempre é refeita: depois de cancelar, conferir no histórico do SEI, bloco a bloco, se a contagem de "Bloco N disponibilizado para <unidade>" supera a de "Cancelada disponibilização do bloco N"; para o bloco que ficou indisponível, repetir `enviar_assinatura_sei` de um documento pendente daquela unidade (o reenvio retira, reinsere e disponibiliza o bloco inteiro; o nome passa a aparecer duas vezes em `consultar_assinaturas`, sem efeito no SEI). Antes de enviar qualquer peça ao Sei, procurar no texto marcadores pendentes ("[PENDENTE", "[PREENCHER") fora de minutas e modelos, e atualizar nos demais documentos as remissões ao número SISLOG do documento substituído. Anexo externo "Gerado no Sei" também se substitui por novo anexo + `cancelar_sei`. Tipos internos úteis: 79 Retorno de Diligência, 115 Autorização do Ordenador de Despesas, 138 Justificativa, 112 Check List Pregão.
4. **Conferir** (só a pedido): `ConsultarAssinaturasBlocoPorIdDocumentoGeral` → tabela Nome | Data ("Nenhuma informação encontrada." = sem solicitação). A data vazia não prova pendência: a consulta pode não refletir assinaturas já feitas. Para saber quem assinou, e o número SEI de cada documento, abrir o processo no SEI (skill sei-goias; o processo pode só ser visível com a sessão na unidade 19205) e ler a árvore e o histórico completo: os documentos enviados pelo SISLOG aparecem na ordem do envio, os cancelados como "Documento Cancelado", e cada assinatura como andamento "Assinado Documento <nº SEI> (<tipo>) por <login>".
   **Nome do espelho no SEI:** o nó criado no processo-espelho leva o nome da série do SEI, que pode diferir do tipo do SISLOG (Mapa de Riscos vira "Matriz de Riscos"; Ato que autoriza a Contratação Direta vira "Termo de Julgamento e Homologação"; Solicitação de Análise Jurídica vira "Solicitação de análise"; a Portaria da Contratação recebe número automático do SEI). Para listar os números SEI dos espelhos, ler a árvore do processo com a skill sei-goias, pela unidade 19205, e casar pela ordem de envio e pelo tipo.
5. **Cancelar no Sei:** `CancelarArquivoSei` {idDocumentoGeral, motivoCancelamentoSei (obrigatório)}. Efeitos: no SISLOG o registro fica (`linhaC`, "Cancelado no Sei"), sem conteúdo (`viewdoc` → "Documento Está cancelado!") e sem ações de integração — na prática o documento sai da árvore; no SEI sai do bloco de assinatura e o nó permanece inacessível, com "Documento Cancelado: Documento Cancelado no SISLOG, motivo: <motivo>". Não confundir com "Cancelar" (SISLOG) e "Excluir no Sei" (não executados).

## Permissões, visibilidade e fluxo

- **Perfis:** Gerente Requisitante (inicia o processo), Equipe de Planejamento (ETP, pesquisa de preços, TR), Analista Financeiro (PDF — Programação de Desembolso Financeiro, natureza de despesa), Gerente de Compras, Agente de Contratação Direta (dispensa/inexigibilidade), Agente de Contratação (pregão/concorrência; exige curso + autorização), Procurador Setorial; outros (CGE, Cactic).
- **Fluxo da contratação:** gerar processo (identificação + descrição do objeto) → indicar equipe de planejamento → configurar dados (obrigatórios em vermelho ao salvar) → gerar DOD → disponibilizar e assinar DOD → demais documentos. A configuração (dados, itens) preenche as tags; reaplicar tags quando os dados mudarem.
- **Quem edita o processo:** quem o criou, a equipe de funções essenciais e quem recebeu trâmite de edição. **Quem edita um documento:** quem o criou, a equipe de quem criou e quem recebeu trâmite de edição do documento. Visualiza: todos com acesso ao processo.
- **Visibilidade:** Aberto (em edição) só para quem pode editar; Fechado e Privado para quem tem acesso ao processo; Público para todos, inclusive acesso externo; Sigiloso só para quem tem acesso ao documento. Ações: Fechar/Reabrir, Tornar público/privado, Tornar sigiloso/não sigiloso.
- **Tramitação:** para unidade (todos veem; e-mail + notificação) ou pessoa (CPF ou nome), com nível "Somente visualizar" ou "Editar" (gerar documentos e tramitar), comentário e prazo final de acesso; remove a permissão quem a deu ou recebeu. Recebimento: não viu / viu e deu ciência / viu sem ciência. Conclusão "para mim" não retira o acesso da unidade. Exclusão de processo só se autuado sem documentos no Sei e sem tramitação.
- **Banco de Especificações / Financeiro:** item sem natureza de despesa → cadastrar em Produto → Apresentação → Nat. Desp., depois vincular no item; PDF (Programação de Desembolso) vincula-se pelo número.

## Consulta pública de contratações (portal, todos os órgãos)

Serve para achar e ler contratações de qualquer órgão do Estado (a consulta interna só abre as do órgão do perfil). Usa só o portal `https://sislog.go.gov.br`, sem login: uma sessão `requests` com um GET inicial em `/PanelAquisicao` (cookies).

- **Listar:** `POST /PanelAquisicao/ListarAquisicoes` (form, cabeçalho AJAX) com `ofertaCompras` (Id), `comboModalidades`, `comboOrgaos` (id do órgão no select da página), `txtSequencial` (999/9999), `txtDataInicioTramite`, `txtDataFimTramite`, `status` (`STATUS_EM_ANDAMENTO`, `STATUS_HOMOLOGADA`, `STATUS_ENCERRADA`, `STATUS_SUSPENSA`, `STATUS_REVOGADA`, `STATUS_ANULADA`). Devolve tabela HTML: # | Nº Contratação | Seq | Objeto | Órgão | Publicação | Modalidade | Status. Não há filtro por objeto: listar por status (as homologadas somam cerca de 7 MB) e filtrar o texto do objeto localmente, com regex.
- **Detalhes:** `GET /PanelAquisicao/ValidarNovaJanela?idLicitacao=<Id>` e depois `GET /PanelAquisicao/DetalhesLicitacao?idLicitacao=<Id>` → dados, prazos, mensagens da sessão, esclarecimentos e a lista de documentos públicos. Cada documento é um link `imprimirDocumento('<chave>', false)` (interno, HTML) ou `imprimirDocumentoExterno('<chave>', false)` (anexo, em geral PDF); no HTML as aspas vêm como `&#x27;` e o nome do documento é o texto do link.
- **Ler documento:** `POST /PanelAquisicao/GerarPDFDocumentoView?d=<chave>&sei=false`, corpo JSON `{"d": chave, "sei": false}`, cabeçalho `Content-type: application/json` → HTML do documento (usar `texto()`) ou PDF, conforme o content-type.
- Só aparecem documentos públicos; ETP, TR, orçamento, pareceres e homologação costumam estar disponíveis nas contratações homologadas.
- **Ids de órgão no `comboOrgaos`:** 36 GOINFRA, 20920 SEINFRA, 10 SES; os demais se leem no `<select>` da página `/PanelAquisicao`. Sem `status`, a listagem devolve só as em andamento: consultar um status por vez. A mesma contratação pode vir repetida ("Homologada Parcial"): deduplicar pelo Id.
- **A página de detalhes não traz processo SEI nem valores.** Eles estão no documento "Ata Contratação - <Id> - <data>" (interno): o texto traz "processo SEI nº <15 dígitos>" e o bloco "RESULTADO DA SESSÃO - (RESUMO)", com uma entrada por item ou lote.
  - Disputa por item: `ITEM 001 - <SITUAÇÃO>`, descrição (grupo do catálogo, ex. "Obras de Engenharia"), "Aceito para: <CNPJ>-<razão social>", "Período", "Quantidade", "Estimado Total" ou "Valor Estimado", "Critério", "Valor Unitário" e "Valor Total".
  - Disputa por lote: `LOTE (<nome>) - <SITUAÇÃO>`, "Aceito para" e "Valor" (em R$ ou em percentual de desconto); não traz estimado nem descrição. O estimado por lote sai da tabela de lotes do edital (ou do TR/orçamento), e o valor em R$ do desconto, do Termo de Homologação.
  - Armadilhas da Ata: em Técnica e Preço o "Valor Total" vem zerado e o valor fica no "Valor Unitário"; com "Período" maior que 1 e sem "Estimado Total", o "Valor Estimado" é mensal e o "Valor Total" é o unitário multiplicado pelo período; item não adjudicado (fracassado, revogado, não julgado) pode trazer o valor de uma proposta e fornecedor mascarado ("xx.xxx.xxx/xxxx-xx"); consórcio aparece só pelo nome da líder. Conferir sempre com o "Termo de Julgamento e Homologação", que traz fornecedor (com as consorciadas), valor total e situação; Ata e Termo podem divergir em centavos ou mais.
  - A Ata pode responder "Failed - Nullable object must have a value" (ilegível) ou não existir (dispensa não eletrônica, revogadas, em andamento): usar o Termo ou o ato de autorização. Publicações do DOE costumam ser PDF de imagem, sem texto.
  - Dispensa aberta após certame deserto ou fracassado pode listar documentos da contratação anterior (edital, termo, SEI de outro processo): usar só documentos da própria dispensa.
  - Na escolha do documento pelo nome, "edital" também casa com errata, aviso, e-mail de diligência e relatório de recurso: conferir o nome do documento lido.
- **Painel público de contratos** (`/PanelContrato`, sem login; os menus "Contratos Vigentes" e "Contratos Vencidos" respondem "Página em construção"): abrir com `POST /PanelContrato?interno=sim` (corpo vazio) e listar com `POST /PanelContrato/ListarContratos` (form): `txtNumeroContrato`, `txtNumeroProcesso` (SEI), `txtNumeroLicitacao` (Id da contratação), `comboStatus` (432 Publicado, 1070 Em Execução), `comboFornecedores`, `comboOrgaos` (mesmos ids), `comboTipoContrato` (1 Contrato, 7 Nota de Empenho), `txtSequencialContrato`, `txtAnoContrato`, `txtDataInicioVigencia`, `txtDataFinalVigencia` (intervalo de até 1 ano). Sem outro filtro, o ano é obrigatório. Colunas: Código Contrato, Seq/Ano, Processo, Objeto, Órgão, Fornecedor, Início e Fim da Vigência, Aditivos, Apostilamentos, Valor, Status.
  - Detalhe: `GET /PanelContrato/DetalhesContrato?idContrato=<código>` → dados, gestor e fiscal, termos aditivos (valor e vigência), data de assinatura e documentos; cada documento é `imprimirDocumentoExterno('<chave>')` e se lê por `POST /PanelContrato/GerarPDFDocumentoView?d=<chave>&sei=false` (mesmo corpo JSON da consulta de contratações), que devolve o PDF; `GET` na mesma URL com `sei=undefined` também devolve o PDF.
  - A lista "Documentos do Contrato" do detalhe traz o contrato e os termos aditivos em PDF (nomes como `SEI_<nº>_Aditivo.pdf`); PDF digitalizado, sem texto, exige OCR. O preâmbulo de cada termo cita o processo SEI em que o aditivo tramitou, que pode ser outro que o do contrato e o da licitação.
  - Os registros de "Termos Aditivos" do painel não são fonte confiável: incluem erratas, apostilas e duplicatas, omitem termos assinados e podem trazer valor errado. Valor e natureza do aditivo se conferem no termo.
  - `DetalhesContrato` responde 503 de forma intermitente para alguns contratos, mesmo com pausas entre as chamadas: repetir até 3 vezes com intervalo e, se persistir, registrar o contrato como não obtido.
  - Nem toda contratação homologada tem contrato localizável pelo Id ou pelo SEI.
- **Painel público de penalidades** (`/PanelPenalidade`, sem login): GET inicial na página e `POST /PanelPenalidade/ListarPenalidades` (form, cabeçalho AJAX) com `comboTipoDocumento`, `txtCpfCnpj`, `txtRazaoSocial` e `comboOrgao`, todos vazios para a lista inteira → tabela HTML com #, CNPJ/CPF, Razão Social, Tipo Sanção, Motivo, Data Inicial, Data Final e Órgão. Só traz penalidades em vigor, sem histórico das já cumpridas; o campo Órgão é texto livre, sem padronização; há CNPJ exibido com máscara de CPF (classificar pelos dígitos verificadores).
- As telas públicas chamam reCAPTCHA no navegador, mas o servidor não exige o token nas rotas acima. Em coleta em massa, manter ritmo baixo (uma sessão por lote, pausa de 1 s entre contratações, poucos lotes simultâneos) e repetir leituras que caírem por rede.

## Pendências (pedir confirmação antes de testar)

- Primeiro uso: conferir com conta real se `acesso` (`opcoes_acesso`) encontra as opções de órgão, perfil e unidade na tela inicial pós-login.
- Validar o cliente pelo shell do dispositivo.
- Leituras longas em lote sob quedas da nuvem.
- Cliente: tipo de conteúdo explícito no upload de `anexar_externo`.
- Importar Documento e Substituir no Documento, de ponta a ponta; `SalvarDados`.
- Autuação de processo. Indicação de equipe: descobrir qual perfil e qual tela incluem membros nas Funções Essenciais.
- "Cancelar" (SISLOG) e "Excluir no Sei"; copiar documento assinado.
- Tramitação (unidade ou pessoa, níveis, remoção de permissão); recebimento, ciência e conclusão; exclusão de processo.
- Itens e Orçamento (AJAX das abas); marcadores; Helpdesk; Financeiro.
- Duração da sessão e comportamento no logout.

## Cliente — `sislog.py` (fonte única)

Extrair conforme o Bootstrap (seção 1). Não editar a cópia em `~/sislog-work`: corrigir aqui e propor a skill atualizada. Versão 4.2, md5 esperado 679d26c8d33009a9267f59fe0eb9a351.

```python
# === sislog.py BEGIN ===
# -*- coding: utf-8 -*-
"""
Cliente programatico do SISLOG (Goias) - v4.2 (2026-12-07).
Linha de comando (so leitura; -h lista as opcoes; sem argumentos ou so com o Id = teste de fumaca):
    python3 sislog.py localizar PROCESSO_SEI | contratacao ID [--config] | ler ID [--ids A,B]
    python3 sislog.py acesso   (so login: opcoes de orgao, perfil e unidade, para o primeiro uso)
Uso como biblioteca:
    from sislog import SISLOG, TIPOS, TIPOS_EXTERNOS
    s = SISLOG(); s.login(); s.selecionar_orgao_perfil()   # orgao / perfil / unidade da configuracao
    h = s.abrir_contratacao(122302)
    s.dados_contratacao(h)            # painel Informacoes (dict); "Status Contratacao" = status atual
    s.documentos_contratacao(h)       # lista de dicts: id, tipo, descricao, status, data, criado_por, ...
    s.ler_documentos(h, destino="~/sislog-work/docs")   # viewdoc de todos os fechados (HTML e PDF)
    d = s.editar(543544)              # editor: secoes (id, titulo, html, ordem, liberada, titulo_visivel)
    s.alterar_secao(543544, d["secoes"][3], html="<p>...</p>")
Configuracao: JSON em $SISLOG_CRED ou ~/sislog-work/.cred.json (gravado pelo bootstrap a partir da skill)
    {"usuario": "...", "senha": "...", "orgao": "...", "perfil": "...", "unidade": "...",
     "unidade_assinatura": "...", "pessoa": "...", "contratacao_teste": ""}
Excecoes: CredenciaisInvalidas (senha ausente/PREENCHER/recusada), RedeIndisponivel (queda, 403/429/5xx),
RespostaInesperada (login respondeu algo que nao e do SISLOG: nao repetir, relatar), SemPermissao
(editor de documento em digitacao de outra pessoa), DocumentoNaoFechado (viewdoc de doc aberto).
Requer: requests.
"""
import json
import os
import re
import time
import html as html_mod

import requests

PORTAL = "https://sislog.go.gov.br"          # portal publico (login)
APP = "https://sislog.sistemas.go.gov.br"    # aplicacao interna (sessao)
CRED = os.environ.get("SISLOG_CRED", os.path.expanduser("~/sislog-work/.cred.json"))



def _config():
    """Campos da skill gravados pelo bootstrap em .cred.json ({} se ainda nao houver)."""
    try:
        with open(CRED, encoding="utf-8-sig") as f:
            return json.load(f)
    except (OSError, ValueError):
        return {}


def _campo(c, k):
    v = c.get(k)
    return None if v in (None, "", "PREENCHER") else str(v)


_CFG = _config()
PERFIL_PADRAO = _campo(_CFG, "perfil")              # 957 Agente de Contratacao, 731 Agente de Contratacao Direta
ORGAO_PADRAO = _campo(_CFG, "orgao")
UNIDADE_PADRAO = _campo(_CFG, "unidade")
UNIDADE_ASSINATURA = _campo(_CFG, "unidade_assinatura")  # unidade SEI de disponibilizacao para assinatura
PESSOA_USUARIO = _campo(_CFG, "pessoa")             # idPessoa do usuario para EnviarAssinaturaSei
CONTRATACAO_TESTE = _campo(_CFG, "contratacao_teste")  # unica para experimentos (None = perguntar)

# Tipos de documento interno (origemDocumento=DOCUMENTO_INTERNO) mais usados.
TIPOS = {"DOD": 9, "ETP": 41, "TR": 2, "ETPS": 14, "ORCAMENTO_ESTIMADO": 10, "PORTARIA": 3,
         "PARECER_JURIDICO": 31, "SOLICITACAO_ANALISE_JURIDICA": 39, "RECOMENDACAO_DILIGENCIA": 78,
         "RETORNO_DILIGENCIA": 79, "ATO_AUTORIZA_CD": 92, "MINUTA_TERMO_HOMOLOGACAO_CD": 83,
         "MINUTA_EDITAL": 42, "MINUTA_ARP": 91, "MINUTA_CONTRATUAL": 4, "MAPA_RISCOS": 76}
# Tipos de documento externo (origemDocumento=DOCUMENTO_EXTERNO) mais usados.
TIPOS_EXTERNOS = {"EVIDENCIA_ORCAMENTO": 22, "EVIDENCIA_ETP": 23, "ANEXO": 120, "ANEXO_TR": 57,
                  "PLANILHA": 133, "PLANILHA_CUSTOS_SERVICOS": 49, "JUSTIFICATIVA": 139, "DESPACHO": 126,
                  "OFICIO": 136, "CERTIDAO": 145, "PROPOSTA_CONTRATADA": 116, "PROPOSTA_MELHOR_COLOCADO": 70,
                  "PROPOSTA_VENCEDOR": 106, "TERMO_CONTRATO": 6, "ATO_AUTORIZA_CD": 167,
                  "INDICACAO_ORCAMENTARIA": 117}
# Classe da linha na tabela de documentos -> status.
CLASSES_LINHA = {"linhaD": "Em Digitacao", "linhaF": "Fechado", "linhaA": "Gerado no Sei", "linhaR": "Reaberto",
                 "linhaC": "Cancelado no Sei", "linhaB": "Cancelado", "linhaP": "Publico", "linhaX": "Privado",
                 "linhaE": "Arquivo Excluido no Sei"}
# Telas de configuracao (ResultadoRenderTelaHtml).
TELAS = {"documentos": 1, "tramitacao": 12, "marcadores": 13, "credenciamento": 11, "propostas": 3,
         "habilitacao": 6, "diligencia": 34, "encerramento": 8, "status_item": 9, "dados": 1000,
         "itens_orcamento": 1001, "funcoes_essenciais": 1003, "docs_adicionais": 1004, "status": 1005}

UA = "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"
AJAX = {"X-Requested-With": "XMLHttpRequest"}


class CredenciaisInvalidas(RuntimeError):
    """Credenciais ausentes, com senha PREENCHER ou recusadas pelo SISLOG."""


class RedeIndisponivel(RuntimeError):
    """Sem conexao com o SISLOG: queda de conexao ou bloqueio do firewall (403/429/5xx)."""


class RespostaInesperada(RuntimeError):
    """O login respondeu algo que nao e do SISLOG. Nao repetir o login: relatar ao usuario."""


class SemPermissao(RuntimeError):
    """Editor de documento em digitacao criado por outra pessoa: conteudo inacessivel ate fechar/compartilhar."""


class DocumentoNaoFechado(RuntimeError):
    """viewdoc so renderiza documentos fechados."""


def _ler_credenciais(arquivo=None):
    arquivo = arquivo or CRED
    if not os.path.exists(arquivo):
        raise CredenciaisInvalidas("arquivo de credenciais nao encontrado: %s" % arquivo)
    with open(arquivo, encoding="utf-8-sig") as f:
        c = json.load(f)
    if not c.get("usuario") or not c.get("senha") or c.get("senha") == "PREENCHER":
        raise CredenciaisInvalidas("usuario/senha nao preenchidos na skill")
    return c["usuario"], c["senha"]


def parse_json(texto):
    """Controllers devolvem JSON dentro de JSON (string). Decodifica ate virar dict/list."""
    v = texto
    for _ in range(3):
        try:
            v = json.loads(v)
        except (ValueError, TypeError):
            return {"Sucesso": None, "Raw": texto} if isinstance(v, str) else v
        if not isinstance(v, str):
            return v
    return v


def texto(h):
    """Texto legivel de um HTML (quebras em p/div/tr/li/h*/table/br)."""
    t = re.sub(r"<(script|style)\b.*?</\1>", " ", h or "", flags=re.S | re.I)
    t = re.sub(r"<br\s*/?>", "\n", t, flags=re.I)
    t = re.sub(r"</(p|div|tr|li|h[1-6]|table|td|th)>", "\n", t, flags=re.I)
    t = re.sub(r"<[^>]+>", " ", t)
    t = html_mod.unescape(t)
    t = re.sub(r"[ \t\xa0]+", " ", t)
    return re.sub(r"\n\s*\n+", "\n", t).strip()


def _limpar(td):
    return " ".join(html_mod.unescape(re.sub(r"<[^>]+>", " ", td)).split())


def campos_form(h, form_id):
    """Campos (nome -> valor) de um <form id=...>: hidden/text com value, selects com a opcao marcada."""
    m = re.search(r'<form[^>]*id="%s"[^>]*>' % re.escape(form_id), h)
    seg = h[m.start(): h.find("</form>", m.start())] if m else h
    out = {}
    for mm in re.finditer(r"<(input|select|textarea)\b[^>]*>", seg):
        tag = mm.group(0)
        n = re.search(r'name="([^"]+)"', tag)
        if not n:
            continue
        ty = (re.search(r'type="([^"]*)"', tag) or [None, "text"])[1]
        if ty in ("file", "submit", "button"):
            continue
        if mm.group(1) == "select":
            fim = seg.find("</select>", mm.start())
            o = re.search(r'<option[^>]*selected[^>]*value="([^"]*)"', seg[mm.start():fim])
            out[n.group(1)] = html_mod.unescape(o.group(1)) if o else ""
            continue
        if ty in ("checkbox", "radio") and "checked" not in tag:
            continue
        v = re.search(r'value="([^"]*)"', tag)
        out[n.group(1)] = html_mod.unescape(v.group(1)) if v else ""
    return out


class SISLOG:
    def __init__(self, usuario=None, senha=None, arquivo_cred=None):
        if not usuario or not senha:
            usuario, senha = _ler_credenciais(arquivo_cred)
        self.usuario = usuario
        self.senha = senha
        self.s = requests.Session()
        self.s.headers.update({"User-Agent": UA})
        self.logado = False
        self.perfil = None
        self.unidade = None
        self.inicio = ""

    # ---------- sessao ----------
    def _aquecer(self, urls, tentativas=4):
        """Abre uma conexao por host antes do login (fica no pool). Da nuvem o firewall derruba parte das
        conexoes novas; repete so este GET, que e idempotente."""
        for u in urls:
            for i in range(tentativas):
                try:
                    self.s.get(u, timeout=30)
                    break
                except requests.exceptions.RequestException as e:
                    if i == tentativas - 1:
                        raise RedeIndisponivel("sem conexao com %s: %s" % (u, e))
                    time.sleep(1.5)

    def login(self):
        """POST /Login/Logar (AJAX) -> controlportal cria cookies login + sislog.session.
        O POST nao e repetido: so ele pode contar como tentativa de senha."""
        self._aquecer([PORTAL + "/", APP + "/"])
        try:
            r = self.s.post(PORTAL + "/Login/Logar", data={"Login": self.usuario, "Senha": self.senha},
                            headers=AJAX, timeout=60)
        except requests.exceptions.RequestException as e:
            raise RedeIndisponivel("conexao caiu durante o login: %s" % e)
        if r.status_code in (403, 429) or r.status_code >= 500:
            raise RedeIndisponivel("login: HTTP %s (bloqueio ou indisponibilidade)" % r.status_code)
        r.raise_for_status()
        j = parse_json(r.text)
        if not isinstance(j, dict) or "sucesso" not in j:
            raise RespostaInesperada("login: resposta inesperada (nao e JSON do SISLOG)")
        if not j.get("sucesso"):
            raise CredenciaisInvalidas("Login recusado: %s %s" % (j.get("mensagem"), j.get("inconsistencias") or ""))
        r2 = self.s.get(j["urlRetorno"], allow_redirects=False, timeout=60)
        if r2.status_code not in (302, 303):
            raise RuntimeError("controlportal nao redirecionou: %s" % r2.status_code)
        # OBRIGATORIO: InicioIntranet inicializa o estado da sessao (pular = proximo POST da 503).
        ri = self.s.get(APP + "/Principal/InicioIntranet", timeout=120)
        ri.raise_for_status()
        self.inicio = ri.text
        self.logado = True
        return True

    def selecionar_orgao_perfil(self, id_orgao=None, codigo_perfil=None, id_unidade=None):
        """POST SelecionarOrgao + POST InicioAposSelecionarOrgao (maquina de estados do framework).
        Sem argumentos, usa orgao, perfil e unidade da configuracao."""
        id_orgao, codigo_perfil, id_unidade = (id_orgao or ORGAO_PADRAO, codigo_perfil or PERFIL_PADRAO,
                                               id_unidade or UNIDADE_PADRAO)
        falta = [n for n, v in (("orgao", id_orgao), ("perfil", codigo_perfil), ("unidade", id_unidade)) if not v]
        if falta:
            raise CredenciaisInvalidas("campos nao preenchidos na skill: %s" % ", ".join(falta))
        if not self.logado:
            self.login()
        r = self.s.post(APP + "/Principal/SelecionarOrgao", headers=AJAX, timeout=60,
                        data={"idOrgao": id_orgao, "codigoPerfil": codigo_perfil, "idUnidade": id_unidade})
        j = parse_json(r.text)
        if not j.get("Sucesso"):
            raise RuntimeError("SelecionarOrgao falhou: %s" % j)
        self._post("/Principal/InicioAposSelecionarOrgao", timeout=120)
        self.perfil, self.unidade = codigo_perfil, id_unidade
        return True

    def opcoes_acesso(self):
        """Opcoes de <select> da tela inicial pos-login (orgao, perfil, unidade), para o primeiro uso:
        {nome_ou_id_do_select: [(valor, rotulo), ...]}. Vazio = ler self.inicio (HTML da tela)."""
        if not self.logado:
            self.login()
        out = {}
        for m in re.finditer(r"<select([^>]*)>(.*?)</select>", self.inicio, re.S):
            nome = re.search(r'(?:name|id)="([^"]+)"', m.group(1))
            ops = [(v, _limpar(r)) for v, r in re.findall(r'<option[^>]*value="([^"]*)"[^>]*>(.*?)</option>', m.group(2), re.S)
                   if v.strip()]
            if ops:
                out[nome.group(1) if nome else "select%d" % len(out)] = ops
        return out

    def conectar(self):
        """login + orgao, perfil e unidade da configuracao em uma chamada (sem eles, nem tenta o login)."""
        falta = [n for n, v in (("orgao", ORGAO_PADRAO), ("perfil", PERFIL_PADRAO), ("unidade", UNIDADE_PADRAO)) if not v]
        if falta:
            raise CredenciaisInvalidas("campos nao preenchidos na skill: %s" % ", ".join(falta))
        self.login()
        self.selecionar_orgao_perfil()
        return self

    def _post(self, path, data=None, timeout=120, files=None):
        """POST padrao do framework (menus e grades carregam por POST; GET em tela interna da 503).
        Corpo vazio vai como data="" (sem Content-Length o IIS responde 411)."""
        hd = dict(AJAX)
        if files is None:
            hd["Content-Type"] = "application/x-www-form-urlencoded; charset=UTF-8"
            data = "" if data is None else data
        r = self.s.post(APP + path, data=data, files=files, headers=hd, timeout=timeout)
        r.raise_for_status()
        return r

    def _json(self, path, data=None, timeout=120):
        return parse_json(self._post(path, data, timeout).text)

    # ---------- consultas ----------
    def _params_filtro(self, **kw):
        p = {"idOrgao": "", "idUnidade": "", "numeroLicitacao": "", "numeroProcesso": "", "sequencial": "",
             "idModalidade": "", "status": "", "acessos": "", "descricaoObjeto": "", "palavraChave": "",
             "idPessoaAdicionadaEquipe": "", "idMarcador": "", "dataInicioTramite": "", "dataFimTramite": ""}
        p.update({k: v for k, v in kw.items() if v})
        return p

    def filtrar_processos(self, **kw):
        """POST /TramitacaoProcesso/FiltrarListagem. SEM filtro devolve TODAS as contratacoes (~47 MB):
        sempre filtrar (numeroProcesso = numero SEI; nao ha filtro por Id de contratacao)."""
        p = self._params_filtro(**kw)
        if not any(p.values()):
            raise ValueError("filtrar_processos sem filtro e proibido (resposta de dezenas de MB)")
        jv = self._json("/TramitacaoProcesso/ValidaFiltrarListagem", p)
        if not jv.get("Sucesso"):
            raise RuntimeError("ValidaFiltrarListagem: %s" % jv)
        h = self._post("/TramitacaoProcesso/FiltrarListagem", p, timeout=300).text
        achados = {m.group(1): m.group(2) for m in re.finditer(r"editprocess\((\d+),\s*'([A-Z_]+)'", h)}
        return [{"id": k, "tipo": v} for k, v in achados.items()]

    def abrir_contratacao(self, id_contratacao):
        """POST /CadastroLicitacao/Editar com objetoGrid -> HTML completo da contratacao (~1 MB)."""
        return self._post("/CadastroLicitacao/Editar", {"objetoGrid": json.dumps({"Id": str(id_contratacao)})}, timeout=300).text

    @staticmethod
    def dados_contratacao(h):
        """Painel 'Informacoes' (Numero da Contratacao, Sequencial/Ano, Resumo do Objeto, Modalidade, Orgao,
        Processo [SEI], Contratacao no PNCP, Status Contratacao)."""
        m = re.search(r"Informações(.*?)(?:Configuração|Seleção de Fornecedor)", h, re.S)
        if not m:
            return {}
        seg = html_mod.unescape(re.sub(r"<[^>]+>", "\n", m.group(1)))
        seg = re.sub(r"[ \t]+", " ", seg)
        dados = {}
        for linha in re.finditer(r"([\wÀ-Ý /]+):\s*\n(.+)", seg):
            v = " ".join(linha.group(2).split())
            if v:
                dados[linha.group(1).strip()] = v
        return dados

    @staticmethod
    def token_novo_documento(h):
        """Token longo 'd' da funcao onclick_btnNovoDocumento (o token curto de IdCripto da 503)."""
        i = h.find("var onclick_btnNovoDocumento")
        m = re.search(r'"d"\s*:\s*"([^"]+)"', h[i:i + 8000]) if i >= 0 else None
        if not m:
            raise RuntimeError("token do novo documento nao encontrado na pagina da contratacao")
        return m.group(1)

    @staticmethod
    def documentos_contratacao(h):
        """Tabela #tblListaDocumentos -> lista de dicts: id, classe, status, data, tipo, descricao, criado_por,
        alterado_por, publico, sigiloso, pncp, token_view, token_edit."""
        out = []
        for m in re.finditer(r'<tr data-trid="(\d+)"[^>]*class="([^"]*)"[^>]*>(.*?)</tr>', h, re.S):
            tid, cls, row = m.group(1), m.group(2).strip(), m.group(3)
            tds = re.findall(r"<td[^>]*>(.*?)</td>", row, re.S)
            tx = [_limpar(td) for td in tds]
            st = _limpar(re.sub(r"<button.*?</button>", "", tds[3], flags=re.S)) if len(tds) > 3 else ""
            ms = re.match(r"(\d{2}/\d{2}/\d{4} \d{2}:\d{2}:\d{2}) - (.*)", st)
            cp = re.search(r"Criado por:</b>\s*([^<]+)", tds[3]) if len(tds) > 3 else None
            ap = re.search(r"feita por:</b>\s*([^<]+)", tds[3]) if len(tds) > 3 else None
            tv = re.search(r"/pcg/viewdoc\?d=([A-Za-z0-9+/=%]+)", row)
            te = re.search(r"/pcg/editdoc\?d=([A-Za-z0-9+/=%]+)", row)
            out.append({"id": tid, "classe": cls, "status": ms.group(2).strip() if ms else (st or CLASSES_LINHA.get(cls, "")),
                        "data": ms.group(1) if ms else "", "tipo": tx[1] if len(tx) > 1 else "",
                        "descricao": tx[2] if len(tx) > 2 else "",
                        "criado_por": html_mod.unescape(cp.group(1)).strip() if cp else "",
                        "alterado_por": html_mod.unescape(ap.group(1)).strip() if ap else "",
                        "publico": (tx[4] if len(tx) > 4 else "") == "Sim", "sigiloso": (tx[5] if len(tx) > 5 else "") == "Sim",
                        "pncp": (tx[6] if len(tx) > 6 else "") == "Sim",
                        "token_view": tv.group(1) if tv else None, "token_edit": te.group(1) if te else None})
        return out

    def tela(self, id_contratacao, pagina):
        """Abas de configuracao: POST ResultadoRenderTelaHtml -> HTML da aba (pagina = numero ou chave de TELAS)."""
        pg = TELAS.get(pagina, pagina)
        j = self._json("/CadastroLicitacao/ResultadoRenderTelaHtml",
                       {"pagina": str(pg), "idOfertaCompra": str(id_contratacao), "idItemLote": ""}, timeout=300)
        m = j.get("Mensagem") if isinstance(j, dict) else j
        if isinstance(m, str) and m.lstrip().startswith('"'):   # HTML vem como string JSON dentro do JSON
            m = json.loads(m)
        return m

    def resumo_configuracao(self, id_contratacao):
        """Modalidade e amparo legal (tela 1000), valor total solicitado (1001) e equipe (1003)."""
        d = self.tela(id_contratacao, 1000)
        sel = lambda nome: (lambda m: _limpar(m.group(1)) if m else None)(
            re.search(r'name="%s"[^>]*>.*?<option[^>]*selected[^>]*>(.*?)</option>' % re.escape(nome), d, re.S))
        it = texto(self.tela(id_contratacao, 1001))
        vt = re.search(r"Valor Total Solicitado:\s*(R\$\s*[\d.,]+)", it)
        eq = self.tela(id_contratacao, 1003)
        nomes = re.findall(r'MembrosEquipeOfertaCompra\[\d+\]\.PessoaFisica\.NomePessoa"[^>]*value="([^"]*)"', eq)
        return {"modalidade": sel("ModalidadeLicitacao.Id"), "amparo_legal": sel("LeiLicitacao.Id"),
                "valor_total_solicitado": vt.group(1) if vt else None,
                "equipe": [html_mod.unescape(n) for n in nomes], "sem_equipe": "Nenhum membro adicionado" in eq}

    # ---------- leitura de documentos ----------
    def ler_documento(self, token):
        """GET /pcg/viewdoc?d=<token> (so documentos FECHADOS). -> ("html", str) ou ("pdf", bytes)."""
        r = self.s.get(APP + "/pcg/viewdoc", params={"d": token}, timeout=300)
        ct = r.headers.get("Content-Type", "")
        if "pdf" in ct:
            return "pdf", r.content
        t = r.text.strip()
        if len(t) < 600 and t.startswith("Documento"):   # "Documento Nao esta fechado!" / "Documento Esta cancelado!"
            raise DocumentoNaoFechado(t)
        return "html", r.text

    def ler_documentos(self, h, ids=None, destino=None):
        """viewdoc de todos os documentos fechados da contratacao (ou so dos ids). Grava <id>.html/.pdf em
        destino e devolve lista: id, tipo, descricao, status, formato, arquivo, texto (so HTML)."""
        destino = os.path.expanduser(destino or "~/sislog-work/docs")
        os.makedirs(destino, exist_ok=True)
        out = []
        for d in self.documentos_contratacao(h):
            if ids and d["id"] not in {str(i) for i in ids}:
                continue
            if not d["token_view"] or d["classe"] in ("linhaD", "linhaC", "linhaB", "linhaE"):
                out.append(dict(d, formato=None, arquivo=None, texto=None))
                continue
            try:
                fmt, conteudo = self.ler_documento(d["token_view"])
            except DocumentoNaoFechado:
                out.append(dict(d, formato=None, arquivo=None, texto=None))
                continue
            arq = os.path.join(destino, "%s.%s" % (d["id"], fmt))
            with open(arq, "wb" if fmt == "pdf" else "w", **({} if fmt == "pdf" else {"encoding": "utf-8"})) as f:
                f.write(conteudo)
            out.append(dict(d, formato=fmt, arquivo=arq, texto=texto(conteudo) if fmt == "html" else None))
        return out

    def html_para_pdf(self, html_doc, arquivo_pdf):
        """Prepara o HTML do viewdoc (imagens relativas embutidas, scripts removidos, acentos como entidades) e converte com
        soffice --headless em ~/sislog-work (nunca em pasta conectada). Devolve o caminho do PDF."""
        import base64
        import subprocess
        def emb(m):
            src = m.group(1)
            if src.startswith("/"):
                r = self.s.get(APP + src, timeout=120)
                if r.ok:
                    return 'src="data:%s;base64,%s"' % (r.headers.get("Content-Type", "image/png").split(";")[0],
                                                       base64.b64encode(r.content).decode())
            return m.group(0)
        h = re.sub(r"<script\b.*?</script>", "", html_doc, flags=re.S | re.I)
        h = re.sub(r'src="(/[^"]+)"', emb, h)
        # O LibreOffice le o fragmento como latin-1 mesmo com meta charset (testado 27/10/2026): gravar
        # tudo em ASCII, com os acentos como entidades numericas, resolve em qualquer caso.
        h = h.encode("ascii", "xmlcharrefreplace").decode("ascii")
        base = os.path.splitext(os.path.abspath(os.path.expanduser(arquivo_pdf)))[0]
        with open(base + ".html", "w", encoding="ascii") as f:
            f.write(h)
        subprocess.run(["soffice", "--headless", "--convert-to", "pdf:writer_web_pdf_Export", "--outdir",
                        os.path.dirname(base), base + ".html"], check=True, capture_output=True, timeout=300)
        return base + ".pdf"

    # ---------- criacao de documentos ----------
    def tipos_documento(self, origem="DOCUMENTO_INTERNO"):
        """Tipos disponiveis: lista de (Id, descricao). origem: DOCUMENTO_INTERNO | DOCUMENTO_EXTERNO."""
        j = self._json("/DocumentoGeral/BuscarTiposDocumentos",
                       {"origemDocumento": origem, "tipoUsoDocumentoGeral": "TIPO_USO_CONTRATACAO"})
        return [(t["Id"], t["DescTipoDocumento"]) for t in j]

    def _form_novo(self, h_contratacao):
        """NovoDocumento (token longo) + Novo -> campos do formularioPadrao (IdCripto, IdLicitacaoVinculada...)."""
        j = self._json("/CadastroLicitacao/NovoDocumento", {"d": self.token_novo_documento(h_contratacao)})
        if not j.get("Sucesso"):
            raise RuntimeError("NovoDocumento: %s" % j)
        f = self._post("/DocumentoGeral/Novo").text
        return campos_form(f, "formularioPadrao"), f

    def _id_cadastrado(self):
        j = self._json("/DocumentoGeral/BuscarIdCadastrado")
        return j.get("Id") if isinstance(j, dict) else j

    def novo_documento(self, h_contratacao, tipo, descricao, modo="tags"):
        """Cria documento interno na arvore da contratacao. modo: "tags" (modelo padrao com tags substituidas),
        "padrao" (modelo sem tags) ou "branco" (sem secoes; obrigatorio para tipo sem modelo, ex. Mapa de Riscos).
        -> id do novo documento (status "Em Digitacao")."""
        campos, _ = self._form_novo(h_contratacao)
        campos.update({"Id": "Novo", "DescDocumentoGeral": descricao, "OrigemDocumento": "DOCUMENTO_INTERNO",
                       "TipoDocumento.Id": str(tipo), "fluxo": "Novo"})
        ep = {"tags": "SalvarComDocPadraoComTags", "padrao": "SalvarComDocPadrao", "branco": "SalvarPadraoContinuar"}[modo]
        j = self._json("/DocumentoGeral/" + ep, campos, timeout=300)
        if not j.get("Sucesso"):
            raise RuntimeError("%s: %s" % (ep, j.get("Mensagem") or j))
        return self._id_cadastrado()

    def anexar_externo(self, h_contratacao, caminho, tipo, descricao):
        """Documento externo (PDF etc., ate ~99 MB): upload + vinculo + SalvarPadraoContinuar.
        Nasce "Fechado"; o viewdoc devolve o arquivo. -> id do documento."""
        campos, _ = self._form_novo(h_contratacao)
        with open(os.path.expanduser(caminho), "rb") as fh:
            r = self._post("/DocumentoGeral/UploadArquivoExterno", timeout=600,
                           files={"arquivos": (os.path.basename(caminho), fh)})
        up = r.text
        try:
            interno = json.loads(up)        # a string JSON interna e o que ListaArquivos espera
        except ValueError:
            interno = up
        if not isinstance(interno, str):
            interno = json.dumps(interno)
        lista = self._post("/DocumentoGeral/ListaArquivos",
                           {"conteudo": interno, "nomePropriedade": "ArquivoAnexoExterno"}).text
        anexos = {html_mod.unescape(n): html_mod.unescape(v) for n, v in
                  re.findall(r'<input[^>]*name="([^"]+)"[^>]*value="([^"]*)"', lista)}
        if not any(k.startswith("ArquivoAnexoExterno[") for k in anexos):
            raise RuntimeError("ListaArquivos nao devolveu os inputs do anexo: %s" % lista[:300])
        campos.update(anexos)
        campos.update({"Id": "Novo", "DescDocumentoGeral": descricao, "OrigemDocumento": "DOCUMENTO_EXTERNO",
                       "TipoDocumento.Id": str(tipo), "fluxo": "Novo"})
        j = self._json("/DocumentoGeral/SalvarPadraoContinuar", campos, timeout=600)
        if not j.get("Sucesso"):
            raise RuntimeError("SalvarPadraoContinuar (externo): %s" % (j.get("Mensagem") or j))
        return self._id_cadastrado()

    # ---------- editor e secoes ----------
    def editar(self, id_documento):
        """POST /DocumentoGeral/Editar -> dict: id, cripto, descricao, tipo_id, tipo, secoes (lista de dicts:
        idx, id, titulo, html, ordem, liberada, titulo_visivel), html da pagina."""
        e = self._post("/DocumentoGeral/Editar", {"objetoGrid": json.dumps({"Id": str(id_documento)})}, timeout=300).text
        if "não possui permissão" in e:
            raise SemPermissao("documento %s: em digitacao por outra pessoa (sem acesso ao conteudo)" % id_documento)
        val = lambda nome: (lambda m: html_mod.unescape(m.group(1)) if m else None)(
            re.search(r'name="%s"[^>]*value="([^"]*)"' % re.escape(nome), e))
        secoes = {}
        for m in re.finditer(r'name="SessaoDocumentoGerals\[(\d+)\]\.(\w+)"[^>]*value="([^"]*)"', e):
            secoes.setdefault(int(m.group(1)), {})[m.group(2)] = html_mod.unescape(m.group(3))
        lista = []
        for k in sorted(secoes):
            x = secoes[k]
            lista.append({"idx": k, "id": x.get("Id"), "titulo": x.get("DescTituloSessao", ""),
                          "html": x.get("DescSessaoDocumento", ""), "ordem": int(x.get("NumrOrdenacaoSessao") or 0),
                          "liberada": x.get("IndiLiberadoEdicao") == "SIM",
                          "titulo_visivel": x.get("IndiTituloVisivel") == "SIM"})
        lista.sort(key=lambda d: (d["ordem"], d["idx"]))
        return {"id": str(id_documento), "cripto": val("IdCripto"), "descricao": val("DescDocumentoGeral"),
                "tipo_id": val("TipoDocumento.Id"), "tipo": val("TipoDocumento.DescTipoDocumento"),
                "secoes": lista, "html": e}

    def _ok(self, j, ctx):
        if not isinstance(j, dict) or not j.get("Sucesso"):
            raise RuntimeError("%s: %s" % (ctx, (j.get("Mensagem") if isinstance(j, dict) else j)))
        return j

    def adicionar_secao(self, id_documento, titulo, html, ordem, titulo_visivel=True, liberar=True):
        """Nova secao. Ordens devem ser unicas no documento (empate = posicao imprevisivel)."""
        return self._ok(self._json("/DocumentoGeral/AdicionarSessao", {
            "idDocumento": str(id_documento), "tituloSessaoNova": titulo, "ordenacaoSessaoNova": str(ordem),
            "liberarEdicao": "SIM" if liberar else "NAO", "descricaoSessaoNova": html,
            "tituloVisivel": "SIM" if titulo_visivel else "NAO"}, timeout=240), "AdicionarSessao")

    def alterar_secao(self, id_documento, secao, html=None, titulo=None, ordem=None, titulo_visivel=None):
        """Altera uma secao (dict de editar()): reenvia o HTML inteiro; serve tambem para reordenar/renomear.
        Secao travada (liberada=False) devolve "A secao nao e liberada para edicao." -> substituir_secao."""
        return self._ok(self._json("/DocumentoGeral/AlterarSessao", {
            "idDocumento": str(id_documento), "idSessaoDocumentoEdicao": str(secao["id"]),
            "tituloSessaoNova": secao["titulo"] if titulo is None else titulo,
            "ordenacaoSessaoNova": str(secao["ordem"] if ordem is None else ordem), "liberarEdicao": "SIM",
            "descricaoSessaoNova": secao["html"] if html is None else html,
            "tituloVisivel": "SIM" if (secao["titulo_visivel"] if titulo_visivel is None else titulo_visivel) else "NAO"},
            timeout=240), "AlterarSessao")

    def remover_secao(self, id_documento, id_secao):
        return self._ok(self._json("/DocumentoGeral/RemoverSessao",
                                   {"idDocumento": str(id_documento), "idSessaoDocumentoEdicao": str(id_secao)},
                                   timeout=240), "RemoverSessao")

    def substituir_secao(self, id_documento, secao, html, titulo=None, ordem=None, titulo_visivel=None):
        """Contorno para secao travada: cria uma nova igual (editavel) na mesma ordem e remove a original."""
        self.adicionar_secao(id_documento, secao["titulo"] if titulo is None else titulo, html,
                             secao["ordem"] if ordem is None else ordem,
                             secao["titulo_visivel"] if titulo_visivel is None else titulo_visivel)
        return self.remover_secao(id_documento, secao["id"])

    def salvar_descricao(self, id_documento, descricao):
        """'Alterar Descricao' do editor -> POST /DocumentoGeral/SalvarDados (mapeado; nao executado)."""
        return self._json("/DocumentoGeral/SalvarDados", {"Id": str(id_documento), "DescDocumentoGeral": descricao})

    # ---------- ciclo de assinatura via SEI ----------
    def fechar_documento(self, id_documento):
        return self._ok(self._json("/DocumentoGeral/FecharDocumento", {"idDocumentoGeral": str(id_documento)}, timeout=240), "FecharDocumento")

    def reabrir_documento(self, id_documento):
        """POST /DocumentoGeral/ReabrirDocumento -> status "Reaberto" (deixa de ser publico; viewdoc continua abrindo)."""
        return self._json("/DocumentoGeral/ReabrirDocumento", {"idDocumentoGeral": str(id_documento)}, timeout=240)

    def enviar_sei(self, id_documento):
        """'Enviar p/ o Sei' (gera espelho no SEI). Status vira "Gerado no Sei"."""
        return self._ok(self._json("/DocumentoGeral/SalvarArquivoSei",
                                   {"idDocumentoGeral": str(id_documento), "idEmendaVinculada": "",
                                    "idBeneficiarioVinculado": "", "veioEmenda": "false"}, timeout=300), "SalvarArquivoSei")

    def enviar_assinatura_sei(self, id_documento, id_unidade=None, id_pessoa=None, ordem=""):
        """Disponibiliza o doc para assinatura no SEI (unidade + pessoa; padrao: o proprio usuario, pela
        configuracao). O doc entra no bloco "SISLOG - BLOCO DE ASSINATURA CONTRATACAO - <unidade>"."""
        id_unidade, id_pessoa = id_unidade or UNIDADE_ASSINATURA, id_pessoa or PESSOA_USUARIO
        if not id_unidade or not id_pessoa:
            raise RuntimeError("unidade de assinatura ou pessoa nao informadas nem configuradas na skill")
        return self._ok(self._json("/DocumentoGeral/EnviarAssinaturaSei",
                                   {"idDocumentoGeral": str(id_documento), "idUnidadeDisponibilizar": str(id_unidade),
                                    "idPessoa": str(id_pessoa), "ordemAssinatura": ordem}, timeout=240), "EnviarAssinaturaSei")

    def consultar_assinaturas(self, id_documento):
        """'Verificar Assinaturas' -> lista de (nome, data) (data vazia = pendente)."""
        h = self._post("/DocumentoGeral/ConsultarAssinaturasBlocoPorIdDocumentoGeral",
                       {"idDocumentoGeral": str(id_documento)}).text
        rows = [[_limpar(td) for td in re.findall(r"<td[^>]*>(.*?)</td>", tr, re.S)]
                for tr in re.findall(r"<tr[^>]*>(.*?)</tr>", h, re.S)]
        return [(r[1], r[2] if len(r) > 2 else "") for r in rows if len(r) >= 2 and r[1]]

    def cancelar_sei(self, id_documento, motivo):
        """'Cancelar no Sei': o registro fica no SISLOG (sem acoes) e o no do SEI vira "Documento Cancelado" com o motivo."""
        if not motivo:
            raise ValueError("motivo obrigatorio")
        return self._ok(self._json("/DocumentoGeral/CancelarArquivoSei",
                                   {"idDocumentoGeral": str(id_documento), "motivoCancelamentoSei": motivo}, timeout=240), "CancelarArquivoSei")

    def buscar_servidor(self, termo, qnt_max=10):
        """Autocomplete de signatario - termo SEM acentos ("Nome Completo Do Servidor")."""
        return self._json("/DocumentoGeral/ListarServidorAtivo", {"termo": termo, "qntMax": str(qnt_max)})

    def listar_unidade_envio(self, termo, qnt_max=10):
        """Autocomplete da unidade SEI de envio (codigo ou sigla)."""
        return self._json("/DocumentoGeral/ListarUnidadeEnvio", {"termo": termo, "qntMax": str(qnt_max)})

    def excluir_documento(self, id_cripto):
        """Exclui documento nao fechado (ou fechado sem assinatura): some da tabela. id_cripto = token_edit da
        linha (= IdCripto do editor)."""
        return self._ok(self._json("/DocumentoGeral/ExcluirDocumento", {"idCripto": id_cripto}, timeout=240), "ExcluirDocumento")


# ---------- linha de comando: subcomandos de LEITURA ----------
def _cli(argv):
    import argparse
    ap = argparse.ArgumentParser(prog="sislog.py", description="Subcomandos de LEITURA; sem argumentos ou so com o Id, teste de fumaca. "
                                 "Na tela sai o resumo; o resultado completo fica em arquivo na pasta de trabalho.")
    sub = ap.add_subparsers(dest="cmd")
    p = sub.add_parser("localizar", help="contratacoes de um processo SEI")
    p.add_argument("processo")
    p = sub.add_parser("contratacao", help="painel e tabela de documentos")
    p.add_argument("id")
    p.add_argument("--config", action="store_true", help="inclui modalidade, amparo legal, valor solicitado e equipe")
    p = sub.add_parser("ler", help="baixa os documentos fechados (todos ou --ids) e extrai o texto")
    p.add_argument("id")
    p.add_argument("--ids", help="ids de documento separados por virgula")
    sub.add_parser("acesso", help="so login: lista opcoes de orgao, perfil e unidade (primeiro uso)")
    for p in sub.choices.values():
        p.add_argument("--limite", type=int, default=80, help="linhas listadas na tela (padrao 80)")
    a = ap.parse_args(argv)
    if not a.cmd:
        ap.error("informe um subcomando (-h lista)")
    if a.cmd == "acesso":
        s = SISLOG()
        s.login()
        arq = os.path.join(os.path.dirname(os.path.abspath(__file__)), "inicio.html")
        with open(arq, "w", encoding="utf-8") as f:
            f.write(s.inicio)
        print("login OK | tela inicial ->", arq)
        ops = s.opcoes_acesso()
        for nome, lista in ops.items():
            print("%s:" % nome)
            for v, r in lista[:a.limite]:
                print("  %s | %s" % (v, r))
        if not ops:
            print("nenhum select na tela inicial: ler inicio.html")
        return
    s = SISLOG().conectar()
    print("perfil", s.perfil, "| unidade", s.unidade)
    if a.cmd == "localizar":
        achados = s.filtrar_processos(numeroProcesso=re.sub(r"\D", "", a.processo))
        print("contratacoes: %d" % len(achados))
        for c in achados[:a.limite]:
            print("  %s | %s" % (c["id"], c["tipo"]))
        return
    pasta = os.path.join(os.path.dirname(os.path.abspath(__file__)), str(a.id))
    try:
        h = s.abrir_contratacao(a.id)
    except requests.exceptions.HTTPError as e:   # Id inexistente responde 503, com a sessao valida
        raise RuntimeError("contratacao %s nao abriu (HTTP %s): Id inexistente ou sem acesso neste perfil" % (a.id, e.response.status_code))
    dados = s.dados_contratacao(h)
    if not dados:
        raise RuntimeError("contratacao %s abriu sem o painel Informacoes" % a.id)
    os.makedirs(pasta, exist_ok=True)
    for k, v in dados.items():
        print("%s: %s" % (k, v))
    if a.cmd == "contratacao":
        docs = s.documentos_contratacao(h)
        saida = {"dados": dados, "documentos": docs}
        if a.config:
            saida["configuracao"] = s.resumo_configuracao(a.id)
            print("configuracao:", json.dumps(saida["configuracao"], ensure_ascii=False))
        arq = os.path.join(pasta, "contratacao.json")
        with open(arq, "w", encoding="utf-8") as f:
            json.dump(saida, f, ensure_ascii=False, indent=1)
        print("documentos: %d -> %s" % (len(docs), arq))
        for d in docs[:a.limite]:
            print("  %s | %s | %s | %s | %s" % (d["id"], d["status"], d["tipo"][:45], d["descricao"][:60], d["criado_por"]))
        if len(docs) > a.limite:
            print("  ... mais %d (ver contratacao.json ou --limite)" % (len(docs) - a.limite))
        return
    ids = [i.strip() for i in a.ids.split(",") if i.strip()] if a.ids else None
    lidos = s.ler_documentos(h, ids=ids, destino=os.path.join(pasta, "docs"))
    print("documentos: %d (%d lidos)" % (len(lidos), sum(1 for d in lidos if d["arquivo"])))
    for n, d in enumerate(lidos):
        if not d["arquivo"]:
            linha = "nao lido (%s)" % d["status"]
        elif d["texto"] is None:
            linha = d["arquivo"]
        else:
            txt = os.path.splitext(d["arquivo"])[0] + ".txt"
            with open(txt, "w", encoding="utf-8") as f:
                f.write(d["texto"])
            linha = "%s (%d caracteres)" % (txt, len(d["texto"]))
        if n < a.limite:
            print("  %s | %s | %s | %s" % (d["id"], d["tipo"][:45], d["descricao"][:50], linha))


if __name__ == "__main__":
    # sem argumentos ou so com o Id: teste de fumaca; com subcomando: leitura (_cli)
    import sys
    try:
        if len(sys.argv) > 1 and not sys.argv[1].isdigit():
            _cli(sys.argv[1:])
            sys.exit(0)
        s = SISLOG().conectar()
        print("login OK | perfil", s.perfil, "| unidade", s.unidade)
        if len(sys.argv) > 1:
            h = s.abrir_contratacao(sys.argv[1])
            print(json.dumps(s.dados_contratacao(h), ensure_ascii=False, indent=1))
            docs = s.documentos_contratacao(h)
            print("documentos:", len(docs))
            for d in docs[:5]:
                print(" ", d["id"], d["status"], "|", d["tipo"], "|", d["descricao"][:40], "|", d["criado_por"])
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
# === sislog.py END ===
```