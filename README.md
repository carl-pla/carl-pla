# Hi, ich bin Carl👋

Duales Studium (Data Science & KI) | Praxispartner: Siemens Karlsruhe

Ich bin dualer Student und angehender Entwickler an der Schnittstelle zwischen Datenwissenschaft, KI-Infrastruktur und praktischer Webentwicklung. Bei **Siemens** lerne ich, wie skalierbare Software-Architekturen entstehen. In meiner Freizeit baue ich eigene Tools und vertiefe mein Informatik-Fundament mit dem **Harvard CS50x Computer Science** Kurs.

Ich bin angehender Junior-Entwickler und bastele gerne an funktionierenden Prototypen – von der Datenquelle bis zum Deployment.
---

## 🛠️ Mein Tech-Stack & Fokus

### 🟢 Das setze ich in Projekten um:
*   **Backend & Data:** Python (Pandas, NumPy, Scikit-Learn), FastAPI, SQL
*   **Frontend:** HTML, CSS, JavaScript/TypeScript und React (Beginner)
*   **DevOps & Fundament:** Git/GitHub, CI/CD-Pipelines, Docker & Kubernetes (Beginner), C (via CS50x)
*   **KI-Agents:** Agents & Skills, MCP-Konnektoren, LLM-Workflows
*   **Embedded & IoT:** ESP32 (C++/Arduino), MQTT über TLS, Wake-on-LAN, Netzwerkgrundlagen

---

## 🚀 Meine Projekte & Repositories

Hier ist eine Übersicht meiner aktuellen Arbeiten:

## Private Projekte
### 🧠 gen_stack – Second Brain Setup nach der PARA-Methode
*   **Worum geht's?** Ein Plugin, mit dem sich jeder Nutzer sein eigenes „Second Brain“ nach der PARA-Methode (Projects, Areas, Resources, Archive) aufsetzen kann. Ein geführtes Setup geht den Prozess einmal gemeinsam mit dem Nutzer durch. Die Logik bleibt dauerhaft erhalten: Agents und Skills, z. B. für das Einsortieren der Inbox. Ausgeliefert wird das Plugin ohne persönliche Daten, jeder Nutzer füllt es mit seinen eigenen Inhalten. Für die Anbindung externer Tools werden MCP-Konnektoren mitgeliefert.
*   **Tech-Stack:** KI-Agents & Skills, MCP-Konnektoren (Model Context Protocol), geführter Setup-Prozess
*   **Status:** 🚧 In Arbeit – Veröffentlichung als Plugin geplant
*   **Repo:** folgt (`gen_stack`)

### 🔌 ESP32 Remote Wake Gateway
*   **Worum geht's?** Ein günstiger ESP32, der meinen Heim-PC per Wake-on-LAN aus der Ferne startet – auch hinter CGNAT, ohne Portfreigaben. Der ESP32 hält eine ausgehende MQTT-Verbindung (TLS) zu einem Broker, validiert eingehende Wake-Befehle, sendet das Magic Packet ins lokale Netz und prüft anschließend die Erreichbarkeit des Ziel-PCs. Status und Diagnosedaten werden als strukturierte Telemetrie zurückgemeldet.
*   **Tech-Stack:** C++ (ESP32/Arduino), MQTT über TLS (EMQX Cloud), UDP/Wake-on-LAN, JSON-Telemetrie
*   **Status:** 🚧 In Arbeit – erste MQTT- und Wake-Tests erfolgreich, Stabilitäts- und Zuverlässigkeitstests laufen
*   **Repo:** https://github.com/carl-pla/Esp32-WoL-ReliabilityTesting

## DevOps und Netzwerktechnik 
### 🎮 Kahoot-ähnliche Quiz-App zur OpenSource Nutzung 
*   **Worum geht's?** Ein an Kahoot angelehntes Quiz-Lernspiel – lizenzfrei und Open Source verfügbar. Microservice-Architektur, die auf Hetzner Server läuft und Multiplayer-Modi unterstützt.
*   **Tech-Stack:** Python, Docker, Kubernetes, Javascript 
*   **Status:** Uni-Projekt, bereits eingereicht (2.Semester)
*   **Repo:** https://github.com/Max-Christoph/QuizWebApp.git


## Softwareentwicklung 
### 👗 Second-Hand Sizeguide Manager
*   **Worum geht's?** Ein Tool, das Größenberater-Daten von verschiedenen Second-Hand-Plattformen via API-Scraping sammelt und aggregiert. Die Daten werden über eine intuitive grafische Benutzeroberfläche (GUI) nutzbar gemacht.
*   **Tech-Stack:** Python, REST-APIs, BeautifulSoup/Request-Scraping, Streamlit Frontend, Automatisiertes Email-System via SMTP
*   **Status:** Uni-Projekt, bereits eingereicht (2.Semester)
*   **Repo:** https://github.com/carl-pla/secondhand_sizeguide.git 

### 🍏 Food-Waste Tracker (CLI App)
*   **Worum geht's?** Ein praktischer Tracker gegen Lebensmittelverschwendung. Der Fokus lag hier bewusst nicht auf einer bunten UI, sondern auf sauberem Software-Engineering: Robustes Error-Handling, Edge-Case-Abfangung und ein sauberes CLI-User-Interface.
*   **Tech-Stack:** Python (CLI-Libraries), Simples CLI-Handling
*   **Status:** Uni-Projekt, bereits eingereicht (1.Semester)
*   **Repo:** https://github.com/carl-pla/projekt_food_waste


## Data Science 
### 🛒 eCommerce-Datensatz: Analyse & Machine Learning
*   **Worum geht's?** Nach der explorativen Datenanalyse kommt hier die prädiktive Datenanalyse. Es wurden 14 ML-Modelle mit verschiedenen Hyperparametern trainiert, um möglichst hohe Klassifikationsgenauigkeiten zu erhalten.
*   **Tech-Stack:** Python, Pandas, NumPy, Scikit-learn
*   **Status:** Uni-Projekt, bereits eingereicht (2.Semester)
*   **Repo:** https://github.com/D00mf1st/DataScieneKISemester2.git


### 🍷 Wein-Datensatz: Analyse & Visualisierung
*   **Worum geht's?** Klassisches Data-Science-Projekt. Exploration, Bereinigung und fortgeschrittene Manipulation eines komplexen Wein-Datensatzes. Stark dokumentiert (Jupyter Notebooks) mit aussagekräftigen Visualisierungen zur Mustererkennung. Reine explorative Datenanalyse.
*   **Tech-Stack:** Python, Pandas, NumPy, Matplotlib/Seaborn
*   **Status:** Uni-Projekt, bereits eingereicht (1.Semester)
*   **Repo:** https://github.com/carl-pla/portfolio_DS.KI.git


## Siemens-Projekte:
### 📈 ML-basierte Pipeline zur Markttrend-Analyse
*   **Worum geht's?** Eine geplante Pipeline, die Dokumente digitaler Dokumentationsplattformen automatisiert analysiert, um per Machine Learning aufkommende Markttrends zu erkennen.
*   **Tech-Stack:** Python, NLP / Text-Mining, Scikit-Learn
*   **Status:** 📅 Geplant (Architektur-Phase)

---

## 🎓 Weiterbildung:
*   **Harvard CS50x:** Ich absolviere aktuell den legendären Computer Science Kurs der Harvard University, um mein Verständnis für Algorithmen, Datenstrukturen, Memory Management (C) und tiefe IT-Konzepte auf ein solides Fundament zu stellen.
*   **Infrastruktur:** Umbau meines privaten Setups zu einer Linux-VM-Umgebung für realitätsnahes MLOps-Deployment


📫 **Kontakt:** carl.placek@icloud.com | Linkedin: Carl Placek | Workwise: Carl Placek | Junico: Carl Placek
