
[casebattle.html](https://github.com/user-attachments/files/35805685/casebattle.html)

<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Case Battle — CS2 Ultimate Simulator</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        :root {
            --bg-primary: #0b0e14; --bg-secondary: #131720; --bg-card: #1a1f2b; --bg-elevated: #212836;
            --border: #2a3142; --border-hover: #3d4659; --text-primary: #e8edf5; --text-secondary: #8b95a9;
            --accent: #ff6b2b; --accent-glow: rgba(255,107,43,0.25); --green: #2ecc71; --gold: #f1c40f;
            --red: #e74c3c; --blue: #3498db; --purple: #9b59b6; --pink: #ff6b8a;
        }
        body { font-family: 'Inter', sans-serif; background: var(--bg-primary); color: var(--text-primary); min-height: 100vh; overflow-x: hidden; cursor: default; }
        a, button, .case-card, .inv-card, .target-item, .mult-btn, .rarity-btn, .td-user, .preview-card, .sort-btn { cursor: pointer; }
        .bg-animated { position: fixed; inset: 0; z-index: -3; background: radial-gradient(circle at 15% 25%, rgba(255,107,43,0.32) 0%, transparent 45%), radial-gradient(circle at 85% 75%, rgba(52,152,219,0.32) 0%, transparent 45%), radial-gradient(circle at 50% 100%, rgba(155,89,182,0.25) 0%, transparent 60%), linear-gradient(135deg, #151a25 0%, #0b0e14 100%); animation: bgPulse 15s infinite alternate; }
        .bg-orb { position: fixed; border-radius: 50%; filter: blur(100px); z-index: -2; pointer-events: none; opacity: 0.5; }
        .bg-orb.orb1 { width: 500px; height: 500px; background: #ff6b2b; top: -150px; left: -150px; animation: float1 20s infinite ease-in-out; }
        .bg-orb.orb2 { width: 600px; height: 600px; background: #3498db; bottom: -200px; right: -200px; animation: float2 25s infinite ease-in-out; }
        .bg-orb.orb3 { width: 400px; height: 400px; background: #9b59b6; top: 40%; left: 30%; animation: float3 22s infinite ease-in-out; }
        .bg-orb.orb4 { width: 350px; height: 350px; background: #f1c40f; top: 20%; right: 20%; animation: float4 18s infinite ease-in-out; opacity: 0.3; }
        @keyframes float1 { 0%,100% { transform: translate(0,0) scale(1); } 50% { transform: translate(300px,200px) scale(1.2); } }
        @keyframes float2 { 0%,100% { transform: translate(0,0) scale(1); } 50% { transform: translate(-300px,-200px) scale(1.1); } }
        @keyframes float3 { 0%,100% { transform: translate(0,0) scale(1); } 50% { transform: translate(200px,-300px) scale(1.3); } }
        @keyframes float4 { 0%,100% { transform: translate(0,0) scale(1); } 50% { transform: translate(-200px,300px) scale(0.8); } }
        @keyframes bgPulse { 0% { transform: scale(1); } 100% { transform: scale(1.05); } }
        .bg-overlay { position: fixed; inset: 0; z-index: -1; background-image: url('data:image/svg+xml;utf8,<svg width="100" height="100" xmlns="http://www.w3.org/2000/svg"><filter id="noise"><feTurbulence type="fractalNoise" baseFrequency="0.8" numOctaves="4" stitchTiles="stitch"/></filter><rect width="100%" height="100%" filter="url(%23noise)" opacity="0.05"/></svg>'); pointer-events: none; }

        .header { background: rgba(19,23,32,0.85); border-bottom: 1px solid var(--border); padding: 0 32px; height: 64px; display: flex; align-items: center; justify-content: space-between; position: sticky; top: 0; z-index: 100; backdrop-filter: blur(12px); }
        .header-left { display: flex; align-items: center; gap: 30px; }
        .logo { font-size: 20px; font-weight: 800; display: flex; align-items: center; gap: 8px; text-decoration: none; color: var(--text-primary); }
        .logo-icon { width: 32px; height: 32px; background: linear-gradient(135deg,var(--accent),#ff9a5c); border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 16px; box-shadow: 0 0 20px var(--accent-glow); }
        .logo span { color: var(--accent); }
        .online-badge { display: flex; align-items: center; gap: 6px; font-size: 12px; font-weight: 600; color: var(--text-secondary); background: var(--bg-card); padding: 4px 10px; border-radius: 6px; border: 1px solid var(--border); }
        .online-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--green); box-shadow: 0 0 8px var(--green); animation: pulseOnline 2s infinite; }
        @keyframes pulseOnline { 0%,100% { opacity: 1; } 50% { opacity: 0.5; } }
        .nav { display: flex; gap: 4px; }
        .nav a { color: var(--text-secondary); text-decoration: none; font-size: 13px; font-weight: 500; padding: 8px 14px; border-radius: 8px; transition: all .2s; }
        .nav a:hover, .nav a.active { color: var(--text-primary); background: var(--bg-card); }
        .nav a.active { color: var(--accent); }
        .header-right { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
        .balance { background: var(--bg-card); border: 1px solid var(--border); padding: 7px 14px; border-radius: 8px; font-size: 13px; font-weight: 600; color: var(--green); display: flex; align-items: center; gap: 6px; }
        .btn { border: none; font-family: inherit; cursor: pointer; font-weight: 600; font-size: 13px; border-radius: 8px; padding: 9px 16px; transition: all .2s; display: inline-flex; align-items: center; gap: 7px; text-decoration: none; white-space: nowrap; }
        .btn:disabled { opacity: .5; cursor: not-allowed; }
        .btn-ghost { background: transparent; color: var(--text-secondary); border: 1px solid var(--border); }
        .btn-ghost:hover { border-color: var(--border-hover); color: var(--text-primary); }
        .btn-primary { background: linear-gradient(135deg,var(--accent),#ff8f4d); color: #fff; box-shadow: 0 4px 16px var(--accent-glow); }
        .btn-primary:hover:not(:disabled) { transform: translateY(-1px); box-shadow: 0 6px 24px var(--accent-glow); }
        .btn-earn { background: linear-gradient(135deg,#27ae60,#2ecc71); color: #fff; box-shadow: 0 4px 16px rgba(46,204,113,0.3); }
        .btn-earn:hover { transform: translateY(-1px); box-shadow: 0 6px 24px rgba(46,204,113,0.4); }
        .btn-earn:active { transform: scale(0.97); }
        .avatar { width: 34px; height: 34px; border-radius: 50%; background: linear-gradient(135deg,#2c3e50,#4a6274); border: 2px solid var(--border); display: flex; align-items: center; justify-content: center; font-size: 14px; font-weight: 700; user-select: none; overflow: hidden; cursor: pointer; }
        .avatar img { width: 100%; height: 100%; object-fit: cover; }
        .avatar.steam { border-color: #66c0f4; box-shadow: 0 0 8px rgba(102,192,244,0.5); }
        .avatar.guest { border-color: var(--gold); }
        .sound-toggle { background: transparent; border: 1px solid var(--border); color: var(--text-secondary); width: 34px; height: 34px; border-radius: 8px; cursor: pointer; display: flex; align-items: center; justify-content: center; transition: all 0.2s; }
        .sound-toggle:hover { border-color: var(--border-hover); color: var(--text-primary); }
        .sound-toggle.muted { color: var(--red); border-color: rgba(231,76,60,0.4); }

        .content-wrapper { display: flex; justify-content: center; gap: 16px; width: 100%; max-width: 100%; margin: 0 auto; padding: 0 24px; }
        .topdrops-sidebar { width: 260px; flex-shrink: 0; position: sticky; top: 84px; height: calc(100vh - 104px); margin: 20px 0; background: rgba(19,23,32,0.92); border: 1px solid var(--border); border-radius: 12px; padding: 12px; backdrop-filter: blur(12px); display: flex; flex-direction: column; overflow: hidden; box-shadow: 0 4px 24px rgba(0,0,0,0.3); }
        .topdrops-header { font-size: 11px; font-weight: 800; text-transform: uppercase; letter-spacing: 0.5px; color: var(--accent); margin-bottom: 10px; padding: 0 4px 10px; border-bottom: 1px solid var(--border); display: flex; align-items: center; gap: 6px; flex-shrink: 0; }
        .topdrops-header i { animation: pulseFire 1.5s infinite; }
        @keyframes pulseFire { 0%,100% { opacity: 1; } 50% { opacity: 0.5; } }
        .topdrops-list { flex: 1; overflow: hidden; position: relative; }
        .topdrop-entry { position: relative; display: flex; align-items: center; gap: 8px; padding: 6px 8px; background: var(--bg-card); border-radius: 8px; margin-bottom: 6px; border-left: 3px solid var(--rc,var(--blue)); overflow: hidden; }
        .topdrop-entry.animate-in { animation: tdSlideIn 0.35s ease; }
        @keyframes tdSlideIn { from { opacity: 0; transform: translateX(-20px); max-height: 0; margin-bottom: 0; padding-top: 0; padding-bottom: 0; } to { opacity: 1; transform: none; max-height: 60px; } }
        .td-emoji { width: 32px; height: 32px; flex-shrink: 0; display: flex; align-items: center; justify-content: center; }
        .td-emoji img { width: 32px; height: 32px; object-fit: contain; }
        .td-info { flex: 1; overflow: hidden; min-width: 0; }
        .td-name { font-size: 10px; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        .td-price { font-size: 10px; color: var(--gold); font-weight: 700; }
        .td-user { position: absolute; bottom: 3px; right: 4px; font-size: 8px; font-weight: 700; color: var(--accent); background: rgba(11,14,20,0.95); border: 1px solid var(--border-hover); padding: 1px 5px; border-radius: 3px; opacity: 0; transform: translateY(4px); transition: opacity 0.2s, transform 0.2s; max-width: 90%; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
        .topdrop-entry:hover .td-user { opacity: 1; transform: none; }
        .td-user:hover { background: var(--accent); color: #fff; }

        .main { flex: 1; min-width: 0; padding: 28px 0 60px; max-width: none; }
        .section-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 20px; gap: 12px; flex-wrap: wrap; }
        .section-title { font-size: 18px; font-weight: 700; display: flex; align-items: center; gap: 10px; }
        .section-title i { color: var(--accent); }
        .page { display: none; animation: fadeIn 0.3s ease; }
        .page.active { display: block; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: none; } }

        .top-drop-banner { background: linear-gradient(90deg,rgba(241,196,15,0.1),transparent); border: 1px solid var(--gold); border-radius: 12px; padding: 16px 24px; margin-bottom: 24px; display: flex; align-items: center; justify-content: space-between; box-shadow: 0 0 20px rgba(241,196,15,0.15); }
        .top-drop-info { display: flex; align-items: center; gap: 16px; }
        .top-drop-icon { width: 64px; height: 64px; display: flex; align-items: center; justify-content: center; }
        .top-drop-icon img { width: 64px; height: 64px; object-fit: contain; }
        .top-drop-text h4 { color: var(--gold); font-size: 12px; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 4px; }
        .top-drop-text p { font-size: 18px; font-weight: 800; }

        .cases-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px,1fr)); gap: 20px; }
        .case-card { background: var(--bg-card); border: 1px solid var(--border); border-radius: 14px; overflow: hidden; transition: all .25s; position: relative; }
        .case-card:hover { border-color: var(--border-hover); transform: translateY(-4px); box-shadow: 0 16px 40px rgba(0,0,0,.6); }
        .case-image { height: 180px; display: flex; align-items: center; justify-content: center; position: relative; background: radial-gradient(ellipse at 50% 0%,var(--glow,rgba(255,107,43,.15)) 0%,transparent 70%); }
        .case-image img { width: 140px; height: 140px; object-fit: contain; filter: drop-shadow(0 8px 16px rgba(0,0,0,0.5)); }
        .case-info { padding: 14px 16px 16px; }
        .case-name { font-size: 15px; font-weight: 600; margin-bottom: 8px; }
        .case-price { font-size: 15px; font-weight: 700; color: var(--gold); }

        .category-section { margin-bottom: 36px; }
        .category-header { display: flex; align-items: center; gap: 12px; font-size: 17px; font-weight: 800; padding: 12px 18px; border-left: 4px solid currentColor; border-radius: 8px; background: linear-gradient(90deg, rgba(255,255,255,0.05), transparent); margin-bottom: 18px; }
        .category-header .cat-count { font-size: 12px; opacity: 0.55; margin-left: auto; font-weight: 600; letter-spacing: 0.5px; }

        .modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.85); backdrop-filter: blur(6px); z-index: 1000; display: none; align-items: center; justify-content: center; padding: 20px; }
        .modal-overlay.open { display: flex; }
        .modal { background: var(--bg-card); border: 1px solid var(--border); border-radius: 16px; padding: 28px; max-width: 900px; width: 100%; position: relative; max-height: 90vh; overflow-y: auto; }
        .modal-close { position: absolute; top: 15px; right: 15px; background: none; border: none; color: var(--text-secondary); font-size: 24px; cursor: pointer; z-index: 5; }
        .modal-close:hover { color: var(--text-primary); }
        .multipliers { display: flex; justify-content: center; gap: 6px; flex-wrap: wrap; margin-bottom: 20px; }
        .mult-btn { background: var(--bg-secondary); border: 1px solid var(--border); color: var(--text-secondary); font-size: 12px; font-weight: 700; padding: 6px 12px; border-radius: 6px; }
        .mult-btn.active { background: var(--accent); border-color: var(--accent); color: #fff; }

        .sort-bar { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 14px; align-items: center; }
        .sort-label { font-size: 11px; color: var(--text-secondary); font-weight: 600; text-transform: uppercase; letter-spacing: 0.5px; margin-right: 4px; }
        .sort-btn { background: var(--bg-secondary); border: 1px solid var(--border); color: var(--text-secondary); font-size: 11px; font-weight: 600; padding: 5px 10px; border-radius: 6px; transition: 0.2s; }
        .sort-btn.active { background: var(--accent); border-color: var(--accent); color: #fff; }
        .sort-btn:hover:not(.active) { border-color: var(--border-hover); color: var(--text-primary); }

        .preview-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(92px, 1fr)); gap: 8px; margin-bottom: 18px; max-height: 260px; overflow-y: auto; padding-right: 4px; }
        .preview-card { background: var(--bg-secondary); border-radius: 8px; padding: 8px 6px; text-align: center; position: relative; border: 1px solid var(--border); border-top: 2px solid var(--rc, var(--blue)); transition: transform 0.15s; }
        .preview-card:hover { transform: translateY(-2px); border-color: var(--border-hover); }
        .preview-card img { width: 44px; height: 44px; object-fit: contain; }
        .preview-card .pc-name { font-size: 9px; font-weight: 600; margin-top: 4px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        .preview-card .pc-price { font-size: 10px; color: var(--gold); font-weight: 700; }
        .preview-card .pc-chance { position: absolute; inset: 0; background: rgba(11,14,20,0.95); border-radius: 8px; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px; opacity: 0; transition: opacity 0.15s; pointer-events: none; font-size: 9px; color: var(--text-secondary); }
        .preview-card .pc-chance .pc-percent { font-size: 15px; font-weight: 800; color: var(--accent); }
        .preview-card:hover .pc-chance { opacity: 1; }

        .reel-viewport { position: relative; overflow: hidden; background: var(--bg-secondary); border: 1px solid var(--border); border-radius: 12px; padding: 18px 0; margin-bottom: 8px; }
        .reel-viewport::before { content: ''; position: absolute; left: 50%; top: 0; bottom: 0; width: 2px; background: var(--accent); opacity: 0.65; z-index: 4; pointer-events: none; }
        .reel-strip { display: flex; gap: 10px; will-change: transform; }
        .reel-item { border-radius: 10px; background: var(--bg-elevated); border: 1px solid var(--border); display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 4px; flex-shrink: 0; padding: 6px; overflow: hidden; }
        .ri-emoji { display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
        .ri-emoji img { object-fit: contain; }
        .ri-name { font-size: 9px; font-weight: 600; text-align: center; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; width: 100%; }
        .result-grid { display: grid; grid-template-columns: repeat(auto-fill,minmax(110px,1fr)); gap: 12px; }
        .result-card { background: var(--bg-secondary); border: 1px solid var(--border); border-radius: 10px; padding: 12px; text-align: center; }
        .rc-emoji { width: 48px; height: 48px; margin: 0 auto; display: flex; align-items: center; justify-content: center; }
        .rc-emoji img { width: 48px; height: 48px; object-fit: contain; }

        .upgrade-layout { display: grid; grid-template-columns: 1fr 360px 1fr; gap: 20px; align-items: start; }
        .upgrade-panel { background: var(--bg-card); border: 1px solid var(--border); border-radius: 14px; padding: 18px; }
        .upgrade-panel h3 { font-size: 14px; margin-bottom: 12px; display: flex; align-items: center; gap: 8px; }
        .inv-grid { display: grid; grid-template-columns: repeat(auto-fill,minmax(110px,1fr)); gap: 10px; max-height: 520px; overflow-y: auto; padding-right: 4px; }
        .inv-card { background: var(--bg-secondary); border: 1px solid var(--border); border-bottom: 3px solid var(--rc,var(--blue)); border-radius: 10px; padding: 10px; text-align: center; transition: 0.2s; position: relative; }
        .inv-card:hover { transform: translateY(-2px); }
        .inv-card.selected { border-color: var(--accent); background: rgba(255,107,43,0.1); box-shadow: 0 0 12px var(--accent-glow); }
        .inv-card.selected::after { content: '✓'; position: absolute; top: 5px; right: 5px; background: var(--accent); color: #fff; width: 18px; height: 18px; border-radius: 50%; font-size: 10px; display: flex; align-items: center; justify-content: center; font-weight: bold; }
        .inv-emoji { width: 52px; height: 52px; margin: 0 auto; display: flex; align-items: center; justify-content: center; }
        .inv-emoji img { width: 52px; height: 52px; object-fit: contain; }
        .inv-name { font-size: 10px; font-weight: 600; margin: 6px 0 2px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        .inv-price { font-size: 11px; font-weight: 700; color: var(--gold); }

        .upgrade-center { display: flex; flex-direction: column; align-items: center; gap: 14px; }

        .wheel-wrapper { position: relative; width: 280px; height: 280px; }
        .wheel {
            width: 100%; height: 100%; border-radius: 50%;
            border: 5px solid var(--border);
            background: conic-gradient(var(--green) 0deg 180deg, var(--red) 180deg 360deg);
            box-shadow: inset 0 0 30px rgba(0,0,0,0.8), 0 0 30px rgba(0,0,0,0.6);
            position: relative;
            will-change: transform;
        }
        .wheel-labels { position: absolute; inset: 0; pointer-events: none; z-index: 3; }
        .wheel-label { position: absolute; font-size: 9px; font-weight: 800; color: rgba(255,255,255,0.9); text-shadow: 0 0 4px #000; transform: translate(-50%, -50%); }

        .wheel-pointer {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            z-index: 10;
            transform: translate(-50%, -50%) rotate(0deg);
            transform-origin: 50% 50%;
            pointer-events: none;
        }
        .wheel-pointer::before {
            content: '▼';
            position: absolute;
            top: -142px;
            left: -19px;
            font-size: 38px;
            color: var(--accent);
            text-shadow: 0 0 16px var(--accent-glow);
            line-height: 1;
        }
        .wheel-pointer.spinning {
            transition: transform 4.2s cubic-bezier(0.15, 0.85, 0.25, 1);
        }

        .chance-presets { display: flex; gap: 6px; width: 100%; margin-top: 4px; }
        .preset-btn { flex: 1; background: var(--bg-secondary); border: 1px solid var(--border); color: var(--text-secondary); font-size: 11px; font-weight: 700; padding: 6px 4px; border-radius: 6px; transition: 0.2s; }
        .preset-btn.active { border-color: var(--accent); color: var(--accent); background: rgba(255,107,43,0.1); }
        .preset-btn:hover { border-color: var(--border-hover); }
        .preset-config { display: flex; gap: 4px; margin-top: 4px; }
        .preset-config input { width: 100%; background: var(--bg-secondary); border: 1px solid var(--border); border-radius: 4px; color: var(--text-primary); font-size: 10px; text-align: center; padding: 3px; font-family: inherit; }
        .wheel-mode { display: flex; gap: 6px; width: 100%; margin-bottom: 4px; }
        .mode-btn { flex: 1; background: var(--bg-secondary); border: 1px solid var(--border); color: var(--text-secondary); font-size: 11px; font-weight: 600; padding: 6px; border-radius: 6px; transition: 0.2s; }
        .mode-btn.active { background: var(--accent); border-color: var(--accent); color: #fff; }

        .slider-container { width: 100%; background: var(--bg-secondary); padding: 14px; border-radius: 12px; border: 1px solid var(--border); }
        .slider-header { display: flex; justify-content: space-between; font-size: 12px; color: var(--text-secondary); margin-bottom: 10px; font-weight: 600; }
        input[type=range] { width: 100%; accent-color: var(--accent); }
        .upgrade-target-box { width: 100%; background: var(--bg-secondary); border: 1px dashed var(--border); border-radius: 12px; padding: 14px; text-align: center; }
        .upgrade-target-box .inv-emoji { width: 56px; height: 56px; }
        .upgrade-target-box .inv-emoji img { width: 56px; height: 56px; }
        .upgrade-target-box .inv-name { font-size: 13px; margin: 6px 0 2px; }
        .upgrade-target-box .inv-price { font-size: 15px; }

        .target-picker { display: flex; flex-direction: column; gap: 10px; max-height: 560px; }
        .target-search { width: 100%; padding: 10px 12px; background: var(--bg-secondary); border: 1px solid var(--border); border-radius: 8px; color: var(--text-primary); font-size: 13px; outline: none; font-family: inherit; }
        .target-search:focus { border-color: var(--accent); }
        .rarity-filters { display: flex; gap: 6px; flex-wrap: wrap; }
        .rarity-btn { flex: 1; min-width: 50px; padding: 6px 8px; border-radius: 6px; border: 1px solid var(--border); background: var(--bg-secondary); color: var(--text-secondary); font-size: 11px; font-weight: 700; text-align: center; }
        .rarity-btn.active { border-color: var(--accent); color: #fff; }
        .target-list { flex: 1; overflow-y: auto; display: flex; flex-direction: column; gap: 6px; padding-right: 4px; }
        .target-item { display: flex; align-items: center; gap: 10px; padding: 8px 10px; background: var(--bg-secondary); border: 1px solid var(--border); border-radius: 8px; transition: 0.2s; border-left: 3px solid var(--rc,var(--blue)); }
        .target-item:hover { border-color: var(--border-hover); background: var(--bg-elevated); }
        .target-item .ti-img { width: 36px; height: 36px; flex-shrink: 0; }
        .target-item .ti-img img { width: 36px; height: 36px; object-fit: contain; }
        .target-item .ti-info { flex: 1; min-width: 0; }
        .target-item .ti-name { font-size: 11px; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        .target-item .ti-price { font-size: 10px; color: var(--gold); font-weight: 700; }

        .contract-layout { display: flex; gap: 20px; flex-wrap: wrap; }
        .contract-items { flex: 1; background: var(--bg-card); border: 1px solid var(--border); border-radius: 14px; padding: 20px; }
        .contract-result { width: 440px; background: var(--bg-card); border: 1px solid var(--border); border-radius: 14px; padding: 24px; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; }
        .contract-slot { width: 200px; height: 200px; border: 2px dashed var(--border); border-radius: 14px; display: flex; align-items: center; justify-content: center; font-size: 64px; margin-bottom: 20px; transition: all 0.3s; overflow: hidden; }
        .contract-slot.completed { border-style: solid; border-color: var(--gold); box-shadow: 0 0 40px var(--accent-glow); animation: contractPop 0.7s cubic-bezier(0.2, 1.5, 0.4, 1); }
        .contract-slot img { width: 100%; height: 100%; object-fit: contain; animation: itemFloat 2s ease-in-out infinite alternate; }
        @keyframes contractPop { 0% { transform: scale(0.4) rotate(-10deg); opacity: 0; } 60% { transform: scale(1.15) rotate(5deg); opacity: 1; } 100% { transform: scale(1) rotate(0); } }
        @keyframes itemFloat { from { transform: translateY(-4px); } to { transform: translateY(4px); } }

        .profile-header { background: var(--bg-card); border: 1px solid var(--border); border-radius: 14px; padding: 24px; display: flex; align-items: center; gap: 20px; margin-bottom: 24px; flex-wrap: wrap; }
        .profile-avatar { width: 100px; height: 100px; border-radius: 50%; overflow: hidden; border: 3px solid var(--border); flex-shrink: 0; }
        .profile-avatar img { width: 100%; height: 100%; object-fit: cover; }
        .profile-info { flex: 1; }
        .profile-info input { background: var(--bg-secondary); border: 1px solid var(--border); color: var(--text-primary); padding: 8px 12px; border-radius: 8px; font-size: 18px; font-weight: 700; outline: none; margin-bottom: 5px; width: 100%; max-width: 250px; }
        .stats-grid { display: grid; grid-template-columns: repeat(auto-fit,minmax(150px,1fr)); gap: 12px; margin-bottom: 24px; }
        .stat-card { background: var(--bg-card); border: 1px solid var(--border); border-radius: 12px; padding: 16px; text-align: center; }
        .stat-label { font-size: 11px; color: var(--text-secondary); text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 6px; }
        .stat-value { font-size: 20px; font-weight: 800; color: var(--accent); }
        .stat-value.gold { color: var(--gold); }

        .login-modal-inner { text-align: center; padding: 10px 0; }
        .login-steam-btn { display: inline-flex; align-items: center; justify-content: center; gap: 10px; width: 100%; padding: 14px; margin-bottom: 12px; background: linear-gradient(135deg,#1b2838,#2a475e); border: 1px solid #66c0f4; color: #fff; border-radius: 10px; font-size: 15px; font-weight: 700; text-decoration: none; transition: all 0.2s; }
        .login-steam-btn:hover { background: linear-gradient(135deg,#2a475e,#1b2838); transform: translateY(-1px); box-shadow: 0 4px 16px rgba(102,192,244,0.4); }
        .login-guest-btn { display: inline-flex; align-items: center; justify-content: center; gap: 10px; width: 100%; padding: 14px; background: var(--bg-secondary); border: 1px solid var(--border); color: var(--text-primary); border-radius: 10px; font-size: 15px; font-weight: 700; cursor: pointer; font-family: inherit; transition: all 0.2s; }
        .login-guest-btn:hover { border-color: var(--border-hover); background: var(--bg-elevated); }

        .promo-input { width: 100%; padding: 14px 16px; background: var(--bg-secondary); border: 1px solid var(--border); border-radius: 10px; color: var(--text-primary); font-size: 18px; font-family: inherit; letter-spacing: 3px; text-align: center; text-transform: uppercase; font-weight: 800; margin-bottom: 14px; outline: none; }
        .promo-input:focus { border-color: var(--accent); box-shadow: 0 0 12px var(--accent-glow); }

        .toast-container { position: fixed; bottom: 24px; right: 24px; display: flex; flex-direction: column; gap: 10px; z-index: 2000; pointer-events: none; }
        .toast { background: var(--bg-elevated); border: 1px solid var(--border-hover); border-left: 3px solid var(--accent); padding: 12px 18px; border-radius: 10px; font-size: 13px; font-weight: 500; box-shadow: 0 8px 32px rgba(0,0,0,0.5); animation: toastIn 0.25s ease; max-width: 360px; }
        .toast.success { border-left-color: var(--green); }
        .toast.error { border-left-color: var(--red); }
        .toast.out { animation: toastOut 0.25s ease forwards; }
        @keyframes toastIn { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: none; } }
        @keyframes toastOut { to { opacity: 0; transform: translateX(40px); } }

        #fireworksCanvas { position: fixed; inset: 0; width: 100vw; height: 100vh; pointer-events: none; z-index: 9999; display: none; }

        .loading-overlay { position: fixed; inset: 0; background: var(--bg-primary); z-index: 5000; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 20px; }
        .loading-overlay.hidden { display: none; }
        .loading-spinner { width: 48px; height: 48px; border: 4px solid var(--border); border-top-color: var(--accent); border-radius: 50%; animation: spin 1s linear infinite; }
        @keyframes spin { to { transform: rotate(360deg); } }
        .loading-text { font-size: 14px; color: var(--text-secondary); font-weight: 600; }

        @media (max-width: 1300px) { .topdrops-sidebar { display: none; } }
        @media (max-width: 900px) {
            .header { padding: 0 16px; height: auto; min-height: 64px; flex-wrap: wrap; padding-top: 10px; padding-bottom: 10px; }
            .nav { display: none; } .online-badge { display: none; }
            .header-right { width: 100%; justify-content: space-between; }
            .main { padding: 20px 0; }
            .upgrade-layout { grid-template-columns: 1fr; }
            .balance { display: none; }
            .profile-header { flex-direction: column; text-align: center; }
            .profile-info { width: 100%; display: flex; flex-direction: column; align-items: center; }
            .content-wrapper { padding: 0 12px; }
            .cases-grid { grid-template-columns: repeat(auto-fill,minmax(160px,1fr)); }
            .contract-result { width: 100%; }
        }
    </style>
</head>
<body>

<div class="loading-overlay" id="loadingOverlay">
    <div class="loading-spinner"></div>
    <div class="loading-text" id="loadingText">Загрузка каталога скинов и кейсов CS2...</div>
</div>

<div class="bg-animated"></div>
<div class="bg-orb orb1"></div>
<div class="bg-orb orb2"></div>
<div class="bg-orb orb3"></div>
<div class="bg-orb orb4"></div>
<div class="bg-overlay"></div>

<canvas id="fireworksCanvas"></canvas>

<header class="header">
    <div class="header-left">
        <a href="#" class="logo" onclick="nav('home'); return false;">
            <div class="logo-icon"><i class="fa-solid fa-dice"></i></div>
            CASE<span>BATTLE</span>
        </a>
        <div class="online-badge"><div class="online-dot"></div><span id="onlineCount">10234</span> онлайн</div>
        <nav class="nav">
            <a href="#" onclick="nav('home'); return false;" id="nav-home" class="active">Главная</a>
            <a href="#" onclick="nav('cases'); return false;" id="nav-cases">Кейсы</a>
            <a href="#" onclick="nav('upgrade'); return false;" id="nav-upgrade">Апгрейд</a>
            <a href="#" onclick="nav('contracts'); return false;" id="nav-contracts">Контракты</a>
            <a href="#" onclick="nav('profile'); return false;" id="nav-profile">Профиль</a>
        </nav>
    </div>
    <div class="header-right">
        <div class="balance"><i class="fa-solid fa-coins"></i> <span id="headerBalance">0.00</span> A</div>
        <button class="btn btn-earn" onclick="earnMoney()" title="+50 A за клик"><i class="fa-solid fa-hand-holding-dollar"></i> Заработать +50</button>
        <div id="depositArea"><button class="btn btn-ghost" onclick="deposit()" id="depositBtn"><i class="fa-solid fa-plus"></i> Пополнить (50k A)</button></div>
        <button class="btn btn-ghost" onclick="openModal('modal-promo')" style="border-color:var(--gold); color:var(--gold);"><i class="fa-solid fa-ticket"></i> Промокод</button>
        <button class="sound-toggle" id="soundToggle" onclick="toggleSound()" title="Звук"><i class="fa-solid fa-volume-high"></i></button>
        <div class="avatar" onclick="handleAvatarClick()" id="headerAvatar">?</div>
    </div>
</header>

<div class="content-wrapper">
    <aside class="topdrops-sidebar" id="topDropsSidebar">
        <div class="topdrops-header"><i class="fa-solid fa-fire"></i> Топ дропы сервера</div>
        <div class="topdrops-list" id="topDropsList"></div>
    </aside>

    <main class="main">
        <section id="page-home" class="page active">
            <div class="top-drop-banner">
                <div class="top-drop-info">
                    <div class="top-drop-icon" id="topDropEmoji">🏆</div>
                    <div class="top-drop-text"><h4>Ваш лучший дроп</h4><p id="topDropName">Пока нет дропов</p></div>
                </div>
                <div style="text-align:right;">
                    <div style="font-size:12px; color:var(--text-secondary); margin-bottom:4px;">Стоимость</div>
                    <div style="font-size:20px; font-weight:800; color:var(--gold);" id="topDropPrice">0.00 A</div>
                </div>
            </div>
            <div style="background: linear-gradient(135deg,rgba(255,107,43,.08),transparent 60%),var(--bg-card); border:1px solid var(--border); border-radius:16px; padding:48px; margin-bottom:40px;">
                <h1 style="font-size:36px; font-weight:800; margin-bottom:12px;">CS2 Симулятор <span style="color:var(--accent);">Кейсов</span></h1>
                <p style="color:var(--text-secondary); margin-bottom:24px;">100 кейсов в 10 категориях — от бич до рич. Культовые скины, апгрейды и контракты! Все цены в A (1 A = 1 ₽).</p>
                <button class="btn btn-primary" onclick="nav('cases')"><i class="fa-solid fa-box-open"></i> Начать</button>
                <button class="btn btn-earn" onclick="earnMoney()" style="margin-left:8px;"><i class="fa-solid fa-hand-holding-dollar"></i> +50 A</button>
            </div>
            <div class="section-header"><div class="section-title"><i class="fa-solid fa-fire"></i> Популярные кейсы</div></div>
            <div class="cases-grid" id="homeCases"></div>
        </section>

        <section id="page-cases" class="page">
            <div class="section-header"><div class="section-title"><i class="fa-solid fa-box-open"></i> Все кейсы (<span id="casesCount">0</span>)</div></div>
            <div id="allCases"></div>
        </section>

        <section id="page-upgrade" class="page">
            <div class="section-header"><div class="section-title"><i class="fa-solid fa-arrow-up"></i> Мульти-Апгрейд</div></div>
            <div class="upgrade-layout">
                <div class="upgrade-panel">
                    <h3><i class="fa-solid fa-briefcase"></i> Ваши предметы</h3>
                    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:10px;">
                        <p style="font-size:11px; color:var(--text-secondary);">Выбрано: <span id="upSelectedCount">0</span> шт.</p>
                        <button class="btn btn-ghost" onclick="selectAllForUpgrade()" style="font-size:10px; padding:4px 10px;"><i class="fa-solid fa-check-double"></i> Выбрать всё</button>
                    </div>
                    <div class="inv-grid" id="upgradeInventory"></div>
                </div>
                <div class="upgrade-center">
                    <div class="wheel-mode">
                        <button class="mode-btn active" data-mode="normal" onclick="setWheelMode('normal')"><i class="fa-solid fa-circle-notch"></i> Обычная</button>
                        <button class="mode-btn" data-mode="gamble" onclick="setWheelMode('gamble')"><i class="fa-solid fa-dice"></i> Азартная</button>
                    </div>
                    <div class="wheel-wrapper">
                        <div class="wheel" id="upgradeWheel">
                            <div class="wheel-labels" id="wheelLabels"></div>
                        </div>
                        <div class="wheel-pointer" id="wheelPointer"></div>
                    </div>
                    <div class="chance-presets">
                        <button class="preset-btn" data-preset="1" onclick="applyPreset(1)">25%</button>
                        <button class="preset-btn" data-preset="2" onclick="applyPreset(2)">50%</button>
                        <button class="preset-btn" data-preset="3" onclick="applyPreset(3)">75%</button>
                    </div>
                    <div class="preset-config">
                        <input type="number" id="preset1" value="25" min="1" max="100" onchange="updatePresetLabel(1)">
                        <input type="number" id="preset2" value="50" min="1" max="100" onchange="updatePresetLabel(2)">
                        <input type="number" id="preset3" value="75" min="1" max="100" onchange="updatePresetLabel(3)">
                    </div>
                    <div class="slider-container">
                        <div class="slider-header"><span>Шанс успеха:</span><span id="chanceValue" style="color:var(--green); font-weight:800; font-size:14px;">50%</span></div>
                        <input type="range" id="chanceSlider" min="1" max="100" step="1" value="50">
                    </div>
                    <div class="upgrade-target-box">
                        <div style="font-size:10px; color:var(--text-secondary); text-transform:uppercase; margin-bottom:8px;">Ваша цель</div>
                        <div class="inv-emoji" id="tgtEmoji">❓</div>
                        <div class="inv-name" id="tgtName">Выберите скин справа</div>
                        <div class="inv-price" id="tgtPrice">0.00 A</div>
                    </div>
                    <button class="btn btn-primary" id="doUpgradeBtn" disabled style="width:100%;">Апгрейд</button>
                </div>
                <div class="upgrade-panel target-picker">
                    <h3><i class="fa-solid fa-crosshairs"></i> Выбор цели</h3>
                    <input type="text" class="target-search" id="targetSearch" placeholder="Поиск скина..." oninput="renderTargetList()">
                    <div class="rarity-filters" id="rarityFilters">
                        <button class="rarity-btn active" data-rarity="all" onclick="setRarityFilter('all')">Все</button>
                        <button class="rarity-btn" data-rarity="blue" onclick="setRarityFilter('blue')" style="color:#4b69ff;">Синие</button>
                        <button class="rarity-btn" data-rarity="purple" onclick="setRarityFilter('purple')" style="color:#8847ff;">Фиолет</button>
                        <button class="rarity-btn" data-rarity="pink" onclick="setRarityFilter('pink')" style="color:#d32ce6;">Розовые</button>
                        <button class="rarity-btn" data-rarity="red" onclick="setRarityFilter('red')" style="color:#eb4b4b;">Красные</button>
                        <button class="rarity-btn" data-rarity="gold" onclick="setRarityFilter('gold')" style="color:#ffd700;">Золото</button>
                    </div>
                    <div class="target-list" id="targetList"></div>
                </div>
            </div>
        </section>

        <section id="page-contracts" class="page">
            <div class="section-header"><div class="section-title"><i class="fa-solid fa-file-contract"></i> Контракт (Trade Up)</div></div>
            <p style="color:var(--text-secondary); font-size:13px; margin-bottom:20px;">Выберите от 3 до 10 скинов. Вы получите 1 скин более высокой редкости!</p>
            <div class="contract-layout">
                <div class="contract-items">
                    <h3>Ваш инвентарь</h3>
                    <p style="font-size:11px; color:var(--text-secondary); margin-bottom:10px;">Выбрано: <span id="contractCount">0</span> / 10 (мин. 3)</p>
                    <div class="inv-grid" id="contractInventory" style="max-height:600px;"></div>
                </div>
                <div class="contract-result">
                    <div class="contract-slot" id="contractSlot"><i class="fa-solid fa-question"></i></div>
                    <h3 style="margin-bottom:10px;">Результат</h3>
                    <p style="font-size:12px; color:var(--text-secondary); margin-bottom:20px;">Редкость финального скина будет на 1 уровень выше.</p>
                    <button class="btn btn-primary" id="doContractBtn" disabled style="width:100%;">Заключить контракт</button>
                </div>
            </div>
        </section>

        <section id="page-profile" class="page">
            <div class="profile-header">
                <div class="profile-avatar" id="profileAvatar"><img src="" alt=""></div>
                <div class="profile-info">
                    <input type="text" id="nicknameInput" value="User" onchange="saveNickname()" placeholder="Введите никнейм">
                    <div style="display:flex; gap:12px; align-items:center; flex-wrap:wrap; margin-top:8px;">
                        <span id="loginStatus" style="font-size:12px; font-weight:600;"></span>
                        <button class="btn btn-ghost" onclick="logout()" style="font-size:11px; padding:5px 12px;"><i class="fa-solid fa-right-from-bracket"></i> Сменить аккаунт</button>
                        <button class="btn btn-ghost" onclick="resetAccount()" style="font-size:11px; padding:5px 12px; color:var(--red); border-color:rgba(231,76,60,0.3);"><i class="fa-solid fa-trash"></i> Сбросить прогресс</button>
                    </div>
                </div>
                <div class="balance" style="padding:12px 20px; font-size:16px;"><i class="fa-solid fa-coins"></i> <span id="profileBalance">0.00</span> A</div>
            </div>
            <div class="section-header"><div class="section-title"><i class="fa-solid fa-chart-line"></i> Статистика аккаунта</div></div>
            <div class="stats-grid">
                <div class="stat-card"><div class="stat-label">Открыто кейсов</div><div class="stat-value" id="statCases">0</div></div>
                <div class="stat-card"><div class="stat-label">Апгрейдов</div><div class="stat-value" id="statUpgrades">0</div></div>
                <div class="stat-card"><div class="stat-label">Контрактов</div><div class="stat-value" id="statContracts">0</div></div>
                <div class="stat-card"><div class="stat-label">Лучший дроп</div><div class="stat-value gold" id="statBestDrop">0.00 A</div></div>
            </div>
            <div class="section-header"><div class="section-title"><i class="fa-solid fa-box"></i> Инвентарь</div></div>
            <div class="inv-grid" id="profileInventory" style="max-height:none;"></div>
        </section>
    </main>
</div>

<div class="modal-overlay" id="modal-open">
    <div class="modal">
        <button class="modal-close" onclick="closeModal('modal-open')">&times;</button>
        <h2 id="openModalTitle" style="text-align:center; margin-bottom:16px;">Открытие</h2>
        <div class="sort-bar">
            <span class="sort-label">Сортировка:</span>
            <button class="sort-btn active" data-sort="price-desc" onclick="setSort('price-desc')">Цена ↓</button>
            <button class="sort-btn" data-sort="price-asc" onclick="setSort('price-asc')">Цена ↑</button>
            <button class="sort-btn" data-sort="rarity-desc" onclick="setSort('rarity-desc')">Качество ↓</button>
            <button class="sort-btn" data-sort="rarity-asc" onclick="setSort('rarity-asc')">Качество ↑</button>
            <button class="sort-btn" data-sort="name-asc" onclick="setSort('name-asc')">Имя A-Z</button>
            <button class="sort-btn" data-sort="name-desc" onclick="setSort('name-desc')">Имя Z-A</button>
        </div>
        <div class="preview-grid" id="casePreview"></div>
        <div class="multipliers" id="multipliers">
            <button class="mult-btn active" data-count="1">x1</button>
            <button class="mult-btn" data-count="2">x2</button>
            <button class="mult-btn" data-count="3">x3</button>
            <button class="mult-btn" data-count="4">x4</button>
            <button class="mult-btn" data-count="5">x5</button>
            <button class="mult-btn" data-count="6">x6</button>
            <button class="mult-btn" data-count="7">x7</button>
            <button class="mult-btn" data-count="8">x8</button>
            <button class="mult-btn" data-count="9">x9</button>
            <button class="mult-btn" data-count="10">x10</button>
        </div>
        <div id="reelContainer"></div>
        <div class="result-grid" id="resultGrid"></div>
        <div style="display:flex; gap:10px; margin-top:20px;">
            <button class="btn btn-primary" id="spinBtn" style="flex:1; justify-content:center; padding:14px;">Открыть</button>
            <button class="btn btn-ghost" id="fastOpenBtn" style="flex:1; justify-content:center; padding:14px; border-color:var(--green); color:var(--green);">Быстрое открытие</button>
        </div>
    </div>
</div>

<div class="modal-overlay" id="modal-promo">
    <div class="modal" style="max-width:420px;">
        <button class="modal-close" onclick="closeModal('modal-promo')">&times;</button>
        <h2 style="text-align:center; margin-bottom:8px;"><i class="fa-solid fa-ticket" style="color:var(--gold);"></i> Промокод</h2>
        <p style="font-size:12px; color:var(--text-secondary); text-align:center; margin-bottom:20px;">Введите промокод и получите бонус на баланс</p>
        <input type="text" class="promo-input" id="promoInput" placeholder="ПРОМОКОД" maxlength="20">
        <button class="btn btn-primary" onclick="redeemPromo()" style="width:100%; justify-content:center; padding:12px;">Активировать</button>
    </div>
</div>

<div class="modal-overlay" id="modal-rules">
    <div class="modal" style="max-width:600px;">
        <button class="modal-close" onclick="closeModal('modal-rules')">&times;</button>
        <h2><i class="fa-solid fa-book" style="color:var(--accent);"></i> Правила</h2>
        <div style="font-size:13px; color:var(--text-secondary); line-height:1.7; margin-top:15px; max-height:60vh; overflow-y:auto; padding-right:8px;">
            <p><strong style="color:var(--text-primary);">1. Общие положения</strong></p>
            <p>1.1. Сайт — развлекательный симулятор, не связан с Valve Corporation.</p>
            <p>1.2. Все скины и кейсы виртуальны и не имеют реальной ценности.</p>
            <p>1.3. Используя сайт, вы соглашаетесь с правилами.</p>
            <p style="margin-top:12px;"><strong style="color:var(--text-primary);">2. Аккаунт и авторизация</strong></p>
            <p>2.1. Вход через Steam или как гость.</p>
            <p>2.2. Запрещено создавать несколько аккаунтов для бонусов.</p>
            <p style="margin-top:12px;"><strong style="color:var(--text-primary);">3. Игровой процесс</strong></p>
            <p>3.1. Открытие кейсов — случайный алгоритм.</p>
            <p>3.2. Максимальный дроп в кейсе ограничен 20× цены открытия, шанс — 0.01%.</p>
            <p>3.3. Апгрейд может привести к потере скинов.</p>
            <p style="margin-top:12px;"><strong style="color:var(--text-primary);">4. Контракты</strong></p>
            <p>4.1. Для контракта нужно от 3 до 10 скинов.</p>
            <p>4.2. Результат случаен и зависит от редкости.</p>
            <p style="margin-top:12px;"><strong style="color:var(--text-primary);">5. Промокоды и бонусы</strong></p>
            <p>5.1. Каждый промокод можно активировать один раз.</p>
            <p>5.2. Бонусные средства не выводятся.</p>
            <p style="margin-top:12px;"><strong style="color:var(--text-primary);">6. Запрещённое поведение</strong></p>
            <p>6.1. Запрещены эксплойты, баги, стороннее ПО.</p>
            <p>6.2. Администрация вправе блокировать аккаунты.</p>
        </div>
        <button class="btn btn-primary" onclick="closeModal('modal-rules')" style="width:100%; margin-top:20px; justify-content:center;">Ок</button>
    </div>
</div>

<div class="modal-overlay" id="modal-support">
    <div class="modal" style="max-width:400px; text-align:center;">
        <button class="modal-close" onclick="closeModal('modal-support')">&times;</button>
        <h2><i class="fa-brands fa-telegram" style="color:var(--blue); font-size:40px; margin-bottom:15px;"></i></h2>
        <p style="font-size:14px; color:var(--text-secondary); margin-bottom:20px;">Связь с разработчиком</p>
        <a href="https://web.telegram.org/k/#@Chebot4rev" target="_blank" class="btn btn-primary" style="width:100%; justify-content:center; padding:12px;"><i class="fa-brands fa-telegram"></i> Написать</a>
    </div>
</div>

<div class="modal-overlay" id="modal-privacy">
    <div class="modal" style="max-width:600px;">
        <button class="modal-close" onclick="closeModal('modal-privacy')">&times;</button>
        <h2><i class="fa-solid fa-shield-halved" style="color:var(--accent);"></i> Политика конфиденциальности</h2>
        <div style="font-size:13px; color:var(--text-secondary); line-height:1.7; margin-top:15px; max-height:60vh; overflow-y:auto; padding-right:8px;">
            <p><strong style="color:var(--text-primary);">1. Какие данные мы собираем</strong></p>
            <p>1.1. При входе через Steam мы получаем ваш публичный SteamID64.</p>
            <p>1.2. Мы не получаем доступ к паролю, email или платёжным данным.</p>
            <p>1.3. Игровая статистика хранится локально в вашем браузере (localStorage).</p>
            <p style="margin-top:12px;"><strong style="color:var(--text-primary);">2. Файлы cookie и localStorage</strong></p>
            <p>2.1. Сайт использует localStorage для сохранения прогресса.</p>
            <p>2.2. Вы можете очистить localStorage в настройках браузера.</p>
            <p style="margin-top:12px;"><strong style="color:var(--text-primary);">3. Контакты</strong></p>
            <p>3.1. По вопросам конфиденциальности — через раздел «Поддержка».</p>
        </div>
        <button class="btn btn-primary" onclick="closeModal('modal-privacy')" style="width:100%; margin-top:20px; justify-content:center;">Ок</button>
    </div>
</div>

<div class="modal-overlay" id="modal-fake-profile">
    <div class="modal" style="max-width:520px;">
        <button class="modal-close" onclick="closeModal('modal-fake-profile')">&times;</button>
        <div class="profile-header" style="margin-bottom:16px;">
            <div class="profile-avatar" id="fpAvatar"><img src="" alt=""></div>
            <div class="profile-info">
                <div style="font-size:20px; font-weight:700; margin-bottom:4px; color:var(--text-primary);" id="fpNick">User</div>
                <div style="font-size:12px; color:var(--text-secondary);">Участник CaseBattle</div>
            </div>
        </div>
        <div class="stats-grid" style="margin-bottom:0;">
            <div class="stat-card"><div class="stat-label">Открыто кейсов</div><div class="stat-value" id="fpCases">0</div></div>
            <div class="stat-card"><div class="stat-label">Апгрейдов</div><div class="stat-value" id="fpUpgrades">0</div></div>
            <div class="stat-card"><div class="stat-label">Контрактов</div><div class="stat-value" id="fpContracts">0</div></div>
            <div class="stat-card"><div class="stat-label">Лучший дроп</div><div class="stat-value gold" id="fpBestDrop">0.00 A</div></div>
        </div>
    </div>
</div>

<div class="modal-overlay" id="modal-login">
    <div class="modal" style="max-width:420px;">
        <div class="login-modal-inner">
            <div style="width:64px; height:64px; background:linear-gradient(135deg,var(--accent),#ff9a5c); border-radius:16px; display:flex; align-items:center; justify-content:center; font-size:28px; margin:0 auto 20px; box-shadow:0 0 30px var(--accent-glow);"><i class="fa-solid fa-dice"></i></div>
            <h2 style="font-size:22px; margin-bottom:8px;">Добро пожаловать!</h2>
            <p style="font-size:13px; color:var(--text-secondary); margin-bottom:24px;">Войдите через Steam или играйте как гость. Ваш прогресс будет сохранён.</p>
            <a href="#" class="login-steam-btn" onclick="steamLogin(); return false;"><i class="fa-brands fa-steam" style="font-size:22px;"></i> Войти через Steam</a>
            <button class="login-guest-btn" onclick="loginAsGuest()"><i class="fa-solid fa-user-secret"></i> Играть как гость</button>
            <p style="font-size:11px; color:var(--text-secondary); margin-top:16px;"><i class="fa-solid fa-info-circle"></i> Вход через Steam: вы будете перенаправлены на Steam и вернётесь на сайт</p>
        </div>
    </div>
</div>

<div class="toast-container" id="toasts"></div>

<footer style="text-align:center; padding:30px; color:var(--text-secondary); font-size:12px; border-top:1px solid var(--border); margin-top:40px;">
    © 2026 CaseBattle Simulator.
    <a href="#" onclick="openModal('modal-rules'); return false;" style="color:var(--accent); margin:0 10px;">Правила</a> ·
    <a href="#" onclick="openModal('modal-support'); return false;" style="color:var(--accent); margin:0 10px;">Поддержка</a> ·
    <a href="#" onclick="openModal('modal-privacy'); return false;" style="color:var(--accent); margin:0 10px;">Политика конфиденциальности</a>
</footer>

<script>
// ================= CONSTANTS =================
const RARITY = { blue: '#4b69ff', purple: '#8847ff', pink: '#d32ce6', red: '#eb4b4b', gold: '#ffd700' };
const RARITY_LEVELS = { blue: 1, purple: 2, pink: 3, red: 4, gold: 5 };
const SKINS_URL = 'https://raw.githubusercontent.com/ByMykel/CSGO-API/main/public/api/en/skins.json';
const CRATES_URL = 'https://raw.githubusercontent.com/ByMykel/CSGO-API/main/public/api/en/crates.json';
const STEAM_OPENID_URL = 'https://steamcommunity.com/openid/login';

const LEGENDARY_ITEMS = [
    { id: 'leg_awp_dragon_lore', name: 'AWP | Dragon Lore', image: 'https://raw.githubusercontent.com/ByMykel/CSGO-API/main/public/images/skins/weapons/awp/awp_dragon_lore_light.png', rarity: 'gold', price: 5500000, type: 'weapon' },
    { id: 'leg_m4a4_howl', name: 'M4A4 | Howl', image: 'https://raw.githubusercontent.com/ByMykel/CSGO-API/main/public/images/skins/weapons/m4a4/m4a4_howl_light.png', rarity: 'gold', price: 4200000, type: 'weapon' },
    { id: 'leg_awp_gungnir', name: 'AWP | Gungnir', image: 'https://raw.githubusercontent.com/ByMykel/CSGO-API/main/public/images/skins/weapons/awp/awp_gungnir_light.png', rarity: 'gold', price: 3800000, type: 'weapon' },
    { id: 'leg_gloves_superconductor', name: '★ Sport Gloves | Superconductor', image: 'https://raw.githubusercontent.com/ByMykel/CSGO-API/main/public/images/skins/gloves/sport_gloves_superconductor_light.png', rarity: 'gold', price: 2800000, type: 'gloves' },
    { id: 'leg_gloves_pandora', name: "★ Sport Gloves | Pandora's Box", image: 'https://raw.githubusercontent.com/ByMykel/CSGO-API/main/public/images/skins/gloves/sport_gloves_pandoras_box_light.png', rarity: 'gold', price: 2500000, type: 'gloves' },
    { id: 'leg_karambit_doppler', name: '★ Karambit | Doppler (Ruby)', image: 'https://raw.githubusercontent.com/ByMykel/CSGO-API/main/public/images/skins/weapons/karambit/karambit_doppler_phase2_light.png', rarity: 'gold', price: 2200000, type: 'knife' },
    { id: 'leg_sticker_crown', name: 'Sticker | Crown (Foil)', image: 'https://raw.githubusercontent.com/ByMykel/CSGO-API/main/public/images/stickers/sticker_crown_foil.png', rarity: 'gold', price: 1800000, type: 'sticker' },
    { id: 'leg_sticker_howl', name: 'Sticker | Howling Dawn', image: 'https://raw.githubusercontent.com/ByMykel/CSGO-API/main/public/images/stickers/sticker_howling_dawn.png', rarity: 'gold', price: 1500000, type: 'sticker' },
    { id: 'leg_gloves_vice', name: '★ Sport Gloves | Vice', image: 'https://raw.githubusercontent.com/ByMykel/CSGO-API/main/public/images/skins/gloves/sport_gloves_vice_light.png', rarity: 'gold', price: 900000, type: 'gloves' },
    { id: 'leg_awp_medusa', name: 'AWP | Medusa', image: 'https://raw.githubusercontent.com/ByMykel/CSGO-API/main/public/images/skins/weapons/awp/awp_medusa_light.png', rarity: 'gold', price: 800000, type: 'weapon' }
];

const CASE_CATEGORIES = [
    { key: 'beggar',    name: 'Бич кейсы',         min: 10,    max: 40,     color: '#7f8c8d', icon: 'fa-shoe-prints' },
    { key: 'cheap',     name: 'Дешёвые кейсы',     min: 40,    max: 100,    color: '#95a5a6', icon: 'fa-coins' },
    { key: 'budget',    name: 'Бюджетные кейсы',   min: 100,   max: 250,    color: '#3498db', icon: 'fa-wallet' },
    { key: 'standard',  name: 'Обычные кейсы',     min: 250,   max: 600,    color: '#2980b9', icon: 'fa-box' },
    { key: 'premium',   name: 'Стандартные кейсы', min: 600,   max: 1500,   color: '#9b59b6', icon: 'fa-star' },
    { key: 'elite',     name: 'Премиум кейсы',     min: 1500,  max: 3500,   color: '#8e44ad', icon: 'fa-crown' },
    { key: 'legendary', name: 'Элитные кейсы',     min: 3500,  max: 8000,   color: '#e67e22', icon: 'fa-fire' },
    { key: 'mythic',    name: 'Легендарные кейсы', min: 8000,  max: 15000,  color: '#e74c3c', icon: 'fa-dragon' },
    { key: 'divine',    name: 'Мифические кейсы',  min: 15000, max: 25000,  color: '#f1c40f', icon: 'fa-gem' },
    { key: 'rich',      name: 'Рич кейсы',         min: 25000, max: 50000,  color: '#ff6b2b', icon: 'fa-money-bill-wave' }
];

const DROP_TIERS = [
    { chance: 0.01, mult: 20 },
    { chance: 0.49, mult: 8 },
    { chance: 1.5,  mult: 4 },
    { chance: 5,    mult: 2 },
    { chance: 15,   mult: 1 },
    { chance: 28,   mult: 0.5 },
    { chance: 50,   mult: 0.2 }
];

const PROMO_CODES = { 'AVID': { amount: 100000 } };

const PRICE_RULES = {
    blue:   { weapon: [5, 200],       gloves: null,          knife: null,          sticker: [5, 80] },
    purple: { weapon: [80, 800],      gloves: null,          knife: null,          sticker: [30, 250] },
    pink:   { weapon: [400, 4000],    gloves: [8000, 40000], knife: [3000, 20000], sticker: [150, 1200] },
    red:    { weapon: [2000, 25000],  gloves: [40000, 250000], knife: [15000, 120000], sticker: [500, 3500] },
    gold:   { weapon: [50000, 800000], gloves: [250000, 1500000], knife: [120000, 900000], sticker: [80000, 900000] }
};

const CASE_NAME_THEMES = [
    'Neon','Cyber','Dragon','Shadow','Prism','Fracture','Spectrum','Chroma','Gamma','Aurora',
    'Phantom','Vortex','Quantum','Stellar','Solar','Lunar','Nova','Obsidian','Inferno','Frost',
    'Blaze','Storm','Thunder','Ghost','Reaper','Cursed','Mythic','Legend','Ancient','Relic',
    'Origin','Genesis','Cosmos','Retro','Synth','Vapor','Outrun','Racer','Turbo','Boost',
    'Overclock','Binary','Digital','Hologram','Plasma','Crystal','Titan','Apex','Omega','Sigma',
    'Delta','Alpha','Eclipse','Voltage','Nebula','Zenith','Spectral','Void','Eternal','Molten',
    'Glacier','Savage','Wild','Rogue','Prime','Elite','Ultra','Mega','Hyper','Atomic',
    'Toxic','Venom','Serpent','Falcon','Wolf','Tiger','Cobra','Eagle','Shark','Viper',
    'Raven','Spider','Scorpion','Panther','Lynx','Jaguar','Bison','Rhino','Hydra','Kraken',
    'Phoenix','Wyvern','Golem','Daemon','Sphinx','Centaur','Titan','Odin','Thor','Zeus'
];

// ================= GLOBAL =================
let ALL_SKINS = [];
let CASES = [];
let FAKE_USERS = [];
let FAKE_USERS_MAP = {};
let TARGET_RARITY_FILTER = 'all';
let manualTarget = null;
let currentSort = 'price-desc';
let wheelMode = 'normal';

// ================= STATE =================
const STORAGE_KEY = 'cb_ultimate_v14';
let state = {
    balance: 10000, nickname: 'User', inventory: [],
    stats: { casesOpened: 0, upgrades: 0, contracts: 0, bestDrop: 0 },
    topDropItem: null, depositCount: 0, twitchBonusClaimed: false,
    isLoggedIn: null, steamId: null, steamAvatar: null,
    promoCodesUsed: [], totalEarned: 0,
    presets: [25, 50, 75]
};

let currentCase = null, openCount = 1, isOpening = false, spinToken = 0;
let upSelected = [], contractSelected = [];

// ================= SOUND =================
class SoundManager {
    constructor() { this.ctx = null; this.enabled = true; }
    init() {
        if (!this.ctx) { try { this.ctx = new (window.AudioContext || window.webkitAudioContext)(); } catch(e) {} }
        if (this.ctx && this.ctx.state === 'suspended') this.ctx.resume();
    }
    tone(freq, dur, type = 'sine', vol = 0.1, delay = 0) {
        if (!this.enabled || !this.ctx) return;
        const t = this.ctx.currentTime + delay;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = type; osc.frequency.value = freq;
        gain.gain.setValueAtTime(vol, t);
        gain.gain.exponentialRampToValueAtTime(0.001, t + dur);
        osc.connect(gain); gain.connect(this.ctx.destination);
        osc.start(t); osc.stop(t + dur);
    }
    click() { this.tone(600, 0.04, 'sine', 0.05); }
    select() { this.tone(900, 0.05, 'sine', 0.06); this.tone(1200, 0.04, 'sine', 0.04, 0.03); }
    error() { this.tone(150, 0.15, 'triangle', 0.08); }
    earn() { [440, 554, 659].forEach((n, i) => this.tone(n, 0.06, 'sine', 0.04, i * 0.04)); }
    spin() { for (let i = 0; i < 30; i++) this.tone(400 + Math.random() * 300, 0.03, 'triangle', 0.025, i * 0.13); }
    win() { [523, 659, 784, 1047].forEach((n, i) => this.tone(n, 0.2, 'sine', 0.08, i * 0.1)); }
    jackpot() { [523, 659, 784, 1047, 1319, 1568, 2093].forEach((n, i) => this.tone(n, 0.25, 'sine', 0.09, i * 0.08)); }
    upgradeSpin() { for (let i = 0; i < 50; i++) { this.tone(150 + i * 12, 0.04, 'sine', 0.02, i * 0.08); } }
    contractCreate() { [392, 523, 659, 784, 1047, 1319].forEach((n, i) => this.tone(n, 0.25, 'sine', 0.07, i * 0.1)); }
    deposit() { [523, 784, 1047, 1319].forEach((n, i) => this.tone(n, 0.12, 'sine', 0.07, i * 0.07)); }
}
const sound = new SoundManager();
document.addEventListener('click', () => sound.init(), { once: true });
document.addEventListener('touchstart', () => sound.init(), { once: true });

// ================= FIREWORKS =================
function showFireworks() {
    const canvas = document.getElementById('fireworksCanvas');
    if (!canvas) return;
    canvas.width = window.innerWidth; canvas.height = window.innerHeight;
    canvas.style.display = 'block';
    const ctx = canvas.getContext('2d');
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    const particles = [];
    const colors = ['#ff6b2b', '#ffd700', '#2ecc71', '#3498db', '#9b59b6', '#e74c3c', '#ff69b4'];
    function burst(x, y) {
        const count = 80 + Math.floor(Math.random() * 40);
        for (let i = 0; i < count; i++) {
            const angle = Math.random() * Math.PI * 2;
            const speed = 1 + Math.random() * 9;
            particles.push({ x, y, vx: Math.cos(angle)*speed, vy: Math.sin(angle)*speed, life: 1, decay: 0.007 + Math.random()*0.012, color: colors[Math.floor(Math.random()*colors.length)], size: 1 + Math.random()*3 });
        }
    }
    const startTime = Date.now();
    [[0.5,0.35],[0.25,0.45],[0.75,0.45],[0.4,0.55],[0.6,0.55],[0.3,0.25],[0.7,0.25]].forEach((p, i) => {
        setTimeout(() => burst(p[0]*canvas.width, p[1]*canvas.height), i * 180);
    });
    function animate() {
        const elapsed = Date.now() - startTime;
        ctx.fillStyle = 'rgba(11,14,20,0.16)'; ctx.fillRect(0, 0, canvas.width, canvas.height);
        for (let i = particles.length - 1; i >= 0; i--) {
            const p = particles[i];
            p.x += p.vx; p.y += p.vy; p.vy += 0.07; p.vx *= 0.985; p.vy *= 0.985; p.life -= p.decay;
            if (p.life <= 0) { particles.splice(i, 1); continue; }
            ctx.globalAlpha = p.life; ctx.fillStyle = p.color;
            ctx.beginPath(); ctx.arc(p.x, p.y, p.size, 0, Math.PI*2); ctx.fill();
        }
        ctx.globalAlpha = 1;
        if (elapsed < 4000 && particles.length > 0) requestAnimationFrame(animate);
        else { ctx.clearRect(0, 0, canvas.width, canvas.height); canvas.style.display = 'none'; }
    }
    animate();
}

// ================= UTILS =================
function fmt(n) { return Number(n).toFixed(2).replace(/\B(?=(\d{3})+(?!\d))/g, ' '); }
function toast(msg, type = '') {
    const c = document.getElementById('toasts');
    const el = document.createElement('div');
    el.className = 'toast ' + type; el.textContent = msg; c.appendChild(el);
    setTimeout(() => { el.classList.add('out'); setTimeout(() => el.remove(), 250); }, 3500);
}
function saveState() { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); updateUI(); }
function loadState() {
    const s = localStorage.getItem(STORAGE_KEY);
    if (s) { try { state = Object.assign(state, JSON.parse(s)); } catch(e) {} }
    if (state.isLoggedIn === undefined) state.isLoggedIn = null;
    if (!state.promoCodesUsed) state.promoCodesUsed = [];
    if (!state.presets) state.presets = [25, 50, 75];
    updateUI(); renderTopDrop(); updateDepositButton();
    if (!state.isLoggedIn) setTimeout(() => openModal('modal-login'), 800);
}

function avatarUrl(nick) {
    const seed = encodeURIComponent(nick || 'User');
    let hash = 0;
    for (let i = 0; i < seed.length; i++) hash = ((hash << 5) - hash + seed.charCodeAt(i)) | 0;
    const idx = Math.abs(hash) % 99 + 1;
    const gender = Math.abs(hash) % 2 === 0 ? 'men' : 'women';
    return `https://randomuser.me/api/portraits/${gender}/${idx}.jpg`;
}

function updateUI() {
    document.getElementById('headerBalance').textContent = fmt(state.balance);
    document.getElementById('profileBalance').textContent = fmt(state.balance);
    document.getElementById('nicknameInput').value = state.nickname;
    document.getElementById('statCases').textContent = state.stats.casesOpened;
    document.getElementById('statUpgrades').textContent = state.stats.upgrades;
    document.getElementById('statContracts').textContent = state.stats.contracts;
    document.getElementById('statBestDrop').textContent = fmt(state.stats.bestDrop) + ' A';

    const av = document.getElementById('headerAvatar');
    av.classList.remove('steam', 'guest');
    if (state.isLoggedIn === 'steam') {
        av.classList.add('steam');
        if (state.steamAvatar) av.innerHTML = `<img src="${state.steamAvatar}" alt="">`;
        else av.innerHTML = '<i class="fa-brands fa-steam" style="font-size:15px;"></i>';
    } else if (state.isLoggedIn === 'guest') {
        av.classList.add('guest');
        av.innerHTML = `<img src="${avatarUrl(state.nickname)}" alt="">`;
    } else { av.textContent = '?'; }

    const pAvatar = document.getElementById('profileAvatar');
    if (state.isLoggedIn === 'steam' && state.steamAvatar) pAvatar.innerHTML = `<img src="${state.steamAvatar}" alt="">`;
    else pAvatar.innerHTML = `<img src="${avatarUrl(state.nickname)}" alt="">`;

    const statusEl = document.getElementById('loginStatus');
    if (state.isLoggedIn === 'steam') statusEl.innerHTML = `<span style="color:#66c0f4;">🟢 Steam${state.steamId ? ' ('+state.steamId+')' : ''}</span>`;
    else if (state.isLoggedIn === 'guest') statusEl.innerHTML = '<span style="color:var(--gold);">🟡 Гость</span>';
    else statusEl.innerHTML = '<span style="color:var(--red);">🔴 Не авторизован</span>';
}

function renderTopDrop() {
    if (state.topDropItem) {
        document.getElementById('topDropEmoji').innerHTML = `<img src="${state.topDropItem.image}" alt="">`;
        document.getElementById('topDropName').textContent = state.topDropItem.name;
        document.getElementById('topDropPrice').textContent = fmt(state.topDropItem.price) + ' A';
    }
}

function updateDepositButton() {
    const area = document.getElementById('depositArea');
    if (state.depositCount === 0) area.innerHTML = `<button class="btn btn-ghost" onclick="deposit()" id="depositBtn"><i class="fa-solid fa-plus"></i> Пополнить (50k A)</button>`;
    else if (!state.twitchBonusClaimed) area.innerHTML = `<a href="https://www.twitch.tv/avid_off" target="_blank" class="btn btn-primary" style="background:linear-gradient(135deg,#9146ff,#6441a5); border-color:#9146ff;"><i class="fa-brands fa-twitch"></i> Подписаться (+250k A)</a>`;
    else area.innerHTML = `<button class="btn btn-ghost" disabled style="opacity:0.5;"><i class="fa-solid fa-check"></i> Бонус получен</button>`;
}

function earnMoney() {
    state.balance += 50; state.totalEarned += 50; saveState(); sound.earn();
    toast('+50 A заработано!', 'success');
}

function deposit() {
    if (state.depositCount > 0) return;
    state.balance += 50000; state.depositCount++; saveState(); updateDepositButton();
    sound.deposit();
    toast('Баланс пополнен на 50 000 A', 'success');
    setTimeout(() => toast('Подпишитесь на Twitch, чтобы получить ещё 250 000 A!', 'info'), 1200);
}

function toggleSound() {
    sound.enabled = !sound.enabled;
    const btn = document.getElementById('soundToggle');
    btn.innerHTML = sound.enabled ? '<i class="fa-solid fa-volume-high"></i>' : '<i class="fa-solid fa-volume-xmark"></i>';
    btn.classList.toggle('muted', !sound.enabled);
    if (sound.enabled) sound.init();
}

let twitchAttemptStart = 0, wasHiddenAfterTwitch = false;
document.addEventListener('click', (e) => {
    if (e.target.closest('a[href*="twitch.tv/avid_off"]') && !state.twitchBonusClaimed) {
        twitchAttemptStart = Date.now(); wasHiddenAfterTwitch = false;
        toast('Подпишитесь и вернитесь через 20 секунд!', 'info');
    }
});
document.addEventListener('visibilitychange', () => {
    if (state.twitchBonusClaimed || !twitchAttemptStart) return;
    if (document.visibilityState === 'hidden') wasHiddenAfterTwitch = true;
    else if (document.visibilityState === 'visible' && wasHiddenAfterTwitch) {
        const elapsed = Date.now() - twitchAttemptStart; wasHiddenAfterTwitch = false; twitchAttemptStart = 0;
        if (elapsed >= 20000) { state.twitchBonusClaimed = true; state.balance += 250000; saveState(); updateDepositButton(); sound.jackpot(); showFireworks(); toast('Спасибо! +250 000 A', 'success'); }
        else { const need = Math.ceil((20000 - elapsed) / 1000); toast(`Мало времени (ещё ${need} сек.)`, 'error'); }
    }
});

// ================= STEAM =================
function steamLogin() {
    const realm = window.location.origin + window.location.pathname;
    const returnTo = window.location.origin + window.location.pathname + '?steam_return=1';
    const params = new URLSearchParams({
        'openid.ns': 'http://specs.openid.net/auth/2.0', 'openid.mode': 'checkid_setup',
        'openid.return_to': returnTo, 'openid.realm': realm,
        'openid.identity': 'http://specs.openid.net/auth/2.0/identifier_select',
        'openid.claimed_id': 'http://specs.openid.net/auth/2.0/identifier_select'
    });
    window.location.href = STEAM_OPENID_URL + '?' + params.toString();
}
async function checkSteamReturn() {
    const urlParams = new URLSearchParams(window.location.search);
    if (urlParams.get('steam_return') !== '1') return;
    const claimedId = urlParams.get('openid.claimed_id');
    if (!claimedId) { toast('Не удалось получить SteamID', 'error'); window.history.replaceState({}, document.title, window.location.pathname); return; }
    const match = claimedId.match(/\/id\/(\d+)$/);
    if (!match) { toast('Неверный формат SteamID', 'error'); window.history.replaceState({}, document.title, window.location.pathname); return; }
    const steamId = match[1];
    state.steamId = steamId; state.isLoggedIn = 'steam';
    try {
        const resp = await fetch(`https://steamcommunity.com/profiles/${steamId}/?xml=1`);
        const text = await resp.text();
        const xml = new DOMParser().parseFromString(text, 'text/xml');
        const nick = xml.querySelector('steamID')?.textContent;
        const avatar = xml.querySelector('avatarFull')?.textContent;
        if (nick) state.nickname = nick;
        if (avatar) state.steamAvatar = avatar;
    } catch(e) { if (!state.nickname || state.nickname === 'User') state.nickname = 'SteamPlayer_' + steamId.slice(-4); }
    saveState(); closeModal('modal-login');
    toast('Вы вошли через Steam!', 'success');
    window.history.replaceState({}, document.title, window.location.pathname);
}
function loginAsGuest() { state.isLoggedIn = 'guest'; saveState(); closeModal('modal-login'); sound.click(); toast('Вы играете как гость', 'info'); }
function logout() { state.isLoggedIn = null; state.steamId = null; state.steamAvatar = null; saveState(); setTimeout(() => openModal('modal-login'), 200); }
function resetAccount() { if (!confirm('Весь прогресс будет утерян. Продолжить?')) return; localStorage.removeItem(STORAGE_KEY); location.reload(); }
function handleAvatarClick() { if (state.isLoggedIn) nav('profile'); else openModal('modal-login'); }

// ================= PROMO =================
function redeemPromo() {
    const input = document.getElementById('promoInput');
    const code = input.value.trim().toUpperCase();
    if (!code) { sound.error(); return toast('Введите промокод', 'error'); }
    if (!state.promoCodesUsed) state.promoCodesUsed = [];
    if (state.promoCodesUsed.includes(code)) { sound.error(); return toast('Промокод уже использован', 'error'); }
    const promo = PROMO_CODES[code];
    if (!promo) { sound.error(); return toast('Неверный промокод', 'error'); }
    state.balance += promo.amount; state.promoCodesUsed.push(code); saveState();
    input.value = ''; closeModal('modal-promo'); sound.jackpot(); showFireworks();
    toast(`+${fmt(promo.amount)} A по промокоду ${code}`, 'success');
}

// ================= NAV =================
function nav(page) {
    if (!state.isLoggedIn) { openModal('modal-login'); return; }
    sound.click();
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    document.getElementById('page-' + page).classList.add('active');
    document.querySelectorAll('.nav a').forEach(a => a.classList.remove('active'));
    const link = document.getElementById('nav-' + page); if(link) link.classList.add('active');
    if(page === 'profile') renderProfile();
    if(page === 'upgrade') { upSelected = []; manualTarget = null; renderUpgrade(); renderTargetList(); initWheel(); }
    if(page === 'contracts') renderContracts();
}
function openModal(id) { document.getElementById(id).classList.add('open'); }
function closeModal(id) {
    if (id === 'modal-open' && isOpening) { toast('Подождите, идёт открытие...', 'info'); return; }
    document.getElementById(id).classList.remove('open');
}

let online = Math.floor(Math.random() * 10000) + 5000;
setInterval(() => { online += Math.floor(Math.random()*21)-10; if(online<5000) online=5000; if(online>14999) online=14999; document.getElementById('onlineCount').textContent = online; }, 2000);

// ================= FETCH =================
async function fetchAllData() {
    const loadingText = document.getElementById('loadingText');
    try {
        loadingText.textContent = 'Загрузка скинов и кейсов CS2...';
        const [skinsResp, cratesResp] = await Promise.all([fetch(SKINS_URL), fetch(CRATES_URL)]);
        if (!skinsResp.ok || !cratesResp.ok) throw new Error('HTTP error');
        const rawSkins = await skinsResp.json();
        const rawCrates = await cratesResp.json();

        const rarityMap = {
            'rarity_common_weapon': 'blue', 'rarity_uncommon_weapon': 'blue',
            'rarity_rare_weapon': 'purple', 'rarity_mythical_weapon': 'pink',
            'rarity_legendary_weapon': 'red', 'rarity_ancient_weapon': 'gold'
        };

        ALL_SKINS = rawSkins
            .filter(s => s.name && s.image && !s.name.includes('StatTrak') && !s.name.includes('Souvenir'))
            .map(s => {
                const rarity = rarityMap[s.rarity?.id] || 'blue';
                const isGloves = s.name.includes('Gloves') || s.name.includes('Hand Wraps');
                const isKnife = s.name.includes('★') && !isGloves;
                const isSticker = s.name.toLowerCase().includes('sticker');
                const type = isKnife ? 'knife' : isGloves ? 'gloves' : isSticker ? 'sticker' : 'weapon';
                const rule = PRICE_RULES[rarity]?.[type];
                if (!rule) return null;
                const t = Math.random();
                const price = Math.round(rule[0] + (rule[1] - rule[0]) * Math.pow(t, 2.2));
                return { id: s.id, name: s.name, image: s.image, rarity, price, type };
            })
            .filter(Boolean);

        LEGENDARY_ITEMS.forEach(item => {
            if (!ALL_SKINS.find(s => s.id === item.id)) ALL_SKINS.push(item);
        });

        if (ALL_SKINS.length === 0) throw new Error('No skins');
        loadingText.textContent = 'Построение кейсов...';
        buildCases(rawCrates);
        buildFakeUsers();
        document.getElementById('loadingOverlay').classList.add('hidden');
        loadState(); renderCases(); initTopDrops(); renderTargetList(); checkSteamReturn();
        initWheel();
    } catch (err) {
        console.error(err);
        loadingText.textContent = 'Ошибка загрузки данных. Проверьте интернет.';
        loadingText.style.color = 'var(--red)';
    }
}

function generateCaseItems(casePrice) {
    const maxPrice = Math.min(casePrice * 20, 6000000);
    const availableSkins = ALL_SKINS.filter(s => s.price <= maxPrice && s.price > 0);
    if (availableSkins.length === 0) return [];

    const itemMap = new Map();
    DROP_TIERS.forEach(tier => {
        const target = Math.min(casePrice * tier.mult, maxPrice);
        let closest = null, minDiff = Infinity;
        for (const s of availableSkins) {
            const diff = Math.abs(s.price - target);
            if (diff < minDiff) { minDiff = diff; closest = s; }
        }
        if (closest) {
            if (itemMap.has(closest.id)) itemMap.get(closest.id).chance += tier.chance;
            else itemMap.set(closest.id, { ...closest, chance: tier.chance });
        }
    });
    return Array.from(itemMap.values());
}

function buildCases(rawCrates) {
    const caseCrates = rawCrates.filter(c => c.type === 'Case' && c.image);
    if (caseCrates.length === 0) throw new Error('No crates available');
    CASES = [];
    let nameIdx = 0;
    CASE_CATEGORIES.forEach(cat => {
        for (let i = 0; i < 10; i++) {
            const theme = CASE_NAME_THEMES[nameIdx % CASE_NAME_THEMES.length]; nameIdx++;
            const price = Math.round(cat.min + Math.random() * (cat.max - cat.min));
            const items = generateCaseItems(price);
            if (items.length < 3) continue;
            const src = caseCrates[nameIdx % caseCrates.length];
            CASES.push({ id: 'case_' + cat.key + '_' + i, name: theme + ' Case', price, image: src.image, category: cat.key, items });
        }
    });
    while (CASES.length < 100) {
        const cat = CASE_CATEGORIES[Math.floor(Math.random() * CASE_CATEGORIES.length)];
        const price = Math.round(cat.min + Math.random() * (cat.max - cat.min));
        const items = generateCaseItems(price);
        const src = caseCrates[CASES.length % caseCrates.length];
        CASES.push({ id: 'case_extra_' + CASES.length, name: (CASE_NAME_THEMES[CASES.length % CASE_NAME_THEMES.length]) + ' Case', price, image: src.image, category: cat.key, items });
    }
}

function buildFakeUsers() {
    const nicknames = ['xXxSniperxXx','DropHunter','ProGamer2024','RushB_King','CS2_Legend','CyberWolf','NightRider','ShadowStrike','AK47Master','AWPGod','LuckyDropper','SkinCollector','CaseOpener99','MegaLucky','FragMachine','HeadshotHero','NoScopeNinja','BlitzKrieger','ToxicPlayer','SilentAssassin'];
    FAKE_USERS = nicknames.map((nick) => ({
        nickname: nick,
        avatar: avatarUrl(nick),
        casesOpened: Math.floor(Math.random() * 5000) + 100,
        upgrades: Math.floor(Math.random() * 500) + 10,
        contracts: Math.floor(Math.random() * 200) + 5,
        bestDrop: Math.round((Math.random() * 25000 + 500) * 100) / 100
    }));
    FAKE_USERS_MAP = {};
    FAKE_USERS.forEach(u => { FAKE_USERS_MAP[u.nickname] = u; });
}

// ================= TOP DROPS =================
function pickDropSkin() { const pool = ALL_SKINS.filter(s => s.price >= 5000); return pool[Math.floor(Math.random()*pool.length)]; }
function pickDropUser() { return FAKE_USERS[Math.floor(Math.random()*FAKE_USERS.length)]; }
function addTopDrop(skin, user, animate) {
    const list = document.getElementById('topDropsList'); if (!list) return;
    const entry = document.createElement('div');
    entry.className = 'topdrop-entry' + (animate ? ' animate-in' : '');
    entry.style.setProperty('--rc', RARITY[skin.rarity]);
    entry.innerHTML = `<div class="td-emoji"><img src="${skin.image}" alt="" loading="lazy"></div>
        <div class="td-info"><div class="td-name">${skin.name}</div><div class="td-price">${fmt(skin.price)} A</div></div>
        <div class="td-user" data-nick="${user.nickname.replace(/"/g,'&quot;')}">${user.nickname}</div>`;
    list.prepend(entry);
    while (list.children.length > 15) list.removeChild(list.lastChild);
    if (animate) setTimeout(() => entry.classList.remove('animate-in'), 400);
}
function initTopDrops() {
    const listEl = document.getElementById('topDropsList'); if (!listEl) return;
    for (let i=0; i<10; i++) addTopDrop(pickDropSkin(), pickDropUser(), false);
    setInterval(() => addTopDrop(pickDropSkin(), pickDropUser(), true), 2800);
    listEl.addEventListener('click', (e) => {
        const userEl = e.target.closest('.td-user'); if (!userEl) return;
        const user = FAKE_USERS_MAP[userEl.dataset.nick]; if (user) openFakeProfile(user);
    });
}
function openFakeProfile(user) {
    document.getElementById('fpAvatar').innerHTML = `<img src="${user.avatar}" alt="">`;
    document.getElementById('fpNick').textContent = user.nickname;
    document.getElementById('fpCases').textContent = user.casesOpened;
    document.getElementById('fpUpgrades').textContent = user.upgrades;
    document.getElementById('fpContracts').textContent = user.contracts;
    document.getElementById('fpBestDrop').textContent = fmt(user.bestDrop) + ' A';
    openModal('modal-fake-profile');
}

// ================= RENDER CASES =================
function renderCaseHtml(c) {
    const cat = CASE_CATEGORIES.find(x => x.key === c.category);
    const color = cat ? cat.color : 'var(--accent)';
    return `<div class="case-card" onclick="openCaseModal('${c.id}')" style="--glow:${color}33;">
        <div class="case-image">${c.image ? `<img src="${c.image}" alt="">` : ''}</div>
        <div class="case-info"><div class="case-name">${c.name}</div>
        <div class="case-price"><i class="fa-solid fa-coins"></i> ${fmt(c.price)} A</div></div>
    </div>`;
}
function renderCases() {
    let html = '';
    CASE_CATEGORIES.forEach(cat => {
        const catCases = CASES.filter(c => c.category === cat.key);
        if (catCases.length === 0) return;
        html += `<div class="category-section">
            <div class="category-header" style="color:${cat.color}; border-left-color:${cat.color};">
                <i class="fa-solid ${cat.icon}"></i> ${cat.name}
                <span class="cat-count">${catCases.length} кейсов</span>
            </div>
            <div class="cases-grid">${catCases.map(renderCaseHtml).join('')}</div>
        </div>`;
    });
    document.getElementById('allCases').innerHTML = html;
    document.getElementById('casesCount').textContent = CASES.length;

    const homeSelection = [];
    CASE_CATEGORIES.forEach(cat => {
        const catCases = CASES.filter(c => c.category === cat.key);
        if (catCases.length > 0) homeSelection.push(catCases[Math.floor(Math.random() * catCases.length)]);
    });
    homeSelection.push(CASES[Math.floor(Math.random() * CASES.length)]);
    homeSelection.push(CASES[Math.floor(Math.random() * CASES.length)]);
    document.getElementById('homeCases').innerHTML = homeSelection.slice(0, 12).map(renderCaseHtml).join('');
}

function pickWeighted(items) {
    if (!items || items.length === 0) return null;
    const total = items.reduce((s, i) => s + (i.chance || 1), 0);
    let r = Math.random() * total;
    for (const it of items) { r -= (it.chance || 1); if (r <= 0) return it; }
    return items[items.length - 1];
}

// ================= SORT & PREVIEW =================
function setSort(sort) {
    currentSort = sort;
    sound.select();
    document.querySelectorAll('.sort-btn').forEach(b => b.classList.toggle('active', b.dataset.sort === sort));
    if (currentCase) renderPreview();
}

function renderPreview() {
    if (!currentCase) return;
    const previewEl = document.getElementById('casePreview');
    const totalChance = currentCase.items.reduce((s, i) => s + i.chance, 0);
    let items = [...currentCase.items];
    switch (currentSort) {
        case 'price-desc': items.sort((a,b) => b.price - a.price); break;
        case 'price-asc': items.sort((a,b) => a.price - b.price); break;
        case 'rarity-desc': items.sort((a,b) => RARITY_LEVELS[b.rarity] - RARITY_LEVELS[a.rarity]); break;
        case 'rarity-asc': items.sort((a,b) => RARITY_LEVELS[a.rarity] - RARITY_LEVELS[b.rarity]); break;
        case 'name-asc': items.sort((a,b) => a.name.localeCompare(b.name)); break;
        case 'name-desc': items.sort((a,b) => b.name.localeCompare(a.name)); break;
    }
    previewEl.innerHTML = items.map(it => {
        const pct = (it.chance / totalChance * 100);
        return `<div class="preview-card" style="--rc:${RARITY[it.rarity]}">
            <img src="${it.image}" alt="" loading="lazy">
            <div class="pc-name">${it.name}</div>
            <div class="pc-price">${fmt(it.price)} A</div>
            <div class="pc-chance"><div class="pc-percent">${pct.toFixed(2)}%</div><div>шанс</div></div>
        </div>`;
    }).join('');
}

// ================= OPEN CASE =================
function openCaseModal(id) {
    if (isOpening) return;
    sound.click();
    currentCase = CASES.find(c => c.id === id);
    document.getElementById('openModalTitle').textContent = currentCase.name + ' — ' + fmt(currentCase.price) + ' A';
    currentSort = 'price-desc';
    document.querySelectorAll('.sort-btn').forEach(b => b.classList.toggle('active', b.dataset.sort === 'price-desc'));
    renderPreview();
    document.getElementById('reelContainer').innerHTML = '';
    document.getElementById('resultGrid').innerHTML = '';
    document.getElementById('spinBtn').textContent = 'Открыть (x1)';
    document.getElementById('spinBtn').disabled = false;
    document.getElementById('fastOpenBtn').disabled = false;
    document.getElementById('spinBtn').style.display = 'flex';
    document.getElementById('fastOpenBtn').style.display = 'flex';
    openCount = 1;
    document.querySelectorAll('.mult-btn').forEach(b => b.classList.remove('active'));
    document.querySelector('.mult-btn[data-count="1"]').classList.add('active');
    openModal('modal-open');
}
document.querySelectorAll('.mult-btn').forEach(btn => {
    btn.addEventListener('click', (e) => {
        if (isOpening) return;
        sound.select();
        document.querySelectorAll('.mult-btn').forEach(b => b.classList.remove('active'));
        e.target.classList.add('active');
        openCount = parseInt(e.target.dataset.count);
        document.getElementById('spinBtn').textContent = `Открыть (x${openCount})`;
    });
});
document.getElementById('spinBtn').addEventListener('click', () => { if (!isOpening) startOpening(false); });
document.getElementById('fastOpenBtn').addEventListener('click', () => { if (!isOpening) startOpening(true); });

function startOpening(isFast) {
    const cost = currentCase.price * openCount;
    if (state.balance < cost) { sound.error(); return toast('Недостаточно средств!', 'error'); }
    state.balance -= cost;
    state.stats.casesOpened += openCount;
    saveState();
    isOpening = true;
    const token = ++spinToken;
    const winners = [];
    for (let i = 0; i < openCount; i++) winners.push(pickWeighted(currentCase.items));

    const spinBtn = document.getElementById('spinBtn'), fastBtn = document.getElementById('fastOpenBtn');
    spinBtn.disabled = true; fastBtn.disabled = true;
    if (isFast) { sound.spin(); processWinners(winners); return; }

    sound.spin();
    const reelContainer = document.getElementById('reelContainer');
    reelContainer.innerHTML = '';
    document.getElementById('resultGrid').innerHTML = '';

    let itemW, itemH;
    if (openCount === 1) { itemW = 112; itemH = 112; }
    else if (openCount <= 3) { itemW = 88; itemH = 88; }
    else if (openCount <= 6) { itemW = 70; itemH = 70; }
    else { itemW = 56; itemH = 56; }

    const WIN_START = 40, TOTAL = 50, GAP = 10;
    const strips = [];
    for (let r = 0; r < openCount; r++) {
        const viewport = document.createElement('div');
        viewport.className = 'reel-viewport';
        viewport.style.padding = (itemH * 0.15) + 'px 0';
        const strip = document.createElement('div');
        strip.className = 'reel-strip';
        strip.style.paddingLeft = `calc(50% - ${itemW / 2}px)`;
        strip.style.transform = 'translateX(0)';
        for (let i = 0; i < TOTAL; i++) {
            const it = (i >= WIN_START && i < WIN_START + 1) ? winners[r] : pickWeighted(currentCase.items);
            const d = document.createElement('div');
            d.className = 'reel-item';
            d.style.width = itemW + 'px'; d.style.height = itemH + 'px';
            d.style.borderColor = RARITY[it.rarity];
            const iconSize = Math.round(itemW * 0.5);
            d.innerHTML = `<div class="ri-emoji" style="width:${iconSize}px;height:${iconSize}px;"><img src="${it.image}" alt="" style="width:${iconSize}px;height:${iconSize}px;"></div>
                <div class="ri-name" style="font-size:${Math.max(7, Math.round(itemW * 0.08))}px;">${it.name}</div>`;
            strip.appendChild(d);
        }
        viewport.appendChild(strip);
        reelContainer.appendChild(viewport);
        const target = -(WIN_START * (itemW + GAP)) + (Math.random() * 40 - 20);
        strips.push({ strip, target });
    }
    void reelContainer.offsetWidth;
    requestAnimationFrame(() => {
        strips.forEach(s => {
            s.strip.style.transition = 'transform 4.5s cubic-bezier(0.1,0.8,0.2,1)';
            s.strip.style.transform = `translateX(${s.target}px)`;
        });
    });
    setTimeout(() => { if (token === spinToken) processWinners(winners); }, 4600);
}

function processWinners(winners) {
    isOpening = false;
    const spinBtn = document.getElementById('spinBtn'), fastBtn = document.getElementById('fastOpenBtn');
    spinBtn.disabled = false; spinBtn.textContent = 'Открыть ещё раз';
    fastBtn.disabled = false; fastBtn.textContent = 'Быстрое открытие';
    spinBtn.style.display = 'flex'; fastBtn.style.display = 'flex';

    let resHtml = '', totalVal = 0;
    let jackpot = false;
    winners.forEach(w => {
        state.inventory.push({ ...w, id: 's_' + Math.random().toString(36).slice(2,10) });
        totalVal += w.price;
        if (w.price > state.stats.bestDrop) { state.stats.bestDrop = w.price; state.topDropItem = w; }
        if (w.price > currentCase.price * 2) jackpot = true;
        resHtml += `<div class="result-card" style="border-color:${RARITY[w.rarity]}; background:${RARITY[w.rarity]}22;">
            <div class="rc-emoji"><img src="${w.image}" alt=""></div>
            <div style="font-size:10px; font-weight:600;">${w.name}</div>
            <div style="font-size:11px; color:var(--gold); font-weight:700;">${fmt(w.price)} A</div></div>`;
    });
    saveState(); renderTopDrop();
    document.getElementById('resultGrid').innerHTML = resHtml;
    if (jackpot) { sound.jackpot(); showFireworks(); toast(`ДЖЕКПОТ! Выпало на ${fmt(totalVal)} A`, 'success'); }
    else if (totalVal > currentCase.price * openCount) { sound.win(); toast(`Выпало на ${fmt(totalVal)} A`, 'success'); }
    else { sound.click(); toast(`Выпало на ${fmt(totalVal)} A`, ''); }
}

// ================= UPGRADE =================
function renderUpgrade() {
    const invGrid = document.getElementById('upgradeInventory');
    if (state.inventory.length === 0) invGrid.innerHTML = '<p style="font-size:12px; color:var(--text-secondary); grid-column:1/-1;">Пусто</p>';
    else {
        invGrid.innerHTML = state.inventory.map(it => `
            <div class="inv-card ${upSelected.includes(it.id) ? 'selected' : ''}" onclick="toggleUpSource('${it.id}')" style="--rc:${RARITY[it.rarity]}">
                <div class="inv-emoji"><img src="${it.image}" alt="" loading="lazy"></div>
                <div class="inv-name">${it.name}</div>
                <div class="inv-price">${fmt(it.price)} A</div>
            </div>`).join('');
    }
    updateUpgradeUI();
}

function selectAllForUpgrade() {
    if (upSelected.length === state.inventory.length) {
        upSelected = [];
        toast('Выбор снят', 'info');
    } else {
        upSelected = state.inventory.map(i => i.id);
        toast(`Выбрано ${upSelected.length} предметов`, 'success');
    }
    sound.select();
    renderUpgrade();
}

function toggleUpSource(id) { sound.select(); const idx = upSelected.indexOf(id); if (idx > -1) upSelected.splice(idx, 1); else upSelected.push(id); renderUpgrade(); }
document.getElementById('chanceSlider').addEventListener('input', (e) => { document.getElementById('chanceValue').textContent = e.target.value + '%'; updateUpgradeUI(); });

function setRarityFilter(r) { sound.select(); TARGET_RARITY_FILTER = r; document.querySelectorAll('.rarity-btn').forEach(b => b.classList.toggle('active', b.dataset.rarity === r)); renderTargetList(); }
function renderTargetList() {
    const listEl = document.getElementById('targetList'); if (!listEl) return;
    const search = (document.getElementById('targetSearch')?.value || '').toLowerCase();
    let filtered = ALL_SKINS;
    if (TARGET_RARITY_FILTER !== 'all') filtered = filtered.filter(s => s.rarity === TARGET_RARITY_FILTER);
    if (search) filtered = filtered.filter(s => s.name.toLowerCase().includes(search));
    filtered = filtered.slice(0, 200);
    listEl.innerHTML = filtered.map(s => `
        <div class="target-item" onclick="selectTarget('${s.id}')" style="--rc:${RARITY[s.rarity]}">
            <div class="ti-img"><img src="${s.image}" alt="" loading="lazy"></div>
            <div class="ti-info"><div class="ti-name">${s.name}</div><div class="ti-price">${fmt(s.price)} A</div></div></div>`).join('');
}
function selectTarget(id) { const skin = ALL_SKINS.find(s => s.id === id); if (skin) { sound.select(); manualTarget = skin; updateUpgradeUI(); toast(`Цель: ${skin.name}`, 'info'); } }

function applyPreset(num) {
    const val = parseInt(document.getElementById('preset' + num).value) || 50;
    document.getElementById('chanceSlider').value = val;
    document.getElementById('chanceValue').textContent = val + '%';
    document.querySelectorAll('.preset-btn').forEach(b => b.classList.remove('active'));
    document.querySelector(`.preset-btn[data-preset="${num}"]`).classList.add('active');
    sound.select();
    updateUpgradeUI();
}
function updatePresetLabel(num) {
    const val = parseInt(document.getElementById('preset' + num).value) || 50;
    document.querySelector(`.preset-btn[data-preset="${num}"]`).textContent = val + '%';
    state.presets[num - 1] = val;
    saveState();
}
function setWheelMode(mode) {
    wheelMode = mode;
    document.querySelectorAll('.mode-btn').forEach(b => b.classList.toggle('active', b.dataset.mode === mode));
    sound.select();
}

function initWheel() {
    const labels = document.getElementById('wheelLabels');
    if (!labels) return;
    const positions = [
        { angle: 0, text: '0%' },
        { angle: 90, text: '25%' },
        { angle: 180, text: '50%' },
        { angle: 270, text: '75%' }
    ];
    labels.innerHTML = positions.map(p => {
        const rad = (p.angle - 90) * Math.PI / 180;
        const r = 48;
        const x = 50 + r * Math.cos(rad);
        const y = 50 + r * Math.sin(rad);
        return `<div class="wheel-label" style="left:${x}%; top:${y}%;">${p.text}</div>`;
    }).join('');
}

function updateUpgradeUI() {
    const btn = document.getElementById('doUpgradeBtn');
    const wheel = document.getElementById('upgradeWheel');
    const chance = parseInt(document.getElementById('chanceSlider').value);
    document.getElementById('upSelectedCount').textContent = upSelected.length;
    let totalValue = 0;
    upSelected.forEach(id => { const item = state.inventory.find(i => i.id === id); if(item) totalValue += item.price; });
    const tgtEmojiEl = document.getElementById('tgtEmoji');
    if(totalValue === 0) {
        btn.disabled = true; btn.textContent = 'Выберите скины';
        tgtEmojiEl.innerHTML = '❓';
        document.getElementById('tgtName').textContent = 'Выберите скин справа';
        document.getElementById('tgtPrice').textContent = '0.00 A';
        wheel.style.background = 'conic-gradient(var(--bg-secondary) 0deg 360deg)';
        return;
    }
    let targetSkin = manualTarget;
    if (!targetSkin) {
        const targetPrice = totalValue / (chance / 100);
        let closest = ALL_SKINS[0], minDiff = Infinity;
        ALL_SKINS.forEach(s => { const diff = Math.abs(s.price - targetPrice); if(diff < minDiff) { minDiff = diff; closest = s; } });
        targetSkin = closest;
    }
    const realChance = Math.min(100, Math.max(1, (totalValue / targetSkin.price) * 100));
    document.getElementById('chanceSlider').value = Math.round(realChance);
    document.getElementById('chanceValue').textContent = Math.round(realChance) + '%';
    tgtEmojiEl.innerHTML = `<img src="${targetSkin.image}" alt="">`;
    document.getElementById('tgtName').textContent = targetSkin.name;
    document.getElementById('tgtPrice').textContent = fmt(targetSkin.price) + ' A';
    document.getElementById('tgtName').style.color = RARITY[targetSkin.rarity];
    const deg = Math.min(360, realChance * 3.6);
    wheel.style.background = `conic-gradient(var(--green) 0deg ${deg}deg, var(--red) ${deg}deg 360deg)`;
    btn.disabled = false; btn.textContent = 'Апгрейд';
}

document.getElementById('doUpgradeBtn').addEventListener('click', () => {
    if (upSelected.length === 0) return;
    let totalValue = 0;
    upSelected.forEach(id => { const item = state.inventory.find(i => i.id === id); if(item) totalValue += item.price; });
    let targetSkin = manualTarget;
    if (!targetSkin) {
        const chance = parseInt(document.getElementById('chanceSlider').value);
        const targetPrice = totalValue / (chance / 100);
        let closest = ALL_SKINS[0], minDiff = Infinity;
        ALL_SKINS.forEach(s => { const diff = Math.abs(s.price - targetPrice); if(diff < minDiff) { minDiff = diff; closest = s; } });
        targetSkin = closest;
    }
    if (!targetSkin) return;
    const realChance = Math.min(100, Math.max(1, (totalValue / targetSkin.price) * 100));
    const isWin = Math.random() * 100 < realChance;
    isOpening = true;
    sound.upgradeSpin();

    const btn = document.getElementById('doUpgradeBtn');
    btn.disabled = true; btn.textContent = 'Крутим...';

    const wheel = document.getElementById('upgradeWheel');
    const pointer = document.getElementById('wheelPointer');

    const targetAngle = isWin
        ? Math.random() * (realChance * 3.6)
        : (realChance * 3.6) + Math.random() * (360 - (realChance * 3.6));

    const finalWheelAngle = 360 * 5 + (360 - targetAngle);

    if (wheelMode === 'gamble') {
        const totalDuration = 7000 + Math.random() * 2000;

        wheel.style.transition = 'none';
        wheel.style.transform = 'rotate(0deg)';
        void wheel.offsetWidth;

        pointer.classList.remove('spinning');
        pointer.style.transition = 'none';
        pointer.style.transform = 'translate(-50%, -50%) rotate(0deg)';
        void pointer.offsetWidth;

        const phases = [
            { to: finalWheelAngle * 0.35, dur: 1300, ease: 'cubic-bezier(0.30, 0.90, 0.40, 1.0)' },
            { to: finalWheelAngle * 0.58, dur: 1500, ease: 'cubic-bezier(0.55, 0.00, 0.75, 0.40)' },
            { to: finalWheelAngle * 0.82, dur: 1700, ease: 'cubic-bezier(0.20, 1.00, 0.30, 1.0)' },
            { to: finalWheelAngle * 0.95, dur: 1600, ease: 'cubic-bezier(0.65, 0.00, 0.85, 0.30)' },
            { to: finalWheelAngle,        dur: 1800, ease: 'cubic-bezier(0.15, 1.00, 0.25, 1.0)' }
        ];

        const pointerSpins = 6 + Math.random() * 3;
        pointer.classList.add('spinning');
        pointer.style.transition = `transform ${totalDuration}ms cubic-bezier(0.25, 0.1, 0.3, 1)`;
        requestAnimationFrame(() => {
            pointer.style.transform = `translate(-50%, -50%) rotate(${360 * pointerSpins}deg)`;
        });

        let acc = 0;
        phases.forEach((ph, i) => {
            setTimeout(() => {
                wheel.style.transition = `transform ${ph.dur}ms ${ph.ease}`;
                wheel.style.transform = `rotate(${ph.to}deg)`;
                sound.tone(220 + i * 50, 0.09, 'triangle', 0.05);
            }, acc);
            acc += ph.dur - 200;
        });

        setTimeout(() => {
            isOpening = false;
            pointer.classList.remove('spinning');
            pointer.style.transition = 'none';
            pointer.style.transform = 'translate(-50%, -50%) rotate(0deg)';
            setTimeout(() => { pointer.style.transition = 'transform 4.2s cubic-bezier(0.15, 0.85, 0.25, 1)'; }, 50);

            finishUpgrade(isWin, targetSkin, btn, wheel);
        }, totalDuration);
    } else {
        wheel.style.transition = 'none';
        wheel.style.transform = 'rotate(0deg)';
        void wheel.offsetWidth;

        pointer.classList.remove('spinning');
        pointer.style.transition = 'none';
        pointer.style.transform = 'translate(-50%, -50%) rotate(0deg)';
        void pointer.offsetWidth;

        requestAnimationFrame(() => {
            wheel.style.transition = 'transform 4.2s cubic-bezier(0.15, 0.85, 0.25, 1)';
            wheel.style.transform = `rotate(${finalWheelAngle}deg)`;

            pointer.classList.add('spinning');
            pointer.style.transform = `translate(-50%, -50%) rotate(${360 * 4}deg)`;
        });

        setTimeout(() => {
            isOpening = false;
            pointer.classList.remove('spinning');
            pointer.style.transition = 'none';
            pointer.style.transform = 'translate(-50%, -50%) rotate(0deg)';
            setTimeout(() => { pointer.style.transition = 'transform 4.2s cubic-bezier(0.15, 0.85, 0.25, 1)'; }, 50);

            finishUpgrade(isWin, targetSkin, btn, wheel);
        }, 4300);
    }
});

function finishUpgrade(isWin, targetSkin, btn, wheel) {
    state.inventory = state.inventory.filter(i => !upSelected.includes(i.id));
    state.stats.upgrades++;
    if (isWin) {
        state.inventory.push({ ...targetSkin, id: 's_' + Math.random().toString(36).slice(2,10) });
        sound.jackpot(); showFireworks();
        toast(`УСПЕХ! Получен ${targetSkin.name}`, 'success');
        if (targetSkin.price > state.stats.bestDrop) {
            state.stats.bestDrop = targetSkin.price;
            state.topDropItem = targetSkin;
            renderTopDrop();
        }
    } else {
        sound.error();
        toast(`Неудача. Скины сгорели.`, 'error');
    }
    upSelected = []; manualTarget = null; saveState();
    btn.disabled = false; btn.textContent = 'Выберите скины';
    renderUpgrade();
    wheel.style.transition = 'none';
    wheel.style.transform = 'rotate(0deg)';
    setTimeout(() => { wheel.style.transition = 'transform 4s cubic-bezier(0.1,0.8,0.2,1)'; }, 50);
}

// ================= CONTRACTS =================
function renderContracts() {
    const grid = document.getElementById('contractInventory');
    contractSelected = [];
    if(state.inventory.length === 0) { grid.innerHTML = '<p style="font-size:12px; color:var(--text-secondary);">Инвентарь пуст</p>'; return; }
    grid.innerHTML = state.inventory.map(it => `
        <div class="inv-card" onclick="toggleContract('${it.id}')" id="contract-${it.id}" style="--rc:${RARITY[it.rarity]}">
            <div class="inv-emoji"><img src="${it.image}" alt="" loading="lazy"></div>
            <div class="inv-name">${it.name}</div>
            <div class="inv-price">${fmt(it.price)} A</div></div>`).join('');
    document.getElementById('contractCount').textContent = '0';
    document.getElementById('doContractBtn').disabled = true;
    const slot = document.getElementById('contractSlot');
    slot.classList.remove('completed');
    slot.innerHTML = '<i class="fa-solid fa-question"></i>';
    slot.style.borderColor = 'var(--border)';
}
function toggleContract(id) {
    sound.select();
    const el = document.getElementById('contract-' + id);
    const idx = contractSelected.indexOf(id);
    if(idx > -1) { contractSelected.splice(idx,1); el.classList.remove('selected'); }
    else { if(contractSelected.length >= 10) { toast('Максимум 10 предметов', 'info'); return; } contractSelected.push(id); el.classList.add('selected'); }
    document.getElementById('contractCount').textContent = contractSelected.length;
    document.getElementById('doContractBtn').disabled = contractSelected.length < 3;
}

document.getElementById('doContractBtn').addEventListener('click', () => {
    if(contractSelected.length < 3 || contractSelected.length > 10) return;
    const items = contractSelected.map(id => state.inventory.find(i => i.id === id));
    const inputTotal = items.reduce((s, i) => s + i.price, 0);
    let maxLvl = 1; items.forEach(it => { if(RARITY_LEVELS[it.rarity] > maxLvl) maxLvl = RARITY_LEVELS[it.rarity]; });
    const nextLvl = Math.min(maxLvl + 1, 5);
    const nextRarity = Object.keys(RARITY_LEVELS).find(k => RARITY_LEVELS[k] === nextLvl);
    const pool = ALL_SKINS.filter(s => s.rarity === nextRarity && s.price >= inputTotal * 0.3 && s.price <= inputTotal * 15);
    if(pool.length === 0) { sound.error(); return toast('Нет подходящих предметов для контракта', 'error'); }
    const newItem = pool[Math.floor(Math.random()*pool.length)];
    sound.contractCreate();
    state.inventory = state.inventory.filter(i => !contractSelected.includes(i.id));
    state.inventory.push({ ...newItem, id: 's_' + Math.random().toString(36).slice(2,10) });
    state.stats.contracts++;
    if(newItem.price > state.stats.bestDrop) { state.stats.bestDrop = newItem.price; state.topDropItem = newItem; renderTopDrop(); }
    saveState();
    const slot = document.getElementById('contractSlot');
    slot.innerHTML = ''; slot.classList.remove('completed'); void slot.offsetWidth;
    slot.innerHTML = `<img src="${newItem.image}" alt="">`;
    slot.style.borderColor = RARITY[newItem.rarity];
    slot.classList.add('completed');
    const isProfitable = newItem.price > inputTotal;
    if (isProfitable) { sound.jackpot(); showFireworks(); toast(`Контракт успешен! Получен ${newItem.name} (${fmt(newItem.price)} A)`, 'success'); }
    else { sound.win(); toast(`Контракт готов! Получен ${newItem.name} (${fmt(newItem.price)} A)`, 'success'); }
    setTimeout(() => {
        document.getElementById('contractCount').textContent = '0';
        document.getElementById('doContractBtn').disabled = true;
        const grid = document.getElementById('contractInventory');
        contractSelected = [];
        if (state.inventory.length === 0) grid.innerHTML = '<p style="font-size:12px; color:var(--text-secondary);">Инвентарь пуст</p>';
        else grid.innerHTML = state.inventory.map(it => `
            <div class="inv-card" onclick="toggleContract('${it.id}')" id="contract-${it.id}" style="--rc:${RARITY[it.rarity]}">
                <div class="inv-emoji"><img src="${it.image}" alt="" loading="lazy"></div>
                <div class="inv-name">${it.name}</div>
                <div class="inv-price">${fmt(it.price)} A</div></div>`).join('');
    }, 400);
});

// ================= PROFILE =================
function renderProfile() {
    const grid = document.getElementById('profileInventory');
    grid.innerHTML = state.inventory.map(it => `
        <div class="inv-card" style="--rc:${RARITY[it.rarity]}">
            <div class="inv-emoji"><img src="${it.image}" alt="" loading="lazy"></div>
            <div class="inv-name">${it.name}</div>
            <div class="inv-price">${fmt(it.price)} A</div>
            <button class="btn btn-ghost" style="width:100%; margin-top:8px; font-size:10px;" onclick="sellItem('${it.id}')">Продать</button></div>`).join('') || '<p style="color:var(--text-secondary); grid-column:1/-1;">Пусто</p>';
    const pAvatar = document.getElementById('profileAvatar');
    if (state.isLoggedIn === 'steam' && state.steamAvatar) pAvatar.innerHTML = `<img src="${state.steamAvatar}" alt="">`;
    else pAvatar.innerHTML = `<img src="${avatarUrl(state.nickname)}" alt="">`;
    updateUI();
}
function sellItem(id) {
    const idx = state.inventory.findIndex(i => i.id === id); if(idx === -1) return;
    sound.deposit();
    state.balance += state.inventory[idx].price; state.inventory.splice(idx,1);
    saveState(); renderProfile(); toast('Предмет продан', 'success');
}

// ================= START =================
fetchAllData();
</script>
</body>
</html>
