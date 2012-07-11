Also watch how to do this on YouTube - [http://www.youtube.com/watch?v=fQYpVz9sOls](http://www.youtube.com/watch?v=fQYpVz9sOls) 

Code alignment has 2 Visual Studio shortcuts. 

* Align by string – **Ctrl + Shift + Equals**
* Align by Key – **Ctrl + Equals**. Align by Key is a base shortcut which other shortcuts build on.

These shortcuts may already be in use. This will often happen with **Ctrl + Equals **which is set by the default C# configuration.

To check open **Tools > Options**. Then choose **Environment > Keyboard**.

In the **Press shortcut keys** field press **Ctrl + Equals**. On first glance it might look like Code alignment owns the shortcut but by expanding the **Shortcut currently used by** you may see another shortcut owns it for Text Editor which takes preference over Global.

![Visual Studio Options](http://codealignment.com/wiki/images/VSOptions1.png)

Now search for this other command in **Show commands containing** and click **Remove**.


![Visual Studio Options](http://codealignment.com/wiki/images/VSOptions2.png)