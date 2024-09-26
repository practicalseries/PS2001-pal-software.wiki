<a id="idtop"></a> 

<img width="896px" src="https://github.com/practicalseries/PS2001-pal-software/wiki/pal-logo-github-wiki.svg?bxno=1436" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-9200--diy-blue.svg"></p>

# 92.&emsp;&emsp;&puncsp;&thinsp;Imposing a folder structure on a Wiki

It is perfectly possible to impose a folder structure on a GitHub Wiki, but it is not possible to do so within GitHub itself. It must be done in a local repository (I use VS Code as my editor) and the folders then pushed back to GitHub.

It should be noted that GitHub largely ignores any applied folder structure, it will list any markdown files (files ending ```.md```) in its contents area and allow them to be accessed without referring to the folder structure (see section xxx). Other files need to be referred to (as a minimum) with the full path from the root directory of the Wiki (I.e. all folders and subfolders that follow the ```/wiki/``` directory).

The big advantage to using a folder structure is that it allows different sidebars and footers for the pages in each subfolder.

**[:arrow_up: Top](#idtop)**
<br><br>
## 92.1.&emsp;&emsp;&puncsp;&thinsp;&thinsp;&thinsp;&puncsp;The default arrangement

By default, any page created by GitHub in a Wiki will be in the repository folder:

&emsp;&emsp;&emsp;h<span>ttps://github.com/<em><strong>[user]</strong></em>/<em><strong>[repositoryName]</strong></em>/wiki</span>

In the case of the PAL Software Wiki, it is in:

&emsp;&emsp;&emsp;https://github.com/practicalseries/PS2001-pal-software/wiki

Entering the above link in a web browser will take you to the Home page of the PAL Software Wiki:

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/92-0000/02-images/fig-92-01.png?bxno=1513" alt="The PAL Software Wiki home page"></td></tr>
<tr><td><p align="center"><em>Figure 92.1 &mdash; The PAL Software Wiki home page</em></p></td></tr>
</table>
<br>

In actuality, the link should be:

&emsp;&emsp;&emsp;https://github.com/practicalseries/PS2001-pal-software/wiki/home

Or more properly still:

&emsp;&emsp;&emsp;https://github.com/practicalseries/PS2001-pal-software/wiki/home.md

> [!NOTE]  
> All of these work (the reason it is not necessary to use the home addition or the file extension is that the GitHub Wiki server know that if no page is specified, it will default to the home page. This is similar to a website not having to specify index.html in their base URL).

To link to another page, the name of the page must be included:

&emsp;&emsp;&emsp;https://github.com/practicalseries/PS2001-pal-software/wiki/99-Template

The above will link to the template page **(note, if any spaces are in the name they must be replaced with a dash)**

If all the Wiki pages were built using GitHub and if that Wiki repository were copied to a local machine, everything would be in one directory, like this:

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/92-0000/02-images/fig-92-02.png?bxno=1513" alt="The default GitHub arrangement for a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 92.2 &mdash; The default GitHub arrangement for a Wiki</em></p></td></tr>
</table>
<br>

Managing the repository locally gives much more flexibility to the structure of the repository. 

**[:arrow_up: Top](#idtop)**
<br><br>
## 92.2.&emsp;&emsp;&nbsp;&nbsp;&nbsp;&nbsp;A practical Wiki folder structure

The default arrangement may be enough for small Wikis, but it is not sufficient for more complex Wikis like the PracticalSeries (PS) Wiki repositories, these contain quite comprehensive sets of documentation and need a little more sophistication. This sophistication is achieved by storing each Wiki page in its own subfolder.

The mechanism described here is the one used throughout the PracticalSeries Wiki pages *(the ones you are looking at now)*.

There are two principal reasons for using a folder structure within a Wiki:

1. It allows each page to have its own, individual sidebar and footer

2. It allows the pages to be better organised, each page subfolder has its own folders for images and data

The PAL Software Wiki only has the Home page, a common logo image and the home page sidebar and footer in the root directory of the Wiki repository:

* ```Home.md```

* ```pal-logo-github-wiki.svg```

* ```_Sidebar.md```

* ```_Footer.md```

All the other pages (including this one) are in their own subfolder. This page (```92 Imposing a folder structure on a Wiki.md```), for example, is in the folder ```92-0000 ```, it can be seen here in VS Code:

[//]: # (This is a comment.)
[//]: # (This is a comment on a new line.)
<!-- Comment line -->

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/92-0000/02-images/fig-92-02.png?bxno=1513" alt="The default GitHub arrangement for a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 92.2 &mdash; The default GitHub arrangement for a Wiki</em></p></td></tr>
</table>
<br>






























<hr>




GitHub Wiki pages have various standard (and in some cases, optional) components. These can be seen by examining the PAL Software Wiki home page as it currently appears (below):

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/91-0000/02-images/fig-91-01.png?bxno=1513" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 91.1 &mdash; The PAL Software Wiki home page</em></p></td></tr>
</table>
<br>

The GitHub Wiki pages are all hosted and constructed by GitHub itself and GitHub applies a certain structure to the page: Title, revision information, Contents (pages) list, sidebar and footer.

Taking them in order:

**[:arrow_up: Top](#idtop)**
<br><br>
## 91.1.&emsp;&emsp;&ensp;&ensp;&puncsp;Title bar and revision

At the top left is the title of the particular page (point 1 in the above image, **Home** in this case). The title is always the name of the ```.md``` file containing the content of the page (in this case the file is called ```Home.md``` and the page title is thus “**Home**”).

Beneath the title is the revision information (point 2 in the above image), this again is generated by GitHub. It shows the user name of the last person to edit the page, when the page was edited and how many revisions of the particular page exist.

Clicking the number of revisions (*2 revisions* in this case), will take you to the History page and list all the changes that have been made to the particular Wiki page *(remember the Wiki is a repository in its own right)*.

**[:arrow_up: Top](#idtop)**
<br><br>
## 91.2.&emsp;&emsp;&puncsp;&thinsp;&thinsp;&thinsp;&puncsp;Contents area

The third point (point 3 in Figure 91.1) is the Contents or Pages area, this contains a list of all the pages present in the Wiki. Clicking the little arrow will expand the area, for the PAL Software Wiki it looks like this:

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/91-0000/02-images/fig-91-02.png?bxno=1513" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 91.2 &mdash; The Wiki contents page</em></p></td></tr>
</table>
<br>

When expanded, the headings within a page are shown in black *(it irritates me the way these headings break across lines)*.

I’ll say right from the start I’m not a fan of the default Contents area and I don’t use it. It would be nice if there was a way to turn it off.

I can see what GitHub is doing, it is making sure that all the pages in the Wiki are accessible, the problem I have is the way it does it:

The order of the pages in the Pages area is listed in alphanumeric order (based on the ASCII table https://www.ascii-code.com/). 

Let’s say that a Wiki numbers its pages by Chapter and Section and has multiple instances of each. if pages were numbered directly with Chapter, Section and Division then the following pages:

&emsp;&emsp;&emsp;```5.5 The fifth section in chapter five```

And

&emsp;&emsp;&emsp;```5.10 The tenth section in chapter five```

Would appear in the Pages area as:

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/91-0000/02-images/fig-91-03.png?bxno=1513" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 91.3 &mdash; Pages listed in the wrong order</em></p></td></tr>
</table>
<br>

I.e. the *5.10* Section appears before the *5.5* Section. GitHub puts them in the wrong order.

It’s even worse if there are no section numbers and the pages are just given a title, under these circumstances the pages will appear in alphabetical order and this is probably not the order that is required.

**[:arrow_up: Top](#idtop)**
<br><br>
### 91.2.1&emsp;&emsp;&ensp;&nbsp;&ensp;&puncsp;&thinsp;Listing pages in the order you want

The best way to get around the problem is to give pages a numbering structure, let’s say Chapter, Section and Division, each being a two-digit number with leading zeros. 

This can be seen in the following example:

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/91-0000/02-images/fig-91-04.png?bxno=1513" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 91.4 &mdash; Pages listed in the right order</em></p></td></tr>
</table>
<br>

The key is to always use leading zeros. This arrangement always works.

To summarise, the rules for this naming convention are:

Pages that start with a new Chapter should be named:

```Cc Chapter title text.md```

Pages that start with a new Section should be named:

```Cc.Ss Section title text.md```

And pages that start with a new Division should be named:

```Cc.Ss.Dd Division title text.md```

The rules are thus:

1. ```Cc```, ```Ss``` and ```Dd``` must always be two numerical digits, leading spaces must be used where necessary

2. ```Ss``` and ```Dd``` must be preceded by a full stop character ```.```, i.e. ```.Ss``` and ```.Dd``

3. The title text must be separated from the last numerical digit with a space character

4. The title text (the ```.md``` filename) must be correctly capitalised (this is how GitHub will generate the title).

**[:arrow_up: Top](#idtop)**
<br><br>
## 91.3.&emsp;&emsp;&puncsp;&thinsp;&thinsp;&thinsp;&puncsp;Sidebars and footers

The sidebar and footer are optional components of the GitHub Wiki and are configurable by the user.

In Figure 91.1, the sidebar (point 4) is located in the top-right area below the GitHub generated Contents/pages section. The footer is at the bottom of the page (point 5).

By default there will be no sidebar or footer.

**[:arrow_up: Top](#idtop)**
<br><br>
### 91.3.1&emsp;&emsp;&ensp;&nbsp;&ensp;&puncsp;&thinsp;What are sidebars and footers?

In the simplest terms, a sidebar is a common area to top-right of all Wiki document pages. When you create a sidebar (see below), that sidebar will appear on every page in the Wiki. 

Similarly, a footer is a common area that will, once created, appear at the bottom of every page in the Wiki.

GitHub, I think, intends the sidebar to hold a custom navigation list that allows the user to specify the order in which pages appear &c. The footer is intended to hold common information such as a copyright or licence message.

GitHub intends the sidebar and footer to be simple elements that are common to all pages.

This approach may be fine for GitHub, but the PAL Software Wiki needs something a bit more advanced. The navigation tables shown in Figure 91.1 above (with the arrows and home symbol) take the user to previous or next chapters and pages, consequently, these have to be adaptable from one page to the next and this requires each page to have unique (ish) sidebars and footers.

It is possible to have separate sidebars and footers on each page, however GitHub does not explain how to do it. This template contains a full description of how to have different sidebars and footers for each Wiki page, it is explained fully in section xxx.

First of all let’s examine what GitHub intended with a sidebar and a footer:

**[:arrow_up: Top](#idtop)**
<br><br>
### 91.3.2&emsp;&emsp;&ensp;&nbsp;&nbsp;&nbsp;&puncsp;Create a sidebar or footer in GitHub

If no sidebar or footer exists, GitHub will prompt for them to be made on the Home page:

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/91-0000/02-images/fig-91-05.png?bxno=1513" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 91.5 &mdash; Creating a sidebar or footer</em></p></td></tr>
</table>
<br>

Clicking either option will open the correct editor and allow entries to be made.

Sidebars and footers that already exist can be edited from the home page by clicking the pencil symbols at the top right of each area (highlighted below for the sidebar):

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/91-0000/02-images/fig-91-06.png?bxno=1513" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 91.6 &mdash; Editing a sidebar or footer</em></p></td></tr>
</table>
<br>

Creating a sidebar or footer using this method creates common sidebars and footers that are visible on every page of the Wiki. Section xxx explains how to create individual sidebar and footer areas for each page.

**[:arrow_up: Top](#idtop)**
<br><br>
### 91.3.3&emsp;&emsp;&ensp;&nbsp;&nbsp;&nbsp;&puncsp;Create a sidebar or footer locally

Sidebars and footers can also be created in a local copy of the Wiki and then pushed to GitHub, I use VS Code as my local text editor (hence the images below).

The sidebar and footer are stored in the files ```_Sidebar.md``` and ```_Footer.md``` in the root directory of the local repository. This can be seen below, the ```_Sidebar.md``` file is shown:

<br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/91-0000/02-images/fig-91-07.png?bxno=1513" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 91.7 &mdash; Editing a sidebar or footer in VS Code</em></p></td></tr>
</table>
<br>

Creating or changing these files within VS Code and pushing the changes to GitHub will change the common sidebar and footer used by all pages.

**[:arrow_up: Top](#idtop)**