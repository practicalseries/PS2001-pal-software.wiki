###### $${\color{white}Top}$$
<img width="896px" src="https://practicalseries.com/2001-pal/00-comres/11-resources/02-images/pal-logo-github-wiki.svg?bxno=1144" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-dij-blue.svg"></p>

## 2.2.&emsp;&emsp;Execution of Controller software

All Siemens Simatic Controllers (S7-1500 and S7-1200) are event driven devices, the CPU only ever responds to certain specific events (or interrupts). The CPU responds to a specific event by executing a particular organisation block (OB).

For example, if a CPU is started (either by applying power or switching the device from **STOP** to **RUN**) it will execute the *start-up* organisation block (OB 100). If OB 100 were to call any functions or function blocks, these would also be executed.
<br>

**[:arrow_up: Top](#colorwhitetop)**
<br><br>
### 2.2.1&emsp;&emsp;&nbsp;Cyclic programme execution

The principal event for running the PAL software is the main cyclic event interrupt. 

The Controller triggers a main cyclic event that cause the Controller to write output data to the output cards, read input information from the input cards and then execute the main program cycle by calling organisation block 1 (OB 1), any user programme, and any blocks (FCs or FBs) configured by the user and called from within OB1 will also be executed. 

When the end of OB1 is reached, the Controller retriggers the main cyclic event and the process is repeated indefinitely (see the figure below):


<img src="https://github.com/practicalseries/PS2001-pal-software/wiki/02-0200-controller/02-images/fig-02-01.png" alt="Heading alignment image">
<p align="center"><em>Figure 2.1 &mdash; Cyclic event interrupt (OB 1)</em></p>

**[:arrow_up: Top](#colorwhitetop)**
