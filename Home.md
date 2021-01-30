# entertext

This is a simple tool to work-around around the asinine restriction on TurboTax that restrict copy-and-paste to the password field in the import brokerage login screen.

This tool will let you copy-and-paste your long password to the import brokerage login screen in two steps

* copy-and-paste to a text entry field in this tool
* click a button to transfer the text to TurboTax

Source is available at https://github.com/hleofxquotes/entertext if you want to inspect the code or build the tool yourself. To build you will need Java JDK and Maven installed.

## Download

Download from the [Releases page](https://github.com/hleofxquotes/entertext/releases). There are two versions

* If you already have Java installed, you can download the *.zip version (smaller download).
* If you do not have Java installed, you can download the *.msi version (installer with included Java JVM)

## Install

For *.zip version

* Unzip to get directory entertext-xxx (for example: entertext-0.0.1-SNAPSHOT)
* Go to that directory
    * Double-click on the *.jar file (for example: entertext-0.0.1-SNAPSHOT-exec.jar) to start
    * Or from command-line
```
java -jar entertext-0.0.1-SNAPSHOT-exec.jar
```

For *.msi version

* Double-click on the *.msi file (for example: entertext-1.0.0.msi) to install.
* After installation is completed, a new icon will be created on the desktop. Double-click on the entertext icon to start


## See also
* https://ttlc.intuit.com/community/taxes/discussion/re-why-can-t-i-copy-paste-passwords-into-the-import-brokerage-logon-screen/01/1148599/highlight/true
* https://ttlc.intuit.com/community/taxes/discussion/stupid-security/01/2047
* https://www.bogleheads.org/forum/viewtopic.php?t=186221
* https://groups.google.com/g/alt.comp.software.financial.quicken/c/j_CDiXE7JLk
