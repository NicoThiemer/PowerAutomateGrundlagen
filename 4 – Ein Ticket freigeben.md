## Arbeiten mit Excel

#### Szenario
  
In dieser Übung erstellen wir einen Flow, der in eine Exceldatei schreibt und diese liest. Das Ergebnis wird dann per E-Mail verschickt.

#### Aufgabe 1 – Eine Exceldatei in OneDrive ablegen
1. [ ] Öffnen Sie im Browser einen neuen Tab. Geben Sie in den Tab die folgende URL ein:https://ntsspeicherpublic.blob.core.windows.net/nicothiemer-de-downloads/DemoExcelTabel.xlsx) und drücken Sie Enter. Die Datei wurde in Edge geöffnet. Klicken Sie oben rechts auf **Download file**.

2. [ ] Öffnen Sie den Windows Explorer aus der Taskleiste und gehen in den Download-Ordner. Prüfen Sie, ob sich die Datei **DemoExcelTabel.xlsx** dort befindet.
3. [ ] Wechseln Sie in den Browser Tab, in dem Sie Ihren Flow bearbeiten. Klicken Sie ganz oben links auf den **App launcher**. Es ist dies das weiße Quadrat aus kleinen Quadraten. Klicken Sie dort auf **OneDrive**.
4. [ ] Klicken Sie oben links auf **Create or upload** und weiter auf **Flies upload**. Navigieren Sie zum Download-Ordner und laden Sie die Excel Datei **DemoExcelTabel.xlsx** hoch.
5. [ ] Klicken Sie auf den Link **My files** in der linken Navigation.
6. [ ] Suchen Sie die Datei **DemoExcelTabel.xlsx** und öffnen Sie diese.
7. [ ] Sie sehen eine Tabelle mit Kopfzeile und drei Einträgen.
8. [ ] Schließen Sie unbedingt den Browser Tab wieder, in der die Excel Tabelle angezeigt wird.

#### Aufgabe 2 – Eine Exceldatei schreiben
1. [ ] Gehen Sie in den Browser-Tab, in dem Sie den Flow bearbeiten. Ganz oben links unter dem App Launcher finden Sie den Pfeil **Back**. Klicken Sie darauf.
2. [ ] Am linken Rand befindet sich eine Navigation. Wenn Sie diese Navigation nicht finden, ganz oben links sind drei Striche. Klicken Sie auf diese und die Navigation wird damit sichtbar.
3. [ ] Klicken Sie in der linken Navigation auf **+ Create**.
4. [ ] Klicken Sie auf die zweite Kachel von links, **Instant cloud flow**.
5. [ ] Tragen Sie unter **Flow name** Arbeiten mit Excel ein.
6. [ ] Als Trigger wählen Sie **Manually trigger a flow**.
7. [ ] Klicken Sie auf **Create**.
8. [ ] Klicken Sie auf das + Zeichen unter dem Trigger.
9. [ ] Im Eingabefeld*Search for an action or connector* oben im Panel suchen Sie nach Add a row into a table. Klicken Sie auf die Aktion **Add a row into a table** im Konnektor **Excel Online (Business)**.
10. [ ] Klicken Sie auf **Sign In**. Folgen Sie dem Dialog und benutzen Sie das Login, welches Ihnen mitgeteilt wurde.
11. [ ] Klicken Sie auf das Dropdown im Feld **Location**. Wählen Sie den ersten Eintrag, **OneDrive for Business**.
12. [ ] Klicken Sie auf das Dropdown **Document Library**. Wählen Sie dort **Dokumente**.
13. [ ] Klicken Sie auf das Ordnersymbol im Feld **File**. Wählen Sie dort den letzten Eintrag, **DemoExcelTabel.xlsx**.
14. [ ] Klicken Sie auf das Dropdown **Table**. Wählen Sie dort den Eintrag, **Tabelle1**.
15. [ ] Klicken Sie auf **Show all**.
16. [ ] Tragen Sie die folgenden Werte ein:
- **ID**:4
- **Benutzer**:Hans Test
- **Rolle**:Tester
- **Tätigkeit**:Versuch macht klug

#### Aufgabe 3 – Eine Exceldatei lesen
1. [ ] Klicken Sie auf das + Zeichen unterhalb von **Add a row into a table**.
2. [ ] Im Eingabefeld *Search for an action or connector* oben im Panel suchen Sie nach List rows present in a table. Klicken Sie auf die Aktion **List rows present in a table** im Konnektor **Excel Online (Business)**.
3. [ ] Klicken Sie auf das Dropdown im Feld **Location**. Wählen Sie den ersten Eintrag, **OneDrive for Business**.
4. [ ] Klicken Sie auf das Dropdown **Document Library**. Wählen Sie dort **Dokumente**.
5. [ ] Klicken Sie auf das Ordnersymbol im Feld **File**.. Wählen Sie dort den letzten Eintrag, **DemoExcelTabel.xlsx**.
6. [ ] Klicken Sie auf das Dropdown **Table**. Wählen Sie dort den Eintrag, **Tabelle1**.
7. [ ] Klicken Sie auf das + Zeichen unterhalb von **In Tabelle vorhandene Zeilen auflisten**.
8. [ ] Im Eingabefeld *Search for an action or connector* suchen Sie nach Select. Klicken Sie auf die Aktion **Select** im Konnektor  *Data operations*. Diese Aktion dient dazu, ein Array aus den Daten der Tabelle zu erzeugen, mit dem wir weiterarbeiten können.
9. [ ] Klicken Sie in das Eingabefeld **From** und dort auf den Blitz in der blauen Kartusche rechts.
10. [ ] Klicken Sie auf den Wert **body/value** aus der Aktion **List rows present in a table**.
11. [ ] In der Gruppe **Map** klicken Sie in das Feld **Enter key** und schreiben dort Benutzer.
12. [ ] Klicken Sie in das Textfeld daneben mit der Beschriftung **Enter value** und dort auf den Blitz in der blauen Kartusche rechts.
13. [ ] Klicken Sie in der Aktion **List rows present in a table** auf **See more**.
14. [ ] Klicken Sie auf **Benutzer** in der Aktion **List rows present in a table**. Dazu müssen Sie eventuell scrollen.
15. [ ] Fügen Sie in der zweiten Zeile bei **Enter key** den Wert Rolle ein.
16. [ ] Klicken Sie in das Textfeld daneben mit der Beschriftung **Enter value** und dort auf den Blitz in der blauen Kartusche rechts.
17. [ ] Klicken Sie in der Aktion **List rows present in a table** auf **See more**.
18. [ ] Klicken Sie auf **Rolle** in der Aktion **List rows present in a table**. Dazu müssen Sie eventuell scrollen.
19. [ ] Fügen Sie in der dritten Zeile bei **Enter key** den Wert Tätigkeit ein.
20. [ ] Klicken Sie in das Textfeld daneben mit der Beschriftung **Enter value** und dort auf den Blitz in der blauen Kartusche rechts.
21. [ ] Klicken Sie in der Aktion **List rows present in a table** auf **See more**.
22. [ ] Klicken Sie auf **Tätigkeit** in der Aktion **List rows present in a table**. Dazu müssen Sie eventuell scrollen.
23. [ ]Sollte die Aktion automatisch in eine **„Apply to each** gesetzt werden, ziehen Sie die Aktion **Select** aus der „Apply to each“-Schleife heraus und platzieren die Aktion **über** der „Apply to each“-Schleife. Klicken Sie anschließend auf die „Apply to each“-Schleife und im Konfigurationspanel auf die drei Punkte oben rechts und wählen dort **Delete**.
24. [ ] Klicken Sie auf das + Symbol unter der Aktion **Select**. Im Eingabefeld *Search for an action or connector* suchen Sie nach Create HTML table. Klicken Sie auf die Aktion **Create HTML table** im Konnektor  *Data operations*. Dazu müssen Sie wahrscheinlich nach unten scrollen.
25. [ ] Klicken Sie in das Eingabefeld **From** und dort auf den Blitz in der blauen Kartusche rechts.
26. [ ] Klicken Sie auf **Output** der Aktion **Select**.
27. [ ] Klicken Sie auf das Pluszeichen unterhalb der Aktion **Create HTML table**.
28. [ ] Im Eingabefeld *Search for an action or connector* oben im Panel suchen Sie nach Send an email. Klicken Sie auf die Aktion **Send an email (V2)** im Konnektor **Office 365 Outlook**.
29. [ ] In dem erscheinenden Panel zur Konfiguration der E-Mail geben sie unter **To:** den Namen Ihres Login Kontos ein, welchen Sie vom Trainer erhalten haben.
30. [ ] Geben Sie weiter in dem Panel der Aktion die folgenden Werte ein
    - **Subject**: Test Lab 8  Inhalt der Exceldatei
31. [ ] Klicken Sie in das Feld Text und dort auf den Blitz in der blauen Kartusche rechts.
32. [ ] Klicken Sie auf **Output** in der Aktion **Create HTML table**.
33. [ ] Klicken Sie oben rechts auf **Publish**.
34. [ ]  Klicken Sie auf **Manually** und unten auf den Button **Test**. Klicken Sie auf **Next** und weiter **Run Flow** und **Done**.
35. [ ] Wechseln Sie in den Browser Tab, in dem Outlook offen ist. Sie sollten jetzt die E-Mail **Test Lab 8  Inhalt der Exceldatei** sehen.
36. [ ] Wechseln Sie in den Browser Tab, in dem Sie Ihren Flow bearbeiten. Der Flow sollte abgeschlossen sein.
37. [ ] Die Übung ist damit abgeschlossen.
