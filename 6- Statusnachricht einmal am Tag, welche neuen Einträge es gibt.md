## Statusnachricht einmal am Tag, welche neuen Einträge es gibt

#### Szenario
  
Dieser Workflow versendet einmal am Tag eine Nachricht darüber, welche neuen Einträge es gibt.

#### Aufgabe 1 – Einen zeitgesteuerten Workflow erstellen
1. [ ] Sie sollten noch im Browser-Tab sein, in dem Sie den Flow bearbeiten. Ganz oben links unter dem App Launcher finden Sie den Pfeil **Zurück**. Klicken Sie darauf.
2. [ ] Falls eine Meldung erscheint, **Your flow is ready**, schließen Sie diese mit **OK**.
3. [ ] Am linken Rand befindet sich eine Navigation. Wenn Sie diese Navigation nicht finden, ganz oben links sind drei Striche. Klicken Sie auf diese und die Navigation wird damit sichtbar.
4. [ ] Klicken Sie in der linken Navigation auf **+ Create**.
5. [ ] Klicken Sie auf die dritte Kachel von links, **Scheduled cloud flow**.
6. [ ] Tragen Sie unter **Flow name** Tägliches Update neuer Einträge ein.
7. [ ] Unter **Run this flow** klicken Sie auf das Dropdown **Minute** und wählen stattdessen **Day** aus. Klicken Sie anschließend auf **Create**.
8. [ ] Klicken Sie auf das + Zeichen unter dem Trigger. Im Eingabefeld *Search for an action or connector* oben im Panel suchen Sie nach Get items. Klicken Sie auf die Aktion **Get items** im Konnektor **SharePoint**.
9. [ ] Klicken Sie auf das Dropdown **Site Address**. Sollte sich Ihre Website nicht darin befinden, klicken Sie im Dropdown auf **Enter custom value**. Fügen Sie in das Eingabefeld die Website ein, die Sie vom Trainer erhalten haben.
10. [ ] Klicken Sie auf das Dropdown **List Name**. Dort sollte sich Ihre Liste befinden. Wählen Sie diese aus.
11. [ ] Klicken Sie auf **Show all**.
12. [ ] Wir möchten nur Elemente abrufen, welche jünger als 24 Stunden sind.Dazu müssen wir oDATA nutzen.
13. [ ] Die Formel dafür lautet Created gt '@{addHours(utcNow(), -24)}'. Fügen Sie diese Formel in das Feld **Filter Query** ein.
14. [ ] Sie können in eine beliebige KI den folgenden Prompt eingeben um die Formel zu erhalten: Ich nutze Power Automate und möchte in einer SharePoint Liste nur die Elemente abrufen, welche jünger als 24 Stunden sind. Erstelle eine Formel
15. [ ] Klicken Sie auf das + Symbol unter der Aktion **Get items**. Im Eingabefeld *Search for an action or connector* suchen Sie nach Select. Klicken Sie auf die Aktion **Select** im Konnektor *Data Operations*. Diese Aktion dient dazu, ein Array aus den Daten der Tabelle zu erzeugen, mit dem wir weiterarbeiten können. Sie können natürlich auch mehr Spalten hinzufügen, als wir hier in der Übung verwenden.
16. [ ] Klicken Sie in das Eingabefeld **From** und dort auf den Blitz in der blauen Kartusche rechts.
17. [ ] Klicken Sie auf den Wert **body/value** aus der Aktion **Elemente abrufen**.
18. [ ] In der Gruppe **Map** klicken Sie in das Feld **Enter key** und schreiben dort Ticketname.
19. [ ] Klicken Sie in das Textfeld daneben mit der Beschriftung **Enter value** und dort auf den Blitz in der blauen Kartusche rechts.
20. [ ] Klicken Sie auf **Title** in der Aktion **Elemente abrufen**. Dazu müssen Sie eventuell scrollen.
21. [ ] Fügen Sie in der zweiten Zeile bei **Enter key** den Wert Priorität ein.
22. [ ] Klicken Sie in das Textfeld daneben mit der Beschriftung **Enter value** und dort auf den Blitz in der blauen Kartusche rechts.
23. [ ] Klicken Sie auf **Priorität Value** in der Aktion **Elemente abrufen**. Dazu müssen Sie eventuell scrollen.
24. [ ] Sollte die Aktion automatisch in eine **„Apply to each** gesetzt werden, ziehen Sie die Aktion **Select** aus der „Apply to each“-Schleife heraus und platzieren die Aktion **über** der „Apply to each“-Schleife. Klicken Sie anschließend auf die „Apply to each“-Schleife und im Konfigurationspanel auf die drei Punkte oben rechts und wählen dort **Delete**.
25. [ ] Klicken Sie auf das + Symbol unter der Aktion **Select**. Im Eingabefeld *Search for an action or connector* suchen Sie nach Create HTML table. Klicken Sie auf die Aktion **Create HTML table** im Konnektor *Data operations*. Dazu müssen Sie wahrscheinlich nach unten scrollen.
26. [ ] Klicken Sie in das Eingabefeld **From** und dort auf den Blitz in der blauen Kartusche rechts.
27. [ ] Klicken Sie auf **Output** der Aktion **Select**.
28. [ ] Klicken Sie auf das + Zeichen unterhalb der Aktion **Create HTML table**. Im Eingabefeld *Search for an action or connector* oben im Panel suchen Sie nach Send an email (v2). Klicken Sie auf die Aktion **Send an email (v2)** im Konnektor **Office 365 Outlook**.
29. [ ] In dem erscheinenden Panel zur Konfiguration der E-Mail geben Sie unter **To:** den Namen Ihres Login-Kontos ein, welchen Sie vom Trainer erhalten haben.
30. [ ] Geben Sie weiter in dem Panel der Aktion für den Betreff die folgenden Werte ein Test Lab 6 Die neuen Tickets der letzten 24 Stunden
31. [ ] Klicken Sie in das Feld Text und dort auf den Blitz in der blauen Kartusche rechts.
32. [ ] Klicken Sie auf **Output** in der Aktion **Create HTML table**.
33. [ ] Klicken Sie oben rechts auf **Publish**.
34. [ ] Wenn das Speichern abgeschlossen ist, klicken Sie auf **Test**.
35. [ ] Klicken Sie auf **Manually** und unten auf den Button **Test**. Klicken Sie auf **Next** und weiter **Run Flow** und **Done**.
36. [ ] Wechseln Sie in den Browser-Tab, in dem Outlook offen ist. Sie sollten jetzt die E-Mail **Test Lab 6 – Die neusten Tickets der letzten 24 Stunden** sehen. Prüfen Sie die E-Mail.
37. [ ] Wechseln Sie in den Browser-Tab, in dem Sie Ihren Flow bearbeiten. Klicken Sie auf **Edit** oben rechts.
38. [ ] Die Übung ist damit abgeschlossen.
