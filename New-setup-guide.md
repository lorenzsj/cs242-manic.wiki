Recently, we got rid of Gradle since the porject was excruciating hard to set up without knowing a little about how gdx-setup.jar worked. So we provided all the necessary jars to compile it. Note that we only have this for desktop right now. We might just get rid of Android and iOS all together.

This guide tells you how to do it for Eclipse and for solely the desktop build.

First, you want to make two projects that correspond to the core folder and the desktop folder. Make sure that the directory of the projects correspond to core and desktop respectively. Then refresh both projects.

Now go into the properties in the core project, and under Java Build Path, add every jar from core/libs that are not source jars. For each source jar, add it to its corresponding jar (for example, gdx-sources.jar corresponds to gdx.jar) as a Source Attachment (in the drop down menu for the corresponding jar)

Do the same thing for the desktop project. This time, you will not have to mess with any sources. Just add everything in desktop/libs to desktop's Java Build Path