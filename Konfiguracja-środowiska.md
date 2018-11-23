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
* Import -> Projects from Git
* Akceptować wszystko, ustawienia domyślne

7. Teraz powinniście mieć już pobrany projekt o takiej strukturze:
![](https://lh3.googleusercontent.com/O7tpWm8bV_ZyhZz6sYf1fuStjZHHQUCKvtTwxYbLJnn-SxK_8ucyP6eriEgRqjqiwZBeMuq3diG7sd2la3jT-ax81hyziwZcbXx_ofsPzu15Q2Xw4B-QUILYV6A-qK4lTuGmaz8gno5X1tvGsFUeoe1UBJcf5iQidHx3YK1z1T7hrY6XEctHsUts7GdglFGiBcY0e0uyHDK5n6LDhWW5O_FgKq33qo3h2csGDoRe1To8yodBH7cjnb0Uxw19AP5bFK2u3IH9Y3PmALiUCKl92aISZQlsoyCtUgApBKfHrtTjW_WuUTtugur5vPqMrbpGWSJygtZzHHAPR4IL1DFtAxjycfLKw1ZwNE9_Ahn-hc9hESJGN5_2NS0v-sOOQKRE48SB5eXpimLGNCRlKOKPd5eQu2eWiBUO8aZrX5hqlFZHqp0O2NJqUSQu48w41QzkALA7JNOy9FlOmIF1fsdtX80tfQ99kQ6bUNr7XCHP47CzJySNPxkVybAp0ONOBUj3QuFiVQQmxxyshflqv1n67j1ZudUyKAcBsEpINAC84jW9wlHmQV3MjkqGKOAFxTl9ICoUpDdvX1LqFDQ0ZBdQjYC53mwba4eQqOy7Kq8GNX1CyoDQTdHX-Hl31jGhj4eDsYeDsuwrAKcIFHuXgUaHU18H=w500-h396-no)