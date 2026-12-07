## Wenn ein Ticket geschlossen wird, soll eine Mail verschickt werden

#### Szenario
  
Dieser Workflow versendet eine E-Mail, wenn ein Ticket geschlossen wird. Dafür muss der Trigger des Workflows angepasst werden.

#### Aufgabe 1 – Einen automatisierten Workflow erstellen
1. [ ] Sie sollten noch im Browser-Tab sein, in dem Sie den Flow bearbeiten. Ganz oben links unter dem App Launcher finden Sie den Pfeil **Back**. Klicken Sie darauf.
2. [ ] Falls eine Meldung erscheint, **Your flow is ready**, schließen Sie dies.
3. [ ] Am linken Rand befindet sich eine Navigation. Wenn Sie diese Navigation nicht finden, ganz oben links sind drei Striche. Klicken Sie auf diese und die Navigation wird damit sichtbar.
4. [ ] Klicken Sie in der linken Navigation auf **+ Create**.
5. [ ] Klicken Sie auf die erste Kachel von links, **Automated cloud flow**.
6. [ ] Tragen Sie unter **Flow name** Infomail, wenn Ticket geschlossen wird ein.
7. [ ] Wählen Sie den Trigger **When an item is created or modified** und klicken Sie dann auf **Create**.
8. [ ] Der Trigger muss noch konfiguriert werden. Klicken Sie auf den Trigger. Klicken Sie in dem Panel **When an item is created or modified** auf das Dropdown **Site Address**. Sollte sich Ihre Website nicht darin befinden, klicken Sie im Dropdown auf **Enter custom value**. Fügen Sie in das Eingabefeld die Website ein, die Sie vom Trainer erhalten haben.
9. [ ] Klicken Sie auf das Dropdown **List Name**. Dort sollte sich Ihre Liste befinden. Wählen Sie diese aus.
10. [ ] Klicken Sie auf **Settings**.
11. [ ] Klicken Sie unter **Trigger conditions** auf **+ Add**.
12. [ ] Da die Filterbedingung kompliziert ist, sollte dies mit einer KI erstellen lassen. Der Prompt lautet:Erstelle eine Triggerbedingung in Power Automate für SharePoint, dass nur gestartet wird, wenn im Dropdown-Feld einer SharePoint Liste das Feld Status den Wert Completed hat..
13. [ ] Kopieren Sie das Ergebnis @equals(triggerOutputs()?['body/Status/Value'], 'Completed') in das Feld für die Auslöserbedingungen.
14. [ ] Klicken Sie auf das + Zeichen unterhalb des Triggers.
15. [ ] Im Eingabefeld *Search for an action or connector* oben im Panel suchen Sie nach Send an email (v2). Klicken Sie auf die Aktion **Send an email (v2)** im Konnektor **Office 365 Outlook**.
16. [ ] In dem erscheinenden Panel zur Konfiguration der E-Mail geben Sie unter **To:** den Namen Ihres Login-Kontos ein, welchen Sie vom Trainer erhalten haben.
17. [ ] Geben Sie weiter in dem Panel der Aktion die folgenden Werte ein
    - **Subject**:Test Lab 7 Ticket geschlossen
18. [ ] Klicken Sie in das Feld **Text**. Schreiben Sie in das Feld Folgendes Ticket wurde geschlossen .
19. [ ] Es erscheint am rechten Rand eine ovale, blaue Kartusche. Klicken Sie in dieser auf den Blitz und klicken Sie auf **Titel** in der Aktion **When an item is created or modified**.
20. [ ] Klicken Sie oben rechts auf **Publish**.
21. [ ] Wenn das Speichern abgeschlossen ist, klicken Sie auf **Test**.
22. [ ] Klicken Sie auf **Manually** und unten auf den Button **Test**. Klicken Sie auf **Next** und weiter **Run Flow** und **Done**.
23. [ ] Wechseln Sie in den Browser-Tab, in dem Ihre SharePoint-Website angezeigt wird.
24. [ ] Ändern Sie in einem beliebigen Eintrag den Statuswert auf **Erledigt**.
25. [ ] Wechseln Sie in den Browser-Tab, in dem Outlook offen ist. Sie sollten jetzt die E-Mail sehen, welche geschickt wurde. Dies kann eine Weile dauern.
26. [ ] Wechseln Sie in den Browser-Tab, in dem Sie Ihren Flow bearbeiten. Der Flow sollte abgeschlossen sein.
27. [ ] Die Übung ist damit abgeschlossen.
