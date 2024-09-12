###### $${\color{white}Top}$$
<img width="896px" src="https://github.com/practicalseries/PS2001-pal-software/wiki/pal-logo-github-wiki.svg?bxno=1436" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-dil-blue.svg"></p>

# 2.&emsp;&nbsp;&nbsp;&puncsp;The controller software and structure
# 90.&emsp;&nbsp;&nbsp;&puncsp;The controller software and structure

All Siemens Simatic Controllers (S7-1500 and S7-1200) are event driven devices, the CPU only ever responds to certain specific events (or interrupts). The CPU responds to a specific event by executing a particular organisation block (OB).

For example, if a CPU is started (either by applying power or switching the device from **STOP** to **RUN**) it will execute the *start-up* organisation block (OB 100). If OB 100 were to call any functions or function blocks, these would also be executed.
<br>

**[:arrow_up: Top](#colorwhitetop)**
<br><br>
### 2.2.1&emsp;&emsp;&nbsp;Cyclic programme execution

The principal event for running the PAL software is the main cyclic event interrupt. 

The Controller triggers a main cyclic event that cause the Controller to write output data to the output cards, read input information from the input cards and then execute the main program cycle by calling organisation block 1 (OB 1), any user programme, and any blocks (FCs or FBs) configured by the user and called from within OB1 will also be executed. 

When the end of OB1 is reached, the Controller retriggers the main cyclic event and the process is repeated indefinitely (see the figure below):


<img src="https://github.com/practicalseries/PS2001-pal-software/wiki/02-0200/02-images/fig-02-01.png" alt="Heading alignment image">
<p align="center"><em>Figure 2.1 &mdash; Cyclic event interrupt (OB 1)</em></p>

**[:arrow_up: Top](#colorwhitetop)**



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
