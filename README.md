# Skills do Claude para contratações públicas em Goiás

Quatro skills que permitem ao Claude operar, por requisições HTTP em Python, os sistemas usados na fase preparatória e na instrução de contratações do Estado de Goiás.

| Skill | O que faz | Configuração |
|---|---|---|
| `sei-goias` | Pesquisa, lê e baixa processos do SEI Goiás; cria, preenche e assina documentos | usuário, senha, órgão e unidade |
| `sislog` | Lê contratações e documentos do SISLOG; cria e edita documentos; envia ao SEI e à assinatura | usuário, senha, órgão, perfil, unidades e signatário |
| `banco-de-precos` | Pesquisa de preços e cotações no Banco de Preços, com relatórios e memorial para o Orçamento Estimado | login e senha da conta |
| `pncp-precos` | Pesquisa de preços homologados no PNCP, com planilha de amostras e memorial | nenhuma |

## Instalação

Cada pasta é uma skill. Para instalar uma delas, compacte a pasta (por exemplo, `sei-goias.zip` com `sei-goias/SKILL.md` dentro) e envie-a na área de skills das configurações do Claude. Os scripts rodam no ambiente de execução de código do Claude e precisam de acesso de rede aos domínios dos sistemas (`sei.go.gov.br`, `sislog.go.gov.br`, `sislog.sistemas.go.gov.br`, `bancodeprecos.com.br`, `pncp.gov.br`).

## Primeiro uso

As skills que exigem login são publicadas com os campos de configuração em `PREENCHER`. No primeiro uso, o Claude faz algumas perguntas (usuário, senha e os dados de lotação necessários), testa o acesso com uma única tentativa de login e propõe a skill com os campos preenchidos; basta salvar o cartão da proposta.

Usuário e senha ficam gravados no texto da skill instalada na sua conta. Por isso, **não compartilhe a skill depois de configurada**: quem quiser usá-la deve instalar a versão deste repositório e fazer a própria configuração. Instalar uma versão nova por cima da configurada devolve os campos a `PREENCHER`, e o primeiro uso se repete.

## Atualização

As skills se atualizam pelo uso: quando o Claude aprende algo novo sobre a operação de um sistema, ou recebe do usuário uma instrução sobre o modo de operar, ele propõe a skill revisada ao fim da tarefa.

As skills `sei-goias` e `sislog` remetem a uma skill de redação oficial para o conteúdo dos documentos; ela não faz parte deste repositório e, sem ela, as skills funcionam normalmente.
