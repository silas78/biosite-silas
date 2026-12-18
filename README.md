# Biosite — Silas Avelino

Página única (biosite) de Silas Avelino: Logística • Automação com IA • Desenvolvimento Low-Code • Infraestrutura.

É um único arquivo `index.html`, sem dependências, responsivo e em estilo minimalista preto e branco (com modo escuro automático).

## Como publicar no GitHub Pages

1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
3. Selecione a branch **main** e a pasta **/ (root)** e salve.
4. Em alguns minutos o site fica em `https://silas78.github.io/biosite-silas/`.

Também funciona na Vercel: **Add New → Project → importar este repositório → Deploy** (sem nenhuma configuração).

## Como editar os links

Os botões do topo ficam no bloco `<nav class="links">` do `index.html`. Para adicionar WhatsApp, Instagram, LinkedIn ou e-mail, copie uma linha de botão e troque o endereço e o texto, por exemplo:

```html
<a href="https://wa.me/55SEUNUMERO" target="_blank" rel="noopener">WhatsApp</a>
<a href="https://instagram.com/SEUUSUARIO" target="_blank" rel="noopener">Instagram</a>
<a href="mailto:seu@email.com">E-mail</a>
```

O restante do conteúdo (sobre, habilidades, projetos, cursos e contato) também está todo no `index.html`, em seções comentadas pelo título.
