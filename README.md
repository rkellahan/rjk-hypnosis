/* ===========================================================
   The Discernment Protocol / RJK Hypnosis — shared site styles
   =========================================================== */

:root {
  --ink: #0d0b09;
  --panel: #1a1611;
  --panel-2: #221c15;
  --cream: #f2ecdd;
  --muted: #ada396;
  --oxblood: #7a2e27;
  --oxblood-bright: #a8443a;
  --brass: #a9813f;
  --brass-bright: #c9a25f;
  --rule: rgba(242, 236, 221, 0.12);

  --display: "Vollkorn", serif;
  --body: "Lora", serif;
  --mono: "JetBrains Mono", monospace;
}

* { box-sizing: border-box; }

html { scroll-behavior: smooth; }

body {
  margin: 0;
  background: var(--ink);
  color: var(--cream);
  font-family: var(--body);
  font-size: 17px;
  line-height: 1.65;
  -webkit-font-smoothing: antialiased;
}

img { max-width: 100%; display: block; }

a { color: inherit; }

.wrap {
  max-width: 720px;
  margin: 0 auto;
  padding: 0 24px;
}

/* ---------------- Nav ---------------- */
.nav {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgba(13, 11, 9, 0.88);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--rule);
}
.nav-inner {
  max-width: 720px;
  margin: 0 auto;
  padding: 16px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.nav-brand {
  font-family: var(--mono);
  font-size: 12px;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--cream);
  text-decoration: none;
}
.nav-links {
  display: flex;
  gap: 28px;
  font-family: var(--mono);
  font-size: 12px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
}
.nav-links a {
  text-decoration: none;
  color: var(--muted);
  transition: color 0.2s ease;
}
.nav-links a:hover, .nav-links a.active { color: var(--brass-bright); }

/* ---------------- Hero ---------------- */
.hero {
  position: relative;
  padding: 100px 0 90px;
  overflow: hidden;
}
.hero-art {
  position: absolute;
  top: 0; right: -60px;
  width: 420px;
  height: 100%;
  object-fit: cover;
  object-position: top;
  opacity: 0.55;
  -webkit-mask-image: linear-gradient(to left, rgba(0,0,0,0.9) 0%, transparent 75%);
          mask-image: linear-gradient(to left, rgba(0,0,0,0.9) 0%, transparent 75%);
}
.hero-glow {
  position: absolute;
  top: -120px;
  left: 50%;
  transform: translateX(-50%);
  width: 640px;
  height: 640px;
  background: radial-gradient(circle, rgba(169,129,63,0.16) 0%, rgba(169,129,63,0.06) 40%, transparent 70%);
  pointer-events: none;
  animation: lantern-pulse 7s ease-in-out infinite;
}
@keyframes lantern-pulse {
  0%, 100% { opacity: 0.7; transform: translateX(-50%) scale(1); }
  50% { opacity: 1; transform: translateX(-50%) scale(1.06); }
}
@media (prefers-reduced-motion: reduce) {
  .hero-glow { animation: none; }
}
.hero-eyebrow {
  font-family: var(--mono);
  font-size: 12px;
  letter-spacing: 0.28em;
  text-transform: uppercase;
  color: var(--brass-bright);
  margin-bottom: 22px;
  position: relative;
}
.hero h1 {
  font-family: var(--display);
  font-weight: 700;
  font-size: clamp(34px, 6vw, 52px);
  line-height: 1.08;
  margin: 0 0 22px 0;
  max-width: 12ch;
  position: relative;
}
.hero p.lede {
  font-size: 19px;
  line-height: 1.6;
  color: var(--muted);
  max-width: 46ch;
  margin: 0 0 34px 0;
  position: relative;
}

/* ---------------- Buttons ---------------- */
.btn {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-family: var(--mono);
  font-size: 13px;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  text-decoration: none;
  padding: 15px 26px;
  border-radius: 2px;
  border: 1.5px solid transparent;
  transition: all 0.2s ease;
}
.btn-primary {
  background: var(--oxblood);
  color: var(--cream);
  border-color: var(--oxblood);
}
.btn-primary:hover { background: var(--oxblood-bright); border-color: var(--oxblood-bright); }
.btn-ghost {
  background: transparent;
  color: var(--cream);
  border-color: var(--rule);
}
.btn-ghost:hover { border-color: var(--brass); color: var(--brass-bright); }

/* ---------------- Sections ---------------- */
section { padding: 72px 0; }
.section-alt { background: var(--panel); }
.section-eyebrow {
  font-family: var(--mono);
  font-size: 11.5px;
  letter-spacing: 0.24em;
  text-transform: uppercase;
  color: var(--brass);
  margin-bottom: 14px;
}
h2 {
  font-family: var(--display);
  font-weight: 700;
  font-size: clamp(26px, 4vw, 34px);
  line-height: 1.15;
  margin: 0 0 20px 0;
}
h3 {
  font-family: var(--display);
  font-weight: 700;
  font-size: 20px;
  margin: 0 0 10px 0;
}
p { margin: 0 0 16px 0; }
.lead-text { font-size: 18px; color: var(--muted); max-width: 54ch; }
.rule {
  width: 56px;
  height: 3px;
  background: var(--oxblood);
  margin: 0 0 28px 0;
}

/* ---------------- Cards ---------------- */
.card-grid {
  display: grid;
  gap: 20px;
  margin-top: 32px;
}
.card {
  background: var(--panel-2);
  border: 1px solid var(--rule);
  padding: 26px 24px;
  border-radius: 3px;
}
.card .kicker {
  font-family: var(--mono);
  font-size: 10.5px;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--brass);
  margin-bottom: 10px;
}
.card p { color: var(--muted); margin-bottom: 0; font-size: 15.5px; }

/* ---------------- Steps ---------------- */
.steps { counter-reset: step; margin-top: 36px; }
.step {
  display: grid;
  grid-template-columns: 44px 1fr;
  gap: 18px;
  padding: 22px 0;
  border-top: 1px solid var(--rule);
}
.step:last-child { border-bottom: 1px solid var(--rule); }
.step-num {
  font-family: var(--mono);
  font-size: 13px;
  color: var(--brass-bright);
  padding-top: 3px;
}
.step h3 { margin-bottom: 6px; }
.step p { color: var(--muted); margin-bottom: 0; font-size: 15.5px; }

/* ---------------- Price block ---------------- */
.price-block {
  background: var(--panel-2);
  border: 1px solid var(--rule);
  padding: 40px 32px;
  border-radius: 3px;
  text-align: center;
  margin-top: 40px;
}
.price-amount {
  font-family: var(--display);
  font-weight: 700;
  font-size: 48px;
  color: var(--cream);
  margin: 6px 0 18px;
}
.price-amount span {
  font-family: var(--mono);
  font-size: 16px;
  color: var(--muted);
  margin-left: 8px;
}

/* ---------------- Placeholder / empty-state note ---------------- */
.notice {
  border: 1px dashed rgba(242,236,221,0.25);
  padding: 18px 20px;
  border-radius: 3px;
  font-size: 14px;
  color: var(--muted);
  font-family: var(--mono);
  line-height: 1.6;
}

/* ---------------- Footer ---------------- */
footer {
  padding: 48px 0 60px;
  border-top: 1px solid var(--rule);
}
footer .nav-brand { display: block; margin-bottom: 10px; }
footer p {
  font-size: 13px;
  color: var(--muted);
  margin: 0;
}
footer a.foot-link {
  font-family: var(--mono);
  font-size: 12px;
  text-decoration: underline;
  color: var(--brass-bright);
}

@media (max-width: 560px) {
  .nav-links { gap: 16px; }
  section { padding: 56px 0; }
  .hero { padding: 76px 0 64px; }
  .hero-art { display: none; }
}

/* ---------------- Sticky mobile buy bar ---------------- */
.sticky-buy {
  position: fixed;
  bottom: 0; left: 0; right: 0;
  z-index: 60;
  background: rgba(13, 11, 9, 0.95);
  backdrop-filter: blur(8px);
  border-top: 1px solid var(--rule);
  padding: 12px 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}
.sticky-buy .price {
  font-family: var(--mono);
  font-size: 15px;
  color: var(--cream);
}
.sticky-buy .price span {
  color: var(--muted);
  font-size: 11px;
  display: block;
}
.sticky-buy .btn {
  padding: 12px 22px;
  font-size: 12px;
}
body { padding-bottom: 0; }
@media (max-width: 720px) {
  body { padding-bottom: 66px; }
}
@media (min-width: 721px) {
  .sticky-buy { display: none; }
}

/* ---------------- Collapsible contents ---------------- */
details.contents-toggle {
  border: 1px solid var(--rule);
  border-radius: 3px;
  padding: 18px 22px;
  margin-top: 18px;
  background: var(--panel-2);
}
details.contents-toggle summary {
  font-family: var(--mono);
  font-size: 12px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--brass-bright);
  cursor: pointer;
  list-style: none;
}
details.contents-toggle summary::-webkit-details-marker { display: none; }
details.contents-toggle summary::after {
  content: " +";
}
details.contents-toggle[open] summary::after {
  content: " \2212";
}
.contents-book {
  margin-top: 18px;
}
.contents-book h4 {
  font-family: var(--display);
  font-size: 15px;
  font-weight: 700;
  color: var(--cream);
  margin: 0 0 4px 0;
}
.contents-book .meta {
  font-family: var(--mono);
  font-size: 10.5px;
  color: var(--muted);
  margin-bottom: 10px;
  display: block;
}
.contents-book .toc-list {
  font-size: 14px;
  line-height: 1.7;
  color: var(--muted);
}
.contents-note {
  font-size: 12.5px;
  color: var(--muted);
  margin-top: 16px;
  padding-top: 14px;
  border-top: 1px solid var(--rule);
}

/* ---------------- Embedded Stripe checkout ---------------- */
#payment-form { margin-top: 8px; text-align: left; }
.checkout-input {
  width: 100%;
  padding: 13px 14px;
  margin-bottom: 14px;
  background: var(--ink);
  border: 1px solid var(--rule);
  border-radius: 2px;
  color: var(--cream);
  font-family: var(--body);
  font-size: 15px;
}
.checkout-input:focus {
  outline: none;
  border-color: var(--brass);
}
.checkout-input::placeholder { color: var(--muted); }
.checkout-payment-element { margin-bottom: 18px; }
.checkout-submit {
  width: 100%;
  justify-content: center;
  border: none;
  cursor: pointer;
  font-size: 14px;
  padding: 16px 26px;
}
.checkout-submit:disabled { opacity: 0.6; cursor: not-allowed; }
.checkout-message {
  margin-top: 14px;
  font-size: 13.5px;
  color: var(--brass-bright);
  text-align: center;
}
.spinner {
  display: inline-block;
  width: 15px; height: 15px;
  border: 2px solid rgba(242,236,221,0.35);
  border-top-color: var(--cream);
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
@media (prefers-reduced-motion: reduce) {
  .spinner { animation: none; }
}
