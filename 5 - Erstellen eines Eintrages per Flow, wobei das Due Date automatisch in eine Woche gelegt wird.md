## Erstellen eines Eintrages per Flow, wobei das Due Date automatisch in eine Woche gelegt wird
::: secondary
### Szenario
In diesem Lab werden wir wieder einen Eintrag erstellen wobei das Wiedervorlagedatum automatisch auf eine Woche ab dem aktuellen Datum gesetzt wird. Dazu werden wir mit einer Variablen und mit Formeln arbeiten.
:::
---
### Aufgabe 1 – Der Sharepoint Liste ein Feld Wiedervorlage hinzufügen.
1. [ ] Wechseln Sie in den Browser Tab, in dem Ihre SharePoint-Website offen ist. Unterhalb der Liste befindet sich ein Scrollbalken. Scrollen Sie mit diesem ganz nach rechts. In der Zeile der Spaltenüberschriften ist der letzte Eintrag **+ Add column**. Eventuell ist dieser abgeschnitten. Klicken Sie darauf.
2. [ ] Klicken Sie in der Liste der Datentypen auf den dritten Eintrag, **Date and Time** und **Next**.
3. [ ] Geben Sie in das Feld **Name** Wiedervorlage ein. 
4. [ ] Klicken Sie auf **Speichern**.
### Aufgabe 2 – Workflow erstellen und Wiedervorlagedatum anpassen.
1. [ ] Wechseln Sie in den Browser Tab, in dem Sie ihren letzen Flow offen haben. Ganz oben links unter dem App Launcher finden Sie den Pfeil **Back**. Klicken Sie darauf.
2. [ ] Falls eine Meldung erscheint, **Your flow is ready**, schließen Sie dies.
3. [ ] Am linken Rand befindet sich eine Navigation. Wenn Sie diese Navigation nicht finden, ganz oben links sind drei Striche. Klicken Sie auf diese und die Navigation wird damit sichtbar.
4. [ ] Klicken Sie in der linken Navigation auf **My flows**. Klicken Sie auf den Flow **Ticket erstellen**.
5. [ ] Klicken Sie oben auf **Edit**. 
6. [ ] Klicken Sie **unter** dem Trigger und **über** der Aktion **Create Item** auf das + Zeichen.
7. [ ] Im Eingabefeld *Search for an action or connector* oben im Panel suchen Sie nach Initialize variable. Klicken Sie auf die Aktion **Initialize variable** im Konnektor **Variable**.
8. [ ] Tragen Sie in Name Datum Wiedervorlage ein.
9. [ ] Wählen Sie bei Type **String** aus.
10. [ ] Klicken Sie in das Feld **Value**. Es erscheint am rechten Rand eine ovale, blaue Kartusche.  Klicken Sie in dieser auf das **Formelsymbol**, NICHT auf den Blitz.
11. [ ] In dem Eingabefeld geben Sie ein addDays(utcNow(),7). Mit dieser Formel werden zum aktuellen Datum sieben Tage addiert. Klicken Sie auf **Add**.
12. [ ] Klicken Sie auf die Aktion **Create Item**.
13. [ ] Klicken Sie im Panel der Aktion auf **Show all**. Löschen Sie die alle alten Werte und tragen Sie die folgenden Werte ein:
    - **Title**:Test aus Flow mit Wiedervorlage
	- **Issue description**:Demonstration, wie ein Wert mit Power Automate erzeugt wird, inklusive eines Wertes für die Wiedervorlage.
	- **Priority Value**: Low
	- **Status Value**: Completed
14. [ ] Klicken Sie in das Feld **Wiedervorlage**. Es erscheint am rechten Rand eine ovale, blaue Kartusche.  Klicken Sie in dieser auf den Blitz. Wählen Sie den Wert **Datum Wiedervorlage** unter der Aktion **Variables** aus. 
15. [ ] Klicken Sie oben rechts auf **Publish**.
16. [ ] Wenn das Speichern abgeschlossen ist, klicken Sie auf **Test**. 
17. [ ] Klicken Sie auf **Manually** und unten auf den Button **Test**. Klicken Sie auf **Next** und weiter **Run Flow** und **Done**.
18. [ ] Wechseln Sie in den Browser Tab, in dem ihre SharePoint Website angezeigt wird. Aktualisieren Sie die Seite. Es sollte sich jetzt ein neuer Eintrag in der Liste befinden, inklusive eines Wiedervorlagedatums in einer Woche. Sie müssen gegebenenfalls nach rechts scrollen.
19. [ ] Wechseln Sie in den Browser Tab, in dem Sie ihren Flow bearbeiten. 
20. [ ] Die Übung ist damit abgeschlossen
