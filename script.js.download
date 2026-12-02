/**
 * ==========================================================
 * BALU PORTFOLIO - 3D INTERACTION & GLASSMORPHISM ENGINE
 * Space Grotesk + 3D Canvas + 3D Card Tilt + Smooth Theming
 * ==========================================================
 */

document.addEventListener('DOMContentLoaded', () => {
  // 1. Dynamic Footer Year
  const yearElement = document.getElementById('current-year');
  if (yearElement) {
    yearElement.textContent = new Date().getFullYear();
  }

  // 2. Initialize 3D Canvas Background
  init3DCanvas();

  // 3. Initialize Interactive 3D Card Tilt
  init3DTilt();

  // 4. Initialize Interactive Cursor Glow Follower
  initCursorGlow();

  // 5. Initialize Typing Effect with Space Grotesk accents
  initTypingEffect();

  // 6. Initialize Theme Toggle (Glass Dark / Crystal Light)
  initThemeToggle();

  // 7. Mobile Glass Hamburger Menu
  initMobileNav();

  // 8. Header Scroll & ScrollSpy
  initScrollSpy();

  // 9. Contact Form Mailto Handler
  initContactForm();

  // 10. Scroll Indicator Click
  const scrollIndicator = document.querySelector('.scroll-indicator');
  if (scrollIndicator) {
    scrollIndicator.addEventListener('click', (e) => {
      e.preventDefault();
      const aboutSec = document.getElementById('about');
      if (aboutSec) {
        aboutSec.scrollIntoView({ behavior: 'smooth' });
      }
    });
  }
});

/* ==========================================================
   1. NATIVE 3D CANVAS PERSPECTIVE & PARTICLE MESH ENGINE
   Zero external dependencies, 60fps high performance
   ========================================================== */
function init3DCanvas() {
  const canvas = document.getElementById('bg-canvas');
  if (!canvas) return;

  const ctx = canvas.getContext('2d');
  let width, height, centerX, centerY;
  let animationFrameId;

  // Mouse parallax interaction
  let mouseX = 0;
  let mouseY = 0;
  let targetRotX = 0;
  let targetRotY = 0;
  let currentRotX = 0;
  let currentRotY = 0;

  // 0. ⭐ Deep Space Starfield (1,450 Twinkling Micro & Mid Stars with Parallax)
  const deepStarCount = 1450;
  const deepStars = [];

  function initDeepStars() {
    deepStars.length = 0;
    const spawnW = (width || window.innerWidth) + 360;
    const spawnH = (height || window.innerHeight) + 360;

    for (let i = 0; i < deepStarCount; i++) {
      const rand = Math.random();
      let colorType = 'white';
      if (rand < 0.45) colorType = 'white';
      else if (rand < 0.68) colorType = 'cyan';
      else if (rand < 0.84) colorType = 'violet';
      else if (rand < 0.94) colorType = 'blue';
      else colorType = 'gold';

      const depth = Math.random(); // 0 (distant) to 1 (near)

      deepStars.push({
        baseX: Math.random() * spawnW - 180,
        baseY: Math.random() * spawnH - 180,
        size: Math.random() < 0.82 ? (Math.random() * 0.9 + 0.5) : (Math.random() * 1.3 + 1.2),
        colorType: colorType,
        twinkleSpeed: Math.random() * 0.05 + 0.015,
        phase: Math.random() * Math.PI * 2,
        baseAlpha: Math.random() * 0.55 + 0.3,
        parallaxX: (depth * 32 + 12), // 12px to 44px parallax shift on X
        parallaxY: (depth * 24 + 10)  // 10px to 34px parallax shift on Y
      });
    }
  }

  function resize() {
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    width = window.innerWidth;
    height = window.innerHeight;
    canvas.width = width * dpr;
    canvas.height = height * dpr;
    canvas.style.width = width + 'px';
    canvas.style.height = height + 'px';
    ctx.scale(dpr, dpr);
    centerX = width / 2;
    centerY = height / 2;
    initDeepStars();
  }

  window.addEventListener('resize', resize);
  resize();

  let rawMouseX = -1000;
  let rawMouseY = -1000;

  window.addEventListener('mousemove', (e) => {
    rawMouseX = e.clientX;
    rawMouseY = e.clientY;
    mouseX = (e.clientX - centerX) / centerX;
    mouseY = (e.clientY - centerY) / centerY;
    targetRotX = mouseY * 0.45;
    targetRotY = mouseX * 0.55;
  });

  // 1. 🌌 Full Screen Spiral Galaxy Stardust System (4-Arm Logarithmic Rotating Galaxy)
  const galaxyStarCount = 520;
  const galaxyStars = [];
  const armCount = 4;
  const spiralFactor = 0.55;

  for (let i = 0; i < galaxyStarCount; i++) {
    const arm = i % armCount;
    // Radial distribution: dense toward galactic core, extending to viewport perimeter
    const distNorm = Math.pow(Math.random(), 1.6);
    const maxR = Math.max(width || window.innerWidth, height || window.innerHeight) * 0.75;
    const r = 20 + distNorm * maxR;
    const baseAngle = (arm * (2 * Math.PI / armCount)) + (r * 0.0032 * spiralFactor);
    const spread = (Math.random() - 0.5) * (32 + r * 0.16);
    const angle = baseAngle + spread / (r + 15);

    // Differential Keplerian orbital rotation
    const orbitalSpeed = (0.0006 + (1 / (r + 70)) * 0.08) * 0.72;

    // Cosmic stardust color distribution
    let colorType = 'cyan';
    const randC = Math.random();
    if (r < maxR * 0.22) {
      colorType = randC < 0.65 ? 'white' : 'cyan';
    } else if (r < maxR * 0.55) {
      if (randC < 0.38) colorType = 'purple';
      else if (randC < 0.72) colorType = 'cyan';
      else colorType = 'magenta';
    } else {
      if (randC < 0.45) colorType = 'blue';
      else if (randC < 0.8) colorType = 'purple';
      else colorType = 'cyan';
    }

    galaxyStars.push({
      r: r,
      angle: angle,
      orbitalSpeed: orbitalSpeed,
      size: Math.random() * 1.8 + 0.6,
      colorType: colorType,
      twinkleSpeed: Math.random() * 0.04 + 0.015,
      phase: Math.random() * Math.PI * 2,
      baseAlpha: Math.random() * 0.5 + 0.35
    });
  }

  // 2. ✨ Rich 3D Glowing Space Particles & Cosmic Sparkles (Foreground & Midground)
  const particleCount = 150;
  const particles = [];
  const fieldRadius = 800;

  for (let i = 0; i < particleCount; i++) {
    const rand = Math.random();
    let colorType = 'cyan';
    if (rand < 0.38) colorType = 'cyan';
    else if (rand < 0.65) colorType = 'magenta';
    else if (rand < 0.84) colorType = 'purple';
    else if (rand < 0.94) colorType = 'gold';
    else colorType = 'emerald';

    particles.push({
      x: (Math.random() - 0.5) * fieldRadius * 2,
      y: (Math.random() - 0.5) * fieldRadius * 2,
      z: (Math.random() - 0.5) * fieldRadius * 2,
      vx: (Math.random() - 0.5) * 0.45,
      vy: (Math.random() - 0.5) * 0.45 - 0.09, // subtle natural upward cosmic drift
      vz: (Math.random() - 0.5) * 0.45,
      radius: Math.random() * 2.5 + 1.2,
      colorType: colorType,
      twinkleSpeed: Math.random() * 0.04 + 0.015,
      phase: Math.random() * Math.PI * 2,
      isSparkle: Math.random() < 0.32 // ✨ 32% of particles have 4-point star sparkles!
    });
  }

  // 3. 🌠 Radiant Cosmic Shooting Stars & Meteor Shower Engine
  const meteors = [];
  const meteorSparks = [];
  let nextMeteorTime = 25;

  function spawnMeteor(startX, startY, customAngle) {
    const angle = customAngle !== undefined ? customAngle : (Math.PI / 4) + (Math.random() - 0.5) * 0.45;
    const speed = Math.random() * 8 + 18;
    const originX = startX !== undefined ? startX : Math.random() * (width * 1.3) - width * 0.15;
    const originY = startY !== undefined ? startY : Math.random() * (height * 0.45) - 60;
    const length = Math.random() * 160 + 200;

    const colors = ['#00f3ff', '#ff007f', '#a855f7', '#ffd166', '#00ff88', '#38bdf8'];
    const color = colors[Math.floor(Math.random() * colors.length)];

    meteors.push({
      x: originX,
      y: originY,
      vx: Math.cos(angle) * speed,
      vy: Math.sin(angle) * speed,
      length: length,
      color: color,
      life: 1,
      decay: Math.random() * 0.014 + 0.011
    });
  }

  // Interactive Click to spawn immediate meteor toward click
  window.addEventListener('click', (e) => {
    const targetX = e.clientX;
    const targetY = e.clientY;
    const startX = targetX - (Math.random() * 320 + 250);
    const startY = targetY - (Math.random() * 320 + 250);
    const angle = Math.atan2(targetY - startY, targetX - startX);
    spawnMeteor(startX, startY, angle);
  });

  // 3D Rotating Geometric Polyhedron (Icosahedron / Diamond Mesh)
  const phi = (1 + Math.sqrt(5)) / 2;
  const scaleMesh = 120;
  const baseVertices = [
    [-1,  phi, 0], [ 1,  phi, 0], [-1, -phi, 0], [ 1, -phi, 0],
    [ 0, -1,  phi], [ 0,  1,  phi], [ 0, -1, -phi], [ 0,  1, -phi],
    [ phi, 0, -1], [ phi, 0,  1], [-phi, 0, -1], [-phi, 0,  1]
  ].map(v => ({ x: v[0] * scaleMesh, y: v[1] * scaleMesh, z: v[2] * scaleMesh }));

  const edges = [
    [0, 11], [0, 5], [0, 1], [0, 7], [0, 10],
    [1, 5], [5, 11], [11, 10], [10, 7], [7, 1],
    [3, 9], [3, 4], [3, 2], [3, 6], [3, 8],
    [9, 4], [4, 2], [2, 6], [6, 8], [8, 9],
    [4, 5], [5, 9], [9, 1], [1, 8], [8, 7],
    [7, 6], [6, 10], [10, 2], [2, 11], [11, 4]
  ];

  let meshRotX = 0;
  let meshRotY = 0;
  let meshRotZ = 0;
  let animTime = 0;

  const focalLength = 480;

  function render() {
    ctx.clearRect(0, 0, width, height);
    animTime += 1;

    // Smooth inertia interpolation for mouse parallax
    currentRotX += (targetRotX - currentRotX) * 0.05;
    currentRotY += (targetRotY - currentRotY) * 0.05;

    // Multi-plane CSS Mesh background parallax
    document.documentElement.style.setProperty('--mouse-parallax-x', `${(currentRotY * 26).toFixed(1)}px`);
    document.documentElement.style.setProperty('--mouse-parallax-y', `${(currentRotX * 18).toFixed(1)}px`);

    meshRotX += 0.003;
    meshRotY += 0.005;
    meshRotZ += 0.002;

    const isDark = document.body.classList.contains('dark-theme');

    // ==========================================================
    // ⭐ 0. THOUSANDS OF DEEP TWINKLING STARS (WITH MOUSE PARALLAX)
    // ==========================================================
    for (let i = 0; i < deepStars.length; i++) {
      const s = deepStars[i];

      // Multi-layer mouse movement parallax calculation
      const sx = s.baseX + currentRotY * s.parallaxX;
      const sy = s.baseY + currentRotX * s.parallaxY;

      // Viewport boundary wrap for endless seamless parallax field
      let renderX = sx;
      let renderY = sy;
      if (renderX < -20) renderX += width + 40;
      else if (renderX > width + 20) renderX -= width + 40;
      if (renderY < -20) renderY += height + 40;
      else if (renderY > height + 20) renderY -= height + 40;

      // Organic twinkling oscillation
      const twinkle = (Math.sin(animTime * s.twinkleSpeed + s.phase) + 1) * 0.5;

      // Interactive mouse proximity flare
      const dxMouse = renderX - rawMouseX;
      const dyMouse = renderY - rawMouseY;
      const distMouseSq = dxMouse * dxMouse + dyMouse * dyMouse;
      const mouseBoost = distMouseSq < 22500 ? (1 - Math.sqrt(distMouseSq) / 150) * 0.6 : 0; // 150px proximity radius

      const starAlpha = Math.min(s.baseAlpha * (0.35 + twinkle * 0.65) + mouseBoost, 1);

      if (s.colorType === 'white') {
        ctx.fillStyle = isDark ? `rgba(255, 255, 255, ${starAlpha})` : `rgba(15, 23, 42, ${starAlpha * 0.65})`;
      } else if (s.colorType === 'cyan') {
        ctx.fillStyle = isDark ? `rgba(165, 243, 252, ${starAlpha})` : `rgba(2, 132, 199, ${starAlpha * 0.75})`;
      } else if (s.colorType === 'violet') {
        ctx.fillStyle = isDark ? `rgba(233, 213, 255, ${starAlpha})` : `rgba(124, 58, 237, ${starAlpha * 0.75})`;
      } else if (s.colorType === 'gold') {
        ctx.fillStyle = isDark ? `rgba(254, 240, 138, ${starAlpha})` : `rgba(217, 119, 6, ${starAlpha * 0.75})`;
      } else {
        ctx.fillStyle = isDark ? `rgba(186, 230, 253, ${starAlpha})` : `rgba(3, 105, 161, ${starAlpha * 0.75})`;
      }

      if (s.size > 1.3) {
        ctx.beginPath();
        ctx.arc(renderX, renderY, s.size * (0.75 + twinkle * 0.4) + (mouseBoost > 0 ? 0.8 : 0), 0, Math.PI * 2);
        ctx.fill();
      } else {
        ctx.fillRect(renderX, renderY, s.size, s.size);
      }
    }

    // Dynamic Galactic Core Center with responsive composition & mouse parallax
    const galCenterX = centerX + (width > 992 ? width * 0.08 : 0) + currentRotY * 55;
    const galCenterY = centerY + currentRotX * 45;

    // ==========================================================
    // 🌌 A. PULSATING GALACTIC CORE & DEEP SPACE NEBULA CLOUDS
    // ==========================================================
    if (isDark) {
      // 1. Radiant Galactic Nucleus
      const corePulse = Math.sin(animTime * 0.02) * 22;
      const coreRadius = 360 + corePulse;
      const coreGrad = ctx.createRadialGradient(galCenterX, galCenterY, 0, galCenterX, galCenterY, coreRadius);
      coreGrad.addColorStop(0, 'rgba(255, 255, 255, 0.75)');
      coreGrad.addColorStop(0.12, 'rgba(0, 243, 255, 0.48)');
      coreGrad.addColorStop(0.32, 'rgba(168, 85, 247, 0.35)');
      coreGrad.addColorStop(0.62, 'rgba(30, 58, 138, 0.15)');
      coreGrad.addColorStop(1, 'transparent');

      ctx.fillStyle = coreGrad;
      ctx.beginPath();
      ctx.arc(galCenterX, galCenterY, coreRadius, 0, Math.PI * 2);
      ctx.fill();

      // 2. Procedural Deep Space Atmospheric Clouds
      const nebulae = [
        {
          x: centerX - width * 0.25 + currentRotY * 110,
          y: centerY - height * 0.2 + currentRotX * 80,
          r: 440,
          c1: 'rgba(121, 40, 202, 0.22)',
          c2: 'rgba(76, 29, 149, 0.06)'
        },
        {
          x: centerX + width * 0.28 - currentRotY * 95,
          y: centerY + height * 0.22 - currentRotX * 70,
          r: 470,
          c1: 'rgba(0, 85, 255, 0.22)',
          c2: 'rgba(29, 78, 216, 0.06)'
        },
        {
          x: centerX - width * 0.1 + currentRotY * 85,
          y: centerY + height * 0.35 + currentRotX * 65,
          r: 390,
          c1: 'rgba(0, 243, 255, 0.14)',
          c2: 'rgba(2, 132, 199, 0.03)'
        }
      ];

      for (let i = 0; i < nebulae.length; i++) {
        const neb = nebulae[i];
        const grad = ctx.createRadialGradient(neb.x, neb.y, 0, neb.x, neb.y, neb.r);
        grad.addColorStop(0, neb.c1);
        grad.addColorStop(0.6, neb.c2);
        grad.addColorStop(1, 'transparent');
        ctx.fillStyle = grad;
        ctx.beginPath();
        ctx.arc(neb.x, neb.y, neb.r, 0, Math.PI * 2);
        ctx.fill();
      }
    }

    // ==========================================================
    // 🌌 B. ROTATING SPIRAL GALAXY STARDUST (4-ARM DISC)
    // ==========================================================
    for (let i = 0; i < galaxyStars.length; i++) {
      const s = galaxyStars[i];
      s.angle += s.orbitalSpeed;

      // 3D tilted disc projection for spiral galaxy
      const sx = galCenterX + Math.cos(s.angle) * s.r;
      const sy = galCenterY + Math.sin(s.angle) * s.r * 0.65;

      if (sx < -20 || sx > width + 20 || sy < -20 || sy > height + 20) continue;

      const twinkle = (Math.sin(animTime * s.twinkleSpeed + s.phase) + 1) / 2;
      const dxMouse = sx - rawMouseX;
      const dyMouse = sy - rawMouseY;
      const distMouse = Math.sqrt(dxMouse * dxMouse + dyMouse * dyMouse);
      const mouseBoost = distMouse < 160 ? (1 - distMouse / 160) * 0.5 : 0;
      const starAlpha = Math.min(s.baseAlpha * (0.55 + twinkle * 0.45) + mouseBoost, 1);

      ctx.beginPath();
      ctx.arc(sx, sy, Math.max(s.size + twinkle * 0.4, 0.6), 0, Math.PI * 2);

      if (s.colorType === 'white') {
        ctx.fillStyle = isDark ? `rgba(255, 255, 255, ${starAlpha})` : `rgba(15, 23, 42, ${starAlpha * 0.7})`;
      } else if (s.colorType === 'cyan') {
        ctx.fillStyle = isDark ? `rgba(0, 243, 255, ${starAlpha})` : `rgba(2, 132, 199, ${starAlpha * 0.8})`;
      } else if (s.colorType === 'purple') {
        ctx.fillStyle = isDark ? `rgba(192, 132, 252, ${starAlpha})` : `rgba(124, 58, 237, ${starAlpha * 0.8})`;
      } else if (s.colorType === 'magenta') {
        ctx.fillStyle = isDark ? `rgba(255, 0, 127, ${starAlpha})` : `rgba(219, 39, 119, ${starAlpha * 0.8})`;
      } else {
        ctx.fillStyle = isDark ? `rgba(56, 189, 248, ${starAlpha})` : `rgba(3, 105, 161, ${starAlpha * 0.8})`;
      }
      ctx.fill();
    }

    // ==========================================================
    // ✨ C. 3D FLOATING GLOWING SPACE PARTICLES
    // ==========================================================
    const projectedParticles = [];

    // 1. Update and Project 3D Glowing Particles
    for (let i = 0; i < particles.length; i++) {
      const p = particles[i];

      // Update positions with boundary wrap
      p.x += p.vx;
      p.y += p.vy;
      p.z += p.vz;

      if (p.x < -fieldRadius) p.x = fieldRadius;
      if (p.x > fieldRadius) p.x = -fieldRadius;
      if (p.y < -fieldRadius) p.y = fieldRadius;
      if (p.y > fieldRadius) p.y = -fieldRadius;
      if (p.z < -fieldRadius) p.z = fieldRadius;
      if (p.z > fieldRadius) p.z = -fieldRadius;

      // 3D Parallax Rotation
      let x1 = p.x * Math.cos(currentRotY) - p.z * Math.sin(currentRotY);
      let z1 = p.x * Math.sin(currentRotY) + p.z * Math.cos(currentRotY);
      let y1 = p.y * Math.cos(currentRotX) - z1 * Math.sin(currentRotX);
      let z2 = p.y * Math.sin(currentRotX) + z1 * Math.cos(currentRotX);

      const depth = z2 + 800;
      if (depth > 20) {
        const scale = focalLength / depth;
        const screenX = centerX + x1 * scale;
        const screenY = centerY + y1 * scale;

        // Twinkle oscillation
        const twinkle = (Math.sin(animTime * p.twinkleSpeed + p.phase) + 1) / 2;

        // Proximity to mouse cursor boosts glow!
        const dxMouse = screenX - rawMouseX;
        const dyMouse = screenY - rawMouseY;
        const distMouse = Math.sqrt(dxMouse * dxMouse + dyMouse * dyMouse);
        const mouseBoost = distMouse < 180 ? (1 - distMouse / 180) * 0.6 : 0;

        const baseAlpha = Math.min(Math.max((depth / 1200), 0.15), 0.85);
        const alpha = Math.min(baseAlpha * (0.6 + twinkle * 0.4) + mouseBoost, 1);

        projectedParticles.push({
          x: screenX,
          y: screenY,
          radius: (p.radius + twinkle * 1.2) * scale,
          colorType: p.colorType,
          alpha: alpha,
          isSparkle: p.isSparkle,
          twinkle: twinkle,
          scale: scale
        });
      }
    }

    // 2. Draw Subtle Glowing Constellation Filaments between close particles
    ctx.lineWidth = 0.75;
    const maxLinkDist = 80;
    for (let i = 0; i < projectedParticles.length; i++) {
      const p1 = projectedParticles[i];
      for (let j = i + 1; j < projectedParticles.length; j++) {
        const p2 = projectedParticles[j];
        const dx = p1.x - p2.x;
        const dy = p1.y - p2.y;
        const dist = Math.sqrt(dx * dx + dy * dy);
        if (dist < maxLinkDist) {
          const linkAlpha = (1 - dist / maxLinkDist) * 0.2 * Math.min(p1.alpha, p2.alpha);
          ctx.beginPath();
          ctx.moveTo(p1.x, p1.y);
          ctx.lineTo(p2.x, p2.y);
          ctx.strokeStyle = isDark
            ? `rgba(0, 243, 255, ${linkAlpha})`
            : `rgba(2, 132, 199, ${linkAlpha * 0.8})`;
          ctx.stroke();
        }
      }
    }

    // 3. Render ✨ Glowing Particles and Star Diffraction Flares
    for (let i = 0; i < projectedParticles.length; i++) {
      const p = projectedParticles[i];
      let coreColor, glowColor;

      if (p.colorType === 'cyan') {
        coreColor = isDark ? `rgba(200, 250, 255, ${p.alpha})` : `rgba(2, 132, 199, ${p.alpha})`;
        glowColor = isDark ? '#00f3ff' : '#0284c7';
      } else if (p.colorType === 'magenta') {
        coreColor = isDark ? `rgba(255, 210, 240, ${p.alpha})` : `rgba(219, 39, 119, ${p.alpha})`;
        glowColor = isDark ? '#ff007f' : '#db2777';
      } else if (p.colorType === 'purple') {
        coreColor = isDark ? `rgba(235, 210, 255, ${p.alpha})` : `rgba(124, 58, 237, ${p.alpha})`;
        glowColor = isDark ? '#9d4edd' : '#7c3aed';
      } else if (p.colorType === 'gold') {
        coreColor = isDark ? `rgba(255, 250, 220, ${p.alpha})` : `rgba(217, 119, 6, ${p.alpha})`;
        glowColor = isDark ? '#ffd166' : '#d97706';
      } else {
        coreColor = isDark ? `rgba(210, 255, 240, ${p.alpha})` : `rgba(5, 150, 105, ${p.alpha})`;
        glowColor = isDark ? '#00ffaa' : '#059669';
      }

      // Glowing Halo
      ctx.beginPath();
      ctx.arc(p.x, p.y, Math.max(p.radius, 0.8), 0, Math.PI * 2);
      ctx.fillStyle = coreColor;
      ctx.shadowBlur = isDark ? Math.round(14 * p.scale + p.twinkle * 6) : 6;
      ctx.shadowColor = glowColor;
      ctx.fill();

      // ✨ 4-Point Star Sparkle Glint
      if (p.isSparkle && p.twinkle > 0.32) {
        const flareSize = (p.radius * 2.8 + p.twinkle * 4.5);
        ctx.beginPath();
        ctx.moveTo(p.x - flareSize, p.y);
        ctx.lineTo(p.x + flareSize, p.y);
        ctx.moveTo(p.x, p.y - flareSize);
        ctx.lineTo(p.x, p.y + flareSize);
        ctx.strokeStyle = isDark
          ? `rgba(255, 255, 255, ${p.alpha * p.twinkle * 0.88})`
          : `rgba(2, 132, 199, ${p.alpha * p.twinkle * 0.6})`;
        ctx.lineWidth = 1.1;
        ctx.stroke();
      }

      ctx.shadowBlur = 0;
    }

    // ==========================================================
    // 🌠 D. RADIANT COSMIC SHOOTING STARS (METEORS & SPARK TRAILS)
    // ==========================================================
    nextMeteorTime--;
    if (nextMeteorTime <= 0) {
      spawnMeteor();
      // Frequent active showers: spawn every 35 to 65 frames (under 1 second)
      nextMeteorTime = Math.floor(Math.random() * 30) + 35;
    }

    // Render active meteors
    for (let i = meteors.length - 1; i >= 0; i--) {
      const m = meteors[i];
      m.x += m.vx;
      m.y += m.vy;
      m.life -= m.decay;

      // Drop glowing trail sparks
      if (Math.random() < 0.7) {
        meteorSparks.push({
          x: m.x + (Math.random() - 0.5) * 8,
          y: m.y + (Math.random() - 0.5) * 8,
          vx: (Math.random() - 0.5) * 0.9,
          vy: (Math.random() - 0.5) * 0.9,
          alpha: m.life * 0.9,
          color: m.color,
          size: Math.random() * 2 + 1.2
        });
      }

      if (m.life <= 0 || m.x > width + 250 || m.y > height + 250) {
        meteors.splice(i, 1);
        continue;
      }

      const mag = Math.hypot(m.vx, m.vy);
      const tailX = m.x - (m.vx / mag) * m.length;
      const tailY = m.y - (m.vy / mag) * m.length;

      // Radiant Comet Tail Gradient
      const grad = ctx.createLinearGradient(tailX, tailY, m.x, m.y);
      grad.addColorStop(0, 'transparent');
      grad.addColorStop(0.65, m.color);
      grad.addColorStop(1, '#ffffff');

      ctx.beginPath();
      ctx.moveTo(tailX, tailY);
      ctx.lineTo(m.x, m.y);
      ctx.strokeStyle = grad;
      ctx.lineWidth = Math.max(3.2 * m.life, 1.2);
      ctx.shadowBlur = isDark ? 16 : 6;
      ctx.shadowColor = m.color;
      ctx.stroke();

      // Glowing White-Hot Meteor Head
      ctx.beginPath();
      ctx.arc(m.x, m.y, Math.max(3.5 * m.life, 1), 0, Math.PI * 2);
      ctx.fillStyle = '#ffffff';
      ctx.shadowBlur = isDark ? 20 : 8;
      ctx.shadowColor = m.color;
      ctx.fill();

      // Star cross-glint on head
      const flare = 7 * m.life;
      ctx.beginPath();
      ctx.moveTo(m.x - flare, m.y);
      ctx.lineTo(m.x + flare, m.y);
      ctx.moveTo(m.x, m.y - flare);
      ctx.lineTo(m.x, m.y + flare);
      ctx.strokeStyle = `rgba(255, 255, 255, ${m.life})`;
      ctx.lineWidth = 1.2;
      ctx.stroke();

      ctx.shadowBlur = 0;
    }

    // Render Trailing Ember Sparks
    for (let i = meteorSparks.length - 1; i >= 0; i--) {
      const sp = meteorSparks[i];
      sp.x += sp.vx;
      sp.y += sp.vy;
      sp.alpha -= 0.035;

      if (sp.alpha <= 0) {
        meteorSparks.splice(i, 1);
        continue;
      }

      ctx.beginPath();
      ctx.arc(sp.x, sp.y, sp.size * sp.alpha, 0, Math.PI * 2);
      ctx.fillStyle = sp.color;
      ctx.globalAlpha = sp.alpha;
      ctx.fill();
      ctx.globalAlpha = 1;
    }

    // ==========================================================
    // 🔷 E. 3D ROTATING GEOMETRIC TRON POLYHEDRON
    // ==========================================================
    const meshOffsetX = width > 992 ? width * 0.28 : 0;
    const meshOffsetY = width > 992 ? -height * 0.05 : -height * 0.2;
    const totalRotX = meshRotX + currentRotX * 0.8;
    const totalRotY = meshRotY + currentRotY * 0.8;
    const totalRotZ = meshRotZ;

    const projectedVertices = [];

    for (let i = 0; i < baseVertices.length; i++) {
      const v = baseVertices[i];

      let y1 = v.y * Math.cos(totalRotX) - v.z * Math.sin(totalRotX);
      let z1 = v.y * Math.sin(totalRotX) + v.z * Math.cos(totalRotX);
      let x2 = v.x * Math.cos(totalRotY) + z1 * Math.sin(totalRotY);
      let z2 = -v.x * Math.sin(totalRotY) + z1 * Math.cos(totalRotY);
      let x3 = x2 * Math.cos(totalRotZ) - y1 * Math.sin(totalRotZ);
      let y3 = x2 * Math.sin(totalRotZ) + y1 * Math.cos(totalRotZ);

      const depth = z2 + 650;
      const scale = focalLength / depth;
      const screenX = centerX + meshOffsetX + x3 * scale;
      const screenY = centerY + meshOffsetY + y3 * scale;

      projectedVertices.push({ x: screenX, y: screenY, z: z2, scale });
    }

    // Draw Neon Laser Edges
    ctx.lineWidth = 1.2;
    for (let i = 0; i < edges.length; i++) {
      const [startIndex, endIndex] = edges[i];
      const p1 = projectedVertices[startIndex];
      const p2 = projectedVertices[endIndex];

      const avgZ = (p1.z + p2.z) / 2;
      const edgeAlpha = Math.min(Math.max((avgZ + 150) / 300, 0.1), 0.65);

      ctx.beginPath();
      ctx.moveTo(p1.x, p1.y);
      ctx.lineTo(p2.x, p2.y);

      if (isDark) {
        ctx.strokeStyle = `rgba(0, 243, 255, ${edgeAlpha})`;
        ctx.shadowBlur = 6;
        ctx.shadowColor = 'rgba(0, 243, 255, 0.6)';
      } else {
        ctx.strokeStyle = `rgba(2, 132, 199, ${edgeAlpha * 0.8})`;
        ctx.shadowBlur = 3;
        ctx.shadowColor = 'rgba(2, 132, 199, 0.3)';
      }
      ctx.stroke();
      ctx.shadowBlur = 0;
    }

    // Draw Neon Laser Nodes / Vertices
    for (let i = 0; i < projectedVertices.length; i++) {
      const pv = projectedVertices[i];
      ctx.beginPath();
      ctx.arc(pv.x, pv.y, 2.8 * pv.scale, 0, Math.PI * 2);
      ctx.fillStyle = isDark ? '#00f3ff' : '#0284c7';
      ctx.shadowBlur = 12;
      ctx.shadowColor = isDark ? '#00f3ff' : 'rgba(2, 132, 199, 0.6)';
      ctx.fill();
      ctx.shadowBlur = 0;
    }

    animationFrameId = requestAnimationFrame(render);
  }

  render();
}

/* ==========================================================
   2. INTERACTIVE 3D CARD TILT & SPECULAR GLARE ENGINE
   Physics-based 3D rotation, preserve-3d and layered depth
   ========================================================== */
function init3DTilt() {
  const tiltElements = document.querySelectorAll('[data-tilt]');
  if (!tiltElements.length) return;

  const maxTilt = 12; // Maximum tilt angle in degrees
  const perspective = 1000;

  tiltElements.forEach((element) => {
    // Add specular glare overlay
    let glareContainer = element.querySelector('.js-tilt-glare');
    let glareInner = null;

    if (!glareContainer) {
      glareContainer = document.createElement('div');
      glareContainer.className = 'js-tilt-glare';
      glareInner = document.createElement('div');
      glareInner.className = 'js-tilt-glare-inner';
      glareContainer.appendChild(glareInner);
      element.appendChild(glareContainer);
    } else {
      glareInner = glareContainer.querySelector('.js-tilt-glare-inner');
    }

    let isHovering = false;

    function handleMouseMove(e) {
      const rect = element.getBoundingClientRect();
      const clientX = e.clientX;
      const clientY = e.clientY;

      const x = clientX - rect.left;
      const y = clientY - rect.top;

      const normX = (x / rect.width) * 2 - 1;
      const normY = (y / rect.height) * 2 - 1;

      const rotateX = -normY * maxTilt;
      const rotateY = normX * maxTilt;

      element.style.transform = `perspective(${perspective}px) rotateX(${rotateX.toFixed(2)}deg) rotateY(${rotateY.toFixed(2)}deg) scale3d(1.02, 1.02, 1.02)`;

      // Specular glare reflection
      if (glareInner) {
        const glareX = (x / rect.width) * 100;
        const glareY = (y / rect.height) * 100;
        glareInner.style.width = `${rect.width * 1.8}px`;
        glareInner.style.height = `${rect.width * 1.8}px`;
        glareInner.style.left = `${glareX}%`;
        glareInner.style.top = `${glareY}%`;
        glareInner.style.opacity = '0.35';
      }
    }

    function handleMouseEnter() {
      isHovering = true;
      element.style.transition = 'transform 0.1s ease-out, box-shadow 0.25s ease';
    }

    function handleMouseLeave() {
      isHovering = false;
      element.style.transition = 'transform 0.5s cubic-bezier(0.16, 1, 0.3, 1), box-shadow 0.5s ease';
      element.style.transform = `perspective(${perspective}px) rotateX(0deg) rotateY(0deg) scale3d(1, 1, 1)`;

      if (glareInner) {
        glareInner.style.opacity = '0';
      }
    }

    element.addEventListener('mouseenter', handleMouseEnter);
    element.addEventListener('mousemove', handleMouseMove);
    element.addEventListener('mouseleave', handleMouseLeave);
  });
}

/* ==========================================================
   3. CURSOR GLOW FOLLOWER (SMOOTH LERP)
   ========================================================== */
function initCursorGlow() {
  const cursorGlow = document.getElementById('cursor-glow');
  if (!cursorGlow) return;

  let mouseX = -500;
  let mouseY = -500;
  let currentX = -500;
  let currentY = -500;

  window.addEventListener('mousemove', (e) => {
    mouseX = e.clientX;
    mouseY = e.clientY;
  });

  function animateGlow() {
    currentX += (mouseX - currentX) * 0.15;
    currentY += (mouseY - currentY) * 0.15;

    cursorGlow.style.left = `${currentX}px`;
    cursorGlow.style.top = `${currentY}px`;

    requestAnimationFrame(animateGlow);
  }

  animateGlow();
}

/* ==========================================================
   4. TYPING TEXT EFFECT (SPACE GROTESK ACCENT)
   ========================================================== */
function initTypingEffect() {
  const typedTextSpan = document.getElementById('typed-text');
  if (!typedTextSpan) return;

  const roles = [
    'Futuristic Web Developer',
    'Neon & 3D UI Designer',
    'Space Grotesk Specialist',
    'Creative Frontend Engineer',
    'Tech Problem Solver'
  ];

  let roleIndex = 0;
  let charIndex = 0;
  let isDeleting = false;
  const typingDelay = 100;
  const erasingDelay = 55;
  const newTextDelay = 1800;

  function typeEffect() {
    const currentRole = roles[roleIndex];

    if (isDeleting) {
      typedTextSpan.textContent = currentRole.substring(0, charIndex - 1);
      charIndex--;
    } else {
      typedTextSpan.textContent = currentRole.substring(0, charIndex + 1);
      charIndex++;
    }

    if (!isDeleting && charIndex === currentRole.length) {
      isDeleting = true;
      setTimeout(typeEffect, newTextDelay);
    } else if (isDeleting && charIndex === 0) {
      isDeleting = false;
      roleIndex = (roleIndex + 1) % roles.length;
      setTimeout(typeEffect, 400);
    } else {
      setTimeout(typeEffect, isDeleting ? erasingDelay : typingDelay);
    }
  }

  setTimeout(typeEffect, 600);
}

/* ==========================================================
   5. THEME TOGGLE (DARK GLASS / CRYSTAL LIGHT GLASS)
   ========================================================== */
function initThemeToggle() {
  const themeToggleBtn = document.getElementById('theme-toggle');
  const themeIcon = document.getElementById('theme-icon');
  const savedTheme = localStorage.getItem('balu-theme') || 'dark';

  if (savedTheme === 'light') {
    document.body.classList.remove('dark-theme');
    document.body.classList.add('light-theme');
    if (themeIcon) {
      themeIcon.classList.remove('fa-moon');
      themeIcon.classList.add('fa-sun');
    }
  }

  if (themeToggleBtn && themeIcon) {
    themeToggleBtn.addEventListener('click', () => {
      if (document.body.classList.contains('dark-theme')) {
        document.body.classList.remove('dark-theme');
        document.body.classList.add('light-theme');
        themeIcon.classList.remove('fa-moon');
        themeIcon.classList.add('fa-sun');
        localStorage.setItem('balu-theme', 'light');
        showToast('Switched to Crystal Ice Mode ☀️');
      } else {
        document.body.classList.remove('light-theme');
        document.body.classList.add('dark-theme');
        themeIcon.classList.remove('fa-sun');
        themeIcon.classList.add('fa-moon');
        localStorage.setItem('balu-theme', 'dark');
        showToast('Switched to Cyber Neon Mode ⚡');
      }
    });
  }
}

/* ==========================================================
   6. MOBILE GLASS NAVIGATION DRAWER
   ========================================================== */
function initMobileNav() {
  const hamburger = document.getElementById('hamburger');
  const navbar = document.getElementById('navbar');
  const navLinks = document.querySelectorAll('.nav-link');

  if (!hamburger || !navbar) return;

  hamburger.addEventListener('click', () => {
    hamburger.classList.toggle('active');
    navbar.classList.toggle('open');
  });

  navLinks.forEach((link) => {
    link.addEventListener('click', () => {
      hamburger.classList.remove('active');
      navbar.classList.remove('open');
    });
  });

  document.addEventListener('click', (e) => {
    if (!navbar.contains(e.target) && !hamburger.contains(e.target) && navbar.classList.contains('open')) {
      hamburger.classList.remove('active');
      navbar.classList.remove('open');
    }
  });
}

/* ==========================================================
   7. SCROLLSPY & HEADER COMPACT DOCK EFFECT
   ========================================================== */
function initScrollSpy() {
  const header = document.getElementById('header');
  const sections = document.querySelectorAll('section[id]');
  const navLinks = document.querySelectorAll('.nav-link');

  window.addEventListener('scroll', () => {
    const scrollY = window.pageYOffset;

    if (header) {
      if (scrollY > 40) {
        header.classList.add('scrolled');
      } else {
        header.classList.remove('scrolled');
      }
    }

    let current = '';
    const atBottom = (window.innerHeight + window.pageYOffset) >= (document.documentElement.scrollHeight - 60);

    if (atBottom) {
      current = 'contact';
    } else {
      sections.forEach((section) => {
        const sectionTop = section.offsetTop - 140;
        const sectionHeight = section.offsetHeight;
        if (scrollY >= sectionTop && scrollY < sectionTop + sectionHeight) {
          current = section.getAttribute('id');
        }
      });
    }

    if (current) {
      navLinks.forEach((link) => {
        link.classList.remove('active');
        const href = link.getAttribute('href');
        if (href === `#${current}` || href.endsWith(`#${current}`)) {
          link.classList.add('active');
        }
      });
    }
  });
}

/* ==========================================================
   8. CONTACT FORM SUBMISSION HANDLER
   ========================================================== */
function initContactForm() {
  const contactForm = document.getElementById('contact-form');
  const formStatus = document.getElementById('form-status');
  const submitBtn = document.getElementById('submit-btn');

  if (!contactForm) return;

  contactForm.addEventListener('submit', (e) => {
    e.preventDefault();

    const name = document.getElementById('name').value.trim();
    const email = document.getElementById('email').value.trim();
    const subject = document.getElementById('subject').value.trim();
    const message = document.getElementById('message').value.trim();

    if (!name || !email || !subject || !message) {
      if (formStatus) {
        formStatus.className = 'form-status error';
        formStatus.textContent = 'Please fill out all fields before submitting.';
      }
      return;
    }

    const originalContent = submitBtn.innerHTML;
    submitBtn.disabled = true;
    submitBtn.innerHTML = '<i class="fa-solid fa-spinner fa-spin"></i> <span>Preparing Glass Message...</span>';

    setTimeout(() => {
      const mailtoLink = `mailto:balukuda4@gmail.com?subject=${encodeURIComponent(
        `[Portfolio Contact] ${subject} - from ${name}`
      )}&body=${encodeURIComponent(
        `Hi Balu,\n\nName: ${name}\nEmail: ${email}\n\nMessage:\n${message}`
      )}`;

      window.location.href = mailtoLink;

      if (formStatus) {
        formStatus.className = 'form-status success';
        formStatus.innerHTML = `✓ Thank you <strong>${name}</strong>! Your email client is launching.`;
      }

      contactForm.reset();
      submitBtn.disabled = false;
      submitBtn.innerHTML = originalContent;
      showToast('Message ready! Opening email client... 🚀');
    }, 600);
  });
}

/* ==========================================================
   9. GLASS TOAST NOTIFICATION UTILITY
   ========================================================== */
function showToast(message) {
  let toast = document.getElementById('toast');
  if (!toast) return;

  toast.innerHTML = `<i class="fa-solid fa-circle-check"></i> <span>${message}</span>`;
  toast.classList.add('show');

  setTimeout(() => {
    toast.classList.remove('show');
  }, 3400);
}

/* ==========================================================
   10. CLIPBOARD COPY UTILITIES
   ========================================================== */
function copyText(text, successMessage) {
  if (navigator.clipboard && window.isSecureContext) {
    navigator.clipboard.writeText(text).then(() => {
      showToast(successMessage || 'Copied to clipboard!');
    }).catch(() => {
      fallbackCopy(text, successMessage);
    });
  } else {
    fallbackCopy(text, successMessage);
  }
}

function fallbackCopy(text, successMessage) {
  const textArea = document.createElement('textarea');
  textArea.value = text;
  textArea.style.position = 'fixed';
  textArea.style.left = '-999999px';
  textArea.style.top = '-999999px';
  document.body.appendChild(textArea);
  textArea.focus();
  textArea.select();
  try {
    document.execCommand('copy');
    showToast(successMessage || 'Copied to clipboard!');
  } catch (err) {
    showToast('Failed to copy. Please copy manually.');
  }
  document.body.removeChild(textArea);
}

function copyContactInfo() {
  const info = `Name: Balu\nEmail: balukuda4@gmail.com\nPhone: +91 6300328575\nLocation: Visakhapatnam, Andhra Pradesh`;
  copyText(info, 'Balu\'s contact details copied to clipboard!');
}
