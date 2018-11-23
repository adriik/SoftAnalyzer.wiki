1. Ściągnięcie najnowszego Eclipse IDE for Java EE Developers: https://www.eclipse.org/downloads/packages/release/2018-09/r/eclipse-ide-java-ee-developers 
albo przez instalator: https://www.eclipse.org/downloads/download.php?file=/oomph/epp/2018-09/Ra/eclipse-inst-win64.exe

2. Ściągnięcie servera Apache Tomcat w wersji 9.0.13 https://www-us.apache.org/dist/tomcat/tomcat-9/v9.0.13/bin/apache-tomcat-9.0.13-windows-x64.zip

3. Sciągnięcie i instalacja JRE 1.8.0.191: https://download.oracle.com/otn-pub/java/jdk/8u191-b12/2787e4a523244c269598db4e85c51e0c/jre-8u191-windows-x64.exe
*starsza Java ponieważ Azure i tak nie kompiluje tego w nowszej

4. Wypakuj gdzieś paczkę Tomcata
5. Podpięcie Tomacta w Eclipse:
* Window -> Preferences -> Server -> Runtime Environments -> Add -> Wybieram Apache Tomcat 9.0 -> Zaznacz Create a new local server -> Next -> Podajemy ścieżkę do wypakowanego Tomcata -> Wybierz JRE które zainstalowałeś (jeżeli nie będzie na liście to dodaj jako Standard VM) -> Finish

6. Importowanie projektu z githuba:
* PPM na pustym miejscu Project Explorer