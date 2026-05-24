# My-Journal
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>How I Healed — A Living Book</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,700;1,400;1,500&family=Lora:ital,wght@0,400;0,500;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
:root{--bg:#0e0c0a;--surface:#1c1916;--surface2:#242018;--border:rgba(255,255,255,0.07);--border2:rgba(255,255,255,0.04);--ink:#f0ead8;--ink2:#b8ae98;--ink3:#7a7265;--gold:#c9a052;--gold-dim:#8a6c2e;--gold-glow:rgba(201,160,82,0.12);--sage:#6b9e7a;--rust:#b85a35;--cream:#f0ead8;--skip:#5a7a9e;--you:#c49a6c;}
*{box-sizing:border-box;margin:0;padding:0;}html{scroll-behavior:smooth;}
body{background:var(--bg);color:var(--ink);font-family:'DM Sans',sans-serif;min-height:100vh;overflow-x:hidden;}
body::before{content:'';position:fixed;inset:0;background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");pointer-events:none;z-index:1000;opacity:0.4;}

/* SPLASH */
.splash{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:60px 24px;text-align:center;position:relative;}
.splash::before{content:'';position:absolute;top:0;left:50%;transform:translateX(-50%);width:1px;height:80px;background:linear-gradient(to bottom,transparent,var(--gold));opacity:0.4;}
.splash-eyebrow{font-size:11px;letter-spacing:3px;text-transform:uppercase;color:var(--gold);margin-bottom:24px;opacity:0.8;}
.splash h1{font-family:'Playfair Display',serif;font-style:italic;font-weight:400;font-size:clamp(2.4rem,6vw,4rem);color:var(--cream);line-height:1.2;letter-spacing:-1px;margin-bottom:8px;}
.splash h2{font-family:'Playfair Display',serif;font-weight:400;font-size:clamp(1rem,2.5vw,1.4rem);color:var(--ink3);letter-spacing:1px;margin-bottom:40px;}
.splash-divider{width:40px;height:1px;background:var(--gold);opacity:0.4;margin:0 auto 32px;}
.an-wrap{max-width:520px;margin:0 auto 40px;width:100%;}
.an-wrap textarea{width:100%;background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:16px 20px;font-family:'Lora',serif;font-style:italic;font-size:15px;line-height:1.8;color:var(--ink2);resize:none;outline:none;transition:border-color 0.2s;min-height:120px;}
.an-wrap textarea:focus{border-color:var(--gold-dim);}
.an-wrap textarea::placeholder{color:var(--ink3);}

/* NAV */
.nav-bar{position:sticky;top:0;z-index:100;background:rgba(14,12,10,0.94);backdrop-filter:blur(12px);border-bottom:1px solid var(--border);display:flex;justify-content:center;gap:4px;padding:12px 24px;flex-wrap:wrap;}
.nav-btn{font-size:11px;font-weight:500;letter-spacing:1.2px;text-transform:uppercase;padding:7px 16px;border-radius:100px;border:1px solid transparent;background:transparent;color:var(--ink3);cursor:pointer;transition:all 0.2s;}
.nav-btn:hover{color:var(--ink);border-color:var(--border);}
.nav-btn.active{background:var(--gold);color:var(--bg);border-color:var(--gold);}

/* PANELS */
.panel{display:none;animation:riseIn 0.4s ease;}.panel.active{display:block;}
@keyframes riseIn{from{opacity:0;transform:translateY(10px);}to{opacity:1;transform:translateY(0);}}
.container{max-width:720px;margin:0 auto;padding:48px 24px 100px;}

/* TYPE */
.section-label{font-size:10px;letter-spacing:2.5px;text-transform:uppercase;color:var(--gold);margin-bottom:8px;opacity:0.8;}
.section-title{font-family:'Playfair Display',serif;font-size:clamp(1.4rem,3vw,2rem);font-weight:400;color:var(--cream);margin-bottom:6px;}
.section-sub{font-family:'Lora',serif;font-style:italic;font-size:14px;color:var(--ink3);line-height:1.7;margin-bottom:36px;}

/* CARDS */
.card{background:var(--surface);border:1px solid var(--border);border-radius:16px;padding:28px 32px;margin-bottom:20px;}
@media(max-width:520px){.card{padding:20px 18px;}}
.card-label{font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--gold);margin-bottom:14px;opacity:0.7;}

/* FORMS */
label{display:block;font-size:10px;letter-spacing:1.5px;text-transform:uppercase;color:var(--ink3);margin-bottom:7px;font-weight:500;}
input[type="text"],textarea{width:100%;background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:11px 15px;font-family:'DM Sans',sans-serif;font-size:14px;color:var(--ink);outline:none;transition:border-color 0.2s;resize:none;}
input::placeholder,textarea::placeholder{color:var(--ink3);}
input:focus,textarea:focus{border-color:var(--gold-dim);}
textarea{line-height:1.65;}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:14px;}
@media(max-width:500px){.grid2{grid-template-columns:1fr;}}
.field{margin-bottom:14px;}

/* RECORDER */
.recorder-wrap{display:flex;flex-direction:column;align-items:center;padding:24px 0 12px;gap:12px;}
.record-btn{width:80px;height:80px;border-radius:50%;border:2px solid var(--border);background:var(--surface2);color:var(--ink2);cursor:pointer;display:flex;align-items:center;justify-content:center;transition:all 0.3s ease;flex-shrink:0;}
.record-btn:hover{border-color:var(--gold-dim);color:var(--gold);}
.record-btn.recording{background:rgba(184,90,53,0.2);border-color:var(--rust);color:var(--rust);animation:recPulse 2s ease-in-out infinite;}
@keyframes recPulse{0%,100%{box-shadow:0 0 0 0 rgba(184,90,53,0.3);}50%{box-shadow:0 0 0 18px rgba(184,90,53,0);}}
.rec-status{font-size:12px;letter-spacing:1px;color:var(--ink3);text-align:center;}
.rec-status.live{color:var(--rust);}
.rec-timer{font-size:11px;color:var(--ink3);display:none;letter-spacing:1px;font-variant-numeric:tabular-nums;}
audio{width:100%;border-radius:8px;margin-top:4px;}

/* UPLOAD ZONE */
.upload-zone{border:1px dashed rgba(201,160,82,0.3);border-radius:12px;padding:20px;text-align:center;cursor:pointer;transition:all 0.2s;background:var(--surface2);}
.upload-zone:hover{border-color:var(--gold);background:rgba(201,160,82,0.05);}
.upload-zone input{display:none;}
.upload-zone-label{font-size:13px;color:var(--ink3);line-height:1.6;}
.upload-zone-label span{color:var(--gold);cursor:pointer;}

/* BUTTONS */
.btn{font-family:'DM Sans',sans-serif;font-size:12px;font-weight:500;letter-spacing:0.8px;padding:10px 22px;border-radius:100px;border:none;cursor:pointer;transition:all 0.2s;display:inline-flex;align-items:center;gap:7px;}
.btn-gold{background:var(--gold);color:var(--bg);}.btn-gold:hover{background:#d4a85a;}
.btn-ghost{background:transparent;border:1px solid var(--border);color:var(--ink2);}.btn-ghost:hover{border-color:var(--ink3);color:var(--ink);}
.btn-sage{background:rgba(107,158,122,0.2);color:var(--sage);border:1px solid rgba(107,158,122,0.3);}.btn-sage:hover{background:rgba(107,158,122,0.3);}
.btn-skip{background:rgba(90,122,158,0.15);color:var(--skip);border:1px solid rgba(90,122,158,0.25);}.btn-skip:hover{background:rgba(90,122,158,0.25);}
.btn-na{background:rgba(122,114,101,0.12);color:var(--ink3);border:1px solid rgba(122,114,101,0.2);}.btn-na:hover{background:rgba(122,114,101,0.2);}
.btn-rust{background:rgba(184,90,53,0.15);color:var(--rust);border:1px solid rgba(184,90,53,0.25);}.btn-rust:hover{background:rgba(184,90,53,0.25);}
.btn:disabled{opacity:0.35;cursor:not-allowed;}
.btn-row{display:flex;gap:10px;flex-wrap:wrap;margin-top:14px;align-items:center;}

/* REFLECTION */
.reflection-block{display:none;margin-top:20px;border-top:1px solid var(--border);padding-top:20px;}
.reflection-block.visible{display:block;}
.ref-label{font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--sage);margin-bottom:12px;opacity:0.8;}
.ref-section{margin-bottom:18px;}
.ref-section-title{font-size:10px;letter-spacing:1.5px;text-transform:uppercase;color:var(--gold);margin-bottom:6px;opacity:0.7;}
.ref-text{font-family:'Lora',serif;font-size:15px;line-height:1.8;color:var(--ink2);}

/* AUTO-CATEGORIZED TOAST */
.cat-toast{background:var(--surface);border:1px solid rgba(107,158,122,0.3);border-radius:12px;padding:16px 20px;margin-top:16px;display:none;}
.cat-toast.visible{display:block;}
.cat-toast-label{font-size:10px;letter-spacing:1.5px;text-transform:uppercase;color:var(--sage);margin-bottom:10px;opacity:0.8;}
.cat-item{display:flex;align-items:flex-start;gap:10px;padding:8px 0;border-bottom:1px solid var(--border2);}
.cat-item:last-child{border-bottom:none;}
.cat-tag{font-size:10px;letter-spacing:1px;text-transform:uppercase;padding:3px 8px;border-radius:100px;white-space:nowrap;flex-shrink:0;}
.cat-tag-lessons{background:rgba(107,158,122,0.15);color:var(--sage);}
.cat-tag-emulate{background:rgba(201,160,82,0.15);color:var(--gold);}
.cat-tag-manifest{background:rgba(184,90,53,0.12);color:var(--rust);}
.cat-tag-wip{background:rgba(122,114,101,0.15);color:var(--ink3);}
.cat-item-text{font-family:'Lora',serif;font-size:13px;line-height:1.6;color:var(--ink2);}

/* TRANSCRIPT */
.transcript-area{display:none;margin-top:16px;}
.trans-scroll{background:var(--surface2);border-radius:10px;padding:14px 16px;font-size:13px;line-height:1.7;color:var(--ink2);max-height:160px;overflow-y:auto;white-space:pre-wrap;border:1px solid var(--border2);}

/* BACKUP BAR */
.backup-bar{background:var(--surface);border-bottom:1px solid var(--border);padding:10px 24px;display:flex;align-items:center;justify-content:center;gap:12px;flex-wrap:wrap;}
.backup-bar-label{font-size:11px;color:var(--ink3);letter-spacing:0.5px;}

/* GROW */
.progress-wrap{display:flex;align-items:center;gap:12px;margin-bottom:28px;}
.prog-bar{flex:1;height:3px;background:var(--surface2);border-radius:2px;overflow:hidden;}
.prog-fill{height:100%;background:var(--gold);border-radius:2px;transition:width 0.5s ease;}
.prog-label{font-size:11px;color:var(--ink3);white-space:nowrap;}
.you-badge{display:inline-flex;align-items:center;gap:5px;font-size:10px;letter-spacing:1.5px;text-transform:uppercase;padding:3px 10px;border-radius:100px;background:rgba(196,154,108,0.12);color:var(--you);border:1px solid rgba(196,154,108,0.25);margin-bottom:12px;}
.cat-badge{display:inline-block;font-size:10px;letter-spacing:1.5px;text-transform:uppercase;padding:4px 12px;border-radius:100px;background:var(--gold-glow);color:var(--gold);border:1px solid rgba(201,160,82,0.2);margin-bottom:12px;}
.prompt-card{background:var(--surface);border:1px solid var(--border);border-radius:20px;padding:36px 32px 28px;margin-bottom:20px;position:relative;}
@media(max-width:520px){.prompt-card{padding:24px 18px 20px;}}
.prompt-cat{position:absolute;top:24px;right:28px;font-size:11px;color:var(--ink3);letter-spacing:1px;}
.prompt-q{font-family:'Playfair Display',serif;font-size:clamp(1.1rem,2.5vw,1.4rem);font-weight:400;color:var(--cream);line-height:1.55;margin-bottom:20px;}
.prompt-ctx{font-family:'Lora',serif;font-style:italic;font-size:13px;color:var(--ink3);line-height:1.7;margin-bottom:20px;padding:12px 16px;background:var(--surface2);border-radius:8px;border-left:2px solid var(--gold-dim);}
.mode-tabs{display:flex;gap:8px;margin-bottom:16px;}
.mode-tab{font-size:11px;letter-spacing:1px;text-transform:uppercase;padding:6px 14px;border-radius:100px;border:1px solid var(--border);background:transparent;color:var(--ink3);cursor:pointer;transition:all 0.2s;}
.mode-tab.active{background:var(--surface2);color:var(--ink);border-color:var(--gold-dim);}
.prompt-actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:20px;padding-top:20px;border-top:1px solid var(--border2);align-items:center;}
.answered-card{background:var(--surface);border:1px solid rgba(107,158,122,0.18);border-radius:16px;padding:24px 28px;margin-bottom:14px;}
.answered-q{font-family:'Playfair Display',serif;font-style:italic;font-size:15px;color:var(--ink2);margin-bottom:10px;line-height:1.5;}
.answered-a{font-family:'Lora',serif;font-size:14px;line-height:1.75;color:var(--ink);white-space:pre-wrap;}
.answered-meta{font-size:11px;color:var(--ink3);margin-top:10px;display:flex;gap:10px;flex-wrap:wrap;}
.analysis-block{margin-top:14px;padding-top:14px;border-top:1px solid var(--border2);}
.analysis-label{font-size:10px;letter-spacing:1.5px;text-transform:uppercase;color:var(--sage);margin-bottom:6px;opacity:0.8;}
.analysis-text{font-family:'Lora',serif;font-size:13px;line-height:1.75;color:var(--ink2);font-style:italic;}
.skipped-section{margin-top:36px;}
.skipped-title{font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--ink3);margin-bottom:14px;padding-bottom:10px;border-bottom:1px solid var(--border2);}
.skipped-item{display:flex;justify-content:space-between;align-items:flex-start;padding:12px 0;border-bottom:1px solid var(--border2);gap:12px;}
.skipped-item:last-child{border-bottom:none;}
.skipped-q{font-size:13px;color:var(--ink3);line-height:1.5;font-family:'Lora',serif;font-style:italic;flex:1;}
.tiny-btn{font-size:11px;padding:3px 10px;border-radius:100px;border:1px solid var(--border);background:transparent;color:var(--ink3);cursor:pointer;transition:all 0.15s;white-space:nowrap;}
.tiny-btn:hover{color:var(--ink);border-color:var(--ink3);}

/* BOOK */
.book-header{text-align:center;padding:60px 24px 48px;border-bottom:1px solid var(--border);margin-bottom:48px;}
.book-title{font-family:'Playfair Display',serif;font-style:italic;font-size:clamp(2rem,5vw,3.2rem);color:var(--cream);line-height:1.2;margin-bottom:10px;}
.book-divider{width:30px;height:1px;background:var(--gold);opacity:0.4;margin:20px auto;}
.book-author{font-size:12px;letter-spacing:2px;text-transform:uppercase;color:var(--ink3);}
.book-an{max-width:560px;margin:0 auto;font-family:'Lora',serif;font-style:italic;font-size:15px;line-height:1.9;color:var(--ink2);}
.chapter{margin-bottom:64px;position:relative;}
.chapter::before{content:'';position:absolute;left:-32px;top:8px;width:1px;height:calc(100% - 8px);background:linear-gradient(to bottom,var(--gold-dim),transparent);opacity:0.5;}
@media(max-width:600px){.chapter::before{display:none;}}
.ch-meta{display:flex;align-items:center;gap:12px;margin-bottom:16px;}
.ch-num{font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--gold);opacity:0.7;}
.ch-era{font-size:11px;color:var(--ink3);font-style:italic;font-family:'Lora',serif;}
.ch-title{font-family:'Playfair Display',serif;font-size:clamp(1.3rem,3vw,1.8rem);font-weight:500;color:var(--cream);margin-bottom:20px;line-height:1.3;}
.ch-body{font-family:'Lora',serif;font-size:16px;line-height:2;color:var(--ink2);white-space:pre-wrap;}
.book-empty{text-align:center;padding:80px 24px;font-family:'Lora',serif;font-style:italic;color:var(--ink3);font-size:17px;line-height:2;}
.book-controls{display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:12px;margin-bottom:40px;}
.entry-count{font-size:12px;color:var(--ink3);}
.book-regen{text-align:center;padding:32px 0;border-top:1px solid var(--border);margin-top:48px;}

/* DEPTH QUESTIONS */
.depth-block{margin-top:56px;padding:32px;background:rgba(201,160,82,0.05);border:1px solid rgba(201,160,82,0.2);border-radius:20px;}
.depth-label{font-size:11px;letter-spacing:2.5px;text-transform:uppercase;color:var(--gold);margin-bottom:10px;opacity:0.9;}
.depth-sub{font-family:'Lora',serif;font-style:italic;font-size:13px;color:var(--ink3);line-height:1.7;margin-bottom:20px;}
.depth-q{font-family:'Playfair Display',serif;font-size:16px;color:var(--cream);line-height:1.6;padding:14px 0;border-bottom:1px solid rgba(201,160,82,0.12);}
.depth-q:last-child{border-bottom:none;padding-bottom:0;}

/* ENTRIES */
.entry-row{border-bottom:1px solid var(--border2);padding:20px 0;cursor:pointer;}
.entry-row:last-child{border-bottom:none;}
.entry-row-hdr{display:flex;justify-content:space-between;align-items:flex-start;gap:12px;margin-bottom:8px;}
.entry-era{font-family:'Playfair Display',serif;font-style:italic;color:var(--gold);font-size:15px;}
.entry-date{font-size:11px;color:var(--ink3);}
.entry-prev{font-size:13px;color:var(--ink3);line-height:1.6;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;}
.entry-exp{display:none;margin-top:16px;}.entry-exp.open{display:block;}

/* DICT */
.dict-entry{padding:18px 0;border-bottom:1px solid var(--border2);}.dict-entry:last-child{border-bottom:none;}
.dict-text{font-family:'Lora',serif;font-size:16px;line-height:1.7;color:var(--ink);margin-bottom:4px;}
.dict-src{font-size:12px;color:var(--ink3);font-style:italic;}
.dict-actions{display:flex;gap:8px;margin-top:8px;}
.add-form{margin-top:24px;padding-top:20px;border-top:1px solid var(--border);}
.empty-dict{padding:32px 0;text-align:center;font-family:'Lora',serif;font-style:italic;color:var(--ink3);font-size:15px;}

/* LOADING */
.loading{display:flex;align-items:center;gap:6px;}
.ld{width:5px;height:5px;border-radius:50%;background:var(--gold);animation:db 1.4s ease-in-out infinite;}
.ld:nth-child(2){animation-delay:0.2s;}.ld:nth-child(3){animation-delay:0.4s;}
@keyframes db{0%,80%,100%{opacity:0.2;transform:scale(0.8);}40%{opacity:1;transform:scale(1);}}

::-webkit-scrollbar{width:4px;}::-webkit-scrollbar-track{background:transparent;}::-webkit-scrollbar-thumb{background:var(--border);border-radius:2px;}
</style>
</head>
<body>

<!-- SPLASH -->
<div id="splash" class="splash" style="display:none">
  <div class="splash-eyebrow">A Living Memoir</div>
  <h1>How I Healed</h1>
  <h2>through reflection, honesty & AI</h2>
  <div class="splash-divider"></div>
  <div class="an-wrap">
    <label style="color:var(--ink3);font-size:11px;letter-spacing:1.5px;text-transform:uppercase;display:block;margin-bottom:10px">Write your author's note — why did you start this?</label>
    <textarea id="anInput" rows="5" placeholder="I started writing this because I finally got tired of carrying things I didn't understand..."></textarea>
    <div class="btn-row" style="justify-content:center;margin-top:16px">
      <button class="btn btn-gold" onclick="saveAN()">Begin</button>
    </div>
  </div>
</div>

<!-- BACKUP BAR -->
<div class="backup-bar" id="backupBar" style="display:none">
  <span class="backup-bar-label">Your data lives in this browser</span>
  <button class="btn btn-ghost" style="font-size:11px;padding:6px 14px" onclick="exportData()">⬇ Export Backup</button>
  <label class="btn btn-ghost" style="font-size:11px;padding:6px 14px;cursor:pointer">⬆ Import Backup<input type="file" accept=".json" style="display:none" onchange="importData(event)"></label>
</div>

<!-- NAV -->
<nav class="nav-bar" id="mainNav" style="display:none">
  <button class="nav-btn active" onclick="go('journal',this)">Journal</button>
  <button class="nav-btn" onclick="go('grow',this)">Grow</button>
  <button class="nav-btn" onclick="go('book',this)">The Book</button>
  <button class="nav-btn" onclick="go('entries',this)">Entries</button>
  <button class="nav-btn" onclick="go('lessons',this)">Lessons</button>
  <button class="nav-btn" onclick="go('emulate',this)">Emulate</button>
  <button class="nav-btn" onclick="go('manifest',this)">Manifest</button>
  <button class="nav-btn" onclick="go('wip',this)">In Progress</button>
</nav>

<!-- ═══ JOURNAL ═══ -->
<div id="tab-journal" class="panel active" style="display:none">
  <div class="container">
    <div class="section-label">New Entry</div>
    <div class="section-title" id="eraHeading">Journal</div>
    <p class="section-sub">No pressure, no schedule. Just you, showing up.</p>

    <div class="card">
      <div class="card-label">Check In</div>
      <div class="grid2">
        <div class="field"><label>Date</label><input type="text" id="entryDate" placeholder="e.g. May 16, 2026"></div>
        <div class="field"><label>My Era</label><input type="text" id="entryEra" placeholder="e.g. Follow Your Gut Era"></div>
      </div>
      <div class="grid2">
        <div class="field"><label>One Gratitude</label><input type="text" id="entryGratitude" placeholder="Something I'm thankful for..."></div>
        <div class="field"><label>One Frustration</label><input type="text" id="entryFrustration" placeholder="What's been heavy..."></div>
      </div>
      <div class="field"><label>Where am I at? (optional)</label><textarea id="entryMood" rows="2" placeholder="A sentence or two..."></textarea></div>
    </div>

    <div class="card">
      <div class="card-label">Journal Entry</div>
      <p style="font-size:13px;color:var(--ink3);line-height:1.7;margin-bottom:16px">Type it, paste a transcript, or record your voice — whatever works for you today.</p>

      <!-- Input mode tabs -->
      <div class="mode-tabs" style="margin-bottom:20px">
        <button class="mode-tab active" id="jTabType" onclick="jSetInputMode('type')">✎ Type / Paste</button>
        <button class="mode-tab" id="jTabRecord" onclick="jSetInputMode('record')">🎙 Record</button>
      </div>

      <!-- TYPE / PASTE MODE -->
      <div id="jTypeMode">
        <textarea id="jTypeText" rows="7" placeholder="Write freely, or paste a transcript from your voice memo app... no structure needed, just whatever's on your mind."></textarea>
      </div>

      <!-- RECORD MODE -->
      <div id="jRecordMode" style="display:none">
        <div class="recorder-wrap">
          <button class="record-btn" id="jRecordBtn" onclick="toggleRec('j')">
            <svg id="jMicIcon" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M12 1a3 3 0 0 0-3 3v8a3 3 0 0 0 6 0V4a3 3 0 0 0-3-3z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/><line x1="12" y1="19" x2="12" y2="23"/><line x1="8" y1="23" x2="16" y2="23"/></svg>
            <svg id="jStopIcon" width="26" height="26" viewBox="0 0 24 24" fill="currentColor" style="display:none"><rect x="6" y="6" width="12" height="12" rx="2"/></svg>
          </button>
          <div class="rec-status" id="jRecStatus">tap to begin</div>
          <div class="rec-timer" id="jRecTimer">00:00</div>
        </div>
        <div id="jAudioWrap" style="display:none"><audio id="jAudioEl" controls></audio></div>
        <div class="transcript-area" id="jTranscriptArea">
          <div style="font-size:10px;letter-spacing:1.5px;text-transform:uppercase;color:var(--ink3);margin-bottom:8px">What you said</div>
          <div class="trans-scroll" id="jTranscriptBox"></div>
        </div>
      </div>

      <div class="btn-row">
        <button class="btn btn-sage" id="jReflectBtn" onclick="journalReflect()">Ask Claude to Reflect</button>
        <button class="btn btn-ghost" id="jClearBtn" onclick="clearJ()" style="display:none">Clear</button>
      </div>

      <div class="reflection-block" id="jReflectionBlock">
        <div class="ref-label">Claude's Reflection</div>
        <div id="jReflectionContent"></div>
      </div>

      <div class="cat-toast" id="jCatToast">
        <div class="cat-toast-label">✦ Auto-saved to your categories</div>
        <div id="jCatItems"></div>
      </div>
    </div>

    <div style="text-align:center;margin-top:8px">
      <button class="btn btn-gold" onclick="saveEntry()" style="padding:13px 36px;font-size:13px">Save Entry</button>
    </div>
  </div>
</div>

<!-- ═══ GROW ═══ -->
<div id="tab-grow" class="panel" style="display:none">
  <div class="container">
    <div class="section-label">The Prompt Deck</div>
    <div class="section-title">Grow</div>
    <p class="section-sub">Questions that go somewhere. Answer what lands, skip what doesn't. N/A removes it forever. <span style="color:var(--you)">✦ yours</span> = questions you wrote yourself.</p>
    <div class="progress-wrap">
      <div class="prog-bar"><div class="prog-fill" id="progFill" style="width:0%"></div></div>
      <div class="prog-label" id="progLabel">0 answered</div>
    </div>
    <div id="activePrompt"></div>
    <div id="answeredWrap" style="margin-top:36px"></div>
    <div class="skipped-section" id="skippedSec" style="display:none">
      <div class="skipped-title">Skipped — will come back around</div>
      <div id="skippedList"></div>
    </div>
    <div class="skipped-section" id="naSec" style="display:none">
      <div class="skipped-title">Not Applicable — permanently set aside</div>
      <div id="naList"></div>
    </div>
  </div>
</div>

<!-- ═══ BOOK ═══ -->
<div id="tab-book" class="panel" style="display:none">
  <div class="container" style="max-width:680px;padding-top:0">
    <div class="book-header">
      <div class="book-title">How I Healed</div>
      <div class="book-divider"></div>
      <div class="book-author">A Living Memoir</div>
      <div class="book-divider"></div>
      <div class="book-an" id="bookAN"></div>
    </div>
    <div class="book-controls">
      <div class="entry-count" id="bookCount"></div>
      <button class="btn btn-gold" onclick="genBook()" id="genBtn">✦ Write the Next Chapter</button>
    </div>
    <div id="bookContent"></div>
    <div class="book-regen" id="bookRegen" style="display:none">
      <p style="font-size:13px;color:var(--ink3);font-style:italic;font-family:'Lora',serif;margin-bottom:16px">The book grows with every entry and answer you add.</p>
      <button class="btn btn-ghost" onclick="genBook()">Regenerate from everything</button>
    </div>
  </div>
</div>

<!-- ═══ ENTRIES ═══ -->
<div id="tab-entries" class="panel" style="display:none">
  <div class="container">
    <div class="section-label">Your Story So Far</div>
    <div class="section-title">All Entries</div>
    <p class="section-sub">Every time you showed up.</p>
    <div class="card"><div id="entriesList"></div></div>
  </div>
</div>

<!-- ═══ LESSONS ═══ -->
<div id="tab-lessons" class="panel" style="display:none">
  <div class="container">
    <div class="section-label">Dictionary of Self</div>
    <div class="section-title">Lessons Learned</div>
    <p class="section-sub">Things you figured out — from your own words, your own life. Some added automatically from your journal.</p>
    <div class="card">
      <div id="lessonsList"></div>
      <div class="add-form">
        <label>Add Manually</label><textarea id="newLesson" rows="2" placeholder="What do I know now that I didn't before..."></textarea>
        <div class="btn-row"><input type="text" id="lessonSrc" placeholder="From which moment?" style="max-width:200px"><button class="btn btn-sage" onclick="addDict('lessons','newLesson','lessonSrc')">Add</button></div>
      </div>
    </div>
  </div>
</div>

<!-- ═══ EMULATE ═══ -->
<div id="tab-emulate" class="panel" style="display:none">
  <div class="container">
    <div class="section-label">Becoming</div>
    <div class="section-title">Things to Emulate</div>
    <p class="section-sub">Traits, energy, ways of being. Not goals — something quieter.</p>
    <div class="card">
      <div id="emulateList"></div>
      <div class="add-form">
        <label>Add Manually</label><textarea id="newEmulate" rows="2" placeholder="How do I want to move through the world..."></textarea>
        <div class="btn-row"><input type="text" id="emulateSrc" placeholder="Where did this come from?" style="max-width:200px"><button class="btn btn-gold" onclick="addDict('emulate','newEmulate','emulateSrc')">Add</button></div>
      </div>
    </div>
  </div>
</div>

<!-- ═══ MANIFEST ═══ -->
<div id="tab-manifest" class="panel" style="display:none">
  <div class="container">
    <div class="section-label">Calling It In</div>
    <div class="section-title">Manifestations</div>
    <p class="section-sub">What you're building toward. The voice that talks you down.</p>
    <div class="card">
      <div id="manifestList"></div>
      <div class="add-form">
        <label>Add Manually</label><textarea id="newManifest" rows="2" placeholder="I am... / I'm calling in... / When the voice says ___, I remind myself..."></textarea>
        <div class="btn-row"><button class="btn btn-rust" onclick="addDict('manifest','newManifest',null)">Add</button></div>
      </div>
    </div>
  </div>
</div>

<!-- ═══ WIP ═══ -->
<div id="tab-wip" class="panel" style="display:none">
  <div class="container">
    <div class="section-label">Still Moving Through</div>
    <div class="section-title">Works in Progress</div>
    <p class="section-sub">Things you're sitting with. No timeline. No pressure to resolve.</p>
    <div class="card">
      <div id="wipList"></div>
      <div class="add-form">
        <label>Add Manually</label><textarea id="newWip" rows="2" placeholder="Something I'm still sitting with..."></textarea>
        <div class="btn-row"><button class="btn btn-ghost" onclick="addDict('wip','newWip',null)">Add</button></div>
      </div>
    </div>
  </div>
</div>

<script>
// ══════════════════════════════════════════════════
// STORAGE
// ══════════════════════════════════════════════════
const S={get:(k,d)=>{try{return JSON.parse(localStorage.getItem(k))??d;}catch{return d;}},set:(k,v)=>localStorage.setItem(k,JSON.stringify(v))};
let entries=S.get('hj4_entries',[]),lessons=S.get('hj4_lessons',[]),emulate=S.get('hj4_emulate',[]),manifest=S.get('hj4_manifest',[]),wip=S.get('hj4_wip',[]),chapters=S.get('hj4_chapters',[]),authorNote=S.get('hj4_an',''),PS=S.get('hj4_ps',{answered:[],skipped:[],na:[]});
const $=x=>document.getElementById(x);

// ══════════════════════════════════════════════════
// EXPORT / IMPORT
// ══════════════════════════════════════════════════
function exportData(){
  const data={entries,lessons,emulate,manifest,wip,chapters,authorNote,PS,exportedAt:new Date().toISOString(),version:'hj4'};
  const blob=new Blob([JSON.stringify(data,null,2)],{type:'application/json'});
  const a=document.createElement('a');a.href=URL.createObjectURL(blob);
  a.download=`healing-journal-backup-${new Date().toISOString().slice(0,10)}.json`;a.click();
}
function importData(ev){
  const file=ev.target.files[0];if(!file)return;
  const reader=new FileReader();
  reader.onload=e=>{
    try{
      const d=JSON.parse(e.target.result);
      if(!d.version||!d.entries)throw new Error('Invalid backup file');
      if(!confirm(`This will restore a backup from ${d.exportedAt?.slice(0,10)||'unknown date'}. Your current data will be replaced. Continue?`))return;
      entries=d.entries||[];lessons=d.lessons||[];emulate=d.emulate||[];manifest=d.manifest||[];wip=d.wip||[];chapters=d.chapters||[];authorNote=d.authorNote||'';PS=d.PS||{answered:[],skipped:[],na:[]};
      S.set('hj4_entries',entries);S.set('hj4_lessons',lessons);S.set('hj4_emulate',emulate);S.set('hj4_manifest',manifest);S.set('hj4_wip',wip);S.set('hj4_chapters',chapters);S.set('hj4_an',authorNote);S.set('hj4_ps',PS);
      alert('Backup restored successfully ✦');location.reload();
    }catch{alert('Could not read backup file. Make sure it\'s a valid journal backup.');}
  };
  reader.readAsText(file);
}

// ══════════════════════════════════════════════════
// RECORDER STATE
// ══════════════════════════════════════════════════
const RS={j:{mr:null,chunks:[],blob:null,isRec:false,tmr:null,sec:0,tx:'',ref:''},g:{mr:null,chunks:[],blob:null,isRec:false,tmr:null,sec:0,tx:'',ref:''}};
let jInputMode='type';
let jUploadTx='';

function jSetInputMode(mode){
  jInputMode=mode;
  $('jTypeMode').style.display=mode==='type'?'block':'none';
  $('jRecordMode').style.display=mode==='record'?'block':'none';
  $('jTabType').classList.toggle('active',mode==='type');
  $('jTabRecord').classList.toggle('active',mode==='record');
}

function toggleRec(c){RS[c].isRec?stopR(c):startR(c);}

async function startR(c){
  const r=RS[c];
  try{
    const st=await navigator.mediaDevices.getUserMedia({audio:true,video:false});
    const opts=['audio/webm;codecs=opus','audio/webm','audio/ogg','audio/mp4',''].filter(t=>!t||MediaRecorder.isTypeSupported(t));
    r.mr=new MediaRecorder(st,opts[0]?{mimeType:opts[0]}:{});
    r.chunks=[];r.tx='';
    r.mr.ondataavailable=e=>{if(e.data&&e.data.size>0)r.chunks.push(e.data);};
    r.mr.onstop=()=>{
      const mime=r.mr.mimeType||'audio/webm';
      r.blob=new Blob(r.chunks,{type:mime});
      const url=URL.createObjectURL(r.blob);
      $(c+'AudioEl').src=url;$(c+'AudioWrap').style.display='block';
      if(c==='j'){$('jReflectBtn').disabled=false;$('jClearBtn').style.display='inline-flex';}
      else{$('gReflectBtn').disabled=false;$('gClearBtn').style.display='inline-flex';}
      st.getTracks().forEach(t=>t.stop());
    };
    r.mr.start(1000);r.isRec=true;
    $(c+'RecordBtn').classList.add('recording');$(c+'MicIcon').style.display='none';$(c+'StopIcon').style.display='block';
    $(c+'RecStatus').textContent='recording — tap to stop';$(c+'RecStatus').classList.add('live');
    $(c+'RecTimer').style.display='block';r.sec=0;
    r.tmr=setInterval(()=>{r.sec++;const m=String(Math.floor(r.sec/60)).padStart(2,'0'),s=String(r.sec%60).padStart(2,'0');$(c+'RecTimer').textContent=`${m}:${s}`;},1000);
  }catch(err){
    console.error(err);
    alert('Microphone access needed. Please allow microphone access in your browser settings, then try again.');
  }
}

function stopR(c){
  const r=RS[c];
  if(r.mr&&r.mr.state!=='inactive')r.mr.stop();
  r.isRec=false;clearInterval(r.tmr);
  $(c+'RecordBtn').classList.remove('recording');$(c+'MicIcon').style.display='block';$(c+'StopIcon').style.display='none';
  $(c+'RecStatus').textContent='recording saved ✦';$(c+'RecStatus').classList.remove('live');
}

function clearJ(){
  const r=RS.j;r.blob=null;r.tx='';r.ref='';jUploadTx='';
  $('jTypeText').value='';
  $('jAudioWrap').style.display='none';
  $('jTranscriptArea').style.display='none';
  $('jReflectionBlock').classList.remove('visible');
  $('jCatToast').classList.remove('visible');
  $('jClearBtn').style.display='none';
  $('jRecStatus').textContent='tap to begin';
  $('jRecTimer').style.display='none';$('jRecTimer').textContent='00:00';
}

// ══════════════════════════════════════════════════
// AUDIO UPLOAD + TRANSCRIPTION
// Handles iPhone MPEG-4 audio (.m4a) of any size
// ══════════════════════════════════════════════════
function setUploadStatus(ctx,msg){
  if(ctx==='j')$('jUploadStatusText').textContent=msg;
  else $('gUploadStatusText').textContent=msg;
}
function setUploadTx(ctx,tx){
  if(ctx==='j'){
    jUploadTx=tx;
    $('jUploadTranscriptBox').textContent=tx;
    $('jUploadTranscriptArea').style.display='block';
    $('jReflectBtn').disabled=false;
    $('jClearBtn').style.display='inline-flex';
  } else {
    gUploadTx=tx;
    $('gUploadTranscriptBox').textContent=tx;
    $('gUploadTranscriptArea').style.display='block';
    $('gReflectBtn').disabled=false;
    $('gClearBtn').style.display='inline-flex';
  }
}

async function handleAudioUpload(ev,ctx){
  const file=ev.target.files[0];if(!file)return;
  const url=URL.createObjectURL(file);

  // Show audio preview
  if(ctx==='j'){$('jUploadAudio').src=url;$('jUploadStatus').style.display='block';}
  else{$('gAudioEl2').src=url;$('gUploadStatus').style.display='block';}
  setUploadStatus(ctx,'Reading your voice memo...');

  // Always use audio/mp4 for iPhone .m4a — most reliable with Claude API
  const ext=(file.name||'').split('.').pop().toLowerCase();
  const extMap={m4a:'audio/mp4',mp4:'audio/mp4',mp3:'audio/mpeg',wav:'audio/wav',ogg:'audio/ogg',aac:'audio/aac',aiff:'audio/aiff',aif:'audio/aiff'};
  const mime=extMap[ext]||(file.type&&file.type!=='application/octet-stream'?file.type:'audio/mp4');

  // For large files: split into 4MB chunks, transcribe each, join results
  const CHUNK_BYTES = 4 * 1024 * 1024; // 4MB per chunk
  const totalChunks = Math.ceil(file.size / CHUNK_BYTES);

  try{
    let fullTranscript='';

    for(let i=0;i<totalChunks;i++){
      const chunkNum=i+1;
      setUploadStatus(ctx, totalChunks>1
        ? `Transcribing part ${chunkNum} of ${totalChunks}...`
        : 'Transcribing your voice memo...');

      const start=i*CHUNK_BYTES;
      const end=Math.min(start+CHUNK_BYTES,file.size);
      const chunk=file.slice(start,end);

      const b64=await new Promise((res,rej)=>{
        const fr=new FileReader();
        fr.onload=e=>res(e.target.result.split(',')[1]);
        fr.onerror=rej;
        fr.readAsDataURL(chunk);
      });

      const contextNote=totalChunks>1
        ?`This is part ${chunkNum} of ${totalChunks} of a longer audio recording. Transcribe exactly what is spoken in this segment only.`
        :'Please transcribe this audio recording exactly as spoken. Output only the transcription, nothing else.';

      const response=await fetch('https://api.anthropic.com/v1/messages',{
        method:'POST',
        headers:{'Content-Type':'application/json','anthropic-version':'2023-06-01','anthropic-dangerous-direct-browser-access':'true'},
        body:JSON.stringify({
          model:'claude-sonnet-4-20250514',
          max_tokens:2000,
          messages:[{role:'user',content:[
            {type:'text',text:contextNote},
            {type:'document',source:{type:'base64',media_type:mime,data:b64}}
          ]}]
        })
      });

      const data=await response.json();
      if(data.error){throw new Error(data.error.message||'API error');}
      const segment=data.content?.find(b=>b.type==='text')?.text||'';
      fullTranscript+=(fullTranscript?' ':'')+segment.trim();
    }

    if(!fullTranscript.trim()){throw new Error('No transcript returned');}
    setUploadStatus(ctx,'Transcribed ✦');
    setUploadTx(ctx,fullTranscript);

  }catch(err){
    console.error('Upload error:',err);
    setUploadStatus(ctx,`Could not transcribe: ${err.message||'unknown error'}. Try a shorter clip or check your connection.`);
  }
}

// ══════════════════════════════════════════════════
// GET ACTIVE TRANSCRIPT
// ══════════════════════════════════════════════════
function getJTx(){
  if(jInputMode==='type') return $('jTypeText').value.trim();
  return RS.j.tx||'';
}

// ══════════════════════════════════════════════════
// AUTO-CATEGORIZE
// ══════════════════════════════════════════════════
async function autoCategorize(transcript,reflection,source){
  if(!transcript&&!reflection)return;
  try{
    const res=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'Content-Type':'application/json','anthropic-version':'2023-06-01','anthropic-dangerous-direct-browser-access':'true'},body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:600,messages:[{role:'user',content:`You are analyzing a journal entry from someone on a healing journey. Based on the content below, extract 1-4 key insights and assign each to the most fitting category. Respond ONLY in valid JSON array format, nothing else.

Categories:
- "lessons" = something they've learned or realized
- "emulate" = a trait, behaviour or way of being they want to grow into
- "manifest" = something they're calling in, affirming, or building toward
- "wip" = something they're still working through, unresolved, or sitting with

Journal entry: "${transcript||''}"
Reflection received: "${reflection||''}"

Respond ONLY with a JSON array like:
[{"category":"lessons","text":"I learned that..."},{"category":"wip","text":"I'm still working through..."}]

Only include items that are genuinely present in the content. Minimum 1, maximum 4. Keep each text under 120 characters.`}]})});
    const data=await res.json();
    const raw=data.content?.find(b=>b.type==='text')?.text||'[]';
    const clean=raw.replace(/```json|```/g,'').trim();
    const items=JSON.parse(clean);
    if(!Array.isArray(items)||!items.length)return;

    const catMap={lessons,emulate,manifest,wip};
    const keyMap={lessons:'hj4_lessons',emulate:'hj4_emulate',manifest:'hj4_manifest',wip:'hj4_wip'};
    const added=[];

    items.forEach(item=>{
      if(!item.category||!item.text)return;
      const arr=catMap[item.category];if(!arr)return;
      arr.push({id:Date.now()+Math.random(),text:item.text,source:source||'journal entry',addedAt:new Date().toISOString(),resolved:false,auto:true});
      S.set(keyMap[item.category],arr);
      added.push(item);
    });

    if(added.length){
      const tagCols={lessons:'cat-tag-lessons',emulate:'cat-tag-emulate',manifest:'cat-tag-manifest',wip:'cat-tag-wip'};
      const names={lessons:'Lesson',emulate:'Emulate',manifest:'Manifest',wip:'In Progress'};
      $('jCatItems').innerHTML=added.map(a=>`<div class="cat-item"><span class="cat-tag ${tagCols[a.category]||''}">${names[a.category]||a.category}</span><span class="cat-item-text">${a.text}</span></div>`).join('');
      $('jCatToast').classList.add('visible');
    }
  }catch(e){console.log('Auto-categorize error:',e);}
}

// ══════════════════════════════════════════════════
// JOURNAL REFLECT
// ══════════════════════════════════════════════════
function fmtRef(text){
  const secs=[{k:'WHAT I HEARD YOU SAY',col:'var(--ink2)'},{k:'REFLECTION QUESTIONS',col:'var(--gold)'},{k:'WHAT THIS MIGHT BE POINTING TO',col:'var(--sage)'}];
  let html='';
  secs.forEach((s,i)=>{
    const nk=secs[i+1]?.k,start=text.indexOf(s.k);if(start===-1)return;
    const end=nk?text.indexOf(nk):text.length;
    const body=text.slice(start+s.k.length,end!==-1?end:undefined).trim();
    html+=`<div class="ref-section"><div class="ref-section-title" style="color:${s.col}">${s.k}</div><div class="ref-text">${body.replace(/\n/g,'<br>')}</div></div>`;
  });
  return html||`<div class="ref-text">${text.replace(/\n/g,'<br>')}</div>`;
}

async function journalReflect(){
  const tx=getJTx();
  if(!tx.trim()){alert(jInputMode==='type'?'Type or paste something first — even a few sentences.':'No recording found. Hit the record button first.');return;}
  const btn=$('jReflectBtn');btn.disabled=true;btn.innerHTML='<span class="loading"><div class="ld"></div><div class="ld"></div><div class="ld"></div></span>';
  const era=$('entryEra').value||entries[0]?.era||'unspecified';
  try{
    const res=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'Content-Type':'application/json','anthropic-version':'2023-06-01','anthropic-dangerous-direct-browser-access':'true'},body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:1000,messages:[{role:'user',content:`You are a warm, grounded reflection companion on someone's healing journey.
Era: "${era}" | Gratitude: "${$('entryGratitude').value||'—'}" | Frustration: "${$('entryFrustration').value||'—'}"
Lessons so far: "${lessons.slice(-5).map(l=>l.text).join('; ')||'none yet'}"
Works in progress: "${wip.filter(w=>!w.resolved).slice(-3).map(w=>w.text).join('; ')||'none yet'}"
Voice journal: "${tx.trim()}"

Respond warmly — no fluff, no toxic positivity. Three labelled sections:
WHAT I HEARD YOU SAY
(2-4 sentences — reflect back what they shared, show them they were truly heard)
REFLECTION QUESTIONS
(2-3 real questions that came naturally from what they shared)
WHAT THIS MIGHT BE POINTING TO
(2-3 sentences on patterns, themes, or what might be quietly forming)`}]})});
    const data=await res.json();
    const text=data.content?.find(b=>b.type==='text')?.text||'';
    RS.j.ref=text;
    $('jReflectionContent').innerHTML=fmtRef(text);
    $('jReflectionBlock').classList.add('visible');
    $('jClearBtn').style.display='inline-flex';
    // Auto-categorize in background
    autoCategorize(tx,text,`Journal — ${$('entryDate').value||'undated'}`);
  }catch{$('jReflectionContent').innerHTML='<div class="ref-text">Could not reach Claude right now. Try again in a moment.</div>';$('jReflectionBlock').classList.add('visible');}
  btn.disabled=false;btn.textContent='Ask Claude to Reflect';
}

// ══════════════════════════════════════════════════
// SAVE ENTRY
// ══════════════════════════════════════════════════
function saveEntry(){
  const tx=getJTx(),date=$('entryDate').value.trim(),era=$('entryEra').value.trim(),gratitude=$('entryGratitude').value.trim(),frustration=$('entryFrustration').value.trim(),mood=$('entryMood').value.trim();
  if(!tx.trim()&&!mood&&!gratitude){alert('Add something first — even just a gratitude counts.');return;}
  entries.unshift({id:Date.now(),date:date||'Undated',era:era||(entries[0]?.era||''),gratitude,frustration,mood,transcript:tx.trim(),reflection:RS.j.ref,savedAt:new Date().toISOString()});
  S.set('hj4_entries',entries);
  if(era){$('eraHeading').textContent=era;$('entryEra').placeholder=era;}
  ['entryDate','entryEra','entryGratitude','entryFrustration','entryMood'].forEach(x=>{$(x).value='';});
  clearJ();
  const btn=document.querySelector('[onclick="saveEntry()"]'),orig=btn.textContent;
  btn.textContent='Entry saved ✦';btn.disabled=true;setTimeout(()=>{btn.textContent=orig;btn.disabled=false;},2500);
}

// ══════════════════════════════════════════════════
// PROMPTS
// ══════════════════════════════════════════════════
const P=[
  {id:'r01',c:'Relationships',q:'When you sense something is off with someone close to you, what does that feeling actually feel like in your body — before you say a word?',x:'This is about learning to trust the signal before you act on it.'},
  {id:'r02',c:'Relationships',q:'How do you want to approach your partner when you sense sadness in them — even when they haven\'t told you anything is wrong?',x:'Think about the version of yourself you\'re growing into.'},
  {id:'r03',c:'Relationships',q:'When someone you love is angry, what\'s your first instinct — and is that instinct serving you or protecting you from something?'},
  {id:'r04',c:'Relationships',q:'Think of a time you shut down in a conversation instead of speaking. What were you actually afraid would happen if you said the thing?',x:'Take your time with this one.'},
  {id:'r05',c:'Relationships',q:'What does feeling truly heard in a relationship look like to you? Have you ever had it?'},
  {id:'r06',c:'Relationships',q:'When you sense restlessness in someone close to you, do you tend to try to fix it, give space, or go quiet? Where does that come from?'},
  {id:'r07',c:'Relationships',q:'How do you want to handle it when you\'re the one who\'s off — when someone asks if you\'re okay and you\'re not?'},
  {id:'r08',c:'Relationships',q:'What\'s one thing you wish someone in a past relationship had done differently when you were struggling, that you want to do differently for others now?'},
  {id:'r09',c:'Relationships',q:'When conflict starts to rise, what does your body tell you to do? And what do you actually want to do instead?'},
  {id:'r10',c:'Relationships',q:'What does a safe relationship feel like — not in theory, but in the specific small moments that make you exhale?'},
  {id:'r11',c:'Relationships',q:'Have you ever stayed in a dynamic past the point where you knew it wasn\'t right? What kept you there, really?',x:'Be honest. There\'s no wrong answer.'},
  {id:'r12',c:'Relationships',q:'How do you want to handle being wrong in a relationship — not just saying sorry, but actually moving through it?'},
  {id:'r13',c:'Relationships',q:'What does emotional unavailability look like to you — and have you ever been the unavailable one?'},
  {id:'r14',c:'Relationships',q:'When you sense someone pulling away, what story do you immediately tell yourself? Is that story usually true?'},
  {id:'r15',c:'Relationships',q:'How do you want to show love to someone who receives it differently than you give it?'},
  {id:'r16',c:'Relationships',y:1,q:'What is your love language? What is your partner\'s, if applicable? How do you honour their love language — and how do they honour yours?'},
  {id:'r17',c:'Relationships',y:1,q:'What do you need in a relationship to feel fulfilled? What about in friendships? When you answer, notice whether you\'re drawing from past, present, or envisioned experience.',x:'The answer tells you whether you\'re living it, missing it, or still building toward it.'},
  {id:'r18',c:'Relationships',y:1,q:'Are you an easy person to love — both romantically and as a friend? Are you consistent? Do you choose who gets your effort?'},
  {id:'r19',c:'Relationships',y:1,q:'Who is the reason a relationship keeps going? If the answer is anything other than "equal," how does that make you feel?'},
  {id:'r20',c:'Relationships',y:1,q:'When we want a certain trait from a partner, is it hypocritical if we don\'t offer that same thing ourselves?',x:'This one is worth sitting with honestly.'},
  {id:'r21',c:'Relationships',y:1,q:'Is there something someone has asked you to do multiple times that you still haven\'t done? How important is that request to them — and how important are they to you?'},
  {id:'r22',c:'Relationships',y:1,q:'Where would you fall for traits like patience, presence, communication, effort? Where does your partner or close friend fall? Does any gap create friction?'},
  {id:'s01',c:'Self-Awareness',q:'What\'s the thought pattern you catch yourself in most often that you know isn\'t true anymore — but still shows up?'},
  {id:'s02',c:'Self-Awareness',q:'When you interrupt yourself mid-thought and tell yourself you\'re bad or overthinking — where did you first learn to do that?',x:'You mentioned this. It matters.'},
  {id:'s03',c:'Self-Awareness',q:'What does your gut actually feel like when it\'s trying to tell you something? Describe the physical sensation, not just the thought.'},
  {id:'s04',c:'Self-Awareness',q:'When do you feel most like yourself — unguarded, unperformed, just you?'},
  {id:'s05',c:'Self-Awareness',q:'What emotion do you find hardest to sit with — not just to feel, but to stay in without escaping it?'},
  {id:'s06',c:'Self-Awareness',q:'What does your inner critic sound like? Whose voice does it remind you of, if anyone\'s?'},
  {id:'s07',c:'Self-Awareness',q:'What do you do when you\'re in a good place emotionally that you forget to do when things get heavy?'},
  {id:'s08',c:'Self-Awareness',q:'How do you know — not think, but know — when you\'re not being true to yourself in a situation?'},
  {id:'s09',c:'Self-Awareness',q:'What\'s a version of you that used to show up that you don\'t want back? What made them disappear?'},
  {id:'s10',c:'Self-Awareness',q:'When your brain shuts off mid-thought — what do you think it\'s protecting you from?',x:'You said this happens. This is worth sitting with.'},
  {id:'s11',c:'Self-Awareness',q:'What are you proud of about how far you\'ve already come, even if no one has named it out loud?'},
  {id:'s12',c:'Self-Awareness',q:'When you\'re in a spiral, what\'s the first thing you notice — a thought, something in your body, or a behaviour?'},
  {id:'s13',c:'Self-Awareness',q:'What boundaries do you struggle to hold, even when you know they\'re right?'},
  {id:'s14',c:'Self-Awareness',q:'What do you need to feel regulated that you\'ve been afraid to ask for or give yourself?'},
  {id:'s15',c:'Self-Awareness',q:'What does it feel like in your body the moment before you shrink yourself for someone else?'},
  {id:'s16',c:'Self-Awareness',y:1,q:'Do you find it easier to identify critiques in others than in yourself? Do you actively seek flaws, or notice the positive more naturally?'},
  {id:'s17',c:'Self-Awareness',y:1,q:'Do you consider yourself more judgmental, or do you tend to see the world through rose-coloured glasses — or somewhere in the middle?'},
  {id:'s18',c:'Self-Awareness',y:1,q:'What is your response to trauma or conflict — fight, flight, or freeze? Does it differ by situation? What do you think is the origin of your response?'},
  {id:'s19',c:'Self-Awareness',y:1,q:'Are you able to name your emotion, identify its cause, and know what you need from others — if anything?'},
  {id:'s20',c:'Self-Awareness',y:1,q:'What emotion or state of mind do you find yourself in most often?'},
  {id:'s21',c:'Self-Awareness',y:1,q:'What insecurities do you carry? Or if it\'s hard to name one — what adjective or situation makes you feel less than?'},
  {id:'s22',c:'Self-Awareness',y:1,q:'Ask yourself what kind of "artist" you are — not in the traditional sense. Let the question be vague. See where you go with it.',x:'Not many people see themselves as artists. That\'s exactly why this is interesting.'},
  {id:'s23',c:'Self-Awareness',y:1,q:'To uncover the layers of your mask — what does taking it off look like? How different would your answers be if you just said what you wanted to say?',x:'Unfiltered doesn\'t have to mean unkind. You can still wrap honesty in your values.'},
  {id:'s24',c:'Self-Awareness',y:1,q:'Try this: "One side of me feels _____, and another side of me feels _____." When the outer layer is stripped away — what lies beneath?'},
  {id:'s25',c:'Self-Awareness',y:1,q:'What is the crutch you use that prevents you from fully understanding your potential? How would you approach life if it were taken away?'},
  {id:'s26',c:'Self-Awareness',y:1,q:'Who or what makes you doubt yourself and feel inferior?'},
  {id:'s27',c:'Self-Awareness',y:1,q:'What makes you feel enough? Who makes you feel enough?'},
  {id:'p01',c:'The Past',q:'What\'s the earliest memory you have of feeling like you had to manage someone else\'s emotions to keep the peace?',x:'Take it slow.'},
  {id:'p02',c:'The Past',q:'Was there a version of you — young, or just earlier — who didn\'t make it through something okay? What would you say to them now?'},
  {id:'p03',c:'The Past',q:'What\'s one wound from your past that you\'ve intellectually understood but haven\'t fully felt yet?'},
  {id:'p04',c:'The Past',q:'Think of someone who hurt you. Where do you think their damage came from? Does understanding that change anything for you?'},
  {id:'p05',c:'The Past',q:'What patterns in your adult relationships mirror something from your childhood that you\'ve only recently started to see?'},
  {id:'p06',c:'The Past',q:'Was there a moment where something shifted in you — where you became more guarded? What happened right before that?'},
  {id:'p07',c:'The Past',y:1,q:'What did love look like in your home growing up — not what was said, but what was shown?'},
  {id:'p08',c:'The Past',q:'What\'s something you forgave someone for on the outside but are still carrying on the inside?'},
  {id:'p09',c:'The Past',q:'When did you first learn that your feelings were too much, too loud, or inconvenient for others?'},
  {id:'p10',c:'The Past',q:'What\'s a story you\'ve told yourself about who you are that was written by someone else\'s behaviour toward you?'},
  {id:'p11',c:'The Past',q:'What did you need most as a kid that you\'re still trying to get as an adult?'},
  {id:'p12',c:'The Past',q:'Is there a chapter in your past you\'ve never said out loud to anyone? What has holding it cost you?'},
  {id:'p13',c:'The Past',q:'What relationship in your past changed you the most — and how, specifically, are you different because of it?'},
  {id:'p14',c:'The Past',q:'What\'s something that happened to you that you minimized at the time but can now see was actually significant?'},
  {id:'p15',c:'The Past',y:1,q:'What childhood tradition stopped — and you wish it hadn\'t? Why did it stop, and how did that make you feel?'},
  {id:'p16',c:'The Past',y:1,q:'If you could change anything about how you grew up — what would it be?',x:'Notice whether your answer comes from pain, acceptance, or both.'},
  {id:'p17',c:'The Past',y:1,q:'Who was the first person you truly trusted — not necessarily a friend. What did they do that earned it?'},
  {id:'p18',c:'The Past',y:1,q:'Who has taught you about unconditional love? If it\'s more than one person, what did they all have in common?'},
  {id:'p19',c:'The Past',y:1,q:'What experiences have you had with disappointment? Who disappointed you? How did it change you?'},
  {id:'p20',c:'The Past',y:1,q:'What hardships have you gone through? Who helped you through them? What did you do on your own?'},
  {id:'p21',c:'The Past',y:1,q:'Can you think of a time you were taken advantage of? Who was it, and how did it affect you going forward?'},
  {id:'p22',c:'The Past',y:1,q:'What\'s better now than it was growing up? What was better growing up that\'s worse now?'},
  {id:'p23',c:'The Past',y:1,q:'Snapshot your circle then versus now — who\'s in the new photo? Who isn\'t? Who stayed? What have you gained and lost?'},
  {id:'h01',c:'Healing',q:'What does healing actually feel like when it\'s happening — not the idea of it, but in the middle of an ordinary day?'},
  {id:'h02',c:'Healing',q:'What are you most scared will come up if you go fully into this process?'},
  {id:'h03',c:'Healing',q:'What part of yourself have you been the least patient with on this journey?'},
  {id:'h04',c:'Healing',q:'What does "follow your gut" mean to you — in practice, in small decisions, day to day?',x:'This is your era. Define it in your own words.'},
  {id:'h05',c:'Healing',q:'What coping mechanism have you outgrown but still reach for sometimes?'},
  {id:'h06',c:'Healing',q:'What would you have to grieve to fully move forward?'},
  {id:'h07',c:'Healing',q:'What does it feel like when you silence your gut — in your chest, your stomach, your throat?'},
  {id:'h08',c:'Healing',q:'What does accountability without self-punishment look like for you?'},
  {id:'h09',c:'Healing',q:'What does forgiving yourself look like — not as a concept, but as something you actually do?'},
  {id:'h10',c:'Healing',q:'What are you waiting until you\'re "healed enough" to feel deserving of?'},
  {id:'h11',c:'Healing',q:'What\'s the difference between sitting with something and using it to hurt yourself?'},
  {id:'h12',c:'Healing',q:'What does rest feel like for you right now? Is it accessible, or something you still feel you have to earn?'},
  {id:'h13',c:'Healing',q:'What does it feel like when your nervous system finally feels safe — and when was the last time you had that?'},
  {id:'h14',c:'Healing',y:1,q:'What battle are you fighting right now? Or what battle have you fought recently that still echoes?'},
  {id:'h15',c:'Healing',y:1,q:'What thoughts occupy your mind most often? What weighs you down — and what brings you joy or lightness?'},
  {id:'h16',c:'Healing',y:1,q:'Have you ever considered the value each experience — even the painful ones — brings to your life?'},
  {id:'h17',c:'Healing',y:1,q:'If everyone has a shadow — a dark side beneath the surface — what does yours think, feel, or want?'},
  {id:'h18',c:'Healing',y:1,q:'What are your thoughts on "trauma flexing" — performing pain for others? Why do you think people do it? Have you ever?'},
  {id:'h19',c:'Healing',y:1,q:'Are you happy now — really? What are the things, moments, people, or gratitudes you can name?'},
  {id:'f01',c:'Future Self',q:'Describe the version of you who\'s come out the other side of this — not perfect, just free. What does their daily life look like?'},
  {id:'f02',c:'Future Self',q:'What kind of partner do you want to be — in specific, real terms, not ideals?'},
  {id:'f03',c:'Future Self',q:'What do you want people to feel after they\'ve spent time with you?'},
  {id:'f04',c:'Future Self',q:'What do you want to stop carrying into the next chapter of your life?'},
  {id:'f05',c:'Future Self',q:'What does the most honest, unguarded version of you look like — and what would it take to be her more often?'},
  {id:'f06',c:'Future Self',q:'What are you building right now that your future self will be grateful for?'},
  {id:'f07',c:'Future Self',q:'What does your gut tell you about where your life is supposed to go — when you\'re quiet enough to hear it?'},
  {id:'f08',c:'Future Self',y:1,q:'Would you marry yourself? What are your reasons for or against it?'},
  {id:'f09',c:'Future Self',y:1,q:'If money were truly no object — what would you do with your life? What service would you offer that feeds your soul?'},
  {id:'f10',c:'Future Self',y:1,q:'If you knew the exact amount of time you had left — would you want to know? Why or why not?'},
  {id:'f11',c:'Future Self',y:1,q:'What are your values — the ones you feel most passionate about when they\'re honoured or violated?',x:'Reflect on moments when you felt most alive or most wronged. The values are in there.'},
  {id:'f12',c:'Future Self',y:1,q:'Is where you are now where you want to be? Are you proud? If not — what are you doing about it?'},
  {id:'f13',c:'Future Self',y:1,q:'What things have you actively improved on? How has getting better at them changed your life?'},
  {id:'f14',c:'Future Self',y:1,q:'What things do you still seek to improve on?'},
  {id:'i01',c:'Identity',y:1,q:'If you walked around your home, what items would be yours, which would belong to someone you love, and which would be mutual? What does that tell you?',x:'This is a fun, playful one — but it reveals more than you\'d think.'},
  {id:'i02',c:'Identity',y:1,q:'When you close your eyes and think of something that makes you smile — is it a memory, a present moment, or a vision of your future?'},
  {id:'i03',c:'Identity',y:1,q:'What things do you put a lot of effort into — not because you have to, but because you genuinely care?'},
  {id:'i04',c:'Identity',y:1,q:'What sparks creativity for you? What are your creative outlets?'},
  {id:'i05',c:'Identity',y:1,q:'Do you have any habits at home that would raise eyebrows if seen by others — but in a funny way?',x:'For example: pacing and talking to yourself, sitting on the bathroom floor when you\'re angry or sad, making the bed properly before getting in. What are yours?'},
  {id:'i06',c:'Identity',y:1,q:'What places in your life make you feel happy, homey, anxious, comforted, or uneasy? Why?'},
  {id:'i07',c:'Identity',y:1,q:'Who or what influences your sense of style? How do you wish to be perceived solely based on your appearance?'},
  {id:'i08',c:'Identity',y:1,q:'In what setting do you feel most truly confident — not relaxed, but confident? What does that feeling feel like?'},
  {id:'i09',c:'Identity',y:1,q:'Who are your cheerleaders — the people who make you feel like you\'re succeeding? And who do you uplift in return?',x:'Pay attention to the order you name people in. It tells you something.'},
  {id:'i10',c:'Identity',y:1,q:'What does love mean to you — where did you first feel it, when did you first see it? How does that compare to now?'},
  {id:'i11',c:'Identity',y:1,q:'Who can you truly rely on if things take a turn for the worse? If this question sparks something negative — that\'s worth sitting with.'},
  {id:'i12',c:'Identity',y:1,q:'How would you describe a good parent? A bad parent? Listen to what you value in your own answer.'},
  {id:'i13',c:'Identity',y:1,q:'In what setting, with what person, or in what place do you feel most vulnerable?'},
  {id:'i14',c:'Identity',y:1,q:'What does depth mean to you — what does it mean to be a "deep" person?'},
  {id:'i15',c:'Identity',y:1,q:'What gets you in the zone — genuinely in flow, genuinely joyful?'},
  {id:'i16',c:'Identity',y:1,q:'What brings you peace? People, moments, situations, environments — name them.'},
  {id:'i17',c:'Identity',y:1,q:'When are you your most authentic self?'},
  {id:'i18',c:'Identity',y:1,q:'Who do you have high expectations of — and who do you have low expectations of? Why?'},
  {id:'i19',c:'Identity',y:1,q:'What are you proud of?'},
  {id:'i20',c:'Identity',y:1,q:'Does your work require high skill, high effort, or both? In what ways?'},
  {id:'i21',c:'Identity',y:1,q:'What has been a significant change in your life or thinking in the past five years?'},
  {id:'i22',c:'Identity',y:1,q:'What does friendship mean to you?'},
  {id:'i23',c:'Identity',y:1,q:'How does the perception of busyness impact the way you see others — and yourself?'},
  {id:'i24',c:'Identity',y:1,q:'"You can\'t change the people around you, but you can change the people around you." Has there been a time you chose to change your circle?'},
  {id:'i25',c:'Identity',y:1,q:'What thoughts reawaken your sense of self-worth?'},
  {id:'i26',c:'Identity',y:1,q:'What does a word like "home," "enough," "free," or "safe" actually mean to you personally?'},
];

// ══════════════════════════════════════════════════
// GROW
// ══════════════════════════════════════════════════
let curP=null,wrtMode=true;

function buildQ(){
  const aIds=new Set(PS.answered.map(a=>a.id)),naIds=new Set(PS.na.map(n=>n.id)),skIds=new Set(PS.skipped.map(s=>s.id));
  return [...P.filter(p=>!aIds.has(p.id)&&!naIds.has(p.id)&&!skIds.has(p.id)),...P.filter(p=>skIds.has(p.id)&&!aIds.has(p.id)&&!naIds.has(p.id))];
}

function renderGrow(){
  const q=buildQ(),aC=PS.answered.length,tot=P.filter(p=>!PS.na.find(n=>n.id===p.id)).length,pct=tot?Math.min(100,Math.round(aC/tot*100)):0;
  $('progFill').style.width=pct+'%';$('progLabel').textContent=`${aC} answered · ${pct}% complete`;
  const aw=$('activePrompt');
  if(!q.length){aw.innerHTML='<div class="prompt-card" style="text-align:center;padding:48px 32px"><div style="font-family:\'Playfair Display\',serif;font-style:italic;font-size:1.3rem;color:var(--cream);margin-bottom:12px">You\'ve answered everything.</div><p style="font-family:\'Lora\',serif;color:var(--ink3);font-size:14px;line-height:1.8">That\'s remarkable.</p></div>';}
  else{curP=q[0];aw.innerHTML=buildPHTML(curP);}
  $('answeredWrap').innerHTML=PS.answered.length?'<div style="font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--ink3);margin-bottom:16px;padding-bottom:10px;border-bottom:1px solid var(--border2)">Answered</div>'+PS.answered.slice().reverse().map(a=>`<div class="answered-card">${a.y?'<div class="you-badge">✦ yours</div>':''}<div class="answered-q">${a.q}</div><div class="answered-a">${a.answer}</div>${a.analysis?`<div class="analysis-block"><div class="analysis-label">Claude's Read</div><div class="analysis-text">${a.analysis}</div></div>`:''}<div class="answered-meta"><span>${a.c}</span><span>·</span><span>${new Date(a.savedAt).toLocaleDateString('en-CA',{month:'short',day:'numeric'})}</span></div></div>`).join(''):'';
  if(PS.skipped.length){$('skippedSec').style.display='block';$('skippedList').innerHTML=PS.skipped.map(s=>`<div class="skipped-item"><div class="skipped-q">${s.q}</div><div style="display:flex;gap:6px;flex-shrink:0"><button class="tiny-btn" onclick="restoreSkip('${s.id}')">answer now</button><button class="tiny-btn" style="color:var(--rust)" onclick="doNA('${s.id}')">N/A</button></div></div>`).join('');}else{$('skippedSec').style.display='none';}
  if(PS.na.length){$('naSec').style.display='block';$('naList').innerHTML=PS.na.map(n=>`<div class="skipped-item"><div class="skipped-q" style="text-decoration:line-through;opacity:0.5">${n.q}</div><button class="tiny-btn" onclick="restoreNA('${n.id}')">restore</button></div>`).join('');}else{$('naSec').style.display='none';}
}

function buildPHTML(p){
  return `<div class="prompt-card">
    <div class="prompt-cat">${p.c}</div>
    ${p.y?'<div class="you-badge">✦ written by you</div>':`<div class="cat-badge">${p.c}</div>`}
    <div class="prompt-q">${p.q}</div>
    ${p.x?`<div class="prompt-ctx">${p.x}</div>`:''}
    <div class="mode-tabs">
      <button class="mode-tab active" id="modeW" onclick="setGMode(true)">✎ Write</button>
      <button class="mode-tab" id="modeV" onclick="setGMode(false)">♪ Voice</button>
    </div>
    <div id="ansWrite"><textarea id="promptAns" rows="4" placeholder="Take your time..."></textarea></div>
    <div id="ansVoice" style="display:none">
      <div class="mode-tabs" style="margin-bottom:16px">
        <button class="mode-tab active" id="gTabRec" onclick="gSetVoiceMode('rec')">🎙 Record</button>
        <button class="mode-tab" id="gTabUp" onclick="gSetVoiceMode('up')">⬆ Upload</button>
      </div>
      <div id="gRecMode">
        <div class="recorder-wrap" style="padding-top:16px">
          <button class="record-btn" id="gRecordBtn" onclick="toggleRec('g')">
            <svg id="gMicIcon" width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M12 1a3 3 0 0 0-3 3v8a3 3 0 0 0 6 0V4a3 3 0 0 0-3-3z"/><path d="M19 10v2a7 7 0 0 1-14 0v-2"/><line x1="12" y1="19" x2="12" y2="23"/><line x1="8" y1="23" x2="16" y2="23"/></svg>
            <svg id="gStopIcon" width="24" height="24" viewBox="0 0 24 24" fill="currentColor" style="display:none"><rect x="6" y="6" width="12" height="12" rx="2"/></svg>
          </button>
          <div class="rec-status" id="gRecStatus">tap to begin</div>
          <div class="rec-timer" id="gRecTimer">00:00</div>
        </div>
        <div id="gAudioWrap" style="display:none"><audio id="gAudioEl" controls></audio></div>
        <div class="transcript-area" id="gTranscriptArea"><div style="font-size:10px;letter-spacing:1.5px;text-transform:uppercase;color:var(--ink3);margin-bottom:8px">What you said</div><div class="trans-scroll" id="gTranscriptBox"></div></div>
      </div>
      <div id="gUpMode" style="display:none">
        <div class="upload-zone" onclick="document.getElementById('gFileInput').click()" style="margin-top:8px">
          <input type="file" id="gFileInput" accept="audio/*,.m4a,.mp3,.wav,.ogg,.aac,.caf,.aiff" onchange="handleAudioUpload(event,'g')">
          <div class="upload-zone-label"><div style="font-size:20px;margin-bottom:6px">🎵</div><div><span>Tap to choose</span> a voice memo</div></div>
        </div>
        <div id="gUploadStatus" style="display:none;margin-top:10px">
          <audio id="gAudioEl2" controls style="width:100%;border-radius:8px"></audio>
          <div style="font-size:13px;color:var(--ink3);font-style:italic;margin-top:8px;font-family:'Lora',serif" id="gUploadStatusText">Transcribing...</div>
        </div>
        <div class="transcript-area" id="gUploadTranscriptArea" style="margin-top:12px"><div style="font-size:10px;letter-spacing:1.5px;text-transform:uppercase;color:var(--ink3);margin-bottom:8px">Transcript</div><div class="trans-scroll" id="gUploadTranscriptBox"></div></div>
      </div>
      <div class="btn-row">
        <button class="btn btn-sage" id="gReflectBtn" onclick="growReflect()" disabled>Ask Claude to Reflect</button>
        <button class="btn btn-ghost" id="gClearBtn" onclick="clearG()" style="display:none">Clear</button>
      </div>
      <div style="display:none;margin-top:16px;border-top:1px solid var(--border);padding-top:16px" id="gRefBlock">
        <div class="ref-label">Claude's Reflection</div><div id="gRefContent"></div>
      </div>
    </div>
    <div class="prompt-actions">
      <button class="btn btn-gold" onclick="saveAns()">Save Answer</button>
      <button class="btn btn-skip" onclick="doSkip()">Skip for now</button>
      <button class="btn btn-na" onclick="doNA(null)">Not applicable</button>
    </div>
  </div>`;
}

let gVoiceMode='rec',gUploadTx='';
function setGMode(w){wrtMode=w;$('ansWrite').style.display=w?'block':'none';$('ansVoice').style.display=w?'none':'block';$('modeW').classList.toggle('active',w);$('modeV').classList.toggle('active',!w);}
function gSetVoiceMode(m){gVoiceMode=m;$('gRecMode').style.display=m==='rec'?'block':'none';$('gUpMode').style.display=m==='up'?'block':'none';$('gTabRec').classList.toggle('active',m==='rec');$('gTabUp').classList.toggle('active',m==='up');}

// (handleAudioUpload is defined once above — shared by both journal and grow tabs)

function getGTx(){if(wrtMode)return '';if(gVoiceMode==='up')return gUploadTx;return RS.g.tx||'';}
function clearG(){RS.g.blob=null;RS.g.tx='';gUploadTx='';$('gAudioWrap').style.display='none';$('gTranscriptArea').style.display='none';$('gRefBlock').style.display='none';$('gReflectBtn').disabled=true;$('gClearBtn').style.display='none';$('gRecStatus').textContent='tap to begin';$('gRecTimer').style.display='none';}

async function growReflect(){
  const tx=getGTx();if(!tx.trim())return;
  const btn=$('gReflectBtn');btn.disabled=true;btn.innerHTML='<span class="loading"><div class="ld"></div><div class="ld"></div><div class="ld"></div></span>';
  try{
    const res=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'Content-Type':'application/json','anthropic-version':'2023-06-01','anthropic-dangerous-direct-browser-access':'true'},body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:600,messages:[{role:'user',content:`Someone on a healing journey was asked: "${curP?.q}"\nTheir spoken answer: "${tx.trim()}"\n\nRespond in two short sections:\nWHAT I HEARD\n(2-3 sentences — reflect back warmly)\nWHAT THIS REVEALS\n(1-2 sentences — a gentle insight for their memoir)`}]})});
    const data=await res.json();RS.g.ref=data.content?.find(b=>b.type==='text')?.text||'';
    $('gRefContent').innerHTML=fmtRef(RS.g.ref);$('gRefBlock').style.display='block';
  }catch{$('gRefContent').textContent='Could not reach Claude right now.';$('gRefBlock').style.display='block';}
  btn.disabled=false;btn.textContent='Ask Claude to Reflect';
}

async function saveAns(){
  if(!curP)return;
  const answer=wrtMode?($('promptAns')?.value?.trim()||''):getGTx();
  if(!answer){alert('Add an answer first.');return;}
  let analysis='';
  try{
    const res=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'Content-Type':'application/json','anthropic-version':'2023-06-01','anthropic-dangerous-direct-browser-access':'true'},body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:250,messages:[{role:'user',content:`Q: "${curP.q}"\nA: "${answer}"\nIn 1-2 sentences, what does this reveal about this person's inner world or healing journey? Be insightful and gentle.`}]})});
    const data=await res.json();analysis=data.content?.find(b=>b.type==='text')?.text||'';
  }catch{}
  PS.answered.push({id:curP.id,q:curP.q,c:curP.c,y:curP.y||0,answer,analysis,savedAt:new Date().toISOString()});
  PS.skipped=PS.skipped.filter(s=>s.id!==curP.id);
  S.set('hj4_ps',PS);
  // Auto-categorize from prompt answers too
  autoCategorize(answer,analysis,`Grow — ${curP.c}`);
  clearG();renderGrow();
}

function doSkip(){if(!curP)return;if(!PS.skipped.find(s=>s.id===curP.id))PS.skipped.push({id:curP.id,q:curP.q,c:curP.c});S.set('hj4_ps',PS);renderGrow();}
function doNA(pid){const id=pid||curP?.id;if(!id)return;const p=P.find(x=>x.id===id);if(p&&!PS.na.find(n=>n.id===id))PS.na.push({id:p.id,q:p.q});PS.skipped=PS.skipped.filter(s=>s.id!==id);S.set('hj4_ps',PS);renderGrow();}
function restoreSkip(pid){PS.skipped=PS.skipped.filter(s=>s.id!==pid);S.set('hj4_ps',PS);renderGrow();}
function restoreNA(pid){PS.na=PS.na.filter(n=>n.id!==pid);S.set('hj4_ps',PS);renderGrow();}

// ══════════════════════════════════════════════════
// BOOK
// ══════════════════════════════════════════════════
async function genBook(){
  if(!entries.length&&!PS.answered.length){$('bookContent').innerHTML='<div class="book-empty">Write your first entry or answer some Grow prompts — then come back.</div>';return;}
  const btn=$('genBtn');btn.disabled=true;btn.innerHTML='<span class="loading"><div class="ld"></div><div class="ld"></div><div class="ld"></div></span> Writing...';
  $('bookContent').innerHTML='<div style="text-align:center;padding:60px 0"><div class="loading" style="justify-content:center;gap:8px"><div class="ld"></div><div class="ld"></div><div class="ld"></div></div><p style="margin-top:16px;font-family:\'Lora\',serif;font-style:italic;color:var(--ink3);font-size:14px">Reading through everything you\'ve shared...</p></div>';

  // Build entries with timeline context — include notes/comments as timeline hints
  const eT=entries.map((e,i)=>`ENTRY — Date: ${e.date||'unknown'} | Era: ${e.era||'—'} | Saved: ${e.savedAt?.slice(0,10)||'—'}
Gratitude: ${e.gratitude||'—'} | Frustration: ${e.frustration||'—'}
Mood: ${e.mood||'—'}
Journal: ${e.transcript||'—'}
Notes/Context: ${e.notes||'—'}
Reflection received: ${e.reflection||'—'}`).join('\n---\n');

  const aT=PS.answered.map(a=>`Q: ${a.q}\nA: ${a.answer}\nInsight: ${a.analysis||'—'}`).join('\n---\n');

  try{
    const res=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'Content-Type':'application/json','anthropic-version':'2023-06-01','anthropic-dangerous-direct-browser-access':'true'},body:JSON.stringify({model:'claude-sonnet-4-20250514',max_tokens:1000,messages:[{role:'user',content:`You are a literary author helping someone write their memoir. Write entirely in FIRST PERSON ("I"). Pull directly from their words. Raw where they were raw. This should read like they sat down and wrote it — the most articulate, honest version of themselves.

AUTHOR'S NOTE: "${authorNote}"

IMPORTANT — TIMELINE INSTRUCTIONS:
Each entry has a Date, Era, and sometimes Notes/Context that tell you WHEN something happened. Some entries may describe past events — they may say "this was years ago" or "I was 19" or have a date from the past. Place events in the story according to WHEN THEY HAPPENED, not when they were entered. Use the date field, era field, notes, and any context clues in the journal text itself to reconstruct the real timeline. Past → Present → Future Self is the through-line.

JOURNAL ENTRIES (read dates and notes carefully for timeline):
${eT||'None yet'}

PROMPT ANSWERS:
${aT||'None yet'}

LESSONS: ${lessons.map(l=>l.text).join('; ')||'none'}
EMULATE: ${emulate.map(e=>e.text).join('; ')||'none'}
MANIFESTATIONS: ${manifest.map(m=>m.text).join('; ')||'none'}
WORKS IN PROGRESS: ${wip.map(w=>w.text).join('; ')||'none'}

WRITING INSTRUCTIONS:
1. Write memoir chapters based on the natural phases and themes you detect. Each chapter needs a title and first-person narrative prose. 150-350 words per chapter.
2. After ALL chapters, write a section starting with exactly "DEPTH QUESTIONS:" followed by 3-5 specific questions the story is missing that would add real depth to the character. These should be specific to what THIS person shared — gaps you noticed, moments that need more context, threads that were started but not finished. Format each on its own line starting with "- ".

End with an italicized note on how many entries and answers the book is based on.`}]})});

    const data=await res.json();
    const text=data.content?.find(b=>b.type==='text')?.text||'';

    // Split chapters from depth questions
    const dqSplit=text.split(/DEPTH QUESTIONS:/i);
    const chapterText=dqSplit[0].trim();
    const dqRaw=dqSplit[1]||'';

    // Parse depth questions and add to Grow deck
    const dqLines=dqRaw.split('\n').map(l=>l.trim()).filter(l=>l.startsWith('-')).map(l=>l.replace(/^-\s*/,'').trim()).filter(Boolean);
    const existingIds=new Set(P.map(p=>p.id));
    const newDepthQs=[];
    dqLines.forEach((q,idx)=>{
      const newId=`dq_${Date.now()}_${idx}`;
      if(!P.find(p=>p.q===q)){
        P.push({id:newId,c:'From Your Story',q,x:'This question came directly from your book — Claude noticed this thread and wants to hear more.',depth:true});
        newDepthQs.push(q);
      }
    });

    chapters.unshift({id:Date.now(),text:chapterText,depthQs:dqLines,e:entries.length,a:PS.answered.length,at:new Date().toISOString()});
    S.set('hj4_chapters',chapters);
    renderBook();
  }catch(e){
    console.error(e);
    $('bookContent').innerHTML='<div class="book-empty">Could not reach Claude. Your entries are safe — try again.</div>';
  }
  btn.disabled=false;btn.textContent='✦ Write the Next Chapter';
}

function renderBook(){
  $('bookAN').textContent=authorNote;
  $('bookCount').textContent=entries.length||PS.answered.length?`Based on ${entries.length} entr${entries.length===1?'y':'ies'} + ${PS.answered.length} prompt${PS.answered.length===1?'':'s'} answered`:'';
  if(!chapters.length){$('bookContent').innerHTML='<div class="book-empty">The book hasn\'t been written yet.<br><br>Add entries or answer Grow prompts,<br>then click <em>"Write the Next Chapter."</em></div>';$('bookRegen').style.display='none';return;}

  const ch=chapters[0];
  const text=ch.text,lines=text.split('\n');
  let html='',n=0,title='',era='',body=[];

  function flush(){
    if(!title&&!body.length)return;n++;
    html+=`<div class="chapter"><div class="ch-meta"><span class="ch-num">Chapter ${n}</span>${era?`<span class="ch-era">— ${era}</span>`:''}</div>${title?`<div class="ch-title">${title}</div>`:''}<div class="ch-body">${body.join('\n').replace(/\n{3,}/g,'\n\n')}</div></div>`;
    title='';era='';body=[];
  }

  let in_=false;
  lines.forEach(l=>{
    const t=l.trim();
    if(/^(chapter\s+\d+|#+\s)/i.test(t)||(t.length>0&&t.length<70&&/^[A-Z"']/.test(t)&&!t.includes('.')&&!t.startsWith('I ')&&!t.startsWith('In '))){if(in_)flush();in_=true;title=t.replace(/^#+\s+/,'').replace(/\*\*/g,'').replace(/^chapter\s+\d+[:\s—-]*/i,'').trim();}
    else if(/^era:/i.test(t)){era=t.replace(/^era:/i,'').trim();}
    else{if(t)body.push(t);else if(body.length&&body[body.length-1]!=='')body.push('');}
  });
  if(in_||body.length)flush();

  if(!html)html=`<div class="chapter"><div class="ch-body">${text.replace(/\n/g,'<br>')}</div></div>`;

  // Depth questions block
  const dqs=ch.depthQs||[];
  if(dqs.length){
    html+=`<div class="depth-block">
      <div class="depth-label">✦ The Book Is Asking</div>
      <p class="depth-sub">These questions came directly from your story — gaps Claude noticed that would add depth to your character. They've been added to your Grow deck.</p>
      ${dqs.map(q=>`<div class="depth-q">${q}</div>`).join('')}
    </div>`;
  }

  $('bookContent').innerHTML=html;
  $('bookRegen').style.display='block';
}

// ══════════════════════════════════════════════════
// ENTRIES
// ══════════════════════════════════════════════════
function renderEntries(){
  const el=$('entriesList');
  if(!entries.length){el.innerHTML='<div class="empty-dict">Your entries will live here.</div>';return;}
  el.innerHTML=entries.map((e,i)=>`
    <div class="entry-row">
      <div class="entry-row-hdr" onclick="toggleExp(${i})" style="cursor:pointer">
        <div>
          <div class="entry-era">${e.era||'My Era'}</div>
          <div style="font-size:14px;color:var(--ink);margin-top:3px">${e.date}</div>
        </div>
        <div style="display:flex;align-items:center;gap:8px">
          <div class="entry-date">${new Date(e.savedAt).toLocaleDateString('en-CA',{month:'short',day:'numeric'})}</div>
          <button class="tiny-btn" onclick="openEdit(event,${i})">edit</button>
          <button class="tiny-btn" onclick="delE(event,${i})" style="color:var(--rust)">remove</button>
        </div>
      </div>
      ${e.gratitude?`<div style="font-size:12px;margin-bottom:6px;color:var(--sage);cursor:pointer" onclick="toggleExp(${i})">✦ ${e.gratitude}</div>`:''}
      <div class="entry-prev" onclick="toggleExp(${i})" style="cursor:pointer">${e.transcript||e.mood||'—'}</div>

      <!-- EXPANDED VIEW -->
      <div class="entry-exp" id="exp${i}">
        ${e.mood?`<div style="margin-top:12px"><div style="font-size:10px;letter-spacing:1.5px;text-transform:uppercase;color:var(--ink3);margin-bottom:6px">Mood</div><div class="trans-scroll">${e.mood}</div></div>`:''}
        ${e.transcript?`<div style="margin-top:12px"><div style="font-size:10px;letter-spacing:1.5px;text-transform:uppercase;color:var(--ink3);margin-bottom:6px">What you said</div><div class="trans-scroll">${e.transcript}</div></div>`:''}
        ${e.reflection?`<div style="margin-top:12px"><div style="font-size:10px;letter-spacing:1.5px;text-transform:uppercase;color:var(--sage);margin-bottom:6px">Reflection</div><div class="trans-scroll" style="border-left:2px solid var(--sage)">${e.reflection}</div></div>`:''}
      </div>

      <!-- EDIT FORM (hidden by default) -->
      <div class="entry-exp" id="edit${i}">
        <div style="margin-top:16px;padding:20px;background:var(--surface2);border-radius:12px;border:1px solid var(--border)">
          <div style="font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--gold);margin-bottom:16px;opacity:0.8">Edit Entry</div>
          <div class="grid2">
            <div class="field"><label>Date</label><input type="text" id="eDate${i}" value="${e.date||''}" placeholder="e.g. May 16, 2026"></div>
            <div class="field"><label>Era</label><input type="text" id="eEra${i}" value="${e.era||''}" placeholder="e.g. Follow Your Gut Era"></div>
          </div>
          <div class="grid2">
            <div class="field"><label>Gratitude</label><input type="text" id="eGrat${i}" value="${(e.gratitude||'').replace(/"/g,'&quot;')}" placeholder="Something I'm thankful for..."></div>
            <div class="field"><label>Frustration</label><input type="text" id="eFrust${i}" value="${(e.frustration||'').replace(/"/g,'&quot;')}" placeholder="What's been heavy..."></div>
          </div>
          <div class="field"><label>Notes / Comments</label><textarea id="eNotes${i}" rows="3" placeholder="Add a note, reflection, or update to this entry...">${e.notes||''}</textarea></div>
          <div class="field"><label>Journal Entry</label><textarea id="eTx${i}" rows="5">${e.transcript||''}</textarea></div>
          <div class="btn-row">
            <button class="btn btn-gold" onclick="saveEdit(event,${i})">Save Changes</button>
            <button class="btn btn-ghost" onclick="closeEdit(event,${i})">Cancel</button>
          </div>
        </div>
      </div>
    </div>`).join('');
}

function toggleExp(i){
  $(`exp${i}`).classList.toggle('open');
  // close edit if open
  const ed=$(`edit${i}`);if(ed.classList.contains('open'))ed.classList.remove('open');
}
function openEdit(ev,i){
  ev.stopPropagation();
  // close expanded view
  $(`exp${i}`).classList.remove('open');
  $(`edit${i}`).classList.toggle('open');
}
function closeEdit(ev,i){ev.stopPropagation();$(`edit${i}`).classList.remove('open');}
function saveEdit(ev,i){
  ev.stopPropagation();
  entries[i].date=$(`eDate${i}`).value.trim()||entries[i].date;
  entries[i].era=$(`eEra${i}`).value.trim()||entries[i].era;
  entries[i].gratitude=$(`eGrat${i}`).value.trim();
  entries[i].frustration=$(`eFrust${i}`).value.trim();
  entries[i].notes=$(`eNotes${i}`).value.trim();
  entries[i].transcript=$(`eTx${i}`).value.trim();
  entries[i].editedAt=new Date().toISOString();
  S.set('hj4_entries',entries);
  $(`edit${i}`).classList.remove('open');
  renderEntries();
}
function delE(ev,i){ev.stopPropagation();if(!confirm('Remove this entry?'))return;entries.splice(i,1);S.set('hj4_entries',entries);renderEntries();}

// ══════════════════════════════════════════════════
// DICT
// ══════════════════════════════════════════════════
const DC={lessons:{a:()=>lessons,k:'hj4_lessons',l:'lessonsList'},emulate:{a:()=>emulate,k:'hj4_emulate',l:'emulateList'},manifest:{a:()=>manifest,k:'hj4_manifest',l:'manifestList'},wip:{a:()=>wip,k:'hj4_wip',l:'wipList'}};
function addDict(type,tid,sid){const t=$(tid).value.trim();if(!t)return;const src=sid?$(sid).value.trim():'';DC[type].a().push({id:Date.now(),text:t,source:src,addedAt:new Date().toISOString(),resolved:false});S.set(DC[type].k,DC[type].a());$(tid).value='';if(sid)$(sid).value='';renderDict(type);}
function removeDict(type,did){const cfg=DC[type],arr=cfg.a().filter(i=>i.id!==did);cfg.a().length=0;arr.forEach(i=>cfg.a().push(i));S.set(cfg.k,cfg.a());renderDict(type);}
function toggleWip(did){const item=wip.find(w=>w.id===did);if(item){item.resolved=!item.resolved;S.set('hj4_wip',wip);renderDict('wip');}}
function renderDict(type){const cfg=DC[type],arr=cfg.a(),el=$(cfg.l);if(!arr.length){el.innerHTML='<div class="empty-dict">Nothing here yet — it grows with you.</div>';return;}el.innerHTML=arr.map(item=>`<div class="dict-entry"><div class="dict-text" style="${type==='wip'&&item.resolved?'opacity:0.45;text-decoration:line-through':''}">${item.text}${item.auto?' <span style="font-size:10px;color:var(--ink3);font-style:italic">(auto)</span>':''}</div>${item.source?`<div class="dict-src">— ${item.source}</div>`:''}<div class="dict-actions">${type==='wip'?`<button class="tiny-btn" onclick="toggleWip(${item.id})">${item.resolved?'reopen':'moved through'}</button>`:''}<button class="tiny-btn" onclick="removeDict('${type}',${item.id})" style="color:var(--rust)">remove</button></div></div>`).join('');}

// ══════════════════════════════════════════════════
// NAV
// ══════════════════════════════════════════════════
function go(name,btn){
  document.querySelectorAll('.panel').forEach(p=>{p.style.display='none';p.classList.remove('active');});
  document.querySelectorAll('.nav-btn').forEach(b=>b.classList.remove('active'));
  const panel=$(`tab-${name}`);panel.style.display='block';panel.classList.add('active');if(btn)btn.classList.add('active');
  if(name==='entries')renderEntries();else if(name==='lessons')renderDict('lessons');else if(name==='emulate')renderDict('emulate');else if(name==='manifest')renderDict('manifest');else if(name==='wip')renderDict('wip');else if(name==='book')renderBook();else if(name==='grow')renderGrow();
}

// ══════════════════════════════════════════════════
// INIT
// ══════════════════════════════════════════════════
function saveAN(){const v=$('anInput').value.trim();if(!v)return;authorNote=v;S.set('hj4_an',authorNote);showApp();}
function showApp(){
  $('splash').style.display='none';$('backupBar').style.display='flex';$('mainNav').style.display='flex';
  document.querySelectorAll('.panel').forEach(p=>p.style.display='none');
  $('tab-journal').style.display='block';$('tab-journal').classList.add('active');
  const le=entries[0];if(le?.era){$('eraHeading').textContent=le.era;$('entryEra').placeholder=le.era;}
  if($('bookAN'))$('bookAN').textContent=authorNote;
}
(()=>{if(!authorNote)$('splash').style.display='flex';else showApp();})();
</script>
</body>
</html>
