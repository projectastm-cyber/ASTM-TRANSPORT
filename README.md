<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ASTM Transport | Guwahati to North East Full Truck (FTL) Booking</title>

    <!-- Google Fonts: Plus Jakarta Sans & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Lucide Icons CDN -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <!-- Tailwind Custom Configuration -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Plus Jakarta Sans', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            blue: '#1E3A8A',
                            blueBright: '#1D4ED8',
                            blueDark: '#172554',
                            amber: '#F59E0B',
                            amberLight: '#FBBF24',
                            charcoal: '#0F172A',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        .hero-grid {
            background-image:
                linear-gradient(to right, rgba(255, 255, 255, 0.04) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(255, 255, 255, 0.04) 1px, transparent 1px);
            background-size: 40px 40px;
        }

        @media print {
            body * {
                visibility: hidden;
            }
            #receipt-printable, #receipt-printable * {
                visibility: visible;
            }
            #receipt-printable {
                position: absolute;
                left: 0;
                top: 0;
                width: 100%;
                box-shadow: none !important;
                border: none !important;
            }
            .no-print {
                display: none !important;
            }
        }

        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased selection:bg-brand-amber selection:text-brand-charcoal">

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed bottom-24 right-5 z-[100] flex flex-col gap-3 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

    <!-- Floating WhatsApp Booking Button -->
    <a href="https://wa.me/917399877564?text=Hello%20ASTM%20Transport%2C%20I%20would%20like%20to%20book%20a%20Full%20Truck%20(FTL)%20from%20Guwahati%20to%20North%20East." target="_blank" rel="noopener noreferrer" class="no-print fixed bottom-5 right-5 z-[60] inline-flex items-center gap-2.5 px-4 py-3 rounded-full bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-xs sm:text-sm shadow-2xl shadow-emerald-600/40 transition-all hover:scale-105 border-2 border-white">
        <i data-lucide="message-circle" class="w-5 h-5 fill-white/20"></i>
        <span>WhatsApp Book: 7399877564</span>
    </a>

    <!-- ========================================== -->
    <!-- 1. TOP POLICY BANNER & STICKY NAVIGATION   -->
    <!-- ========================================== -->
    <div class="bg-brand-charcoal text-white text-[11px] sm:text-xs py-2 px-4 border-b border-slate-800">
        <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
            <div class="flex flex-wrap items-center gap-x-4 gap-y-1">
                <span class="inline-flex items-center gap-1.5 text-brand-amberLight font-bold">
                    <i data-lucide="map-pinned" class="w-3.5 h-3.5"></i>
                    All Services Exclusively Within North East India
                </span>
                <span class="hidden sm:inline text-slate-500">|</span>
                <span class="inline-flex items-center gap-1.5 text-blue-200 font-semibold">
                    <i data-lucide="truck" class="w-3.5 h-3.5"></i>
                    Full Truck Load (FTL) Booking Only at Present
                </span>
            </div>
            <a href="https://wa.me/917399877564" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-emerald-400 hover:text-emerald-300 font-bold">
                <i data-lucide="message-circle" class="w-3.5 h-3.5"></i>
                WhatsApp Booking: +91 7399877564
            </a>
        </div>
    </div>

    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 sm:h-20">
                <!-- Brand SVG Logo -->
                <a href="#" class="flex items-center gap-3 group">
                    <svg class="w-12 h-12 sm:w-14 sm:h-14 shrink-0" viewBox="0 0 120 90" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <rect width="120" height="90" rx="16" fill="#0F172A"/>
                        <path d="M18 32 L34 22 H54 L64 32 H18 Z" fill="#1D4ED8"/>
                        <path d="M16 56 L30 34 L44 56 H35 L30 47 L25 56 H16 Z" fill="#1D4ED8"/>
                        <path d="M27 56 L30 50 L33 56 H27 Z" fill="#F59E0B"/>
                        <text x="44" y="56" font-family="Plus Jakarta Sans, sans-serif" font-weight="800" font-size="22" fill="#F59E0B">S</text>
                        <text x="58" y="56" font-family="Plus Jakarta Sans, sans-serif" font-weight="800" font-size="22" fill="#3B82F6">T</text>
                        <text x="72" y="56" font-family="Plus Jakarta Sans, sans-serif" font-weight="800" font-size="22" fill="#3B82F6">M</text>
                        <path d="M93 34 H103 L110 44 V56 H93 V34 Z" stroke="#F59E0B" stroke-width="3" fill="none"/>
                        <rect x="14" y="62" width="92" height="16" rx="8" fill="#1E3A8A"/>
                        <text x="60" y="73" font-family="Plus Jakarta Sans, sans-serif" font-weight="800" font-size="9" fill="#FFFFFF" text-anchor="middle" letter-spacing="1.2">TRANSPORT</text>
                    </svg>
                    <div>
                        <div class="font-display text-lg sm:text-xl font-extrabold text-brand-charcoal tracking-tight leading-none">
                            ASTM <span class="text-brand-blue">Transport</span>
                        </div>
                        <div class="text-[10px] sm:text-[11px] font-semibold text-brand-amber tracking-wide mt-0.5">
                            Logistics Redefined, Results Delivered.
                        </div>
                    </div>
                </a>

                <!-- Desktop Navigation -->
                <nav class="hidden lg:flex items-center gap-6 text-sm font-semibold text-slate-600">
                    <a href="#booking" class="hover:text-brand-blue transition">Book FTL Truck</a>
                    <a href="#rate-card" class="hover:text-brand-blue transition">Rate Lookup</a>
                    <a href="#fleet" class="hover:text-brand-blue transition">Our Fleet</a>
                    <a href="#tracking" class="hover:text-brand-blue transition">Track Shipment</a>
                </nav>

                <!-- Action Buttons -->
                <div class="flex items-center gap-2 sm:gap-3">
                    <button onclick="openBookingsDrawer()" class="px-3 sm:px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs sm:text-sm font-bold transition flex items-center gap-1.5">
                        <i data-lucide="clipboard-list" class="w-4 h-4 text-brand-blue"></i>
                        <span class="hidden sm:inline">Dispatch</span>
                        <span id="nav-bookings-count" class="px-1.5 py-0.5 rounded-full bg-brand-blue text-white text-[10px] font-extrabold">2</span>
                    </button>
                    <a href="#booking" class="hidden sm:inline-flex items-center gap-1.5 px-4 py-2.5 rounded-xl bg-brand-amber hover:bg-brand-amberLight text-brand-charcoal text-xs sm:text-sm font-extrabold shadow-sm transition">
                        <i data-lucide="zap" class="w-4 h-4"></i>
                        <span>Instant Book</span>
                    </a>
                    <button onclick="toggleMobileMenu()" class="lg:hidden p-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700" aria-label="Toggle menu">
                        <i data-lucide="menu" class="w-5 h-5"></i>
                    </button>
                </div>
            </div>

            <!-- Mobile Dropdown Menu -->
            <div id="mobile-menu" class="hidden lg:hidden pb-4 pt-2 border-t border-slate-100 space-y-2">
                <a href="#booking" onclick="toggleMobileMenu()" class="block px-3 py-2 rounded-xl text-sm font-semibold text-slate-700 hover:bg-slate-100">Book FTL Truck</a>
                <a href="#rate-card" onclick="toggleMobileMenu()" class="block px-3 py-2 rounded-xl text-sm font-semibold text-slate-700 hover:bg-slate-100">Dropdown Rate Lookup</a>
                <a href="#fleet" onclick="toggleMobileMenu()" class="block px-3 py-2 rounded-xl text-sm font-semibold text-slate-700 hover:bg-slate-100">Our Fleet (TATA Yodha &amp; 712)</a>
                <a href="#tracking" onclick="toggleMobileMenu()" class="block px-3 py-2 rounded-xl text-sm font-semibold text-slate-700 hover:bg-slate-100">Track Shipment</a>
            </div>
        </div>
    </header>

    <!-- ========================================== -->
    <!-- 2. HERO SECTION                            -->
    <!-- ========================================== -->
    <section class="relative bg-brand-charcoal text-white overflow-hidden hero-grid">
        <div class="absolute inset-0 bg-gradient-to-br from-brand-blueDark/90 via-brand-charcoal/95 to-slate-950 pointer-events-none"></div>
        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-20">
            <div class="grid lg:grid-cols-12 gap-10 items-center">
                <div class="lg:col-span-7 space-y-6">
                    <div class="flex flex-wrap items-center gap-2">
                        <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-amber-500/20 border border-amber-400/40 text-brand-amberLight text-xs font-bold">
                            <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>
                            North East Exclusive Network
                        </span>
                        <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-blue-500/20 border border-blue-400/40 text-blue-200 text-xs font-bold">
                            <i data-lucide="truck" class="w-3.5 h-3.5"></i>
                            Full Truck Load (FTL) Only
                        </span>
                    </div>

                    <h1 class="font-display text-3xl sm:text-5xl font-extrabold tracking-tight leading-tight">
                        Guwahati to All <span class="text-brand-amber">North East States</span> Full Truck Booking
                    </h1>

                    <p class="text-slate-300 text-sm sm:text-base max-w-2xl leading-relaxed">
                        Dedicated Full Truck Load (FTL) transport from Guwahati across <strong>144 official destinations</strong> in Assam, Arunachal Pradesh, Manipur, Meghalaya, Mizoram, Nagaland &amp; Tripura. Single Fixed Point &amp; Same-Route Multi-Point Delivery (+₹3,000/point).
                    </p>

                    <div class="flex flex-wrap items-center gap-3 pt-1">
                        <a href="#booking" class="px-6 py-3.5 rounded-2xl bg-brand-amber hover:bg-brand-amberLight text-brand-charcoal font-display font-extrabold text-sm shadow-lg shadow-amber-500/25 transition inline-flex items-center gap-2">
                            <i data-lucide="zap" class="w-4 h-4"></i>
                            Instant 1-Click FTL Book
                        </a>
                        <a href="https://wa.me/917399877564?text=Hello%20ASTM%20Transport%2C%20I%20want%20to%20book%20a%20Full%20Truck%20(FTL)%20from%20Guwahati." target="_blank" rel="noopener noreferrer" class="px-6 py-3.5 rounded-2xl bg-emerald-600 hover:bg-emerald-500 text-white font-display font-bold text-sm shadow-lg transition inline-flex items-center gap-2">
                            <i data-lucide="message-circle" class="w-4 h-4"></i>
                            WhatsApp: 7399877564
                        </a>
                    </div>

                    <!-- Stats Strip -->
                    <div class="grid grid-cols-3 gap-4 pt-4 border-t border-white/10 max-w-lg">
                        <div>
                            <div class="font-display text-2xl font-extrabold text-white">144</div>
                            <div class="text-[11px] text-slate-400">NE Destinations</div>
                        </div>
                        <div>
                            <div class="font-display text-2xl font-extrabold text-brand-amber">7 States</div>
                            <div class="text-[11px] text-slate-400">NE Exclusive</div>
                        </div>
                        <div>
                            <div class="font-display text-2xl font-extrabold text-emerald-400">100% FTL</div>
                            <div class="text-[11px] text-slate-400">Dedicated Trucks</div>
                        </div>
                    </div>
                </div>

                <!-- Right Card: Quick Live Tracking -->
                <div class="lg:col-span-5">
                    <div class="bg-white/10 backdrop-blur-md border border-white/15 rounded-3xl p-6 sm:p-7 space-y-5 shadow-2xl">
                        <div class="flex items-center justify-between">
                            <div>
                                <div class="text-xs font-bold uppercase tracking-wider text-brand-amberLight">Live Consignment Status</div>
                                <h2 class="font-display text-xl font-extrabold text-white mt-0.5">Track Your Truck</h2>
                            </div>
                            <div class="w-11 h-11 rounded-2xl bg-brand-amber/20 border border-brand-amber/30 flex items-center justify-center text-brand-amber">
                                <i data-lucide="navigation" class="w-5 h-5"></i>
                            </div>
                        </div>

                        <form onsubmit="handleHeroTrack(event)" class="space-y-3">
                            <input type="text" id="hero-track-input" placeholder="Enter Tracking ID (e.g., ASTM-NE-88421)" class="w-full px-4 py-3.5 rounded-xl bg-slate-900/80 border border-white/20 text-white placeholder-slate-400 text-sm font-mono font-semibold focus:outline-none focus:ring-2 focus:ring-brand-amber">
                            <button type="submit" class="w-full py-3.5 rounded-xl bg-brand-blueBright hover:bg-blue-600 text-white font-bold text-sm transition flex items-center justify-center gap-2">
                                <i data-lucide="search" class="w-4 h-4"></i>
                                Track Shipment Live
                            </button>
                        </form>

                        <div class="text-xs text-slate-300 flex flex-wrap items-center gap-2 pt-1">
                            <span class="text-slate-400">Demo IDs:</span>
                            <button type="button" onclick="quickDemoTrack('ASTM-NE-88421')" class="px-2.5 py-1 rounded-lg bg-white/10 hover:bg-brand-amber hover:text-brand-charcoal font-mono font-bold transition">ASTM-NE-88421</button>
                            <button type="button" onclick="quickDemoTrack('ASTM-NE-90214')" class="px-2.5 py-1 rounded-lg bg-white/10 hover:bg-brand-amber hover:text-brand-charcoal font-mono font-bold transition">ASTM-NE-90214</button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ========================================== -->
    <!-- 3. GUWAHATI TO NORTH EAST FTL BOOKING FORM -->
    <!-- ========================================== -->
    <section id="booking" class="py-16 sm:py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-10">
                <span class="text-xs font-bold uppercase tracking-widest text-brand-blue bg-blue-100 px-3.5 py-1.5 rounded-full">Guwahati Hub Dispatch</span>
                <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-brand-charcoal mt-3">Book Full Truck (FTL) to North East</h2>
                <p class="text-slate-600 mt-2 text-sm">All services strictly within North East India • Full Truck Load (FTL) only at present • Instant 1-Click or WhatsApp Confirmation.</p>
            </div>

            <form id="booking-form" onsubmit="handleBookingSubmit(event)" class="grid lg:grid-cols-12 gap-8 items-start">
                <!-- Left 8 Columns: Steps 1 to 4 -->
                <div class="lg:col-span-8 space-y-6">

                    <!-- STEP 1: ROUTE & DESTINATION -->
                    <div class="bg-slate-50 rounded-3xl p-6 sm:p-7 border border-slate-200 space-y-5">
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <h3 class="font-display text-lg font-extrabold text-brand-charcoal flex items-center gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-brand-blue text-white text-xs font-extrabold flex items-center justify-center">1</span>
                                Route &amp; North East Destination
                            </h3>
                            <span id="dest-circle-badge" class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-blue-100 text-brand-blue">Circle: AS</span>
                        </div>

                        <div class="grid sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1.5">Origin Dispatch Hub (Fixed)</label>
                                <div class="w-full px-4 py-3 rounded-xl bg-blue-50/70 border border-blue-200 text-sm font-bold text-brand-blue flex items-center gap-2">
                                    <i data-lucide="map-pin" class="w-4 h-4"></i>
                                    Guwahati, Assam (NE Hub)
                                </div>
                            </div>
                            <div>
                                <label for="pickup-address" class="block text-xs font-semibold text-slate-700 mb-1.5">Guwahati Pickup Landmark / Area *</label>
                                <input type="text" id="pickup-address" placeholder="e.g., Beltola, Jalukbari, Khanapara, Lokhra" required class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-blue">
                            </div>
                        </div>

                        <div class="grid sm:grid-cols-3 gap-4">
                            <div>
                                <label for="dest-state" class="block text-xs font-semibold text-slate-700 mb-1.5">North East State</label>
                                <select id="dest-state" onchange="onStateChange()" class="w-full px-3.5 py-3 rounded-xl bg-white border border-slate-300 text-sm font-semibold text-brand-charcoal focus:outline-none focus:ring-2 focus:ring-brand-blue">
                                    <option value="ALL">All 7 NE States (144)</option>
                                    <option value="Assam">Assam</option>
                                    <option value="Arunachal Pradesh">Arunachal Pradesh</option>
                                    <option value="Manipur">Manipur</option>
                                    <option value="Meghalaya">Meghalaya</option>
                                    <option value="Mizoram">Mizoram</option>
                                    <option value="Nagaland">Nagaland</option>
                                    <option value="Tripura">Tripura</option>
                                </select>
                            </div>
                            <div>
                                <label for="dest-search-filter" class="block text-xs font-semibold text-slate-700 mb-1.5">Quick Search Destination</label>
                                <input type="text" id="dest-search-filter" oninput="filterDestinationDropdown()" placeholder="Type city/district..." class="w-full px-3.5 py-3 rounded-xl bg-white border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-blue">
                            </div>
                            <div>
                                <label for="dest-city" class="block text-xs font-semibold text-slate-700 mb-1.5">Destination (Dropdown List) *</label>
                                <select id="dest-city" onchange="onDestinationChange()" required class="w-full px-3.5 py-3 rounded-xl bg-white border border-slate-300 text-sm font-bold text-brand-charcoal focus:outline-none focus:ring-2 focus:ring-brand-blue"></select>
                            </div>
                        </div>
                    </div>

                    <!-- STEP 2: FULL TRUCK VEHICLE SELECTION -->
                    <div class="bg-slate-50 rounded-3xl p-6 sm:p-7 border border-slate-200 space-y-5">
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <h3 class="font-display text-lg font-extrabold text-brand-charcoal flex items-center gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-brand-blue text-white text-xs font-extrabold flex items-center justify-center">2</span>
                                Select Full Truck Model (FTL Only)
                            </h3>
                            <span class="text-[11px] font-bold text-brand-blue bg-blue-100 px-2.5 py-1 rounded-full">Official FTL Tariff</span>
                        </div>

                        <div class="grid sm:grid-cols-3 gap-4">
                            <!-- 207-Type -->
                            <label class="vehicle-card cursor-pointer rounded-2xl p-4 border-2 border-slate-200 bg-white transition-all flex flex-col justify-between" data-vehicle="207-Type">
                                <input type="radio" name="vehicle-type" value="207-Type" onchange="onVehicleChange()" class="sr-only">
                                <div>
                                    <div class="flex items-center justify-between">
                                        <span class="text-[10px] font-extrabold uppercase tracking-wider px-2 py-0.5 rounded bg-slate-100 text-slate-600">207-Type</span>
                                        <span class="text-[10px] font-bold text-slate-400">~2 Ton</span>
                                    </div>
                                    <div class="font-display font-extrabold text-sm text-brand-charcoal mt-2">TATA Yodha 207 2.0</div>
                                    <div class="text-[11px] text-slate-500 mt-0.5">4-Tyre Hill-Ready Pickup</div>
                                </div>
                                <div class="mt-3 pt-3 border-t border-slate-100">
                                    <div class="text-[10px] text-slate-400 font-semibold">Official FTL Rate</div>
                                    <div id="card-rate-207" class="font-display text-xl font-extrabold text-brand-blue">₹0</div>
                                </div>
                            </label>

                            <!-- 407-Type (Default Checked) -->
                            <label class="vehicle-card cursor-pointer rounded-2xl p-4 border-2 border-brand-blue bg-blue-50/40 ring-2 ring-brand-blue/20 transition-all flex flex-col justify-between" data-vehicle="407-Type">
                                <input type="radio" name="vehicle-type" value="407-Type" checked onchange="onVehicleChange()" class="sr-only">
                                <div>
                                    <div class="flex items-center justify-between">
                                        <span class="text-[10px] font-extrabold uppercase tracking-wider px-2 py-0.5 rounded bg-brand-amber/20 text-amber-800">407-Type • Popular</span>
                                        <span class="text-[10px] font-bold text-slate-400">~3.8–4.2 Ton</span>
                                    </div>
                                    <div class="font-display font-extrabold text-sm text-brand-charcoal mt-2">TATA 712 LPT</div>
                                    <div class="text-[11px] text-slate-500 mt-0.5">6-Tyre Inter-State Cargo</div>
                                </div>
                                <div class="mt-3 pt-3 border-t border-slate-200/70">
                                    <div class="text-[10px] text-slate-500 font-semibold">Official FTL Rate</div>
                                    <div id="card-rate-407" class="font-display text-xl font-extrabold text-brand-blue">₹0</div>
                                </div>
                            </label>

                            <!-- 1109-Type -->
                            <label class="vehicle-card cursor-pointer rounded-2xl p-4 border-2 border-slate-200 bg-white transition-all flex flex-col justify-between" data-vehicle="1109-Type">
                                <input type="radio" name="vehicle-type" value="1109-Type" onchange="onVehicleChange()" class="sr-only">
                                <div>
                                    <div class="flex items-center justify-between">
                                        <span class="text-[10px] font-extrabold uppercase tracking-wider px-2 py-0.5 rounded bg-slate-800 text-white">1109-Type</span>
                                        <span class="text-[10px] font-bold text-slate-400">7+ Ton</span>
                                    </div>
                                    <div class="font-display font-extrabold text-sm text-brand-charcoal mt-2">TATA 1109 Heavy FTL</div>
                                    <div class="text-[11px] text-slate-500 mt-0.5">19–20 ft Bulk Carrier</div>
                                </div>
                                <div class="mt-3 pt-3 border-t border-slate-100">
                                    <div class="text-[10px] text-slate-400 font-semibold">Official FTL Rate</div>
                                    <div id="card-rate-1109" class="font-display text-xl font-extrabold text-brand-blue">₹0</div>
                                </div>
                            </label>
                        </div>
                    </div>

                    <!-- STEP 3: SINGLE FIXED POINT VS MULTI-POINT (SAME ROUTE) -->
                    <div class="bg-slate-50 rounded-3xl p-6 sm:p-7 border border-slate-200 space-y-5">
                        <h3 class="font-display text-lg font-extrabold text-brand-charcoal flex items-center gap-2.5">
                            <span class="w-7 h-7 rounded-full bg-brand-blue text-white text-xs font-extrabold flex items-center justify-center">3</span>
                            Delivery Point Mode
                        </h3>

                        <div class="grid sm:grid-cols-2 gap-4">
                            <label id="card-single-point" class="cursor-pointer rounded-2xl p-4 border-2 border-brand-blue bg-blue-50/40 transition-all">
                                <input type="radio" name="delivery-type" value="Single Fixed Point" checked onchange="onDeliveryTypeChange()" class="sr-only">
                                <div class="flex items-center justify-between">
                                    <span class="font-display font-extrabold text-sm text-brand-charcoal">Single Fixed Point Delivery</span>
                                    <span class="px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700 text-[11px] font-bold">₹0 Extra</span>
                                </div>
                                <p class="text-xs text-slate-600 mt-1">Direct FTL unloading at one fixed destination point.</p>
                            </label>

                            <label id="card-multi-point" class="cursor-pointer rounded-2xl p-4 border-2 border-slate-200 bg-white transition-all">
                                <input type="radio" name="delivery-type" value="Multi-Point (Same Route)" onchange="onDeliveryTypeChange()" class="sr-only">
                                <div class="flex items-center justify-between">
                                    <span class="font-display font-extrabold text-sm text-brand-charcoal">Multi-Point (Same Route)</span>
                                    <span class="px-2 py-0.5 rounded-full bg-amber-100 text-amber-800 text-[11px] font-bold">+₹3,000 / pt</span>
                                </div>
                                <p class="text-xs text-slate-600 mt-1">1 fixed point + extra drop points along a similar route.</p>
                            </label>
                        </div>

                        <!-- Multi-Point Panel -->
                        <div id="multi-point-panel" class="hidden rounded-2xl bg-amber-50/80 border border-amber-200 p-5 space-y-4">
                            <div class="flex items-start gap-2.5 text-xs text-amber-950 bg-amber-100/70 p-3 rounded-xl border border-amber-200">
                                <i data-lucide="info" class="w-4 h-4 text-amber-700 shrink-0 mt-0.5"></i>
                                <p><strong>Multi-Point Policy:</strong> Multi-point delivery is applicable strictly with <strong>one fixed primary delivery point</strong> and additional drop points located <strong>along a similar route</strong> at <strong>₹3,000 per extra point</strong>.</p>
                            </div>

                            <div class="flex flex-wrap items-center justify-between gap-4">
                                <div>
                                    <div class="text-xs font-bold text-slate-800">Total Delivery Points (incl. 1 Fixed Point)</div>
                                    <div id="multi-point-formula" class="text-xs text-amber-800 font-semibold mt-0.5">1 Extra Point × ₹3,000</div>
                                </div>
                                <div class="flex items-center gap-3">
                                    <button type="button" onclick="adjustDeliveryPoints(-1)" class="w-9 h-9 rounded-xl bg-white border border-amber-300 font-extrabold text-slate-800 hover:bg-amber-100">−</button>
                                    <span id="total-points-display" class="font-display text-lg font-extrabold text-brand-charcoal w-6 text-center">2</span>
                                    <button type="button" onclick="adjustDeliveryPoints(1)" class="w-9 h-9 rounded-xl bg-white border border-amber-300 font-extrabold text-slate-800 hover:bg-amber-100">+</button>
                                    <span id="multi-point-subtotal" class="font-display font-extrabold text-amber-900 ml-2">+₹3,000</span>
                                </div>
                            </div>

                            <div id="extra-points-inputs" class="space-y-3"></div>

                            <label class="flex items-start gap-2.5 text-xs text-slate-800 cursor-pointer pt-1">
                                <input type="checkbox" id="same-route-confirm" class="mt-0.5 w-4 h-4 rounded text-brand-blue focus:ring-brand-blue">
                                <span class="font-semibold">I confirm that all additional delivery points are along a similar route with one fixed primary delivery point.</span>
                            </label>
                        </div>
                    </div>

                    <!-- STEP 4: SCHEDULE, CARGO & CONTACT DETAILS -->
                    <div class="bg-slate-50 rounded-3xl p-6 sm:p-7 border border-slate-200 space-y-5">
                        <h3 class="font-display text-lg font-extrabold text-brand-charcoal flex items-center gap-2.5">
                            <span class="w-7 h-7 rounded-full bg-brand-blue text-white text-xs font-extrabold flex items-center justify-center">4</span>
                            Schedule, Cargo &amp; Contact Details
                        </h3>

                        <div class="grid sm:grid-cols-2 gap-4">
                            <div>
                                <label for="pickup-date" class="block text-xs font-semibold text-slate-700 mb-1.5">Preferred Pickup Date *</label>
                                <input type="date" id="pickup-date" required class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-brand-blue">
                            </div>
                            <div>
                                <label for="cargo-desc" class="block text-xs font-semibold text-slate-700 mb-1.5">Cargo Description</label>
                                <input type="text" id="cargo-desc" placeholder="e.g., FMCG, Hardware, Pharma, Agri Goods" class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-blue">
                            </div>
                            <div>
                                <label for="consignor-name" class="block text-xs font-semibold text-slate-700 mb-1.5">Consignor / Your Name *</label>
                                <input type="text" id="consignor-name" required placeholder="Full Name or Company" class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-blue">
                            </div>
                            <div>
                                <label for="consignor-phone" class="block text-xs font-semibold text-slate-700 mb-1.5">Your Mobile / WhatsApp Number *</label>
                                <input type="tel" id="consignor-phone" required placeholder="+91 98640 XXXXX" class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-brand-blue">
                            </div>
                            <div>
                                <label for="consignee-name" class="block text-xs font-semibold text-slate-700 mb-1.5">Consignee / Receiver Name</label>
                                <input type="text" id="consignee-name" placeholder="Receiver Name or Firm" class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-blue">
                            </div>
                            <div>
                                <label for="consignee-phone" class="block text-xs font-semibold text-slate-700 mb-1.5">Receiver Phone Number</label>
                                <input type="tel" id="consignee-phone" placeholder="+91 94360 XXXXX" class="w-full px-4 py-3 rounded-xl bg-white border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-blue">
                            </div>
                        </div>

                        <label class="flex items-center gap-3 p-3.5 rounded-2xl bg-white border border-slate-200 cursor-pointer">
                            <input type="checkbox" id="transit-insurance" onchange="updateFareSummary()" class="w-4 h-4 rounded text-brand-blue focus:ring-brand-blue">
                            <span class="text-xs text-slate-700 font-semibold">Add Optional All-Risk Transit Insurance (+1.5% of Base FTL Freight)</span>
                        </label>
                    </div>
                </div>

                <!-- Right 4 Columns: Live Fare Summary & Instant Actions -->
                <div class="lg:col-span-4 lg:sticky lg:top-24">
                    <div class="bg-brand-charcoal text-white rounded-3xl p-6 sm:p-7 shadow-xl border border-slate-800 space-y-5">
                        <div class="flex items-center justify-between pb-4 border-b border-white/10">
                            <div>
                                <div class="text-[11px] uppercase tracking-wider font-bold text-brand-amberLight">Live FTL Estimate</div>
                                <h3 class="font-display text-xl font-extrabold mt-0.5">Booking Summary</h3>
                            </div>
                            <span class="px-2.5 py-1 rounded-full bg-blue-500/20 text-blue-200 text-[10px] font-bold">FTL ONLY</span>
                        </div>

                        <div class="space-y-3 text-xs sm:text-sm">
                            <div class="flex justify-between gap-2">
                                <span class="text-slate-400">Route</span>
                                <span id="sum-route" class="font-bold text-right text-white">Guwahati → Guwahati, Assam</span>
                            </div>
                            <div class="flex justify-between gap-2">
                                <span class="text-slate-400">Vehicle</span>
                                <span id="sum-vehicle" class="font-bold text-right text-brand-amberLight">TATA 712 LPT (407-Type)</span>
                            </div>
                            <div class="flex justify-between gap-2">
                                <span class="text-slate-400">Base FTL Freight</span>
                                <span id="sum-base" class="font-bold text-white">₹0</span>
                            </div>
                            <div class="flex justify-between gap-2">
                                <span class="text-slate-400">Delivery Mode</span>
                                <span id="sum-delivery" class="font-semibold text-right text-emerald-400">Single Fixed Point (₹0)</span>
                            </div>
                            <div id="sum-insurance-row" class="hidden flex justify-between gap-2">
                                <span class="text-slate-400">Transit Insurance (1.5%)</span>
                                <span id="sum-insurance" class="font-semibold text-white">₹0</span>
                            </div>
                        </div>

                        <div class="pt-4 border-t border-white/15 flex items-center justify-between">
                            <div>
                                <div class="text-xs text-slate-400">Total Payable</div>
                                <div class="text-[10px] text-slate-500">All-inclusive official FTL tariff</div>
                            </div>
                            <div id="sum-total" class="font-display text-3xl font-extrabold text-brand-amber">₹0</div>
                        </div>

                        <div class="space-y-2.5 pt-2">
                            <button type="button" onclick="handleInstantOneClickBook()" class="w-full py-3.5 px-4 rounded-xl bg-brand-amber hover:bg-brand-amberLight text-brand-charcoal font-display font-extrabold text-sm shadow-lg shadow-amber-500/25 transition flex items-center justify-center gap-2">
                                <i data-lucide="zap" class="w-4 h-4"></i>
                                <span>Instant 1-Click Book &amp; Confirm</span>
                            </button>

                            <button type="button" onclick="bookViaWhatsApp()" class="w-full py-3 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm transition flex items-center justify-center gap-2">
                                <i data-lucide="message-circle" class="w-4 h-4"></i>
                                <span>Book on WhatsApp (7399877564)</span>
                            </button>

                            <button type="submit" id="submit-booking-btn" class="w-full py-3 px-4 rounded-xl bg-white/10 hover:bg-white/20 text-white font-bold text-xs transition flex items-center justify-center gap-2 border border-white/15">
                                <i data-lucide="check-circle-2" class="w-4 h-4"></i>
                                <span>Submit Full Booking Form</span>
                            </button>
                        </div>
                    </div>
                </div>
            </form>
        </div>
    </section>

    <!-- ========================================== -->
    <!-- 4. OFFICIAL NORTH EAST RATE LOOKUP         -->
    <!-- ========================================== -->
    <section id="rate-card" class="py-16 sm:py-20 bg-slate-50 border-y border-slate-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-8">
                <span class="text-xs font-bold uppercase tracking-widest text-brand-blue bg-blue-100 px-3.5 py-1.5 rounded-full">Official FTL Tariff Lookup</span>
                <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-brand-charcoal mt-3">Check Guwahati → North East Rates</h2>
                <p class="text-slate-600 mt-2 text-sm">Select a state and destination from the dropdown list to view official Full Truck Load (FTL) rates. Multi-Point Same Route: <strong>+₹3,000 / extra point</strong>.</p>
            </div>

            <!-- Dropdown Rate Lookup Card -->
            <div class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-md space-y-6">
                <div class="grid sm:grid-cols-2 gap-4">
                    <div>
                        <label for="rate-lookup-state" class="block text-xs font-semibold text-slate-700 mb-1.5">1. Select North East State</label>
                        <select id="rate-lookup-state" onchange="onRateLookupStateChange()" class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-300 text-sm font-semibold text-brand-charcoal focus:outline-none focus:ring-2 focus:ring-brand-blue">
                            <option value="All">All 7 North East States (144 Routes)</option>
                            <option value="Assam">Assam</option>
                            <option value="Arunachal Pradesh">Arunachal Pradesh</option>
                            <option value="Manipur">Manipur</option>
                            <option value="Meghalaya">Meghalaya</option>
                            <option value="Mizoram">Mizoram</option>
                            <option value="Nagaland">Nagaland</option>
                            <option value="Tripura">Tripura</option>
                        </select>
                    </div>
                    <div>
                        <label for="rate-lookup-dest" class="block text-xs font-semibold text-slate-700 mb-1.5">2. Select Destination (Dropdown List)</label>
                        <select id="rate-lookup-dest" onchange="onRateLookupDestChange()" class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-300 text-sm font-bold text-brand-charcoal focus:outline-none focus:ring-2 focus:ring-brand-blue"></select>
                    </div>
                </div>

                <!-- Selected Route Rate Result -->
                <div class="rounded-2xl bg-slate-50 border border-slate-200 p-5 space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-slate-200">
                        <div>
                            <div class="text-[11px] font-semibold uppercase tracking-wider text-slate-400">Selected Full Truck Route</div>
                            <div id="rate-lookup-route-title" class="font-display text-lg font-extrabold text-brand-charcoal">Guwahati → Guwahati, Assam</div>
                        </div>
                        <span id="rate-lookup-circle" class="px-3 py-1 rounded-full text-xs font-bold bg-blue-100 text-brand-blue">Circle: AS</span>
                    </div>

                    <div class="grid sm:grid-cols-3 gap-3.5">
                        <div class="bg-white rounded-2xl p-4 border border-slate-200 text-center">
                            <div class="text-[11px] font-bold uppercase text-slate-500">207-Type</div>
                            <div class="text-xs font-semibold text-brand-charcoal">TATA Yodha 207 2.0</div>
                            <div id="rate-lookup-207" class="font-display text-2xl font-extrabold text-brand-blue mt-2">₹0</div>
                        </div>
                        <div class="bg-blue-50/60 rounded-2xl p-4 border-2 border-brand-blue/40 text-center">
                            <div class="text-[11px] font-bold uppercase text-brand-blue">407-Type • Popular</div>
                            <div class="text-xs font-semibold text-brand-charcoal">TATA 712 LPT</div>
                            <div id="rate-lookup-407" class="font-display text-2xl font-extrabold text-brand-blue mt-2">₹0</div>
                        </div>
                        <div class="bg-white rounded-2xl p-4 border border-slate-200 text-center">
                            <div class="text-[11px] font-bold uppercase text-slate-500">1109-Type</div>
                            <div class="text-xs font-semibold text-brand-charcoal">TATA 1109 Carrier</div>
                            <div id="rate-lookup-1109" class="font-display text-2xl font-extrabold text-brand-blue mt-2">₹0</div>
                        </div>
                    </div>

                    <div class="flex flex-col sm:flex-row items-center justify-between gap-3 pt-2">
                        <span class="text-xs text-slate-500 font-medium">Single Fixed Point included • Multi-Point (Same Route): <strong>+₹3,000/pt</strong></span>
                        <div class="flex items-center gap-2 w-full sm:w-auto">
                            <button type="button" onclick="quickBookFromLookup()" class="flex-1 sm:flex-none px-4 py-2.5 rounded-xl bg-brand-amber hover:bg-brand-amberLight text-brand-charcoal text-xs font-extrabold transition flex items-center justify-center gap-1.5">
                                <i data-lucide="zap" class="w-4 h-4"></i> 1-Click Book
                            </button>
                            <button type="button" onclick="bookFromLookup()" class="flex-1 sm:flex-none px-4 py-2.5 rounded-xl bg-brand-blue hover:bg-brand-blueBright text-white text-xs font-bold transition">
                                Fill Booking Form
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ========================================== -->
    <!-- 5. OUR FULL-TRUCK FLEET (WITH PHOTOS)      -->
    <!-- ========================================== -->
    <section id="fleet" class="py-16 sm:py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-12">
                <span class="text-xs font-bold uppercase tracking-widest text-brand-amber bg-amber-50 px-3.5 py-1.5 rounded-full">Full Truck Load (FTL) Fleet</span>
                <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-brand-charcoal mt-3">Our North East Full-Truck Fleet</h2>
                <p class="text-slate-600 mt-2 text-sm">Dedicated commercial trucks engineered for Assam highways and North East hill corridors.</p>
            </div>

            <div class="grid md:grid-cols-3 gap-6">
                <!-- TATA Yodha 207 2.0 -->
                <div class="bg-slate-50 rounded-3xl overflow-hidden border border-slate-200 hover:shadow-xl transition-all flex flex-col justify-between">
                    <div>
                        <div class="h-52 bg-gradient-to-br from-slate-100 to-blue-50 relative flex items-center justify-center p-4 overflow-hidden">
                            <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full bg-brand-blue text-white text-[10px] font-bold">207-TYPE • FTL</span>
                            <img src="https://trucks.tatamotors.com/assets/trucks/files/2023-08/Yodha-2.0-Thumb.png" alt="TATA Yodha 207 2.0" class="w-full h-full object-contain" onerror="this.style.display='none'; this.nextElementSibling.classList.remove('hidden');">
                            <svg class="hidden w-full h-full" viewBox="0 0 320 150" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <ellipse cx="160" cy="134" rx="125" ry="9" fill="#CBD5E1"/>
                                <rect x="24" y="54" width="144" height="48" rx="4" fill="#F8FAFC" stroke="#1E3A8A" stroke-width="3"/>
                                <rect x="34" y="66" width="124" height="10" rx="2" fill="#F59E0B"/>
                                <text x="96" y="92" font-family="Plus Jakarta Sans, sans-serif" font-weight="800" font-size="11" fill="#1E3A8A" text-anchor="middle">TATA YODHA 2.0</text>
                                <path d="M168 54 H222 L252 76 L278 82 C284 84 288 89 288 96 V108 H168 V54 Z" fill="#FFFFFF" stroke="#1E3A8A" stroke-width="3"/>
                                <path d="M178 60 H218 L242 76 H178 V60 Z" fill="#1E3A8A" opacity="0.9"/>
                                <rect x="278" y="88" width="10" height="8" rx="2" fill="#F59E0B"/>
                                <circle cx="76" cy="112" r="20" fill="#0F172A"/><circle cx="76" cy="112" r="9" fill="#CBD5E1"/>
                                <circle cx="240" cy="112" r="20" fill="#0F172A"/><circle cx="240" cy="112" r="9" fill="#CBD5E1"/>
                            </svg>
                        </div>
                        <div class="p-6">
                            <h3 class="font-display text-xl font-extrabold text-brand-charcoal">TATA Yodha 207 2.0</h3>
                            <p class="text-xs font-bold text-brand-blue mt-0.5">Rate Category: 207-Type (4-Tyre Heavy-Duty Pickup)</p>
                            <ul class="mt-3 space-y-1.5 text-xs text-slate-600">
                                <li>• <strong>Payload:</strong> 2,000–2,050 kg</li>
                                <li>• <strong>Engine:</strong> 2.2L BS6 • 100 HP / 250 Nm</li>
                                <li>• <strong>Deck:</strong> 100 sq.ft loading area</li>
                                <li>• Ideal for hilly NE terrain &amp; fast FTL dispatch</li>
                            </ul>
                        </div>
                    </div>
                    <div class="px-6 pb-6">
                        <button onclick="selectFleetVehicle('207-Type')" class="w-full py-3 rounded-xl bg-brand-amber hover:bg-brand-amberLight text-brand-charcoal text-sm font-extrabold transition flex items-center justify-center gap-2">
                            <i data-lucide="zap" class="w-4 h-4"></i> Book This Vehicle
                        </button>
                    </div>
                </div>

                <!-- TATA 712 LPT -->
                <div class="bg-slate-50 rounded-3xl overflow-hidden border-2 border-brand-blue/30 hover:shadow-xl transition-all flex flex-col justify-between">
                    <div>
                        <div class="h-52 bg-gradient-to-br from-blue-50 to-amber-50/40 relative flex items-center justify-center p-4 overflow-hidden">
                            <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full bg-brand-amber text-brand-charcoal text-[10px] font-extrabold">407-TYPE • MOST POPULAR</span>
                            <img src="https://trucks.tatamotors.com/assets/trucks/files/2023-08/LPT-712-Thumb.png" alt="TATA 712 LPT" class="w-full h-full object-contain" onerror="this.style.display='none'; this.nextElementSibling.classList.remove('hidden');">
                            <svg class="hidden w-full h-full" viewBox="0 0 320 150" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <ellipse cx="160" cy="134" rx="130" ry="9" fill="#CBD5E1"/>
                                <rect x="18" y="34" width="178" height="68" rx="5" fill="#1E3A8A"/>
                                <rect x="28" y="58" width="158" height="12" rx="2" fill="#F59E0B"/>
                                <text x="107" y="88" font-family="Plus Jakarta Sans, sans-serif" font-weight="800" font-size="11" fill="#FFFFFF" text-anchor="middle">ASTM • TATA 712 LPT</text>
                                <path d="M198 42 H256 L284 68 V102 H198 V42 Z" fill="#FFFFFF" stroke="#1E3A8A" stroke-width="3"/>
                                <path d="M210 50 H250 L270 68 H210 V50 Z" fill="#1D4ED8" opacity="0.9"/>
                                <rect x="274" y="84" width="10" height="8" rx="2" fill="#F59E0B"/>
                                <circle cx="68" cy="112" r="20" fill="#0F172A"/><circle cx="68" cy="112" r="9" fill="#CBD5E1"/>
                                <circle cx="242" cy="112" r="20" fill="#0F172A"/><circle cx="242" cy="112" r="9" fill="#CBD5E1"/>
                            </svg>
                        </div>
                        <div class="p-6">
                            <h3 class="font-display text-xl font-extrabold text-brand-charcoal">TATA 712 LPT</h3>
                            <p class="text-xs font-bold text-brand-blue mt-0.5">Rate Category: 407-Type / Medium LCV-ICV (6-Tyre)</p>
                            <ul class="mt-3 space-y-1.5 text-xs text-slate-600">
                                <li>• <strong>GVW / Payload:</strong> 7,490 kg (~3.8–4.2 Ton)</li>
                                <li>• <strong>Engine:</strong> 4SPCR BS6 Ph2 • 125 PS / 360 Nm</li>
                                <li>• <strong>Deck:</strong> 14–17 ft commercial cargo body</li>
                                <li>• Built for inter-state NE highways &amp; multi-point FTL</li>
                            </ul>
                        </div>
                    </div>
                    <div class="px-6 pb-6">
                        <button onclick="selectFleetVehicle('407-Type')" class="w-full py-3 rounded-xl bg-brand-blue hover:bg-brand-blueBright text-white text-sm font-extrabold transition flex items-center justify-center gap-2">
                            <i data-lucide="zap" class="w-4 h-4"></i> Book This Vehicle
                        </button>
                    </div>
                </div>

                <!-- TATA 1109 / Heavy FTL Carrier -->
                <div class="bg-slate-50 rounded-3xl overflow-hidden border border-slate-200 hover:shadow-xl transition-all flex flex-col justify-between">
                    <div>
                        <div class="h-52 bg-gradient-to-br from-slate-100 to-slate-200/70 relative flex items-center justify-center p-4 overflow-hidden">
                            <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full bg-brand-charcoal text-white text-[10px] font-bold">1109-TYPE • HEAVY FTL</span>
                            <img src="https://trucks.tatamotors.com/assets/trucks/files/2023-08/LPT-1109-Thumb.png" alt="TATA 1109 Heavy FTL Carrier" class="w-full h-full object-contain" onerror="this.style.display='none'; this.nextElementSibling.classList.remove('hidden');">
                            <svg class="hidden w-full h-full" viewBox="0 0 320 150" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <ellipse cx="160" cy="134" rx="135" ry="9" fill="#CBD5E1"/>
                                <rect x="14" y="26" width="190" height="76" rx="5" fill="#0F172A"/>
                                <rect x="24" y="54" width="170" height="14" rx="2" fill="#F59E0B"/>
                                <text x="109" y="88" font-family="Plus Jakarta Sans, sans-serif" font-weight="800" font-size="11" fill="#FFFFFF" text-anchor="middle">ASTM • TATA 1109 FTL</text>
                                <path d="M206 36 H262 L292 64 V102 H206 V36 Z" fill="#1E3A8A"/>
                                <path d="M218 44 H256 L278 64 H218 V44 Z" fill="#E2E8F0"/>
                                <circle cx="56" cy="112" r="20" fill="#0F172A"/><circle cx="56" cy="112" r="9" fill="#CBD5E1"/>
                                <circle cx="102" cy="112" r="20" fill="#0F172A"/><circle cx="102" cy="112" r="9" fill="#CBD5E1"/>
                                <circle cx="250" cy="112" r="20" fill="#0F172A"/><circle cx="250" cy="112" r="9" fill="#CBD5E1"/>
                            </svg>
                        </div>
                        <div class="p-6">
                            <h3 class="font-display text-xl font-extrabold text-brand-charcoal">TATA 1109 Heavy FTL</h3>
                            <p class="text-xs font-bold text-brand-blue mt-0.5">Rate Category: 1109-Type (Heavy-Duty 6-Tyre)</p>
                            <ul class="mt-3 space-y-1.5 text-xs text-slate-600">
                                <li>• <strong>Payload:</strong> 7+ Ton Heavy Cargo</li>
                                <li>• <strong>Deck:</strong> 19–20 ft high-volume body</li>
                                <li>• <strong>Use Case:</strong> Bulk industrial, FMCG &amp; construction</li>
                                <li>• Long-haul North East state capital dispatches</li>
                            </ul>
                        </div>
                    </div>
                    <div class="px-6 pb-6">
                        <button onclick="selectFleetVehicle('1109-Type')" class="w-full py-3 rounded-xl bg-brand-charcoal hover:bg-brand-blue text-white text-sm font-extrabold transition flex items-center justify-center gap-2">
                            <i data-lucide="zap" class="w-4 h-4"></i> Book This Vehicle
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ========================================== -->
    <!-- 6. LIVE SHIPMENT TRACKING PORTAL           -->
    <!-- ========================================== -->
    <section id="tracking" class="py-16 sm:py-20 bg-slate-50 border-t border-slate-200/80">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-10">
                <span class="text-xs font-bold uppercase tracking-widest text-brand-blue bg-blue-100 px-3.5 py-1.5 rounded-full">Live GPS Milestones</span>
                <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-brand-charcoal mt-3">Track Your Consignment</h2>
                <p class="text-slate-600 mt-2 text-sm sm:text-base">Enter your ASTM Tracking ID to view real-time status and single/multi-point delivery details.</p>
            </div>

            <form onsubmit="handleTrackingSearch(event)" class="bg-white p-3 rounded-2xl shadow-md border border-slate-200 flex flex-col sm:flex-row gap-3 max-w-2xl mx-auto">
                <div class="relative flex-1">
                    <i data-lucide="package-search" class="w-5 h-5 absolute left-4 top-1/2 -translate-y-1/2 text-slate-400"></i>
                    <input type="text" id="tracking-search-input" placeholder="Enter Tracking ID (e.g., ASTM-NE-88421)" class="w-full pl-12 pr-4 py-3.5 rounded-xl bg-slate-50 border border-slate-200 text-sm font-mono font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-blue">
                </div>
                <button type="submit" class="px-7 py-3.5 rounded-xl bg-brand-blue hover:bg-brand-blueBright text-white font-bold text-sm transition-all flex items-center justify-center gap-2">
                    <i data-lucide="search" class="w-4 h-4"></i>
                    <span>Track</span>
                </button>
            </form>

            <!-- Tracking Result Card -->
            <div id="tracking-result-card" class="mt-8 bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-lg hidden">
                <div class="flex flex-wrap items-center justify-between gap-4 pb-6 border-b border-slate-200">
                    <div>
                        <div class="flex flex-wrap items-center gap-2.5">
                            <span id="track-id-display" class="font-mono text-xl font-extrabold text-brand-blue"></span>
                            <span id="track-status-badge" class="px-3 py-1 rounded-full text-xs font-bold bg-blue-100 text-brand-blue"></span>
                            <span id="track-delivery-badge" class="px-3 py-1 rounded-full text-xs font-bold bg-amber-100 text-amber-800"></span>
                        </div>
                        <p id="track-route-display" class="text-sm font-bold text-slate-700 mt-1.5"></p>
                    </div>
                    <div class="text-left sm:text-right text-xs text-slate-500 space-y-1">
                        <div>Vehicle: <span id="track-vehicle-display" class="font-bold text-slate-800"></span></div>
                        <div>Total Fare: <span id="track-fare-display" class="font-bold text-brand-blue"></span></div>
                        <div>Pickup Date: <span id="track-date-display" class="font-bold text-slate-800"></span></div>
                    </div>
                </div>

                <!-- 5-Step Milestone Timeline -->
                <div class="py-8">
                    <div class="grid grid-cols-1 md:grid-cols-5 gap-5 md:gap-2" id="tracking-timeline"></div>
                </div>

                <!-- Extra Points / Consignment Metadata -->
                <div id="track-extra-points-box" class="hidden mb-4 p-4 rounded-2xl bg-amber-50 border border-amber-200 text-xs text-amber-950"></div>

                <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200/80 flex flex-wrap items-center justify-between gap-3 text-xs text-slate-600">
                    <div>Consignor: <strong id="track-consignor-display"></strong></div>
                    <div>Consignee: <strong id="track-consignee-display"></strong></div>
                    <button onclick="openBookingsDrawer()" class="text-brand-blue font-bold hover:underline">Update in Dispatch Portal →</button>
                </div>
            </div>

            <!-- Not Found -->
            <div id="tracking-not-found" class="mt-8 bg-red-50 border border-red-200 text-red-700 rounded-2xl p-5 text-center hidden">
                <p class="font-bold text-sm">Consignment ID not found.</p>
                <p class="text-xs mt-1">Try demo IDs <button onclick="quickDemoTrack('ASTM-NE-88421')" class="underline font-mono font-bold">ASTM-NE-88421</button> or <button onclick="quickDemoTrack('ASTM-NE-90214')" class="underline font-mono font-bold">ASTM-NE-90214</button>.</p>
            </div>
        </div>
    </section>

    <!-- ========================================== -->
    <!-- FOOTER                                     -->
    <!-- ========================================== -->
    <footer class="bg-brand-charcoal text-slate-300 pt-14 pb-24 sm:pb-10 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-3 gap-8 pb-10 border-b border-slate-800">
                <div class="space-y-3">
                    <div class="font-display text-xl font-extrabold text-white">ASTM <span class="text-brand-amber">Transport</span></div>
                    <p class="text-xs text-brand-amberLight font-semibold">Logistics Redefined, Results Delivered.</p>
                    <p class="text-xs text-slate-400">Central Dispatch Hub: NH-27 Beltola, Guwahati, Assam – 781028</p>
                    <p class="text-xs text-emerald-400 font-bold">Official WhatsApp &amp; Helpline: +91 7399877564</p>
                </div>
                <div>
                    <h4 class="font-display font-bold text-white text-sm mb-3">Quick Links</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#booking" class="hover:text-brand-amber transition">Book NE Full Truck (FTL)</a></li>
                        <li><a href="#rate-card" class="hover:text-brand-amber transition">Dropdown Rate Lookup</a></li>
                        <li><a href="#fleet" class="hover:text-brand-amber transition">Our Fleet (TATA Yodha &amp; 712)</a></li>
                        <li><a href="#tracking" class="hover:text-brand-amber transition">Track Consignment</a></li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-display font-bold text-white text-sm mb-3">Dispatch Management</h4>
                    <p class="text-xs text-slate-400 mb-3">View all persisted bookings, inspect multi-point drop locations, and update live transit milestones.</p>
                    <button onclick="openBookingsDrawer()" class="px-4 py-2.5 rounded-xl bg-white/10 hover:bg-brand-amber hover:text-brand-charcoal text-white text-xs font-bold transition inline-flex items-center gap-2">
                        <i data-lucide="clipboard-list" class="w-4 h-4"></i> Open Dispatch Portal
                    </button>
                </div>
            </div>
            <div class="pt-6 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
                <p>&copy; 2026 ASTM Transport. All rights reserved.</p>
                <p>North East India Exclusive • Full Truck Load (FTL) Specialists</p>
            </div>
        </div>
    </footer>

    <!-- ========================================== -->
    <!-- PRINTABLE CONSIGNMENT RECEIPT MODAL        -->
    <!-- ========================================== -->
    <div id="confirmation-modal" class="fixed inset-0 z-[80] hidden items-center justify-center bg-slate-900/70 backdrop-blur-sm p-4 overflow-y-auto">
        <div id="receipt-printable" class="bg-white rounded-3xl max-w-lg w-full p-6 sm:p-8 shadow-2xl border border-slate-200 relative my-8">
            <button onclick="closeConfirmationModal()" class="no-print absolute top-5 right-5 w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-600">
                <i data-lucide="x" class="w-4 h-4"></i>
            </button>

            <div class="text-center pb-4 border-b border-slate-200">
                <div class="inline-flex items-center gap-1.5 px-3.5 py-1 rounded-full bg-emerald-100 text-emerald-700 text-xs font-extrabold tracking-wider mb-2">
                    <i data-lucide="check-circle-2" class="w-4 h-4"></i>
                    BOOKING CONFIRMED
                </div>
                <h3 class="font-display text-2xl font-extrabold text-brand-charcoal">Full Truck (FTL) Booked!</h3>
                <p class="text-xs text-slate-500 mt-0.5">ASTM Transport • WhatsApp &amp; Helpline: +91 7399877564</p>
            </div>

            <div class="my-4 p-4 rounded-2xl bg-blue-50 border border-blue-200 flex items-center justify-between gap-3">
                <div>
                    <div class="text-[10px] uppercase tracking-wider font-bold text-slate-500">Consignment Tracking ID</div>
                    <div id="modal-tracking-id" class="font-mono text-xl font-extrabold text-brand-blue">ASTM-NE-0000</div>
                </div>
                <button onclick="copyTrackingId()" class="no-print px-3 py-2 rounded-xl bg-white hover:bg-slate-100 border border-blue-200 text-xs font-bold text-brand-blue flex items-center gap-1.5">
                    <i data-lucide="copy" class="w-3.5 h-3.5"></i> Copy
                </button>
            </div>

            <div class="space-y-2.5 text-xs sm:text-sm text-slate-700">
                <div class="flex justify-between gap-2"><span class="text-slate-500">Route</span><strong id="modal-route" class="text-right text-brand-charcoal"></strong></div>
                <div class="flex justify-between gap-2"><span class="text-slate-500">Vehicle Model</span><strong id="modal-vehicle" class="text-right"></strong></div>
                <div class="flex justify-between gap-2"><span class="text-slate-500">Delivery Mode</span><strong id="modal-delivery" class="text-right"></strong></div>
                <div id="modal-extra-points-row" class="hidden p-3 rounded-xl bg-amber-50 border border-amber-200 text-xs text-amber-950"></div>
                <div class="flex justify-between gap-2"><span class="text-slate-500">Consignor → Consignee</span><strong id="modal-parties" class="text-right"></strong></div>
                <div class="pt-2.5 mt-2.5 border-t border-slate-200 space-y-1.5">
                    <div class="flex justify-between"><span class="text-slate-500">Base FTL Freight</span><span id="modal-base" class="font-semibold"></span></div>
                    <div class="flex justify-between"><span class="text-slate-500">Multi-Point Charge</span><span id="modal-mp-charge" class="font-semibold"></span></div>
                    <div class="flex justify-between"><span class="text-slate-500">Transit Insurance</span><span id="modal-insurance" class="font-semibold"></span></div>
                    <div class="flex justify-between items-center pt-2 border-t border-slate-200 text-base">
                        <span class="font-bold text-brand-charcoal">Total Payable</span>
                        <span id="modal-total" class="font-display font-extrabold text-brand-blue text-xl"></span>
                    </div>
                </div>
            </div>

            <div class="no-print mt-5 space-y-2.5">
                <button onclick="sendConfirmedWhatsApp()" class="w-full py-3 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-sm font-bold flex items-center justify-center gap-2 shadow-md">
                    <i data-lucide="message-circle" class="w-4 h-4"></i> Send Confirmation on WhatsApp (7399877564)
                </button>
                <div class="flex flex-col sm:flex-row gap-2.5">
                    <button onclick="window.print()" class="flex-1 py-2.5 px-4 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold flex items-center justify-center gap-2">
                        <i data-lucide="printer" class="w-4 h-4"></i> Print / Save Receipt
                    </button>
                    <button onclick="trackFromModal()" class="flex-1 py-2.5 px-4 rounded-xl bg-brand-amber hover:bg-brand-amberLight text-brand-charcoal text-xs font-bold flex items-center justify-center gap-2">
                        <i data-lucide="map-pin" class="w-4 h-4"></i> Track Live
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ========================================== -->
    <!-- FAST 1-CLICK BOOKING POPUP MODAL           -->
    <!-- ========================================== -->
    <div id="quick-book-modal" class="fixed inset-0 z-[75] hidden items-center justify-center bg-slate-900/70 backdrop-blur-sm p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border border-slate-200 relative space-y-4">
            <button onclick="closeQuickBookModal()" class="absolute top-4 right-4 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-600">
                <i data-lucide="x" class="w-4 h-4"></i>
            </button>
            <div>
                <span class="px-2.5 py-1 rounded-full bg-amber-100 text-amber-800 text-[10px] font-extrabold uppercase">⚡ Instant 1-Click FTL Booking</span>
                <h3 id="qb-route-title" class="font-display text-xl font-extrabold text-brand-charcoal mt-2">Guwahati → Destination</h3>
                <p class="text-xs text-slate-500">Full Truck Load (FTL) • Single Fixed Point • North East Exclusive</p>
            </div>
            <div class="space-y-3">
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1">Select Vehicle Model</label>
                    <select id="qb-vehicle" onchange="updateQuickBookFare()" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-brand-blue">
                        <option value="207-Type">TATA Yodha 207 2.0 (207-Type)</option>
                        <option value="407-Type" selected>TATA 712 LPT (407-Type)</option>
                        <option value="1109-Type">TATA 1109 Carrier (1109-Type)</option>
                    </select>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-700 mb-1">Your Mobile Number *</label>
                    <input type="tel" id="qb-phone" placeholder="+91 98640 XXXXX" class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-brand-blue">
                </div>
                <div class="p-3.5 rounded-2xl bg-blue-50 border border-blue-200 flex items-center justify-between">
                    <span class="text-xs font-semibold text-brand-blue">Official FTL Fare</span>
                    <span id="qb-fare" class="font-display text-xl font-extrabold text-brand-charcoal">₹0</span>
                </div>
            </div>
            <button type="button" onclick="confirmQuickBook()" class="w-full py-3.5 rounded-xl bg-brand-amber hover:bg-brand-amberLight text-brand-charcoal font-display font-extrabold text-sm shadow-md flex items-center justify-center gap-2">
                <i data-lucide="zap" class="w-4 h-4"></i> Confirm Instant FTL Booking
            </button>
        </div>
    </div>

    <!-- ========================================== -->
    <!-- BOOKINGS & DISPATCH PORTAL DRAWER          -->
    <!-- ========================================== -->
    <div id="bookings-drawer" class="fixed inset-0 z-[70] hidden justify-end bg-slate-900/60 backdrop-blur-sm">
        <div class="bg-white w-full max-w-xl h-full flex flex-col shadow-2xl">
            <div class="p-5 border-b border-slate-200 flex items-center justify-between bg-brand-charcoal text-white">
                <div>
                    <h3 class="font-display text-lg font-bold flex items-center gap-2">
                        <i data-lucide="clipboard-list" class="w-5 h-5 text-brand-amber"></i>
                        Bookings &amp; Dispatch Portal
                    </h3>
                    <p class="text-xs text-slate-400 mt-0.5">Filter shipments &amp; update live delivery milestones</p>
                </div>
                <button onclick="closeBookingsDrawer()" class="w-9 h-9 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center text-white">
                    <i data-lucide="x" class="w-4 h-4"></i>
                </button>
            </div>

            <!-- Status Filter -->
            <div class="px-5 py-3 bg-white border-b border-slate-200 flex items-center gap-2 overflow-x-auto">
                <span class="text-xs font-semibold text-slate-500 shrink-0">Filter:</span>
                <select id="dispatch-status-filter" onchange="updateBookingsUI()" class="text-xs font-semibold bg-slate-50 border border-slate-300 rounded-lg px-2.5 py-1.5 focus:outline-none focus:ring-2 focus:ring-brand-blue">
                    <option value="ALL">All Statuses</option>
                    <option value="0">Booked</option>
                    <option value="1">Dispatched from Guwahati</option>
                    <option value="2">In Transit</option>
                    <option value="3">Out for Delivery</option>
                    <option value="4">Delivered</option>
                </select>
            </div>

            <div id="bookings-list-container" class="flex-1 overflow-y-auto p-5 space-y-4 bg-slate-50">
                <!-- Populated dynamically -->
            </div>
        </div>
    </div>

    <!-- ========================================== -->
    <!-- APPLICATION LOGIC & FIREBASE INTEGRATION   -->
    <!-- ========================================== -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, doc, setDoc, updateDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // ------------------------------------------
        // 1. OFFICIAL 144-DESTINATION RATE LIST
        // ------------------------------------------
        const RATE_LIST = [{"d":"Guwahati","s":"Assam","c":"AS","r207":2134,"r407":3557,"r1109":4149},{"d":"Amguri","s":"Assam","c":"AS","r207":7144,"r407":12700,"r1109":16328},{"d":"Badarpur","s":"Assam","c":"AS","r207":9616,"r407":16828,"r1109":22437},{"d":"Baksa","s":"Assam","c":"AS","r207":4166,"r407":7407,"r1109":9523},{"d":"Barpeta","s":"Assam","c":"AS","r207":3794,"r407":5781,"r1109":7432},{"d":"BiswanathChariali","s":"Assam","c":"AS","r207":5985,"r407":10640,"r1109":13680},{"d":"Bokakhat","s":"Assam","c":"AS","r207":5894,"r407":10478,"r1109":13471},{"d":"Bongaigaon","s":"Assam","c":"AS","r207":4471,"r407":7949,"r1109":10220},{"d":"Cachar","s":"Assam","c":"AS","r207":11427,"r407":19998,"r1109":26664},{"d":"Darrang","s":"Assam","c":"AS","r207":3794,"r407":5781,"r1109":7432},{"d":"Dergaon","s":"Assam","c":"AS","r207":6503,"r407":11562,"r1109":14865},{"d":"Dhemaji","s":"Assam","c":"AS","r207":9654,"r407":17162,"r1109":22065},{"d":"Dhubri","s":"Assam","c":"AS","r207":5889,"r407":10469,"r1109":13460},{"d":"Dibrugarh","s":"Assam","c":"AS","r207":8688,"r407":15446,"r1109":19859},{"d":"Digboi","s":"Assam","c":"AS","r207":10426,"r407":18535,"r1109":23830},{"d":"Diphu","s":"Assam","c":"AS","r207":6199,"r407":11020,"r1109":14168},{"d":"Doomduma","s":"Assam","c":"AS","r207":10329,"r407":18363,"r1109":23610},{"d":"Duliajan","s":"Assam","c":"AS","r207":9420,"r407":16746,"r1109":21531},{"d":"Goalpara","s":"Assam","c":"AS","r207":3794,"r407":6503,"r1109":8362},{"d":"Golaghat","s":"Assam","c":"AS","r207":5853,"r407":10405,"r1109":13378},{"d":"Gosaigaon","s":"Assam","c":"AS","r207":5792,"r407":10297,"r1109":13239},{"d":"Hailakandi","s":"Assam","c":"AS","r207":11352,"r407":19866,"r1109":26488},{"d":"Hojai","s":"Assam","c":"AS","r207":4166,"r407":7407,"r1109":9523},{"d":"Howly","s":"Assam","c":"AS","r207":3794,"r407":5058,"r1109":6503},{"d":"Jonai","s":"Assam","c":"AS","r207":12255,"r407":21787,"r1109":28011},{"d":"Jorhat","s":"Assam","c":"AS","r207":6707,"r407":11923,"r1109":15330},{"d":"Kamrup","s":"Assam","c":"AS","r207":3794,"r407":4742,"r1109":5335},{"d":"Karbi Anglong","s":"Assam","c":"AS","r207":8362,"r407":14633,"r1109":19510},{"d":"Karimganj","s":"Assam","c":"AS","r207":11288,"r407":19754,"r1109":26339},{"d":"Kharupetia","s":"Assam","c":"AS","r207":3794,"r407":5058,"r1109":6503},{"d":"Kokrajhar","s":"Assam","c":"AS","r207":5406,"r407":9611,"r1109":12357},{"d":"Lakhimpur","s":"Assam","c":"AS","r207":8495,"r407":15102,"r1109":19417},{"d":"Lalabazar","s":"Assam","c":"AS","r207":11288,"r407":19754,"r1109":26339},{"d":"Dhalai","s":"Assam","c":"AS","r207":11753,"r407":20567,"r1109":27423},{"d":"Lanka","s":"Assam","c":"AS","r207":4776,"r407":8491,"r1109":10916},{"d":"Lidu","s":"Assam","c":"AS","r207":11275,"r407":20045,"r1109":25772},{"d":"Lumding","s":"Assam","c":"AS","r207":5284,"r407":9394,"r1109":12078},{"d":"Mankachar","s":"Assam","c":"AS","r207":8790,"r407":13313,"r1109":17602},{"d":"Margherita","s":"Assam","c":"AS","r207":11005,"r407":19565,"r1109":25154},{"d":"Mongoldoi","s":"Assam","c":"AS","r207":3794,"r407":4742,"r1109":5335},{"d":"Morigaon","s":"Assam","c":"AS","r207":3794,"r407":4742,"r1109":5342},{"d":"Nagaon","s":"Assam","c":"AS","r207":3794,"r407":5239,"r1109":6736},{"d":"Naharkatia","s":"Assam","c":"AS","r207":8881,"r407":15789,"r1109":20300},{"d":"Nalbari","s":"Assam","c":"AS","r207":3794,"r407":4742,"r1109":5335},{"d":"Namrup","s":"Assam","c":"AS","r207":12397,"r407":22039,"r1109":28336},{"d":"Nazira","s":"Assam","c":"AS","r207":9552,"r407":16981,"r1109":21833},{"d":"NorthCachar","s":"Assam","c":"AS","r207":9198,"r407":16096,"r1109":21461},{"d":"Odalguri","s":"Assam","c":"AS","r207":3794,"r407":5239,"r1109":6736},{"d":"Rangapara","s":"Assam","c":"AS","r207":4674,"r407":8310,"r1109":10684},{"d":"Rangia","s":"Assam","c":"AS","r207":3794,"r407":4742,"r1109":5335},{"d":"Sibsagar","s":"Assam","c":"AS","r207":7666,"r407":13628,"r1109":17522},{"d":"Silapathar","s":"Assam","c":"AS","r207":10466,"r407":18607,"r1109":23923},{"d":"Silchar","s":"Assam","c":"AS","r207":11149,"r407":19510,"r1109":26014},{"d":"Patharkandhi","s":"Assam","c":"AS","r207":12287,"r407":21502,"r1109":28669},{"d":"Udar Bandh","s":"Assam","c":"AS","r207":11486,"r407":20100,"r1109":26800},{"d":"Sonitpur","s":"Assam","c":"AS","r207":4878,"r407":8671,"r1109":11149},{"d":"Tangla","s":"Assam","c":"AS","r207":3794,"r407":5420,"r1109":6968},{"d":"Tezpur","s":"Assam","c":"AS","r207":4166,"r407":7407,"r1109":9523},{"d":"Tinsukia","s":"Assam","c":"AS","r207":9847,"r407":17505,"r1109":22507},{"d":"Sadia","s":"Assam","c":"AS","r207":12043,"r407":21410,"r1109":27527},{"d":"Along","s":"Arunachal Pradesh","c":"NE","r207":18117,"r407":31704,"r1109":42272},{"d":"Bomdila/ Tangavelley/ Dibang","s":"Arunachal Pradesh","c":"NE","r207":10347,"r407":18108,"r1109":24144},{"d":"Daparijo","s":"Arunachal Pradesh","c":"NE","r207":18674,"r407":32680,"r1109":43573},{"d":"Itanagar","s":"Arunachal Pradesh","c":"NE","r207":10452,"r407":18291,"r1109":24388},{"d":"Khonsa","s":"Arunachal Pradesh","c":"NE","r207":16950,"r407":29662,"r1109":39549},{"d":"Pasighat","s":"Arunachal Pradesh","c":"NE","r207":16375,"r407":28656,"r1109":38208},{"d":"Roing","s":"Arunachal Pradesh","c":"NE","r207":16224,"r407":28392,"r1109":37855},{"d":"Tezu","s":"Arunachal Pradesh","c":"NE","r207":16607,"r407":29062,"r1109":38750},{"d":"Zero","s":"Arunachal Pradesh","c":"NE","r207":13901,"r407":24327,"r1109":32436},{"d":"Bishnupur","s":"Manipur","c":"NE","r207":21183,"r407":37070,"r1109":55354},{"d":"Chandel","s":"Manipur","c":"NE","r207":23412,"r407":40972,"r1109":60556},{"d":"Churachandpur","s":"Manipur","c":"NE","r207":23134,"r407":40484,"r1109":59906},{"d":"Imphal East","s":"Manipur","c":"NE","r207":21043,"r407":36826,"r1109":55029},{"d":"Imphal West","s":"Manipur","c":"NE","r207":21183,"r407":37070,"r1109":55354},{"d":"Senapati","s":"Manipur","c":"NE","r207":17710,"r407":30993,"r1109":47252},{"d":"Tamenglong","s":"Manipur","c":"NE","r207":23227,"r407":40646,"r1109":60123},{"d":"Thoubal","s":"Manipur","c":"NE","r207":20904,"r407":36582,"r1109":54703},{"d":"Ukhrul","s":"Manipur","c":"NE","r207":22356,"r407":39122,"r1109":58091},{"d":"West Garo Hill","s":"Meghalaya","c":"NE","r207":9649,"r407":16886,"r1109":22514},{"d":"East Khasi Hill","s":"Meghalaya","c":"NE","r207":5930,"r407":10378,"r1109":13837},{"d":"Jaintia Hill","s":"Meghalaya","c":"NE","r207":5634,"r407":9859,"r1109":13145},{"d":"Ri-Bhoi District","s":"Meghalaya","c":"NE","r207":5045,"r407":6659,"r1109":8879},{"d":"South Garo Hills","s":"Meghalaya","c":"NE","r207":9241,"r407":16172,"r1109":21563},{"d":"Tuensong","s":"Nagaland","c":"NE","r207":37797,"r407":50128,"r1109":70640},{"d":"West Khasi Hill","s":"Meghalaya","c":"NE","r207":5337,"r407":9340,"r1109":12453},{"d":"Aizwal","s":"Mizoram","c":"NE","r207":15492,"r407":27111,"r1109":36148},{"d":"Saiha","s":"Mizoram","c":"NE","r207":26200,"r407":45849,"r1109":61132},{"d":"Champhai","s":"Mizoram","c":"NE","r207":19452,"r407":34041,"r1109":45389},{"d":"Kolasib","s":"Mizoram","c":"NE","r207":13378,"r407":23412,"r1109":31216},{"d":"Lawngtlai","s":"Mizoram","c":"NE","r207":24098,"r407":42171,"r1109":56228},{"d":"Lunglel Distric","s":"Mizoram","c":"NE","r207":21629,"r407":37852,"r1109":50469},{"d":"Mamit","s":"Mizoram","c":"NE","r207":18726,"r407":32771,"r1109":43695},{"d":"Dimapur","s":"Nagaland","c":"NE","r207":11149,"r407":19510,"r1109":28385},{"d":"Kohima","s":"Nagaland","c":"NE","r207":13936,"r407":24232,"r1109":34888},{"d":"Mokokchung","s":"Nagaland","c":"NE","r207":17130,"r407":29786,"r1109":42340},{"d":"MON","s":"Nagaland","c":"NE","r207":15968,"r407":27766,"r1109":39630},{"d":"Agartala","s":"Tripura","c":"NE","r207":16561,"r407":28981,"r1109":38641},{"d":"North District","s":"Tripura","c":"NE","r207":14308,"r407":25038,"r1109":33384},{"d":"South District","s":"Tripura","c":"NE","r207":20439,"r407":35769,"r1109":47692},{"d":"West District","s":"Tripura","c":"NE","r207":17629,"r407":30851,"r1109":41134},{"d":"Khipri/Pungro","s":"Nagaland","c":"NE","r207":36732,"r407":60654,"r1109":88914},{"d":"Lohit","s":"Arunachal Pradesh","c":"NE","r207":18726,"r407":29168,"r1109":38118},{"d":"Changlag","s":"Arunachal Pradesh","c":"NE","r207":20156,"r407":27701,"r1109":36751},{"d":"Paren","s":"Nagaland","c":"NE","r207":22106,"r407":30340,"r1109":47421},{"d":"Serchhip","s":"Mizoram","c":"NE","r207":21467,"r407":37622,"r1109":59276},{"d":"Deomali/DOIDMI","s":"Arunachal Pradesh","c":"NE","r207":22836,"r407":28247,"r1109":35038},{"d":"Tawang","s":"Arunachal Pradesh","c":"NE","r207":27860,"r407":31355,"r1109":35566},{"d":"Upto Imphal via Ziribam","s":"Manipur","c":"NE","r207":38412,"r407":62575,"r1109":84250},{"d":"Beyond Imphal via Ziribam","s":"Manipur","c":"NE","r207":40941,"r407":62576,"r1109":88824},{"d":"Majuli","s":"Assam","c":"AS","r207":13175,"r407":23057,"r1109":30742},{"d":"Halflong","s":"Assam","c":"AS","r207":9873,"r407":14912,"r1109":19387},{"d":"Sarupathar","s":"Assam","c":"AS","r207":8687,"r407":14774,"r1109":18854},{"d":"Sonari","s":"Assam","c":"AS","r207":10714,"r407":18870,"r1109":24261},{"d":"Khatkhati","s":"Assam","c":"AS","r207":7905,"r407":12494,"r1109":15954},{"d":"East Garo Hill","s":"Meghalaya","c":"NE","r207":7709,"r407":13491,"r1109":17988},{"d":"longling","s":"Nagaland","c":"NE","r207":23048,"r407":29868,"r1109":40557},{"d":"Phek","s":"Nagaland","c":"NE","r207":16259,"r407":28453,"r1109":40308},{"d":"Wokha","s":"Nagaland","c":"NE","r207":14865,"r407":26014,"r1109":37056},{"d":"Zunheboto","s":"Nagaland","c":"NE","r207":20435,"r407":35609,"r1109":44070},{"d":"Dima Hasao","s":"Assam","c":"AS","r207":11601,"r407":20303,"r1109":27070},{"d":"West Kameng","s":"Arunachal Pradesh","c":"NE","r207":13948,"r407":20405,"r1109":27130},{"d":"Papumpare","s":"Arunachal Pradesh","c":"NE","r207":11125,"r407":18569,"r1109":24388},{"d":"East Siang","s":"Arunachal Pradesh","c":"NE","r207":19984,"r407":27236,"r1109":36615},{"d":"Anjaw","s":"Arunachal Pradesh","c":"NE","r207":18892,"r407":32278,"r1109":43036},{"d":"Kurungkumey","s":"Arunachal Pradesh","c":"NE","r207":30077,"r407":35608,"r1109":56811},{"d":"Dibang Valley","s":"Arunachal Pradesh","c":"NE","r207":26735,"r407":34456,"r1109":47362},{"d":"East Kameng","s":"Arunachal Pradesh","c":"NE","r207":13774,"r407":23817,"r1109":29912},{"d":"Lower Dibang Valley","s":"Arunachal Pradesh","c":"NE","r207":22817,"r407":35032,"r1109":39526},{"d":"Lower Subansiri","s":"Arunachal Pradesh","c":"NE","r207":14164,"r407":21636,"r1109":26898},{"d":"Tirap","s":"Arunachal Pradesh","c":"NE","r207":17285,"r407":22817,"r1109":27772},{"d":"Upper Dibang Valley","s":"Arunachal Pradesh","c":"NE","r207":28348,"r407":37797,"r1109":44020},{"d":"Upper Siang","s":"Arunachal Pradesh","c":"NE","r207":28348,"r407":37797,"r1109":44020},{"d":"Upper Subansiri","s":"Arunachal Pradesh","c":"NE","r207":25582,"r407":33418,"r1109":39526},{"d":"West Siang","s":"Arunachal Pradesh","c":"NE","r207":19475,"r407":25006,"r1109":35608},{"d":"Namsai","s":"Arunachal Pradesh","c":"NE","r207":21203,"r407":30653,"r1109":39526},{"d":"North Lakhimpur","s":"Assam","c":"AS","r207":11391,"r407":20050,"r1109":26384},{"d":"South Salmara","s":"Assam","c":"AS","r207":7719,"r407":10523,"r1109":16754},{"d":"Unokoti District","s":"Tripura","c":"NE","r207":22817,"r407":37336,"r1109":44020},{"d":"Dhalai District","s":"Tripura","c":"NE","r207":22817,"r407":37336,"r1109":44020},{"d":"Khowai","s":"Tripura","c":"NE","r207":23393,"r407":38950,"r1109":47362},{"d":"Sipahijala","s":"Tripura","c":"NE","r207":20627,"r407":36184,"r1109":44481},{"d":"Gomati","s":"Tripura","c":"NE","r207":23393,"r407":38950,"r1109":46786},{"d":"Tobu","s":"Nagaland","c":"NE","r207":19164,"r407":33538,"r1109":47566},{"d":"Pungro","s":"Nagaland","c":"NE","r207":41715,"r407":53470,"r1109":69142}];

        const STATUS_LABELS = [
            "Booked",
            "Dispatched from Guwahati",
            "In Transit",
            "Out for Delivery",
            "Delivered"
        ];
        const MULTI_POINT_RATE = 3000;

        const VEHICLE_NAMES = {
            "207-Type": "TATA Yodha 207 2.0 (207-Type)",
            "407-Type": "TATA 712 LPT (407-Type)",
            "1109-Type": "TATA 1109 Heavy FTL (1109-Type)"
        };

        // Pre-seeded Demo Shipments
        const DEMO_SHIPMENTS = [
            {
                id: "ASTM-NE-88421",
                origin: "Guwahati, Assam",
                pickupAddress: "Beltola Industrial Hub, Guwahati",
                destination: "Imphal East",
                state: "Manipur",
                circle: "NE",
                vehicleType: "TATA 712 LPT (407-Type)",
                deliveryType: "Multi-Point (Same Route)",
                totalPoints: 3,
                extraPointLocations: ["Porompat Main Market, Imphal East", "Sawombung Warehouse, Imphal East"],
                baseFreight: 36826,
                multiPointCharge: 6000,
                insuranceFee: 552,
                totalFare: 43378,
                pickupDate: "2026-12-26",
                cargoDesc: "Medical & Pharma Supplies (FTL)",
                consignorName: "Brahmaputra MedTech",
                consignorPhone: "+91 98640 11223",
                consigneeName: "Imphal Health Distributors",
                consigneePhone: "+91 94360 88990",
                statusStep: 2,
                createdAt: Date.now() - 86400000
            },
            {
                id: "ASTM-NE-90214",
                origin: "Guwahati, Assam",
                pickupAddress: "Lokhra Transport Nagar, Guwahati",
                destination: "Agartala",
                state: "Tripura",
                circle: "NE",
                vehicleType: "TATA Yodha 207 2.0 (207-Type)",
                deliveryType: "Single Fixed Point",
                totalPoints: 1,
                extraPointLocations: [],
                baseFreight: 16561,
                multiPointCharge: 0,
                insuranceFee: 0,
                totalFare: 16561,
                pickupDate: "2026-12-25",
                cargoDesc: "Telecom Hardware & Cables (FTL)",
                consignorName: "NE Digital Infra Pvt Ltd",
                consignorPhone: "+91 98641 55667",
                consigneeName: "Tripura Net Solutions",
                consigneePhone: "+91 94361 22334",
                statusStep: 3,
                createdAt: Date.now() - 172800000
            }
        ];

        // App State
        let db = null;
        let auth = null;
        let currentUser = null;
        let appId = typeof __app_id !== 'undefined' ? __app_id : 'astm-transport-ne';
        const LOCAL_STORAGE_KEY = 'astm_transport_bookings_v1';
        let savedBookings = [];
        let totalDeliveryPoints = 2;
        let lastCreatedTrackingId = "";
        let lastConfirmedBooking = null;
        let quickBookDestObj = null;

        const fmtINR = (num) => `₹${Math.round(num || 0).toLocaleString('en-IN')}`;

        function loadLocalBookings() {
            try {
                const raw = localStorage.getItem(LOCAL_STORAGE_KEY);
                return raw ? JSON.parse(raw) : [];
            } catch {
                return [];
            }
        }

        function saveLocalBookings() {
            try {
                localStorage.setItem(LOCAL_STORAGE_KEY, JSON.stringify(savedBookings));
            } catch {
                // Ignore storage quota errors
            }
        }

        // ------------------------------------------
        // 2. UTILITIES & UI HELPERS
        // ------------------------------------------
        function setDefaultDate() {
            const input = document.getElementById('pickup-date');
            if (!input) return;
            const tomorrow = new Date();
            tomorrow.setDate(tomorrow.getDate() + 1);
            const yyyy = tomorrow.getFullYear();
            const mm = String(tomorrow.getMonth() + 1).padStart(2, '0');
            const dd = String(tomorrow.getDate()).padStart(2, '0');
            input.value = `${yyyy}-${mm}-${dd}`;
        }

        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            if (!container) return;
            const toast = document.createElement('div');
            const colors = {
                success: 'bg-emerald-600 text-white border-emerald-500',
                error: 'bg-red-600 text-white border-red-500',
                info: 'bg-brand-charcoal text-white border-slate-700'
            };
            toast.className = `pointer-events-auto px-4 py-3 rounded-2xl border shadow-xl text-xs sm:text-sm font-bold flex items-center justify-between gap-3 transition-all ${colors[type] || colors.info}`;
            toast.innerHTML = `<span>${message}</span>`;
            container.appendChild(toast);
            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }

        window.toggleMobileMenu = function() {
            document.getElementById('mobile-menu').classList.toggle('hidden');
        };

        // ------------------------------------------
        // 3. FIREBASE INITIALIZATION
        // ------------------------------------------
        async function initFirebase() {
            try {
                if (typeof __firebase_config !== 'undefined' && __firebase_config) {
                    const firebaseConfig = JSON.parse(__firebase_config);
                    const app = initializeApp(firebaseConfig);
                    db = getFirestore(app);
                    auth = getAuth(app);

                    if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                        const cred = await signInWithCustomToken(auth, __initial_auth_token);
                        currentUser = cred.user;
                    } else {
                        const cred = await signInAnonymously(auth);
                        currentUser = cred.user;
                    }

                    const bookingsRef = collection(db, 'artifacts', appId, 'public', 'data', 'bookings');
                    onSnapshot(bookingsRef, (snapshot) => {
                        const list = [];
                        snapshot.forEach((docSnap) => list.push({ id: docSnap.id, ...docSnap.data() }));
                        list.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
                        savedBookings = list;
                        window.updateBookingsUI();
                    }, (err) => {
                        console.error("Firestore onSnapshot error:", err);
                    });
                } else {
                    savedBookings = loadLocalBookings();
                    window.updateBookingsUI();
                }
            } catch (err) {
                console.warn("Firebase fallback mode:", err.message);
                savedBookings = loadLocalBookings();
                window.updateBookingsUI();
            }
        }

        function getAllShipments() {
            const ids = new Set(savedBookings.map(b => b.id));
            const combined = [...savedBookings];
            for (const demo of DEMO_SHIPMENTS) {
                if (!ids.has(demo.id)) combined.push(demo);
            }
            return combined;
        }

        // ------------------------------------------
        // 4. BOOKING ENGINE: DESTINATION & VEHICLE
        // ------------------------------------------
        window.onStateChange = function() {
            document.getElementById('dest-search-filter').value = "";
            populateDestinationDropdown();
            window.onDestinationChange();
        };

        window.filterDestinationDropdown = function() {
            populateDestinationDropdown();
            window.onDestinationChange();
        };

        function populateDestinationDropdown(preselectDest = null) {
            const stateVal = document.getElementById('dest-state').value;
            const searchVal = document.getElementById('dest-search-filter').value.trim().toLowerCase();
            const selectEl = document.getElementById('dest-city');

            const filtered = RATE_LIST.filter(item => {
                const matchState = stateVal === "ALL" || item.s === stateVal;
                const matchSearch = !searchVal || item.d.toLowerCase().includes(searchVal) || item.s.toLowerCase().includes(searchVal);
                return matchState && matchSearch;
            });

            if (filtered.length === 0) {
                selectEl.innerHTML = `<option value="">No matching destination found</option>`;
                return;
            }

            selectEl.innerHTML = filtered.map(item =>
                `<option value="${item.d}|${item.s}">${item.d} (${item.s} - ${item.c})</option>`
            ).join('');

            if (preselectDest) {
                selectEl.value = preselectDest;
            }
        }

        function getSelectedDestinationObj() {
            const val = document.getElementById('dest-city').value;
            if (!val) return RATE_LIST[0];
            const [d, s] = val.split('|');
            return RATE_LIST.find(item => item.d === d && item.s === s) || RATE_LIST[0];
        }

        window.onDestinationChange = function() {
            const dest = getSelectedDestinationObj();
            const badge = document.getElementById('dest-circle-badge');
            badge.textContent = `Circle: ${dest.c}`;
            badge.className = dest.c === 'AS'
                ? 'px-2.5 py-1 rounded-full text-[11px] font-bold bg-blue-100 text-brand-blue'
                : 'px-2.5 py-1 rounded-full text-[11px] font-bold bg-amber-100 text-amber-800';

            document.getElementById('card-rate-207').textContent = fmtINR(dest.r207);
            document.getElementById('card-rate-407').textContent = fmtINR(dest.r407);
            document.getElementById('card-rate-1109').textContent = fmtINR(dest.r1109);

            window.updateFareSummary();
        };

        window.onVehicleChange = function() {
            const selected = document.querySelector('input[name="vehicle-type"]:checked').value;
            document.querySelectorAll('.vehicle-card').forEach(card => {
                if (card.dataset.vehicle === selected) {
                    card.classList.add('border-brand-blue', 'bg-blue-50/40', 'ring-2', 'ring-brand-blue/20');
                    card.classList.remove('border-slate-200', 'bg-white');
                } else {
                    card.classList.remove('border-brand-blue', 'bg-blue-50/40', 'ring-2', 'ring-brand-blue/20');
                    card.classList.add('border-slate-200', 'bg-white');
                }
            });
            window.updateFareSummary();
        };

        // ------------------------------------------
        // 5. MULTI-POINT DELIVERY PRICING
        // ------------------------------------------
        window.onDeliveryTypeChange = function() {
            const type = document.querySelector('input[name="delivery-type"]:checked').value;
            const singleCard = document.getElementById('card-single-point');
            const multiCard = document.getElementById('card-multi-point');
            const panel = document.getElementById('multi-point-panel');

            if (type.startsWith('Multi-Point')) {
                panel.classList.remove('hidden');
                multiCard.classList.add('border-brand-blue', 'bg-blue-50/40');
                multiCard.classList.remove('border-slate-200', 'bg-white');
                singleCard.classList.remove('border-brand-blue', 'bg-blue-50/40');
                singleCard.classList.add('border-slate-200', 'bg-white');
                renderExtraPointInputs();
            } else {
                panel.classList.add('hidden');
                singleCard.classList.add('border-brand-blue', 'bg-blue-50/40');
                singleCard.classList.remove('border-slate-200', 'bg-white');
                multiCard.classList.remove('border-brand-blue', 'bg-blue-50/40');
                multiCard.classList.add('border-slate-200', 'bg-white');
            }
            window.updateFareSummary();
        };

        window.adjustDeliveryPoints = function(delta) {
            totalDeliveryPoints = Math.min(10, Math.max(2, totalDeliveryPoints + delta));
            document.getElementById('total-points-display').textContent = totalDeliveryPoints;
            renderExtraPointInputs();
            window.updateFareSummary();
        };

        function renderExtraPointInputs() {
            const extraCount = totalDeliveryPoints - 1;
            const charge = extraCount * MULTI_POINT_RATE;
            document.getElementById('multi-point-formula').textContent = `${extraCount} Extra Point${extraCount > 1 ? 's' : ''} × ₹3,000`;
            document.getElementById('multi-point-subtotal').textContent = `+${fmtINR(charge)}`;

            const container = document.getElementById('extra-points-inputs');
            const existingVals = Array.from(container.querySelectorAll('input')).map(i => i.value);
            let html = '';
            for (let i = 2; i <= totalDeliveryPoints; i++) {
                const val = existingVals[i - 2] || '';
                html += `
                    <div>
                        <label class="block text-xs font-semibold text-slate-700 mb-1">Same-Route Delivery Point ${i} Address *</label>
                        <input type="text" class="extra-point-input w-full px-3.5 py-2.5 rounded-xl bg-white border border-amber-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-blue" placeholder="Enter en-route drop location ${i}..." value="${val.replace(/"/g, '&quot;')}" required>
                    </div>
                `;
            }
            container.innerHTML = html;
        }

        // ------------------------------------------
        // 6. LIVE FARE SUMMARY CALCULATION
        // ------------------------------------------
        window.updateFareSummary = function() {
            const dest = getSelectedDestinationObj();
            const vehicle = document.querySelector('input[name="vehicle-type"]:checked').value;
            const deliveryType = document.querySelector('input[name="delivery-type"]:checked').value;
            const hasInsurance = document.getElementById('transit-insurance').checked;

            let baseFreight = dest.r407;
            if (vehicle === '207-Type') baseFreight = dest.r207;
            else if (vehicle === '1109-Type') baseFreight = dest.r1109;

            const isMulti = deliveryType.startsWith('Multi-Point');
            const extraPoints = isMulti ? (totalDeliveryPoints - 1) : 0;
            const multiPointCharge = extraPoints * MULTI_POINT_RATE;
            const insuranceFee = hasInsurance ? Math.round(baseFreight * 0.015) : 0;
            const grandTotal = baseFreight + multiPointCharge + insuranceFee;

            document.getElementById('sum-route').textContent = `Guwahati → ${dest.d}, ${dest.s} (${dest.c})`;
            document.getElementById('sum-vehicle').textContent = VEHICLE_NAMES[vehicle] || vehicle;
            document.getElementById('sum-base').textContent = fmtINR(baseFreight);

            const delEl = document.getElementById('sum-delivery');
            if (isMulti) {
                delEl.textContent = `Multi-Point Same Route (${totalDeliveryPoints} Pts: +${fmtINR(multiPointCharge)})`;
                delEl.className = 'font-semibold text-right text-brand-amberLight text-xs';
            } else {
                delEl.textContent = 'Single Fixed Point (₹0)';
                delEl.className = 'font-semibold text-right text-emerald-400';
            }

            const insRow = document.getElementById('sum-insurance-row');
            if (hasInsurance) {
                insRow.classList.remove('hidden');
                document.getElementById('sum-insurance').textContent = fmtINR(insuranceFee);
            } else {
                insRow.classList.add('hidden');
            }

            document.getElementById('sum-total').textContent = fmtINR(grandTotal);

            return { dest, vehicle, deliveryType, isMulti, extraPoints, baseFreight, multiPointCharge, insuranceFee, grandTotal };
        };

        // ------------------------------------------
        // 7. SUBMIT, INSTANT 1-CLICK & WHATSAPP BOOKING
        // ------------------------------------------
        async function persistAndConfirmBooking(bookingData) {
            if (db && currentUser) {
                const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'bookings', bookingData.id);
                await setDoc(docRef, bookingData);
            } else {
                savedBookings.unshift(bookingData);
                saveLocalBookings();
                window.updateBookingsUI();
            }
            lastCreatedTrackingId = bookingData.id;
            lastConfirmedBooking = bookingData;
            showConfirmationModal(bookingData);
            showToast(`Booking ${bookingData.id} confirmed!`, 'success');
        }

        window.handleBookingSubmit = async function(e) {
            e.preventDefault();
            const calc = window.updateFareSummary();
            if (calc.isMulti && !document.getElementById('same-route-confirm').checked) {
                return showToast("Please confirm all extra delivery points are along the same/similar route.", "error");
            }

            const btn = document.getElementById('submit-booking-btn');
            btn.disabled = true;
            btn.innerHTML = `<span>Processing...</span>`;

            const trackingId = `ASTM-NE-${Math.floor(1000 + Math.random() * 9000)}`;
            const extraPointLocations = calc.isMulti
                ? Array.from(document.querySelectorAll('.extra-point-input')).map(i => i.value.trim()).filter(Boolean)
                : [];

            const bookingData = {
                id: trackingId,
                origin: "Guwahati, Assam",
                pickupAddress: document.getElementById('pickup-address').value.trim() || "Guwahati Hub",
                destination: calc.dest.d,
                state: calc.dest.s,
                circle: calc.dest.c,
                vehicleType: VEHICLE_NAMES[calc.vehicle] || calc.vehicle,
                deliveryType: calc.deliveryType,
                totalPoints: calc.isMulti ? totalDeliveryPoints : 1,
                extraPointLocations,
                baseFreight: calc.baseFreight,
                multiPointCharge: calc.multiPointCharge,
                insuranceFee: calc.insuranceFee,
                totalFare: calc.grandTotal,
                pickupDate: document.getElementById('pickup-date').value,
                cargoDesc: document.getElementById('cargo-desc').value.trim() || "Full Truck Load (FTL)",
                consignorName: document.getElementById('consignor-name').value.trim() || "Direct Customer",
                consignorPhone: document.getElementById('consignor-phone').value.trim(),
                consigneeName: document.getElementById('consignee-name').value.trim() || "Destination Receiver",
                consigneePhone: document.getElementById('consignee-phone').value.trim() || "-",
                statusStep: 0,
                createdAt: Date.now()
            };

            try {
                await persistAndConfirmBooking(bookingData);
                document.getElementById('booking-form').reset();
                setDefaultDate();
                document.getElementById('dest-state').value = 'ALL';
                populateDestinationDropdown();
                window.onDeliveryTypeChange();
                window.onDestinationChange();
            } catch (err) {
                console.error("Booking save error:", err);
                showToast("Could not save booking. Please try again.", "error");
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i data-lucide="check-circle-2" class="w-4 h-4"></i> <span>Submit Full Booking Form</span>`;
                lucide.createIcons();
            }
        };

        window.handleInstantOneClickBook = async function() {
            const calc = window.updateFareSummary();
            if (calc.isMulti && !document.getElementById('same-route-confirm').checked) {
                return showToast("Please tick the Same-Route confirmation checkbox for Multi-Point delivery.", "error");
            }

            const phone = document.getElementById('consignor-phone').value.trim();
            if (!phone) {
                openQuickBookModal(calc.dest, calc.vehicle);
                return;
            }

            const trackingId = `ASTM-NE-${Math.floor(1000 + Math.random() * 9000)}`;
            const extraPointLocations = calc.isMulti
                ? Array.from(document.querySelectorAll('.extra-point-input')).map(i => i.value.trim()).filter(Boolean)
                : [];

            const bookingData = {
                id: trackingId,
                origin: "Guwahati, Assam",
                pickupAddress: document.getElementById('pickup-address').value.trim() || "Guwahati Hub (Instant FTL)",
                destination: calc.dest.d,
                state: calc.dest.s,
                circle: calc.dest.c,
                vehicleType: VEHICLE_NAMES[calc.vehicle] || calc.vehicle,
                deliveryType: calc.deliveryType,
                totalPoints: calc.isMulti ? totalDeliveryPoints : 1,
                extraPointLocations,
                baseFreight: calc.baseFreight,
                multiPointCharge: calc.multiPointCharge,
                insuranceFee: calc.insuranceFee,
                totalFare: calc.grandTotal,
                pickupDate: document.getElementById('pickup-date').value,
                cargoDesc: document.getElementById('cargo-desc').value.trim() || "Full Truck Load (FTL)",
                consignorName: document.getElementById('consignor-name').value.trim() || "Instant 1-Click Customer",
                consignorPhone: phone,
                consigneeName: document.getElementById('consignee-name').value.trim() || "To Be Confirmed",
                consigneePhone: document.getElementById('consignee-phone').value.trim() || phone,
                statusStep: 0,
                createdAt: Date.now()
            };

            await persistAndConfirmBooking(bookingData);
        };

        window.bookViaWhatsApp = function() {
            const calc = window.updateFareSummary();
            const name = document.getElementById('consignor-name').value.trim() || "Customer";
            const phone = document.getElementById('consignor-phone').value.trim() || "Not provided";
            const pickupDate = document.getElementById('pickup-date').value;
            const extraLocs = calc.isMulti
                ? Array.from(document.querySelectorAll('.extra-point-input')).map((i, idx) => `Point ${idx + 2}: ${i.value.trim() || 'TBD'}`).join(', ')
                : '';

            const msg = [
                `*ASTM TRANSPORT - FULL TRUCK (FTL) BOOKING*`,
                `Origin: Guwahati, Assam`,
                `Destination: ${calc.dest.d}, ${calc.dest.s} (${calc.dest.c})`,
                `Vehicle: ${VEHICLE_NAMES[calc.vehicle] || calc.vehicle}`,
                `Load Type: Full Truck Load (FTL) Only`,
                `Delivery Type: ${calc.deliveryType}${calc.isMulti ? ` (${totalDeliveryPoints} Points | ${extraLocs})` : ''}`,
                `Pickup Date: ${pickupDate}`,
                `Estimated Fare: ${fmtINR(calc.grandTotal)}`,
                `Customer: ${name} (${phone})`
            ].join('\n');

            window.open(`https://wa.me/917399877564?text=${encodeURIComponent(msg)}`, '_blank', 'noopener,noreferrer');
        };

        window.sendConfirmedWhatsApp = function() {
            if (!lastConfirmedBooking) return;
            const b = lastConfirmedBooking;
            const msg = [
                `*ASTM TRANSPORT - BOOKING CONFIRMED*`,
                `Booking ID: ${b.id}`,
                `Route: Guwahati → ${b.destination}, ${b.state} (${b.circle})`,
                `Vehicle: ${b.vehicleType} (Full Truck FTL)`,
                `Delivery: ${b.deliveryType} (${b.totalPoints} Pt${b.totalPoints > 1 ? 's' : ''})`,
                `Total Fare: ${fmtINR(b.totalFare)}`,
                `Customer Phone: ${b.consignorPhone}`
            ].join('\n');
            window.open(`https://wa.me/917399877564?text=${encodeURIComponent(msg)}`, '_blank', 'noopener,noreferrer');
        };

        // Fast 1-Click Quick Book Popup
        function openQuickBookModal(destObj, preVehicle = '407-Type') {
            quickBookDestObj = destObj;
            document.getElementById('qb-route-title').textContent = `Guwahati → ${destObj.d}, ${destObj.s}`;
            document.getElementById('qb-vehicle').value = preVehicle;
            document.getElementById('qb-phone').value = document.getElementById('consignor-phone').value.trim();
            window.updateQuickBookFare();
            const modal = document.getElementById('quick-book-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            setTimeout(() => document.getElementById('qb-phone').focus(), 100);
        }

        window.closeQuickBookModal = function() {
            const modal = document.getElementById('quick-book-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        };

        window.updateQuickBookFare = function() {
            if (!quickBookDestObj) return;
            const v = document.getElementById('qb-vehicle').value;
            const fare = v === '207-Type' ? quickBookDestObj.r207 : v === '1109-Type' ? quickBookDestObj.r1109 : quickBookDestObj.r407;
            document.getElementById('qb-fare').textContent = fmtINR(fare);
        };

        window.confirmQuickBook = async function() {
            const phone = document.getElementById('qb-phone').value.trim();
            if (!phone) return showToast("Please enter your mobile number to confirm.", "error");
            const v = document.getElementById('qb-vehicle').value;
            const fare = v === '207-Type' ? quickBookDestObj.r207 : v === '1109-Type' ? quickBookDestObj.r1109 : quickBookDestObj.r407;
            const trackingId = `ASTM-NE-${Math.floor(1000 + Math.random() * 9000)}`;

            const bookingData = {
                id: trackingId,
                origin: "Guwahati, Assam",
                pickupAddress: "Guwahati Hub (1-Click FTL)",
                destination: quickBookDestObj.d,
                state: quickBookDestObj.s,
                circle: quickBookDestObj.c,
                vehicleType: VEHICLE_NAMES[v] || v,
                deliveryType: "Single Fixed Point",
                totalPoints: 1,
                extraPointLocations: [],
                baseFreight: fare,
                multiPointCharge: 0,
                insuranceFee: 0,
                totalFare: fare,
                pickupDate: document.getElementById('pickup-date').value,
                cargoDesc: "Full Truck Load (FTL)",
                consignorName: "1-Click Customer",
                consignorPhone: phone,
                consigneeName: "Destination Receiver",
                consigneePhone: phone,
                statusStep: 0,
                createdAt: Date.now()
            };

            window.closeQuickBookModal();
            await persistAndConfirmBooking(bookingData);
        };

        // ------------------------------------------
        // 8. OFFICIAL RATE LOOKUP (DROPDOWN LIST)
        // ------------------------------------------
        function populateRateLookupDropdown() {
            const stateVal = document.getElementById('rate-lookup-state').value;
            const selectEl = document.getElementById('rate-lookup-dest');
            const filtered = RATE_LIST.filter(item => stateVal === "All" || item.s === stateVal);

            selectEl.innerHTML = filtered.map(item =>
                `<option value="${item.d}|${item.s}">${item.d} — ${item.s} (${item.c})</option>`
            ).join('');
        }

        function getRateLookupObj() {
            const val = document.getElementById('rate-lookup-dest').value;
            if (!val) return RATE_LIST[0];
            const [d, s] = val.split('|');
            return RATE_LIST.find(item => item.d === d && item.s === s) || RATE_LIST[0];
        }

        window.onRateLookupStateChange = function() {
            populateRateLookupDropdown();
            window.onRateLookupDestChange();
        };

        window.onRateLookupDestChange = function() {
            const item = getRateLookupObj();
            document.getElementById('rate-lookup-route-title').textContent = `Guwahati → ${item.d}, ${item.s}`;
            const badge = document.getElementById('rate-lookup-circle');
            badge.textContent = `Circle: ${item.c}`;
            badge.className = item.c === 'AS'
                ? 'px-3 py-1 rounded-full text-xs font-bold bg-blue-100 text-brand-blue'
                : 'px-3 py-1 rounded-full text-xs font-bold bg-amber-100 text-amber-800';

            document.getElementById('rate-lookup-207').textContent = fmtINR(item.r207);
            document.getElementById('rate-lookup-407').textContent = fmtINR(item.r407);
            document.getElementById('rate-lookup-1109').textContent = fmtINR(item.r1109);
        };

        window.quickBookFromLookup = function() {
            const item = getRateLookupObj();
            if (item) openQuickBookModal(item, '407-Type');
        };

        window.bookFromLookup = function() {
            const item = getRateLookupObj();
            if (!item) return;
            document.getElementById('dest-state').value = item.s;
            document.getElementById('dest-search-filter').value = "";
            populateDestinationDropdown(`${item.d}|${item.s}`);
            window.onDestinationChange();
            document.getElementById('booking').scrollIntoView({ behavior: 'smooth' });
            showToast(`Selected Guwahati → ${item.d}, ${item.s}`, 'info');
        };

        window.selectFleetVehicle = function(vehicleType) {
            const radio = document.querySelector(`input[name="vehicle-type"][value="${vehicleType}"]`);
            if (radio) {
                radio.checked = true;
                window.onVehicleChange();
            }
            document.getElementById('booking').scrollIntoView({ behavior: 'smooth' });
            showToast(`Selected ${VEHICLE_NAMES[vehicleType] || vehicleType}`, 'info');
        };

        // ------------------------------------------
        // 9. RECEIPT MODAL & COPY
        // ------------------------------------------
        function showConfirmationModal(data) {
            const isMulti = (data.deliveryType || '').startsWith('Multi-Point');
            document.getElementById('modal-tracking-id').textContent = data.id;
            document.getElementById('modal-route').textContent = `Guwahati → ${data.destination}, ${data.state} (${data.circle})`;
            document.getElementById('modal-vehicle').textContent = data.vehicleType;
            document.getElementById('modal-delivery').textContent = isMulti
                ? `Multi-Point Same Route (${data.totalPoints} Points)`
                : 'Single Fixed Point (1 Point)';

            const extraRow = document.getElementById('modal-extra-points-row');
            if (isMulti && data.extraPointLocations?.length) {
                extraRow.classList.remove('hidden');
                extraRow.innerHTML = `<strong>Additional Same-Route Drop Points:</strong><ul class="list-disc pl-4 mt-1">${data.extraPointLocations.map((loc, idx) => `<li>Point ${idx + 2}: ${loc}</li>`).join('')}</ul>`;
            } else {
                extraRow.classList.add('hidden');
            }

            document.getElementById('modal-base').textContent = fmtINR(data.baseFreight);
            document.getElementById('modal-mp-charge').textContent = fmtINR(data.multiPointCharge);
            document.getElementById('modal-insurance').textContent = fmtINR(data.insuranceFee);
            document.getElementById('modal-parties').textContent = `${data.consignorName} → ${data.consigneeName}`;
            document.getElementById('modal-total').textContent = fmtINR(data.totalFare);

            const modal = document.getElementById('confirmation-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        window.closeConfirmationModal = function() {
            const modal = document.getElementById('confirmation-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        };

        window.copyTrackingId = function() {
            const idText = document.getElementById('modal-tracking-id').textContent;
            const tempInput = document.createElement('input');
            tempInput.value = idText;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);
            showToast(`Copied ${idText} to clipboard!`, 'success');
        };

        window.trackFromModal = function() {
            window.closeConfirmationModal();
            window.quickDemoTrack(lastCreatedTrackingId);
        };

        // ------------------------------------------
        // 10. LIVE TRACKING & DISPATCH PORTAL
        // ------------------------------------------
        window.handleHeroTrack = function(e) {
            e.preventDefault();
            const val = document.getElementById('hero-track-input').value.trim();
            if (!val) return showToast("Please enter a Tracking ID.", "error");
            window.quickDemoTrack(val);
        };

        window.quickDemoTrack = function(id) {
            document.getElementById('tracking-search-input').value = id;
            renderTrackingResult(id);
            document.getElementById('tracking').scrollIntoView({ behavior: 'smooth' });
        };

        window.handleTrackingSearch = function(e) {
            e.preventDefault();
            const val = document.getElementById('tracking-search-input').value.trim();
            if (!val) return showToast("Enter a valid Tracking ID.", "error");
            renderTrackingResult(val);
        };

        function renderTrackingResult(queryId) {
            const normalized = queryId.trim().toUpperCase();
            const shipment = getAllShipments().find(s => s.id.toUpperCase() === normalized);
            const card = document.getElementById('tracking-result-card');
            const notFound = document.getElementById('tracking-not-found');

            if (!shipment) {
                card.classList.add('hidden');
                notFound.classList.remove('hidden');
                return;
            }

            notFound.classList.add('hidden');
            card.classList.remove('hidden');

            const isMulti = (shipment.deliveryType || '').startsWith('Multi-Point');
            document.getElementById('track-id-display').textContent = shipment.id;
            document.getElementById('track-status-badge').textContent = STATUS_LABELS[shipment.statusStep] || "Booked";
            document.getElementById('track-delivery-badge').textContent = isMulti
                ? `Multi-Point (${shipment.totalPoints} Pts)`
                : "Single Fixed Point";
            document.getElementById('track-route-display').textContent = `Guwahati → ${shipment.destination}, ${shipment.state} (${shipment.circle})`;
            document.getElementById('track-vehicle-display').textContent = shipment.vehicleType;
            document.getElementById('track-fare-display').textContent = fmtINR(shipment.totalFare);
            document.getElementById('track-date-display').textContent = shipment.pickupDate || "-";
            document.getElementById('track-consignor-display').textContent = `${shipment.consignorName} (${shipment.consignorPhone})`;
            document.getElementById('track-consignee-display').textContent = `${shipment.consigneeName} (${shipment.consigneePhone})`;

            const extraBox = document.getElementById('track-extra-points-box');
            if (isMulti && shipment.extraPointLocations?.length) {
                extraBox.classList.remove('hidden');
                extraBox.innerHTML = `<strong>En-Route Multi-Point Drops (+${fmtINR(shipment.multiPointCharge)}):</strong><ul class="list-disc pl-4 mt-1">${shipment.extraPointLocations.map((loc, i) => `<li>Point ${i + 2}: ${loc}</li>`).join('')}</ul>`;
            } else {
                extraBox.classList.add('hidden');
            }

            const timeline = document.getElementById('tracking-timeline');
            timeline.innerHTML = STATUS_LABELS.map((label, idx) => {
                const done = idx <= (shipment.statusStep || 0);
                const current = idx === (shipment.statusStep || 0);
                return `
                    <div class="flex md:flex-col items-center gap-3 md:text-center">
                        <div class="w-9 h-9 rounded-full flex items-center justify-center font-extrabold text-xs shrink-0 ${
                            done ? 'bg-brand-blue text-white shadow-md' : 'bg-slate-200 text-slate-500'
                        } ${current ? 'ring-4 ring-brand-amber/40' : ''}">
                            ${idx + 1}
                        </div>
                        <div class="text-xs font-bold ${done ? 'text-brand-charcoal' : 'text-slate-400'}">${label}</div>
                    </div>
                `;
            }).join('');
        }

        window.openBookingsDrawer = function() {
            const drawer = document.getElementById('bookings-drawer');
            drawer.classList.remove('hidden');
            drawer.classList.add('flex');
            window.updateBookingsUI();
        };

        window.closeBookingsDrawer = function() {
            const drawer = document.getElementById('bookings-drawer');
            drawer.classList.add('hidden');
            drawer.classList.remove('flex');
        };

        window.updateBookingsUI = function() {
            const all = getAllShipments();
            const countEl = document.getElementById('nav-bookings-count');
            if (countEl) countEl.textContent = all.length;

            const filterVal = document.getElementById('dispatch-status-filter')?.value || 'ALL';
            const filtered = filterVal === 'ALL' ? all : all.filter(s => String(s.statusStep) === filterVal);

            const container = document.getElementById('bookings-list-container');
            if (!container) return;

            if (filtered.length === 0) {
                container.innerHTML = `<div class="text-center py-10 text-xs text-slate-500">No bookings match this status filter.</div>`;
                return;
            }

            container.innerHTML = filtered.map(b => `
                <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm space-y-3">
                    <div class="flex items-start justify-between gap-2">
                        <div>
                            <div class="flex items-center gap-2">
                                <span class="font-mono text-sm font-extrabold text-brand-blue">${b.id}</span>
                                <span class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-amber-100 text-amber-800">${b.deliveryType}</span>
                            </div>
                            <div class="text-xs font-bold text-slate-800 mt-1">Guwahati → ${b.destination}, ${b.state}</div>
                            <div class="text-[11px] text-slate-500">${b.vehicleType} • ${b.consignorPhone}</div>
                        </div>
                        <div class="text-right">
                            <div class="font-display font-extrabold text-brand-blue text-sm">${fmtINR(b.totalFare)}</div>
                            <div class="text-[10px] text-slate-400">${b.pickupDate || ''}</div>
                        </div>
                    </div>

                    <div class="flex items-center justify-between gap-2 pt-2 border-t border-slate-100">
                        <select onchange="updateShipmentStatus('${b.id}', this.value)" class="text-xs font-semibold bg-slate-50 border border-slate-300 rounded-lg px-2.5 py-1.5 focus:outline-none focus:ring-2 focus:ring-brand-blue">
                            ${STATUS_LABELS.map((lbl, idx) => `<option value="${idx}" ${idx === (b.statusStep || 0) ? 'selected' : ''}>${lbl}</option>`).join('')}
                        </select>
                        <button onclick="closeBookingsDrawer(); quickDemoTrack('${b.id}')" class="text-xs font-bold text-brand-blue hover:underline">Track →</button>
                    </div>
                </div>
            `).join('');
        };

        window.updateShipmentStatus = async function(id, newStepStr) {
            const step = parseInt(newStepStr, 10);
            try {
                const isDemo = DEMO_SHIPMENTS.some(d => d.id === id) && !savedBookings.some(b => b.id === id);
                if (db && currentUser && !isDemo) {
                    const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'bookings', id);
                    await updateDoc(docRef, { statusStep: step });
                } else {
                    const target = savedBookings.find(b => b.id === id) || DEMO_SHIPMENTS.find(d => d.id === id);
                    if (target) target.statusStep = step;
                    saveLocalBookings();
                    window.updateBookingsUI();
                }
                showToast(`Updated ${id} to "${STATUS_LABELS[step]}"`, 'success');
                const activeTrack = document.getElementById('tracking-search-input').value.trim().toUpperCase();
                if (activeTrack === id.toUpperCase()) {
                    renderTrackingResult(id);
                }
            } catch (err) {
                console.error("Status update error:", err);
                showToast("Failed to update status.", "error");
            }
        };

        // ------------------------------------------
        // 11. BOOT APPLICATION
        // ------------------------------------------
        setDefaultDate();
        populateDestinationDropdown();
        window.onDestinationChange();
        populateRateLookupDropdown();
        window.onRateLookupDestChange();
        initFirebase();
        lucide.createIcons();
    </script>
</body>
</html>
