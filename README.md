<!DOCTYPE html>
    <html lang="ru">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>Присоединяйтесь к нашему Telegram каналу!</title>
      <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
      <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css">
      <style>
        * {
          margin: 0;
          padding: 0;
          box-sizing: border-box;
        }
        
        body {
          font-family: 'Montserrat', sans-serif;
          background: linear-gradient(135deg, #124474 0%, #041e44 100%);
          color: white;
          min-height: 100vh;
          display: flex;
          flex-direction: column;
          justify-content: center;
          align-items: center;
          padding: 20px;
          text-align: center;
          overflow-x: hidden;
        }
        
        .container {
          max-width: 800px;
          width: 100%;
          background: rgba(255, 255, 255, 0.1);
          backdrop-filter: blur(10px);
          border-radius: 20px;
          padding: 40px;
          box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
          position: relative;
          overflow: hidden;
          border: 1px solid rgba(255, 255, 255, 0.2);
        }
        
        .container::before {
          content: '';
          position: absolute;
          top: -50%;
          left: -50%;
          width: 200%;
          height: 200%;
          background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
          animation: rotate 20s linear infinite;
          z-index: -1;
        }
        
        @keyframes rotate {
          0% { transform: rotate(0deg); }
          100% { transform: rotate(360deg); }
        }
        
        h1 {
          font-size: 2.5rem;
          margin-bottom: 20px;
          font-weight: 700;
          text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
        }
        
        p {
          font-size: 1.2rem;
          margin-bottom: 30px;
          line-height: 1.6;
          opacity: 0.9;
        }
        
        .telegram-icon {
          width: 120px;
          height: 120px;
          margin: 0 auto 30px;
          background: url('https://upload.wikimedia.org/wikipedia/commons/8/82/Telegram_logo.svg') no-repeat center;
          background-size: contain;
          filter: drop-shadow(0 5px 15px rgba(0, 0, 0, 0.3));
          transition: all 0.3s ease;
        }
        
        .telegram-icon:hover {
          transform: scale(1.1) rotate(10deg);
        }
        
        .btn {
          display: inline-block;
          background: #0a2958;
          color: white;
          text-decoration: none;
          padding: 15px 30px;
          border-radius: 50px;
          font-weight: 600;
          font-size: 1.1rem;
          margin-top: 20px;
          transition: all 0.3s ease;
          box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
          border: none;
          cursor: pointer;
          position: relative;
          overflow: hidden;
        }
        
        .btn:hover {
          background: #0c4186;
          transform: translateY(-3px);
          box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
        }
        
        .btn:active {
          transform: translateY(1px);
        }
        
        .btn::after {
          content: '';
          position: absolute;
          top: -50%;
          left: -50%;
          width: 200%;
          height: 200%;
          background: rgba(255, 255, 255, 0.1);
          transform: rotate(30deg);
          transition: all 0.3s ease;
        }
        
        .btn:hover::after {
          left: 100%;
        }
        
        .features {
          display: flex;
          justify-content: space-around;
          flex-wrap: wrap;
          margin: 40px 0;
        }
        
        .feature {
          flex: 1;
          min-width: 150px;
          margin: 10px;
          padding: 20px;
          background: rgba(255, 255, 255, 0.1);
          border-radius: 15px;
          transition: all 0.3s ease;
        }
        
        .feature:hover {
          transform: translateY(-10px);
          background: rgba(255, 255, 255, 0.2);
        }
        
        .feature-icon {
          font-size: 2rem;
          margin-bottom: 10px;
        }
        
        .floating {
          animation: floating 3s ease-in-out infinite;
        }
        
        @keyframes floating {
          0% { transform: translateY(0px); }
          50% { transform: translateY(-15px); }
          100% { transform: translateY(0px); }
        }
        
        .pulse {
          animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
          0% { transform: scale(1); }
          50% { transform: scale(1.05); }
          100% { transform: scale(1); }
        }
        
        @media (max-width: 768px) {
          h1 { font-size: 2rem; }
          p { font-size: 1rem; }
          .container { padding: 20px; }
        }
        
        /* Particle background */
        .particles {
          position: fixed;
          top: 0;
          left: 0;
          width: 100%;
          height: 100%;
          z-index: -1;
          pointer-events: none;
        }
        
        .particle {
          position: absolute;
          background: rgba(255, 255, 255, 0.5);
          border-radius: 50%;
          pointer-events: none;
        }
      </style>
    </head>
    <body>
      <div class="particles" id="particles"></div>
      
      <div class="container animate__animated animate__fadeIn">
        <div class="telegram-icon floating"></div>
        <h1 class="animate__animated animate__fadeInUp">Anonymous Kids</h1>
        <p class="animate__animated animate__fadeInUp animate__delay-1s">Интересный одновременно шок-контент, место где можно посидеть. Подпишитесь прямо сейчас!</p>
        
        <div class="features">
          <div class="feature animate__animated animate__fadeInLeft animate__delay-2s">
            <div class="feature-icon">🚀</div>
            <h3>Быстрые новости</h3>
            <p>Узнавай новые новости по комьюнити.</p>
          </div>
          <div class="feature animate__animated animate__fadeInUp animate__delay-2s">
            <div class="feature-icon">💎</div>
            <h3>Эксклюзивы</h3>
            <p>Специальные предложения только для подписчиков.</p>
          </div>
          <div class="feature animate__animated animate__fadeInRight animate__delay-2s">
            <div class="feature-icon">📱</div>
            <h3>Удобство</h3>
            <p>Все важное в одном месте. Без лишней воды.</p>
          </div>
        </div>
        
        <a href="https://t.me/+hayAjpTk_TxhNmYy" class="btn pulse animate__animated animate__fadeInUp animate__delay-3s" target="_blank">Подписаться на AnonKids</a>
      </div>
      
      <script>
        // Create particles
        function createParticles() {
          const particlesContainer = document.getElementById('particles');
          const particleCount = 30;
          
          for (let i = 0; i < particleCount; i++) {
            const particle = document.createElement('div');
            particle.classList.add('particle');
             
            // Random size
            const size = Math.random() * 5 + 2;
            particle.style.width = size+'px';
            particle.style.height = size+'px';
            
            // Random position
            particle.style.left = (Math.random() * 100)+'%';
            particle.style.top = (Math.random() * 100)+'%';
            
            // Random animation
            const duration = Math.random() * 20 + 10;
            const delay = Math.random() * 5;
            particle.style.animation = 'float'+ duration +'s ease-in-out' +delay+'s infinite alternate';
            
            particlesContainer.appendChild(particle);
          }
        }
        
        // Add floating animation to particles
        document.addEventListener('DOMContentLoaded', () => {
          createParticles();
          
          const features = document.querySelectorAll('.feature');
          features.forEach(feature => {
            feature.addEventListener('mouseenter', () => {
              feature.classList.add('animate__pulse');
            });
            feature.addEventListener('mouseleave', () => {
              feature.classList.remove('animate__pulse');
            });
          });
        });
      </script>
    <script defer src="https://static.cloudflareinsights.com/beacon.min.js/vcd15cbe7772f49c399c6a5babf22c1241717689176015" integrity="sha512-ZpsOmlRQV6y907TI0dKBHq9Md29nnaEIPlkf84rnaERnq6zvWvPUqr2ft8M1aS28oN72PdrCzSjY4U6VaAw1EQ==" data-cf-beacon='{"version":"2024.11.0","token":"6a49c936b94c4337b601e4923ddd8c0a","r":1,"server_timing":{"name":{"cfCacheStatus":true,"cfEdge":true,"cfExtPri":true,"cfL4":true,"cfOrigin":true,"cfSpeedBrain":true},"location_startswith":null}}' crossorigin="anonymous"></script>
</body>
    </html>
