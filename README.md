# MScred Backup HostGator — páginas institucionais

Site estático com as páginas institucionais, a política de privacidade e os termos de
serviço do **MScred Backup HostGator**, ferramenta administrativa de backup automatizado
entre uma aplicação hospedada na HostGator e o Google Drive.

## Conteúdo

- `index.html` — apresentação da finalidade e do escopo da aplicação.
- `privacy.html` — política de privacidade, incluindo uso da API do Google Drive.
- `terms.html` — termos de serviço.
- `assets/css/style.css` — estilos em CSS puro, responsivos e com suporte a tema escuro.
- `.nojekyll` — impede o processamento do Jekyll no GitHub Pages.
- `.gitignore` — evita o versionamento de credenciais e arquivos locais.

## Requisitos

Nenhuma dependência. O site usa apenas HTML5 semântico e CSS puro, sem JavaScript,
analytics, cookies de rastreamento, fontes externas ou frameworks.

## Pré-visualização local

```sh
python3 -m http.server 8000
```

Depois, acesse <http://localhost:8000/>.

## Publicação

O site é publicado pelo GitHub Pages a partir da branch `main`, no diretório raiz,
com domínio próprio e HTTPS forçado:

- <https://mscred-backup-oauth.fabricadesoftware-lab.bid/>
- <https://mscred-backup-oauth.fabricadesoftware-lab.bid/privacy.html>
- <https://mscred-backup-oauth.fabricadesoftware-lab.bid/terms.html>

O domínio é configurado no arquivo `CNAME` e o DNS é gerenciado na Cloudflare
(registro `CNAME mscred-backup-oauth` → `edualexandre.github.io`, modo "DNS only").
Não há etapa de build.

## Segurança

Este repositório não deve conter credenciais OAuth, tokens, arquivos de configuração do
Rclone, backups, dados financeiros, propostas ou informações de clientes. O arquivo
`.gitignore` cobre os nomes mais comuns, mas a verificação manual antes de cada commit
continua necessária.

## Contato

Canal público autorizado: <https://github.com/EduAlexandre/mscred-backup-oauth/issues>.
