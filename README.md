<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Safe Bangla Daily Life</title>
<link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@300;400;500;600;700&family=Tiro+Bangla:ital@0;1&display=swap" rel="stylesheet">
<style>
:root{--green:#00a651;--red:#e8192c;--dark:#0a0f0d;--dark2:#111a14;--card:#141f17;--border:#1e3023;--text:#e8f5ec;--muted:#7aab84;--accent:#00e676;--gold:#ffd600;}
*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{font-family:'Hind Siliguri',sans-serif;background:var(--dark);color:var(--text);overflow-x:hidden;}

/* TICKER */
.ticker-wrap{background:var(--red);overflow:hidden;padding:8px 0;white-space:nowrap;}
.ticker{display:inline-block;animation:tick 40s linear infinite;font-size:.85rem;font-weight:600;}
@keyframes tick{from{transform:translateX(100vw);}to{transform:translateX(-100%);}}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:1000;background:rgba(10,15,13,.96);backdrop-filter:blur(20px);border-bottom:1px solid var(--border);padding:0 2rem;height:64px;display:flex;align-items:center;justify-content:space-between;}
.logo{display:flex;align-items:center;gap:10px;text-decoration:none;}
.flag{width:36px;height:24px;background:#006a4e;border-radius:3px;position:relative;overflow:hidden;}
.flag::after{content:'';position:absolute;width:14px;height:14px;background:#f42a41;border-radius:50%;left:12px;top:5px;}
.logo-t{font-size:1.1rem;font-weight:700;color:var(--accent);line-height:1.1;}
.logo-s{font-size:.65rem;color:var(--muted);}
.nav-links{display:flex;align-items:center;gap:1.4rem;list-style:none;}
.nav-links a{color:var(--muted);text-decoration:none;font-size:.85rem;font-weight:500;transition:color .2s;}
.nav-links a:hover{color:var(--accent);}
.nav-emg{background:var(--red)!important;color:white!important;padding:6px 12px;border-radius:6px;font-weight:700!important;animation:pred 2s infinite;}
@keyframes pred{0%,100%{box-shadow:0 0 0 0 rgba(232,25,44,.5);}50%{box-shadow:0 0 0 8px rgba(232,25,44,0);}}
.srch{flex:1;max-width:360px;margin:0 1.5rem;position:relative;}
.srch input{width:100%;padding:8px 16px 8px 38px;background:var(--card);border:1px solid var(--border);border-radius:24px;color:var(--text);font-family:'Hind Siliguri',sans-serif;font-size:.88rem;outline:none;transition:border-color .2s;}
.srch input:focus{border-color:var(--accent);}
.srch span{position:absolute;left:13px;top:50%;transform:translateY(-50%);color:var(--muted);}

/* HERO */
.hero{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:80px 2rem 4rem;position:relative;overflow:hidden;}
.hbg{position:absolute;inset:0;background:radial-gradient(ellipse 80% 60% at 50% 0%,rgba(0,166,81,.18) 0%,transparent 70%),radial-gradient(ellipse 40% 40% at 80% 80%,rgba(232,25,44,.12) 0%,transparent 60%);}
.hgrid{position:absolute;inset:0;background-image:linear-gradient(var(--border) 1px,transparent 1px),linear-gradient(90deg,var(--border) 1px,transparent 1px);background-size:60px 60px;opacity:.25;mask-image:radial-gradient(ellipse at center,black 30%,transparent 80%);}
.badge{display:inline-flex;align-items:center;gap:6px;background:rgba(0,230,118,.1);border:1px solid rgba(0,230,118,.3);color:var(--accent);padding:6px 14px;border-radius:20px;font-size:.8rem;font-weight:600;margin-bottom:1.5rem;animation:fD .6s ease both;position:relative;}
@keyframes fD{from{opacity:0;transform:translateY(-20px);}to{opacity:1;transform:translateY(0);}}
.hero h1{font-family:'Tiro Bangla',serif;font-size:clamp(2.2rem,5.5vw,4rem);font-weight:700;line-height:1.2;margin-bottom:1rem;animation:fU .8s .1s ease both;position:relative;}
.green{color:var(--accent);}.red-t{color:var(--red);}
@keyframes fU{from{opacity:0;transform:translateY(30px);}to{opacity:1;transform:translateY(0);}}
.hero>p{font-size:1.05rem;color:var(--muted);max-width:560px;line-height:1.75;margin-bottom:2.5rem;animation:fU .8s .2s ease both;position:relative;}
.hbtns{display:flex;gap:1rem;flex-wrap:wrap;justify-content:center;animation:fU .8s .3s ease both;position:relative;}
.stats{display:flex;gap:2rem;justify-content:center;flex-wrap:wrap;margin-top:3rem;animation:fU .8s .4s ease both;position:relative;}
.stat{text-align:center;}
.snum{font-size:1.8rem;font-weight:700;color:var(--accent);}
.slbl{font-size:.78rem;color:var(--muted);margin-top:2px;}
.ssep{border-left:1px solid var(--border);padding-left:2rem;}

/* BUTTONS */
.btn-g{background:var(--green);color:white;padding:13px 24px;border-radius:10px;text-decoration:none;font-weight:700;font-size:.95rem;display:inline-flex;align-items:center;gap:8px;transition:transform .2s,box-shadow .2s;cursor:pointer;border:none;font-family:'Hind Siliguri',sans-serif;}
.btn-g:hover{transform:translateY(-2px);box-shadow:0 8px 24px rgba(0,166,81,.4);}
.btn-r{background:var(--red);color:white;padding:13px 24px;border-radius:10px;text-decoration:none;font-weight:700;font-size:.95rem;display:inline-flex;align-items:center;gap:8px;transition:transform .2s,box-shadow .2s;cursor:pointer;border:none;font-family:'Hind Siliguri',sans-serif;}
.btn-r:hover{transform:translateY(-2px);box-shadow:0 8px 24px rgba(232,25,44,.4);}
.btn-o{background:transparent;color:var(--text);padding:13px 24px;border-radius:10px;text-decoration:none;font-weight:600;font-size:.95rem;border:1px solid var(--border);display:inline-flex;align-items:center;gap:8px;transition:border-color .2s,transform .2s;cursor:pointer;font-family:'Hind Siliguri',sans-serif;}
.btn-o:hover{border-color:var(--accent);transform:translateY(-2px);}

/* SECTION */
.sec{padding:5rem 2rem;max-width:1200px;margin:0 auto;}
.stag{display:inline-block;background:rgba(0,230,118,.08);border:1px solid rgba(0,230,118,.2);color:var(--accent);padding:4px 12px;border-radius:20px;font-size:.75rem;font-weight:600;margin-bottom:1rem;text-transform:uppercase;letter-spacing:1px;}
.stitle{font-family:'Tiro Bangla',serif;font-size:clamp(1.8rem,4vw,2.6rem);font-weight:700;margin-bottom:.5rem;line-height:1.2;}
.sdesc{color:var(--muted);font-size:.95rem;max-width:500px;line-height:1.7;margin-bottom:3rem;}
.divider{height:1px;background:linear-gradient(to right,transparent,var(--border),transparent);}

/* FEATURES */
.fgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(270px,1fr));gap:1.5rem;}
.fcard{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:1.8rem;cursor:pointer;transition:transform .25s,border-color .25s,box-shadow .25s;position:relative;overflow:hidden;}
.fcard::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;background:var(--ca,var(--accent));border-radius:16px 16px 0 0;}
.fcard:hover{transform:translateY(-6px);border-color:rgba(0,230,118,.3);box-shadow:0 20px 40px rgba(0,0,0,.4);}
.ficon{width:52px;height:52px;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:1.6rem;margin-bottom:1rem;background:var(--ib,rgba(0,230,118,.1));}
.fcard h3{font-size:1.1rem;font-weight:700;margin-bottom:.5rem;}
.fcard p{color:var(--muted);font-size:.88rem;line-height:1.6;}
.clink{display:inline-flex;align-items:center;gap:4px;color:var(--accent);font-size:.85rem;font-weight:600;margin-top:1rem;}

/* BLOOD */
.bsec{background:linear-gradient(135deg,rgba(232,25,44,.07) 0%,transparent 60%);border-top:1px solid var(--border);border-bottom:1px solid var(--border);padding:5rem 0;}
.binner{max-width:1200px;margin:0 auto;padding:0 2rem;}
.bgrid{display:grid;grid-template-columns:1fr 1fr;gap:3rem;align-items:start;}
.bgroups{display:grid;grid-template-columns:repeat(4,1fr);gap:.8rem;margin-bottom:1.5rem;}
.bbtn{background:var(--card);border:2px solid var(--border);color:var(--text);padding:12px 8px;border-radius:10px;text-align:center;cursor:pointer;font-family:'Hind Siliguri',sans-serif;font-size:1rem;font-weight:700;transition:all .2s;}
.bbtn:hover,.bbtn.active{background:var(--red);border-color:var(--red);color:white;box-shadow:0 4px 16px rgba(232,25,44,.4);transform:scale(1.05);}
.dlist{display:flex;flex-direction:column;gap:1rem;margin-top:1.5rem;}
.dcard{background:var(--card);border:1px solid var(--border);border-radius:12px;padding:1rem 1.2rem;display:flex;align-items:center;gap:1rem;transition:border-color .2s;flex-wrap:wrap;}
.dcard:hover{border-color:rgba(232,25,44,.4);}
.dav{width:44px;height:44px;border-radius:50%;background:linear-gradient(135deg,var(--red),#ff6b6b);display:flex;align-items:center;justify-content:center;font-weight:700;font-size:.9rem;color:white;flex-shrink:0;}
.dinfo h4{font-size:.92rem;font-weight:600;}
.dinfo p{font-size:.78rem;color:var(--muted);}
.dblood{margin-left:auto;background:var(--red);color:white;padding:4px 10px;border-radius:6px;font-size:.85rem;font-weight:700;}
.dcall{background:rgba(0,230,118,.1);border:1px solid rgba(0,230,118,.2);color:var(--accent);padding:5px 12px;border-radius:6px;font-size:.8rem;font-weight:600;cursor:pointer;text-decoration:none;transition:background .2s;}
.dcall:hover{background:rgba(0,230,118,.2);}

/* EMERGENCY */
.ecat{margin-bottom:3rem;}
.ectitle{font-size:.95rem;font-weight:700;margin-bottom:1rem;padding:7px 16px;display:inline-flex;align-items:center;gap:8px;background:var(--card);border:1px solid var(--border);border-radius:8px;}
.egrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(165px,1fr));gap:1rem;}
.ecard{background:var(--card);border:1px solid var(--border);border-radius:14px;padding:1.3rem .8rem;text-align:center;cursor:pointer;transition:all .25s;text-decoration:none;color:var(--text);display:block;}
.ecard:hover{transform:translateY(-4px);border-color:var(--cb,var(--accent));box-shadow:0 12px 30px rgba(0,0,0,.4);}
.eicon{font-size:2rem;margin-bottom:.6rem;display:block;}
.ecard h3{font-size:.85rem;font-weight:700;margin-bottom:.3rem;}
.enum{font-size:1.15rem;font-weight:700;color:var(--accent);}
.ecard p{font-size:.72rem;color:var(--muted);margin-top:.2rem;}

/* BAZAR */
.bzgrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:1rem;margin-top:2rem;}
.bzcard{background:var(--card);border:1px solid var(--border);border-radius:14px;padding:1.2rem 1rem;text-align:center;transition:all .2s;}
.bzcard:hover{border-color:rgba(0,230,118,.4);transform:translateY(-3px);}
.bzicon{font-size:2rem;margin-bottom:.5rem;}
.bzcard h4{font-size:.85rem;font-weight:600;margin-bottom:.3rem;}
.bzprice{font-size:.82rem;color:var(--accent);font-weight:600;}

/* REGISTER */
.rgrid{display:grid;grid-template-columns:1fr 1fr;gap:3rem;align-items:start;}
.fgrp{display:flex;flex-direction:column;gap:1rem;}
.frow{display:grid;grid-template-columns:1fr 1fr;gap:1rem;}
.fi{background:var(--card);border:1px solid var(--border);border-radius:10px;padding:12px 16px;color:var(--text);font-family:'Hind Siliguri',sans-serif;font-size:.95rem;outline:none;transition:border-color .2s;width:100%;}
.fi:focus{border-color:var(--accent);}
textarea.fi{resize:vertical;min-height:110px;}
.wbox{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:2rem;}
.wbox h3{font-size:1.05rem;margin-bottom:1.2rem;}

/* ABOUT */
.agrid{display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:start;}
.atext p{color:var(--muted);line-height:1.85;margin-bottom:1.1rem;font-size:.93rem;}
.atext h3{font-size:1rem;font-weight:700;margin:1.4rem 0 .7rem;color:var(--accent);}
.alist{list-style:none;display:flex;flex-direction:column;gap:.7rem;}
.alist li{display:flex;align-items:flex-start;gap:10px;font-size:.88rem;color:var(--muted);line-height:1.5;}
.alist li::before{content:'✓';min-width:22px;height:22px;background:rgba(0,230,118,.15);color:var(--accent);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:.72rem;font-weight:700;flex-shrink:0;margin-top:1px;}
.astats{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-top:1rem;}
.asbox{border-radius:12px;padding:1.2rem;text-align:center;}
.asnum{font-size:1.8rem;font-weight:700;}
.aslbl{font-size:.78rem;color:var(--muted);margin-top:3px;}
.tcard{background:var(--card);border:1px solid var(--border);border-radius:14px;padding:1.5rem;display:flex;align-items:center;gap:1rem;margin-top:1.5rem;}
.tav{width:56px;height:56px;border-radius:50%;background:linear-gradient(135deg,var(--green),var(--accent));display:flex;align-items:center;justify-content:center;font-size:1.4rem;flex-shrink:0;}
.tinfo h4{font-size:1rem;font-weight:700;}
.tinfo p{font-size:.82rem;color:var(--muted);}
.tinfo a{color:var(--accent);text-decoration:none;font-size:.9rem;font-weight:600;}

/* CONTACT */
.csec{background:linear-gradient(135deg,rgba(0,166,81,.07) 0%,transparent 60%);border-top:1px solid var(--border);padding:5rem 0;}
.cgrid{display:grid;grid-template-columns:1fr 1fr;gap:3rem;align-items:start;}
.cinfo{display:flex;flex-direction:column;gap:1rem;}
.citem{display:flex;align-items:center;gap:1rem;background:var(--card);border:1px solid var(--border);border-radius:12px;padding:1rem 1.2rem;text-decoration:none;color:var(--text);transition:border-color .2s;}
.citem:hover{border-color:var(--accent);}
.cico{width:42px;height:42px;border-radius:10px;background:rgba(0,230,118,.1);display:flex;align-items:center;justify-content:center;font-size:1.2rem;flex-shrink:0;}
.citem h4{font-size:.8rem;color:var(--muted);margin-bottom:2px;}
.citem p{font-size:.95rem;font-weight:600;}

/* FOOTER */
footer{background:var(--dark2);border-top:1px solid var(--border);padding:2.5rem 2rem;text-align:center;color:var(--muted);font-size:.85rem;}
.flinks{display:flex;justify-content:center;gap:2rem;margin-bottom:1rem;flex-wrap:wrap;}
.flinks a{color:var(--muted);text-decoration:none;transition:color .2s;}
.flinks a:hover{color:var(--accent);}

/* REVEAL */
.rv{opacity:0;transform:translateY(28px);transition:opacity .6s ease,transform .6s ease;}
.rv.vis{opacity:1;transform:none;}

/* RESPONSIVE */
@media(max-width:768px){
  .bgrid,.agrid,.rgrid,.cgrid{grid-template-columns:1fr;gap:2rem;}
  .nav-links{display:none;}
  .srch{max-width:180px;}
  .frow{grid-template-columns:1fr;}
}
</style>
</head>
<body>

<!-- TICKER -->
<div class="ticker-wrap">
  <span class="ticker">🚨 পুলিশ: ৯৯৯ &nbsp;|&nbsp; অ্যাম্বুলেন্স: ১৯৯ &nbsp;|&nbsp; ফায়ার: ১০২ &nbsp;|&nbsp; স্বাস্থ্য: ১৬০০০ &nbsp;|&nbsp; নারী হেল্পলাইন: ১০৯ &nbsp;|&nbsp; শিশু: ১০৯৮ &nbsp;|&nbsp; Safe Bangla: 01796622892 &nbsp;|&nbsp; আপনার পাশে সবসময় 🇧🇩</span>
</div>

<!-- NAV -->
<nav id="nb">
  <a href="#home" class="logo">
    <div class="flag"></div>
    <div><div class="logo-t">Safe Bangla</div><div class="logo-s">Daily Life</div></div>
  </a>
  <div class="srch">
    <span>🔍</span>
    <input type="text" placeholder="রক্ত, অ্যাম্বুলেন্স, বাজার...">
  </div>
  <ul class="nav-links">
    <li><a href="#features">সেবা</a></li>
    <li><a href="#blood">রক্ত ব্যাংক</a></li>
    <li><a href="#emergency">জরুরি</a></li>
    <li><a href="#bazar">বাজার</a></li>
    <li><a href="#register">নিবন্ধন</a></li>
    <li><a href="#about">আমরা</a></li>
    <li><a href="#contact">যোগাযোগ</a></li>
    <li><a href="tel:01796622892" class="nav-emg">🚨 01796622892</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hbg"></div><div class="hgrid"></div>
  <div class="badge">🇧🇩 বাংলাদেশের প্রথম সম্পূর্ণ ডেইলি লাইফ প্ল্যাটফর্ম</div>
  <h1><span class="green">নিরাপদ</span> জীবনের<br>সব সেবা <span class="red-t">একটি</span> জায়গায়</h1>
  <p>রক্তের প্রয়োজন, জরুরি সাহায্য, বা দৈনন্দিন বাজার — Safe Bangla Daily Life সবসময় আপনার পাশে।</p>
  <div class="hbtns">
    <a href="#blood" class="btn-r">🩸 রক্ত খুঁজুন</a>
    <a href="#emergency" class="btn-g">🚨 জরুরি সেবা</a>
    <a href="#register" class="btn-o">📋 নিবন্ধন</a>
  </div>
  <div class="stats">
    <div class="stat"><div class="snum">৫,০০০+</div><div class="slbl">নিবন্ধিত ডোনার</div></div>
    <div class="stat ssep"><div class="snum">৬৪</div><div class="slbl">জেলায় সেবা</div></div>
    <div class="stat ssep"><div class="snum">২৪/৭</div><div class="slbl">জরুরি সহায়তা</div></div>
    <div class="stat ssep"><div class="snum">১০,০০০+</div><div class="slbl">সক্রিয় সদস্য</div></div>
  </div>
</section>

<!-- FEATURES -->
<section class="sec" id="features">
  <div class="rv">
    <span class="stag">আমাদের সেবা</span>
    <h2 class="stitle">দৈনিক জীবনে যা যা লাগে</h2>
    <p class="sdesc">একটি প্ল্যাটফর্মেই সব সমাধান।</p>
  </div>
  <div class="fgrid rv">
    <div class="fcard" style="--ca:#e8192c" onclick="location.href='#blood'">
      <div class="ficon" style="--ib:rgba(232,25,44,.12)">🩸</div>
      <h3>রক্ত ব্যাংক</h3>
      <p>জরুরি রক্তের প্রয়োজনে ডোনার খুঁজুন। সব গ্রুপের ডোনারের তালিকা, ঠিকানা ও নম্বর।</p>
      <span class="clink">ডোনার খুঁজুন →</span>
    </div>
    <div class="fcard" style="--ca:#ff6f00" onclick="location.href='#emergency'">
      <div class="ficon" style="--ib:rgba(255,111,0,.12)">🚨</div>
      <h3>জরুরি সেবা</h3>
      <p>পুলিশ, অ্যাম্বুলেন্স, ফায়ার, স্বাস্থ্য, নারী, বিদ্যুৎ, পানি — সব জরুরি নম্বর এক জায়গায়।</p>
      <span class="clink">জরুরি নম্বর →</span>
    </div>
    <div class="fcard" style="--ca:#00a651" onclick="location.href='#bazar'">
      <div class="ficon" style="--ib:rgba(0,166,81,.12)">🛒</div>
      <h3>ফ্যামিলি বাজার</h3>
      <p>সবজি, মাছ, মাংস, মুদি সব কিছুর দৈনিক বাজার মূল্য। সঠিক দামে কিনুন।</p>
      <span class="clink">বাজার দেখুন →</span>
    </div>
    <div class="fcard" style="--ca:#1565c0">
      <div class="ficon" style="--ib:rgba(21,101,192,.12)">🏥</div>
      <h3>হাসপাতাল খোঁজা</h3>
      <p>কাছের সরকারি ও বেসরকারি হাসপাতাল, ক্লিনিক ও ডায়াগনস্টিক সেন্টারের তথ্য।</p>
      <span class="clink">হাসপাতাল →</span>
    </div>
    <div class="fcard" style="--ca:#6a1b9a" onclick="location.href='#register'">
      <div class="ficon" style="--ib:rgba(106,27,154,.12)">🪪</div>
      <h3>Safe Bangla ID</h3>
      <p>নিজের ও পরিবারের তথ্য, রক্তের গ্রুপ ও জরুরি নম্বর সংরক্ষণ করুন।</p>
      <span class="clink">নিবন্ধন করুন →</span>
    </div>
    <div class="fcard" style="--ca:#00838f">
      <div class="ficon" style="--ib:rgba(0,131,143,.12)">🤝</div>
      <h3>ভলেন্টিয়ার নেটওয়ার্ক</h3>
      <p>বিপদে পাশে থাকুন — আমাদের ভলেন্টিয়ার টিমে যোগ দিন।</p>
      <span class="clink">যোগ দিন →</span>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- BLOOD BANK -->
<section class="bsec" id="blood">
  <div class="binner">
    <div class="bgrid">
      <div class="rv">
        <span class="stag" style="color:#e8192c;background:rgba(232,25,44,.1);border-color:rgba(232,25,44,.3)">রক্ত ব্যাংক</span>
        <h2 class="stitle">রক্তের <span style="color:#e8192c">গ্রুপ</span> বেছে নিন</h2>
        <p class="sdesc">গ্রুপ সিলেক্ট করুন, ডোনারের তালিকা দেখুন।</p>
        <div class="bgroups">
          <button class="bbtn active" onclick="fB('A+')">A+</button>
          <button class="bbtn" onclick="fB('A-')">A-</button>
          <button class="bbtn" onclick="fB('B+')">B+</button>
          <button class="bbtn" onclick="fB('B-')">B-</button>
          <button class="bbtn" onclick="fB('O+')">O+</button>
          <button class="bbtn" onclick="fB('O-')">O-</button>
          <button class="bbtn" onclick="fB('AB+')">AB+</button>
          <button class="bbtn" onclick="fB('AB-')">AB-</button>
        </div>
        <p style="font-size:.85rem;color:var(--muted)">💡 ডোনার হতে চান? নিচে রেজিস্ট্রেশন করুন।</p>
        <br>
        <a href="tel:01796622892" class="btn-r">🩸 জরুরি রক্ত — কল করুন</a>
      </div>
      <div class="rv">
        <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:1rem">
          <h3 style="font-size:1rem;color:var(--muted)">পাওয়া গেছে: <span id="dc" style="color:var(--accent)">৩ জন</span></h3>
          <span id="bl" style="background:var(--red);color:white;padding:4px 12px;border-radius:6px;font-weight:700">A+</span>
        </div>
        <div class="dlist" id="dl"></div>
      </div>
    </div>
  </div>
</section>

<!-- EMERGENCY -->
<section class="sec" id="emergency">
  <div class="rv">
    <span class="stag" style="color:#ff6f00;background:rgba(255,111,0,.1);border-color:rgba(255,111,0,.3)">জরুরি সেবা</span>
    <h2 class="stitle">সকল <span style="color:#ff6f00">জরুরি</span> নম্বর</h2>
    <p class="sdesc">বাংলাদেশের সকল সরকারি জরুরি সেবার নম্বর — এক জায়গায়।</p>
  </div>

  <!-- আইন শৃঙ্খলা -->
  <div class="ecat rv">
    <div class="ectitle">🚔 আইন শৃঙ্খলা ও নিরাপত্তা</div>
    <div class="egrid">
      <a href="tel:999" class="ecard" style="--cb:rgba(232,25,44,.5)"><span class="eicon">🚨</span><h3>জাতীয় জরুরি</h3><div class="enum">999</div><p>পুলিশ+ফায়ার+অ্যাম্বুলেন্স</p></a>
      <a href="tel:100" class="ecard" style="--cb:rgba(232,25,44,.5)"><span class="eicon">👮</span><h3>পুলিশ হেল্পলাইন</h3><div class="enum">100</div><p>পুলিশ সদর দপ্তর</p></a>
      <a href="tel:01320000777" class="ecard" style="--cb:rgba(232,25,44,.5)"><span class="eicon">🛡️</span><h3>র‌্যাব হেল্পলাইন</h3><div class="enum">01320-000777</div><p>RAB জরুরি সেবা</p></a>
      <a href="tel:01769691111" class="ecard" style="--cb:rgba(232,25,44,.5)"><span class="eicon">🔍</span><h3>গোয়েন্দা পুলিশ</h3><div class="enum">01769-691111</div><p>DB পুলিশ হটলাইন</p></a>
    </div>
  </div>

  <!-- স্বাস্থ্য -->
  <div class="ecat rv">
    <div class="ectitle" style="color:#ff6f00">🚑 স্বাস্থ্য ও চিকিৎসা</div>
    <div class="egrid">
      <a href="tel:199" class="ecard" style="--cb:rgba(255,111,0,.5)"><span class="eicon">🚑</span><h3>অ্যাম্বুলেন্স</h3><div class="enum">199</div><p>জরুরি অ্যাম্বুলেন্স</p></a>
      <a href="tel:16000" class="ecard" style="--cb:rgba(255,111,0,.5)"><span class="eicon">🏥</span><h3>স্বাস্থ্য বাতায়ন</h3><div class="enum">16000</div><p>সরকারি স্বাস্থ্য হটলাইন</p></a>
      <a href="tel:10655" class="ecard" style="--cb:rgba(255,111,0,.5)"><span class="eicon">💊</span><h3>স্বাস্থ্য অধিদপ্তর</h3><div class="enum">10655</div><p>স্বাস্থ্য সেবা হটলাইন</p></a>
      <a href="tel:16789" class="ecard" style="--cb:rgba(255,111,0,.5)"><span class="eicon">🩺</span><h3>ডাক্তার হেল্পলাইন</h3><div class="enum">16789</div><p>অনলাইন ডাক্তার সেবা</p></a>
    </div>
  </div>

  <!-- নারী ও শিশু -->
  <div class="ecat rv">
    <div class="ectitle" style="color:#e91e8c">👩 নারী ও শিশু সুরক্ষা</div>
    <div class="egrid">
      <a href="tel:109" class="ecard" style="--cb:rgba(233,30,140,.5)"><span class="eicon">👩</span><h3>নারী হেল্পলাইন</h3><div class="enum">109</div><p>নারী নির্যাতন প্রতিরোধ</p></a>
      <a href="tel:1098" class="ecard" style="--cb:rgba(233,30,140,.5)"><span class="eicon">🧒</span><h3>শিশু হেল্পলাইন</h3><div class="enum">1098</div><p>শিশু সুরক্ষা সেবা</p></a>
      <a href="tel:16430" class="ecard" style="--cb:rgba(233,30,140,.5)"><span class="eicon">⚖️</span><h3>আইনি সহায়তা</h3><div class="enum">16430</div><p>জাতীয় আইনগত সহায়তা</p></a>
      <a href="tel:16767" class="ecard" style="--cb:rgba(233,30,140,.5)"><span class="eicon">🏠</span><h3>সমাজসেবা</h3><div class="enum">16767</div><p>সমাজসেবা হেল্পলাইন</p></a>
    </div>
  </div>

  <!-- ফায়ার ও দুর্যোগ -->
  <div class="ecat rv">
    <div class="ectitle" style="color:#ffd600">🔥 ফায়ার ও দুর্যোগ</div>
    <div class="egrid">
      <a href="tel:102" class="ecard" style="--cb:rgba(255,214,0,.5)"><span class="eicon">🚒</span><h3>ফায়ার সার্ভিস</h3><div class="enum">102</div><p>আগুন ও উদ্ধার</p></a>
      <a href="tel:1090" class="ecard" style="--cb:rgba(255,214,0,.5)"><span class="eicon">🌊</span><h3>দুর্যোগ ব্যবস্থাপনা</h3><div class="enum">1090</div><p>দুর্যোগ ও ত্রাণ</p></a>
      <a href="tel:16108" class="ecard" style="--cb:rgba(255,214,0,.5)"><span class="eicon">🌪️</span><h3>আবহাওয়া সতর্কতা</h3><div class="enum">16108</div><p>আবহাওয়া অধিদপ্তর</p></a>
    </div>
  </div>

  <!-- বিদ্যুৎ ও পানি -->
  <div class="ecat rv">
    <div class="ectitle" style="color:#42a5f5">⚡ বিদ্যুৎ, পানি ও গ্যাস</div>
    <div class="egrid">
      <a href="tel:16978" class="ecard" style="--cb:rgba(66,165,245,.5)"><span class="eicon">⚡</span><h3>DESCO বিদ্যুৎ</h3><div class="enum">16978</div><p>উত্তরা-মিরপুর এলাকা</p></a>
      <a href="tel:16116" class="ecard" style="--cb:rgba(66,165,245,.5)"><span class="eicon">🔌</span><h3>DPDC বিদ্যুৎ</h3><div class="enum">16116</div><p>পুরান ঢাকা ও আশপাশ</p></a>
      <a href="tel:16162" class="ecard" style="--cb:rgba(66,165,245,.5)"><span class="eicon">💧</span><h3>ওয়াসা (ঢাকা)</h3><div class="enum">16162</div><p>পানি সমস্যা ও অভিযোগ</p></a>
      <a href="tel:16672" class="ecard" style="--cb:rgba(66,165,245,.5)"><span class="eicon">🔥</span><h3>তিতাস গ্যাস</h3><div class="enum">16672</div><p>গ্যাস লিকেজ ও জরুরি</p></a>
      <a href="tel:16600" class="ecard" style="--cb:rgba(66,165,245,.5)"><span class="eicon">📡</span><h3>BTRC হেল্পলাইন</h3><div class="enum">16600</div><p>টেলিযোগাযোগ সমস্যা</p></a>
      <a href="tel:333" class="ecard" style="--cb:rgba(66,165,245,.5)"><span class="eicon">🏛️</span><h3>সরকারি তথ্য</h3><div class="enum">333</div><p>জাতীয় তথ্য সেবা</p></a>
    </div>
  </div>

  <!-- অন্যান্য -->
  <div class="ecat rv">
    <div class="ectitle" style="color:var(--accent)">📞 অন্যান্য জরুরি সেবা</div>
    <div class="egrid">
      <a href="tel:16321" class="ecard" style="--cb:rgba(0,230,118,.4)"><span class="eicon">🛍️</span><h3>ভোক্তা অধিকার</h3><div class="enum">16321</div><p>প্রতারণার অভিযোগ</p></a>
      <a href="tel:16123" class="ecard" style="--cb:rgba(0,230,118,.4)"><span class="eicon">🌾</span><h3>কৃষি হেল্পলাইন</h3><div class="enum">16123</div><p>কৃষি সহায়তা সেবা</p></a>
      <a href="tel:01796622892" class="ecard" style="--cb:rgba(0,230,118,.8);border-color:rgba(0,230,118,.3)"><span class="eicon">🤝</span><h3>Safe Bangla সরাসরি</h3><div class="enum" style="font-size:.95rem">01796622892</div><p>আমাদের সরাসরি সাহায্য</p></a>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- BAZAR -->
<section class="sec" id="bazar">
  <div class="rv">
    <span class="stag">ফ্যামিলি বাজার</span>
    <h2 class="stitle">আজকের <span style="color:var(--accent)">বাজার দর</span></h2>
    <p class="sdesc">দৈনিক আপডেট মূল্য। সঠিক দামে কিনুন, প্রতারণা এড়ান।</p>
  </div>
  <div class="bzgrid rv">
    <div class="bzcard"><div class="bzicon">🐟</div><h4>রুই মাছ</h4><div class="bzprice">৳ ২৮০/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🐠</div><h4>ইলিশ মাছ</h4><div class="bzprice">৳ ৮৫০/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🥩</div><h4>গরুর মাংস</h4><div class="bzprice">৳ ৭৫০/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🐑</div><h4>খাসির মাংস</h4><div class="bzprice">৳ ১১০০/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🐔</div><h4>মুরগি (ব্রয়লার)</h4><div class="bzprice">৳ ১৯০/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🥚</div><h4>ডিম (ডজন)</h4><div class="bzprice">৳ ১৩৫/ডজন</div></div>
    <div class="bzcard"><div class="bzicon">🧅</div><h4>পেঁয়াজ</h4><div class="bzprice">৳ ৬৫/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🥔</div><h4>আলু</h4><div class="bzprice">৳ ৪৫/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🍅</div><h4>টমেটো</h4><div class="bzprice">৳ ৮০/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🫑</div><h4>কাঁচা মরিচ</h4><div class="bzprice">৳ ১২০/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🧄</div><h4>রসুন</h4><div class="bzprice">৳ ২২০/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🫚</div><h4>আদা</h4><div class="bzprice">৳ ১৮০/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🛢️</div><h4>সয়াবিন তেল</h4><div class="bzprice">৳ ১৭০/লিটার</div></div>
    <div class="bzcard"><div class="bzicon">🌾</div><h4>চাল (মিনিকেট)</h4><div class="bzprice">৳ ৭৫/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🍞</div><h4>আটা</h4><div class="bzprice">৳ ৫৫/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🍬</div><h4>চিনি</h4><div class="bzprice">৳ ১৩৫/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🧂</div><h4>লবণ</h4><div class="bzprice">৳ ৩৫/কেজি</div></div>
    <div class="bzcard"><div class="bzicon">🥛</div><h4>দুধ (পাস্তুরিত)</h4><div class="bzprice">৳ ৮০/লিটার</div></div>
    <div class="bzcard"><div class="bzicon">🥬</div><h4>পালংশাক</h4><div class="bzprice">৳ ৪০/আঁটি</div></div>
    <div class="bzcard"><div class="bzicon">🥦</div><h4>ফুলকপি</h4><div class="bzprice">৳ ৬০/পিস</div></div>
  </div>
</section>

<div class="divider"></div>

<!-- REGISTER -->
<section class="sec" id="register">
  <div class="rv">
    <span class="stag">নিবন্ধন</span>
    <h2 class="stitle">Safe Bangla-তে <span style="color:var(--accent)">যোগ দিন</span></h2>
    <p class="sdesc">ডোনার বা সদস্য হিসেবে নিবন্ধন করুন — সম্পূর্ণ বিনামূল্যে।</p>
  </div>
  <div class="rgrid rv">
    <div class="fgrp">
      <div class="frow">
        <input type="text" class="fi" placeholder="পূর্ণ নাম *">
        <input type="text" class="fi" placeholder="বয়স *">
      </div>
      <div class="frow">
        <input type="text" class="fi" placeholder="ফোন নম্বর *">
        <input type="text" class="fi" placeholder="WhatsApp নম্বর">
      </div>
      <div class="frow">
        <input type="text" class="fi" placeholder="জাতীয় পরিচয়পত্র নম্বর">
        <input type="text" class="fi" placeholder="পেশা">
      </div>
      <div class="frow">
        <select class="fi" style="cursor:pointer">
          <option value="">রক্তের গ্রুপ *</option>
          <option>A+</option><option>A-</option><option>B+</option><option>B-</option>
          <option>O+</option><option>O-</option><option>AB+</option><option>AB-</option>
        </select>
        <select class="fi" style="cursor:pointer">
          <option value="">লিঙ্গ *</option>
          <option>পুরুষ</option><option>মহিলা</option><option>অন্যান্য</option>
        </select>
      </div>
      <input type="text" class="fi" placeholder="পূর্ণ ঠিকানা (বাসা, এলাকা, থানা) *">
      <div class="frow">
        <select class="fi" style="cursor:pointer">
          <option value="">জেলা *</option>
          <option>ঢাকা</option><option>চট্টগ্রাম</option><option>রাজশাহী</option>
          <option>খুলনা</option><option>সিলেট</option><option>বরিশাল</option>
          <option>রংপুর</option><option>ময়মনসিংহ</option><option>কুমিল্লা</option>
          <option>গাজীপুর</option><option>নারায়ণগঞ্জ</option><option>অন্যান্য</option>
        </select>
        <select class="fi" style="cursor:pointer">
          <option value="">নিবন্ধনের ধরন *</option>
          <option>রক্তদাতা (Blood Donor)</option>
          <option>সাধারণ সদস্য</option>
          <option>ভলেন্টিয়ার</option>
          <option>রক্তদাতা + ভলেন্টিয়ার</option>
        </select>
      </div>
      <textarea class="fi" placeholder="জরুরি যোগাযোগ: পরিবারের কারো নাম ও নম্বর লিখুন"></textarea>
      <button class="btn-g" style="justify-content:center;width:100%;padding:15px" onclick="alert('✅ নিবন্ধন সফল!\n\nধন্যবাদ Safe Bangla-তে যোগ দেওয়ার জন্য।\nআমরা শীঘ্রই যোগাযোগ করব।\n📞 01796622892')">✅ নিবন্ধন সম্পন্ন করুন</button>
      <p style="font-size:.78rem;color:var(--muted);text-align:center">* চিহ্নিত তথ্য অবশ্যই দিতে হবে। আপনার তথ্য সম্পূর্ণ গোপনীয়।</p>
    </div>
    <div class="wbox">
      <h3>🎯 কেন নিবন্ধন করবেন?</h3>
      <ul class="alist">
        <li>আপনার রক্তের গ্রুপ ও তথ্য সুরক্ষিতভাবে সংরক্ষিত থাকবে</li>
        <li>বিপদে কেউ আপনাকে সহজেই খুঁজে পাবে</li>
        <li>Safe Bangla ডিজিটাল ID কার্ড পাবেন বিনামূল্যে</li>
        <li>পরিবারের সকল সদস্যের তথ্য একসাথে রাখতে পারবেন</li>
        <li>রক্তদানের সুযোগ পেলে সরাসরি আপনাকে জানানো হবে</li>
        <li>স্থানীয় ভলেন্টিয়ার নেটওয়ার্কে যুক্ত হওয়ার সুযোগ</li>
        <li>দুর্যোগ বা জরুরি পরিস্থিতিতে অগ্রাধিকার সহায়তা</li>
        <li>সম্পূর্ণ বিনামূল্যে — কোনো ফি নেই</li>
      </ul>
      <div style="margin-top:1.5rem;background:rgba(0,230,118,.08);border:1px solid rgba(0,230,118,.2);border-radius:12px;padding:1rem">
        <p style="font-size:.88rem;color:var(--muted);line-height:1.6">
          📞 সাহায্যের জন্য কল করুন:<br>
          <a href="tel:01796622892" style="color:var(--accent);font-weight:700;font-size:1.05rem">01796622892</a>
        </p>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- ABOUT -->
<section class="sec" id="about">
  <div class="agrid">
    <div class="atext rv">
      <span class="stag">আমাদের সম্পর্কে</span>
      <h2 class="stitle">Safe Bangla Daily Life<br><span style="color:var(--accent)">কী ও কেন?</span></h2>
      <p>Safe Bangla Daily Life হলো বাংলাদেশের একটি অনন্য মানবিক উদ্যোগ। আমাদের মূল লক্ষ্য হলো বাংলাদেশের প্রতিটি মানুষের দৈনন্দিন জীবনকে আরও সহজ, নিরাপদ ও সুশৃঙ্খল করা।</p>
      <p>রক্তের তীব্র সংকট থেকে শুরু করে জরুরি সাহায্য, দৈনিক বাজারের সঠিক মূল্য থেকে সরকারি জরুরি নম্বর — সব কিছু এক ছাদের নিচে। বাংলাদেশে প্রতিদিন অনেক মানুষ রক্তের অভাবে মারা যায়, জরুরি নম্বর না জানায় সময়মতো সাহায্য পায় না। আমরা চাই এই তথ্যগুলো সবার নাগালে থাকুক।</p>
      <h3>🛎️ আমরা যা প্রদান করি</h3>
      <ul class="alist">
        <li>বিনামূল্যে রক্তদাতা খোঁজার সেবা — ৮টি গ্রুপে সারাদেশে</li>
        <li>সকল সরকারি জরুরি নম্বর — পুলিশ, অ্যাম্বুলেন্স, ফায়ার, স্বাস্থ্য, নারী, শিশু, বিদ্যুৎ, পানি, গ্যাস সহ ৩০+ নম্বর</li>
        <li>দৈনিক বাজার মূল্য আপডেট — সবজি, মাছ, মাংস, মুদি ২০+ পণ্য</li>
        <li>Safe Bangla ডিজিটাল ID — নিজের ও পরিবারের তথ্য সংরক্ষণ</li>
        <li>ভলেন্টিয়ার নেটওয়ার্ক — বিপদে পাশে থাকার মানুষ</li>
        <li>কাছের হাসপাতাল ও ক্লিনিকের তথ্য (শীঘ্রই)</li>
        <li>২৪/৭ সরাসরি যোগাযোগ — 01796622892</li>
      </ul>
      <h3>💚 আমাদের প্রতিশ্রুতি</h3>
      <p>Safe Bangla Daily Life কোনো ব্যবসায়িক উদ্যোগ নয় — এটি একটি সম্পূর্ণ মানবিক সেবা প্ল্যাটফর্ম। এখানে নিবন্ধন সম্পূর্ণ বিনামূল্যে এবং আপনার তথ্য সম্পূর্ণ গোপনীয়।</p>
      <div class="tcard">
        <div class="tav">👨‍💻</div>
        <div class="tinfo">
          <h4>Safe Bangla পরিচালনা দল</h4>
          <p>সরাসরি যোগাযোগ করুন</p>
          <a href="tel:01796622892">📞 01796622892</a>
        </div>
      </div>
    </div>
    <div class="rv">
      <div class="astats">
        <div class="asbox" style="background:rgba(232,25,44,.1);border:1px solid rgba(232,25,44,.2)"><div class="asnum" style="color:#e8192c">৫০০০+</div><div class="aslbl">নিবন্ধিত রক্তদাতা</div></div>
        <div class="asbox" style="background:rgba(0,230,118,.1);border:1px solid rgba(0,230,118,.2)"><div class="asnum" style="color:var(--accent)">১০K+</div><div class="aslbl">সক্রিয় সদস্য</div></div>
        <div class="asbox" style="background:rgba(255,111,0,.1);border:1px solid rgba(255,111,0,.2)"><div class="asnum" style="color:#ff6f00">৬৪</div><div class="aslbl">জেলায় কার্যক্রম</div></div>
        <div class="asbox" style="background:rgba(21,101,192,.1);border:1px solid rgba(21,101,192,.2)"><div class="asnum" style="color:#42a5f5">২৪/৭</div><div class="aslbl">সক্রিয় সেবা</div></div>
      </div>
      <div style="background:var(--card);border:1px solid var(--border);border-radius:16px;padding:1.8rem;margin-top:1.5rem">
        <h3 style="font-size:1rem;margin-bottom:1.2rem;color:var(--accent)">📊 সেবার অবস্থা</h3>
        <div style="display:flex;flex-direction:column;gap:.8rem">
          <div style="display:flex;justify-content:space-between;align-items:center;padding:.6rem 0;border-bottom:1px solid var(--border)"><span style="font-size:.88rem">🩸 রক্ত ব্যাংক</span><span style="background:rgba(0,230,118,.15);color:var(--accent);padding:2px 10px;border-radius:20px;font-size:.75rem;font-weight:600">সক্রিয়</span></div>
          <div style="display:flex;justify-content:space-between;align-items:center;padding:.6rem 0;border-bottom:1px solid var(--border)"><span style="font-size:.88rem">🚨 জরুরি নম্বর ডিরেক্টরি</span><span style="background:rgba(0,230,118,.15);color:var(--accent);padding:2px 10px;border-radius:20px;font-size:.75rem;font-weight:600">সক্রিয়</span></div>
          <div style="display:flex;justify-content:space-between;align-items:center;padding:.6rem 0;border-bottom:1px solid var(--border)"><span style="font-size:.88rem">🛒 দৈনিক বাজার মূল্য</span><span style="background:rgba(0,230,118,.15);color:var(--accent);padding:2px 10px;border-radius:20px;font-size:.75rem;font-weight:600">সক্রিয়</span></div>
          <div style="display:flex;justify-content:space-between;align-items:center;padding:.6rem 0;border-bottom:1px solid var(--border)"><span style="font-size:.88rem">🪪 Safe Bangla ID কার্ড</span><span style="background:rgba(0,230,118,.15);color:var(--accent);padding:2px 10px;border-radius:20px;font-size:.75rem;font-weight:600">সক্রিয়</span></div>
          <div style="display:flex;justify-content:space-between;align-items:center;padding:.6rem 0;border-bottom:1px solid var(--border)"><span style="font-size:.88rem">🏥 হাসপাতাল ডিরেক্টরি</span><span style="background:rgba(255,214,0,.15);color:var(--gold);padding:2px 10px;border-radius:20px;font-size:.75rem;font-weight:600">শীঘ্রই</span></div>
          <div style="display:flex;justify-content:space-between;align-items:center;padding:.6rem 0"><span style="font-size:.88rem">📱 মোবাইল অ্যাপ (Android)</span><span style="background:rgba(255,214,0,.15);color:var(--gold);padding:2px 10px;border-radius:20px;font-size:.75rem;font-weight:600">আসছে</span></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="csec" id="contact">
  <div class="sec" style="padding-top:0;padding-bottom:0">
    <div class="rv">
      <span class="stag">যোগাযোগ</span>
      <h2 class="stitle">আমাদের সাথে <span style="color:var(--accent)">কথা বলুন</span></h2>
      <p class="sdesc">যেকোনো সমস্যা, পরামর্শ বা সহায়তার জন্য সরাসরি যোগাযোগ করুন।</p>
    </div>
    <div class="cgrid rv">
      <div class="cinfo">
        <a href="tel:01796622892" class="citem"><div class="cico">📞</div><div><h4>সরাসরি ফোন</h4><p>01796622892</p></div></a>
        <a href="https://wa.me/8801796622892" class="citem"><div class="cico">💬</div><div><h4>WhatsApp</h4><p>01796622892</p></div></a>
        <a href="mailto:info@safebangla.com" class="citem"><div class="cico">✉️</div><div><h4>ইমেইল</h4><p>info@safebangla.com</p></div></a>
        <div class="citem"><div class="cico">📍</div><div><h4>সদর দপ্তর</h4><p>ঢাকা, বাংলাদেশ</p></div></div>
        <div class="citem"><div class="cico">🕐</div><div><h4>সেবার সময়</h4><p>২৪ ঘণ্টা / ৭ দিন</p></div></div>
        <div class="citem" style="background:rgba(232,25,44,.08);border-color:rgba(232,25,44,.3)">
          <div class="cico" style="background:rgba(232,25,44,.15)">🩸</div>
          <div><h4>রক্তের জরুরি যোগাযোগ</h4><p style="color:#e8192c">01796622892</p></div>
        </div>
      </div>
      <div class="fgrp">
        <input type="text" class="fi" placeholder="আপনার নাম">
        <input type="text" class="fi" placeholder="ফোন নম্বর বা ইমেইল">
        <select class="fi" style="cursor:pointer">
          <option>বিষয় বেছে নিন</option>
          <option>রক্তের জরুরি প্রয়োজন</option>
          <option>নিবন্ধন সংক্রান্ত</option>
          <option>ভলেন্টিয়ার হতে চাই</option>
          <option>অভিযোগ বা পরামর্শ</option>
          <option>অন্যান্য</option>
        </select>
        <textarea class="fi" placeholder="আপনার বার্তা বিস্তারিত লিখুন..."></textarea>
        <button class="btn-g" style="justify-content:center;width:100%;padding:15px" onclick="alert('📨 বার্তা পাঠানো হয়েছে!\n\nধন্যবাদ 🙏\nআমরা শীঘ্রই যোগাযোগ করব।\n📞 01796622892')">📨 বার্তা পাঠান</button>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="flinks">
    <a href="#home">হোম</a><a href="#blood">রক্ত ব্যাংক</a><a href="#emergency">জরুরি সেবা</a>
    <a href="#bazar">বাজার</a><a href="#register">নিবন্ধন</a><a href="#about">আমাদের সম্পর্কে</a><a href="#contact">যোগাযোগ</a>
  </div>
  <div style="margin-bottom:.5rem">
    <strong style="color:var(--accent)">Safe Bangla Daily Life</strong> &nbsp;|&nbsp;
    📞 <a href="tel:01796622892" style="color:var(--accent);text-decoration:none">01796622892</a>
  </div>
  <div>বানানো হয়েছে ❤️ দিয়ে — বাংলাদেশের প্রতিটি মানুষের জন্য 🇧🇩</div>
  <div style="margin-top:.5rem;font-size:.75rem">© 2026 Safe Bangla Daily Life. সর্বস্বত্ব সংরক্ষিত।</div>
</footer>

<script>
// Reveal on scroll
const obs = new IntersectionObserver(entries => {
  entries.forEach((e,i) => { if(e.isIntersecting) setTimeout(()=>e.target.classList.add('vis'), i*60); });
}, {threshold:.08});
document.querySelectorAll('.rv').forEach(el=>obs.observe(el));

// Navbar scroll effect
window.addEventListener('scroll', ()=>{
  document.getElementById('nb').style.background = window.scrollY > 50 ? 'rgba(10,15,13,.99)' : 'rgba(10,15,13,.96)';
});

// Blood donor data
const donors = {
  'A+': [
    {n:'রাকিব হাসান', l:'ঢাকা, মিরপুর', a:'৩ মাস আগে', p:'01712-XXXXXX', i:'রা'},
    {n:'সুমাইয়া আক্তার', l:'ঢাকা, মোহাম্মদপুর', a:'৪ মাস আগে', p:'01855-XXXXXX', i:'সু'},
    {n:'করিম উদ্দিন', l:'ঢাকা, যাত্রাবাড়ি', a:'৬ মাস আগে', p:'01634-XXXXXX', i:'ক'},
  ],
  'A-': [{n:'নাসরিন আক্তার', l:'ঢাকা, বাড্ডা', a:'৪ মাস আগে', p:'01744-XXXXXX', i:'না'}],
  'B+': [
    {n:'মেহেদী হাসান', l:'চট্টগ্রাম, নাসিরাবাদ', a:'২ মাস আগে', p:'01911-XXXXXX', i:'মে'},
    {n:'ফারহানা বেগম', l:'ঢাকা, ধানমন্ডি', a:'৫ মাস আগে', p:'01756-XXXXXX', i:'ফা'},
  ],
  'B-': [],
  'O+': [
    {n:'জাহিদ হোসেন', l:'রাজশাহী, বোয়ালিয়া', a:'১ মাস আগে', p:'01988-XXXXXX', i:'জা'},
    {n:'নাজমুল ইসলাম', l:'ঢাকা, উত্তরা', a:'৩ মাস আগে', p:'01677-XXXXXX', i:'না'},
    {n:'রিনা পারভীন', l:'সিলেট, জালালাবাদ', a:'৪ মাস আগে', p:'01833-XXXXXX', i:'রি'},
  ],
  'O-': [{n:'শফিকুল ইসলাম', l:'খুলনা, দৌলতপুর', a:'৩ মাস আগে', p:'01522-XXXXXX', i:'শ'}],
  'AB+': [{n:'তানভীর আহমেদ', l:'খুলনা, সোনাডাঙ্গা', a:'৫ মাস আগে', p:'01545-XXXXXX', i:'তা'}],
  'AB-': [],
};

function fB(g) {
  document.querySelectorAll('.bbtn').forEach(b=>b.classList.toggle('active', b.textContent.trim()===g));
  document.getElementById('bl').textContent = g;
  const list = donors[g] || [];
  document.getElementById('dc').textContent = list.length + ' জন';
  const el = document.getElementById('dl');
  if(!list.length) {
    el.innerHTML = `<div style="text-align:center;padding:2rem;color:var(--muted);background:var(--card);border:1px solid var(--border);border-radius:12px">
      <div style="font-size:2rem;margin-bottom:.5rem">😔</div>
      <div>এই গ্রুপে এখনো ডোনার নেই</div>
      <div style="font-size:.8rem;margin-top:.4rem">আপনি নিবন্ধন করুন!</div>
      <br><a href="tel:01796622892" class="btn-r" style="display:inline-flex;padding:8px 18px;font-size:.85rem">📞 01796622892</a>
    </div>`;
    return;
  }
  el.innerHTML = list.map(d=>`
    <div class="dcard">
      <div class="dav">${d.i}</div>
      <div class="dinfo" style="flex:1">
        <h4>${d.n}</h4>
        <p>📍 ${d.l} | শেষ দান: ${d.a}</p>
        <p>📞 ${d.p}</p>
      </div>
      <span class="dblood">${g}</span>
      <a href="tel:01796622892" class="dcall">কল করুন</a>
    </div>`).join('');
}
fB('A+');
</script>
</body>
</html>
