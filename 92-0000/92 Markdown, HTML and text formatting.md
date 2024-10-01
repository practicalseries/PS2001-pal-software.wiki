<a id="idtop"></a><!-- TOP OF PAGE IDENTIFIER -->

<!-- PAL LOGO AND WEB ID START-->
<img width="896px" src="https://github.com/practicalseries/PS2001-pal-software/wiki/pal-logo-github-wiki.svg?bxno=1436" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-9200--diy-blue.svg"></p>
<!-- PAL LOGO AND WEB ID END-->

# 90.&emsp;&emsp;&puncsp;&thinsp;<!-- H1 -->Markdown, HTML and text formatting

This section covers the standard markdown and GitHub Flavoured Markdown (GFM) formatting techniques available within Wiki pages. It also covers the use of Hypertext Markup Language (HTML) within Wiki pages. 

HTML can be used within Wiki pages to a limited extent (GitHub restricts the range of HTML tags and commands that can be used on its pages), but even this restricted use of HTML within Wiki pages is very useful and generally leads to better formatting on a Wiki page.

#### &emsp;&emsp;&emsp;&emsp;&emsp;<!-- H4 -->A note by the Author

I’ll say right from the start that I’m not the biggest fan of Markdown. I understand the idea, it’s designed to be an easy way to format of plain text and make it into a more readable document. It’s easier to understand than the HTML and CSS (cascading style sheets) used to create web pages, but has roughly the same purpose.

The reason I’m not the biggest fan is that Markdown itself isn’t good enough for today’s documentation requirements, we’re all used to responsive websites with distinct fonts and clever images and animations. Markdown feels a bit like turn of the century websites and is very restrictive in terms of what you can do.

This may be done on purpose, GitHub in particular *(I think)* wants repository documentation to conform to certain styles and have a common appearance (and I have some sympathy for this approach, after all it’s their website and they can impose whatever restrictions they want).

The problem is that Markdown (which ironically is a Mark-up language — I’m not sure I know what the difference is) doesn’t support all the things that are needed to format a document and so things get added and we have GitHub Flavoured Markdown which supports things such as code fragments, task lists &c.. This in itself is also not sufficient and now GitHub Markdown supports certain HTML tags to allow better formatting.

The whole thing is a bit of a mess and is actually quite badly documented. It’s pretty difficult to find out which HTML tags are allowed or not allowed by GitHub. You will spend a lot of time doing Google searches, looking around on the Stack Overflow https://stackoverflow.com/ website and coming across phrases like *“syntactic sugar”*<sup>1</sup>
 
To overcome some of these problems, I’ve put together descriptions of the things that I’ve found out and the various work arounds, I’ve also listed some of the more useful sites that I’ve found *(clearly, I’m not the only one who found the lack of documentation frustrating)*.

In later section I’ve put together a series of conventions that I use on the PracticalSeries Wikis that you may find useful.

Michael Gledhill

> [!NOTE]  
> <sup>1</sup>&emsp;Syntactic sugar: a horrible expression. It refers to features of a programming language that make the code easier to read. I suppose along the lines of *“It sweetens the deal”*.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
#### &emsp;&emsp;&emsp;&emsp;&emsp;<!-- H4 -->Some useful Markdown sites

The following are some useful sites that cover both the basics and the more esoteric aspects of Markdown.

Firstly (for what it is worth), the official GitHub specification for GitHub flavoured markdown:

&emsp;&emsp;&emsp;<!--- Enter URL-->https://github.github.com/gfm/

This is the official specification for what is supported by GFM, it is to a large extent impenetrable and is difficult to understand. Section 4.6 for example, discusses the use of the HTML tag ```<style>``` tag (example 114) and seems to imply it is supported by GFM. Similarly the ```<script>``` tag is used in example 140; both however, are not supported by GFM. Again, the document is confusing and I may be missing something.

Next is a much more useful site:

&emsp;&emsp;&emsp;<!--- Enter URL-->https://www.markdownguide.org/

This site is developed by Matt Cone and is a comprehensive list of what Markdown can do. The only slight problem is that is covers various different types of Markdown alternatives (GitHub Flavoured Markdown is only one of many) and the different variations all support different levels of complexity and function, they are all effectively different version of Markdown.

This site was my goto reference for Markdown and the use of HTML within GitHub flavoured markdown

The following covers the features of Markdown in a concise form, it was written by [John Gruber](https://en.wikipedia.org/wiki/John_Gruber) who, it so happens, invented Markdown:

&emsp;&emsp;&emsp;<!--- Enter URL-->https://daringfireball.net/projects/markdown/basics

There is one other site listed here that is a bit of an oddball, but I think it may turnout to be quite useful, it’s certainly clever:

&emsp;&emsp;&emsp;<!--- Enter URL-->https://pragmaticpineapple.com/adding-custom-html-and-css-to-github-readme/

GitHub Flavoured Markdown supports the use of SVG images. Now it turns out that you can do quite a lot with the SVG format (SVG is really just a container for code that usually renders a graphical image in a vector format). SVG supports the use of a ```ForeignObject``` element and this element can contain HTML and also inline CSS, it is a way around the HTML restrictions imposed by GitHub (given their obsession with security, I’m surprised they allow it).

I haven’t used this yet, I don’t know enough about the SVG content language, but it is intriguing.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->



### 92.1.1&emsp;&emsp;&ensp;&nbsp;&ensp;&puncsp;&thinsp;<!--H3-->How Markdown works

Markdown is written in plain text file with the extension ```.md```. Markdown files are normally created in a text editor (in my case this is Microsoft’s Visual Studio Code or more commonly just VS Code). The following is an extract of the Markdown file for this page:

<br><!-- Leave blank line above -->        <!-- IMAGE TABLE -->
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/92-0000/02-images/fig-92-01.png?bxno=1514" alt="The default GitHub arrangement for a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 91.2 &mdash; The default GitHub arrangement for a Wiki</em></p></td></tr>
</table>
<br><!-- Leave blank line below -->        <!-- IMAGE TABLE END-->

Markdown files are not *“what you see is what you get” (WYSIWIG)* files like Word files, it is encoded plain text.

So what happens once you have written a Markdown file; well, in the case of GitHub Wikis, GitHub uses a Markdown process or (sometimes called a parser) which converts the plain text in the ```.md``` into HTML. This HTML is then made available via the GitHub website to any web browser, as shown:

```mermaid
flowchart LR
A(<br>Markdown text<br>in a **.md** file<br><br>) --> B((Markdown processor))
B --> C{<br>HTML<br><br>}
C --> D[<br>Rendered output<br>in a browser<br><br>]
```

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->

