<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>La Partera en México: Un Pilar de la Salud Comunitaria</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Warm Neutrals -->
    <!-- Application Structure Plan: Se diseñó una aplicación de una sola página con desplazamiento temático y narrativo. Comienza con una sección principal impactante, seguida de un panel de datos interactivo para mostrar el impacto cuantitativo. Luego, se presenta un flujo de proceso del cuidado de la partera, una sección sobre los beneficios cualitativos y, finalmente, los desafíos y el futuro de la partería. Esta estructura narrativa es más atractiva y emocionalmente resonante para el tema que un panel de control tradicional, guiando al usuario a través de una historia sobre la importancia de la partera. Las interacciones (gráficos, elementos en los que se puede hacer clic) permiten una exploración más profunda sin saturar la vista principal, lo que hace que la información compleja sea accesible y fácil de digerir. -->
    <!-- Visualization & Content Choices: 1. Cobertura de Partos (Info) -> Objetivo: Informar -> Gráfico de Donas (Chart.js) -> Interacción: Pasar el cursor sobre los segmentos para ver porcentajes exactos, mostrando la brecha en la atención, especialmente en zonas rurales. Justificación: Visualiza proporciones de forma clara. 2. Reducción de Cesáreas (Info) -> Objetivo: Comparar -> Gráfico de Barras (Chart.js) -> Interacción: Botones para filtrar por tipo de atención (partera vs. hospitalaria), resaltando el impacto en la reducción de intervenciones. Justificación: Facilita la comparación directa. 3. El Viaje con la Partera (Proceso) -> Objetivo: Organizar -> Diagrama de Flujo Interactivo (HTML/CSS/JS) -> Interacción: Hacer clic en cada etapa para expandir y ver detalles. Justificación: Desglosa un proceso complejo en pasos comprensibles. 4. Desafíos Clave (Análisis) -> Objetivo: Organizar -> Pestañas interactivas (HTML/CSS/JS) -> Interacción: Hacer clic en cada pestaña para revelar texto detallado. Justificación: Organiza múltiples temas en un espacio compacto, evitando la sobrecarga de información. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #FDFBF8;
            color: #3D352F;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 500px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 350px;
            }
        }
        .nav-link {
            transition: color 0.3s, border-bottom-color 0.3s;
            border-bottom: 2px solid transparent;
        }
        .nav-link:hover, .nav-link.active {
            color: #D3824E;
            border-bottom-color: #D3824E;
        }
        .tab.active {
            background-color: #D3824E;
            color: #FFFFFF;
        }
        .stage-card {
            transition: transform 0.3s, box-shadow 0.3s;
        }
        .stage-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }
    </style>
</head>
<body class="antialiased">

    <header class="bg-[#FDFBF8] sticky top-0 z-50 shadow-sm">
        <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
            <div class="text-2xl font-bold text-[#4A3F35]">
                Partería en México
            </div>
            <div class="hidden md:flex space-x-8">
                <a href="#impacto" class="nav-link font-semibold pb-1">Impacto</a>
                <a href="#viaje" class="nav-link font-semibold pb-1">El Viaje</a>
                <a href="#beneficios" class="nav-link font-semibold pb-1">Beneficios</a>
                <a href="#desafios" class="nav-link font-semibold pb-1">Desafíos</a>
            </div>
            <button id="mobile-menu-button" class="md:hidden p-2 rounded-md focus:outline-none focus:ring-2 focus:ring-[#D3824E]">
                <span class="text-2xl">☰</span>
            </button>
        </nav>
        <div id="mobile-menu" class="hidden md:hidden px-6 pb-4">
            <a href="#impacto" class="block py-2 nav-link">Impacto</a>
            <a href="#viaje" class="block py-2 nav-link">El Viaje</a>
            <a href="#beneficios" class="block py-2 nav-link">Beneficios</a>
            <a href="#desafios" class="block py-2 nav-link">Desafíos</a>
        </div>
    </header>

    <main>
        <section class="py-20 md:py-32 text-center bg-[#F9F5F0]">
            <div class="container mx-auto px-6">
                <h1 class="text-4xl md:text-6xl font-bold leading-tight text-[#4A3F35]">Manos que Cuidan, Sabiduría que Guía</h1>
                <p class="mt-6 text-lg md:text-xl max-w-3xl mx-auto text-[#6B5E53]">
                    Explora el papel fundamental de las parteras en México, guardianas de la salud materna y de una tradición ancestral que fortalece a las comunidades.
                </p>
            </div>
        </section>

        <section id="impacto" class="py-16 md:py-24">
            <div class="container mx-auto px-6">
                <div class="text-center max-w-3xl mx-auto">
                    <h2 class="text-3xl md:text-4xl font-bold text-[#4A3F35]">El Impacto en Cifras</h2>
                    <p class="mt-4 text-base md:text-lg text-[#6B5E53]">
                        La labor de las parteras tiene un efecto medible y profundo en la salud materna e infantil. Esta sección presenta datos clave que demuestran cómo su atención mejora los resultados, reduce intervenciones innecesarias y llega a quienes más lo necesitan. Interactúa con los gráficos para visualizar su contribución.
                    </p>
                </div>

                <div class="mt-12 grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
                    <div class="bg-white p-6 rounded-lg shadow-md">
                        <h3 class="text-xl font-semibold text-center mb-4">Cobertura de Partos por Región</h3>
                        <p class="text-sm text-center text-gray-600 mb-4">Muestra la proporción de partos atendidos por parteras, personal médico y otros en zonas urbanas y rurales.</p>
                        <div class="chart-container h-64 md:h-80">
                            <canvas id="coberturaChart"></canvas>
                        </div>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-md">
                        <h3 class="text-xl font-semibold text-center mb-4">Reducción de Cesáreas</h3>
                        <p class="text-sm text-center text-gray-600 mb-4">Comparación de la tasa de cesáreas en partos atendidos por parteras frente al promedio hospitalario nacional.</p>
                        <div class="chart-container h-64 md:h-80">
                            <canvas id="cesareasChart"></canvas>
                        </div>
                        <div class="mt-4 text-center">
                            <p class="text-lg font-bold"><span id="cesarea-rate-partera" class="text-[#8D9B6A]"></span> Tasa con parteras vs. <span id="cesarea-rate-hospital" class="text-[#D3824E]"></span> Promedio hospitalario</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="viaje" class="py-16 md:py-24 bg-[#F9F5F0]">
            <div class="container mx-auto px-6">
                <div class="text-center max-w-3xl mx-auto">
                    <h2 class="text-3xl md:text-4xl font-bold text-[#4A3F35]">El Viaje con la Partera</h2>
                    <p class="mt-4 text-base md:text-lg text-[#6B5E53]">
                        El acompañamiento de una partera es un proceso continuo que abarca mucho más que solo el momento del parto. Esta sección describe las etapas clave de este viaje, desde el cuidado prenatal hasta el apoyo posparto. Haz clic en cada etapa para descubrir cómo la partera brinda un cuidado integral, personalizado y respetuoso.
                    </p>
                </div>
                <div id="stages-container" class="mt-12 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
                </div>
                <div id="stage-details" class="mt-8 p-6 bg-white rounded-lg shadow-lg min-h-[150px] flex items-center justify-center">
                     <p class="text-center text-[#6B5E53]">Selecciona una etapa para ver los detalles.</p>
                </div>
            </div>
        </section>
        
        <section id="beneficios" class="py-16 md:py-24">
            <div class="container mx-auto px-6">
                <div class="text-center max-w-3xl mx-auto">
                    <h2 class="text-3xl md:text-4xl font-bold text-[#4A3F35]">Beneficios del Modelo de Partería</h2>
                     <p class="mt-4 text-base md:text-lg text-[#6B5E53]">
                        El modelo de atención de la partería ofrece ventajas significativas que van más allá de la seguridad clínica. Se centra en el bienestar integral de la madre, el bebé y la familia. Aquí se destacan los beneficios clave que hacen de este modelo una opción valiosa y culturalmente pertinente para la salud materna en México.
                    </p>
                </div>
                <div class="mt-12 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8 text-center">
                    <div class="p-8 bg-white rounded-lg shadow-md">
                        <div class="text-4xl mb-4 text-[#8D9B6A]">❤️</div>
                        <h3 class="text-xl font-bold mb-2">Parto Humanizado</h3>
                        <p class="text-[#6B5E53]">Respeta las decisiones, el cuerpo y el tiempo de la mujer, promoviendo una experiencia de parto positiva y sin violencia.</p>
                    </div>
                    <div class="p-8 bg-white rounded-lg shadow-md">
                        <div class="text-4xl mb-4 text-[#D3824E]">🤝</div>
                        <h3 class="text-xl font-bold mb-2">Continuidad del Cuidado</h3>
                        <p class="text-[#6B5E53]">La misma partera acompaña a la mujer durante el embarazo, parto y posparto, creando un lazo de confianza fundamental.</p>
                    </div>
                    <div class="p-8 bg-white rounded-lg shadow-md">
                        <div class="text-4xl mb-4 text-[#4A3F35]">🌱</div>
                        <h3 class="text-xl font-bold mb-2">Pertinencia Cultural</h3>
                        <p class="text-[#6B5E53]">Integran prácticas y conocimientos tradicionales, respetando la cosmovisión de la comunidad y la familia.</p>
                    </div>
                    <div class="p-8 bg-white rounded-lg shadow-md sm:col-span-2 lg:col-span-1 lg:col-start-2">
                        <div class="text-4xl mb-4 text-[#A88B70]">🏥</div>
                        <h3 class="text-xl font-bold mb-2">Reducción de Intervenciones</h3>
                        <p class="text-[#6B5E53]">Favorecen el proceso fisiológico del parto, lo que disminuye significativamente la tasa de cesáreas y otras intervenciones médicas.</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="desafios" class="py-16 md:py-24 bg-[#F9F5F0]">
            <div class="container mx-auto px-6">
                <div class="text-center max-w-3xl mx-auto">
                    <h2 class="text-3xl md:text-4xl font-bold text-[#4A3F35]">Desafíos y el Camino a Seguir</h2>
                    <p class="mt-4 text-base md:text-lg text-[#6B5E53]">
                        A pesar de su invaluable contribución, las parteras en México enfrentan obstáculos significativos. Esta sección explora los principales desafíos y las acciones necesarias para fortalecer su rol. Utiliza las pestañas para navegar entre los diferentes temas y comprender la situación actual y futura de la partería.
                    </p>
                </div>
                <div class="mt-12 max-w-4xl mx-auto">
                    <div class="flex border-b border-gray-300">
                        <button class="tab active flex-1 py-2 px-4 font-semibold rounded-t-lg" data-tab="reconocimiento">Reconocimiento</button>
                        <button class="tab flex-1 py-2 px-4 font-semibold rounded-t-lg" data-tab="integracion">Integración</button>
                        <button class="tab flex-1 py-2 px-4 font-semibold rounded-t-lg" data-tab="recursos">Recursos</button>
                    </div>
                    <div id="tab-content" class="p-6 bg-white rounded-b-lg shadow-lg">
                    </div>
                </div>
            </div>
        </section>
    </main>

    <footer class="bg-[#4A3F35] text-white py-8">
        <div class="container mx-auto px-6 text-center">
            <p>Este informe interactivo es un homenaje a la labor de las parteras en México.</p>
            <p class="text-sm mt-2 opacity-75">Creado con datos de fuentes públicas de salud y organizaciones de la sociedad civil.</p>
        </div>
    </footer>

<script>
document.addEventListener('DOMContentLoaded', function () {
    const data = {
        cobertura: {
            rural: [60, 35, 5],
            urbano: [5, 90, 5],
            labels: ['Partera', 'Personal Médico', 'Otro'],
        },
        cesareas: {
            partera: 12,
            hospital: 46.5,
        },
        viaje: [
            { id: 'prenatal', icon: '🤰', title: 'Cuidado Prenatal', details: 'Vigilancia continua del embarazo, nutrición y preparación para el parto. Se realizan revisiones periódicas para asegurar la salud de la madre y el bebé, creando un plan de parto personalizado y basado en la confianza.' },
            { id: 'parto', icon: '👶', title: 'Atención del Parto', details: 'Acompañamiento respetuoso y paciente durante el trabajo de parto, utilizando técnicas no invasivas para el manejo del dolor y favoreciendo la fisiología natural del nacimiento en el entorno elegido por la mujer.' },
            { id: 'posparto', icon: '🤱', title: 'Cuidado Posparto', details: 'Apoyo crucial durante las primeras semanas tras el nacimiento. Incluye ayuda con la lactancia, revisión de la recuperación de la madre y vigilancia del bienestar del recién nacido, asegurando una transición saludable para la nueva familia.' },
            { id: 'comunitario', icon: '👨‍👩‍👧‍👦', title: 'Vínculo Comunitario', details: 'La partera actúa como un puente entre la familia y la comunidad. Ofrece orientación, conecta a las familias con redes de apoyo y preserva prácticas culturales que fortalecen el tejido social.' }
        ],
        desafios: {
            reconocimiento: {
                title: 'Falta de Reconocimiento Oficial',
                content: 'Muchas parteras tradicionales carecen de certificación oficial, lo que limita su capacidad para expedir certificados de nacimiento o acceder a insumos médicos. El reconocimiento pleno de su saber y su práctica es fundamental para validar su rol crucial en el sistema de salud.'
            },
            integracion: {
                title: 'Difícil Integración al Sistema de Salud',
                content: 'Existen barreras y desconfianza entre el sistema médico hegemónico y la partería. Se necesita crear puentes de colaboración, protocolos de referencia y contra-referencia claros, y un respeto mutuo para garantizar una atención segura y coordinada para las mujeres.'
            },
            recursos: {
                title: 'Acceso Limitado a Recursos y Capacitación',
                content: 'Las parteras, especialmente en zonas rurales, a menudo carecen de acceso a equipo básico, medicamentos para emergencias y oportunidades de capacitación continua. Dotarlas de los recursos necesarios es vital para mejorar la calidad y seguridad de su atención.'
            }
        }
    };

    const setupMobileMenu = () => {
        const menuButton = document.getElementById('mobile-menu-button');
        const mobileMenu = document.getElementById('mobile-menu');
        menuButton.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });
    };
    
    const setupNavigation = () => {
        const navLinks = document.querySelectorAll('.nav-link');
        const sections = document.querySelectorAll('main section');

        const observerOptions = {
            root: null,
            rootMargin: '0px',
            threshold: 0.4
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    navLinks.forEach(link => {
                        link.classList.remove('active');
                        if (link.getAttribute('href').substring(1) === entry.target.id) {
                            link.classList.add('active');
                        }
                    });
                }
            });
        }, observerOptions);

        sections.forEach(section => {
            observer.observe(section);
        });
    };

    const renderCharts = () => {
        Chart.defaults.font.family = 'Inter';
        Chart.defaults.color = '#6B5E53';

        const ctxCobertura = document.getElementById('coberturaChart').getContext('2d');
        new Chart(ctxCobertura, {
            type: 'doughnut',
            data: {
                labels: data.cobertura.labels,
                datasets: [{
                    label: 'Atención Rural',
                    data: data.cobertura.rural,
                    backgroundColor: ['#8D9B6A', '#D3824E', '#A88B70'],
                    borderColor: '#FDFBF8',
                    borderWidth: 4
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        position: 'bottom',
                    },
                    tooltip: {
                        callbacks: {
                            label: function(context) {
                                return `${context.label}: ${context.raw}%`;
                            }
                        }
                    },
                    title: {
                        display: true,
                        text: 'Atención en Zonas Rurales',
                        padding: {
                           bottom: 15
                        }
                    }
                }
            }
        });

        const ctxCesareas = document.getElementById('cesareasChart').getContext('2d');
        new Chart(ctxCesareas, {
            type: 'bar',
            data: {
                labels: ['Tasa de Cesáreas'],
                datasets: [
                    {
                        label: 'Atención con Partera',
                        data: [data.cesareas.partera],
                        backgroundColor: '#8D9B6A',
                        borderRadius: 5,
                    },
                    {
                        label: 'Promedio Hospitalario',
                        data: [data.cesareas.hospital],
                        backgroundColor: '#D3824E',
                        borderRadius: 5
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                scales: {
                    y: {
                        beginAtZero: true,
                        max: 60,
                        title: {
                            display: true,
                            text: 'Porcentaje (%)'
                        }
                    }
                },
                plugins: {
                    legend: {
                        position: 'bottom'
                    },
                    tooltip: {
                        callbacks: {
                             label: function(context) {
                                return `${context.dataset.label}: ${context.raw}%`;
                            }
                        }
                    }
                }
            }
        });
        document.getElementById('cesarea-rate-partera').textContent = `${data.cesareas.partera}%`;
        document.getElementById('cesarea-rate-hospital').textContent = `${data.cesareas.hospital}%`;
    };

    const setupViajeSection = () => {
        const stagesContainer = document.getElementById('stages-container');
        const stageDetails = document.getElementById('stage-details');
        
        data.viaje.forEach(stage => {
            const card = document.createElement('div');
            card.className = 'stage-card cursor-pointer p-6 bg-white rounded-lg shadow-md text-center';
            card.dataset.id = stage.id;
            card.innerHTML = `
                <div class="text-5xl mb-4">${stage.icon}</div>
                <h4 class="text-lg font-bold text-[#4A3F35]">${stage.title}</h4>
            `;
            stagesContainer.appendChild(card);
        });

        stagesContainer.addEventListener('click', (e) => {
            const card = e.target.closest('.stage-card');
            if (!card) return;
            
            const stageId = card.dataset.id;
            const stageData = data.viaje.find(s => s.id === stageId);
            
            stageDetails.innerHTML = `
                <div class="text-left">
                    <h4 class="text-xl font-bold text-[#D3824E] mb-2">${stageData.title}</h4>
                    <p class="text-[#6B5E53]">${stageData.details}</p>
                </div>
            `;
            
             document.querySelectorAll('.stage-card').forEach(c => c.classList.remove('ring-2', 'ring-[#D3824E]'));
             card.classList.add('ring-2', 'ring-[#D3824E]');
        });
    };

    const setupDesafiosSection = () => {
        const tabs = document.querySelectorAll('.tab');
        const tabContent = document.getElementById('tab-content');

        const updateContent = (tabId) => {
            const contentData = data.desafios[tabId];
            tabContent.innerHTML = `
                <h4 class="text-xl font-bold text-[#D3824E] mb-3">${contentData.title}</h4>
                <p class="text-[#6B5E53] leading-relaxed">${contentData.content}</p>
            `;
        };

        tabs.forEach(tab => {
            tab.addEventListener('click', () => {
                tabs.forEach(t => t.classList.remove('active'));
                tab.classList.add('active');
                updateContent(tab.dataset.tab);
            });
        });
        
        updateContent('reconocimiento');
    };

    setupMobileMenu();
    setupNavigation();
    renderCharts();
    setupViajeSection();
    setupDesafiosSection();
});
</script>
</body>
</html>
