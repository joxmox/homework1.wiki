If you have successfully cloned a repository and there are files there that would make up a nice project in Eclipse you may import them into a new (local) project.

Open the Git perspective (read [[here|clone repository]] for detailed instructions). Right click the repository where the interesting files are located and select **Import Projects...".

Select the "Import as general project", make sure the **Working Directory - ...** row is selected and hit **Next**. 

You may enter a name of choice in the field **Project name**. but it should probably be left as is. Click **Finish**.

If you go back to the C/C++ perspective the newly created project should appear in the Project Explorer.

There are several things you probably want to do right now:
* [[Convert the project to a C++ project|make project a c project]]
* [[Fix compiler settings for C++14]]
* [[Fix resolution of C++14 features in source code]]