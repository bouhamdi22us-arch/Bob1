<!doctype html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bikini Bottom Crew</title>

  <!-- Google Fonts: Baloo 2 (display) + Nunito (body) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;600;700;800&family=Nunito:wght@400;600;700&display=swap" rel="stylesheet" />

  <!-- Tailwind Play CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            display: ['"Baloo 2"', 'system-ui', 'sans-serif'],
            body: ['Nunito', 'system-ui', 'sans-serif'],
          },
        },
      },
    }
  </script>

  <!-- Import map para React + lucide-react -->
  <script type="importmap">
  {
    "imports": {
      "react": "https://esm.sh/react@18.3.1",
      "react-dom/client": "https://esm.sh/react-dom@18.3.1/client",
      "lucide-react": "https://esm.sh/lucide-react@0.408.0?deps=react@18.3.1"
    }
  }
  </script>

  <!-- Babel standalone para compilar TSX en el navegador -->
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

  <style>
    html, body, #root { height: 100%; margin: 0; }
    body { font-family: 'Nunito', system-ui, sans-serif; overflow: hidden; }

    @keyframes bubble-rise {
      0%   { transform: translateY(0) scale(1);     opacity: 0; }
      10%  { opacity: 0.6; }
      90%  { opacity: 0.4; }
      100% { transform: translateY(-110vh) scale(1.2); opacity: 0; }
    }
    .bubble {
      position: absolute;
      bottom: -40px;
      border-radius: 9999px;
      background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.8), rgba(255,255,255,0.1) 60%, rgba(255,255,255,0) 70%);
      border: 1px solid rgba(255,255,255,0.25);
      animation-name: bubble-rise;
      animation-timing-function: linear;
      animation-iteration-count: infinite;
      pointer-events: none;
    }
  </style>
</head>
<body>
  <div id="root"></div>

  <script type="text/babel" data-type="module" data-presets="typescript,react">
    import React, { useMemo, useState } from 'react'
    import { createRoot } from 'react-dom/client'
    import { ChevronLeft, ChevronRight, ArrowRight } from 'lucide-react'

    /* ---------------- Personajes + SVGs ---------------- */

    const SpongeBob = () => (
      <svg viewBox="0 0 200 260" className="h-full w-full drop-shadow-2xl">
        <rect x="40" y="30" width="120" height="150" rx="14" fill="#FFE14D" stroke="#3a2a00" strokeWidth="4"/>
        <circle cx="60" cy="60" r="6" fill="#E8B923"/><circle cx="150" cy="90" r="5" fill="#E8B923"/>
        <circle cx="80" cy="140" r="5" fill="#E8B923"/><circle cx="140" cy="150" r="6" fill="#E8B923"/>
        <circle cx="80" cy="90" r="18" fill="#fff" stroke="#3a2a00" strokeWidth="3"/>
        <circle cx="120" cy="90" r="18" fill="#fff" stroke="#3a2a00" strokeWidth="3"/>
        <circle cx="82" cy="92" r="8" fill="#2D7DD2"/><circle cx="122" cy="92" r="8" fill="#2D7DD2"/>
        <circle cx="84" cy="90" r="3" fill="#000"/><circle cx="124" cy="90" r="3" fill="#000"/>
        <circle cx="100" cy="115" r="5" fill="#E57373"/>
        <path d="M70 130 Q100 160 130 130" fill="#fff" stroke="#3a2a00" strokeWidth="3"/>
        <rect x="78" y="132" width="8" height="10" fill="#fff" stroke="#3a2a00" strokeWidth="2"/>
        <rect x="114" y="132" width="8" height="10" fill="#fff" stroke="#3a2a00" strokeWidth="2"/>
        <rect x="40" y="180" width="120" height="22" fill="#fff" stroke="#3a2a00" strokeWidth="3"/>
        <rect x="40" y="202" width="120" height="22" fill="#8B5A2B" stroke="#3a2a00" strokeWidth="3"/>
        <rect x="92" y="180" width="16" height="44" fill="#C62828"/>
        <rect x="70" y="224" width="20" height="30" fill="#FFE14D" stroke="#3a2a00" strokeWidth="3"/>
        <rect x="110" y="224" width="20" height="30" fill="#FFE14D" stroke="#3a2a00" strokeWidth="3"/>
        <rect x="62" y="250" width="36" height="10" fill="#1a1a1a"/>
        <rect x="102" y="250" width="36" height="10" fill="#1a1a1a"/>
      </svg>
    )

    const Patrick = () => (
      <svg viewBox="0 0 200 260" className="h-full w-full drop-shadow-2xl">
        <path d="M100 20 L150 130 L130 250 L70 250 L50 130 Z" fill="#FF8FB1" stroke="#5a1a2a" strokeWidth="4"/>
        <circle cx="82" cy="120" r="10" fill="#fff" stroke="#5a1a2a" strokeWidth="3"/>
        <circle cx="118" cy="120" r="10" fill="#fff" stroke="#5a1a2a" strokeWidth="3"/>
        <circle cx="84" cy="122" r="4" fill="#000"/><circle cx="120" cy="122" r="4" fill="#000"/>
        <path d="M78 150 Q100 175 122 150" fill="#5a1a2a"/>
        <path d="M60 200 Q100 215 140 200 L140 250 L60 250 Z" fill="#9CCC65" stroke="#5a1a2a" strokeWidth="3"/>
        <circle cx="80" cy="220" r="6" fill="#7E57C2"/><circle cx="115" cy="235" r="7" fill="#7E57C2"/>
        <circle cx="125" cy="210" r="5" fill="#7E57C2"/>
      </svg>
    )

    const Squidward = () => (
      <svg viewBox="0 0 200 260" className="h-full w-full drop-shadow-2xl">
        <ellipse cx="100" cy="80" rx="55" ry="65" fill="#9CC4B8" stroke="#1f3a34" strokeWidth="4"/>
        <ellipse cx="82" cy="70" rx="10" ry="14" fill="#fff" stroke="#1f3a34" strokeWidth="3"/>
        <ellipse cx="118" cy="70" rx="10" ry="14" fill="#fff" stroke="#1f3a34" strokeWidth="3"/>
        <circle cx="82" cy="74" r="4" fill="#7a1a1a"/><circle cx="118" cy="74" r="4" fill="#7a1a1a"/>
        <path d="M100 80 Q92 130 100 150 Q108 130 100 80" fill="#7FA99B" stroke="#1f3a34" strokeWidth="3"/>
        <path d="M80 120 Q100 115 120 120" stroke="#1f3a34" strokeWidth="3" fill="none"/>
        <rect x="70" y="145" width="60" height="80" fill="#B58A4A" stroke="#1f3a34" strokeWidth="3"/>
        <rect x="78" y="225" width="14" height="30" fill="#9CC4B8" stroke="#1f3a34" strokeWidth="3"/>
        <rect x="108" y="225" width="14" height="30" fill="#9CC4B8" stroke="#1f3a34" strokeWidth="3"/>
      </svg>
    )

    const Sandy = () => (
      <svg viewBox="0 0 200 260" className="h-full w-full drop-shadow-2xl">
        <circle cx="100" cy="110" r="78" fill="none" stroke="#E0E0E0" strokeWidth="6" opacity="0.9"/>
        <circle cx="100" cy="110" r="78" fill="#B3E5FC" opacity="0.25"/>
        <circle cx="100" cy="115" r="48" fill="#A1662F" stroke="#3a2200" strokeWidth="3"/>
        <circle cx="85" cy="108" r="6" fill="#fff"/><circle cx="115" cy="108" r="6" fill="#fff"/>
        <circle cx="86" cy="110" r="3" fill="#000"/><circle cx="116" cy="110" r="3" fill="#000"/>
        <ellipse cx="100" cy="128" rx="6" ry="4" fill="#3a2200"/>
        <path d="M88 138 Q100 148 112 138" stroke="#3a2200" strokeWidth="3" fill="none"/>
        <circle cx="78" cy="80" r="10" fill="#A1662F" stroke="#3a2200" strokeWidth="2"/>
        <circle cx="122" cy="80" r="10" fill="#A1662F" stroke="#3a2200" strokeWidth="2"/>
        <rect x="60" y="180" width="80" height="70" rx="10" fill="#FAFAFA" stroke="#3a2200" strokeWidth="3"/>
        <rect x="92" y="180" width="16" height="70" fill="#BDBDBD"/>
        <circle cx="120" cy="210" r="8" fill="#FFB300" stroke="#3a2200" strokeWidth="2"/>
      </svg>
    )

    const Krabs = () => (
      <svg viewBox="0 0 200 260" className="h-full w-full drop-shadow-2xl">
        <ellipse cx="100" cy="160" rx="70" ry="55" fill="#E53935" stroke="#3a0000" strokeWidth="4"/>
        <rect x="80" y="90" width="8" height="40" fill="#E53935" stroke="#3a0000" strokeWidth="2"/>
        <rect x="112" y="90" width="8" height="40" fill="#E53935" stroke="#3a0000" strokeWidth="2"/>
        <circle cx="84" cy="80" r="14" fill="#fff" stroke="#3a0000" strokeWidth="3"/>
        <circle cx="116" cy="80" r="14" fill="#fff" stroke="#3a0000" strokeWidth="3"/>
        <circle cx="84" cy="82" r="5" fill="#000"/><circle cx="116" cy="82" r="5" fill="#000"/>
        <path d="M70 150 Q100 170 130 150" stroke="#3a0000" strokeWidth="3" fill="#fff"/>
        <rect x="80" y="152" width="8" height="8" fill="#fff" stroke="#3a0000" strokeWidth="2"/>
        <rect x="112" y="152" width="8" height="8" fill="#fff" stroke="#3a0000" strokeWidth="2"/>
        <path d="M30 150 Q10 130 20 110 Q40 120 40 140 Z" fill="#E53935" stroke="#3a0000" strokeWidth="3"/>
        <path d="M170 150 Q190 130 180 110 Q160 120 160 140 Z" fill="#E53935" stroke="#3a0000" strokeWidth="3"/>
        <rect x="60" y="180" width="80" height="40" fill="#90CAF9" stroke="#3a0000" strokeWidth="3"/>
        <rect x="60" y="200" width="80" height="8" fill="#1a1a1a"/>
        <rect x="92" y="198" width="16" height="12" fill="#FFD54F" stroke="#3a0000" strokeWidth="2"/>
      </svg>
    )

    const characters = [
      { id: 'spongebob', name: 'Bob Esponja',  description: 'Cocinero optimista del Crustáceo Crujiente.', bg: '#7DD3FC', Art: SpongeBob },
      { id: 'patrick',   name: 'Patricio',     description: 'La estrella de mar más leal y despistada.',  bg: '#F9A8D4', Art: Patrick },
      { id: 'squidward', name: 'Calamardo',    description: 'Artista incomprendido y vecino gruñón.',     bg: '#94A3A8', Art: Squidward },
      { id: 'sandy',     name: 'Arenita',      description: 'Ardilla científica experta en kárate.',      bg: '#FCD34D', Art: Sandy },
      { id: 'krabs',     name: 'Don Cangrejo', description: 'Dueño del restaurante y amante del dinero.', bg: '#F87171', Art: Krabs },
    ]

    /* ---------------- Slots del carrusel ---------------- */

    const slotStyles = {
      center:       'z-30 scale-100 blur-0 opacity-100 translate-x-0 bottom-0 h-[78vh] md:h-[88vh]',
      'left-near':  'z-20 scale-[0.62] blur-[2px] opacity-90 -translate-x-[58%] bottom-[6%] h-[60vh] md:h-[68vh]',
      'right-near': 'z-20 scale-[0.62] blur-[2px] opacity-90 translate-x-[58%] bottom-[6%] h-[60vh] md:h-[68vh]',
      'left-far':   'z-10 scale-[0.42] blur-[6px] opacity-40 -translate-x-[110%] bottom-[18%] h-[48vh] md:h-[54vh]',
      'right-far':  'z-10 scale-[0.42] blur-[6px] opacity-40 translate-x-[110%] bottom-[18%] h-[48vh] md:h-[54vh]',
    }

    function getSlot(index, active) {
      const diff = (index - active + characters.length) % characters.length
      switch (diff) {
        case 0: return 'center'
        case 1: return 'right-near'
        case characters.length - 1: return 'left-near'
        case 2: return 'right-far'
        default: return 'left-far'
      }
    }

    /* ---------------- App ---------------- */

    function App() {
      const [active, setActive] = useState(0)
      const current = characters[active]

      const bubbles = useMemo(
        () => Array.from({ length: 22 }).map((_, i) => ({
          id: i,
          left: Math.random() * 100,
          size: 8 + Math.random() * 40,
          duration: 10 + Math.random() * 14,
          delay: Math.random() * 12,
        })),
        []
      )

      const go = (dir) =>
        setActive((p) => (p + dir + characters.length) % characters.length)

      return (
        <section
          className="relative h-screen w-screen overflow-hidden font-body transition-colors duration-[600ms] ease-in-out"
          style={{ backgroundColor: current.bg }}
        >
          {/* Burbujas de fondo */}
          <div className="pointer-events-none absolute inset-0 overflow-hidden">
            {bubbles.map((b) => (
              <span
                key={b.id}
                className="bubble"
                style={{
                  left: `${b.left}%`,
                  width: `${b.size}px`,
                  height: `${b.size}px`,
                  animationDuration: `${b.duration}s`,
                  animationDelay: `${b.delay}s`,
                }}
              />
            ))}
          </div>

          {/* Marca de agua gigante */}
          <h1
            className="pointer-events-none absolute left-1/2 top-1/2 w-full -translate-x-1/2 -translate-y-1/2 select-none text-center font-display font-extrabold uppercase leading-none tracking-tight text-white/15"
            style={{ fontSize: 'clamp(3rem, 14vw, 16rem)' }}
          >
            Bikini Bottom
          </h1>

          {/* Marca superior izquierda */}
          <div className="absolute left-5 top-5 z-40 md:left-10 md:top-8">
            <span className="font-display text-xs font-bold uppercase tracking-[0.3em] text-white/90 md:text-sm">
              Bikini Bottom Crew
            </span>
          </div>

          {/* Carrusel de personajes */}
          <div className="absolute inset-0 flex items-end justify-center">
            {characters.map((c, i) => {
              const slot = getSlot(i, active)
              const Art = c.Art
              return (
                <div
                  key={c.id}
                  className={`absolute flex items-end justify-center transition-all duration-[600ms] ease-in-out ${slotStyles[slot]}`}
                >
                  <Art />
                </div>
              )
            })}
          </div>

          {/* Info inferior izquierda */}
          <div className="absolute bottom-6 left-5 z-40 max-w-[70%] md:bottom-10 md:left-10">
            <h2
              className="font-display font-extrabold uppercase leading-none text-white drop-shadow-lg"
              style={{ fontSize: 'clamp(2rem, 6vw, 5rem)' }}
            >
              {current.name}
            </h2>
            <p className="mt-2 hidden text-sm font-semibold text-white/90 md:block md:text-base">
              {current.description}
            </p>

            <div className="mt-4 flex gap-3">
              <button
                aria-label="Anterior"
                onClick={() => go(-1)}
                className="flex h-11 w-11 items-center justify-center rounded-full border-2 border-white/70 bg-white/10 text-white backdrop-blur transition-all duration-200 hover:scale-110 hover:bg-white/30 md:h-14 md:w-14"
              >
                <ChevronLeft className="h-5 w-5 md:h-6 md:w-6" />
              </button>
              <button
                aria-label="Siguiente"
                onClick={() => go(1)}
                className="flex h-11 w-11 items-center justify-center rounded-full border-2 border-white/70 bg-white/10 text-white backdrop-blur transition-all duration-200 hover:scale-110 hover:bg-white/30 md:h-14 md:w-14"
              >
                <ChevronRight className="h-5 w-5 md:h-6 md:w-6" />
              </button>
            </div>
          </div>

          {/* Ver más inferior derecha */}
          <a
            href="#"
            className="group absolute bottom-8 right-5 z-40 flex items-center gap-2 font-display text-lg font-bold text-white/90 transition-all duration-200 hover:text-white hover:drop-shadow-[0_0_12px_rgba(255,255,255,0.7)] md:bottom-12 md:right-10 md:text-2xl"
          >
            Ver más
            <ArrowRight className="h-5 w-5 transition-transform duration-200 group-hover:translate-x-1 md:h-6 md:w-6" />
          </a>
        </section>
      )
    }

    createRoot(document.getElementById('root')).render(<App />)
  </script>
</body>
</html>
