### About
Below you can find instructions on how install, run, and compile Arma Dialog Creator. Create a GitHub issue if you have any questions, problems, or concerns. Thank you.

### Launching ADC
If you navigate to the [releases page](https://github.com/kayler-renslow/arma-dialog-creator/releases) , there is an `Assets` section. There will be an `adc_installation.zip` file as well as an `Arma.Dialog.Creator.Installer.exe` file. 

Extracting the .zip file will extract out all of the things ADC needs to run. Inside the extracted contents will be `adc.jar`, `adc_updater.jar`, and `Arma Dialog Creator.exe`. Running the installer .exe does exactly the same thing as extracting a .zip file, but just has a customized interface to it.

To run ADC, you can double click `Arma Dialog Creator.exe` or double click `adc.jar`. They both launch ADC in the same way. However, the .exe is a wrapper around Java code that checks for Java compatibility and launches ADC via executing adc.jar.

If you are on Linux, you will have to double click the `adc.jar` because Linux doesn't like .exe files.

If you just can't get it to run at all, check your current Java version. It should be at least Java 8. If you do have that, create a new text file inside your installation/extract directory with the following content:

```sh
java -jar adc.jar
```
then save the file as `run.bat` (or `run.sh` if you are on Linux). Then you can execute ADC with that file. If ADC still doesn't launch, copy and paste or screenshot everything that was printed to console and create a new [GitHub issue] (https://github.com/kayler-renslow/arma-dialog-creator/issues).

### Compiling and Running ADC  
**If you are not a developer, you don't need to read this section.**

To compile and run ADC, you will need an IDE or be familiar with command line. The whole repository is a IntelliJ IDEA project, so you could import it that way and have everything set up already. I strongly recommend using IntelliJ because it is pretty much guaranteed to work right out of the repository.

You may notice that there are multiple `src` directories. This is because there are 5 IntelliJ modules within the project. If you want to compile just ADC, the source directory is located at `https://github.com/kayler-renslow/arma-dialog-creator/tree/master/src`.

If you use another IDE or command line, all of the dependencies are in the [`lib/`](https://github.com/kayler-renslow/arma-dialog-creator/tree/master/lib) directory. The [`resources`](https://github.com/kayler-renslow/arma-dialog-creator/tree/master/resources) directory should be mapped to `com.kaylerrenslow.armaDialogCreator` when building the project. This means that `resources/example.properties` would be located here: `com/kaylerrenslow/armaDialogCreator/example.properties`. Notice that `resources` folder doesn't appear at all.

ADC should compile into a jar called adc.jar.
