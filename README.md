<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Breakout — Playable in Browser</title>
  <style>
    :root{
      --bg:#0b1220;
      --panel:#0f1724;
      --accent:#22c1c3;
      --brick1:#fb7185;
      --brick2:#f59e0b;
      --brick3:#34d399;
      --text:#e6eef6;
      --muted:#9fb0c7;
    }
    html,body{height:100%;margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;}
    body{
      display:flex;
      align-items:center;
      justify-content:center;
      background: linear-gradient(180deg,var(--bg), #071021 120%);
      color:var(--text);
      padding:20px;
    }
    .game-wrap{
      background:linear-gradient(180deg,var(--panel), #071428);
      border-radius:16px;
      padding:14px;
      box-shadow: 0 10px 30px rgba(2,6,23,0.6);
      width:820px;
      max-width:calc(100vw - 40px);
    }
    header{
      display:flex;
      justify-content:space-between;
      align-items:center;
      gap:12px;
      margin-bottom:10px;
    }
    h1{font-size:18px;margin:0}
    .controls{display:flex;gap:8px;align-items:center}
    button{
      background:transparent;border:1px solid rgba(255,255,255,0.06);
      color:var(--muted);padding:8px 12px;border-radius:10px;
      cursor:pointer;font-weight:600;
    }
    button.primary{background:linear-gradient(90deg,var(--accent),#60e0df); color:#012; border:0}
    .meta{font-size:13px;color:var(--muted)}
    .canvas-wrap{display:flex;gap:12px;align-items:flex-start}
    canvas{background:linear-gradient(180deg,#071427,#082033);border-radius:8px;display:block}
    .side{
      width:220px;color:var(--muted);font-size:13px;padding-top:6px;
    }
    .stat{margin-bottom:10px}
    .hint{font-size:12px;color:var(--muted);margin-top:6px}
    footer{font-size:12px;color:var(--muted);margin-top:10px;text-align:center}
    .small{font-size:12px;color:var(--muted)}
    .center{text-align:center}
  </style>
</head>
<body
# KLL
Game11
