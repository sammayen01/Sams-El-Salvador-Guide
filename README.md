# Sams-El-Salvador-Guide
<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>El Salvador — Your Local Guide</title>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,wght@0,300;0,700;0,900;1,300;1,700&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root {
  --bg:        #eef5fc;
  --white:     #ffffff;
  --off:       #f0f6ff;
  --text:      #06192e;
  --muted:     #4e718f;
  --border:    #c8ddf5;
  --navy:      #041830;
  --blue-deep: #063460;
  --blue-mid:  #0d5fa3;
  --azure:     #2fa8f5;
  --electric:  #00c8ff;
  --sky:       #e4f3fd;
  --gold:      #fbbf24;
  --coral:     #fb7340;
  --airbnb:    #FF5A5F;
  --t-nature:  #0d5fa3;
  --t-coast:   #0891b2;
  --t-culture: #6d3fa8;
  --t-ruins:   #7a4a1e;
  --t-food:    #c94010;
  --t-coffee:  #3d2007;
}

*, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }
html { scroll-behavior: smooth; }
body { background: var(–bg); color: var(–text); font-family: ‘DM Sans’, sans-serif; font-weight: 300; overflow-x: hidden; }
a { text-decoration: none; }

/* TOP STRIP */
.top-strip {
background: var(–airbnb);
padding: 11px 24px;
text-align: center;
font-size: 13px;
color: white;
letter-spacing: 0.2px;
}
.top-strip a { color: white; font-weight: 600; text-decoration: underline; text-underline-offset: 2px; }

/* ── HERO ── */
.hero {
position: relative;
height: 92vh;
min-height: 580px;
overflow: hidden;
display: flex;
align-items: flex-end;
background: linear-gradient(170deg, #020e1c 0%, #041e3a 40%, #063260 70%, #041830 100%);
}

/* Animated sky glow */
.hero::before {
content: ‘’;
position: absolute; inset: 0;
background:
radial-gradient(ellipse 70% 50% at 75% 15%, rgba(255,180,50,0.18) 0%, transparent 55%),
radial-gradient(ellipse 50% 60% at 20% 80%, rgba(0,200,255,0.15) 0%, transparent 55%);
animation: skyPulse 6s ease-in-out infinite alternate;
}
@keyframes skyPulse {
from { opacity: 0.7; }
to   { opacity: 1; }
}

/* SVG illustration fills the hero */
.hero-illustration {
position: absolute;
bottom: 0; left: 0; right: 0;
width: 100%;
height: 100%;
}

.hero-content {
position: relative; z-index: 3;
padding: 0 6vw 7vh;
max-width: 900px;
width: 100%;
}
.hero-badge {
display: inline-block;
background: var(–electric);
color: var(–navy);
font-size: 10px; font-weight: 600;
letter-spacing: 3px; text-transform: uppercase;
padding: 6px 14px; border-radius: 2px;
margin-bottom: 22px;
}
.hero h1 {
font-family: ‘Fraunces’, serif;
font-size: clamp(52px, 9vw, 110px);
font-weight: 900;
color: white;
line-height: 0.93;
margin-bottom: 22px;
}
.hero h1 em { font-style: italic; color: var(–electric); }
.hero-sub {
font-size: 16px;
color: rgba(255,255,255,0.72);
line-height: 1.65;
max-width: 520px;
margin-bottom: 36px;
}
.hero-stats { display: flex; gap: 32px; flex-wrap: wrap; }
.stat { color: white; }
.stat-num { font-family: ‘Fraunces’, serif; font-size: 28px; font-weight: 700; color: var(–electric); display: block; }
.stat-label { font-size: 12px; color: rgba(255,255,255,0.55); letter-spacing: 0.5px; }

/* STICKY NAV */
.sticky-nav {
position: sticky; top: 0; z-index: 100;
background: rgba(4,24,48,0.97);
backdrop-filter: blur(16px);
-webkit-backdrop-filter: blur(16px);
border-bottom: 1px solid rgba(0,200,255,0.14);
padding: 12px 20px 14px;
}
.nav-label {
display: block;
font-size: 9px; font-weight: 600;
letter-spacing: 3px; text-transform: uppercase;
color: rgba(0,200,255,0.45);
margin-bottom: 10px;
}
.nav-chips { display: flex; gap: 8px; overflow-x: auto; scrollbar-width: none; }
.nav-chips::-webkit-scrollbar { display: none; }
.nav-btn {
flex-shrink: 0;
display: inline-flex; align-items: center; gap: 6px;
padding: 8px 16px; border-radius: 100px;
font-family: ‘DM Sans’, sans-serif;
font-size: 13px; font-weight: 500;
cursor: pointer;
border: 1.5px solid rgba(0,200,255,0.22);
background: transparent;
color: rgba(255,255,255,0.58);
transition: all 0.22s cubic-bezier(0.34,1.56,0.64,1);
white-space: nowrap;
}
.nav-btn:hover { border-color: var(–electric); color: var(–electric); transform: translateY(-2px); background: rgba(0,200,255,0.07); }
.nav-btn.active { background: var(–electric); border-color: var(–electric); color: var(–navy); font-weight: 600; transform: translateY(-2px); box-shadow: 0 4px 18px rgba(0,200,255,0.38); }

/* MAIN */
.main { max-width: 1140px; margin: 0 auto; padding: 56px 20px 100px; }

/* DESTINATION CARD — no photo, colour-coded top bar instead */
.dest-card {
background: var(–white);
border-radius: 12px;
overflow: hidden;
box-shadow: 0 4px 28px rgba(6,50,100,0.10);
margin-bottom: 32px;
border: 1px solid var(–border);
transition: box-shadow 0.3s, transform 0.3s;
}
.dest-card:hover { box-shadow: 0 10px 50px rgba(0,200,255,0.15); transform: translateY(-2px); }

/* Colour accent bar replaces image */
.card-accent {
height: 8px;
}
.accent-nature  { background: linear-gradient(90deg, #0d5fa3, #00c8ff); }
.accent-coast   { background: linear-gradient(90deg, #0891b2, #06b6d4); }
.accent-culture { background: linear-gradient(90deg, #6d3fa8, #9b59d0); }
.accent-ruins   { background: linear-gradient(90deg, #7a4a1e, #c07840); }
.accent-food    { background: linear-gradient(90deg, #c94010, #fb7340); }
.accent-coffee  { background: linear-gradient(90deg, #3d2007, #7c4a18); }

/* Card header (title area, no image) */
.card-header {
padding: 20px 28px 16px;
border-bottom: 1px solid var(–border);
display: flex; align-items: flex-start; justify-content: space-between; gap: 16px; flex-wrap: wrap;
}
.card-header-left {}
.card-tag {
display: inline-block;
font-size: 10px; font-weight: 600;
letter-spacing: 2.5px; text-transform: uppercase;
padding: 3px 10px; border-radius: 2px;
margin-bottom: 8px; color: white;
}
.tag-nature  { background: var(–t-nature); }
.tag-coast   { background: var(–t-coast); }
.tag-culture { background: var(–t-culture); }
.tag-ruins   { background: var(–t-ruins); }
.tag-food    { background: var(–t-food); }
.tag-coffee  { background: var(–t-coffee); }

.card-title {
font-family: ‘Fraunces’, serif;
font-size: clamp(20px, 3vw, 28px);
font-weight: 700;
color: var(–text);
line-height: 1.15;
margin-bottom: 4px;
}
.card-dist { font-size: 12px; color: var(–muted); }

/* Rating right side */
.card-header-right { display: flex; flex-direction: column; align-items: flex-end; gap: 6px; flex-shrink: 0; }
.stars-display { color: var(–gold); font-size: 14px; letter-spacing: 1px; }
.rating-num { font-size: 14px; font-weight: 600; color: var(–text); }
.rating-source { font-size: 11px; color: var(–muted); }

/* Social links row */
.social-links { display: flex; gap: 8px; flex-wrap: wrap; padding: 12px 28px; border-bottom: 1px solid var(–border); background: var(–sky); }
.ig-link {
display: inline-flex; align-items: center; gap: 5px;
font-size: 12px; font-weight: 500; color: white;
background: linear-gradient(135deg,#f09433,#e6683c,#dc2743,#cc2366,#bc1888);
padding: 5px 12px; border-radius: 100px; transition: opacity 0.2s;
}
.ig-link:hover { opacity: 0.85; }
.phone-link, .map-pill {
display: inline-flex; align-items: center; gap: 5px;
font-size: 12px; font-weight: 500;
color: var(–blue-mid);
border: 1px solid rgba(13,95,163,0.3);
padding: 5px 12px; border-radius: 100px; transition: all 0.2s;
}
.phone-link:hover, .map-pill:hover { background: var(–blue-mid); color: white; }

/* Card body */
.card-body { padding: 22px 28px; }
.card-desc-text { font-size: 14.5px; color: var(–muted); line-height: 1.72; margin-bottom: 20px; }

.quote-box {
display: flex; gap: 14px;
background: var(–sky);
border-left: 3px solid var(–electric);
border-radius: 0 8px 8px 0;
padding: 15px 18px; margin-bottom: 20px;
}
.quote-mark { font-family: ‘Fraunces’, serif; font-size: 42px; font-weight: 900; color: var(–electric); opacity: 0.75; line-height: 0.8; flex-shrink: 0; margin-top: 4px; }
.quote-text { font-size: 13.5px; font-style: italic; color: var(–blue-deep); line-height: 1.65; }
.quote-text cite { display: block; font-size: 11px; font-style: normal; color: var(–muted); margin-top: 7px; font-weight: 500; }

.tip-pill {
background: #e6f8f0; border: 1px solid #a8d8bc;
border-radius: 8px; padding: 12px 16px;
font-size: 13px; color: #1a5c38; line-height: 1.6; margin-bottom: 20px;
}
.tip-pill strong { font-weight: 600; }

.places-label {
font-size: 10px; font-weight: 600;
letter-spacing: 3px; text-transform: uppercase;
color: var(–muted); margin-bottom: 12px;
padding-bottom: 8px; border-bottom: 1px solid var(–border);
}
.sub-title { font-size: 11px; font-weight: 600; letter-spacing: 2px; text-transform: uppercase; color: var(–coral); margin: 16px 0 10px; }
.places-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px,1fr)); gap: 8px; margin-bottom: 8px; }
.place-btn {
display: flex; align-items: flex-start; gap: 10px;
padding: 11px 13px; background: var(–off);
border-radius: 8px; color: var(–text);
border: 1px solid transparent; transition: all 0.2s;
}
.place-btn:hover { background: white; border-color: rgba(0,200,255,0.4); box-shadow: 0 2px 12px rgba(0,200,255,0.1); transform: translateX(3px); }
.place-pin { font-size: 16px; flex-shrink: 0; margin-top: 1px; }
.place-info { flex: 1; min-width: 0; }
.place-name { font-size: 13px; font-weight: 600; display: block; margin-bottom: 2px; }
.place-note { font-size: 11.5px; color: var(–muted); }

.fillings { display: flex; flex-wrap: wrap; gap: 8px; margin: 12px 0; }
.filling { background: var(–blue-deep); color: var(–sky); padding: 7px 14px; border-radius: 100px; font-size: 12.5px; }
.pupusa-note { font-size: 13px; color: var(–muted); line-height: 1.65; font-style: italic; margin-top: 12px; }

/* AIRBNB CTA */
.airbnb-cta {
position: relative; border-radius: 16px;
padding: 52px 40px; text-align: center;
margin: 40px 0 0; overflow: hidden;
background: linear-gradient(135deg, var(–navy) 0%, var(–blue-deep) 55%, #020c1a 100%);
border: 1px solid rgba(0,200,255,0.18);
}
.airbnb-cta::before {
content: ‘’; position: absolute; inset: 0;
background: radial-gradient(circle at 25% 50%, rgba(0,200,255,0.13) 0%, transparent 52%),
radial-gradient(circle at 75% 50%, rgba(13,95,163,0.15) 0%, transparent 52%);
pointer-events: none;
}
.airbnb-cta-inner { position: relative; }
.airbnb-cta h3 { font-family: ‘Fraunces’, serif; font-size: clamp(24px,4vw,36px); font-weight: 700; color: white; margin-bottom: 14px; }
.airbnb-cta h3 span { color: var(–electric); }
.airbnb-cta p { font-size: 15px; color: rgba(255,255,255,0.62); line-height: 1.65; max-width: 500px; margin: 0 auto 28px; }
.airbnb-btn {
display: inline-flex; align-items: center; gap: 10px;
background: var(–airbnb); color: white;
font-family: ‘DM Sans’, sans-serif; font-weight: 600; font-size: 15px;
padding: 14px 32px; border-radius: 8px; transition: all 0.22s;
box-shadow: 0 4px 20px rgba(255,90,95,0.4);
}
.airbnb-btn:hover { background: #e54347; transform: translateY(-2px); box-shadow: 0 8px 28px rgba(255,90,95,0.5); }

footer {
background: var(–navy); border-top: 1px solid rgba(0,200,255,0.1);
color: rgba(255,255,255,0.42); text-align: center;
padding: 32px 20px; font-size: 12.5px;
}
footer strong { color: var(–electric); }
footer a { color: rgba(255,255,255,0.5); }
footer a:hover { color: var(–electric); }

/* RESPONSIVE */
@media (max-width: 768px) {
.hero { height: 80vh; min-height: 500px; }
.hero h1 { font-size: clamp(42px,9vw,68px); }
.hero-sub { font-size: 15px; }
.hero-stats { gap: 20px; }
.main { padding: 36px 16px 80px; }
.card-header { padding: 16px 20px 14px; }
.social-links { padding: 10px 20px; }
.card-body { padding: 18px 20px; }
.places-grid { grid-template-columns: repeat(auto-fill, minmax(200px,1fr)); }
.airbnb-cta { padding: 38px 24px; }
}
@media (max-width: 480px) {
.top-strip { font-size: 12px; padding: 10px 14px; }
.hero { height: 88vh; min-height: 460px; }
.hero-content { padding: 0 5vw 7vh; }
.hero h1 { font-size: clamp(38px,11vw,54px); margin-bottom: 16px; }
.hero-badge { font-size: 9px; padding: 5px 12px; margin-bottom: 16px; }
.hero-sub { font-size: 14px; margin-bottom: 20px; }
.hero-stats { gap: 16px; }
.stat-num { font-size: 22px; }
.sticky-nav { padding: 9px 12px 11px; }
.nav-btn { padding: 7px 12px; font-size: 11.5px; }
.main { padding: 24px 12px 60px; }
.dest-card { margin-bottom: 20px; }
.card-header { flex-direction: column; gap: 10px; padding: 14px 16px; }
.card-header-right { align-items: flex-start; flex-direction: row; gap: 12px; }
.social-links { padding: 10px 16px; gap: 6px; }
.ig-link, .map-pill, .phone-link { font-size: 11px; padding: 4px 10px; }
.card-body { padding: 14px 16px; }
.card-desc-text { font-size: 13.5px; }
.quote-box { padding: 11px 13px; gap: 10px; }
.quote-mark { font-size: 34px; }
.quote-text { font-size: 13px; }
.places-grid { grid-template-columns: 1fr; }
.airbnb-cta { padding: 30px 18px; border-radius: 12px; }
.airbnb-btn { font-size: 14px; padding: 12px 22px; }
}
@media (min-width: 1280px) {
.main { padding: 64px 24px 120px; }
}
</style>

</head>
<body>

<!-- TOP STRIP -->

<div class="top-strip">
  🏡 Staying in El Salvador? <a href="https://www.airbnb.com/rooms/1368869865652665893?unique_share_id=fe15e0db-4954-4425-9750-96ea85ea633e&viralityEntryPoint=1&s=76" target="_blank">Book a Room with Sam</a> — a local host who knows every corner of this country.
</div>

<!-- HERO with inline SVG illustration -->

<div class="hero">
  <svg class="hero-illustration" viewBox="0 0 1440 580" preserveAspectRatio="xMidYMax slice" xmlns="http://www.w3.org/2000/svg">
    <!-- Sky gradient -->
    <defs>
      <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stop-color="#020e1c"/>
        <stop offset="60%" stop-color="#041e3a"/>
        <stop offset="100%" stop-color="#063260"/>
      </linearGradient>
      <linearGradient id="sunGlow" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stop-color="#ffb830" stop-opacity="0.9"/>
        <stop offset="100%" stop-color="#ff6b35" stop-opacity="0"/>
      </linearGradient>
      <linearGradient id="ocean" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stop-color="#0a4a8a"/>
        <stop offset="100%" stop-color="#041830"/>
      </linearGradient>
      <linearGradient id="volcano1" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stop-color="#1a3a5c"/>
        <stop offset="100%" stop-color="#0a2040"/>
      </linearGradient>
      <linearGradient id="volcano2" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stop-color="#0d2e4a"/>
        <stop offset="100%" stop-color="#062035"/>
      </linearGradient>
      <radialGradient id="sunCircle" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stop-color="#ffdd80" stop-opacity="1"/>
        <stop offset="60%" stop-color="#ffb030" stop-opacity="0.7"/>
        <stop offset="100%" stop-color="#ff8020" stop-opacity="0"/>
      </radialGradient>
      <filter id="blur2">
        <feGaussianBlur stdDeviation="2"/>
      </filter>
    </defs>

```
<!-- Ocean -->
<rect x="0" y="340" width="1440" height="240" fill="url(#ocean)"/>

<!-- Sun glow -->
<ellipse cx="1100" cy="290" rx="180" ry="160" fill="url(#sunCircle)" opacity="0.5"/>
<!-- Sun disc -->
<circle cx="1100" cy="295" r="48" fill="#ffd060" opacity="0.95"/>
<circle cx="1100" cy="295" r="38" fill="#ffe880" opacity="0.9"/>

<!-- Sun reflection on water -->
<ellipse cx="1100" cy="395" rx="60" ry="12" fill="#ffc040" opacity="0.25"/>
<rect x="1085" y="395" width="30" height="80" fill="url(#sunGlow)" opacity="0.18"/>

<!-- Back volcanoes (distant, hazy) -->
<polygon points="600,340 720,130 840,340" fill="#0d2e4a" opacity="0.7"/>
<polygon points="750,340 850,160 950,340" fill="#0a2840" opacity="0.8"/>
<!-- Volcano smoke wisps -->
<ellipse cx="720" cy="125" rx="12" ry="8" fill="#1a3a5c" opacity="0.6"/>
<ellipse cx="716" cy="110" rx="9" ry="7" fill="#1a3a5c" opacity="0.4"/>
<ellipse cx="712" cy="97" rx="7" ry="6" fill="#1a3a5c" opacity="0.25"/>

<!-- Foreground volcano left -->
<polygon points="-20,580 150,220 320,580" fill="url(#volcano1)"/>
<!-- lava glow at peak -->
<circle cx="150" cy="222" r="6" fill="#ff4400" opacity="0.7"/>
<ellipse cx="150" cy="222" rx="16" ry="8" fill="#ff6600" opacity="0.3"/>

<!-- Foreground mountain right -->
<polygon points="1200,580 1350,280 1500,580" fill="url(#volcano2)"/>

<!-- Mid hills / jungle treeline -->
<!-- Left jungle -->
<ellipse cx="80" cy="395" rx="90" ry="55" fill="#0a3322" opacity="0.95"/>
<ellipse cx="170" cy="380" rx="80" ry="50" fill="#0c3d28" opacity="0.9"/>
<ellipse cx="50" cy="405" rx="65" ry="45" fill="#082a1c" opacity="0.9"/>
<!-- Right jungle -->
<ellipse cx="1360" cy="390" rx="100" ry="58" fill="#0a3322" opacity="0.95"/>
<ellipse cx="1270" cy="380" rx="85" ry="52" fill="#0c3d28" opacity="0.9"/>
<ellipse cx="1440" cy="400" rx="75" ry="48" fill="#082a1c" opacity="0.9"/>

<!-- Palm trees left -->
<!-- Palm 1 -->
<rect x="248" y="310" width="7" height="80" rx="3" fill="#0d2818" opacity="0.9"/>
<ellipse cx="251" cy="308" rx="28" ry="12" fill="#0e3a1e" transform="rotate(-20,251,308)" opacity="0.9"/>
<ellipse cx="251" cy="308" rx="28" ry="12" fill="#0e3a1e" transform="rotate(20,251,308)" opacity="0.9"/>
<ellipse cx="251" cy="308" rx="26" ry="10" fill="#0e3a1e" transform="rotate(0,251,308)" opacity="0.9"/>
<ellipse cx="251" cy="308" rx="24" ry="10" fill="#0e3a1e" transform="rotate(-40,251,308)" opacity="0.85"/>
<ellipse cx="251" cy="308" rx="24" ry="10" fill="#0e3a1e" transform="rotate(40,251,308)" opacity="0.85"/>
<!-- Palm 2 -->
<rect x="290" y="325" width="6" height="65" rx="3" fill="#0d2818" opacity="0.85"/>
<ellipse cx="293" cy="323" rx="22" ry="9" fill="#0e3a1e" transform="rotate(-15,293,323)" opacity="0.85"/>
<ellipse cx="293" cy="323" rx="22" ry="9" fill="#0e3a1e" transform="rotate(25,293,323)" opacity="0.85"/>
<ellipse cx="293" cy="323" rx="20" ry="9" fill="#0e3a1e" opacity="0.85"/>

<!-- Palm trees right -->
<rect x="1148" y="315" width="7" height="75" rx="3" fill="#0d2818" opacity="0.9"/>
<ellipse cx="1151" cy="313" rx="27" ry="11" fill="#0e3a1e" transform="rotate(18,1151,313)" opacity="0.9"/>
<ellipse cx="1151" cy="313" rx="27" ry="11" fill="#0e3a1e" transform="rotate(-22,1151,313)" opacity="0.9"/>
<ellipse cx="1151" cy="313" rx="25" ry="10" fill="#0e3a1e" opacity="0.9"/>
<ellipse cx="1151" cy="313" rx="23" ry="10" fill="#0e3a1e" transform="rotate(42,1151,313)" opacity="0.85"/>

<!-- Beach / sand strip -->
<path d="M0,390 Q360,370 720,378 Q1080,386 1440,372 L1440,420 Q1080,408 720,416 Q360,424 0,412 Z" fill="#1a3a50" opacity="0.6"/>
<path d="M0,405 Q360,388 720,396 Q1080,404 1440,390 L1440,430 L0,430 Z" fill="#0f2d42" opacity="0.7"/>

<!-- Ocean waves -->
<path d="M0,352 Q80,344 160,352 Q240,360 320,352 Q400,344 480,352 Q560,360 640,352 Q720,344 800,352 Q880,360 960,352 Q1040,344 1120,352 Q1200,360 1280,352 Q1360,344 1440,352 L1440,370 Q1360,362 1280,370 Q1200,378 1120,370 Q1040,362 960,370 Q880,378 800,370 Q720,362 640,370 Q560,378 480,370 Q400,362 320,370 Q240,378 160,370 Q80,362 0,370 Z" fill="#0d4880" opacity="0.5"/>
<path d="M0,368 Q120,358 240,368 Q360,378 480,368 Q600,358 720,368 Q840,378 960,368 Q1080,358 1200,368 Q1320,378 1440,368 L1440,382 Q1320,372 1200,382 Q1080,392 960,382 Q840,372 720,382 Q600,392 480,382 Q360,372 240,382 Q120,392 0,382 Z" fill="#0a3a6a" opacity="0.6"/>

<!-- Surfers! -->
<!-- Surfer 1 - standing on wave -->
<g transform="translate(520,348)">
  <!-- Board -->
  <ellipse cx="0" cy="8" rx="22" ry="4" fill="#00c8ff" opacity="0.9"/>
  <!-- Body -->
  <rect x="-3" y="-18" width="6" height="20" rx="2" fill="#e8d5b0"/>
  <!-- Head -->
  <circle cx="0" cy="-22" r="5" fill="#c8a882"/>
  <!-- Arms out for balance -->
  <line x1="-3" y1="-10" x2="-16" y2="-4" stroke="#e8d5b0" stroke-width="2.5" stroke-linecap="round"/>
  <line x1="3" y1="-10" x2="16" y2="-6" stroke="#e8d5b0" stroke-width="2.5" stroke-linecap="round"/>
  <!-- Shorts -->
  <rect x="-3" y="0" width="6" height="7" rx="1" fill="#0d5fa3"/>
</g>

<!-- Surfer 2 - paddling -->
<g transform="translate(780,362)">
  <ellipse cx="0" cy="4" rx="26" ry="4" fill="#fb7340" opacity="0.85"/>
  <rect x="-8" y="-8" width="18" height="10" rx="3" fill="#c8a882"/>
  <circle cx="8" cy="-12" r="5" fill="#c8a882"/>
  <!-- Paddling arms -->
  <line x1="-8" y1="-2" x2="-22" y2="4" stroke="#c8a882" stroke-width="2.5" stroke-linecap="round"/>
</g>

<!-- Surfer 3 - small distant -->
<g transform="translate(900,356)" opacity="0.65">
  <ellipse cx="0" cy="4" rx="18" ry="3" fill="#fbbf24"/>
  <rect x="-2" y="-12" width="5" height="14" rx="2" fill="#d4b896"/>
  <circle cx="1" cy="-15" r="4" fill="#d4b896"/>
  <line x1="-2" y1="-6" x2="-12" y2="-2" stroke="#d4b896" stroke-width="2" stroke-linecap="round"/>
  <line x1="3" y1="-6" x2="13" y2="-4" stroke="#d4b896" stroke-width="2" stroke-linecap="round"/>
</g>

<!-- Flying birds (silhouettes) -->
<path d="M400,180 Q406,174 412,180" stroke="#8ab4d4" stroke-width="1.5" fill="none" opacity="0.6"/>
<path d="M418,172 Q424,166 430,172" stroke="#8ab4d4" stroke-width="1.5" fill="none" opacity="0.5"/>
<path d="M460,195 Q465,189 470,195" stroke="#8ab4d4" stroke-width="1.5" fill="none" opacity="0.45"/>
<path d="M1000,200 Q1006,194 1012,200" stroke="#8ab4d4" stroke-width="1.5" fill="none" opacity="0.5"/>
<path d="M1020,188 Q1026,182 1032,188" stroke="#8ab4d4" stroke-width="1.5" fill="none" opacity="0.4"/>

<!-- Stars in sky -->
<circle cx="350" cy="60" r="1.2" fill="white" opacity="0.7"/>
<circle cx="420" cy="40" r="1" fill="white" opacity="0.6"/>
<circle cx="500" cy="80" r="1.2" fill="white" opacity="0.5"/>
<circle cx="600" cy="50" r="0.9" fill="white" opacity="0.65"/>
<circle cx="680" cy="30" r="1.1" fill="white" opacity="0.7"/>
<circle cx="800" cy="70" r="1" fill="white" opacity="0.5"/>
<circle cx="880" cy="45" r="1.2" fill="white" opacity="0.6"/>
<circle cx="980" cy="25" r="0.9" fill="white" opacity="0.7"/>

<!-- Horizon glow line -->
<line x1="0" y1="340" x2="1440" y2="340" stroke="#1a6090" stroke-width="1" opacity="0.4"/>
```

  </svg>

  <div class="hero-content">
    <div class="hero-badge">✦ Your Personal Travel Guide</div>
    <h1>El<br>Salvador<br><em>Awaits.</em></h1>
    <p class="hero-sub">Volcanoes, black-sand beaches, ancient ruins, colonial towns, and the world's best pupusas — all within a day's reach of each other.</p>
    <div class="hero-stats">
      <div class="stat"><span class="stat-num">4.1M</span><span class="stat-label">Visitors in 2024</span></div>
      <div class="stat"><span class="stat-num">#1</span><span class="stat-label">Safest in Latin America</span></div>
      <div class="stat"><span class="stat-num">6,124</span><span class="stat-label">km² of adventure</span></div>
    </div>
  </div>
</div>

<!-- STICKY NAV -->

<nav class="sticky-nav">
  <span class="nav-label">Filter destinations</span>
  <div class="nav-chips">
    <button class="nav-btn active" onclick="filterCards('all',this)">🗺 All</button>
    <button class="nav-btn" onclick="filterCards('nature',this)">🌋 Nature</button>
    <button class="nav-btn" onclick="filterCards('coast',this)">🌊 Coast</button>
    <button class="nav-btn" onclick="filterCards('culture',this)">🏛 Culture</button>
    <button class="nav-btn" onclick="filterCards('ruins',this)">🏺 Ruins</button>
    <button class="nav-btn" onclick="filterCards('food',this)">🫓 Food</button>
    <button class="nav-btn" onclick="filterCards('coffee',this)">☕ Coffee</button>
  </div>
</nav>

<main class="main">

<!-- ═══════ SANTA ANA VOLCANO ═══════ -->

<article class="dest-card" data-tags="nature">
  <div class="card-accent accent-nature"></div>
  <div class="card-header">
    <div class="card-header-left">
      <span class="card-tag tag-nature">🌋 Nature</span>
      <h2 class="card-title">Santa Ana Volcano <em style="font-family:Fraunces,serif;font-style:italic;font-weight:300;font-size:0.8em">(Ilamatepeq)</em></h2>
      <div class="card-dist">📍 ~1.5 hrs from San Salvador · El Salvador's highest peak at 2,381 m</div>
    </div>
    <div class="card-header-right">
      <span class="stars-display">★★★★★</span>
      <span class="rating-num">4.8 <span class="rating-source">· TripAdvisor 2024</span></span>
    </div>
  </div>
  <div class="social-links">
    <a href="https://www.instagram.com/explore/tags/santaanavolcano/" target="_blank" class="ig-link">📸 Instagram</a>
    <a href="https://maps.google.com/?q=Santa+Ana+Volcano+El+Salvador" target="_blank" class="map-pill">📍 Google Maps</a>
    <a href="https://waze.com/ul?q=Santa+Ana+Volcano+El+Salvador" target="_blank" class="map-pill">🔵 Waze</a>
  </div>
  <div class="card-body">
    <p class="card-desc-text">El Salvador's most iconic hike. Reach the summit and peer into a breathtaking turquoise-green crater lake surrounded by volcanic rock. Often combined with nearby Cerro Verde National Park and Izalco — the "Lighthouse of the Pacific."</p>
    <div class="quote-box">
      <div class="quote-mark">"</div>
      <div class="quote-text">One of the most beautiful hikes I've ever done. The crater lake color is surreal — photos don't do it justice. Go early to beat the heat and crowds.
        <cite>— TripAdvisor verified traveler, 2024</cite>
      </div>
    </div>
    <div class="tip-pill"><strong>💡 Tip:</strong> Guided groups leave 9:30–11am (~$3/person). A guide is required and supports local families. Combine with Lake Coatepeque for a stunning full day.</div>
    <div class="places-label">Where to Eat Nearby</div>
    <div class="places-grid">
      <a href="https://maps.google.com/?q=Restaurante+Casa+1800+Cerro+Verde" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Restaurante Casa 1800</span><span class="place-note">Volcano & lake views · Cerro Verde</span></span></a>
      <a href="https://maps.google.com/?q=Cafe+Albania+Apaneca" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Café Albania</span><span class="place-note">Famous Rainbow Slide · Apaneca</span></span></a>
      <a href="https://maps.google.com/?q=Entre+Nubes+Cafe+El+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Entre Nubes Café</span><span class="place-note">Great coffee & scenic views</span></span></a>
    </div>
  </div>
</article>

<!-- ═══════ SUCHITOTO ═══════ -->

<article class="dest-card" data-tags="nature culture">
  <div class="card-accent accent-culture"></div>
  <div class="card-header">
    <div class="card-header-left">
      <span class="card-tag tag-culture">🏘️ Colonial Town</span>
      <h2 class="card-title">Suchitoto</h2>
      <div class="card-dist">📍 ~1.5 hrs from San Salvador · El Salvador's most beautiful town</div>
    </div>
    <div class="card-header-right">
      <span class="stars-display">★★★★★</span>
      <span class="rating-num">4.9 <span class="rating-source">· TripAdvisor Top Rated</span></span>
    </div>
  </div>
  <div class="social-links">
    <a href="https://www.instagram.com/explore/tags/suchitoto/" target="_blank" class="ig-link">📸 #suchitoto</a>
    <a href="https://www.suchitoto.travel" target="_blank" class="phone-link">🌐 Website</a>
    <a href="https://maps.google.com/?q=Suchitoto+El+Salvador" target="_blank" class="map-pill">📍 Google Maps</a>
    <a href="https://waze.com/ul?q=Suchitoto+El+Salvador" target="_blank" class="map-pill">🔵 Waze</a>
  </div>
  <div class="card-body">
    <p class="card-desc-text">El Salvador's most beloved colonial town. Perched above Lake Suchitlán, with cobblestone streets, whitewashed buildings, indigo art workshops, and views that turn gold at sunset. A true hidden gem now gaining the recognition it deserves.</p>
    <div class="quote-box">
      <div class="quote-mark">"</div>
      <div class="quote-text">Suchitoto took me back in time — cobblestone streets, an 18th-century church, friendly locals. The view of the lake may be the best restaurant view I've ever had in my life.
        <cite>— TripAdvisor verified traveler, 2024</cite>
      </div>
    </div>
    <div class="tip-pill"><strong>💡 Don't miss:</strong> Los Tercios Waterfall (hexagonal basalt rocks), Lake Suchitlán sunset boat tours, and the Arte Añil indigo workshop.</div>
    <div class="places-label">Where to Eat & Explore</div>
    <div class="places-grid">
      <a href="https://maps.google.com/?q=Casa+1800+Suchitoto" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Casa 1800 Suchitoto</span><span class="place-note">Iconic lake views · viral restaurant</span></span></a>
      <a href="https://maps.google.com/?q=Donde+Polo+Suchitoto" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Donde Polo</span><span class="place-note">Local favorite · central park</span></span></a>
      <a href="https://maps.google.com/?q=Puerto+San+Juan+Suchitoto" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Puerto San Juan</span><span class="place-note">Waterfront dining at the lake port</span></span></a>
      <a href="https://maps.google.com/?q=Los+Tercios+Waterfall+Suchitoto" target="_blank" class="place-btn"><span class="place-pin">🌊</span><span class="place-info"><span class="place-name">Los Tercios Waterfall</span><span class="place-note">Hexagonal basalt rocks · unmissable</span></span></a>
    </div>
  </div>
</article>

<!-- ═══════ SURF CITY ═══════ -->

<article class="dest-card" data-tags="coast">
  <div class="card-accent accent-coast"></div>
  <div class="card-header">
    <div class="card-header-left">
      <span class="card-tag tag-coast">🌊 Coast & Surf</span>
      <h2 class="card-title">Surf City <em style="font-family:Fraunces,serif;font-style:italic;font-weight:300;font-size:0.8em">— El Tunco & El Zonte</em></h2>
      <div class="card-dist">📍 ~45 min from San Salvador · Black-sand beaches</div>
    </div>
    <div class="card-header-right">
      <span class="stars-display">★★★★★</span>
      <span class="rating-num">4.7 <span class="rating-source">· TripAdvisor 2024</span></span>
    </div>
  </div>
  <div class="social-links">
    <a href="https://www.instagram.com/explore/tags/eltunco/" target="_blank" class="ig-link">📸 #eltunco</a>
    <a href="https://www.instagram.com/explore/tags/elzonte/" target="_blank" class="ig-link">📸 #elzonte</a>
    <a href="https://www.surfcity.gob.sv" target="_blank" class="phone-link">🌐 Surf City</a>
    <a href="https://maps.google.com/?q=El+Tunco+El+Salvador" target="_blank" class="map-pill">📍 Maps</a>
  </div>
  <div class="card-body">
    <p class="card-desc-text">El Salvador's surf mecca. World-class waves, black-sand beaches, beachfront bars, and legendary Pacific sunsets. El Tunco buzzes with energy and nightlife; El Zonte is quieter, soulful, beloved by digital nomads. Featured by the New York Times as a top 2024 destination.</p>
    <div class="quote-box">
      <div class="quote-mark">"</div>
      <div class="quote-text">Sunset hour in El Tunco is pure magic. The waves were huge when we visited — even as a novice it was thrilling. The nightlife is better than you'd expect for such a tiny town.
        <cite>— Travel blogger, 2024</cite>
      </div>
    </div>
    <div class="tip-pill"><strong>💡 Tip:</strong> Playa San Blas & Playa de Shalpa have calmer water for swimming. Taminique Waterfalls make a great half-day add-on — only 25 min away.</div>
    <div class="places-label">Where to Eat & Drink</div>
    <div class="places-grid">
      <a href="https://maps.google.com/?q=Puerto+de+La+Libertad+Malecon" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Puerto de La Libertad (Malecón)</span><span class="place-note">Seafood & local flavors</span></span></a>
      <a href="https://maps.google.com/?q=Chepe+Aleta+Palmarcito" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Chepe Aleta</span><span class="place-note">Great seafood · Palmarcito</span></span></a>
      <a href="https://maps.google.com/?q=Beto%27s+Restaurant+El+Tunco" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Beto's Restaurant</span><span class="place-note">Beachfront seafood · ocean views</span></span></a>
      <a href="https://maps.google.com/?q=Cadejo+Brewing+El+Tunco" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Cadejo Brewing Co.</span><span class="place-note">Craft beer & burgers</span></span></a>
      <a href="https://maps.google.com/?q=Captain+Cook+El+Tunco" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Captain Cook</span><span class="place-note">Ceviche & seafood</span></span></a>
      <a href="https://maps.google.com/?q=Restaurante+Erika+El+Tunco" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Restaurante Erika</span><span class="place-note">Classic Salvadoran seafood</span></span></a>
      <a href="https://maps.google.com/?q=Canegue+El+Zonte" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Canegüe Café</span><span class="place-note">Brunch Thu–Sun · El Zonte</span></span></a>
      <a href="https://maps.google.com/?q=Palo+Verde+El+Zonte" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Palo Verde</span><span class="place-note">Sustainable hotel & restaurant</span></span></a>
      <a href="https://maps.google.com/?q=Pupuseria+La+Guanaquita+El+Tunco" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Pupusería La Guanaquita</span><span class="place-note">Best pupusas in El Tunco</span></span></a>
    </div>
  </div>
</article>

<!-- ═══════ LAKE COATEPEQUE ═══════ -->

<article class="dest-card" data-tags="nature">
  <div class="card-accent accent-nature"></div>
  <div class="card-header">
    <div class="card-header-left">
      <span class="card-tag tag-nature">🌄 Volcanic Lake</span>
      <h2 class="card-title">Lake Coatepeque</h2>
      <div class="card-dist">📍 ~1.5 hrs from San Salvador</div>
    </div>
    <div class="card-header-right">
      <span class="stars-display">★★★★★</span>
      <span class="rating-num">4.8 <span class="rating-source">· TripAdvisor 2024</span></span>
    </div>
  </div>
  <div class="social-links">
    <a href="https://www.instagram.com/explore/tags/lagocoatepeque/" target="_blank" class="ig-link">📸 #lagocoatepeque</a>
    <a href="https://maps.google.com/?q=Lake+Coatepeque+El+Salvador" target="_blank" class="map-pill">📍 Google Maps</a>
    <a href="https://waze.com/ul?q=Lago+Coatepeque+El+Salvador" target="_blank" class="map-pill">🔵 Waze</a>
  </div>
  <div class="card-body">
    <p class="card-desc-text">A spectacular volcanic crater lake with impossibly blue waters surrounded by green hills and hillside restaurants with panoramic views. Perfect for swimming, jet skiing, kayaking, and long lazy lunches. Recently restored — better than ever.</p>
    <div class="quote-box">
      <div class="quote-mark">"</div>
      <div class="quote-text">Such a spectacular lake. The entire time I kept thinking I needed to come back with a group and spend the night — it was absolutely breathtaking.
        <cite>— TripAdvisor verified traveler, 2024</cite>
      </div>
    </div>
    <div class="places-label">Where to Eat</div>
    <div class="places-grid">
      <a href="https://maps.google.com/?q=Captain+Morgan+Hostel+Coatepeque" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Captain Morgan Hostel & Restaurant</span><span class="place-note">Very popular · great views</span></span></a>
      <a href="https://maps.google.com/?q=La+Pampa+Argentina+Coatepeque" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">La Pampa Argentina</span><span class="place-note">Hilltop steakhouse · stunning panorama</span></span></a>
      <a href="https://maps.google.com/?q=Restaurante+Vista+del+Lago+Coatepeque" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Restaurante Vista del Lago</span><span class="place-note">Classic Salvadoran food</span></span></a>
      <a href="https://maps.google.com/?q=Cardedeu+Residence+Coatepeque" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Cardedeu Residence & Restaurant</span><span class="place-note">Modern · incredible scenery</span></span></a>
      <a href="https://maps.google.com/?q=Restaurante+Las+Palmeras+Coatepeque" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Restaurante Las Palmeras</span><span class="place-note">Great base for boat tours</span></span></a>
    </div>
  </div>
</article>

<!-- ═══════ RUTA DE LAS FLORES ═══════ -->

<article class="dest-card" data-tags="nature culture">
  <div class="card-accent accent-nature"></div>
  <div class="card-header">
    <div class="card-header-left">
      <span class="card-tag tag-nature">🌸 Scenic Route</span>
      <h2 class="card-title">Ruta de las Flores</h2>
      <div class="card-dist">📍 Ataco · Juayúa · Apaneca · ~2 hrs from San Salvador</div>
    </div>
    <div class="card-header-right">
      <span class="stars-display">★★★★★</span>
      <span class="rating-num">4.9 <span class="rating-source">· TripAdvisor Top Rated</span></span>
    </div>
  </div>
  <div class="social-links">
    <a href="https://www.instagram.com/explore/tags/rutadelasflores/" target="_blank" class="ig-link">📸 #rutadelasflores</a>
    <a href="https://www.instagram.com/explore/tags/ataco/" target="_blank" class="ig-link">📸 #ataco</a>
    <a href="https://maps.google.com/?q=Ruta+de+las+Flores+El+Salvador" target="_blank" class="map-pill">📍 Google Maps</a>
  </div>
  <div class="card-body">
    <p class="card-desc-text">A winding mountain road through charming towns: Ataco, Juayúa, Nahuizalco, and Apaneca. Coffee farms, colorful murals, artisan markets, hidden waterfalls, and weekend food festivals. Juayúa's Sunday Feria Gastronómica is a bucket-list experience.</p>
    <div class="quote-box">
      <div class="quote-mark">"</div>
      <div class="quote-text">Juayúa on a Sunday is pure joy. A food festival in the main square, live music, locals dancing until sundown. The coffee from a local farm — the best I've ever had.
        <cite>— Travel blogger, 2024</cite>
      </div>
    </div>
    <div class="tip-pill"><strong>💡 Tip:</strong> Plan for a full day and visit on a weekend to catch Juayúa's food festival. Ataco is the most photogenic — go at dusk for the mural lighting.</div>
    <div class="places-label">Where to Eat Along the Route</div>
    <div class="places-grid">
      <a href="https://maps.google.com/?q=Jardin+de+Celeste+Apaneca" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Jardín de Celeste</span><span class="place-note">Garden restaurant · Apaneca</span></span></a>
      <a href="https://maps.google.com/?q=Cafe+Albania+Apaneca" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Café Albania</span><span class="place-note">Famous Rainbow Slide · Apaneca</span></span></a>
      <a href="https://maps.google.com/?q=Restaurante+RR+Juayua" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Restaurante R&R</span><span class="place-note">BBQ meats · Juayúa local favorite</span></span></a>
      <a href="https://maps.google.com/?q=Taquiza+Juayua" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Taquiza Juayúa</span><span class="place-note">Great tacos & casual bites</span></span></a>
      <a href="https://maps.google.com/?q=restaurants+Ataco+El+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Ataco Town Square Cafés</span><span class="place-note">Multiple options · great for lunch</span></span></a>
    </div>
  </div>
</article>

<!-- ═══════ EL IMPOSIBLE ═══════ -->

<article class="dest-card" data-tags="nature">
  <div class="card-accent accent-nature"></div>
  <div class="card-header">
    <div class="card-header-left">
      <span class="card-tag tag-nature">🌿 Adventure</span>
      <h2 class="card-title">El Imposible National Park</h2>
      <div class="card-dist">📍 ~3 hrs from San Salvador · El Salvador's largest park</div>
    </div>
    <div class="card-header-right">
      <span class="stars-display">★★★★☆</span>
      <span class="rating-num">4.5 <span class="rating-source">· TripAdvisor 2024</span></span>
    </div>
  </div>
  <div class="social-links">
    <a href="https://www.instagram.com/explore/tags/elimposiblenationalpark/" target="_blank" class="ig-link">📸 #elimposible</a>
    <a href="https://elsalvador.travel/destination/parque-nacional-el-imposible/en/" target="_blank" class="phone-link">🌐 Website</a>
    <a href="https://maps.google.com/?q=El+Imposible+National+Park+El+Salvador" target="_blank" class="map-pill">📍 Maps</a>
  </div>
  <div class="card-body">
    <p class="card-desc-text">El Salvador's largest and most biodiverse national park — 4,000+ hectares of tropical forest home to pumas, ocelots, 285 bird species, and 5,000+ butterfly species. The "Siete Cascadas" seven-waterfalls hike with river jumps up to 10 meters is one of the best adventures in Central America.</p>
    <div class="quote-box">
      <div class="quote-mark">"</div>
      <div class="quote-text">We were not prepared for jumping into the river from 10 meters — but it was awesome! One of the best experiences of my life, undoubtedly the most amazing in El Salvador.
        <cite>— TripAdvisor verified traveler, 2024</cite>
      </div>
    </div>
    <div class="tip-pill"><strong>💡 Practical:</strong> Entrance ~$6. A local guide is required. 4x4 recommended. Best combined with a night in Ataco on the Ruta de las Flores.</div>
  </div>
</article>

<!-- ═══════ TAZUMAL ═══════ -->

<article class="dest-card" data-tags="ruins culture">
  <div class="card-accent accent-ruins"></div>
  <div class="card-header">
    <div class="card-header-left">
      <span class="card-tag tag-ruins">🔺 Mayan Ruins</span>
      <h2 class="card-title">Tazumal <em style="font-family:Fraunces,serif;font-style:italic;font-weight:300;font-size:0.8em">— Mayan Pyramids</em></h2>
      <div class="card-dist">📍 Chalchuapa · ~1.5 hrs from San Salvador</div>
    </div>
    <div class="card-header-right">
      <span class="stars-display">★★★★☆</span>
      <span class="rating-num">4.3 <span class="rating-source">· TripAdvisor 2024</span></span>
    </div>
  </div>
  <div class="social-links">
    <a href="https://www.instagram.com/explore/tags/tazumal/" target="_blank" class="ig-link">📸 #tazumal</a>
    <a href="https://maps.google.com/?q=Tazumal+Chalchuapa+El+Salvador" target="_blank" class="map-pill">📍 Google Maps</a>
    <a href="https://waze.com/ul?q=Tazumal+El+Salvador" target="_blank" class="map-pill">🔵 Waze</a>
  </div>
  <div class="card-body">
    <p class="card-desc-text">The largest and most impressive Mayan site in El Salvador. Dating back to 350–900 AD, with trade connections to Teotihuacan, Copán, and Chichen Itza. The on-site museum displays jade carvings, ceramics, and a rare Xipe Totec statue.</p>
    <div class="quote-box">
      <div class="quote-mark">"</div>
      <div class="quote-text">WOW — this place was remarkable. Hire one of the onsite guides for the full tour. Among all the ruins near San Salvador, Tazumal was the largest and most astounding.
        <cite>— TripAdvisor verified traveler, 2024</cite>
      </div>
    </div>
    <div class="tip-pill"><strong>💡 Info:</strong> Entrance ~$5 · Open Tue–Sun 9am–4pm (closed Mon). Pair with Joya de Cerén for a full Mayan Route day. Chalchuapa is famous for Yucca con Chicharrón!</div>
  </div>
</article>

<!-- ═══════ HISTORIC CENTER ═══════ -->

<article class="dest-card" data-tags="culture">
  <div class="card-accent accent-culture"></div>
  <div class="card-header">
    <div class="card-header-left">
      <span class="card-tag tag-culture">🏛️ Culture</span>
      <h2 class="card-title">Historic Center <em style="font-family:Fraunces,serif;font-style:italic;font-weight:300;font-size:0.8em">— San Salvador</em></h2>
      <div class="card-dist">📍 City Center · Cathedral, National Palace & more</div>
    </div>
    <div class="card-header-right">
      <span class="stars-display">★★★★☆</span>
      <span class="rating-num">4.4 <span class="rating-source">· TripAdvisor 2025</span></span>
    </div>
  </div>
  <div class="social-links">
    <a href="https://www.instagram.com/explore/tags/sansalvador/" target="_blank" class="ig-link">📸 #sansalvador</a>
    <a href="https://maps.google.com/?q=Historic+Center+San+Salvador" target="_blank" class="map-pill">📍 Google Maps</a>
    <a href="https://waze.com/ul?q=Cathedral+San+Salvador" target="_blank" class="map-pill">🔵 Waze</a>
  </div>
  <div class="card-body">
    <p class="card-desc-text">Recently renovated and increasingly vibrant. Home to the Metropolitan Cathedral, National Palace, and the jaw-dropping Iglesia El Rosario — with its extraordinary stained-glass interior. Don't miss the National Theatre, one of the most beautiful buildings in Central America.</p>
    <div class="quote-box">
      <div class="quote-mark">"</div>
      <div class="quote-text">Excellent vibes, great music, wonderful atmosphere. The Iglesia El Rosario alone is worth the trip downtown — it took my breath away.
        <cite>— TripAdvisor verified traveler, 2025</cite>
      </div>
    </div>
    <div class="places-label">Where to Eat & Drink</div>
    <div class="places-grid">
      <a href="https://maps.google.com/?q=La+Dona+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">La Doña</span><span class="place-note">Great beer & food</span></span></a>
      <a href="https://maps.google.com/?q=CH+Rooftop+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">CH Rooftop</span><span class="place-note">Rooftop bar · city views</span></span></a>
      <a href="https://maps.google.com/?q=Brutto+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Brutto</span><span class="place-note">Trendy city spot</span></span></a>
      <a href="https://maps.google.com/?q=Donde+Mikel+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Donde Mikel</span><span class="place-note">Excellent Spanish tapas</span></span></a>
      <a href="https://maps.google.com/?q=La+Pampa+Argentina+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">La Pampa Argentina</span><span class="place-note">Great steaks</span></span></a>
      <a href="https://maps.google.com/?q=El+Xolo+MUNA+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">El Xolo at MUNA</span><span class="place-note">Haute Salvadoran cuisine · NYT featured</span></span></a>
      <a href="https://maps.google.com/?q=Casa+del+Angel+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Casa del Ángel</span></span></a>
      <a href="https://maps.google.com/?q=Lemurs+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Lemurs</span></span></a>
      <a href="https://maps.google.com/?q=Casa+43+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Casa 43</span></span></a>
      <a href="https://maps.google.com/?q=Beer+Station+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Beer Station</span></span></a>
    </div>
  </div>
</article>

<!-- ═══════ JOYA DE CERÉN ═══════ -->

<article class="dest-card" data-tags="ruins culture">
  <div class="card-accent accent-ruins"></div>
  <div class="card-header">
    <div class="card-header-left">
      <span class="card-tag tag-ruins">🏺 UNESCO Site</span>
      <h2 class="card-title">Joya de Cerén <em style="font-family:Fraunces,serif;font-style:italic;font-weight:300;font-size:0.8em">— Pompeii of the Americas</em></h2>
      <div class="card-dist">📍 ~40 min from San Salvador</div>
    </div>
    <div class="card-header-right">
      <span class="stars-display">★★★★☆</span>
      <span class="rating-num">4.4 <span class="rating-source">· TripAdvisor 2024</span></span>
    </div>
  </div>
  <div class="social-links">
    <a href="https://www.instagram.com/explore/tags/joyaceren/" target="_blank" class="ig-link">📸 #joyaceren</a>
    <a href="https://maps.google.com/?q=Joya+de+Ceren+El+Salvador" target="_blank" class="map-pill">📍 Google Maps</a>
    <a href="https://waze.com/ul?q=Joya+de+Ceren+El+Salvador" target="_blank" class="map-pill">🔵 Waze</a>
  </div>
  <div class="card-body">
    <p class="card-desc-text">A UNESCO World Heritage Site unlike any other. A real farming village buried in volcanic ash around 600 AD — not a royal temple complex. Preserved homes, kitchens, tools, and food give an intimate window into everyday Maya life. Unique in the entire world.</p>
    <div class="quote-box">
      <div class="quote-mark">"</div>
      <div class="quote-text">Similar to Pompeii but showing peasant life, not just the elite — that's what makes it extraordinary. Perfectly preserved, beautifully presented.
        <cite>— TripAdvisor verified traveler, 2024</cite>
      </div>
    </div>
    <div class="tip-pill"><strong>💡 Best combo:</strong> Pair with Tazumal and San Andrés for a full "Mayan Route" day. Many local operators run this circuit.</div>
  </div>
</article>

<!-- ═══════ EL BOQUERÓN ═══════ -->

<article class="dest-card" data-tags="nature">
  <div class="card-accent accent-nature"></div>
  <div class="card-header">
    <div class="card-header-left">
      <span class="card-tag tag-nature">🌋 Volcano</span>
      <h2 class="card-title">El Boquerón National Park</h2>
      <div class="card-dist">📍 30 min from San Salvador · Easy half-day</div>
    </div>
    <div class="card-header-right">
      <span class="stars-display">★★★★☆</span>
      <span class="rating-num">4.5 <span class="rating-source">· TripAdvisor 2025</span></span>
    </div>
  </div>
  <div class="social-links">
    <a href="https://www.instagram.com/explore/tags/elboqueron/" target="_blank" class="ig-link">📸 #elboqueron</a>
    <a href="https://maps.google.com/?q=El+Boqueron+National+Park+El+Salvador" target="_blank" class="map-pill">📍 Google Maps</a>
    <a href="https://waze.com/ul?q=El+Boqueron+El+Salvador" target="_blank" class="map-pill">🔵 Waze</a>
  </div>
  <div class="card-body">
    <p class="card-desc-text">The dramatic crater of the San Salvador volcano — just 30 minutes from downtown. A short, easy walk gives you breathtaking crater views and cool mountain air. The best quick nature escape near the capital, perfect for families or a half-day outing.</p>
    <div class="quote-box">
      <div class="quote-mark">"</div>
      <div class="quote-text">Beautiful National Park! Easy access and great crater views. Highly recommend if you're in San Salvador and want nature without a long drive.
        <cite>— TripAdvisor verified traveler, 2025</cite>
      </div>
    </div>
    <div class="places-label">Where to Eat Nearby</div>
    <div class="places-grid">
      <a href="https://maps.google.com/?q=El+Mirador+de+Don+Pedro+El+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">El Mirador de Don Pedro</span><span class="place-note">Beautiful city views</span></span></a>
      <a href="https://maps.google.com/?q=Las+Brumas+Grill+Cafe+El+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Las Brumas Grill & Café</span><span class="place-note">Great mountain atmosphere</span></span></a>
    </div>
  </div>
</article>

<!-- ═══════ PUPUSAS ═══════ -->

<article class="dest-card" data-tags="food">
  <div class="card-accent accent-food"></div>
  <div class="card-header">
    <div class="card-header-left">
      <span class="card-tag tag-food">🫓 National Dish</span>
      <h2 class="card-title">Best Pupuserías</h2>
      <div class="card-dist">📍 Across El Salvador · Non-negotiable</div>
    </div>
    <div class="card-header-right">
      <span class="stars-display">★★★★★</span>
      <span class="rating-num">5.0 <span class="rating-source">· A Salvadoran Institution</span></span>
    </div>
  </div>
  <div class="social-links">
    <a href="https://www.instagram.com/explore/tags/pupusas/" target="_blank" class="ig-link">📸 #pupusas</a>
    <a href="https://www.instagram.com/explore/tags/elsalvadorfood/" target="_blank" class="ig-link">📸 #elsalvadorfood</a>
  </div>
  <div class="card-body">
    <p class="card-desc-text">Pupusas are El Salvador's soul food — thick handmade corn tortillas stuffed with fillings and cooked on a hot griddle called a comal. Every neighborhood has its own spot, but certain places have achieved legendary status. Trying them is not optional.</p>
    <div class="sub-title">Olocuilta — Famous Pupusa Town Near the Airport</div>
    <div class="places-grid">
      <a href="https://maps.google.com/?q=Pupuseria+Dona+Tere+Olocuilta" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Pupusería Doña Tere</span><span class="place-note">Olocuilta · legendary</span></span></a>
      <a href="https://maps.google.com/?q=Pupuseria+Abigail+Olocuilta" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Pupusería Abigail</span><span class="place-note">Olocuilta · crowd favorite</span></span></a>
    </div>
    <div class="sub-title">In San Salvador</div>
    <div class="places-grid">
      <a href="https://maps.google.com/?q=Tipicos+Margoth+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Típicos Margoth</span><span class="place-note">San Salvador institution</span></span></a>
      <a href="https://maps.google.com/?q=Pupuseria+Suiza+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Pupusería Suiza</span></span></a>
      <a href="https://maps.google.com/?q=Yuqueria+de+Juayua+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Yuquería de Juayúa</span></span></a>
    </div>
    <div class="places-label" style="margin-top:20px;">Classic Fillings to Try</div>
    <div class="fillings">
      <span class="filling">🧀 Cheese</span>
      <span class="filling">🫘 Beans & Cheese</span>
      <span class="filling">🥩 Pork & Cheese (Revuelta)</span>
      <span class="filling">🌿 Loroco & Cheese</span>
    </div>
    <p class="pupusa-note">Always served with curtido (pickled cabbage slaw) and tomato sauce. Most pupuserías are cash only and open evenings only. Best eaten hot, straight off the comal.</p>
  </div>
</article>

<!-- ═══════ COFFEE ═══════ -->

<article class="dest-card" data-tags="coffee food">
  <div class="card-accent accent-coffee"></div>
  <div class="card-header">
    <div class="card-header-left">
      <span class="card-tag tag-coffee">☕ Specialty Coffee</span>
      <h2 class="card-title">Specialty Cafés</h2>
      <div class="card-dist">📍 San Salvador & Beyond · World-class beans</div>
    </div>
    <div class="card-header-right">
      <span class="stars-display">★★★★★</span>
      <span class="rating-num">5.0 <span class="rating-source">· World-Class Ranking</span></span>
    </div>
  </div>
  <div class="social-links">
    <a href="https://www.instagram.com/alquimiacoffee/" target="_blank" class="ig-link">📸 @alquimiacoffee</a>
    <a href="https://www.instagram.com/vivaespresso.sv/" target="_blank" class="ig-link">📸 @vivaespresso.sv</a>
  </div>
  <div class="card-body">
    <p class="card-desc-text">El Salvador's volcanic soil and ideal altitude produce some of the world's finest coffee. Local roasters take it seriously — and it shows in every cup. A single-origin pour-over from a Salvadoran specialty café will ruin you for supermarket coffee forever. Don't skip this.</p>
    <div class="places-label">Recommended Specialty Cafés</div>
    <div class="places-grid">
      <a href="https://maps.google.com/?q=Alquimia+Coffee+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Alquimia Coffee</span><span class="place-note">Most acclaimed specialty lab in El Salvador</span></span></a>
      <a href="https://maps.google.com/?q=Viva+Espresso+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Viva Espresso</span><span class="place-note">Multiple locations · consistently excellent</span></span></a>
      <a href="https://maps.google.com/?q=Carajo+Coffee+Shop+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Carajo Coffee Shop</span><span class="place-note">Artisan roaster</span></span></a>
      <a href="https://maps.google.com/?q=La+Biblioteca+Cafe+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">La Biblioteca Café</span><span class="place-note">Books, coffee, good vibes</span></span></a>
      <a href="https://maps.google.com/?q=Astra+Coffee+San+Salvador" target="_blank" class="place-btn"><span class="place-pin">📍</span><span class="place-info"><span class="place-name">Astra Coffee</span><span class="place-note">Minimalist specialty coffee</span></span></a>
    </div>
  </div>
</article>

<!-- AIRBNB CTA -->

<div class="airbnb-cta">
  <div class="airbnb-cta-inner">
    <h3>Stay with a Local Who<br><span>Knows El Salvador</span></h3>
    <p>Sam is a local host based here in El Salvador — not a faceless rental, but someone who can share tips, answer questions, and help you get the most out of your visit. Cozy, well-located, and comes with real local knowledge.</p>
    <a href="https://www.airbnb.com/rooms/1368869865652665893?unique_share_id=fe15e0db-4954-4425-9750-96ea85ea633e&viralityEntryPoint=1&s=76" target="_blank" class="airbnb-btn">🏡 Book a Room with Sam</a>
  </div>
</div>

</main>

<footer>
  <p>Crafted with care for guests visiting <strong>El Salvador</strong> &nbsp;·&nbsp; The country is small — most destinations are easy day trips from San Salvador.</p>
  <p style="margin-top:10px;font-size:11px;">Questions? Contact your host Sam via <a href="https://www.airbnb.com/rooms/1368869865652665893?unique_share_id=fe15e0db-4954-4425-9750-96ea85ea633e&viralityEntryPoint=1&s=76" target="_blank">Airbnb message</a>.</p>
</footer>

<script>
function filterCards(tag, btn) {
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  document.querySelectorAll('.dest-card').forEach(card => {
    const tags = card.dataset.tags || '';
    card.style.display = (tag === 'all' || tags.includes(tag)) ? '' : 'none';
  });
}
</script>

</body>
</html>
