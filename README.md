# 🍺 Homebrew Tap für MKIT-DomQuery (macOS)

**🤖 Transparenzhinweis gemäß EU AI Act (Verordnung (EU) 2024/1689, Art. 50):**  
Dieses Repository und die zugehörige Homebrew-Formula wurden unter Einsatz von Künstlicher Intelligenz (**AI GENERATED**) erstellt und gepflegt. **Verwende Code mit Vorsicht.**

Offizielles Homebrew-Tap-Repository für **[MKIT-DomQuery](https://github.com/Only4Demo/MKIT-DomQuery)** ([DomQuery.de](https://domquery.de)) – das modulare CLI-Toolkit mit **34 Befehlen** zur Domain-Verfügbarkeitsprüfung (RDAP/WHOIS), DNS/SSL-Audits, Markenrecherche (DPMA/EUIPO/WIPO) und Pitch-Exposés.

---

## 📍 Wo wird was eingegeben? (Schritt-für-Schritt)

1. **Terminal öffnen:** Drücke auf deinem Mac **`Cmd + Leertaste`**, tippe **`Terminal`** ein und bestätige mit **`Enter`**.
2. **Tap einbinden, installieren & einrichten:** Kopiere den folgenden Befehl in das geöffnete Terminal-Fenster und drücke **`Enter`**:

```bash
brew tap Only4Demo/mkit-domquery && brew trust only4demo/mkit-domquery && brew install mkit-domquery && domquery-setup
```

3. **Shell einmalig neu laden:** Gib anschließend im Terminal ein (oder öffne ein neues Terminal-Fenster):

```bash
source ~/.zshrc
```

*(Falls du Bash statt Zsh nutzt: `source ~/.bashrc`)*

---

## 🔄 Updates & Deinstallation (im Terminal)

* **Toolkit aktualisieren:**
  ```bash
  brew update && brew upgrade mkit-domquery && domquery-setup
  ```
* **Toolkit wieder entfernen:**
  ```bash
  domq-uninstall && brew uninstall mkit-domquery && brew untap Only4Demo/mkit-domquery
  ```

---

## 🔗 Weiterführende Links

* **Hauptprojekt & vollständige 34-Befehle-Übersicht:** [https://github.com/Only4Demo/MKIT-DomQuery](https://github.com/Only4Demo/MKIT-DomQuery)
* **Website & Live-Befehls-Konfigurator:** [https://domquery.de](https://domquery.de)
* **Lizenz:** MIT-Lizenz (siehe Haupt-Repository)
