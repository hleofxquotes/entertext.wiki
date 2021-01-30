# entertext

This tool works only on Windows.

This is a simple tool to work-around around the asinine restriction on TurboTax that restrict copy-and-paste to the password field in the import brokerage login screen. I will claim that this restriction does NOT improve security. In fact, it will make it worse and will lead to

* User temporarily change the password to a simpler/shorter string.
* and will cause user endless frustration (imagining having to type blindly 64 random characters that just echoing '*****'. If user makes a mistake, how does s/he figure out which is the bad charaters?)

The  [NIST Digital Identity guideline](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63b.pdf) called this out
```
Verifiers SHOULD permit claimants to use “paste” functionality when entering a memorized
secret. This facilitates the use of password managers, which are widely used and in many cases
increase the likelihood that users will choose stronger memorized secrets.
```
And this tool shows that whatever the 'paste' restriction is trying to prevent can be defeated programmatically.

This tool will let you copy-and-paste your long password to the import brokerage login screen in three steps

* in Turbotax, navigate to the import brokerage login screen where it prompts you to enter your brokerage login and password. Enter your login, then move the cursor to the password entry field.
* in this tool, copy-and-paste your long password to the "Text" text entry field. (Notes: leave the value for "Window Title" as-is. The code uses that value to find the TurboTax window).
* then click the button "Enter text" to transfer the text to TurboTax

[[images/img01.png  | width=600px | alt=img01]]


Source is available at https://github.com/hleofxquotes/entertext if you want to inspect the code or build the tool yourself. To build you will need Java JDK and Maven installed.

## Download

This tool works only on Windows.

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

## FAQ

Q. Does this tool make network connection? save data to local disk?

A. This tool

* does NOT make external network connection
* does NOT access local disk (no reading, no writing)

Q. How do I know it does not something nefarious?

A. The best way is to examine the source code and build the tool yourself

* Source code: https://github.com/hleofxquotes/entertext
* Requirements
    * Java JDK: https://adoptopenjdk.net/
    * Maven: https://maven.apache.org/index.html

Q. Can I test this without TurboTax?

A. Sure

* Start up "Notepad" (notes that the title of the window is "Untitled ...". Click on Notepad window so that it will have focus.
* In 'entertext' window
    * Set value for "Window Title" to "untitled" (Notes: all lower cases)
    * Set value for "Text" to "Hello World!"
    * Click on "Enter Text" button. You should see "Hello Worlds" is added to Notepad.

## See also
* https://ttlc.intuit.com/community/taxes/discussion/re-why-can-t-i-copy-paste-passwords-into-the-import-brokerage-logon-screen/01/1148599/highlight/true
* https://ttlc.intuit.com/community/taxes/discussion/who-decided-i-can-t-paste-the-password-when-downloading-from-a-financial-institution/00/1308566
* https://ttlc.intuit.com/community/taxes/discussion/stupid-security/01/2047
* https://www.bogleheads.org/forum/viewtopic.php?t=186221
* https://groups.google.com/g/alt.comp.software.financial.quicken/c/j_CDiXE7JLk
