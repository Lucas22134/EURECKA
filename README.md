<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EURECKA - O Canal Jovem Mais Vibrante</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap" rel="stylesheet">
    <!-- Font Awesome para ícones de redes sociais e UI -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    
    <style>
        /* Cores Personalizadas para replicar o estilo Neon/Pop */
        .bg-eurecka-blue { background-color: #0000FF; }
        .text-eurecka-blue { color: #0000FF; }
        .bg-eurecka-lime { background-color: #33FF00; }
        .text-eurecka-lime { color: #33FF00; }
        .bg-eurecka-magenta { background-color: #A020F0; } /* Roxo Vibrante/Magenta */
        .text-eurecka-magenta { color: #A020F0; }
        .bg-eurecka-dark { background-color: #200000; } /* Fundo do Footer */
        .bg-eurecka-cyan { background-color: #00FFFF; }
        
        /* Garante que o corpo ocupe 100% da altura para o layout flex funcionar bem */
        html, body {
            height: 100%;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: #0000FF; /* Fundo principal azul */
            display: flex;
            flex-direction: column;
        }
        
        /* Formato de balão/banner inspirado nas imagens */
        .bubble-banner {
            clip-path: polygon(0% 15%, 15% 0%, 100% 0%, 100% 85%, 85% 100%, 0% 100%);
        }

        .bubble-banner-alt {
            clip-path: polygon(0% 0%, 100% 0%, 100% 85%, 85% 100%, 15% 100%, 0% 85%);
        }

        /* Animação de TV glitch para o Hero (opcional) */
        @keyframes glitch {
            0% { transform: translate(1px, 1px); }
            5% { transform: translate(-1px, -1px); }
            10% { transform: translate(2px, 2px); }
            15% { transform: translate(-2px, -2px); }
            20% { transform: translate(0); }
        }

        .glitch-text {
            animation: glitch 1s infinite;
        }

        /* Menu de Navegação Mobile - Estilo de overlay */
        #mobile-menu {
            transition: transform 0.3s ease-in-out;
        }

        /* Card de Destaque com Triângulos Neon (estilo simplificado) */
        .highlight-card {
            position: relative;
            overflow: hidden;
        }

        .highlight-card::before {
            content: '';
            position: absolute;
            top: 0;
            right: 0;
            width: 0;
            height: 0;
            border-top: 50px solid #33FF00; /* Verde Neon */
            border-left: 50px solid transparent;
        }
        .highlight-card::after {
            content: '';
            position: absolute;
            bottom: 0;
            right: 0;
            width: 0;
            height: 0;
            border-bottom: 50px solid #A020F0; /* Magenta */
            border-right: 50px solid transparent;
            transform: rotate(180deg);
        }
        
        /* Estilos para o Guia de Programação Horizontal */
        #live-guide-container {
            -ms-overflow-style: none; /* IE e Edge */
            scrollbar-width: none; /* Firefox */
        }
        #live-guide-container::-webkit-scrollbar {
            display: none; /* Chrome, Safari e Opera */
        }

        #time-needle {
            width: 3px;
            height: 100%;
            background-color: red;
            position: absolute;
            top: 0;
            z-index: 10;
            box-shadow: 0 0 5px red;
        }
    </style>
</head>
<body class="bg-eurecka-blue text-white min-h-screen">

    <!-- Configuração de cores do Tailwind com classes customizadas -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'eurecka-blue': '#0000FF',
                        'eurecka-lime': '#33FF00',
                        'eurecka-magenta': '#A020F0',
                        'eurecka-dark': '#200000',
                        'eurecka-cyan': '#00FFFF',
                    },
                }
            }
        }
    </script>

    <!-- Header / Navbar -->
    <header class="bg-eurecka-blue sticky top-0 z-50 shadow-lg">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center h-20">
            <!-- Logo EURECKA (Substituído de BIGGS) -->
            <a href="#home" onclick="navigate('home')" class="text-4xl font-black text-white uppercase tracking-wider">
                <!-- Logo fornecida. Adicionado onerror para fallback caso a URL falhe. -->
                <img src="https://lh3.googleusercontent.com/sitesv/AICyYdadAW2tpb_14E0ieanwTdp553YWk6fR1e94YTE5p4Ei7xHty7TmCAoJ25WBrmnmpcQyA7cYWTnVAA3h8LtOf0hRrPGGw2qqy7-fmNkeGrKfy-My1JmfKxmkWsIFo_H8MsWovdl2YGFnqfPMPsYy7xd7_S-H4M-Jsx65YDsjqpPpDEI4TyIpC9TtP94=w16383" onerror="this.onerror=null;this.src='https://placehold.co/150x50/0000FF/FFFFFF?text=EURECKA';" alt="Logo EURECKA" class="h-10 sm:h-12 w-auto object-contain">
            </a>

            <!-- Menu Desktop -->
            <nav class="hidden lg:flex space-x-8 text-lg font-bold">
                <a href="#home" data-page="home" onclick="navigate('home')" class="text-eurecka-lime hover:text-eurecka-lime transition duration-300">INÍCIO</a>
                <a href="#novidades" data-page="novidades" onclick="navigate('novidades')" class="text-white hover:text-eurecka-lime transition duration-300">NOVIDADES</a>
                <a href="#programacao" data-page="programacao" onclick="navigate('programacao')" class="text-white hover:text-eurecka-lime transition duration-300">PROGRAMAÇÃO</a>
                <a href="#series" data-page="series" onclick="navigate('series')" class="text-white hover:text-eurecka-lime transition duration-300">SÉRIES</a>
                <a href="#passatempos" data-page="passatempos" onclick="navigate('passatempos')" class="text-white hover:text-eurecka-lime transition duration-300">PASSATEMPOS</a>
                <a href="#jogos" data-page="jogos" onclick="navigate('jogos')" class="text-white hover:text-eurecka-lime transition duration-300">JOGOS</a>
                <a href="#clube" data-page="clube" onclick="navigate('clube')" class="text-white hover:text-eurecka-lime transition duration-300">CLUBE</a>
            </nav>

            <!-- Botão Menu Mobile -->
            <button id="mobile-menu-button" class="lg:hidden text-white focus:outline-none p-2 rounded-lg transition duration-150 ease-in-out">
                <i class="fas fa-bars text-2xl"></i>
            </button>
        </div>
    </header>

    <!-- Menu Mobile Overlay -->
    <div id="mobile-menu" class="fixed inset-0 bg-eurecka-blue z-40 transform translate-x-full lg:hidden" aria-hidden="true">
        <div class="p-4 flex justify-end">
            <button id="close-mobile-menu" class="text-white focus:outline-none p-2 rounded-lg">
                <i class="fas fa-times text-2xl"></i>
            </button>
        </div>
        <nav class="flex flex-col items-center space-y-6 text-2xl font-bold pt-10">
            <a href="#home" data-page="home" onclick="navigate('home'); closeMobileMenu()" class="text-eurecka-lime hover:text-eurecka-lime transition duration-300">INÍCIO</a>
            <a href="#novidades" data-page="novidades" onclick="navigate('novidades'); closeMobileMenu()" class="text-white hover:text-eurecka-lime transition duration-300">NOVIDADES</a>
            <a href="#programacao" data-page="programacao" onclick="navigate('programacao'); closeMobileMenu()" class="text-white hover:text-eurecka-lime transition duration-300">PROGRAMAÇÃO</a>
            <a href="#series" data-page="series" onclick="navigate('series'); closeMobileMenu()" class="text-white hover:text-eurecka-lime transition duration-300">SÉRIES</a>
            <a href="#passatempos" data-page="passatempos" onclick="navigate('passatempos'); closeMobileMenu()" class="text-white hover:text-eurecka-lime transition duration-300">PASSATEMPOS</a>
            <a href="#jogos" data-page="jogos" onclick="navigate('jogos'); closeMobileMenu()" class="text-white hover:text-eurecka-lime transition duration-300">JOGOS</a>
            <a href="#clube" data-page="clube" onclick="navigate('clube'); closeMobileMenu()" class="text-white hover:text-eurecka-lime transition duration-300">CLUBE</a>
            <a href="#aovivo" data-page="aovivo" onclick="navigate('aovivo'); closeMobileMenu()" class="text-eurecka-magenta hover:text-eurecka-lime transition duration-300 font-extrabold border-b-2 border-eurecka-lime">AO VIVO</a>
        </nav>
    </div>

    <!-- Conteúdo Principal da Aplicação SPA -->
    <main id="app-content" class="flex-grow">
        <!-- O conteúdo da página inicial será injetado aqui pelo JS -->
    </main>
    
    <!-- Botão Player Flutuante com Contagem Regressiva -->
    <button id="floating-player-button" onclick="navigate('aovivo')" class="fixed bottom-4 left-4 bg-eurecka-magenta text-white p-3 md:p-4 rounded-full shadow-2xl hover:bg-eurecka-lime hover:text-eurecka-blue transition duration-300 z-50 flex items-center space-x-2 border-2 border-eurecka-lime cursor-pointer">
        <div class="flex items-center space-x-1">
            <i class="fas fa-play text-xl"></i>
            <span class="hidden sm:inline text-sm font-black uppercase">AO VIVO</span>
        </div>
        <div id="countdown-timer" class="text-xs font-bold bg-eurecka-blue px-2 py-1 rounded-full border border-white">
            --d --h --m --s
        </div>
    </button>


    <!-- Footer -->
    <footer class="bg-eurecka-dark text-gray-300 pt-8 pb-6 mt-4">
        <div class="container mx-auto px-4">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-center border-b border-gray-700 pb-4 mb-4">
                <!-- Logo e Redes Sociais -->
                <div class="mb-6 md:mb-0">
                    <img src="https://lh3.googleusercontent.com/sitesv/AICyYdadAW2tpb_14E0ieanwTdp553YWk6fR1e94YTE5p4Ei7xHty7TmCAoJ25WBrmnmpcQyA7cYWTnVAA3h8LtOf0hRrPGGw2qqy7-fmNkeGrKfy-My1JmfKxmkWsIFo_H8MsWovdl2YGFnqfPMPsYy7xd7_S-H4M-Jsx65YDsjqpPpDEI4TyIpC9TtP94=w16383" onerror="this.onerror=null;this.src='https://placehold.co/150x50/200000/FFFFFF?text=EURECKA';" alt="Logo EURECKA" class="h-10 sm:h-12 w-auto object-contain mb-4">
                    <div class="flex space-x-4 text-2xl">
                        <a href="#" class="hover:text-eurecka-magenta transition duration-300" aria-label="TikTok"><i class="fab fa-tiktok"></i></a>
                        <a href="#" class="hover:text-eurecka-magenta transition duration-300" aria-label="Facebook"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" class="hover:text-eurecka-magenta transition duration-300" aria-label="Instagram"><i class="fab fa-instagram"></i></a>
                        <a href="#" class="hover:text-eurecka-magenta transition duration-300" aria-label="Twitter"><i class="fab fa-twitter"></i></a>
                        <a href="#" class="hover:text-eurecka-magenta transition duration-300" aria-label="Youtube"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>

                <!-- Links do Footer -->
                <div class="flex flex-col md:flex-row md:space-x-10 space-y-2 md:space-y-0 text-sm font-bold uppercase">
                    <a href="#home" onclick="navigate('home')" class="hover:text-eurecka-lime transition duration-300">INÍCIO</a>
                    <a href="#" class="hover:text-eurecka-lime transition duration-300">TERMOS E CONDIÇÕES</a>
                    <a href="#" class="hover:text-eurecka-lime transition duration-300">SOBRE O EURECKA</a>
                    <a href="#" class="hover:text-eurecka-lime transition duration-300">ONDE NOS PODES VER</a>
                    <a href="#" class="hover:text-eurecka-lime transition duration-300">CONTACTOS</a>
                </div>

                <!-- Logos Parceiros (Simulação Dreamia) -->
                <div class="mt-6 md:mt-0 text-right">
                    <div class="text-3xl font-black text-white mb-2">DREAMIA</div>
                    <div class="text-xs">
                        Dreamia S.L.U. | Aviso Legal | Política de Privacidade | Política de Cookies
                    </div>
                </div>
            </div>

            <!-- Copyright e Desenvolvedor (Baseado na imagem) -->
            <div class="text-center text-xs text-gray-500">
                Desenvolvido por <span class="text-eurecka-lime">Upgrade Agency</span> (Simulação)
            </div>
        </div>
    </footer>

    <!-- Botão Scroll Top -->
    <button id="scroll-top-button" class="fixed bottom-4 right-4 bg-gray-800 text-white p-3 rounded-full shadow-lg hover:bg-eurecka-magenta transition duration-300 hidden z-50">
        <i class="fas fa-chevron-up"></i>
    </button>

    <script>
        // --- Início do Script para Wix ---

        // Estado para a navegação da programação e contadores
        let currentWeekOffset = 0;
        let premiereCountdownInterval;
        let liveGuideInterval;

        // --- Renderização de Páginas SPA ---

        // Dados Mock para preencher o conteúdo (Substituído BIGGS por EURECKA)
        const mockData = {
            featuredSeries: [
                { title: "MY HERO ACADEMIA", subtitle: "Uma nova temporada cheia de ação!", image: "https://placehold.co/300x150/A020F0/FFFFFF?text=MY+HERO+ACADEMIA" },
                { title: "MORANGOS COM AÇÚCAR", subtitle: "As férias de verão mais loucas!", image: "https://placehold.co/300x150/E83E8C/FFFFFF?text=MORANGOS" },
                { title: "ATHENA", subtitle: "O drama adolescente que não podes perder!", image: "https://placehold.co/300x150/33FF00/000000?text=ATHENA" },
                { title: "ATALHO NA COZINHA", subtitle: "Receitas rápidas e saborosas para todos!", image: "https://placehold.co/300x150/00FFFF/000000?text=COZINHA" },
            ],
            highlights: [
                { title: "MORANGOS COM AÇÚCAR - FÉRIAS DE VERÃO", text: "Em JULHO, os nossos Moranguitos fazem-te companhia para que possas contar com muita animação nas tuas férias de verão...", image: "https://placehold.co/300x200/A020F0/FFFFFF?text=FÉRIAS+DE+VERÃO" },
                { title: "FILME DRAGON BALL Z: RESURRECTION", text: "Se nestas férias não te pode faltar anime, então o EURECKA tem a solução perfeita para ti!...", image: "https://placehold.co/300x200/33FF00/000000?text=DRAGON+BALL+Z" },
                { title: "FILME DRAGON BALL Z: BATTLE OF GODS", text: "Se é de anime que precisas para tornar as tuas férias mais animadas, então em julho, o EURECKA é o local certo para ti!...", image: "https://placehold.co/300x200/00FFFF/000000?text=BATTLE+OF+GODS" },
            ],
            programacaoList: [
                { time: "00:00", title: "MÚSICA EURECKA", duration: "6:00" },
                { time: "06:00", title: "DESENHOS CLÁSSICOS", duration: "1:00" },
                { time: "07:00", title: "ATALHO NA COZINHA", episode: "T1 | EP 5", duration: "0:30" },
                { time: "07:30", title: "MY HERO ACADEMIA", episode: "T4 | EP 21", duration: "0:30" },
                { time: "08:00", title: "ATHENA", episode: "T1 | EP 7", duration: "1:00" },
                { time: "09:00", title: "PASSATEMPO GAME KEEPERS", episode: "Concurso", duration: "1:00" },
                { time: "10:00", title: "MORANGOS COM AÇÚCAR", episode: "Série Diária", duration: "0:45" },
                { time: "10:45", title: "EURECKA NEWS", duration: "0:15" },
                { time: "11:00", title: "FILME DA MANHÃ", duration: "1:30" },
                { time: "12:30", title: "REPRISE ATHENA", duration: "1:00" },
                { time: "13:30", title: "HORA DO ALMOÇO", duration: "1:30" },
                { time: "15:00", title: "SESSÃO DE ANIMES", duration: "2:00" },
                { time: "17:00", title: "GAME ZONE", duration: "1:00" },
                { time: "18:00", title: "MORANGOS COM AÇÚCAR (NOVO)", duration: "1:00" },
                { time: "19:00", title: "EURECKA NEWS NOITE", duration: "0:30" },
                { time: "19:30", title: "SÉRIE DE COMÉDIA", duration: "0:30" },
                { time: "20:00", title: "FILME NOBRE", duration: "2:00" },
                { time: "22:00", title: "TALK SHOW EURECKA", duration: "1:00" },
                { time: "23:00", title: "MÚSICA EURECKA", duration: "1:00" },
            ]
        };

        const renderFeaturedCard = (item) => `
            <div class="bg-eurecka-magenta p-4 rounded-xl shadow-xl highlight-card border-2 border-white">
                <img src="${item.image}" alt="${item.title}" class="w-full h-32 object-cover rounded-lg mb-3">
                <h3 class="text-lg font-extrabold text-white mb-1">${item.title}</h3>
                <p class="text-sm text-white">${item.text}</p>
                <div class="absolute bottom-1 right-1 p-2 rounded-full bg-eurecka-blue transform rotate-0 text-eurecka-lime">
                    <i class="fas fa-arrow-right"></i>
                </div>
            </div>
        `;

        function renderHomePage() {
            return `
                <!-- Seção Hero -->
                <section class="min-h-[30vh] flex flex-col justify-center items-center bg-eurecka-blue relative overflow-hidden py-10">
                    <div class="container mx-auto px-4 text-center z-10">
                        <!-- Banner Principal com Texto Neon -->
                        <div class="bg-eurecka-lime p-6 md:p-10 rounded-xl shadow-2xl inline-block max-w-full md:max-w-xl text-eurecka-blue uppercase font-black text-left border-4 border-white">
                            <h1 class="text-4xl md:text-5xl leading-tight glitch-text">É TUDO NOSSO</h1>
                            <h1 class="text-4xl md:text-5xl leading-tight glitch-text">É TUDO NOSSO</h1>
                            <h1 class="text-4xl md:text-5xl leading-tight glitch-text">É TUDO NOSSO</h1>
                        </div>
                    </div>
                    <!-- Elementos 3D de TV (Simulados - Placeholder) -->
                    <div class="absolute top-10 right-0 transform scale-50 md:scale-75 lg:scale-90 opacity-70 z-0">
                        <img src="https://placehold.co/400x300/0000FF/33FF00?text=TV+EURECKA" alt="TVs 3D" class="w-full h-auto object-contain">
                    </div>
                </section>

                <!-- Seção Destaques de Séries (Roxo Vibrante) -->
                <section class="bg-eurecka-magenta py-8 px-4 relative z-20">
                    <!-- Banner Série em Destaque (Simulação balão de fala) -->
                    <div class="absolute top-[-35px] left-4 bg-eurecka-blue p-2 px-5 text-xl font-black uppercase text-eurecka-lime bubble-banner-alt">SÉRIES</div>

                    <div class="container mx-auto pt-6">
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-4">
                            ${mockData.featuredSeries.map(item => `
                                <div class="bg-white p-2 sm:p-3 rounded-xl shadow-xl hover:shadow-eurecka-lime transition duration-300 transform hover:scale-[1.02] cursor-pointer">
                                    <img src="${item.image}" alt="${item.title}" class="w-full h-24 sm:h-28 object-cover rounded-lg mb-2">
                                    <h3 class="text-sm font-bold text-eurecka-blue leading-tight">${item.title}</h3>
                                    <p class="text-xs text-gray-600 hidden sm:block">${item.subtitle}</p>
                                </div>
                            `).join('')}
                        </div>
                        <div class="text-center mt-6">
                            <button onclick="navigate('series')" class="bg-eurecka-lime text-eurecka-blue px-6 py-2 font-black rounded-lg uppercase shadow-lg hover:shadow-xl hover:bg-white transition duration-300 border-2 border-eurecka-lime">
                                VER TODAS
                            </button>
                        </div>
                    </div>
                </section>

                <!-- Seção Destaques / Filmes (Ciano/Turquesa) -->
                <section class="bg-eurecka-cyan py-8 px-4 relative z-20">
                    <!-- Banner Destaques (Simulação balão de fala) -->
                    <div class="absolute top-[-35px] right-4 bg-eurecka-magenta p-2 px-5 text-xl font-black uppercase text-eurecka-lime bubble-banner">DESTAQUES</div>

                    <div class="container mx-auto pt-6">
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                            ${mockData.highlights.map(renderFeaturedCard).join('')}
                        </div>
                    </div>
                </section>

                <!-- Seção Passatempos e Agora no EURECKA -->
                <section class="bg-eurecka-magenta py-8 px-4 relative z-20">
                    <div class="absolute top-[-35px] left-4 bg-eurecka-blue p-2 px-5 text-xl font-black uppercase text-eurecka-lime bubble-banner-alt">PASSATEMPOS</div>

                    <div class="container mx-auto mt-6 grid grid-cols-1 md:grid-cols-3 gap-8 items-start">
                        <!-- Item de Passatempo (Simulação) -->
                        <div class="md:col-span-1 flex flex-col items-center p-4 rounded-xl bg-white/10 shadow-lg border-2 border-eurecka-lime/50">
                            <img src="https://placehold.co/150x150/A020F0/FFFFFF?text=HEADPHONES" alt="Passatempo Game Keepers" class="w-40 h-40 object-contain mb-3 rounded-full border-4 border-eurecka-lime p-2">
                            <h3 class="text-lg font-bold text-eurecka-lime text-center">PASSATEMPO GAME KEEPERS</h3>
                            <p class="text-sm text-white text-center mb-4">PARTICIPA ATÉ DIA 5 DE JULHO!...</p>
                            <button onclick="navigate('passatempos')" class="bg-eurecka-lime text-eurecka-blue px-6 py-2 font-black rounded-lg uppercase hover:bg-white transition duration-300 shadow-md">
                                VER TODOS
                            </button>
                        </div>
                        
                        <!-- Agora no EURECKA (Programação Atual) -->
                        <div class="md:col-span-2 p-4 bg-eurecka-blue rounded-xl shadow-2xl">
                            <h2 class="text-2xl font-black uppercase text-eurecka-lime mb-4 text-center bubble-banner-alt p-2 bg-eurecka-magenta inline-block mx-auto">AGORA NO EURECKA!</h2>
                            <div class="space-y-3">
                                ${mockData.programacaoList.slice(2, 5).map(item => `
                                    <div class="flex items-center bg-eurecka-cyan/30 p-3 rounded-lg shadow-md hover:bg-eurecka-cyan/50 transition duration-300 cursor-pointer">
                                        <img src="https://placehold.co/60x60/E83E8C/FFFFFF?text=IMG" alt="Programa" class="w-14 h-14 object-cover rounded mr-3">
                                        <div class="flex-grow">
                                            <h4 class="text-lg font-black text-white">${item.title}</h4>
                                            <p class="text-xs text-gray-200">EPISÓDIO: ${item.episode || ''} | DURAÇÃO: ${item.duration}</p>
                                        </div>
                                        <i class="fas fa-play text-eurecka-lime text-2xl ml-3"></i>
                                    </div>
                                `).join('')}
                            </div>
                            <div class="text-center mt-5">
                                <button onclick="navigate('programacao')" class="border-2 border-white text-white px-6 py-2 font-black rounded-lg uppercase hover:bg-white hover:text-eurecka-blue transition duration-300">
                                    TODA A PROGRAMAÇÃO
                                </button>
                            </div>
                        </div>

                    </div>
                </section>
            `;
        }
        
        /**
         * Renderiza a página "Ao Vivo"
         */
        function renderAoVivoPage(videoId = 'simulated_live_stream_id') {
            const videoUrl = videoId; 
            const youtubeEmbedId = 'dQw4w9WgXcQ'; // Rick Astley

            return `
                <section class="py-8 bg-eurecka-blue">
                    <div class="container mx-auto px-4">
                        <h1 class="text-4xl md:text-6xl font-black uppercase text-center mb-4 text-eurecka-lime tracking-widest bubble-banner-alt p-3 bg-eurecka-magenta inline-block mx-auto rounded-xl shadow-2xl">EURECKA AO VIVO</h1>
                        
                        <!-- Contador de Estreia -->
                        <div id="premiere-countdown" class="max-w-4xl mx-auto text-center bg-eurecka-dark p-3 rounded-t-xl border-b-4 border-eurecka-lime">
                             <h3 class="text-base font-bold text-eurecka-lime uppercase">ESTREIA IMPERDÍVEL A CHEGAR:</h3>
                             <div id="premiere-timer" class="text-2xl font-black text-white">--d --h --m --s</div>
                        </div>

                        <!-- Player de Vídeo -->
                        <div class="max-w-4xl mx-auto bg-black rounded-b-xl shadow-2xl overflow-hidden border-4 border-eurecka-lime border-t-0">
                            <div class="relative" style="padding-top: 56.25%;">
                                <iframe 
                                    class="absolute top-0 left-0 w-full h-full" 
                                    src="https://www.youtube.com/embed/${youtubeEmbedId}?autoplay=1&mute=1&playlist=${youtubeEmbedId}&loop=1" 
                                    frameborder="0" 
                                    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                                    allowfullscreen
                                    title="Simulação de Transmissão Ao Vivo do EURECKA - ID: ${videoUrl}"
                                ></iframe>
                            </div>
                        </div>

                        <!-- Guia de Programação Horizontal -->
                        <div class="max-w-4xl mx-auto mt-4">
                            <h2 class="text-xl font-black text-white mb-2">A SEGUIR...</h2>
                             <div id="live-guide-container" class="relative bg-eurecka-dark/50 h-24 rounded-lg overflow-x-scroll border-2 border-eurecka-magenta">
                                <div id="time-needle"></div>
                                <div id="timeline" class="relative h-full flex">
                                    <!-- Conteúdo do guia gerado por JS -->
                                </div>
                            </div>
                        </div>

                        <div class="text-center mt-4">
                            <p class="text-white text-sm">Canal: <span class="text-eurecka-lime font-bold">${videoUrl}</span>. (Link Direto Simulado)</p>
                            <button onclick="navigate('programacao')" class="mt-3 bg-eurecka-magenta text-white px-8 py-3 font-black rounded-lg uppercase hover:bg-white hover:text-eurecka-blue transition duration-300 border-2 border-white shadow-lg">
                                VER PROGRAMAÇÃO COMPLETA
                            </button>
                        </div>
                    </div>
                </section>
            `;
        }

        /**
         * Renderiza a página de programação com navegação semanal.
         */
        function renderProgramacaoPage() {
            const today = new Date();
            today.setDate(today.getDate() + (currentWeekOffset * 7)); // Ajusta a data para a semana atual
            const monthNames = ["JAN", "FEV", "MAR", "ABR", "MAI", "JUN", "JUL", "AGO", "SET", "OUT", "NOV", "DEZ"];
            const dayNames = ["DOM", "SEG", "TER", "QUA", "QUI", "SEX", "SÁB"];
            
            const weekStart = new Date(today);
            weekStart.setDate(today.getDate() - today.getDay());
            const weekEnd = new Date(weekStart);
            weekEnd.setDate(weekStart.getDate() + 6);

            const weekLabel = `SEMANA ${weekStart.getDate()} ${monthNames[weekStart.getMonth()]} - ${weekEnd.getDate()} ${monthNames[weekEnd.getMonth()]}`;

            return `
                <section class="py-8 bg-eurecka-blue">
                    <div class="container mx-auto px-4">
                        <h1 class="text-5xl md:text-7xl font-black uppercase text-center mb-4 text-white tracking-widest">PROGRAMAÇÃO</h1>
                        
                        <!-- Navegação Semanal -->
                        <div class="flex justify-center items-center space-x-4 mb-4">
                            <button onclick="changeWeek(-1)" class="text-xl text-eurecka-lime hover:text-white transition duration-300 p-3 bg-eurecka-magenta rounded-full disabled:opacity-50" ${currentWeekOffset <= -2 ? 'disabled' : ''}><i class="fas fa-chevron-left"></i></button>
                            <span class="text-lg font-bold text-white text-center w-56">${weekLabel}</span>
                            <button onclick="changeWeek(1)" class="text-xl text-eurecka-lime hover:text-white transition duration-300 p-3 bg-eurecka-magenta rounded-full disabled:opacity-50" ${currentWeekOffset >= 1 ? 'disabled' : ''}><i class="fas fa-chevron-right"></i></button>
                        </div>

                        <!-- Seletor de Data (Dinâmico por semana) -->
                        <div class="flex justify-center mb-4 overflow-x-auto p-2">
                            <div class="flex space-x-2 sm:space-x-4">
                                ${Array.from({ length: 7 }).map((_, i) => {
                                    const d = new Date(weekStart);
                                    d.setDate(weekStart.getDate() + i);
                                    const dDateStr = d.getDate().toString().padStart(2, '0');
                                    const dDayStr = dayNames[d.getDay()];
                                    const isActive = d.toDateString() === new Date().toDateString();

                                    return `
                                        <div class="flex flex-col items-center p-2 rounded-xl ${isActive ? 'bg-eurecka-blue border-4 border-white shadow-xl' : 'bg-eurecka-lime/20'} transition duration-300 cursor-pointer w-16 flex-shrink-0 hover:bg-eurecka-lime/50">
                                            <div class="text-2xl font-black ${isActive ? 'text-white' : 'text-eurecka-lime'}">${dDateStr}</div>
                                            <div class="text-xs ${isActive ? 'text-white' : 'text-eurecka-lime/70'}">${dDayStr}</div>
                                        </div>
                                    `;
                                }).join('')}
                            </div>
                        </div>
                        
                        <!-- Seletor de Turno -->
                        <div class="flex justify-center space-x-2 md:space-x-4 mb-4 overflow-x-auto p-2">
                            ${['Todos', 'Manhã', 'Meio-dia', 'Tarde', 'Noite'].map((turn, index) => `
                                <button class="flex-shrink-0 px-4 py-2 font-black rounded-lg uppercase shadow-md transition duration-300 
                                    ${index === 0 ? 'bg-eurecka-lime text-eurecka-blue border-2 border-eurecka-blue' : 'bg-eurecka-blue text-white border-2 border-eurecka-lime hover:bg-eurecka-lime hover:text-eurecka-blue'}">
                                    ${turn}
                                </button>
                            `).join('')}
                        </div>

                        <!-- Lista de Programação -->
                        <div class="max-w-4xl mx-auto space-y-3">
                            ${mockData.programacaoList.map(item => `
                                <div class="flex items-center bg-eurecka-magenta/80 p-3 rounded-xl shadow-lg border-l-4 border-eurecka-lime hover:shadow-eurecka-lime transition duration-300">
                                    <div class="flex-shrink-0 text-lg sm:text-2xl font-black text-eurecka-lime w-16 sm:w-20">${item.time}</div>
                                    <div class="ml-3 flex-grow">
                                        <h4 class="text-base sm:text-xl font-black text-white">${item.title}</h4>
                                        <p class="text-xs sm:text-sm text-gray-300">EPISÓDIO: ${item.episode || ''} | Duração: ${item.duration}</p>
                                    </div>
                                    <button class="bg-eurecka-lime text-eurecka-blue p-3 rounded-full hover:bg-white transition duration-300 ml-3 flex-shrink-0">
                                        <i class="fas fa-play text-lg"></i>
                                    </button>
                                </div>
                            `).join('')}
                        </div>
                    </div>
                </section>
            `;
        }
        
        function renderGenericPage(title, colorClass) {
            return `
                <section class="py-12 ${colorClass}">
                    <div class="container mx-auto px-4">
                        <h1 class="text-5xl md:text-7xl font-black uppercase text-center mb-6 text-white tracking-widest">${title}</h1>
                        <div class="text-center text-lg text-white p-8 bg-black/30 rounded-xl max-w-3xl mx-auto border-4 border-eurecka-lime">
                            <p>Em breve, nesta seção de <span class="text-eurecka-lime">${title}</span>, terás acesso a todo o conteúdo vibrante do EURECKA!</p>
                            <p class="mt-4 font-bold">Volta à <a href="#home" onclick="navigate('home')" class="text-eurecka-lime hover:underline">página inicial</a> para ver os destaques.</p>
                        </div>
                    </div>
                </section>
            `;
        }

        const pages = {
            'home': renderHomePage,
            'novidades': () => renderGenericPage('NOVIDADES', 'bg-eurecka-magenta'),
            'programacao': renderProgramacaoPage,
            'series': () => renderGenericPage('SÉRIES', 'bg-eurecka-cyan'),
            'passatempos': () => renderGenericPage('PASSATEMPOS', 'bg-eurecka-lime'),
            'jogos': () => renderGenericPage('JOGOS', 'bg-eurecka-magenta'),
            'clube': () => renderGenericPage('CLUBE EURECKA', 'bg-eurecka-cyan'),
            'aovivo': renderAoVivoPage,
        };

        /**
         * Navega para a página SPA, limpando os intervalos de tempo.
         */
        function navigate(pageId, videoId = null) {
            clearInterval(premiereCountdownInterval);
            clearInterval(liveGuideInterval);

            const content = document.getElementById('app-content');
            
            if (!pages[pageId] || pageId === '') pageId = 'home';

            let hash = `#${pageId}`;
            if (pageId === 'aovivo' && videoId) hash += `?v=${videoId}`;
            
            // A manipulação de histórico pode ser problemática em iframes, mas é mantida para a lógica SPA
            try {
                history.pushState(null, '', hash);
            } catch (e) {
                console.warn("Não foi possível usar pushState (provavelmente dentro de um iframe com restrições). A navegação ainda funcionará.");
            }


            content.innerHTML = (pageId === 'aovivo') ? renderAoVivoPage(videoId) : pages[pageId]();

            // Ativa os scripts específicos da página "Ao Vivo"
            if (pageId === 'aovivo') {
                startPremiereCountdown();
                startLiveGuide();
            }

            document.querySelectorAll('[data-page]').forEach(el => {
                el.classList.toggle('text-eurecka-lime', el.getAttribute('data-page') === pageId);
                el.classList.toggle('text-white', el.getAttribute('data-page') !== pageId);
            });

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }
        
        // --- Lógica das Funcionalidades ---

        /**
         * Inicia e mantém a contagem regressiva principal.
         */
        function startMainCountdown() {
            const countdownElement = document.getElementById('countdown-timer');
            if (!countdownElement) return;

            const targetDate = new Date("October 10, 2026 00:00:00").getTime();
            
            const update = () => {
                const distance = targetDate - new Date().getTime();
                if (distance < 0) {
                    countdownElement.innerHTML = "AO VIVO JÁ!";
                    countdownElement.classList.add('bg-red-600', 'animate-pulse');
                    return;
                }
                const d = Math.floor(distance / (1000 * 60 * 60 * 24));
                const h = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
                const m = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
                const s = Math.floor((distance % (1000 * 60)) / 1000);
                countdownElement.innerHTML = `${d}d ${h}h ${m}m ${s}s`;
            };
            update();
            setInterval(update, 1000);
        }

        /**
         * Inicia o contador de estreia que se autodestrói.
         */
        function startPremiereCountdown() {
            const countdownContainer = document.getElementById('premiere-countdown');
            const timerElement = document.getElementById('premiere-timer');
            if (!countdownContainer || !timerElement) return;

            const targetDate = new Date("November 10, 2025 00:00:00").getTime();

            const update = () => {
                const distance = targetDate - new Date().getTime();

                if (distance < 0) {
                    countdownContainer.style.display = 'none';
                    clearInterval(premiereCountdownInterval);
                    return;
                }
                const d = Math.floor(distance / (1000 * 60 * 60 * 24));
                const h = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
                const m = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
                const s = Math.floor((distance % (1000 * 60)) / 1000);
                timerElement.innerHTML = `${d}d ${h}h ${m}m ${s}s`;
            };
            update();
            premiereCountdownInterval = setInterval(update, 1000);
        }

        /**
         * Inicializa o guia de programação horizontal e a agulha de tempo.
         */
        function startLiveGuide() {
            const timeline = document.getElementById('timeline');
            const needle = document.getElementById('time-needle');
            const container = document.getElementById('live-guide-container');
            if (!timeline || !needle || !container) return;

            const PIXELS_PER_MINUTE = 3;
            timeline.style.width = `${1440 * PIXELS_PER_MINUTE}px`;
            timeline.innerHTML = ''; // Limpa o conteúdo anterior

            // Renderiza as marcações de hora
            for (let i = 0; i < 24; i++) {
                const hourMark = document.createElement('div');
                hourMark.className = 'h-full flex-shrink-0 flex items-end text-xs text-gray-400 border-l border-gray-600';
                hourMark.style.width = `${60 * PIXELS_PER_MINUTE}px`;
                hourMark.innerHTML = `<span class="p-1">${i.toString().padStart(2, '0')}:00</span>`;
                timeline.appendChild(hourMark);
            }

            // Renderiza os blocos de programa
            mockData.programacaoList.forEach(prog => {
                const [h, m] = prog.time.split(':').map(Number);
                const [durH, durM] = prog.duration.split(':').map(Number);
                const startMinutes = h * 60 + m;
                const durationMinutes = durH * 60 + durM;

                const progBlock = document.createElement('div');
                progBlock.className = 'absolute h-full bg-eurecka-cyan/30 border-l-4 border-eurecka-lime p-2 overflow-hidden flex items-center';
                progBlock.style.left = `${startMinutes * PIXELS_PER_MINUTE}px`;
                progBlock.style.width = `${durationMinutes * PIXELS_PER_MINUTE}px`;
                progBlock.innerHTML = `<span class="text-white font-bold text-sm whitespace-nowrap">${prog.title}</span>`;
                timeline.appendChild(progBlock);
            });
            
            const updateNeedle = () => {
                const now = new Date();
                const minutesSinceMidnight = now.getHours() * 60 + now.getMinutes();
                const needlePosition = minutesSinceMidnight * PIXELS_PER_MINUTE;
                
                needle.style.left = `${needlePosition}px`;
                container.scrollLeft = needlePosition - (container.clientWidth / 2);
            };

            updateNeedle();
            liveGuideInterval = setInterval(updateNeedle, 60000); // Atualiza a cada minuto
        }

        /**
         * Altera a semana exibida na página de programação.
         * @param {number} delta - A mudança na semana (-1 para anterior, 1 para próxima).
         */
        function changeWeek(delta) {
            currentWeekOffset += delta;
            document.getElementById('app-content').innerHTML = renderProgramacaoPage();
        }

        // --- Gerenciamento do Menu Mobile e UI ---
        const mobileMenuButton = document.getElementById('mobile-menu-button');
        const closeMobileMenuButton = document.getElementById('close-mobile-menu');
        const scrollTopButton = document.getElementById('scroll-top-button');

        mobileMenuButton.addEventListener('click', () => document.getElementById('mobile-menu').classList.remove('translate-x-full'));
        closeMobileMenuButton.addEventListener('click', () => document.getElementById('mobile-menu').classList.add('translate-x-full'));

        window.onscroll = () => scrollTopButton.classList.toggle('hidden', document.documentElement.scrollTop < 200);
        scrollTopButton.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));
        
        // --- Inicialização ---
        
        // Expor funções globais para serem chamadas pelo HTML (onclick)
        window.navigate = navigate;
        window.closeMobileMenu = () => document.getElementById('mobile-menu').classList.add('translate-x-full');
        window.changeWeek = changeWeek;

        // Inicia a aplicação
        document.addEventListener('DOMContentLoaded', () => {
            const initialPage = window.location.hash.substring(1) || 'home';
            navigate(initialPage);
            startMainCountdown();
        });

        // --- Fim do Script para Wix ---
    </script>
</body>
</html>

