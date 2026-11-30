---
id: "44646264296599"
titulo: "Eventos da rescisão complementar bloqueados no sindicato: por que isso acontece e como calcular o dissídio"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44646264296599-Eventos-da-rescis%C3%A3o-complementar-bloqueados-no-sindicato-por-que-isso-acontece-e-como-calcular-o-diss%C3%ADdio"
trilha: "Solução de Problemas > Pessoal+"
atualizado_em: "2026-11-26T11:11:17Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Eventos da rescisão complementar bloqueados no sindicato: por que isso acontece e como calcular o dissídio

Por que os eventos da rescisão complementar aparecem bloqueados para ajuste na configuração do sindicato?

Os eventos aparecem bloqueados porque o sistema protege os **eventos padrão**, cujas incidências seguem a parametrização do Ministério do Trabalho. Esse bloqueio é esperado e não indica erro de configuração. Quando o cálculo do reajuste (dissídio) não gera o resultado esperado, o motivo costuma ser outro: o **cálculo feito na folha errada** ou o **reajuste salarial ainda não aplicado**.

### Por que os eventos aparecem bloqueados

Os campos fixos da regra de cálculo usam eventos padrão do sistema e não aceitam alteração.

Na regra de cálculo do sindicato ao qual o funcionário é filiado, na aba **"TRCT"**, alguns campos já vêm preenchidos com **eventos padrão protegidos**. Por isso, você não consegue alterar as incidências deles.

Para incluir um evento que não está contemplado nos campos fixos, clique no campo desejado da aba **"TRCT"** e adicione o evento. Evite tentar desbloquear os eventos padrão.

### Calcule o dissídio na folha correta

O cálculo do reajuste por convenção coletiva deve ser feito na **folha de dissídio**, e não na folha de rescisão complementar.

Um dos motivos mais comuns para o cálculo não funcionar é executá-lo na **folha de rescisão complementar** quando o correto é a **folha de dissídio**. Também é necessário que o **reajuste salarial já tenha sido aplicado** antes do cálculo.

Siga o passo a passo para validar as configurações e calcular corretamente:

**(1)** Acesse **"Eventos"** (Pessoal+ » Cadastros » Eventos) e configure, na incidência, os eventos que devem aparecer no cálculo da folha complementar.

**(2)** Acesse **"Bases de Cálculo"** (Pessoal+ » Cadastros » Eventos) e configure as bases **1901**, **1908** e **1904**, marcando a opção **"Complementar"** como regra para cálculo.

**(3)** Acesse **"Sindicatos"** (Pessoal+ » Cadastros » Sindicato) e preencha o campo **"Acordo coletivo"** com as informações da convenção coletiva, como data, vara, processo e percentual.

**(4)** Acesse **"Reajuste Salarial"** (Pessoal+ » Rotinas Folha » Reajuste Salarial) e **aplique o reajuste sindical**.

**(5)** Acesse **"Folha de Dissídio"** (Cálculo » Individual / Automático » Folha de Dissídio) e **realize o cálculo**.

Após o cálculo, valide os valores gerados. Se o relatório de rescisão acusar eventos não configurados, volte à regra de cálculo, na aba **"TRCT"**, e inclua os eventos nos campos correspondentes.
