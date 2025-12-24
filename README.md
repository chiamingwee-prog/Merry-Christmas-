# Merry-Christmas-<!DOCTYPE html>
<html lang="zh">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>浪漫圣诞树</title>
    <script src="https://cdn.jsdelivr.net/npm/three@0.132.2/build/three.min.js"></script>
    <style>
        body {
            margin: 0;
            overflow: hidden;
            background: #000;
        }
        .info {
            position: absolute;
            top: 10px;
            left: 10px;
            color: #fff;
            font-family: Arial, sans-serif;
        }
    </style>
</head>
<body>
    <div class="info">Merry Christmas</div>
    <script>
        // 初始化场景、相机、渲染器
        const scene = new THREE.Scene();
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        document.body.appendChild(renderer.domElement);

        // 粒子数量
        const particleCount = 8000;
        // 粒子几何体
        const geometry = new THREE.BufferGeometry();
        // 粒子材质
        const material = new THREE.PointsMaterial({
            size: 2,
            color: 0xff69b4,
            transparent: true,
            opacity: 0.8
        });

        // 存储粒子位置的数组
        const positions = new Float32Array(particleCount * 3);
        // 存储粒子颜色的数组
        const colors = new Float32Array(particleCount * 3);

        // 生成圣诞树形状的粒子位置和颜色
        for (let i = 0; i < particleCount; i++) {
            const theta = Math.acos(1 - 2 * i / particleCount);
            const phi = Math.sqrt(particleCount * Math.PI) * theta;

            const x = Math.sin(theta) * Math.cos(phi) * (theta * 4);
            const y = Math.cos(theta) * (theta * 4) - 20; // 调整y轴位置形成树的形状
            const z = Math.sin(theta) * Math.sin(phi) * (theta * 4);

            positions[i * 3] = x;
            positions[i * 3 + 1] = y;
            positions[i * 3 + 2] = z;

            // 颜色渐变，顶部偏粉，底部偏白
            const colorFactor = (y + 20) / 80;
            colors[i * 3] = 1;
            colors[i * 3 + 1] = colorFactor * 0.8;
            colors[i * 3 + 2] = colorFactor * 0.9 + 0.1;
        }

        geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
        geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));
        material.vertexColors = true;

        // 创建粒子网格
        const particles = new THREE.Points(geometry, material);
        scene.add(particles);

        // 相机位置
        camera.position.z = 30;

        // 动画函数
        function animate() {
            requestAnimationFrame(animate);
            // 粒子旋转动画
            particles.rotation.y += 0.001;
            renderer.render(scene, camera);
        }
        animate();

        // 窗口大小调整
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });
    </script>
</body>
</html>
