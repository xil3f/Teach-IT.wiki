## User Datagram Protocol (UDP)

Das **User Datagram Protocol (UDP)** ist ein Protokoll, das den verbindungslosen Versand von Datagrammen in IP-basierten Netzwerken ermöglicht. Im Gegensatz zu TCP bietet UDP eine einfachere und schnellere Alternative für die Datenübertragung, verzichtet jedoch auf einige der Sicherheits- und Übertragungsgarantien von TCP.

### Funktionsweise von UDP

- UDP verzichtet auf einen Verbindungsaufbau (3-Wege-Handshake), was die Übertragungsdauer von Paketen minimiert.
- Es ermöglicht eine schnelle Übertragung von Informationen, da keine Verbindung zum Empfänger aufgebaut oder eine Antwort abgewartet werden muss.
- Es erfolgt kein Verbindungsabbau, und die Reihenfolge der übertragenen Pakete wird nicht kontrolliert.
- Es gibt keine Garantie dafür, dass Pakete vollständig und in der gleichen Reihenfolge, wie sie gesendet wurden, ankommen.
![udp](https://github.com/xil3f/Teach-IT/assets/1204603/5bf0ab4c-8260-44b2-b200-7b0a9c20d3f6)


### Anwendungen und Einsatzgebiete von UDP

- UDP wird für Anwendungen genutzt, bei denen Paketverluste nicht so schwerwiegend sind oder die sich selbst um das Verbindungsmanagement kümmern.
- Es wird für Anwendungen verwendet, die nur einzelne Datenpakete ohne Zusammenhang transportieren müssen, wie z.B. Streaming von Audio- und Videodaten, Online-Spiele und DNS.
- Dienste, die auf UDP zurückgreifen, müssen oft eigene Maßnahmen für die Korrektur oder den Schutz vor Paketverlusten bereitstellen, da UDP keine integrierte Fehlerkorrektur bietet.
