index.html
[deepseek_html_20261217_e3f124.html](https://github.com/user-attachments/files/36521077/deepseek_html_20261217_e3f124.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover, user-scalable=no">
<title>MAX Messenger</title>
<meta name="theme-color" content="#1a1a2e">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="MAX">
<meta name="mobile-web-app-capable" content="yes">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='14' fill='%231a1a2e'/%3E%3Crect x='10' y='10' width='44' height='44' rx='12' fill='%236c5ce7'/%3E%3Ctext x='32' y='40' font-family='Arial' font-size='22' font-weight='700' fill='%23fff' text-anchor='middle'%3EM%3C/text%3E%3C/svg%3E">
<link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='96' fill='%231a1a2e'/%3E%3Crect x='96' y='96' width='320' height='320' rx='80' fill='%236c5ce7'/%3E%3Ctext x='256' y='300' font-family='Arial' font-size='140' font-weight='700' fill='%23fff' text-anchor='middle'%3EMAX%3C/text%3E%3C/svg%3E">
<script src="https://unpkg.com/mqtt/dist/mqtt.min.js"></script>
<style>
  * { margin:0; padding:0; box-sizing:border-box; }
  html, body { height:100%; }
  body {
    font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,'Helvetica Neue',Arial,sans-serif;
    background:
      radial-gradient(1200px 800px at 0% 0%, rgba(108,92,231,.18), transparent 55%),
      radial-gradient(900px 600px at 100% 100%, rgba(162,155,254,.14), transparent 55%),
      #0f0f1a;
    color:#fff; height:100vh; height:100dvh;
    display:flex; overflow:hidden;
    padding-top:env(safe-area-inset-top);
    padding-bottom:env(safe-area-inset-bottom);
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
    letter-spacing:.1px;
  }
  ::-webkit-scrollbar { width:8px; height:8px; }
  ::-webkit-scrollbar-track { background:transparent; }
  ::-webkit-scrollbar-thumb { background:#2f2f50; border-radius:8px; }
  ::-webkit-scrollbar-thumb:hover { background:#3a3a60; }

  .sidebar {
    width:320px; background:linear-gradient(180deg,#1b1b33,#171728);
    border-right:1px solid #2a2a40;
    display:flex; flex-direction:column;
    box-shadow:2px 0 20px rgba(0,0,0,.4);
    z-index:2;
  }
  .sidebar-header {
    padding:16px 18px; font-size:22px; font-weight:800;
    background:linear-gradient(135deg,#6c5ce7,#a29bfe,#c4b5fd);
    -webkit-background-clip:text; -webkit-text-fill-color:transparent;
    border-bottom:1px solid #2a2a40;
    display:flex; justify-content:space-between; align-items:center;
    letter-spacing:1px;
    background-color:#1b1b33;
  }
  .sidebar-header #logo { cursor:pointer; user-select:none; transition:transform .15s; }
  .sidebar-header #logo:hover { transform:scale(1.04); }
  .sidebar-header .icon-btn {
    background:#252540; border:none; color:#a29bfe;
    width:36px; height:36px; border-radius:12px; cursor:pointer; font-size:16px;
    transition:background .15s, transform .1s, box-shadow .15s;
    display:flex; align-items:center; justify-content:center;
    box-shadow:0 2px 8px rgba(0,0,0,.3);
  }
  .sidebar-header .icon-btn:hover { background:#2f2f50; box-shadow:0 4px 14px rgba(108,92,231,.3); }
  .sidebar-header .icon-btn:active { transform:scale(.94); }

  .me { padding:14px 16px; font-size:13px; color:#8a8aa0; border-bottom:1px solid #2a2a40; }
  .profile { display:flex; align-items:center; gap:10px; margin-bottom:8px; }
  .avatar {
    width:44px; height:44px; border-radius:50%; display:flex;
    align-items:center; justify-content:center; font-size:20px;
    background:#252540; flex-shrink:0; cursor:pointer; overflow:hidden;
    border:2px solid #2f2f50; transition:border-color .2s, transform .15s, box-shadow .2s;
    position:relative;
  }
  .avatar:hover { border-color:#6c5ce7; transform:scale(1.04); box-shadow:0 0 0 4px rgba(108,92,231,.15); }
  .avatar img { width:100%; height:100%; object-fit:cover; display:block; }
  .avatar.small { width:32px; height:32px; font-size:15px; cursor:default; border:2px solid #2f2f50; }
  .avatar.small.online { border-color:#4ade80; box-shadow:0 0 0 3px rgba(74,222,128,.18); }
  .avatar.small.offline { border-color:#2f2f50; filter:grayscale(.6) brightness(.85); }
  .avatar.small .dot {
    position:absolute; bottom:-1px; right:-1px; width:11px; height:11px;
    border-radius:50%; border:2px solid #1a1a2e;
  }
  .avatar.small.online .dot { background:#4ade80; animation:onlinePulse 2s infinite; }
  .avatar.small.recent .dot { background:#f0b400; }
  .avatar.small.offline .dot { background:#555; }
  @keyframes onlinePulse {
    0%,100% { box-shadow:0 0 0 0 rgba(74,222,128,.6); }
    50% { box-shadow:0 0 0 4px rgba(74,222,128,0); }
  }
  .profile-info { flex:1; min-width:0; }
  .profile-name { font-weight:800; color:#fff; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; font-size:14px; }
  .profile-status { font-size:11px; color:#8a8aa0; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
  .profile-actions { display:flex; gap:6px; }
  .profile-actions button {
    background:#252540; border:none; color:#a29bfe;
    width:34px; height:34px; border-radius:10px; cursor:pointer; font-size:14px;
    transition:background .15s, transform .1s;
  }
  .profile-actions button:hover { background:#2f2f50; }
  .profile-actions button:active { transform:scale(.94); }
  .device-badge { font-size:10px; color:#6a6a80; margin-top:4px; word-break:break-all; font-family:'SF Mono',Consolas,monospace; }

  .profile-edit { margin-top:10px; display:flex; flex-direction:column; gap:6px; }
  .profile-edit input, .profile-edit select {
    background:#252540; border:1px solid transparent; padding:9px 12px;
    border-radius:12px; color:#fff; outline:none; font-size:13px;
    transition:border-color .15s, box-shadow .15s;
  }
  .profile-edit input:focus, .profile-edit select:focus {
    border-color:#6c5ce7; box-shadow:0 0 0 3px rgba(108,92,231,.18);
  }
  .profile-edit .row { display:flex; gap:6px; }
  .profile-edit .row input { flex:1; min-width:0; }
  .profile-edit .row select { width:74px; }
  .profile-edit button {
    background:linear-gradient(135deg,#6c5ce7,#7d6ff0); border:none; color:#fff;
    padding:9px 14px; border-radius:12px; cursor:pointer;
    font-weight:800; font-size:12px; transition:transform .1s, filter .15s;
  }
  .profile-edit button:hover { filter:brightness(1.1); }
  .profile-edit button:active { transform:scale(.97); }
  .profile-edit button.secondary { background:#252540; color:#a29bfe; }
  .profile-edit button.secondary:hover { background:#2f2f50; }
  .photo-row { display:flex; align-items:center; gap:8px; flex-wrap:wrap; }
  .photo-row label {
    background:#252540; color:#a29bfe; padding:8px 12px;
    border-radius:12px; cursor:pointer; font-size:12px; font-weight:800;
    transition:background .15s;
  }
  .photo-row label:hover { background:#2f2f50; }
  .photo-row input[type=file] { display:none; }
  .photo-row button { background:#252540; color:#ff6b6b; }

  .tabs { display:flex; border-bottom:1px solid #2a2a40; background:#171728; }
  .tab {
    flex:1; padding:13px; text-align:center; cursor:pointer; font-size:13px;
    font-weight:800; color:#8a8aa0; border-bottom:2px solid transparent;
    transition:color .15s, border-color .15s, background .15s;
    user-select:none; position:relative;
  }
  .tab:hover { color:#c5c5e0; background:rgba(108,92,231,.06); }
  .tab.active { color:#a29bfe; border-bottom-color:#6c5ce7; background:rgba(108,92,231,.08); }
  .tab.active::after {
    content:''; position:absolute; bottom:-1px; left:20%; right:20%;
    height:2px; background:linear-gradient(90deg,transparent,#6c5ce7,transparent);
  }
  .tab-content { flex:1; overflow-y:auto; display:none; }
  .tab-content.active { display:block; animation:fadeSlide .22s ease; }
  @keyframes fadeSlide { from { opacity:0; transform:translateY(6px); } to { opacity:1; transform:translateY(0); } }

  .chat-item {
    padding:13px 16px; border-bottom:1px solid #23233a; cursor:pointer;
    transition:background .15s, padding-left .15s;
    position:relative;
  }
  .chat-item:hover { background:#252540; padding-left:20px; }
  .chat-item.active {
    background:linear-gradient(90deg, rgba(108,92,231,.22), rgba(108,92,231,.05));
    box-shadow:inset 3px 0 0 #6c5ce7;
  }
  .chat-item .name { font-weight:800; display:flex; align-items:center; gap:6px; font-size:14px; }
  .chat-item .name .voice-badge {
    font-size:10px; background:linear-gradient(135deg,#e74c3c,#c0392b);
    padding:2px 7px; border-radius:6px; font-weight:800; letter-spacing:.3px;
    box-shadow:0 2px 6px rgba(231,76,60,.4);
  }
  .chat-item .last {
    font-size:12px; color:#8a8aa0; margin-top:4px;
    white-space:nowrap; overflow:hidden; text-overflow:ellipsis;
  }

  .people-toolbar {
    padding:10px 14px; font-size:12px; color:#8a8aa0;
    border-bottom:1px solid #2a2a40; display:flex; justify-content:space-between; align-items:center;
    background:#171728;
  }
  .people-toolbar button {
    background:#252540; border:none; color:#a29bfe;
    padding:6px 12px; border-radius:8px; cursor:pointer; font-size:11px;
    font-weight:800; transition:background .15s, transform .1s;
  }
  .people-toolbar button:hover { background:#2f2f50; }
  .people-toolbar button:active { transform:scale(.95); }

  .person-item {
    display:flex; align-items:center; gap:12px; padding:12px 14px;
    border-bottom:1px solid #23233a;
    transition:background .15s;
    animation:fadeSlide .22s ease;
  }
  .person-item:hover { background:#23233f; }
  .person-item .info { flex:1; min-width:0; }
  .person-item .name { font-weight:800; font-size:13px; white-space:nowrap;
                       overflow:hidden; text-overflow:ellipsis; }
  .person-item .status {
    font-size:11px; color:#4ade80; margin-top:2px;
    display:flex; align-items:center; gap:5px;
  }
  .person-item .status.off { color:#8a8aa0; }
  .person-item .status .sdot { width:7px; height:7px; border-radius:50%; background:#4ade80; }
  .person-item .status.off .sdot { background:#666; }
  .person-item .actions { display:flex; gap:5px; }
  .person-item .actions button {
    background:#252540; border:none; color:#a29bfe;
    width:32px; height:32px; border-radius:10px; cursor:pointer; font-size:13px;
    transition:background .15s, transform .1s, box-shadow .15s;
    display:flex; align-items:center; justify-content:center;
  }
  .person-item .actions button:hover { background:#2f2f50; box-shadow:0 3px 10px rgba(108,92,231,.25); }
  .person-item .actions button:active { transform:scale(.9); }
  .person-item .actions button.friend { color:#ffb800; }
  .person-item .actions button.friend.added { color:#4ade80; }

  .main { flex:1; display:flex; flex-direction:column; background:transparent; min-width:0; }
  .chat-header {
    padding:14px 18px; border-bottom:1px solid #2a2a40; font-size:18px;
    font-weight:800; display:flex; justify-content:space-between; align-items:center;
    background:rgba(21,21,42,.85);
    backdrop-filter:blur(10px); -webkit-backdrop-filter:blur(10px);
    z-index:3;
  }
  .chat-header .left { display:flex; align-items:center; gap:10px; min-width:0; }
  .chat-header .left span { white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
  .chat-header .status {
    font-size:12px; color:#4ade80; font-weight:700; flex-shrink:0;
    padding:4px 12px; background:rgba(74,222,128,.14); border-radius:12px;
    display:flex; align-items:center; gap:6px;
  }
  .chat-header .status::before {
    content:''; width:7px; height:7px; border-radius:50%; background:#4ade80;
    animation:onlinePulse 2s infinite;
  }
  .chat-header .status.off { color:#f0b400; background:rgba(240,180,0,.14); }
  .chat-header .status.off::before { background:#f0b400; animation:none; }

  .messages {
    flex:1; overflow-y:auto; padding:18px 20px;
    display:flex; flex-direction:column; gap:10px;
    background-size:cover; background-position:center; background-attachment:local;
    position:relative;
  }
  .messages::before {
    content:''; position:absolute; inset:0;
    background:
      radial-gradient(600px 400px at 20% 10%, rgba(108,92,231,.10), transparent 60%),
      rgba(18,18,31,.55);
    pointer-events:none; z-index:0;
  }
  .messages.has-wallpaper::before { background:rgba(18,18,31,.45); }

  .msg-row { display:flex; gap:8px; align-items:flex-end; position:relative; z-index:1; }
  .msg-row.mine { flex-direction:row-reverse; }
  .msg {
    max-width:70%; padding:11px 15px; border-radius:20px; font-size:14px;
    line-height:1.45; word-wrap:break-word;
    animation:slideIn .24s cubic-bezier(.2,.8,.2,1);
    box-shadow:0 4px 16px rgba(0,0,0,.32);
    position:relative;
  }
  .msg.mine {
    background:linear-gradient(135deg,#6c5ce7,#7d6ff0);
    border-bottom-right-radius:6px;
    box-shadow:0 4px 18px rgba(108,92,231,.42);
  }
  .msg.theirs { background:#252540; border-bottom-left-radius:6px; }
  .msg .sender { font-size:11px; color:#a29bfe; margin-bottom:3px; font-weight:800; }
  .msg-time { font-size:10px; color:rgba(255,255,255,.55); margin-left:6px; white-space:nowrap; }
  .msg img.msg-photo {
    max-width:220px; max-height:220px; border-radius:12px;
    display:block; margin-bottom:4px; cursor:pointer; object-fit:cover;
    transition:transform .2s;
  }
  .msg img.msg-photo:hover { transform:scale(1.03); }
  .msg audio { max-width:220px; display:block; margin-bottom:4px; }
  .msg-invite { font-size:12px; color:#a29bfe; margin-top:4px; }
  .msg-invite button {
    background:#6c5ce7; border:none; color:#fff;
    padding:6px 12px; border-radius:8px; cursor:pointer; font-size:12px; margin-top:6px;
    font-weight:800; transition:filter .15s;
  }
  .msg-invite button:hover { filter:brightness(1.1); }
  @keyframes slideIn {
    from { opacity:0; transform:translateY(12px) scale(.96); }
    to { opacity:1; transform:translateY(0) scale(1); }
  }
  .typing-indicator {
    display:flex; gap:4px; padding:8px 14px; align-self:flex-start;
    background:#252540; border-radius:20px; border-bottom-left-radius:6px;
    position:relative; z-index:1;
    box-shadow:0 4px 14px rgba(0,0,0,.25);
  }
  .typing-indicator span { width:7px; height:7px; background:#a29bfe; border-radius:50%;
    animation:typing 1.2s infinite; }
  .typing-indicator span:nth-child(2) { animation-delay:.2s; }
  .typing-indicator span:nth-child(3) { animation-delay:.4s; }
  @keyframes typing {
    0%,60%,100% { transform:translateY(0); opacity:.4; }
    30% { transform:translateY(-5px); opacity:1; }
  }

  .input-area {
    padding:12px 16px; border-top:1px solid #2a2a40;
    display:flex; gap:8px; align-items:center;
    background:rgba(26,26,46,.85);
    backdrop-filter:blur(10px); -webkit-backdrop-filter:blur(10px);
  }
  .input-area input[type=text] {
    flex:1; background:#252540; border:1px solid transparent; padding:13px 18px;
    border-radius:24px; color:#fff; font-size:16px; outline:none; min-width:0;
    transition:border-color .15s, box-shadow .15s, background .15s;
  }
  .input-area input[type=text]:focus {
    border-color:#6c5ce7; box-shadow:0 0 0 3px rgba(108,92,231,.18); background:#282848;
  }
  .input-area .attach-btn, .input-area .mic-btn {
    background:#252540; border:none; color:#a29bfe; width:46px; height:46px;
    border-radius:50%; cursor:pointer; font-size:18px; flex-shrink:0;
    display:flex; align-items:center; justify-content:center;
    transition:background .15s, transform .1s, box-shadow .15s;
  }
  .input-area .attach-btn:hover, .input-area .mic-btn:hover {
    background:#2f2f50; box-shadow:0 4px 14px rgba(108,92,231,.3);
  }
  .input-area .attach-btn:active, .input-area .mic-btn:active { transform:scale(.9); }
  .input-area .mic-btn.recording { background:#e74c3c; color:#fff; animation:pulse 1s infinite; }
  @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:.5} }
  .input-area button.send {
    background:linear-gradient(135deg,#6c5ce7,#7d6ff0); border:none; color:#fff;
    padding:13px 24px; border-radius:24px; font-weight:800; cursor:pointer; flex-shrink:0;
    transition:transform .1s, filter .15s, box-shadow .15s;
    box-shadow:0 4px 16px rgba(108,92,231,.4);
  }
  .input-area button.send:hover { filter:brightness(1.12); box-shadow:0 6px 22px rgba(108,92,231,.55); }
  .input-area button.send:active { transform:scale(.95); }

  .recording-bar {
    position:fixed; bottom:0; left:0; right:0;
    background:linear-gradient(180deg,#e74c3c,#c0392b);
    padding:14px 20px; display:none; align-items:center; gap:12px;
    z-index:60; color:#fff; font-weight:800;
    box-shadow:0 -6px 24px rgba(0,0,0,.5);
  }
  .recording-bar.active { display:flex; }
  .recording-bar .dot {
    width:12px; height:12px; background:#fff; border-radius:50%;
    animation:pulse .8s infinite;
  }
  .recording-bar .time { flex:1; font-variant-numeric:tabular-nums; }
  .recording-bar button {
    background:rgba(255,255,255,.22); border:none; color:#fff;
    padding:9px 16px; border-radius:10px; cursor:pointer; font-weight:800;
    transition:background .15s;
  }
  .recording-bar button:hover { background:rgba(255,255,255,.32); }

  .empty { color:#6a6a80; text-align:center; margin-top:40vh; font-size:14px; }

  .modal-overlay {
    position:fixed; inset:0; background:rgba(0,0,0,.72);
    backdrop-filter:blur(8px); -webkit-backdrop-filter:blur(8px);
    display:none; align-items:center; justify-content:center; z-index:100;
    animation:fadeIn .15s ease;
  }
  .modal-overlay.open { display:flex; }
  @keyframes fadeIn { from{opacity:0} to{opacity:1} }
  .modal {
    background:linear-gradient(180deg,#1c1c34,#181828);
    border:1px solid #2f2f50; border-radius:22px;
    width:440px; max-width:92vw; max-height:85vh; overflow-y:auto; padding:24px;
    box-shadow:0 24px 80px rgba(0,0,0,.7), 0 0 0 1px rgba(108,92,231,.15);
    animation:modalIn .22s cubic-bezier(.2,.8,.2,1);
  }
  @keyframes modalIn {
    from { opacity:0; transform:translateY(24px) scale(.94); }
    to { opacity:1; transform:translateY(0) scale(1); }
  }
  .modal h3 {
    margin-bottom:16px; font-size:20px;
    background:linear-gradient(135deg,#6c5ce7,#a29bfe,#c4b5fd);
    -webkit-background-clip:text; -webkit-text-fill-color:transparent;
    font-weight:800;
  }
  .modal .section { margin-bottom:18px; }
  .modal .section-title {
    font-size:11px; color:#8a8aa0; text-transform:uppercase;
    letter-spacing:.8px; margin-bottom:10px; font-weight:800;
  }
  .modal label {
    display:flex; align-items:center; justify-content:space-between;
    font-size:13px; padding:9px 0;
  }
  .modal label input[type=checkbox] { width:18px; height:18px; accent-color:#6c5ce7; }
  .modal label input[type=range] { width:130px; accent-color:#6c5ce7; }
  .modal select, .modal input[type=text] {
    background:#252540; border:1px solid transparent;
    padding:9px 12px; border-radius:10px; color:#fff; outline:none; font-size:13px;
    transition:border-color .15s, box-shadow .15s;
  }
  .modal select:focus, .modal input[type=text]:focus {
    border-color:#6c5ce7; box-shadow:0 0 0 3px rgba(108,92,231,.18);
  }
  .modal .btn {
    background:linear-gradient(135deg,#6c5ce7,#7d6ff0); border:none; color:#fff;
    padding:11px 18px; border-radius:10px; cursor:pointer; font-weight:800; font-size:13px; margin-top:8px;
    transition:filter .15s, transform .1s;
  }
  .modal .btn:hover { filter:brightness(1.12); }
  .modal .btn:active { transform:scale(.97); }
  .modal .btn.secondary { background:#252540; color:#a29bfe; }
  .modal .btn.secondary:hover { background:#2f2f50; }
  .modal .btn.danger { background:#e74c3c; color:#fff; }
  .modal .btn-row { display:flex; gap:8px; margin-top:8px; flex-wrap:wrap; }

  .bot-item {
    display:flex; align-items:center; gap:10px; padding:11px 13px;
    background:#252540; border-radius:14px; margin-bottom:8px;
    transition:background .15s, transform .1s;
  }
  .bot-item:hover { background:#2a2a48; }
  .bot-item .emoji { font-size:22px; }
  .bot-item .info { flex:1; min-width:0; }
  .bot-item .info .name { font-weight:800; font-size:13px; }
  .bot-item .info .desc {
    font-size:11px; color:#8a8aa0;
    white-space:nowrap; overflow:hidden; text-overflow:ellipsis;
  }
  .bot-item .bot-actions { display:flex; gap:4px; }
  .bot-item button {
    background:#1a1a2e; border:none; color:#a29bfe;
    padding:6px 10px; border-radius:8px; cursor:pointer; font-size:12px; font-weight:800;
    transition:background .15s, transform .1s;
  }
  .bot-item button:hover { background:#2f2f50; }
  .bot-item button:active { transform:scale(.95); }
  .bot-item button.on { background:#6c5ce7; color:#fff; }
  .bot-item button.del { color:#ff6b6b; }

  .bot-form { background:#252540; border-radius:14px; padding:14px; margin-top:8px;
    display:flex; flex-direction:column; gap:8px; }
  .bot-form input, .bot-form select, .bot-form textarea {
    background:#1a1a2e; border:1px solid transparent;
    padding:9px 12px; border-radius:10px; color:#fff; outline:none; font-size:13px;
    font-family:inherit; resize:vertical;
    transition:border-color .15s, box-shadow .15s;
  }
  .bot-form input:focus, .bot-form select:focus, .bot-form textarea:focus {
    border-color:#6c5ce7; box-shadow:0 0 0 3px rgba(108,92,231,.18);
  }
  .bot-form textarea { min-height:60px; }

  .voice-room {
    padding:14px 18px; background:rgba(26,26,46,.9);
    backdrop-filter:blur(10px); -webkit-backdrop-filter:blur(10px);
    border-top:1px solid #2a2a40;
    display:none; flex-direction:column; gap:10px;
  }
  .voice-room.active { display:flex; }
  .voice-room .header { display:flex; justify-content:space-between; align-items:center; }
  .voice-room .header span { font-weight:800; color:#e74c3c; }
  .voice-room .participants { display:flex; flex-wrap:wrap; gap:8px; }
  .voice-participant {
    display:flex; align-items:center; gap:6px; background:#252540;
    padding:6px 12px; border-radius:14px; font-size:12px;
    box-shadow:0 2px 8px rgba(0,0,0,.25);
  }
  .voice-participant .dot { width:8px; height:8px; border-radius:50%; background:#4ade80; }
  .voice-participant.muted .dot { background:#666; }
  .voice-room .controls { display:flex; gap:8px; }
  .voice-room .controls button {
    flex:1; background:#252540; border:none; color:#fff;
    padding:11px; border-radius:10px; cursor:pointer; font-weight:800;
    transition:background .15s, transform .1s;
  }
  .voice-room .controls button:hover { background:#2f2f50; }
  .voice-room .controls button:active { transform:scale(.97); }
  .voice-room .controls button.active { background:#e74c3c; }
  .voice-room .controls button.leave { background:#c0392b; }

  .invite-toast {
    position:fixed; top:20px; left:50%; transform:translateX(-50%) translateY(-100px);
    background:linear-gradient(135deg,#6c5ce7,#7d6ff0); color:#fff; padding:13px 18px; border-radius:14px;
    z-index:200; display:flex; align-items:center; gap:10px; font-size:13px;
    box-shadow:0 14px 40px rgba(108,92,231,.55);
    opacity:0; transition:transform .28s cubic-bezier(.2,.8,.2,1), opacity .28s; max-width:90vw;
  }
  .invite-toast.show { transform:translateX(-50%) translateY(0); opacity:1; }
  .invite-toast button {
    background:rgba(255,255,255,.22); border:none; color:#fff;
    padding:6px 12px; border-radius:8px; cursor:pointer; font-weight:800;
    transition:background .15s;
  }
  .invite-toast button:hover { background:rgba(255,255,255,.32); }

  /* ===== ADMIN PANEL ===== */
  .admin-overlay {
    position:fixed; inset:0; background:rgba(0,0,0,.88);
    backdrop-filter:blur(8px); -webkit-backdrop-filter:blur(8px);
    display:none; align-items:center; justify-content:center; z-index:300;
    animation:fadeIn .15s ease;
  }
  .admin-overlay.open { display:flex; }
  .admin-modal {
    background:linear-gradient(180deg,#151530,#12122a);
    border:1px solid #3a2a5a; border-radius:22px;
    width:640px; max-width:95vw; max-height:90vh; overflow-y:auto; padding:24px;
    box-shadow:0 24px 100px rgba(108,92,231,.5), 0 0 0 1px rgba(108,92,231,.2);
  }
  .admin-modal h3 { margin-bottom:6px; font-size:20px; color:#e0d6ff; font-weight:800; }
  .admin-modal .admin-sub { font-size:12px; color:#8a8aa0; margin-bottom:14px; }
  .admin-modal .admin-section { margin-bottom:18px; }
  .admin-modal .admin-section-title {
    font-size:11px; color:#8a8aa0; text-transform:uppercase;
    letter-spacing:.8px; margin-bottom:8px; font-weight:800;
  }
  .admin-modal .admin-row { display:flex; gap:6px; margin-bottom:8px; }
  .admin-modal .admin-row input {
    flex:1; background:#252540; border:1px solid transparent;
    padding:9px 12px; border-radius:10px; color:#fff; outline:none; font-size:13px;
    transition:border-color .15s;
  }
  .admin-modal .admin-row input:focus { border-color:#6c5ce7; }
  .admin-modal .admin-btn {
    background:linear-gradient(135deg,#6c5ce7,#7d6ff0); border:none; color:#fff;
    padding:9px 14px; border-radius:10px; cursor:pointer; font-weight:800; font-size:12px;
    transition:filter .15s, transform .1s;
  }
  .admin-modal .admin-btn:hover { filter:brightness(1.12); }
  .admin-modal .admin-btn:active { transform:scale(.97); }
  .admin-modal .admin-btn.danger { background:#e74c3c; }
  .admin-modal .admin-btn.secondary { background:#252540; color:#a29bfe; }
  .admin-modal .admin-btn.secondary:hover { background:#2f2f50; }
  .admin-log {
    background:#0d0d1c; border:1px solid #2a2a40; border-radius:12px;
    padding:12px; font-family:'SF Mono',Consolas,monospace; font-size:11px;
    max-height:220px; overflow-y:auto; color:#c5c5e0; line-height:1.55;
  }
  .admin-log .log-entry { margin-bottom:3px; word-break:break-all; }
  .admin-log .log-time { color:#6a6a80; }
  .admin-log .log-topic { color:#a29bfe; }
  .admin-log .log-from { color:#4ade80; font-weight:800; }
  .admin-log .log-text { color:#fff; }
  .admin-person { display:flex; align-items:center; gap:8px; padding:7px 0;
    border-bottom:1px solid #2a2a40; font-size:12px; }
  .admin-person .id { color:#6a6a80; font-family:'SF Mono',Consolas,monospace; font-size:10px;
    flex:1; overflow:hidden; text-overflow:ellipsis; }
  .admin-badge {
    display:inline-block; background:linear-gradient(135deg,#3a2a5a,#4a2f6f);
    color:#e0d6ff; padding:2px 9px; border-radius:6px; font-size:10px; font-weight:800;
    margin-left:6px;
  }
  .admin-live-dot {
    display:inline-block; width:8px; height:8px; background:#4ade80;
    border-radius:50%; margin-right:4px; animation:onlinePulse 1.2s infinite;
  }

  .mobile-only { display:none; }
  @media (max-width: 720px) {
    body { flex-direction:column; }
    .sidebar { width:100%; height:100%; }
    .main { position:fixed; inset:0; transform:translateX(100%);
      transition:transform .3s cubic-bezier(.2,.8,.2,1); z-index:50; }
    body.chat-open .main { transform:translateX(0); }
    body.chat-open .sidebar { display:none; }
    .mobile-only { display:inline-flex; align-items:center; justify-content:center; }
    .msg { max-width:85%; }
    .modal { width:95vw; padding:18px; }
    .admin-modal { width:95vw; padding:18px; }
    .chat-header { padding:12px 14px; }
    .messages { padding:14px; }
    .input-area { padding:10px 12px; }
  }
</style>
</head>
<body>

<div class="sidebar">
  <div class="sidebar-header">
    <span id="logo">MAX</span>
    <button class="icon-btn" id="settingsBtn" title="Настройки">⚙️</button>
  </div>
  <div class="me">
    <div class="profile">
      <div class="avatar" id="myAvatar" title="Сменить аватар">😀</div>
      <div class="profile-info">
        <div class="profile-name" id="myProfileName">Аноним</div>
        <div class="profile-status" id="myProfileStatus">без статуса</div>
      </div>
      <div class="profile-actions">
        <button id="editProfileBtn" title="Редактировать">✏️</button>
      </div>
    </div>
    <div class="device-badge" id="deviceBadge">Устройство: …</div>
    <div class="profile-edit" id="profileEdit" style="display:none">
      <div class="row">
        <input id="nameInput" placeholder="Имя" maxlength="24">
        <select id="emojiSelect"></select>
      </div>
      <input id="statusInput" placeholder="Статус (необязательно)" maxlength="48">
      <div class="photo-row">
        <label for="photoInput">📷 Загрузить фото</label>
        <input type="file" id="photoInput" accept="image/*">
        <button id="clearPhotoBtn" style="display:none">Удалить фото</button>
      </div>
      <div class="row">
        <button id="saveProfileBtn">Сохранить</button>
        <button id="cancelProfileBtn" class="secondary">Отмена</button>
      </div>
    </div>
  </div>
  <div class="tabs">
    <div class="tab active" data-tab="chats" id="tabChats">Чаты</div>
    <div class="tab" data-tab="people" id="tabPeople">Люди <span id="onlineCount" style="color:#4ade80;font-size:11px;"></span></div>
  </div>
  <div class="tab-content active" id="tabContentChats">
    <div class="chats" id="chatsList"></div>
  </div>
  <div class="tab-content" id="tabContentPeople">
    <div class="people-toolbar">
      <span>Онлайн сейчас</span>
      <button id="refreshPeopleBtn">Обновить</button>
    </div>
    <div id="peopleList"></div>
  </div>
</div>

<div class="main">
  <div class="chat-header">
    <div class="left">
      <button class="icon-btn mobile-only" id="backBtn" title="Назад">←</button>
      <span id="chatTitle">Выберите чат</span>
    </div>
    <span class="status" id="status">подключение…</span>
  </div>
  <div class="messages" id="messages">
    <div class="empty">Выберите чат слева</div>
  </div>
  <div class="voice-room" id="voiceRoom">
    <div class="header">
      <span>🎙️ Голосовая комната</span>
      <span id="voiceStatus" style="color:#8a8aa0;font-weight:400;font-size:12px;">не подключён</span>
    </div>
    <div class="participants" id="voiceParticipants"></div>
    <div class="controls">
      <button id="voiceJoinBtn">Войти</button>
      <button id="voiceMuteBtn" style="display:none">🔇 Микрофон</button>
      <button id="voiceLeaveBtn" class="leave" style="display:none">Выйти</button>
    </div>
  </div>
  <div class="input-area" id="inputArea" style="display:none">
    <button class="attach-btn" id="attachBtn" title="Отправить фото">📎</button>
    <input type="file" id="chatPhotoInput" accept="image/*" style="display:none">
    <input type="text" id="msgInput" placeholder="Сообщение..." autocomplete="off">
    <button class="mic-btn" id="micBtn" title="Записать голосовое">🎤</button>
    <button class="send" id="sendBtn">Отправить</button>
  </div>
</div>

<div class="recording-bar" id="recordingBar">
  <div class="dot"></div>
  <div class="time" id="recordingTime">0:00</div>
  <button id="stopRecBtn">Стоп</button>
  <button id="cancelRecBtn" style="background:rgba(0,0,0,.25)">Отмена</button>
</div>

<div class="invite-toast" id="inviteToast">
  <span id="inviteToastText"></span>
  <button id="inviteToastAccept">Принять</button>
  <button id="inviteToastDecline">Отклонить</button>
</div>

<div class="admin-overlay" id="adminOverlay">
  <div class="admin-modal">
    <h3>🔐 Админ-панель</h3>
    <div class="admin-sub">Доступ только для deviceId: <span id="adminMyId" style="color:#a29bfe;font-family:monospace;"></span></div>

    <div class="admin-section">
      <div class="admin-section-title">Прослушка топика</div>
      <div class="admin-row">
        <input type="text" id="adminTopicInput" placeholder="например: max-messenger-v4/general или #">
        <button class="admin-btn" id="adminSubscribeBtn">Слушать</button>
        <button class="admin-btn secondary" id="adminUnsubAllBtn">Стоп</button>
      </div>
      <div class="admin-row">
        <button class="admin-btn secondary" id="adminSubAllBtn" style="flex:1">Слушать ВСЁ (max-messenger-v4/#)</button>
      </div>
      <div class="admin-row">
        <button class="admin-btn secondary" id="adminSubPresenceBtn" style="flex:1">Показать presence</button>
      </div>
    </div>

    <div class="admin-section">
      <div class="admin-section-title">Лог сообщений <span id="adminLive" style="display:none"><span class="admin-live-dot"></span>LIVE</span></div>
      <div class="admin-row" style="margin-bottom:6px">
        <button class="admin-btn secondary" id="adminClearLogBtn">Очистить</button>
        <button class="admin-btn secondary" id="adminExportLogBtn">Экспорт JSON</button>
      </div>
      <div class="admin-log" id="adminLog"><div class="log-entry" style="color:#6a6a80">лог пуст…</div></div>
    </div>

    <div class="admin-section">
      <div class="admin-section-title">Онлайн (<span id="adminOnlineCount">0</span>)</div>
      <div id="adminOnlineList"></div>
    </div>

    <div class="admin-section">
      <div class="admin-section-title">Список админов (deviceId)</div>
      <div class="admin-row">
        <input type="text" id="adminAddIdInput" placeholder="deviceId для добавления">
        <button class="admin-btn" id="adminAddAdminBtn">＋</button>
      </div>
      <div id="adminList"></div>
    </div>

    <div class="admin-row" style="margin-top:12px">
      <button class="admin-btn secondary" id="adminCloseBtn" style="flex:1">Закрыть</button>
    </div>
  </div>
</div>

<div class="modal-overlay" id="settingsModal">
  <div class="modal">
    <h3>Настройки</h3>
    <div class="section">
      <div class="section-title">Приложение</div>
      <div class="btn-row">
        <button class="btn" id="installBtn" style="display:none">Установить приложение</button>
        <button class="btn secondary" id="openAdminBtn" style="display:none">🔐 Админ-панель</button>
      </div>
    </div>
    <div class="section">
      <div class="section-title">Обои чата</div>
      <div class="btn-row">
        <label for="wallpaperInput" class="btn secondary" style="display:inline-block;cursor:pointer;">🖼️ Загрузить фото</label>
        <input type="file" id="wallpaperInput" accept="image/*" style="display:none">
        <button class="btn secondary" id="clearWallpaperBtn">Сбросить обои</button>
      </div>
    </div>
    <div class="section">
      <div class="section-title">Звуки уведомлений</div>
      <label>Включить звуки<input type="checkbox" id="soundEnabled" checked></label>
      <label>Звук при получении
        <select id="notifySound">
          <option value="chime">Chime</option>
          <option value="ping">Ping</option>
          <option value="pop">Pop</option>
          <option value="bell">Bell</option>
        </select>
      </label>
      <label>Звук при отправке
        <select id="sendSound">
          <option value="blip">Blip</option>
          <option value="tick">Tick</option>
          <option value="none">Без звука</option>
        </select>
      </label>
      <label>Громкость<input type="range" id="volume" min="0" max="1" step="0.05" value="0.7"></label>
      <div class="btn-row">
        <button class="btn secondary" id="testNotifyBtn">Тест уведомления</button>
        <button class="btn secondary" id="testSendBtn">Тест отправки</button>
      </div>
    </div>
    <div class="section">
      <div class="section-title">Фейковые боты</div>
      <div id="botsList"></div>
      <div class="btn-row">
        <button class="btn secondary" id="addBotBtn">＋ Новый бот</button>
      </div>
      <div id="botForm" class="bot-form" style="display:none">
        <input type="text" id="botName" placeholder="Имя бота" maxlength="24">
        <input type="text" id="botEmoji" placeholder="Эмодзи (например 🤖)" maxlength="4">
        <select id="botChat"></select>
        <input type="text" id="botTrigger" placeholder="Триггер (слово или 'any')" maxlength="48">
        <textarea id="botReplies" placeholder="Ответы через | (например: Привет!|Как дела?|Что нового?)"></textarea>
        <div class="btn-row">
          <button class="btn" id="saveBotBtn">Создать бота</button>
          <button class="btn secondary" id="cancelBotBtn">Отмена</button>
        </div>
      </div>
    </div>
    <div class="section">
      <div class="section-title">Чаты</div>
      <div class="btn-row">
        <button class="btn secondary" id="addChatBtn">＋ Новый чат</button>
        <button class="btn secondary" id="addVoiceChatBtn">＋ Голосовой канал</button>
        <button class="btn secondary" id="clearHistoryBtn">Очистить историю</button>
      </div>
      <div id="newChatForm" style="display:none; margin-top:8px;">
        <input type="text" id="newChatName" placeholder="Название" maxlength="32"
               style="width:100%; margin-bottom:6px;">
        <div class="btn-row">
          <button class="btn" id="createChatBtn">Создать</button>
          <button class="btn secondary" id="cancelChatBtn">Отмена</button>
        </div>
      </div>
    </div>
    <div class="btn-row"><button class="btn" id="closeSettingsBtn">Закрыть</button></div>
  </div>
</div>

<script>
(function () {
  'use strict';

  const ROOM_PREFIX = 'max-messenger-v4/';
  const PRESENCE_TOPIC = 'max-presence-v1';
  const INVITE_PREFIX = 'max-invite-v1/';
  const STORAGE_DEVICE_ID = 'max-device-id-v6';
  const STORAGE_PROFILE = 'max-profile-v6';
  const STORAGE_SETTINGS = 'max-settings-v6';
  const STORAGE_CHATS   = 'max-chats-v6';
  const STORAGE_BOTS    = 'max-bots-v6';
  const STORAGE_HISTORY = 'max-history-v6';
  const STORAGE_LAST_CHAT = 'max-last-chat-v6';
  const STORAGE_FRIENDS = 'max-friends-v6';
  const STORAGE_WALLPAPER = 'max-wallpaper-v6';
  const STORAGE_ADMINS = 'max-admins-v1';
  const MAX_HISTORY     = 200;
  const PRESENCE_INTERVAL = 15000;
  const PRESENCE_TIMEOUT = 40000;
  const MAX_ADMIN_LOG = 500;

  const DEFAULT_CHATS = [
    { id: 'general', name: 'Общий чат', type: 'text' },
    { id: 'friends', name: 'Друзья', type: 'text' }
  ];
  const EMOJIS = ['😀','😎','🤖','🐱','🐶','🦊','🌟','🔥','🎧','🍕','🚀','🧠','👾','🐼','🌈','💜','🎮','☕','🎨','⚡'];

  let deviceId = null;
  let profile = null;
  let settings = {};
  let chats = [];
  let bots = [];
  let history = {};
  let friends = [];
  let online = {};
  let activeChat = null;
  let client = null;
  let connecting = false;
  let connectedOnce = false;
  let deferredInstallPrompt = null;
  let presenceTimer = null;
  let presenceCleanup = null;
  let statusUpdater = null;
  let wallpaper = null;

  let admins = [];
  let adminLog = [];
  let adminSubscriptions = [];
  let adminMode = false;

  let mediaRecorder = null;
  let recordedChunks = [];
  let recordingStart = 0;
  let recordingTimer = null;
  let recordingCancelled = false;

  let voiceLocalStream = null;
  let voicePeers = {};
  let voiceJoined = false;
  let voiceMuted = false;
  let myPeerId = 'peer_' + Math.random().toString(16).slice(2, 10);
  let voiceRoomChat = null;
  let voiceSignalingTopic = null;

  let pendingInvite = null;

  const $ = (id) => document.getElementById(id);
  const logo = $('logo');
  const chatsList  = $('chatsList');
  const messagesEl = $('messages');
  const chatTitle  = $('chatTitle');
  const statusEl   = $('status');
  const inputArea  = $('inputArea');
  const msgInput   = $('msgInput');
  const sendBtn    = $('sendBtn');
  const nameInput  = $('nameInput');
  const statusInput= $('statusInput');
  const emojiSelect= $('emojiSelect');
  const myAvatar   = $('myAvatar');
  const myProfileName = $('myProfileName');
  const myProfileStatus = $('myProfileStatus');
  const saveProfileBtn = $('saveProfileBtn');
  const cancelProfileBtn = $('cancelProfileBtn');
  const editProfileBtn = $('editProfileBtn');
  const profileEdit    = $('profileEdit');
  const settingsBtn    = $('settingsBtn');
  const settingsModal  = $('settingsModal');
  const closeSettingsBtn = $('closeSettingsBtn');
  const soundEnabledEl = $('soundEnabled');
  const notifySoundEl  = $('notifySound');
  const sendSoundEl    = $('sendSound');
  const volumeEl       = $('volume');
  const testNotifyBtn  = $('testNotifyBtn');
  const testSendBtn    = $('testSendBtn');
  const botsListEl     = $('botsList');
  const addBotBtn      = $('addBotBtn');
  const botForm        = $('botForm');
  const botName        = $('botName');
  const botEmoji       = $('botEmoji');
  const botChat        = $('botChat');
  const botTrigger     = $('botTrigger');
  const botReplies     = $('botReplies');
  const saveBotBtn     = $('saveBotBtn');
  const cancelBotBtn   = $('cancelBotBtn');
  const addChatBtn     = $('addChatBtn');
  const addVoiceChatBtn= $('addVoiceChatBtn');
  const clearHistoryBtn= $('clearHistoryBtn');
  const photoInput     = $('photoInput');
  const clearPhotoBtn  = $('clearPhotoBtn');
  const newChatForm    = $('newChatForm');
  const newChatName    = $('newChatName');
  const createChatBtn  = $('createChatBtn');
  const cancelChatBtn  = $('cancelChatBtn');
  const backBtn        = $('backBtn');
  const installBtn     = $('installBtn');
  const attachBtn      = $('attachBtn');
  const chatPhotoInput = $('chatPhotoInput');
  const micBtn         = $('micBtn');
  const recordingBar   = $('recordingBar');
  const recordingTime  = $('recordingTime');
  const stopRecBtn     = $('stopRecBtn');
  const cancelRecBtn   = $('cancelRecBtn');
  const voiceRoom      = $('voiceRoom');
  const voiceStatus    = $('voiceStatus');
  const voiceParticipants = $('voiceParticipants');
  const voiceJoinBtn   = $('voiceJoinBtn');
  const voiceMuteBtn   = $('voiceMuteBtn');
  const voiceLeaveBtn  = $('voiceLeaveBtn');
  const deviceBadge    = $('deviceBadge');
  const tabChats       = $('tabChats');
  const tabPeople      = $('tabPeople');
  const tabContentChats = $('tabContentChats');
  const tabContentPeople = $('tabContentPeople');
  const peopleList     = $('peopleList');
  const onlineCount    = $('onlineCount');
  const refreshPeopleBtn = $('refreshPeopleBtn');
  const inviteToast    = $('inviteToast');
  const inviteToastText= $('inviteToastText');
  const inviteToastAccept = $('inviteToastAccept');
  const inviteToastDecline= $('inviteToastDecline');
  const wallpaperInput = $('wallpaperInput');
  const clearWallpaperBtn = $('clearWallpaperBtn');

  const adminOverlay = $('adminOverlay');
  const adminMyId = $('adminMyId');
  const adminTopicInput = $('adminTopicInput');
  const adminSubscribeBtn = $('adminSubscribeBtn');
  const adminUnsubAllBtn = $('adminUnsubAllBtn');
  const adminSubAllBtn = $('adminSubAllBtn');
  const adminSubPresenceBtn = $('adminSubPresenceBtn');
  const adminLogEl = $('adminLog');
  const adminLive = $('adminLive');
  const adminClearLogBtn = $('adminClearLogBtn');
  const adminExportLogBtn = $('adminExportLogBtn');
  const adminOnlineCount = $('adminOnlineCount');
  const adminOnlineList = $('adminOnlineList');
  const adminAddIdInput = $('adminAddIdInput');
  const adminAddAdminBtn = $('adminAddAdminBtn');
  const adminListEl = $('adminList');
  const adminCloseBtn = $('adminCloseBtn');
  const openAdminBtn = $('openAdminBtn');

  function escapeHtml(s) {
    return String(s).replace(/[&<>"']/g, c => ({
      '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'
    }[c]));
  }
  function loadJSON(key, fallback) {
    try { const raw = localStorage.getItem(key); if (!raw) return fallback; return JSON.parse(raw); }
    catch (e) { return fallback; }
  }
  function saveJSON(key, val) {
    try { localStorage.setItem(key, JSON.stringify(val)); } catch (e) {}
  }

  // ============ Статусы ============
  function formatLastSeen(ts) {
    if (!ts) return 'давно';
    const diff = Date.now() - ts;
    const sec = Math.floor(diff / 1000);
    if (sec < 10) return 'только что';
    if (sec < 60) return sec + ' сек назад';
    const min = Math.floor(sec / 60);
    if (min === 1) return '1 мин назад';
    if (min < 60) return min + ' мин назад';
    const hr = Math.floor(min / 60);
    if (hr === 1) return '1 ч назад';
    if (hr < 24) return hr + ' ч назад';
    const day = Math.floor(hr / 24);
    if (day === 1) return 'вчера';
    if (day < 7) return day + ' дн назад';
    return 'давно';
  }
  function userStatusClass(u) {
    const diff = Date.now() - u.lastSeen;
    if (diff < 30000) return 'online';
    if (diff < 5 * 60 * 1000) return 'recent';
    return 'offline';
  }
  function userStatusText(u) {
    const diff = Date.now() - u.lastSeen;
    if (diff < 30000) return 'в сети';
    return 'был(а) ' + formatLastSeen(u.lastSeen);
  }

  function makeDeviceId() {
    const rnd = () => Math.random().toString(16).slice(2, 10);
    const ua = navigator.userAgent || '';
    let h = 0;
    for (let i = 0; i < ua.length; i++) h = ((h << 5) - h + ua.charCodeAt(i)) | 0;
    return 'dev_' + Math.abs(h).toString(16) + '_' + rnd() + rnd();
  }

  function initDevice() {
    let id = localStorage.getItem(STORAGE_DEVICE_ID);
    if (!id || typeof id !== 'string' || id.length < 10) {
      id = makeDeviceId();
      localStorage.setItem(STORAGE_DEVICE_ID, id);
    }
    deviceId = id;
    deviceBadge.textContent = 'Устройство: ' + deviceId.slice(0, 18) + '…';

    admins = loadJSON(STORAGE_ADMINS, []);
    if (!Array.isArray(admins)) admins = [];
    if (!admins.length) {
      admins = [deviceId];
      saveJSON(STORAGE_ADMINS, admins);
    }
    adminMode = admins.includes(deviceId);
  }

  function initProfile() {
    let loaded = loadJSON(STORAGE_PROFILE, null);
    if (!loaded || typeof loaded !== 'object') {
      loaded = { id: deviceId, name: 'Аноним',
        emoji: EMOJIS[Math.floor(Math.random() * EMOJIS.length)],
        status: '', photo: null };
    }
    profile = {
      id: loaded.id || deviceId,
      name: loaded.name || 'Аноним',
      emoji: loaded.emoji || '😀',
      status: loaded.status || '',
      photo: loaded.photo || null
    };
    saveJSON(STORAGE_PROFILE, profile);
  }
  function persistProfile() { saveJSON(STORAGE_PROFILE, profile); }

  function initOtherState() {
    settings = Object.assign({
      soundEnabled: true, notifySound: 'chime', sendSound: 'blip', volume: 0.7
    }, loadJSON(STORAGE_SETTINGS, {}));

    let loadedChats = loadJSON(STORAGE_CHATS, null);
    if (!Array.isArray(loadedChats) || !loadedChats.length) {
      loadedChats = JSON.parse(JSON.stringify(DEFAULT_CHATS));
    }
    chats = loadedChats.map(c => ({ id: c.id, name: c.name, type: c.type || 'text', peerId: c.peerId || null }));

    let loadedBots = loadJSON(STORAGE_BOTS, null);
    if (!Array.isArray(loadedBots) || !loadedBots.length) {
      loadedBots = [
        { id: 'echo', name: 'Эхо-бот', emoji: '🔊', desc: 'Повторяет твоё сообщение',
          enabled: false, chatId: 'general', trigger: 'any', replies: ['echo'] },
        { id: 'greet', name: 'Приветствие', emoji: '👋', desc: 'Отвечает на "привет"',
          enabled: false, chatId: 'general', trigger: 'привет', replies: ['Привет! 👋 Чем могу помочь?'] },
        { id: 'help', name: 'Помощник', emoji: '🧠', desc: 'Отвечает на "помощь"',
          enabled: false, chatId: 'general', trigger: 'помощь', replies: ['Я бот-помощник. Доступные команды: привет, помощь, время.'] },
        { id: 'time', name: 'Время', emoji: '⏰', desc: 'Отвечает на "время"',
          enabled: false, chatId: 'general', trigger: 'время', replies: ['time'] }
      ];
    }
    bots = loadedBots.map(b => ({
      id: b.id || ('bot_' + Date.now()),
      name: b.name || 'Бот',
      emoji: b.emoji || '🤖',
      desc: b.desc || '',
      enabled: !!b.enabled,
      chatId: b.chatId || 'general',
      trigger: b.trigger || 'any',
      replies: Array.isArray(b.replies) ? b.replies : (b.reply ? [b.reply] : ['...'])
    }));

    const loadedHistory = loadJSON(STORAGE_HISTORY, {});
    history = (loadedHistory && typeof loadedHistory === 'object' && !Array.isArray(loadedHistory))
      ? loadedHistory : {};

    const loadedFriends = loadJSON(STORAGE_FRIENDS, []);
    friends = Array.isArray(loadedFriends) ? loadedFriends : [];

    wallpaper = localStorage.getItem(STORAGE_WALLPAPER) || null;
    applyWallpaper();
  }

  function persistSettings() { saveJSON(STORAGE_SETTINGS, settings); }
  function persistChats() { saveJSON(STORAGE_CHATS, chats); }
  function persistBots() { saveJSON(STORAGE_BOTS, bots); }
  function persistHistory() { saveJSON(STORAGE_HISTORY, history); }
  function persistFriends() { saveJSON(STORAGE_FRIENDS, friends); }
  function persistAdmins() { saveJSON(STORAGE_ADMINS, admins); }

  function applyWallpaper() {
    if (wallpaper) {
      messagesEl.style.backgroundImage = `url(${wallpaper})`;
      messagesEl.classList.add('has-wallpaper');
    } else {
      messagesEl.style.backgroundImage = '';
      messagesEl.classList.remove('has-wallpaper');
    }
  }

  let audioCtx = null;
  function ensureAudio() {
    if (!audioCtx) {
      try { audioCtx = new (window.AudioContext || window.webkitAudioContext)(); } catch (e) {}
    }
    if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
    return audioCtx;
  }
  function beep(freq, duration, type = 'sine', gainVal = 0.08, when = 0) {
    if (!settings.soundEnabled) return;
    const ctx = ensureAudio();
    if (!ctx) return;
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.type = type; osc.frequency.value = freq;
    const vol = gainVal * settings.volume;
    gain.gain.setValueAtTime(0.0001, ctx.currentTime + when);
    gain.gain.exponentialRampToValueAtTime(vol, ctx.currentTime + when + 0.01);
    gain.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + when + duration);
    osc.connect(gain).connect(ctx.destination);
    osc.start(ctx.currentTime + when);
    osc.stop(ctx.currentTime + when + duration + 0.02);
  }
  function playNotifySound() {
    const s = settings.notifySound;
    if (s === 'ping') { beep(1200, 0.15, 'sine', 0.08, 0); }
    else if (s === 'pop') { beep(600, 0.06, 'sine', 0.09, 0); beep(900, 0.08, 'sine', 0.07, 0.05); }
    else if (s === 'bell') { beep(880, 0.25, 'triangle', 0.08, 0); beep(1760, 0.3, 'sine', 0.04, 0.05); }
    else { beep(660, 0.12, 'triangle', 0.08, 0); beep(990, 0.14, 'triangle', 0.07, 0.10); beep(1320, 0.18, 'triangle', 0.06, 0.20); }
  }
  function playSendSound() {
    const s = settings.sendSound;
    if (s === 'none') return;
    if (s === 'tick') { beep(1500, 0.04, 'square', 0.04, 0); }
    else { beep(880, 0.08, 'sine', 0.06, 0); beep(1320, 0.10, 'sine', 0.05, 0.06); }
  }

  function avatarHTML(p) {
    if (p.photo) return `<img src="${p.photo}" alt="">`;
    return p.emoji || '🙂';
  }
  function processImage(file, cb, maxSize = 128, quality = 0.8) {
    const reader = new FileReader();
    reader.onload = () => {
      const img = new Image();
      img.onload = () => {
        const size = maxSize;
        const canvas = document.createElement('canvas');
        let w = img.width, h = img.height;
        if (w > h) { if (w > size) { h = h * size / w; w = size; } }
        else { if (h > size) { w = w * size / h; h = size; } }
        canvas.width = Math.round(w); canvas.height = Math.round(h);
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
        try { cb(canvas.toDataURL('image/jpeg', quality)); } catch (e) { cb(null); }
      };
      img.onerror = () => cb(null);
      img.src = reader.result;
    };
    reader.onerror = () => cb(null);
    reader.readAsDataURL(file);
  }
  function renderProfileUI() {
    myAvatar.innerHTML = avatarHTML(profile);
    myProfileName.textContent = profile.name;
    myProfileStatus.textContent = profile.status || 'без статуса';
  }
  function openProfileEdit() {
    nameInput.value = profile.name;
    statusInput.value = profile.status || '';
    emojiSelect.value = profile.emoji;
    photoInput.value = '';
    clearPhotoBtn.style.display = profile.photo ? 'inline-block' : 'none';
    profileEdit.style.display = 'flex';
    nameInput.focus();
  }

  function switchTab(name) {
    tabChats.classList.toggle('active', name === 'chats');
    tabPeople.classList.toggle('active', name === 'people');
    tabContentChats.classList.toggle('active', name === 'chats');
    tabContentPeople.classList.toggle('active', name === 'people');
  }
  tabChats.addEventListener('click', () => switchTab('chats'));
  tabPeople.addEventListener('click', () => switchTab('people'));

  function renderChats() {
    chatsList.innerHTML = '';
    chats.forEach(c => {
      const div = document.createElement('div');
      div.className = 'chat-item' + (activeChat === c.id ? ' active' : '');
      const hist = history[c.id] || [];
      const last = hist.length ? hist[hist.length - 1] : null;
      let lastText = 'нет сообщений';
      if (last) {
        if (last.type === 'photo') lastText = `${last.from}: 📷 Фото`;
        else if (last.type === 'voice') lastText = `${last.from}: 🎤 Голосовое`;
        else if (last.type === 'invite') lastText = `${last.from}: 🎙️ Приглашение`;
        else lastText = `${last.from}: ${last.text}`;
      }
      const isVoice = c.type === 'voice';
      div.innerHTML = `<div class="name">${escapeHtml(c.name)}${isVoice ? ' <span class="voice-badge">🎙️ ГОЛОС</span>' : ''}</div>
                       <div class="last">${isVoice ? 'Голосовой канал' : escapeHtml(lastText)}</div>`;
      div.addEventListener('click', () => openChat(c.id));
      chatsList.appendChild(div);
    });
  }
  function pushHistory(chatId, msg) {
    if (!history[chatId]) history[chatId] = [];
    history[chatId].push(msg);
    if (history[chatId].length > MAX_HISTORY) history[chatId] = history[chatId].slice(-MAX_HISTORY);
    persistHistory();
    renderChats();
  }

  function renderPeople() {
    const ids = Object.keys(online).filter(id => id !== deviceId);
    // считаем только тех, кто онлайн (lastSeen < 30с)
    const onlineIds = ids.filter(id => Date.now() - online[id].lastSeen < 30000);
    onlineCount.textContent = onlineIds.length ? '(' + onlineIds.length + ')' : '';

    peopleList.innerHTML = '';
    if (!ids.length) {
      peopleList.innerHTML = '<div class="empty" style="margin-top:20px;font-size:13px;">Никого нет онлайн</div>';
      return;
    }
    // сортировка: онлайн → недавние → оффлайн; внутри — друзья сверху
    const score = (u) => {
      const d = Date.now() - u.lastSeen;
      if (d < 30000) return 0;
      if (d < 300000) return 1;
      return 2;
    };
    ids.sort((a, b) => {
      const sa = score(online[a]), sb = score(online[b]);
      if (sa !== sb) return sa - sb;
      const fa = friends.includes(a) ? 0 : 1;
      const fb = friends.includes(b) ? 0 : 1;
      if (fa !== fb) return fa - fb;
      return online[b].lastSeen - online[a].lastSeen;
    });
    ids.forEach(id => {
      const u = online[id];
      const div = document.createElement('div');
      div.className = 'person-item';
      const isFriend = friends.includes(id);
      const stCls = userStatusClass(u);
      const stText = userStatusText(u);
      const avCls = 'avatar small ' + (stCls === 'online' ? 'online' : stCls === 'recent' ? 'recent' : 'offline');
      div.innerHTML = `
        <div class="${avCls}" style="position:relative">
          ${u.photo ? `<img src="${u.photo}" alt="">` : (u.emoji || '🙂')}
          <span class="dot"></span>
        </div>
        <div class="info">
          <div class="name">${escapeHtml(u.name || 'Аноним')}</div>
          <div class="status ${stCls === 'online' ? '' : 'off'}">
            <span class="sdot"></span>${stText}
          </div>
        </div>
        <div class="actions">
          <button class="friend ${isFriend ? 'added' : ''}" title="${isFriend ? 'В друзьях' : 'В друзья'}">${isFriend ? '★' : '☆'}</button>
          <button class="msg" title="Написать">💬</button>
          <button class="call" title="Позвать в голосовой канал">🎙️</button>
        </div>
      `;
      div.querySelector('.friend').addEventListener('click', () => toggleFriend(id));
      div.querySelector('.msg').addEventListener('click', () => openPrivateChat(id));
      div.querySelector('.call').addEventListener('click', () => inviteToVoiceChannel(id));
      peopleList.appendChild(div);
    });
  }

  function toggleFriend(id) {
    if (friends.includes(id)) friends = friends.filter(f => f !== id);
    else friends.push(id);
    persistFriends();
    renderPeople();
  }

  function openPrivateChat(peerId) {
    const u = online[peerId];
    if (!u) { alert('Пользователь не в сети'); return; }
    let chat = chats.find(c => c.type === 'private' && c.peerId === peerId);
    if (!chat) {
      chat = { id: 'private_' + peerId, name: u.name || 'Личный чат', type: 'private', peerId: peerId };
      chats.push(chat);
      persistChats();
    }
    switchTab('chats');
    openChat(chat.id);
  }

  function inviteToVoiceChannel(peerId) {
    let voiceChat = chats.find(c => c.type === 'voice');
    if (!voiceChat) { alert('Нет голосового канала. Создайте его в настройках.'); return; }
    if (client && client.connected) {
      const invite = {
        from: deviceId, fromName: profile.name, fromEmoji: profile.emoji,
        chatId: voiceChat.id, chatName: voiceChat.name
      };
      try {
        client.publish(INVITE_PREFIX + peerId, JSON.stringify(invite));
        alert('Приглашение отправлено ' + (online[peerId]?.name || 'пользователю'));
      } catch (e) { alert('Не удалось отправить'); }
    } else alert('Нет сети');
  }

  function handleInvite(data) {
    if (!data || !data.chatId) return;
    pendingInvite = data;
    inviteToastText.textContent = `🎙️ ${data.fromName} зовёт в канал «${data.chatName}»`;
    inviteToast.classList.add('show');
    playNotifySound();
    clearTimeout(window.__inviteToastTimer);
    window.__inviteToastTimer = setTimeout(() => {
      inviteToast.classList.remove('show');
      pendingInvite = null;
    }, 30000);
  }
  inviteToastAccept.addEventListener('click', () => {
    if (pendingInvite) {
      const chat = chats.find(c => c.id === pendingInvite.chatId);
      if (chat) { inviteToast.classList.remove('show'); switchTab('chats'); openChat(chat.id); }
      else alert('Канал не найден');
      pendingInvite = null;
    }
  });
  inviteToastDecline.addEventListener('click', () => {
    inviteToast.classList.remove('show'); pendingInvite = null;
  });

  // ============ Presence ============
  function publishPresence() {
    if (!client || !client.connected) return;
    const data = {
      id: deviceId, name: profile.name, emoji: profile.emoji,
      photo: profile.photo || null, status: profile.status || '', ts: Date.now()
    };
    try { client.publish(PRESENCE_TOPIC, JSON.stringify(data)); } catch (e) {}
  }
  function startPresence() {
    if (!client || !client.connected) return;
    try { client.subscribe(PRESENCE_TOPIC); } catch (e) {}
    publishPresence();
    if (presenceTimer) clearInterval(presenceTimer);
    presenceTimer = setInterval(publishPresence, PRESENCE_INTERVAL);
    if (presenceCleanup) clearInterval(presenceCleanup);
    presenceCleanup = setInterval(() => {
      const now = Date.now();
      let changed = false;
      Object.keys(online).forEach(id => {
        if (now - online[id].lastSeen > 5 * 60 * 1000) { delete online[id]; changed = true; }
      });
      if (changed) { renderPeople(); if (adminMode) renderAdminOnline(); }
      else {
        // обновить статусы (они зависят от времени)
        if (tabPeople.classList.contains('active')) renderPeople();
        if (adminMode && adminOverlay.classList.contains('open')) renderAdminOnline();
      }
    }, 10000);
    if (statusUpdater) clearInterval(statusUpdater);
    statusUpdater = setInterval(() => {
      if (tabPeople.classList.contains('active')) renderPeople();
      if (adminMode && adminOverlay.classList.contains('open')) renderAdminOnline();
    }, 10000);
  }
  function handlePresence(data) {
    if (!data || !data.id || data.id === deviceId) return;
    const existed = !!online[data.id];
    const prevLastSeen = existed ? online[data.id].lastSeen : 0;
    online[data.id] = {
      id: data.id, name: data.name || 'Аноним', emoji: data.emoji || '🙂',
      photo: data.photo || null, status: data.status || '', lastSeen: Date.now()
    };
    if (!existed) {
      renderPeople();
      if (adminMode) renderAdminOnline();
    } else {
      // обновляем только если вкладка открыта
      if (tabPeople.classList.contains('active')) renderPeople();
    }
  }

  // ============ Admin ============
  function adminLogMessage(topic, data) {
    if (!adminMode) return;
    adminLog.push({
      ts: Date.now(), topic,
      from: data.from || data.name || '',
      text: data.text || (data.type === 'photo' ? '[фото]' : data.type === 'voice' ? '[голос]' : JSON.stringify(data).slice(0, 80)),
      raw: data
    });
    if (adminLog.length > MAX_ADMIN_LOG) adminLog = adminLog.slice(-MAX_ADMIN_LOG);
    renderAdminLog();
  }
  function renderAdminLog() {
    if (!adminLog.length) {
      adminLogEl.innerHTML = '<div class="log-entry" style="color:#6a6a80">лог пуст…</div>';
      return;
    }
    adminLogEl.innerHTML = adminLog.map(e => {
      const t = new Date(e.ts).toLocaleTimeString('ru-RU', {hour:'2-digit',minute:'2-digit',second:'2-digit'});
      return `<div class="log-entry"><span class="log-time">[${t}]</span> <span class="log-topic">${escapeHtml(e.topic)}</span> <span class="log-from">${escapeHtml(e.from)}</span>: <span class="log-text">${escapeHtml(e.text)}</span></div>`;
    }).join('');
    adminLogEl.scrollTop = adminLogEl.scrollHeight;
  }
  function renderAdminOnline() {
    const ids = Object.keys(online);
    adminOnlineCount.textContent = ids.length;
    adminOnlineList.innerHTML = '';
    if (!ids.length) {
      adminOnlineList.innerHTML = '<div style="font-size:12px;color:#6a6a80;padding:6px 0">никого нет</div>';
      return;
    }
    ids.sort((a, b) => online[b].lastSeen - online[a].lastSeen);
    ids.forEach(id => {
      const u = online[id];
      const stCls = userStatusClass(u);
      const stText = userStatusText(u);
      const div = document.createElement('div');
      div.className = 'admin-person';
      div.innerHTML = `<span style="font-size:14px;position:relative;display:inline-block">
        ${u.photo ? `<img src="${u.photo}" style="width:24px;height:24px;border-radius:50%;object-fit:cover">` : (u.emoji || '🙂')}
      </span>
      <span style="flex:1">${escapeHtml(u.name || 'Аноним')}
        <span style="font-size:10px;color:${stCls === 'online' ? '#4ade80' : stCls === 'recent' ? '#f0b400' : '#8a8aa0'};margin-left:6px">${stText}</span>
      </span>
      <span class="id">${escapeHtml(id)}</span>`;
      adminOnlineList.appendChild(div);
    });
  }
  function renderAdminList() {
    adminListEl.innerHTML = '';
    admins.forEach(id => {
      const div = document.createElement('div');
      div.className = 'admin-person';
      const isMe = id === deviceId;
      div.innerHTML = `<span class="id" style="flex:1">${escapeHtml(id)}</span>
        <span class="admin-badge">${isMe ? 'ВЫ' : 'ADMIN'}</span>
        ${!isMe ? '<button class="admin-btn danger" style="padding:4px 10px;font-size:11px">✕</button>' : ''}`;
      const btn = div.querySelector('button');
      if (btn) btn.addEventListener('click', () => {
        if (confirm('Убрать админа ' + id + '?')) {
          admins = admins.filter(a => a !== id);
          persistAdmins();
          renderAdminList();
        }
      });
      adminListEl.appendChild(div);
    });
  }
  function openAdmin() {
    if (!adminMode) { alert('Нет доступа'); return; }
    adminMyId.textContent = deviceId;
    adminTopicInput.value = '';
    adminLive.style.display = 'none';
    renderAdminLog();
    renderAdminOnline();
    renderAdminList();
    adminOverlay.classList.add('open');
  }
  function closeAdmin() { adminOverlay.classList.remove('open'); }

  function adminSubscribe(topic) {
    if (!client || !client.connected) { alert('Нет сети'); return; }
    try {
      client.subscribe(topic);
      if (!adminSubscriptions.includes(topic)) adminSubscriptions.push(topic);
      adminLive.style.display = 'inline';
      alert('Подписан на ' + topic);
    } catch (e) { alert('Ошибка: ' + e.message); }
  }
  function adminUnsubAll() {
    if (!client || !client.connected) return;
    adminSubscriptions.forEach(t => { try { client.unsubscribe(t); } catch (e) {} });
    adminSubscriptions = [];
    adminLive.style.display = 'none';
    alert('Отписан от всех админ-топиков');
  }

  // ============ MQTT ============
  function connect() {
    if (connectedOnce && client && client.connected) return Promise.resolve();
    if (connecting) {
      return new Promise((resolve) => {
        const check = setInterval(() => {
          if (connectedOnce && client && client.connected) { clearInterval(check); resolve(); }
        }, 100);
        setTimeout(() => { clearInterval(check); resolve(); }, 5000);
      });
    }
    connecting = true;
    return new Promise((resolve, reject) => {
      try {
        client = mqtt.connect('wss://broker.emqx.io:8084/mqtt', {
          clientId: 'max_' + Math.random().toString(16).slice(2, 10),
          connectTimeout: 5000, reconnectPeriod: 3000
        });
      } catch (e) { connecting = false; reject(e); return; }
      const done = (ok) => {
        connecting = false;
        if (ok) {
          connectedOnce = true;
          statusEl.textContent = 'онлайн';
          statusEl.classList.remove('off');
          startPresence();
          if (client && client.connected) {
            try { client.subscribe(INVITE_PREFIX + deviceId); } catch (e) {}
            if (adminMode) adminSubscriptions.forEach(t => { try { client.subscribe(t); } catch (e) {} });
          }
          resolve();
        } else {
          statusEl.textContent = 'ошибка сети';
          statusEl.classList.add('off');
          reject(new Error('connect failed'));
        }
      };
      const timer = setTimeout(() => done(false), 6000);
      client.on('connect', () => { clearTimeout(timer); done(true); });
      client.on('error', () => { clearTimeout(timer); done(false); });
      client.on('close', () => { statusEl.textContent = 'отключено'; statusEl.classList.add('off'); });
      client.on('message', (topic, payload) => {
        try {
          const data = JSON.parse(payload.toString());
          if (adminMode && adminSubscriptions.includes(topic)) adminLogMessage(topic, data);
          if (topic === PRESENCE_TOPIC) {
            handlePresence(data);
            return;
          }
          if (topic === INVITE_PREFIX + deviceId) { handleInvite(data); return; }
          if (topic.startsWith('max-voice-signal/')) { handleVoiceSignal(topic, data); return; }
          if (!activeChat) return;
          if (topic !== ROOM_PREFIX + activeChat) return;
          if (data.id && (history[activeChat] || []).some(x => x.id === data.id)) return;
          const mine = !data.isBot && data.from === profile.name;
          pushHistory(activeChat, data);
          renderMessage(data, mine);
          if (!mine) playNotifySound();
          processBots(activeChat, data);
        } catch (e) {}
      });
    });
  }
  function openChat(chatId) {
    const chat = chats.find(c => c.id === chatId);
    if (!chat) return;
    if (activeChat && voiceJoined && activeChat !== chatId) leaveVoiceRoom();
    activeChat = chatId;
    localStorage.setItem(STORAGE_LAST_CHAT, chatId);
    chatTitle.textContent = chat.name;
    messagesEl.innerHTML = '';
    const hist = history[chatId] || [];
    if (!hist.length) messagesEl.innerHTML = '<div class="empty">Нет сообщений</div>';
    else hist.forEach(m => renderMessage(m, !m.isBot && m.from === profile.name, false));
    renderChats();
    document.body.classList.add('chat-open');

    if (chat.type === 'voice') {
      inputArea.style.display = 'none';
      voiceRoom.classList.add('active');
      resetVoiceUI();
      voiceRoomChat = chatId;
    } else {
      voiceRoom.classList.remove('active');
      inputArea.style.display = 'flex';
      voiceRoomChat = null;
      msgInput.focus();
    }

    if (!chatId.startsWith('bot_')) {
      connect().then(() => {
        if (client && client.connected) {
          try { client.subscribe(ROOM_PREFIX + chatId); } catch (e) {}
        }
      }).catch(() => { statusEl.textContent = 'оффлайн (локально)'; statusEl.classList.add('off'); });
    } else {
      statusEl.textContent = 'бот-чат';
    }
  }
  function closeChat() { document.body.classList.remove('chat-open'); }

  function renderMessage(m, mine, scroll = true) {
    const empty = messagesEl.querySelector('.empty');
    if (empty) empty.remove();
    const row = document.createElement('div');
    row.className = 'msg-row ' + (mine ? 'mine' : 'theirs');
    const av = document.createElement('div');
    av.className = 'avatar small';
    if (m.photo) av.innerHTML = `<img src="${m.photo}" alt="">`;
    else av.textContent = m.emoji || '🙂';

    const div = document.createElement('div');
    div.className = 'msg ' + (mine ? 'mine' : 'theirs');

    let content = '';
    if (!mine) content += `<div class="sender">${escapeHtml(m.from)}${m.isBot ? ' 🤖' : ''}</div>`;
    if (m.type === 'photo' && m.image) {
      content += `<img class="msg-photo" src="${m.image}" alt="фото" onclick="window.open(this.src,'_blank')">`;
    } else if (m.type === 'voice' && m.audio) {
      content += `<audio controls src="${m.audio}"></audio>`;
    } else if (m.type === 'invite') {
      content += `<div class="msg-invite">🎙️ Приглашение в канал «${escapeHtml(m.chatName || '')}»</div>`;
      content += `<button onclick="window.__acceptInvite('${m.chatId || ''}')">Перейти</button>`;
    } else {
      content += escapeHtml(m.text || '');
    }
    content += `<span class="msg-time">${m.time}</span>`;
    div.innerHTML = content;

    if (mine) { row.appendChild(div); row.appendChild(av); }
    else { row.appendChild(av); row.appendChild(div); }
    messagesEl.appendChild(row);
    if (scroll) messagesEl.scrollTop = messagesEl.scrollHeight;
  }

  window.__acceptInvite = function(chatId) {
    const chat = chats.find(c => c.id === chatId);
    if (chat) openChat(chat.id); else alert('Канал не найден');
  };

  function showTyping(chatId, botName) {
    if (activeChat !== chatId) return;
    const existing = messagesEl.querySelector('.typing-indicator');
    if (existing) existing.remove();
    const div = document.createElement('div');
    div.className = 'typing-indicator';
    div.innerHTML = '<span></span><span></span><span></span>';
    messagesEl.appendChild(div);
    messagesEl.scrollTop = messagesEl.scrollHeight;
  }
  function hideTyping() {
    const t = messagesEl.querySelector('.typing-indicator');
    if (t) t.remove();
  }

  function processBots(chatId, msg) {
    if (msg.isBot) return;
    if (msg.type === 'photo' || msg.type === 'voice' || msg.type === 'invite') return;
    const activeBots = bots.filter(b => b.enabled && b.chatId === chatId);
    activeBots.forEach(bot => {
      let matched = false;
      let replies = bot.replies && bot.replies.length ? bot.replies : ['...'];
      const textLower = (msg.text || '').toLowerCase().trim();
      if (bot.trigger === 'any') matched = true;
      else matched = textLower.includes(bot.trigger.toLowerCase());
      if (!matched) return;

      showTyping(chatId, bot.name);
      const delay = 600 + Math.random() * 1200;
      setTimeout(() => {
        hideTyping();
        let reply = replies[Math.floor(Math.random() * replies.length)];
        if (reply === 'echo') reply = msg.text;
        if (reply === 'time') {
          reply = 'Сейчас ' + new Date().toLocaleTimeString('ru-RU', { hour:'2-digit', minute:'2-digit' });
        }
        const botMsg = {
          from: bot.name, emoji: bot.emoji, text: reply,
          time: new Date().toLocaleTimeString('ru-RU', { hour:'2-digit', minute:'2-digit' }),
          id: Date.now() + '_' + Math.random().toString(16).slice(2,6), isBot: true
        };
        pushHistory(chatId, botMsg);
        if (activeChat === chatId) { renderMessage(botMsg, false); playNotifySound(); }
      }, delay);
    });
  }

  function sendMessage() {
    const text = msgInput.value.trim();
    if (!text || !activeChat) return;
    const msg = {
      from: profile.name, emoji: profile.emoji, photo: profile.photo || null, text,
      time: new Date().toLocaleTimeString('ru-RU', { hour:'2-digit', minute:'2-digit' }),
      id: Date.now() + '_' + Math.random().toString(16).slice(2,6)
    };
    sendMsg(msg);
    msgInput.value = '';
  }
  function sendMsg(msg) {
    if (!activeChat) return;
    if (!activeChat.startsWith('bot_')) {
      if (client && client.connected) {
        try { client.publish(ROOM_PREFIX + activeChat, JSON.stringify(msg)); } catch (e) {}
      }
    }
    pushHistory(activeChat, msg);
    renderMessage(msg, true);
    playSendSound();
    processBots(activeChat, msg);
  }

  function sendPhoto(file) {
    if (!file || !file.type.startsWith('image/')) { alert('Выбери изображение'); return; }
    if (file.size > 8 * 1024 * 1024) { alert('Файл слишком большой (макс 8 МБ)'); return; }
    processImage(file, (dataUrl) => {
      if (!dataUrl) { alert('Не удалось обработать фото'); return; }
      const msg = {
        from: profile.name, emoji: profile.emoji, photo: profile.photo || null,
        type: 'photo', image: dataUrl,
        time: new Date().toLocaleTimeString('ru-RU', { hour:'2-digit', minute:'2-digit' }),
        id: Date.now() + '_' + Math.random().toString(16).slice(2,6)
      };
      sendMsg(msg);
    }, 800, 0.75);
  }

  function startRecording() {
    if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
      alert('Запись голоса не поддерживается в этом браузере'); return;
    }
    if (mediaRecorder && mediaRecorder.state === 'recording') return;
    navigator.mediaDevices.getUserMedia({ audio: true }).then((stream) => {
      recordedChunks = []; recordingCancelled = false;
      const options = { mimeType: 'audio/webm;codecs=opus' };
      if (!MediaRecorder.isTypeSupported(options.mimeType)) {
        options.mimeType = MediaRecorder.isTypeSupported('audio/webm') ? 'audio/webm' :
                          (MediaRecorder.isTypeSupported('audio/mp4') ? 'audio/mp4' : '');
        if (!options.mimeType) delete options.mimeType;
      }
      mediaRecorder = new MediaRecorder(stream, options);
      mediaRecorder.ondataavailable = (e) => { if (e.data.size > 0) recordedChunks.push(e.data); };
      mediaRecorder.onstop = () => {
        stream.getTracks().forEach(t => t.stop());
        if (recordingCancelled) { cleanupRecording(); return; }
        const blob = new Blob(recordedChunks, { type: mediaRecorder.mimeType || 'audio/webm' });
        if (blob.size < 500) { cleanupRecording(); alert('Запись слишком короткая'); return; }
        const reader = new FileReader();
        reader.onload = () => {
          const msg = {
            from: profile.name, emoji: profile.emoji, photo: profile.photo || null,
            type: 'voice', audio: reader.result,
            time: new Date().toLocaleTimeString('ru-RU', { hour:'2-digit', minute:'2-digit' }),
            id: Date.now() + '_' + Math.random().toString(16).slice(2,6)
          };
          sendMsg(msg); cleanupRecording();
        };
        reader.readAsDataURL(blob);
      };
      mediaRecorder.start();
      recordingStart = Date.now();
      recordingTimer = setInterval(() => {
        const sec = Math.floor((Date.now() - recordingStart) / 1000);
        recordingTime.textContent = Math.floor(sec / 60) + ':' + String(sec % 60).padStart(2, '0');
        if (sec >= 60) stopRecording();
      }, 250);
      recordingBar.classList.add('active');
      micBtn.classList.add('recording');
      recordingTime.textContent = '0:00';
    }).catch((e) => {
      alert('Не удалось получить доступ к микрофону: ' + (e.message || e.name));
    });
  }
  function stopRecording() {
    if (mediaRecorder && mediaRecorder.state === 'recording') mediaRecorder.stop();
  }
  function cancelRecording() {
    recordingCancelled = true;
    if (mediaRecorder && mediaRecorder.state === 'recording') mediaRecorder.stop();
    else cleanupRecording();
  }
  function cleanupRecording() {
    if (recordingTimer) { clearInterval(recordingTimer); recordingTimer = null; }
    recordingBar.classList.remove('active');
    micBtn.classList.remove('recording');
    mediaRecorder = null; recordedChunks = []; recordingCancelled = false;
  }

  // ================= VOICE ROOM =================
  function resetVoiceUI() {
    voiceStatus.textContent = 'не подключён';
    voiceParticipants.innerHTML = '';
    voiceJoinBtn.style.display = 'inline-block';
    voiceMuteBtn.style.display = 'none';
    voiceLeaveBtn.style.display = 'none';
    voiceMuteBtn.classList.remove('active');
    voiceMuteBtn.textContent = '🔇 Микрофон';
  }
  function voiceSignalTopic(chatId) { return 'max-voice-signal/' + chatId; }

  async function joinVoiceRoom() {
    if (!voiceRoomChat || voiceJoined) return;
    if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
      alert('Микрофон не поддерживается'); return;
    }
    try { voiceLocalStream = await navigator.mediaDevices.getUserMedia({ audio: true }); }
    catch (e) { alert('Нет доступа к микрофону: ' + (e.message || e.name)); return; }
    await connect();
    if (!client || !client.connected) { alert('Нет сети'); return; }
    voiceSignalingTopic = voiceSignalTopic(voiceRoomChat);
    try { client.subscribe(voiceSignalingTopic); } catch (e) {}
    voiceJoined = true; voiceMuted = false;
    voiceStatus.textContent = 'в комнате';
    voiceJoinBtn.style.display = 'none';
    voiceMuteBtn.style.display = 'inline-block';
    voiceLeaveBtn.style.display = 'inline-block';
    publishVoiceSignal({ type: 'join', peerId: myPeerId, name: profile.name, emoji: profile.emoji });
    renderVoiceParticipants();
  }
  function leaveVoiceRoom() {
    if (!voiceJoined) return;
    publishVoiceSignal({ type: 'leave', peerId: myPeerId });
    Object.keys(voicePeers).forEach(pid => closePeer(pid));
    voicePeers = {};
    if (voiceLocalStream) { voiceLocalStream.getTracks().forEach(t => t.stop()); voiceLocalStream = null; }
    if (voiceSignalingTopic && client && client.connected) {
      try { client.unsubscribe(voiceSignalingTopic); } catch (e) {}
    }
    voiceSignalingTopic = null; voiceJoined = false; voiceMuted = false;
    if (voiceRoomChat) resetVoiceUI();
  }
  function toggleMute() {
    if (!voiceLocalStream) return;
    voiceMuted = !voiceMuted;
    voiceLocalStream.getAudioTracks().forEach(t => { t.enabled = !voiceMuted; });
    voiceMuteBtn.classList.toggle('active', voiceMuted);
    voiceMuteBtn.textContent = voiceMuted ? '🔊 Включить' : '🔇 Микрофон';
    publishVoiceSignal({ type: 'mute', peerId: myPeerId, muted: voiceMuted });
    renderVoiceParticipants();
  }
  function publishVoiceSignal(obj) {
    if (!client || !client.connected || !voiceSignalingTopic) return;
    try { client.publish(voiceSignalingTopic, JSON.stringify(obj)); } catch (e) {}
  }
  function handleVoiceSignal(topic, data) {
    if (!voiceJoined) return;
    if (topic !== voiceSignalingTopic) return;
    if (data.peerId === myPeerId) return;
    if (data.type === 'join') ensurePeer(data.peerId, data.name, data.emoji, true);
    else if (data.type === 'leave') closePeer(data.peerId);
    else if (data.type === 'offer') {
      ensurePeer(data.peerId, data.name, data.emoji, false).then(peer => {
        peer.pc.setRemoteDescription(new RTCSessionDescription(data.sdp));
        return peer.pc.createAnswer();
      }).then(answer => {
        return voicePeers[data.peerId].pc.setLocalDescription(answer);
      }).then(() => {
        publishVoiceSignal({
          type: 'answer', peerId: myPeerId,
          sdp: voicePeers[data.peerId].pc.localDescription,
          name: profile.name, emoji: profile.emoji
        });
      }).catch(e => console.warn('offer handling', e));
    } else if (data.type === 'answer') {
      const peer = voicePeers[data.peerId];
      if (peer) peer.pc.setRemoteDescription(new RTCSessionDescription(data.sdp)).catch(e => {});
    } else if (data.type === 'ice') {
      const peer = voicePeers[data.peerId];
      if (peer && data.candidate) peer.pc.addIceCandidate(new RTCIceCandidate(data.candidate)).catch(e => {});
    } else if (data.type === 'mute') {
      const peer = voicePeers[data.peerId];
      if (peer) { peer.muted = !!data.muted; renderVoiceParticipants(); }
    }
  }
  function ensurePeer(peerId, name, emoji, initiator) {
    if (voicePeers[peerId]) {
      voicePeers[peerId].name = name; voicePeers[peerId].emoji = emoji;
      renderVoiceParticipants();
      return Promise.resolve(voicePeers[peerId]);
    }
    const pc = new RTCPeerConnection({ iceServers: [{ urls: 'stun:stun.l.google.com:19302' }] });
    const audio = new Audio(); audio.autoplay = true;
    const peer = { pc, audio, name, emoji, muted: false };
    voicePeers[peerId] = peer;
    if (voiceLocalStream) voiceLocalStream.getTracks().forEach(t => pc.addTrack(t, voiceLocalStream));
    pc.onicecandidate = (e) => { if (e.candidate) publishVoiceSignal({ type: 'ice', peerId: myPeerId, candidate: e.candidate }); };
    pc.ontrack = (e) => { audio.srcObject = e.streams[0]; audio.play().catch(() => {}); };
    pc.onconnectionstatechange = () => {
      if (pc.connectionState === 'failed' || pc.connectionState === 'disconnected') closePeer(peerId);
    };
    renderVoiceParticipants();
    if (initiator) {
      pc.createOffer().then(offer => pc.setLocalDescription(offer)).then(() => {
        publishVoiceSignal({ type: 'offer', peerId: myPeerId, sdp: pc.localDescription, name: profile.name, emoji: profile.emoji });
      }).catch(e => console.warn('createOffer', e));
    }
    return Promise.resolve(peer);
  }
  function closePeer(peerId) {
    const peer = voicePeers[peerId];
    if (!peer) return;
    try { peer.pc.close(); } catch (e) {}
    try { peer.audio.pause(); peer.audio.srcObject = null; } catch (e) {}
    delete voicePeers[peerId];
    renderVoiceParticipants();
  }
  function renderVoiceParticipants() {
    voiceParticipants.innerHTML = '';
    const selfDiv = document.createElement('div');
    selfDiv.className = 'voice-participant' + (voiceMuted ? ' muted' : '');
    selfDiv.innerHTML = `<span class="dot"></span>${escapeHtml(profile.name)} (вы)`;
    voiceParticipants.appendChild(selfDiv);
    Object.keys(voicePeers).forEach(pid => {
      const p = voicePeers[pid];
      const div = document.createElement('div');
      div.className = 'voice-participant' + (p.muted ? ' muted' : '');
      div.innerHTML = `<span class="dot"></span>${escapeHtml(p.emoji || '🙂')} ${escapeHtml(p.name || 'Участник')}`;
      voiceParticipants.appendChild(div);
    });
  }

  // ================= Settings =================
  function renderBotsList() {
    botsListEl.innerHTML = '';
    bots.forEach(bot => {
      const div = document.createElement('div');
      div.className = 'bot-item';
      const chat = chats.find(c => c.id === bot.chatId);
      div.innerHTML = `
        <div class="emoji">${bot.emoji}</div>
        <div class="info">
          <div class="name">${escapeHtml(bot.name)}</div>
          <div class="desc">${escapeHtml(bot.trigger)} → ${bot.replies.map(r => escapeHtml(r)).join(' | ')} • ${escapeHtml(chat ? chat.name : bot.chatId)}</div>
        </div>
        <div class="bot-actions">
          <button class="${bot.enabled ? 'on' : ''}" title="Вкл/Выкл">${bot.enabled ? 'Вкл' : 'Выкл'}</button>
          <button class="del" title="Удалить">🗑️</button>
        </div>
      `;
      const btns = div.querySelectorAll('.bot-actions button');
      btns[0].addEventListener('click', () => { bot.enabled = !bot.enabled; persistBots(); renderBotsList(); });
      btns[1].addEventListener('click', () => {
        if (confirm('Удалить бота «' + bot.name + '»?')) {
          bots = bots.filter(b => b.id !== bot.id);
          persistBots();
          renderBotsList();
        }
      });
      botsListEl.appendChild(div);
    });
  }

  function openBotForm() {
    botChat.innerHTML = '';
    chats.forEach(c => {
      const o = document.createElement('option');
      o.value = c.id; o.textContent = c.name;
      botChat.appendChild(o);
    });
    botName.value = '';
    botEmoji.value = '🤖';
    botTrigger.value = 'any';
    botReplies.value = 'Привет!|Как дела?|Что нового?';
    botForm.style.display = 'flex';
    botName.focus();
  }
  function saveBot() {
    const name = botName.value.trim();
    const emoji = botEmoji.value.trim() || '🤖';
    const chatId = botChat.value;
    const trigger = botTrigger.value.trim() || 'any';
    const repliesRaw = botReplies.value.trim();
    if (!name) { alert('Введи имя бота'); return; }
    if (!repliesRaw) { alert('Введи хотя бы один ответ'); return; }
    const replies = repliesRaw.split('|').map(r => r.trim()).filter(Boolean);
    if (!replies.length) { alert('Введи хотя бы один ответ'); return; }
    const bot = {
      id: 'bot_' + Date.now() + '_' + Math.random().toString(16).slice(2,6),
      name, emoji, desc: 'Пользовательский бот',
      enabled: true, chatId, trigger, replies
    };
    bots.push(bot);
    persistBots();
    renderBotsList();
    botForm.style.display = 'none';
  }

  function openSettings() {
    soundEnabledEl.checked = settings.soundEnabled;
    notifySoundEl.value = settings.notifySound;
    sendSoundEl.value = settings.sendSound;
    volumeEl.value = settings.volume;
    renderBotsList();
    botForm.style.display = 'none';
    newChatForm.style.display = 'none';
    installBtn.style.display = deferredInstallPrompt ? 'inline-block' : 'none';
    openAdminBtn.style.display = adminMode ? 'inline-block' : 'none';
    settingsModal.classList.add('open');
  }
  function closeSettings() { settingsModal.classList.remove('open'); }

  let pendingChatType = 'text';
  function openNewChatForm(type) {
    pendingChatType = type;
    newChatForm.style.display = 'block';
    newChatName.value = '';
    newChatName.placeholder = type === 'voice' ? 'Название голосового канала' : 'Название чата';
    newChatName.focus();
  }
  function createChat() {
    const name = newChatName.value.trim();
    if (!name) { alert('Введи название'); return; }
    if (chats.some(c => c.name.toLowerCase() === name.toLowerCase())) { alert('Уже есть'); return; }
    const id = (pendingChatType === 'voice' ? 'voice_' : 'chat_') + Date.now() + '_' + Math.random().toString(16).slice(2, 6);
    chats.push({ id, name, type: pendingChatType }); persistChats(); renderChats();
    newChatForm.style.display = 'none'; newChatName.value = '';
    closeSettings(); openChat(id);
  }

  function setupPWA() {
    window.addEventListener('beforeinstallprompt', (e) => { e.preventDefault(); deferredInstallPrompt = e; });
    window.addEventListener('appinstalled', () => { deferredInstallPrompt = null; });
    if (installBtn) {
      installBtn.addEventListener('click', async () => {
        if (!deferredInstallPrompt) {
          alert('Открой в Chrome/Edge и нажми "Установить" в адресной строке, или в Safari — "На экран Домой".');
          return;
        }
        deferredInstallPrompt.prompt();
        const choice = await deferredInstallPrompt.userChoice;
        if (choice.outcome === 'accepted') deferredInstallPrompt = null;
      });
    }
    const manifest = {
      name: 'MAX Messenger', short_name: 'MAX',
      description: 'Мессенджер в браузере', start_url: '.', scope: '.',
      display: 'standalone', background_color: '#0f0f1a', theme_color: '#1a1a2e',
      icons: [{
        src: "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='96' fill='%231a1a2e'/%3E%3Crect x='96' y='96' width='320' height='320' rx='80' fill='%236c5ce7'/%3E%3Ctext x='256' y='300' font-family='Arial' font-size='140' font-weight='700' fill='%23fff' text-anchor='middle'%3EMAX%3C/text%3E%3C/svg%3E",
        sizes: '512x512', type: 'image/svg+xml', purpose: 'any'
      }]
    };
    const blob = new Blob([JSON.stringify(manifest)], { type: 'application/json' });
    const link = document.createElement('link');
    link.rel = 'manifest';
    link.href = URL.createObjectURL(blob);
    document.head.appendChild(link);
  }

  function bindEvents() {
    editProfileBtn.addEventListener('click', openProfileEdit);
    cancelProfileBtn.addEventListener('click', () => { profileEdit.style.display = 'none'; });
    saveProfileBtn.addEventListener('click', () => {
      profile.name = nameInput.value.trim() || 'Аноним';
      profile.status = statusInput.value.trim();
      profile.emoji = emojiSelect.value;
      persistProfile(); renderProfileUI();
      profileEdit.style.display = 'none';
      publishPresence();
      if (activeChat) openChat(activeChat);
    });
    myAvatar.addEventListener('click', () => {
      if (profile.photo) { openProfileEdit(); return; }
      const idx = EMOJIS.indexOf(profile.emoji);
      profile.emoji = EMOJIS[(idx + 1) % EMOJIS.length];
      persistProfile(); renderProfileUI(); publishPresence();
    });
    photoInput.addEventListener('change', () => {
      const file = photoInput.files && photoInput.files[0];
      if (!file) return;
      if (!file.type.startsWith('image/')) { alert('Выбери изображение'); return; }
      processImage(file, (dataUrl) => {
        if (!dataUrl) { alert('Ошибка обработки'); return; }
        profile.photo = dataUrl; persistProfile(); renderProfileUI(); publishPresence();
        clearPhotoBtn.style.display = 'inline-block';
      });
    });
    clearPhotoBtn.addEventListener('click', () => {
      profile.photo = null; persistProfile(); renderProfileUI(); publishPresence();
      clearPhotoBtn.style.display = 'none'; photoInput.value = '';
    });
    sendBtn.addEventListener('click', sendMessage);
    msgInput.addEventListener('keydown', (e) => { if (e.key === 'Enter') sendMessage(); });
    attachBtn.addEventListener('click', () => chatPhotoInput.click());
    chatPhotoInput.addEventListener('change', () => {
      const file = chatPhotoInput.files && chatPhotoInput.files[0];
      chatPhotoInput.value = '';
      if (file) sendPhoto(file);
    });
    micBtn.addEventListener('click', () => {
      if (mediaRecorder && mediaRecorder.state === 'recording') stopRecording();
      else startRecording();
    });
    stopRecBtn.addEventListener('click', stopRecording);
    cancelRecBtn.addEventListener('click', cancelRecording);
    voiceJoinBtn.addEventListener('click', joinVoiceRoom);
    voiceMuteBtn.addEventListener('click', toggleMute);
    voiceLeaveBtn.addEventListener('click', leaveVoiceRoom);
    settingsBtn.addEventListener('click', openSettings);
    closeSettingsBtn.addEventListener('click', closeSettings);
    settingsModal.addEventListener('click', (e) => { if (e.target === settingsModal) closeSettings(); });
    soundEnabledEl.addEventListener('change', () => { settings.soundEnabled = soundEnabledEl.checked; persistSettings(); });
    notifySoundEl.addEventListener('change', () => { settings.notifySound = notifySoundEl.value; persistSettings(); });
    sendSoundEl.addEventListener('change', () => { settings.sendSound = sendSoundEl.value; persistSettings(); });
    volumeEl.addEventListener('input', () => { settings.volume = parseFloat(volumeEl.value); persistSettings(); });
    testNotifyBtn.addEventListener('click', playNotifySound);
    testSendBtn.addEventListener('click', playSendSound);

    wallpaperInput.addEventListener('change', () => {
      const file = wallpaperInput.files && wallpaperInput.files[0];
      wallpaperInput.value = '';
      if (!file) return;
      if (!file.type.startsWith('image/')) { alert('Выбери изображение'); return; }
      if (file.size > 10 * 1024 * 1024) { alert('Слишком большой файл (макс 10 МБ)'); return; }
      processImage(file, (dataUrl) => {
        if (!dataUrl) { alert('Не удалось обработать'); return; }
        try { localStorage.setItem(STORAGE_WALLPAPER, dataUrl); }
        catch (e) { alert('Не хватает места в localStorage'); return; }
        wallpaper = dataUrl;
        applyWallpaper();
        alert('Обои установлены!');
      }, 1200, 0.8);
    });
    clearWallpaperBtn.addEventListener('click', () => {
      wallpaper = null;
      localStorage.removeItem(STORAGE_WALLPAPER);
      applyWallpaper();
    });

    addBotBtn.addEventListener('click', openBotForm);
    cancelBotBtn.addEventListener('click', () => { botForm.style.display = 'none'; });
    saveBotBtn.addEventListener('click', saveBot);

    addChatBtn.addEventListener('click', () => openNewChatForm('text'));
    addVoiceChatBtn.addEventListener('click', () => openNewChatForm('voice'));
    cancelChatBtn.addEventListener('click', () => { newChatForm.style.display = 'none'; newChatName.value = ''; });
    createChatBtn.addEventListener('click', createChat);
    newChatName.addEventListener('keydown', (e) => { if (e.key === 'Enter') createChat(); });
    clearHistoryBtn.addEventListener('click', () => {
      if (!confirm('Очистить всю историю?')) return;
      history = {}; persistHistory(); renderChats();
      if (activeChat) openChat(activeChat);
    });
    if (backBtn) backBtn.addEventListener('click', closeChat);
    refreshPeopleBtn.addEventListener('click', () => { publishPresence(); renderPeople(); });
    window.addEventListener('beforeunload', () => { if (voiceJoined) leaveVoiceRoom(); });

    let logoClicks = 0;
    let logoClickTimer = null;
    logo.addEventListener('click', () => {
      logoClicks++;
      if (logoClickTimer) clearTimeout(logoClickTimer);
      logoClickTimer = setTimeout(() => { logoClicks = 0; }, 1200);
      if (logoClicks >= 5) {
        logoClicks = 0;
        if (logoClickTimer) clearTimeout(logoClickTimer);
        if (adminMode) openAdmin();
        else alert('У вас нет доступа к админ-панели');
      }
    });
    if (openAdminBtn) openAdminBtn.addEventListener('click', () => { closeSettings(); openAdmin(); });
    adminCloseBtn.addEventListener('click', closeAdmin);
    adminOverlay.addEventListener('click', (e) => { if (e.target === adminOverlay) closeAdmin(); });
    adminSubscribeBtn.addEventListener('click', () => {
      const t = adminTopicInput.value.trim();
      if (!t) { alert('Введи топик'); return; }
      adminSubscribe(t);
    });
    adminUnsubAllBtn.addEventListener('click', adminUnsubAll);
    adminSubAllBtn.addEventListener('click', () => adminSubscribe(ROOM_PREFIX + '#'));
    adminSubPresenceBtn.addEventListener('click', () => adminSubscribe(PRESENCE_TOPIC));
    adminClearLogBtn.addEventListener('click', () => { adminLog = []; renderAdminLog(); });
    adminExportLogBtn.addEventListener('click', () => {
      const blob = new Blob([JSON.stringify(adminLog, null, 2)], { type: 'application/json' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'max-admin-log-' + Date.now() + '.json';
      a.click();
    });
    adminAddAdminBtn.addEventListener('click', () => {
      const id = adminAddIdInput.value.trim();
      if (!id) return;
      if (admins.includes(id)) { alert('Уже админ'); return; }
      admins.push(id);
      persistAdmins();
      adminAddIdInput.value = '';
      renderAdminList();
    });
  }

  function init() {
    EMOJIS.forEach(e => {
      const o = document.createElement('option'); o.value = e; o.textContent = e;
      emojiSelect.appendChild(o);
    });
    initDevice();
    initProfile();
    initOtherState();
    bindEvents();
    renderProfileUI();
    renderChats();
    renderPeople();
    setupPWA();
    statusEl.textContent = 'готов';
    connect().catch(() => {});
    const lastChat = localStorage.getItem(STORAGE_LAST_CHAT);
    if (lastChat && chats.some(c => c.id === lastChat)) openChat(lastChat);
  }

  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', init);
  else init();
})();
</script>
</body>
</html>
