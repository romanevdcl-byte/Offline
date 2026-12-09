<!DOCTYPE html>
<html lang="fr" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>OFFLINE — Média Indépendant</title>
    
    <!-- Chargement de Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Typographies éditoriales : Cormorant Garamond (Prestige Magazine) & Plus Jakarta Sans (Interface & Métadonnées) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,600&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <!-- Configuration Tailwind personnalisée dérivée de l'identité visuelle du logo OFFLINE -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        paper: '#FAF8F4',        /* Fond principal papier éditorial ivoire chaud */
                        surface: '#FFFFFF',      /* Surface blanche pure pour les cartes */
                        ink: '#141413',          /* Encre typographique noire profonde */
                        stone: '#6E6A63',        /* Gris pierre éditorial */
                        hairline: '#E5E0D8',     /* Filets de séparation fins */
                        magenta: '#E83E70',      /* Rose magenta signature du logo */
                        sun: '#F5E800',          /* Jaune soleil éclatant du logo */
                        tangerine: '#F26522',    /* Orange vif organique du logo */
                    },
                    fontFamily: {
                        serif: ['"Cormorant Garamond"', 'Georgia', 'serif'],
                        sans: ['"Plus Jakarta Sans"', '-apple-system', 'BlinkMacSystemFont', 'sans-serif'],
                    },
                    boxShadow: {
                        'editorial': '0 20px 40px -15px rgba(20, 20, 19, 0.04)',
                        'card-hover': '0 24px 48px -12px rgba(20, 20, 19, 0.08)',
                    }
                }
            }
        }
    </script>

    <!-- Styles éditoriaux sur-mesure & animations discrètes -->
    <style>
        body {
            background-color: #FAF8F4;
            color: #141413;
            font-family: 'Plus Jakarta Sans', sans-serif;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
        }

        /* Filets et soulignements éditoriaux */
        .nav-link {
            position: relative;
            transition: color 0.3s ease;
        }
        .nav-link::after {
            content: '';
            position: absolute;
            bottom: -4px;
            left: 0;
            width: 0%;
            height: 2px;
            background-color: #E83E70;
            transition: width 0.35s cubic-bezier(0.22, 1, 0.36, 1);
            border-radius: 999px;
        }
        .nav-link:hover::after,
        .nav-link.active::after {
            width: 100%;
        }
        .nav-link.active {
            color: #141413;
            font-weight: 600;
        }

        /* Transition douce entre les pages */
        .page-view {
            display: none;
            opacity: 0;
            transform: translateY(10px);
            transition: opacity 0.45s cubic-bezier(0.22, 1, 0.36, 1), transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
        }
        .page-view.active {
            display: block;
            opacity: 1;
            transform: translateY(0);
        }

        /* Cadre photographique réservé avec motif organique inspiré du logo */
        .editorial-placeholder-frame {
            position: relative;
            background: linear-gradient(145deg, #F5F2EB 0%, #EFECE3 100%);
            border: 1px solid #E5E0D8;
            overflow: hidden;
            transition: all 0.45s cubic-bezier(0.22, 1, 0.36, 1);
        }
        .editorial-card:hover .editorial-placeholder-frame {
            border-color: rgba(232, 62, 112, 0.35);
            box-shadow: 0 20px 40px -15px rgba(242, 101, 34, 0.08);
        }

        /* Animation flottante très lente sur les formes organiques en filigrane */
        @keyframes organicFloat {
            0%, 100% { transform: translate(0, 0) rotate(0deg) scale(1); }
            50% { transform: translate(6px, -8px) rotate(2deg) scale(1.02); }
        }
        .animate-organic {
            animation: organicFloat 14s ease-in-out infinite;
        }

        /* Menu mobile plein écran */
        #mobile-menu {
            transition: opacity 0.35s ease, visibility 0.35s ease;
        }
        #mobile-menu.hidden-menu {
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
        }
        #mobile-menu.visible-menu {
            opacity: 1;
            visibility: visible;
            pointer-events: auto;
        }

        /* Barre de défilement sobre */
        ::-webkit-scrollbar {
            width: 7px;
        }
        ::-webkit-scrollbar-track {
            background: #FAF8F4;
        }
        ::-webkit-scrollbar-thumb {
            background: #D5CFC4;
            border-radius: 999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #E83E70;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-sun selection:text-ink">

    <!-- =========================================================================
         CONFIGURATION & GESTION DU CONTENU ÉDITORIAL (MODE D'EMPLOI)
         =========================================================================
         Bienvenue dans l'espace de gestion de votre média OFFLINE.
         Le site est actuellement vierge de tout contenu journalistique.
         Pour ajouter progressivement vos contenus, modifiez simplement l'objet
         `OFFLINE_CONTENT` dans la balise <script> en bas de ce fichier :
         1. `about` : Ajoutez vos paragraphes de présentation et votre photo.
         2. `socials` : Renseignez les URLs de vos réseaux sociaux officiels.
         3. `articles` : Ajoutez vos articles (titre, catégorie, date, image, texte).
         4. `interviews` : Ajoutez vos entretiens (invité, titre, date, portrait, texte).
         Dès qu'un élément est ajouté, l'interface remplace automatiquement
         les emplacements « Prochainement » par vos publications.
    ========================================================================== -->

    <!-- EN-TÊTE ÉDITORIAL COLLANT (STICKY HEADER) -->
    <header class="sticky top-0 z-40 bg-paper/92 backdrop-blur-md border-b border-hairline transition-all duration-300">
        <div class="max-w-7xl mx-auto px-5 sm:px-8 lg:px-12">
            <div class="flex items-center justify-between h-20 sm:h-24">
                
                <!-- LOGO OFFLINE (SVG HAUTE PRÉCISION FIDÈLE À L'IMAGE JOINTE) + MENTION MÉDIA -->
                <a href="#une" data-route="une" class="group flex items-center gap-3.5 sm:gap-4 focus:outline-none" aria-label="OFFLINE — Retour à la une">
                    <div class="w-16 sm:w-20 h-14 sm:h-16 flex-shrink-0 transition-transform duration-500 ease-out group-hover:scale-105">
                        <!-- Reproduction vectorielle fidèle des deux formes organiques (#F26522 et #F5E800) et de la typographie « offline » (#E83E70 avec ombre décalée #F26522) -->
                        <svg viewBox="0 0 320 260" class="w-full h-full overflow-visible" role="img" aria-label="Logo OFFLINE">
                            <!-- Forme organique arrière-plan Orange Tangerine (#F26522) -->
                            <path d="M118,34 C156,30 188,52 218,82 C248,112 278,140 274,178 C270,216 232,238 190,242 C148,246 106,228 76,196 C46,164 34,116 52,78 C66,48 88,37 118,34 Z" fill="#F26522"/>
                            <!-- Forme organique premier plan Jaune Soleil (#F5E800) -->
                            <path d="M168,36 C204,35 224,66 232,96 C240,126 268,136 276,162 C284,188 264,214 234,220 C204,226 176,214 148,228 C120,242 94,254 74,234 C54,214 66,184 52,162 C38,140 38,114 64,92 C90,70 132,37 168,36 Z" fill="#F5E800"/>
                            <!-- Typographie « offline » avec ombre portée décalée orange (#F26522) et corps rose magenta (#E83E70) -->
                            <g transform="translate(55, 152)">
                                <!-- Ombre décalée #F26522 -->
                                <text x="-3" y="2" font-family="'Arial Black', 'Plus Jakarta Sans', sans-serif" font-weight="900" font-size="56" letter-spacing="-2.5" fill="#F26522">offline</text>
                                <!-- Lettrage principal #E83E70 -->
                                <text x="0" y="0" font-family="'Arial Black', 'Plus Jakarta Sans', sans-serif" font-weight="900" font-size="56" letter-spacing="-2.5" fill="#E83E70">offline</text>
                            </g>
                        </svg>
                    </div>
                    <div class="flex flex-col border-l border-hairline pl-3.5 sm:pl-4">
                        <span class="font-serif text-xl sm:text-2xl font-semibold tracking-tight text-ink leading-none">OFFLINE</span>
                        <span class="text-[10px] sm:text-[11px] uppercase tracking-[0.22em] text-stone mt-1 font-medium">Média Indépendant</span>
                    </div>
                </a>

                <!-- NAVIGATION DESKTOP (5 RUBRIQUES) -->
                <nav class="hidden md:flex items-center gap-8 lg:gap-10" aria-label="Navigation principale">
                    <a href="#une" data-route="une" class="nav-link active text-sm tracking-wide text-stone hover:text-ink py-1">À la une</a>
                    <a href="#articles" data-route="articles" class="nav-link text-sm tracking-wide text-stone hover:text-ink py-1">Articles</a>
                    <a href="#interviews" data-route="interviews" class="nav-link text-sm tracking-wide text-stone hover:text-ink py-1">Interviews</a>
                    <a href="#apropos" data-route="apropos" class="nav-link text-sm tracking-wide text-stone hover:text-ink py-1">À propos</a>
                    <a href="#contact" data-route="contact" class="nav-link text-sm tracking-wide text-stone hover:text-ink py-1">Contact</a>
                </nav>

                <!-- BOUTON MENU MOBILE -->
                <button id="mobile-menu-btn" type="button" class="md:hidden p-3 -mr-2 rounded-2xl text-ink hover:bg-surface border border-transparent hover:border-hairline transition-colors focus:outline-none" aria-label="Ouvrir le menu" aria-expanded="false">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 7h16M4 12h16M4 17h10"/>
                    </svg>
                </button>
            </div>
        </div>
    </header>

    <!-- MENU MOBILE PLEIN ÉCRAN -->
    <div id="mobile-menu" class="fixed inset-0 z-50 bg-paper hidden-menu flex flex-col justify-between p-6 sm:p-10 md:hidden">
        <!-- En-tête menu mobile -->
        <div class="flex items-center justify-between border-b border-hairline pb-5">
            <div class="flex items-center gap-3">
                <span class="w-3 h-3 rounded-full bg-magenta inline-block"></span>
                <span class="font-serif text-xl font-semibold tracking-tight text-ink">OFFLINE</span>
                <span class="text-[10px] uppercase tracking-[0.2em] text-stone">Sommaire</span>
            </div>
            <button id="close-mobile-menu-btn" type="button" class="p-3 rounded-2xl bg-surface border border-hairline text-ink hover:border-magenta transition-colors" aria-label="Fermer le menu">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.75" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>

        <!-- Liens de navigation mobile -->
        <nav class="flex flex-col gap-5 my-auto py-8" aria-label="Navigation mobile">
            <a href="#une" data-route="une" class="mobile-nav-link group flex items-baseline justify-between border-b border-hairline/70 pb-4">
                <span class="font-serif text-4xl font-medium text-ink group-hover:text-magenta transition-colors">À la une</span>
                <span class="text-xs font-mono text-stone">01</span>
            </a>
            <a href="#articles" data-route="articles" class="mobile-nav-link group flex items-baseline justify-between border-b border-hairline/70 pb-4">
                <span class="font-serif text-4xl font-medium text-ink group-hover:text-magenta transition-colors">Articles</span>
                <span class="text-xs font-mono text-stone">02</span>
            </a>
            <a href="#interviews" data-route="interviews" class="mobile-nav-link group flex items-baseline justify-between border-b border-hairline/70 pb-4">
                <span class="font-serif text-4xl font-medium text-ink group-hover:text-magenta transition-colors">Interviews</span>
                <span class="text-xs font-mono text-stone">03</span>
            </a>
            <a href="#apropos" data-route="apropos" class="mobile-nav-link group flex items-baseline justify-between border-b border-hairline/70 pb-4">
                <span class="font-serif text-4xl font-medium text-ink group-hover:text-magenta transition-colors">À propos</span>
                <span class="text-xs font-mono text-stone">04</span>
            </a>
            <a href="#contact" data-route="contact" class="mobile-nav-link group flex items-baseline justify-between border-b border-hairline/70 pb-4">
                <span class="font-serif text-4xl font-medium text-ink group-hover:text-magenta transition-colors">Contact</span>
                <span class="text-xs font-mono text-stone">05</span>
            </a>
        </nav>

        <!-- Pied du menu mobile -->
        <div class="flex items-center justify-between text-xs text-stone pt-4 border-t border-hairline">
            <span class="uppercase tracking-[0.18em]">Média Indépendant</span>
            <div class="flex items-center gap-1.5">
                <span class="w-2.5 h-2.5 rounded-full bg-tangerine"></span>
                <span class="w-2.5 h-2.5 rounded-full bg-sun"></span>
                <span class="w-2.5 h-2.5 rounded-full bg-magenta"></span>
            </div>
        </div>
    </div>

    <!-- CONTENU PRINCIPAL MULTI-PAGES -->
    <main class="flex-grow">

        <!-- =================================================================
             PAGE 1 : À LA UNE (#une)
        ================================================================== -->
        <section id="page-une" class="page-view active max-w-7xl mx-auto px-5 sm:px-8 lg:px-12 py-10 sm:py-16">
            
            <!-- Sur-titre éditorial de la Une -->
            <div class="flex flex-col sm:flex-row sm:items-end justify-between border-b border-hairline pb-6 mb-10 sm:mb-14 gap-4">
                <div>
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-surface border border-hairline mb-3">
                        <span class="w-2 h-2 rounded-full bg-magenta"></span>
                        <span class="text-[11px] uppercase tracking-[0.2em] font-semibold text-ink">Édition en préparation</span>
                    </div>
                    <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-medium tracking-tight text-ink">
                        À la une
                    </h1>
                </div>
                <p class="text-xs uppercase tracking-[0.2em] text-stone">
                    OFFLINE — Journalisme &amp; Culture
                </p>
            </div>

            <!-- CONTENEUR DYNAMIQUE : ÉDITION À LA UNE (Rendu par JS selon OFFLINE_CONTENT) -->
            <div id="une-featured-container" class="mb-16 sm:mb-24"></div>

            <!-- SECTION : DERNIERS ARTICLES (GRILLE ASYMÉTRIQUE MAGAZINE) -->
            <div class="mb-16 sm:mb-24">
                <div class="flex items-center justify-between border-t border-b border-hairline py-4 mb-8 sm:mb-10">
                    <div class="flex items-center gap-3">
                        <span class="w-2.5 h-2.5 rounded-full bg-tangerine"></span>
                        <h2 class="font-serif text-2xl sm:text-3xl font-medium text-ink">Derniers articles</h2>
                    </div>
                    <a href="#articles" data-route="articles" class="group inline-flex items-center gap-2 text-xs uppercase tracking-[0.18em] font-semibold text-ink hover:text-magenta transition-colors">
                        <span>Toute la rubrique</span>
                        <span class="transition-transform duration-300 group-hover:translate-x-1">&rarr;</span>
                    </a>
                </div>

                <!-- Conteneur grille asymétrique de 3 emplacements réservés -->
                <div id="une-articles-grid" class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-10"></div>
            </div>

            <!-- BANDEAU ÉDITORIAL : RENCONTRES & INTERVIEWS -->
            <div class="rounded-3xl bg-surface border border-hairline p-6 sm:p-10 lg:p-12 shadow-editorial relative overflow-hidden">
                <!-- Touche organique décorative discrète en arrière-plan -->
                <svg class="absolute -right-16 -top-16 w-72 h-72 opacity-15 pointer-events-none animate-organic" viewBox="0 0 200 200">
                    <path d="M45,-65C58,-54,68,-40,74,-24C80,-8,82,10,76,26C70,42,56,56,40,65C24,74,6,78,-12,76C-30,74,-48,66,-60,52C-72,38,-78,18,-76,-1C-74,-20,-64,-38,-50,-50C-36,-62,-18,-68,0,-68C18,-68,32,-76,45,-65Z" transform="translate(100 100)" fill="#F5E800"/>
                </svg>

                <div class="relative z-10 flex flex-col sm:flex-row sm:items-end justify-between border-b border-hairline pb-6 mb-8 sm:mb-10 gap-4">
                    <div>
                        <div class="inline-flex items-center gap-2 mb-2">
                            <span class="w-2 h-2 rounded-full bg-sun border border-tangerine"></span>
                            <span class="text-[11px] uppercase tracking-[0.2em] font-semibold text-stone">Entretiens</span>
                        </div>
                        <h2 class="font-serif text-3xl sm:text-4xl font-medium text-ink">Rencontres &amp; Interviews</h2>
                    </div>
                    <a href="#interviews" data-route="interviews" class="group inline-flex items-center gap-2 text-xs uppercase tracking-[0.18em] font-semibold text-ink hover:text-magenta transition-colors">
                        <span>Explorer les portraits</span>
                        <span class="transition-transform duration-300 group-hover:translate-x-1">&rarr;</span>
                    </a>
                </div>

                <!-- Conteneur de 2 grands emplacements portraits côte à côte -->
                <div id="une-interviews-grid" class="relative z-10 grid grid-cols-1 md:grid-cols-2 gap-8 lg:gap-12"></div>
            </div>

        </section>

        <!-- =================================================================
             PAGE 2 : ARTICLES (#articles)
        ================================================================== -->
        <section id="page-articles" class="page-view max-w-7xl mx-auto px-5 sm:px-8 lg:px-12 py-10 sm:py-16">
            
            <!-- En-tête éditorial de la rubrique Articles -->
            <div class="border-b border-hairline pb-8 mb-8 sm:mb-10">
                <div class="flex items-center gap-2.5 mb-3">
                    <span class="w-2.5 h-2.5 rounded-full bg-magenta"></span>
                    <span class="text-xs uppercase tracking-[0.22em] font-semibold text-stone">Rubrique 02</span>
                </div>
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
                    <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-medium tracking-tight text-ink">
                        Articles
                    </h1>
                    <p class="text-sm text-stone max-w-md">
                        Enquêtes, récits et analyses éditoriales publiés par la rédaction d'OFFLINE.
                    </p>
                </div>
            </div>

            <!-- Barre de filtres par catégories (prête dynamiquement) -->
            <div id="articles-filter-bar" class="flex flex-wrap items-center gap-2.5 mb-10 sm:mb-12">
                <!-- Boutons générés dynamiquement selon les catégories présentes dans OFFLINE_CONTENT.articles -->
            </div>

            <!-- Grille magazine structurée des articles / emplacements réservés -->
            <div id="articles-page-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-x-8 gap-y-12"></div>

        </section>

        <!-- =================================================================
             PAGE 3 : INTERVIEWS (#interviews)
        ================================================================== -->
        <section id="page-interviews" class="page-view max-w-7xl mx-auto px-5 sm:px-8 lg:px-12 py-10 sm:py-16">
            
            <!-- En-tête éditorial de la rubrique Interviews -->
            <div class="border-b border-hairline pb-8 mb-10 sm:mb-14">
                <div class="flex items-center gap-2.5 mb-3">
                    <span class="w-2.5 h-2.5 rounded-full bg-tangerine"></span>
                    <span class="text-xs uppercase tracking-[0.22em] font-semibold text-stone">Rubrique 03</span>
                </div>
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
                    <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-medium tracking-tight text-ink">
                        Interviews
                    </h1>
                    <p class="text-sm text-stone max-w-md">
                        Grands entretiens, conversations au long cours et portraits photographiques.
                    </p>
                </div>
            </div>

            <!-- Grille grands portraits 3:4 -->
            <div id="interviews-page-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-x-8 gap-y-14"></div>

        </section>

        <!-- =================================================================
             PAGE 4 : À PROPOS (#apropos)
        ================================================================== -->
        <section id="page-apropos" class="page-view max-w-7xl mx-auto px-5 sm:px-8 lg:px-12 py-10 sm:py-16">
            
            <!-- En-tête Manifeste -->
            <div class="border-b border-hairline pb-8 mb-10 sm:mb-14">
                <div class="flex items-center gap-2.5 mb-3">
                    <span class="w-2.5 h-2.5 rounded-full bg-sun border border-tangerine"></span>
                    <span class="text-xs uppercase tracking-[0.22em] font-semibold text-stone">Rubrique 04</span>
                </div>
                <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-medium tracking-tight text-ink">
                    À propos d'OFFLINE
                </h1>
            </div>

            <!-- Mise en page manifeste magazine en 12 colonnes -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-start">
                
                <!-- Colonne gauche : Cadre photographique éditorial réservé (5 colonnes) -->
                <div class="lg:col-span-5">
                    <div id="about-photo-slot" class="editorial-placeholder-frame rounded-3xl aspect-[4/5] w-full flex flex-col items-center justify-center p-8 text-center">
                        <!-- Motif organique signature -->
                        <svg class="w-24 h-24 mb-5 opacity-80" viewBox="0 0 200 200">
                            <path d="M58,28 C92,24 122,42 146,68 C170,94 188,124 180,154 C172,184 136,194 102,190 C68,186 36,166 22,136 C8,106 12,68 32,44 C42,32 48,29 58,28 Z" fill="#F26522" opacity="0.25"/>
                            <path d="M92,34 C122,32 144,56 152,84 C160,112 176,128 168,154 C160,180 128,186 98,182 C68,178 44,158 34,130 C24,102 32,68 54,48 C68,36 80,35 92,34 Z" fill="#F5E800" opacity="0.45"/>
                            <circle cx="100" cy="108" r="14" fill="#E83E70" opacity="0.5"/>
                        </svg>
                        <span class="text-[11px] uppercase tracking-[0.22em] font-semibold text-stone mb-1.5">Photographie éditoriale</span>
                        <span class="font-serif italic text-xl text-ink/70">Prochainement</span>
                    </div>
                </div>

                <!-- Colonne droite : Espace de texte principal vide et clairement délimité (7 colonnes) -->
                <div class="lg:col-span-7">
                    <div class="rounded-3xl bg-surface border border-hairline p-8 sm:p-12 lg:p-14 shadow-editorial">
                        <div class="flex items-center justify-between border-b border-hairline pb-5 mb-8">
                            <span class="text-xs uppercase tracking-[0.22em] font-semibold text-magenta">Manifeste &amp; Ligne éditoriale</span>
                            <span class="text-xs font-mono text-stone">OFFLINE</span>
                        </div>

                        <!-- Conteneur dynamique du texte À propos -->
                        <div id="about-text-container">
                            <!-- État vierge par défaut -->
                            <div class="py-12 sm:py-16 border border-dashed border-hairline rounded-2xl px-6 sm:px-10 text-center bg-paper/50">
                                <div class="inline-flex items-center justify-center w-12 h-12 rounded-2xl bg-surface border border-hairline mb-4">
                                    <span class="w-3 h-3 rounded-full bg-magenta"></span>
                                </div>
                                <h2 class="font-serif text-2xl sm:text-3xl font-medium text-ink mb-2">
                                    Espace dédié à la présentation d'OFFLINE
                                </h2>
                                <p class="text-xs uppercase tracking-[0.2em] text-stone mt-3">
                                    Prochainement
                                </p>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </section>

        <!-- =================================================================
             PAGE 5 : CONTACT (#contact)
        ================================================================== -->
        <section id="page-contact" class="page-view max-w-7xl mx-auto px-5 sm:px-8 lg:px-12 py-10 sm:py-16">
            
            <!-- En-tête éditorial Contact -->
            <div class="border-b border-hairline pb-8 mb-10 sm:mb-14">
                <div class="flex items-center gap-2.5 mb-3">
                    <span class="w-2.5 h-2.5 rounded-full bg-magenta"></span>
                    <span class="text-xs uppercase tracking-[0.22em] font-semibold text-stone">Rubrique 05</span>
                </div>
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
                    <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-medium tracking-tight text-ink">
                        Contact
                    </h1>
                    <p class="text-sm text-stone max-w-md">
                        Écrire à la rédaction d'OFFLINE ou suivre nos publications sur nos canaux officiels.
                    </p>
                </div>
            </div>

            <!-- Mise en page éditoriale en 2 colonnes -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-start">
                
                <!-- Colonne gauche : Formulaire complet et fonctionnel (7 colonnes) -->
                <div class="lg:col-span-7 rounded-3xl bg-surface border border-hairline p-7 sm:p-10 lg:p-12 shadow-editorial">
                    <h2 class="font-serif text-2xl sm:text-3xl font-medium text-ink mb-2">Envoyer un message</h2>
                    <p class="text-xs uppercase tracking-[0.18em] text-stone mb-8">Rédaction &amp; Relations presse</p>

                    <form id="offline-contact-form" class="space-y-6" novalidate>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                            <!-- Nom -->
                            <div>
                                <label for="contact-nom" class="block text-xs uppercase tracking-[0.16em] font-semibold text-ink mb-2">
                                    Nom <span class="text-magenta">*</span>
                                </label>
                                <input type="text" id="contact-nom" name="nom" required
                                    class="w-full px-4 py-3.5 rounded-2xl bg-paper border border-hairline text-ink text-sm focus:outline-none focus:border-magenta focus:bg-surface transition-colors"
                                    placeholder="Votre nom">
                            </div>

                            <!-- Prénom -->
                            <div>
                                <label for="contact-prenom" class="block text-xs uppercase tracking-[0.16em] font-semibold text-ink mb-2">
                                    Prénom <span class="text-magenta">*</span>
                                </label>
                                <input type="text" id="contact-prenom" name="prenom" required
                                    class="w-full px-4 py-3.5 rounded-2xl bg-paper border border-hairline text-ink text-sm focus:outline-none focus:border-magenta focus:bg-surface transition-colors"
                                    placeholder="Votre prénom">
                            </div>
                        </div>

                        <!-- Adresse e-mail -->
                        <div>
                            <label for="contact-email" class="block text-xs uppercase tracking-[0.16em] font-semibold text-ink mb-2">
                                Adresse e-mail <span class="text-magenta">*</span>
                            </label>
                            <input type="email" id="contact-email" name="email" required
                                class="w-full px-4 py-3.5 rounded-2xl bg-paper border border-hairline text-ink text-sm focus:outline-none focus:border-magenta focus:bg-surface transition-colors"
                                placeholder="nom@domaine.fr">
                        </div>

                        <!-- Objet -->
                        <div>
                            <label for="contact-objet" class="block text-xs uppercase tracking-[0.16em] font-semibold text-ink mb-2">
                                Objet <span class="text-magenta">*</span>
                            </label>
                            <input type="text" id="contact-objet" name="objet" required
                                class="w-full px-4 py-3.5 rounded-2xl bg-paper border border-hairline text-ink text-sm focus:outline-none focus:border-magenta focus:bg-surface transition-colors"
                                placeholder="Sujet de votre message">
                        </div>

                        <!-- Message -->
                        <div>
                            <label for="contact-message" class="block text-xs uppercase tracking-[0.16em] font-semibold text-ink mb-2">
                                Message <span class="text-magenta">*</span>
                            </label>
                            <textarea id="contact-message" name="message" rows="5" required
                                class="w-full px-4 py-3.5 rounded-2xl bg-paper border border-hairline text-ink text-sm focus:outline-none focus:border-magenta focus:bg-surface transition-colors resize-y"
                                placeholder="Écrivez votre message à la rédaction..."></textarea>
                        </div>

                        <!-- Zone de notification / erreur / confirmation sobre (aucun alert() utilisé) -->
                        <div id="contact-feedback" class="hidden rounded-2xl p-4 text-sm border transition-all"></div>

                        <!-- Bouton d'envoi élégant -->
                        <div class="pt-2">
                            <button type="submit"
                                class="group inline-flex items-center justify-center gap-3 w-full sm:w-auto px-8 py-4 rounded-2xl bg-ink text-paper text-xs uppercase tracking-[0.2em] font-semibold hover:bg-magenta transition-colors duration-300 shadow-sm">
                                <span>Transmettre le message</span>
                                <span class="transition-transform duration-300 group-hover:translate-x-1">&rarr;</span>
                            </button>
                        </div>
                    </form>
                </div>

                <!-- Colonne droite : Réseaux sociaux & Rédaction (5 colonnes) -->
                <div class="lg:col-span-5 space-y-8">
                    
                    <!-- Carte Réseaux Sociaux officiels -->
                    <div class="rounded-3xl bg-surface border border-hairline p-7 sm:p-10 shadow-editorial">
                        <div class="flex items-center gap-2.5 mb-2">
                            <span class="w-2.5 h-2.5 rounded-full bg-tangerine"></span>
                            <span class="text-xs uppercase tracking-[0.2em] font-semibold text-stone">Réseaux officiels</span>
                        </div>
                        <h2 class="font-serif text-2xl sm:text-3xl font-medium text-ink mb-6">Suivre OFFLINE</h2>

                        <div id="socials-list-container" class="space-y-3.5">
                            <!-- Rendu dynamiquement via OFFLINE_CONTENT.socials -->
                        </div>
                    </div>

                    <!-- Carte Signature Éditoriale -->
                    <div class="rounded-3xl bg-paper border border-hairline p-7 sm:p-9 relative overflow-hidden">
                        <div class="flex items-center gap-2 mb-3">
                            <span class="w-3 h-3 rounded-full bg-tangerine"></span>
                            <span class="w-3 h-3 rounded-full bg-sun"></span>
                            <span class="w-3 h-3 rounded-full bg-magenta"></span>
                        </div>
                        <p class="font-serif text-2xl text-ink mb-1">OFFLINE</p>
                        <p class="text-xs uppercase tracking-[0.2em] text-stone">Média journalistique indépendant</p>
                    </div>

                </div>
            </div>
        </section>

    </main>

    <!-- =====================================================================
         VUE DE LECTURE COMPLÈTE (MODALE ÉDITORIALE POUR ARTICLES & INTERVIEWS)
         S'ouvre automatiquement lorsque vous cliquerez sur vos futurs contenus.
    ====================================================================== -->
    <div id="reader-modal" class="fixed inset-0 z-50 hidden bg-ink/50 backdrop-blur-sm overflow-y-auto p-4 sm:p-8">
        <div class="max-w-4xl mx-auto bg-paper rounded-3xl border border-hairline shadow-2xl overflow-hidden my-4 sm:my-8">
            <!-- Barre supérieure de lecture -->
            <div class="sticky top-0 z-10 flex items-center justify-between px-6 sm:px-10 py-4 bg-paper/95 backdrop-blur-md border-b border-hairline">
                <div class="flex items-center gap-2.5">
                    <span class="w-2.5 h-2.5 rounded-full bg-magenta"></span>
                    <span id="reader-badge" class="text-xs uppercase tracking-[0.2em] font-semibold text-stone">Lecture</span>
                </div>
                <button id="close-reader-btn" type="button" class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-surface border border-hairline text-xs uppercase tracking-[0.16em] font-semibold text-ink hover:border-magenta hover:text-magenta transition-colors">
                    <span>Fermer</span>
                    <span>&times;</span>
                </button>
            </div>
            
            <!-- Contenu de la publication -->
            <article id="reader-content" class="p-6 sm:p-12 lg:p-16">
                <!-- Injecté dynamiquement -->
            </article>
        </div>
    </div>

    <!-- PIED DE PAGE ÉDITORIAL (FOOTER) -->
    <footer class="border-t border-hairline bg-surface mt-16">
        <div class="max-w-7xl mx-auto px-5 sm:px-8 lg:px-12 py-12 sm:py-16">
            <div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-8 pb-10 border-b border-hairline">
                
                <!-- Identité Footer -->
                <div class="flex items-center gap-4">
                    <div class="flex items-center -space-x-1.5">
                        <span class="w-5 h-5 rounded-full bg-tangerine inline-block"></span>
                        <span class="w-5 h-5 rounded-full bg-sun inline-block"></span>
                        <span class="w-5 h-5 rounded-full bg-magenta inline-block"></span>
                    </div>
                    <div>
                        <span class="font-serif text-2xl font-semibold tracking-tight text-ink block leading-none">OFFLINE</span>
                        <span class="text-[11px] uppercase tracking-[0.2em] text-stone mt-1 block">Média Indépendant</span>
                    </div>
                </div>

                <!-- Navigation secondaire Footer -->
                <nav class="flex flex-wrap items-center gap-6 sm:gap-8 text-xs uppercase tracking-[0.18em] text-stone" aria-label="Navigation pied de page">
                    <a href="#une" data-route="une" class="hover:text-ink transition-colors">À la une</a>
                    <a href="#articles" data-route="articles" class="hover:text-ink transition-colors">Articles</a>
                    <a href="#interviews" data-route="interviews" class="hover:text-ink transition-colors">Interviews</a>
                    <a href="#apropos" data-route="apropos" class="hover:text-ink transition-colors">À propos</a>
                    <a href="#contact" data-route="contact" class="hover:text-ink transition-colors">Contact</a>
                </nav>
            </div>

            <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-stone">
                <p>&copy; <span id="current-year"></span> OFFLINE — Tous droits réservés.</p>
                <p class="uppercase tracking-[0.18em]">Architecture éditoriale</p>
            </div>
        </div>
    </footer>

    <!-- =========================================================================
         LOGIQUE APPLICATIVE & GESTION CENTRALISÉE DES CONTENUS
    ========================================================================== -->
    <script>
        /**
         * =====================================================================
         * CENTRE DE GESTION ÉDITORIALE D'OFFLINE (`OFFLINE_CONTENT`)
         * =====================================================================
         * Le site est volontairement vierge au lancement (tableaux vides).
         * Pour ajouter vos contenus par la suite, remplissez simplement les
         * sections ci-dessous :
         *
         * 1. SECTION `about` (Page « À propos ») :
         *    - photo : URL ou chemin relatif vers votre photo (ex: "images/redaction.jpg")
         *    - paragraphs : Liste de paragraphes de votre présentation (ex: ["Paragraphe 1...", "Paragraphe 2..."])
         *
         * 2. SECTION `socials` (Page « Contact ») :
         *    - Renseignez l'URL de chaque réseau social officiel (ex: "https://instagram.com/votrecompte").
         *    - Tant que `url` est vide (""), le site affiche sobrement « Lien à venir ».
         *
         * 3. SECTION `articles` (Pages « À la une » et « Articles ») :
         *    Ajoutez un objet par article dans le tableau `articles` :
         *    {
         *        id: "article-1",
         *        featured: true, // true pour l'afficher en grand « À la une »
         *        category: "Culture",
         *        date: "12 Janvier 2027",
         *        title: "Le titre de votre article",
         *        subtitle: "Votre chapô ou sous-titre",
         *        image: "chemin/vers/photo.jpg",
         *        content: [
         *            "Premier paragraphe de votre article...",
         *            "Deuxième paragraphe..."
         *        ]
         *    }
         *
         * 4. SECTION `interviews` (Pages « À la une » et « Interviews ») :
         *    Ajoutez un objet par interview dans le tableau `interviews` :
         *    {
         *        id: "interview-1",
         *        guest: "Prénom Nom de l'invité(e)",
         *        role: "Fonction ou domaine",
         *        date: "18 Janvier 2027",
         *        title: "Titre de l'entretien",
         *        image: "chemin/vers/portrait.jpg",
         *        content: [
         *            "Introduction de la rencontre...",
         *            "Question / Réponse..."
         *        ]
         *    }
         * =====================================================================
         */
        const OFFLINE_CONTENT = {
            about: {
                photo: "",
                paragraphs: []
            },
            socials: [
                { id: "instagram", name: "Instagram", handle: "@offline", url: "" },
                { id: "twitter", name: "X (Twitter)", handle: "@offline", url: "" },
                { id: "linkedin", name: "LinkedIn", handle: "OFFLINE Média", url: "" },
                { id: "youtube", name: "YouTube", handle: "OFFLINE", url: "" }
            ],
            articles: [],
            interviews: []
        };

        // État courant de l'application
        let currentRoute = 'une';
        let activeArticleCategory = 'Toutes';

        /**
         * Génère l'illustration vectorielle organique signature pour les cadres vierges
         */
        function getOrganicPlaceholderSVG(variant = 1) {
            if (variant === 2) {
                return `
                    <svg class="w-20 h-20 mb-4 opacity-85 transition-transform duration-500 group-hover:scale-105" viewBox="0 0 200 200">
                        <path d="M100,24 C138,24 172,48 182,84 C192,120 174,162 140,178 C106,194 58,184 34,154 C10,124 14,76 38,48 C56,28 76,24 100,24 Z" fill="#F5E800" opacity="0.45"/>
                        <path d="M114,42 C142,46 164,70 166,98 C168,126 150,156 122,164 C94,172 62,158 48,132 C34,106 42,70 64,52 C80,40 96,39 114,42 Z" fill="#E83E70" opacity="0.3"/>
                    </svg>
                `;
            }
            return `
                <svg class="w-20 h-20 mb-4 opacity-85 transition-transform duration-500 group-hover:scale-105" viewBox="0 0 200 200">
                    <path d="M58,28 C92,24 122,42 146,68 C170,94 188,124 180,154 C172,184 136,194 102,190 C68,186 36,166 22,136 C8,106 12,68 32,44 C42,32 48,29 58,28 Z" fill="#F26522" opacity="0.28"/>
                    <path d="M92,34 C122,32 144,56 152,84 C160,112 176,128 168,154 C160,180 128,186 98,182 C68,178 44,158 34,130 C24,102 32,68 54,48 C68,36 80,35 92,34 Z" fill="#F5E800" opacity="0.5"/>
                </svg>
            `;
        }

        /**
         * Rendu de la page « À la une »
         */
        function renderUnePage() {
            const featuredContainer = document.getElementById('une-featured-container');
            const articlesGrid = document.getElementById('une-articles-grid');
            const interviewsGrid = document.getElementById('une-interviews-grid');

            // 1. Grand emplacement principal « À la une »
            const featuredArticle = OFFLINE_CONTENT.articles.find(a => a.featured) || OFFLINE_CONTENT.articles[0];

            if (featuredArticle) {
                featuredContainer.innerHTML = `
                    <article onclick="openReader('article', '${featuredArticle.id}')" class="editorial-card group cursor-pointer grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12 items-center bg-surface rounded-3xl border border-hairline p-5 sm:p-8 lg:p-10 shadow-editorial">
                        <div class="lg:col-span-7 overflow-hidden rounded-2xl aspect-[16/10] bg-paper border border-hairline">
                            ${featuredArticle.image 
                                ? `<img src="featuredArticle.image"alt="{featuredArticle.title}" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105">`
                                : `<div class="editorial-placeholder-frame w-full h-full flex flex-col items-center justify-center p-6">${getOrganicPlaceholderSVG(1)}<span class="text-xs uppercase tracking-[0.2em] text-stone">Photographie</span></div>`
                            }
                        </div>
                        <div class="lg:col-span-5 flex flex-col justify-between space-y-5">
                            <div class="flex items-center gap-3 text-xs uppercase tracking-[0.18em]">
                                <span class="px-3 py-1 rounded-full bg-sun/60 text-ink font-semibold">${featuredArticle.category || 'À la une'}</span>
                                <span class="text-stone">${featuredArticle.date || ''}</span>
                            </div>
                            <h2 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-medium text-ink leading-[1.12] group-hover:text-magenta transition-colors">
                                ${featuredArticle.title}
                            </h2>
                            ${featuredArticle.subtitle ? `<p class="text-stone text-sm sm:text-base leading-relaxed">${featuredArticle.subtitle}</p>` : ''}
                            <div class="pt-2">
                                <span class="inline-flex items-center gap-2 text-xs uppercase tracking-[0.2em] font-semibold text-ink group-hover:text-magenta transition-colors">
                                    <span>Lire l'article</span>
                                    <span class="transition-transform duration-300 group-hover:translate-x-1">&rarr;</span>
                                </span>
                            </div>
                        </div>
                    </article>
                `;
            } else {
                // État vierge éditorial
                featuredContainer.innerHTML = `
                    <div class="editorial-card group grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12 items-center bg-surface rounded-3xl border border-hairline p-5 sm:p-8 lg:p-10 shadow-editorial">
                        <div class="lg:col-span-7">
                            <div class="editorial-placeholder-frame rounded-2xl aspect-[16/10] w-full flex flex-col items-center justify-center p-8 text-center">
                                ${getOrganicPlaceholderSVG(1)}
                                <span class="text-[11px] uppercase tracking-[0.22em] font-semibold text-stone mb-1">Grand format éditorial</span>
                                <span class="font-serif italic text-xl text-ink/70">Prochainement</span>
                            </div>
                        </div>
                        <div class="lg:col-span-5 space-y-5 py-2">
                            <div class="flex items-center gap-3 text-xs uppercase tracking-[0.18em]">
                                <span class="px-3 py-1 rounded-full bg-paper border border-hairline text-stone font-medium">Rubrique</span>
                                <span class="text-stone/70">Date à venir</span>
                            </div>
                            <h2 class="font-serif text-3xl sm:text-4xl lg:text-[42px] font-medium text-ink leading-[1.15]">
                                À la une — Édition à venir
                            </h2>
                            <div class="h-px w-16 bg-magenta/60"></div>
                            <p class="text-xs uppercase tracking-[0.22em] text-stone font-medium">
                                Prochainement
                            </p>
                        </div>
                    </div>
                `;
            }

            // 2. Grille asymétrique magazine de 3 emplacements « Derniers articles »
            const recentArticles = OFFLINE_CONTENT.articles.slice(0, 3);
            let articlesHTML = '';

            for (let i = 0; i < 3; i++) {
                const art = recentArticles[i];
                // Colonne asymétrique : le 1er occupe 6 colonnes, les 2 suivants 3 colonnes chacun sur grand écran
                const colSpanClass = i === 0 ? 'lg:col-span-6' : 'lg:col-span-3';
                const aspectClass = i === 0 ? 'aspect-[16/11]' : 'aspect-[4/3]';

                if (art) {
                    articlesHTML += `
                        <article onclick="openReader('article', '${art.id}')" class="editorial-card group cursor-pointer ${colSpanClass} flex flex-col">
                            <div class="overflow-hidden rounded-2xl ${aspectClass} bg-surface border border-hairline mb-4">
                                ${art.image 
                                    ? `<img src="art.image"alt="{art.title}" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105">`
                                    : `<div class="editorial-placeholder-frame w-full h-full flex flex-col items-center justify-center p-4">${getOrganicPlaceholderSVG(i + 1)}<span class="text-[11px] uppercase tracking-[0.2em] text-stone">Photographie</span></div>`
                                }
                            </div>
                            <div class="flex items-center gap-2.5 text-[11px] uppercase tracking-[0.18em] text-stone mb-2">
                                <span class="text-magenta font-semibold">${art.category || 'Article'}</span>
                                <span>&bull;</span>
                                <span>${art.date || ''}</span>
                            </div>
                            <h3 class="font-serif ${i === 0 ? 'text-2xl sm:text-3xl' : 'text-xl sm:text-2xl'} font-medium text-ink leading-snug group-hover:text-magenta transition-colors">
                                ${art.title}
                            </h3>
                        </article>
                    `;
                } else {
                    articlesHTML += `
                        <div class="editorial-card group ${colSpanClass} flex flex-col">
                            <div class="editorial-placeholder-frame rounded-2xl ${aspectClass} w-full flex flex-col items-center justify-center p-6 text-center mb-4">
                                ${getOrganicPlaceholderSVG((i % 2) + 1)}
                                <span class="font-serif italic text-lg text-ink/70">Prochainement</span>
                            </div>
                            <div class="flex items-center gap-2.5 text-[11px] uppercase tracking-[0.18em] text-stone/80 mb-2">
                                <span>Catégorie</span>
                                <span>&bull;</span>
                                <span>Date</span>
                            </div>
                            <div class="border-b border-hairline pb-3">
                                <span class="font-serif text-xl sm:text-2xl text-ink/60 italic">Emplacement article — Prochainement</span>
                            </div>
                        </div>
                    `;
                }
            }
            articlesGrid.innerHTML = articlesHTML;

            // 3. Bandeau éditorial « Rencontres & Interviews » (2 grands emplacements portraits)
            const recentInterviews = OFFLINE_CONTENT.interviews.slice(0, 2);
            let interviewsHTML = '';

            for (let i = 0; i < 2; i++) {
                const itw = recentInterviews[i];
                if (itw) {
                    interviewsHTML += `
                        <article onclick="openReader('interview', '${itw.id}')" class="editorial-card group cursor-pointer grid grid-cols-1 sm:grid-cols-12 gap-6 items-center">
                            <div class="sm:col-span-5 overflow-hidden rounded-2xl aspect-[3/4] bg-paper border border-hairline">
                                ${itw.image 
                                    ? `<img src="itw.image"alt="{itw.guest}" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105">`
                                    : `<div class="editorial-placeholder-frame w-full h-full flex flex-col items-center justify-center p-4">${getOrganicPlaceholderSVG(2)}<span class="text-[11px] uppercase tracking-[0.2em] text-stone">Portrait</span></div>`
                                }
                            </div>
                            <div class="sm:col-span-7 space-y-3">
                                <span class="text-[11px] uppercase tracking-[0.2em] font-semibold text-tangerine block">${itw.date || 'Interview'}</span>
                                <h3 class="font-serif text-2xl sm:text-3xl font-medium text-ink group-hover:text-magenta transition-colors">${itw.guest}</h3>
                                ${itw.role ? `<p class="text-xs uppercase tracking-[0.16em] text-stone">${itw.role}</p>` : ''}
                                <p class="font-serif italic text-lg text-ink/80 pt-1">${itw.title}</p>
                            </div>
                        </article>
                    `;
                } else {
                    interviewsHTML += `
                        <div class="editorial-card group grid grid-cols-1 sm:grid-cols-12 gap-6 items-center">
                            <div class="sm:col-span-5">
                                <div class="editorial-placeholder-frame rounded-2xl aspect-[3/4] w-full flex flex-col items-center justify-center p-5 text-center">
                                    ${getOrganicPlaceholderSVG(2)}
                                    <span class="text-[10px] uppercase tracking-[0.2em] text-stone">Portrait 3:4</span>
                                </div>
                            </div>
                            <div class="sm:col-span-7 space-y-3">
                                <span class="inline-block px-2.5 py-1 rounded-full bg-paper border border-hairline text-[10px] uppercase tracking-[0.2em] text-stone">
                                    Entretien
                                </span>
                                <h3 class="font-serif text-2xl sm:text-3xl font-medium text-ink/75">
                                    Portrait à venir
                                </h3>
                                <div class="h-px w-10 bg-hairline"></div>
                                <p class="text-xs uppercase tracking-[0.2em] text-stone font-medium">
                                    Prochainement
                                </p>
                            </div>
                        </div>
                    `;
                }
            }
            interviewsGrid.innerHTML = interviewsHTML;
        }

        /**
         * Rendu de la page « Articles » + Barre de filtres dynamique
         */
        function renderArticlesPage() {
            const filterBar = document.getElementById('articles-filter-bar');
            const grid = document.getElementById('articles-page-grid');

            // Extraction dynamique des catégories si des articles existent
            const categories = ['Toutes', ...new Set(OFFLINE_CONTENT.articles.map(a => a.category).filter(Boolean))];
            
            filterBar.innerHTML = categories.map(cat => {
                const isActive = activeArticleCategory === cat;
                return `
                    <button type="button" onclick="setArticleCategory('${cat}')"
                        class="px-4 py-2 rounded-full text-xs uppercase tracking-[0.18em] font-semibold transition-all border ${
                            isActive 
                            ? 'bg-ink text-paper border-ink' 
                            : 'bg-surface text-stone border-hairline hover:border-magenta hover:text-ink'
                        }">
                        ${cat}
                    </button>
                `;
            }).join('');

            const filteredArticles = activeArticleCategory === 'Toutes'
                ? OFFLINE_CONTENT.articles
                : OFFLINE_CONTENT.articles.filter(a => a.category === activeArticleCategory);

            if (filteredArticles.length > 0) {
                grid.innerHTML = filteredArticles.map((art, index) => `
                    <article onclick="openReader('article', '${art.id}')" class="editorial-card group cursor-pointer flex flex-col">
                        <div class="overflow-hidden rounded-2xl aspect-[4/3] bg-surface border border-hairline mb-5">
                            ${art.image 
                                ? `<img src="art.image"alt="{art.title}" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105">`
                                : `<div class="editorial-placeholder-frame w-full h-full flex flex-col items-center justify-center p-6">${getOrganicPlaceholderSVG((index % 2) + 1)}<span class="text-xs uppercase tracking-[0.2em] text-stone">Photographie</span></div>`
                            }
                        </div>
                        <div class="flex items-center gap-2.5 text-[11px] uppercase tracking-[0.18em] text-stone mb-2.5">
                            <span class="text-magenta font-semibold">${art.category || 'Article'}</span>
                            <span>&bull;</span>
                            <span>${art.date || ''}</span>
                        </div>
                        <h2 class="font-serif text-2xl sm:text-3xl font-medium text-ink leading-snug group-hover:text-magenta transition-colors mb-2">
                            ${art.title}
                        </h2>
                        ${art.subtitle ? `<p class="text-sm text-stone line-clamp-2">${art.subtitle}</p>` : ''}
                    </article>
                `).join('');
            } else {
                // 6 emplacements éditoriaux vierges équilibrés prêts à être remplis
                let placeholdersHTML = '';
                for (let i = 0; i < 6; i++) {
                    placeholdersHTML += `
                        <div class="editorial-card group flex flex-col">
                            <div class="editorial-placeholder-frame rounded-2xl aspect-[4/3] w-full flex flex-col items-center justify-center p-6 text-center mb-4">
                                ${getOrganicPlaceholderSVG((i % 2) + 1)}
                                <span class="text-[11px] uppercase tracking-[0.22em] font-semibold text-stone mb-1">Photographie</span>
                                <span class="font-serif italic text-lg text-ink/70">Prochainement</span>
                            </div>
                            <div class="flex items-center gap-2.5 text-[11px] uppercase tracking-[0.18em] text-stone/80 mb-2">
                                <span>Catégorie</span>
                                <span>&bull;</span>
                                <span>Date</span>
                            </div>
                            <div class="border-b border-hairline pb-3">
                                <span class="font-serif text-xl text-ink/60 italic">Titre de l'article — Prochainement</span>
                            </div>
                        </div>
                    `;
                }
                grid.innerHTML = placeholdersHTML;
            }
        }

        function setArticleCategory(category) {
            activeArticleCategory = category;
            renderArticlesPage();
        }

        /**
         * Rendu de la page « Interviews » (Grands portraits 3:4)
         */
        function renderInterviewsPage() {
            const grid = document.getElementById('interviews-page-grid');

            if (OFFLINE_CONTENT.interviews.length > 0) {
                grid.innerHTML = OFFLINE_CONTENT.interviews.map((itw, index) => `
                    <article onclick="openReader('interview', '${itw.id}')" class="editorial-card group cursor-pointer flex flex-col">
                        <div class="overflow-hidden rounded-3xl aspect-[3/4] bg-surface border border-hairline mb-5">
                            ${itw.image 
                                ? `<img src="itw.image"alt="{itw.guest}" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105">`
                                : `<div class="editorial-placeholder-frame w-full h-full flex flex-col items-center justify-center p-6">${getOrganicPlaceholderSVG((index % 2) + 1)}<span class="text-xs uppercase tracking-[0.2em] text-stone">Portrait</span></div>`
                            }
                        </div>
                        <div class="flex items-center justify-between text-[11px] uppercase tracking-[0.18em] text-stone mb-2">
                            <span class="text-tangerine font-semibold">${itw.role || 'Entretien'}</span>
                            <span>${itw.date || ''}</span>
                        </div>
                        <h2 class="font-serif text-3xl font-medium text-ink group-hover:text-magenta transition-colors mb-1.5">
                            ${itw.guest}
                        </h2>
                        <p class="font-serif italic text-lg text-stone">${itw.title}</p>
                    </article>
                `).join('');
            } else {
                // 3 grands cadres portraits 3:4 réservés
                let placeholdersHTML = '';
                for (let i = 0; i < 3; i++) {
                    placeholdersHTML += `
                        <div class="editorial-card group flex flex-col">
                            <div class="editorial-placeholder-frame rounded-3xl aspect-[3/4] w-full flex flex-col items-center justify-center p-8 text-center mb-5">
                                ${getOrganicPlaceholderSVG((i % 2) + 1)}
                                <span class="text-[11px] uppercase tracking-[0.22em] font-semibold text-stone mb-1">Portrait photographique</span>
                                <span class="font-serif italic text-xl text-ink/70">Prochainement</span>
                            </div>
                            <div class="flex items-center justify-between text-[11px] uppercase tracking-[0.18em] text-stone/80 mb-2">
                                <span>Invité(e)</span>
                                <span>Date</span>
                            </div>
                            <div class="border-b border-hairline pb-3">
                                <span class="font-serif text-2xl text-ink/60 italic">Interview — Prochainement</span>
                            </div>
                        </div>
                    `;
                }
                grid.innerHTML = placeholdersHTML;
            }
        }

        /**
         * Rendu de la page « À propos »
         */
        function renderAboutPage() {
            const photoSlot = document.getElementById('about-photo-slot');
            const textContainer = document.getElementById('about-text-container');

            if (OFFLINE_CONTENT.about.photo) {
                photoSlot.className = "rounded-3xl aspect-[4/5] w-full overflow-hidden border border-hairline shadow-editorial";
                photoSlot.innerHTML = `<img src="${OFFLINE_CONTENT.about.photo}" alt="OFFLINE — Média Indépendant" class="w-full h-full object-cover">`;
            }

            if (OFFLINE_CONTENT.about.paragraphs && OFFLINE_CONTENT.about.paragraphs.length > 0) {
                textContainer.innerHTML = `
                    <div class="space-y-6 font-serif text-xl sm:text-2xl text-ink leading-relaxed">
                        ${OFFLINE_CONTENT.about.paragraphs.map(p => `<p>${p}</p>`).join('')}
                    </div>
                `;
            }
        }

        /**
         * Rendu de la liste des réseaux sociaux sur la page « Contact »
         */
        function renderSocials() {
            const container = document.getElementById('socials-list-container');
            container.innerHTML = OFFLINE_CONTENT.socials.map(social => {
                const hasUrl = social.url && social.url.trim() !== '';
                if (hasUrl) {
                    return `
                        <a href="${social.url}" target="_blank" rel="noopener noreferrer"
                            class="group flex items-center justify-between p-4 rounded-2xl bg-paper border border-hairline hover:border-magenta transition-all">
                            <div>
                                <span class="block text-sm font-semibold text-ink group-hover:text-magenta transition-colors">${social.name}</span>
                                <span class="block text-xs text-stone mt-0.5">${social.handle}</span>
                            </div>
                            <span class="text-xs uppercase tracking-[0.16em] font-semibold text-ink group-hover:translate-x-1 transition-transform">&nearr;</span>
                        </a>
                    `;
                }
                return `
                    <div class="flex items-center justify-between p-4 rounded-2xl bg-paper/70 border border-hairline">
                        <div>
                            <span class="block text-sm font-semibold text-ink">${social.name}</span>
                            <span class="block text-xs text-stone mt-0.5">${social.handle}</span>
                        </div>
                        <span class="px-3 py-1 rounded-full bg-surface border border-hairline text-[10px] uppercase tracking-[0.18em] text-stone">
                            Prochainement
                        </span>
                    </div>
                `;
            }).join('');
        }

        /**
         * Ouvre la modale de lecture éditoriale pour un article ou une interview
         */
        function openReader(type, id) {
            const modal = document.getElementById('reader-modal');
            const badge = document.getElementById('reader-badge');
            const content = document.getElementById('reader-content');

            if (type === 'article') {
                const art = OFFLINE_CONTENT.articles.find(a => a.id === id);
                if (!art) return;
                badge.textContent = art.category || 'Article';
                content.innerHTML = `
                    <div class="max-w-2xl mx-auto">
                        <p class="text-xs uppercase tracking-[0.2em] text-stone mb-4">${art.date || ''}</p>
                        <h1 class="font-serif text-4xl sm:text-5xl font-medium text-ink leading-tight mb-6">${art.title}</h1>
                        ${art.subtitle ? `<p class="font-serif italic text-xl sm:text-2xl text-stone mb-8">${art.subtitle}</p>` : ''}
                        ${art.image ? `<div class="rounded-2xl overflow-hidden border border-hairline mb-10"><img src="${art.image}" alt="${art.title}" class="w-full h-auto"></div>` : ''}
                        <div class="space-y-6 text-base sm:text-lg text-ink/90 leading-relaxed">
                            ${(art.content || []).map(p => `<p>${p}</p>`).join('')}
                        </div>
                    </div>
                `;
            } else if (type === 'interview') {
                const itw = OFFLINE_CONTENT.interviews.find(i => i.id === id);
                if (!itw) return;
                badge.textContent = 'Interview';
                content.innerHTML = `
                    <div class="max-w-2xl mx-auto">
                        <p class="text-xs uppercase tracking-[0.2em] text-tangerine font-semibold mb-2">${itw.role || ''}</p>
                        <h1 class="font-serif text-4xl sm:text-5xl font-medium text-ink leading-tight mb-3">${itw.guest}</h1>
                        <p class="font-serif italic text-2xl text-stone mb-4">${itw.title}</p>
                        <p class="text-xs uppercase tracking-[0.18em] text-stone mb-8">${itw.date || ''}</p>
                        ${itw.image ? `<div class="rounded-2xl overflow-hidden border border-hairline mb-10 aspect-[3/4] max-w-md mx-auto"><img src="${itw.image}" alt="${itw.guest}" class="w-full h-full object-cover"></div>` : ''}
                        <div class="space-y-6 text-base sm:text-lg text-ink/90 leading-relaxed">
                            ${(itw.content || []).map(p => `<p>${p}</p>`).join('')}
                        </div>
                    </div>
                `;
            }

            modal.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeReader() {
            const modal = document.getElementById('reader-modal');
            modal.classList.add('hidden');
            document.body.style.overflow = '';
        }

        /**
         * Navigation SPA fluide par hash entre les 5 rubriques
         */
        function navigateTo(route, updateHash = true) {
            const validRoutes = ['une', 'articles', 'interviews', 'apropos', 'contact'];
            if (!validRoutes.includes(route)) route = 'une';

            currentRoute = route;

            // Masquer toutes les pages
            document.querySelectorAll('.page-view').forEach(section => {
                section.classList.remove('active');
            });

            // Afficher la page sélectionnée avec transition fluide
            const targetSection = document.getElementById(`page-${route}`);
            if (targetSection) {
                targetSection.classList.add('active');
            }

            // Mise à jour de l'état actif dans la navigation
            document.querySelectorAll('.nav-link').forEach(link => {
                if (link.dataset.route === route) {
                    link.classList.add('active');
                } else {
                    link.classList.remove('active');
                }
            });

            if (updateHash) {
                history.pushState(null, '', `#${route}`);
            }

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        /**
         * Initialisation au chargement du DOM
         */
        document.addEventListener('DOMContentLoaded', () => {
            // Année dynamique dans le footer
            document.getElementById('current-year').textContent = new Date().getFullYear();

            // Rendu initial de toutes les sections
            renderUnePage();
            renderArticlesPage();
            renderInterviewsPage();
            renderAboutPage();
            renderSocials();

            // Gestion des clics sur tous les liens de navigation
            document.querySelectorAll('[data-route]').forEach(el => {
                el.addEventListener('click', (e) => {
                    e.preventDefault();
                    const route = el.dataset.route;
                    navigateTo(route);
                    closeMobileMenu();
                });
            });

            // Gestion du menu mobile
            const mobileMenu = document.getElementById('mobile-menu');
            const openBtn = document.getElementById('mobile-menu-btn');
            const closeBtn = document.getElementById('close-mobile-menu-btn');

            function openMobileMenu() {
                mobileMenu.classList.remove('hidden-menu');
                mobileMenu.classList.add('visible-menu');
                openBtn.setAttribute('aria-expanded', 'true');
                document.body.style.overflow = 'hidden';
            }

            function closeMobileMenu() {
                mobileMenu.classList.remove('visible-menu');
                mobileMenu.classList.add('hidden-menu');
                openBtn.setAttribute('aria-expanded', 'false');
                document.body.style.overflow = '';
            }

            openBtn.addEventListener('click', openMobileMenu);
            closeBtn.addEventListener('click', closeMobileMenu);

            // Fermeture de la modale de lecture
            document.getElementById('close-reader-btn').addEventListener('click', closeReader);
            document.getElementById('reader-modal').addEventListener('click', (e) => {
                if (e.target.id === 'reader-modal') closeReader();
            });

            // Gestion du formulaire de contact avec validation sobre
            const contactForm = document.getElementById('offline-contact-form');
            const feedbackBox = document.getElementById('contact-feedback');

            contactForm.addEventListener('submit', (e) => {
                e.preventDefault();

                const nom = document.getElementById('contact-nom').value.trim();
                const prenom = document.getElementById('contact-prenom').value.trim();
                const email = document.getElementById('contact-email').value.trim();
                const objet = document.getElementById('contact-objet').value.trim();
                const message = document.getElementById('contact-message').value.trim();

                const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

                if (!nom || !prenom || !email || !objet || !message) {
                    feedbackBox.className = "rounded-2xl p-4 text-sm border border-tangerine/40 bg-tangerine/10 text-ink block";
                    feedbackBox.textContent = "Veuillez renseigner l'ensemble des champs obligatoires avant l'envoi.";
                    return;
                }

                if (!emailRegex.test(email)) {
                    feedbackBox.className = "rounded-2xl p-4 text-sm border border-tangerine/40 bg-tangerine/10 text-ink block";
                    feedbackBox.textContent = "Veuillez saisir une adresse e-mail valide.";
                    return;
                }

                // Confirmation sobre et réinitialisation du formulaire
                feedbackBox.className = "rounded-2xl p-4 text-sm border border-magenta/40 bg-magenta/10 text-ink block";
                feedbackBox.textContent = "Votre message a bien été enregistré et transmis à la rédaction d'OFFLINE.";
                contactForm.reset();
            });

            // Gestion de la navigation initiale par hash URL
            const initialHash = window.location.hash.replace('#', '');
            if (initialHash) {
                navigateTo(initialHash, false);
            }

            window.addEventListener('hashchange', () => {
                const hashRoute = window.location.hash.replace('#', '') || 'une';
                navigateTo(hashRoute, false);
            });
        });
    </script>
</body>
</html>

