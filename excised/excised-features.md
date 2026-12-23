# Excised features

Features taken out of Sojourn to keep the screen simple, kept here in case any of them come back. The game does not load anything in this folder.

Each section says what the feature did, then holds its original code word for word. The last full version of the game with all of them in place is commit `716e6af` (2026-12-23).

| Removed on | Feature |
| --- | --- |
| 2026-12-23 | 1. Let the game suggest a workout |
| 2026-12-23 | 2. Workout pool |
| 2026-12-23 | 3. Waypoints and Destinations |
| 2026-12-23 | 4. Questgivers (already hidden) |

## 1. Let the game suggest a workout

The player typed a target (or left it blank), and the game picked a destination and some workouts from the pool that added up to it. It needs the waypoints (3) and the workout pool (2) to work.

Page section, inside `#startBox`:

````html
  <div id="planWrap">
    <h3 style="margin-top:1.4rem">Or let the game suggest one</h3>
    <p class="small">Leave the target blank for a random destination and workout.</p>
    <div class="row"><label for="target" style="margin:0">Target XP</label><input type="number" id="target" min="20" step="10" inputmode="numeric"><button class="ghost" data-act="suggest">Suggest</button></div>
    <div id="planBox"></div>
  </div>
````

Code:

````js
async function suggest() {
  if (busy) return;
  if (!S.quests.length) { msg("Import some waypoints first."); return; }
  busy = true; msg("Finding your position…");
  try {
    const p = await getFix(); lastFix = p;
    planned = buildPlan(p, $("#mode").value === "chariot" ? "chariot" : "foot", parseFloat($("#target").value) || 0);
    render(); msg("");
  } catch (e) { msg(e.message); }
  busy = false;
}

function rowFor(q, p, mode) {
  const d = dist(p, q), dx = 2 * d * ROUTE_FACTOR * RATE[mode], own = ownEx(q);
  return { q, d, base: dx + (q.gym ? 0 : ARRIVE_BONUS) + (own ? own.xp : 0) };
}

function topUp(rem, exclude) {
  const out = [];
  let avail = S.pool.filter(w => !exclude.includes(w.id));
  while (out.length < 3 && rem >= 10 && avail.length) {
    const best = avail.slice().sort((a, b) => Math.abs(rem - a.xp) - Math.abs(rem - b.xp))[0];
    if (Math.abs(rem - best.xp) >= rem) break;
    out.push(best); rem -= best.xp; avail = avail.filter(w => w !== best);
  }
  return out;
}

function buildPlan(p, mode, T) {
  const rows = S.quests.map(q => rowFor(q, p, mode));
  let pick, kind = "random", extras = [];
  const items = [];
  if (!T) {
    pick = rows[Math.floor(Math.random() * rows.length)];
    if (!ownEx(pick.q) && S.pool.length) extras = [S.pool[Math.floor(Math.random() * S.pool.length)]];
  } else {
    const lo = 0.85 * T, hi = 1.15 * T;
    let c = rows.filter(r => r.base >= lo && r.base <= hi); kind = "fit";
    if (!c.length) { c = rows.filter(r => r.base < lo).sort((a, b) => b.base - a.base).slice(0, 3); kind = "topup"; }
    if (!c.length) { c = [rows.slice().sort((a, b) => a.base - b.base)[0]]; kind = "over"; }
    pick = c[Math.floor(Math.random() * c.length)];
    if (kind !== "over") extras = topUp(T - pick.base, []);
  }
  const own = ownEx(pick.q);
  if (own) items.push(own);
  extras.forEach(w => items.push({ text: w.name, xp: w.xp, wid: w.id }));
  if (!items.length) items.push(Object.assign({}, DEFAULT_EX));
  const total = pick.base - (own ? own.xp : 0) + items.reduce((s, i) => s + i.xp, 0);
  return { destId: pick.q.id, name: pick.q.name, mode, T, kind, d: pick.d, items, total };
}

function planStart() { if (planned) { $("#mode").value = planned.mode; $("#dest").value = planned.destId; begin(planned); } }
````

Drawing the suggestion, from `renderStart`:

````js
  const pb = $("#planBox");
  if (!planned) { pb.innerHTML = ""; return; }
  const pl = planned, note = pl.kind === "over" ? "Every destination overshoots your target, so this is the closest." : pl.kind === "topup" ? "Workouts from the pool top it up." : "";
  pb.innerHTML = "<div class=\"card\"><h3>" + esc(pl.name) + "</h3><p>About " + fmt(pl.d) + " away in a straight line, " + MODE_NAME[pl.mode] + ". Estimated " + Math.round(pl.total) + " XP for a round trip" + (pl.T ? " (target " + Math.round(pl.T) + ")" : "") + ".</p><ul>" + pl.items.map(i => "<li>" + esc(i.text) + " (" + i.xp + " XP)</li>").join("") + "</ul>" + (note ? "<p class=\"small\">" + note + "</p>" : "") + "<div class=\"row\"><button data-act=\"planstart\">Start this session</button><button class=\"ghost\" data-act=\"planclear\">Dismiss</button></div></div>";
````

Button taps:

````js
  else if (a === "suggest") suggest();
  else if (a === "planstart") planStart();
  else if (a === "planclear") { planned = null; render(); }
````

## 2. Workout pool

A list of workouts, imported from a text file with one `Name | XP` per line, and dealt like a shuffled deck so that nothing repeated until the list ran out.

Page section:

````html
<section>
  <h2>Workout pool</h2>
  <p class="small" id="poolInfo"></p>
  <div class="row"><button class="ghost" data-act="drawwk">Draw a workout</button></div>
  <div id="drawBox"></div>
  <details><summary>Show or edit the pool</summary><ul id="poolList"></ul></details>
  <p><input type="file" id="poolFile" accept=".txt,.csv,.md,text/plain"></p>
  <p class="small">Import a text file with one workout per line, written as <em>Name | XP</em>. Workouts are dealt like a shuffled deck, so nothing repeats until the list is used up.</p>
</section>
````

Code:

````js
const OWN_XP = 30;
const shuffle = a => { a = a.slice(); for (let i = a.length - 1; i > 0; i--) { const j = Math.floor(Math.random() * (i + 1)); [a[i], a[j]] = [a[j], a[i]]; } return a; };

function draw() {
  if (!S.pool.length) return null;
  for (let k = 0; k < 2; k++) {
    while (S.deck.length) { const id = S.deck.pop(), w = S.pool.find(x => x.id === id); if (w) return w; }
    S.deck = shuffle(S.pool.map(x => x.id));
  }
  return null;
}

function drawWorkout() {
  const w = draw();
  if (!w) { msg("Add workouts to the pool first."); return; }
  S.drawn = { name: w.name, xp: w.xp }; save(); render(); msg("");
}

function drawnDone() {
  if (!S.drawn) return;
  const w = S.drawn, t = award(w.xp); S.drawn = null;
  S.log.push(new Date().toLocaleDateString() + ": workout, " + w.name + ". +" + w.xp + " XP.");
  save(); render(); msg("Workout done. +" + w.xp + " XP." + t);
}

function renderPool() {
  $("#poolInfo").textContent = S.pool.length ? S.pool.length + " workouts in the pool, " + S.deck.length + " left in the current deck." : "No workouts yet. Import a list below.";
  $("#poolList").innerHTML = S.pool.map(w => "<li>" + esc(w.name) + " (" + w.xp + " XP) <button class=\"quiet\" data-act=\"delw\" data-id=\"" + w.id + "\" aria-label=\"Remove " + esc(w.name) + "\">Remove</button></li>").join("");
  $("#drawBox").innerHTML = S.drawn ? "<div class=\"card\"><h3>" + esc(S.drawn.name) + "</h3><p>" + S.drawn.xp + " XP</p><div class=\"row\"><button data-act=\"wkdone\">Done, +" + S.drawn.xp + " XP</button><button class=\"ghost\" data-act=\"drawwk\">Draw another</button></div></div>" : "";
}

$("#poolFile").addEventListener("change", async e => {
  const f = e.target.files[0]; if (!f) return;
  try {
    const txt = await f.text(); let added = 0;
    for (const raw of txt.split(/\r?\n/)) {
      const line = raw.trim().replace(/^[-*]\s+/, "");
      if (!line || line[0] === "#") continue;
      const [n, x] = line.split("|").map(s => s.trim());
      if (!n || S.pool.some(w => w.name.toLowerCase() === n.toLowerCase())) continue;
      const xp = parseInt(x, 10);
      S.pool.push({ id: uid("w"), name: n, xp: isNaN(xp) ? OWN_XP : xp }); added++;
    }
    S.deck = []; save(); render();
    msg(added + " workout" + (added === 1 ? "" : "s") + " added to the pool.");
  } catch (err) { msg(err.message); }
  e.target.value = "";
});
````

Button taps:

````js
  else if (a === "drawwk") drawWorkout();
  else if (a === "wkdone") drawnDone();
  else if (a === "delw") { S.pool = S.pool.filter(w => w.id !== b.dataset.id); S.deck = S.deck.filter(x => x !== b.dataset.id); save(); render(); }
````

## 3. Waypoints and Destinations

Places imported from Google Earth (KML or KMZ) became destinations. Reaching one paid a 25-point bonus and offered an exercise. This includes the Destination picker, the list of places, and the arrival radius setting. KMZ files also need `jszip.min.js`, which now sits beside this file and was loaded with `<script src="jszip.min.js"></script>`.

Destination picker, inside `#startBox`:

````html
    <label for="dest">Destination</label>
    <select id="dest"></select>
````

Page section:

````html
<section>
  <h2>Destinations</h2>
  <div id="list"></div>
  <h3 style="margin-top:1.2rem">Import waypoints</h3>
  <p><input type="file" id="file" accept=".kml,.kmz,application/vnd.google-earth.kml+xml,application/vnd.google-earth.kmz"></p>
  <p class="small">Export places from Google Earth as KML. Each placemark becomes a destination. Put the exercise in the description, optionally with its XP, like <em>30 squats, 15 push-ups; xp=40</em>. Put [gym] in the name for a home or gym waypoint that pays no arrival bonus.</p>
</section>
````

Exercise box in the running session, and the arrival radius setting:

````html
  <div id="exBox" class="sub" hidden></div>
  <p><label for="radius">Arrival radius (metres)</label><input type="number" id="radius" min="10" max="500" step="5"></p>
````

Code:

````js
const ARRIVE_BONUS = 25, OWN_XP = 30, ROUTE_FACTOR = 1.25;
const DEFAULT_EX = { text: "20 push-ups, 20 squats, 1 minute plank", xp: 40 };
const reach = p => Math.max(S.radius, Math.min(p.acc, 60));
const questById = id => S.quests.find(q => q.id === id);
const ownEx = q => q && q.ex ? { text: q.ex, xp: q.xp != null ? q.xp : OWN_XP } : null;

function arrive(run, q, atBegin) {
  run.arrived = true; q.done = (q.done || 0) + 1;
  let note = "";
  if (!q.gym && !atBegin) { run.earned += ARRIVE_BONUS; note = award(ARRIVE_BONUS); }
  let items;
  if (run.plan && run.plan.items) items = run.plan.items.map(i => ({ text: i.text, xp: i.xp }));
  else if (ownEx(q)) items = [ownEx(q)];
  else { const w = draw(); items = [w ? { text: w.name, xp: w.xp } : Object.assign({}, DEFAULT_EX)]; }
  run.ex = { items, state: "offered" };
  return note;
}

function exercise(done) {
  const r = S.run; if (!r || !r.ex || r.ex.state !== "offered") return;
  let t;
  if (done) {
    const x = r.ex.items.reduce((s, i) => s + i.xp, 0);
    r.earned += x; r.ex.state = "done"; r.ex.gained = x; t = "Exercise done. +" + x + " XP." + award(x);
  } else { r.ex.state = "skipped"; t = "Exercise skipped."; }
  save(); render(); msg(t);
}

function parseKML(txt) {
  const d = new DOMParser().parseFromString(txt, "text/xml");
  const out = [];
  for (const pm of d.getElementsByTagName("Placemark")) {
    const c = pm.getElementsByTagName("coordinates")[0];
    if (!c || !pm.getElementsByTagName("Point").length) continue;
    const [lon, lat] = c.textContent.trim().split(/\s+/)[0].split(",").map(Number);
    if (isNaN(lat) || isNaN(lon)) continue;
    const nm = pm.getElementsByTagName("name")[0], ds = pm.getElementsByTagName("description")[0];
    let name = (nm ? nm.textContent : "Unnamed place").trim();
    const gym = /\[gym\]/i.test(name), hubs = [];
    name = name.replace(/\[hub:([^\]]+)\]/gi, (m, h) => { h.split(",").forEach(x => hubs.push(x.trim())); return ""; }).replace(/\[gym\]/gi, "").replace(/\s+/g, " ").trim() || "Unnamed place";
    let desc = (ds ? ds.textContent : "").replace(/<[^>]*>/g, " ").replace(/\s+/g, " ").trim(), xp = null;
    desc = desc.replace(/;?\s*xp\s*=\s*(\d+)/i, (m, n) => { xp = parseInt(n, 10); return ""; }).replace(/\s*;\s*$/, "").trim();
    out.push({ name, lat, lon, ex: desc, xp, gym, hubs });
  }
  return out;
}

$("#file").addEventListener("change", async e => {
  const f = e.target.files[0]; if (!f) return;
  try {
    let txt;
    if (/\.kmz$/i.test(f.name)) {
      if (!window.JSZip) throw new Error("The KMZ unzip helper did not load. Export as KML instead.");
      const z = await JSZip.loadAsync(await f.arrayBuffer());
      const k = Object.keys(z.files).find(n => /\.kml$/i.test(n));
      if (!k) throw new Error("No KML found inside that KMZ.");
      txt = await z.files[k].async("string");
    } else txt = await f.text();
    const pts = parseKML(txt);
    if (!pts.length) throw new Error("No point placemarks found. Paths and polygons are skipped; add pins instead.");
    let added = 0;
    for (const p of pts) {
      const key = p.name + p.lat.toFixed(5) + p.lon.toFixed(5);
      if (S.quests.some(q => q.key === key)) continue;
      S.quests.push({ id: uid("q"), key, name: p.name, lat: p.lat, lon: p.lon, desc: p.ex, ex: p.ex, xp: p.xp, gym: p.gym, hubs: p.hubs, done: 0 });
      added++;
    }
    save(); render();
    msg(added + " new destination" + (added === 1 ? "" : "s") + " added (" + pts.length + " waypoints read).");
  } catch (err) { msg(err.message); }
  e.target.value = "";
});
````

The session functions as they were, with destinations and arrivals in them:

````js
async function begin(plan, opts) {
  if (busy) return; busy = true;
  opts = opts || {};
  const mode = opts.mode || ($("#mode").value === "chariot" ? "chariot" : "foot");
  const destId = opts.destId !== undefined ? opts.destId : ($("#dest").value || null);
  msg("Finding your position…");
  try {
    const p = await getFix(); lastFix = p;
    const q = destId ? questById(destId) : null;
    const run = { t: Date.now(), mode, destId, start: p, last: p, pts: 1, dist: { foot: 0, chariot: 0 }, earned: 0, arrived: false, ex: null, pending: null, questId: opts.questId || null, plan: plan ? { items: plan.items } : null };
    if (plan) plan.items.forEach(i => { if (i.wid) S.deck = S.deck.filter(x => x !== i.wid); });
    S.run = run; planned = null;
    let note = "Session started " + MODE_NAME[mode] + ". GPS accuracy ±" + Math.round(p.acc) + " m.";
    if (q && dist(p, q) <= reach(p)) { arrive(run, q, true); note += " You are already at " + q.name + "."; }
    else if (q) note += " " + fmt(dist(p, q)) + " to " + q.name + " in a straight line.";
    save(); render(); msg(note);
  } catch (e) { msg(e.message); }
  busy = false;
}

function afterPoint(r, p, finish, out) {
  const q = r.destId ? questById(r.destId) : null;
  if (q && !r.arrived && dist(p, q) <= reach(p)) {
    const n = arrive(r, q, false);
    out.push("You have reached " + q.name + "." + (q.gym ? "" : " +" + ARRIVE_BONUS + " XP.") + n);
  } else if (q && !r.arrived) out.push(fmt(dist(p, q)) + " to " + q.name + ".");
  if (finish) { closeRun(out); return; }
  save(); render(); msg(out.join(" "));
}

function closeRun(out) {
  const r = S.run, q = r.destId ? questById(r.destId) : null, parts = [];
  if (r.dist.foot > 0) parts.push(fmt(r.dist.foot) + " on foot");
  if (r.dist.chariot > 0) parts.push(fmt(r.dist.chariot) + " by chariot");
  let line = new Date().toLocaleDateString() + ": " + (parts.length ? parts.join(", ") : "no distance logged");
  if (q) line += r.arrived ? "; reached " + q.name : "; did not reach " + q.name;
  if (r.ex) line += r.ex.state === "done" ? "; exercise done (+" + r.ex.gained + " XP)" : "; exercise not done";
  line += ". Total +" + Math.round(r.earned) + " XP.";
  S.log.push(line); S.run = null;
  let qnote = "";
  const qq = r.questId ? questAny(r.questId) : null;
  if (qq) {
    const need = qmin(qq.level);
    if (r.arrived && r.earned >= need) { completeQuest(qq); qnote = " Quest complete: " + qq.title + "."; }
    else qnote = " " + qq.title + " is not complete. It needs a visit to the hub and " + need + " XP in one session; you earned " + Math.round(r.earned) + (r.arrived ? "" : " and did not reach the hub") + ".";
  }
  save(); render();
  msg((out && out.length ? out.join(" ") + " " : "") + "Session finished. +" + Math.round(r.earned) + " XP in total." + qnote);
}

function renderSession() {
  const r = S.run, box = $("#sessionBox");
  $("#startBox").hidden = !!r; box.hidden = !r;
  if (!r) return;
  const q = r.destId ? questById(r.destId) : null;
  const qq = r.questId ? questAny(r.questId) : null;
  $("#sTitle").textContent = qq ? qq.title : (q ? "To " + q.name : "Free run");
  $("#sQuest").hidden = !qq;
  $("#sQuest").innerHTML = qq ? "<div class=\"small\">" + rich(sub(qq.summons)) + "</div><p><strong>Quest goal:</strong> reach " + (q ? esc(q.name) : "the hub") + " and earn " + qmin(qq.level) + " XP this session (" + Math.round(r.earned) + " so far).</p>" : "";
  const bits = [];
  if (r.dist.foot > 0 || r.mode === "foot") bits.push(fmt(r.dist.foot) + " on foot");
  if (r.dist.chariot > 0 || r.mode === "chariot") bits.push(fmt(r.dist.chariot) + " by chariot");
  $("#sInfo").textContent = "Now moving " + MODE_NAME[r.mode] + ". Logged so far: " + bits.join(", ") + ". " + Math.round(r.earned) + " XP this session.";
  const rem = q && !r.arrived ? " " + fmt(dist(r.last, q)) + " from the destination at your last point." : "";
  $("#sSub").textContent = "Started " + new Date(r.t).toLocaleTimeString() + ". Last point ±" + Math.round(r.last.acc) + " m." + (r.arrived ? " Destination reached." : rem);

  const pb = $("#pendingBox");
  if (r.pending) {
    pb.hidden = false;
    pb.innerHTML = "<h3>Check this leg</h3><p>The last leg was " + fmt(r.pending.d) + " at about " + Math.round(r.pending.v * 3.6) + " km/h, which is fast " + MODE_NAME[r.pending.mode] + ". Pay it, or discard it if you were in a vehicle?</p><div class=\"row\"><button data-act=\"accept\">Pay it</button><button class=\"ghost\" data-act=\"discard\">Discard it</button></div>";
  } else { pb.hidden = true; pb.innerHTML = ""; }

  const eb = $("#exBox");
  if (r.ex && r.ex.state === "offered" && !r.pending) {
    const tot = r.ex.items.reduce((s, i) => s + i.xp, 0);
    eb.hidden = false;
    eb.innerHTML = (qq ? rich(sub(qq.arrival)) : "") + "<h3>Exercise</h3><ul>" + r.ex.items.map(i => "<li>" + esc(i.text) + " (" + i.xp + " XP)</li>").join("") + "</ul><div class=\"row\"><button data-act=\"exdone\">Done, +" + tot + " XP</button><button class=\"ghost\" data-act=\"exskip\">Skip</button></div>";
  } else if (r.ex && !r.pending) {
    eb.hidden = false;
    eb.innerHTML = "<p class=\"small\">" + (r.ex.state === "done" ? "Exercise done (+" + r.ex.gained + " XP)." : "Exercise skipped.") + "</p>";
  } else { eb.hidden = true; eb.innerHTML = ""; }

  const other = r.mode === "foot" ? "chariot" : "foot";
  $("#sButtons").innerHTML = r.pending ? "" :
    "<button data-act=\"log\">Log position</button><button class=\"ghost\" data-act=\"mode\" data-m=\"" + other + "\">Switch to " + other + "</button><button class=\"ghost\" data-act=\"finish\">Finish</button><button class=\"quiet\" data-act=\"cancel\">Close without final point</button>";
}
````

Drawing the list of places, from `render`:

````js
  $("#radius").value = S.radius;
  $("#list").innerHTML = S.quests.length ? S.quests.map(q => {
    const e = ownEx(q);
    const hubRow = Q ? "<p class=\"small\">Hub for: " + Q.givers.map(g => { const on = (q.hubs || []).some(h => h.toLowerCase() === g.name.toLowerCase()); return "<button class=\"quiet\" aria-pressed=\"" + on + "\" data-act=\"hubtoggle\" data-id=\"" + q.id + "\" data-g=\"" + g.name + "\">" + (on ? "✓ " : "") + g.name + "</button>"; }).join("") + "</p>" : "";
    return "<div class=\"q" + (q.done ? " done" : "") + "\"><div><h3>" + esc(q.name) + (q.gym ? " <span class=\"small\">[gym]</span>" : "") + "</h3><p class=\"small\">" + (e ? esc(e.text) + " (" + e.xp + " XP)" : "No exercise set; a workout is drawn on arrival.") + "</p><p class=\"small\">" + (q.done ? "Reached " + q.done + "×" : "Not reached yet") + (lastFix ? " · " + fmt(dist(lastFix, q)) + " from your last fix" : "") + "</p>" + hubRow + "</div><button class=\"quiet\" data-act=\"delq\" data-id=\"" + q.id + "\" aria-label=\"Remove " + esc(q.name) + "\">Remove</button></div>";
  }).join("") : "<p class=\"small\">No destinations yet. Import a KML file below.</p>";
````

Button taps and the radius setting:

````js
  else if (a === "exdone") exercise(true);
  else if (a === "exskip") exercise(false);
  else if (a === "delq") { S.quests = S.quests.filter(q => q.id !== b.dataset.id); if (S.run && S.run.destId === b.dataset.id) S.run.destId = null; save(); render(); }
$("#radius").addEventListener("change", e => { S.radius = Math.min(500, Math.max(10, Number(e.target.value) || 40)); save(); render(); });
````

## 4. Questgivers

An older quest system from before the mission table. It was already hidden in the game, and its quests could only be finished at a destination, so it came out with the waypoints.

Page section (hidden by the style `#qgBox{display:none}`) and the quest text of a running session:

````html
<section id="qgBox">
  <h2>Questgivers</h2>
  <div id="qgList"></div>
  <details><summary>Progress</summary><div id="qgProgress"></div></details>
</section>
  <div id="sQuest" hidden></div>
````

Levels:

````js
const TITLES = ["Newcomer", "Wanderer", "Pathfinder", "Trailrunner", "Ridgewalker", "Waymaster", "Stormstrider", "Surveyor", "Warden", "Keeper of the Crossing", "Legend of the Long Road"];
const thr = n => 200 * n * (n + 1);
function level(xp) { let n = 0; while (n < 10 && xp >= thr(n + 1)) n++; return n; }

function award(x) {
  const b = level(S.xp); S.xp += x; const a = level(S.xp);
  if (a > b) { for (let l = b + 1; l <= a; l++) S.lvlQueue.push(l); S.lvlSeen = a; }
  return a > b ? " Level up! You are now level " + a + " (" + TITLES[a] + ")." : "";
}

function renderHeader() {
  const l = level(S.xp), lo = thr(l), hi = l < 10 ? thr(l + 1) : null;
  $("#rank").textContent = "Level " + l + " · " + TITLES[l];
  $("#fill").style.width = (hi ? Math.min(100, (S.xp - lo) / (hi - lo) * 100) : 100) + "%";
  $("#xpline").textContent = Math.floor(S.xp) + " XP · " + (hi ? Math.ceil(hi - S.xp) + " to level " + (l + 1) : "top level reached");
}
````

Code:

````js
const qmin = lvl => 30 * (lvl + 1);
const done = id => S.qdone.includes(id);
const rich = t => String(t).split(/\n\s*\n/).map(p => "<p>" + esc(p).replace(/\*([^*]+)\*/g, "<em>$1</em>").replace(/\n/g, "<br>") + "</p>").join("");
const sub = t => String(t).replace(/\{codename\}/g, S.codename || "friend");
const questAny = id => Q && id ? (Q.quests.find(x => x.id === id) || Q.endings.find(x => x.id === id) || null) : null;
const giverOf = id => id === "C" ? { id: "C", name: "The Crew", role: "all six, together" } : Q.givers.find(g => g.id === id);
const qualifies = x => x.level <= level(S.xp) && !done(x.id) && (!x.pre || done(x.pre));
const keysEarned = () => Q ? Q.keys.filter(k => k.requires.every(done)).map(k => k.id) : [];

function threadCounts() { return Q.givers.map(g => { const all = Q.quests.filter(x => x.g === g.id); return { g, n: all.filter(x => done(x.id)).length, of: all.length }; }); }
function endingUnlocked(e) {
  const keys = keysEarned(), has = ids => ids.every(i => keys.includes(i));
  if (e.id === "E1") return level(S.xp) >= 10 && ["L10.1", "S10.1", "B10.1", "I10.1", "M10.1", "V10.1"].some(done);
  if (e.id === "E2") return threadCounts().filter(c => c.n === c.of).length >= 3 && has(["A", "B", "C"]);
  if (e.id === "E3") return Q.quests.every(x => done(x.id)) && has(["A", "B", "C", "D", "E"]);
  return false;
}

function currentOffers() {
  if (!Q) return [];
  const out = []; let changed = false;
  for (const g of Q.givers) {
    let x = questAny(S.offers[g.id]);
    if (!(x && qualifies(x))) {
      const pool = Q.quests.filter(y => y.g === g.id && qualifies(y));
      if (pool.length) {
        const lv = Math.min(...pool.map(y => y.level)), c = pool.filter(y => y.level === lv);
        x = c[Math.floor(Math.random() * c.length)]; S.offers[g.id] = x.id; changed = true;
      } else { x = null; if (S.offers[g.id]) { delete S.offers[g.id]; changed = true; } }
    }
    if (x) out.push({ g: g.id, x });
  }
  for (const e of Q.endings) if (!done(e.id) && endingUnlocked(e)) out.push({ g: "C", x: e });
  if (changed) save();
  return out;
}

function completeQuest(x) {
  if (!done(x.id)) S.qdone.push(x.id);
  S.lastComplete = { id: x.id, title: x.title, text: x.complete, giver: x.g || "C" };
  S.log.push(new Date().toLocaleDateString() + ": quest complete, " + x.title + ".");
  for (const k of Object.keys(S.offers)) if (S.offers[k] === x.id) delete S.offers[k];
}

function hubsFor(gid) {
  if (gid === "C") return S.quests.filter(q => q.hubs && q.hubs.length);
  const n = giverOf(gid).name.toLowerCase();
  return S.quests.filter(q => q.hubs && q.hubs.some(h => h.toLowerCase() === n));
}

function fetchAccFix() { getFix().then(p => { lastFix = p; if (acc) { acc.fix = p; render(); } }).catch(() => {}); }
function qAccept(id) {
  if (S.run) { msg("Finish or close your current session first."); return; }
  acc = { qid: id, step: S.codename ? "hub" : "codename", mode: "foot", hub: "", fix: null };
  render(); if (acc.step === "hub") fetchAccFix();
}
function qCodename() {
  const v = ($("#cn").value || "").trim().slice(0, 24);
  if (!v) { msg("Type a codename first."); return; }
  S.codename = v; save(); acc.step = "hub"; render(); fetchAccFix();
  msg("Codename set: " + v + ".");
}
function qBegin() {
  const hub = $("#qhub") ? $("#qhub").value : "";
  if (!hub) { msg("Pick a hub first."); return; }
  const qid = acc.qid, mode = $("#qmode").value;
  acc = null;
  begin(null, { mode, destId: hub, questId: qid });
}
function qFree() { const id = acc.qid; acc = null; freeDraft.qid = id; $("#mode").value = "freeform"; render(); if ($("#startBox").scrollIntoView) $("#startBox").scrollIntoView(); msg("Enter the calories you burned below."); }

function renderNotices() {
  let h = "";
  if (S.lastComplete) {
    const c = S.lastComplete, g = Q ? giverOf(c.giver) : null;
    h += "<div class=\"card\"><h3>Quest complete: " + esc(c.title) + "</h3>" + (g ? "<p class=\"small\">" + esc(g.name) + "</p>" : "") + rich(sub(c.text)) + "<div class=\"row\"><button class=\"ghost\" data-act=\"dismisscomplete\">Close</button></div></div>";
  }
  if (S.lvlQueue.length) {
    const n = S.lvlQueue[0];
    h += "<div class=\"card\"><h3>Level " + n + " reached</h3>" + (Q ? "<ul>" + Q.givers.map(g => "<li><strong>" + esc(g.name) + ":</strong> “" + esc(sub(Q.levelup[g.id][n - 1] || "")) + "”</li>").join("") + "</ul>" : "") + "<div class=\"row\"><button class=\"ghost\" data-act=\"dismisslevel\">Close</button></div></div>";
  }
  $("#notices").innerHTML = h;
}

function renderQuests() {
  const box = $("#qgList"), prog = $("#qgProgress");
  if (!Q) { box.innerHTML = qFail ? "<p class=\"small warn\">Could not load the quest data. Reload once while online.</p>" : "<p class=\"small\">Loading quest data…</p>"; prog.innerHTML = ""; return; }
  const lvl = level(S.xp);
  if (lvl < 1) box.innerHTML = "<p class=\"small\">The givers will find you at level 1, which begins at 400 XP. You have " + Math.floor(S.xp) + ".</p>";
  else {
    const offers = currentOffers(), by = {}; offers.forEach(o => { (by[o.g] = by[o.g] || []).push(o.x); });
    box.innerHTML = Q.givers.concat([giverOf("C")]).map(g => {
      const xs = by[g.id] || [];
      if (g.id === "C" && !xs.length) return "";
      let inner = "";
      if (!xs.length) {
        const rest = Q.quests.filter(x => x.g === g.id && !done(x.id) && (!x.pre || done(x.pre)));
        inner = rest.length ? "<p class=\"small\">Nothing new for you until level " + Math.min(...rest.map(x => x.level)) + ".</p>" : "<p class=\"small\">All of " + esc(g.name) + "’s work is done.</p>";
      } else inner = xs.map(x => offerHtml(g, x)).join("");
      return "<div class=\"card\"><h3>" + esc(g.name) + "</h3><p class=\"small\">" + esc(g.role) + "</p>" + inner + "</div>";
    }).join("");
  }
  const keys = keysEarned();
  prog.innerHTML = "<ul>" + threadCounts().map(c => "<li>" + esc(c.g.name) + ": " + c.n + " of " + c.of + "</li>").join("") + "</ul><p class=\"small\">Witness keys earned: " + (keys.length ? keys.join(", ") : "none yet") + ". Quests done: " + S.qdone.length + " of " + (Q.quests.length + Q.endings.length) + ".</p>" + (S.codename ? "<p class=\"small\">Codename: " + esc(S.codename) + "</p>" : "");
}

function offerHtml(g, x) {
  const min = qmin(x.level), km = (min / 70).toFixed(1);
  let h = "<h3 style=\"margin-top:.6rem\">" + esc(x.title) + "</h3>" + (x.medium ? "<p class=\"small\"><em>" + esc(x.medium) + "</em></p>" : "") + rich(sub(x.summons)) + "<p class=\"small\">Needs a session worth " + min + " XP (about " + km + " km on foot) that reaches one of the hub places you set for " + esc(g.name) + ".</p>";
  if (acc && acc.qid === x.id) {
    if (acc.step === "codename") {
      h += "<label for=\"cn\">Pick a codename</label><input type=\"text\" id=\"cn\" maxlength=\"24\" autocomplete=\"off\"><p class=\"small\">It stays on this phone and is used in the quest text.</p><div class=\"row\"><button data-act=\"qcodename\">Use this codename</button><button class=\"ghost\" data-act=\"qcancel\">Cancel</button></div>";
    } else {
      const hubs = hubsFor(g.id);
      if (!hubs.length) h += "<p class=\"small warn\">You have not set a hub for " + esc(g.name) + " yet. Under Destinations, tap " + esc(g.name) + " beside a place to make it a hub, or tag a KML placemark with [hub:" + esc(g.id === "C" ? "Latch" : g.name) + "].</p>";
      else {
        if (!acc.hub || !hubs.some(q => q.id === acc.hub)) acc.hub = hubs[0].id;
        h += "<label for=\"qmode\">How are you moving?</label><select id=\"qmode\"><option value=\"foot\"" + (acc.mode === "foot" ? " selected" : "") + ">On foot</option><option value=\"chariot\"" + (acc.mode === "chariot" ? " selected" : "") + ">Chariot (bike)</option></select>" +
          "<label for=\"qhub\">Which hub?</label><select id=\"qhub\">" + hubs.map(q => { let lab = q.name; if (acc.fix) { const r = rowFor(q, acc.fix, acc.mode), est = Math.round(r.base); lab += " (" + fmt(r.d) + ", about " + est + " XP round trip" + (est >= min ? "" : ", needs extra") + ")"; } return "<option value=\"" + q.id + "\"" + (q.id === acc.hub ? " selected" : "") + ">" + esc(lab) + "</option>"; }).join("") + "</select>" +
          (acc.fix ? "" : "<p class=\"small\">Distances appear once GPS finds you.</p>");
      }
      h += "<div class=\"row\">" + (hubs.length ? "<button data-act=\"qbegin\">Begin quest</button>" : "") + "<button class=\"ghost\" data-act=\"qfree\">Do it as a freeform workout</button><button class=\"quiet\" data-act=\"qcancel\">Cancel</button></div>";
    }
  } else h += "<div class=\"row\"><button data-act=\"qaccept\" data-id=\"" + x.id + "\">Accept</button></div>";
  return h;
}
````

The freeform workout functions as they were, with quests in them:

````js
function renderFree() {
  const box = $("#freeBox");
  if (freeConfirm) {
    const x = freeConfirm.qid ? questAny(freeConfirm.qid) : null;
    box.innerHTML = "<div class=\"card\"><h3>Confirm workout</h3><p>Credit <strong>" + freeConfirm.kcal + " XP</strong> for " + freeConfirm.kcal + " calories burned?</p>" +
      (x ? "<h3>" + esc(x.title) + "</h3>" + rich(sub(x.arrival)) + "<p class=\"small\">This quest needs " + qmin(x.level) + " XP. " + (freeConfirm.kcal >= qmin(x.level) ? "Your workout meets it." : "Your workout falls short, so the quest would stay open.") + "</p>" : "") +
      "<div class=\"row\"><button data-act=\"freeconfirm\">Yes, I did this</button><button class=\"ghost\" data-act=\"freecancel\">Back</button></div></div>";
    return;
  }
  const offers = currentOffers();
  box.innerHTML = "<p class=\"small\">Log a workout you already did. Calories burned count 1 to 1 as XP, and no GPS is used.</p>" +
    "<label for=\"kcal\">Calories burned</label><input type=\"number\" id=\"kcal\" min=\"1\" max=\"5000\" inputmode=\"numeric\" value=\"" + esc(freeDraft.kcal) + "\">" +
    "<label for=\"freeQuest\">Apply it to a quest (optional)</label><select id=\"freeQuest\"><option value=\"\">No quest</option>" +
    offers.map(o => "<option value=\"" + o.x.id + "\">" + esc(giverOf(o.g).name + ": " + o.x.title) + " (needs " + qmin(o.x.level) + " XP)</option>").join("") + "</select>" +
    "<div class=\"row\"><button data-act=\"freereview\">Review</button></div>";
  $("#freeQuest").value = offers.some(o => o.x.id === freeDraft.qid) ? freeDraft.qid : "";
}

function freeReview() {
  const k = Math.round(parseFloat($("#kcal").value));
  if (!(k >= 1 && k <= 5000)) { msg("Enter calories burned, between 1 and 5000."); return; }
  freeConfirm = { kcal: k, qid: $("#freeQuest").value || "" }; render(); msg("");
}

function freeDo() {
  const { kcal, qid } = freeConfirm; freeConfirm = null; freeDraft = { kcal: "", qid: "" };
  const x = qid ? questAny(qid) : null;
  const note = award(kcal);
  S.log.push(new Date().toLocaleDateString() + ": freeform workout, " + kcal + " kcal. +" + kcal + " XP.");
  let t = "Workout logged. +" + kcal + " XP." + note;
  if (x) {
    if (kcal >= qmin(x.level)) { completeQuest(x); t += " Quest complete: " + x.title + "."; }
    else t += " That is short of the " + qmin(x.level) + " XP " + x.title + " needs, so the quest stays open.";
  }
  save(); render(); msg(t);
}
````

Button taps:

````js
  else if (a === "qaccept") qAccept(b.dataset.id);
  else if (a === "qcancel") { acc = null; render(); }
  else if (a === "qcodename") qCodename();
  else if (a === "qbegin") qBegin();
  else if (a === "qfree") qFree();
  else if (a === "dismisscomplete") { S.lastComplete = null; save(); render(); }
  else if (a === "dismisslevel") { S.lvlQueue.shift(); save(); render(); }
  else if (a === "hubtoggle") {
    const q = S.quests.find(x => x.id === b.dataset.id); if (!q) return;
    q.hubs = q.hubs || []; const n = b.dataset.g.toLowerCase(), i = q.hubs.findIndex(h => h.toLowerCase() === n);
    if (i >= 0) q.hubs.splice(i, 1); else q.hubs.push(b.dataset.g);
    save(); render();
  }
````

## 5. Starting data

The save fields these features used. Saves made before the removal still hold them.


````js
const fresh = () => ({ v: 2, quests: [], pool: [], deck: [], xp: 0, log: [], run: null, drawn: null, radius: 40, seeded: false, codename: null, qdone: [], offers: {}, lvlQueue: [], lvlSeen: null, lastComplete: null });
````
