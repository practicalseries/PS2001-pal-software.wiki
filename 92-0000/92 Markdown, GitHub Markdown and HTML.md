<a name="idtop"></a><!-- TOP OF PAGE IDENTIFIER -->

<!-- PAL LOGO AND WEB ID START-->
<img width="896px" src="https://github.com/practicalseries/PS2001-pal-software/wiki/pal-logo-github-wiki.svg?bxno=1436" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-9200--djb-blue.svg"></p>
<!-- PAL LOGO AND WEB ID END-->

# 92.&emsp;&emsp;&puncsp;&thinsp;<!-- H1 -->Markdown, GitHub Markdown and HTML

This section and those following cover the standard markdown and GitHub Flavoured Markdown (GFM) formatting techniques available within Wiki pages. It also covers the use of Hypertext Markup Language (HTML) within Wiki pages. 

HTML can be used within Wiki pages to a limited extent (GitHub restricts the range of HTML tags and commands that can be used on its pages), but even this restricted form of HTML within Wiki pages is very useful and generally leads to better formatting on a Wiki page.

#### <!-- H4 -->A note by the Author

I’ll say right from the start that I’m not the biggest fan of Markdown. I understand the idea, it’s designed to be an easy way to format plain text and make it into a more readable document. It’s easier to understand than the HTML and CSS (cascading style sheets) used to create web pages, but has roughly the same purpose.

The reason I’m not the biggest fan is that Markdown itself isn’t good enough for today’s documentation requirements, we’re all used to responsive websites with distinct fonts and clever images and animations. Markdown feels a bit like turn of the century websites and is very restrictive in terms of what you can do.

This may be done on purpose, GitHub in particular *(I think)* wants repository documentation to conform to certain styles and have a common appearance (and I have some sympathy for this approach, after all it’s their website and they can impose whatever restrictions they want).

The problem is that Markdown (which ironically is a Mark-up language — *I’m not sure I know what the difference is)* doesn’t support all the things that are needed to format a document and so things get added and we have GitHub Flavoured Markdown which supports things such as code fragments, task lists &c. This in itself is also not sufficient and now GitHub Markdown supports certain HTML tags to allow better formatting.

The whole thing is a bit of a mess and is actually quite badly documented. It’s pretty difficult to find out which HTML tags are allowed or not allowed by GitHub. You will spend a lot of time doing Google searches, looking around on the Stack Overflow https://stackoverflow.com/ website and coming across phrases like *“syntactic sugar”*<sup>1</sup>.

To overcome some of these problems, I’ve put together descriptions of the things that I’ve discovered and the various work arounds, I’ve also listed some of the more useful sites that I’ve found *(clearly, I’m not the only one who found the lack of documentation frustrating)*.

In a later section I’ve put together a series of conventions that I use on the PracticalSeries Wikis that you may find useful.

Michael Gledhill

> [!NOTE]<!-- NOTE ALERT -->
> <sup>1</sup>&emsp;Syntactic sugar: a horrible expression. It refers to features of a programming language that make the code easier to read. I suppose along the lines of *“It sweetens the deal”*.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
#### <!-- H4 -->Some useful Markdown sites

The following are some useful sites that cover both the basics and the more esoteric aspects of Markdown.

Firstly *(for what it is worth)*, the official GitHub specification for GitHub flavoured markdown:

&emsp;&emsp;&emsp;<!--- Enter URL -->https://github.github.com/gfm/

This is the official specification for what is supported by GFM, it is to a large extent impenetrable and is difficult to understand. Section 4.6 for example, discusses the use of the HTML tag ```<style>``` tag (example 114) and seems to imply it is supported by GFM. Similarly the ```<script>``` is used in example 140; both however, are not supported by GFM. Again, the document is confusing &mdash; I may be missing something.

Next is a much more useful site:

&emsp;&emsp;&emsp;<!--- Enter URL -->https://www.markdownguide.org/

This site is developed by Matt Cone and is a comprehensive list of what Markdown can do. The only slight problem is that is covers various different types of Markdown alternatives (GitHub Flavoured Markdown is only one of many) and the different variations all support different levels of complexity and function, they are all effectively different version of Markdown.

This site was my goto reference for Markdown and the use of HTML within GitHub flavoured markdown.

The following covers the features of Markdown in a concise form, it was written by [John Gruber](https://en.wikipedia.org/wiki/John_Gruber) who, it so happens, invented Markdown:

&emsp;&emsp;&emsp;<!--- Enter URL -->https://daringfireball.net/projects/markdown/basics

There is one other site listed here that is a bit of an oddball, but I think it may turnout to be quite useful, it’s certainly clever:

&emsp;&emsp;&emsp;<!--- Enter URL -->https://pragmaticpineapple.com/adding-custom-html-and-css-to-github-readme/

GitHub Flavoured Markdown supports the use of SVG images. Now it turns out that you can do quite a lot with the SVG format (SVG is really just a container for code that usually renders a graphical image in a vector format). SVG supports the use of a ```ForeignObject``` element and this element can contain HTML and also inline CSS, it is a way around the HTML restrictions imposed by GitHub *(given their obsession with security, I’m surprised they allow it)*.

I haven’t used this yet, I don’t know enough about the SVG content language, but it is intriguing.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->

## 92.1.&emsp;&emsp;&puncsp;&thinsp;&thinsp;&thinsp;&puncsp;<!-- H2 -->An overview of Markdown

Markdown is a lightweight Markup language< *(It’s a bit stupid I know, Markdown, Markup… I blame the Linux people.)*.

Markup languages are things like HTML, they use a lot of tags and a complex arrangement of styles and elements to provide a very flexible arrangement for formatting text on web pages.

Markdown is a simpler version of Markup, it uses plain text with certain specific characters that in some way format the text (i.e. make headings, tables, bold, italic &c.). Markdown is not as flexible as markup; comparing it with HTML, it does not provide the intricate styling available to HTML, but it is much easier to read, understand and use.

Markdown is not a programming language (in the sense that HTML is) and it does not require the same level of understanding (Markup languages like HTML, due to their complex syntax and tags, require more time and effort to understand and to write and modify the content of a page or document).

Markdown is designed to be easy to learn and accessible for beginners, but is also limited in what can be achieved. It is not a replacement for Word processors or HTML.

Markdown was created by [John Gruber](https://en.wikipedia.org/wiki/John_Gruber) in 2004 and is the default mechanism for documenting repositories in GitHub (any file on GitHub that ends with the ```.md``` extension is a Markdown file). The following sections explain in some detail how Markdown and the GitHub version of Markdown (GitHub Flavoured Markdown, GFM) work.

Markdown is not generally application specific; it is designed to be platform independent. In our case though, we are using Markdown because that is what GitHub requires us to do for its Wiki pages (yes, there are other languages: AcsiiDoc, Creole, MediaWiki &c. but they are not widely used. Everybody uses Markdown).

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->

## 92.2.&emsp;&emsp;&nbsp;&thinsp;&hairsp;&thinsp;&hairsp;<!-- H2 -->How Markdown works

Markdown is written in a plain text file with the extension ```.md```. Markdown files are normally created in a text editor (in my case this is Microsoft’s Visual Studio Code or more commonly just VS Code). The following is an extract of the Markdown file for this page:

<br><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td align="center"><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/92-0000/02-images/fig-92-01.png?bxno=1514" alt="A Markdown file"></td></tr>
<tr><td align="center"><em>Figure 92.1 &mdash; A Markdown file</em></td></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Markdown files are not *“what you see is what you get” (WYSIWIG)* files like Word files, it is encoded plain text.

So what happens once you have written a Markdown file; well, in the case of GitHub Wikis, GitHub uses a Markdown processor (sometimes called a parser) which converts the plain text in the ```.md``` into HTML. This HTML is then made available via the GitHub website to any web browser, as shown:

```mermaid
flowchart LR
A(<br>Markdown text<br>in a **.md** file<br><br>) --> B((<br>&emsp;Markdown&emsp;<br>processor<br><br>))
B --> C{<br>HTML<br><br>}
C --> D[<br>Rendered output<br>in a browser<br><br>]
```
<table align="center"><!-- IMAGE CAPTION -->
<tr><td align="center"><em>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Figure 92.2 &mdash; A visual representation of the Markdown process&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;</em></td></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE CAPTION END-->

For the purposes of producing a GitHub Wiki, all that is needed is the first part — it is necessary to write the Wiki content. GitHub does the rest.

GitHub helps the writing process (on its website), by allowing the written ```.md``` file to be previewed, within VS Code, the extension: Markdown Preview Enhanced does the same thing.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 92.3.&emsp;&emsp;&nbsp;&thinsp;&hairsp;&thinsp;&hairsp;<!-- H2 -->Markdown flavours

Virtually every implementation of Markdown uses a slightly different version, each with its own features and variations. These are referred to as *“flavours”* of Markdown *(I know, the terminology is awful)*.

In the case of GitHub, the only thing we need to know about is GitHub Flavoured Markdown.

### 92.3.1&emsp;&emsp;&ensp;&nbsp;&nbsp;&nbsp;&puncsp;<!-- H3 -->GitHub Flavoured Markdown (GFM)

There is a common set of rules for basic Markdown, these include adding headings, images, links, emphasis &c. These are called the **basic Markdown syntax**.

GitHub needed a bit more than this, they want to include tables, code fragments, flow charts, task lists and links to GitHub elements. These additions are referred to as **GitHub Flavoured Markdown**. 

Finally, there is the **extended Markdown syntax**, this allows the use of certain HTML tags directly within the Markdown file.

The following sections give an explanation of each.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 92.4.&emsp;&emsp;&puncsp;&nbsp;&thinsp;&thinsp;<!-- H2 -->HTML and Markdown

The fact the Markdown is rendered into HTML, and the fact that Markdown by itself is lacking in certain areas, probably explains why most Markdown processors allow *certain* elements of HTML to be used directly in the Markdown text.

GitHub is no exception and it supports a wide range of HTML tags and attributes. In most cases, everything that can be done with Markdown can be replicated using HTML tags and attributes.

This guide is not intended to be an instruction manual for HTML *(although I do have one here: https://www.practicalseries.com/1001-webdevelopment/index.html)*, but wherever I give an example of how to do something with Markdown, I also include the HTML equivalent.

In many cases (tables for example), HTML is much easier and more flexible than Markdown.

The PracticalSeries Wikis use HTML a lot, particularly where tables are concerned (see section xxx).

It seems to me that using HTML in Markdown is frowned upon; I see the point: Markdown is supposed to be easy to read and adding HTML makes it harder. It’s a fair point, the trouble is you need HTML to make Markdown do what you want it to do. It isn’t the 1990s any more and online documentation has come a long way. Markdown needs to be more sophisticated in what it will allow *(changing the font colour doesn’t seem too outrageous to me)*. Until Markdown is better, people will find ways around the restrictions. 

**GitHub needs to either bite the bullet and embrace HTML or make Markdown better.**

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 92.4.1&emsp;&emsp;&ensp;&nbsp;&nbsp;&puncsp;&puncsp;<!-- H3 -->HTML with GitHub Markdown

GitHub tolerates HTML in its Wiki pages *(I think reluctantly)*. It is however, quite strict about what it will allow. It does not, for example (and much to many people’s annoyance), allow the ```<style>``` tag, it thinks it is dangerous: *“not allowed for security reasons”*. It’s annoying because the style tag give access to a lot of useful things like text alignment. It also means it’s practically impossible to change font colour.

> Although GitHub doesn’t allow the style tag or the use of CSS on its Wiki pages, it does allow the use of SVG images. I hadn’t realised before I started this that SVG files can actually contain HTML and CSS code that is executed when the image is loaded. This gives a workaround (albeit a very awkward one) to having CSS on a Wiki page. It is also a glaring hole in GitHub’s security. There are several articles on the subject, this is one: https://pragmaticpineapple.com/adding-custom-html-and-css-to-github-readme/

When GitHub detects HTML tags in a Markdown page, it *“sanitises”* the HTML by stripping out anything it doesn’t like. Effectively there is a white list for tags that GitHub will allow. Similarly, it also removes certain attributes it doesn’t like if it finds them attached to a tag.

In addition, there are some tags and attributes which, while not officially whitelisted by GitHub, work perfectly well. There is a useful page (https://github.com/bryanbraun/github-wiki-html-test/wiki) that runs through all the main HTML tags and tries them on a GitHub wiki page.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
#### <!-- H4 -->GFM Blacklisted HTML tags

The tags that GitHub specifically does not allow (**BLACKLIST**) are:

<table align="center"><tr>
<td valign="top">
    &lt;audio&gt;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<br>
    &lt;font&gt;<br>
    &lt;form&gt;<br>
    &lt;iframe&gt;<br>
</td><td valign="top">
    &lt;input&gt;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<br>
    &lt;noembed&gt;<br>
    &lt;noframes&gt;<br>
    &lt;output&gt;<br>
</td><td valign="top">
    &lt;plaintext&gt;<br>
    &lt;script&gt;<br>
    &lt;select&gt;<br>
    &lt;style&gt;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<br>
</td><td valign="top">
    &lt;textarea&gt;<br>
    &lt;title&gt;<br>
    &lt;video&gt;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<br>
    &lt;xmp&gt;<br>
</td>
<tr><td colspan="4" align="center"><em>Table 92.1 &mdash; GitHub Markdown <strong>BLACKLISTED</strong> HTML tags</em></td></tr>
</tr></table>

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
#### <!-- H4 -->GFM Whitelisted HTML tags

The tags that GitHub specifically supports (**WHITELIST**) are (by tag type):

<table align="center">
<tr><td valign="top">Anchor:</td><td valign="top">&lt;a&gt;</td></tr>
<tr><td valign="top">Breaks:</td><td valign="top">&lt;br&gt;&ensp;&lt;hr&gt;</td></tr>
<tr><td valign="top">Headings:</td><td valign="top">&lt;h1&gt;&ensp;&lt;h2&gt;&ensp;&lt;h3&gt;&ensp;&lt;h4&gt;&ensp;&lt;h5&gt;&ensp;&lt;h6&gt;</td></tr>
<tr><td valign="top">Images:</td><td valign="top">&lt;img&gt;</td></tr>
<tr><td valign="top">Lists:</td><td valign="top">&lt;ol&gt;&ensp;&lt;ul&gt;&ensp;&lt;li&gt;&ensp;&lt;dl&gt;&ensp;&lt;dt&gt;&ensp;&lt;dd&gt;</td></tr>
<tr><td valign="top">Tables:</td><td valign="top">&lt;table&gt;&ensp;&lt;thead&gt;&ensp;&lt;tbody&gt;&ensp;&lt;tfoot&gt;&ensp;&lt;tr&gt;&ensp;&lt;td&gt;&ensp;&lt;th&gt;</td></tr>
<tr><td valign="top">Text (block):</td><td valign="top">&lt;p&gt;&ensp;&lt;div&gt;&ensp;&lt;blockquote&gt;&ensp;&lt;details&gt;&ensp;&lt;summary&gt;&ensp;&lt;pre&gt;</td></tr>
<tr><td valign="top">Text (inline):</td><td valign="top">&lt;b&gt;&ensp;&lt;i&gt;&ensp;&lt;strong&gt;&ensp;&lt;em&gt;&ensp;&lt;code&gt;&ensp;&lt;ins&gt;&ensp;&lt;u&gt;&ensp;&lt;del&gt;&ensp;&lt;s&gt;&ensp;&lt;sup&gt;&ensp;&lt;sub&gt;&ensp;&lt;samp&gt;&ensp;&lt;q&gt;&ensp;&lt;var&gt;</td></tr>
<tr><td colspan="2" align="center"><em>Table 92.2 &mdash; GitHub Markdown <strong>WHITELISTED</strong> HTML tags</em></td></tr>
</tr></table>

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
#### <!-- H4 -->GFM  HTML tags &mdash; the grey area

Tags that are not in either the blacklist or the whitelist are a greya area. Things like ```<section>``` work, things like ```<option>``` don't.

A rough rule of thumb is that harmless or informative static tags like ```<section>``` and ```<figure>``` work, tags that have some form of live data or have an interaction like ```<time>``` and ```<option>``` do not work.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
#### <!-- H4 -->GFM whitelisted HTML attributes

In terms of HTML attributes, the following are **WHITELISTED**:

<table align="center"><tr>
<td valign="top">
abbr&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<br>
accept<br>
accept-charset<br>
accesskey<br>
action<br>
align<br>
alt<br>
axis<br>
border<br>
cellpadding<br>
cellspacing<br>
char<br>
charoff<br>
charset<br>
checked<br>
cite<br>
clear<br>
cols<br>
</td><td valign="top">
colspan<br>
color<br>
compact<br>
coords<br>
datetime<br>
dir<br>
disabled<br>
enctype<br>
for<br>
frame<br>
headers<br>
height<br>
href&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<br>
hreflang<br>
hspace<br>
ismap<br>
itemprop<br>
itemscope<br>
</td><td valign="top">
itemtype<br>
label<br>
lang&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<br>
longdesc<br>
maxlength<br>
media<br>
method<br>
multiple<br>
name<br>
nohref<br>
noshade<br>
nowrap<br>
prompt<br>
readonly<br>
rel<br>
rev<br>
rows<br>
rowspan<br>
</td><td valign="top">
rules<br>
scope<br>
selected<br>
shape<br>
size&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<br>
span<br>
src<br>
start<br>
summary<br>
tabindex<br>
target<br>
title<br>
type<br>
usemap<br>
valign<br>
value<br>
vspace<br>
width<br>
</td>
<tr><td colspan="4" align="center"><em>Table 92.3 &mdash; GitHub Markdown <strong>WHITELISTED</strong> HTML attributes</em></td></tr>
</tr></table>

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 92.5.&emsp;&emsp;&nbsp;&thinsp;&hairsp;&thinsp;&hairsp;<!-- H2 -->PracticalSeries Markdown

I haven’t invented my own Mardown *“flavour”*, but I have discovered various workarounds and techniques that give consistency and a visual style to the PracticalSeries Wiki pages, things like the link to the top of the page that appears at the end of each section:

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->

It explains things like the collapsable content tables in the sidebar, badges and buttons, navigation bars a consistent approach to images, tables and captions &c.

I cover all of these *“conventions”* in section xxx.
<br><br><!--END OF PAGE PADDING -->
<hr><!-- BOTTOM LINE (END OF PAGE) -->
<a name="idend"></a><!-- END OF PAGE IDENTIFIER -->