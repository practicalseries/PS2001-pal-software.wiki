<a name="idtop"></a><!-- TOP OF PAGE IDENTIFIER -->

<!-- PAL LOGO AND WEB ID START-->
<img width="896px" src="https://github.com/practicalseries/PS2001-pal-software/wiki/pal-logo-github-wiki.svg?bxno=1436" alt="PAL Logo showing Wiki Documentation heading">
<p align="right"><img height="18px" src="https://img.shields.io/badge/Web_ID-0200--djc-blue.svg"></p>
<!-- PAL LOGO AND WEB ID END-->

# 2.&emsp;&emsp;&emsp;<!-- H1 -->The controller software and structure

The PAL software is intended to run within the S7-1500 and S7-1200 ranges of Siemens Simatic Controllers, as such the PAL software must be compatible with the internal structures present within these Controllers.

The S7-1500 and S7-1200 ranges of Controllers both operate in the same manner and (largely) support the same software modules, software commands and have the identical operating structures within them.

The S7-1200 is restricted in terms of capacity (it supports fewer blocks in total and is restricted in terms of the amount of IO modules that can be connected to it), and is also restricted in terms of the programming languages supported, the S7-1200 does not support the statement list (STL<sup>1</sup>) programming language; however, STL will not be used by the PAL software, All PAL software is written using ladder logic<sup>2</sup>.

Other restrictions apply to the S7-1200, the amount of data that can be transmitted over communications networks is limited (for example) and this has some impact on certain software modules, where such restrictions exist, this is explained in the relevant Software Module Design Specification (SMDS) for that module.

The following sections explains the pertinent points of the Controller software, its underlying structures and how these structures are adapted to the PAL software modules.

All the software developed as part of the PAL is developed using the Siemens Simatic programming environment: TIA Portal Professional, Version 16 or later.

> [!NOTE]<!-- NOTE ALERT -->
> <sup>1</sup>&emsp;STL or statement list is a text-based programming language similar to assembler language.<br>
> <sup>2</sup>&emsp;Ladder logic is a graphical programming language widely used to programme Controllers and PLCs.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
## 2.1.&ensp;&emsp;&emsp;&ensp;&puncsp;&thinsp;&thinsp;<!-- H2 -->Internal structure of the Controllers

All software within a Siemens controller is written in *blocks* (effectively each block is a software module of some description). These blocks are split into *program blocks* (that hold executable software code) and *data storage blocks* (that hold information: numbers, strings, arrays &c.). Examining each in turn:

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
### 2.1.1&emsp;&emsp;&emsp;&ensp;&nbsp;&nbsp;&puncsp;<!-- H3 -->Programmable blocks

The Simatic controllers are programmed using blocks of different types, there are three programmable (blocks that contain software instructions) block types:

1.  Organisation block (OB)
Interrupt driven block called in response to a specific event detected by the Controller operating system

2.  Function (FC)
A subroutine (with or without parameters) used to structure the software or handle recurring or complex functions

3.  Function block (FB)
Similar to an FC but with an allocated retentive data area

All these blocks are user blocks; i.e. they are *blocks* that the user can programme, configure and edit. These blocks are used to subdivide the controller programme into smaller, self-contained modules that perform specific aspects of the programme (e.g. controlling emergency stops, handling communications, operating a valve &c.).

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>                    <!-- No blank line below -->           <!-- LINK TO TOP END -->
#### <!-- H4 -->Organisation blocks (OBs)

Organisation blocks (OBs) serve as the interface between the Controller operating system and the user programme; OB 1, for example, the main organisation block is called at the start of every Controller cycle and is the only user block that the Controller will execute automatically (all other user blocks must be called by elements within the user programme).

Other OBs are called in response to certain events: hardware interrupts, timed interrupts, Controller faults &c. and are given specific numbers, these are discussed in detail in § xxx.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>
#### <!-- H4 -->Functions (FCs)

Functions (FCs) are used to subdivide a programme into meaningful sections or are used to handle frequently recurring or complex functions; a typical example would be to have a FC that control a specific device (a valve for example) and then repeatedly call this FC for each such device in the system.

Using FCs to divide a programme into meaningful sections is common practice and makes for better structuring of the software; allowing the software to be more easily navigated and faults to be readily identified. 

This subdivision of the Controller programme will be widely applied within the PAL and will have the prescribed structure detailed in Section xxx.

FCs will form the vast majority of blocks within the PAL.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>
#### <!-- H4 -->Function blocks (FBs)

Function blocks are a special version of functions that are automatically assigned a data block within which they can store function block specific data. 

In practice, FBs are not used in the PAL. However, where third-party software is required (to interface to specific equipment) these are often provided as FBs and their use is permitted. 

The PAL does not restrict the use of FBs in any way, it simply does not require any itself for the library modules within it.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>
### 2.1.2&emsp;&emsp;&emsp;&ensp;&nbsp;&puncsp;&hairsp;<!-- H3 -->Data storage blocks

The Simatic controllers use data blocks (DBs) to store data for the user programme.

Data blocks support all the standard data types available to the controller: Booleans, integers, bytes, floating point numbers, strings &c. In addition, DBs can be configured using user created data structures, these data structures are referred to as User Data Types (UDTs).

Both DBs and UDTs are discussed in the following sections:

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>
#### <!-- H4 -->Data blocks (DBs)

DBs are configurable by the user, but do not contain programming instructions (unlike the programmable blocks of the previous section), they hold data specified by the users (variables, constants, working values &c). The data stored in a DB can be anything and of any supported type (Booleans, integers, byte, floating point numbers, strings &c.). The structure and configuration of a DB is entirely at the discretion of the user; DBs are a very flexible and convenient mechanism for storing user information.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>
#### <!-- H4 -->Instance data blocks (iDBs)

Instance data blocks are a used by function blocks (FBs) as retentive data storage areas. These preserve data between successive calls of the block and are a requirement when using function blocks. Each call of a function block requires its own iDB.
<br><br>

#### <!-- H4 -->User data types (UDTs)

The PAL will rely heavily on the use of data structures to pass information between modules. UDTs are used to define the internal structure of DBs and can be passed as parameters into functions (FCs) and function blocks (FBs). Within the Siemens Controller these data structures are variously called *User Defined Data Types* or *User Data Types* or *PLC Data Types*. 

These terms are interchangeable, all meaning a data structure (a collection of named variables made up of standard data types, grouped together in a named structure). The original name (predating TIA Portal) was User Defined Data Type (UDT), with the advent of TIA Portal this became either a User Data Type (again UDT) or PLC Data Type (PDT). They all mean the same thing (a data structure).

For clarity, the term UDT (User Data Type) is used to specify a user defined data structure (or any of the other names it uses) throughout this and other project documentation.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>
### 2.1.3&emsp;&emsp;&emsp;&ensp;&nbsp;&puncsp;&hairsp;<!-- H3 -->Built-in system blocks

The Simatic Controllers and the TIA Portal programming environment have built-in system blocks that perform specific functions (for example, a PID control loop,), these blocks will always be used in preference to developing a new block with similar functionality.

These built-in system blocks are pre-configured functions (FCs) and function blocks (FBs) written and issued by Siemens. They are given numbers in the reserved numbering range 1-999 (this range being reserved for third-party software and special software. It is is not occupied by any of the PAL modules).

Where system function blocks are used, these, like all FBs, require an instance DB; these function blocks will generally be contained (called from) within a standard module, and this standard module will always be a function FC, this standard module can be considered a wrapper for the system function block. To accommodate the need for an instance DB required by the contained system function block, the instance DB to be used will be passed as a parameter to the standard function.

Some system blocks have their own system data structures (referred to as system data types), these are similar to UDTs but are predefined within the TIA Portal programming environment, where such system data types are required, they will be installed and issued as part of the PAL software.

**[:arrow_up: Top](#idtop)**<!-- Leave blank line above -->        <!-- LINK TO TOP START -->
<br><br>
### 2.1.4&emsp;&emsp;&emsp;&ensp;&puncsp;&puncsp;&hairsp;<!-- H3 -->Block numbering and quantities

The number of blocks that can be used in a Controller program is entirely dependent on the processor running that programme. The pertinent values are shown here:

<table><tr>
        <th align="center">CPU</th>
        <th align="center">1511</th>
        <th align="center">1513</th>
        <th align="center">1515</th>
        <th align="center">1516</th>
        <th align="center">1517</th>
        <th align="center">1518</th>
</tr>
<tr>
        <td align="center">Part No.</td>
        <td align="center">6ES7511-<br>1AK01-0AB0</td>
        <td align="center">6ES7513-<br>AL01-0AB0</td>
        <td align="center">6ES7515-<br>2AM02-0AB0</td>
        <td align="center">6ES7516-<br>3AN01-0AB0</td>
        <td align="center">6ES7517-<br>AP00-0AB0</td>
        <td align="center">6ES7518-<br>4AP00-0AB0</td>
</tr>
<tr>
        <td align="center"><strong>Total No.<br>of Blocks</strong></td>
        <td align="center"><strong>2000</strong></td>
        <td align="center"><strong>2000</strong></td>
        <td align="center"><strong>6000</strong></td>
        <td align="center"><strong>6000</strong></td>
        <td align="center"><strong>10000</strong></td>
        <td align="center"><strong>10000</strong></td>
</tr>
<tr>
        <td align="center">No. of<br>FCs </td>
        <td align="center">2000</td>
        <td align="center">2000</td>
        <td align="center">6000</td>
        <td align="center">6000</td>
        <td align="center">10000</td>
        <td align="center">10000</td>
</tr>
<tr>
        <td align="center">FC No.<br>Range</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
</tr>
<tr>
        <td align="center">No. of<br>FBs </td>
        <td align="center">2000</td>
        <td align="center">2000</td>
        <td align="center">6000</td>
        <td align="center">6000</td>
        <td align="center">10000</td>
        <td align="center">10000</td>
</tr>
<tr>
        <td align="center">FB No.<br>Range</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
</tr>
<tr>
        <td align="center">No. of<br>DBs </td>
        <td align="center">2000</td>
        <td align="center">2000</td>
        <td align="center">6000</td>
        <td align="center">6000</td>
        <td align="center">10000</td>
        <td align="center">10000</td>
</tr>
<tr>
        <td align="center">DB No.<br>Range</td>
        <td align="center">1-59999</td>
        <td align="center">1-59999</td>
        <td align="center">1-59999</td>
        <td align="center">1-59999</td>
        <td align="center">1-59999</td>
        <td align="center">1-59999</td>
</tr>
<tr>
<td colspan="7" align="center"><em>Table 2.1 &mdash; Block number and quantities for the S7-1500 series of processors</em></td>
</tr></table>


<table><tr>
        <th align="center">CPU</th>
        <th align="center">1211C</th>
        <th align="center">1212C</th>
        <th align="center">1214C</th>
        <th align="center">1215C</th>
        <th align="center">1217C</th>
</tr>
<tr>
        <td align="center">Part No.</td>
        <td align="center">6ES7211-<br>0AE40-0XB0</td>
        <td align="center">6ES7212-<br>1AE40-0XB0</td>
        <td align="center">6ES7214-<br>1AG40-0XB0</td>
        <td align="center">6ES7215-<br>1AG40-0XB0</td>
        <td align="center">6ES7217-<br>1AG40-0XB0</td>
</tr>
<tr>
        <td align="center"><strong>Total No.<br>of Blocks</strong></td>
        <td align="center"><strong>1024</strong></td>
        <td align="center"><strong>1024</strong></td>
        <td align="center"><strong>1024</strong></td>
        <td align="center"><strong>1024</strong></td>
        <td align="center"><strong>1024</strong></td>
</tr>
<tr>
        <td align="center">No. of<br>FCs </td>
        <td align="center">1024</td>
        <td align="center">1024</td>
        <td align="center">1024</td>
        <td align="center">1024</td>
        <td align="center">1024</td>
</tr>
<tr>
        <td align="center">FC No.<br>Range</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
</tr>
<tr>
        <td align="center">No. of<br>FBs </td>
        <td align="center">1024</td>
        <td align="center">1024</td>
        <td align="center">1024</td>
        <td align="center">1024</td>
        <td align="center">1024</td>
</tr>
<tr>
        <td align="center">FB No.<br>Range</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
        <td align="center">1-65535</td>
</tr>
<tr>
        <td align="center">No. of<br>DBs </td>
        <td align="center">1024</td>
        <td align="center">1024</td>
        <td align="center">1024</td>
        <td align="center">1024</td>
        <td align="center">1024</td>
</tr>
<tr>
        <td align="center">DB No.<br>Range</td>
        <td align="center">1-59999</td>
        <td align="center">1-59999</td>
        <td align="center">1-59999</td>
        <td align="center">1-59999</td>
        <td align="center">1-59999</td>
</tr>
<tr>
<td colspan="6" align="center"><em>Table 2.2 &mdash; Block number and quantities for the S7-1200 series of processors</em></td>
</tr></table>

All S7-1500 CPUs support at least two thousand blocks and this is more than sufficient for virtually any application.

The S7-1200 CPUs all support a maximum of 1024 blocks, this is a practical amount for the simpler type of application at which the S7-1200 CPUs are targeted.

The Practical Series Automation Library is designed to fit in the smallest of the S7-1500 CPUs; the library itself will also fit in the S7-1200 CPUs, but number and complexity of the application modules is constrained by the restrictions of the S7-1200 range.

Irrespective of the CPU (and irrespective of the range, i.e. S7-1500 or S7-1200), the range of numbers that can be assigned to a given block are the same (i.e. any CPU can have a function block with the number in the range 1-65535, only the total number of blocks is limited, not the numbers that can be assigned to them).

The PAL will use this capability to assign meaningful number ranges across all CPUs and Controller ranges:

<table><tr>
        <th align="center">BLOCK TYPE</th>
        <th align="center">PERMISSIBLE NUMBER RANGE</th>
        <th align="center">PAL NUMBER RANGE IN USE</th>

</tr>
<tr>
        <td align="center">FB, FC</td>
        <td align="center">1-65535</td>
        <td align="center">1-60999<br><em>(61000 onwards reserved for doc modules)</em>
</td>

</tr>
<tr>
        <td align="center">DB</td>
        <td align="center">1-59999</td>
        <td align="center">1-59999</td>

</tr>
<tr>
        <td align="center">OB</td>
        <td align="center">1-32767 <em>(not inclusive)</em></td>
        <td align="center">1-122</td>
</tr>
<tr>
<td colspan="3" align="center"><em>Table 2.3 &mdash; Block number ranges</em></td>
</tr></table>

Organisation blocks typically have predefined (default) numbers, depending on function, in the range 1 122. It is possible to re-allocate these numbers anywhere in the range 123-32767; however, the PAL will only use the default (automatically assigned) numbers.

The permissible number range of FBs and FCs is wider than that for DBs. The PAL will use block numbers to denote particular functions; these numbers need to be applied to both programmable blocks (FBs and FCs) and data blocks (DBs). To ensure that all block types can be allocated the same range of numbers, the PAL will only use block numbers in the range 1-59999 for standard and application blocks (obviously, not every number in this range is used). Template modules extend outside this range (up to 60999), however, template modules that give examples of the application modules are in the range 1-59999. The range 60000-60999 is used for template modules that give examples of specific organisation block usage.

The range 61000-65535 is used by the PAL to store the example documentation modules.

These number ranges have been split further to allocate different number ranges to the different block and data block functions within the PAL. The PAL will use the following number ranges for the specified module classifications:




<table><tr>
        <th align="center">NUMBER RANGE</th>
        <th align="center">FC/FB USAGE</th>
        <th align="center">ABBREVIATION</th>
        <th align="center">DB/UDT USAGE</th>

</tr>
<tr>
        <td align="center">00001-19999</td>
        <td align="center">Standard modules</td>
        <td align="center">Std</td>
        <td align="center">Static data storage</td>
</td>
</tr>
<tr>
        <td align="center">20001-39999</td>
        <td align="center">Application modules</td>
        <td align="center">App</td>
        <td align="center">Dynamic data storage</td>
</td>
</tr>
</tr>
<tr>
        <td align="center">40001-59999</td>
        <td align="center">Template modules (application)</td>
        <td align="center">Temp</td>
        <td align="center">N/A</td>
</td>
</tr>
</tr>
<tr>
        <td align="center">60001-60999</td>
        <td align="center">Template modules (interrupts)</td>
        <td align="center">Temp</td>
        <td align="center">N/A</td>
</td>
</tr>
<tr>
        <td align="center">61001-65535</td>
        <td align="center">Document modules</td>
        <td align="center">Doc</td>
        <td align="center">N/A</td>
</td>
</tr>

<tr>
<td colspan="4" align="center"><em>Table 2.4 &mdash; Block and number allocations for the PAL</em></td>
</tr></table>
<br><br><!--END OF PAGE PADDING -->
<hr><!-- BOTTOM LINE (END OF PAGE) -->
<a name="idend"></a><!-- END OF PAGE IDENTIFIER -->