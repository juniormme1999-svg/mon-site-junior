# mon-site-junior
ce site es mon site de formation profesionnel
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mein Agency | L'Élite du Business en Ligne</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;1,700&family=Montserrat:wght@300;400;600;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
    
    <style>
        :root {
            --orange: #FF6A00;
            --orange-bright: #FF8C33;
            --light-bg: #FFFFFF;
            --light-card: #F9F9FB;
            --dark-text: #050505;
            --gray-text: #4B5563;
        }

        body {
            font-family: 'Montserrat', sans-serif;
            background-color: var(--light-bg);
            color: var(--dark-text);
            overflow-x: hidden;
        }

        .serif { font-family: 'Playfair Display', serif; }

        .orange-gradient {
            background: linear-gradient(135deg, #FF6A00 0%, #FF8C33 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .bg-orange-gradient {
            background: linear-gradient(135deg, #FF6A00 0%, #FF8C33 100%);
        }

        .btn-premium {
            background: linear-gradient(135deg, #FF6A00 0%, #E65C00 100%);
            position: relative;
            overflow: hidden;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            color: white;
            cursor: pointer;
        }

        .btn-premium:hover {
            transform: scale(1.05);
            box-shadow: 0 15px 30px rgba(255, 106, 0, 0.3);
        }

        .premium-card {
            background: white;
            border: 1px solid rgba(0, 0, 0, 0.05);
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.03);
            transition: all 0.4s ease;
            height: 100%;
        }

        .premium-card:hover {
            border: 1px solid rgba(255, 106, 0, 0.2);
            transform: translateY(-10px);
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.08);
        }

        .featured-card {
            border: 2px solid var(--orange);
            background: linear-gradient(to bottom right, #ffffff, #fff9f5);
        }

        .sticky-nav {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(0, 0, 0, 0.05);
        }

        /* Modal Styles */
        #checkoutModal {
            display: none;
            position: fixed;
            inset: 0;
            z-index: 1000;
            background: rgba(0,0,0,0.6);
            backdrop-filter: blur(8px);
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .modal-content {
            background: white;
            width: 100%;
            max-width: 550px;
            border-radius: 2.5rem;
            padding: 40px;
            position: relative;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
            animation: modalFadeIn 0.4s ease-out;
        }

        @keyframes modalFadeIn {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .payment-option {
            border: 2px solid #f3f4f6;
            border-radius: 1rem;
            padding: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .payment-option:hover, .payment-option.active {
            border-color: var(--orange);
            background: #fff9f5;
        }

        .payment-option img {
            height: 25px;
            width: auto;
            object-fit: contain;
        }

        /* Utils */
        @keyframes float {
            0% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-15px) rotate(2deg); }
            100% { transform: translateY(0px) rotate(0deg); }
        }

        .icon-floating {
            filter: drop-shadow(0 15px 25px rgba(0,0,0,0.15));
            animation: float 4s ease-in-out infinite;
            margin: 0 auto;
        }

        .flag-icon-large {
            width: 140px;
            height: 140px;
            border-radius: 50%;
            border: 6px solid #f3f4f6;
            object-fit: cover;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .logo-3d-fb-shop {
            max-width: 110px;
        }

        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: var(--light-bg); }
        ::-webkit-scrollbar-thumb { background: var(--orange); border-radius: 10px; }

        .hero-title {
            font-size: clamp(2.5rem, 8vw, 5.5rem);
            line-height: 1.1;
            color: var(--dark-text);
        }

        .founder-img {
            border-radius: 2rem;
            position: relative;
            z-index: 1;
            width: 100%;
            max-height: 600px;
            object-fit: cover;
            object-position: top;
        }

        #notificationBox {
            display: none;
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: white;
            padding: 20px 40px;
            border-radius: 1rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            border-left: 5px solid var(--orange);
            z-index: 2000;
            font-weight: 600;
            max-width: 90%;
            text-align: center;
        }
    </style>
</head>
<body>

    <div id="notificationBox"></div>

    <!-- Checkout Modal -->
    <div id="checkoutModal">
        <div class="modal-content">
            <button onclick="closeModal()" class="absolute top-6 right-6 text-gray-400 hover:text-black text-2xl">
                <i class="fas fa-times"></i>
            </button>
            
            <div class="text-center mb-8">
                <span class="text-orange-600 font-bold text-[10px] uppercase tracking-[0.3em] mb-2 block">Finalisation de l'inscription</span>
                <h4 id="modalPackName" class="text-2xl font-black mb-1">Pack Formation</h4>
                <p id="modalPackPrice" class="text-orange-600 font-bold text-xl">0 FCFA</p>
            </div>

            <form class="space-y-4" id="orderForm">
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <label class="text-[10px] uppercase font-bold text-gray-400 ml-1">Nom</label>
                        <input type="text" id="custNom" placeholder="Ex: Kouassi" required class="w-full bg-gray-50 border-none p-4 rounded-xl focus:ring-2 focus:ring-orange-500 outline-none">
                    </div>
                    <div>
                        <label class="text-[10px] uppercase font-bold text-gray-400 ml-1">Prénom</label>
                        <input type="text" id="custPrenom" placeholder="Ex: Jean" required class="w-full bg-gray-50 border-none p-4 rounded-xl focus:ring-2 focus:ring-orange-500 outline-none">
                    </div>
                </div>
                <div>
                    <label class="text-[10px] uppercase font-bold text-gray-400 ml-1">Numéro WhatsApp</label>
                    <input type="tel" id="custTel" placeholder="+225 07 00 00 00 00" required class="w-full bg-gray-50 border-none p-4 rounded-xl focus:ring-2 focus:ring-orange-500 outline-none">
                </div>

                <div class="pt-4">
                    <label class="text-[10px] uppercase font-bold text-gray-400 ml-1 mb-3 block">Moyen de paiement</label>
                    <div class="grid grid-cols-3 gap-3">
                        <div class="payment-option" onclick="selectPayment(this, 'Orange')">
                            <img src="https://upload.wikimedia.org/wikipedia/commons/c/c8/Orange_logo.svg" alt="Orange">
                        </div>
                        <div class="payment-option" onclick="selectPayment(this, 'MTN')">
                            <img src="https://upload.wikimedia.org/wikipedia/commons/9/93/MTN_Logo.svg" alt="MTN">
                        </div>
                        <div class="payment-option" onclick="selectPayment(this, 'Moov')">
                            <img src="https://img.icons8.com/color/512/m-letter.png" alt="Moov">
                        </div>
                        <div class="payment-option" onclick="selectPayment(this, 'Wave')">
                            <img src="https://www.wave.com/static/wave-logo-blue-530b35df02715103408a655263653f5b.png" alt="Wave">
                        </div>
                        <div class="payment-option" onclick="selectPayment(this, 'VISA')">
                            <img src="https://upload.wikimedia.org/wikipedia/commons/5/5e/Visa_Inc._logo.svg" alt="VISA">
                        </div>
                        <div class="payment-option" onclick="selectPayment(this, 'Mastercard')">
                            <img src="https://upload.wikimedia.org/wikipedia/commons/2/2a/Mastercard-logo.svg" alt="Mastercard">
                        </div>
                    </div>
                </div>

                <button type="submit" class="btn-premium w-full py-5 rounded-2xl font-black uppercase tracking-widest text-xs mt-6 shadow-xl">
                    Confirmer & Payer
                </button>
            </form>
        </div>
    </div>

    <!-- Navigation -->
    <nav class="fixed w-full z-[100] transition-all duration-500 py-6 px-6 md:px-20 flex justify-between items-center" id="navbar">
        <div class="text-3xl font-extrabold tracking-tighter text-black">
            MEIN<span class="orange-gradient">AGENCY</span>
        </div>
        <div class="hidden lg:flex space-x-10 text-[11px] uppercase tracking-[0.3em] font-bold text-black">
            <a href="#fondateur" class="hover:text-orange-500 transition-colors">Junior M'mé</a>
            <a href="#resultats" class="hover:text-orange-500 transition-colors">Résultats</a>
            <a href="#formations" class="hover:text-orange-500 transition-colors">Programmes</a>
            <a href="#temoignages" class="hover:text-orange-500 transition-colors">Avis</a>
        </div>
        <button onclick="openModal('Audit Stratégique', 'Gratuit')" class="btn-premium px-8 py-3 rounded-full text-[11px] font-black uppercase tracking-widest shadow-lg">
            Démarrer Maintenant
        </button>
    </nav>

    <!-- Section Fondateur -->
    <section id="fondateur" class="pt-40 pb-20 px-6 bg-white overflow-hidden">
        <div class="container mx-auto max-w-6xl">
            <div class="grid lg:grid-cols-2 gap-16 items-center">
                <div class="order-2 lg:order-1" data-aos="fade-right">
                    <span class="inline-block px-4 py-1 bg-orange-50 text-orange-600 rounded-full text-[10px] uppercase tracking-[0.4em] mb-6 font-bold">
                        Vision & Expertise
                    </span>
                    <h2 class="text-5xl md:text-6xl font-black mb-8 serif italic text-black leading-tight">
                        Junior M'mé
                    </h2>
                    <p class="text-xl font-bold text-orange-600 mb-6 uppercase tracking-widest">
                        Expert E-Commerce • Formateur • Entrepreneur
                    </p>
                    <div class="space-y-6 text-gray-600 leading-relaxed text-lg">
                        <p>
                            Plus qu'un formateur, je suis un <span class="text-black font-bold italic">rêveur qui a décidé de croire en ses propres rêves</span> jusqu'à les transformer en réalité. Mon parcours dans l'E-Commerce n'est pas seulement une suite de chiffres, c'est la preuve qu'avec de la détermination, n'importe qui peut bâtir un empire.
                        </p>
                    </div>
                    <div class="mt-10 flex items-center gap-6">
                        <div class="h-0.5 w-12 bg-orange-500"></div>
                        <p class="text-xs font-black uppercase tracking-[0.3em] text-gray-400">Fondateur de Mein Agency</p>
                    </div>
                </div>
                
                <div class="order-1 lg:order-2" data-aos="fade-left">
                    <div class="relative mx-auto max-w-sm">
                        <img src="DSC03525.jpg" alt="Junior M'mé" class="founder-img shadow-2xl">
                        <div class="absolute -bottom-6 -right-6 bg-orange-500 text-white p-6 rounded-2xl shadow-xl z-20 hidden md:block">
                            <p class="text-3xl font-black italic">+15k</p>
                            <p class="text-[10px] uppercase font-bold tracking-widest">Élèves Impactés</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Hero Title -->
    <section class="relative py-20 px-6 overflow-hidden bg-white text-center">
        <div class="container mx-auto relative z-10" data-aos="zoom-out">
            <h1 class="hero-title serif mb-8">
                Générez des <span class="italic orange-gradient">Revenus à 7 Chiffres</span> avec un Système Automatisé.
            </h1>
            <p class="text-gray-600 text-lg md:text-xl max-w-3xl mx-auto mb-12">
                Nous ne vendons pas de simples formations. Nous bâtissons des infrastructures marketing qui tournent pendant que vous dormez.
            </p>
        </div>
    </section>

    <!-- Stats -->
    <section id="resultats" class="py-20 border-y border-gray-100 bg-white text-center">
        <div class="container mx-auto px-6 grid grid-cols-2 lg:grid-cols-4 gap-12">
            <div data-aos="fade-up">
                <div class="text-5xl font-extrabold orange-gradient mb-2">11M+</div>
                <div class="text-[10px] uppercase tracking-widest text-gray-400 font-bold">FCFA Générés / Mois</div>
            </div>
            <div data-aos="fade-up" data-aos-delay="100">
                <div class="text-5xl font-extrabold orange-gradient mb-2">15k</div>
                <div class="text-[10px] uppercase tracking-widest text-gray-400 font-bold">Étudiants Actifs</div>
            </div>
            <div data-aos="fade-up" data-aos-delay="200">
                <div class="text-5xl font-extrabold orange-gradient mb-2">85%</div>
                <div class="text-[10px] uppercase tracking-widest text-gray-400 font-bold">Automatisation</div>
            </div>
            <div data-aos="fade-up" data-aos-delay="300">
                <div class="text-5xl font-extrabold orange-gradient mb-2">3.5x</div>
                <div class="text-[10px] uppercase tracking-widest text-gray-400 font-bold">Retour sur Inv.</div>
            </div>
        </div>
    </section>

    <!-- Programmes -->
    <section id="formations" class="py-32 px-6 bg-[#FAFAFA] relative">
        <div class="container mx-auto relative z-10">
            <div class="text-center mb-24">
                <h2 class="text-5xl serif mb-6 italic text-black">Nos Programmes <span class="orange-gradient">Signature</span></h2>
                <div class="h-1 w-24 bg-orange-500 mx-auto"></div>
            </div>

            <!-- Pack Complet -->
            <div class="max-w-6xl mx-auto mb-12" data-aos="zoom-in">
                <div class="premium-card featured-card rounded-[3rem] p-8 md:p-12 flex flex-col md:flex-row items-center gap-12 relative overflow-hidden">
                    <div class="w-full md:w-1/3 text-center">
                        <img src="https://img.icons8.com/color/512/diamond.png" alt="Pack Complet" class="icon-floating w-48 h-48 mx-auto">
                    </div>
                    <div class="w-full md:w-2/3">
                        <h3 class="text-4xl font-black mb-4 serif italic text-black leading-tight">Formation Complète E-Commerce</h3>
                        <p class="text-gray-600 mb-8 leading-relaxed">Le pack ultime pour dominer le marché : Alibaba, Dubaï, Facebook & Shopify.</p>
                        <div class="flex flex-col md:flex-row items-center justify-between gap-8 pt-8 border-t border-orange-100">
                            <p class="text-4xl font-black text-black">199.970 FCFA</p>
                            <button onclick="openModal('Formation Complète E-Commerce', '199.970 FCFA')" class="btn-premium px-12 py-5 rounded-2xl font-black uppercase tracking-widest text-sm shadow-xl w-full md:w-auto">
                                Obtenir le Pack Complet
                            </button>
                        </div>
                    </div>
                </div>
            </div>

            <div class="grid lg:grid-cols-2 gap-12 items-stretch max-w-6xl mx-auto">
                <div class="premium-card rounded-[2.5rem] p-10 flex flex-col group" data-aos="fade-up">
                    <div class="mb-12 text-center h-[160px] flex items-center justify-center relative">
                        <img src="https://flagcdn.com/w320/cn.png" alt="Chine" class="flag-icon-large icon-floating">
                    </div>
                    <div class="flex-grow">
                        <h3 class="text-3xl font-extrabold tracking-tight mb-4 serif italic">MASTERY ALIBABA</h3>
                        <p class="text-gray-500 text-sm mb-8 leading-relaxed">Sourcer des produits à haute marge directement depuis la Chine.</p>
                    </div>
                    <div class="pt-8 border-t border-gray-100 flex justify-between items-center">
                        <p class="text-2xl font-black text-black">50.000 FCFA</p>
                        <button onclick="openModal('Mastery Alibaba', '50.000 FCFA')" class="btn-premium px-8 py-4 rounded-xl font-black uppercase tracking-widest text-[10px]">S'inscrire</button>
                    </div>
                </div>

                <div class="premium-card rounded-[2.5rem] p-10 flex flex-col group border-orange-500/10" data-aos="fade-up" data-aos-delay="100">
                    <div class="mb-12 text-center h-[160px] flex items-center justify-center relative">
                        <img src="https://flagcdn.com/w320/ae.png" alt="Dubai" class="flag-icon-large icon-floating">
                    </div>
                    <div class="flex-grow">
                        <h3 class="text-3xl font-extrabold tracking-tight mb-4 serif italic">IMPORT DUBAI</h3>
                        <p class="text-gray-500 text-sm mb-8 leading-relaxed">Maîtrisez le sourcing luxe et électronique depuis Dubaï.</p>
                    </div>
                    <div class="pt-8 border-t border-gray-100 flex justify-between items-center">
                        <p class="text-2xl font-black text-black">50.000 FCFA</p>
                        <button onclick="openModal('Import Dubai Mastery', '50.000 FCFA')" class="btn-premium px-8 py-4 rounded-xl font-black uppercase tracking-widest text-[10px]">S'inscrire</button>
                    </div>
                </div>

                <div class="premium-card rounded-[2.5rem] p-10 flex flex-col group border-orange-500/20 shadow-xl" data-aos="fade-up" data-aos-delay="200">
                    <div class="mb-12 text-center h-[120px] flex items-center justify-center">
                        <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/0/05/Facebook_Logo_(2019).png/600px-Facebook_Logo_(2019).png" alt="FB" class="icon-floating logo-3d-fb-shop">
                    </div>
                    <div class="flex-grow">
                        <h3 class="text-3xl font-extrabold tracking-tight mb-4 serif italic">FACEBOOK ADS</h3>
                        <p class="text-gray-500 text-sm mb-8 leading-relaxed">Devenez un expert de l'acquisition client sur Meta.</p>
                    </div>
                    <div class="pt-8 border-t border-gray-100 flex justify-between items-center">
                        <p class="text-2xl font-black text-black">100.000 FCFA</p>
                        <button onclick="openModal('Facebook Ads Mastery', '100.000 FCFA')" class="btn-premium px-8 py-4 rounded-xl font-black uppercase tracking-widest text-[10px]">S'inscrire</button>
                    </div>
                </div>

                <div class="premium-card rounded-[2.5rem] p-10 flex flex-col group border-orange-500/20 shadow-xl" data-aos="fade-up" data-aos-delay="300">
                    <div class="mb-12 text-center h-[120px] flex items-center justify-center">
                        <img src="https://cdn.worldvectorlogo.com/logos/shopify.svg" alt="Shopify" class="icon-floating logo-3d-fb-shop" style="max-width: 150px;">
                    </div>
                    <div class="flex-grow">
                        <h3 class="text-3xl font-extrabold tracking-tight mb-4 serif italic">SHOPIFY EMPIRE</h3>
                        <p class="text-gray-500 text-sm mb-8 leading-relaxed">Créez une boutique qui convertit 24h/24 en automatique.</p>
                    </div>
                    <div class="pt-8 border-t border-gray-100 flex justify-between items-center">
                        <p class="text-2xl font-black text-black">100.000 FCFA</p>
                        <button onclick="openModal('Shopify Empire', '100.000 FCFA')" class="btn-premium px-8 py-4 rounded-xl font-black uppercase tracking-widest text-[10px]">S'inscrire</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Final CTA -->
    <section id="contact" class="py-44 relative overflow-hidden bg-orange-gradient text-white text-center">
        <div class="container mx-auto relative z-10 px-6" data-aos="zoom-in">
            <h2 class="text-5xl md:text-8xl serif font-black mb-10 leading-none tracking-tighter text-white">
                VOTRE EMPIRE<br><span class="italic text-black/20">COMMENCE ICI</span>
            </h2>
            <div class="flex flex-col md:flex-row justify-center gap-6">
                <button onclick="openModal('Inscription Elite', 'Pack Complet')" class="bg-black text-white px-16 py-7 rounded-2xl font-black uppercase tracking-widest hover:bg-white hover:text-black transition-all shadow-2xl text-sm">
                    Rejoindre l'élite
                </button>
            </div>
        </div>
    </section>

    <footer class="py-24 px-6 bg-white border-t border-gray-100 text-center">
        <div class="text-4xl font-black mb-8 tracking-tighter uppercase text-black">MEIN<span class="orange-gradient">AGENCY</span></div>
        <p class="text-gray-400 text-[10px] uppercase tracking-[0.4em] font-black">
            © 2024 MEIN AGENCY - JUNIOR M'MÉ. TOUS DROITS RÉSERVÉS.
        </p>
    </footer>

    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
    <script>
        AOS.init({ duration: 1200, once: true });

        const modal = document.getElementById('checkoutModal');
        const notify = document.getElementById('notificationBox');
        const depositNumber = "+225 0707256187"; 
        let selectedPaymentMethod = "";

        function openModal(packName, price) {
            document.getElementById('modalPackName').innerText = packName;
            document.getElementById('modalPackPrice').innerText = price;
            modal.style.display = 'flex';
            document.body.style.overflow = 'hidden';
        }

        function closeModal() {
            modal.style.display = 'none';
            document.body.style.overflow = 'auto';
        }

        function selectPayment(element, method) {
            document.querySelectorAll('.payment-option').forEach(opt => opt.classList.remove('active'));
            element.classList.add('active');
            selectedPaymentMethod = method;
        }

        function showNotify(msg) {
            notify.innerText = msg;
            notify.style.display = 'block';
            setTimeout(() => { notify.style.display = 'none'; }, 6000);
        }

        document.getElementById('orderForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            if(!selectedPaymentMethod) {
                showNotify("Veuillez choisir un moyen de paiement.");
                return;
            }

            const btn = this.querySelector('button');
            const pack = document.getElementById('modalPackName').innerText;
            const nom = document.getElementById('custNom').value;
            const prenom = document.getElementById('custPrenom').value;
            const tel = document.getElementById('custTel').value;

            btn.innerHTML = "<i class='fas fa-spinner fa-spin'></i> Traitement...";
            btn.disabled = true;
            
            setTimeout(() => {
                if (selectedPaymentMethod === 'Wave') {
                    showNotify("Paiement via Wave : Redirection vers l'interface de paiement...");
                    setTimeout(() => {
                        window.location.href = "https://pay.wave.com/m/M_ci_hXah0wQtH8NE/c/ci/";
                    }, 2000);
                } 
                else if (selectedPaymentMethod === 'Orange') {
                    showNotify(`Veuillez effectuer votre dépôt au ${depositNumber}. Une fois terminé, envoyez la capture d'écran sur WhatsApp.`);
                    setTimeout(() => {
                        const message = `Bonjour MEIN AGENCY,\n\nJe viens d'effectuer un dépôt *Orange Money* au numéro *${depositNumber}* pour la formation :\n*${pack}*\n\nMes infos :\n- Nom : ${nom}\n- Prénom : ${prenom}\n- Contact : ${tel}\n\nVoici ma capture d'écran de confirmation :`;
                        window.location.href = `https://wa.me/2250707256187?text=${encodeURIComponent(message)}`;
                    }, 4000);
                }
                else {
                    // Autres méthodes vers WhatsApp par défaut
                    const message = `Bonjour MEIN AGENCY,\n\nJe souhaite m'inscrire à :\n*${pack}*\n\nMode de paiement souhaité : *${selectedPaymentMethod}*\n\nInfos :\n- Nom : ${nom}\n- Prénom : ${prenom}\n- Contact : ${tel}`;
                    window.location.href = `https://wa.me/2250707256187?text=${encodeURIComponent(message)}`;
                }
            }, 1000);
        });

        window.addEventListener('scroll', function() {
            const nav = document.getElementById('navbar');
            if (window.scrollY > 80) nav.classList.add('sticky-nav');
            else nav.classList.remove('sticky-nav');
        });
    </script>
</body>
</html>
