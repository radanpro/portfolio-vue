<script setup lang="ts">
import { Motion } from "motion-v";
import {
  Code2,
  Database,
  Server,
  Cloud,
  Cpu,
  GitBranch,
  Layers,
  Terminal,
  ShieldCheck,
} from "lucide-vue-next";

const root = ref<HTMLElement | null>(null);
let raf = 0;
let tx = 0,
  ty = 0,
  cx = 0,
  cy = 0;

const loop = () => {
  cx += (tx - cx) * 0.06;
  cy += (ty - cy) * 0.06;
  root.value?.style.setProperty("--mx", cx.toFixed(4));
  root.value?.style.setProperty("--my", cy.toFixed(4));
  raf = Math.abs(tx - cx) + Math.abs(ty - cy) > 0.001 ? requestAnimationFrame(loop) : 0;
};

const onMove = (e: PointerEvent) => {
  tx = e.clientX / window.innerWidth - 0.5;
  ty = e.clientY / window.innerHeight - 0.5;
  if (!raf) raf = requestAnimationFrame(loop);
};

onMounted(() => {
  if (window.matchMedia("(pointer: fine)").matches)
    window.addEventListener("pointermove", onMove, { passive: true });
});
onUnmounted(() => {
  cancelAnimationFrame(raf);
  window.removeEventListener("pointermove", onMove);
});

const ease = [0.16, 1, 0.3, 1];

const rings = [
  { size: 46, dur: 28, nodes: [{ a: 0, i: Code2 }, { a: 180, i: Database }] },
  { size: 70, dur: 44, reverse: true, nodes: [{ a: 60, i: Server }, { a: 180, i: Layers }, { a: 300, i: GitBranch }] },
  { size: 96, dur: 64, nodes: [{ a: 30, i: Cloud }, { a: 130, i: Cpu }, { a: 230, i: Terminal }, { a: 320, i: ShieldCheck }] },
];

const code = [
  { t: "class Architect extends Developer", c: "k" },
  { t: "{", c: "p" },
  { t: "  stack = ['Laravel', 'Vue', 'Python']", c: "s" },
  { t: "  async ship(idea) {", c: "f" },
  { t: "    return scale(build(idea))", c: "v" },
  { t: "  }", c: "p" },
  { t: "}", c: "p" },
];
</script>

<template>
  <div ref="root" class="hv" aria-hidden="true">
    <div class="glow" />

    <div class="orbit layer-1">
      <Motion
        v-for="(r, ri) in rings"
        :key="ri"
        tag="div"
        class="ring-pos"
        :style="{ '--s': r.size + '%' }"
        :initial="{ opacity: 0, scale: 0.6 }"
        :animate="{ opacity: 1, scale: 1 }"
        :transition="{ duration: 1.6, delay: 0.3 + ri * 0.2, ease }"
      >
        <div
          class="ring"
          :style="{ '--d': r.dur + 's', animationDirection: r.reverse ? 'reverse' : 'normal' }"
        >
          <span class="comet" />
          <div
            v-for="(n, ni) in r.nodes"
            :key="ni"
            class="node-arm"
            :style="{ transform: `rotate(${n.a}deg)` }"
          >
            <div class="node" :style="{ transform: `translate(-50%, -50%) rotate(${-n.a}deg)` }">
              <div
                class="node-inner"
                :style="{ '--d': r.dur + 's', animationDirection: r.reverse ? 'normal' : 'reverse' }"
              >
                <component :is="n.i" :size="18" :stroke-width="1.5" />
              </div>
            </div>
          </div>
        </div>
      </Motion>

      <Motion
        tag="div"
        class="core"
        :initial="{ opacity: 0, scale: 0.4 }"
        :animate="{ opacity: 1, scale: 1 }"
        :transition="{ duration: 1.8, delay: 0.2, ease }"
      >
        <div class="core-halo" />
        <div class="core-ball">
          <span class="core-mark">&lt;/&gt;</span>
        </div>
      </Motion>
    </div>

    <div class="layer layer-2"><Motion
      tag="div"
      class="code-card"
      :initial="{ opacity: 0, y: 30, rotateX: 18 }"
      :animate="{ opacity: 1, y: 0, rotateX: 0 }"
      :transition="{ duration: 1.4, delay: 1.1, ease }"
    >
      <div class="code-bar">
        <i /><i /><i />
        <span>architect.ts</span>
      </div>
      <pre><code><span
        v-for="(l, i) in code"
        :key="i"
        :class="['ln', l.c]"
        :style="{ '--n': l.t.length, '--dl': 1.8 + i * 0.45 + 's' }"
      >{{ l.t }}</span></code></pre>
    </Motion></div>

    <div class="layer layer-3"><Motion
      tag="div"
      class="stat"
      :initial="{ opacity: 0, x: 30 }"
      :animate="{ opacity: 1, x: 0 }"
      :transition="{ duration: 1.2, delay: 1.6, ease }"
    >
      <span class="stat-dot" />
      <div>
        <b>99.9%</b>
        <small>Uptime · Scalable Systems</small>
      </div>
    </Motion></div>
  </div>
</template>

<style scoped>
.hv {
  --mx: 0;
  --my: 0;
  position: absolute;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  overflow: hidden;
  perspective: 1200px;
}

.glow {
  position: absolute;
  width: 70vmin;
  aspect-ratio: 1;
  right: 2%;
  top: 8%;
  border-radius: 50%;
  background: radial-gradient(
    circle,
    rgba(5, 217, 232, 0.18) 0%,
    rgba(120, 60, 255, 0.12) 40%,
    transparent 70%
  );
  filter: blur(40px);
  animation: breathe 8s ease-in-out infinite;
}

.layer { position: absolute; inset: 0; }
.layer-1 { transform: translate3d(calc(var(--mx) * -30px), calc(var(--my) * -30px), 0); }
.layer-2 { transform: translate3d(calc(var(--mx) * 50px), calc(var(--my) * 40px), 0); }
.layer-3 { transform: translate3d(calc(var(--mx) * 70px), calc(var(--my) * 60px), 0); }

/* Orbit system */
.orbit {
  position: absolute;
  width: min(78vmin, 680px);
  aspect-ratio: 1;
  right: 4%;
  top: 46%;
  margin-top: calc(min(78vmin, 680px) / -2);
}

.ring-pos {
  position: absolute;
  width: var(--s);
  aspect-ratio: 1;
  left: 50%;
  top: 50%;
  translate: -50% -50%;
}

.ring {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  border: 1px solid rgba(255, 255, 255, 0.08);
  animation: spin var(--d) linear infinite;
  will-change: transform;
}
.ring::before {
  content: "";
  position: absolute;
  inset: -1px;
  border-radius: 50%;
  background: conic-gradient(from 0deg, transparent 0 70%, rgba(5, 217, 232, 0.55) 92%, transparent);
  mask: radial-gradient(farthest-side, transparent calc(100% - 1.5px), #000 calc(100% - 1px));
  -webkit-mask: radial-gradient(farthest-side, transparent calc(100% - 1.5px), #000 calc(100% - 1px));
}

.comet {
  position: absolute;
  top: 50%;
  left: 0;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  translate: -50% -50%;
  background: #fff;
  box-shadow: 0 0 12px 3px var(--accent);
}

.node-arm {
  position: absolute;
  inset: 0;
}
.node {
  position: absolute;
  left: 50%;
  top: 0;
}
.node-inner {
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  border-radius: 14px;
  color: #e8fdff;
  background: linear-gradient(145deg, rgba(255, 255, 255, 0.1), rgba(255, 255, 255, 0.02));
  border: 1px solid rgba(255, 255, 255, 0.14);
  box-shadow:
    0 10px 30px rgba(0, 0, 0, 0.5),
    inset 0 1px 0 rgba(255, 255, 255, 0.15),
    0 0 18px rgba(5, 217, 232, 0.12);
  animation: spin var(--d) linear infinite;
}

/* Core */
.core {
  position: absolute;
  width: 22%;
  aspect-ratio: 1;
  left: 50%;
  top: 50%;
  translate: -50% -50%;
}
.core-halo {
  position: absolute;
  inset: -18%;
  border-radius: 50%;
  background: conic-gradient(from 0deg, var(--accent-2), #7c3aed, var(--accent), var(--accent-2));
  filter: blur(22px);
  opacity: 0.55;
  animation: spin 10s linear infinite, breathe 5s ease-in-out infinite;
}
.core-ball {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background:
    radial-gradient(circle at 30% 25%, rgba(255, 255, 255, 0.35), transparent 40%),
    radial-gradient(circle at 70% 80%, rgba(5, 217, 232, 0.35), transparent 55%),
    #07070c;
  border: 1px solid rgba(255, 255, 255, 0.18);
  box-shadow: inset 0 0 40px rgba(124, 58, 237, 0.5), 0 0 60px rgba(5, 217, 232, 0.25);
}
.core-mark {
  font-family: ui-monospace, "JetBrains Mono", monospace;
  font-weight: 700;
  font-size: clamp(1rem, 2.6vmin, 1.8rem);
  background: linear-gradient(90deg, var(--accent-2), #fff, var(--accent));
  background-size: 200% 100%;
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  animation: shimmer 4s linear infinite;
}

/* Code card */
.code-card {
  position: absolute;
  right: calc(4% + min(78vmin, 680px) * 0.62);
  top: 16%;
  width: 340px;
  border-radius: 16px;
  background: rgba(10, 10, 16, 0.72);
  border: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 30px 80px rgba(0, 0, 0, 0.6), inset 0 1px 0 rgba(255, 255, 255, 0.08);
  overflow: hidden;
}
.code-bar {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 10px 14px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
  font: 11px ui-monospace, monospace;
  color: rgba(255, 255, 255, 0.4);
}
.code-bar i {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: #ff5f57;
}
.code-bar i:nth-child(2) { background: #febc2e; }
.code-bar i:nth-child(3) { background: #28c840; }
.code-bar span { margin-left: 8px; }

pre {
  margin: 0;
  padding: 14px 16px 18px;
  font: 12.5px/1.75 ui-monospace, "JetBrains Mono", monospace;
}
.ln {
  display: block;
  width: 0;
  overflow: hidden;
  white-space: pre;
  animation: type calc(var(--n) * 0.025s) steps(var(--n)) var(--dl) forwards;
}
.ln:last-child::after {
  content: "▋";
  color: var(--accent-2);
  animation: blink 1s steps(1) infinite;
}
.k { color: #c792ea; }
.p { color: #89ddff; }
.s { color: #c3e88d; }
.f { color: #82aaff; }
.v { color: #f78c6c; }

/* Stat chip */
.stat {
  position: absolute;
  right: 6%;
  top: 72%;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 18px;
  border-radius: 14px;
  background: rgba(10, 10, 16, 0.7);
  border: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
  color: #fff;
  font-family: var(--font-body), sans-serif;
}
.stat b { display: block; font-size: 18px; }
.stat small { font-size: 11px; color: rgba(255, 255, 255, 0.5); letter-spacing: 0.04em; }
.stat-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #28c840;
  box-shadow: 0 0 0 0 rgba(40, 200, 64, 0.6);
  animation: pulse 2s ease-out infinite;
}

@keyframes spin { to { rotate: 360deg; } }
@keyframes type { to { width: calc(var(--n) * 1ch); } }
@keyframes blink { 50% { opacity: 0; } }
@keyframes shimmer { to { background-position: -200% 0; } }
@keyframes breathe { 50% { opacity: 0.8; scale: 1.08; } }
@keyframes pulse { to { box-shadow: 0 0 0 10px rgba(40, 200, 64, 0); } }

@media (max-width: 1100px) {
  .code-card { display: none; }
}
@media (max-width: 767px) {
  .orbit {
    width: 92vw;
    right: 4vw;
    top: 8%;
    margin-top: 0;
    opacity: 0.75;
  }
  .glow { right: -10%; top: 0; }
  .node-inner { width: 34px; height: 34px; border-radius: 10px; }
  .stat { display: none; }
}
@media (prefers-reduced-motion: reduce) {
  .ring, .node-inner, .core-halo, .glow, .core-mark { animation: none; }
  .ln { animation: none; width: auto; }
}
</style>
