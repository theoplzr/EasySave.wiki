<html><head></head><body>

<!-- Language switch -->
<p>
  📚 <a href="https://github.com/theoplzr/EasySave/wiki/Accueil">🇫🇷 Read in French</a> | <a href="https://github.com/theoplzr/EasySave/wiki">🇬🇧 Read in English</a>
</p>

<html><head></head><body><h1>EasySave 3.0 - Wiki</h1>
<h2>📖 Introduction</h2>
<p>EasySave 3.0 est une application avancée de sauvegarde, permettant des sauvegardes en parallèle, la gestion de fichiers prioritaires, et une interface déportée pour le suivi des opérations en temps réel.</p>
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
<pre><code class="language-sh">git clone https://github.com/theoplzr/EasySave.git
</code></pre>
</li>
<li><strong>Accéder au répertoire du projet (avec interface GUI)</strong>
<pre><code class="language-sh">cd EasySave.GUI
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
<h2>🛠️ Développé par</h2>
<table>
<thead>
    <tr>
      <th scope="col">Avatar</th>
      <th scope="col">Username</th>
      <th scope="col">Last name</th>
      <th scope="col">First name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://avatars.githubusercontent.com/u/91211569?v=4" alt="pfp silba57" width="40"/></td>
      <td>Silba57</td>
      <td>Rosier</td>
      <td>Basile</td>
    </tr>
    <tr>
      <td><img src="https://avatars.githubusercontent.com/u/184092977?v=4" alt="pfp theoplzr" width="40"/></td>
      <td>Theoplzr</td>
      <td>Pellizzari</td>
      <td>Théo</td>
    </tr>
    <tr>
      <td><img src="https://avatars.githubusercontent.com/u/182086617?v=4" alt="pfp axel595" width="40"/></td>
      <td>Axel595</td>
      <td>Mourot</td>
      <td>Axel</td>
    </tr>

  </tbody>
</table>
<hr>
<p>EasySave de ProSoft - 2024</p>
<!-- Language switch -->
<p>
  📚 <a href="wiki_fr.html">🇫🇷 Read in French</a> | <a href="wiki_en.html">🇬🇧 Read in English</a>
</p>

</body></html>
