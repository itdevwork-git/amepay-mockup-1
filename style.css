<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AME Pay | Institutional Capital Control</title>
    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;900&family=Playfair+Display:ital,wght@0,700;1,700&display=swap" rel="stylesheet">
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Alpine.js -->
    <script src="https://unpkg.com/alpinejs@3.x.x/dist/cdn.min.js"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Playfair Display', 'serif'],
                    },
                    colors: {
                        primary: '#5AC1C8',
                    }
                }
            }
        }
    </script>
    <style>
        [x-cloak] { display: none !important; }
        .hero-gradient {
            background: radial-gradient(circle at 10% 20%, rgba(90, 193, 200, 0.05) 0%, transparent 50%);
        }
        .selection-teal::selection {
            background: rgba(90, 193, 200, 0.2);
            color: #000;
        }
    </style>
</head>
<body class="bg-white text-black font-sans antialiased selection-teal" x-data="{ scrolled: false, mobileMenu: false }" @scroll.window="scrolled = (window.pageYOffset > 20)">

    <!-- Navigation -->
    <nav :class="scrolled ? 'bg-white/95 backdrop-blur-md border-b border-gray-100 py-4 shadow-sm' : 'bg-transparent py-6'"
         class="fixed top-0 w-full z-50 transition-all duration-500">
        <div class="max-w-7xl mx-auto px-6 md:px-12 flex justify-between items-center">
            <!-- Logo -->
            <div class="flex items-center gap-2.5 cursor-pointer group">
                <div class="w-7 h-7">
                    <svg viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg" class="w-full h-full">
                        <path d="M10 80L50 10L90 80H70L50 45L30 80H10Z" fill="#111827" />
                        <path d="M50 45L70 80H90C90 80 100 60 80 45L50 45Z" fill="#5AC1C8" />
                    </svg>
                </div>
                <span class="text-xl font-bold tracking-tighter text-black uppercase">amepay</span>
            </div>

            <!-- Desktop Nav -->
            <div class="hidden md:flex items-center gap-10">
                <a href="#infrastructure" class="text-sm uppercase tracking-widest text-gray-500 hover:text-black transition-colors font-semibold">Infrastructure</a>
                <a href="#solutions" class="text-sm uppercase tracking-widest text-gray-500 hover:text-black transition-colors font-semibold">Solutions</a>
                <a href="#institutional" class="text-sm uppercase tracking-widest text-gray-500 hover:text-black transition-colors font-semibold">Institutional</a>
                <div class="h-4 w-px bg-gray-200 mx-2"></div>
                <a href="#" class="text-sm font-semibold text-black">Sign In</a>
                <button class="bg-black text-white hover:bg-gray-900 border border-black px-6 py-2.5 rounded-sm font-medium transition-all duration-300 text-xs uppercase tracking-widest">
                    Open Account
                </button>
            </div>

            <!-- Mobile Toggle -->
            <button class="md:hidden p-2" @click="mobileMenu = !mobileMenu">
                <i x-show="!mobileMenu" data-lucide="menu"></i>
                <i x-show="mobileMenu" data-lucide="x"></i>
            </button>
        </div>

        <!-- Mobile Menu -->
        <div x-show="mobileMenu" x-cloak x-transition
             class="absolute top-full left-0 w-full bg-white border-b shadow-2xl p-8 flex flex-col gap-6 md:hidden">
            <a href="#infrastructure" @click="mobileMenu = false" class="font-semibold text-lg">Infrastructure</a>
            <a href="#solutions" @click="mobileMenu = false" class="font-semibold text-lg">Solutions</a>
            <a href="#institutional" @click="mobileMenu = false" class="font-semibold text-lg">Pricing</a>
            <button class="w-full bg-black text-white py-4 rounded-sm font-bold uppercase tracking-widest">Get Started</button>
        </div>
    </nav>

    <main>
        <!-- Hero Section -->
        <section class="pt-48 pb-32 px-6 md:px-12 lg:px-24 max-w-7xl mx-auto hero-gradient">
            <div class="max-w-4xl">
                <div class="inline-flex items-center gap-3 border-l-2 border-primary pl-4 py-1 mb-8">
                    <span class="text-xs uppercase tracking-[0.3em] font-bold text-gray-400">Official Payment Partner</span>
                </div>
                <h1 class="text-6xl md:text-8xl font-serif italic text-black leading-[1.1] mb-10 tracking-tight">
                    Next-Generation <br />
                    <span class="text-primary not-italic font-sans font-black uppercase">Capital Control.</span>
                </h1>
                <p class="text-xl md:text-2xl text-gray-500 mb-12 max-w-2xl leading-relaxed font-light">
                    A premium automation infrastructure for Australian enterprises. Optimize your liquidity, automate collections, and eliminate the friction of modern commerce.
                </p>
                <div class="flex flex-col sm:flex-row gap-5">
                    <button class="bg-black text-white hover:bg-gray-900 px-10 py-5 rounded-sm font-medium text-sm uppercase tracking-widest transition-all">
                        Establish Connection
                    </button>
                    <button class="border border-gray-300 text-black hover:bg-gray-50 px-10 py-5 rounded-sm font-medium text-sm uppercase tracking-widest transition-all">
                        Request Private Demo
                    </button>
                </div>
            </div>

            <div class="mt-24 grid grid-cols-2 md:grid-cols-4 gap-12 border-t border-gray-100 pt-12 grayscale">
                <div class="flex flex-col gap-2">
                    <span class="text-[10px] uppercase tracking-widest text-gray-400 font-bold">Volume Managed</span>
                    <span class="text-2xl font-light">$2.4B+ AUD</span>
                </div>
                <div class="flex flex-col gap-2">
                    <span class="text-[10px] uppercase tracking-widest text-gray-400 font-bold">Uptime Registry</span>
                    <span class="text-2xl font-light">99.999%</span>
                </div>
                <div class="flex flex-col gap-2">
                    <span class="text-[10px] uppercase tracking-widest text-gray-400 font-bold">Security Standard</span>
                    <span class="text-2xl font-light">Tier 1 PCI</span>
                </div>
                <div class="flex flex-col gap-2">
                    <span class="text-[10px] uppercase tracking-widest text-gray-400 font-bold">Global Reach</span>
                    <span class="text-2xl font-light">45 Countries</span>
                </div>
            </div>
        </section>

        <!-- Problem Section -->
        <div class="bg-[#0A0A0A] text-white py-32 overflow-hidden relative">
            <div class="absolute top-0 right-0 w-1/2 h-full bg-gradient-to-l from-primary/5 to-transparent"></div>
            <section class="px-6 md:px-12 lg:px-24 max-w-7xl mx-auto grid lg:grid-cols-2 gap-20 items-center">
                <div>
                    <h2 class="text-4xl md:text-5xl font-serif italic mb-8">
                        The high cost of <br />
                        <span class="not-italic font-sans font-bold uppercase text-primary">Manual Liquidity.</span>
                    </h2>
                    <p class="text-gray-400 text-lg mb-10 leading-relaxed font-light">Traditional payment processing is reactive. AME Pay transforms your accounts receivable from a burden into a strategic advantage.</p>
                    <div class="space-y-6">
                        <div class="border-l border-gray-800 pl-6">
                            <div class="flex justify-between items-end mb-2">
                                <span class="text-sm font-semibold uppercase tracking-widest text-gray-500">Cash Flow Unpredictability</span>
                                <span class="text-3xl font-light text-primary">34%</span>
                            </div>
                            <p class="text-sm text-gray-600 italic">Reduction in liquid capital due to late invoices.</p>
                        </div>
                        <div class="border-l border-gray-800 pl-6">
                            <div class="flex justify-between items-end mb-2">
                                <span class="text-sm font-semibold uppercase tracking-widest text-gray-500">Administrative Overload</span>
                                <span class="text-3xl font-light text-primary">12hrs</span>
                            </div>
                            <p class="text-sm text-gray-600 italic">Average weekly time spent on manual reconciliations.</p>
                        </div>
                    </div>
                </div>
                <div class="grid grid-cols-1 gap-4">
                    <div class="bg-gray-900/50 backdrop-blur-sm p-8 border border-white/5 rounded-sm">
                        <i data-lucide="clock" class="text-primary mb-4 w-8 h-8 font-light"></i>
                        <h3 class="text-xl font-bold mb-3 uppercase tracking-tighter">Legacy Latency</h3>
                        <p class="text-gray-500 font-light">Waiting for manual bank transfers stifles growth. We settle funds with institutional speed.</p>
                    </div>
                    <div class="bg-gray-900/50 backdrop-blur-sm p-8 border border-white/5 rounded-sm">
                        <i data-lucide="shield-check" class="text-primary mb-4 w-8 h-8 font-light"></i>
                        <h3 class="text-xl font-bold mb-3 uppercase tracking-tighter">Verification Gaps</h3>
                        <p class="text-gray-500 font-light">Protect your margins with bank-level encryption and automated compliance checks.</p>
                    </div>
                </div>
            </section>
        </div>

        <!-- Infrastructure Section -->
        <section id="infrastructure" class="py-32 px-6 md:px-12 lg:px-24 max-w-7xl mx-auto">
            <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-20 border-b border-gray-100 pb-12">
                <div class="max-w-xl">
                    <h2 class="text-sm uppercase tracking-[0.4em] font-black text-primary mb-4">Infrastructure</h2>
                    <h3 class="text-4xl md:text-5xl font-serif italic leading-tight">Designed for absolute <br />Capital Efficiency.</h3>
                </div>
                <p class="text-gray-500 max-w-xs text-sm leading-relaxed uppercase tracking-wider">Automating the entire lifecycle of a transaction, from initiation to final ledger reconciliation.</p>
            </div>
            
            <div class="grid md:grid-cols-3 gap-16">
                <div class="group">
                    <div class="text-black mb-8 group-hover:text-primary transition-colors duration-500">
                        <i data-lucide="zap" class="w-10 h-10"></i>
                    </div>
                    <h4 class="text-xl font-bold mb-4 uppercase tracking-tighter">Real-Time Settlement</h4>
                    <p class="text-gray-500 leading-relaxed font-light">Access your revenue faster with our direct clearing house connectivity.</p>
                </div>
                <div class="group">
                    <div class="text-black mb-8 group-hover:text-primary transition-colors duration-500">
                        <i data-lucide="refresh-ccw" class="w-10 h-10"></i>
                    </div>
                    <h4 class="text-xl font-bold mb-4 uppercase tracking-tighter">Algorithmic Retries</h4>
                    <p class="text-gray-500 leading-relaxed font-light">Recover failed payments using smart timing logic that respects customer cycles.</p>
                </div>
                <div class="group">
                    <div class="text-black mb-8 group-hover:text-primary transition-colors duration-500">
                        <i data-lucide="layers" class="w-10 h-10"></i>
                    </div>
                    <h4 class="text-xl font-bold mb-4 uppercase tracking-tighter">ERP Synchoronization</h4>
                    <p class="text-gray-500 leading-relaxed font-light">Native bi-directional data flow with Xero, MYOB, and enterprise ERP systems.</p>
                </div>
            </div>
        </section>

        <!-- Vertical Integration -->
        <div class="bg-gray-50 py-32 border-y border-gray-200">
            <section id="solutions" class="px-6 md:px-12 lg:px-24 max-w-7xl mx-auto">
                <div class="text-center mb-20">
                    <h2 class="text-sm uppercase tracking-[0.4em] font-black text-gray-400 mb-6">Vertical Integration</h2>
                    <h3 class="text-5xl font-serif italic leading-tight">Sector-Specific Solutions</h3>
                </div>
                <div class="grid lg:grid-cols-3 gap-1 border border-gray-200 bg-gray-200">
                    <div class="bg-white p-12 hover:bg-gray-50 transition-colors cursor-default">
                        <h4 class="text-2xl font-bold mb-6 uppercase tracking-tighter">Professional Services</h4>
                        <p class="text-gray-500 font-light mb-10 leading-relaxed">Law firms, accounting practices, and consultants requiring billable hour automation.</p>
                        <div class="flex items-center gap-2 text-primary font-bold text-xs uppercase tracking-widest">
                            <span>Zero-Touch Invoicing</span>
                            <i data-lucide="chevron-right" class="w-3.5 h-3.5"></i>
                        </div>
                    </div>
                    <div class="bg-white p-12 hover:bg-gray-50 transition-colors cursor-default">
                        <h4 class="text-2xl font-bold mb-6 uppercase tracking-tighter">SaaS Platforms</h4>
                        <p class="text-gray-500 font-light mb-10 leading-relaxed">Digital products needing complex recurring billing and global tax compliance.</p>
                        <div class="flex items-center gap-2 text-primary font-bold text-xs uppercase tracking-widest">
                            <span>Scale-Ready Billing</span>
                            <i data-lucide="chevron-right" class="w-3.5 h-3.5"></i>
                        </div>
                    </div>
                    <div class="bg-white p-12 hover:bg-gray-50 transition-colors cursor-default">
                        <h4 class="text-2xl font-bold mb-6 uppercase tracking-tighter">Commercial High-Volume</h4>
                        <p class="text-gray-500 font-light mb-10 leading-relaxed">Wholesalers and logistics firms handling thousands of line items daily.</p>
                        <div class="flex items-center gap-2 text-primary font-bold text-xs uppercase tracking-widest">
                            <span>Bulk Clearing House</span>
                            <i data-lucide="chevron-right" class="w-3.5 h-3.5"></i>
                        </div>
                    </div>
                </div>
            </section>
        </div>

        <!-- Institutional Pricing -->
        <section id="institutional" class="py-32 px-6 md:px-12 lg:px-24 max-w-7xl mx-auto">
            <div class="grid lg:grid-cols-2 gap-20 items-start">
                <div>
                    <h2 class="text-sm uppercase tracking-[0.4em] font-black text-primary mb-6">Commercial Terms</h2>
                    <h3 class="text-5xl font-serif italic mb-8 leading-tight">Aligned with your growth.</h3>
                    <p class="text-gray-500 text-lg leading-relaxed mb-12 font-light">We provide institutional rates for businesses that value precision and reliability. Our pricing is designed to scale downward as your volume increases.</p>
                    
                    <div class="space-y-8">
                        <div class="flex gap-6 items-start">
                            <i data-lucide="check-circle-2" class="text-primary mt-1 w-5 h-5"></i>
                            <div>
                                <h5 class="font-bold uppercase tracking-tight">Interchange-Plus Pricing</h5>
                                <p class="text-sm text-gray-500">Full transparency on every transaction fee.</p>
                            </div>
                        </div>
                        <div class="flex gap-6 items-start">
                            <i data-lucide="check-circle-2" class="text-primary mt-1 w-5 h-5"></i>
                            <div>
                                <h5 class="font-bold uppercase tracking-tight">Consolidated Reporting</h5>
                                <p class="text-sm text-gray-500">One dashboard for all global payment channels.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="bg-white border border-gray-200 p-12 rounded-sm shadow-2xl relative overflow-hidden">
                     <div class="absolute top-0 right-0 p-4">
                         <i data-lucide="globe" class="text-gray-50 w-10 h-10"></i>
                     </div>
                     <h4 class="text-xs uppercase tracking-[0.3em] font-bold text-gray-400 mb-2">Tier 1 Account</h4>
                     <div class="text-6xl font-black mb-8">1.2%<span class="text-lg font-light text-gray-400 italic"> fixed</span></div>
                     <hr class="mb-10" />
                     <ul class="space-y-5 mb-12">
                        <li class="flex justify-between items-center text-sm font-semibold uppercase tracking-widest border-b border-gray-50 pb-2">
                            <span class="text-gray-600">Instant Direct Debit</span>
                            <i data-lucide="check-circle-2" class="text-primary w-4 h-4"></i>
                        </li>
                        <li class="flex justify-between items-center text-sm font-semibold uppercase tracking-widest border-b border-gray-50 pb-2">
                            <span class="text-gray-600">Real-time Settlement</span>
                            <i data-lucide="check-circle-2" class="text-primary w-4 h-4"></i>
                        </li>
                        <li class="flex justify-between items-center text-sm font-semibold uppercase tracking-widest border-b border-gray-50 pb-2">
                            <span class="text-gray-600">Enterprise ERP Sync</span>
                            <i data-lucide="check-circle-2" class="text-primary w-4 h-4"></i>
                        </li>
                     </ul>
                     <button class="w-full bg-black text-white py-5 rounded-sm font-bold uppercase tracking-widest hover:bg-gray-900 transition-all">
                        Register Interest
                     </button>
                     <p class="text-center mt-6 text-[10px] uppercase tracking-widest text-gray-400 font-bold">Volume discounts available above $1M/mo</p>
                </div>
            </div>
        </section>

        <!-- Final CTA -->
        <div class="bg-[#0A0A0A] relative overflow-hidden">
            <div class="absolute inset-0 bg-gradient-to-br from-primary/10 to-transparent"></div>
            <section class="py-40 text-center relative z-10 px-6">
                <h2 class="text-5xl md:text-7xl font-serif italic text-white mb-10 tracking-tight">The future of <span class="not-italic font-sans font-black uppercase text-primary">Capital Control.</span></h2>
                <div class="flex flex-col sm:flex-row gap-6 justify-center">
                    <button class="bg-primary text-white px-12 py-5 rounded-sm font-bold text-sm uppercase tracking-widest hover:brightness-110 transition-all">Open Institutional Account</button>
                    <button class="bg-white text-black px-12 py-5 rounded-sm font-bold text-sm uppercase tracking-widest hover:bg-gray-100 transition-all">Contact Advisory</button>
                </div>
            </section>
        </div>
    </main>

    <!-- Footer -->
    <footer class="bg-white pt-32 pb-12 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-6 md:px-12 grid grid-cols-2 md:grid-cols-4 lg:grid-cols-5 gap-16 mb-24">
            <div class="col-span-2">
                <div class="flex items-center gap-2.5 cursor-pointer">
                    <div class="w-6 h-6">
                        <svg viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg" class="w-full h-full">
                            <path d="M10 80L50 10L90 80H70L50 45L30 80H10Z" fill="#111827" />
                            <path d="M50 45L70 80H90C90 80 100 60 80 45L50 45Z" fill="#5AC1C8" />
                        </svg>
                    </div>
                    <span class="text-lg font-bold tracking-tighter text-black uppercase">amepay</span>
                </div>
                <p class="mt-8 text-gray-400 max-w-xs leading-relaxed font-light text-sm">
                    AME Pay is a premium payment infrastructure provider. Registered with ASIC and compliant with global PCI-DSS standards.
                </p>
            </div>
            <div>
                <h4 class="text-xs uppercase tracking-widest font-black mb-8">Infrastructure</h4>
                <ul class="space-y-4 text-gray-400 text-xs font-bold uppercase tracking-widest">
                    <li><a href="#" class="hover:text-black transition-colors">Direct Clearing</a></li>
                    <li><a href="#" class="hover:text-black transition-colors">Security Hub</a></li>
                    <li><a href="#" class="hover:text-black transition-colors">API Reference</a></li>
                </ul>
            </div>
            <div>
                <h4 class="text-xs uppercase tracking-widest font-black mb-8">Company</h4>
                <ul class="space-y-4 text-gray-400 text-xs font-bold uppercase tracking-widest">
                    <li><a href="#" class="hover:text-black transition-colors">About Us</a></li>
                    <li><a href="#" class="hover:text-black transition-colors">Partnerships</a></li>
                </ul>
            </div>
            <div>
                <h4 class="text-xs uppercase tracking-widest font-black mb-8">Compliance</h4>
                <ul class="space-y-4 text-gray-400 text-xs font-bold uppercase tracking-widest">
                    <li><a href="#" class="hover:text-black transition-colors">Privacy Policy</a></li>
                    <li><a href="#" class="hover:text-black transition-colors">Legal Terms</a></li>
                </ul>
            </div>
        </div>
        <div class="max-w-7xl mx-auto px-6 md:px-12 flex flex-col md:flex-row justify-between items-center pt-12 border-t border-gray-50 text-gray-400 text-[10px] uppercase font-bold tracking-[0.2em]">
            <div>&copy; <span id="year"></span> AME Pay Australia. All Systems Operational.</div>
            <div class="mt-4 md:mt-0">Sydney &bull; Melbourne &bull; London</div>
        </div>
    </footer>

    <script>
        // Set dynamic year
        document.getElementById('year').textContent = new Date().getFullYear();

        // Initialize Lucide Icons
        window.onload = function() {
            lucide.createIcons();
        };

        // Re-initialize icons if Alpine.js changes the DOM
        document.addEventListener('alpine:initialized', () => {
            lucide.createIcons();
        });
    </script>
</body>
</html>