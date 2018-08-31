Here we show the main differences in the concepts and names used in OSMD and VexFlow object models.

We first compare the names for the main musical objects:

### OSMD
![General OSMD](images/osmd1.png)

### VexFlow
![General VexFlow](images/vexflow1.png)

VexFlow does not provide ways to logically connect multiple StaffLines (Instruments),<br>
or even to connect measures sequentially.<br>
All attributes have to be added to each instrument and measure individually.
In order to deal with large logically organized scores, we have to create our own data structures,<br>
then draw measure for measure independently in VexFlow.

<hr/>

Another big difference is in the representation of notes and voices in the measures:

### OSMD
![OSMD](images/comparison2_osmd.png)

A StaffEntry for example includes all the voice entries for one instrument at one timestamp in the measure.<br>
The data class for a StaffEntry is called SourceStaffEntry, while the graphical counterpart is a GraphicalStaffEntry.<br>
There is also a VexFlowStaffEntry, which contains VexFlow-specific graphical information.

### VexFlow
![VexFlow2](images/comparison2_vexflow.png)

More to follow.
<!-- TODO -->
<!-- This page should not be edited on github, because that will break the links to the images.
     Instead, checkout the wiki repository and commit manually.
     Or upload the images like elsewhere on GitHub with anonymous links.
-->