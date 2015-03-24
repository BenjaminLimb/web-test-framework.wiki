This is a step by step tutorial that will walk you through the process of creating an automated web test from scratch.

### WINDOWS
1. Install Java & SDK (if not already installed)
    - http://www.java.com/en/download/help/windows_manual_download.xml
    - http://www.oracle.com/technetwork/java/javase/downloads/index.html
2. Install Maven
    - http://maven.apache.org/download.cgi
3. Configure Environment  
    * Windows Environment Variables:
        - JAVA_HOME      --> C:\Program Files\Java\jdk...  (example)
        - M2             --> %M2_HOME%\bin
        - M2_HOME        --> C:\Tools\Maven3\
        - MAVEN_OPTS     --> -Xms256m -Xmx512m
    * In the variables you need to update the Path variable with the value
        - ;%JAVA_HOME%;%M2_HOME%;%M2%;

###MAC 
1. Install Java & SDK (if not already installed)
    - http://www.java.com/en/download/help/mac_install.xml
    - http://www.oracle.com/technetwork/java/javase/downloads/index.html
2. Install Maven
    - Using Homebrew run ``` brew install maven ```
    - OR 
    - Manual download and install from  http://maven.apache.org/download.cgi
3. Configure Environment
    - Add these environment variables to your user /Users/<username>/.bash_profile:
    - export JAVA_HOME=`/usr/libexec/java_home -v 1.7` (example)
    - export M3_HOME=/usr/local/Cellar/maven/3.2.2 (example)
    - export M3=$M3_HOME/bin (example)
    - export PATH=$PATH:$M3_HOME
