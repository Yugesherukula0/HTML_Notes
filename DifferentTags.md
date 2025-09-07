<!-- 22nd video html -->
## <u>Heading Tags</u>:
- use the h1 to h6 tags to create section headings and add structure to your document.
- Heading tags are the block level elements.
``` html
    <h1></h1>   ^
    <h2></h2>   |   font size
    <h3></h3>   |   decreases
    <h4></h4>   |   as we go
    <h5></h5>   |   down
    <h6></h6>   v
```
## Quotation,Q,citation Tags:
- citation tag is the same as the emphasis tag this is the italic .
- q tag is for Quotations "for the content".
- blockquote is to give tab space from starting.
``` html
<cite></cite>
<q></q>
<blockquote></blockquote>
```
## List Tag:
- list is the block element. we can change it if we wnt by using diaplay property
1. Unordered list:
    - un-ordered list is the list which is indicated based on the bullet points
    - ul means unordered list.
    - li listem items
    ``` html
    Ex: 
        <ul style="list-style-type:none">
            <li style="display:inline">one</li>
            <li style="display:inline">one</li>
            <li style="display:inline">one</li>
        </ul> 
    ```
2. ordered List:
    - ordered list is the list which is indicated on the number,alphabets,roman numbers etc..,
    - ol ordered list
    - li listem items
    ``` html
    Ex: 
        <ol>
            <li>one</li>
            <li>one</li>
            <li>one</li>
        </ol> 
    ```
3. description list:
    - description list we have like question and answer like in the Quries of zomato,rapido etc.
    - dl description list
    - dt description type
    - dd description data
    ``` html
    Ex: 
        <dl>
            <dt>HTML</dt>
                <dd>hyper text markup language</dd>
            <dt>sql</dt>
                <dd>structure query language</dd>
        </dl> 
    ```
![List_image](List.png)
## superscript and subscript tags:
- if we want to mention anything in the power we use superscript tag.
- if we want to mention the content in the sub we use subscript
``` html
<p>V<sup>3</sup></p>
<p>6<sup>th</sup></p>
subscript 
<p>H<sub>2</sub>o</p>
```
## Link tags:
- anchor tag is the link tag used to navigate one from one page to other page and even within the page
- To navigate we need to provide specific attribute href="".
- anchor tag is the inline element.
- if you use external links use attribute  target="_blank";
- when text is not represented give title="" attribute to link tag.

``` html
<a href="./introduction.md">introduction_page</a>

Attributes
href="path"
targer="_bank"
title="navigated page name"
rel(nofollow,noopener)
download
```
- internal navigation according to sections
- pass ``` (id="idname") ``` atribute to the sections you want to navigate within the page.
- create the link using anchor tag like
``` <a href="#idname">goto_idname</a>```
- the id name and section name must be same to easily naviagte