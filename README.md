<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MaSer | Maquinaria Pesada & Palapa de Eventos</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        .brand-orange { color: #FF6600; }
        .bg-brand-orange { background-color: #FF6600; }
        .bg-dark { background-color: #0a0a0a; }
        .card-shadow { shadow-[0_10px_30px_rgba(0,0,0,0.1)]; }
    </style>
</head>
<body class="bg-gray-50 text-gray-900 font-sans">

    <nav class="flex justify-between items-center p-4 bg-dark text-white sticky top-0 z-50 border-b-2 border-[#FF6600]">
        <div class="flex items-center">
            <span class="text-3xl font-black italic tracking-tighter brand-orange">MASER</span>
            <div class="ml-4 h-8 w-[1px] bg-gray-700 hidden sm:block"></div>
            <span class="ml-4 text-[9px] uppercase tracking-[0.2em] leading-tight hidden sm:block text-gray-400 font-bold">Arrendadora de Maquinaria<br>& Palapa de Eventos</span>
        </div>
        <div class="hidden md:flex space-x-8 font-bold text-xs uppercase tracking-widest">
            <a href="#maquinaria" class="hover:text-[#FF6600] transition">Arrendadora</a>
            <a href="#eventos" class="hover:text-[#FF6600] transition">Eventos</a>
            <a href="#contacto" class="hover:text-[#FF6600] transition">Contacto</a>
        </div>
        <a href="https://wa.me/529933182283" class="bg-brand-orange text-white px-6 py-2 rounded-sm font-black hover:bg-white hover:text-black transition uppercase text-xs">WhatsApp</a>
    </nav>

    <header class="relative h-[80vh] flex items-center justify-center text-center text-white overflow-hidden">
        <div class="absolute inset-0 bg-black/60 z-10"></div>
        <img src="image_10c620.jpg" class="absolute inset-0 w-full h-full object-cover" alt="Hero">
        <div class="relative z-20 px-4 max-w-4xl">
            <h1 class="text-6xl md:text-8xl font-black mb-4 italic tracking-tighter uppercase leading-none">MASER</h1>
            <p class="text-lg md:text-2xl mb-10 font-bold tracking-widest uppercase text-[#FF6600]">Poder Industrial e Infraestructura para Eventos</p>
            <div class="flex flex-col sm:flex-row justify-center gap-4">
                <a href="#maquinaria" class="bg-brand-orange px-10 py-4 font-black uppercase tracking-widest shadow-2xl hover:scale-105 transition">Maquinaria</a>
                <a href="#eventos" class="bg-white text-black px-10 py-4 font-black uppercase tracking-widest shadow-2xl hover:bg-brand-orange hover:text-white transition">Eventos Masivos</a>
            </div>
        </div>
    </header>

    <section id="maquinaria" class="py-20 px-6 max-w-7xl mx-auto">
        <div class="flex items-center gap-4 mb-12">
            <div class="w-12 h-2 bg-brand-orange"></div>
            <h2 class="text-4xl font-black uppercase italic tracking-tighter">División Arrendadora</h2>
        </div>
        
        <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white rounded-lg overflow-hidden shadow-xl border-b-4 border-dark group">
                <div class="h-60 overflow-hidden"><img src="image_10c5c5.jpg" class="w-full h-full object-cover group-hover:scale-110 transition duration-500"></div>
                <div class="p-6">
                    <h3 class="text-xl font-black uppercase italic mb-2">Movimiento de Tierra</h3>
                    <p class="text-sm text-gray-500 italic font-medium">Retroexcavadoras y excavadoras de alta potencia.</p>
                </div>
            </div>
            <div class="bg-white rounded-lg overflow-hidden shadow-xl border-b-4 border-dark group">
                <div class="h-60 overflow-hidden"><img src="image_10c63d.jpg" class="w-full h-full object-cover group-hover:scale-110 transition duration-500"></div>
                <div class="p-6">
                    <h3 class="text-xl font-black uppercase italic mb-2">Servicio Técnico</h3>
                    <p class="text-sm text-gray-500 italic font-medium">Mantenimiento industrial y reparación de maquinaria.</p>
                </div>
            </div>
            <div class="bg-white rounded-lg overflow-hidden shadow-xl border-b-4 border-dark group">
                <div class="h-60 overflow-hidden"><img src="image_10c605.jpg" class="w-full h-full object-cover group-hover:scale-110 transition duration-500"></div>
                <div class="p-6">
                    <h3 class="text-xl font-black uppercase italic mb-2">Equipo Especializado</h3>
                    <p class="text-sm text-gray-500 italic font-medium">Soluciones a medida para proyectos industriales.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="eventos" class="bg-dark py-20 px-6">
        <div class="max-w-7xl mx-auto">
            <div class="flex items-center gap-4 mb-12 justify-end">
                <h2 class="text-4xl font-black uppercase italic tracking-tighter text-white">Palapa MaSer & Logística</h2>
                <div class="w-12 h-2 bg-brand-orange"></div>
            </div>

            <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                <div class="h-48 overflow-hidden rounded"><img src="WhatsApp Image 2026-03-30 at 9.59.01 PM (2).jpg" class="w-full h-full object-cover hover:opacity-75 transition"></div>
                <div class="h-48 overflow-hidden rounded"><img src="WhatsApp Image 2026-03-30 at 10.05.49 PM (2).jpg" class="w-full h-full object-cover hover:opacity-75 transition"></div>
                <div class="h-48 overflow-hidden rounded"><img src="WhatsApp Image 2026-03-30 at 9.59.01 PM (8).jpeg" class="w-full h-full object-cover hover:opacity-75 transition"></div>
                <div class="h-48 overflow-hidden rounded"><img src="WhatsApp Image 2026-03-30 at 10.05.49 PM.jpg" class="w-full h-full object-cover hover:opacity-75 transition"></div>
            </div>

            <div class="mt-12 grid md:grid-cols-2 gap-10 items-center">
                <div class="bg-white/5 p-8 border-l-4 border-brand-orange">
                    <h4 class="text-[#FF6600] text-2xl font-bold uppercase italic mb-4">Servicios para Eventos</h4>
                    <ul class="text-gray-400 space-y-2 uppercase text-xs tracking-widest font-bold">
                        <li><i class="fas fa-check-circle brand-orange mr-2"></i> Carpas Gigantes y Domos</li>
                        <li><i class="fas fa-check-circle brand-orange mr-2"></i> Montaje en Estadios y Explanadas</li>
                        <li><i class="fas fa-check-circle brand-orange mr-2"></i> Mobiliario y Banquetes</li>
                        <li><i class="fas fa-check-circle brand-orange mr-2"></i> Logística Total para Masivos</li>
                    </ul>
                </div>
                <div class="rounded-lg overflow-hidden h-64 shadow-2xl">
                    <img src="WhatsApp Image 2026-03-30 at 10.05.48 PM (19).jpg" class="w-full h-full object-cover">
                </div>
            </div>
        </div>
    </section>

    <footer id="contacto" class="bg-white py-16 px-6">
        <div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center gap-12">
            <div class="text-center md:text-left">
                <span class="text-5xl font-black italic brand-orange tracking-tighter">MASER</span>
                <p class="text-gray-400 font-black text-[10px] uppercase mt-2 tracking-[0.4em]">Villahermosa, Tabasco</p>
            </div>
            <div class="text-center">
                <p class="text-xs font-bold uppercase text-gray-400 mb-4 tracking-widest italic">Ventas y Reservaciones</p>
                <a href="https://wa.me/529933182283" class="text-4xl font-black hover:text-[#FF6600] transition italic tracking-tighter">993 318 2283</a>
            </div>
            <div class="flex space-x-6">
                <i class="fab fa-facebook-f text-2xl text-dark hover:text-[#FF6600] transition"></i>
                <i class="fab fa-instagram text-2xl text-dark hover:text-[#FF6600] transition"></i>
            </div>
        </div>
        <div class="text-center mt-20 pt-8 border-t border-gray-100 text-[10px] text-gray-400 font-bold uppercase tracking-[0.2em]">
            © 2026 MaSer - Ingeniería Industrial & Eventos Masivos
        </div>
    </footer>

    <a href="https://wa.me/529933182283" class="fixed bottom-6 right-6 bg-[#25d366] text-white w-14 h-14 rounded-full flex items-center justify-center text-3xl shadow-2xl z-[100] hover:scale-110 transition duration-300">
        <i class="fab fa-whatsapp"></i>
    </a>

</body>
</html>
