###Symptom
Eclipse marks any features from C++11 and onward used as errors, indicated by an ugly tick to the left. The code might still compile depending on your [[compiler settings|make]]

###Reason


###Solution
Right click your project and select **Properties**. Expand **C/C++ General** and select **Preprocessor Include Paths, Macros etc.**. 

Select the **Providers** tab and click **CDT GCC Built-in Compiler Settings [Shared]**. 

Now uncheck the box **Use global provider shared between projects** and then click **Move up** several times until the selected row is at the very top. 

Finally, in the field **Command to get compiler specs** add **-std=c++14** at the end and make sure there are enough spaces. Click **OK**.

Now right click the project again and select **Index -> Rebuild**. The rebuild takes a few seconds and you can watch the progress in the bottom right corner of the main Eclipse window. Once it's complete the ticks should have gone!