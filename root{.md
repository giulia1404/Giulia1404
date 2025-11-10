:root{  
  --max-width:1100px;  
  --accent:#ff4d7e;  
  --bg:#0f0f11;  
  --card:#121214;  
  --text:#f2f2f2;  
}  
*{box-sizing:border-box}  
body{  
  margin:0;  
  font-family:Inter,system-ui,Arial,Helvetica,sans-serif;  
  background:var(--bg);  
  color:var(--text);  
  line-height:1.4;  
}  
.container{max-width:var(--max-width);margin:0 auto;padding:1rem}  
.site-header{background:rgba(0,0,0,0.3);position:sticky;top:0;z-index:50}  
.site-header .container{display:flex;align-items:center;gap:1rem}  
.brand{font-weight:700;color:var(--text);text-decoration:none;font-size:1.1rem}  
.nav{margin-left:auto;display:flex;gap:0.75rem}  
.nav a{color:var(--text);text-decoration:none;padding:0.5rem}  
.btn{display:inline-block;padding:0.5rem 0.9rem;border-radius:8px;text-decoration:none}  
.btn.primary{background:var(--accent);color:white}  
.btn.outline{border:1px solid rgba(255,255,255,0.08);color:var(--text)}  
.hero{padding:3rem 0}  
.hero-inner{display:grid;grid-template-columns:1fr 360px;gap:1.5rem;align-items:center}  
.hero-text h1{font-size:2rem;margin:0 0 0.5rem}  
.hero-image img{width:100%;height:auto;border-radius:12px;object-fit:cover}  
.section{padding:2.25rem 0}  
.cards{display:flex;gap:1rem;flex-wrap:wrap}  
.card{background:var(--card);padding:1rem;border-radius:12px;flex:1;min-width:220px}  
.price{font-weight:700;font-size:1.25rem;margin:0.5rem 0}  
.gallery-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:0.5rem}  
.thumb{width:100%;height:140px;object-fit:cover;border-radius:8px}  
.contact-form{display:grid;gap:0.5rem;max-width:600px}  
.contact-form input,.contact-form textarea{width:100%;padding:0.5rem;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:var(--text)}  
.site-footer{padding:1rem 0;text-align:center;color:rgba(255,255,255,0.6)}  
@media(max-width:880px){  
  .hero-inner{grid-template-columns:1fr}  
  .nav{display:none}  
}  
