Das **Transmission Control Protocol (TCP)** ist ein zuverlässiges und verbindungsorientiertes Transportprotokoll, das häufig im Internet und in lokalen Netzwerken verwendet wird. Es gewährleistet eine sichere und fehlerfreie Übertragung von Daten zwischen einem Sender und einem Empfänger.

Der TCP-Header besteht aus mindestens 20 Bytes und maximal 60 Bytes. Darin sind viele Informationen enthalten, die für einen zuverlässigen und verbindungsorientierten Transport notwendig sind.

### Funktionsweise von TCP

#### Schritt 1: Verbindungsaufbau
TCP ist ein verbindungsorientiertes Protokoll, das bedeutet, es wird zuerst eine Verbindung zwischen Client und Server aufgebaut, bevor Daten ausgetauscht werden.


#### Schritt 2: Datenübertragung
- Sobald die Verbindung aufgebaut ist, können Daten zwischen Client und Server hin und her geschickt werden.
- Die zu übertragende Datei wird in mehrere Pakete aufgeteilt (Segmentierung) und mit einer fortlaufenden Sequenznummer versehen.
- TCP sorgt dafür, dass die Datenpakete in der richtigen Reihenfolge beim Empfänger ankommen. Falls Pakete verloren gehen, werden sie erneut gesendet (Retransmission).
- Der Sender erhält eine Empfangsbestätigung für jedes empfangene Paket, um die zuverlässige Übertragung sicherzustellen.
![tcp](https://github.com/xil3f/Teach-IT/assets/1204603/fc37e451-45b8-46ba-827b-e75ef16cfc79)


#### Schritt 3: Verbindungsabbau
- Nach dem Datenaustausch wird die Verbindung zwischen Client und Server wieder getrennt.
