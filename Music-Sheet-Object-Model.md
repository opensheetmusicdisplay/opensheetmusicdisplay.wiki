Here we show the main differences in the concepts and names used in OSMD and VexFlow object models.

We first compare the names for the main musical objects:

### OSMD
<!-- ![General OSMD](images/osmd1.png) -->
![image](https://user-images.githubusercontent.com/33069673/70064815-6ccb1300-15ea-11ea-993c-1ad431f44cc3.png)

### VexFlow
<!-- ![General VexFlow](images/vexflow1.png) -->
![image](https://user-images.githubusercontent.com/33069673/70064884-8c623b80-15ea-11ea-9a3c-01c26131c82d.png)

VexFlow does not provide ways to logically connect multiple StaffLines (Instruments),<br>
or even to connect measures sequentially.<br>
All attributes have to be added to each instrument and measure individually.
In order to deal with large logically organized scores, we have to create our own data structures,<br>
then draw measure for measure independently in VexFlow.

<hr/>

Another big difference is in the representation of notes and voices in the measures:

### OSMD
<!-- ![OSMD](images/comparison2_osmd.png) -->
![image](https://user-images.githubusercontent.com/33069673/70064970-aa2fa080-15ea-11ea-9506-e87b8046bfac.png)

A StaffEntry for example includes all the voice entries for one instrument at one timestamp in the measure.<br>
The data class for a StaffEntry is called SourceStaffEntry, while the graphical counterpart is a GraphicalStaffEntry.<br>
There is also a VexFlowStaffEntry, which contains VexFlow-specific graphical information.

### VexFlow
<!-- ![VexFlow2](images/comparison2_vexflow.png) -->
![image](https://user-images.githubusercontent.com/33069673/70064939-a00da200-15ea-11ea-9e68-f21aafebd40f.png)

Also worth mentioning is that the y=0 position in OSMD starts at the top staff line and increases by 1 per staffline downwards. So, the bottom staffline (an E in treble clef) is at y=4. This is because the screen space usually extends from top left to bottom right.

In Vexflow, it's the opposite: y position increases upwards on the screen, so the top staffline has a higher y value than the bottom staffline. Also, by default stafflines are 10 pixels apart, which is 1 unit in OSMD's coordinate system.

More to follow.
<!-- TODO -->
<!-- Editing on Github breaks relative image links, so they're commented now.
     Would need to checkout wiki repository and commit outside of github.
     Or upload the images like elsewhere on GitHub with anonymous links.
-->