---
layout: post
title: Battle of Atlantic - Monte Carlo Simulation
---

{% include media.html file="battle-of-atlantic/d0f16105-f1a7-48f8-9ece-bc16bc76da8e_600x251.gif" description="Greyhound executes a high-speed evasive turn as two torpedoes close in. By changing course, the destroyer shifts the point the torpedoes must intercept; their existing tracks no longer converge on the ship, and their wakes mark the paths they continue along. The turn is not instantaneous: the ship’s momentum carries it forward while its heading changes, creating the curved wake visible on the surface. Greyhound is a Fletcher-class destroyer, designed for about 34 knots (≈63 km/h) and capable of roughly 36 knots (≈67 km/h)." %}

In the movie *Greyhound*, Commander Krause crosses the "Black Pit", the mid-Atlantic gap beyond the reach of air cover, where U-boats hunted Allied convoys. This page models one night surface attack on a convoy, lets you watch it, then repeats it thousands of times to ask how much each extra escort is worth.

## Tactical plot

{% include media.html file="battle-of-atlantic/naval-nav-beginner.jpeg" %}
Reference frame: convoy-stabilized ($+x$ ahead at 8 kn, $+y$ starboard). Solid velocity arrows show commanded ground/water motion (matching hull rotation); dashed arrows show predicted CPA vectors, firing cones show lead angles, and shaded ellipses show TMA/B-scan position uncertainty.

| Short Form | Full Form / Meaning | Context on the Page |
| :--- | :--- | :--- |
| **CPA** | Closest Point of Approach | Dashed arrows showing predicted vectors where two moving vessels will pass nearest to each other if they keep their current course and speed. |
| **TMA** | Target Motion Analysis | Shaded ellipses representing the margin of error or uncertainty in a target's estimated position, course, and speed. |
| **B-scan** | B-scan (Range-Azimuth Radar Display) | Paired with TMA (`TMA/B-scan position uncertainty`) to describe radar/sensor uncertainty bounds around a contact. |
| **LOS** | Line of Sight | Toggle option (`LOS occlusion`) that simulates whether a vessel's sensor beam is blocked by another ship's hull. |
| **Type 271** | Type 271 Surface-Warning Radar | WWII British centimetric surface-search radar toggle used by Allied escorts to detect surfaced U-boats at night. |
| **+x** | Positive X-axis (Ahead / Forward) | In the convoy-stabilized reference frame, represents the forward direction of convoy travel at 8 knots. |
| **+y** | Positive Y-axis (Starboard / Right) | In the convoy-stabilized reference frame, represents the direction perpendicular to the right (starboard) side of the convoy. |
| **kn** | Knots | Nautical unit of speed (`1 knot = 1 nautical mile per hour ≈ 1.852 km/h`); e.g., `8 kn` convoy speed. |
| **U-boat** | *Unterseeboot* (German Submarine) | Shortened historical term for the German submarines hunting the Allied convoy. |

<div id="boa">
<style>
#boa{--bg:#06101a;--panel:#0b1a29;--line:#1c3852;--ink:#dceaf5;--mute:#7fa0ba;--esc:#38bdf8;--sub:#fb7185;--torp:#fbbf24;--cpa:#34d399;--ship:#cbd5e1;color:var(--ink);background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:14px;font:13px/1.45 ui-sans-serif,system-ui,sans-serif;margin:1em 0}
#boa *{box-sizing:border-box}
#boa canvas{display:block;width:100%;border:1px solid var(--line);border-radius:6px;background:#040b12;cursor:crosshair}
#boa .row{display:flex;flex-wrap:wrap;gap:10px 14px;align-items:center;margin:10px 0}
#boa button,#boa select{background:var(--panel);color:var(--ink);border:1px solid var(--line);border-radius:6px;padding:6px 11px;font:inherit;cursor:pointer}
#boa button:hover,#boa select:hover{border-color:var(--esc)}
#boa label{display:flex;gap:6px;align-items:center;color:var(--mute);margin:0}
#boa label b{color:var(--ink);min-width:1.2em;font-family:ui-monospace,monospace}
#boa input[type=range]{accent-color:var(--esc);max-width:120px}
#boa #boa-scrub{flex:1;max-width:none;min-width:160px}
#boa .grid2{display:grid;grid-template-columns:2fr 1fr;gap:10px;margin-top:10px}
@media (max-width:820px){#boa .grid2{grid-template-columns:1fr}}
#boa .stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(115px,1fr));gap:8px}
#boa .stat,#boa .tma{background:var(--panel);border:1px solid var(--line);border-radius:6px;padding:8px 10px;color:var(--mute);font-size:11px}
#boa .stat b{display:block;font:600 18px ui-monospace,monospace;color:var(--ink);margin-top:2px}
#boa .tma h4{margin:0 0 6px;font:600 12px ui-monospace,monospace;color:var(--ink);letter-spacing:.03em;text-transform:uppercase}
#boa .kv{display:grid;grid-template-columns:auto 1fr;gap:3px 10px;font:12px/1.45 ui-monospace,monospace}
#boa .kv span:nth-child(odd){color:var(--mute)}
#boa .kv span:nth-child(even){color:var(--ink);text-align:right}
#boa .warn{color:var(--sub);font-weight:600}
#boa .ok{color:var(--cpa);font-weight:600}
#boa #boa-log{height:112px;overflow-y:auto;background:var(--panel);border:1px solid var(--line);border-radius:6px;padding:6px 10px;font:11.5px/1.65 ui-monospace,monospace;margin-top:10px}
#boa .key{display:flex;flex-wrap:wrap;gap:12px;font-size:11.5px;color:var(--mute);margin-top:8px}
#boa .key i{display:inline-block;width:12px;height:3px;vertical-align:middle;margin-right:5px}
</style>
<div class="row">
<label>Escorts <input type="range" id="boa-ne" min="1" max="8" value="4"><b id="boa-ne-v">4</b></label>
<label>U-boats <input type="range" id="boa-nu" min="1" max="8" value="5"><b id="boa-nu-v">5</b></label>
<label><input type="checkbox" id="boa-radar" checked> Type 271</label>
<label><input type="checkbox" id="boa-los" checked> LOS occlusion</label>
<label><input type="checkbox" id="boa-rings" checked> Sensor rings</label>
<label><input type="checkbox" id="boa-vectors" checked> Velocity vectors</label>
<label><input type="checkbox" id="boa-trails" checked> Tracks</label>
<label><input type="checkbox" id="boa-cpa-toggle" checked> CPA / TMA ellipse</label>
<button id="boa-new">New engagement</button>
</div>
<canvas id="boa-plot" aria-label="Engineering tactical plot of the convoy engagement"></canvas>
<div class="row">
<button id="boa-play">Play</button>
<button id="boa-rew">Rewind</button>
<select id="boa-speed" aria-label="Playback speed"><option value="30">30×</option><option value="90" selected>90×</option><option value="240">240×</option></select>
<input type="range" id="boa-scrub" min="0" max="1000" value="0" aria-label="Timeline">
<select id="boa-contact" aria-label="Selected contact"></select>
</div>
<div class="grid2">
<div>
  <div class="stats">
    <div class="stat">Elapsed (UTC+)<b id="boa-t">00:00</b></div>
    <div class="stat">Merchants lost<b id="boa-lost">0 / 45</b></div>
    <div class="stat">Torpedoes fired<b id="boa-fired">0</b></div>
    <div class="stat">U-boats sunk<b id="boa-kills">0</b></div>
  </div>
  <div id="boa-log" aria-live="polite"></div>
</div>
<div class="tma">
  <h4>Contact Telemetry &amp; TMA</h4>
  <div class="kv" id="boa-tma"></div>
</div>
</div>
<div class="key">
<span><i style="background:var(--ship)"></i>Merchant (random spacing)</span>
<span><i style="background:var(--esc)"></i>Escort vector</span>
<span><i style="background:var(--sub)"></i>U-boat vector</span>
<span><i style="background:var(--torp)"></i>Torpedo / lead cone</span>
<span><i style="background:var(--cpa)"></i>CPA / TMA ellipse</span>
</div>
</div>

## Monte Carlo results

Each point is 100 simulated engagements run in your browser, using the number of U-boats selected above. Shaded bands are 95% confidence intervals for sampling noise only; they say nothing about whether the model's assumptions are right. Every configuration faces the same set of attacks, so differences between points come from the defence.

<div id="boa-mc" style="background:#06101a;border:1px solid #1c3852;color:#dceaf5;border-radius:10px;padding:14px;font:14px/1.45 system-ui,sans-serif;margin:1em 0">
<div id="boa-prog" style="color:#7fa0ba">Running simulations…</div>
<canvas id="boa-c1" style="display:block;width:100%" aria-label="Mean merchant ships lost against number of escorts"></canvas>
<canvas id="boa-c2" style="display:block;width:100%;margin-top:18px" aria-label="Probability of no losses against number of escorts"></canvas>
<canvas id="boa-c3" style="display:block;width:100%;margin-top:18px" aria-label="Distribution of ships lost"></canvas>
<div id="boa-table" style="overflow-x:auto;margin-top:12px;font:12px ui-monospace,monospace"></div>
</div>

<script>
(function(){
"use strict";
/* ENGINE-START */
var KN=0.514444, DT=5, T_END=3600, VC=8*KN;
var P={cols:9,rows:5,dx:900,dy:550,subSurf:15*KN,subDived:4*KN,ddSpeed:24*KN,pfSpeed:16*KN,
 radar:4800,radarTau:90,visual:1200,visualTau:60,asdic:1300,asdicTau:60,
 torpV:30*KN,torpRange:5000,salvo:4,dud:0.15,killP:0.08,shipLen:130,minSep:420};
function rng(a){return function(){a|=0;a=a+0x6D2B79F5|0;var t=Math.imul(a^a>>>15,1|a);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296;};}
function gauss(r){return Math.sqrt(-2*Math.log(1-r()))*Math.cos(2*Math.PI*r());}
function dist(ax,ay,bx,by){return Math.hypot(ax-bx,ay-by);}
function wrap360(deg){return((deg%360)+360)%360;}
function wrap180(deg){return((deg+180)%360+360)%360-180;}
function radToDeg(r){return wrap360(r*180/Math.PI);}
function lerpAngle(a,b,q){var d=Math.atan2(Math.sin(b-a),Math.cos(b-a));return a+d*q;}
function segCircleHit(ax,ay,bx,by,mx,my,r){
 var dx=bx-ax, dy=by-ay, len2=dx*dx+dy*dy;
 if(len2<1e-6)return dist(ax,ay,mx,my)<r;
 var t=Math.max(0,Math.min(1,((mx-ax)*dx+(my-ay)*dy)/len2));
 return dist(ax+dx*t,ay+dy*t,mx,my)<r;
}
function hasLOS(ax,ay,bx,by,ships,t,occR){
 for(var i=0;i<ships.length;i++){
  var s=ships[i];
  if(s.sunkAt<=t)continue;
  if(dist(ax,ay,s.x,s.y)<occR*1.2||dist(bx,by,s.x,s.y)<occR*1.2)continue;
  if(segCircleHit(ax,ay,bx,by,s.x,s.y,occR))return false;
 }
 return true;
}
function computeCPA(px,py,rvx,rvy,horizon){
 var v2=rvx*rvx+rvy*rvy;
 if(v2<1e-6)return{tcpa:0,cpaDist:Math.hypot(px,py),cx:px,cy:py,closing:false,rDot:0};
 var tcpa=Math.max(0,Math.min(horizon,-(px*rvx+py*rvy)/v2));
 var cx=px+rvx*tcpa, cy=py+rvy*tcpa;
 var r=Math.max(1e-6,Math.hypot(px,py));
 var rDot=(px*rvx+py*rvy)/r;
 return{tcpa:tcpa,cpaDist:Math.hypot(cx,cy),cx:cx,cy:cy,closing:(px*rvx+py*rvy)<0,rDot:rDot};
}
function generateConvoy(seed){
 var r=rng(seed*4219+7), count=P.cols*P.rows;
 var halfW=(P.cols-1)*P.dx/2, halfH=(P.rows-1)*P.dy/2;
 var ships=[], tries=0;
 while(ships.length<count&&tries<count*250){
  tries++;
  var x=(r()*2-1)*halfW, y=(r()*2-1)*halfH;
  var ok=true;
  for(var k=0;k<ships.length;k++){
   if(dist(x,y,ships[k].x,ships[k].y)<P.minSep){ok=false;break;}
  }
  if(ok)ships.push({x:x,y:y,sunkAt:Infinity});
 }
 return{ships:ships,halfW:halfW,halfH:halfH};
}
/* Positions are held in the convoy's frame: x ahead, y to starboard. */
function simulate(cfg,seed,record){
 var setup=rng(seed*7919+1), chance=rng(seed*104729+2), i;
 var conv=generateConvoy(seed), ships=conv.ships, halfW=conv.halfW, halfH=conv.halfH;
 var subs=[];
 for(i=0;i<cfg.subs;i++){
  var brg=(setup()*2-1)*110*Math.PI/180, far=8500+setup()*2500, off=700+setup()*1800;
  var ex=Math.cos(brg), ey=Math.sin(brg);
  var edge=Math.min(halfW/Math.max(Math.abs(ex),1e-6),halfH/Math.max(Math.abs(ey),1e-6));
  subs.push({id:i+1,x:ex*(edge+far),y:ey*(edge+far),fx:ex*(edge+off),fy:ey*(edge+off),start:setup()*900,state:"surfaced",spotted:false,lastSeen:-1,hunter:null,attacks:0,diveAt:0,vx:0,vy:0,gvx:0,gvy:0,stw:0,hdg:Math.PI});
 }
 var escorts=[];
 for(i=0;i<cfg.escorts;i++){
  var a=2*Math.PI*i/cfg.escorts, sx=(halfW+2500)*Math.cos(a), sy=(halfH+2500)*Math.sin(a);
  escorts.push({id:i+1,x:sx,y:sy,sx:sx,sy:sy,target:null,cool:0,until:0,v:i===0?P.ddSpeed:P.pfSpeed,name:i===0?"Greyhound":"Escort "+(i+1),vx:0,vy:0,gvx:VC,gvy:0,stw:0,hdg:0});
 }
 var torps=[], fireSolutions=[], frames=[], log=[], fired=0, kills=0;
 function say(t,m,c){if(record)log.push({t:t,m:m,c:c});}
 function steer(o,tx,ty,water){
  var d=dist(o.x,o.y,tx,ty);
  if(d<1){o.vx=-VC;o.vy=0;o.gvx=VC;o.gvy=0;o.stw=0;return;}
  var ux=(tx-o.x)/d, uy=(ty-o.y)/d, b=VC*ux;
  var disc=b*b+water*water-VC*VC, s=disc>0?Math.max(0,-b+Math.sqrt(disc)):0;
  if(s===0){o.x-=VC*DT;o.vx=-VC;o.vy=0;o.gvx=0;o.gvy=0;o.stw=0;o.hdg=Math.PI;return;}
  var step=Math.min(s*DT,d), actualS=step/DT;
  var cmdWx=ux*water+VC, cmdWy=uy*water;
  o.x+=ux*step; o.y+=uy*step;
  o.vx=ux*actualS; o.vy=uy*actualS;
  o.gvx=cmdWx; o.gvy=cmdWy;
  o.stw=water;
  if(d>25)o.hdg=Math.atan2(cmdWy,cmdWx);
 }
 function fire(u,t){
  var best=null, bd=Infinity;
  ships.forEach(function(s){var d=dist(u.x,u.y,s.x,s.y);if(s.sunkAt>t&&d<bd){bd=d;best=s;}});
  if(!best||bd>P.torpRange*0.8)return false;
  var spd=VC+gauss(chance)*1*KN, crs=gauss(chance)*8*Math.PI/180;
  var vx=spd*Math.cos(crs), vy=spd*Math.sin(crs), rx=best.x-u.x, ry=best.y-u.y;
  var A=vx*vx+vy*vy-P.torpV*P.torpV, B=2*(rx*vx+ry*vy), C=rx*rx+ry*ry;
  var disc=B*B-4*A*C;
  var ti=disc>=0?(-B-Math.sqrt(disc))/(2*A):bd/P.torpV;
  if(!isFinite(ti)||ti<0)ti=bd/P.torpV;
  var aim=Math.atan2(ry+vy*ti,rx+vx*ti);
  var halfSpread=((P.salvo-1)/2)*2*Math.PI/180;
  if(record)fireSolutions.push({uId:u.id,x:u.x,y:u.y,tx:best.x+vx*ti,ty:best.y+vy*ti,aim:aim,spread:halfSpread,t0:t,t1:t+90});
  for(var k=0;k<P.salvo;k++){
   var th=aim+((k-(P.salvo-1)/2)*2+gauss(chance))*Math.PI/180;
   var wx=P.torpV*Math.cos(th), wy=P.torpV*Math.sin(th);
   var tmax=P.torpRange/P.torpV, hit=null, th_t=tmax;
   ships.forEach(function(s){
    if(Math.abs(wy)<1e-6)return;
    var tc=(s.y-u.y)/wy; if(tc<=150/P.torpV||tc>=th_t)return;
    var xt=u.x+(wx-VC)*tc;
    if(Math.abs(xt-s.x)<=P.shipLen/2&&s.sunkAt>t+tc-60){hit=s;th_t=tc;}
   });
   var isDud=chance()<P.dud;
   torps.push({x:u.x,y:u.y,vx:wx-VC,vy:wy,t0:t,t1:t+th_t,hit:hit,dud:isDud});
   if(hit&&!isDud)hit.sunkAt=Math.min(hit.sunkAt,t+th_t);
   fired++;
  }
  say(t,"U-"+u.id+" fires "+P.salvo+" torpedoes at "+(bd/1000).toFixed(1)+" km, sol "+radToDeg(aim).toFixed(0).padStart(3,"0")+"°","torp");
  return true;
 }
 function nearestFree(u){
  var best=null,bd=Infinity;
  escorts.forEach(function(e){var d=dist(e.x,e.y,u.x,u.y);if(!e.target&&d<bd){bd=d;best=e;}});
  return best;
 }
 for(var t=0;t<=T_END;t+=DT){
  subs.forEach(function(u){
   if(u.state==="sunk"||t<u.start){u.vx=-VC;u.vy=0;u.gvx=0;u.gvy=0;u.stw=0;return;}
   if(u.state==="surfaced"){
    steer(u,u.fx,u.fy,P.subSurf);
    var seen=false, nearest=Infinity;
    escorts.forEach(function(e){
     var d=dist(e.x,e.y,u.x,u.y); nearest=Math.min(nearest,d);
     var los=!cfg.los||hasLOS(e.x,e.y,u.x,u.y,ships,t,P.shipLen*0.42);
     if(!los)return;
     if(cfg.radar&&d<P.radar&&chance()<1-Math.exp(-DT/P.radarTau))seen=true;
     if(d<P.visual&&chance()<1-Math.exp(-DT/P.visualTau))seen=true;
    });
    if(seen){u.lastSeen=t;if(!u.spotted){u.spotted=true;say(t,"U-"+u.id+" detected on surface","esc");}}
    if(u.spotted&&nearest<3000){u.state="dived";u.diveAt=t;say(t,"U-"+u.id+" forced to dive (CPA threat)","esc");}
    else if(dist(u.x,u.y,u.fx,u.fy)<60){
     fire(u,t); u.state="dived"; u.diveAt=t; u.spotted=u.spotted||chance()<0.5;
    }
   }else{
    var dir=u.y>=0?1:-1;
    u.x-=VC*DT; u.y+=dir*P.subDived*DT;
    u.vx=-VC; u.vy=dir*P.subDived;
    u.gvx=0.001; u.gvy=dir*P.subDived;
    u.stw=P.subDived;
    u.hdg=Math.atan2(u.gvy,u.gvx);
   }
   if(u.spotted&&!u.hunter&&t-u.diveAt<600){var e=nearestFree(u);if(e){e.target=u;u.hunter=e;e.until=t+900;}}
  });
  escorts.forEach(function(e){
   var u=e.target;
   if(u&&(t>e.until||u.state==="sunk"||e.x<-halfW-9000)){e.target=null;u=null;}
   if(!u){steer(e,e.sx,e.sy,e.v);return;}
   steer(e,u.x,u.y,e.v);
   if(u.state==="dived"&&t>=e.cool&&dist(e.x,e.y,u.x,u.y)<200&&chance()<1-Math.exp(-DT/P.asdicTau)){
    e.cool=t+480; u.attacks++;
    if(chance()<P.killP){u.state="sunk";u.sunkAt=t;kills++;say(t,e.name+" depth charges: U-"+u.id+" destroyed","esc");}
    else say(t,e.name+" depth charges U-"+u.id+": survives","esc");
    if(u.attacks>=3||u.state==="sunk")e.target=null;
   }
  });
  if(record)frames.push({
   t:t,
   e:escorts.map(function(e){return[e.x,e.y,e.vx,e.vy,e.stw,e.hdg,e.target?e.target.id:0,e.gvx,e.gvy];}),
   u:subs.map(function(u){return[u.x,u.y,t<u.start?"wait":u.state,u.vx,u.vy,u.stw,u.hdg,u.spotted?1:0,u.lastSeen,u.gvx,u.gvy];})
  });
 }
 var lost=ships.filter(function(s){return s.sunkAt<Infinity;}).length;
 if(record){
  ships.forEach(function(s){if(s.sunkAt<Infinity)log.push({t:s.sunkAt,m:"Merchant torpedoed",c:"sub"});});
  log.sort(function(a,b){return a.t-b.t;});
 }
 return{lost:lost,kills:kills,fired:fired,ships:ships,escorts:escorts,torps:torps,fireSolutions:fireSolutions,frames:frames,log:log};
}
/* ENGINE-END */
var $=function(id){return document.getElementById("boa-"+id);};
var COL={esc:"#38bdf8",sub:"#fb7185",torp:"#fbbf24",cpa:"#34d399",ship:"#cbd5e1",line:"#172c40",mute:"#7fa0ba",ink:"#dceaf5",bg:"#040b12"};
var run, now=0, playing=false, last=null, seed=1942, shown=-1, selected="U-1";
function cfg(){return{escorts:+$("ne").value,subs:+$("nu").value,radar:$("radar").checked,los:$("los").checked};}
function fit(c,h){
 var w=c.clientWidth||600, r=window.devicePixelRatio||1;
 if(c.width!==Math.round(w*r)||c.height!==Math.round(h*r)){c.width=Math.round(w*r);c.height=Math.round(h*r);c.style.height=h+"px";}
 var g=c.getContext("2d");g.setTransform(r,0,0,r,0,0);g.clearRect(0,0,w,h);return{g:g,w:w,h:h};
}
function vectorArrow(g,x0,y0,x1,y1,color,dashed){
 g.save();
 g.strokeStyle=color; g.fillStyle=color; g.lineWidth=1.4;
 if(dashed)g.setLineDash([4,3]);
 g.beginPath(); g.moveTo(x0,y0); g.lineTo(x1,y1); g.stroke();
 g.setLineDash([]);
 var ang=Math.atan2(y1-y0,x1-x0), hl=6;
 g.beginPath(); g.moveTo(x1,y1);
 g.lineTo(x1-hl*Math.cos(ang-0.45),y1-hl*Math.sin(ang-0.45));
 g.lineTo(x1-hl*Math.cos(ang+0.45),y1-hl*Math.sin(ang+0.45));
 g.closePath(); g.fill();
 g.restore();
}
function syncContacts(){
 var sel=$("contact"), prev=selected, opts=[];
 run.escorts.forEach(function(e){opts.push({id:"E-"+e.id,label:e.name+" (E-"+e.id+")"});});
 for(var i=1;i<=cfg().subs;i++)opts.push({id:"U-"+i,label:"U-"+i});
 sel.innerHTML=opts.map(function(o){return'<option value="'+o.id+'">'+o.label+'</option>';}).join("");
 if(opts.some(function(o){return o.id===prev;}))selected=prev;
 else selected=opts.length?opts[opts.length-1].id:"E-1";
 sel.value=selected;
}
function draw(){
 var c=$("plot"), w0=c.clientWidth||600, o=fit(c,Math.round(Math.max(340,w0*0.64))), g=o.g, w=o.w, h=o.h;
 var sc=Math.min(w/21000,h/14500), X=function(x){return w/2+x*sc;}, Y=function(y){return h/2+y*sc;};
 var f=Math.min(run.frames.length-1,Math.floor(now/DT));
 var F=run.frames[f], nx=run.frames[Math.min(f+1,run.frames.length-1)], q=(now%DT)/DT;
 var mix=function(a,b){return a+(b-a)*q;};

 var step=2000*sc, shift=((-VC*now*sc)%step+step)%step;
 g.strokeStyle=COL.line; g.lineWidth=1;
 for(var gx=(w/2)%step+shift-step;gx<w;gx+=step){g.beginPath();g.moveTo(gx,0);g.lineTo(gx,h);g.stroke();}
 for(var gy=(h/2)%step;gy<h;gy+=step){g.beginPath();g.moveTo(0,gy);g.lineTo(w,gy);g.stroke();}
 [3000,6000,9000].forEach(function(r){
  g.beginPath(); g.arc(w/2,h/2,r*sc,0,Math.PI*2);
  g.strokeStyle="rgba(127,160,186,0.16)"; g.stroke();
  g.fillStyle="rgba(127,160,186,0.45)"; g.font="10px ui-monospace,monospace";
  g.fillText((r/1000)+" km",w/2+r*sc+4,h/2-3);
 });
 g.strokeStyle="rgba(220,234,245,0.22)"; g.setLineDash([6,6]);
 g.beginPath(); g.moveTo(0,h/2); g.lineTo(w,h/2); g.moveTo(w/2,0); g.lineTo(w/2,h); g.stroke();
 g.setLineDash([]);

 var E=F.e.map(function(p,n){return{x:mix(p[0],nx.e[n][0]),y:mix(p[1],nx.e[n][1]),vx:p[2],vy:p[3],stw:p[4],hdg:lerpAngle(p[5],nx.e[n][5],q),tgt:p[6],gvx:p[7],gvy:p[8]};});
 var U=F.u.map(function(p,n){return{x:mix(p[0],nx.u[n][0]),y:mix(p[1],nx.u[n][1]),st:p[2],vx:p[3],vy:p[4],stw:p[5],hdg:lerpAngle(p[6],nx.u[n][6],q),spot:p[7],lastSeen:p[8],gvx:p[9],gvy:p[10]};});

 if($("rings").checked){
  var rr=($("radar").checked?P.radar:P.visual)*sc;
  E.forEach(function(p){
   g.beginPath(); g.arc(X(p.x),Y(p.y),rr,0,Math.PI*2);
   g.fillStyle="rgba(56,189,248,0.04)"; g.fill();
   g.strokeStyle="rgba(56,189,248,0.28)"; g.stroke();
  });
 }

 if($("trails").checked){
  var startF=Math.max(0,f-60);
  E.forEach(function(_,n){
   g.beginPath();
   for(var k=startF;k<=f;k+=2){var pt=run.frames[k].e[n];if(k===startF)g.moveTo(X(pt[0]),Y(pt[1]));else g.lineTo(X(pt[0]),Y(pt[1]));}
   g.strokeStyle="rgba(56,189,248,0.35)"; g.lineWidth=1; g.stroke();
  });
  U.forEach(function(u,n){
   if(u.st==="wait")return;
   g.beginPath(); var started=false;
   for(var k=startF;k<=f;k+=2){var pt=run.frames[k].u[n];if(pt[2]==="wait")continue;if(!started){g.moveTo(X(pt[0]),Y(pt[1]));started=true;}else g.lineTo(X(pt[0]),Y(pt[1]));}
   g.strokeStyle="rgba(251,113,133,0.35)"; g.stroke();
  });
 }

 run.ships.forEach(function(s){
  var x=s.sunkAt<=now?s.x-VC*(now-s.sunkAt):s.x, y=s.y;
  g.save(); g.translate(X(x),Y(y));
  if(s.sunkAt<=now){
   g.strokeStyle="#64748b"; g.beginPath(); g.moveTo(-4,-4); g.lineTo(4,4); g.moveTo(4,-4); g.lineTo(-4,4); g.stroke();
  }else{
   g.fillStyle=COL.ship; g.fillRect(-4.5,-2,9,4);
  }
  g.restore();
 });

 if($("cpa-toggle").checked){
  run.fireSolutions.forEach(function(fs){
   if(now<fs.t0||now>fs.t1)return;
   var alpha=1-(now-fs.t0)/(fs.t1-fs.t0), r=3200*sc;
   g.save(); g.globalAlpha=0.55*alpha;
   g.strokeStyle=COL.torp; g.fillStyle="rgba(251,191,36,0.08)";
   g.beginPath(); g.moveTo(X(fs.x),Y(fs.y));
   g.arc(X(fs.x),Y(fs.y),r,fs.aim-fs.spread,fs.aim+fs.spread);
   g.closePath(); g.fill(); g.stroke();
   g.restore();
  });
 }

 run.torps.forEach(function(tp){
  if(now<tp.t0||now>tp.t1)return;
  var dt=now-tp.t0, tail=Math.min(dt,55), x=tp.x+tp.vx*dt, y=tp.y+tp.vy*dt;
  g.beginPath(); g.moveTo(X(x-tp.vx*tail),Y(y-tp.vy*tail)); g.lineTo(X(x),Y(y));
  g.strokeStyle=COL.torp; g.lineWidth=1.6; g.stroke(); g.lineWidth=1;
 });

 var vScale=240;
 E.forEach(function(e,n){
  var px=X(e.x), py=Y(e.y), isSel=selected===("E-"+(n+1));
  if($("vectors").checked)vectorArrow(g,px,py,X(e.x+e.gvx*vScale),Y(e.y+e.gvy*vScale),COL.esc,false);
  g.save(); g.translate(px,py); g.rotate(e.hdg);
  g.strokeStyle=COL.esc; g.fillStyle=isSel?COL.esc:COL.bg; g.lineWidth=isSel?2.2:1.5;
  var len=n===0?9.5:7.5;
  g.beginPath(); g.moveTo(len,0); g.lineTo(-5,-4.5); g.lineTo(-2.5,0); g.lineTo(-5,4.5); g.closePath();
  g.fill(); g.stroke();
  g.restore();
  g.fillStyle=COL.ink; g.font="10.5px ui-monospace,monospace";
  g.fillText(n===0?"G(E-1)":"E-"+(n+1),px+9,py-6);
 });

 U.forEach(function(u,n){
  if(u.st==="wait")return;
  var px=X(u.x), py=Y(u.y), isSel=selected===("U-"+(n+1));
  var cpa=computeCPA(u.x,u.y,u.vx,u.vy,600);
  var cbdr=u.st==="surfaced"&&cpa.closing&&cpa.cpaDist<1800;
  var age=u.lastSeen>=0?Math.max(0,now-u.lastSeen):600;
  var sig=u.st==="dived"?Math.min(1800,320+age*1.4):Math.min(900,120+age*0.6);
  if($("cpa-toggle").checked&&u.st!=="sunk"){
   if(isSel||cbdr)vectorArrow(g,px,py,X(cpa.cx),Y(cpa.cy),cbdr?COL.cpa:"rgba(52,211,153,0.45)",true);
   if(u.spot&&(isSel||u.st==="dived")){
    var eAng=Math.atan2(u.y,u.x);
    g.save(); g.translate(px,py); g.rotate(eAng);
    g.beginPath(); g.ellipse(0,0,sig*sc*1.4,sig*sc*0.55,0,0,Math.PI*2);
    g.fillStyle="rgba(52,211,153,0.08)"; g.strokeStyle="rgba(52,211,153,0.55)"; g.setLineDash([3,3]);
    g.fill(); g.stroke(); g.restore();
   }
  }
  if(u.st==="sunk"){
   g.strokeStyle=COL.sub; g.lineWidth=1.8;
   g.beginPath(); g.moveTo(px-5,py-5); g.lineTo(px+5,py+5); g.moveTo(px+5,py-5); g.lineTo(px-5,py+5); g.stroke();
   return;
  }
  if($("vectors").checked)vectorArrow(g,px,py,X(u.x+u.gvx*vScale),Y(u.y+u.gvy*vScale),COL.sub,false);
  g.save(); g.translate(px,py); g.rotate(u.hdg);
  g.strokeStyle=cbdr?COL.cpa:COL.sub; g.fillStyle=u.st==="dived"?"rgba(251,113,133,0.18)":COL.sub; g.lineWidth=isSel?2.2:1.4;
  g.beginPath(); g.moveTo(7.5,0); g.lineTo(-5.5,-3.2); g.lineTo(-5.5,3.2); g.closePath();
  g.fill(); g.stroke();
  g.restore();
  g.fillStyle=COL.sub; g.font="10.5px ui-monospace,monospace";
  g.fillText("U-"+(n+1)+(u.st==="dived"?" [D]":" [S]"),px+8,py+11);
 });

 g.fillStyle=COL.mute; g.strokeStyle=COL.mute; g.font="11px ui-monospace,monospace";
 g.beginPath(); g.moveTo(12,h-14); g.lineTo(12+2000*sc,h-14); g.stroke();
 g.fillText("2.0 km",12,h-20);
 g.fillText("DATUM CRS 090° (8.0 kn)  VEC = 4 min",w-255,18);

 var tmaRows=[];
 if(selected.indexOf("E-")==0){
  var ei=parseInt(selected.slice(2),10)-1, e=E[ei];
  if(e){
   var rngC=Math.hypot(e.x,e.y), brgC=radToDeg(Math.atan2(e.y,e.x));
   tmaRows=[
    ["Unit",run.escorts[ei].name],
    ["STW / COG",(e.stw/KN).toFixed(1)+" kn / "+radToDeg(e.hdg).toFixed(0).padStart(3,"0")+"°"],
    ["Rel v_x, v_y",(e.vx/KN).toFixed(1)+", "+(e.vy/KN).toFixed(1)+" kn"],
    ["Datum R / BRG",(rngC/1000).toFixed(2)+" km / "+brgC.toFixed(0).padStart(3,"0")+"°"],
    ["Tasking",e.tgt?("Intercept U-"+e.tgt):"Station-keep"]
   ];
  }
 }else{
  var ui=parseInt(selected.slice(2),10)-1, u=U[ui];
  if(u){
   var nearestM=null, minD=Infinity;
   run.ships.forEach(function(s){if(s.sunkAt>now){var d=dist(u.x,u.y,s.x,s.y);if(d<minD){minD=d;nearestM=s;}}});
   var relBrg=nearestM?wrap180(radToDeg(Math.atan2(nearestM.y-u.y,nearestM.x-u.x))):0;
   var aob=nearestM?Math.abs(wrap180(relBrg-180)):0;
   var cpa=computeCPA(u.x,u.y,u.vx,u.vy,600);
   var cbdr=u.st==="surfaced"&&cpa.closing&&cpa.cpaDist<1800;
   var age=u.lastSeen>=0?Math.max(0,Math.round(now-u.lastSeen)):null;
   var sig=u.st==="dived"?Math.min(1800,320+Math.max(0,now-(u.lastSeen>=0?u.lastSeen:0))*1.4):Math.min(900,120+Math.max(0,now-(u.lastSeen>=0?u.lastSeen:0))*0.6);
   tmaRows=[
    ["Unit","U-"+(ui+1)+" ("+u.st.toUpperCase()+")"],
    ["TMA Age",age===null?"NO FIX":(age+" s")],
    ["STW / COG",(u.stw/KN).toFixed(1)+" kn / "+radToDeg(u.hdg).toFixed(0).padStart(3,"0")+"°"],
    ["R-dot / Rel BRG",(cpa.rDot/KN).toFixed(1)+" kn / "+relBrg.toFixed(0)+"°"],
    ["AOB (nearest)",nearestM?(aob.toFixed(0)+"° ("+(minD/1000).toFixed(1)+" km)"):"N/A"],
    ["CPA / TCPA",(cpa.cpaDist/1000).toFixed(2)+" km / "+Math.round(cpa.tcpa)+" s"],
    ["B-scan σ_r",u.spot?("±"+(sig/1000).toFixed(2)+" km"):"UNLOCATED"],
    ["Collision Risk",cbdr?'<span class="warn">CBDR / INTERCEPT</span>':'<span class="ok">'+(cpa.closing?"CLOSING":"OPENING")+'</span>']
   ];
  }
 }
 $("tma").innerHTML=tmaRows.map(function(r){return"<span>"+r[0]+"</span><span>"+r[1]+"</span>";}).join("");

 var lost=run.ships.filter(function(s){return s.sunkAt<=now;}).length, m=Math.floor(now/60), s=Math.floor(now%60);
 $("t").textContent=(m<10?"0":"")+m+":"+(s<10?"0":"")+s;
 $("lost").textContent=lost+" / "+run.ships.length;
 $("fired").textContent=run.torps.filter(function(x){return x.t0<=now;}).length;
 $("kills").textContent=run.log.filter(function(x){return x.t<=now&&/destroyed/.test(x.m);}).length;
 var items=run.log.filter(function(x){return x.t<=now;});
 if(items.length!==shown){
  shown=items.length;
  $("log").innerHTML=items.length?items.slice().reverse().map(function(x){var mm=Math.floor(x.t/60);return'<div style="color:'+COL[x.c]+'">+'+String(mm).padStart(2,"0")+"m  "+x.m+"</div>";}).join(""):'<div style="color:'+COL.mute+'">Convoy entering the air gap. Press Play.</div>';
 }
 $("scrub").value=Math.round(1000*now/T_END);
}

$("plot").onclick=function(ev){
 var c=$("plot"), rect=c.getBoundingClientRect(), px=ev.clientX-rect.left, py=ev.clientY-rect.top;
 var w=rect.width, h=c.clientHeight, sc=Math.min(w/21000,h/14500);
 var X=function(x){return w/2+x*sc;}, Y=function(y){return h/2+y*sc;};
 var f=Math.min(run.frames.length-1,Math.floor(now/DT)), F=run.frames[f];
 var bestId=null, bestD=22;
 F.e.forEach(function(p,n){var d=Math.hypot(px-X(p[0]),py-Y(p[1]));if(d<bestD){bestD=d;bestId="E-"+(n+1);}});
 F.u.forEach(function(p,n){if(p[2]==="wait")return;var d=Math.hypot(px-X(p[0]),py-Y(p[1]));if(d<bestD){bestD=d;bestId="U-"+(n+1);}});
 if(bestId){selected=bestId;$("contact").value=bestId;draw();}
};
$("contact").onchange=function(){selected=this.value;draw();};
function setPlaying(v){playing=v;last=null;$("play").textContent=v?"Pause":"Play";if(v)requestAnimationFrame(tick);}
function tick(ts){
 if(!playing)return;
 if(last!==null)now=Math.min(T_END,now+(ts-last)/1000*+$("speed").value);
 last=ts;draw();
 if(now>=T_END){setPlaying(false);return;}
 requestAnimationFrame(tick);
}
function load(){setPlaying(false);now=0;shown=-1;run=simulate(cfg(),seed,true);syncContacts();draw();}
$("play").onclick=function(){if(now>=T_END){now=0;}setPlaying(!playing);};
$("rew").onclick=function(){setPlaying(false);now=0;draw();};
$("scrub").oninput=function(){now=this.value/1000*T_END;draw();};
["rings","vectors","trails","cpa-toggle"].forEach(function(id){$(id).onchange=draw;});
$("los").onchange=function(){load();if(mcData)charts();};
$("new").onclick=function(){seed=Math.floor(Math.random()*1e6);load();};
$("ne").oninput=function(){$("ne-v").textContent=this.value;load();if(mcData)charts();};
$("nu").oninput=function(){$("nu-v").textContent=this.value;load();};
$("nu").onchange=monteCarlo;
$("radar").onchange=function(){load();if(mcData)charts();};
window.addEventListener("resize",function(){draw();if(mcData)charts();});

/* ---------- Monte Carlo ---------- */
var N=100, mcData=null, job=0;
function monteCarlo(){
 var mine=++job, subs=+$("nu").value, queue=[], out={on:[],off:[]}, qi=0, trial=0, acc=null;
 mcData=null;
 for(var e=1;e<=8;e++){queue.push([e,true]);queue.push([e,false]);}
 function chunk(){
  if(mine!==job)return;
  var start=Date.now();
  while(Date.now()-start<30&&qi<queue.length){
   if(!acc)acc={sum:0,sq:0,zero:0,kill:0,hist:[]};
   var r=simulate({escorts:queue[qi][0],subs:subs,radar:queue[qi][1],los:$("los").checked},trial+1,false);
   acc.sum+=r.lost;acc.sq+=r.lost*r.lost;if(r.lost===0)acc.zero++;if(r.kills)acc.kill++;acc.hist[r.lost]=(acc.hist[r.lost]||0)+1;
   if(++trial===N){
    var mean=acc.sum/N, p=acc.zero/N;
    out[queue[qi][1]?"on":"off"].push({mean:mean,ci:1.96*Math.sqrt(Math.max(0,acc.sq/N-mean*mean)/N),p:p,pci:1.96*Math.sqrt(p*(1-p)/N),kill:acc.kill/N,hist:acc.hist});
    qi++;trial=0;acc=null;
   }
  }
  document.getElementById("boa-prog").textContent=qi<queue.length?"Running simulations… "+Math.round(100*(qi*N+trial)/(queue.length*N))+"%":(queue.length*N).toLocaleString()+" engagements simulated, "+subs+" U-boat"+(subs>1?"s":"")+" per attack";
  if(qi<queue.length)setTimeout(chunk,0);else{mcData=out;charts();}
 }
 chunk();
}
function axes(id,title,ymax,fmt,xlabels){
 var o=fit($(id),230), g=o.g, L=44, R=10, T=42, B=24, pw=o.w-L-R, ph=o.h-T-B;
 g.font="600 13px system-ui";g.fillStyle=COL.ink;g.fillText(title,4,14);g.font="11px system-ui";
 for(var i=0;i<=4;i++){var y=T+ph-ph*i/4;g.strokeStyle=COL.line;g.beginPath();g.moveTo(L,y);g.lineTo(L+pw,y);g.stroke();g.fillStyle=COL.mute;g.textAlign="right";g.fillText(fmt(ymax*i/4),L-6,y+4);}
 g.textAlign="center";xlabels.forEach(function(s,i){g.fillText(s,L+pw*(i+0.5)/xlabels.length,o.h-8);});g.textAlign="left";
 return{g:g,X:function(i){return L+pw*(i+0.5)/xlabels.length;},Y:function(v){return T+ph-ph*v/ymax;},bw:pw/xlabels.length};
}
function lines(id,title,key,ci,ymax,fmt){
 var a=axes(id,title,ymax,fmt,[1,2,3,4,5,6,7,8].map(function(n){return n+" esc";})), g=a.g;
 [["on",COL.esc,"With radar"],["off",COL.torp,"Without radar"]].forEach(function(s,si){
  var d=mcData[s[0]];
  g.beginPath();d.forEach(function(p,i){var y=a.Y(Math.min(ymax,p[key]+p[ci]));if(i)g.lineTo(a.X(i),y);else g.moveTo(a.X(i),y);});
  for(var i=7;i>=0;i--)g.lineTo(a.X(i),a.Y(Math.max(0,d[i][key]-d[i][ci])));
  g.closePath();g.globalAlpha=0.22;g.fillStyle=s[1];g.fill();g.globalAlpha=1;
  g.beginPath();d.forEach(function(p,i){if(i)g.lineTo(a.X(i),a.Y(p[key]));else g.moveTo(a.X(i),a.Y(p[key]));});g.strokeStyle=s[1];g.lineWidth=2;g.stroke();g.lineWidth=1;
  d.forEach(function(p,i){g.fillStyle=s[1];g.beginPath();g.arc(a.X(i),a.Y(p[key]),3,0,7);g.fill();});
  g.fillStyle=s[1];g.fillText("● "+s[2],48+si*110,31);
 });
}
function charts(){
 var all=mcData.on.concat(mcData.off), top=function(k,c){return Math.max.apply(null,all.map(function(d){return d[k]+d[c];}));};
 lines("c1","Mean merchant ships lost per attack","mean","ci",Math.max(1,Math.ceil(top("mean","ci"))),function(v){return v.toFixed(1);});
 var pm=Math.min(1,Math.max(0.2,Math.ceil(top("p","pci")*5)/5));
 lines("c2","Chance of losing no ships","p","pci",pm,function(v){return Math.round(v*100)+"%";});
 var ne=+$("ne").value, h=mcData[$("radar").checked?"on":"off"][ne-1].hist, vals=[];
 for(var i=0;i<h.length;i++)vals.push((h[i]||0)/N);
 var a=axes("c3","Ships lost: spread of outcomes ("+ne+" escorts, radar "+($("radar").checked?"on":"off")+")",Math.ceil(Math.max.apply(null,vals)/0.4)*0.4,function(v){return Math.round(v*100)+"%";},vals.map(function(_,i){return String(i);}));
 vals.forEach(function(v,i){a.g.fillStyle=COL.sub;a.g.fillRect(a.X(i)-a.bw*0.35,a.Y(v),a.bw*0.7,a.Y(0)-a.Y(v));});
 $("table").innerHTML='<table style="width:100%;border-collapse:collapse;text-align:right;color:'+COL.ink+'"><tr style="color:'+COL.mute+'"><th>Escorts</th><th>Lost (radar)</th><th>Lost (no radar)</th><th>No loss (radar)</th><th>A U-boat sunk (radar)</th></tr>'+mcData.on.map(function(d,i){return"<tr><td>"+(i+1)+"</td><td>"+d.mean.toFixed(2)+" ± "+d.ci.toFixed(2)+"</td><td>"+mcData.off[i].mean.toFixed(2)+" ± "+mcData.off[i].ci.toFixed(2)+"</td><td>"+(100*d.p).toFixed(1)+"%</td><td>"+(100*d.kill).toFixed(1)+"%</td></tr>";}).join("")+"</table>";
}
load();
monteCarlo();
})();
</script>

## How the model works

Each run covers one hour of a night attack on 45 merchants placed with minimum-separation spacing inside a convoy envelope. U-boats close on the surface from ahead or the beams, fire a fan of four torpedoes, then dive. A boat that has been detected and has an escort within 3 km dives and gives up its attack. Escorts hold stations on a ring around the convoy, chase detected boats and attack them with depth charges. Torpedo hits are computed from geometry, not drawn from a fixed hit probability, so a shot that misses its target can strike a ship behind it.

### AI Usage Disclosure

This simulation, tactical plot, and accompanying write-up were developed in collaboration with Claude, Gemini, and OpenAI models, with all model assumptions and design decisions directed by the author.