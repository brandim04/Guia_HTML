# Guia de HTML5

Projeto desenvolvido para a disciplina de Programação Web com o objetivo de ensinar, de forma didática, como utilizar as principais tags do HTML5.

---

## 🌐 Acesse o Projeto Online

O site está disponível em:

👉 https://brandim04.github.io/Guia_HTML/

---

## 📚 Objetivo do Projeto

Este site foi criado para demonstrar na prática:

- Estrutura básica do HTML5
- Uso de tags semânticas
- Criação de menu navegável interno
- Listas ordenadas e não ordenadas
- Tabelas completas (thead, tbody, tr, th, td)
- Inserção de imagens
- Inserção de vídeos
- Criação de formulário
- Organização da arquitetura da informação

O projeto foi desenvolvido utilizando HTML5 (com CSS interno para estilização).

---

## 🏗 Estrutura Utilizada

O site utiliza as seguintes tags semânticas:

- `<header>` → Cabeçalho da página
- `<nav>` → Menu de navegação
- `<main>` → Conteúdo principal
- `<section>` → Seções do conteúdo
- `<aside>` → Conteúdo complementar
- `<footer>` → Rodapé da página

---

## 🧭 Menu Navegável

O menu foi criado utilizando âncoras internas.

Exemplo:

```html
<nav>
  <a href="#estrutura">Estrutura</a>
</nav>

<section id="estrutura">
</section>
```

O atributo `href="#estrutura"` conecta o link a uma seção com `id="estrutura"`.

---

## 📋 Tabelas

Foram utilizadas as seguintes tags:

- `<table>` → Define a tabela
- `<thead>` → Cabeçalho da tabela
- `<tbody>` → Corpo da tabela
- `<tr>` → Linha
- `<th>` → Célula de título
- `<td>` → Célula de dados

---

## 🖼 Inserção de Imagem

Exemplo utilizado no projeto:

```html
<img src="imagem.jpg" alt="Descrição da imagem">
```

---

## 🎥 Inserção de Vídeo

O vídeo foi incorporado utilizando `iframe`:

```html
<iframe src="LINK_DO_VIDEO"></iframe>
```

---

## 📝 Formulário

Exemplo de estrutura utilizada:

```html
<form>
  <label>Nome</label>
  <input type="text">
  <button>Enviar</button>
</form>
```

---

## 🎀 Bônus

O visual em tons de rosa foi aplicado utilizando CSS dentro da tag:

```html
<style>
body {
  background-color: #ffe6f0;
}
</style>
```

Os códigos foram exibidos utilizando a tag `<pre>` e substituindo caracteres especiais como:

- `<` → `&lt;`
- `>` → `&gt;`

Isso evita que o navegador execute o código.

---

## 📎 Material de Apoio

- Curso HTML5 e CSS3 – Curso em Vídeo (Gustavo Guanabara)
- HTML em 1 hora – Rocketseat
- Livro: HTML5 e CSS3: Domine a Web do Futuro – Tiago Albineli Cassemiro

---

## 👩‍💻 Autora

Larissa  
Engenharia de Software  
UNIFSA – 2026
