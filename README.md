# to-my-sweetheart-



<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>3D ASCII Diamond Ring</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #000000;
      color: #ffffff;
      font-family: "Courier New", Courier, monospace;
      height: 100vh;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    #stage {
      position: relative;
      flex: 1;
      width: 100%;
      overflow: hidden;
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
    }

    .hud-top {
      position: absolute;
      top: 14px;
      right: 18px;
      font-size: 11px;
      color: rgba(255, 255, 255, 0.7);
      letter-spacing: 0.5px;
    }

    .hud-bottom {
      position: absolute;
      bottom: 8px;
      left: 16px;
      right: 16px;
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      font-size: 10px;
      color: rgba(255, 255, 255, 0.55);
      pointer-events: none;
    }

    .code-panel {
      height: 120px;
      background: #050505;
      border-top: 1px solid #1e1e1e;
      padding: 10px 16px;
      font-size: 10px;
      line-height: 1.5;
      color: #6b7280;
      overflow: hidden;
      position: relative;
    }

    .code-line.highlight {
      background: rgba(255, 45, 130, 0.16);
      color: #f9a8d4;
      border-left: 2px solid #ec4899;
      padding-left: 6px;
    }
  </style>
</head>
<body>
  <div id="stage">
    <canvas id="asciiCanvas"></canvas>
    <div class="hud-top" id="timerHud">t 00.00s</div>
    <div class="hud-bottom">
      <div id="statsLeft">rotation 000.00° &nbsp;&nbsp; glints 0<br>letters 0,000</div>
      <div>running · 30 fps</div>
    </div>
  </div>

  <div class="code-panel" id="codePanel"></div>

  <script>
    const canvas = document.getElementById("asciiCanvas");
    const ctx = canvas.getContext("2d");
    const timerHud = document.getElementById("timerHud");
    const statsLeft = document.getElementById("statsLeft");
    const codePanel = document.getElementById("codePanel");

    const CHARS = " .:-=+*#%@";
    let points = [];
    let angleY = 0;
    let startTime = performance.now();

    function resize() {
      canvas.width = canvas.parentElement.clientWidth;
      canvas.height = canvas.parentElement.clientHeight;
    }
    window.addEventListener("resize", resize);
    resize();

    function buildRingPoints() {
      points = [];

      const R_BAND = 1.05;
      const rTube = 0.085;
      for (let u = 0; u < Math.PI * 2; u += 0.09) {
        for (let v = 0; v < Math.PI * 2; v += 0.45) {
          const x = (R_BAND + rTube * Math.cos(v)) * Math.cos(u);
          const y = (R_BAND + rTube * Math.cos(v)) * Math.sin(u) + 0.25;
          const z = rTube * Math.sin(v) * 1.4;
          const nx = Math.cos(v) * Math.cos(u);
          const ny = Math.cos(v) * Math.sin(u);
          const nz = Math.sin(v);
          points.push({ x, y, z, nx, ny, nz, part: 0, order: (Math.sin(u) + 1) * 0.5 });
        }
      }

      for (let i = 0; i < 4; i++) {
        const a = (i + 0.5) * (Math.PI / 2);
        for (let t = 0; t <= 1; t += 0.08) {
          const r = 0.2 + t * 0.36;
          const px = r * Math.cos(a);
          const pz = r * Math.sin(a);
          const py = -0.82 - t * 0.58;
          points.push({
            x: px, y: py, z: pz,
            nx: Math.cos(a), ny: -0.2, nz: Math.sin(a),
            part: 1, order: 1.1 + t * 0.4
          });
        }
      }

      const m = 24;
      for (let i = 0; i < m; i++) {
        const a = (i / m) * Math.PI * 2;
        for (let t = 0; t <= 1; t += 0.12) {
          const r = t * 0.52;
          const y = -0.82 - t * 0.42;
          points.push({
            x: r * Math.cos(a), y, z: r * Math.sin(a),
            nx: Math.cos(a), ny: 0.4, nz: Math.sin(a),
            part: 2, order: 1.5 + t * 0.35
          });
        }
        for (let t = 0; t <= 1; t += 0.14) {
          const r = 0.52 - t * 0.22;
          const y = -1.24 - t * 0.24;
          points.push({
            x: r * Math.cos(a), y, z: r * Math.sin(a),
            nx: Math.cos(a), ny: -0.7, nz: Math.sin(a),
            part: 2, order: 1.85 + t * 0.2
          });
        }
        for (let r = 0; r <= 0.3; r += 0.08) {
          points.push({
            x: r * Math.cos(a), y: -1.48, z: r * Math.sin(a),
            nx: 0, ny: -1, nz: 0,
            part: 2, order: 2.05
          });
        }
      }
    }

    buildRingPoints();

    const sampleCode = [
      `def facet(corners, n):`,
      `    u, v = np.meshgrid(np.linspace(0, 1, 16), np.linspace(0, 1, 16))`,
      `    pts = a + (b - a) * u[:, None] + (c - a) * v[:, None]`,
      `    return np.concatenate(P), np.concatenate(N)`,
      `def prongs():`,
      `    for i in range(4):`,
      `        a = TAU * (i + 0.5) / 4`,
      `        base = np.array([0.08 * np.cos(a), R_BAND + 0.02, 0.08 * np.sin(a)])`,
      `        tip  = np.array([(GIRDLE_R + 0.015) * np.cos(a), TABLE_Y - 0.03, ...])`,
      `def lights(t):`,
      `    key = np.array([0.0, 0.8, 0.6])`,
      `    rim = np.array([np.cos(t * 0.9), 0.5, np.sin(t * 0.9)])`,
      `    return key / np.linalg.norm(key), rim / np.linalg.norm(rim)`,
      `def rot_y(p, a):`,
      `    c, s = np.cos(a), np.sin(a)`,
      `    return np.stack([c*p[:,0] + s*p[:,2], p[:,1], -s*p[:,0] + c*p[:,2]])`
    ];

    let highlightIdx = 0;
    setInterval(() => {
      highlightIdx = (highlightIdx + 1) % sampleCode.length;
      let html = "";
      for (let i = 0; i < 6; i++) {
        const idx = (highlightIdx + i) % sampleCode.length;
        const cls = i === 2 ? "code-line highlight" : "code-line";
        html += `<div class="${cls}">${String(idx + 42).padStart(2, "0")} &nbsp; ${sampleCode[idx]}</div>`;
      }
      codePanel.innerHTML = html;
    }, 350);

    function render(now) {
      const elapsed = (now - startTime) / 1000;
      const drawProgress = Math.min(elapsed * 0.55, 2.5);

      ctx.fillStyle = "#000000";
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      const cx = canvas.width / 2;
      const cy = canvas.height * 0.56;
      const scale = Math.min(canvas.width, canvas.height) * 0.27;

      const cosA = Math.cos(angleY);
      const sinA = Math.sin(angleY);

      let glintCount = 0;
      if (drawProgress > 1.7) {
        const diamondY = cy - 1.25 * scale;
        ctx.save();
        for (let r = 0; r < 10; r++) {
          const rayAngle = (r / 10) * Math.PI * 2 + Math.sin(elapsed * 0.8 + r) * 0.3;
          const rayLen = (0.35 + 0.55 * Math.abs(Math.sin(elapsed * 1.9 + r * 1.3))) * scale;
          for (let d = 18; d < rayLen; d += 12) {
            const rx = cx + Math.cos(rayAngle) * d;
            const ry = diamondY + Math.sin(rayAngle) * d * 0.7;
            const alpha = (1 - d / rayLen) * 0.45;
            ctx.fillStyle = `rgba(255,255,255,${alpha})`;
            ctx.font = "9px monospace";
            ctx.fillText(".", rx, ry);
            glintCount++;
          }
        }
        ctx.restore();
      }

      const lightDir = { x: Math.cos(elapsed * 0.9), y: -0.6, z: Math.sin(elapsed * 0.9) };
      let visibleCount = 0;

      ctx.font = "bold 10px monospace";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";

      for (let i = 0; i < points.length; i++) {
        const p = points[i];
        if (p.order > drawProgress) continue;

        const x = p.x * cosA + p.z * sinA;
        const z = -p.x * sinA + p.z * cosA;
        const y = p.y;

        const nx = p.nx * cosA + p.nz * sinA;
        const nz = -p.nx * sinA + p.nz * cosA;
        const ny = p.ny;

        const lum = Math.max(0.12, Math.min(1, (nx * lightDir.x + ny * lightDir.y + nz * lightDir.z + 1) * 0.55));
        const charIdx = Math.min(CHARS.length - 1, Math.floor(lum * CHARS.length));
        const ch = CHARS[charIdx];

        const persp = 4 / (4 - z * 0.8);
        const sx = cx + x * scale * persp;
        const sy = cy + y * scale * persp;

        const bright = Math.floor(85 + lum * 170);
        ctx.fillStyle = p.part === 2 && lum > 0.78
          ? "#ffffff"
          : `rgb(${bright},${bright},${bright})`;

        ctx.fillText(ch, sx, sy);
        visibleCount++;
      }

      const deg = ((angleY * 180) / Math.PI) % 360;
      timerHud.textContent = `t ${elapsed.toFixed(2).padStart(5, "0")}s`;
      statsLeft.innerHTML = `rotation ${deg.toFixed(2).padStart(6, "0")}° &nbsp;&nbsp; glints ${glintCount}<br>letters ${visibleCount.toLocaleString()}`;

      angleY += 0.018;
      requestAnimationFrame(render);
    }

    requestAnimationFrame(render);
  </script>
</body>
</html>

```
