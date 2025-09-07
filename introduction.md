# HTML
## HYPER TEXT MARKUP LANGUAGE
- TimBerners-Lee developed html.
- It is introduced in 1991.
- Hyper text means the linking of the mutiple webpages.
- Web page is a document in the web.
- Markup laguage is a language to display
the content on the screen using different tags.
- .html is the extension for HTML pages.
### TAGS:
- Tags are written in btw the angular brackets.
- Tags are pre-defined in the html.
``` html
ex:
<>(angular brackets)
1.<html>
 </html>
2. <image>
3. <audio>

```
link rel="sytleshets" =
#### Different markup languages
- HTML
- XML(Extensible markup language)
- SGML(standard generalized markup language)
- WML(wireless markup language)
we use tags in all these markup languages.
### HTML used for?
- Structuring static webpages.
- Navigating the internet.
- Embedding videos and images.
- Game developemnt.
- #### uses:
 - web development
 - structure
 - create links
 - reponsive designs
 - dynamic content
 - document sturucture(wire frame)
### What is webpage?
- A web page is a document on the internet, written in code like HTML, that displays information such as text, images, and videos in a web browser
### Examples for webpages:
- Login pages like instgaram,railways etc..
- Google forms.
- everything that you search on the internet.
### what is website?
- A set of related web pages located under a single domain name, typically produced by a single person or organization.
#### TEXT EDITORS:
``` html
major:
- Notepad and Notepad++
- Vs code

- Sublime text
- Atom
- Edit plus
- Notetab
- Txtmate
- Brackets
```
# 13 videos
## Let's starts
- Hey, Let's deep dive into html content.
# TAGS:
- <TAGS> tags is defined in btw the angualr brackets. tags are the instructions to the browser.
- the things which is present in btween tags is called content.
- There are two types tags open tag, close tag.
``` html
Ex:
<p> --> open tag
</p> --> close tag
```
### Types of Tags:
1. Paried Tags(Non-void):
- have both an opening and closing tag
``` html
ex: <p> Welcome </p>
``` 
2. Nestable Tags:
- Tags can we created within other tags.
``` html
ex: <p><span> Welcome </span></p>
```
3. self-Closing Tags (void):
Combination of opening and closing tag
``` html
ex: <img src="user.jpeg" alt="user avatar"/>
```
## HTML Elements:
-html elements is opening tag , closing tag with content.
``` html
ex: 
<div>
    <p>Welcome<span> to hyderabad </span></p>
</div>
```
### Types of Elements
1. Block-level Elements
- occupy the full width of their container. Always start on a new line.
``` html
ex:<div>,<p>,<h1>
```
2. Inline Elements
- Occupy only the width of their content required. Do not start on a line.starts from previous element
``` html
ex: <span>,<a>,<strong>,<em> etc
``` 
3. Nested Elements :
- One elements can contain other elements.
``` html
Ex: <div><h1>Welcome</h1></div>
```
4. Void Elements:
- Self-Closing doesnot contain any content or closing tag.
``` html
Ex : <img>,<br>,<hr> etc
    <img src="nature.jpg" alt="NATURE IMG"/>
```
![content image](content.png)
##### why don't void elements have closing tags?
- we are not passing any content in the void elements so it doesnt required.
##### what is the diff btw an element and a tag?
- tag is passing instructions to the browser to display proper content . tag is with angular brackets
- element is the opening tag and  closing tag with the content
## Attributes:
- Attributes are the additional information to the element.
- it wont appear in the content.
- attribute are written with key value pairs woth in the opening tag.
``` html
ex:
 <p class="editor-note">MY cat is very good</p>
 ```
### Types of Attributes:
1. Global Attributes:
- Can be used with any Html element
``` html
ex: id,class,style,title,data
``` 
2. Specific Attributes:
- Only appilicable to specific elements.
```html
ex : href(for <a>).
```
3. Boolean Attributes
- Attributes that do not require a value ; their presence alone implies true 
```html
Ex : checked, disables,readonly,required
```
## Structure of the HTML Documnet:
- Standard mode for HTML files
-Example:
``` html
<!DOCTYPE html> --> Standard mode for html
<html>
    <head>

    </head>
    <body>

    </body>
</html> 
```
#### <!DOCTYPE HTML>
- isn't HTML element
- this tell the browser to use standard mode 
- for standard mode we should provide (!DOCTYPE HTML).
- if we remove (!DOCTYPE HTML) it will run as quirks mode.
#### <html>
- its the main root node for an html document.
- the language of the content is declared within this element.
``` html
lang="en-US"
```
- Their are two sub nodes 
``` html
    - <head> </head>
    - <body>  </body>
```
#### <head>
- This contain all the meta data.
- it contains metadata,links to stylehseets,scripts and other resources not displayed on the page.

#### <meta>
- meta tag is used to provide metadata about html document
- charset="utf-8".It is a Universal character set that includes any character from any human language.
- meta tags play major role in search engine by using keywords
``` html
ex:
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="author" content="Author Name">
<meta name ="description" content="website description">
<meta name="keywords" content=html,html4,html5>
```
1. what is the role meta tags in HTML?
- utf,view-port etc
2. does html5 have a default character encoding if none is specified?
- even tough we pass or not the dafalut the default encoding is utf-8 for html.
### Title
- which is placed within the <head> section of the HTML document. This title appears in the browser's title bar or the page's tab and is also used by search engines as the clickable headline in search results. 
- A favicon, also known as a shortcut icon, website icon, tab icon, URL icon, or bookmark icon, is a file containing one or more small icons associated with a particular website or web page.(favicon.io)
<!-- 20th video -->
#### Relative & Absoulte path 
1. absolute path or links 
- In html it will start from http or https
- specifies the full URL of a resource, including protocol(http:// or https://) domain name,and file path.
- In node.js if we have entire file path its is absolute pat h
2. relative links 
- does not start with http and https
- in node.js ./folder/nature.img is the revative path.
- in wesites we use relative path only. relative are secure.
- http-secure hyper text tranfer protocol.
##### Text wrapping:
- According to the device the paragraph is adjusts it lines.
- ###### paragraph tag the text wrapping is supports.
- paragraph tag font-family is :
- ###### In pre (pre-format) tag text wrapping is not supported.
- Pre tag font-family:monospace
##### comments:
- comments will not display in the browser.
-  place cursor and click (ctr+/)
- comments are useful to understand the code.
### <u>break Tag:</u>
- break Tag used to start from the next line.
- break tag is void tag (no closing tag).
``` html
ex: <br/>
```
## HTML entities:
- entites are predefind code to display special symboles we used this entities.
- entities are written within(& ;).
``` html
Ex: <p>&copy;</p> --> copywrite symbol
    &gt; -->greater than
    &lt; -->less than
    &dolar; -->dolar symbol
```
### <u>div Tag:</u>
- div is the container and we can place tags as subtags in the div tag.
- div is the non-void tag.
``` html
Ex: <div></div>
```
### <u>div vs span Tag:</u>
- div is the block level element.
- every div tag starts in the newline 
- span is the in-linne element.
- every span tags starts from previous elements.
- span is used for creating the styles.
### <u> Strong Tag or bold Tag:</u>
- strong tag is the tag that gives bold to the content.
- strong is the semantic elements gives full meaning.  introduced in html5
``` html
recomended :<strong>HEllo</strong>
            <b>HELLO</b>
```
### <u>(Emphasis) or (italic) Tag:</u>
- The em or i tag gives the italic format to the content.
``` html
ex: <i></i>
    <em>welcome</em>
```
### <u>underline Tag or insert tag:</u>
- The text is underlined in underlined tag.
- insert in the semantic tag
``` html
ex: <u>welcome</u>
    <ins>welcome</ins>
```
### <u>delete or strike Tag:</u>
- This tag like the text (ex:offer prices in amazon,flipkart,myntra ,etc.)
- del is semantic tag
``` html
ex: <del>RS : 24,000</del>
    <s>rs:12,000</s>
```
### <u>code Tag</u>:
- In the code tag the font is changed to monospace.
``` html
<code> welcome to html5</code>
```
## Sementic Elements:
- it refer to the use of meaningful HTML elements.
- it convey information about the content theyy enclose.
<u>sementic tags</u>
``` html
Ex:
    <em>,<strong>, <h1> to <h6>,<img>,<header>,<fotter>,<nav>,
    <main><article>,<section>,<aside>,<figure> etc
```