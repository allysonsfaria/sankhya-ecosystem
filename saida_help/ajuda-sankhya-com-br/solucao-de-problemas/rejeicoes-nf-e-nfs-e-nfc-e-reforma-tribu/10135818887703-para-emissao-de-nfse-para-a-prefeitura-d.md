---
id: "10135818887703"
titulo: "Para emissão de NFSe para a prefeitura de Goiânia é necessário informar Cód. município DMS para a cidade do prestador"
url: "https://ajuda.sankhya.com.br/hc/pt-br/articles/10135818887703-Para-emiss%C3%A3o-de-NFSe-para-a-prefeitura-de-Goi%C3%A2nia-%C3%A9-necess%C3%A1rio-informar-C%C3%B3d-munic%C3%ADpio-DMS-para-a-cidade-do-prestador"
trilha: "Solução de Problemas > Rejeições: NF-e / NFS-e / NFC-e - Reforma tributária "
atualizado_em: "2026-10-29T17:33:30Z"
rotulos: ["Configuração", "Cidades", "CORE_E00559", "Prefeituras", "NFS-e", "Emissão de NFSe para Goiânia e Cód. Município DMS", "Artigo atualizado KCS", "Docs Eletrônicos - KCS"]
---

# Para emissão de NFSe para a prefeitura de Goiânia é necessário informar Cód. município DMS para a cidade do prestador

**MENSAGEM:**

[CORE\_E00559] Para emissão de NFS-e para a prefeitura de Goiânia é necessário informar Cód. município DMS para a cidade do prestador. Faça a alteração no cadastro de Cidades.

**SITUAÇÃO:**

Ao tentar emitir Nota Fiscal de Serviço Eletrônica da prefeitura de Goiânia a mensagem é apresentada.

**SOLUÇÃO:**

Quando o campo **"Cidade"** for preenchido na **"Central de Vendas"** (Comercial >> Rotinas >> Central de Vendas) o sistema considera esse município como o de prestação. Caso o campo não esteja preenchido o sistema considera a cidade do prestador configurada no cadastro de empresa.

![Imagem 1: Quando o campo "Cidade" for preenchido na "Central de Vendas" (Comercial >> Rotinas >> Central de Vendas) o sistema…](https://ajuda.sankhya.com.br/hc/article_attachments/16446838379799)

Nesse caso, para que a mensagem de erro não seja apresentada, acesse o cadastro de **"Cidades"** (Configurações >> Cadastros >> Endereços >> Cidades) e preencha com o código de Goiânia:

- **"Mun. domicílio fiscal"**: 5208707 (código IBGE de Goiânia)
- **"Cód. município DMS"**: Informe o código DMS específico de Goiânia
- **"Cód. município SIAFI"**: Verifique se está preenchido corretamente

![Imagem 2: "Cód. município SIAFI" : Verifique se está preenchido corretamente](https://ajuda.sankhya.com.br/hc/article_attachments/16446872433431)

**Configurações Adicionais e Validações:**

- **Verificação da TOP:** Acesse o cadastro da **"TOP"** (Comercial >> Arquivo >> Cadastros >> Tipos de Operação - TOP), verifique se o campo **"NFS-e"** está como **"Normal"** e se as configurações estão completas.
- **Configurações de NFS-e (Aba Cidades):** Habilite **"Enviar itens de NFSe separados no JSON"** para múltiplos serviços e **"Envia múltiplos e-mails no JSON"** se necessário.
- **E-mail Específico:** Para múltiplos e-mails, acesse **"Cadastro de Parceiros"** (Comercial >> Cadastros >> Parceiros) >> Aba **"NF-e/NFS-e/CT-e"** e preencha **"E-mail específico p/ envio NFSe"**.
- **Município de Incidência Diferente:** Em **"Preferências"** (Configurações >> Avançado >> Preferências), ajuste o parâmetro **"IBGEMUNUFJSON"** com o código 5208707 e inclua os campos **"Cidade"** e **"Cidade de Prestação do Serviço"** na **"Central de Vendas"**.

**Observações:** Em Goiânia, o sistema permite emissão com ISS retido. Recomenda-se realizar um teste de emissão após as configurações.

**CAUSA:**

O erro ocorre quando:

- A cidade é informada no cabeçalho da nota, mas o **"Cód. município DMS"** não foi informado no cadastro da cidade;
- A **"TOP"** está marcada para NFSe mas as configurações complementares não foram realizadas;
- Faltam parâmetros específicos da prefeitura de Goiânia.
