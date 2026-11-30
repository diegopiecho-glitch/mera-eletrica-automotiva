---
name: site-publicacao
description: "Publica o portfólio da Mera Elétrica Automotiva no GitHub Pages e orienta a conexão de domínio próprio e HTTPS."
---

# Publicação no GitHub Pages

O site estático fica em [docs/](../docs/index.html). A fonte planejada é a pasta `/docs` da branch principal do repositório. O GitHub Pages serve os arquivos sem etapa própria de build.

1. Confira o resultado local, os caminhos relativos dos recursos e os fluxos do [briefing](../briefing-site.md). Envie os arquivos do site ao repositório definido.
2. Em **Settings → Pages**, selecione **Deploy from a branch**, a branch principal e **/docs**. Confirme o resultado e abra o endereço atribuído pelo GitHub Pages.
3. Depois do registro do domínio, verifique-o na conta ou organização do GitHub e configure **Custom domain** em **Settings → Pages** antes de criar o apontamento de hospedagem no DNS. Confira o arquivo `docs/CNAME` gerado pelo GitHub e sincronize essa alteração com o checkout.
4. No DNS, aponte o domínio raiz e `www` conforme as instruções do GitHub. Mantenha os registros necessários a e-mail e verificação.
5. Confira a resolução do DNS e o redirecionamento entre raiz e `www`. Ative **Enforce HTTPS** quando disponível e teste acesso pelo domínio e links de contato.

Consulte a [documentação oficial](references/fontes.md) e os [cenários de publicação](references/exemplos.md).
