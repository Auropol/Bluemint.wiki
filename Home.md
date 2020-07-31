Welcome to wiki of the **[Bluemint](https://github.com/Auropol/Bluemint)** project !

**[Bluemint](https://github.com/Auropol/Bluemint)** library is a library targetted on adding methods unavailable in standard version of **[JDK](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html)**. The library is in an "embryonic" stage, which means it is highly unstable full of unfunctional code that will be cleaned up by the new unstable releases. 

 * Introduction to Bluemint

 Firstly you need to **import** the library :  
 
 * Gradle

 For Gradle, do :  

`def urlFile = { url, name ->
    File file = new File("$buildDir/download/${name}.jar")
    file.parentFile.mkdirs()
    if (!file.exists()) {
        new URL(url).withInputStream { downloadStream ->
            file.withOutputStream { fileOut ->
                fileOut << downloadStream
            }
        }
    }
    files(file.absolutePath)
}
dependencies {
    compile urlFile('https://github.com/Auropol/Bluemint/releases/download/(tag of the release)/(jarfile of the release)', '(tag of the release)')
}`
this downloads the library everytime you build your project into a jar file for example.

*Maven 

For Maven, do : 

`mvn install:install-file -Dfile=<https://github.com/Auropol/Bluemint/releases/download/(tag of the release)/(jarfile of the release)> -DgroupId=<me.auropol> -DartifactId=<(tag of the release)> -Dversion=<(version of the jarfile artifact, fe. if the artifact is named "Bluemint-1.0-SNAPSHOT", then the version is "1.0-SNAPSHOT")> -Dpackaging=<jar>`

For native Java compiler, use the tools that your IDE has for importing the library. For example, IntelliJ has a function named **"Project Structure"** that contains **"Libraries"** section, then click on the **"+"** button to add the local build artifact (you need to firstly download the library jar).

After this, you can use every tool in the library. For **initializing** the library, firstly **import** BluemintInitializer by `import me.auropol.bluemint.BluemintInitializer`, then **add** `new BluemintInitializer().init()` to your `main(String[] args)` **method** or other method that has the function of being the main method in your project.

After all of this, you are fully prepared to **use** Bluemint library !

