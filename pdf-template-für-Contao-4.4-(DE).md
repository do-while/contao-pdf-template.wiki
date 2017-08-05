# contao-pdf-template

**Mit der pdf-template Erweiterung können Sie die PDF-Ausgabe im Artikel (Syndikation) mit einer PDF-Vorlagedatei gestalten.**


Mit der Erweiterung pdf-template kann eine gespeicherte PDF-Datei als Layoutvorlage für die PDF-Ausgabe dienen. Die Vorlage muss im Format **PDF Specification 1.4** vorliegen. Die Vorlage kann eine oder mehrere Seiten enthalten, die der Reihenfolge nach in die Ausgabe übernommen werden. Werden mehr Seiten ausgegeben, als in der Vorlage vorhanden sind, wiederholt sich die letzte Seite bis zum Ende der Ausgabe.


Die Vorgaben werden in der "Startpunkt einer Webseite" gemacht und gelten auf allen Seiten unterhalb dieses Startpunkts. So ist es möglich sprachen- oder domainabhängig verschiedene PDF-Layouts zu verwenden. Abhängig vom Layout können die Ränder der Textausgabe eingestellt werden, damit nicht Kopf- oder Fußbereich des Layout von den Artikeln überschrieben werden.


Die CSS-Unterstüzung von TCPDF ist sehr eingeschränkt. Folgende Tags können mit CSSverwendet werden: a, b, blockquote, br, dd, del, div, dl, dt, em, font, h1, h2, h3, h4, h5, h6, hr, i, img, li, ol, p, pre, small, span, strong, sub, sup, table, tcpdf, td, th, thead, tr, tt, u, ul NOTE: all the HTML attributes must be enclosed in double-quote.


TCPDF unterstützt nur einen Teil der CSS-Anweisungen, gerade bei den Fonts gibt es starke Einschränkungen. Deshalb war es nicht sinnvoll die bestehenden Seiten-CSS-Dateien zu verwenden. Für diese Erweiterung gibt es eine eigene CSS in /files/tcpdf.css, die in den Einstellungen auch deaktiviert werden kann. Mit den CSS-Anweisungen muss man viel probieren, es gibt leider keine Liste, was TCPDF versteht und was nicht. Oft geht es nicht nur eine Klasse anzugeben, wenn man aber das Element mit angibt funktioniert es. Beispiel: .myclass geht nicht, div.myclass funktioniert.


Für den Betrieb ist die Plugin-Erweiterung tcpdf_ext erforderlich, die gleich automatisch mit installiert wird. Diese Erweiterung basiert auf dem Modul FPDI, entwickelt von Setasign (www.setasign.de) - Jan Slabon - und ist veröffentlicht unter der Apache Software Lizenz, Version 2.0.


Ich wünsche viel Spaß mit der Erweiterung und würde mich über Euer Feedback freuen.