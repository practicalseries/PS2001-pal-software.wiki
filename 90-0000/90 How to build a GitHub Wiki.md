###### $${\color{white}Top}$$
<img width="896px" src="https://github.com/practicalseries/PS2001-pal-software/wiki/pal-logo-github-wiki.svg?bxno=1436" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-dil-blue.svg"></p>

# 90.&nbsp;&nbsp;&puncsp;&puncsp;&thinsp;How to build a GitHub Wiki

### 2.1.1&emsp;&emsp;&nbsp;Programmable blocks
### 90.1.1&emsp;&emsp;&nbsp;Programmable blocks





This page originally started life as a template page, a set of examples that I could quickly access and copy to the more relevant Wiki pages in this repository.

In doing so, I realised that there are various techniques (some might call them hacks) to get around the limitations of GitHub flavoured markdown (GFM), I also realised that while many features of the Wiki are documented by GitHub:

The GitHub documentation 

&emsp;&emsp;&emsp;https://docs.github.com/en/enterprise-cloud@latest

Select **Get started** and then **Writing on GitHub**.

The explanations don’t always cover everything (or at least the explanations can be hard to find).

The upshot of all this is that what started as a simple template page has become a bit of a tutorial for producing GitHub Wiki files. I hope you find it useful.

The explanations in the GitHub documentation don’t always cover everything (or at least the explanations can be hard to find) and you end up looking around all sorts of websites to find the information.

The upshot of all this is that what started as a simple template page has become a bit of a tutorial for producing GitHub Wiki files. I hope you find it useful.
<br>

**[:arrow_up: Top](#colorwhitetop)**
<br><br>
## 90.1.&emsp;&puncsp;&thinsp;What are GitHub Wiki pages?

GitHub Wikis *(as they are called)* are simply a set of pages where the documentation for a repository can be stored.

GitHub Wiki pages are constructed using the same markdown language used in ```readme.md``` files (more or less, there are some minor differences<sup>1</sup>)

Every repository in GitHub can have Wiki pages, it’s a built-in function of GitHub. The Wiki option appears in the top bar of the repository, point 1 in the figure below:

> [!NOTE]
> <sup>1</sup>&emsp;I’m not sure why there are differences, it seems a bit arbitrary. The main difference is that the ```[^1]:``` footnote format available in ```readme.md``` files is not supported in Wikis. I will document the differences as I find them in the template section of this Wiki.

<br><br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/90-0000/02-images/fig-90-01.png?bxno=0936" alt="Accessing a Wiki"></td></tr>
<tr><td><p align="center"><em>Figure 90.1 &mdash; Accessing a Wiki</em></p></td></tr>
</table>
<br><br>

Wiki pages are enabled for a new repository by default, but can be disabled if required.

To disable the Wiki option for a repository, click **Settings** (point 2 in the figure above), select **General** in the left-hand menu bar and then in the **Features** area (main section) untick the **Wikis** box:

<br>

<br><br>
<table align="center">
<tr><td><img src="https://github.com/practicalseries/PS2001-pal-software/wiki/90-0000/02-images/fig-90-02.png?bxno=0944" alt="Disabling a Wiki">
<tr><td><p align="center"><em>Figure 90.1 &mdash; Disabling a Wiki</em></p></td></tr>
</table>
<br><br>
<br>

> [!NOTE]
> Disabling a Wiki does not delete it, it simply stops it being accessed. Re-enabling a disabled Wiki will put it back just as it was (it is even possible to push changes to a disabled Wiki from a local repository).


**[:arrow_up: Top](#colorwhitetop)**
<br><br>
## 90.2.&emsp;&puncsp;&thinsp;Understanding the Wiki pages

The way the Wiki pages work and the way they link to a repository takes a bit of getting used to. In its simplest form a GitHub Wiki document is just a markdown file (just like ```readme.md```) that lives in a separate area of a GitHub repository. In practice (and this can be slightly hard to grasp) it doesn’t actually get stored in the main repository (although it has the same start to its URL). For example, the ``readme.md`` file in the PS2001-PAL Software repository has the following URL:

&emsp;&emsp;&emsp;https://github.com/practicalseries/PS2001-pal-software/blob/master/README.md

The home (landing) page for the Wiki documents for the same repository is:

&emsp;&emsp;&emsp;https://github.com/practicalseries/PS2001-pal-software/wiki

They both start with ```https://github.com/practicalseries/PS2001-pal-software/``` but the main repository is in the folder ```/blob/```, the Wiki files are under a different folder ```/wiki/```. This ```wiki``` folder is completely separate to the main folder.

If you were to pull the PS2001 PAL software repository to a local machine, the Wiki files would not be present within the local repository.

The Wiki pages are in fact a repository in their own right, they are associated with the main repository (PS2001-pal-software in this case) but are not part of it.
<br>

**[:arrow_up: Top](#colorwhitetop)**
<br><br>





<br>

**[:arrow_up: Top](#colorwhitetop)**
<br><br>



<hr>
Lorem ipsum dolor sit amet, consectetur adipiscing elit. In consectetur tortor a tortor ornare, non pretium diam faucibus. Morbi ut mollis dolor, nec pretium tellus. Suspendisse ornare neque placerat orci aliquam, eu sodales dui blandit. Maecenas nec risus vel magna blandit euismod. Suspendisse id finibus purus. Nam ultricies non sapien ac rutrum. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia curae; Quisque tempus dui lacus, sed imperdiet lectus tincidunt sed. In non placerat neque. Fusce id aliquam nibh, tempor efficitur diam. Nam tristique venenatis sem, eu pellentesque odio eleifend vel.

Ut nec dignissim justo, quis auctor felis. Morbi fringilla ex sit amet nulla auctor, nec molestie massa viverra. In vulputate augue orci, finibus congue erat tincidunt eu. Nulla ultrices pharetra felis et imperdiet. Fusce eget cursus risus. Nam pretium id augue porta vehicula. Vivamus et velit id nisl tristique scelerisque eu non ex. Mauris nec congue ipsum. Fusce orci turpis, egestas at posuere eget, volutpat eu dolor.

Vestibulum eu luctus augue, quis tempus lectus. Nulla facilisi. Praesent non magna et tortor porttitor feugiat vitae sed dolor. Nulla commodo lacinia ante eu pretium. Nam commodo at tellus at varius. In ornare nulla vel justo mollis laoreet. Sed ornare fringilla erat eu gravida. Nam quis velit nunc. Nam at nulla a est venenatis lacinia in at odio. Etiam varius feugiat ullamcorper. Donec tempus massa in nibh egestas consectetur.

Vivamus eu dolor euismod libero porta porttitor nec in diam. Aenean augue felis, viverra eget suscipit at, euismod sed sapien. Suspendisse auctor neque pulvinar sollicitudin lobortis. Integer rhoncus eleifend mattis. Nunc eget eros id est volutpat convallis. Nullam rutrum a sem sit amet rutrum. Vivamus lobortis neque non quam luctus, nec molestie sapien auctor. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Nullam mi augue, malesuada at tincidunt ac, consequat vel urna. Vivamus tempus, lacus in mattis sollicitudin, lectus metus tempus justo, sed euismod tellus neque id leo. Praesent vel mauris varius, aliquet magna eu, condimentum leo. Donec ligula nunc, laoreet ut ultrices at, condimentum varius velit. Nullam molestie massa nulla, non ornare felis semper ac. Curabitur condimentum mauris et elit congue dictum. Etiam a accumsan nulla, sit amet hendrerit mi.

In lacinia purus magna, in venenatis metus volutpat sed. Vivamus viverra rutrum metus ut lacinia. Ut sed mauris et eros condimentum accumsan. Aliquam varius et dui ut posuere. In porta nisl vel tincidunt aliquet. Proin euismod sit amet lectus non imperdiet. Donec ultrices lectus nisl, commodo vehicula ligula tempor non. Morbi sed scelerisque augue. Sed interdum mattis dolor non ultrices.

Curabitur non porta velit. Nulla finibus dictum lectus, at condimentum urna posuere quis. Vestibulum elit nisl, aliquet ac dolor maximus, feugiat laoreet purus. Curabitur pulvinar libero ex, et aliquam ex pretium id. Donec eget elementum nunc, id consequat lacus. Suspendisse felis nunc, ullamcorper ac arcu non, feugiat gravida arcu. Praesent id sapien dolor. Curabitur aliquam ex non urna interdum condimentum. Aliquam ac libero vel arcu tristique vulputate. Phasellus tincidunt, lorem vitae dapibus vulputate, lorem quam pulvinar neque, tristique mollis leo libero quis lacus.

Nam eu lectus ligula. Nam posuere sapien vitae quam scelerisque, ac malesuada arcu ultrices. Curabitur at mollis leo. Vivamus gravida rutrum porta. In imperdiet tristique libero, ac euismod dui cursus vitae. Suspendisse eget tristique purus, at imperdiet ipsum. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Vivamus mi lorem, luctus et pharetra a, cursus a nisl. Morbi at pretium nisl.

<hr>

**[:arrow_up: Top](#colorwhitetop)**
