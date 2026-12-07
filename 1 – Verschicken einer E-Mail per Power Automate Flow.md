## Verschicken einer E-Mail per Power Automate Flow

#### Szenario

In diesem Lab erstellen Sie Ihren ersten Workflow, welcher eine E-Mail verschickt.

#### Aufgabe 1 – Den ersten Workflow erstellen

1. [ ] In der linken Navigation im Tab **Home** aktivieren Sie **Enhanced Mode**. Sie finden diesen Eintrag **über Notes**, wenn Sie im Tab **Home** ganz nach unten scrollen. Wenn Sie oben links eine Abfrage erhalten, ob Sie zulassen möchten, dass die Zwischenablage geteilt wird, bestätigen Sie dies.  
2. [ ] Melden Sie sich auf dem virtuellen Rechner an. Klicken Sie dazu auf das Kopier-Symbol neben dem Passwort (Pa55w.rd), direkt unter Username.  
3. [ ] Klicken Sie auf den **Guide**-Tab.
4. [ ] Öffnen Sie in der virtuellen Maschine den Edge Browser in der Taskleiste unten. Entfernen sie alles aus dem Adressfeld und navigieren Sie zu https://make.powerautomate.com.
5. [ ] Es erscheint sofort ein Anmeldefenster.  
6. [ ] Die Login-Daten haben Sie von Ihrem Trainer erhalten. Benutzen Sie entsprechend den Benutzernamen und das Passwort. Sie können beides von Ihrem Rechner per Copy & Paste in die virtuelle Maschine einfügen.  
7. [ ] Sie sollten in Ihre richtige Umgebung automatisch weitergeleitet werden. Gegebenenfalls müssen Sie dies bestätigen. Die richtige Umgebung trägt den Vor- und Nachnamen ihres Loginnamens.
Sollte dies nicht passieren: Oben rechts in der Ecke, links neben dem Zahnrad finden Sie **Environment** und darunter Masterclass Courses (Default). Klicken Sie darauf und wählen Sie die andere Umgebung mit ihren Namen aus.
8. [ ] Am unteren Rand der Seite ist ein Balken, welcher die Cookies verwaltet. Klicken Sie auf **Reject**.  
9. [ ] Am linken Rand befindet sich eine Navigation. Wenn Sie diese Navigation nicht finden, ganz oben links sind drei Striche. Klicken Sie auf diese und die Navigation wird damit sichtbar.  
10. [ ] Klicken Sie in der linken Navigation auf **+ Create**.  
11. [ ] Klicken Sie auf die zweite Kachel von links, **Instant cloud flow**.  
12. [ ] Tragen Sie unter **Flowname** Erster Workflow ein.  
13. [ ] Wählen Sie unter **Choose how to trigger this flow** den Trigger **Manually trigger a flow** und klicken Sie auf **Create**.  
14. [ ] Sie sehen einen leeren Flow. Die einzige Aktion, die schon vorhanden ist, ist der Trigger. Wenn Sie im Editor auf eine leere Fläche klicken und die linke Maustaste gedrückt halten, können Sie den Flow verschieben.  
15. [ ] Klicken Sie auf das Pluszeichen unter dem Trigger. In dem erscheinenden linken Panel gibt es Konnektoren, in welchen die Aktionen gruppiert sind. Sie können sowohl nach Konnektoren als auch nach Aktionen suchen. 
Im Eingabefeld *Search for an action or connector* oben im Panel suchen Sie nach Send an email (v2). Klicken Sie auf die Aktion **Send an email (v2)** im Konnektor **Office 365 Outlook**. 
16. [ ] Sie müssen zuerst eine Verbindung zu Outlook herstellen. Geben Sie der Verbindung einen Namen und klicken Sie auf **Sign in**. Sollte der Browser das Login blockieren, weil ein Pop-up-Fenster gesperrt ist, klicken Sie rechts oben neben der Adressleiste des Browsers auf das kleine, durchgestrichene Rechteck. Es befindet sich in der Adressleiste neben dem Stern. 
Klicken Sie auf **Always allow…** und dann **Done**. Klicken Sie noch einmal auf **Sign in** und folgen Sie dem Dialog. Als Kontoname nutzen Sie den Namen Ihres Login-Kontos, den Sie vom Trainer erhalten haben.  
17. [ ] In dem erscheinenden Panel zur Konfiguration der E-Mail geben Sie unter **To:** den Namen Ihres Login-Kontos ein, welchen Sie vom Trainer erhalten haben.  
18. [ ] Geben Sie weiter in dem Panel der Aktion die folgenden Werte ein
**Subject**:Test Lab 1
**Text**:Nur Test für Lab 1  
19. [ ] Klicken Sie oben rechts auf **Save** oder auf **Publish**.  
20. [ ] Wenn das Speichern abgeschlossen ist, klicken Sie auf **Test**.  
21. [ ] Klicken Sie auf **Manually** und unten auf den Button **Test**. Klicken Sie auf **Continue** und weiter **Run flow** und **Done**.  
22. [ ] Klicken Sie ganz oben links auf den **App launcher**. Es ist dies das weiße Quadrat aus kleinen Quadraten. Klicken Sie auf **Outlook**.  
23. [ ] Wechseln Sie zu dem sich öffnenden Browser Tab. Dort sollte sich Outlook finden und darin die E-Mail aus dem Flow.  
24. [ ] Wechseln Sie wieder in den Browser-Tab des Flows zurück und klicken Sie oben rechts auf **Edit**.  
25. [ ] Ganz oben links unter dem App Launcher finden Sie den Pfeil **Back**. Klicken Sie darauf.  
26. [ ] In der Kachel **28-day run history** sollten Sie jetzt ein Datum sehen. Dort sehen Sie die Zeitpunkte, zu denen der Workflow zuletzt ausgeführt wurde. Klicken Sie auf das Datum, was tatsächlich ein Link ist.  
27. [ ] Hier sehen Sie noch einmal den Ausführungsverlauf. Damit können Sie jeden einzelnen Lauf eines Workflows 28 Tage lang prüfen.  
28. [ ] Sie haben das Lab erfolgreich abgeschlossen.
