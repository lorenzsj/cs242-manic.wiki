# Getting Started
Getting your IDE ready for development of our project is quick and easy.

## Prerequisites
1. Download Eclipse (<https://eclipse.org/downloads/>)
2. Download the Android SDK Tools (<https://developer.android.com/sdk/index.html#Other>)
3. Download a git client of your choice. If unsure. it is recommended to use <https://desktop.github.com/> for windows and mac

## Cloning the Repository
Go to the [repository page](https://github.com/Lorenzsj/manic) and click **Clone Repository in the right sidebar**. If you use GitHub Desktop, it will automatically open the application and ask you for the location you would like to store the project files.

## Importing the Project
Open Eclipse, click **File -> Import...**

![](http://i.imgur.com/3TlhHKZ.png)

Select **Existing Projects into Workspace**, then direct your eclipse root path to where you cloned the git repository. When done, select the project folder and click next to finish importing.

![](http://i.imgur.com/4TXCITE.png)

## Configuring Eclipse
In order to configure your eclipse environment to support android, you must first install the ADT plugin. 

Click **Help -> Install New Software...**

![](http://i.imgur.com/UJowe9j.png)

Click **Add**, then name it ADT Plugin and enter the plugin location -> Click OK

![](http://i.imgur.com/EmY5D8q.png)

![](http://i.imgur.com/4ZXf3xG.png)

Select the packages that appear and hit next to install them.

Click **Window -> Android SDK Manager**, then select and **install API 20**.

![](http://i.imgur.com/AyudKlq.png)

You will be prompted to restart eclipse. Once restarted you will notice your android folder will still not compile. To fix this, right-click the manic-android folder and click **Properties**.

![](http://i.imgur.com/bnkJkSo.png)

In **Properties**, click **Resources -> Android**, then select **Android 4.4W2**. Apply and click OK.

![](http://i.imgur.com/wnoCyZz.png)

## Conclusion
You should be completely set to begin developing the project. If you have any questions, let me know. 


