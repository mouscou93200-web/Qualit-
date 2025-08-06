YAHYAOUi>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Tableau Ligne 45 - RATP</title>
  <style>
    table {
      border-collapse: collapse;
      width: 100%;
    }
    th, td {
      border: 1px solid black;
      padding: 4px;
      text-align: center;
    }
    input {
      width: 98%;
    }
  </style>
</head>
<body>

<h2>Suivi des arrêts - Ligne 45 RATP</h2>

<table>
  <thead>
    <tr>
      <th>Nom de l'arrêt</th>
      <th>Anomalies / Dégradations<br><small>BIV</small></th>
      <th>Observations TM<br><small>Affichage</small></th>
      <th>Suggestions<br><small>Dégradation</small></th>
    </tr>
  </thead>
  <tbody>
    <!-- Liste complète des arrêts -->
    <tr><td>Concorde-Royale</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Madeleine-Malesherbes</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Capucines-Caumartin</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Opéra - Scribe</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Chaussée d’Antin</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Le Peletier</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Saint-Georges</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Provence</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Maubeuge</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Maubeuge - Rochechouart</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Condorcet</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Square Montholon</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Place Franz Liszt</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Gare du Nord - Dunkerque</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Gare du Nord</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>La Fayette - Magenta</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Caill - Demarquay</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Philippe de Girard</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Chapelle</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Château Landon</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Place du Maroc</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Riquet</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Riquet - Cambrai</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Curial - Archereau</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>skanderbeg</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Curial - Crimée</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Crimée - Rosa Parks</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Crimée - Rue d'Aubervilliers</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Porte d'Aubervilliers</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Parc de millénaire</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Jardin des Berges</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Rue de la Haie Coq</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Quai Lucien Lefranc</td><td><input></td><td><input></td><td><input></td></tr>
    <tr><td>Aubervilliers - France Asie</td><td><input></td><td><input></td><td><input></td></tr>
  </tbody>
</table>

</body>
</html>
DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Animation Bus 45</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f9f9f9;
      padding: 40px;
    }

    h2 {
      text-align: center;
      color: #d32f2f;
    }

    .ligne45 {
      position: relative;
      width: 90%;
      max-width: 1000px;
      margin: 40px auto;
      height: 120px;
      background-color: #e0e0e0;
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }

    .trajet {
      position: absolute;
      top: 50%;
      left: 0;
      width: 100%;
      height: 6px;
      background-color: #d32f2f;
      transform: translateY(-50%);
    }

    .bus {
      position: absolute;
      top: 15px;
      font-size: 2em;
      animation: rouler 12s linear infinite alternate;
    }

    .arrets {
      display: flex;
      justify-content: space-between;
      position: absolute;
      bottom: 10px;
      width: 100%;
      padding: 0 10px;
      font-size: 0.75em;
    }

    .arrets span {
      transform: translateX(-50%);
      text-align: center;
      width: 80px;
      display: inline-block;
    }

    @keyframes rouler {
      from { left: 0%; }
      to   { left: 92%; }
    }
  </style>
</head>
<body>

DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Bus 45 - Concorde ➝ Aubervilliers France-Asie</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f3f4f6;
      margin: 0;
      padding: 0;
    }
    header {
      background-color: #003366;
      color: white;
      padding: 20px;
      text-align: center;
    }
    h1 {
      margin: 0;
      font-size: 24px;
    }
    .container {
      max-width: 900px;
      margin: 30px auto;
      background: white;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    ul {
      list-style-type: none;
      padding: 0;
    }
    li {
      padding: 10px;
      border-bottom: 1px solid #eee;
    }
    a {
      text-decoration: none;
      color: #0066cc;
      font-weight: bold;
    }
    a:hover {
      color: #003366;
    }
    footer {
      text-align: center;
      padding: 20px;
      background-color: #e5e7eb;
      margin-top: 40px;
    }
  </style>
</head>
<body>

<header>
  <h1>🚌 Ligne de bus 45 - Concorde ➝ Aubervilliers France-Asie</h1>
</header>

<div class="container">
  <h2>Liste des arrêts</h2>
  <ul>
    <li><a href="https://www.google.com/maps/search/Concorde+Royale+Paris" target="_blank">Concorde - Royale</a></li>
    <li><a href="https://www.google.com/maps/search/Madeleine+Malesherbes+Paris" target="_blank">Madeleine - Malesherbes</a></li>
    <li><a href="https://www.google.com/maps/search/Madeleine+Paris" target="_blank">Madeleine</a></li>
    <li><a href="https://www.google.com/maps/search/Capucines+Chaussée+d'Antin+Paris" target="_blank">Capucines - Chaussée d'Antin</a></li>
    <li><a href="https://www.google.com/maps/search/Opéra+Scribe+Paris" target="_blank">Opéra - Scribe</a></li>
    <li><a href="https://www.google.com/maps/search/Chaussée+d'Antin+La+Fayette+Paris" target="_blank">Chaussée d'Antin - La Fayette</a></li>
    <li><a href="https://www.google.com/maps/search/Saint-Georges+Paris" target="_blank">Saint-Georges</a></li>
    <li><a href="https://www.google.com/maps/search/Le+Peletier+Paris" target="_blank">Le Peletier</a></li>
    <li><a href="https://www.google.com/maps/search/Provence+Haussmann+Paris" target="_blank">Provence - Haussmann</a></li>
    <li><a href="https://www.google.com/maps/search/Maubeuge+Rochechouart+Paris" target="_blank">Maubeuge - Rochechouart</a></li>
    <li><a href="https://www.google.com/maps/search/Condorcet+Paris" target="_blank">Condorcet</a></li>
    <li><a href="https://www.google.com/maps/search/Square+Montholon+Paris" target="_blank">Square Montholon</a></li>
    <li><a href="https://www.google.com/maps/search/Place+Franz+Liszt+Paris" target="_blank">Place Franz Liszt</a></li>
    <li><a href="https://www.google.com/maps/search/Gare+du+Nord+Dunkerque+Paris" target="_blank">Gare du Nord - Dunkerque</a></li>
    <li><a href="https://www.google.com/maps/search/Gare+du+Nord+Paris" target="_blank">Gare du Nord</a></li>
    <li><a href="https://www.google.com/maps/search/La+Fayette+Magenta+Paris" target="_blank">La Fayette - Magenta</a></li>
    <li><a href="https://www.google.com/maps/search/Place+de+la+République+Paris" target="_blank">Place de la République</a></li>
    <li><a href="https://www.google.com/maps/search/Philippe+de+Girard+Paris" target="_blank">Philippe de Girard</a></li>
    <li><a href="https://www.google.com/maps/search/Château+Landon+Paris" target="_blank">Château Landon</a></li>
    <li><a href="https://www.google.com/maps/search/Place+du+Maroc+Paris" target="_blank">Place du Maroc</a></li>
    <li><a href="https://www.google.com/maps/search/Riquet+Paris" target="_blank">Riquet</a></li>
    <li><a href="https://www.google.com/maps/search/Rosa+Parks+Paris" target="_blank">Rosa Parks</a></li>
    <li><a href="https://www.google.com/maps/search/Crimée+Rosa+Parks+Paris" target="_blank">Crimée - Rosa Parks</a></li>
    <li><a href="https://www.google.com/maps/search/Crimée+Curial+Paris" target="_blank">Crimée - Curial</a></li>
    <li><a href="https://www.google.com/maps/search/Curial+Archereau+Paris" target="_blank">Curial - Archereau</a></li>
    <li><a href="https://www.google.com/maps/search/Archereau+Paris" target="_blank">Archereau</a></li>
    <li><a href="https://www.google.com/maps/search/Riquet+Archereau+Paris" target="_blank">Riquet - Archereau</a></li>
    <li><a href="https://www.google.com/maps/search/Parc+d’Aubervilliers" target="_blank">Parc d’Aubervilliers</a></li>
    <li><a href="https://www.google.com/maps/search/Porte+d'Aubervilliers" target="_blank">Porte d'Aubervilliers</a></li>
    <li><a href="https://www.google.com/maps/search/Boissière+Aubervilliers" target="_blank">Boissière - Aubervilliers</a></li>
    <li><a href="https://www.google.com/maps/search/Parc+Stalingrad+Aubervilliers" target="_blank">Parc Stalingrad</a></li>
    <li><a href="https://www.google.com/maps/search/Jardin+Milénaire+Aubervilliers" target="_blank">Jardin Milénaire</a></li>
    <li><a href="https://www.google.com/maps/search/Rue+des+Bergers+Aubervilliers" target="_blank">Rue des Bergers</a></li>
    <li><a href="https://www.google.com/maps/search/Quai+Lucien+Lefranc+Aubervilliers" target="_blank">Quai Lucien Lefranc</a></li>
    <li><a href="https://www.google.com/maps/search/Rue+de+la+Haie+Coq+Aubervilliers" target="_blank">Rue de la Haie Coq</a></li>
    <li><a href="https://www.google.com/maps/search/Aubervilliers+France-Asie" target="_blank">Aubervilliers - France-Asie</a></li>
  </ul>
</div>

<footer>
  © 2025 - Ligne 45 - RATP | Site informatif réalisé par Yahyaoui Mohamed
</footer>

</body>
</html>


<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Inscription Machiniste</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #eef2f5;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 30px;
    }

    .form-container {
      background-color: white;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 0 8px rgba(0,0,0,0.1);
      width: 100%;
      max-width: 400px;
      margin-bottom: 30px;
    }

    h2 {
      text-align: center;
      color: #003366;
    }

    label {
      display: block;
      margin-top: 15px;
      font-weight: bold;
    }

    input {
      width: 100%;
      padding: 10px;
      margin-top: 5px;
      border-radius: 6px;
      border: 1px solid #ccc;
    }

    button {
      margin-top: 20px;
      width: 100%;
      padding: 12px;
      background-color: #003366;
      color: white;
      font-size: 16px;
      border: none;
      border-radius: 6px;
      cursor: pointer;
    }

    button:hover {
      background-color: #0055a5;
    }

    .badge {
      display: none;
      background: #ffffff;
      border: 2px solid #003366;
      border-radius: 12px;
      padding: 20px;
      width: 100%;
      max-width: 400px;
      text-align: center;
      box-shadow: 0 0 15px rgba(0,0,0,0.1);
    }

    .badge h3 {
      margin: 10px 0;
      color: #003366;
    }

    .badge span {
      display: block;
      font-size: 18px;
      margin-top: 5px;
    }
  </style>
</head>
<body>

<div class="form-container">
  <h2>Inscription Machiniste</h2>
  <form id="formulaire">
    <label for="prenom">Prénom</label>
    <input type="text" id="prenom" required>

    <label for="nom">Nom</label>
    <input type="text" id="nom" required>

    <label for="matricule">Matricule</label>
    <input type="number" id="matricule" required>

    <button type="submit">Valider</button>
  </form>
</div>

<div class="badge" id="badge">
  <h3>Bienvenue à bord 🚌</h3>
  <span id="badgeNom"></span>
  <span id="badgeMatricule"></span>
</div>

<script>
  const form = document.getElementById('formulaire');
  const badge = document.getElementById('badge');
  const badgeNom = document.getElementById('badgeNom');
  const badgeMatricule = document.getElementById('badgeMatricule');

  form.addEventListener('submit', function(event) {
    event.preventDefault();
    
    const prenom = document.getElementById('prenom').value;
    const nom = document.getElementById('nom').value;
    const matricule = document.getElementById('matricule').value;

    badgeNom.textContent = `👤 ${prenom} ${nom}`;
    badgeMatricule.textContent = `🆔 Matricule : ${matricule}`;
    
    badge.style.display = 'block';
  });
</script>

</body>
</html>

