// Signal X Zone - Telegram scanner bot (Cloudflare Worker, single file).
// Secrets (Settings > Variables and Secrets): BOT_TOKEN, WEBHOOK_SECRET, SETUP_KEY, OWNER_ID, FIREBASE_SA
// KV binding named KV. Never put real values in this file.
const SITE = "https://numb-san.github.io/numb/signals/app.html";
const PROJECT = "numb-99fd9";
const CAP_DAY = 6, CAP_WEEK = 30, USER_PER_HOUR = 10;
const A = (n, s, c, k) => ({ n, s, c, k });
const CATS = {
  forex: ["💱 فوركس", [A("EUR/USD","EURUSD=X",.010,"forex"),A("GBP/USD","GBPUSD=X",.012,"forex"),A("USD/JPY","JPY=X",.010,"forex"),A("AUD/USD","AUDUSD=X",.012,"forex"),A("USD/CAD","USDCAD=X",.012,"forex"),A("USD/CHF","USDCHF=X",.012,"forex"),A("NZD/USD","NZDUSD=X",.015,"forex"),A("EUR/JPY","EURJPY=X",.015,"forex"),A("GBP/JPY","GBPJPY=X",.020,"forex"),A("EUR/GBP","EURGBP=X",.015,"forex")]],
  crypto: ["₿ كريبتو", [A("BTC","BTC-USD",.05,"crypto"),A("ETH","ETH-USD",.07,"crypto"),A("SOL","SOL-USD",.10,"crypto"),A("XRP","XRP-USD",.10,"crypto"),A("BNB","BNB-USD",.10,"crypto")]],
  stocks: ["📈 أسهم", [A("AAPL","AAPL",.03,"stocks"),A("NVDA","NVDA",.03,"stocks"),A("TSLA","TSLA",.05,"stocks"),A("MSFT","MSFT",.03,"stocks"),A("AMZN","AMZN",.03,"stocks"),A("META","META",.03,"stocks")]],
  indices: ["📊 مؤشرات", [A("US100","NQ=F",.01,"indices"),A("US500","ES=F",.01,"indices"),A("US30","YM=F",.01,"indices"),A("US2000","RTY=F",.02,"indices")]],
  metals: ["🥇 معادن وطاقة", [A("الذهب","GC=F",.02,"forex"),A("الفضة","SI=F",.04,"forex"),A("النفط","CL=F",.03,"forex")]],
};
const ALL = Object.values(CATS).flatMap(x => x[1]);
const byKey = k => ALL.find(a => a.s === k);
const NAMES = { EMA: "EMA", MACD: "MACD+EMA200", RSI: "RSI/Bollinger", SR: "Breakout", FIB: "Fib", SMC: "SMC" };

// ---------- indicators ----------
const ema = (x, n) => { const k = 2 / (n + 1), o = new Array(x.length); let p = x[0]; for (let i = 0; i < x.length; i++) { p = i ? x[i] * k + p * (1 - k) : x[0]; o[i] = p; } return o; };
const wil = (x, n) => { const o = new Array(x.length), k = 1 / n; let p = x[0]; for (let i = 0; i < x.length; i++) { p = i ? x[i] * k + p * (1 - k) : x[0]; o[i] = p; } return o; };
function atr(d, n = 14) { const tr = d.c.map((_, i) => i ? Math.max(d.h[i] - d.l[i], Math.abs(d.h[i] - d.c[i - 1]), Math.abs(d.l[i] - d.c[i - 1])) : d.h[i] - d.l[i]); return wil(tr, n); }
function rsi(c, n = 14) { const u = [0], v = [0]; for (let i = 1; i < c.length; i++) { const x = c[i] - c[i - 1]; u.push(Math.max(x, 0)); v.push(Math.max(-x, 0)); } const a = wil(u, n), b = wil(v, n); return a.map((x, i) => 100 - 100 / (1 + x / b[i])); }
function adx(d, n = 14) { const L = d.c.length, p = [0], m = [0]; for (let i = 1; i < L; i++) { const up = d.h[i] - d.h[i - 1], dn = d.l[i - 1] - d.l[i]; p.push(up > dn && up > 0 ? up : 0); m.push(dn > up && dn > 0 ? dn : 0); } const a = atr(d, n), pi = wil(p, n).map((x, i) => 100 * x / a[i]), mi = wil(m, n).map((x, i) => 100 * x / a[i]); return wil(pi.map((x, i) => { const v = 100 * Math.abs(x - mi[i]) / (x + mi[i]); return isFinite(v) ? v : 0; }), n); }
const rmax = (x, n, f = 0) => x.map((_, i) => { if (i < n - 1 || i < f) return NaN; let m = -Infinity; for (let j = i - n + 1; j <= i; j++) if (x[j] > m) m = x[j]; return m; });
const rmin = (x, n, f = 0) => x.map((_, i) => { if (i < n - 1 || i < f) return NaN; let m = Infinity; for (let j = i - n + 1; j <= i; j++) if (x[j] < m) m = x[j]; return m; });
const sh = (x, k = 1) => x.map((_, i) => i >= k ? x[i - k] : NaN);
function rmean(x, n, f = 0) { return x.map((_, i) => { if (i < n - 1 || i < f) return NaN; let s = 0; for (let j = i - n + 1; j <= i; j++) s += x[j]; return s / n; }); }
function rstd(x, n, f = 0) { const m = rmean(x, n, f); return x.map((_, i) => { if (i < n - 1 || i < f) return NaN; let s = 0; for (let j = i - n + 1; j <= i; j++) s += (x[j] - m[i]) ** 2; return Math.sqrt(s / (n - 1)); }); }
const sgn = v => (v > 0) - (v < 0);

// ---------- data ----------
function mk(r) {
  const q = r.indicators.quote[0], o = { t: [], o: [], h: [], l: [], c: [] };
  (r.timestamp || []).forEach((t, i) => { if ([q.open[i], q.high[i], q.low[i], q.close[i]].some(v => v == null)) return; o.t.push(t); o.o.push(q.open[i]); o.h.push(q.high[i]); o.l.push(q.low[i]); o.c.push(q.close[i]); });
  return o;
}
async function yahoo(sym, iv, rg) {
  const u = `https://query1.finance.yahoo.com/v8/finance/chart/${encodeURIComponent(sym)}?interval=${iv}&range=${rg}`;
  const r = await fetch(u, { headers: { "User-Agent": "Mozilla/5.0" } });
  if (!r.ok) throw new Error("yahoo " + r.status);
  const j = await r.json(); if (!j.chart.result) throw new Error("no data");
  return mk(j.chart.result[0]);
}
function resample4(h1) {
  const o = { t: [], o: [], h: [], l: [], c: [] }; let k = null;
  for (let i = 0; i < h1.t.length; i++) {
    const b = Math.floor(h1.t[i] / 14400);
    if (b !== k) { k = b; o.t.push(b * 14400); o.o.push(h1.o[i]); o.h.push(h1.h[i]); o.l.push(h1.l[i]); o.c.push(h1.c[i]); }
    else { const j = o.t.length - 1; o.h[j] = Math.max(o.h[j], h1.h[i]); o.l[j] = Math.min(o.l[j], h1.l[i]); o.c[j] = h1.c[i]; }
  }
  return o;
}
// value of series (available at availT[k]) as of query time q (last k with availT<=q); no look-ahead
function asof(availT, vals, q) { let k = -1, lo = 0, hi = availT.length - 1; while (lo <= hi) { const m = (lo + hi) >> 1; if (availT[m] <= q) { k = m; lo = m + 1; } else hi = m - 1; } return k < 0 ? NaN : vals[k]; }

// ---------- six methods (port of the backtested rules) ----------
function computeSignals(h1, d1, LB) {
  const n1 = h1.c.length, h4 = resample4(h1), n4 = h4.c.length, f1 = LB ? Math.max(0, n1 - LB) : 0, f4 = LB ? Math.max(0, n4 - 6) : 0;
  const e20_4 = ema(h4.c, 20), e50_4 = ema(h4.c, 50), e200_4 = ema(h4.c, 200), adx4 = adx(h4), atr4 = atr(h4);
  const tr4v = e20_4.map((v, i) => sgn(v - e50_4[i]));
  const av4 = h4.t.map(t => t + 14400);
  const d1e = ema(d1.c, 50), trdv = d1.c.map((v, i) => sgn(v - d1e[i]));
  const avd = d1.t.map(t => t + 86400);
  const t1end = h1.t.map(t => t + 3600);
  const tr4 = t1end.map(q => asof(av4, tr4v, q)), adx4m = t1end.map(q => asof(av4, adx4, q)), atr4m = t1end.map(q => asof(av4, atr4, q)), trd1 = t1end.map(q => asof(avd, trdv, q));
  const trd4 = av4.map(q => asof(avd, trdv, q));
  const Z1 = () => new Array(n1).fill(0), Z4 = () => new Array(n4).fill(0);
  const S = {};
  // 1 EMA pullback (1H, ctx 4H)
  { const e = ema(h1.c, 20), s = Z1(); for (let i = Math.max(1, f1); i < n1; i++) { if (tr4[i] > 0 && h1.l[i] <= e[i] && h1.c[i] > e[i] && h1.c[i] > h1.o[i]) s[i] = 1; if (tr4[i] < 0 && h1.h[i] >= e[i] && h1.c[i] < e[i] && h1.c[i] < h1.o[i]) s[i] = -1; } S.EMA = ["1H", s]; }
  // 2 MACD + EMA200 (4H, ctx daily)
  { const m26 = ema(h4.c, 26), m12 = ema(h4.c, 12); const mc = m12.map((v, i) => v - m26[i]), sg = ema(mc, 9), s = Z4();
    for (let i = Math.max(1, f4); i < n4; i++) { const up = mc[i] > sg[i] && mc[i - 1] <= sg[i - 1], dn = sg[i] > mc[i] && sg[i - 1] <= mc[i - 1]; if (up && h4.c[i] > e200_4[i] && trd4[i] >= 0) s[i] = 1; if (dn && h4.c[i] < e200_4[i] && trd4[i] <= 0) s[i] = -1; } S.MACD = ["4H", s]; }
  // 3 RSI/Bollinger mean reversion (1H, ranging 4H)
  { const ma = rmean(h1.c, 20, f1 - 1), sd = rstd(h1.c, 20, f1 - 1), r = rsi(h1.c), s = Z1();
    for (let i = Math.max(21, f1); i < n1; i++) { const lo = ma[i - 1] - 2 * sd[i - 1], up = ma[i - 1] + 2 * sd[i - 1], lo2 = ma[i] - 2 * sd[i], up2 = ma[i] + 2 * sd[i];
      if (h1.c[i - 1] < lo && r[i - 1] < 30 && h1.c[i] > lo2 && adx4m[i] < 25) s[i] = 1; if (h1.c[i - 1] > up && r[i - 1] > 70 && h1.c[i] < up2 && adx4m[i] < 25) s[i] = -1; } S.RSI = ["1H", s]; }
  // 4 Support/resistance breakout with close (4H, ctx daily)
  { const hh = sh(rmax(h4.h, 20, f4 - 1)), ll = sh(rmin(h4.l, 20, f4 - 1)), s = Z4(); for (let i = Math.max(21, f4); i < n4; i++) { if (h4.c[i] > hh[i] && trd4[i] > 0) s[i] = 1; if (h4.c[i] < ll[i] && trd4[i] < 0) s[i] = -1; } S.SR = ["4H", s]; }
  // 5 Fibonacci 50-61.8 in trend (1H, ctx 4H)
  { const W = 48, s = Z1(); for (let i = Math.max(W - 1, f1); i < n1; i++) { let hi = -Infinity, lo = Infinity, ih = 0, il = 0; for (let j = i - W + 1; j <= i; j++) { if (h1.h[j] > hi) { hi = h1.h[j]; ih = j; } if (h1.l[j] < lo) { lo = h1.l[j]; il = j; } }
      const leg = hi - lo, a = atr4m[i]; if (!(leg > 2 * a)) continue;
      if (il < ih && tr4[i] > 0) { const zl = hi - .618 * leg, zh = hi - .5 * leg; if (h1.l[i] <= zh && h1.l[i] >= zl && h1.c[i] > h1.o[i] && h1.c[i] > zl) s[i] = 1; }
      if (ih < il && tr4[i] < 0) { const zl = lo + .5 * leg, zh = lo + .618 * leg; if (h1.h[i] >= zl && h1.h[i] <= zh && h1.c[i] < h1.o[i] && h1.c[i] < zh) s[i] = -1; } } S.FIB = ["1H", s]; }
  // 6 Simplified SMC: sweep of 24-bar extreme, MSS within 6 bars, FVG, ctx not against (1H)
  { const pl = sh(rmin(h1.l, 24, f1 - 12)), ph = sh(rmax(h1.h, 24, f1 - 12)), s = Z1(), swl = [], swh = [];
    for (let i = 0; i < n1; i++) { swl.push(h1.l[i] < pl[i] && h1.c[i] > pl[i]); swh.push(h1.h[i] > ph[i] && h1.c[i] < ph[i]); }
    for (let i = Math.max(30, f1); i < n1; i++) { let rl = false, rh = false; for (let j = i - 5; j <= i; j++) { if (swl[j]) rl = true; if (swh[j]) rh = true; }
      const mx = Math.max(...h1.h.slice(i - 5, i)), mn = Math.min(...h1.l.slice(i - 5, i));
      if (rl && h1.c[i] > mx && h1.l[i] > h1.h[i - 2] && trd1[i] >= 0 && tr4[i] >= 0) s[i] = 1;
      if (rh && h1.c[i] < mn && h1.h[i] < h1.l[i - 2] && trd1[i] <= 0 && tr4[i] <= 0) s[i] = -1; } S.SMC = ["1H", s]; }
  return { S, h4, atr4, ctx: { trd: trd1[n1 - 1], tr4: tr4[n1 - 1] }, t1end };
}
// Latest agreement. 1H votes valid for 4 bars, 4H votes valid 12h after their close.
let LBK = 12;
function analyze(h1, d1, full) {
  LBK = full ? 0 : 12;
  const { S, h4, atr4, ctx } = computeSignals(h1, d1, LBK), n1 = h1.c.length, now = h1.t[n1 - 1] + 3600, votes = {};
  for (const [k, [tf, s]] of Object.entries(S)) {
    let v = 0;
    if (tf === "1H") { for (let i = n1 - 1; i >= Math.max(0, n1 - 4); i--) if (s[i]) { v = s[i]; break; } }
    else { for (let i = s.length - 1; i >= Math.max(0, s.length - 4); i--) if (s[i] && h4.t[i] + 14400 <= now && now < h4.t[i] + 14400 + 43200) { v = s[i]; break; } }
    votes[k] = v;
  }
  const vals = Object.values(votes), buy = vals.filter(x => x > 0).length, sell = vals.filter(x => x < 0).length;
  const last = h1.c[n1 - 1], A4 = atr4[atr4.length - 1];
  const res = { votes, buy, sell, ctx, price: last, atr4: A4, setup: null };
  let dir = 0, n = 0;
  if (buy >= 2 && sell === 0 && (buy >= 3 ? ctx.trd > 0 : ctx.trd >= 0)) { dir = 1; n = buy; }
  if (sell >= 2 && buy === 0 && (sell >= 3 ? ctx.trd < 0 : ctx.trd <= 0)) { dir = -1; n = sell; }
  if (dir) { const risk = 1.5 * A4; res.setup = { dir: dir > 0 ? "BUY" : "SELL", n, entry: last, sl: last - dir * risk, tp1: last + dir * 2 * risk, methods: Object.keys(votes).filter(k => votes[k] === dir) }; }
  return res;
}
globalThis.__analyze = analyze; globalThis.__computeSignals = computeSignals;
const dec = p => p < 2 ? 5 : p < 200 ? 3 : 2;
const fmt = (x, p) => Number(x).toFixed(dec(p));

// ---------- Telegram ----------
const tg = (env, m, b) => fetch(`https://api.telegram.org/bot${env.BOT_TOKEN}/${m}`, { method: "POST", headers: { "content-type": "application/json" }, body: JSON.stringify(b) }).then(r => r.json());
const kbCats = () => ({ inline_keyboard: [Object.entries(CATS).slice(0, 2).map(([k, v]) => ({ text: v[0], callback_data: "c:" + k })), Object.entries(CATS).slice(2, 4).map(([k, v]) => ({ text: v[0], callback_data: "c:" + k })), [{ text: CATS.metals[0], callback_data: "c:metals" }], [{ text: "🌐 التطبيق", url: SITE }]] });
const kbAssets = k => { const l = CATS[k][1], rows = []; for (let i = 0; i < l.length; i += 2) rows.push(l.slice(i, i + 2).map(a => ({ text: a.n, callback_data: "a:" + a.s }))); rows.push([{ text: "⬅️ رجوع", callback_data: "home" }]); return { inline_keyboard: rows }; };
const HOME = "أهلاً 👋 دا ماسح تجريبي (paper) بقواعد ثابتة، مو نصيحة استثمارية.\nاشترك في التطبيق وتابع السجل الحقيقي:\n" + SITE + "\n\nاختار القسم:";
const NOTE = "⚠️ تجريبي، ماسح قواعد. السجل الحقيقي للنتائج في التطبيق.";

async function getAnalysis(env, a) {
  const bucket = Math.floor(Date.now() / 3600000), key = `an:${a.s}:${bucket}`;
  const c = await env.KV.get(key, "json"); if (c) return c;
  const [h1raw, d1] = await Promise.all([yahoo(a.s, "1h", "180d"), yahoo(a.s, "1d", "1y")]);
  const nowS = Date.now() / 1000, h1 = h1raw; // drop an unfinished last hourly candle
  if (h1.t.length && h1.t[h1.t.length - 1] + 3600 > nowS) for (const k of ["t", "o", "h", "l", "c"]) h1[k].pop();
  // drop an unfinished daily candle (today)
  const dayStart = Math.floor(nowS / 86400) * 86400; if (d1.t.length && d1.t[d1.t.length - 1] >= dayStart - 0) for (const k of ["t", "o", "h", "l", "c"]) d1[k].pop();
  const r = analyze(h1, d1); await env.KV.put(key, JSON.stringify(r), { expirationTtl: 3600 }); return r;
}
function dayKey() { return new Date().toISOString().slice(0, 10); }
function weekKey() { const d = new Date(); const j = new Date(Date.UTC(d.getUTCFullYear(), 0, 1)); return d.getUTCFullYear() + "w" + Math.floor((d - j) / 604800000); }
async function bump(env, k, ttl) { const v = (+(await env.KV.get(k)) || 0) + 1; await env.KV.put(k, String(v), { expirationTtl: ttl }); return v; }

async function handleAsset(env, chat, uid, key) {
  const a = byKey(key); if (!a) return;
  const rl = await bump(env, `rl:${uid}:${Math.floor(Date.now() / 3600000)}`, 4000);
  if (rl > USER_PER_HOUR) return tg(env, "sendMessage", { chat_id: chat, text: "كثرت الطلبات، جرّب بعد شوية." });
  let r; try { r = await getAnalysis(env, a); } catch (e) { return tg(env, "sendMessage", { chat_id: chat, text: "ما قدرت أجيب بيانات " + a.n + " هسه، جرّب بعد شوية." }); }
  if (!r.setup) { return tg(env, "sendMessage", { chat_id: chat, text: `${a.n}\nما في اتفاق كافي بين الطرق الآن، ما في صفقة.\n\n${NOTE}`, reply_markup: { inline_keyboard: [[{ text: "⬅️ القائمة", callback_data: "home" }]] } }); }
  const s = r.setup, p = s.entry;
  await tg(env, "sendMessage", { chat_id: chat, text: `📊 ${a.n}\nالنوع: ${s.dir === "BUY" ? "شراء 🟢" : "بيع 🔴"}\nوقف الخسارة: ${fmt(s.sl, p)}\nالهدف: ${fmt(s.tp1, p)}\nاتفاق ${s.n} طرق من 6\n\n${NOTE}`, reply_markup: { inline_keyboard: [[{ text: "⬅️ القائمة", callback_data: "home" }]] } });
  await queueForOwner(env, a, s, r);
}
async function queueForOwner(env, a, s, r) {
  const bucket = Math.floor(Date.now() / 3600000), dk = `dr:${a.s}:${s.dir}:${bucket}`;
  if (await env.KV.get(dk)) return;            // one draft per asset/direction/hour
  if (await env.KV.get(`open:${a.s}`)) return; // an open bot signal already exists for this asset
  const day = +(await env.KV.get("cnt:d:" + dayKey())) || 0, wk = +(await env.KV.get("cnt:w:" + weekKey())) || 0;
  if (day >= CAP_DAY || wk >= CAP_WEEK) return;
  const id = crypto.randomUUID().slice(0, 8);
  const d = { id, asset: a.n, sym: a.s, cls: a.k, dir: s.dir, entry: s.entry, sl: s.sl, tp1: s.tp1, n: s.n, methods: s.methods, cost: a.c, t: Date.now() };
  await env.KV.put("draft:" + id, JSON.stringify(d), { expirationTtl: 4 * 3600 }); await env.KV.put(dk, id, { expirationTtl: 3600 });
  const p = s.entry;
  await tg(env, "sendMessage", { chat_id: env.OWNER_ID, text: `🔔 مراجعة\n${a.n} | ${s.dir === "BUY" ? "شراء" : "بيع"}\nدخول ${fmt(s.entry, p)}\nوقف ${fmt(s.sl, p)}\nهدف ${fmt(s.tp1, p)}\nاتفاق ${s.n}/6: ${s.methods.map(m => NAMES[m]).join(", ")}\nتنتهي بعد 4 ساعات.`, reply_markup: { inline_keyboard: [[{ text: "✅ نشر", callback_data: "p:" + id }, { text: "❌ رفض", callback_data: "r:" + id }]] } });
}

// ---------- Firestore (service account) ----------
const b64u = b => btoa(String.fromCharCode(...new Uint8Array(b))).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
const b64s = s => b64u(new TextEncoder().encode(s));
async function token(env) {
  const sa = JSON.parse(env.FIREBASE_SA), now = Math.floor(Date.now() / 1000);
  const head = b64s(JSON.stringify({ alg: "RS256", typ: "JWT" })), claim = b64s(JSON.stringify({ iss: sa.client_email, scope: "https://www.googleapis.com/auth/datastore", aud: "https://oauth2.googleapis.com/token", iat: now, exp: now + 3000 }));
  const pem = sa.private_key.replace(/-----[^-]+-----/g, "").replace(/\s+/g, ""), der = Uint8Array.from(atob(pem), c => c.charCodeAt(0));
  const key = await crypto.subtle.importKey("pkcs8", der, { name: "RSASSA-PKCS1-v1_5", hash: "SHA-256" }, false, ["sign"]);
  const sig = await crypto.subtle.sign("RSASSA-PKCS1-v1_5", key, new TextEncoder().encode(head + "." + claim));
  const r = await fetch("https://oauth2.googleapis.com/token", { method: "POST", headers: { "content-type": "application/x-www-form-urlencoded" }, body: "grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Ajwt-bearer&assertion=" + head + "." + claim + "." + b64u(sig) });
  const j = await r.json(); if (!j.access_token) throw new Error("token " + JSON.stringify(j).slice(0, 100)); return j.access_token;
}
const fv = v => typeof v === "number" ? { doubleValue: v } : typeof v === "boolean" ? { booleanValue: v } : { stringValue: String(v) };
const BASE = `https://firestore.googleapis.com/v1/projects/${PROJECT}/databases/(default)/documents`;
async function publish(env, d) {
  const p = d.entry, rnd = x => +Number(x).toFixed(dec(p));
  const fields = { asset: d.asset, cls: d.cls, dir: d.dir, entry: rnd(d.entry), sl: rnd(d.sl), tp1: rnd(d.tp1), grade: d.n >= 3 ? "B" : "C", time: new Date().toISOString().replace(/\.\d+Z$/, "Z"), status: "open", note: `ماسح تجريبي (paper): اتفاق ${d.n} طرق من 6`, src: "bot-scan", sym: d.sym, cost: d.cost, paper: true };
  const body = { fields: Object.fromEntries(Object.entries(fields).map(([k, v]) => [k, fv(v)])) };
  const r = await fetch(BASE + "/signals", { method: "POST", headers: { authorization: "Bearer " + await token(env), "content-type": "application/json" }, body: JSON.stringify(body) });
  if (!r.ok) throw new Error("fs " + r.status + " " + (await r.text()).slice(0, 120));
  await bump(env, "cnt:d:" + dayKey(), 90000); await bump(env, "cnt:w:" + weekKey(), 700000); await env.KV.put(`open:${d.sym}`, "1", { expirationTtl: 72 * 3600 });
}
// Auto-close open bot signals against candles (hourly cron)
async function closeOpen(env) {
  const tk = await token(env), h = { authorization: "Bearer " + tk, "content-type": "application/json" };
  const q = await (await fetch(`https://firestore.googleapis.com/v1/projects/${PROJECT}/databases/(default)/documents:runQuery`, { method: "POST", headers: h, body: JSON.stringify({ structuredQuery: { from: [{ collectionId: "signals" }], where: { compositeFilter: { op: "AND", filters: [{ fieldFilter: { field: { fieldPath: "src" }, op: "EQUAL", value: { stringValue: "bot-scan" } } }, { fieldFilter: { field: { fieldPath: "status" }, op: "EQUAL", value: { stringValue: "open" } } }] } }, limit: 100 } }) })).json();
  for (const row of q) {
    const doc = row.document; if (!doc) continue; const f = Object.fromEntries(Object.entries(doc.fields).map(([k, v]) => [k, Object.values(v)[0]]));
    const t0 = Date.parse(f.time) / 1000, dir = f.dir === "BUY" ? 1 : -1, e = +f.entry, sl = +f.sl, tp = +f.tp1, risk = Math.abs(e - sl);
    let h1; try { h1 = await yahoo(f.sym, "1h", "5d"); } catch { continue; }
    let res = null;
    for (let i = 0; i < h1.t.length; i++) { if (h1.t[i] < t0) continue;
      const hitSl = dir > 0 ? h1.l[i] <= sl : h1.h[i] >= sl, hitTp = dir > 0 ? h1.h[i] >= tp : h1.l[i] <= tp;
      if (hitSl) { res = ["lost", "sl", -1 - (+f.cost || 0) / 100 * e / risk]; break; } if (hitTp) { res = ["won", "tp1", Math.abs(tp - e) / risk - (+f.cost || 0) / 100 * e / risk]; break; } }
    if (!res && Date.now() / 1000 - t0 > 72 * 3600) { const R = dir * (h1.c[h1.c.length - 1] - e) / risk - (+f.cost || 0) / 100 * e / risk; res = [R > 0 ? "won" : "lost", +R.toFixed(2), R]; }
    if (!res) continue;
    const name = doc.name, up = { fields: { status: { stringValue: res[0] }, result: typeof res[1] === "number" ? { doubleValue: res[1] } : { stringValue: res[1] }, closed_at: { stringValue: new Date().toISOString().replace(/\.\d+Z$/, "Z") }, r_net: { doubleValue: +res[2].toFixed(2) } } };
    await fetch(`https://firestore.googleapis.com/v1/${name}?updateMask.fieldPaths=status&updateMask.fieldPaths=result&updateMask.fieldPaths=closed_at&updateMask.fieldPaths=r_net`, { method: "PATCH", headers: h, body: JSON.stringify(up) });
    await env.KV.delete(`open:${f.sym}`);
  }
}

// ---------- entry points ----------
async function update(env, u) {
  if (u.message) {
    const m = u.message, chat = m.chat.id, txt = (m.text || "").trim();
    if (txt.startsWith("/start") || txt.startsWith("/menu")) return tg(env, "sendMessage", { chat_id: chat, text: HOME, reply_markup: kbCats(), disable_web_page_preview: true });
    if (txt === "/id") return tg(env, "sendMessage", { chat_id: chat, text: "رقمك: " + m.from.id });
    return tg(env, "sendMessage", { chat_id: chat, text: "اضغط /start للقائمة." });
  }
  if (u.callback_query) {
    const q = u.callback_query, chat = q.message.chat.id, mid = q.message.message_id, d = q.data || "", uid = q.from.id;
    await tg(env, "answerCallbackQuery", { callback_query_id: q.id });
    if (d === "home") return tg(env, "editMessageText", { chat_id: chat, message_id: mid, text: HOME, reply_markup: kbCats(), disable_web_page_preview: true });
    if (d.startsWith("c:") && CATS[d.slice(2)]) return tg(env, "editMessageText", { chat_id: chat, message_id: mid, text: CATS[d.slice(2)][0] + "\nاختار:", reply_markup: kbAssets(d.slice(2)) });
    if (d.startsWith("a:")) return handleAsset(env, chat, uid, d.slice(2));
    if (d[0] === "p" || d[0] === "r") {
      if (String(uid) !== String(env.OWNER_ID)) return;               // owner only
      const id = d.slice(2), dr = await env.KV.get("draft:" + id, "json");
      if (!dr) return tg(env, "editMessageText", { chat_id: chat, message_id: mid, text: "انتهت صلاحية المسودة أو اتعالجت." });
      await env.KV.delete("draft:" + id);                              // consume first: no double publish
      if (d[0] === "r") return tg(env, "editMessageText", { chat_id: chat, message_id: mid, text: "❌ رُفضت: " + dr.asset });
      try { await publish(env, dr); return tg(env, "editMessageText", { chat_id: chat, message_id: mid, text: "✅ نُشرت في التطبيق: " + dr.asset }); }
      catch (e) { await env.KV.put("draft:" + id, JSON.stringify(dr), { expirationTtl: 3600 }); return tg(env, "sendMessage", { chat_id: chat, text: "فشل النشر، المسودة محفوظة. جرّب الزر تاني. (" + String(e.message).slice(0, 80) + ")" }); }
    }
  }
}
export default {
  async fetch(req, env, ctx) {
    const url = new URL(req.url);
    if (url.pathname === "/setup" && url.searchParams.get("key") === env.SETUP_KEY) {
      const r = await tg(env, "setWebhook", { url: url.origin + "/tg", secret_token: env.WEBHOOK_SECRET, allowed_updates: ["message", "callback_query"] });
      return new Response(JSON.stringify(r));
    }
    if (url.pathname === "/tg" && req.method === "POST") {
      if (req.headers.get("x-telegram-bot-api-secret-token") !== env.WEBHOOK_SECRET) return new Response("no", { status: 403 });
      const u = await req.json(); ctx.waitUntil(update(env, u).catch(() => {})); return new Response("ok");
    }
    return new Response("Signal X Zone bot");
  },
  async scheduled(ev, env, ctx) { ctx.waitUntil(closeOpen(env).catch(() => {})); },
};
