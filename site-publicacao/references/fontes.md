# Fontes do GitHub Pages

- Selecione a branch principal e `/docs` como fonte. [Configurar a fonte de publicação](https://docs.github.com/pt/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- Configure a verificação de propriedade na conta ou organização com o TXT fornecido pelo GitHub. Preserve esse TXT no DNS. [Verificar domínio próprio](https://docs.github.com/pt/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)
- Salve o domínio nas configurações do Pages antes de aplicar o apontamento de hospedagem. Para o domínio raiz, use os registros A atuais do GitHub ou ALIAS/ANAME onde houver suporte. Para `www`, use CNAME para `<conta>.github.io`. [Configurar domínio próprio](https://docs.github.com/pt/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
- Consulte o estado do certificado e ative HTTPS após a confirmação do DNS. [Proteger o site com HTTPS](https://docs.github.com/pt/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https)
