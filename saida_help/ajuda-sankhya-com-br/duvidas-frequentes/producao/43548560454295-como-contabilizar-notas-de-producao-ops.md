---
id: "43548560454295"
titulo: "Como contabilizar notas de produção (OPs) no Sankhya?"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/43548560454295-Como-contabilizar-notas-de-produ%C3%A7%C3%A3o-OPs-no-Sankhya"
trilha: "Dúvidas Frequentes > Produção"
atualizado_em: "2026-11-16T16:24:49Z"
rotulos: ["Agendamento", "Contabilização", "Artigo criado KCS", "Produção - KCS", "notas de produção"]
---

# Como contabilizar notas de produção (OPs) no Sankhya?

Ao apontar uma Ordem de Produção, o sistema gera notas de produção com o consumo das matérias-primas e a entrada do produto acabado (PA). Quando essas notas não aparecem nos lançamentos contábeis, o problema costuma estar na configuração da TOP utilizada ou na execução da rotina de contabilização. Este artigo orienta como verificar e corrigir esse cenário.

#### Configuração das TOPs de produção

1. Confirme que a nota de produção está confirmada.
2. Na tela **"Tipos de Operação - TOP"** (Comercial » Arquivo » Cadastros » Tipos de Operação - TOP), localize a TOP usada nas notas de produção e, na aba Geral, marque **“Atualiza Contabilidade”**.
3. Em Contabilização > Arquivos > **TOP Contabilização**, filtre a mesma TOP e confirme que **“Atualiza Contabilidade”** também está marcado.
4. Na **"TOP Contabilização"** (Contabilização » Arquivos » TOP Contabilização), configure as contas de débito e crédito. Se as contas forem buscadas do produto, utilize o tipo de conta **“Variável”** e preencha a conta contábil no cadastro do produto.

#### Execução da contabilização

1. Acesse **"Agendamento"** (Contabilização » Rotinas » Agendamento), informe o período, aba Filtro movimento Notas marcado e execute a contabilização das notas.
2. Verifique na tela o total de documentos encontrados e quantos foram contabilizados.

#### Validação dos lançamentos

1. Em **"Consulta Lançamentos Contábeis"** (Contabilização » Consultas » Consulta Lançamentos Contábeis), confira os lançamentos de débito e crédito gerados para as notas de produção do período.
2. Na tela **"Ordens de Produção - NOVA"** (Produção » Rotinas » Ordens de Produção - Nova), aba Notas de Produção, confirme as MPs e os PAs da nota para comparar com os valores contabilizados.

#### Notas já contabilizadas ou com lançamento incorreto

- Se a nota não aparece para contabilizar, é possível que já tenha sido contabilizada. Consulte o lote e o lançamento e, se necessário, exclua a contabilização e execute novamente pelo Agendamento.
- Se os lançamentos saírem com conta ou valor incorretos, revise a TOP Contabilização (contas, tipo de conta e fórmulas) e as contas do cadastro do produto.
