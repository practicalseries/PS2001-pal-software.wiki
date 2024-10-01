<a id="idtop"></a><!-- TOP OF PAGE IDENTIFIER -->

<!-- PAL LOGO AND WEB ID START-->
<img width="896px" src="https://github.com/practicalseries/PS2001-pal-software/wiki/pal-logo-github-wiki.svg?bxno=1436" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-9200--diy-blue.svg"></p>
<!-- PAL LOGO AND WEB ID END-->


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


<table>
2 <thead>
3 <tr class="header">
4 <th style="text-align: left;">Syntax</th>
5 <th style="text-align: center;">Description</th>
6 <th style="text-align: right;">Test Text</th>
7 </tr>
8 </thead>
9 <tbody>
10 <tr class="odd">
11 <td style="text-align: left;">Header</td>
12 <td style="text-align: center;">Title<br>line 2</td>
13 <td style="vertical-align: bottom;">Here’s this</td>
14 </tr>
15 <tr class="even">
16 <td style="text-align: left;">Paragraph</td>
17 <td style="text-align: center;">Text</td>
18 <td style="text-align: right;">And more</td>
19 </tr>
20 </tbody>
21 </table>