### Guia de Estilo

# 1 - REGRAS GERAIS

1.1 [Protocolo para Recursos Externos](#11---protocolo-para-recursos-externos)

 1.2 [Idioma](#12---idioma)

 1.3 [Última Linha](#13---Última-linha)

 1.4 [Identação](#14---identação)

 1.5 [Espaços](#15---espaços)


As regras descritas nesta seção devem ser aplicadas para qualquer arquivo independente da linguagem a ser utilizada.

#### 1.1 - Protocolo para Recursos Externos
Omitir a parte de protocolo ```(http:, https:)``` de URLs

```html
<!-- Não Recomendado -->
<script src="https://github.com/InfoJrUFBA/info_style_guide/edit/master/README.md"></script>

<!-- Recomendado -->
<script src="//github.com/InfoJrUFBA/info_style_guide/edit/master/README.md"></script>
```

#### 1.2 - Idioma
Todo o código deve ser escrito em Inglês, com exceção do conteúdo que vai ser apresentado ao usuário final, este último deve ser escrito em português do Brasil.

#### 1.3 - Última linha
Todo o código deve ser escrito em Inglês, com exceção do conteúdo que vai ser apresentado ao usuário final, este último deve ser escrito em português do Brasil.

```php
function createBadge() {
    // ...
}
```

#### 1.4 - Identação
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

ul{
    color: red;
}
```
_____________________________________________________________________________________________________

```php
PHP

<?php
    function creatUser() {
    }
?>
```

#### 1.5 - Espaços
Remova os espaços existentes no final das linhas.

```html
HTML

<!-- Não Recomendado -->
<p>InfoJr</p>___

<!-- Recomendado -->
<p>InfoJr</p>
```

#### 1.7 - Comentários
Utilize os comentários para explicar o código, conforme necessário, sempre que preciso. Indicando o que ele cobre, qual a finalidade, para que serve, e etc. Isso facilita a compreensão do mesmo por outras pessoas que tiverem acesso ao seu código. Para fazer um comentário, para cada linguagem com a qual estiver desenvolvendo, use de preferência a marcação indicada no guia de estilo referente a essa linguagem.