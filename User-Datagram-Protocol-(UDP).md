**Was ist UDP?**
UDP steht für "User Datagram Protocol" und ist ein Protokoll, das den verbindungslosen Versand von Datagrammen in IP-basierten Netzwerken ermöglicht. Im Gegensatz zu TCP bietet UDP eine einfachere und schnellere Alternative für die Datenübertragung, verzichtet jedoch auf einige der Sicherheits- und Übertragungsgarantien von TCP.

**Funktionsweise von UDP:**
- UDP verzichtet auf einen Verbindungsaufbau (3-Wege-Handshake), was die Übertragungsdauer von Paketen minimiert.
- Es ermöglicht eine schnelle Übertragung von Informationen, da keine Verbindung zum Empfänger aufgebaut oder eine Antwort abgewartet werden muss.
- Es erfolgt kein Verbindungsabbau, und die Reihenfolge der übertragenen Pakete wird nicht kontrolliert.
- Es gibt keine Garantie dafür, dass Pakete vollständig und in der gleichen Reihenfolge, wie sie gesendet wurden, ankommen.
![udp](https://github.com/xil3f/Teach-IT/assets/1204603/14b31285-116d-40c2-b424-0d7c85184438)

**Anwendungen und Einsatzgebiete von UDP:**
- UDP wird für Anwendungen genutzt, bei denen Paketverluste nicht so schwerwiegend sind oder die sich selbst um das Verbindungsmanagement kümmern.
- Es wird für Anwendungen verwendet, die nur einzelne Datenpakete ohne Zusammenhang transportieren müssen, wie z.B. Streaming von Audio- und Videodaten, Online-Spiele und DNS.
- Dienste, die auf UDP zurückgreifen, müssen oft eigene Maßnahmen für die Korrektur oder den Schutz vor Paketverlusten bereitstellen, da UDP keine integrierte Fehlerkorrektur bietet.

**Beispielanwendung: Remotedesktopverbindung unter Windows:**
- Das Programm "Remotedesktopverbindung" unter Windows ermöglicht die Fernwartung anderer Computer.
- Trotz der Fehleranfälligkeit von UDP kann eine Fernwartung trotz möglicher Paketverluste durchgeführt werden, wobei lediglich die Qualität der Übertragung beeinträchtigt wird.

**Zusammenfassung:**
UDP bietet eine schnelle und unkomplizierte Möglichkeit zur Übertragung von Daten in Netzwerken, verzichtet jedoch auf einige Sicherheits- und Übertragungsgarantien von TCP. Es wird hauptsächlich für Anwendungen genutzt, bei denen die Geschwindigkeit der Datenübertragung wichtiger ist als die Zuverlässigkeit.
