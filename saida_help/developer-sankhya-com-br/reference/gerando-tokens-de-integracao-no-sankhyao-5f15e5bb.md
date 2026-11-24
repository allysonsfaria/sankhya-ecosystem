---
id: "https://developer.sankhya.com.br/reference/gerando-tokens-de-integra%C3%A7%C3%A3o-no-sankhyaom"
titulo: "Gerando Tokens de Integração no SankhyaOm"
url: "https://developer.sankhya.com.br/reference/gerando-tokens-de-integra%C3%A7%C3%A3o-no-sankhyaom"
trilha: "Reference > Gerando Tokens De Integração No Sankhyaom"
---

# Gerando Tokens de Integração no SankhyaOm

Agora vamos gerar o Token na tela [Configurações Gateway](https://ajuda.sankhya.com.br/hc/pt-br/articles/10007620733463-Configura%C3%A7%C3%B5es-Gateway) disponível no SankhyaOm. Veja no vídeo a seguir como proceder:

[Vídeo: Embed videos and playlists](https://www.youtube.com/watch?v=H36Q1J_cxNI)

### Liberando IP´s do Gateway no Firewall

Por padrão, Firewalls bloqueiam conexões de aplicativos com a Internet e o uso de portas específicas, como medida de segurança. No entanto, essa configuração pode interferir no funcionamento das APIs da Sankhya, que necessitam de acesso a portas específicas para se comunicarem com servidores remotos do Gateway. Portanto é necessário adicionar os IPs dos nossos servidores à lista de permissões do firewall, garantindo a liberação do tráfego necessário.

> 🚧
>
> ### Atenção
>
> Verifique se o firewall do servidor de aplicação do SankhyaOm permite conexões de saída para os IPs dos servidores Sankhya. Caso contrário, inclua-os manualmente nas regras de exceção para evitar falhas de comunicação.
>
> **144.22.228.211** e **144.22.217.141** para o ambiente de Produção e
>
> **150.230.86.234** e **144.22.173.39** para o ambiente de Sandbox (testes).

[Configurações de acesso externo](https://ajuda.sankhya.com.br/hc/pt-br/articles/360044982114-Orienta%C3%A7%C3%B5es-para-configura%C3%A7%C3%A3o-de-acesso-externo-das-solu%C3%A7%C3%B5es-Sankhya-)

Updated about 1 year ago

---

Did this page help you?
