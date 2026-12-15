# Hemanth.github.io
import webbrowser
from http.server import SimpleHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path

HTML_CONTENT = """<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>MVJ Central Library — Live Walking Map</title>
<style>
  body { margin:0; font-family:system-ui,sans-serif; background:#0b1120; color:#f8fafc; }
  .wrap { max-width:1040px; margin:0 auto; padding:16px; }
  .row { display:flex; gap:10px; flex-wrap:wrap; margin-bottom:12px; }
  input, select, button { padding:9px 12px; border-radius:8px; border:1px solid #334155; background:#111827; color:#f8fafc; font:inherit; }
  input { flex:1; min-width:220px; }
  button { cursor:pointer; font-weight:600; }
  .primary { background:#38bdf8; color:#082f49; border:none; }
  .go { background:#10b981; color:#022c22; border:none; }
  .grid { display:grid; grid-template-columns:1.1fr 0.9fr; gap:14px; }
  @media (max-width:860px) { .grid { grid-template-columns:1fr; } }
  .panel { background:#111827; border:1px solid #334155; border-radius:12px; padding:14px; }
  svg { width:100%; height:auto; background:#070d19; border-radius:10px; display:block; }
  .item { background:#1e293b; border:1px solid #334155; border-radius:10px; padding:10px; margin-bottom:8px; }
  .zone-btn { cursor:pointer; }
  .zone-btn:hover rect { stroke:#38bdf8; stroke-width:2.5; }
</style>
</head>
<body>
<div class="wrap">
  <h2>MVJ Central Library — Live Walking Navigation</h2>
  <div class="row">
    <input id="q" placeholder="Search book, subject, call no., or row (e.g., Python, Civil, 621.38, Kannada)..." />
    <select id="floorSel">
      <option value="ALL">All Floors</option>
      <option value="1">Floor 1</option>
      <option value="2">Floor 2</option>
    </select>
  </div>
  <div class="grid">
    <div class="panel">
      <div class="row" style="justify-content:space-between;align-items:center;">
        <div>
          <button id="f1Btn" onclick="setFloor(1)">Floor 1</button>
          <button id="f2Btn" onclick="setFloor(2)">Floor 2</button>
        </div>
        <div>
          <button class="go" id="walkBtn" onclick="toggleWalk()">Start Walk</button>
          <button onclick="resetWalk()">Reset</button>
        </div>
      </div>
      <svg id="map" viewBox="0 0 600 380"></svg>
      <div id="status" style="margin-top:10px;color:#38bdf8;font-weight:600;">Select a book or click a rack on the map</div>
      <ol id="steps" style="margin:6px 0 0;padding-left:18px;color:#cbd5e1;font-size:0.9rem;"></ol>
    </div>
    <div class="panel">
      <div id="count" style="margin-bottom:8px;font-weight:700;"></div>
      <div id="list" style="max-height:460px;overflow:auto;"></div>
    </div>
  </div>
</div>
<script>
const RACKS = [
  { floor:1, zone:"CSE_WALL", row:"Row 1-6", dept:"CSE Wall Rack", title:"Parallel Computing, Expert Systems, Microprocessors, SQL/PLSQL, Python, Hadoop, TCP/IP" },
  { floor:1, zone:"CSE_ISE", row:"Row 6-36", dept:"CSE", title:"Algorithms, Automata Theory, Computer Architecture & Organization" },
  { floor:1, zone:"CSE_ISE", row:"Row 37-57", dept:"CSE", title:"Embedded C, Embedded Systems, PIC, 8051, Microprocessor 8085 & 8086, x86 Assembly" },
  { floor:1, zone:"CSE_ISE", row:"Row 97-162", dept:"CSE", title:"C Programming, C++, Python for Everybody, Think Python, Java, Compilers, SQL" },
  { floor:1, zone:"CSE_ISE", row:"Row 1-114", dept:"ISE", title:"Cryptography, Cyber Security, DBMS, Data Structures, Data Science, ML, Operating Systems" },
  { floor:1, zone:"MAT_PHY_CHY", row:"Row 1-94, 181-191", dept:"Mathematics", title:"Engineering Maths I-IV, Graph Theory, Discrete Math, Numerical Methods, Linear Algebra" },
  { floor:1, zone:"MAT_PHY_CHY", row:"Row 128-156", dept:"Physics", title:"Engineering Physics, Solid State Physics, Quantum & Nuclear Physics, Electromagnetics, Optics" },
  { floor:1, zone:"MAT_PHY_CHY", row:"Row 157-179", dept:"Chemistry", title:"Engineering Chemistry, Organic & Inorganic Chemistry, Polymer Technology, Analytical Chemistry" },
  { floor:1, zone:"EC_EEE_TE", row:"Row 97-192", dept:"ECE", title:"Basic Electronics, Electronic Circuits, Microelectronic Circuits, Digital Logic, VHDL, Verilog" },
  { floor:1, zone:"EC_EEE_TE", row:"Row 1-66", dept:"EEE", title:"CMOS VLSI Design, Power Electronics, Electrical Machines, Network Theory, Power Systems" },
  { floor:1, zone:"EC_EEE_TE", row:"Row 91-176", dept:"Telecom", title:"Communication Systems, Optical Fiber Communication, DSP, Wireless Networks" },
  { floor:1, zone:"EC_EEE_TE", row:"Row 1-6", dept:"Medical Elec", title:"Anatomy Physiology, Biomedical Instrumentation, Biochemical Engineering" },
  { floor:1, zone:"KAN_ENG", row:"Left Shelf", dept:"Kannada / English", title:"Kannada Literature, English, Constitution of India and Professional Ethics (CIP/CIV)" },
  { floor:1, zone:"SCST", row:"Row 1-24", dept:"SC/ST", title:"SC/ST Book Bank: IEM (Rows 1-6), Telecom (Rows 7-18), EEE (Rows 19-24)" },
  { floor:2, zone:"ME_CV", row:"Row 1-144", dept:"Mechanical", title:"FEM, Fluid Mechanics, Strength of Materials, Engineering Mechanics, Thermodynamics, Machine Design" },
  { floor:2, zone:"ME_CV", row:"Row 1-72", dept:"Civil", title:"Soil Mechanics, Construction Mgmt, Waste Water, Surveying, Structural Analysis, RCC, Environmental Engg" },
  { floor:2, zone:"BT_AERO", row:"Row 1-18", dept:"Biotechnology", title:"GATE Biotechnology, Biochemistry, Genetics, Molecular Cloning, Microbiology, Nanotechnology" },
  { floor:2, zone:"BT_AERO", row:"Row 1-50", dept:"Aeronautical", title:"Aircraft Propulsion, Introduction to Flight, Mechanics of Flight, Control Systems, Aerodynamics" },
  { floor:2, zone:"IEM_CHEM", row:"Row 7-60", dept:"IEM", title:"Operations Management, Supply Chain, Operations Research, Organizational Behavior, TQM, Economics" },
  { floor:2, zone:"IEM_CHEM", row:"Row 1-25", dept:"Chemical", title:"Introduction to Chemical Engineering, Coulson & Richardson, Reaction Engg, Thermodynamics, Unit Operations" }
];

const ROUTES = {
  CSE_WALL:    { f1:[[300,30],[300,75],[375,75],[325,185],[445,185],[445,270]], f2:[] },
  CSE_ISE:     { f1:[[300,30],[300,75],[375,75],[325,185],[368,185],[368,270]], f2:[] },
  MAT_PHY_CHY: { f1:[[300,30],[300,75],[375,75],[325,185],[292,185],[292,270]], f2:[] },
  EC_EEE_TE:   { f1:[[300,30],[300,75],[375,75],[325,185],[218,185],[218,270]], f2:[] },
  KAN_ENG:     { f1:[[300,30],[300,75],[375,75],[325,185],[155,185],[118,220]], f2:[] },
  SCST:        { f1:[[300,30],[300,75],[375,75],[325,185],[155,185],[155,315],[115,315]], f2:[] },
  ME_CV:       { f1:[[300,30],[300,75],[375,75],[325,155],[235,115]], f2:[[195,165],[300,180],[300,275],[415,275]] },
  BT_AERO:     { f1:[[300,30],[300,75],[375,75],[325,155],[235,115]], f2:[[195,165],[300,180],[415,190]] },
  IEM_CHEM:    { f1:[[300,30],[300,75],[375,75],[325,155],[235,115]], f2:[[195,165],[300,180],[300,105],[415,105]] }
};

let viewFloor = 1, activeZone = null, progress = 0, timer = null;

function setFloor(f) {
  viewFloor = f;
  draw();
}

function chooseZone(zone, label, row) {
  activeZone = zone;
  progress = 0;
  const r = ROUTES[zone];
  viewFloor = r.f1.length ? 1 : 2;
  document.getElementById("status").textContent = `${label} (${row})`;
  const steps = r.f2.length
    ? ["Enter Floor 1 gate and pass the reception barrier.", "Walk to the curved staircase and climb to Floor 2.", `Follow the Floor 2 spine to ${zone} (${row}).`]
    : ["Enter Floor 1 gate and pass the reception barrier.", "Walk down the main Floor 1 aisle.", `Arrive at ${zone} (${row}).`];
  document.getElementById("steps").innerHTML = steps.map(s => `<li>${s}</li>`).join("");
  startWalk();
}

function toggleWalk() {
  if (!activeZone) chooseZone("CSE_ISE", "CSE & ISE", "Row 1-162");
  if (timer) { clearInterval(timer); timer = null; document.getElementById("walkBtn").textContent = "Resume"; return; }
  startWalk();
}

function startWalk() {
  if (timer) clearInterval(timer);
  document.getElementById("walkBtn").textContent = "Pause";
  timer = setInterval(() => {
    progress += 0.015;
    if (progress >= 1) { progress = 1; clearInterval(timer); timer = null; document.getElementById("walkBtn").textContent = "Replay"; }
    const r = ROUTES[activeZone];
    if (r && r.f2.length && progress > 0.5 && viewFloor !== 2) { viewFloor = 2; }
    draw();
  }, 50);
}

function resetWalk() {
  if (timer) clearInterval(timer);
  timer = null; progress = 0; activeZone = null; viewFloor = 1;
  document.getElementById("walkBtn").textContent = "Start Walk";
  document.getElementById("status").textContent = "Select a book or click a rack on the map";
  document.getElementById("steps").innerHTML = "";
  draw();
}

function interp(pts, t) {
  if (!pts || !pts.length) return [300, 30];
  if (pts.length === 1 || t <= 0) return pts[0];
  const idx = Math.min(pts.length - 2, Math.floor(t * (pts.length - 1)));
  const lt = (t * (pts.length - 1)) - idx;
  return [pts[idx][0] + (pts[idx+1][0] - pts[idx][0]) * lt, pts[idx][1] + (pts[idx+1][1] - pts[idx][1]) * lt];
}

function draw() {
  const svg = document.getElementById("map");
  let h = `<rect x="55" y="30" width="490" height="325" rx="12" fill="#0b1324" stroke="#334155" stroke-width="2"/>`;
  if (viewFloor === 1) {
    h += `<rect x="268" y="16" width="64" height="22" rx="5" fill="#10b981"/><text x="300" y="31" text-anchor="middle" fill="#022c22" font-size="10" font-weight="800">ENTRY</text>`;
    h += `<g class="zone-btn" onclick="chooseZone('ME_CV','Upper Wing via Stairs','Floor 2')"><rect x="185" y="90" width="85" height="34" rx="6" fill="#1e1b4b" stroke="#818cf8"/><text x="227" y="111" text-anchor="middle" fill="#c7d2fe" font-size="10" font-weight="700">STAIRS ↑ F2</text></g>`;
    h += `<ellipse cx="245" cy="175" rx="40" ry="14" fill="#1e293b" stroke="#38bdf8"/><text x="245" y="179" text-anchor="middle" fill="#e0f2fe" font-size="9">New Arrivals</text>`;
    h += `<g class="zone-btn" onclick="chooseZone('KAN_ENG','Kannada/English','Left Shelf')"><rect x="80" y="198" width="65" height="40" rx="6" fill="#1e293b" stroke="#64748b"/><text x="112" y="222" text-anchor="middle" fill="#f8fafc" font-size="9">Kan / Eng</text></g>`;
    h += `<g class="zone-btn" onclick="chooseZone('SCST','SC/ST Section','Row 1-24')"><rect x="80" y="285" width="65" height="55" rx="6" fill="#1e293b" stroke="#f59e0b"/><text x="112" y="316" text-anchor="middle" fill="#fde68a" font-size="10">SC / ST</text></g>`;
    const cols = [["EC_EEE_TE",195,"EC/EEE/TE"],["MAT_PHY_CHY",270,"MAT/PHY/CHY"],["CSE_ISE",345,"CSE & ISE"],["CSE_WALL",420,"CSE Wall"]];
    cols.forEach(([z,x,lbl]) => {
      h += `<g class="zone-btn" onclick="chooseZone('${z}','${lbl}','Aisle')"><rect x="${x}" y="210" width="48" height="130" rx="6" fill="${activeZone===z?'#0369a1':'#1e293b'}" stroke="#38bdf8"/><text x="${x+24}" y="278" text-anchor="middle" fill="#f8fafc" font-size="9" font-weight="700">${lbl}</text></g>`;
    });
  } else {
    h += `<text x="72" y="52" fill="#94a3b8" font-size="11" font-weight="700">FLOOR 2 — UPPER WING</text>`;
    h += `<rect x="145" y="135" width="90" height="55" rx="8" fill="#1e1b4b" stroke="#818cf8"/><text x="190" y="166" text-anchor="middle" fill="#c7d2fe" font-size="10" font-weight="700">STAIRS ↓ F1</text>`;
    const b2 = [["IEM_CHEM",75,"IEM / CHEM"],["BT_AERO",165,"BT / AERO"],["ME_CV",250,"ME & CV"]];
    b2.forEach(([z,y,lbl]) => {
      h += `<g class="zone-btn" onclick="chooseZone('${z}','${lbl}','Upper Wing')"><rect x="335" y="${y}" width="165" height="56" rx="8" fill="${activeZone===z?'#0369a1':'#1e293b'}" stroke="#38bdf8"/><text x="417" y="${y+33}" text-anchor="middle" fill="#f8fafc" font-size="11" font-weight="700">${lbl}</text></g>`;
    });
  }
  if (activeZone && ROUTES[activeZone]) {
    const pts = viewFloor === 1 ? ROUTES[activeZone].f1 : ROUTES[activeZone].f2;
    if (pts.length > 1) {
      h += `<polyline points="${pts.map(p=>p.join(',')).join(' ')}" fill="none" stroke="#38bdf8" stroke-width="3.5" stroke-dasharray="7 5"/>`;
      const showDot = (viewFloor === 1 && (!ROUTES[activeZone].f2.length || progress <= 0.5)) || (viewFloor === 2 && progress > 0.5);
      if (showDot) {
        const lt = ROUTES[activeZone].f2.length ? (viewFloor === 1 ? progress * 2 : (progress - 0.5) * 2) : progress;
        const [ax, ay] = interp(pts, Math.max(0, Math.min(1, lt)));
        h += `<circle cx="${ax}" cy="${ay}" r="7" fill="#10b981" stroke="#fff" stroke-width="2"/>`;
      }
    }
  }
  svg.innerHTML = h;
}

function renderList() {
  const q = document.getElementById("q").value.trim().toLowerCase();
  const fl = document.getElementById("floorSel").value;
  const rows = RACKS.filter(r => (fl === "ALL" || String(r.floor) === fl) && (!q || (r.title + r.dept + r.row).toLowerCase().includes(q)));
  document.getElementById("count").textContent = `${rows.length} Rack Entries`;
  document.getElementById("list").innerHTML = rows.map(r => `
    <div class="item">
      <div style="font-weight:700;">Floor ${r.floor} • ${r.row} • ${r.dept}</div>
      <div style="font-size:0.86rem;color:#cbd5e1;margin:4px 0;">${r.title}</div>
      <button class="primary" style="padding:5px 10px;font-size:0.8rem;" onclick="chooseZone('${r.zone}','${r.dept} - ${r.title.slice(0,35)}','${r.row}')">Walk Here</button>
    </div>
  `).join("");
}

document.getElementById("q").addEventListener("input", renderList);
document.getElementById("floorSel").addEventListener("change", renderList);
renderList(); draw();
</script>
</body>
</html>
"""

def main():
    html_file = Path(__file__).with_name("library_map.html")
    html_file.write_text(HTML_CONTENT, encoding="utf-8")
    server = ThreadingHTTPServer(("127.0.0.1", 8000), SimpleHTTPRequestHandler)
    url = "http://127.0.0.1:8000/library_map.html"
    print(f"Library app running at: {url}")
    print("Press Ctrl+C in this terminal to stop.")
    try:
        webbrowser.open(url)
    except Exception:
        pass
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        server.server_close()

if __name__ == "__main__":
    main()
