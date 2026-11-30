# Site pessoal — Charles Ferreira

Site estático, responsivo e bilíngue, com português como idioma inicial. Não requer framework, etapa de build ou banco de dados.

O tema escuro é o padrão. Use o botão no menu superior para alternar entre os temas escuro e claro.

## Arquivos

- `index.html`: estrutura e conteúdo do site.
- `styles.css`: identidade visual e layout responsivo.
- `script.js`: idiomas, navegação, contatos configuráveis e formulário.
- `.env`: valores locais de configuração, não versionados.
- `config.js.template`: modelo usado pelo Docker Compose para gerar `config.js` ao iniciar o Nginx.

## Configuração de contatos

Edite as variáveis correspondentes em `.env`:

- `SITE_EMAIL`: endereço que receberá as mensagens do formulário. Se estiver válido, o link e o formulário de e-mail aparecem. Se estiver vazio ou inválido, o formulário de WhatsApp aparece quando há um número válido.
- `SITE_LINKEDIN`: URL HTTPS do perfil no LinkedIn. Se estiver vazia, o link não aparece.
- `SITE_GITHUB`: URL HTTPS do perfil no GitHub. Se estiver vazia, o link não aparece.
- `SITE_WHATSAPP`: número com código do país, de 10 a 15 dígitos, sem espaços ou pontuação. Quando preenchido corretamente, exibe um link para iniciar uma conversa pelo WhatsApp e permite usar o formulário alternativo quando não há e-mail; vazio, o link não aparece.
- `SITE_GOOGLE_TAG_MANAGER_ID`: ID do contêiner Google Tag Manager (formato `GTM-...`). Quando preenchido, carrega o contêiner; configure nele uma tag do Google Analytics 4 para coletar métricas.
- `SITE_GOOGLE_ANALYTICS_ID`: ID de mensuração do Google Analytics 4 no formato `G-XXXXXXXXXX`. Só é usado quando `SITE_GOOGLE_TAG_MANAGER_ID` está vazio. Se ambos estiverem vazios, nenhum script de medição é carregado.

O Docker Compose lê `.env` e gera `config.js` ao iniciar o Nginx. Reinicie o serviço depois de alterar as variáveis. Embora `.env` não seja versionado e arquivos ocultos sejam bloqueados pelo Nginx, os contatos e IDs usados pelo site continuam públicos no navegador. Não coloque senhas, tokens ou outras credenciais nessas variáveis.

## Formulário

Com um e-mail válido, o formulário usa `mailto:` e abre o aplicativo de e-mail do visitante com a mensagem preenchida. Sem e-mail e com WhatsApp válido, o painel oferece um campo de mensagem e abre o WhatsApp em outra aba com o texto preenchido. Se nenhum dos dois estiver configurado, os formulários ficam ocultos. O site não recebe nem armazena os dados.

Há validação dos campos no navegador e um campo honeypot oculto para bloquear alguns envios automatizados simples. Essa é uma barreira básica do lado do cliente, não uma proteção robusta contra spam: pode ser contornada e não oferece validação nem limite de envios no servidor. Para proteção mais forte e envio direto, integre um serviço de formulários ou um endpoint de backend com controles no servidor.

## Publicação

O Docker Compose configura o Nginx para servir o site e gerar `config.js` a partir de `.env`. Em outras hospedagens estáticas, configure a substituição das variáveis de ambiente em uma etapa de build/deploy para gerar `config.js` antes de publicar. Em produção, use HTTPS.

Antes de publicar, revise os textos, serviços e informações profissionais para garantir que representam sua experiência.
