### Guia de Estilo 

# 2.1 - HTML

As regras de estilo estabelicidas para HTML são baseadas no [guia de estilo para HTML](https://google.github.io/styleguide/htmlcssguide.xml#HTML_Style_Rules) da Google.

##### Tipo de Documento
Use HTML5. O HTML5 é o preferido para todos os documentos HTML. Recomenda-se utilizar o HTML como text/html. Não use XHTML. XHTML, como application/xhtml+xml, pois carece de suporte ao navegador e infraestrutura, além de oferecer menos espaço para sua otimização.
Ao definir o tipo de documento utilize a tag que expresse que a versão utilizada será o HTML5.

```html
<!-- Recomendado -->
<!DOCTYPE hmtl>
```

##### Escrita
Utilize sempre letras minúsculas para representar tags e atributos.

```html
<!-- Não recomendado -->
<A HREF="/">Home</A>
<!-- Recomendado -->
<a href="/">Home</a>
```

##### Use o HTML de acordo com sua finalidade
Use os elementos(“tags”) para designar a função que você tem preferência. Por exemplo, **p**, que serve para parágrafos, **a**, para links, e etc. A utilização do HTML de acordo com sua finalidade é importante por razões de acessibilidade, reutilização e eficiência do código.

```html
<!-- Não Recomendado -->
<p><button>Algo</button></p>

<!-- Recomendado -->
<div class="btn-group">
    <button>Algo</button>
</div>
```

##### Aspas
Use aspas duplas para os atributos html.

```html
<!-- Não Recomendado -->
<input type='text' name='user[name]' id='user_name'>

<!-- Recomendado -->
<input type="text" name="user[name]" id="user_name">
```

##### Codificação de Caracteres
Verifique se o seu editor utiliza UTF-8 como codificação de caracteres. É importante que especifique a codificação em templates HTML e documentos via ```<meta charset="utf-8">```.

##### Comentários
Para comentários em HTML, utilize a seguinte marcação ```<!-- -->```
```HTML
<!--Isto é um comentário. Comentários não são exibidos no navegador-->
```
##### Valide sua página
Sempre que possível verifique se sua página HTML segue os padrões estabelecidos pelo [W3C](http://www.w3schools.com/).