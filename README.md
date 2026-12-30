# 🐍 Willkommen in deiner Python- & KI-Programmierumgebung!

Alles, was du brauchst, ist bereits fertig in deinem Browser eingerichtet – es sind keine Downloads oder Installationen nötig.

## Schritt 1: Dein erstes Python-Skript ausführen (30 Sekunden)
1. Klicke in der Dateiliste auf der linken Seite auf **`main.py`**.
2. Klicke oben rechts im Editor-Fenster auf den **▶ Play-Button**.
3. Schaue unten in das Terminal-Fenster – dort erscheint jetzt deine erste Python-Ausgabe!

---

## Schritt 2: Deinen KI-Assistenten starten (1 Minute)
Klicke ganz links in der vertikalen Symbolleiste auf das **Kilo-Code-Symbol**. Du kannst sofort loslegen, ohne Anmeldung und ohne Schlüssel.

1. Beim ersten Öffnen fragt Kilo, wie du arbeiten möchtest. Wähle **„Zuerst überprüfen“** (englisch: *Review first*). So siehst du jeden Schritt und entscheidest selbst, was geändert wird.
2. Unter dem Chatfenster siehst du den Modus und das Modell. **Code** und **Auto Free** sind für den Anfang richtig:
   - **Code:** Kilo schreibt und ändert Programme.
   - **Ask:** Kilo beantwortet nur Fragen und ändert nichts.

> 🔔 **Unten rechts erscheinen Vorschläge?** Installiere nichts davon. Wähle *Don't show again* oder schliesse die Meldung mit **×**.

> 🔒 **Nur Übungsdaten verwenden.** Anbieter kostenloser Modelle können deine Eingaben speichern. Gib deshalb keine Firmen- oder Personendaten und keine Passwörter ein.

**Es kommt eine Fehlermeldung?** Sende deine Anfrage nochmals oder starte einen neuen Chat. Hilft das nicht, klicke auf den Modellnamen, tippe `free` ein und wähle ein anderes kostenloses Modell.

---

## Schritt 3: Programmiere mit ganz normaler Sprache!
Schreibe unten in das Kilo-Chatfenster ein Ziel auf Deutsch oder Englisch, zum Beispiel:
> *"Schreibe ein einfaches Zahlenratespiel in `main.py` und starte es im Terminal, damit ich es spielen kann."*

### So arbeitet Kilo mit dir zusammen
* **Schrittweise Kontrolle:** Kilo fragt jedes Mal um Erlaubnis, bevor es eine Datei ändert oder einen Befehl im Terminal ausführt. Mit **Run** lässt du den Schritt zu, mit **Deny** lehnst du ihn ab und kannst sagen, was anders sein soll.
* **Erst lesen, dann zulassen:** Schau dir jede Änderung kurz an. Wenn du etwas nicht verstehst, frag nach: *"Erkläre mir diese Änderung in einfachen Worten."*
* **Wo das festgelegt ist:** Die Berechtigungen stehen in `kilo.jsonc`, die Arbeitsregeln für den Assistenten in `AGENTS.md`.

---

## 💾 Schritt 4: Deine Arbeit dauerhaft auf GitHub speichern
Beim Starten dieser Vorlage wurde automatisch eine **eigene, private Kopie** des Projekts in deinem persönlichen GitHub-Konto angelegt – Git ist bereits komplett für dich eingerichtet.

So sicherst du deine Änderungen dauerhaft:
1. Klicke ganz links in der Symbolleiste auf das **Source-Control-Symbol** (das Verzweigungs-Icon mit der kleinen Zahl).
2. Gib oben im Textfeld eine kurze Notiz ein, was du gemacht hast (z. B. `Zahlenratespiel fertig`).
3. Klicke auf den blauen Button **Commit** (bestätige bei Bedarf mit *Yes*) und anschliessend auf **Sync Changes** (oder **Push**).

---

## 🔑 Für später: Eigenes KI-Modell verbinden (optional)
Für den Anfang brauchst du das nicht. Es lohnt sich, wenn du ein bestimmtes Modell nutzen möchtest oder die kostenlosen Modelle von Kilo ausgelastet sind.

### Option A: OpenRouter (kostenlos, ohne Kreditkarte)
OpenRouter bietet dir viele Modelle zur Auswahl, darunter kostenlose (bis zu 50 Anfragen pro Tag).
1. Gehe auf [openrouter.ai](https://openrouter.ai) und melde dich mit deinem Google- oder GitHub-Konto an.
2. Öffne [openrouter.ai/keys](https://openrouter.ai/keys), klicke auf **Create Key**, vergib einen beliebigen Namen (z. B. `Python Kurs`) und **kopiere den Schlüssel** (`sk-or-...`).
3. Wechsle zurück in diesen Editor und öffne **Kilo Code** in der linken Seitenleiste:
   - Klicke auf das **⚙ Zahnrad-Symbol** und öffne den Reiter **Providers**
   - Klicke bei **OpenRouter** auf **Connect**, füge deinen kopierten Schlüssel ein und speichere
4. Öffne im Chatfenster die **Modellauswahl**, tippe `free` ein und wähle ein Modell, das auf **`:free`** endet.

> 🔑 **Dein Schlüssel ist wie ein Passwort.** Füge ihn nur in den Kilo-Einstellungen ein, nie in eine Datei im Projekt oder in den Chat.

### Option B: Eigenes OpenAI- oder Anthropic-Konto nutzen
*Hinweis: Ein normales ChatGPT-Plus- oder Claude-Pro-Web-Abo enthält keine API-Schlüssel. Nutze diese Option nur, wenn du bereits einen API-Key von [https://openai.com](https://openai.com) oder [https://anthropic.com](https://anthropic.com) besitzt.*
1. Öffne in **Kilo Code** die Einstellungen (⚙), gehe zum Reiter **Providers** und wähle **OpenAI** oder **Anthropic**.
2. Füge deinen API-Key ein und speichere.
3. Wähle im Chatfenster in der **Modellauswahl** dein gewünschtes Modell aus.

---

## 💡 Kurze Tipps für den Alltag
- **Pause machen & später weitermachen:** Deine Umgebung speichert Zwischenstände automatisch. Um später weiterzuarbeiten, öffne [https://github.com](https://github.com) und klicke auf deinen Workspace (nach 30 Minuten Inaktivität pausiert er automatisch, um dein kostenloses monatliches Zeitguthaben zu schonen).
- **Kostenloses Limit:** Kostenlose Modelle sind begrenzt. Ist eines ausgelastet, warte kurz oder wähle ein anderes. Bei OpenRouter sind es bis zu 20 Anfragen pro Minute und 50 pro Tag.
