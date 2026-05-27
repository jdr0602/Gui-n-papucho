# Gui-n-papucho
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Infomercial — La Guía del Papucho</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=IBM+Plex+Mono:wght@400;700&family=Oswald:wght@300;400;600;700&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'DM Sans',sans-serif;background:#111;color:#f0ece0;line-height:1.6}

/* ── LAYOUT ── */
.container{max-width:960px;margin:0 auto;padding:0 24px}

/* ── PORTADA ── */
.hero{
  background:#0a0a0a;
  border-bottom:4px solid #f90;
  padding:60px 24px 48px;
  text-align:center;
  position:relative;
  overflow:hidden;
}
.hero::before{
  content:'INFOMERCIAL';
  position:absolute;
  font-family:'Bebas Neue',cursive;
  font-size:22vw;
  color:rgba(255,153,0,0.03);
  top:50%;left:50%;
  transform:translate(-50%,-50%);
  pointer-events:none;
  white-space:nowrap;
}
.hero-tag{
  font-family:'IBM Plex Mono',monospace;
  font-size:11px;
  letter-spacing:5px;
  color:#f90;
  text-transform:uppercase;
  border:1px solid #f90;
  display:inline-block;
  padding:5px 14px;
  margin-bottom:24px;
}
.hero h1{
  font-family:'Bebas Neue',cursive;
  font-size:clamp(3rem,9vw,6.5rem);
  line-height:0.9;
  letter-spacing:2px;
  margin-bottom:12px;
}
.hero h1 span{color:#f90}
.hero-sub{
  font-family:'Oswald',sans-serif;
  font-weight:300;
  font-size:18px;
  letter-spacing:6px;
  text-transform:uppercase;
  color:rgba(240,236,224,0.4);
  margin-bottom:32px;
}
.hero-meta{
  display:flex;
  justify-content:center;
  flex-wrap:wrap;
  gap:24px;
}
.meta-pill{
  font-family:'IBM Plex Mono',monospace;
  font-size:12px;
  padding:6px 16px;
  border:1px solid rgba(255,153,0,0.3);
  color:rgba(240,236,224,0.6);
  border-radius:2px;
}
.meta-pill strong{color:#f90}

/* ── SECTION LABELS ── */
.section-wrap{border-bottom:1px solid #1e1e1e;padding:56px 0}
.section-wrap:last-child{border-bottom:none}

.sec-label{
  font-family:'IBM Plex Mono',monospace;
  font-size:10px;
  letter-spacing:5px;
  text-transform:uppercase;
  color:#f90;
  margin-bottom:8px;
  display:flex;
  align-items:center;
  gap:12px;
}
.sec-label::after{content:'';flex:1;height:1px;background:#f90;opacity:0.2}

.sec-title{
  font-family:'Bebas Neue',cursive;
  font-size:2.8rem;
  letter-spacing:2px;
  line-height:1;
  margin-bottom:32px;
}

/* ── SCENE CARDS ── */
.scene{
  background:#161616;
  border:1px solid #2a2a2a;
  border-left:4px solid #f90;
  margin-bottom:20px;
  overflow:hidden;
}
.scene-header{
  display:flex;
  align-items:stretch;
  background:#111;
  border-bottom:1px solid #2a2a2a;
}
.scene-num{
  font-family:'Bebas Neue',cursive;
  font-size:2.5rem;
  color:#f90;
  padding:12px 20px;
  background:#0a0a0a;
  border-right:1px solid #2a2a2a;
  display:flex;
  align-items:center;
  min-width:70px;
  justify-content:center;
  line-height:1;
}
.scene-meta{
  padding:12px 20px;
  flex:1;
}
.scene-name{
  font-family:'Oswald',sans-serif;
  font-weight:700;
  font-size:15px;
  letter-spacing:2px;
  text-transform:uppercase;
  color:#f0ece0;
  margin-bottom:4px;
}
.scene-time{
  font-family:'IBM Plex Mono',monospace;
  font-size:11px;
  color:rgba(240,236,224,0.35);
  letter-spacing:2px;
}
.scene-body{padding:24px}

/* ── SCRIPT BLOCK ── */
.script-block{margin-bottom:20px}
.sb-who{
  font-family:'IBM Plex Mono',monospace;
  font-size:10px;
  letter-spacing:4px;
  text-transform:uppercase;
  color:#f90;
  margin-bottom:8px;
  padding-bottom:6px;
  border-bottom:1px solid #2a2a2a;
}
.sb-text{
  font-family:'DM Sans',sans-serif;
  font-size:15px;
  line-height:1.8;
  color:#d8d4c8;
}
.sb-text em{
  font-style:italic;
  color:rgba(240,236,224,0.5);
  font-size:13px;
}
.sb-text strong{color:#f90;font-style:normal}

/* ── DIRECTION BOX ── */
.dir-box{
  background:#0d0d0d;
  border:1px dashed #333;
  padding:16px 20px;
  margin-top:16px;
  border-radius:2px;
}
.dir-box-label{
  font-family:'IBM Plex Mono',monospace;
  font-size:9px;
  letter-spacing:4px;
  text-transform:uppercase;
  color:#555;
  margin-bottom:10px;
}
.dir-row{
  display:flex;
  gap:8px;
  align-items:flex-start;
  margin-bottom:6px;
  font-size:13px;
  font-family:'IBM Plex Mono',monospace;
}
.dir-key{
  color:#f90;
  min-width:110px;
  flex-shrink:0;
  font-size:11px;
}
.dir-val{
  color:rgba(240,236,224,0.55);
  line-height:1.5;
}

/* ── MARKETING BOX ── */
.mkt-box{
  background:#0f0f0f;
  border:1px solid #1e1e1e;
  border-top:3px solid #f90;
  padding:20px 24px;
  margin-bottom:20px;
}
.mkt-box h3{
  font-family:'Bebas Neue',cursive;
  font-size:1.3rem;
  letter-spacing:3px;
  color:#f90;
  margin-bottom:14px;
}
.mkt-grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:12px;
}
@media(max-width:600px){.mkt-grid{grid-template-columns:1fr}}
.mkt-item{
  padding:12px 14px;
  background:#161616;
  border:1px solid #2a2a2a;
}
.mkt-item-label{
  font-family:'IBM Plex Mono',monospace;
  font-size:9px;
  letter-spacing:3px;
  text-transform:uppercase;
  color:#555;
  margin-bottom:5px;
}
.mkt-item-val{
  font-size:13px;
  color:rgba(240,236,224,0.75);
  line-height:1.5;
}

/* ── FRASES ── */
.frase-card{
  border:1px solid #2a2a2a;
  padding:20px 24px;
  margin-bottom:12px;
  position:relative;
  background:#161616;
}
.frase-card::before{
  content:'"';
  font-family:'Bebas Neue',cursive;
  font-size:5rem;
  color:rgba(255,153,0,0.08);
  position:absolute;
  top:-10px;left:12px;
  line-height:1;
}
.frase-type{
  font-family:'IBM Plex Mono',monospace;
  font-size:10px;
  letter-spacing:3px;
  color:#f90;
  margin-bottom:8px;
}
.frase-text{
  font-family:'Oswald',sans-serif;
  font-weight:600;
  font-size:1.2rem;
  line-height:1.3;
  color:#f0ece0;
}
.frase-note{
  font-family:'IBM Plex Mono',monospace;
  font-size:11px;
  color:rgba(240,236,224,0.3);
  margin-top:8px;
}

/* ── TIMELINE ── */
.timeline{
  position:relative;
  padding-left:32px;
}
.timeline::before{
  content:'';
  position:absolute;
  left:8px;top:0;bottom:0;
  width:2px;background:#f90;
  opacity:0.4;
}
.tl-item{
  position:relative;
  margin-bottom:16px;
  background:#161616;
  border:1px solid #2a2a2a;
  padding:14px 18px;
}
.tl-item::before{
  content:'';
  position:absolute;
  left:-28px;top:18px;
  width:12px;height:12px;
  border-radius:50%;
  background:#f90;
  border:3px solid #111;
}
.tl-time{
  font-family:'Bebas Neue',cursive;
  font-size:1.1rem;
  color:#f90;
  letter-spacing:2px;
  margin-bottom:2px;
}
.tl-name{
  font-family:'Oswald',sans-serif;
  font-weight:600;
  font-size:14px;
  letter-spacing:1px;
  text-transform:uppercase;
  margin-bottom:4px;
}
.tl-desc{
  font-family:'IBM Plex Mono',monospace;
  font-size:11px;
  color:rgba(240,236,224,0.5);
  line-height:1.5;
}

/* ── VISUAL STYLE GRID ── */
.vsgrid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
  gap:14px;
}
.vs-card{
  background:#161616;
  border:1px solid #2a2a2a;
  padding:18px 16px;
}
.vs-icon{
  font-size:1.8rem;
  margin-bottom:10px;
}
.vs-title{
  font-family:'Oswald',sans-serif;
  font-weight:700;
  font-size:13px;
  letter-spacing:2px;
  text-transform:uppercase;
  color:#f90;
  margin-bottom:6px;
}
.vs-desc{
  font-family:'IBM Plex Mono',monospace;
  font-size:11px;
  color:rgba(240,236,224,0.5);
  line-height:1.6;
}

/* ── DIVIDER ── */
.divider{
  width:48px;height:3px;
  background:#f90;margin:0 0 24px;
}

/* ── BADGE ── */
.badge{
  display:inline-block;
  font-family:'IBM Plex Mono',monospace;
  font-size:10px;
  letter-spacing:2px;
  padding:3px 10px;
  border-radius:2px;
  text-transform:uppercase;
  margin-right:6px;
  margin-bottom:6px;
}
.badge-orange{background:rgba(255,153,0,0.15);color:#f90;border:1px solid rgba(255,153,0,0.3)}
.badge-red{background:rgba(255,68,68,0.12);color:#ff8888;border:1px solid rgba(255,68,68,0.25)}
.badge-green{background:rgba(100,200,100,0.12);color:#88dd88;border:1px solid rgba(100,200,100,0.25)}
.badge-blue{background:rgba(100,150,255,0.12);color:#aabbff;border:1px solid rgba(100,150,255,0.25)}

/* ── FOOTER ── */
.footer-bar{
  background:#0a0a0a;
  border-top:3px solid #f90;
  padding:32px 24px;
  text-align:center;
}
.footer-bar p{
  font-family:'IBM Plex Mono',monospace;
  font-size:11px;
  letter-spacing:3px;
  color:rgba(240,236,224,0.3);
  margin-bottom:6px;
}
.footer-bar strong{color:#f90}
</style>
</head>
<body>

<!-- PORTADA -->
<div class="hero">
  <div class="hero-tag">Guion Audiovisual Completo · Producción Infomercial</div>
  <h1>LA GUÍA<br>DEL <span>PAPUCHO</span></h1>
  <div class="hero-sub">Infomercial Universitario · Cómo pasar de 0 a 100</div>
  <div class="hero-meta">
    <span class="meta-pill"><strong>Duración:</strong> 3:00 – 3:30 min</span>
    <span class="meta-pill"><strong>Formato:</strong> Vertical + Horizontal</span>
    <span class="meta-pill"><strong>Tono:</strong> Juvenil · Cinematográfico · Bold</span>
    <span class="meta-pill"><strong>Producto:</strong> Fanzine + App</span>
  </div>
</div>

<div class="container">

<!-- ══════════════════════════════
     ESTRUCTURA GENERAL
══════════════════════════════ -->
<div class="section-wrap">
  <div class="sec-label">Fase 1</div>
  <div class="sec-title">ESTRUCTURA COMPLETA</div>

  <div class="timeline">
    <div class="tl-item">
      <div class="tl-time">00:00 – 00:08</div>
      <div class="tl-name">GANCHO INICIAL — La Pregunta que Duele</div>
      <div class="tl-desc">Pantalla negra. Voz en off. Pregunta directa al espectador. Tensión máxima en los primeros 5 segundos.</div>
    </div>
    <div class="tl-item">
      <div class="tl-time">00:08 – 00:25</div>
      <div class="tl-name">EL PROBLEMA — La Pantalla del Espejo</div>
      <div class="tl-desc">Montaje rápido de situaciones cotidianas de inseguridad. El espectador se reconoce. Conexión emocional inmediata.</div>
    </div>
    <div class="tl-item">
      <div class="tl-time">00:25 – 00:45</div>
      <div class="tl-name">PRESENTACIÓN DEL PRODUCTO — Aparece La Guía</div>
      <div class="tl-desc">El presentador entra en escena. Presenta el fanzine. Establece autoridad y credibilidad con carisma.</div>
    </div>
    <div class="tl-item">
      <div class="tl-time">00:45 – 01:20</div>
      <div class="tl-name">DEMOSTRACIÓN — Los 50 Retos en Acción</div>
      <div class="tl-desc">Se muestran retos en acción. Personas haciendo los desafíos. Reacciones reales. Transformación visual.</div>
    </div>
    <div class="tl-item">
      <div class="tl-time">01:20 – 01:50</div>
      <div class="tl-name">BENEFICIOS — Lo Que Realmente Cambia</div>
      <div class="tl-desc">Narración de beneficios emocionales y sociales. Antes vs después. Datos psicológicos simples.</div>
    </div>
    <div class="tl-item">
      <div class="tl-time">01:50 – 02:20</div>
      <div class="tl-name">TESTIMONIOS — La Prueba Social</div>
      <div class="tl-desc">3 testimonios breves y auténticos. Lenguaje natural. Situaciones reales. Credibilidad total.</div>
    </div>
    <div class="tl-item">
      <div class="tl-time">02:20 – 02:45</div>
      <div class="tl-name">OFERTA — Lo Que Obtienes</div>
      <div class="tl-desc">Presentación del paquete completo. Fanzine + App + Comunidad. Valor percibido máximo.</div>
    </div>
    <div class="tl-item">
      <div class="tl-time">02:45 – 03:00</div>
      <div class="tl-name">CTA FINAL — El Nivel 100 Empieza Hoy</div>
      <div class="tl-desc">Logo. Redes. Frase final. Pantalla limpia. Urgencia. Llamado a la acción irresistible.</div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════
     GUION COMPLETO
══════════════════════════════ -->
<div class="section-wrap">
  <div class="sec-label">Fase 2</div>
  <div class="sec-title">GUION COMPLETO</div>

  <!-- ESCENA 1 -->
  <div class="scene">
    <div class="scene-header">
      <div class="scene-num">01</div>
      <div class="scene-meta">
        <div class="scene-name">El Gancho — La Pregunta que Duele</div>
        <div class="scene-time">00:00 – 00:08 · 8 segundos · Pantalla negra</div>
      </div>
    </div>
    <div class="scene-body">
      <div class="script-block">
        <div class="sb-who">Narrador (voz en off — grave, directa, sin música todavía)</div>
        <div class="sb-text">
          <em>[Silencio absoluto. Pantalla negra. Luego, en blanco sobre negro:]</em><br><br>
          <strong>"¿Cuántas veces en la última semana actuaste diferente porque alguien te estaba mirando?"</strong><br><br>
          <em>[Pausa de 2 segundos. La pregunta flota.]</em><br><br>
          <strong>"¿Y cuántas de esas veces... eras tú el que se estaba mirando a sí mismo?"</strong>
        </div>
      </div>
      <div class="dir-box">
        <div class="dir-box-label">Dirección Audiovisual</div>
        <div class="dir-row"><div class="dir-key">Plano</div><div class="dir-val">Pantalla negra total → texto en blanco aparece letra por letra</div></div>
        <div class="dir-row"><div class="dir-key">Tipografía</div><div class="dir-val">Bebas Neue blanco sobre negro. Aparece sin animación fancy — solo corte limpio.</div></div>
        <div class="dir-row"><div class="dir-key">Música</div><div class="dir-val">CERO. Silencio total los primeros 5 seg. Luego entra un low drone apenas perceptible.</div></div>
        <div class="dir-row"><div class="dir-key">Duración texto</div><div class="dir-val">Pregunta 1 → 3 seg. Pausa → 1.5 seg. Pregunta 2 → 3.5 seg.</div></div>
        <div class="dir-row"><div class="dir-key">Objetivo</div><div class="dir-val">Interrumpir el scroll. El silencio es el gancho. La pregunta es el anzuelo emocional.</div></div>
      </div>
    </div>
  </div>

  <!-- ESCENA 2 -->
  <div class="scene">
    <div class="scene-header">
      <div class="scene-num">02</div>
      <div class="scene-meta">
        <div class="scene-name">El Problema — Montaje de Situaciones Reales</div>
        <div class="scene-time">00:08 – 00:25 · 17 segundos · Cortes rápidos</div>
      </div>
    </div>
    <div class="scene-body">
      <div class="script-block">
        <div class="sb-who">Narrador (voz en off — empieza lento, acelera con el montaje)</div>
        <div class="sb-text">
          <em>[Corte a primer clip: chico mirando el celular en una reunión social, sin hablar con nadie]</em><br><br>
          "Él sabe lo que quiere decir."<br><br>
          <em>[Corte: otro chico en clase, levanta la mano a medias y la baja]</em><br><br>
          "Ella también."<br><br>
          <em>[Corte: chico frente al espejo arreglándose 10 veces antes de salir]</em><br><br>
          "Él lleva semanas con eso en la cabeza."<br><br>
          <em>[Corte: pantalla de chat con mensaje escrito y no enviado]</em><br><br>
          <strong>"El problema no es lo que no saben. Es lo que no se atreven a hacer."</strong>
        </div>
      </div>
      <div class="dir-box">
        <div class="dir-box-label">Dirección Audiovisual</div>
        <div class="dir-row"><div class="dir-key">Planos</div><div class="dir-val">Close-up de manos, ojos, pantallas de celular. No mostrar caras completas aún — generar identificación, no distancia.</div></div>
        <div class="dir-row"><div class="dir-key">Ritmo</div><div class="dir-val">Cortes cada 2-3 segundos. Tempo creciente. Urgencia visual que va aumentando.</div></div>
        <div class="dir-row"><div class="dir-key">Color</div><div class="dir-val">Desaturado, tonos fríos. Luz azul-gris de pantallas. Sensación de distancia y aislamiento.</div></div>
        <div class="dir-row"><div class="dir-key">Música</div><div class="dir-val">El drone de antes sube gradualmente. Tensión sin resolución.</div></div>
        <div class="dir-row"><div class="dir-key">Texto en pantalla</div><div class="dir-val">Cada frase del narrador aparece sobrepuesta en tipografía Oswald blanca. Sin adornos.</div></div>
        <div class="dir-row"><div class="dir-key">Objetivo</div><div class="dir-val">Dolor del problema. El espectador debe reconocerse en al menos una situación.</div></div>
      </div>
    </div>
  </div>

  <!-- ESCENA 3 -->
  <div class="scene">
    <div class="scene-header">
      <div class="scene-num">03</div>
      <div class="scene-meta">
        <div class="scene-name">Presentación del Producto — Entra el Presentador</div>
        <div class="scene-time">00:25 – 00:45 · 20 segundos · Cambio total de energía</div>
      </div>
    </div>
    <div class="scene-body">
      <div class="script-block">
        <div class="sb-who">Presentador (en cámara, directo al lente — energía controlada, no gritona)</div>
        <div class="sb-text">
          <em>[Corte brutal. La música cambia. Ahora hay energía. El presentador está de pie, fondo negro, iluminación de estudio. Sostiene el fanzine.]</em><br><br>
          <strong>"¿Y si te digo que ese bloqueo tiene solución? No un podcast más. No un coach. No otro video motivacional."</strong><br><br>
          <em>[Pausa. Levanta el fanzine a cámara. Close-up del fanzine.]</em><br><br>
          <strong>"Esto es La Guía del Papucho."</strong><br><br>
          <em>[Baja la guía. Mira al lente.]</em><br><br>
          "50 retos. 3 niveles. Un solo objetivo: que en 50 días, la persona que eras hoy te parezca un extraño."<br><br>
          <em>[Pequeña sonrisa]</em><br><br>
          "Así de simple. Así de serio."
        </div>
      </div>
      <div class="dir-box">
        <div class="dir-box-label">Dirección Audiovisual</div>
        <div class="dir-row"><div class="dir-key">Plano apertura</div><div class="dir-val">Plano medio. Presentador centrado. Fondo 100% negro. Luz dura lateral que crea sombra dramática.</div></div>
        <div class="dir-row"><div class="dir-key">Close-up producto</div><div class="dir-val">Al decir "Esto es La Guía del Papucho" → corte a macro del fanzine. Se ve la portada nítida, el título impactante.</div></div>
        <div class="dir-row"><div class="dir-key">Movimiento cámara</div><div class="dir-val">Estática en plano medio. Solo cuando sube el fanzine → zoom lento de 2 segundos hacia el producto.</div></div>
        <div class="dir-row"><div class="dir-key">Música</div><div class="dir-val">Entra beat urbano moderno — hip-hop instrumental limpio, 85-90 BPM. No trap. Algo con carácter.</div></div>
        <div class="dir-row"><div class="dir-key">Lenguaje corporal</div><div class="dir-val">Presentador relajado pero con postura abierta. Habla como alguien que sabe algo que tú no sabes todavía.</div></div>
        <div class="dir-row"><div class="dir-key">Texto en pantalla</div><div class="dir-val">"LA GUÍA DEL PAPUCHO" aparece en Bebas Neue naranja al mismo tiempo que se dice.</div></div>
      </div>
    </div>
  </div>

  <!-- ESCENA 4 -->
  <div class="scene">
    <div class="scene-header">
      <div class="scene-num">04</div>
      <div class="scene-meta">
        <div class="scene-name">Demostración — Los Retos en Acción</div>
        <div class="scene-time">00:45 – 01:20 · 35 segundos · Montaje de alta energía</div>
      </div>
    </div>
    <div class="scene-body">
      <div class="script-block">
        <div class="sb-who">Narrador (en off) + Presentador (intercalado)</div>
        <div class="sb-text">
          <em>[Montaje rápido de clips de personas haciendo retos. Cada clip dura 2-3 segundos.]</em><br><br>

          <strong>Clip 1 — Reto 1:</strong> <em>Chico saluda al portero de la universidad, lo mira a los ojos. El portero sonríe sorprendido.</em><br>
          <span style="color:#f90">Texto en pantalla: "RETO 01 — EL SALUDO DIFERENTE"</span><br><br>

          <strong>Clip 2 — Reto 7:</strong> <em>Chico en clase levanta la mano, habla. El resto escucha.</em><br>
          <span style="color:#f90">Texto en pantalla: "RETO 07 — LA OPINIÓN EN VOZ ALTA"</span><br><br>

          <strong>Clip 3 — Reto 14:</strong> <em>Chico iniciando conversación con un desconocido en una cafetería. Ambos terminan riéndose.</em><br>
          <span style="color:#f90">Texto en pantalla: "RETO 14 — EL DESCONOCIDO"</span><br><br>

          Narrador: <strong>"Cada reto está diseñado para hacerte crecer exactamente donde más lo evitas."</strong><br><br>

          <strong>Clip 4 — Reto 31:</strong> <em>Chico dando un discurso informal frente a un grupo. Plano del público escuchando.</em><br>
          <span style="color:#f90">Texto en pantalla: "RETO 31 — EL DISCURSO DE 3 MINUTOS"</span><br><br>

          <em>[Corte al presentador]</em><br><br>
          Presentador: "No es teoría. No es meditación. <strong>Es acción.</strong> Reto por reto. Nivel por nivel. Resultado real."<br><br>

          <em>[Corte a close-up del tracker de retos del fanzine — se ve la cuadrícula de los 50 casilleros.]</em><br>
          Narrador: <strong>"50 retos. 3 niveles. Y un tracker para que veas exactamente dónde estás."</strong>
        </div>
      </div>
      <div class="dir-box">
        <div class="dir-box-label">Dirección Audiovisual</div>
        <div class="dir-row"><div class="dir-key">Ritmo</div><div class="dir-val">Cortes al beat de la música. Dinámico, casi rap en edición. El ojo no descansa pero tampoco se pierde.</div></div>
        <div class="dir-row"><div class="dir-key">Color</div><div class="dir-val">Cambio total vs escena 2: saturación alta, luz cálida, naranja en los clips. Sensación de vida y movimiento.</div></div>
        <div class="dir-row"><div class="dir-key">Superposición</div><div class="dir-val">Nombre del reto en Bebas Neue naranja. Número del reto grande en la esquina inferior. Sin complicar.</div></div>
        <div class="dir-row"><div class="dir-key">Close-up producto</div><div class="dir-val">El fanzine aparece al final — página del tracker. Cámara lenta de 1 segundo. Lujo visual sobre objeto físico.</div></div>
        <div class="dir-row"><div class="dir-key">Reacciones</div><div class="dir-val">Crucial: mostrar la REACCIÓN de quienes rodean a quien hace el reto. Eso vende el resultado, no el proceso.</div></div>
        <div class="dir-row"><div class="dir-key">Música</div><div class="dir-val">Beat sube de intensidad. Percusión más prominente. Energía de "esto funciona".</div></div>
      </div>
    </div>
  </div>

  <!-- ESCENA 5 -->
  <div class="scene">
    <div class="scene-header">
      <div class="scene-num">05</div>
      <div class="scene-meta">
        <div class="scene-name">Beneficios — Lo Que Realmente Cambia</div>
        <div class="scene-time">01:20 – 01:50 · 30 segundos · Ritmo medio, peso emocional</div>
      </div>
    </div>
    <div class="scene-body">
      <div class="script-block">
        <div class="sb-who">Presentador (en cámara, más cercano — casi íntimo)</div>
        <div class="sb-text">
          <em>[Plano medio-corto. Presentador más cerca de cámara que antes. La música baja levemente. Tono más personal.]</em><br><br>

          "Mira, esto no es un libro de autoayuda. Nadie te va a decir que eres suficiente y ya."<br><br>
          <em>[Pausa. Mira al lente.]</em><br><br>
          <strong>"La Guía del Papucho te enseña a hacer lo que ya sabes que debes hacer."</strong><br><br>

          <em>[Corte a pantalla dividida: izquierda = situación "antes", derecha = situación "después"]</em><br>
          Narrador: "Antes: mandas el mensaje con 20 correcciones. Después: lo mandas."<br><br>
          Narrador: "Antes: te quedas callado porque 'quién soy yo'. Después: hablas porque sí."<br><br>
          Narrador: "Antes: actúas. <strong>Después: eres.</strong>"<br><br>

          <em>[Corte al presentador]</em><br>
          "La guía no te hace perfecto. Te hace <strong>real.</strong> Y eso, en un mundo de personajes, es el superpoder más raro que existe."
        </div>
      </div>
      <div class="dir-box">
        <div class="dir-box-label">Dirección Audiovisual</div>
        <div class="dir-row"><div class="dir-key">Plano</div><div class="dir-val">Plano medio-corto del presentador. Más intimidad. Como si hablara solo contigo.</div></div>
        <div class="dir-row"><div class="dir-key">Pantalla dividida</div><div class="dir-val">Split screen clásico. Izquierda ligeramente desaturada (antes). Derecha saturada y viva (después). Línea naranja los divide.</div></div>
        <div class="dir-row"><div class="dir-key">Texto</div><div class="dir-val">Las frases "Antes / Después" aparecen en tipografía IBM Plex Mono. Pequeñas, blancas. No compiten con la imagen.</div></div>
        <div class="dir-row"><div class="dir-key">Música</div><div class="dir-val">Baja a 60% de volumen durante el split screen. Vuelve al presentador y sube levemente.</div></div>
        <div class="dir-row"><div class="dir-key">Expresión</div><div class="dir-val">Presentador serio pero cercano. No vende — convence. La diferencia es enorme en cámara.</div></div>
      </div>
    </div>
  </div>

  <!-- ESCENA 6 -->
  <div class="scene">
    <div class="scene-header">
      <div class="scene-num">06</div>
      <div class="scene-meta">
        <div class="scene-name">Testimonios — La Prueba Social</div>
        <div class="scene-time">01:50 – 02:20 · 30 segundos · 3 testimonios de 8-10 seg c/u</div>
      </div>
    </div>
    <div class="scene-body">
      <div class="script-block">
        <div class="sb-who">Testimonio 1 — Sebastián, 20 años, estudiante de ingeniería</div>
        <div class="sb-text">
          <em>[Estilo selfie-video. Fondo real, no estudio. Habla mirando al celular.]</em><br><br>
          "Yo era de los que nunca hablaba en clase. Me daban ganas pero no... no salía. Hice el reto 2 — dar mi opinión sin que me preguntaran. Fue incómodo. Pero después de hacerlo, ya no me costó igual. <strong>La guía te obliga a moverte.</strong>"<br><br>
          <em>[Pausa. Sonríe.]</em><br>
          "Y ya la mandé a dos amigos."
        </div>
      </div>
      <div class="script-block">
        <div class="sb-who">Testimonio 2 — Camilo, 22 años, estudiante de comunicación</div>
        <div class="sb-text">
          <em>[Grabado en una cafetería universitaria. Fondo con personas reales.]</em><br><br>
          "El reto que más me costó fue el 41 — decirle a tres personas cercanas lo que significan para mí. Yo nunca hago eso. Pero lo hice. Y mi mamá se puso a llorar. Y yo también. <strong>Eso no lo hubiera pasado sin la guía.</strong>"
        </div>
      </div>
      <div class="script-block">
        <div class="sb-who">Testimonio 3 — Andrés, 21 años, estudiante de administración</div>
        <div class="sb-text">
          <em>[Walking shot — habla caminando. Energía más casual.]</em><br><br>
          "Llegué al reto 47 — buscar que te rechacen. Suena raro, ¿no? Pero después de hacer eso... el rechazo ya no me da miedo. <strong>La Guía del Papucho te quita el miedo cambiándole el nombre.</strong> Ya no es fracaso. Es entrenamiento."
        </div>
      </div>
      <div class="dir-box">
        <div class="dir-box-label">Dirección Audiovisual</div>
        <div class="dir-row"><div class="dir-key">Estética</div><div class="dir-val">UGC auténtico — no producido en exceso. Que parezcan grabados por ellos mismos. Credibilidad > producción aquí.</div></div>
        <div class="dir-row"><div class="dir-key">Subtítulos</div><div class="dir-val">Subtítulos en Oswald blanco en la parte inferior. Siempre. Para visualización sin audio.</div></div>
        <div class="dir-row"><div class="dir-key">Lower thirds</div><div class="dir-val">Nombre + edad + carrera en rectángulo naranja en la esquina inferior izquierda. Aparece al inicio de cada testimonio.</div></div>
        <div class="dir-row"><div class="dir-key">Transiciones</div><div class="dir-val">Corte directo entre testimonios. Sin dissolve. Sin efecto. La autenticidad es la transición.</div></div>
        <div class="dir-row"><div class="dir-key">Música</div><div class="dir-val">Sigue sonando pero más baja. No debe competir con las voces. Apenas ambienta.</div></div>
        <div class="dir-row"><div class="dir-key">Highlight</div><div class="dir-val">La frase clave de cada testimonio aparece en texto naranja sobrepuesto al final de cada clip.</div></div>
      </div>
    </div>
  </div>

  <!-- ESCENA 7 -->
  <div class="scene">
    <div class="scene-header">
      <div class="scene-num">07</div>
      <div class="scene-meta">
        <div class="scene-name">La Oferta — Lo Que Obtienes</div>
        <div class="scene-time">02:20 – 02:45 · 25 segundos · Energía de presentación + visual limpio</div>
      </div>
    </div>
    <div class="scene-body">
      <div class="script-block">
        <div class="sb-who">Presentador (de vuelta — energía sube de nuevo)</div>
        <div class="sb-text">
          <em>[Plano medio. El presentador tiene el fanzine en la mano de nuevo. Ahora también hay un celular mostrando la "app".]</em><br><br>

          "Cuando obtienes <strong>La Guía del Papucho</strong>, no recibes un libro más para la estantería."<br><br>
          <em>[Levanta el fanzine]</em><br>
          "Recibes <strong>50 retos probados. 3 módulos de psicología real. Un tracker de progreso personal.</strong>"<br><br>
          <em>[Levanta el celular]</em><br>
          "Más acceso a la comunidad digital donde hombres jóvenes están haciendo exactamente lo mismo que tú vas a hacer."<br><br>
          <em>[Baja todo. Mira al lente.]</em><br>
          "Y lo más importante: <strong>un sistema que funciona aunque no tengas motivación.</strong> Porque los retos no te piden que tengas ganas. Solo te piden que los hagas."
        </div>
      </div>
      <div class="dir-box">
        <div class="dir-box-label">Dirección Audiovisual</div>
        <div class="dir-row"><div class="dir-key">Lista visual</div><div class="dir-val">Mientras el presentador habla, aparecen los ítems a la derecha en pantalla: iconos + texto. Clean. Sin exceso.</div></div>
        <div class="dir-row"><div class="dir-key">Producto</div><div class="dir-val">El fanzine debe verse físicamente impresionante — no agachado, bien sostenido, portada hacia cámara.</div></div>
        <div class="dir-row"><div class="dir-key">Música</div><div class="dir-val">Sube gradualmente. Anticipación del cierre. Casi como el drop de una canción que viene.</div></div>
        <div class="dir-row"><div class="dir-key">Color</div><div class="dir-val">Los items de la lista aparecen en naranja. El resto del texto en blanco. Jerarquía visual clara.</div></div>
      </div>
    </div>
  </div>

  <!-- ESCENA 8 -->
  <div class="scene">
    <div class="scene-header">
      <div class="scene-num">08</div>
      <div class="scene-meta">
        <div class="scene-name">CTA Final — El Nivel 100 Empieza Hoy</div>
        <div class="scene-time">02:45 – 03:00 · 15 segundos · Pantalla limpia + urgencia</div>
      </div>
    </div>
    <div class="scene-body">
      <div class="script-block">
        <div class="sb-who">Presentador + Narrador (en off)</div>
        <div class="sb-text">
          <em>[Corte a pantalla negra con el logo del fanzine centrado.]</em><br><br>
          Presentador <em>(último plano, directo, sin sonrisa — serio y real)</em>:<br>
          <strong>"Hay dos tipos de personas que van a ver esto: los que van a decir 'qué interesante' y cerrar. Y los que van a empezar el reto 1 hoy."</strong><br><br>
          <em>[Pausa de 1 segundo.]</em><br>
          <strong>"Tú ya sabes cuál eres."</strong><br><br>
          <em>[Corte a pantalla final limpia. Logo. Datos. Música sube y corta.]</em><br><br>
          Narrador: <strong>"La Guía del Papucho. De 0 a 100, en serio."</strong><br><br>
          <em>[Pantalla con redes sociales, QR code, nombre del proyecto]</em>
        </div>
      </div>
      <div class="dir-box">
        <div class="dir-box-label">Dirección Audiovisual</div>
        <div class="dir-row"><div class="dir-key">Plano final</div><div class="dir-val">Primer plano del presentador. Solo ojos y boca. El encuadre más cercano de todo el comercial. Máxima intimidad.</div></div>
        <div class="dir-row"><div class="dir-key">Corte final</div><div class="dir-val">Corte DURO al negro en la palabra "Tú". Luego el logo aparece en silencio 0.5 seg antes de que vuelva el audio.</div></div>
        <div class="dir-row"><div class="dir-key">Pantalla cierre</div><div class="dir-val">Fondo negro. Logo centrado. Debajo: @laguiadelpapucho | QR al fanzine. Todo en naranja y blanco. Nada más.</div></div>
        <div class="dir-row"><div class="dir-key">Música</div><div class="dir-val">Sube al máximo en el corte final. Luego se corta a cero en la pantalla de cierre. El silencio es el remate.</div></div>
        <div class="dir-row"><div class="dir-key">Duración pantalla</div><div class="dir-val">La pantalla final permanece 3 segundos completos. Tiempo suficiente para leer y capturar el QR.</div></div>
      </div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════
     ELEMENTOS DE MARKETING
══════════════════════════════ -->
<div class="section-wrap">
  <div class="sec-label">Fase 3</div>
  <div class="sec-title">ANÁLISIS DE MARKETING</div>

  <div class="mkt-box">
    <h3>Por Escena — Objetivos y Estrategia</h3>
    <div class="mkt-grid">
      <div class="mkt-item">
        <div class="mkt-item-label">Dolor del Cliente</div>
        <div class="mkt-item-val">Inseguridad social, miedo al rechazo, sensación de actuar siempre para otros y nunca para sí mismo. La disonancia entre quién se es y quién se proyecta.</div>
      </div>
      <div class="mkt-item">
        <div class="mkt-item-label">Deseo Principal</div>
        <div class="mkt-item-val">Ser auténtico sin esfuerzo. Hablar, actuar y conectar con naturalidad. Que la confianza no sea un acto sino una forma de ser.</div>
      </div>
      <div class="mkt-item">
        <div class="mkt-item-label">Beneficio Emocional</div>
        <div class="mkt-item-val">Libertad. La sensación de no tener que cuidar cada palabra, gesto o reacción. Ser el mismo en cualquier contexto sin costo emocional.</div>
      </div>
      <div class="mkt-item">
        <div class="mkt-item-label">Posicionamiento</div>
        <div class="mkt-item-val">"El único sistema de crecimiento personal diseñado específicamente para hombres jóvenes que ya están hartos de la autoayuda de siempre."</div>
      </div>
      <div class="mkt-item">
        <div class="mkt-item-label">Tipo de Persuasión</div>
        <div class="mkt-item-val">Logos (datos psicológicos) + Ethos (credibilidad del presentador) + Pathos (testimonios emocionales). Los tres pilares aristotélicos en 3 minutos.</div>
      </div>
      <div class="mkt-item">
        <div class="mkt-item-label">Gatillos Mentales</div>
        <div class="mkt-item-val">Identificación (escena 2) · Autoridad (escena 3) · Demostración (escena 4) · Prueba social (escena 6) · Urgencia emocional (escena 8) · Escasez de identidad ("solo hay dos tipos")</div>
      </div>
    </div>
  </div>

  <div class="mkt-box" style="border-top-color:#ff8888">
    <h3 style="color:#ff8888">Objetivo por Escena</h3>
    <div class="mkt-grid">
      <div class="mkt-item"><div class="mkt-item-label">Escena 1 — Gancho</div><div class="mkt-item-val">Interrumpir el scroll. Crear incomodidad productiva. Hacer que el espectador se pregunte si hablan de él.</div></div>
      <div class="mkt-item"><div class="mkt-item-label">Escena 2 — Problema</div><div class="mkt-item-val">Reflejar el dolor. El espectador dice "ese soy yo". Sin ese momento, el producto no tiene relevancia.</div></div>
      <div class="mkt-item"><div class="mkt-item-label">Escena 3 — Producto</div><div class="mkt-item-val">Propuesta de valor en 20 segundos. El cerebro ya está listo porque el problema está activado.</div></div>
      <div class="mkt-item"><div class="mkt-item-label">Escena 4 — Demo</div><div class="mkt-item-val">Prueba visual de que funciona. El espectador imagina hacerlo él. La imaginación es el cierre de venta más poderoso.</div></div>
      <div class="mkt-item"><div class="mkt-item-label">Escena 5 — Beneficios</div><div class="mkt-item-val">Transformación emocional, no lista de características. Se vende el "después", nunca el "qué".</div></div>
      <div class="mkt-item"><div class="mkt-item-label">Escena 6 — Testimonios</div><div class="mkt-item-val">Reducir la objeción "¿funcionará para mí?". Si funcionó para alguien igual a mí, funcionará para mí.</div></div>
      <div class="mkt-item"><div class="mkt-item-label">Escena 7 — Oferta</div><div class="mkt-item-val">Elevar el valor percibido. El precio (cualquiera que sea) debe sentirse como una inversión ridículamente pequeña.</div></div>
      <div class="mkt-item"><div class="mkt-item-label">Escena 8 — CTA</div><div class="mkt-item-val">Crear urgencia sin descuento. La urgencia es de identidad, no de precio. "¿Quién quieres ser?" es el CTA más poderoso.</div></div>
    </div>
  </div>
</div>

<!-- ══════════════════════════════
     FRASES IMPACTANTES
══════════════════════════════ -->
<div class="section-wrap">
  <div class="sec-label">Fase 4</div>
  <div class="sec-title">FRASES DEL INFOMERCIAL</div>

  <div class="frase-card">
    <div class="frase-type">Slogan Principal · Repetir 3 veces en el comercial</div>
    <div class="frase-text">La Guía del Papucho. De 0 a 100, en serio.</div>
    <div class="frase-note">Aparece en escenas 3, 7 y 8. Siempre con el mismo tono. Nunca gritado.</div>
  </div>

  <div class="frase-card">
    <div class="frase-type">Gancho de Apertura · Escena 1</div>
    <div class="frase-text">¿Cuántas veces hoy actuaste diferente porque alguien te estaba mirando?</div>
    <div class="frase-note">La pregunta que no tiene una buena respuesta. Eso es el anzuelo.</div>
  </div>

  <div class="frase-card">
    <div class="frase-type">Frase de Problema · Escena 2</div>
    <div class="frase-text">El problema no es lo que no saben. Es lo que no se atreven a hacer.</div>
    <div class="frase-note">Define el dolor con precisión. El espectador siente que lo conocen.</div>
  </div>

  <div class="frase-card">
    <div class="frase-type">Frase de Producto · Escena 3</div>
    <div class="frase-text">No es un podcast más. No es un coach. No es otro video motivacional.</div>
    <div class="frase-note">Diferenciación negativa — más poderosa que decir lo que sí es.</div>
  </div>

  <div class="frase-card">
    <div class="frase-type">Frase de Beneficio · Escena 5</div>
    <div class="frase-text">La guía no te hace perfecto. Te hace real. Y eso, en un mundo de personajes, es el superpoder más raro que existe.</div>
    <div class="frase-note">Reencuadra la autenticidad como ventaja competitiva. Juvenil y directo.</div>
  </div>

  <div class="frase-card">
    <div class="frase-type">Frase de Cierre · Escena 8</div>
    <div class="frase-text">Hay dos tipos de personas que van a ver esto. Tú ya sabes cuál eres.</div>
    <div class="frase-note">El CTA más efectivo es el que no pide nada — solo llama a decidir quién se es.</div>
  </div>

  <div class="frase-card">
    <div class="frase-type">Frase de Demo · Escena 4</div>
    <div class="frase-text">Cada reto está diseñado para hacerte crecer exactamente donde más lo evitas.</div>
    <div class="frase-note">Honestidad que genera confianza. No promete facilidad — promete resultado.</div>
  </div>

  <div class="frase-card">
    <div class="frase-type">Frase de Resultado · Para redes sociales</div>
    <div class="frase-text">En 50 días, la persona que eras hoy te va a parecer un extraño.</div>
    <div class="frase-note">La promesa más ambiciosa del comercial. Dicha en el tono correcto, es creíble.</div>
  </div>

  <div style="margin-top:24px">
    <div class="sec-label" style="margin-bottom:16px">Frases para texto en pantalla · Repetición de marca</div>
    <span class="badge badge-orange">LA GUÍA DEL PAPUCHO</span>
    <span class="badge badge-orange">DE 0 A 100</span>
    <span class="badge badge-orange">50 RETOS</span>
    <span class="badge badge-orange">3 NIVELES</span>
    <span class="badge badge-red">RETO 01</span>
    <span class="badge badge-red">ZONA DE TRANSFORMACIÓN</span>
    <span class="badge badge-green">VERSIÓN REAL</span>
    <span class="badge badge-green">ACCIÓN, NO TEORÍA</span>
    <span class="badge badge-blue">PSICOLOGÍA REAL</span>
    <span class="badge badge-blue">COMUNIDAD ACTIVA</span>
  </div>
</div>

<!-- ══════════════════════════════
     ESTILO VISUAL
══════════════════════════════ -->
<div class="section-wrap">
  <div class="sec-label">Fase 5</div>
  <div class="sec-title">ESTILO VISUAL COMPLETO</div>

  <div class="vsgrid">
    <div class="vs-card">
      <div class="vs-icon">🎨</div>
      <div class="vs-title">Paleta de Color</div>
      <div class="vs-desc">Negro (#0a0a0a) como base. Naranja (#f90) como acento y marca. Blanco crema (#f0ece0) para texto principal. <strong>Problema</strong> = tonos fríos desaturados. <strong>Solución</strong> = calidez y saturación.</div>
    </div>
    <div class="vs-card">
      <div class="vs-icon">🔤</div>
      <div class="vs-title">Tipografía</div>
      <div class="vs-desc">Títulos en Bebas Neue (bold, impacto). Narrador/subtítulos en Oswald. Datos y etiquetas en IBM Plex Mono. Nunca fuentes genéricas. El texto ES parte del diseño.</div>
    </div>
    <div class="vs-card">
      <div class="vs-icon">🎬</div>
      <div class="vs-title">Lenguaje de Cámara</div>
      <div class="vs-desc">Close-ups para emoción. Plano medio para presentador. Plano detalle para el producto. Handheld leve en testimonios (UGC feeling). Estático para autoridad. Moving para energía.</div>
    </div>
    <div class="vs-card">
      <div class="vs-icon">🎵</div>
      <div class="vs-title">Audio y Música</div>
      <div class="vs-desc">Hip-hop instrumental urbano, 85-90 BPM. Sin letra. El silencio es una herramienta — se usa 2 veces intencionalmente. Los cortes musicales sincronizan con los cortes de imagen.</div>
    </div>
    <div class="vs-card">
      <div class="vs-icon">✂️</div>
      <div class="vs-title">Edición y Ritmo</div>
      <div class="vs-desc">Cortes duros (no dissolves). Montaje al ritmo del beat. Alternancia de ritmo: rápido en demo, lento en beneficios, medio en testimonios. El ritmo DICE tanto como el diálogo.</div>
    </div>
    <div class="vs-card">
      <div class="vs-icon">📱</div>
      <div class="vs-title">Formato y Distribución</div>
      <div class="vs-desc">Versión 9:16 (Reels/TikTok) + 16:9 (YouTube/presentación). Subtítulos siempre activos. Primera versión: 3:00 min para infomercial completo. Cut de 30 seg para redes. Cut de 15 seg para story.</div>
    </div>
  </div>
</div>

</div><!-- /container -->

<div class="footer-bar">
  <p><strong>La Guía del Papucho</strong> · Infomercial Universitario · Método BIC</p>
  <p>Juan David Rojas · José David Pizón · Yeferzon Hinestroza</p>
  <p style="margin-top:8px;color:rgba(240,236,224,0.2)">Guion completo para producción audiovisual · Todos los derechos reservados</p>
</div>

</body>
</html>
