import { useState, useEffect, useRef } from "react";

const LOGO_SRC = "data:image/jpeg;base64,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CAoAIAACgAAgAAKAACAAoAAIAACggAAAAKACAoICgAgAKCAoAAAAAAAIAACggKCAoIACgAAAgAAAKACAoAIAAAACgAgAAAKAACAoAIACgAAgAAAAKCAAoAIAACggAAAKAACAAoAAIACgAAAgAAAAAAAAAAAAKCAAAAoAAICgAAgAKCAoIAACgAAgKCAAoAAAIAAAAAAAAAAAAAAAAACgAgKACAoICgAgAAKAAACAAoAAIAACggAAYGcZAAAoBjKAAAAAAAAAAAAoIACgAAAAAAAgAKACAAoIACggAKA//9oADAMBAAIAAwAAACEAAIIAAIIIIIAIIIIIAAAAIIIAAIAAIIAAAAIIIIIIIIIIIIAAAAIIIIIAIAAAIAAAAAIIIIAIAAIIAAAAAAIIIIIIIIIIAIIIIIAIIIIAAAIAAAAAIIIIIIIAIIAAIIAIIAAIIICoIIIIIIIIIAAAIIAIKIIAAAAIIIIIIIIIIAAIIAIIAAIIIIIAAIIAIIIAAAIIIIIIIIAAIAAIIIIAIIIAAAIIAIIAIAAIIIAAAIAIIAAAIIIIIIIIIAAIAAAIIAAAAIAIAAIIIIAIAAIIAIIIIIIIAIAAIIIIIAIIAAIIAAIIAAAIIAAAAIAIIAAAIIAAAIIIIAAIIAAIIIIAIIIIAAAAIIIAAAIIAIAAAAIIIAAIAAAAIIIAAIIIAAIIAAAIIIIIAIAIAAAAAIIAIAAAAAAAIIIAAAIIIAAAIIAAAIIIAAAIIIIAIIAIAAAAAIAIAIIIAAAAAAAAIIAIAAAAAAAAIIIAAAAIIIAIAIIIAAAAAAAAIIIAAAAAAAAIIAAIAAAAAIIIIAAAAAIIIIAAAIIAAAAAAAAAAAAAAAAAIAAIIAIIIIAAAIAAAIIIAAAAIAAAAAAAAAAAAAAAAAAAAAAAAIIAAIIIIAAAIAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAIIAIAAAIAAAAIAAAAAAAAAAAAIIAAAAAAAAAAAIAAIIYAIAIAIJRhBCBCDDABgzAADCCAQQAAACDDDBDAATBDCDBCBACAAAAIQwwgAAAAQhDDQwwwAgwxwgwwAQwAAQxhQwwQQQwgQSAAAABByiBBDABABBAyDCAADADBTzgiCBCDgwATDQQ45iw5AAAAABA0WgAAAAABAE0AAAAAAmWzG2gQQwggWUR31WU032kAAAAABE6uAAAAAAAFvsAAAABQ9+C9txQFfdM3gCt/wBJxxhxAAAAAARqelFFNJBNVy6lNFBBLKeE+KgQRy+7QAUuyFNJBBFJKAAAAA+a++iGCqXUquCymK+2SfR8opAAlaAWEAa2uOOOOOmIAAAAAAgBxBxBxBAARRhhRRBBAARhACAChVxxChhRxhRBhRgACAAAAAAACbBoEHPJGCJKBsAIACKCBUCNGEJKFOFAAAAAAAAAACFHKHODK9biWJ6XGnSHdOzHTPR1zDNWprJ4itAPDsERLAACCAAQDxBLrZ+N4WdXyO5Acq8rErJCg9v5/l+qYAIDyAAAAACACCAAAAAAAAAACAAAACCAAAAAAAAAAAAAAAAAAAAAACAACCACCCCCAAAAAAACCCCACCAACAAAAAAAAACAAACAAACCAAACAACCCCCCCCACAAyCCCACCAACCAAAACAACCCAAAAACCCAAAAAAACCAAAACACACCAAAACCCCCCCAAACCACCCCCAAACCAAACCAAACCAAAACAAACAAAAAyCCCCCCACAAAACCCCCCAACCAACCCAAACCACCACAACAAACCiCCACCCAAACCAACCACCCAAACCACCCCAACCCCCAACAAAACCCCCCACACCACCCCACCACAAAAAAAAACCAACCCCCCAACAAAAAAAAACCCAACCCCSCAAAAACAACCCCCCCCCCCCCCCCACCACCAAAACACACCAACCCAAAAACCCACCCACCCCCCCCCCAACCCCACCAAAAAAAAACAACCCAAACCCAAACCAAACCCACCCCCAACACAACCACAAAAAAAACCCACACACCAAAACCCCAACAACCCCCAACCCCAAACAACCAAACCCCCACCAACCCACCCCAAACCAAACCAAAACCCCCCCCCCCCCACCCCAAACAAACCACACCCAAACACCAAAACCCCCCCCCCCCCCCCCCAACAACACAACCCAAAACCAAACCCACCCGqCCAASCCCCCCCCCCCACCAAAAAAAACCAACCACCACCAA//9oADAMBAAIAAwAAABAAAIIAAIIIIIAIIIIIAAAAIIIAAIAAIIAAAAIIIIIIIIIIIIAAAAIIIIIAIAAAIAAAAAIIIIAIAAIIAAAAAAIIIIIIIIIIAIIIIIAIIIIAAAIAAAAAIIIIIIIAIIAAIIAIIAAIIICoIIIIIIIIIAAAIIAIKIIAAAAIIIIIIIIIIAAIIAIIAAIIIIIAAIIAIIIAAAIIIIIIIIAAIAAIIIIAIIIAAAIIAIIAIAAIIIAAAIAIIAAAIIIIIIIIIAAIAAAIIAAAAIAIAAIIIIAIAAIIAIIIIIIIAIAAIIIIIAIIAAIIAAIIAAAIIAAAAIAIIAAAIIAAAIIIIAAIIAAIIIIAIIIIAAAAIIIAAAIIAIAAAAIIIAAIAAAAIIIAAIIIAAIIAAAIIIIIAIAIAAAAAIIAIAAAAAAAIIIAAAIIIAAAIIAAAIIIAAAIIIIAIIAIAAAAAIAIAIIIAAAAAAAAIIAIAAAAAAAAIIIAAAAIIIAIAIIIAAAAAAAAIIIAAAAAAAAIIAAIAAAAAIIIIAAAAAIIIIAAAIIAAAAAAAAAAAAAAAAAIAAIIAIIIIAAAIAAAIIIAAAAIAAAAAAAAAAAAAAAAAAAAAAAAIIAAIIIIAAAIAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAIIAIAAAIAAAAIAAAAAAAAAAAAIIAAAAAAAAAAAIAAIIYAIAIAIJyhBCBBDCABjwDDCBDBQQTBABAACCCAgBBCACDDDAAAAAAISAQwwwwwhRRTgQwwAgwBBAwwAQwAAQxxAwwQQwwgASAAAAACxChBDAAAByCzhDAACRADTiDhywzhTzQTCQw45Sw5AAAAAAD8cAAAAAADj/MAAAABAONjt/TTTCzjsNBMe+n233kAAAAABH3gAAAAAACWRAAAAABBgjzzjzC8RwBcBQDRdtOF3kAAAAABWk1cEEk0EEXklukEE+yvNQ98ABPd+yAAC288cckEUkoAAAAC/dct8uutxANO+uNsMcfSGLgkAANO6cQA9N9L+8/v6AAAAAABCPONMOFEDCGGEFFOOGBAKIAIAKGaJMLFHEPMNPOMAAIAAAAAAAJH9wiJ7/MLZnNkjQAQMzi1uoMz0r4/wDAAAAAAAAAACGODKbaPrpVJVG/Qz751H1bGIjTY8P89phsKhA5KRHliAACCAAgzyBQVOGYQh5CXfHQsCJVPGZCOlhM6x2s/AGcmAAAAACACCAAAAAAAAAACAAAACCAAAAAAAAAAAAAAAAAAAAAACAACCACCCCCAAAAAAACCCCACCAACAAAAAAAAACAAACAAACCAAACAACCCCCCCCACAAyCCCACCAACCAAAACAACCCAAAAACCCAAAAAAACCAAAACACACCAAAACCCCCCCAAACCACCCCCAAACCAAACCAAACCAAAACAAACAAAAAyCCCCCCACAAAACCCCCCAACCAACCCAAACCACCACAACAAACCiCCACCCAAACCAACCACCCAAACCACCCCAACCCCCAACAAAACCCCCCACACCACCCCACCACAAAAAAAAACCAACCCCCCAACAAAAAAAAACCCAACCCCSCAAAAACAACCCCCCCCCCCCCCCCACCACCAAAACACACCAACCCAAAAACCCACCCACCCCCCCCCCAACCCCACCAAAAAAAAACAACCCAAACCCAAACCAAACCCACCCCCAACACAACCACAAAAAAAACCCACACACCAAAACCCCAACAACCCCCAACCCCAAACAACCAAACCCCCACCAACCCACCCCAAACCAAACCAAAACCCCCCCCCCCCCACCCCAAACAAACCACACCCAAACACCAAAACCCCCCCCCCCCCCCCCCAACAACACAACCCAAAACCAAACCCACCCGqCCAASCCCCCCCCCCCACCAAAAAAAACCAACCACCACCAA//8QANBEAAQQABAQEAwYHAAAAAAAAAQACAxEEEBIxEyFBUQUgMDIUQGEjUoGQscEiM3BxgJHh/9oACAECAQE/APyO6/wVHzVfKjI+gMj5h6FeYZ3nfojOlSoqlSpUhnSpUqVIDMZnIHMjMZ0qVKlSpV579AoK/RJQypHfMGs6tEUh8jatWVasq1avO1a1FWrVlWVZz1Fayib8gNLUVqK1HK1ZVqyrVq1as+oxjn+0WiCDRQheRqA5ICzQT43M9wpMjc/2i0Wlporhu06q5ZCGQiw1cCT7qIINFNie4W0ZNie8W0ZEgb5OcG7riM7oSNJoHJr2u9py4rO6ErO+Re1vInLW3Vpvn6gaTsuE/sm4aV2wQwMp6IeHzHsnsLHFp6Lw9pJdX0U38x391C7RAHnb/qmw2h7ZGbEheIinNXhrS7VX0/dSwDFM4ke4RaRhrPb91GLeAsZK+Gg3qocVK94aeqx7SHi+ywcpa7R3U+Hc2QAdViPsIxGOqJAFlNt9lRPvknsD91KxrHABNhY02E/2lYUg3SnNRlRQMe3UVNCxjbCi9gU/N4CZKYnaHoEcbJ87WGivio18VF3QxEZ2K4jT1QN+fmhI4bFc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";

/* ─── STORAGE KEYS ── */
const SK_REQUESTS = "ci_quote_requests";
const SK_PORTFOLIO = "ci_portfolio_items";

function loadKey(k, fallback = []) {
  try { const v = localStorage.getItem(k); return v ? JSON.parse(v) : fallback; } catch { return fallback; }
}
function saveKey(k, v) { try { localStorage.setItem(k, JSON.stringify(v)); } catch {} }

/* ─── SEED PORTFOLIO (first load only) ── */
const SEED_PORTFOLIO = [
  { id:1001, org:"County Sheriff's Office", title:"2022 Dodge Charger Pursuit",    type:"New Program",  lights:"Whelen Liberty II, 4-corner hideaways",    sirens:1, emoji:"🚔", media:[], notes:"" },
  { id:1002, org:"State Police Troop G",    title:"2024 Chevy Tahoe PPV",           type:"Reprogram",    lights:"Whelen Dominator, inner/outer edges",       sirens:2, emoji:"🚓", media:[], notes:"" },
  { id:1003, org:"City Fire Dept",          title:"2023 Pierce Enforcer Engine",    type:"Siren Config", lights:"18-zone scene + warning array",             sirens:3, emoji:"🚒", media:[], notes:"" },
  { id:1004, org:"Highway Patrol",          title:"2024 Ford Mustang Mach-E",       type:"New Program",  lights:"Whelen Justice lightbar, inner edge",        sirens:1, emoji:"🚓", media:[], notes:"" },
  { id:1005, org:"Metro Fire Department",   title:"2023 Ford F-550 Rescue Unit",    type:"New Program",  lights:"16-zone Whelen Edge Ultra",                  sirens:2, emoji:"🚒", media:[], notes:"" },
  { id:1006, org:"Rural EMS Agency",        title:"2021 Ford Transit Ambulance",    type:"Reprogram",    lights:"Whelen Justice lightbar, full perimeter",    sirens:2, emoji:"🚑", media:[], notes:"" },
];

function getPortfolio() {
  const stored = loadKey(SK_PORTFOLIO, null);
  if (stored === null) { saveKey(SK_PORTFOLIO, SEED_PORTFOLIO); return SEED_PORTFOLIO; }
  return stored;
}

/* ─── GLOBAL CSS ── */
const G = `
@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=Syne:wght@700;800&family=JetBrains+Mono:wght@400;500&display=swap');
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:#080b12;color:#c8cedd;font-family:'Space Grotesk',sans-serif;min-height:100vh;overflow-x:hidden}
:root{
  --red:#ff1f35;--red2:#c8001a;--red-glow:rgba(255,31,53,0.22);--red-dim:rgba(255,31,53,0.08);
  --bg0:#080b12;--bg1:#0d1120;--bg2:#111827;--bg3:#161e30;--bg4:#1c2640;--bg5:#222e4a;
  --border:rgba(255,255,255,0.07);--border2:rgba(255,255,255,0.12);--red-border:rgba(255,31,53,0.3);
  --text:#eef1fb;--muted:#7a84a3;--muted2:#9aa3bf;
  --syne:'Syne',sans-serif;--mono:'JetBrains Mono',monospace;
}
::-webkit-scrollbar{width:5px}
::-webkit-scrollbar-track{background:var(--bg1)}
::-webkit-scrollbar-thumb{background:var(--bg5);border-radius:4px}

/* NAV */
.nav{position:fixed;top:0;left:0;right:0;z-index:200;height:64px;display:flex;align-items:center;justify-content:space-between;padding:0 2rem;background:rgba(8,11,18,0.9);backdrop-filter:blur(20px) saturate(180%);border-bottom:1px solid var(--border)}
.nav::after{content:'';position:absolute;bottom:0;left:0;right:0;height:1px;background:linear-gradient(90deg,transparent,var(--red-border),transparent)}
.nav-logo{cursor:pointer;display:flex;align-items:center}
.nav-logo img{height:40px;width:auto;mix-blend-mode:screen;filter:brightness(1.3) contrast(1.1) saturate(1.1);transition:filter .3s}
.nav-logo img:hover{filter:brightness(1.5) contrast(1.1) saturate(1.2) drop-shadow(0 0 12px rgba(255,31,53,0.5))}
.nav-links{display:flex;gap:4px;align-items:center}
.nl{font-size:12px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;padding:7px 14px;border-radius:6px;cursor:pointer;border:none;background:transparent;color:var(--muted);transition:all .2s;font-family:'Space Grotesk',sans-serif}
.nl:hover{color:var(--text);background:rgba(255,255,255,0.05)}
.nl.active{color:var(--red)}
.nav-btn{font-size:12px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;padding:8px 20px;border-radius:6px;cursor:pointer;background:var(--red);color:#fff;border:none;font-family:'Space Grotesk',sans-serif;box-shadow:0 0 20px var(--red-glow);transition:all .2s}
.nav-btn:hover{background:var(--red2);box-shadow:0 0 30px rgba(255,31,53,.4)}
.page{padding-top:64px;min-height:100vh}

/* HERO */
.hero{position:relative;overflow:hidden;padding:90px 2rem 80px;background:var(--bg0);display:flex;flex-direction:column;align-items:center;text-align:center}
.hero-noise{position:absolute;inset:0;opacity:.03;background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E")}
.hero-glow{position:absolute;top:-120px;left:50%;transform:translateX(-50%);width:900px;height:500px;background:radial-gradient(ellipse at center,rgba(255,31,53,.1) 0%,transparent 65%);pointer-events:none}
.hero-grid{position:absolute;inset:0;opacity:.04;background-image:linear-gradient(rgba(255,255,255,.6) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.6) 1px,transparent 1px);background-size:60px 60px;mask-image:radial-gradient(ellipse at center,black 30%,transparent 80%)}
.hero-logo{position:relative;z-index:1;margin-bottom:32px;animation:fadeUp .8s ease both}
.hero-logo img{width:min(380px,76vw);height:auto;mix-blend-mode:screen;filter:brightness(1.35) contrast(1.05) drop-shadow(0 0 48px rgba(255,31,53,.25))}
.hero-pill{position:relative;z-index:1;font-family:var(--mono);font-size:11px;font-weight:500;letter-spacing:.15em;text-transform:uppercase;color:var(--red);background:var(--red-dim);border:1px solid var(--red-border);padding:5px 14px;border-radius:99px;margin-bottom:20px;animation:fadeUp .8s .1s ease both}
.hero-title{position:relative;z-index:1;font-family:var(--syne);font-size:clamp(16px,2.8vw,24px);font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:var(--muted2);margin-bottom:18px;animation:fadeUp .8s .2s ease both}
.hero-desc{position:relative;z-index:1;font-size:16px;line-height:1.75;color:var(--muted);max-width:500px;margin-bottom:36px;animation:fadeUp .8s .3s ease both}
.hero-btns{position:relative;z-index:1;display:flex;gap:12px;flex-wrap:wrap;justify-content:center;animation:fadeUp .8s .4s ease both}
.btn-p{font-size:13px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;padding:13px 28px;border-radius:8px;border:none;cursor:pointer;background:var(--red);color:#fff;box-shadow:0 0 24px var(--red-glow);transition:all .2s;font-family:'Space Grotesk',sans-serif}
.btn-p:hover{background:var(--red2);transform:translateY(-2px);box-shadow:0 4px 32px rgba(255,31,53,.45)}
.btn-s{font-size:13px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;padding:13px 28px;border-radius:8px;cursor:pointer;background:rgba(255,255,255,.05);color:var(--text);border:1px solid var(--border2);transition:all .2s;font-family:'Space Grotesk',sans-serif}
.btn-s:hover{background:rgba(255,255,255,.09);border-color:rgba(255,255,255,.22);transform:translateY(-2px)}
.hero-stats{position:relative;z-index:1;display:flex;margin-top:64px;background:rgba(13,17,32,.8);border:1px solid var(--border2);border-radius:12px;overflow:hidden;backdrop-filter:blur(12px);animation:fadeUp .8s .5s ease both}
.stat{padding:24px 44px;text-align:center;border-right:1px solid var(--border)}
.stat:last-child{border-right:none}
.stat-n{font-family:var(--syne);font-size:34px;font-weight:800;color:var(--red);line-height:1;text-shadow:0 0 20px var(--red-glow)}
.stat-l{font-size:11px;font-weight:600;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);margin-top:6px}

/* SECTIONS */
.sec{padding:80px 2rem;max-width:1100px;margin:0 auto}
.sec-tag{font-family:var(--mono);font-size:11px;font-weight:500;letter-spacing:.18em;text-transform:uppercase;color:var(--red);margin-bottom:12px;display:block}
.sec-h{font-family:var(--syne);font-size:clamp(28px,4vw,46px);font-weight:800;color:var(--text);margin-bottom:10px;line-height:1.05}
.sec-h span{color:var(--red)}
.sec-d{font-size:15px;line-height:1.75;color:var(--muted);max-width:560px;margin-bottom:44px}
.svc-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:1px;background:var(--border);border:1px solid var(--border);border-radius:12px;overflow:hidden}
.svc-card{background:var(--bg2);padding:32px 28px;transition:background .2s;position:relative;overflow:hidden}
.svc-card::before{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(90deg,transparent,var(--red-border),transparent);opacity:0;transition:opacity .3s}
.svc-card:hover{background:var(--bg3)}
.svc-card:hover::before{opacity:1}
.svc-ic{font-size:26px;margin-bottom:16px}
.svc-n{font-family:var(--syne);font-size:17px;font-weight:700;color:var(--text);margin-bottom:10px}
.svc-d{font-size:14px;line-height:1.65;color:var(--muted)}
.why-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
.why-card{background:var(--bg2);border:1px solid var(--border);border-radius:12px;padding:28px 22px;position:relative;overflow:hidden;transition:all .2s}
.why-card::after{content:'';position:absolute;top:0;left:0;width:100%;height:2px;background:linear-gradient(90deg,var(--red),transparent)}
.why-card:hover{border-color:var(--red-border);transform:translateY(-3px);background:var(--bg3)}
.why-ic{font-size:22px;margin-bottom:14px}
.why-t{font-family:var(--syne);font-size:16px;font-weight:700;color:var(--text);margin-bottom:8px}
.why-d{font-size:14px;line-height:1.65;color:var(--muted)}

/* PORTFOLIO */
.pf-filter{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:28px}
.pf-btn{font-family:var(--mono);font-size:11px;font-weight:500;letter-spacing:.1em;text-transform:uppercase;padding:7px 16px;border-radius:6px;cursor:pointer;border:1px solid var(--border);background:transparent;color:var(--muted);transition:all .2s}
.pf-btn:hover,.pf-btn.on{background:var(--red);color:#fff;border-color:var(--red);box-shadow:0 0 16px var(--red-glow)}
.pf-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:16px}
.pf-card{background:var(--bg2);border:1px solid var(--border);border-radius:12px;overflow:hidden;transition:all .25s;cursor:pointer}
.pf-card:hover{border-color:var(--red-border);transform:translateY(-4px);box-shadow:0 8px 32px rgba(255,31,53,.12)}
.pf-thumb{height:200px;background:var(--bg3);display:flex;align-items:center;justify-content:center;font-size:52px;position:relative;overflow:hidden}
.pf-thumb img,.pf-thumb video{width:100%;height:100%;object-fit:cover;position:absolute;inset:0}
.pf-thumb::after{content:'';position:absolute;inset:0;background:linear-gradient(to bottom,transparent 40%,var(--bg2))}
.pf-badge{position:absolute;top:12px;right:12px;z-index:2;font-family:var(--mono);font-size:10px;font-weight:500;letter-spacing:.1em;text-transform:uppercase;padding:4px 10px;border-radius:4px;background:var(--red);color:#fff}
.pf-body{padding:18px 20px}
.pf-org{font-family:var(--mono);font-size:10px;letter-spacing:.14em;text-transform:uppercase;color:var(--red);margin-bottom:5px}
.pf-t{font-family:var(--syne);font-size:18px;font-weight:700;color:var(--text);margin-bottom:8px}
.pf-meta{display:flex;gap:14px;flex-wrap:wrap}
.pf-tag{font-size:12px;color:var(--muted)}

/* LIGHTBOX */
.lightbox{position:fixed;inset:0;z-index:500;background:rgba(0,0,0,.92);display:flex;align-items:center;justify-content:center;padding:20px}
.lb-inner{max-width:900px;width:100%;max-height:90vh;display:flex;flex-direction:column;gap:12px}
.lb-media{width:100%;max-height:70vh;object-fit:contain;border-radius:8px}
.lb-close{position:fixed;top:20px;right:20px;font-size:28px;cursor:pointer;color:var(--text);background:rgba(255,255,255,.1);border:none;border-radius:50%;width:44px;height:44px;display:flex;align-items:center;justify-content:center;z-index:501}
.lb-nav{display:flex;gap:10px;justify-content:center}
.lb-nav-btn{background:rgba(255,255,255,.08);border:1px solid var(--border2);color:var(--text);padding:8px 20px;border-radius:6px;cursor:pointer;font-size:20px;transition:all .2s}
.lb-nav-btn:hover{background:rgba(255,255,255,.15)}

/* FORM */
.fp{max-width:800px;margin:0 auto;padding:56px 2rem}
.fst{font-family:var(--syne);font-size:16px;font-weight:700;letter-spacing:.04em;color:var(--red);margin-bottom:18px;padding-bottom:10px;border-bottom:1px solid var(--red-border);display:flex;align-items:center;gap:10px}
.fst::before{content:'';display:block;width:3px;height:18px;background:var(--red);border-radius:2px;box-shadow:0 0 8px var(--red-glow)}
.fg{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.fg3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:14px}
.ff{display:flex;flex-direction:column;gap:5px;margin-bottom:2px}
.ff label{font-family:var(--mono);font-size:10px;font-weight:500;letter-spacing:.14em;text-transform:uppercase;color:var(--muted)}
.ff label .r{color:var(--red);margin-left:2px}
.ff input,.ff select,.ff textarea{background:var(--bg3);border:1px solid var(--border2);border-radius:8px;padding:11px 14px;font-family:'Space Grotesk',sans-serif;font-size:14px;color:var(--text);transition:all .2s;outline:none;width:100%}
.ff input:focus,.ff select:focus,.ff textarea:focus{border-color:var(--red);background:var(--bg4);box-shadow:0 0 0 3px rgba(255,31,53,.1)}
.ff select option{background:var(--bg3)}
.ff textarea{resize:vertical;min-height:100px;line-height:1.6}
.fblock{background:var(--bg2);border:1px solid var(--border);border-radius:12px;padding:26px;margin-bottom:16px}
.svc-sel{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.svc-opt{border:1px solid var(--border);border-radius:8px;padding:14px 16px;cursor:pointer;transition:all .2s;display:flex;align-items:flex-start;gap:10px;background:var(--bg3)}
.svc-opt:hover{border-color:var(--red-border);background:var(--bg4)}
.svc-opt.on{border-color:var(--red);background:rgba(255,31,53,.08);box-shadow:0 0 0 1px var(--red)}
.svc-opt-ic{font-size:20px;flex-shrink:0;margin-top:1px}
.svc-opt-n{font-size:14px;font-weight:600;color:var(--text);margin-bottom:3px}
.svc-opt-d{font-size:12px;color:var(--muted);line-height:1.4}
.tslots{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.tslot{border:1px solid var(--border);border-radius:8px;padding:10px;text-align:center;cursor:pointer;transition:all .2s;font-family:var(--mono);font-size:12px;color:var(--muted);background:var(--bg3)}
.tslot:hover{border-color:var(--red-border);color:var(--text)}
.tslot.on{border-color:var(--red);background:rgba(255,31,53,.1);color:var(--red);box-shadow:0 0 0 1px var(--red)}
.sub-zone{background:var(--bg2);border:1px solid var(--border);border-radius:12px;padding:26px;margin-top:20px}
.qt{display:flex;align-items:center;gap:12px;cursor:pointer;margin-bottom:20px;user-select:none}
.qt input{width:18px;height:18px;accent-color:var(--red);cursor:pointer;flex-shrink:0}
.qt-t{font-size:14px;font-weight:600;color:var(--text)}
.qt-s{font-size:13px;color:var(--muted);margin-top:2px}
.cbx{display:flex;align-items:center;gap:10px;cursor:pointer;user-select:none}
.cbx input[type=checkbox]{width:18px;height:18px;accent-color:var(--red);cursor:pointer;flex-shrink:0}
.cbx span{font-size:14px;color:var(--text)}
.sub-btn{width:100%;font-family:var(--syne);font-size:16px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;padding:17px;border-radius:8px;border:none;cursor:pointer;background:var(--red);color:#fff;transition:all .2s;box-shadow:0 0 24px var(--red-glow)}
.sub-btn:hover{background:var(--red2);transform:translateY(-1px);box-shadow:0 4px 32px rgba(255,31,53,.4)}
.ok-box{background:rgba(20,180,80,.08);border:1px solid rgba(20,180,80,.25);border-radius:12px;padding:40px;text-align:center}
.ok-ic{font-size:48px;margin-bottom:16px}
.ok-t{font-family:var(--syne);font-size:26px;font-weight:800;color:#4de88a;margin-bottom:10px}
.ok-d{font-size:15px;color:var(--muted);line-height:1.7}

/* CONTACT */
.ct-grid{display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:start}
.ct-item{display:flex;gap:16px;align-items:flex-start;margin-bottom:26px}
.ct-ic{width:44px;height:44px;background:var(--bg3);border:1px solid var(--red-border);border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:20px;flex-shrink:0}
.ct-lbl{font-family:var(--mono);font-size:10px;letter-spacing:.14em;text-transform:uppercase;color:var(--red);margin-bottom:4px}
.ct-val{font-size:16px;color:var(--text);font-weight:500}
.ct-sub{font-size:13px;color:var(--muted);margin-top:2px}

/* FOOTER */
.footer{background:var(--bg0);border-top:1px solid var(--border);padding:44px 2rem;text-align:center}
.footer-logo img{height:48px;width:auto;mix-blend-mode:screen;filter:brightness(1.2);opacity:.88}
.footer-t{font-family:var(--mono);font-size:11px;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);margin-top:12px}
.footer-c{font-size:11px;color:rgba(122,132,163,.4);margin-top:18px}

/* ADMIN */
.admin-shell{min-height:100vh;background:var(--bg0);padding-top:0}
.admin-lock{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:2rem}
.lock-card{background:var(--bg2);border:1px solid var(--border);border-radius:16px;padding:48px 40px;width:100%;max-width:400px;text-align:center}
.lock-icon{font-size:40px;margin-bottom:20px}
.lock-t{font-family:var(--syne);font-size:24px;font-weight:800;color:var(--text);margin-bottom:6px}
.lock-s{font-size:14px;color:var(--muted);margin-bottom:32px}
.pin-dots{display:flex;gap:12px;justify-content:center;margin-bottom:24px}
.pin-dot{width:14px;height:14px;border-radius:50%;border:2px solid var(--border2);background:transparent;transition:all .2s}
.pin-dot.filled{background:var(--red);border-color:var(--red);box-shadow:0 0 10px var(--red-glow)}
.pin-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;max-width:240px;margin:0 auto}
.pin-key{padding:16px;border-radius:10px;font-family:var(--syne);font-size:20px;font-weight:700;color:var(--text);background:var(--bg3);border:1px solid var(--border);cursor:pointer;transition:all .15s}
.pin-key:hover{background:var(--bg4);border-color:var(--border2)}
.pin-key:active{transform:scale(.94)}
.pin-err{font-family:var(--mono);font-size:12px;color:var(--red);margin-top:12px;min-height:18px}

/* ADMIN TABS */
.a-tabs{display:flex;gap:2px;background:var(--bg2);border:1px solid var(--border);border-radius:10px;padding:4px;margin-bottom:28px;width:fit-content}
.a-tab{font-family:var(--mono);font-size:11px;font-weight:500;letter-spacing:.08em;text-transform:uppercase;padding:9px 18px;border-radius:7px;cursor:pointer;border:none;background:transparent;color:var(--muted);transition:all .2s}
.a-tab.on{background:var(--red);color:#fff;box-shadow:0 0 16px var(--red-glow)}
.a-tab:hover:not(.on){color:var(--text);background:rgba(255,255,255,.05)}

/* ADMIN COMMON */
.admin-wrap{padding:32px 2rem;max-width:1100px;margin:0 auto}
.admin-topbar{display:flex;align-items:center;justify-content:space-between;margin-bottom:28px;flex-wrap:wrap;gap:12px;padding-bottom:20px;border-bottom:1px solid var(--border)}
.admin-t{font-family:var(--syne);font-size:26px;font-weight:800;color:var(--text)}
.badge-cnt{font-family:var(--mono);font-size:11px;font-weight:500;letter-spacing:.1em;background:var(--red-dim);border:1px solid var(--red-border);color:var(--red);padding:4px 12px;border-radius:99px}
.sec-bar{display:flex;align-items:center;gap:10px;margin-bottom:16px}
.sec-bar-line{width:3px;height:18px;background:var(--red);border-radius:2px;box-shadow:0 0 8px var(--red-glow)}
.sec-bar-t{font-family:var(--syne);font-size:18px;font-weight:700;color:var(--text)}

/* QUOTE CARDS */
.req-list{display:flex;flex-direction:column;gap:12px}
.req-card{background:var(--bg2);border:1px solid var(--border);border-radius:12px;overflow:hidden;transition:border-color .2s}
.req-card.highlight{border-color:var(--red-border);box-shadow:0 0 0 1px rgba(255,31,53,.15)}
.req-head{display:flex;align-items:center;justify-content:space-between;padding:16px 22px;cursor:pointer;gap:12px}
.req-head:hover{background:rgba(255,255,255,.02)}
.req-name{font-family:var(--syne);font-size:15px;font-weight:700;color:var(--text)}
.req-meta{font-family:var(--mono);font-size:11px;color:var(--muted);margin-top:3px}
.req-badge{font-family:var(--mono);font-size:10px;font-weight:500;letter-spacing:.08em;padding:4px 10px;border-radius:99px;white-space:nowrap;flex-shrink:0}
.rb-new{background:var(--red-dim);color:var(--red);border:1px solid var(--red-border)}
.rb-sent{background:rgba(20,180,80,.08);color:#4de88a;border:1px solid rgba(20,180,80,.25)}
.rb-pend{background:rgba(255,160,0,.08);color:#ffa500;border:1px solid rgba(255,160,0,.25)}
.req-body{padding:0 22px 22px}
.rdg{display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:10px;margin-bottom:18px}
.rd{background:var(--bg3);border-radius:8px;padding:11px 14px}
.rd-l{font-family:var(--mono);font-size:10px;letter-spacing:.12em;text-transform:uppercase;color:var(--muted);margin-bottom:4px}
.rd-v{font-size:14px;color:var(--text);font-weight:500;word-break:break-word}
.qc{background:var(--bg3);border:1px solid var(--red-border);border-radius:10px;padding:18px}
.qc-t{font-family:var(--syne);font-size:14px;font-weight:700;color:var(--red);margin-bottom:12px}
.qc-row{display:flex;gap:10px;align-items:flex-end;flex-wrap:wrap}
.qc-f{display:flex;flex-direction:column;gap:5px;flex:1;min-width:130px}
.qc-f label{font-family:var(--mono);font-size:10px;letter-spacing:.12em;text-transform:uppercase;color:var(--muted)}
.qc-f input{background:var(--bg4);border:1px solid var(--border2);border-radius:6px;padding:10px 12px;font-family:'Space Grotesk',sans-serif;font-size:14px;color:var(--text);outline:none;transition:all .2s;width:100%}
.qc-f input:focus{border-color:var(--red);box-shadow:0 0 0 3px rgba(255,31,53,.1)}
.send-btn{font-family:var(--syne);font-size:13px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;padding:11px 18px;border-radius:6px;border:none;cursor:pointer;background:var(--red);color:#fff;transition:all .2s;white-space:nowrap;box-shadow:0 0 16px var(--red-glow)}
.send-btn:hover{background:var(--red2);transform:translateY(-1px)}
.hist-row{display:flex;align-items:center;justify-content:space-between;padding:10px 14px;background:var(--bg3);border-radius:6px;margin-top:8px;flex-wrap:wrap;gap:8px}
.hist-lbl{font-family:var(--mono);font-size:11px;color:var(--muted)}
.hist-val{font-family:var(--syne);font-size:14px;font-weight:700;color:var(--text)}
.empty-state{text-align:center;padding:70px 20px;color:var(--muted)}
.empty-ic{font-size:44px;margin-bottom:14px;opacity:.5}
.empty-t{font-family:var(--syne);font-size:18px;font-weight:700;color:var(--muted2);margin-bottom:6px}

/* PORTFOLIO ADMIN */
.pa-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(320px,1fr));gap:16px}
.pa-card{background:var(--bg2);border:1px solid var(--border);border-radius:12px;overflow:hidden}
.pa-thumb{height:180px;background:var(--bg3);display:flex;align-items:center;justify-content:center;font-size:48px;position:relative;overflow:hidden}
.pa-thumb img,.pa-thumb video{width:100%;height:100%;object-fit:cover;position:absolute;inset:0}
.pa-thumb-count{position:absolute;bottom:8px;right:8px;font-family:var(--mono);font-size:11px;background:rgba(0,0,0,.7);color:#fff;padding:3px 8px;border-radius:4px;z-index:2}
.pa-body{padding:16px}
.pa-org{font-family:var(--mono);font-size:10px;letter-spacing:.12em;text-transform:uppercase;color:var(--red);margin-bottom:4px}
.pa-t{font-family:var(--syne);font-size:16px;font-weight:700;color:var(--text);margin-bottom:10px}
.pa-actions{display:flex;gap:8px}
.pa-btn{font-family:var(--mono);font-size:11px;font-weight:500;letter-spacing:.06em;text-transform:uppercase;padding:7px 14px;border-radius:6px;cursor:pointer;border:1px solid var(--border2);background:transparent;color:var(--muted2);transition:all .2s}
.pa-btn:hover{background:rgba(255,255,255,.06);color:var(--text)}
.pa-btn.danger{border-color:rgba(255,31,53,.3);color:var(--red)}
.pa-btn.danger:hover{background:rgba(255,31,53,.1)}
.pa-btn.primary{background:var(--red);color:#fff;border-color:var(--red);box-shadow:0 0 12px var(--red-glow)}
.pa-btn.primary:hover{background:var(--red2)}

/* MODAL */
.modal-bg{position:fixed;inset:0;z-index:400;background:rgba(0,0,0,.8);backdrop-filter:blur(6px);display:flex;align-items:center;justify-content:center;padding:20px}
.modal{background:var(--bg2);border:1px solid var(--border2);border-radius:16px;width:100%;max-width:680px;max-height:90vh;overflow-y:auto;padding:32px}
.modal-t{font-family:var(--syne);font-size:20px;font-weight:800;color:var(--text);margin-bottom:24px}
.media-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(130px,1fr));gap:10px;margin-bottom:16px}
.media-thumb{position:relative;border-radius:8px;overflow:hidden;aspect-ratio:4/3;background:var(--bg3);display:flex;align-items:center;justify-content:center}
.media-thumb img,.media-thumb video{width:100%;height:100%;object-fit:cover}
.media-del{position:absolute;top:4px;right:4px;background:rgba(255,31,53,.85);color:#fff;border:none;border-radius:4px;width:22px;height:22px;cursor:pointer;font-size:12px;display:flex;align-items:center;justify-content:center;z-index:2}
.upload-zone{border:2px dashed var(--border2);border-radius:8px;padding:24px;text-align:center;cursor:pointer;transition:all .2s;background:var(--bg3)}
.upload-zone:hover{border-color:var(--red-border);background:var(--bg4)}
.upload-zone input{display:none}
.upload-ic{font-size:28px;margin-bottom:8px}
.upload-t{font-size:13px;color:var(--muted)}
.modal-actions{display:flex;gap:10px;justify-content:flex-end;margin-top:24px;flex-wrap:wrap}

@keyframes fadeUp{from{opacity:0;transform:translateY(20px)}to{opacity:1;transform:translateY(0)}}
@media(max-width:640px){
  .fg,.fg3,.svc-sel,.ct-grid{grid-template-columns:1fr}
  .tslots{grid-template-columns:repeat(2,1fr)}
  .hero-stats{flex-direction:column}
  .stat{border-right:none;border-bottom:1px solid var(--border)}
  .stat:last-child{border-bottom:none}
  .nav-links{gap:2px}
  .nl{padding:6px 8px;font-size:10px}
  .qc-row{flex-direction:column}
  .modal{padding:20px}
}
`;

/* ─── CONSTANTS ── */
const SVCS = [
  { id:"new",   ic:"⚡", n:"New Whelen Core Programming", d:"Fresh programming on a new Core system" },
  { id:"rep",   ic:"🔄", n:"Reprogram / Update",          d:"Update or modify an existing system" },
  { id:"siren", ic:"📢", n:"Siren Configuration",         d:"Siren zones, tones & switching" },
];
const TIMES = ["7:00 AM – 9:00 AM","9:00 AM – 11:00 AM","11:00 AM – 1:00 PM","1:00 PM – 3:00 PM","3:00 PM – 5:00 PM","5:00 PM – 7:00 PM"];
const ADMIN_PIN = "3101";

/* ─── NAV ── */
function Nav({ page, setPage }) {
  return (
    <nav className="nav">
      <div className="nav-logo" onClick={() => setPage("home")}>
        <img src={LOGO_SRC} alt="Core Innovation" />
      </div>
      <div className="nav-links">
        {[["home","Home"],["portfolio","Work"],["appointment","Book"],["contact","Contact"]].map(([id,lbl]) => (
          <button key={id} className={`nl${page===id?" active":""}`} onClick={() => setPage(id)}>{lbl}</button>
        ))}
        <button className="nav-btn" onClick={() => setPage("appointment")}>Schedule Now</button>
      </div>
    </nav>
  );
}

/* ─── HOME ── */
function Home({ setPage }) {
  return (
    <div className="page">
      <div className="hero">
        <div className="hero-noise"/><div className="hero-grid"/><div className="hero-glow"/>
        <div className="hero-logo"><img src={LOGO_SRC} alt="Core Innovation"/></div>
        <div className="hero-pill">Whelen Core Programming Specialist</div>
        <p className="hero-title">Emergency Vehicle Programming · Tri-State Area</p>
        <p className="hero-desc">Precision Whelen Core programming trusted by law enforcement, fire, and EMS agencies. Available 24/6 across NY, NJ & CT.</p>
        <div className="hero-btns">
          <button className="btn-p" onClick={() => setPage("appointment")}>Schedule Appointment</button>
          <button className="btn-s" onClick={() => setPage("portfolio")}>View Our Work</button>
        </div>
        <div className="hero-stats">
          <div className="stat"><div className="stat-n">~5hr</div><div className="stat-l">Avg. Turnaround</div></div>
          <div className="stat"><div className="stat-n">24/6</div><div className="stat-l">Availability</div></div>
          <div className="stat"><div className="stat-n">100%</div><div className="stat-l">Dedicated Service</div></div>
        </div>
      </div>
      <div className="sec">
        <span className="sec-tag">What We Do</span>
        <h2 className="sec-h">Whelen Core <span>Programming</span></h2>
        <p className="sec-d">From fresh Core setups to reprogramming and siren configuration — every job done with precision and speed.</p>
        <div className="svc-grid">
          {SVCS.map(s => (
            <div key={s.id} className="svc-card">
              <div className="svc-ic">{s.ic}</div>
              <div className="svc-n">{s.n}</div>
              <div className="svc-d">{s.d}. Every zone, tone, and input configured to your agency's exact specs.</div>
            </div>
          ))}
        </div>
      </div>
      <div style={{background:"var(--bg1)",borderTop:"1px solid var(--border)",borderBottom:"1px solid var(--border)"}}>
        <div className="sec">
          <span className="sec-tag">Why Choose Us</span>
          <h2 className="sec-h">Built For <span>First Responders</span></h2>
          <p className="sec-d">We understand what's at stake. Your equipment has to work — every time.</p>
          <div className="why-grid">
            {[
              { ic:"🚨", t:"Emergency Vehicle Experience", d:"Years working with law enforcement, fire, and EMS vehicles of all types across the Tri-State area." },
              { ic:"⚡", t:"~5 Hour Turnaround", d:"We know agencies can't afford downtime. Fast, focused, and thorough on every job." },
              { ic:"🤝", t:"Trusted by Agencies", d:"Departments across NY, NJ, and CT rely on Core Innovation for critical lighting and siren systems." },
              { ic:"🛠️", t:"Programming Only — Done Right", d:"We focus exclusively on Whelen Core programming so you get a specialist, not a generalist." },
            ].map((w,i) => (
              <div key={i} className="why-card">
                <div className="why-ic">{w.ic}</div>
                <div className="why-t">{w.t}</div>
                <div className="why-d">{w.d}</div>
              </div>
            ))}
          </div>
        </div>
      </div>
      <div style={{background:"var(--bg0)",borderTop:"1px solid var(--border)",padding:"60px 2rem",textAlign:"center"}}>
        <div style={{fontFamily:"var(--syne)",fontSize:"clamp(24px,4vw,42px)",fontWeight:800,color:"var(--text)",marginBottom:12}}>
          Ready to get <span style={{color:"var(--red)"}}>programmed?</span>
        </div>
        <p style={{fontSize:15,color:"var(--muted)",maxWidth:420,margin:"0 auto 30px"}}>Schedule your appointment or request a quote today.</p>
        <div style={{display:"flex",gap:12,justifyContent:"center",flexWrap:"wrap"}}>
          <button className="btn-p" onClick={() => setPage("appointment")}>Book Appointment</button>
          <button className="btn-s" onClick={() => setPage("contact")}>Contact Us</button>
        </div>
      </div>
      <Footer setPage={setPage}/>
    </div>
  );
}

/* ─── PUBLIC PORTFOLIO ── */
function Portfolio() {
  const [f, setF] = useState("All");
  const [items, setItems] = useState([]);
  const [lb, setLb] = useState(null); // {item, idx}
  const filters = ["All","New Program","Reprogram","Siren Config"];

  useEffect(() => { setItems(getPortfolio()); }, []);

  const shown = f === "All" ? items : items.filter(p => p.type === f);

  const openLb = (item, idx) => setLb({ item, idx });
  const closeLb = () => setLb(null);
  const lbNext = () => { if (!lb) return; const m = lb.item.media; setLb({ item:lb.item, idx:(lb.idx+1)%m.length }); };
  const lbPrev = () => { if (!lb) return; const m = lb.item.media; setLb({ item:lb.item, idx:(lb.idx-1+m.length)%m.length }); };

  return (
    <div className="page">
      {lb && (
        <div className="lightbox" onClick={closeLb}>
          <button className="lb-close" onClick={closeLb}>✕</button>
          <div className="lb-inner" onClick={e => e.stopPropagation()}>
            {lb.item.media[lb.idx]?.type?.startsWith("video") ? (
              <video className="lb-media" src={lb.item.media[lb.idx].src} controls autoPlay />
            ) : (
              <img className="lb-media" src={lb.item.media[lb.idx]?.src} alt="" />
            )}
            {lb.item.media.length > 1 && (
              <div className="lb-nav">
                <button className="lb-nav-btn" onClick={lbPrev}>←</button>
                <span style={{fontFamily:"var(--mono)",fontSize:12,color:"var(--muted)",alignSelf:"center"}}>{lb.idx+1} / {lb.item.media.length}</span>
                <button className="lb-nav-btn" onClick={lbNext}>→</button>
              </div>
            )}
          </div>
        </div>
      )}
      <div style={{background:"var(--bg1)",borderBottom:"1px solid var(--border)",padding:"56px 2rem 36px"}}>
        <div style={{maxWidth:1100,margin:"0 auto"}}>
          <span className="sec-tag">Our Work</span>
          <h1 className="sec-h">Work <span>Portfolio</span></h1>
          <p className="sec-d">Vehicles programmed and configured for agencies across the Tri-State area.</p>
          <div className="pf-filter">
            {filters.map(x => <button key={x} className={`pf-btn${f===x?" on":""}`} onClick={() => setF(x)}>{x}</button>)}
          </div>
        </div>
      </div>
      <div style={{maxWidth:1100,margin:"0 auto",padding:"36px 2rem 80px"}}>
        <div className="pf-grid">
          {shown.map(p => (
            <div key={p.id} className="pf-card">
              <div className="pf-thumb" onClick={() => p.media?.length > 0 && openLb(p, 0)} style={{cursor: p.media?.length > 0 ? "pointer" : "default"}}>
                {p.media?.length > 0 ? (
                  p.media[0].type?.startsWith("video") ? (
                    <video src={p.media[0].src} style={{width:"100%",height:"100%",objectFit:"cover",position:"absolute",inset:0}} muted />
                  ) : (
                    <img src={p.media[0].src} alt="" style={{width:"100%",height:"100%",objectFit:"cover",position:"absolute",inset:0}} />
                  )
                ) : (
                  <span style={{position:"relative",zIndex:1}}>{p.emoji || "🚗"}</span>
                )}
                <div className="pf-badge">{p.type}</div>
                {p.media?.length > 1 && (
                  <div style={{position:"absolute",bottom:8,right:8,zIndex:3,fontFamily:"var(--mono)",fontSize:11,background:"rgba(0,0,0,.7)",color:"#fff",padding:"3px 8px",borderRadius:4}}>
                    📷 {p.media.length}
                  </div>
                )}
              </div>
              <div className="pf-body">
                <div className="pf-org">{p.org}</div>
                <div className="pf-t">{p.title}</div>
                <div className="pf-meta">
                  {p.sirens && <span className="pf-tag">🚨 {p.sirens} Siren{p.sirens>1?"s":""}</span>}
                  {p.lights && <span className="pf-tag">💡 {p.lights}</span>}
                </div>
                {p.notes && <p style={{fontSize:13,color:"var(--muted)",marginTop:10,lineHeight:1.5}}>{p.notes}</p>}
              </div>
            </div>
          ))}
        </div>
        {shown.length === 0 && (
          <div className="empty-state"><div className="empty-ic">📁</div><div className="empty-t">No entries yet</div></div>
        )}
      </div>
      <Footer/>
    </div>
  );
}

/* ─── APPOINTMENT ── */
function Appointment() {
  const [ok, setOk] = useState(false);
  const [svc, setSvc] = useState("");
  const [time, setTime] = useState("");
  const [scan, setScan] = useState(false);
  const [quote, setQuote] = useState(false);
  const [form, setForm] = useState({ fn:"",ln:"",email:"",phone:"",installer:"",org:"",yr:"",make:"",model:"",sirens:"",date:"",lights:"",notes:"" });
  const set = (k,v) => setForm(f => ({...f,[k]:v}));

  const submit = () => {
    if (!form.fn||!form.ln||!form.email||!svc||!form.date||!time) { alert("Please fill in all required fields."); return; }
    const entry = {
      id:Date.now(), ts:new Date().toISOString(),
      name:`${form.fn} ${form.ln}`, email:form.email, phone:form.phone, org:form.org,
      installer:form.installer, vehicle:`${form.yr} ${form.make} ${form.model}`,
      sirens:form.sirens, lights:form.lights, scanPort:scan,
      service:SVCS.find(s=>s.id===svc)?.n||svc,
      date:form.date, time, notes:form.notes, wantsQuote:quote,
      status:quote?"new":"booked", quoteHistory:[],
    };
    saveKey(SK_REQUESTS, [...loadKey(SK_REQUESTS), entry]);
    setOk(true);
    window.scrollTo({top:0,behavior:"smooth"});
  };

  if (ok) return (
    <div className="page">
      <div className="fp">
        <div className="ok-box">
          <div className="ok-ic">✅</div>
          <div className="ok-t">{quote?"Quote Requested!":"Appointment Submitted!"}</div>
          <p className="ok-d">Thanks, <strong style={{color:"var(--text)"}}>{form.fn}</strong>! We received your submission for the <strong style={{color:"var(--text)"}}>{form.yr} {form.make} {form.model}</strong>.<br/><br/>We'll reach out at <strong style={{color:"var(--text)"}}>{form.email}</strong> to confirm <strong style={{color:"var(--text)"}}>{time}</strong> on <strong style={{color:"var(--text)"}}>{form.date}</strong>.</p>
        </div>
        <div style={{textAlign:"center",marginTop:24}}>
          <button className="btn-s" onClick={() => {setOk(false);window.scrollTo({top:0})}}>Submit Another</button>
        </div>
      </div>
      <Footer/>
    </div>
  );

  return (
    <div className="page">
      <div style={{background:"var(--bg1)",borderBottom:"1px solid var(--border)",padding:"56px 2rem 36px"}}>
        <div style={{maxWidth:800,margin:"0 auto"}}>
          <span className="sec-tag">Get Started</span>
          <h1 className="sec-h">Schedule an <span>Appointment</span></h1>
          <p className="sec-d">Fill out the form below to book or request a quote. Fields marked <span style={{color:"var(--red)"}}>*</span> are required.</p>
        </div>
      </div>
      <div className="fp">
        <div className="fblock">
          <div className="fst">Your Information</div>
          <div className="fg">
            <div className="ff"><label>First Name <span className="r">*</span></label><input placeholder="John" value={form.fn} onChange={e=>set("fn",e.target.value)}/></div>
            <div className="ff"><label>Last Name <span className="r">*</span></label><input placeholder="Smith" value={form.ln} onChange={e=>set("ln",e.target.value)}/></div>
            <div className="ff"><label>Email <span className="r">*</span></label><input type="email" placeholder="john@agency.gov" value={form.email} onChange={e=>set("email",e.target.value)}/></div>
            <div className="ff"><label>Phone <span className="r">*</span></label><input type="tel" placeholder="(646) 000-0000" value={form.phone} onChange={e=>set("phone",e.target.value)}/></div>
            <div className="ff" style={{gridColumn:"1/-1"}}><label>Organization / Agency <span className="r">*</span></label><input placeholder="Metro Fire Dept, County Sheriff's Office…" value={form.org} onChange={e=>set("org",e.target.value)}/></div>
          </div>
        </div>
        <div className="fblock">
          <div className="fst">Vehicle Information</div>
          <div className="fg3">
            <div className="ff"><label>Year <span className="r">*</span></label><input placeholder="2024" value={form.yr} onChange={e=>set("yr",e.target.value)}/></div>
            <div className="ff"><label>Make <span className="r">*</span></label><input placeholder="Ford" value={form.make} onChange={e=>set("make",e.target.value)}/></div>
            <div className="ff"><label>Model <span className="r">*</span></label><input placeholder="Tahoe" value={form.model} onChange={e=>set("model",e.target.value)}/></div>
          </div>
          <div className="fg" style={{marginTop:14}}>
            <div className="ff"><label>Installer Name <span className="r">*</span></label><input placeholder="Who installed the system?" value={form.installer} onChange={e=>set("installer",e.target.value)}/></div>
            <div className="ff"><label>Number of Sirens</label>
              <select value={form.sirens} onChange={e=>set("sirens",e.target.value)}>
                <option value="">Select…</option>
                {[1,2,3,4,"5+"].map(n=><option key={n} value={n}>{n}</option>)}
              </select>
            </div>
          </div>
        </div>
        <div className="fblock">
          <div className="fst">Light Setup</div>
          <p style={{fontSize:14,color:"var(--muted)",marginBottom:14}}>Briefly describe the lights in the vehicle.</p>
          <div className="ff"><label>Light Setup Description <span className="r">*</span></label>
            <textarea rows={4} placeholder="e.g. Whelen Justice lightbar, 4-corner hideaways, grille lights, rear deck red/white…" value={form.lights} onChange={e=>set("lights",e.target.value)}/>
          </div>
        </div>
        <div className="fblock">
          <div className="fst">Vehicle Inputs</div>
          <p style={{fontSize:14,color:"var(--muted)",marginBottom:14}}>Does the vehicle have a scan port connected to the Whelen Core system?</p>
          <label className="cbx" onClick={() => setScan(!scan)}>
            <input type="checkbox" readOnly checked={scan}/>
            <span style={{fontWeight:600}}>Yes, there is a scan port</span>
          </label>
        </div>
        <div className="fblock">
          <div className="fst">Service Type <span style={{color:"var(--red)"}}>*</span></div>
          <div className="svc-sel">
            {SVCS.map(s => (
              <div key={s.id} className={`svc-opt${svc===s.id?" on":""}`} onClick={() => setSvc(s.id)}>
                <div className="svc-opt-ic">{s.ic}</div>
                <div><div className="svc-opt-n">{s.n}</div><div className="svc-opt-d">{s.d}</div></div>
              </div>
            ))}
          </div>
        </div>
        <div className="fblock">
          <div className="fst">Preferred Appointment Time <span style={{color:"var(--red)"}}>*</span></div>
          <div style={{marginBottom:18}}>
            <div className="ff"><label>Preferred Date <span className="r">*</span></label>
              <input type="date" value={form.date} onChange={e=>set("date",e.target.value)} min={new Date().toISOString().split("T")[0]} style={{maxWidth:240}}/>
            </div>
          </div>
          <div style={{fontFamily:"var(--mono)",fontSize:10,letterSpacing:".14em",textTransform:"uppercase",color:"var(--muted)",marginBottom:10}}>Preferred Time Window <span style={{color:"var(--red)"}}>*</span></div>
          <div className="tslots">
            {TIMES.map(t => <div key={t} className={`tslot${time===t?" on":""}`} onClick={() => setTime(t)}>{t}</div>)}
          </div>
        </div>
        <div className="fblock">
          <div className="fst">Special Requests or Notes</div>
          <div className="ff"><label>Additional Details</label>
            <textarea rows={5} placeholder="Any special requests, existing issues, specific configurations, or anything else we should know…" value={form.notes} onChange={e=>set("notes",e.target.value)}/>
          </div>
        </div>
        <div className="sub-zone">
          <label className="qt" onClick={() => setQuote(!quote)}>
            <input type="checkbox" readOnly checked={quote}/>
            <div><div className="qt-t">Also request a quote</div><div className="qt-s">We'll send pricing details with your confirmation.</div></div>
          </label>
          <button className="sub-btn" onClick={submit}>
            {quote?"Submit Appointment & Quote Request →":"Submit Appointment →"}
          </button>
        </div>
      </div>
      <Footer/>
    </div>
  );
}

/* ─── CONTACT ── */
function Contact({ setPage }) {
  return (
    <div className="page">
      <div style={{background:"var(--bg1)",borderBottom:"1px solid var(--border)",padding:"56px 2rem 36px"}}>
        <div style={{maxWidth:1100,margin:"0 auto"}}>
          <span className="sec-tag">Reach Out</span>
          <h1 className="sec-h">Contact <span>Us</span></h1>
          <p className="sec-d">Have a question before booking? Reach out and we'll get back to you fast.</p>
        </div>
      </div>
      <div className="sec">
        <div className="ct-grid">
          <div>
            {[
              {ic:"📞",lbl:"Phone",val:"(646) 656-2738",sub:"Call or text anytime"},
              {ic:"✉️",lbl:"Email",val:"shpitzyitzy@gmail.com",sub:"We typically reply quickly"},
              {ic:"📍",lbl:"Location",val:"Tri-State Area",sub:"NY · NJ · CT"},
              {ic:"🕐",lbl:"Availability",val:"24 Hours a Day, 6 Days a Week",sub:"We work around your schedule"},
            ].map((c,i) => (
              <div key={i} className="ct-item">
                <div className="ct-ic">{c.ic}</div>
                <div><div className="ct-lbl">{c.lbl}</div><div className="ct-val">{c.val}</div><div className="ct-sub">{c.sub}</div></div>
              </div>
            ))}
          </div>
          <div>
            <div className="fblock" style={{marginBottom:0}}>
              <div className="fst">Send a Message</div>
              <div className="ff"><label>Name</label><input placeholder="Your name"/></div>
              <div className="ff"><label>Email</label><input type="email" placeholder="your@email.com"/></div>
              <div className="ff"><label>Subject</label><input placeholder="What's this about?"/></div>
              <div className="ff"><label>Message</label><textarea rows={5} placeholder="Tell us what you need…"/></div>
              <button className="sub-btn" style={{marginTop:12}}>Send Message →</button>
            </div>
            <div style={{marginTop:16,background:"var(--bg3)",border:"1px solid var(--red-border)",borderRadius:10,padding:"20px 22px"}}>
              <div style={{fontFamily:"var(--syne)",fontSize:15,fontWeight:700,color:"var(--red)",marginBottom:8}}>Ready to book?</div>
              <p style={{fontSize:14,color:"var(--muted)",marginBottom:14}}>Use our full scheduling form to lock in a time.</p>
              <button className="btn-p" onClick={() => setPage("appointment")}>Go to Appointment Form →</button>
            </div>
          </div>
        </div>
      </div>
      <Footer setPage={setPage}/>
    </div>
  );
}

/* ─── PORTFOLIO EDIT MODAL ── */
function PortfolioModal({ item, onSave, onClose }) {
  const [form, setForm] = useState(item ? { ...item, media: item.media || [] } : {
    id: Date.now(), org:"", title:"", type:"New Program", lights:"", sirens:"", emoji:"🚔", notes:"", media:[]
  });
  const fileRef = useRef();
  const set = (k,v) => setForm(f => ({...f,[k]:v}));

  const handleFiles = (files) => {
    Array.from(files).forEach(file => {
      const reader = new FileReader();
      reader.onload = e => {
        setForm(f => ({
          ...f,
          media: [...f.media, { src: e.target.result, type: file.type, name: file.name }]
        }));
      };
      reader.readAsDataURL(file);
    });
  };

  const removeMedia = (idx) => setForm(f => ({...f, media: f.media.filter((_,i) => i !== idx)}));

  const valid = form.org.trim() && form.title.trim();

  return (
    <div className="modal-bg" onClick={onClose}>
      <div className="modal" onClick={e => e.stopPropagation()}>
        <div className="modal-t">{item ? "Edit Portfolio Entry" : "Add New Portfolio Entry"}</div>

        <div className="fg" style={{marginBottom:14}}>
          <div className="ff"><label>Organization / Agency *</label><input placeholder="County Sheriff's Office" value={form.org} onChange={e=>set("org",e.target.value)}/></div>
          <div className="ff"><label>Job Title *</label><input placeholder="2024 Chevy Tahoe PPV" value={form.title} onChange={e=>set("title",e.target.value)}/></div>
        </div>
        <div className="fg" style={{marginBottom:14}}>
          <div className="ff"><label>Service Type</label>
            <select value={form.type} onChange={e=>set("type",e.target.value)}>
              {["New Program","Reprogram","Siren Config"].map(t=><option key={t} value={t}>{t}</option>)}
            </select>
          </div>
          <div className="ff"><label>Sirens</label>
            <select value={form.sirens} onChange={e=>set("sirens",e.target.value)}>
              <option value="">—</option>
              {[1,2,3,4,"5+"].map(n=><option key={n} value={n}>{n}</option>)}
            </select>
          </div>
        </div>
        <div className="ff" style={{marginBottom:14}}><label>Light Setup</label>
          <input placeholder="Whelen Justice lightbar, 4-corner hideaways…" value={form.lights} onChange={e=>set("lights",e.target.value)}/>
        </div>
        <div className="ff" style={{marginBottom:14}}><label>Notes / Description</label>
          <textarea rows={3} placeholder="Any extra details about this job…" value={form.notes} onChange={e=>set("notes",e.target.value)}/>
        </div>

        <div style={{marginBottom:8}}>
          <div style={{fontFamily:"var(--mono)",fontSize:10,letterSpacing:".12em",textTransform:"uppercase",color:"var(--muted)",marginBottom:10}}>Photos & Videos</div>
          {form.media.length > 0 && (
            <div className="media-grid">
              {form.media.map((m,i) => (
                <div key={i} className="media-thumb">
                  {m.type?.startsWith("video") ? (
                    <video src={m.src} style={{width:"100%",height:"100%",objectFit:"cover"}} muted/>
                  ) : (
                    <img src={m.src} alt="" style={{width:"100%",height:"100%",objectFit:"cover"}}/>
                  )}
                  <button className="media-del" onClick={() => removeMedia(i)}>✕</button>
                </div>
              ))}
            </div>
          )}
          <div className="upload-zone" onClick={() => fileRef.current.click()}
            onDragOver={e => e.preventDefault()}
            onDrop={e => { e.preventDefault(); handleFiles(e.dataTransfer.files); }}>
            <input ref={fileRef} type="file" accept="image/*,video/*" multiple onChange={e=>handleFiles(e.target.files)}/>
            <div className="upload-ic">📁</div>
            <div className="upload-t">Click to upload or drag & drop<br/><span style={{fontSize:11,opacity:.6}}>Photos and videos — any format</span></div>
          </div>
        </div>

        <div className="modal-actions">
          <button className="pa-btn" onClick={onClose}>Cancel</button>
          <button className="pa-btn primary" disabled={!valid} onClick={() => valid && onSave(form)}
            style={{opacity:valid?1:.5,cursor:valid?"pointer":"not-allowed"}}>
            {item ? "Save Changes" : "Add to Portfolio"}
          </button>
        </div>
      </div>
    </div>
  );
}

/* ─── ADMIN PORTAL ── */
function AdminPortal({ setPage }) {
  const [unlocked, setUnlocked] = useState(false);
  const [pin, setPin] = useState("");
  const [err, setErr] = useState("");
  const [tab, setTab] = useState("quotes");
  const [requests, setRequests] = useState([]);
  const [portfolio, setPortfolio] = useState([]);
  const [expanded, setExpanded] = useState(null);
  const [prices, setPrices] = useState({});
  const [etas, setEtas] = useState({});
  const [editItem, setEditItem] = useState(null); // null=closed, false=new, object=edit
  const [deleteId, setDeleteId] = useState(null);

  useEffect(() => {
    if (unlocked) {
      setRequests(loadKey(SK_REQUESTS));
      setPortfolio(getPortfolio());
    }
  }, [unlocked]);

  const pressKey = (k) => {
    if (k === "del") { setPin(p => p.slice(0,-1)); setErr(""); return; }
    const next = pin + k;
    setPin(next);
    if (next.length === 4) {
      if (next === ADMIN_PIN) { setUnlocked(true); setErr(""); }
      else { setErr("Incorrect PIN. Try again."); setTimeout(() => setPin(""), 600); }
    }
  };

  const sendQuote = (req) => {
    const price = prices[req.id] || req.quoteHistory?.slice(-1)[0]?.price || "";
    const eta   = etas[req.id]   || req.quoteHistory?.slice(-1)[0]?.eta   || "";
    if (!price) { alert("Please enter a price before sending."); return; }

    const histEntry = { price, eta, sentAt: new Date().toISOString() };
    const updated = requests.map(r => r.id===req.id ? {
      ...r,
      status:"sent",
      quoteHistory: [...(r.quoteHistory||[]), histEntry],
    } : r);
    setRequests(updated);
    saveKey(SK_REQUESTS, updated);

    const subject = encodeURIComponent(`Core Innovation — Your Quote for ${req.vehicle}`);
    const body = encodeURIComponent(
`Hi ${req.name.split(" ")[0]},

Thank you for reaching out to Core Innovation!

Here is your quote for the ${req.vehicle} (${req.service}):

━━━━━━━━━━━━━━━━━━━━━━━
  Quote Amount:   $${price}
  Estimated Time: ${eta || "~5 hours"}
  Appointment:    ${req.date} @ ${req.time}
━━━━━━━━━━━━━━━━━━━━━━━

To confirm or ask questions, reply here or call/text (646) 656-2738.

— Core Innovation
shpitzyitzy@gmail.com | Tri-State Area | 24/6`);
    window.open(`mailto:${req.email}?subject=${subject}&body=${body}`);
  };

  /* portfolio ops */
  const savePortfolioItem = (item) => {
    let next;
    if (portfolio.find(p => p.id === item.id)) {
      next = portfolio.map(p => p.id===item.id ? item : p);
    } else {
      next = [item, ...portfolio];
    }
    setPortfolio(next);
    saveKey(SK_PORTFOLIO, next);
    setEditItem(null);
  };

  const deletePortfolioItem = (id) => {
    const next = portfolio.filter(p => p.id !== id);
    setPortfolio(next);
    saveKey(SK_PORTFOLIO, next);
    setDeleteId(null);
  };

  /* pin screen */
  if (!unlocked) return (
    <div className="admin-shell">
      <div className="admin-lock">
        <div className="lock-card">
          <div className="lock-icon">🔐</div>
          <div className="lock-t">Admin Portal</div>
          <div className="lock-s">Enter your 4-digit PIN to continue</div>
          <div className="pin-dots">
            {[0,1,2,3].map(i => <div key={i} className={`pin-dot${i<pin.length?" filled":""}`}/>)}
          </div>
          <div className="pin-grid">
            {["1","2","3","4","5","6","7","8","9","⌫","0","✓"].map(k => (
              <button key={k} className="pin-key" onClick={() => pressKey(k==="✓"?"":k==="⌫"?"del":k)}
                style={k==="✓"?{background:"var(--red)",color:"#fff",boxShadow:"0 0 16px var(--red-glow)"}:
                       k==="⌫"?{color:"var(--muted)"}:{}}>
                {k}
              </button>
            ))}
          </div>
          <div className="pin-err">{err}</div>
        </div>
      </div>
    </div>
  );

  const quoteReqs = requests.filter(r => r.wantsQuote);

  return (
    <div className="admin-shell" style={{paddingTop:0}}>
      {/* modals */}
      {editItem !== null && (
        <PortfolioModal
          item={editItem === false ? null : editItem}
          onSave={savePortfolioItem}
          onClose={() => setEditItem(null)}
        />
      )}
      {deleteId !== null && (
        <div className="modal-bg" onClick={() => setDeleteId(null)}>
          <div className="modal" style={{maxWidth:400,textAlign:"center"}} onClick={e=>e.stopPropagation()}>
            <div style={{fontSize:40,marginBottom:16}}>🗑️</div>
            <div className="modal-t" style={{justifyContent:"center"}}>Delete Entry?</div>
            <p style={{fontSize:14,color:"var(--muted)",marginBottom:24}}>This will permanently remove this portfolio entry and all its media. This can't be undone.</p>
            <div style={{display:"flex",gap:10,justifyContent:"center"}}>
              <button className="pa-btn" onClick={() => setDeleteId(null)}>Cancel</button>
              <button className="pa-btn danger" onClick={() => deletePortfolioItem(deleteId)}>Delete</button>
            </div>
          </div>
        </div>
      )}

      <div style={{background:"var(--bg1)",borderBottom:"1px solid var(--border)",padding:"20px 2rem"}}>
        <div style={{maxWidth:1100,margin:"0 auto",display:"flex",alignItems:"center",justifyContent:"space-between",flexWrap:"wrap",gap:12}}>
          <div style={{display:"flex",alignItems:"center",gap:16}}>
            <button className="pa-btn" onClick={() => setPage("home")} style={{display:"flex",alignItems:"center",gap:6,fontFamily:"var(--mono)",fontSize:11,padding:"8px 14px"}}>
              ← Home
            </button>
            <div>
              <div style={{fontFamily:"var(--syne)",fontSize:22,fontWeight:800,color:"var(--text)"}}>Admin Portal</div>
              <div style={{fontFamily:"var(--mono)",fontSize:11,color:"var(--muted)",marginTop:2,letterSpacing:".08em"}}>Core Innovation · Management Dashboard</div>
            </div>
          </div>
          <div style={{display:"flex",gap:8,alignItems:"center"}}>
            {quoteReqs.filter(r=>r.status==="new").length > 0 && (
              <span className="badge-cnt">🔴 {quoteReqs.filter(r=>r.status==="new").length} new quote{quoteReqs.filter(r=>r.status==="new").length>1?"s":""}</span>
            )}
            <button className="pa-btn" onClick={() => setRequests(loadKey(SK_REQUESTS))}>↻ Refresh</button>
          </div>
        </div>
      </div>

      <div className="admin-wrap">
        <div className="a-tabs">
          {[["quotes","📋 Quotes & Appointments"],["portfolio","🖼️ Portfolio Manager"]].map(([id,lbl]) => (
            <button key={id} className={`a-tab${tab===id?" on":""}`} onClick={() => setTab(id)}>{lbl}</button>
          ))}
        </div>

        {/* ── QUOTES TAB ── */}
        {tab === "quotes" && (
          <div>
            {/* Quote Requests */}
            <div style={{marginBottom:36}}>
              <div className="sec-bar"><div className="sec-bar-line"/><div className="sec-bar-t">Quote Requests</div></div>
              {quoteReqs.length === 0 ? (
                <div className="empty-state"><div className="empty-ic">📋</div><div className="empty-t">No quote requests yet</div><p style={{fontSize:14,color:"var(--muted)"}}>They appear here when customers check "Request a quote."</p></div>
              ) : (
                <div className="req-list">
                  {quoteReqs.map(req => (
                    <div key={req.id} className={`req-card${req.status==="new"?" highlight":""}`}>
                      <div className="req-head" onClick={() => setExpanded(expanded===req.id?null:req.id)}>
                        <div>
                          <div className="req-name">{req.name}</div>
                          <div className="req-meta">{req.vehicle} · {req.service} · {req.date}</div>
                        </div>
                        <div style={{display:"flex",gap:8,alignItems:"center"}}>
                          <span className={`req-badge ${req.status==="new"?"rb-new":req.status==="sent"?"rb-sent":"rb-pend"}`}>
                            {req.status==="new"?"● New":req.status==="sent"?"✓ Sent":"Pending"}
                          </span>
                          <span style={{color:"var(--muted)",fontSize:16}}>{expanded===req.id?"▲":"▼"}</span>
                        </div>
                      </div>
                      {expanded === req.id && (
                        <div className="req-body">
                          <div className="rdg">
                            {[["Customer",req.name],["Email",req.email],["Phone",req.phone],["Organization",req.org],["Vehicle",req.vehicle],["Installer",req.installer],["Sirens",req.sirens],["Scan Port",req.scanPort?"Yes":"No"],["Service",req.service],["Date",req.date],["Time",req.time],["Submitted",new Date(req.ts).toLocaleString()]].map(([l,v]) => (
                              <div key={l} className="rd"><div className="rd-l">{l}</div><div className="rd-v">{v||"—"}</div></div>
                            ))}
                            {req.lights && <div className="rd" style={{gridColumn:"1/-1"}}><div className="rd-l">Light Setup</div><div className="rd-v">{req.lights}</div></div>}
                            {req.notes && <div className="rd" style={{gridColumn:"1/-1"}}><div className="rd-l">Notes</div><div className="rd-v">{req.notes}</div></div>}
                          </div>

                          {/* Quote History */}
                          {req.quoteHistory?.length > 0 && (
                            <div style={{marginBottom:14}}>
                              <div style={{fontFamily:"var(--mono)",fontSize:10,letterSpacing:".12em",textTransform:"uppercase",color:"var(--muted)",marginBottom:8}}>Quote History</div>
                              {req.quoteHistory.map((h,i) => (
                                <div key={i} className="hist-row">
                                  <div>
                                    <div className="hist-lbl">Quote #{i+1} — {new Date(h.sentAt).toLocaleString()}</div>
                                  </div>
                                  <div style={{display:"flex",gap:20}}>
                                    <div style={{textAlign:"right"}}><div className="hist-lbl">Price</div><div className="hist-val">${h.price}</div></div>
                                    <div style={{textAlign:"right"}}><div className="hist-lbl">Est. Time</div><div className="hist-val">{h.eta||"~5 hrs"}</div></div>
                                  </div>
                                </div>
                              ))}
                            </div>
                          )}

                          <div className="qc">
                            <div className="qc-t">📨 {req.quoteHistory?.length > 0 ? "Send Updated Quote" : "Send Quote to Customer"}</div>
                            <div className="qc-row">
                              <div className="qc-f"><label>Price (USD)</label><input placeholder="e.g. 350" value={prices[req.id]||""} onChange={e=>setPrices(p=>({...p,[req.id]:e.target.value}))}/></div>
                              <div className="qc-f"><label>Estimated Time</label><input placeholder="e.g. ~5 hours" value={etas[req.id]||""} onChange={e=>setEtas(p=>({...p,[req.id]:e.target.value}))}/></div>
                              <button className="send-btn" onClick={() => sendQuote(req)}>
                                {req.quoteHistory?.length > 0 ? "Resend Quote →" : "Send Quote →"}
                              </button>
                            </div>
                            <p style={{fontSize:12,color:"var(--muted)",marginTop:10}}>Opens Gmail with a pre-filled quote email to <strong style={{color:"var(--muted2)"}}>{req.email}</strong>. Send from <strong style={{color:"var(--muted2)"}}>shpitzyitzy@gmail.com</strong>.</p>
                          </div>
                        </div>
                      )}
                    </div>
                  ))}
                </div>
              )}
            </div>

            {/* All Appointments */}
            <div>
              <div className="sec-bar"><div className="sec-bar-line"/><div className="sec-bar-t">All Appointments</div></div>
              {requests.length === 0 ? (
                <div className="empty-state"><div className="empty-ic">📅</div><div className="empty-t">No appointments yet</div></div>
              ) : (
                <div className="req-list">
                  {requests.map(req => (
                    <div key={req.id} className="req-card">
                      <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",padding:"14px 22px",flexWrap:"wrap",gap:10}}>
                        <div>
                          <div className="req-name">{req.name}</div>
                          <div className="req-meta">{req.vehicle} · {req.service} · {req.date} @ {req.time}</div>
                        </div>
                        <div style={{display:"flex",gap:8,alignItems:"center",flexWrap:"wrap"}}>
                          {req.wantsQuote && req.quoteHistory?.length > 0 && (
                            <span style={{fontFamily:"var(--mono)",fontSize:10,color:"#4de88a"}}>
                              Last quote: ${req.quoteHistory.slice(-1)[0].price}
                            </span>
                          )}
                          <span className={`req-badge ${req.wantsQuote?(req.status==="sent"?"rb-sent":"rb-new"):"rb-pend"}`}>
                            {req.wantsQuote?(req.status==="sent"?"Quote Sent":"Wants Quote"):"Appt. Only"}
                          </span>
                        </div>
                      </div>
                    </div>
                  ))}
                </div>
              )}
            </div>
          </div>
        )}

        {/* ── PORTFOLIO TAB ── */}
        {tab === "portfolio" && (
          <div>
            <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",marginBottom:20,flexWrap:"wrap",gap:12}}>
              <div className="sec-bar"><div className="sec-bar-line"/><div className="sec-bar-t">Portfolio Entries ({portfolio.length})</div></div>
              <button className="pa-btn primary" onClick={() => setEditItem(false)}>+ Add New Entry</button>
            </div>
            {portfolio.length === 0 ? (
              <div className="empty-state">
                <div className="empty-ic">🖼️</div>
                <div className="empty-t">No portfolio entries</div>
                <p style={{fontSize:14,color:"var(--muted)",marginBottom:20}}>Add your first entry to showcase your work.</p>
                <button className="pa-btn primary" onClick={() => setEditItem(false)}>+ Add First Entry</button>
              </div>
            ) : (
              <div className="pa-grid">
                {portfolio.map(item => (
                  <div key={item.id} className="pa-card">
                    <div className="pa-thumb">
                      {item.media?.length > 0 ? (
                        item.media[0].type?.startsWith("video") ? (
                          <video src={item.media[0].src} style={{width:"100%",height:"100%",objectFit:"cover",position:"absolute",inset:0}} muted/>
                        ) : (
                          <img src={item.media[0].src} alt="" style={{width:"100%",height:"100%",objectFit:"cover",position:"absolute",inset:0}}/>
                        )
                      ) : (
                        <span style={{position:"relative",zIndex:1}}>{item.emoji||"🚗"}</span>
                      )}
                      {item.media?.length > 0 && (
                        <div className="pa-thumb-count">📷 {item.media.length}</div>
                      )}
                    </div>
                    <div className="pa-body">
                      <div className="pa-org">{item.org}</div>
                      <div className="pa-t">{item.title}</div>
                      <div className="pa-actions">
                        <button className="pa-btn" onClick={() => setEditItem(item)}>✏️ Edit</button>
                        <button className="pa-btn danger" onClick={() => setDeleteId(item.id)}>🗑️ Delete</button>
                      </div>
                    </div>
                  </div>
                ))}
              </div>
            )}
          </div>
        )}
      </div>
    </div>
  );
}

/* ─── FOOTER ── */
function Footer({ setPage }) {
  return (
    <div className="footer">
      <div className="footer-logo"><img src={LOGO_SRC} alt="Core Innovation"/></div>
      <div className="footer-t">Whelen Core Programming Specialist · Tri-State Area · Available 24/6</div>
      <div style={{display:"flex",gap:14,justifyContent:"center",marginTop:18,flexWrap:"wrap"}}>
        {setPage && [["home","Home"],["portfolio","Work"],["appointment","Book Now"],["contact","Contact"]].map(([id,lbl]) => (
          <button key={id} style={{background:"none",border:"none",color:"var(--muted)",fontSize:12,cursor:"pointer",fontFamily:"var(--mono)",fontWeight:500,letterSpacing:".1em",textTransform:"uppercase"}} onClick={() => setPage(id)}>{lbl}</button>
        ))}
      </div>
      <div className="footer-c">© {new Date().getFullYear()} Core Innovation. All rights reserved.</div>
    </div>
  );
}

/* ─── APP ── */
export default function App() {
  const [page, setPage] = useState("home");
  return (
    <>
      <style>{G}</style>
      {page !== "admin" && <Nav page={page} setPage={setPage}/>}
      {page === "home"        && <Home setPage={setPage}/>}
      {page === "portfolio"   && <Portfolio/>}
      {page === "appointment" && <Appointment/>}
      {page === "contact"     && <Contact setPage={setPage}/>}
      {page === "admin"       && <AdminPortal setPage={setPage}/>}
      {page !== "admin" && (
        <div style={{position:"fixed",bottom:16,right:16,zIndex:999}}>
          <button onClick={() => setPage("admin")} style={{background:"rgba(13,17,32,.9)",border:"1px solid rgba(255,255,255,.08)",borderRadius:8,padding:"8px 14px",cursor:"pointer",fontFamily:"monospace",fontSize:10,color:"rgba(122,132,163,.5)",letterSpacing:".1em",textTransform:"uppercase",backdropFilter:"blur(8px)"}}>Admin</button>
        </div>
      )}
    </>
  );
}
