---
id: "44663352831511"
titulo: "Processo Adequação da NF-e à NT 2026.006 · v1.01 - (em análise)"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/44663352831511-Processo-Adequa%C3%A7%C3%A3o-da-NF-e-%C3%A0-NT-2026-006-v1-01-em-an%C3%A1lise"
trilha: "Manual do Produto > Fiscal e Contábil > Fiscal > Notas Técnicas  > Notas Técnicas de NFe e NFCe"
atualizado_em: "2026-11-13T18:20:50Z"
---

# Processo Adequação da NF-e à NT 2026.006 · v1.01 - (em análise)

**Módulo:** Fiscal e Contábil › Documentos Eletrônicos

![Infográfico da NT 2026.006-RTC v1.01: vinculação do pagamento ao DF-e (split payment), prazos e calendário](https://ajuda.sankhya.com.br/hc/article_attachments/45010692584983)

## NT 2026.006-RTC v1.01 – Vinculação do pagamento ao DF-e (Split Payment)

Radar Fiscal NF-e / NFC-e. Nota técnica publicada no Portal Nacional da NF-e em 10/2026. Novo grupo YC (gPgtoVinc) na NF-e/NFC-e e novo evento 110300 para vincular a nota à transação financeira (boleto, Pix, TED). Os campos são preparatórios: o split payment está previsto para 2027.

### Prazos

- **Homologação (teste): até 26/10/2026 (prorrogada; antes, 05/10/2026).** Grupo YC, regras de validação e evento 110300 disponíveis no ambiente de teste.
- **Produção: 14/12/2026 (prorrogada; antes, 03/11/2026 e 16/11/2026).** Campos e evento disponíveis para todos os emissores, sem obrigatoriedade de preenchimento em 2026.

### O que muda na v1.01

#### 1. Cronograma – Novas datas de implantação

A v1.01 altera só as datas: homologação até 26/10/2026 e produção em 16/11/2026. Depois, a produção foi prorrogada para 14/12/2026. Leiaute, regras e evento seguem iguais à v1.00. Sem mudança de leiaute.

### Escopo da NT

#### 2. YC (gPgtoVinc) – Vinculação do pagamento na própria nota (Rejeições 215, 1273 e 1274)

Informar sempre que a transação de pagamento começar antes da emissão do DF-e (ex.: boleto ou QR Code Pix dinâmico gerado antes da nota), mesmo que ainda não esteja paga. Até 99 pagamentos por nota (grupo gPgto).

- Nº do pagamento: nPag (YC03)
- ID da transação, de 2 a 35 caracteres: idTransacao (YC04)
- Meio de pagamento: tpMeioPgto (YC05)
- CNPJ do recebedor: CNPJReceb (YC06)
- CNPJ base do PSP: CNPJBasePSP (YC07)

O recebedor pode ser diferente do fornecedor da nota (ex.: plataforma). O meio de pagamento segue a Tabela Nacional do Informe Técnico 2026.001. A Rejeição 215 trata de nPag/idTransacao duplicado.

#### 3. Evento 110300 – Vinculação Pagamento após a autorização (Rejeições 466, 1273 e 1274)

Gerado pelo emitente para vincular uma transação financeira a uma nota já autorizada. Leva o protocolo da nota (nProt) e os mesmos dados do pagamento: idTransacao, tpMeioPgto, CNPJReceb e CNPJBasePSP.

Autor diferente de 1 = Empresa Emitente é rejeitado. O cancelamento usa o evento genérico 110001 (NT 2025.002-RTC).

### Quando usar cada um

#### 4. Cenários de exemplo da NT

- **Boleto antes da nota:** o boleto foi emitido sem a chave do DF-e. A nota sai depois já com os dados da transação. Use o grupo YC.
- **Pix depois da nota:** o QR Code Pix dinâmico foi gerado sem a chave da nota já emitida. Use o evento 110300.
- **TED com chave errada:** o adquirente pagou informando a chave do DF-e incorretamente. Use o evento 110300.

Quanto antes o vínculo for informado, maior a chance do split superinteligente. Sem ele, roda o split inteligente offline, com devolução do valor retido a maior em até 3 dias úteis.

#### 5. Atenção – O que não muda

- O vínculo indica uma expectativa de pagamento, não um pagamento liquidado (ex.: boleto emitido e não pago).
- Os grupos YA (Pagamento) e YB (Intermediador) continuam obrigatórios conforme a legislação estadual.
- O evento 110300 não substitui o evento de Conciliação Financeira (ECONF, NT 2024.002).

### Calendário

- **26/10/2026 (homologação, v1.01):** grupo YC, regras YC03 a YC06 e evento 110300 em teste.
- **14/12/2026 (produção, v1.01):** campos e evento disponíveis, de uso opcional em 2026.
- **2027 (split payment):** ativação efetiva dos campos com a vigência do split payment; cronograma a ser divulgado pelo CGIBS e pela RFB.

Fonte: NT 2026.006 v1.01 – Portal Nacional da NF-e, publicada em 10/2026.
