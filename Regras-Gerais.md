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
Conforme o necessário, utilize os comentários para explicar um trecho do código. Indicando o que ele cobre, qual a finalidade, etc. O uso de comentários facilita a compreensão código por outros desenvolvedores. Para fazer um utilize de preferência a marcação indicada no guia de estilo da linguagem em questão.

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