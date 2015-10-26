This instruction only applies to Eclipse projects of type Executable. For makefile projects you instead have to modify the... ...makefile!

###Symptom
Comliler spits out errors as soon as you try to use features from C++11 and onwards.

###Reason
Your project is not set up to compile with the latest standard.

###Solution
Right click your project and select **Properties**. Expand **C/C++ Build**, select **Settings** and finally select **GCC C++ Compiler and Dialect**. Here enter **-std=c++14** in the **Other dialect flags** window. Click **OK**.
