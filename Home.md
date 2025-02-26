<html><head></head><body><h1>EasySave 3.0 - Wiki</h1>
<h2>📖 Introduction</h2>
<p>EasySave 3.0 est une application avancée de sauvegarde développée par ProSoft, permettant des sauvegardes en parallèle, la gestion de fichiers prioritaires, et une interface déportée pour le suivi des opérations en temps réel.</p>
<hr>
<h2>🛠️ Fonctionnalités Principales</h2>
<h3>✅ Sauvegarde en Parallèle</h3>
<ul>
<li>Permet d’exécuter plusieurs tâches de sauvegarde simultanément.</li>
<li>Optimisation des performances par gestion intelligente des ressources.</li>
</ul>
<h3>🔐 Gestion des Fichiers Prioritaires</h3>
<ul>
<li>Assure que les fichiers prioritaires définis par l'utilisateur sont traités en premier.</li>
<li>Bloque les sauvegardes des fichiers non prioritaires tant qu’il reste des fichiers prioritaires en attente.</li>
</ul>
<h3>📏 Restriction des Fichiers Volumineux</h3>
<ul>
<li>Interdiction de sauvegarder simultanément des fichiers au-delà d’une taille définie pour ne pas saturer la bande passante.</li>
<li>Possibilité de paramétrer cette limite dans les réglages de l’application.</li>
</ul>
<h3>🖥️ Interface Graphique &amp; Console Déportée</h3>
<ul>
<li>Interface utilisateur intuitive basée sur <strong>Avalonia</strong>.</li>
<li>Console déportée pour suivre et gérer les sauvegardes à distance via <strong>Sockets</strong>.</li>
</ul>
<h3>📊 Surveillance et Gestion du Réseau <em>(Optionnel)</em></h3>
<ul>
<li>Réduction automatique des flux de sauvegarde en cas de charge réseau excessive.</li>
</ul>
<hr>
<h2>🚀 Installation</h2>
<h3>📌 Prérequis</h3>
<ul>
<li><strong>.NET 8.0</strong></li>
<li><strong>Visual Studio 2022</strong></li>
<li><strong>GitHub</strong> (gestion des versions)</li>
</ul>
<h3>🔧 Étapes d’installation</h3>
<ol>
<li><strong>Cloner le projet</strong>
<pre><code class="language-sh">git clone https://github.com/ProSoft/EasySave.git
</code></pre>
</li>
<li><strong>Accéder au répertoire du projet</strong>
<pre><code class="language-sh">cd EasySave
</code></pre>
</li>
<li><strong>Restaurer les dépendances</strong>
<pre><code class="language-sh">dotnet restore
</code></pre>
</li>
<li><strong>Compiler l’application</strong>
<pre><code class="language-sh">dotnet build
</code></pre>
</li>
<li><strong>Exécuter EasySave</strong>
<pre><code class="language-sh">dotnet run
</code></pre>
</li>
</ol>
<hr>
<h2>📂 Fichiers Importants</h2>

📄 Fichier | 📌 Description
-- | --
EasySave.GUI/ | Interface graphique basée sur Avalonia
EasySave.Server/ | Serveur de gestion des sauvegardes
EasySave.Client/ | Client distant permettant le suivi et la gestion
appsettings.json | Fichier de configuration de l’application
Logs/ | Dossier contenant les logs des opérations


<hr>
<h2>🚀 Prochaines Évolutions</h2>
<ul>
<li>📊 Amélioration des performances du cryptage des fichiers.</li>
<li>🌐 Intégration d'une API REST pour gestion distante.</li>
<li>⚡ Optimisation du multi-threading pour le transfert des fichiers.</li>
</ul>
<hr>
<h2>📞 Contact</h2>
<p><strong>ProSoft</strong> - Support technique</p>
<ul>
<li>📧 Email : <a href="mailto:support@prosoft.com">support@prosoft.com</a></li>
<li>🌐 Site Web : <a href="https://prosoft.com/">prosoft.com</a></li>
<li>📘 GitHub : <a href="https://github.com/ProSoft/EasySave">EasySave Repository</a></li>
</ul>
<hr>
<p>🛠️ <strong>Développé par l’équipe ProSoft - 2024</strong> 🚀</p></body></html># EasySave 3.0 - Wiki

## 📖 Introduction
EasySave 3.0 est une application avancée de sauvegarde développée par ProSoft, permettant des sauvegardes en parallèle, la gestion de fichiers prioritaires, et une interface déportée pour le suivi des opérations en temps réel.

---

## 🛠️ Fonctionnalités Principales
### ✅ Sauvegarde en Parallèle
- Permet d’exécuter plusieurs tâches de sauvegarde simultanément.
- Optimisation des performances par gestion intelligente des ressources.

### 🔐 Gestion des Fichiers Prioritaires
- Assure que les fichiers prioritaires définis par l'utilisateur sont traités en premier.
- Bloque les sauvegardes des fichiers non prioritaires tant qu’il reste des fichiers prioritaires en attente.

### 📏 Restriction des Fichiers Volumineux
- Interdiction de sauvegarder simultanément des fichiers au-delà d’une taille définie pour ne pas saturer la bande passante.
- Possibilité de paramétrer cette limite dans les réglages de l’application.

### 🖥️ Interface Graphique & Console Déportée
- Interface utilisateur intuitive basée sur **Avalonia**.
- Console déportée pour suivre et gérer les sauvegardes à distance via **Sockets**.

### 📊 Surveillance et Gestion du Réseau *(Optionnel)*
- Réduction automatique des flux de sauvegarde en cas de charge réseau excessive.

---

## 🚀 Installation
### 📌 Prérequis
- **.NET 8.0**
- **Visual Studio 2022**
- **GitHub** (gestion des versions)

### 🔧 Étapes d’installation
1. **Cloner le projet**
   ```sh
   git clone https://github.com/ProSoft/EasySave.git
   ```
2. **Accéder au répertoire du projet**
   ```sh
   cd EasySave
   ```
3. **Restaurer les dépendances**
   ```sh
   dotnet restore
   ```
4. **Compiler l’application**
   ```sh
   dotnet build
   ```
5. **Exécuter EasySave**
   ```sh
   dotnet run
   ```

---

## 📂 Fichiers Importants
| 📄 Fichier | 📌 Description |
|-----------|--------------|
| `EasySave.GUI/` | Interface graphique basée sur Avalonia |
| `EasySave.Server/` | Serveur de gestion des sauvegardes |
| `EasySave.Client/` | Client distant permettant le suivi et la gestion |
| `appsettings.json` | Fichier de configuration de l’application |
| `Logs/` | Dossier contenant les logs des opérations |

---

## 📜 Manuel d’Utilisation
### 🎬 Lancer une sauvegarde
1. **Depuis l’interface graphique :**
   - Sélectionner une tâche et cliquer sur **"Exécuter"**.
2. **Depuis la console déportée :**
   - Se connecter au serveur et envoyer la commande : `execute`

### ⏸️ Mettre en pause une tâche
- `pause-[ID_TACHE]`
- L’exécution sera suspendue après la copie du fichier en cours.

### ⏯️ Reprendre une tâche en pause
- `resume-[ID_TACHE]`

### ❌ Arrêter une tâche immédiatement
- `stop-[ID_TACHE]`

---

## 🛠️ Support Technique
### 📍 Emplacement des fichiers
- **Configuration :** `appsettings.json`
- **Logs :** `Logs/`
- **Sauvegardes :** définies par l’utilisateur dans l’interface.

### 💻 Configuration Minimale Requise
| Composant | Recommandation |
|-----------|---------------|
| Processeur | Intel Core i3 ou équivalent |
| RAM | 4 Go minimum |
| Espace disque | 500 Mo |
| OS | Windows 10 / macOS / Linux |

---

## 🚀 Prochaines Évolutions
- 📊 Amélioration des performances du cryptage des fichiers.
- 🌐 Intégration d'une API REST pour gestion distante.
- ⚡ Optimisation du multi-threading pour le transfert des fichiers.

---

## 📞 Contact
**ProSoft** - Support technique
- 📧 Email : [support@prosoft.com](mailto:support@prosoft.com)
- 🌐 Site Web : [[prosoft.com](https://prosoft.com/)](https://prosoft.com)
- 📘 GitHub : [[EasySave Repository](https://github.com/ProSoft/EasySave)](https://github.com/ProSoft/EasySave)

---

🛠️ **Développé par l’équipe ProSoft - 2024** 🚀