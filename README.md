**Português** · [English](README.en.md)

# Portfólio · eubastosdev

Meu portfólio pessoal, em português e inglês, feito com HTML, CSS e JavaScript puros. Não usa framework, build nem dependências.

**No ar:** [portfolioluiz-bice.vercel.app](https://portfolioluiz-bice.vercel.app)

## Destaques

- **Dois idiomas:** o botão PT/EN troca o texto na hora, e a escolha fica salva no navegador
- **Responsivo:** o layout se ajusta a celulares, tablets e computadores
- **Acessível:** link para pular ao conteúdo, idioma marcado em cada trecho e respeito a `prefers-reduced-motion`
- **Contato rápido:** botões que copiam os dados de contato

## Como executar

Abra o `index.html` no navegador ou sirva a pasta:

```bash
git clone https://github.com/eubastosdev/portfolio_luiz.git
cd portfolio_luiz
npx serve .
```

## Estrutura

```text
index.html       Estrutura e conteúdo nos dois idiomas
css/style.css    Estilos; cores e tipografia ficam no :root
js/main.js       Troca de idioma e botões de copiar
```

## Como editar o conteúdo

Cada texto aparece duas vezes, uma por idioma. Ao mudar um, mude o outro:

```html
<span class="pt" lang="pt-BR">Texto em português</span>
<span class="en" lang="en">Text in English</span>
```

O CSS mostra apenas o idioma indicado no atributo `data-lang` da tag `<html>`.

## Como publicar

É um site estático. Na Vercel, basta importar o repositório, sem configurar nada. No GitHub Pages, use **Settings → Pages**, branch `main`, pasta `/ (root)`.

## Autor

**Luiz** · [GitHub](https://github.com/eubastosdev) · [LinkedIn](https://www.linkedin.com/in/luiz-pereira-3803a4335)
