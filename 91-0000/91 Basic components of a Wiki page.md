<a id="idtop"></a> 

<img width="896px" src="https://github.com/practicalseries/PS2001-pal-software/wiki/pal-logo-github-wiki.svg?bxno=1436" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-diw-blue.svg"></p>

# 91.&emsp;&emsp;&nbsp;&thinsp;&hairsp;Basic components of a Wiki page

GitHub Wiki pages have various standard (and in some cases, optional) components. These can be seen by examining the PAL Software Wiki home page as it currently appears (below):

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/91-0000/02-images/fig-91-01.png?bxno=0940" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 91.1 &mdash; The PAL Software Wiki home page</em></p></td></tr>
</table>
<br>




































Wiki pages are enabled for a new repository by default, but can be disabled if required.

To disable the Wiki option for a repository, click **Settings** (point 2 in the figure above), select **General** in the left-hand menu bar and then in the **Features** area (main section) untick the **Wikis** box:

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/90-0000/02-images/fig-90-02.png?bxno=0944" alt="Disabling a Wiki">
<tr><td><p align="center"><em>Figure 90.2 &mdash; Disabling a Wiki</em></p></td></tr>
</table>
<br>

> [!NOTE]
> Disabling a Wiki does not delete it, it simply stops it being accessed. Re-enabling a disabled Wiki will put it back just as it was (it is even possible to push changes to a disabled Wiki from a local repository).


**[:arrow_up: Top](#idtop)**
<br><br>
## 90.2.&emsp;&emsp;&nbsp;&thinsp;&hairsp;&thinsp;&hairsp;Understanding the Wiki pages

The way the Wiki pages work and the way they link to a repository takes a bit of getting used to. In its simplest form a GitHub Wiki document is just a markdown file (just like ```readme.md```) that lives in a separate area of a GitHub repository. In practice (and this can be slightly hard to grasp) it doesn’t actually get stored in the main repository (although it has the same start to its URL). For example, the ``readme.md`` file in the PS2001-PAL Software repository has the following URL:

&emsp;&emsp;&emsp;https://github.com/practicalseries/PS2001-pal-software/blob/master/README.md

The home (landing) page for the Wiki documents for the same repository is:

&emsp;&emsp;&emsp;https://github.com/practicalseries/PS2001-pal-software/wiki

They both start with ```https://github.com/practicalseries/PS2001-pal-software/``` but the main repository is in the folder ```/blob/```, the Wiki files are under a different folder ```/wiki/```. This ```wiki``` folder is completely separate to the main folder.

If you were to pull the PS2001 PAL software repository to a local machine, the Wiki files would not be present within the local repository.

The Wiki pages are in fact a repository in their own right, they are associated with the main repository (PS2001-pal-software in this case) but are not part of it.
<br>

**[:arrow_up: Top](#idtop)**
<br><br>
## 90.3.&emsp;&emsp;&puncsp;&thinsp;&thinsp;&thinsp;&puncsp;Creating a Wiki for a repository

This bit is easy, in the main repository, click the Wiki link at the top:

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/90-0000/02-images/fig-90-03.png?bxno=0936" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 90.3 &mdash; Creating a Wiki</em></p></td></tr>
</table>
<br>

This opens the create first page screen:

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/90-0000/02-images/fig-90-04.png?bxno=0936" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 90.4 &mdash; Create the first page</em></p></td></tr>
</table>
<br>

Click **Create the first page** button:

This creates the main page of the Wiki; this page is always called ```Home``` (it’s actually called ```Home.md```):

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/90-0000/02-images/fig-90-05.png?bxno=0936" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 90.5 &mdash; Home page</em></p></td></tr>
</table>
<br>

The important thing to note here is the Edit mode: this is automatically set to Markdown which is usually the best options. The other choices are:

* AcsiiDoc
* Creole
* MediaWiki
* Org-mode
* Pod
* RDoc
* Textile
* reStructuredText

I’m not sure if any of these are better than Markdown (they all seem to do the same things in different ways, see here https://hyperpolyglot.org/lightweight-markup) I’ve not had time to learn them all, from what I’ve seen on Google, AsciiDoc perhaps has more flexibility, but seems hard to use. 

For the purpose of everything in this document, I’m using Markdown.

To create the page, click **Save page** and that’s it, clicking the Wiki link on the top line of the repository will show the new Home page:

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/90-0000/02-images/fig-90-06.png?bxno=0936" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 90.6 &mdash; The newly created Wiki</em></p></td></tr>
</table>
<br>

**[:arrow_up: Top](#idtop)**
<br><br>

## 90.4.&emsp;&emsp;&puncsp;&nbsp;&thinsp;&thinsp;Cloning a Wiki to a local machine

The Wiki repository can be opened locally on a machine using the “**clone this wiki locally**” link on any Wiki page, clicking the link copies the wiki link to the clipboard, in this case it is:

https://github.com/practicalseries/PS2001-pal-software.wiki.git

To make a local copy of this repository using VS Code:

1. open a new VS Code window and do the following:

2. Select Source Control (in the left bar), ```Ctrl+Shift+G```

3. Select **Clone Repository** 

4. Paste the link above into the editor as shown below:

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/90-0000/02-images/fig-90-07.png?bxno=0936" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 90.7 &mdash; Clone a local copy of a Wiki</em></p></td></tr>
</table>
<br>

5. Hit **enter** and when prompted select **open the repository**, the PS2001 PAL Software Wiki looks like this:

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/90-0000/02-images/fig-90-08.png?bxno=0936" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 90.8 &mdash; A local copy of the Wiki</em></p></td></tr>
</table>
<br>

This is now a cloned copy of the Wiki on a local machine.

<br>

**[:arrow_up: Top](#idtop)**
<br><br>