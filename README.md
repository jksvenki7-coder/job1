# job1<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Job Consultancy & Service</title>
  <link rel="stylesheet" href="job-service.css" />
</head>
<body>
  <header>
    <h1>Job Consultancy & Service</h1>
  </header>

  <div class="display-area" id="displayArea">Add display</div>

  <main>
    <section id="jobSection">
      <h2>Job</h2>
      <button onclick="toggleSection('jobDetails')">Open</button>
      <div id="jobDetails" class="hidden">
        <button onclick="selectJobType('My App Job')">My App Job</button>
        <button onclick="selectJobType('Local')">Local</button>
        <button onclick="selectJobType('Non-Local')">Non-Local</button>
        <button onclick="selectJobType('All')">All</button>
      </div>
    </section>

    <section id="serviceSection">
      <h2>Service</h2>
      <button onclick="toggleSection('serviceDetails')">Open</button>
      <div id="serviceDetails" class="hidden">
        <label>Location:</label>
        <input type="text" id="serviceLocation" placeholder="Enter location" />
        <div class="serviceOptions">
          <button onclick="toggleSection('pgRoomDetails')">PG Room</button>
          <div id="pgRoomDetails" class="hidden">
            <p>PG Room Display Information...</p>
          </div>

          <button onclick="toggleSection('rentedRoomDetails')">Rented Room</button>
          <div id="rentedRoomDetails" class="hidden">
            <p>Rented Room Display Information...</p>
          </div>

          <button onclick="toggleSection('readingInternetDetails')">Reading / Internet</button>
          <div id="readingInternetDetails" class="hidden">
            <p>Reading / Internet Display Information...</p>
          </div>
        </div>
      </div>
    </section>
  </main>

  <script src="job-service.js"></script>
</body>body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
  background: white;
  color: #025377;
}

header {
  background: #87ceeb;
  color: white;
  padding: 15px 20px;
  text-align: center;
  font-weight: bold;
}

.display-area {
  margin: 20px;
  padding: 10px;
  background: #b3d9ff;
  border-radius: 5px;
  text-align: center;
  font-weight: bold;
  color: #004a75;
  border: 1px solid #87ceeb;
}

main {
  display: flex;
  gap: 30px;
  margin: 20px;
  flex-wrap: wrap;
  justify-content: center;
}

section {
  background: #e6f3ff;
  border-radius: 8px;
  padding: 15px;
  box-shadow: 0 0 8px rgba(3, 74, 116, 0.15);
  width: 320px;
  border: 1px solid #87ceeb;
}

h2 {
  margin-top: 0;
  color: #025377;
}

button {
  margin: 6px 5px;
  padding: 8px 14px;
  border: none;
  border-radius: 5px;
  background: #0288d1;
  color: white;
  cursor: pointer;
  transition: background 0.25s ease;
  font-weight: 600;
}

button:hover {
  background: #026b9a;
}

input[type="text"] {
  width: 80%;
  padding: 7px;
  margin: 10px 0 15px 0;
  border: 1px solid #87ceeb;
  border-radius: 4px;
  font-size: 1rem;
}

.hidden {
  display: none;
}

.serviceOptions p {
  background: #cce4ff;
  border-radius: 5px;
  padding: 10px;
  margin-top: 6px;
  border: 1px solid #87ceeb;
}
</html>function toggleSection(sectionId) {
  const section = document.getElementById(sectionId);
  if (section) {
    section.classList.toggle('hidden');
  }
}

function selectJobType(type) {
  const displayArea = document.getElementById('displayArea');
  displayArea.textContent = `Job Type selected: ${type}`;
}
