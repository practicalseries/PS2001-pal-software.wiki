### Wiki contents&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;&thinsp;&hairsp;&puncsp;<img height="15px" src="https://img.shields.io/badge/loc-9202-808080.svg"></p>

<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a class="hlink" href="https://github.com/practicalseries/PS2001-pal-software/wiki/90.05-Basic-components-of-a-Wiki">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- PREVIOUS CHAPTER -->
                <a class="hlink" href="https://github.com/practicalseries/PS2001-pal-software/wiki/90-How-to-build-a-GitHub-Wiki">
                <img height="30px" src="https://psop.uk/wi-u" alt="Previous chapter" title="Previous chapter"></a></td>
        <td align="center"><!-- HOME -->
                <a class="hlink" href="https://github.com/practicalseries/PS2001-pal-software/wiki">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT CHAPTER -->
                <a class="hlink" href="https://github.com/practicalseries/PS2001-pal-software/wiki/99-template">
                <img height="30px" src="https://psop.uk/wi-d" alt="Next chapter" title="Next chapter"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a class="hlink" href="https://github.com/practicalseries/PS2001-pal-software/wiki/99-template">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table><!-- END OF NAVIGATION BAR -->

<!-- PAGE REFERENCES FOR LINKS
https://github.com/practicalseries/PS2001-pal-software/wiki/
Home
CaseNotes
Licence
02-Controller-software-and-structure
02.02-Execution-of-Controller-software
90-How-to-build-a-GitHub-Wiki
91-Imposing-a-folder-structure-on-a-Wiki
92-Markdown,-HTML-and-text-formatting
92.02-Basic-Markdown-and-syntax
99-Template
-->

<!-- CASENOTES -->
&emsp;&emsp;&ensp;&thinsp;&hairsp;<a href="https://github.com/practicalseries/PS2001-pal-software/wiki/CaseNotes">Casenotes</a>

<details><!-- LICENCE -->
<summary>&emsp;&ensp;&nbsp;<a href="https://github.com/practicalseries/PS2001-pal-software/wiki/licence">The licences and other details</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [The Licence](licence#the-licence)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Why did I choose the MIT Licence?](licence#why-did-i-choose-the-mit-licence)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Permissive licences](licence#permissive-licences)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Copyleft licence](licence#copyleft-licence)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Limiting liabilities](licence#limiting-liabilities)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [Which licence to use?](licence#which-licence-to-use)<br>
&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; [A note on spelling](licence#a-note-on-spelling-licence-or-license)<br>
</details>

<details><!-- SECTION 01 -->
<summary><a href="https://github.com/practicalseries/PS2001-pal-software/wiki/Home">1.&emsp;Introducing the PAL</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&thinsp;[1.1. &emsp;&hairsp; &hairsp; The approach taken](home#11the-approach-taken)<br>
&emsp;&emsp;&thinsp;[1.1.1 &ensp;&nbsp;&nbsp;&puncsp;The structure of the software](home#111the-structure-of-the-software)<br>
&emsp;&emsp;&thinsp;[1.1.2 &ensp;&nbsp;&nbsp;&puncsp;The standard modules](home#112the-standard-modules)<br>
&emsp;&emsp;&thinsp;[1.1.3 &ensp;&nbsp;&nbsp;&puncsp;The user interface](home#113the-user-interface)<br>
&emsp;&emsp;&thinsp;[1.1.4 &ensp;&nbsp;&nbsp;&puncsp;Templates and documentation](home#114templates-and-documentation)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Template modules](home#template-modules)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Documentation modules](home#documentation-modules)<br>
&emsp;&emsp;&thinsp;[1.2. &emsp;&hairsp; &hairsp; Background to the Project](home#12background-to-the-project)<br>
&emsp;&emsp;&thinsp;[1.3. &emsp;&hairsp; &hairsp; Regulations and standards](home#13regulations-and-standards)<br>
&emsp;&emsp;&thinsp;[1.4. &emsp;&hairsp; &hairsp; Assumptions and limitations](home#14assumptions-and-limitations)<br>
</details>

<details><!-- SECTION 02 -->
<summary><a href="https://github.com/practicalseries/PS2001-pal-software/wiki/02-controller-software-and-structure">2.&emsp;The controller software and structure</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&thinsp;[2.1. &emsp;&hairsp; &hairsp; Internal structure of the Controllers](02-controller-software-and-structure#21internal-structure-of-the-controllers)<br>
&emsp;&emsp;&thinsp;[2.1.1 &ensp;&nbsp;&nbsp;&puncsp;Programmable blocks](02-controller-software-and-structure#211programmable-blocks)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Organisation blocks (OBs)](02-controller-software-and-structure#organisation-blocks-obs)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Functions (FCs)](02-controller-software-and-structure#functions-fcs)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Function blocks (FBs)](02-controller-software-and-structure#function-blocks-fbs)<br>
&emsp;&emsp;&thinsp;[2.1.2 &ensp;&nbsp;&nbsp;&puncsp;Data storage blocks](02-controller-software-and-structure#212data-storage-blocks)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Data blocks (DBs)](02-controller-software-and-structure#data-blocks-dbs)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Instance data blocks (iDBs)](02-controller-software-and-structure#instance-data-blocks-idbs)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[User data types (UDTs)](02-controller-software-and-structure#user-data-types-udts)<br>
&emsp;&emsp;&thinsp;[2.1.3 &ensp;&nbsp;&nbsp;&puncsp;Built-in system blocks](02-controller-software-and-structure#213built-in-system-blocks)<br>
&emsp;&emsp;&thinsp;[2.1.4 &ensp;&nbsp;&nbsp;&puncsp;Block numbering and quantities](02-controller-software-and-structure#214block-numbering-and-quantities)<br>
&emsp;&emsp;&thinsp;[2.2. &emsp;&hairsp; &hairsp; Execution of Controller software](02.02-execution-of-controller-software#22execution-of-controller-software)<br>
&emsp;&emsp;&thinsp;[2.2.1 &ensp;&nbsp;&nbsp;&puncsp;Cyclic programme execution](02.02-execution-of-controller-software#221cyclic-programme-execution)<br>
</details>

<details><!-- SECTION 90 -->
<summary><a href="https://github.com/practicalseries/PS2001-pal-software/wiki/90-How-to-build-a-GitHub-Wiki">90.&nbsp;&thinsp;How to build a GitHub Wiki</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&thinsp;[90.1. &emsp;&hairsp;&hairsp;What are GitHub Wiki pages?](90-How-to-build-a-GitHub-Wiki#901what-are-github-wiki-pages)<br>
&emsp;&emsp;&thinsp;[90.2. &emsp;&hairsp;&hairsp;Understanding the Wiki pages](90-How-to-build-a-GitHub-Wiki#902understanding-the-wiki-pages)<br>
&emsp;&emsp;&thinsp;[90.3. &emsp;&hairsp;&hairsp;Creating a Wiki for a repository](90-How-to-build-a-GitHub-Wiki#903creating-a-wiki-for-a-repository)<br>
&emsp;&emsp;&thinsp;[90.4. &emsp;&hairsp;&hairsp;Cloning a Wiki to a local machine](90-How-to-build-a-GitHub-Wiki#904cloning-a-wiki-to-a-local-machine)<br>
&emsp;&emsp;&thinsp;[90.5. &emsp;&hairsp;&hairsp;Basic components of a Wiki](90.05-Basic-components-of-a-Wiki#905basic-components-of-a-wiki-page)<br>
&emsp;&emsp;&thinsp;[90.5.1 &ensp;&thinsp;Title bar and revision](90.05-Basic-components-of-a-Wiki#9051title-bar-and-revision)<br>
&emsp;&emsp;&thinsp;[90.5.2 &ensp;&thinsp;Contents area](90.05-Basic-components-of-a-Wiki#9052contents-area)<br>
&emsp;&emsp;&thinsp;[90.5.3 &ensp;&thinsp;Listing pages in the order you want](90.05-Basic-components-of-a-Wiki#9053listing-pages-in-the-order-you-want)<br>
&emsp;&emsp;&thinsp;[90.6. &emsp;&hairsp;&hairsp;Sidebars and footers](90.05-Basic-components-of-a-Wiki#906sidebars-and-footers)<br>
&emsp;&emsp;&thinsp;[90.6.1 &ensp;&thinsp;What are sidebars and footers?](90.05-Basic-components-of-a-Wiki#9061what-are-sidebars-and-footers)<br>
&emsp;&emsp;&thinsp;[90.6.2 &ensp;&thinsp;Create a sidebar or footer in GitHub](90.05-Basic-components-of-a-Wiki#9062create-a-sidebar-or-footer-in-github)<br>
&emsp;&emsp;&thinsp;[90.6.3 &ensp;&thinsp;Create a sidebar or footer locally](90.05-Basic-components-of-a-Wiki#9063create-a-sidebar-or-footer-locally)<br>
</details>

<details><!-- SECTION 91 -->
<summary><a href="https://github.com/practicalseries/PS2001-pal-software/wiki/91-imposing-a-folder-structure-on-a-wiki">91.&nbsp;&thinsp;Imposing a folder structure on a Wiki</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&thinsp;[91.1. &emsp;&hairsp;&hairsp;The default arrangement](91-imposing-a-folder-structure-on-a-wiki#911the-default-arrangement)<br>
&emsp;&emsp;&thinsp;[91.2. &emsp;&hairsp;&hairsp;A practical Wiki folder structure](91-imposing-a-folder-structure-on-a-wiki#912a-practical-wiki-folder-structure)<br>
&emsp;&emsp;&thinsp;[91.2.1 &ensp;&thinsp;Page Numbering in the Wiki](91-imposing-a-folder-structure-on-a-wiki#9121page-numbering-in-the-wiki-structure)<br>
&emsp;&emsp;&thinsp;[91.2.2 &ensp;&thinsp;Rules for page numbering](91-imposing-a-folder-structure-on-a-wiki#9122rules-for-page-numbering)<br>
&emsp;&emsp;&thinsp;[91.2.2 &ensp;&thinsp;Subfolder names for Wiki pages](91-imposing-a-folder-structure-on-a-wiki#9123subfolder-names-for-wiki-pages)<br>
&emsp;&emsp;&thinsp;[91.2.3 &ensp;&thinsp;Page names for Wiki pages](91-imposing-a-folder-structure-on-a-wiki#9124page-names-for-wiki-pages)<br>
&emsp;&emsp;&thinsp;[91.2.4 &ensp;&thinsp;Storing images and other data](91-imposing-a-folder-structure-on-a-wiki#9125storing-images-and-other-data)<br>
</details>

<details open><!-- SECTION 92 -->
<summary><a href="https://github.com/practicalseries/PS2001-pal-software/wiki/92-Markdown,-HTML-and-text-formatting">92.&nbsp;&thinsp;Markdown, HTML and text formatting</a>
</summary><!-- BLANK LINE BELOW -->

&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[A note by the Author](92-Markdown,-HTML-and-text-formatting#a-note-by-the-author)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Some useful Markdown sites](92-Markdown,-HTML-and-text-formatting#some-useful-markdown-sites)<br>
&emsp;&emsp;&thinsp;[92.1. &emsp;&hairsp;&hairsp;An overview of Markdown](92-Markdown,-HTML-and-text-formatting#921an-overview-of-markdown)<br>
&emsp;&emsp;&thinsp;[92.1.1 &ensp;&thinsp;How Markdown works](92-Markdown,-HTML-and-text-formatting#9211how-markdown-works)<br>
&emsp;&emsp;&thinsp;[92.1.2 &ensp;&thinsp;Markdown flavours](92-Markdown,-HTML-and-text-formatting#9212markdown-flavours)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[GitHub Flavoured Markdown (GFM)](92-Markdown,-HTML-and-text-formatting#github-flavoured-markdown-gfm)<br>
&emsp;&emsp;&thinsp;[92.1.3 &ensp;&thinsp;PracticalSeries Markdown](92-Markdown,-HTML-and-text-formatting#9213practicalseries-markdown)<br>
&emsp;&emsp;&thinsp;[92.2. &emsp;&hairsp;&hairsp;Basic Markdown and syntax](92.02-Basic-Markdown-and-syntax#922basic-markdown-and-syntax)<br>
&emsp;&emsp;&thinsp;[92.2.1 &ensp;&thinsp;Body text and fonts](92.02-Basic-Markdown-and-syntax#9221body-text-and-fonts)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Body text responsive design](92.02-Basic-Markdown-and-syntax#body-text-responsive-design)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Body text in sidebars and footers](92.02-Basic-Markdown-and-syntax#body-text-in-sidebars-and-footers)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Body text examples](92.02-Basic-Markdown-and-syntax#body-text-examples)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Alignment of Body text](92.02-Basic-Markdown-and-syntax#alignment-of-body-text)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Body text properties](92.02-Basic-Markdown-and-syntax#body-text-properties)<br>
&emsp;&emsp;&thinsp;[92.2.2 &ensp;&thinsp;Headings](92.02-Basic-Markdown-and-syntax#9222headings)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Heading Markdown rules](92.02-Basic-Markdown-and-syntax#heading-markdown-rules)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Heading examples](92.02-Basic-Markdown-and-syntax#heading-examples)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Heading properties](92.02-Basic-Markdown-and-syntax#heading-properties)<br>
&emsp;&emsp;&emsp;&emsp;&emsp; &hairsp;&thinsp;&thinsp;[Heading alternatives](92.02-Basic-Markdown-and-syntax#heading-alternatives)<br>
</details>

<details><!-- SECTION 99 -->
<summary><a href="https://github.com/practicalseries/PS2001-pal-software/wiki/99-Template">99.&nbsp;&thinsp;Template</a>
</summary>
</details>

<table align="center"><tr><!-- END OF PAGE -->
        <td><a href="#idend"><strong>⬇️ End of page</strong></a></td>
</tr></table>