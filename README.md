# ATLAS 1.0 – Die Welt verstehen

Persönliche, mobile Nachrichten-Web-App. Deutsch (Schweiz), ohne API-Schlüssel, ohne zusätzliche KI-Abrechnung. Sie enthält vier ausdrücklich als Demo markierte Lernbeispiele, keine vorab erfundenen Live-Nachrichten.

## Sofort am Windows-PC testen
ZIP entpacken, `index.html` in Edge oder Chrome öffnen. Die Oberfläche ist vollständig in der HTML-Datei enthalten. Im Datei-Modus können Browser den dauerhaften lokalen Speicher oder Zwischenablage-Zugriff einschränken. Für dauerhafte Nutzung wird HTTPS empfohlen.

## Kostenlos auf dem iPhone installieren (einmalige Einrichtung)
1. Unter https://github.com/new mit einem kostenlosen GitHub-Konto ein **öffentliches** Repository `atlas` erstellen. Keine persönlichen Nachrichten, Sicherungen, Zugangsdaten oder Chatverläufe dort hochladen.
2. Die fünf Dateien `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` aus dem entpackten Ordner ins Stammverzeichnis des Repositorys hochladen (Add file > Upload files > Commit changes). README.md ist optional. ZIP nicht als einzelne Datei hochladen.
3. Repository > Settings > Pages > Build and deployment > Source: Deploy from a branch > Branch: main > /(root) > Save. Nach erfolgreicher Bereitstellung erscheint die tatsächliche Website-Adresse in Pages. Sie lautet üblicherweise `https://DEIN-NAME.github.io/atlas/`.
4. Die Adresse in Safari auf dem iPhone öffnen. Teilen-Menü > Zum Home-Bildschirm > gegebenenfalls Als Web-App öffnen aktivieren > Hinzufügen.
5. ATLAS über das neue Symbol öffnen. Beim ersten Besuch Internetverbindung verwenden, damit die App-Dateien für die Offline-Nutzung gespeichert werden.

GitHub Pages stellt hier nur den öffentlichen, statischen Programmcode bereit. Nachrichten, Quizdaten und Lernfortschritt werden ausschliesslich im lokalen Browserspeicher des Geräts gehalten. Sie werden nicht zu GitHub übertragen. Beim Löschen von Websitedaten gehen sie verloren; regelmässig unter Mehr eine Sicherung exportieren. Zwischen Windows und iPhone gibt es keine automatische Synchronisation. Eine exportierte Sicherung kann auf dem anderen Gerät importiert werden.

## Morgen- und Abendbriefing
- ATLAS > Mehr > Auftrag kopieren & ChatGPT öffnen. Auftrag in ChatGPT einfügen und absenden.
- Die vollständige JSON-Antwort (gegebenenfalls über die Kopierfunktion des Codeblocks) kopieren oder als JSON-Datei speichern.
- Zurück in ATLAS > Mehr > JSON-Antwort einfügen > Briefing importieren.
- Die App zeigt Originalquellen, Zusammenfassung, Relevanz, Hintergrund, Unsicherheit, Perspektiven, geografische Marker und ggf. Empfehlungen sowie Verständnisfragen.
- Beim nächsten Briefing werden vorherige Themen im Auftrag genannt, um unnötige Wiederholungen zu vermeiden. Alte Briefings bleiben im Archiv (bis zu 120). Ein ChatGPT-Auftrag ist eine Aufforderung zur Recherche und keine Garantie für korrekte, aktuelle oder vollständig frei zugängliche Quellen. Prüfe wichtige Aussagen im Original.
- ChatGPT Plus und OpenAI API werden separat abgerechnet. Diese App verwendet keine API. ChatGPT öffnet als separate Website; es gibt keinen automatischen Austausch und keinen integrierten KI-Chat. Die App plant keine Hintergrundrecherche und sendet keine automatischen Push-Nachrichten. Du kannst dir optional zwei Erinnerungen auf dem iPhone setzen (z. B. 07:00 und 18:00) oder ChatGPT-Aufgaben für Briefings nutzen, sofern verfügbar. Die Daten müssen weiterhin manuell importiert werden.

## FAZ, Fotos und Konflikte
FAZ-Links öffnen im Original. Das Abo bleibt bei FAZ; ATLAS speichert keine Login-Daten, liest keine geschützten Volltexte automatisch und umgeht keine Bezahlschranken. Für fremde Artikel kann unter Mehr ein Link an ChatGPT übergeben werden. ChatGPT muss die Zugänglichkeit offenlegen.
Bilder werden nur angezeigt, wenn ein zulässiger direkter HTTPS-Bildlink in einem importierten Briefing enthalten ist und du ihn ausdrücklich lädst. Pressebilder sind nicht garantiert. Quellenfotos findest du in den Originalartikeln. Der Globus zeigt ungefähre Ortsangaben der importierten Ereignisse, keine Live-Frontlinien oder vollständige Konfliktlage.

## Lernfunktionen
Artikel markieren, merken, Quiz beantworten und Ergebnis speichern. Die Wiederholung wird je nach Ergebnis und Serie auf 1, 3, 7, 14 oder 30 Tage terminiert. Unter Wissen siehst du fällige Wiederholungen, letzte Quizquote und Lesezahl. Demo-Quiz zählt beim Testen ebenfalls zur Lernstatistik.

## Technische Hinweise
Keine externen JavaScript-Bibliotheken, keine Analytics, keine API-Schlüssel. Geografische Landflächen: Natural Earth (Public Domain). App-Shell: Service Worker und Web App Manifest. Externe Originalquellen, ChatGPT und optional angeforderte Bilder unterliegen deren eigenen Datenschutzbedingungen.
Die JavaScript-Syntax und Kernfunktionen wurden in einem Chromium-Test mit mobiler Bildschirmgrösse und simuliertem lokalen Speicher geprüft; tatsächliche Safari-Installation, Offline-Service-Worker und Clipboard-Verhalten auf dem iPhone sind noch nicht auf einem echten Gerät verifiziert. Keine Veröffentlichung oder Installation wurde durch den Ersteller vorgenommen.

Offizielle Dokumentation: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site · https://support.apple.com/guide/iphone/bookmark-a-website-iph42ab2f3a7/ios · https://help.openai.com/de-de/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform
