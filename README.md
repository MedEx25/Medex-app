# Medex-app
Urban exploration rescue team<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MedEx - Urban Explorer Safety</title>
  <script src="https://cdn.tailwindcss.com"></script>

  <link
    rel="stylesheet"
    href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
  />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

  <style>
    @import url('https://fonts.googleapis.com/css2?family=Creepster&family=Inter:wght@400;500;600;700&display=swap');

    body {
      font-family: 'Inter', sans-serif;
    }

    .graffiti-font {
      font-family: 'Creepster', cursive;
      text-shadow: 0 0 10px #ff1493, 0 0 20px #ff1493, 0 0 30px #ff1493;
    }

    .neon-blue {
      background: #00ffff;
      box-shadow: 0 0 10px #00ffff, 0 0 20px #00ffff, 0 0 30px #00ffff;
    }

    .neon-blue:hover {
      box-shadow: 0 0 15px #00ffff, 0 0 25px #00ffff, 0 0 35px #00ffff;
    }

    .skyline {
      background: linear-gradient(to right, #1a1a1a 0%, #333 25%, #1a1a1a 50%, #333 75%, #1a1a1a 100%);
      height: 60px;
      position: relative;
      overflow: hidden;
    }

    .skyline::before {
      content: '';
      position: absolute;
      bottom: 0;
      left: 0;
      right: 0;
      height: 40px;
      background: linear-gradient(to top, #444 0%, transparent 100%);
      clip-path: polygon(
        0% 100%, 5% 60%, 10% 80%, 15% 40%, 20% 70%, 25% 30%, 30% 90%, 35% 50%,
        40% 80%, 45% 20%, 50% 70%, 55% 40%, 60% 85%, 65% 35%, 70% 75%, 75% 25%,
        80% 65%, 85% 45%, 90% 80%, 95% 30%, 100% 100%
      );
    }

    .warning-blink {
      animation: blink 1s infinite;
    }

    @keyframes blink {
      0%, 50% { opacity: 1; }
      51%, 100% { opacity: 0.35; }
    }

    .map-container {
      width: 100%;
      height: 420px;
      border: 2px solid #666;
      border-radius: 8px;
      position: relative;
      overflow: hidden;
    }

    .map-controls {
      position: absolute;
      top: 10px;
      right: 10px;
      z-index: 1000;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .map-btn {
      background: rgba(255,255,255,0.92);
      border: 1px solid #ccc;
      border-radius: 4px;
      padding: 8px 10px;
      cursor: pointer;
      font-size: 12px;
      font-weight: bold;
      color: #222;
      min-width: 105px;
      text-align: center;
    }

    .map-btn:hover {
      background: white;
    }

    .location-info {
      position: absolute;
      bottom: 10px;
      left: 10px;
      background: rgba(0,0,0,0.8);
      color: white;
      padding: 8px;
      border-radius: 4px;
      font-size: 11px;
      z-index: 1000;
      max-width: 280px;
    }

    @keyframes pulse {
      0% { transform: scale(1); }
      50% { transform: scale(1.05); }
      100% { transform: scale(1); }
    }

    @keyframes emergency-pulse {
      0% { transform: scale(1); box-shadow: 0 0 0 0 rgba(255, 20, 147, 0.7); }
      70% { transform: scale(1.1); box-shadow: 0 0 0 12px rgba(255, 20, 147, 0); }
      100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(255, 20, 147, 0); }
    }

    .custom-vehicle-marker {
      background: transparent !important;
      border: none !important;
    }

    .leaflet-container {
      cursor: crosshair !important;
    }

    .small-note {
      font-size: 12px;
      color: #9ca3af;
    }
  </style>

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            'neon-blue': '#00ffff',
            'hot-pink': '#ff1493'
          }
        }
      }
    };
  </script>
</head>
<body class="bg-black text-white min-h-screen">
  <div class="skyline w-full"></div>

  <div class="container mx-auto px-4 py-8">
    <div id="landingPage" class="text-center">
      <h1 class="text-6xl graffiti-font text-hot-pink mb-8">MedEx</h1>
      <p class="text-xl mb-8 text-gray-300">Urban Explorer Safety Network</p>
      <p class="text-lg mb-12 text-gray-400 max-w-2xl mx-auto">
        Keeping explorers safer in the underground tunnels and caves of St. Paul/Minneapolis.
        No one gets left behind.
      </p>

      <div class="space-y-4 mb-8">
        <button onclick="showExplorerLogin()" class="neon-blue text-black px-8 py-3 rounded-lg font-bold text-xl w-64 block mx-auto hover:scale-105 transition-transform">
          <span class="graffiti-font">LOG IN</span>
        </button>
        <button onclick="showMedexLogin()" class="neon-blue text-black px-8 py-3 rounded-lg font-bold text-xl w-64 block mx-auto hover:scale-105 transition-transform">
          <span class="graffiti-font">MEDEX LOG IN</span>
        </button>
      </div>

      <div class="space-y-2">
        <a href="#" onclick="showSignupExplorer()" class="text-hot-pink underline hover:text-neon-blue transition-colors mr-8">
          Sign Up Explorer
        </a>
        <a href="#" onclick="showSignupMedex()" class="text-hot-pink underline hover:text-neon-blue transition-colors">
          Sign Up MedEx
        </a>
      </div>

      <div class="mt-8 text-xs text-gray-600">
        <p>Firebase realtime build</p>
      </div>
    </div>

    <div id="loginPage" class="hidden">
      <button onclick="showLanding()" class="text-hot-pink hover:text-neon-blue mb-4">&larr; Back</button>
      <div class="max-w-md mx-auto bg-gray-900 p-8 rounded-lg border border-gray-700">
        <h2 id="loginTitle" class="text-3xl graffiti-font text-hot-pink mb-6 text-center">LOGIN</h2>
        <form onsubmit="handleLogin(event)">
          <div class="mb-4">
            <label class="block text-gray-300 mb-2">Username</label>
            <input type="text" id="loginUsername" class="w-full p-3 bg-gray-800 border border-gray-600 rounded text-base" required />
          </div>
          <div class="mb-6">
            <label class="block text-gray-300 mb-2">Password</label>
            <div class="relative">
              <input type="password" id="loginPassword" class="w-full p-3 bg-gray-800 border border-gray-600 rounded text-base pr-12" required />
              <button type="button" onclick="togglePasswordVisibility('loginPassword', 'loginEyeIcon')" class="absolute right-3 top-1/2 transform -translate-y-1/2 text-gray-400 hover:text-white">
                <span id="loginEyeIcon">👁️</span>
              </button>
            </div>
          </div>
          <button type="submit" class="neon-blue text-black px-6 py-3 rounded font-bold w-full hover:scale-105 transition-transform">
            <span class="graffiti-font">ENTER</span>
          </button>
        </form>
      </div>
    </div>

    <div id="signupExplorerPage" class="hidden">
      <button onclick="showLanding()" class="text-hot-pink hover:text-neon-blue mb-4">&larr; Back</button>
      <div class="max-w-md mx-auto bg-gray-900 p-8 rounded-lg border border-gray-700">
        <h2 class="text-3xl graffiti-font text-hot-pink mb-6 text-center">EXPLORER SIGNUP</h2>
        <form onsubmit="handleExplorerSignup(event)">
          <div class="mb-4">
            <label class="block text-gray-300 mb-2">Explorer Name</label>
            <input type="text" id="explorerName" class="w-full p-3 bg-gray-800 border border-gray-600 rounded text-base" required />
          </div>
          <div class="mb-4">
            <label class="block text-gray-300 mb-2">Password (minimum 6 characters)</label>
            <div class="relative">
              <input type="password" id="explorerPassword" class="w-full p-3 bg-gray-800 border border-gray-600 rounded text-base pr-12" minlength="6" required />
              <button type="button" onclick="togglePasswordVisibility('explorerPassword', 'eyeIcon1')" class="absolute right-3 top-1/2 transform -translate-y-1/2 text-gray-400 hover:text-white">
                <span id="eyeIcon1">👁️</span>
              </button>
            </div>
          </div>
          <div class="mb-4">
            <label class="block text-gray-300 mb-2">Confirm Password</label>
            <div class="relative">
              <input type="password" id="explorerPasswordConfirm" class="w-full p-3 bg-gray-800 border border-gray-600 rounded text-base pr-12" minlength="6" required />
              <button type="button" onclick="togglePasswordVisibility('explorerPasswordConfirm', 'eyeIcon2')" class="absolute right-3 top-1/2 transform -translate-y-1/2 text-gray-400 hover:text-white">
                <span id="eyeIcon2">👁️</span>
              </button>
            </div>
          </div>
          <div class="mb-4">
            <label class="block text-gray-300 mb-2">Vehicle Year</label>
            <input type="number" id="vehicleYear" class="w-full p-3 bg-gray-800 border border-gray-600 rounded text-base" min="1900" max="2035" required />
          </div>
          <div class="mb-4">
            <label class="block text-gray-300 mb-2">Vehicle Color</label>
            <select id="vehicleColor" class="w-full p-3 bg-gray-800 border border-gray-600 rounded text-base" required>
              <option value="">Select Color</option>
              <option value="red">Red</option>
              <option value="blue">Blue</option>
              <option value="black">Black</option>
              <option value="white">White</option>
              <option value="silver">Silver</option>
              <option value="gray">Gray</option>
              <option value="green">Green</option>
              <option value="yellow">Yellow</option>
            </select>
          </div>
          <div class="mb-4">
            <label class="block text-gray-300 mb-2">Vehicle Make</label>
            <input type="text" id="vehicleMake" class="w-full p-3 bg-gray-800 border border-gray-600 rounded text-base" required />
          </div>
          <div class="mb-6">
            <label class="block text-gray-300 mb-2">Vehicle Model</label>
            <input type="text" id="vehicleModel" class="w-full p-3 bg-gray-800 border border-gray-600 rounded text-base" required />
          </div>
          <button type="submit" class="neon-blue text-black px-6 py-3 rounded font-bold w-full hover:scale-105 transition-transform">
            <span class="graffiti-font">SIGN UP</span>
          </button>
        </form>
      </div>
    </div>

    <div id="signupMedexPage" class="hidden">
      <button onclick="showLanding()" class="text-hot-pink hover:text-neon-blue mb-4">&larr; Back</button>
      <div class="max-w-md mx-auto bg-gray-900 p-8 rounded-lg border border-gray-700">
        <h2 class="text-3xl graffiti-font text-hot-pink mb-6 text-center">MEDEX SIGNUP</h2>
        <form onsubmit="handleMedexSignup(event)">
          <div class="mb-4">
            <label class="block text-gray-300 mb-2">MedEx Name</label>
            <input type="text" id="medexName" class="w-full p-3 bg-gray-800 border border-gray-600 rounded text-base" required />
          </div>
          <div class="mb-6">
            <label class="block text-gray-300 mb-2">Admin Password</label>
            <input type="password" id="medexPassword" class="w-full p-3 bg-gray-800 border border-gray-600 rounded text-base" required />
          </div>
          <button type="submit" class="neon-blue text-black px-6 py-3 rounded font-bold w-full hover:scale-105 transition-transform">
            <span class="graffiti-font">SIGN UP</span>
          </button>
        </form>
        <p class="small-note mt-4">Default demo admin code in this sample: <strong>admin0000</strong></p>
      </div>
    </div>

    <div id="explorerDashboard" class="hidden">
      <div class="flex justify-between items-center mb-6">
        <h2 class="text-3xl graffiti-font text-hot-pink">EXPLORER DASHBOARD</h2>
        <button onclick="logout()" class="text-hot-pink hover:text-neon-blue">Logout</button>
      </div>

      <div class="grid md:grid-cols-2 gap-8">
        <div class="bg-gray-900 p-6 rounded-lg border border-gray-700">
          <h3 class="text-xl graffiti-font text-neon-blue mb-4">VEHICLE STATUS</h3>
          <div id="vehicleInfo" class="text-gray-300"></div>
        </div>

        <div class="bg-gray-900 p-6 rounded-lg border border-gray-700">
          <h3 class="text-xl graffiti-font text-neon-blue mb-4">EXPLORATION SETUP</h3>

          <div class="mb-4 p-4 bg-gray-800 rounded border border-gray-600">
            <h4 class="text-lg graffiti-font text-hot-pink mb-3">🕘 SET CHECK-OUT TIME</h4>
            <label class="block text-gray-300 mb-2">When will you return from underground?</label>
            <input type="datetime-local" id="returnTime" class="w-full p-3 bg-gray-700 border border-gray-500 rounded text-base mb-3" />
            <button onclick="setReturnTime()" class="neon-blue text-black px-4 py-2 rounded font-bold w-full hover:scale-105 transition-transform">
              <span class="graffiti-font">SET RETURN TIME</span>
            </button>
            <p class="text-xs text-gray-500 mt-2">If you don't check out by this time, MedEx sees you as overdue.</p>
          </div>

          <div class="mb-4 p-4 bg-gray-800 rounded border border-gray-600">
            <h4 class="text-lg graffiti-font text-hot-pink mb-3">📍 LIVE LOCATION</h4>
            <button onclick="captureCurrentParkingLocation()" class="neon-blue text-black px-4 py-2 rounded font-bold w-full hover:scale-105 transition-transform mb-2">
              <span class="graffiti-font">USE MY CURRENT PARKING LOCATION</span>
            </button>
            <div id="locationStatus" class="text-xs text-gray-500">No live location captured yet.</div>
          </div>

          <div id="startSection" class="hidden mb-4 p-4 bg-green-900 rounded border border-green-600">
            <h4 class="text-lg graffiti-font text-green-400 mb-3">🏃‍♂️ START EXPLORATION</h4>
            <button onclick="startExploration()" class="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded font-bold w-full hover:scale-105 transition-transform">
              <span class="graffiti-font">🕳️ GO UNDERGROUND</span>
            </button>
          </div>

          <div id="activeSection" class="hidden">
            <div class="bg-gray-800 p-4 rounded mb-4">
              <p class="text-sm text-gray-300 mb-2">🏃‍♂️ <strong>Currently Underground</strong></p>
              <div id="timeRemaining" class="text-2xl font-bold mb-3"></div>
              <div id="trackingStatus" class="text-sm text-gray-400">Tracking inactive.</div>
            </div>
            <button onclick="checkOut()" class="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded font-bold w-full hover:scale-105 transition-transform">
              <span class="graffiti-font">✅ CHECK OUT - BACK ON SURFACE</span>
            </button>
          </div>
        </div>
      </div>

      <div class="mt-8">
        <h3 class="text-xl graffiti-font text-neon-blue mb-4">📍 EXPLORER MAP</h3>
        <div class="map-container">
          <div id="explorerMap" style="width:100%; height:100%;"></div>
          <div class="map-controls">
            <button class="map-btn" onclick="setMapLayer('explorerMap', 'street')">🗺️ Street</button>
            <button class="map-btn" onclick="setMapLayer('explorerMap', 'satellite')">🛰️ Satellite</button>
            <button class="map-btn" onclick="centerMap('explorerMap')">📍 Twin Cities</button>
          </div>
          <div class="location-info" id="explorerLocationInfo">Waiting for location...</div>
        </div>
      </div>
    </div>

    <div id="medexDashboard" class="hidden">
      <div class="flex justify-between items-center mb-6">
        <h2 class="text-3xl graffiti-font text-hot-pink">MEDEX COMMAND CENTER</h2>
        <button onclick="logout()" class="text-hot-pink hover:text-neon-blue">Logout</button>
      </div>

      <div class="grid md:grid-cols-3 gap-8">
        <div class="bg-gray-900 p-6 rounded-lg border border-gray-700">
          <h3 class="text-xl graffiti-font text-neon-blue mb-4">ACTIVE EXPLORERS</h3>
          <div id="activeExplorersList" class="space-y-2"></div>
        </div>

        <div class="bg-gray-900 p-6 rounded-lg border border-gray-700">
          <h3 class="text-xl graffiti-font text-hot-pink mb-4">ALERTS</h3>
          <div id="emergencyAlerts" class="space-y-2"></div>
        </div>

        <div class="bg-gray-900 p-6 rounded-lg border border-gray-700">
          <h3 class="text-xl graffiti-font text-neon-blue mb-4">SYSTEM STATUS</h3>
          <div id="systemStatus" class="text-gray-300">
            <p>Realtime systems online</p>
            <p>Total Explorers: <span id="totalExplorers">0</span></p>
            <p>Active Now: <span id="activeNow">0</span></p>
          </div>
        </div>
      </div>

      <div class="mt-8">
        <h3 class="text-xl graffiti-font text-neon-blue mb-4">🚨 COMMAND CENTER GPS MAP 🚨</h3>
        <div class="map-container">
          <div id="medexMap" style="width:100%; height:100%;"></div>
          <div class="map-controls">
            <button class="map-btn" onclick="centerOnExplorers('medexMap')">🎯 All Explorers</button>
            <button class="map-btn" onclick="setMapLayer('medexMap', 'street')">🗺️ Street</button>
            <button class="map-btn" onclick="setMapLayer('medexMap', 'satellite')">🛰️ Satellite</button>
          </div>
          <div class="location-info" id="medexLocationInfo">MedEx live explorer map</div>
        </div>
      </div>
    </div>
  </div>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.5/firebase-app.js";
    import {
      getDatabase,
      ref,
      set,
      get,
      child,
      update,
      remove,
      onValue
    } from "https://www.gstatic.com/firebasejs/10.12.5/firebase-database.js";

    // =========================
    // 1) PUT YOUR FIREBASE CONFIG HERE
    // =========================
    const firebaseConfig = {
      apiKey: "REPLACE_ME",
      authDomain: "REPLACE_ME",
      databaseURL: "REPLACE_ME",
      projectId: "REPLACE_ME",
      storageBucket: "REPLACE_ME",
      messagingSenderId: "REPLACE_ME",
      appId: "REPLACE_ME"
    };

    const app = initializeApp(firebaseConfig);
    const db = getDatabase(app);

    // =========================
    // App State
    // =========================
    let currentUser = null;
    let userType = null;
    let currentLoginMode = 'explorer';
    let tempReturnTime = null;
    let watchId = null;
    let maps = {};
    let markers = {};
    let explorersCache = {};
    let activeExplorationsCache = {};
    let medexUsersCache = {};
    let explorerCountdownTimer = null;

    const TWIN_CITIES_CENTER = [44.9537, -93.0900];

    const MAP_LAYERS = {
      street: 'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',
      satellite: 'https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}'
    };

    // =========================
    // Firebase Refs
    // =========================
    const explorersRef = ref(db, 'explorers');
    const medexUsersRef = ref(db, 'medexUsers');
    const activeExplorationsRef = ref(db, 'activeExplorations');

    // =========================
    // Live Firebase listeners
    // =========================
    onValue(explorersRef, (snapshot) => {
      explorersCache = snapshot.val() || {};
      if (userType === 'explorer' && currentUser) updateExplorerDashboard();
      if (userType === 'medex') updateMedexDashboard();
    });

    onValue(medexUsersRef, (snapshot) => {
      medexUsersCache = snapshot.val() || {};
    });

    onValue(activeExplorationsRef, (snapshot) => {
      activeExplorationsCache = snapshot.val() || {};
      if (userType === 'explorer' && currentUser) updateExplorerDashboard();
      if (userType === 'medex') updateMedexDashboard();
    });

    // =========================
    // Helpers
    // =========================
    function sanitizeKey(key) {
      return key.replace(/[.#$[\]/]/g, '_');
    }

    function togglePasswordVisibility(inputId, iconId) {
      const input = document.getElementById(inputId);
      const icon = document.getElementById(iconId);
      if (input.type === 'password') {
        input.type = 'text';
        icon.textContent = '🙈';
      } else {
        input.type = 'password';
        icon.textContent = '👁️';
      }
    }
    window.togglePasswordVisibility = togglePasswordVisibility;

    function showOnly(sectionId) {
      document.querySelectorAll('[id$="Page"], [id$="Dashboard"]').forEach(el => el.classList.add('hidden'));
      document.getElementById(sectionId).classList.remove('hidden');
    }

    function showLanding() {
      stopExplorerCountdown();
      showOnly('landingPage');
    }
    window.showLanding = showLanding;

    function showExplorerLogin() {
      currentLoginMode = 'explorer';
      document.getElementById('loginTitle').textContent = 'EXPLORER LOGIN';
      showOnly('loginPage');
    }
    window.showExplorerLogin = showExplorerLogin;

    function showMedexLogin() {
      currentLoginMode = 'medex';
      document.getElementById('loginTitle').textContent = 'MEDEX LOGIN';
      showOnly('loginPage');
    }
    window.showMedexLogin = showMedexLogin;

    function showSignupExplorer() {
      showOnly('signupExplorerPage');
    }
    window.showSignupExplorer = showSignupExplorer;

    function showSignupMedex() {
      showOnly('signupMedexPage');
    }
    window.showSignupMedex = showSignupMedex;

    function logout() {
      stopLocationTracking();
      stopExplorerCountdown();
      currentUser = null;
      userType = null;
      tempReturnTime = null;
      showLanding();
    }
    window.logout = logout;

    // =========================
    // Maps
    // =========================
    function createMap(mapId) {
      if (maps[mapId]) {
        maps[mapId].remove();
        delete maps[mapId];
      }

      const el = document.getElementById(mapId);
      if (!el) return null;

      const map = L.map(mapId, {
        center: TWIN_CITIES_CENTER,
        zoom: 11,
        scrollWheelZoom: true
      });

      L.tileLayer(MAP_LAYERS.street, {
        attribution: '© OpenStreetMap contributors',
        maxZoom: 19
      }).addTo(map);

      maps[mapId] = map;
      markers[mapId] = [];
      return map;
    }

    function setMapLayer(mapId, layerType) {
      const map = maps[mapId];
      if (!map) return;

      map.eachLayer(layer => {
        if (layer instanceof L.TileLayer) map.removeLayer(layer);
      });

      L.tileLayer(MAP_LAYERS[layerType], {
        attribution: layerType === 'street' ? '© OpenStreetMap contributors' : '© Esri',
        maxZoom: 19
      }).addTo(map);
    }
    window.setMapLayer = setMapLayer;

    function centerMap(mapId) {
      if (maps[mapId]) maps[mapId].setView(TWIN_CITIES_CENTER, 11);
    }
    window.centerMap = centerMap;

    function centerOnExplorers(mapId) {
      const map = maps[mapId];
      if (!map) return;

      const locations = Object.values(activeExplorationsCache)
        .filter(v => v?.location?.lat && v?.location?.lng)
        .map(v => [v.location.lat, v.location.lng]);

      if (!locations.length) {
        centerMap(mapId);
        return;
      }

      const bounds = L.latLngBounds(locations);
      map.fitBounds(bounds.pad(0.2));
    }
    window.centerOnExplorers = centerOnExplorers;

    function clearMapMarkers(mapId) {
      if (!maps[mapId] || !markers[mapId]) return;
      markers[mapId].forEach(marker => maps[mapId].removeLayer(marker));
      markers[mapId] = [];
    }

    function createVehicleMarker(explorer, latlng, mapId, isOverdue = false, label = '') {
      const vehicle = explorer?.vehicle || {};
      const colorMap = {
        silver: '#c0c0c0',
        black: '#2c2c2c',
        white: '#ffffff',
        red: '#ff0000',
        blue: '#0066cc',
        gray: '#808080',
        green: '#008000',
        yellow: '#ffff00'
      };
      const vehicleColor = colorMap[(vehicle.color || 'silver').toLowerCase()] || '#c0c0c0';

      const icon = L.divIcon({
        className: 'custom-vehicle-marker',
        html: `
          <div style="position: relative; ${isOverdue ? 'animation: emergency-pulse 1s infinite;' : 'animation: pulse 2s infinite;'}">
            <svg width="50" height="24" viewBox="0 0 50 24">
              <ellipse cx="25" cy="22" rx="22" ry="2" fill="rgba(0,0,0,0.3)"/>
              <rect x="7" y="9" width="36" height="9" rx="2" fill="${vehicleColor}" stroke="#333" stroke-width="1"/>
              <rect x="3" y="10" width="6" height="7" rx="1" fill="${vehicleColor}" stroke="#333" stroke-width="1"/>
              <rect x="41" y="10" width="6" height="7" rx="1" fill="${vehicleColor}" stroke="#333" stroke-width="1"/>
              <circle cx="14" cy="19" r="3.5" fill="#333" stroke="#666" stroke-width="1"/>
              <circle cx="36" cy="19" r="3.5" fill="#333" stroke="#666" stroke-width="1"/>
              <circle cx="14" cy="19" r="1.5" fill="#999"/>
              <circle cx="36" cy="19" r="1.5" fill="#999"/>
              <rect x="10" y="10" width="30" height="4" rx="1" fill="#87ceeb" stroke="#333" stroke-width="0.5"/>
              <circle cx="4" cy="11" r="1.2" fill="#ffffcc"/>
              <circle cx="4" cy="15" r="1.2" fill="#ffffcc"/>
              <circle cx="46" cy="11" r="1.2" fill="#ff4444"/>
              <circle cx="46" cy="15" r="1.2" fill="#ff4444"/>
            </svg>
            <div style="position: absolute; top: -12px; left: 50%; transform: translateX(-50%); background: rgba(0,0,0,0.8); color: white; padding: 2px 6px; border-radius: 3px; font-size: 10px; font-weight: bold; white-space: nowrap;">
              ${label || `${vehicle.year || ''} ${vehicle.color || ''} ${vehicle.make || ''}`.trim()}
            </div>
          </div>
        `,
        iconSize: [54, 28],
        iconAnchor: [27, 24]
      });

      const marker = L.marker([latlng.lat, latlng.lng], { icon }).addTo(maps[mapId]);
      marker.bindPopup(`
        <div style="color:black; font-weight:bold;">
          <h4>🚗 ${(vehicle.year || '')} ${(vehicle.color || '')} ${(vehicle.make || '')} ${(vehicle.model || '')}</h4>
          <p><strong>Status:</strong> ${isOverdue ? '🚨 OVERDUE' : '✅ Active'}</p>
          <p><strong>Location:</strong> ${latlng.lat.toFixed(6)}, ${latlng.lng.toFixed(6)}</p>
        </div>
      `);

      return marker;
    }

    // =========================
    // Auth / Signup
    // =========================
    async function handleExplorerSignup(event) {
      event.preventDefault();

      const nameRaw = document.getElementById('explorerName').value.trim();
      const name = sanitizeKey(nameRaw);
      const password = document.getElementById('explorerPassword').value;
      const confirmPassword = document.getElementById('explorerPasswordConfirm').value;
      const year = document.getElementById('vehicleYear').value;
      const color = document.getElementById('vehicleColor').value;
      const make = document.getElementById('vehicleMake').value.trim();
      const model = document.getElementById('vehicleModel').value.trim();

      if (password !== confirmPassword) {
        alert('Passwords do not match.');
        return;
      }

      const snap = await get(child(ref(db), `explorers/${name}`));
      if (snap.exists()) {
        alert('Explorer name already exists.');
        return;
      }

      await set(ref(db, `explorers/${name}`), {
        username: nameRaw,
        password,
        vehicle: { year, color, make, model },
        lastKnownLocation: null,
        createdAt: new Date().toISOString()
      });

      alert('Explorer account created successfully.');
      showLanding();
    }
    window.handleExplorerSignup = handleExplorerSignup;

    async function handleMedexSignup(event) {
      event.preventDefault();

      const nameRaw = document.getElementById('medexName').value.trim();
      const name = sanitizeKey(nameRaw);
      const password = document.getElementById('medexPassword').value;

      if (password !== 'admin0000') {
        alert('Invalid admin password.');
        return;
      }

      await set(ref(db, `medexUsers/${name}`), {
        username: nameRaw,
        password,
        createdAt: new Date().toISOString()
      });

      alert('MedEx account created successfully.');
      showLanding();
    }
    window.handleMedexSignup = handleMedexSignup;

    async function handleLogin(event) {
      event.preventDefault();

      const usernameRaw = document.getElementById('loginUsername').value.trim();
      const username = sanitizeKey(usernameRaw);
      const password = document.getElementById('loginPassword').value;

      if (currentLoginMode === 'explorer') {
        const snap = await get(child(ref(db), `explorers/${username}`));
        const data = snap.val();
        if (data && data.password === password) {
          currentUser = username;
          userType = 'explorer';
          showOnly('explorerDashboard');
          updateExplorerDashboard();
          return;
        }
      } else {
        const snap = await get(child(ref(db), `medexUsers/${username}`));
        const data = snap.val();
        if (data && data.password === password) {
          currentUser = username;
          userType = 'medex';
          showOnly('medexDashboard');
          updateMedexDashboard();
          return;
        }
      }

      alert('Invalid login credentials.');
    }
    window.handleLogin = handleLogin;

    // =========================
    // Explorer
    // =========================
    async function captureCurrentParkingLocation() {
      if (!navigator.geolocation) {
        alert('Geolocation is not supported on this device/browser.');
        return;
      }

      document.getElementById('locationStatus').textContent = 'Trying to get your current location...';

      navigator.geolocation.getCurrentPosition(
        async (pos) => {
          const location = {
            lat: pos.coords.latitude,
            lng: pos.coords.longitude,
            accuracy: pos.coords.accuracy || null,
            updatedAt: new Date().toISOString()
          };

          await update(ref(db, `explorers/${currentUser}`), {
            lastKnownLocation: location
          });

          document.getElementById('locationStatus').innerHTML =
            `✅ Current location saved.<br>${location.lat.toFixed(6)}, ${location.lng.toFixed(6)} (±${Math.round(location.accuracy || 0)}m)`;

          updateExplorerDashboard();
        },
        (err) => {
          alert(`Could not get location: ${err.message}`);
          document.getElementById('locationStatus').textContent = 'Location capture failed.';
        },
        {
          enableHighAccuracy: true,
          timeout: 15000,
          maximumAge: 10000
        }
      );
    }
    window.captureCurrentParkingLocation = captureCurrentParkingLocation;

    function setReturnTime() {
      const value = document.getElementById('returnTime').value;
      if (!value) {
        alert('Please set your return time.');
        return;
      }

      const dt = new Date(value);
      if (dt <= new Date()) {
        alert('Return time must be in the future.');
        return;
      }

      tempReturnTime = dt.toISOString();
      updateExplorerDashboard();
      alert('Return time set. Next, capture your current location, then start exploration.');
    }
    window.setReturnTime = setReturnTime;

    async function startExploration() {
      const explorer = explorersCache[currentUser];
      const loc = explorer?.lastKnownLocation;

      if (!tempReturnTime) {
        alert('Set a return time first.');
        return;
      }

      if (!loc?.lat || !loc?.lng) {
        alert('Capture your current location first.');
        return;
      }

      await set(ref(db, `activeExplorations/${currentUser}`), {
        username: explorer?.username || currentUser,
        checkInTime: new Date().toISOString(),
        plannedReturnTime: tempReturnTime,
        location: loc,
        status: 'active'
      });

      startLocationTracking();
      tempReturnTime = null;
      alert('Exploration started. Live tracking enabled while this page stays active.');
    }
    window.startExploration = startExploration;

    async function checkOut() {
      if (!currentUser) return;
      await remove(ref(db, `activeExplorations/${currentUser}`));
      stopLocationTracking();
      stopExplorerCountdown();
      updateExplorerDashboard();
      alert('Checked out safely.');
    }
    window.checkOut = checkOut;

    function startLocationTracking() {
      if (!navigator.geolocation) {
        document.getElementById('trackingStatus').textContent = 'Tracking unavailable on this device.';
        return;
      }

      stopLocationTracking();

      document.getElementById('trackingStatus').textContent = 'Live tracking started...';

      watchId = navigator.geolocation.watchPosition(
        async (pos) => {
          const location = {
            lat: pos.coords.latitude,
            lng: pos.coords.longitude,
            accuracy: pos.coords.accuracy || null,
            updatedAt: new Date().toISOString()
          };

          await update(ref(db, `explorers/${currentUser}`), {
            lastKnownLocation: location
          });

          if (activeExplorationsCache[currentUser]) {
            await update(ref(db, `activeExplorations/${currentUser}`), {
              location
            });
          }

          document.getElementById('trackingStatus').innerHTML =
            `📡 Live tracking active.<br>${location.lat.toFixed(6)}, ${location.lng.toFixed(6)} (±${Math.round(location.accuracy || 0)}m)`;

          updateExplorerDashboard();
        },
        (err) => {
          document.getElementById('trackingStatus').textContent = `Tracking error: ${err.message}`;
        },
        {
          enableHighAccuracy: true,
          maximumAge: 10000,
          timeout: 20000
        }
      );
    }

    function stopLocationTracking() {
      if (watchId !== null) {
        navigator.geolocation.clearWatch(watchId);
        watchId = null;
      }
      const el = document.getElementById('trackingStatus');
      if (el) el.textContent = 'Tracking inactive.';
    }

    function startExplorerCountdown() {
      stopExplorerCountdown();

      explorerCountdownTimer = setInterval(() => {
        if (!currentUser || !activeExplorationsCache[currentUser]) return updateExplorerDashboard();
        updateTimeRemaining();
      }, 1000);
    }

    function stopExplorerCountdown() {
      if (explorerCountdownTimer) {
        clearInterval(explorerCountdownTimer);
        explorerCountdownTimer = null;
      }
    }

    function updateTimeRemaining() {
      const active = activeExplorationsCache[currentUser];
      if (!active) return;

      const planned = new Date(active.plannedReturnTime);
      const ms = Math.max(0, planned - new Date());

      const hours = Math.floor(ms / (1000 * 60 * 60));
      const minutes = Math.floor((ms % (1000 * 60 * 60)) / (1000 * 60));
      const seconds = Math.floor((ms % (1000 * 60)) / 1000);

      const el = document.getElementById('timeRemaining');
      if (!el) return;

      if (ms === 0) {
        el.innerHTML = '<span class="text-red-500 warning-blink">🚨 OVERDUE!</span>';
      } else {
        el.textContent = `⏰ ${hours}:${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`;
      }
    }

    function updateExplorerMap() {
      if (!maps['explorerMap']) {
        createMap('explorerMap');
      }

      clearMapMarkers('explorerMap');

      const explorer = explorersCache[currentUser];
      const active = activeExplorationsCache[currentUser];
      const loc = active?.location || explorer?.lastKnownLocation;

      if (loc?.lat && loc?.lng) {
        const marker = createVehicleMarker(explorer, loc, 'explorerMap', false, explorer?.username || currentUser);
        markers['explorerMap'].push(marker);
        maps['explorerMap'].setView([loc.lat, loc.lng], 16);

        document.getElementById('explorerLocationInfo').innerHTML =
          `<strong>Current location</strong><br>${loc.lat.toFixed(6)}, ${loc.lng.toFixed(6)}`;
      } else {
        document.getElementById('explorerLocationInfo').textContent = 'No location stored yet.';
        centerMap('explorerMap');
      }
    }

    function updateExplorerDashboard() {
      if (!currentUser || !explorersCache[currentUser]) return;

      const explorer = explorersCache[currentUser];
      const active = activeExplorationsCache[currentUser];

      document.getElementById('vehicleInfo').innerHTML = `
        <p><strong>Explorer:</strong> ${explorer.username || currentUser}</p>
        <p><strong>Vehicle:</strong> ${explorer.vehicle.year} ${explorer.vehicle.color} ${explorer.vehicle.make} ${explorer.vehicle.model}</p>
        <p><strong>Last Known Location:</strong> ${explorer.lastKnownLocation ? '✅ Captured' : '❌ Not captured yet'}</p>
      `;

      const canStart = !!tempReturnTime && !!explorer.lastKnownLocation?.lat && !active;

      document.getElementById('startSection').classList.toggle('hidden', !canStart);
      document.getElementById('activeSection').classList.toggle('hidden', !active);

      if (active) {
        updateTimeRemaining();
        startExplorerCountdown();
        if (watchId === null) startLocationTracking();
      } else {
        stopExplorerCountdown();
      }

      updateExplorerMap();
    }

    // =========================
    // MedEx
    // =========================
    function updateActiveExplorersList() {
      const list = document.getElementById('activeExplorersList');
      const entries = Object.entries(activeExplorationsCache)
        .sort(([, a], [, b]) => new Date(a.plannedReturnTime) - new Date(b.plannedReturnTime));

      if (!entries.length) {
        list.innerHTML = '<p class="text-gray-400">No active explorers.</p>';
        return;
      }

      list.innerHTML = entries.map(([key, data]) => {
        const explorer = explorersCache[key];
        const planned = new Date(data.plannedReturnTime);
        const diff = Math.max(0, planned - new Date());
        const hours = Math.floor(diff / (1000 * 60 * 60));
        const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
        const overdue = diff === 0;

        return `
          <div class="p-2 bg-gray-800 rounded border ${overdue ? 'border-red-500 warning-blink' : 'border-gray-600'}">
            <div class="font-bold ${overdue ? 'text-red-400' : 'text-neon-blue'}">${data.username || key}</div>
            <div class="text-sm text-gray-400">🚗 ${explorer?.vehicle?.year || ''} ${explorer?.vehicle?.color || ''} ${explorer?.vehicle?.make || ''} ${explorer?.vehicle?.model || ''}</div>
            <div class="text-sm text-gray-400">Return: ${planned.toLocaleString()}</div>
            <div class="text-sm ${overdue ? 'text-red-400' : 'text-gray-400'}">
              ${overdue ? '🚨 OVERDUE!' : `⏰ ${hours}h ${minutes}m remaining`}
            </div>
          </div>
        `;
      }).join('');
    }

    function updateEmergencyAlerts() {
      const alerts = document.getElementById('emergencyAlerts');
      const overdue = Object.entries(activeExplorationsCache)
        .filter(([, data]) => new Date(data.plannedReturnTime) <= new Date());

      if (!overdue.length) {
        alerts.innerHTML = '<p class="text-green-400">✅ No emergencies</p>';
        return;
      }

      alerts.innerHTML = overdue.map(([key, data]) => {
        const explorer = explorersCache[key];
        return `
          <div class="p-2 bg-red-900 border border-red-500 rounded warning-blink">
            <div class="font-bold text-red-400">🚨 EMERGENCY: ${data.username || key}</div>
            <div class="text-sm text-red-300">🚗 ${explorer?.vehicle?.year || ''} ${explorer?.vehicle?.color || ''} ${explorer?.vehicle?.make || ''} ${explorer?.vehicle?.model || ''}</div>
            <div class="text-sm text-red-300">
              📍 GPS: ${data.location?.lat?.toFixed(6) || 'N/A'}, ${data.location?.lng?.toFixed(6) || 'N/A'}
            </div>
            <div class="text-sm text-red-300">
              Updated: ${data.location?.updatedAt ? new Date(data.location.updatedAt).toLocaleString() : 'N/A'}
            </div>
          </div>
        `;
      }).join('');
    }

    function updateSystemStatus() {
      document.getElementById('totalExplorers').textContent = Object.keys(explorersCache).length;
      document.getElementById('activeNow').textContent = Object.keys(activeExplorationsCache).length;
    }

    function updateMedexMap() {
      if (!maps['medexMap']) {
        createMap('medexMap');
      }

      clearMapMarkers('medexMap');

      Object.entries(activeExplorationsCache).forEach(([key, data]) => {
        if (!data?.location?.lat || !data?.location?.lng) return;
        const explorer = explorersCache[key];
        const overdue = new Date(data.plannedReturnTime) <= new Date();
        const marker = createVehicleMarker(
          explorer,
          data.location,
          'medexMap',
          overdue,
          data.username || key
        );
        markers['medexMap'].push(marker);
      });

      centerOnExplorers('medexMap');
    }

    function updateMedexDashboard() {
      updateActiveExplorersList();
      updateEmergencyAlerts();
      updateSystemStatus();
      updateMedexMap();
    }

    // =========================
    // Init
    // =========================
    document.addEventListener('DOMContentLoaded', () => {
      const now = new Date();
      now.setMinutes(now.getMinutes() + 30);
      document.getElementById('returnTime').min = now.toISOString().slice(0, 16);
    });
  </script>
</body>
</html>
