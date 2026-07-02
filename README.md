<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x0a0e27);
    
    const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.z = 15;
    
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    document.body.appendChild(renderer.domElement);

    const light = new THREE.DirectionalLight(0xffffff, 1);
    light.position.set(5, 5, 5);
    scene.add(light);
    
    const ambientLight = new THREE.AmbientLight(0x404040, 2);
    scene.add(ambientLight);

    const juliaGeom = new THREE.BoxGeometry(2, 2, 2);
    const juliaMat = new THREE.MeshPhongMaterial({ color: 0x667eea });
    const julia = new THREE.Mesh(juliaGeom, juliaMat);
    julia.position.set(0, 0, 0);
    scene.add(julia);

    const agents = [
        { color: 0x764ba2, angle: 0 },
        { color: 0x00d4ff, angle: Math.PI / 2 },
        { color: 0xff6b6b, angle: Math.PI },
        { color: 0x4ecca3, angle: 3 * Math.PI / 2 }
    ];

    const agentMeshes = [];
    agents.forEach((agent) => {
        const geom = new THREE.SphereGeometry(1, 32, 32);
        const mat = new THREE.MeshPhongMaterial({ color: agent.color });
        const mesh = new THREE.Mesh(geom, mat);
        agentMeshes.push(mesh);
        scene.add(mesh);
    });

    let time = 0;
    function animate() {
        requestAnimationFrame(animate);
        
        time += 0.01;
        
        julia.rotation.x += 0.005;
        julia.rotation.y += 0.005;
        julia.scale.set(1 + Math.sin(time) * 0.1, 1 + Math.sin(time) * 0.1, 1 + Math.sin(time) * 0.1);

        agentMeshes.forEach((agent, i) => {
            const radius = 8;
            const angle = agents[i].angle + time;
            agentMeshes[i].position.x = Math.cos(angle) * radius;
            agentMeshes[i].position.y = Math.sin(angle) * radius * 0.5;
            agentMeshes[i].position.z = Math.sin(angle) * radius;
            
            agentMeshes[i].rotation.x += 0.01;
            agentMeshes[i].rotation.y += 0.01;
        });

        renderer.render(scene, camera);
    }
    animate();
