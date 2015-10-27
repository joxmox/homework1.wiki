###General
Proxy settings are stored in several places and hopefully most of them are caught here.

/etc/environment

/etc/apt/apt.conf.d/02/proxy

/etc/wgetrc

###Eclipse
Proxy settings

###Firefox
First you need to make Firefox connect through a proxy. 

In order to be able to access Google and possibly other sites, you need to import the intercept certificate. Create a file anywhere and name it _intercept.cer_. Edit it and copy the contents from [[here|intercept cert]] and save it.

In Firefox, click the menu icon at the top right and select **Preferences**. Select **Advanced** to the left
and then the **Certificates** tab. Click **View Certificates** followed by **Import...**

Now browse to the file you recently created, select it and click **Open**. Click **OK**.



