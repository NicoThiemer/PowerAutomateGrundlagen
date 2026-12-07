3 – Erstellen eines Eintrages per Flow und versenden einer Mail mit Rückgabewerten
::: secondary
### Szenario
In diesem Lab erstellen Sie einen Flow, der als Alternative verwendet werden kann, wenn man neue Einträge in die SharePoint Liste machen möchte. Dieser Flow dient primär als Beispiel und weniger als Praxisanleitung. Wenn der Eintrag erstellt wurde, verschicken Sie noch eine E-Mail, welche die Werte des neuen Eintrages enthält.
Natürlich könnte der Flow aber auch automatisch starten, zum Beispiel beim Eintreffen einer neuen E-Mail. Diese könnte ausgelesen und das Ticket erstellt werden.

---
### Aufgabe 1 – Einen Workflow erstellen und einen neuen Eintrag anlegen
- [ ] 1. Sie sollten jetzt drei Tabs im Browser offen haben. Ganz links **Microsoft Power Automate | My**, dann **Outlook** und rechts davon Ihre SharePoint Website. Klicken Sie in den ganz linken Tab, **Microsoft Power Automate | My …**.
- [ ] 2. Am linken Rand befindet sich eine Navigation. Wenn Sie diese Navigation nicht finden, ganz oben links sind drei Striche. Klicken Sie auf diese und die Navigation wird damit sichtbar.
- [ ] 4. Klicken Sie in der linken Navigation auf **+ Create**.
- [ ] 5. Klicken Sie auf die zweite Kachel von links, **Instant cloud flow**.
- [ ] 6. Tragen Sie unter **Flow name** Ticket erstellenein.
- [ ] 7. Wählen Sie unter **Choose how to trigger this flow** den Trigger **Manually trigger a flow** und klicken Sie auf **Create**.
- [ ] 8. Klicken Sie auf das + Zeichen unter dem Trigger. Im Eingabefeld *Nach einer Aktion oder Konnektor suchen* oben im Panel suchen Sie nach Element erstellen. Klicken Sie auf die Aktion **Element erstellen** im Konnektor **SharePoint**.
- [ ] 9. Klicken Sie auf das Dropdown **Websiteadresse**. Sollte sich ihre Website nicht darin befinden, klicken Sie im Dropdown auf **Benutzerdefinierten Wert eingeben**. Fügen Sie in das Eingabefeld die Website ein, die Sie von Trainer erhalten haben. 
- [ ] 10. Klicken Sie auf das Dropdown **Listenname**. Dort sollte sich ihre Liste befinden. Wählen Sie diese aus.
- [ ] 11. Klicken Sie auf **Alle anzeigen**.
- [ ] 12. Füllen Sie die angezeigten Felder mit den folgenden Werten. Lassen Sie die anderen Felder frei.
	-**Titel**:Test aus Flow
	-**Problembeschreibung**:Demonstration, wie ein Wert mit Power Automate erzeugt wird.
	-**Priorität**: Niedrig
	-**Status**: Erledigt
- [ ] 13. Klicken Sie auf das + Zeichen unter der Aktion **Element erstellen**. Im Eingabefeld *Nach einer Aktion oder Konnektor suchen* oben im Panel suchen Sie nach E-Mail senden. Klicken Sie auf die Aktion **E-Mail senden (V2)** im Konnektor **Office 365 Outlook**.
- [ ] 14. In dem erscheinenden Panel zur Konfiguration der E-Mail geben sie unter **An:** den Namen Ihres Login Kontos ein, welchen Sie vom Trainer erhalten haben.
- [ ] 15. Geben Sie weiter in dem Panel der Aktion die folgenden Werte ein
	- **Betreff**:Test Lab 3
- [ ] 16.	Klicken Sie in das Feld **Text**. Es erscheint am rechten Rand eine ovale, blaue Kartusche.  Klicken Sie in dieser auf den Blitz. Die Werte, die daraufhin erscheinen, sind die Rückgabewerte der vorherigen Aktionen. Klicken Sie auf **Problembeschreibung** in der Gruppe **Element erstellen**. 
- [ ] 17. Drücken Sie die Enter Taste und wieder auf dem Blitz in der blauen Kartusche. Klicken Sie auf **Priorität Value** in der Gruppe **Element erstellen**. 
- [ ] 18. Drücken Sie die Enter Taste und wieder auf dem Blitz in der blauen Kartusche. Klicken Sie auf **Status Value** in der Gruppe **Element erstellen**.  
- [ ] 19. Klicken Sie oben rechts auf **Speichern**.
- [ ] 20. Wenn das Speichern abgeschlossen ist, klicken Sie auf **Testen**. 
- [ ] 21. Klicken Sie auf **Manuell** und unten auf den Button **Testen**. Klicken Sie auf **Weiter** und weiter **Flow ausführen** und **Fertig**.
- [ ] 22. Wechseln Sie in den Browser Tab, in dem ihre SharePoint Website angezeigt wird. Aktualisieren Sie die Seite. Es sollte sich jetzt ein neuer Eintrag in der Liste befinden.
- [ ] 23. Wechseln Sie in den Browser Tap **E-Mail**. Es sollte jetzt die E-Mail angezeigt werden.
- [ ] 24. Wechseln Sie zurück in den Browser Tap **Flow bearbeiten**. 
- [ ] 25. Die Übung ist damit abgeschlossen.
