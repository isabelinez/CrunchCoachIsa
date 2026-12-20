<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover"/>
<meta name="theme-color" content="#0A0A0A"/>
<meta name="apple-mobile-web-app-capable" content="yes"/>
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent"/>
<title>CoachOS</title>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@400;500;600;700;800&display=swap"/>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script>
<style>
:root {
  --black: #0A0A0A; --dark: #111; --card: #161616; --card2: #1c1c1c; --line: #2a2a2a;
  --orange: #FF6B00; --orange-dim: rgba(255,107,0,0.12); --white: #fff; --light: #EFEFEF; --grey: #8a8a8a; --grey2: #555;
  --green: #22c55e; --red: #ef4444; --blue: #4da3ff; --purple: #c084fc;
  --safe-b: env(safe-area-inset-bottom, 0px);
}
* { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
html, body { background: var(--black); color: var(--white); font-family: 'Inter', system-ui, sans-serif; -webkit-font-smoothing: antialiased; }
body { min-height: 100vh; min-height: 100dvh; }
button, input, select, textarea { font-family: inherit; font-size: 16px; }
button { cursor: pointer; }
:focus-visible { outline: 2px solid var(--orange); outline-offset: 2px; }
.hidden { display: none !important; }

/* ── top bar ── */
.top { position: sticky; top: 0; z-index: 50; background: var(--dark); border-bottom: 2px solid var(--orange); padding: calc(env(safe-area-inset-top, 0px) + 10px) 16px 10px; display: flex; align-items: center; gap: 10px; }
.logo { font-family: 'Bebas Neue', sans-serif; font-size: 1.7rem; letter-spacing: 3px; line-height: 1; }
.logo span { color: var(--orange); }
.top .who { margin-left: auto; font-size: 0.7rem; color: var(--grey); font-weight: 600; text-align: right; line-height: 1.3; }
.badge { display: inline-flex; align-items: center; gap: 5px; font-size: 0.62rem; font-weight: 800; letter-spacing: 1px; text-transform: uppercase; color: var(--grey); }
.dot { width: 7px; height: 7px; border-radius: 50%; background: var(--grey2); }
.dot.ok { background: var(--green); } .dot.busy { background: var(--orange); animation: pulse 1s infinite; } .dot.bad { background: var(--red); }
@keyframes pulse { 50% { opacity: 0.35; } }

/* ── layout ── */
main { max-width: 640px; margin: 0 auto; padding: 18px 16px calc(96px + var(--safe-b)); }
.eyebrow { font-size: 0.65rem; font-weight: 800; letter-spacing: 3px; text-transform: uppercase; color: var(--orange); }
h1 { font-family: 'Bebas Neue', sans-serif; font-weight: 400; font-size: 2.6rem; letter-spacing: 2px; line-height: 1; margin: 4px 0 14px; }
h2 { font-family: 'Bebas Neue', sans-serif; font-weight: 400; font-size: 1.5rem; letter-spacing: 1.5px; margin: 22px 0 10px; }
p.muted, .muted { color: var(--grey); font-size: 0.85rem; line-height: 1.5; }
.card { background: var(--card); border: 1px solid var(--line); border-radius: 12px; padding: 14px; margin-bottom: 10px; }

/* ── forms ── */
label.f { display: block; font-size: 0.7rem; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; color: var(--grey); margin: 12px 0 6px; }
input.in, select.in, textarea.in { width: 100%; background: var(--dark); border: 1px solid #333; border-radius: 8px; color: var(--white); padding: 12px; min-height: 46px; }
input.in:focus, select.in:focus, textarea.in:focus { border-color: var(--orange); outline: none; }
.row { display: flex; gap: 8px; align-items: center; }
.row > .grow { flex: 1; min-width: 0; }
.btn { display: inline-flex; align-items: center; justify-content: center; gap: 6px; min-height: 46px; padding: 0 18px; border-radius: 8px; border: none; background: var(--orange); color: var(--black); font-weight: 800; font-size: 0.85rem; letter-spacing: 1px; text-transform: uppercase; }
.btn.block { width: 100%; }
.btn.ghost { background: transparent; color: var(--light); border: 1px solid #333; }
.btn.small { min-height: 36px; padding: 0 12px; font-size: 0.68rem; }
.btn.danger { background: transparent; color: var(--red); border: 1px solid rgba(239,68,68,0.45); }
.btn:disabled { opacity: 0.5; cursor: default; }
.msg { font-size: 0.82rem; margin-top: 10px; line-height: 1.45; min-height: 1em; }
.msg.err { color: var(--red); } .msg.ok { color: var(--green); }

/* ── login ── */
.login { min-height: 100vh; min-height: 100dvh; display: flex; flex-direction: column; justify-content: center; max-width: 420px; margin: 0 auto; padding: 24px 20px calc(24px + var(--safe-b)); }
.login .logo { font-size: 3.2rem; margin-bottom: 6px; }

/* ── bottom nav ── */
nav.tabs { position: fixed; left: 0; right: 0; bottom: 0; z-index: 60; background: var(--dark); border-top: 1px solid var(--line); display: flex; padding-bottom: var(--safe-b); }
nav.tabs button { flex: 1; background: none; border: none; color: var(--grey); padding: 10px 4px 12px; display: flex; flex-direction: column; align-items: center; gap: 3px; font-size: 0.62rem; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; min-height: 58px; }
nav.tabs button .ic { font-size: 1.25rem; line-height: 1; filter: grayscale(1); opacity: 0.7; }
nav.tabs button.on { color: var(--orange); }
nav.tabs button.on .ic { filter: none; opacity: 1; }

/* ── client list ── */
.client { display: flex; align-items: center; gap: 12px; }
.avatar { width: 42px; height: 42px; border-radius: 50%; background: var(--orange-dim); border: 1px solid rgba(255,107,0,0.35); color: var(--orange); display: flex; align-items: center; justify-content: center; font-weight: 800; flex-shrink: 0; }
.client .name { font-weight: 700; font-size: 0.95rem; }
.client .email { font-size: 0.75rem; color: var(--grey); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.chip { font-size: 0.58rem; font-weight: 800; letter-spacing: 1px; text-transform: uppercase; padding: 3px 7px; border-radius: 4px; }
.chip.on { color: var(--green); background: rgba(34,197,94,0.1); } .chip.off { color: var(--grey); background: #222; }
.client-actions { display: flex; gap: 8px; margin-top: 12px; flex-wrap: wrap; }
.empty { text-align: center; padding: 28px 12px; color: var(--grey); font-size: 0.85rem; line-height: 1.5; }

/* ── bottom sheet ── */
.shade { position: fixed; inset: 0; background: rgba(0,0,0,0.6); z-index: 90; }
.sheet { position: fixed; left: 0; right: 0; bottom: 0; z-index: 100; background: var(--card); border-top: 3px solid var(--orange); border-radius: 16px 16px 0 0; max-height: 92vh; max-height: 92dvh; overflow-y: auto; padding: 18px 16px calc(20px + var(--safe-b)); max-width: 640px; margin: 0 auto; }
.sheet .x { position: absolute; top: 10px; right: 10px; width: 40px; height: 40px; border-radius: 50%; border: 1px solid #333; background: var(--dark); color: var(--light); font-size: 1.1rem; }
.share { background: var(--dark); border: 1px dashed #444; border-radius: 8px; padding: 12px; font-size: 0.82rem; line-height: 1.55; white-space: pre-wrap; word-break: break-word; margin-top: 10px; }
.soon { border: 1px dashed #333; background: transparent; }
.soon b { color: var(--light); }
</style>
</head>
<body>

<!-- ═════════ LOGIN ═════════ -->
<section id="loginView" class="login hidden">
  <div class="logo">COACH<span>OS</span></div>
  <p class="muted" style="margin-bottom:18px;">Sign in with the email and password your coach gave you.</p>
  <form id="loginForm" autocomplete="on">
    <label class="f" for="loginEmail">Email</label>
    <input class="in" id="loginEmail" type="email" autocomplete="username" inputmode="email" required/>
    <label class="f" for="loginPass">Password</label>
    <div class="row">
      <input class="in grow" id="loginPass" type="password" autocomplete="current-password" required/>
      <button type="button" class="btn ghost small" onclick="togglePass('loginPass', this)">Show</button>
    </div>
    <button class="btn block" id="loginBtn" style="margin-top:18px;">Sign in</button>
    <div class="msg err" id="loginMsg"></div>
  </form>
  <p class="muted" style="margin-top:22px;font-size:0.78rem;">Forgot your password? Message your coach and she'll reset it.</p>
</section>

<!-- ═════════ APP ═════════ -->
<div id="appView" class="hidden">
  <header class="top">
    <div class="logo">COACH<span>OS</span></div>
    <div class="who"><div id="whoName"></div><span class="badge"><span class="dot" id="netDot"></span><span id="netText">Online</span></span></div>
  </header>
  <main id="screen"></main>
  <nav class="tabs" id="tabs"></nav>
</div>

<div id="shade" class="shade hidden" onclick="closeSheet()"></div>
<div id="sheet" class="sheet hidden" role="dialog" aria-modal="true"></div>

<script>
/* ════════════════════ SETTINGS — paste your two Supabase values here ════════════════════
   Both are safe to be public. NEVER paste the "secret" or "service_role" key here. */
const SUPABASE_URL = 'https://qcdchwycxalouivojvqp.supabase.co';
const SUPABASE_KEY = 'YOUR-PUBLISHABLE-OR-ANON-KEY';
const COACH_NAME   = 'Coach Isa';

/* ════════════════════ HELPERS ════════════════════ */
const $ = id => document.getElementById(id);
const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
const initials = n => (String(n || '?').trim().split(/\s+/).map(w => w[0]).join('').slice(0, 2) || '?').toUpperCase();
const APP_LINK = location.origin + location.pathname;
function togglePass(id, btn) { const el = $(id); el.type = el.type === 'password' ? 'text' : 'password'; btn.textContent = el.type === 'password' ? 'Show' : 'Hide'; }
function makePassword() {
  const words = ['Lift', 'Squat', 'Glute', 'Power', 'Strong', 'Tempo', 'Lunge', 'Press', 'Sweat', 'Grind'];
  const a = new Uint32Array(3); crypto.getRandomValues(a);
  return words[a[0] % words.length] + words[a[1] % words.length] + (1000 + a[2] % 9000);
}
function setNet(state, text) { const d = $('netDot'); if (!d) return; d.className = 'dot ' + state; $('netText').textContent = text; }
window.addEventListener('online', () => setNet('ok', 'Online'));
window.addEventListener('offline', () => setNet('bad', 'Offline'));

/* ════════════════════ SUPABASE ════════════════════ */
const CONFIGURED = !/YOUR-/.test(SUPABASE_URL + SUPABASE_KEY);
const sb = CONFIGURED && window.supabase ? window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY, {
  auth: { persistSession: true, autoRefreshToken: true, detectSessionInUrl: false }
}) : null;
let ME = null;            // { id, email, full_name, role, active }
let TAB = null;

async function callCoachAdmin(body) {
  const { data, error } = await sb.functions.invoke('coach-admin', { body });
  if (error) {
    let msg = error.message;
    try { const j = await error.context.json(); if (j && j.error) msg = j.error; } catch (e) {}
    throw new Error(msg);
  }
  if (data && data.error) throw new Error(data.error);
  return data;
}

/* ════════════════════ LOGIN / LOGOUT ════════════════════ */
$('loginForm').addEventListener('submit', async e => {
  e.preventDefault();
  const btn = $('loginBtn'), msg = $('loginMsg');
  msg.textContent = '';
  if (!sb) { msg.textContent = 'The app isn\'t connected to the database yet (coach: paste your Supabase URL and key).'; return; }
  btn.disabled = true; btn.textContent = 'Signing in…';
  const { error } = await sb.auth.signInWithPassword({ email: $('loginEmail').value.trim(), password: $('loginPass').value });
  btn.disabled = false; btn.textContent = 'Sign in';
  if (error) {
    msg.textContent = /invalid/i.test(error.message) ? 'Email or password doesn\'t match. Try again, or ask your coach to reset it.'
      : /banned|disabled/i.test(error.message) ? 'This account is turned off. Message your coach.'
      : navigator.onLine === false ? 'You\'re offline. Connect and try again.' : error.message;
    return;
  }
  $('loginPass').value = '';
  await boot();
});
async function signOut() { closeSheet(); try { await sb.auth.signOut(); } catch (e) {} ME = null; showLogin(); }
function showLogin(note) {
  $('appView').classList.add('hidden'); $('loginView').classList.remove('hidden');
  $('loginMsg').textContent = note || '';
}

/* ════════════════════ START-UP ════════════════════ */
async function boot() {
  if (!sb) { showLogin(); $('loginMsg').textContent = window.supabase ? '' : 'Couldn\'t load. Check your connection and refresh.'; return; }
  const { data: { session } } = await sb.auth.getSession();
  if (!session) return showLogin();
  const { data: prof, error } = await sb.from('profiles').select('id, email, full_name, role, active').eq('id', session.user.id).single();
  if (error || !prof) {
    if (navigator.onLine === false) { setNet('bad', 'Offline'); }
    return showLogin(error ? 'Couldn\'t load your account. Try again.' : 'Account not set up yet. Message your coach.');
  }
  if (!prof.active) { await sb.auth.signOut(); return showLogin('This account is turned off. Message your coach.'); }
  ME = prof;
  $('loginView').classList.add('hidden'); $('appView').classList.remove('hidden');
  $('whoName').textContent = (ME.full_name || ME.email) + (ME.role === 'coach' ? ' · Coach' : '');
  setNet(navigator.onLine === false ? 'bad' : 'ok', navigator.onLine === false ? 'Offline' : 'Online');
  buildTabs();
  go(ME.role === 'coach' ? 'clients' : 'home');
}
if (sb) sb.auth.onAuthStateChange((evt) => { if (evt === 'SIGNED_OUT' && ME) { ME = null; showLogin(); } });

/* ════════════════════ TABS ════════════════════ */
const TABS = {
  coach:  [['clients', '👥', 'Clients'], ['library', '📚', 'Library'], ['programs', '🗂️', 'Programs'], ['account', '⚙️', 'Account']],
  client: [['home', '🏠', 'Home'], ['calendar', '📅', 'Calendar'], ['food', '🍽️', 'Food'], ['account', '⚙️', 'Account']]
};
function buildTabs() {
  $('tabs').innerHTML = TABS[ME.role].map(([id, ic, label]) =>
    '<button data-tab="' + id + '" onclick="go(\'' + id + '\')"><span class="ic">' + ic + '</span>' + label + '</button>').join('');
}
function go(tab) {
  TAB = tab;
  document.querySelectorAll('#tabs button').forEach(b => b.classList.toggle('on', b.dataset.tab === tab));
  window.scrollTo(0, 0);
  (SCREENS[tab] || SCREENS.soon)(tab);
}
const SCREENS = {
  clients: renderClients,
  account: renderAccount,
  home: renderClientHome,
  soon: tab => {
    const what = { library: 'Exercise library', programs: 'Program templates', calendar: 'Your calendar', food: 'Food log' }[tab] || 'This';
    $('screen').innerHTML = '<div class="eyebrow">Coming next</div><h1>' + esc(what) + '</h1><div class="card soon"><p class="muted"><b>' + esc(what) + '</b> is being built. It\'ll show up here automatically.</p></div>';
  }
};

/* ════════════════════ COACH · CLIENTS ════════════════════ */
let CLIENTS = [];
async function renderClients() {
  const s = $('screen');
  s.innerHTML = '<div class="eyebrow">' + esc(COACH_NAME) + '</div><h1>Clients</h1>' +
    '<button class="btn block" onclick="openAddClient()">+ Add client</button>' +
    '<div id="clientList" style="margin-top:14px;">' + (CLIENTS.length ? '' : '<div class="empty">Loading…</div>') + '</div>';
  if (CLIENTS.length) paintClients();
  setNet('busy', 'Loading');
  const { data, error } = await sb.from('profiles').select('id, email, full_name, role, active, created_at').eq('role', 'client').order('full_name');
  if (error) { setNet('bad', 'Offline'); if (!CLIENTS.length) $('clientList').innerHTML = '<div class="empty">Couldn\'t load clients. Pull down or tap Clients to retry.</div>'; return; }
  setNet('ok', 'Online');
  CLIENTS = data; if (TAB === 'clients') paintClients();
}
function paintClients() {
  const list = $('clientList'); if (!list) return;
  if (!CLIENTS.length) { list.innerHTML = '<div class="empty">No clients yet.<br>Tap <b>+ Add client</b> to create their login.</div>'; return; }
  const on = CLIENTS.filter(c => c.active).length;
  list.innerHTML = '<p class="muted" style="margin-bottom:8px;">' + on + ' active · ' + (CLIENTS.length - on) + ' turned off</p>' +
    CLIENTS.map(c => '<div class="card">' +
      '<div class="client"><div class="avatar">' + esc(initials(c.full_name || c.email)) + '</div>' +
      '<div class="grow" style="min-width:0;flex:1;"><div class="name">' + esc(c.full_name || '(no name)') + '</div><div class="email">' + esc(c.email) + '</div></div>' +
      '<span class="chip ' + (c.active ? 'on' : 'off') + '">' + (c.active ? 'Active' : 'Off') + '</span></div>' +
      '<div class="client-actions">' +
        '<button class="btn ghost small" onclick="openResetPassword(\'' + c.id + '\')">Reset password</button>' +
        '<button class="btn ' + (c.active ? 'danger' : 'ghost') + ' small" onclick="toggleClient(\'' + c.id + '\', ' + !c.active + ', this)">' + (c.active ? 'Turn off' : 'Turn on') + '</button>' +
      '</div></div>').join('');
}

/* sheets */
function openSheet(html) { $('sheet').innerHTML = '<button class="x" onclick="closeSheet()" aria-label="Close">✕</button>' + html; $('sheet').classList.remove('hidden'); $('shade').classList.remove('hidden'); }
function closeSheet() { $('sheet').classList.add('hidden'); $('shade').classList.add('hidden'); $('sheet').innerHTML = ''; }

function openAddClient() {
  openSheet('<div class="eyebrow">New client</div><h2 style="margin-top:4px;">Create their login</h2>' +
    '<form id="addForm" autocomplete="off">' +
    '<label class="f" for="acName">Full name</label><input class="in" id="acName" required autocomplete="off"/>' +
    '<label class="f" for="acEmail">Email</label><input class="in" id="acEmail" type="email" inputmode="email" required autocomplete="off"/>' +
    '<label class="f" for="acPass">Temporary password</label>' +
    '<div class="row"><input class="in grow" id="acPass" required minlength="8" value="' + makePassword() + '" autocomplete="off"/>' +
    '<button type="button" class="btn ghost small" onclick="$(\'acPass\').value = makePassword()">New</button></div>' +
    '<p class="muted" style="font-size:0.75rem;margin-top:6px;">They can change it later under Account.</p>' +
    '<button class="btn block" id="acBtn" style="margin-top:16px;">Create login</button><div class="msg err" id="acMsg"></div></form>');
  $('addForm').addEventListener('submit', async e => {
    e.preventDefault();
    const btn = $('acBtn'), name = $('acName').value.trim(), email = $('acEmail').value.trim(), pass = $('acPass').value;
    btn.disabled = true; btn.textContent = 'Creating…'; $('acMsg').textContent = '';
    try {
      await callCoachAdmin({ action: 'create', full_name: name, email, password: pass });
      showShareText(name, email, pass, 'Login created ✓');
      renderClients();
    } catch (err) { $('acMsg').textContent = err.message; btn.disabled = false; btn.textContent = 'Create login'; }
  });
}
function showShareText(name, email, pass, title) {
  const text = 'Hi ' + name.split(' ')[0] + '! Here\'s your training app:\n' + APP_LINK + '\n\nEmail: ' + email + '\nPassword: ' + pass +
    '\n\nTip: open the link on your phone, then tap Share → "Add to Home Screen" so it works like an app. You can change your password under Account.';
  openSheet('<div class="eyebrow" style="color:var(--green);">' + esc(title) + '</div><h2 style="margin-top:4px;">Send this to ' + esc(name.split(' ')[0]) + '</h2>' +
    '<div class="share" id="shareText">' + esc(text) + '</div>' +
    '<div class="row" style="margin-top:12px;"><button class="btn grow" id="copyBtn">Copy message</button>' +
    (navigator.share ? '<button class="btn ghost" id="shareBtn">Share…</button>' : '') + '</div>' +
    '<p class="muted" style="font-size:0.75rem;margin-top:10px;">For their privacy, text it to them directly — don\'t post it in a group chat.</p>');
  $('copyBtn').onclick = async () => { try { await navigator.clipboard.writeText(text); $('copyBtn').textContent = 'Copied ✓'; } catch (e) { $('copyBtn').textContent = 'Press and hold the text to copy'; } };
  if ($('shareBtn')) $('shareBtn').onclick = () => navigator.share({ text }).catch(() => {});
}
function openResetPassword(id) {
  const c = CLIENTS.find(x => x.id === id); if (!c) return;
  openSheet('<div class="eyebrow">Reset password</div><h2 style="margin-top:4px;">' + esc(c.full_name || c.email) + '</h2>' +
    '<form id="rpForm"><label class="f" for="rpPass">New temporary password</label>' +
    '<div class="row"><input class="in grow" id="rpPass" required minlength="8" value="' + makePassword() + '" autocomplete="off"/>' +
    '<button type="button" class="btn ghost small" onclick="$(\'rpPass\').value = makePassword()">New</button></div>' +
    '<button class="btn block" id="rpBtn" style="margin-top:16px;">Set password</button><div class="msg err" id="rpMsg"></div></form>');
  $('rpForm').addEventListener('submit', async e => {
    e.preventDefault();
    const btn = $('rpBtn'), pass = $('rpPass').value;
    btn.disabled = true; btn.textContent = 'Saving…'; $('rpMsg').textContent = '';
    try { await callCoachAdmin({ action: 'set_password', id, password: pass }); showShareText(c.full_name || c.email, c.email, pass, 'Password reset ✓'); }
    catch (err) { $('rpMsg').textContent = err.message; btn.disabled = false; btn.textContent = 'Set password'; }
  });
}
async function toggleClient(id, active, btn) {
  const c = CLIENTS.find(x => x.id === id);
  if (!active && !confirm('Turn off ' + (c.full_name || c.email) + '? They won\'t be able to sign in. Their data is kept and you can turn them back on anytime.')) return;
  btn.disabled = true; btn.textContent = '…';
  try { await callCoachAdmin({ action: 'set_active', id, active }); c.active = active; paintClients(); }
  catch (err) { alert(err.message); btn.disabled = false; btn.textContent = active ? 'Turn on' : 'Turn off'; }
}

/* ════════════════════ CLIENT · HOME ════════════════════ */
function renderClientHome() {
  const first = (ME.full_name || '').split(' ')[0] || 'there';
  $('screen').innerHTML = '<div class="eyebrow">Welcome back</div><h1>Hey ' + esc(first) + ' 👋</h1>' +
    '<div class="card soon"><p class="muted"><b>Your program, calendar and food log are on the way.</b> ' + esc(COACH_NAME) + ' is setting them up — they\'ll show up here automatically.</p></div>';
}

/* ════════════════════ ACCOUNT (both) ════════════════════ */
function renderAccount() {
  $('screen').innerHTML = '<div class="eyebrow">Account</div><h1>' + esc(ME.full_name || 'Your account') + '</h1>' +
    '<div class="card"><label class="f" style="margin-top:0;">Email</label><div style="font-weight:600;word-break:break-all;">' + esc(ME.email) + '</div>' +
    '<form id="nameForm"><label class="f" for="accName">Name</label><div class="row"><input class="in grow" id="accName" value="' + esc(ME.full_name) + '"/>' +
    '<button class="btn ghost small">Save</button></div><div class="msg" id="nameMsg"></div></form></div>' +
    '<div class="card"><form id="pwForm"><label class="f" style="margin-top:0;" for="accPass">New password</label>' +
    '<div class="row"><input class="in grow" id="accPass" type="password" minlength="8" autocomplete="new-password" required/>' +
    '<button type="button" class="btn ghost small" onclick="togglePass(\'accPass\', this)">Show</button></div>' +
    '<p class="muted" style="font-size:0.75rem;margin-top:6px;">At least 8 characters.</p>' +
    '<button class="btn block" style="margin-top:12px;">Change password</button><div class="msg" id="pwMsg"></div></form></div>' +
    '<button class="btn ghost block" onclick="signOut()" style="margin-top:8px;">Sign out</button>';
  $('nameForm').addEventListener('submit', async e => {
    e.preventDefault(); const name = $('accName').value.trim(), m = $('nameMsg');
    const { error } = await sb.from('profiles').update({ full_name: name }).eq('id', ME.id);
    m.className = 'msg ' + (error ? 'err' : 'ok'); m.textContent = error ? 'Couldn\'t save. Try again.' : 'Saved ✓';
    if (!error) { ME.full_name = name; $('whoName').textContent = name + (ME.role === 'coach' ? ' · Coach' : ''); }
  });
  $('pwForm').addEventListener('submit', async e => {
    e.preventDefault(); const m = $('pwMsg');
    const { error } = await sb.auth.updateUser({ password: $('accPass').value });
    m.className = 'msg ' + (error ? 'err' : 'ok');
    m.textContent = error ? (/different|same/i.test(error.message) ? 'That\'s your current password — pick a new one.' : error.message) : 'Password changed ✓';
    if (!error) $('accPass').value = '';
  });
}

boot();
</script>
</body>
</html>
