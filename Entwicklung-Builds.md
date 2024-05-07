Es wird dringend empfohlen die vorbereitete Entwicklungsumgebung mit NetBeans zum Build-Prozess zu verwenden. Eine Build-Konfiguration für andere IDEs wird nicht zur Verfügung gestellt, da diese teilweise erheblich komplizierter sind und mit den vorhandenen Ressourcen nicht gepflegt werden können.
Die folgenden Hinweise mögen dennoch behilflich sein, den Build-Prozess in einer anderen IDE aufzusetzen:

1. Die Build-Dateien nutzen NetBeans spezifische Funktionalitäten und können daher nicht 1:1 in einer anderen IDE verwendet werden.
2. Die abhängigen Bibliotheken befinden sich im Ordner /libs.
3. Es werden kleinere Projekte der NGI_Gruppe verwendet, diese müssen falls die IDE dies unterstützt als abhängige Projekte eingebunden werden, oder separat gebaut und die jar-Datieen als Abhängigkeiten genutzt werden.
4. NetBeans unterstützt die Server-Bindung des Payara-Servers. Bibliotheken die durch Payara bereitgestellt werden, werden direkt von diesem genutzt und im NetBeans Projekt nicht separat hinzugefügt. Das muss ggf. in anderen IDEs gemacht werden. Dies ist dann abhängig von den verwendeten Versionen.
