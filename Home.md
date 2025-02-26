<html><head></head><body>

<!-- Language switch -->
<p>
  📚 <a href="https://github.com/theoplzr/EasySave/wiki/Accueil">🇫🇷 Read in French</a> | <a href="https://github.com/theoplzr/EasySave/wiki">🇬🇧 Read in English</a>
</p>

<h1>EasySave 3.0 - Wiki</h1>

<h2>📖 Introduction</h2>
<p>EasySave 3.0 is an advanced backup application that allows parallel backups, priority file management, and a remote interface for real-time monitoring of operations.</p>
<hr>

<h2>🛠️ Main Features</h2>

<h3>✅ Parallel Backup</h3>
<ul>
<li>Allows multiple backup tasks to be executed simultaneously.</li>
<li>Optimizes performance through intelligent resource management.</li>
</ul>

<h3>🔐 Priority File Management</h3>
<ul>
<li>Ensures that user-defined priority files are processed first.</li>
<li>Blocks non-priority backups as long as priority files are pending.</li>
</ul>

<h3>📏 Large File Restrictions</h3>
<ul>
<li>Prevents simultaneous backups of files exceeding a defined size to avoid bandwidth saturation.</li>
<li>Allows configuring this limit in the application settings.</li>
</ul>

<h3>🖥️ Graphical Interface & Remote Console</h3>
<ul>
<li>Intuitive user interface based on <strong>Avalonia</strong>.</li>
<li>Remote console to monitor and manage backups via <strong>Sockets</strong>.</li>
</ul>

<h3>📊 Network Monitoring and Management <em>(Optional)</em></h3>
<ul>
<li>Automatically reduces backup flow in case of excessive network load.</li>
</ul>

<hr>

<h2>🚀 Installation</h2>

<h3>📌 Prerequisites</h3>
<ul>
<li><strong>.NET 8.0</strong></li>
<li><strong>Visual Studio 2022</strong></li>
<li><strong>GitHub</strong> (for version control)</li>
</ul>

<h3>🔧 Installation Steps</h3>
<ol>
<li><strong>Clone the project</strong>
<pre><code class="language-sh">git clone https://github.com/theoplzr/EasySave.git</code></pre>
</li>

<li><strong>Navigate to the project directory</strong>
<pre><code class="language-sh">cd EasySave.GUI</code></pre>
</li>

<li><strong>Restore dependencies</strong>
<pre><code class="language-sh">dotnet restore</code></pre>
</li>

<li><strong>Build the application</strong>
<pre><code class="language-sh">dotnet build</code></pre>
</li>

<li><strong>Run EasySave</strong>
<pre><code class="language-sh">dotnet run</code></pre>
</li>
</ol>

<hr>

<h2>📂 Important Files</h2>

📄 File | 📌 Description
-- | --
EasySave.GUI/ | Graphical interface based on Avalonia
EasySave.Server/ | Backup management server
EasySave.Client/ | Remote client for monitoring and control
appsettings.json | Application configuration file
Logs/ | Folder containing operation logs

<hr>

<h2>🚀 Upcoming Features</h2>
<ul>
<li>📊 Performance improvements for file encryption.</li>
<li>🌐 Integration of a REST API for remote management.</li>
<li>⚡ Optimization of multi-threading for file transfers.</li>
</ul>

<hr>

<h2>🛠️ Developed by</h2>

<table>
<thead>
    <tr>
      <th scope="col">Avatar</th>
      <th scope="col">Username</th>
      <th scope="col">Last Name</th>
      <th scope="col">First Name</th>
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

<p>EasySave - 2024</p>

<!-- Language switch -->
<p>
  📚 <a href="https://github.com/theoplzr/EasySave/wiki/Accueil">🇫🇷 Read in French</a> | <a href="https://github.com/theoplzr/EasySave/wiki">🇬🇧 Read in English</a>
</p>

</body></html>
