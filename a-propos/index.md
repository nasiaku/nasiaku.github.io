---
title: À propos
lang: fr
ref: a-propos
---
{::nomarkdown}
<link rel="stylesheet" href="{{ '/assets/cv.css' | relative_url }}">
<section class="tete">
  <div class="g"><h1>CV</h1><p class="noms">Arlequine Nasiaku<br><i>Emma Syberg Koninckx</i></p><small>Itinerant multidisciplinary artist</small></div>
  <div class="axe-t"></div>
  <div class="d"><h1>CV</h1><small>Emma Syberg Koninckx<br>Curriculum Vitae, the other side</small></div>
</section>
<div class="modes" role="group" aria-label="Affichage">
  <button id="m-both" data-m="both" aria-pressed="true">Les deux faces</button>
  <button id="m-s" data-m="s" aria-pressed="false">Sérieux</button>
  <button id="m-j" data-m="j" aria-pressed="false">Joueur</button>
</div>

<style>
.cv{max-width:1240px;margin:0 auto;padding:0 clamp(1rem,4vw,3rem) 4rem}
.paire{display:grid;grid-template-columns:minmax(0,1fr) 3rem minmax(0,1fr);border-top:1px solid color-mix(in srgb,var(--ink) 25%,transparent)}
.carte{display:contents}
.face{padding:1.4rem 0 1.6rem;transition:opacity .4s,color .3s;grid-row:1}
.face.s{grid-column:1}.face.j{grid-column:3}.axe{grid-column:2;grid-row:1}
.face.s{padding-right:1.2rem}
.face.j{padding-left:1.2rem;font-family:var(--mono);font-size:.92rem;line-height:1.65}
.face h2{font:600 1.05rem var(--sans);margin:0 0 .6rem}
.face.s h2{text-align:right}
.face.j h2{font-style:italic;font-weight:500}
.face ul{list-style:none;padding:0;margin:0}
.face li{margin-bottom:.6rem}
.face li b{font-weight:600}
.face li span{display:block;color:var(--gris);font-size:.88rem}
.axe{position:relative;display:flex;justify-content:center}
.axe::before{content:"";position:absolute;top:0;bottom:0;width:1px;background:var(--ink)}
.axe i{position:relative;margin-top:1.7rem;width:.9rem;height:.9rem;background:var(--bg);border:1px solid var(--ink);transform:rotate(45deg);transition:background .3s}
.paire:hover .axe i,.paire:focus-within .axe i{background:var(--rouille);border-color:var(--rouille)}
.paire:hover .face h2,.paire:focus-within .face h2{color:var(--rouille)}
.fantome{opacity:.18;transform:scaleX(-1);font-family:var(--sans);font-size:1rem;user-select:none}
.tourner{display:none}
body.m-s .face.j,body.m-j .face.s{opacity:.12}
body.m-s .axe i{margin-left:0}
.commun{grid-column:1/-1;text-align:center;padding:2.2rem 1rem;border-top:1px solid var(--ink);border-bottom:1px solid var(--ink);margin:0 0 0;position:relative}
.commun blockquote{margin:0 auto 1.4rem;max-width:34rem;font-size:clamp(1.2rem,2.6vw,1.6rem);line-height:1.25}
.commun cite{display:block;font:italic .85rem var(--mono);color:var(--gris);margin-top:.4rem}
.commun p{font-size:.8rem;color:var(--gris);margin:0}
@media(max-width:760px){
  .paire{display:grid;grid-template-columns:1fr;border:0;margin-bottom:1rem;perspective:1200px}
  .axe{display:none}
  .carte{display:grid;transition:transform .7s;transform-style:preserve-3d}
  .face{grid-area:1/1!important;backface-visibility:hidden;-webkit-backface-visibility:hidden;background:var(--card);border:1px solid var(--ink);padding:1.2rem 1.2rem 3.4rem!important;opacity:1!important}
  .face.s h2{text-align:left}
  .face.j{transform:rotateY(180deg)}
  .paire.vu .carte{transform:rotateY(180deg)}
  .tourner{display:block;position:absolute;right:.6rem;bottom:.6rem;min-height:44px;min-width:44px;font:500 .85rem var(--sans);background:var(--bg);color:var(--ink);border:1px solid var(--ink);padding:.4rem .8rem;cursor:pointer;z-index:2}
  .paire{position:relative}
  .fantome{transform:none;opacity:.35}
}
</style>
<main class="cv" id="cv">

<div class="paire"><div class="carte">
  <div class="face s"><h2>Born</h2><p>1994, France</p></div>
  <div class="face j"><h2>Born</h2><p>late November, beginning of the last decade of last century</p></div>
</div><div class="axe"><i></i></div></div>

<div class="paire"><div class="carte">
  <div class="face s"><h2>Based</h2><p>Copenhagen (DK) · Nairobi (KE)<br>Itinerant</p></div>
  <div class="face j"><h2>Location</h2><p>under a cherry tree, on the building site of a four-century-old stone farm rehabilitation, where the road begins, facing the sun rising over a row of snowy rocks hiding Italy and other parts of the world</p><p>alternatively in a 2CV cutting 29 turns on the way to a bigger town</p></div>
</div><div class="axe"><i></i></div></div>

<div class="paire"><div class="carte">
  <div class="face s"><h2>Contact</h2><p>Email and phone on request</p></div>
  <div class="face j"><h2>Address</h2><p>can I not have one? attempt for details below</p>
    <ul><li>house number: heart</li><li>street: rolling makings and flying findings, dead and alive</li><li>code: five digits or more. French/Chinese stones poetry, essay on society's shaping by game, fictional Kenyan history, rhythmical Indian tale about temporary people in Abu Dhabi, Sudanese story of a eunuch, a princess, a sultan, colonizers and rebels between an island and the bush, a Pan African Architecture Biennale exhibition catalogue, a Kenyan version of Troy</li><li>city: any rock on a river</li><li>country: a few silent tools and a digital encyclopedia</li></ul>
    <p><i>Contact:</i> fully present or bare minimum</p></div>
</div><div class="axe"><i></i></div></div>

<div class="paire"><div class="carte">
  <div class="face s"><h2>Profile</h2><p>Weaving atmospheres in various media. Exploration of movement and materiality intertwine. Words and languages nourish the senses and vice versa. Playfulness, cela va de soi.</p></div>
  <div class="face j"><h2>Itinerant artist</h2><p>Nature provides for more wonders</p><p>Cave, tunnel, parking lot, chapel singing</p><p>Stone mating dance</p></div>
</div><div class="axe"><i></i></div></div>

<div class="commun">
  <blockquote>“The work created at Les Gachets Ecolodge (2024) compares to the spirit in Pierre Chareau's Glasshouse (Paris, 1931)”<cite>Jørgen Bech Taxholm, Danish architect and critical thinker</cite></blockquote>
  <blockquote>“The Quarry Route is an hommage to the art of building”<cite>Johnny Svendborg, architect, former chairman of the Danish Association of Architects, on the thesis project with Cecilie Esper</cite></blockquote>
  <p>Sur l'axe : ce que les deux CV disent ensemble</p>
</div>

<div class="paire"><div class="carte">
  <div class="face s"><h2>Education</h2><ul>
    <li><b>Master in Spatial Design</b><span>The Royal Academy – Architecture, Copenhagen (DK), 2019 – 2021</span></li>
    <li><b>Bachelor in Art of Building and Technology</b><span>The Royal Academy (DK), 2014 – 2017</span></li>
    <li><b>Art History</b><span>Université de Grenoble (FR), 2012 – 2014</span></li>
    <li>Newest language discovery: ekphrasis</li></ul></div>
  <div class="face j"><h2>Diplomas</h2><ul>
    <li>French exam: almost failed for turning a bloody revolution into a tale of women searching for beauty and creating some</li>
    <li>Science: tip top, 98.7 % correct answers</li>
    <li>Foreign languages: level as high as teachers could not understand (English, Latin, German)</li>
    <li>Even had an exam in my own mother tongue (passed), proving my ability to belong (partially failed). Integration succeeded from an outside gaze. Are we not all maladjusted, each at our level?</li></ul></div>
</div><div class="axe"><i></i></div></div>

<div class="paire"><div class="carte">
  <div class="face s"><h2>Grants</h2><ul>
    <li>Bornholm Regional Municipality, Art and Culture History Council, 2022</li>
    <li>Dreyers Fond, 2021</li><li>Spirekassen Boligfonden Kuben, 2021</li><li>Richters Legat, 2021</li></ul></div>
  <div class="face j"><h2>Granite levitation</h2><p>Spatially spacious granite levitation in threaded hollowness, in collaboration with sister Cecilie Esper: some grants (this Richter has nothing to do with earthquakes)</p></div>
</div><div class="axe"><i></i></div></div>

<div class="paire"><div class="carte">
  <div class="face s"><h2>Exhibition / performance / built</h2><ul>
    <li><b>Where does it end?</b><span>Maladjusted Art Collective, Nairobi / Copenhagen, 4-hour performance, 2026</span></li>
    <li><b>Three weeks old</b><span>Group exhibition, Save Our Souls Kenya, Kibera Art District, Nairobi, 2026</span></li>
    <li><b>Saison Verte</b><span>Banken Bar (DK), 2026</span></li>
    <li><b>Rebuilding Les Gachets Ecolodge</b><span>Leader, architect, designer and crafter, Les Gachets (FR), 2021 – 2024</span></li>
    <li><b>The Quarry Route</b><span>Travelling exhibition, Bornholm (DK), 2022 – ongoing, with Cecilie Esper</span></li>
    <li><b>Puddle &amp; Rubble</b><span>Kunstnernes Efterårsudstilling, Den Frie, Copenhagen, 2021, with Cecilie Esper</span></li>
    <li><b>The Red Carpet</b><span>Allinge, Bornholm (DK), 2019, with Cecilie Esper</span></li></ul></div>
  <div class="face j fantome" aria-hidden="true"><h2>Exhibition / performance / built</h2><p>Where does it end?</p></div>
</div><div class="axe"><i></i></div></div>

<div class="paire"><div class="carte">
  <div class="face s"><h2>Technique</h2><ul>
    <li><b>Writing, dancing, vocal, mixed media</b><span>Self-invested retreats in Kenya, Netherlands, Portugal, Crete, Lithuania, 2025 – 2026</span></li>
    <li><b>Crafting architect / designer</b><span>Les Gachets (FR), 2021 – 2024: wood, steel, zinc, glass, clay and lime renders</span></li>
    <li><b>Stonemason workshop</b><span>Rønne Quarry (Zurface), Bornholm, 2023</span></li>
    <li><b>Metal and wood workshop</b><span>Danish Art Workshop (SVFK), 2019, 2022</span></li>
    <li><b>Space Oddity Exhibition</b><span>Church of Our Lady, Royal Danish Academy, 2020: ceramics</span></li>
    <li><b>Slow Tech Campus</b><span>Kosovo village, Bulgaria, 2019: earth building</span></li>
    <li><b>Non-gender pavilion</b><span>Roskilde Festival (DK), 2019</span></li>
    <li><b>Design &amp; Make Visiting School</b><span>Architectural Association, Hooke Park (UK), 2018</span></li>
    <li><b>Shou Sugi Ban</b><span>Virserum (SE), 2016: fire as a design and building tool</span></li></ul></div>
  <div class="face j"><h2>Technique</h2><ul>
    <li>Wood: ash tree twigs stacking, marble rollercoaster Kapla structures, cat house of beech bark, miniature furniture from scraps</li>
    <li>Stone: small and big, round and flat, walls and paths, preferably with Papa. With school home mate, granite blocks levitate</li>
    <li>Metal: rusty chains and nails, folding zinc like fabric, needles</li>
    <li>Glass: mold in sand, more bubbles, more holes, less transparency, more light, colored why not?</li>
    <li>Textile: knitting, embroidery, stitching, machine sewing, felting, draping</li>
    <li>Paper: tearing apart and stitching back</li>
    <li>No glue (only from Mutondo tree, Funtumia africana)</li></ul></div>
</div><div class="axe"><i></i></div></div>

<div class="paire"><div class="carte">
  <div class="face s"><h2>Various professional contexts</h2><ul>
    <li><b>Artist assistant, Malene Landgreen</b><span>Colour artist, 2024 – 2026</span></li>
    <li><b>French delicacies seller, Gastronomer</b><span>2024 – 2026</span></li>
    <li><b>Architect partner, c.s.lunde studio</b><span>Copenhagen / Oslo, 2021 – 2022</span></li>
    <li><b>Artist assistant, Astrid Krogh</b><span>Visual artist, 2021</span></li>
    <li><b>Dissing &amp; Weitling architecture</b><span>Copenhagen, 2018 – 2020</span></li>
    <li><b>Kvadrat Textiles</b><span>Finance and invoice department, seasonal 2013 – 2016</span></li></ul></div>
  <div class="face j"><h2>Transportation skills</h2><ul>
    <li>Dead tree trunk riding</li>
    <li>40+ hour bus, no complaining</li>
    <li>Train take me all the way East to Vladivostok, through LT, BY, RU, KZ, UZ, KG, MN, CN, and back to Luanda</li>
    <li>Walking is street dancing</li>
    <li>Consider donkey, camel travel and caravanserai</li>
    <li>Car license waiting to be used, patience</li>
    <li>Flight, yeah it's alright</li></ul></div>
</div><div class="axe"><i></i></div></div>

<div class="paire"><div class="carte">
  <div class="face s"><h2>Tools</h2><ul>
    <li><b>Manual</b><span>Sewing machine, wood and metal power tools, portable circular saw, metal grinder, magnetic drill press, welding (basic), tadelakt, clay rendering, lime paint</span></li>
    <li><b>Digital</b><span>Adobe (Photoshop, InDesign), Rhinoceros 3D</span></li></ul></div>
  <div class="face j"><h2>Uniform</h2><ul>
    <li>a (silk) dress: building, dancing, biking, hiking, digging, a dress is always the most comfortable for movement</li>
    <li>a hat: protection from burning sun on light skin (abolition of sunscreen), a turban sometimes (pirate gypsy veil)</li>
    <li>feet: as free as possible, bare or leather sandals (Hermès-like, you know)</li></ul></div>
</div><div class="axe"><i></i></div></div>

<div class="paire"><div class="carte">
  <div class="face s"><h2>Language</h2><ul>
    <li>French, Danish: mother tongues</li><li>English: fluent</li><li>Norwegian, Swedish: fluent understanding</li></ul></div>
  <div class="face j"><h2>Language</h2><ul>
    <li>french / danish: mother tongue</li><li>english: fluent</li><li>norwegian, swedish: fluent comprehension</li><li>swahili: pole pole kidogo kipepeo</li><li>greek + arabic: in the process, pending</li></ul></div>
</div><div class="axe"><i></i></div></div>

<div class="paire"><div class="carte">
  <div class="face s"><h2>Ongoing work</h2><ul>
    <li><b>The Alchemist's Cube</b><span>Installation / furniture for performing arts, 2018 – in progress</span></li>
    <li><b>Which mask are you wearing today?</b><span>Texts, visual work and musical references, 2026 – in progress</span></li>
    <li><b>Talata Basketball Club × Nordic Kits</b><span>Team jersey design, 2026 – in progress</span></li>
    <li><b>Dress for Therese</b><span>Reclaimed ink-coloured gauze on netting, 2026</span></li></ul></div>
  <div class="face j fantome" aria-hidden="true"><h2>Which mask are you wearing today?</h2></div>
</div><div class="axe"><i></i></div></div>

<div class="paire"><div class="carte">
  <div class="face s"><h2>Publication</h2><ul>
    <li><b>A hidden gem in the Écrins mountains</b><span>M le Monde (FR), March 2025</span></li>
    <li><b>Other plans for Moseløkken Quarry</b><span>TV2 Bornholm (DK), 19 June 2023</span></li>
    <li><b>Pathway system</b><span>Arkitekten (DK), Technique: steel, pp. 84–86, March 2023</span></li></ul></div>
  <div class="face j fantome" aria-hidden="true"><h2>Publication</h2><p>A hidden gem</p></div>
</div><div class="axe"><i></i></div></div>

</main>

<script>
{
  const btns=[...document.querySelectorAll('.modes button')];
  const set=m=>{
    document.body.classList.remove('m-s','m-j');
    if(m!=='both')document.body.classList.add('m-'+m);
    btns.forEach(b=>b.setAttribute('aria-pressed',b.dataset.m===m));
    document.querySelectorAll('.paire').forEach(p=>p.classList.toggle('vu',m==='j'));
  };
  btns.forEach(b=>b.addEventListener('click',()=>set(b.dataset.m)));
  document.querySelectorAll('.paire').forEach(p=>{
    if(!p.querySelector('.face.j'))return;
    const t=document.createElement('button');
    t.className='tourner';t.type='button';t.textContent='Retourner ↺';
    t.addEventListener('click',()=>p.classList.toggle('vu'));
    p.appendChild(t);
  });
}
</script>

{:/}
