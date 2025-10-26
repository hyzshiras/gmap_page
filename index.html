<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Live Tourist Map (Free)</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<!-- Leaflet -->
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<style>
html, body { margin:0; padding:0; height:100%; }
#map { height:100vh; width:100%; }

#search-box {
  position:absolute; top:10px; left:50%;
  transform:translateX(-50%);
  z-index:1000;
  background:white;
  padding:10px;
  border-radius:8px;
  box-shadow:0 2px 6px rgba(0,0,0,0.3);
  width:80%; max-width:400px;
}
input[type="text"] { width:100%; padding:8px; border:1px solid #ccc; border-radius:4px; }
#suggestions {
  position:absolute; top:45px; left:0; right:0;
  background:#fff; border:1px solid #ccc; border-radius:4px;
  max-height:200px; overflow-y:auto; display:none;
  z-index:1001;
}
.suggestion-item { padding:8px; cursor:pointer; }
.suggestion-item:hover { background:#f0f0f0; }

#locate-btn {
  position:absolute; bottom:20px; right:20px;
  z-index:1000;
  background:#0078ff; color:white;
  border:none; border-radius:50%;
  width:50px; height:50px;
  font-size:22px; cursor:pointer;
  box-shadow:0 2px 8px rgba(0,0,0,0.4);
}
#locate-btn:hover { background:#005fd1; }
</style>
</head>
<body>

<div id="search-box">
  <input type="text" id="location-input" placeholder="🔍 Search a place..." autocomplete="off">
  <div id="suggestions"></div>
</div>

<div id="map"></div>
<button id="locate-btn" title="View Current Location">📍</button>

<script>
const map = L.map('map').setView([0,0], 2);
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
  maxZoom:19,
  attribution:'© OpenStreetMap contributors'
}).addTo(map);

let userMarker=null, searchMarker=null, touristMarkers=[];
let currentLat=null, currentLon=null;

// --- Haversine distance ---
function getDistance(lat1, lon1, lat2, lon2){
    const R=6371000; 
    const φ1=lat1*Math.PI/180;
    const φ2=lat2*Math.PI/180;
    const Δφ=(lat2-lat1)*Math.PI/180;
    const Δλ=(lon2-lon1)*Math.PI/180;
    const a=Math.sin(Δφ/2)**2 + Math.cos(φ1)*Math.cos(φ2)*Math.sin(Δλ/2)**2;
    const c=2*Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
    return R*c;
}

// --- Live GPS tracking ---
if(navigator.geolocation){
  navigator.geolocation.watchPosition(async (pos)=>{
    const newLat=pos.coords.latitude;
    const newLon=pos.coords.longitude;

    // Skip tiny movements to prevent jitter
    if(userMarker && Math.abs(newLat-currentLat)<0.00005 && Math.abs(newLon-currentLon)<0.00005) return;

    currentLat=newLat;
    currentLon=newLon;

    if(userMarker){
      userMarker.setLatLng([currentLat,currentLon]);
    } else {
      userMarker=L.marker([currentLat,currentLon]).addTo(map)
            .bindPopup("📍 You are here!").openPopup();
    }

    // Smooth map movement
    map.panTo([currentLat,currentLon], {animate:true, duration:1});

    await updateNearbyTourists(currentLat,currentLon);
  }, (err)=>{
    console.warn("Geolocation error",err);
  }, {enableHighAccuracy:true, maximumAge:0, timeout:10000});
} else alert("Geolocation not supported.");

// --- Search autocomplete ---
const input=document.getElementById('location-input');
const suggestions=document.getElementById('suggestions');
let debounceTimer=null;

input.addEventListener('input', ()=>{
  const query=input.value.trim();
  if(!query){ suggestions.style.display='none'; return; }

  clearTimeout(debounceTimer);
  debounceTimer=setTimeout(async ()=>{
    try{
      const url=`https://nominatim.openstreetmap.org/search?format=json&limit=5&q=${encodeURIComponent(query)}`;
      const res=await fetch(url);
      const data=await res.json();
      suggestions.innerHTML='';
      if(!data || data.length===0){ suggestions.style.display='none'; return; }
      data.forEach(place=>{
        const div=document.createElement('div');
        div.className='suggestion-item';
        div.textContent=place.display_name;
        div.addEventListener('click', ()=>{
          input.value=place.display_name;
          suggestions.style.display='none';
          showLocation(place);
        });
        suggestions.appendChild(div);
      });
      suggestions.style.display='block';
    }catch(e){ console.warn('Nominatim error',e); suggestions.style.display='none'; }
  },350);
});

document.addEventListener('click',(ev)=>{
  if(!ev.target.closest('#search-box')) suggestions.style.display='none';
});

function showLocation(place){
  const lat=parseFloat(place.lat);
  const lon=parseFloat(place.lon);
  if(searchMarker) map.removeLayer(searchMarker);
  searchMarker=L.marker([lat,lon]).addTo(map)
               .bindPopup(`📍 ${place.display_name}`).openPopup();
  map.setView([lat,lon],15);
}

// --- Current location button ---
document.getElementById('locate-btn').addEventListener('click', ()=>{
  if(currentLat && currentLon){
    map.setView([currentLat,currentLon],16);
    if(userMarker) userMarker.openPopup();
  } else alert('Waiting for GPS location...');
});

// --- Overpass API: fetch nearby tourist attractions ---
async function fetchNearbyTourist(lat, lon, radius=1000){
  const query=`[out:json];
    (
      node(around:${radius},${lat},${lon})[tourism=attraction];
      node(around:${radius},${lat},${lon})[tourism=museum];
      node(around:${radius},${lat},${lon})[historic];
      node(around:${radius},${lat},${lon})[tourism=viewpoint];
    );
    out center;
  `;
  const url='https://overpass-api.de/api/interpreter?data='+encodeURIComponent(query);
  const res=await fetch(url);
  const data=await res.json();
  return data.elements||[];
}

// --- Update tourist markers, sort by distance, top 5 ---
let lastUpdateTs=0;
async function updateNearbyTourists(lat, lon){
  const now=Date.now();
  if(now-lastUpdateTs<5000) return; 
  lastUpdateTs=now;

  try{
    const spots=await fetchNearbyTourist(lat, lon, 800);
    spots.forEach(s=>{ s.distance=getDistance(lat, lon, s.lat, s.lon); });
    spots.sort((a,b)=>a.distance-b.distance);
    const topSpots=spots.slice(0,5);

    touristMarkers.forEach(m=>map.removeLayer(m));
    touristMarkers=[];

    topSpots.forEach(spot=>{
      // Round coordinates for cleaner display (~1m precision)
      const lat = Math.round(spot.lat * 100000) / 100000;
      const lon = Math.round(spot.lon * 100000) / 100000;

      const name=(spot.tags && (spot.tags.name || spot.tags['historic'] || spot.tags['tourism'])) || 'Attraction';
      const marker=L.marker([lat, lon]).addTo(map)
                    .bindPopup(`🏛️ ${name} (${Math.round(spot.distance)} m)`);
      touristMarkers.push(marker);

      // Voice alert if very close
      if(window.speechSynthesis && spot.distance<50){
        const msg=new SpeechSynthesisUtterance(`You are near ${name}`);
        window.speechSynthesis.speak(msg);
      }
    });
  }catch(e){ console.warn('Overpass fetch error', e); }
}
</script>
</body>
</html>
