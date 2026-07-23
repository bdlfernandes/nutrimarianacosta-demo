# Demo estático — Dra. Mariana Costa

🔗 **Site publicado:** https://bdlfernandes.github.io/nutrimarianacosta-demo/

Este repositório contém apenas o **export estático** (HTML/CSS/JS gerado) do site WordPress de teste, usado como exemplo/portfólio para mostrar a clientes. Ele é público de propósito, mas **não é o código-fonte do site** — isso mora no repositório privado [`nutrimarianacosta-wordpress`](https://github.com/bdlfernandes/nutrimarianacosta-wordpress), rodando localmente via Docker (WordPress + Elementor).

Como é um export estático (gerado pelo plugin [Simply Static](https://wordpress.org/plugins/simply-static/)), não há PHP, banco de dados, wp-admin ou formulários funcionais aqui — só uma "foto" do site em HTML puro.

## Como atualizar este demo depois de editar o site

Sempre que o site local (`localhost:8080`) for atualizado no WordPress e você quiser refletir as mudanças aqui, siga os passos abaixo a partir da raiz do projeto `nutrimarianacosta-wordpress`.

### 0. Suba o ambiente local (se ainda não estiver rodando)

```bash
docker compose up -d
```

### 1. Garanta que a porta 8080 é alcançável de dentro do container

O Simply Static roda o "crawler" (que busca cada página) *dentro* do container WordPress. Só que o container escuta internamente na porta 80 — a porta 8080 só existe no mapeamento do Docker para o host. Sem esse passo, o export falha com "Unable to create destination directory" pra todas as páginas.

Isso **não é persistente** (não está em volume montado), então precisa repetir toda vez que o container for recriado:

```bash
docker compose exec -T wordpress bash -c "echo 'Listen 8080' >> /etc/apache2/ports.conf"
docker compose exec -T wordpress sed -i 's/<VirtualHost \*:80>/<VirtualHost *:80 *:8080>/' /etc/apache2/sites-enabled/000-default.conf
docker compose exec -T wordpress apache2ctl graceful
```

Confirme que funcionou:

```bash
docker compose exec -T wordpress curl -s -o /dev/null -w "HTTP %{http_code}\n" http://localhost:8080/
# deve responder HTTP 200
```

### 2. Confira as configurações do Simply Static

No wp-admin (`http://localhost:8080/wp-admin/admin.php?page=simply-static-settings`):

- **General → Replacing URLs**: `Relative Path`, campo **Path** = `/nutrimarianacosta-demo/` (tem que bater com o nome deste repositório, já que o GitHub Pages serve a partir de `/nutrimarianacosta-demo/`, não da raiz do domínio).
- **Deploy → Deployment method**: `Local Directory`, campo **Path** = `/var/www/html/public_static/`.

Essas configurações já devem estar salvas de uma vez anterior, mas vale conferir antes de rodar — se o campo Path da URL relativa ficar vazio ou sem o subcaminho, os links de CSS/imagens quebram no ar (sim, isso já aconteceu).

### 3. Limpe o export anterior e rode o Push

```bash
docker compose exec -T wordpress rm -rf /var/www/html/public_static
docker compose exec -T wordpress mkdir -p /var/www/html/public_static
docker compose exec -T wordpress chown -R www-data:www-data /var/www/html/public_static
```

Depois, no wp-admin → **Simply Static → Generate**, clique em **Push** e aguarde o log mostrar `Done! Finished in ...`. Para ~1950 páginas/arquivos leva cerca de 40-60 segundos.

### 4. Copie os arquivos exportados para fora do container

```bash
rm -rf /tmp/static-export && mkdir -p /tmp/static-export
docker cp primeiro-teste-wordpress-1:/var/www/html/public_static/. /tmp/static-export/
```

### 5. Envie para este repositório

```bash
cd /tmp/static-export
git init -q
git checkout -b main -q
git remote add origin git@github.com:bdlfernandes/nutrimarianacosta-demo.git
git fetch origin main -q
git reset --soft origin/main
git add -A
git commit -m "Atualiza export estático"
git push origin main
```

O GitHub Pages rebuilda automaticamente em 1-2 minutos após o push. Dá pra acompanhar o status com:

```bash
gh api repos/bdlfernandes/nutrimarianacosta-demo/pages/builds/latest --jq '.status'
```

## Notas

- O export inclui bem mais páginas do que o esperado (~1950), porque o crawler segue automaticamente arquivos de mídia, páginas de autor, arquivos de tag/categoria, sitemap, etc. Isso é normal e não afeta o funcionamento do site.
- Qualquer formulário ou funcionalidade dependente de PHP não funciona nesta versão estática — é só para navegação/visualização.
