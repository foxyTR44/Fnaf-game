# Fnaf-game
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>FNAF-Style Web 3D — Güvenli Başlatma</title>
  <style>
    html, body { height: 100%; margin: 0; overflow: hidden; background: #000; font-family: Arial, Helvetica, sans-serif; }
    #ui { position: absolute; top: 10px; left: 10px; color: #fff; z-index: 30; background: rgba(0,0,0,0.45); padding: 6px 8px; border-radius: 6px; }
    #buttons { position: absolute; bottom: 20px; left: 50%; transform: translateX(-50%); display: flex; gap: 12px; z-index: 30; }
    button { padding: 10px 18px; font-size: 16px; border: none; border-radius: 8px; background: #444; color: white; cursor: pointer; }
    #errorBox { position: absolute; right: 10px; top: 10px; z-index: 40; color: #fff; background: rgba(120,0,0,0.85); padding: 8px 10px; border-radius: 6px; display: none; max-width: 360px; font-size: 13px; white-space: pre-wrap; }
    canvas { display: block; width: 100%; height: 100%; }
  </style>
</head>
<body>
  <div id="ui">FNAF Web 3D — Demo</div>
  <div id="errorBox" role="status" aria-live="polite"></div>

  <div id="buttons">
    <button id="leftDoorBtn">Sol Kapı</button>
    <button id="rightDoorBtn">Sağ Kapı</button>
  </div>

  <script>
    document.addEventListener('DOMContentLoaded', function() {
      function showError(msg) {
        const e = document.getElementById('errorBox');
        if (e) { e.style.display = 'block'; e.textContent = msg; }
        else console.error(msg);
      }

      async function loadThreeJS() {
        if (typeof THREE === 'undefined') {
          try {
            await new Promise((resolve, reject) => {
              const script = document.createElement('script');
              script.src = 'https://cdn.jsdelivr.net/npm/three@0.158.0/build/three.min.js';
              script.onload = resolve;
              script.onerror = () => reject(new Error('Three.js yüklenemedi.')); 
              document.head.appendChild(script);
            });
          } catch(err) {
            showError(err.message);
            return false;
          }
        }
        return true;
      }

      loadThreeJS().then(success => {
        if (success) {
          try {
            const renderer = new THREE.WebGLRenderer({ antialias: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            document.body.insertBefore(renderer.domElement, document.body.firstChild);

            const scene = new THREE.Scene();
            const camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);

            const hemi = new THREE.HemisphereLight(0x8888ff, 0x222222, 0.7);
            scene.add(hemi);
            const pt = new THREE.PointLight(0xffffff, 1);
            pt.position.set(0,3,2);
            scene.add(pt);

            const room = new THREE.Mesh(new THREE.BoxGeometry(12,6,12), new THREE.MeshStandardMaterial({ color:0x222222, side:THREE.BackSide }));
            scene.add(room);

            const doorGeo = new THREE.BoxGeometry(2,3,0.2);
            const doorMat = new THREE.MeshStandardMaterial({ color:0x5555ff });
            const leftDoor = new THREE.Mesh(doorGeo, doorMat);
            leftDoor.position.set(-3,-1,-5);
            scene.add(leftDoor);
            const rightDoor = new THREE.Mesh(doorGeo, doorMat);
            rightDoor.position.set(3,-1,-5);
            scene.add(rightDoor);

            let leftClosed = false, rightClosed = false;
            const leftBtn = document.getElementById('leftDoorBtn');
            const rightBtn = document.getElementById('rightDoorBtn');

            if (!leftBtn || !rightBtn) { showError('UI butonları bulunamadı.'); return; }

            leftBtn.addEventListener('click', () => { leftClosed = !leftClosed; leftDoor.position.y = leftClosed ? -0.5 : -3; });
            rightBtn.addEventListener('click', () => { rightClosed = !rightClosed; rightDoor.position.y = rightClosed ? -0.5 : -3; });

            const bot = new THREE.Mesh(new THREE.BoxGeometry(1,2,1), new THREE.MeshStandardMaterial({color:0xff4444}));
            bot.position.set(0,-1.5,-6);
            scene.add(bot);
            let botZ = -6;

            function updateBot(){
              botZ += 0.01;
              bot.position.z = botZ;
              if (botZ > -5){
                if (leftClosed && bot.position.x < 0) botZ -= 0.02;
                if (rightClosed && bot.position.x > 0) botZ -= 0.02;
              }
              if (botZ > 1){
                document.getElementById('ui').innerText = 'GAME OVER — Animatronik ulaştı!';
              }
            }

            let rotY = 0; let lastMouseX = null;
            window.addEventListener('mousemove', (e) => {
              if (lastMouseX === null) lastMouseX = e.clientX;
              const dx = (e.movementX !== undefined) ? e.movementX : (e.clientX - lastMouseX);
              lastMouseX = e.clientX;
              rotY -= dx * 0.0008;
            });

            camera.position.set(0,0,2);

            function renderLoop(){
              requestAnimationFrame(renderLoop);
              camera.rotation.y = rotY;
              updateBot();
              renderer.render(scene, camera);
            }
            renderLoop();

            window.addEventListener('resize', () => {
              camera.aspect = window.innerWidth/window.innerHeight;
              camera.updateProjectionMatrix();
              renderer.setSize(window.innerWidth, window.innerHeight);
            });
          } catch(ex) { showError('İnit sırasında hata: ' + (ex.message || ex)); console.error(ex); }
        }
      });
    });
  </script>
</body>
</html>
