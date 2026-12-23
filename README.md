<h1 align="center">Salut, moi c'est Cyril 👋</h1>

<p align="center">
  <a href="https://github.com/DHoudetot-Cyril">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=800&color=2F81F7&center=true&vCenter=true&width=600&lines=Ing%C3%A9nieur+IA+junior;Agents+LLM+%C2%B7+RAG+%C2%B7+%C3%A9valuation;Docker+%C2%B7+CI%2FCD+%C2%B7+observabilit%C3%A9;Des+LLM+qui+tournent+en+local+%F0%9F%96%A5%EF%B8%8F" alt="Ingénieur IA junior · Agents LLM · RAG · Docker · CI/CD" />
  </a>
</p>

<p align="center">
  <strong>🎓 Jeune diplômé ingénieur · 🔎 Je cherche un CDI en <ins>AI Engineering</ins>, <ins>MLOps</ins> ou <ins>DevOps</ins></strong>
</p>

---

### 🧑‍💻 En bref

- 🤖 Je construis des **applications LLM qui vont au-delà de la démo** : agents, RAG, mesures de qualité, traces et monitoring.
- 🏠 Tous mes projets IA tournent **100 % en local** (llama.cpp, vLLM, Ollama) sur un GPU AMD avec ROCm. Pas de clé d'API, pas de données qui sortent.
- 📏 J'aime **mesurer avant d'affirmer** : tests, jeux d'évaluation, benchmarks et décisions d'architecture écrites (ADR).
- 🐧 Côté infra : Docker, CI GitHub Actions, Ansible, Linux au quotidien.

### 🛠️ Ma boîte à outils

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph">
  <img src="https://img.shields.io/badge/llama.cpp-000000?style=flat-square&logo=meta&logoColor=white" alt="llama.cpp">
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white" alt="Qdrant">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <br>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white" alt="Ansible">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white" alt="Terraform">
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus">
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <br>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white" alt="MariaDB">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
</p>

---

### ⭐ Projets phares

<table>
<tr>
<td colspan="2" valign="top">

#### 🏭 [plc-mcp](https://github.com/DHoudetot-Cyril/plc-mcp)
Un serveur **MCP** pour interroger un **automate industriel** en langage naturel : lecture, historique, diagnostic d'arrêt et écritures sous garde-fous.
Simulateur de ligne de production inclus. Il peut être protégé par [mcp-rempart](https://github.com/DHoudetot-Cyril/mcp-rempart).

`MCP` `OPC UA` `Python` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🧭 [JobMatch Agent](https://github.com/DHoudetot-Cyril/jobmatch-agent)
Agents **LangGraph** qui comparent un CV à une offre, expliquent les écarts et rédigent une lettre, avec validation humaine.
Traces **Langfuse**, monitoring **Prometheus/Grafana**, évaluation **DeepEval**, CI.

`LangGraph` `llama.cpp` `FastAPI` `Docker`

</td>
<td width="50%" valign="top">

#### 🎓 [RAG École](https://github.com/DHoudetot-Cyril/rag-ecole)
Assistant documentaire **sourcé** pour une école, avec **deux niveaux d'accès étanches** (élèves / direction).
161 tests, CI, évaluation de la recherche (Hit@k, MRR).

`RAG` `Qdrant` `FastAPI` `vLLM`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🐍 [Snake × jevos](https://github.com/DHoudetot-Cyril/snake-jevos)
Un Snake piloté par un **petit modèle de décision sur CPU** (~48 ms par coup), avec chaque décision affichée en direct.
Score moyen multiplié par 3,5 en reformulant les questions.

`Python` `JavaScript` `LLM local`

</td>
<td width="50%" valign="top">

#### 🛡️ [Ansible2I](https://github.com/DHoudetot-Cyril/Ansible2I)
Déploiement **automatisé** d'une architecture web 3-tiers sur AWS : bastion Nginx, serveur Apache/PHP, base MariaDB.
Rôles Ansible et scripts de test.

`Ansible` `AWS` `Nginx` `Linux`

</td>
</tr>
</table>

### 🔐 IA × cybersécurité

<table>
<tr>
<td width="33%" valign="top">

#### 🧱 [mcp-rempart](https://github.com/DHoudetot-Cyril/mcp-rempart)
Un **pare-feu entre une IA et ses outils MCP** : il bloque les actions dangereuses ou demande l'accord d'un humain, et tient un journal où toute modification se voit.

`MCP` `Python` `prompt injection`

</td>
<td width="33%" valign="top">

#### 🎯 [rag-redteam](https://github.com/DHoudetot-Cyril/rag-redteam)
**25 attaques** contre mon propre RAG École. Une vraie fuite de données trouvée, corrigée, puis mesurée : de **66 % à 0 %** de réussite.

`red team` `RAG` `évaluation`

</td>
<td width="33%" valign="top">

#### 🍯 [honeypot-ia](https://github.com/DHoudetot-Cyril/honeypot-ia)
Un **faux serveur SSH** qui piège les attaquants. Un LLM local résume chaque attaque et la classe selon **MITRE ATT&CK**.

`Kubernetes` `Terraform` `llama.cpp`

</td>
</tr>
</table>

### 🧪 Autres projets

| | Projet | En une phrase |
|---|---|---|
| 📚 | [RAG-2i](https://github.com/DHoudetot-Cyril/rag-2i) | Mon projet de fin d'études en binôme : RAG local avec Docling, Qdrant et un front React. |
| 🕸️ | [Agent-Ai](https://github.com/DHoudetot-Cyril/Agent-Ai) | Un orchestrateur qui envoie chaque question au bon agent : web, RAG, recherche… ou blague. |
| 🍿 | [PopcornAI](https://github.com/DHoudetot-Cyril/PopcornAI) | Recommandation de films par factorisation de matrices sur 32 millions de notes MovieLens. |
| 📡 | [IoT-Anomaly-Detector](https://github.com/DHoudetot-Cyril/IoT-Anomaly-Detector) | Détection d'anomalies sur des capteurs : Isolation Forest, PCA et z-score. |
| 🐦 | [PyBirds](https://github.com/DHoudetot-Cyril/PyBirds) | Reconnaissance de 200 espèces d'oiseaux avec YOLOv8, entraîné sur GPU AMD. |
| 🏎️ | [PyRacer](https://github.com/DHoudetot-Cyril/PyRacer) | Des voitures qui apprennent à conduire seules (Deep Q-Learning, Pygame). |
| 🏥 | [IgSante](https://github.com/DHoudetot-Cyril/IgSante) | Planification des rendez-vous d'un centre médical (Java, JPA, Swing). |
| 🏡 | [Website_Boisdinghem](https://github.com/DHoudetot-Cyril/Website_Boisdinghem) | Le site de la commune de Boisdinghem, mis en ligne chez OVH. |

---

<p align="center">
  <img src="https://img.shields.io/github/followers/DHoudetot-Cyril?label=Followers&style=social" alt="Followers">
  &nbsp;
  <img src="https://komarev.com/ghpvc/?username=DHoudetot-Cyril&label=Visites+du+profil&color=2F81F7&style=flat-square" alt="Visites du profil">
</p>

<p align="center"><em>Un projet vous parle ou vous recrutez ? Ouvrez une issue sur le dépôt concerné ou écrivez-moi : je réponds vite. 🚀</em></p>
