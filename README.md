<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Gracias por tu pago</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: Arial, Helvetica, sans-serif;
      background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
      overflow: hidden;
      color: white;
      position: relative;
    }

    .card {
      text-align: center;
      padding: 50px 35px;
      border-radius: 28px;
      background: rgba(255, 255, 255, 0.12);
      box-shadow: 0 25px 60px rgba(0, 0, 0, 0.35);
      backdrop-filter: blur(12px);
      animation: aparecer 1s ease forwards;
      z-index: 2;
      max-width: 700px;
      width: 90%;
    }

    .check {
      width: 95px;
      height: 95px;
      margin: 0 auto 25px;
      border-radius: 50%;
      background: #27ae60;
      display: flex;
      align-items: center;
      justify-content: center;
      animation: latido 1.4s infinite;
      box-shadow: 0 0 25px rgba(39, 174, 96, 0.7);
    }

    .check::after {
      content: "✓";
      font-size: 58px;
      font-weight: bold;
    }

    h1 {
      font-size: clamp(2rem, 7vw, 4.5rem);
      letter-spacing: 3px;
      text-transform: uppercase;
      animation: brillo 2.5s infinite linear;
    }

    p {
      margin-top: 18px;
      font-size: 1.2rem;
      opacity: 0.92;
    }

    .confeti {
      position: absolute;
      width: 10px;
      height: 18px;
      top: -20px;
      opacity: 0.85;
      animation: caer linear infinite;
      z-index: 1;
    }

    .confeti:nth-child(1) {
      left: 8%;
      background: #ff4757;
      animation-duration: 4s;
      animation-delay: 0s;
    }

    .confeti:nth-child(2) {
      left: 18%;
      background: #ffa502;
      animation-duration: 5s;
      animation-delay: .5s;
    }

    .confeti:nth-child(3) {
      left: 32%;
      background: #2ed573;
      animation-duration: 4.5s;
      animation-delay: 1s;
    }

    .confeti:nth-child(4) {
      left: 47%;
      background: #1e90ff;
      animation-duration: 5.5s;
      animation-delay: 1.5s;
    }

    .confeti:nth-child(5) {
      left: 62%;
      background: #e84393;
      animation-duration: 4s;
      animation-delay: 2s;
    }

    .confeti:nth-child(6) {
      left: 77%;
      background: #f1c40f;
      animation-duration: 5s;
      animation-delay: 2.5s;
    }

    .confeti:nth-child(7) {
      left: 90%;
      background: #70a1ff;
      animation-duration: 4.8s;
      animation-delay: 3s;
    }

    @keyframes aparecer {
      from {
        opacity: 0;
        transform: translateY(35px) scale(0.95);
      }
      to {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    @keyframes latido {
      0%, 100% {
        transform: scale(1);
      }
      50% {
        transform: scale(1.12);
      }
    }

    @keyframes brillo {
      0% {
        text-shadow: 0 0 8px #fff;
      }
      50% {
        text-shadow:
          0 0 28px #7bed9f,
          0 0 45px #2ed573;
      }
      100% {
        text-shadow: 0 0 8px #fff;
      }
    }

    @keyframes caer {
      0% {
        transform: translateY(-20px) rotate(0deg);
      }

      100% {
        transform: translateY(110vh) rotate(720deg);
      }
    }
  </style>
</head>

<body>

  <!-- Confeti -->
  <div class="confeti"></div>
  <div class="confeti"></div>
  <div class="confeti"></div>
  <div class="confeti"></div>
  <div class="confeti"></div>
  <div class="confeti"></div>
  <div class="confeti"></div>

  <!-- Tarjeta -->
  <main class="card">
    <div class="check"></div>

    <h1>GRACIAS POR TU PAGO</h1>

    <p>
      Tu transacción se ha completado correctamente.
    </p>
  </main>

  <!-- Sonido premium tipo TPV -->
  <audio id="sonidoPago" preload="auto">
    <source src="https://assets.mixkit.co/active_storage/sfx/2571/2571-preview.mp3" type="audio/mpeg">
  </audio>

  <script>
    window.addEventListener("load", () => {

      // Reproducir sonido premium
      const sonido = document.getElementById("sonidoPago");

      sonido.volume = 0.9;

      sonido.play().catch((error) => {
        console.log("El navegador bloqueó el autoplay:", error);
      });

      // Vibración en móviles compatibles
      if (navigator.vibrate) {
        navigator.vibrate([120, 80, 180]);
      }

    });

    // Redirección automática
    setTimeout(() => {
      window.location.href = "http://tareas.quirosingenieria.es:8086";
    }, 5000);
  </script>

</body>
</html>
