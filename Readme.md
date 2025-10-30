<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Leaflet Polygon Feedback Map</title>

  <!-- Leaflet CSS -->
  <link
    rel="stylesheet"
    href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
  />

  <style>
    html, body {
      height: 100%;
      margin: 0;
      padding: 0;
    }

    #map {
      height: 100vh;
      width: 100%;
    }

    /* Simple popup form style */
    .feedback-form {
      font-family: Arial, sans-serif;
      width: 220px;
    }

    .feedback-form input,
    .feedback-form textarea,
    .feedback-form button {
      width: 100%;
      margin-bottom: 6px;
      padding: 5px;
      font-size: 13px;
      box-sizing: border-box;
    }

    .feedback-form button {
      background-color: #2d89ef;
      color: white;
      border: none;
      cursor: pointer;
      border-radius: 3px;
    }

    .feedback-form button:hover {
      background-color: #1b5fbf;
    }
  </style>
</head>
<body>

  <div id="map"></div>

  <!-- Leaflet JS -->
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

  <script>
    // Initialize the map
    const map = L.map('map').setView([20.5937, 78.9629], 5);

    // Add OpenStreetMap layer
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 18,
      attribution: '&copy; OpenStreetMap contributors'
    }).addTo(map);

    // Define some sample polygon regions
    const regions = [
      {
        name: "Maharashtra",
        coords: [
          [19.5, 72.7],
          [20.2, 75.0],
          [18.6, 77.8],
          [17.5, 74.5]
        ],
        color: "#0074D9"
      },
      {
        name: "Tamil Nadu",
        coords: [
          [13.0, 79.0],
          [10.8, 79.5],
          [9.5, 78.1],
          [10.5, 76.5]
        ],
        color: "#FF851B"
      },
      {
        name: "Gujarat",
        coords: [
          [23.0, 68.0],
          [24.0, 71.0],
          [21.5, 73.5],
          [20.5, 70.5]
        ],
        color: "#2ECC40"
      }
    ];

    // Function to create feedback form popup content
    function createFeedbackForm(regionName) {
      return `
        <div class="feedback-form">
          <h4>${regionName} Feedback</h4>
          <label>Name:</label>
          <input type="text" id="name-${regionName}" placeholder="Your name" />
          <label>Feedback:</label>
          <textarea id="feedback-${regionName}" rows="3" placeholder="Enter feedback..."></textarea>
          <button onclick="submitFeedback('${regionName}')">Submit</button>
        </div>
      `;
    }

    // Function called when Submit button is clicked
    window.submitFeedback = function(regionName) {
      const name = document.getElementById(`name-${regionName}`).value;
      const feedback = document.getElementById(`feedback-${regionName}`).value;

      if (!name || !feedback) {
        alert("Please fill in all fields before submitting!");
        return;
      }

      alert(`✅ Feedback received for ${regionName}\n\nFrom: ${name}\nMessage: ${feedback}`);
      map.closePopup(); // close popup after submission
    };

    // Add polygons with popup feedback form
    regions.forEach(region => {
      const polygon = L.polygon(region.coords, {
        color: region.color,
        fillOpacity: 0.5,
        weight: 2
      }).addTo(map);

      polygon.bindPopup(createFeedbackForm(region.name));

      // Add hover effects
      polygon.on("mouseover", function (e) {
        this.setStyle({ fillOpacity: 0.7 });
      });
      polygon.on("mouseout", function (e) {
        this.setStyle({ fillOpacity: 0.5 });
      });
    });

    // Optional: click outside to close popups
    map.on('click', () => map.closePopup());
  </script>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Working Leaflet OSM Map</title>

  <!-- ✅ Leaflet CSS -->
  <link
    rel="stylesheet"
    href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
  />

  <style>
    /* Make sure map is visible */
    html, body {
      height: 100%;
      margin: 0;
      padding: 0;
    }

    #map {
      height: 100vh; /* full viewport height */
      width: 100%;
    }
  </style>
</head>
<body>

  <div id="map"></div>

  <!-- ✅ Leaflet JS -->
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

  <script>
    // Initialize map
    const map = L.map('map').setView([20.5937, 78.9629], 5);

    // ✅ Working OSM tile layer
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 19,
      attribution: '&copy; <a href=\"https://www.openstreetmap.org/\">OpenStreetMap</a> contributors'
    }).addTo(map);

    // ✅ Add markers with popups
    const markers = [
      { name: "Gateway of India", coords: [18.922, 72.8347], info: "Historic monument in Mumbai." },
      { name: "Red Fort", coords: [28.6562, 77.2410], info: "Historic fort in Delhi." },
      { name: "Charminar", coords: [17.3616, 78.4747], info: "Famous landmark in Hyderabad." }
    ];

    markers.forEach(m => {
      L.marker(m.coords)
        .addTo(map)
        .bindPopup(`<b>${m.name}</b><br>${m.info}`);
    });

    // ✅ Click anywhere to get coordinates
    map.on('click', e => {
      L.popup()
        .setLatLng(e.latlng)
        .setContent(`Latitude: ${e.latlng.lat.toFixed(4)}<br>Longitude: ${e.latlng.lng.toFixed(4)}`)
        .openOn(map);
    });

    console.log("✅ Map loaded successfully!");
  </script>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Leaflet Map with Buttons & Dropdown Layers</title>

  <!-- Leaflet CSS -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />

  <style>
    html, body {
      height: 100%;
      margin: 0;
      padding: 0;
    }

    #map {
      height: 100vh;
      width: 100%;
    }

    /* Custom UI container */
    .map-controls {
      position: absolute;
      top: 10px;
      left: 10px;
      z-index: 1000;
      background: rgba(255, 255, 255, 0.9);
      padding: 10px;
      border-radius: 8px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.3);
      font-family: Arial, sans-serif;
    }

    .map-controls button,
    .map-controls select {
      display: block;
      margin: 5px 0;
      width: 160px;
      padding: 6px;
      font-size: 14px;
      border-radius: 4px;
      border: 1px solid #888;
      cursor: pointer;
    }

    .map-controls button:hover {
      background-color: #eee;
    }
  </style>
</head>
<body>

  <div id="map"></div>

  <!-- Custom Controls -->
  <div class="map-controls">
    <h4 style="margin:0 0 8px;">Base Map Controls</h4>
    <button id="osmBtn">OpenStreetMap</button>
    <button id="satBtn">Satellite</button>
    <button id="topoBtn">Topographic</button>
    <hr>
    <label for="layerSelect"><b>Select Base Map:</b></label>
    <select id="layerSelect">
      <option value="osm">OpenStreetMap</option>
      <option value="satellite">Satellite (ESRI)</option>
      <option value="topo">Topographic</option>
    </select>
  </div>

  <!-- Leaflet JS -->
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

  <script>
    // Initialize map
    const map = L.map('map', { center: [20.5937, 78.9629], zoom: 5 });

    // Base layers
    const osm = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 19,
      attribution: '&copy; OpenStreetMap contributors'
    }).addTo(map); // default

    const satellite = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', {
      maxZoom: 19,
      attribution: 'Tiles © Esri'
    });

    const topo = L.tileLayer('https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png', {
      maxZoom: 17,
      attribution: '&copy; OpenTopoMap contributors'
    });

    // Function to switch base layers
    function setBaseLayer(layer) {
      map.eachLayer(l => map.removeLayer(l)); // remove all
      layer.addTo(map);
      markers.addTo(map); // re-add markers
    }

    // Buttons
    document.getElementById("osmBtn").onclick = () => setBaseLayer(osm);
    document.getElementById("satBtn").onclick = () => setBaseLayer(satellite);
    document.getElementById("topoBtn").onclick = () => setBaseLayer(topo);

    // Dropdown
    document.getElementById("layerSelect").onchange = function() {
      const value = this.value;
      if (value === "osm") setBaseLayer(osm);
      else if (value === "satellite") setBaseLayer(satellite);
      else if (value === "topo") setBaseLayer(topo);
    };

    // Sample markers with popups
    const markers = L.layerGroup([
      L.marker([18.922, 72.8347]).bindPopup("<b>Gateway of India</b><br>Mumbai"),
      L.marker([28.6562, 77.2410]).bindPopup("<b>Red Fort</b><br>Delhi"),
      L.marker([17.3616, 78.4747]).bindPopup("<b>Charminar</b><br>Hyderabad")
    ]).addTo(map);

    // Add click event to show lat/lng
    map.on('click', e => {
      L.popup()
        .setLatLng(e.latlng)
        .setContent(`Lat: ${e.latlng.lat.toFixed(4)}, Lng: ${e.latlng.lng.toFixed(4)}`)
        .openOn(map);
    });
  </script>
</body>
</html>
