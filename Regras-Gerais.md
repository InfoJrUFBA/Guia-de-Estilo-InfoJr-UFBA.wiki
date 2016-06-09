### Guia de Estilo

# 1. REGRAS GERAIS
As regras descritas nesta seção devem ser aplicadas para qualquer arquivo independente da linguagem a ser utilizada.

#### 1.1 Protocolo para Recursos Externos
Omitir a parte de protocolo ```(http:, https:)``` de URLs

```html
<!-- Não Recomendado -->
<script src="https://github.com/InfoJrUFBA/info_style_guide/edit/master/README.md"></script>

<!-- Recomendado -->
<script src="//github.com/InfoJrUFBA/info_style_guide/edit/master/README.md"></script>
```

#### 1.2 Idioma
Todo o código deve ser escrito em Inglês, com exceção do conteúdo que vai ser apresentado ao usuário final, que deve ser escrito na(s) linguagem(ns) especificadas para o produto.

#### 1.3 Indentação
A indentação padrão é de quatro espaços. Não utilize tabs junto com espaços.

```html
HTML

<ul>
    <li>Diretoria de Projetos</li>
    <li>Diretoria Administrativa Financeira</li>
</ul>
```
_____________________________________________________________________________________________________

```css
CSS

ul {
    color: red;
}
```
_____________________________________________________________________________________________________

```php
PHP

<?php
    function creatUser() {
        // ...
    }
?>
```

#### 1.4 Espaços
Remova os espaços existentes no final das linhas.

```html
HTML

<!-- Não Recomendado -->
<p>InfoJr</p>___

<!-- Recomendado -->
<p>InfoJr</p>
```

#### 1.5 Comentários
Utilize os comentários para explicar o código, conforme necessário, sempre que preciso. Indicando o que ele cobre, qual a finalidade, para que serve etc. Isso facilita a compreensão do mesmo por outras pessoas que tiverem acesso ao seu código. Para fazer um comentário, para cada linguagem com a qual estiver desenvolvendo, use de preferência a marcação indicada no guia de estilo referente a essa linguagem.

```html
HTML

   <!--comentário em html-->

```

```css
CSS

    /*comentário em css*/

```

```php
PHP

<?php
    function createBadge() {
        //comentario de linha única
        /*comentário
         de múltiplas
         linhas*/
    }
?>
```