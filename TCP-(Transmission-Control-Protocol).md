## Transmission Control Protocol (TCP)

Das **Transmission Control Protocol (TCP)** ist ein zuverlässiges und verbindungsorientiertes Transportprotokoll, das häufig im Internet und in lokalen Netzwerken verwendet wird. Es gewährleistet eine sichere und fehlerfreie Übertragung von Daten zwischen einem Sender und einem Empfänger.

### Funktionsweise von TCP

#### Schritt 1: Verbindungsaufbau
- TCP ist ein verbindungsorientiertes Protokoll, das bedeutet, es wird zuerst eine Verbindung zwischen Client und Server aufgebaut, bevor Daten ausgetauscht werden.
- Die Verbindung wird durch einen sogenannten 3-Wege-Handshake hergestellt, bei dem der Client und der Server sich gegenseitig über ihre Bereitschaft zur Kommunikation informieren.

#### Schritt 2: Datenübertragung
- Sobald die Verbindung aufgebaut ist, können Daten zwischen Client und Server hin und her geschickt werden.
- Die zu übertragende Datei wird in mehrere Pakete aufgeteilt (Segmentierung) und mit einer fortlaufenden Sequenznummer versehen.
- TCP sorgt dafür, dass die Datenpakete in der richtigen Reihenfolge beim Empfänger ankommen und überwacht den Datenfluss. Falls Pakete verloren gehen, werden sie erneut gesendet (Retransmission).
- Der Sender erhält eine Empfangsbestätigung für jedes empfangene Paket, um die zuverlässige Übertragung sicherzustellen.
![tcp](https://github.com/xil3f/Teach-IT/assets/1204603/fc37e451-45b8-46ba-827b-e75ef16cfc79)


#### Schritt 3: Verbindungsabbau
- Nach dem Datenaustausch wird die Verbindung zwischen Client und Server wieder getrennt.
- Dies geschieht durch einen Verbindungsabbau, bei dem beide Seiten die Bereitschaft zur Trennung signalisieren und die Verbindung ordnungsgemäß beenden.

### Anwendungen von TCP

- Webbrowser und HTTP (Hypertext Transfer Protocol)
- E-Mail (SMTP, POP3, IMAP)
- Dateiübertragungsprotokolle (FTP, SFTP)
- Remotezugriff und Terminaldienste (SSH, Telnet)