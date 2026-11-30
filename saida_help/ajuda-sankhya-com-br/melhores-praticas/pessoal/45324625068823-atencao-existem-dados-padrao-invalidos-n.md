---
id: "45324625068823"
titulo: "Atenção! Existem dados padrão inválidos nas tabelas TFPEVE (Eventos) e TFPEBA (Relacionamentos entre bases e eventos)."
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/45324625068823-Aten%C3%A7%C3%A3o-Existem-dados-padr%C3%A3o-inv%C3%A1lidos-nas-tabelas-TFPEVE-Eventos-e-TFPEBA-Relacionamentos-entre-bases-e-eventos"
trilha: "Melhores Práticas > Pessoal+"
atualizado_em: "2026-11-26T15:28:12Z"
rotulos: ["Artigo criado KCS", "Sankhya RH - KCS"]
---

# Atenção! Existem dados padrão inválidos nas tabelas TFPEVE (Eventos) e TFPEBA (Relacionamentos entre bases e eventos).

**Mensagem**

Atenção! Existem dados padrão inválidos nas tabelas TFPEVE (Eventos) e TFPEBA (Relacionamentos entre bases e eventos). Para prosseguir com o cálculo é necessário regularizar. Deseja atualizar as informações padrão e continuar com o cálculo?

**Situação**

Ao calcular a folha de pagamento na tela **"Cálculos"** (Pessoal+ » Rotinas Folha » Cálculos), o sistema exibe a mensagem acima. Ela também pode aparecer em outros cálculos, como o de férias. O cálculo **não prossegue** enquanto os dados padrão não forem regularizados.

**Solução**

**(1)** Realize o cálculo da folha de pagamento e, quando o sistema exibir a mensagem, clique em **"Sim"** para permitir a atualização das informações padrão.

**(2)** Aguarde a conclusão da atualização. O sistema sincroniza automaticamente os eventos e as bases de cálculo com os dados do repositório Sankhya.

**(3)** Após a atualização, o cálculo é retomado. Se necessário, recalcule a folha e confirme que a mensagem não é mais exibida.

**Importante:** a atualização é segura e **não afeta eventos personalizados** criados pelo usuário. Apenas os eventos e as fórmulas padrão Sankhya são atualizados.

**Causa**

O sistema detectou **inconsistências nos dados padrão** das tabelas TFPEVE (Eventos) e TFPEBA (Relacionamentos entre bases de cálculo e eventos). Isso geralmente ocorre quando:

- há eventos padrão Sankhya desatualizados na base de dados;
- existem fórmulas padrão que não estão sincronizadas com a versão atual do sistema;
- as bases de cálculo vinculadas aos eventos estão inconsistentes;
- o sistema foi atualizado, mas os eventos e as fórmulas padrão não foram.

Por isso, o sistema solicita permissão para **atualizar automaticamente** essas informações antes de prosseguir com o cálculo da folha.
