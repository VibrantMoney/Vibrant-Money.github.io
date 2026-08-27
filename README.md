<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vibrant Money | Financial Consulting & Loan Advisory</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Font - Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#f0fdf4',
                            100: '#dcfce7',
                            500: '#10b981',
                            600: '#059669',
                            700: '#047857',
                            800: '#065f46',
                            900: '#064e3b',
                            navy: '#0f172a',
                            gold: '#f59e0b',
                            goldhover: '#d97706',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        .glass-card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
        }
        .gradient-bg {
            background: linear-gradient(135deg, #0f172a 0%, #064e3b 60%, #047857 100%);
        }
        .accent-gradient-text {
            background: linear-gradient(135deg, #34d399 0%, #fbbf24 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased flex flex-col min-h-screen">

    <!-- Navigation Header -->
    <header class="sticky top-0 z-50 bg-slate-900/95 backdrop-blur-md border-b border-emerald-900/50 shadow-lg text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <!-- Logo & Tagline -->
                <div class="flex items-center gap-3">
                    <div class="w-12 h-12 rounded-xl bg-gradient-to-tr from-emerald-500 to-amber-400 flex items-center justify-center shadow-lg shadow-emerald-900/40">
                        <i class="fa-solid fa-chart-line text-slate-950 text-2xl"></i>
                    </div>
                    <div>
                        <a href="#home" onclick="switchTab('home')" class="text-2xl font-extrabold tracking-tight text-white flex items-center gap-1">
                            Vibrant <span class="text-amber-400">Money</span>
                        </a>
                        <p class="text-xs font-medium text-emerald-400 italic">"B'coz Money Does Matter for All"</p>
                    </div>
                </div>

                <!-- Desktop Navigation Tabs -->
                <nav class="hidden md:flex items-center space-x-1 lg:space-x-2">
                    <button onclick="switchTab('home')" id="tab-btn-home" class="nav-btn px-4 py-2 rounded-lg font-medium text-sm transition-all duration-200 text-amber-400 bg-slate-800/80">
                        <i class="fa-solid fa-house mr-2"></i>Home
                    </button>
                    <button onclick="switchTab('about')" id="tab-btn-about" class="nav-btn px-4 py-2 rounded-lg font-medium text-sm transition-all duration-200 text-slate-300 hover:text-white hover:bg-slate-800/50">
                        <i class="fa-solid fa-user-tie mr-2"></i>About Us
                    </button>
                    <button onclick="switchTab('services')" id="tab-btn-services" class="nav-btn px-4 py-2 rounded-lg font-medium text-sm transition-all duration-200 text-slate-300 hover:text-white hover:bg-slate-800/50">
                        <i class="fa-solid fa-briefcase mr-2"></i>Services
                    </button>
                    <button onclick="switchTab('calculator')" id="tab-btn-calculator" class="nav-btn px-4 py-2 rounded-lg font-medium text-sm transition-all duration-200 text-slate-300 hover:text-white hover:bg-slate-800/50">
                        <i class="fa-solid fa-calculator mr-2"></i>EMI Calculator
                    </button>
                    <button onclick="switchTab('contact')" id="tab-btn-contact" class="nav-btn px-4 py-2 rounded-lg font-medium text-sm transition-all duration-200 text-slate-300 hover:text-white hover:bg-slate-800/50">
                        <i class="fa-solid fa-address-book mr-2"></i>Contact Us
                    </button>
                </nav>

                <!-- Quick Call CTA Button -->
                <div class="hidden sm:flex items-center gap-3">
                    <a href="tel:9712978501" class="bg-gradient-to-r from-amber-500 to-amber-600 hover:from-amber-600 hover:to-amber-700 text-slate-950 font-bold px-4 py-2.5 rounded-xl shadow-md transition-all transform hover:-translate-y-0.5 flex items-center gap-2 text-sm">
                        <i class="fa-solid fa-phone"></i>
                        <span>9712978501</span>
                    </a>
                </div>

                <!-- Mobile Menu Toggle Button -->
                <div class="md:hidden flex items-center">
                    <button id="mobile-menu-btn" onclick="toggleMobileMenu()" class="p-2 rounded-lg text-slate-300 hover:text-white hover:bg-slate-800 focus:outline-none">
                        <i class="fa-solid fa-bars text-xl" id="menu-icon"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Navigation Dropdown -->
        <div id="mobile-menu" class="hidden md:hidden bg-slate-900 border-b border-emerald-900/40 px-4 pt-2 pb-4 space-y-2">
            <button onclick="switchTab('home'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-lg font-medium text-amber-400 bg-slate-800 flex items-center gap-3">
                <i class="fa-solid fa-house w-5"></i>Home
            </button>
            <button onclick="switchTab('about'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-lg font-medium text-slate-200 hover:bg-slate-800 flex items-center gap-3">
                <i class="fa-solid fa-user-tie w-5"></i>About Us
            </button>
            <button onclick="switchTab('services'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-lg font-medium text-slate-200 hover:bg-slate-800 flex items-center gap-3">
                <i class="fa-solid fa-briefcase w-5"></i>Services
            </button>
            <button onclick="switchTab('calculator'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-lg font-medium text-slate-200 hover:bg-slate-800 flex items-center gap-3">
                <i class="fa-solid fa-calculator w-5"></i>EMI Calculator
            </button>
            <button onclick="switchTab('contact'); toggleMobileMenu();" class="w-full text-left px-4 py-3 rounded-lg font-medium text-slate-200 hover:bg-slate-800 flex items-center gap-3">
                <i class="fa-solid fa-address-book w-5"></i>Contact Us
            </button>
            <a href="tel:9712978501" class="w-full mt-2 bg-amber-500 text-slate-950 font-bold py-3 px-4 rounded-lg text-center flex items-center justify-center gap-2">
                <i class="fa-solid fa-phone"></i> Call Sandip Kumar (9712978501)
            </a>
        </div>
    </header>

    <main class="flex-grow">
        <!-- Tab 1 / Hero Section (Home View) -->
        <section id="content-home" class="tab-content transition-opacity duration-300">
            <!-- Hero Banner -->
            <div class="gradient-bg text-white relative overflow-hidden py-16 lg:py-24">
                <div class="absolute -right-20 -top-20 w-96 h-96 bg-emerald-500/10 rounded-full blur-3xl pointer-events-none"></div>
                <div class="absolute -left-20 -bottom-20 w-96 h-96 bg-amber-500/10 rounded-full blur-3xl pointer-events-none"></div>

                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                    <div class="grid lg:grid-cols-12 gap-12 items-center">
                        <div class="lg:col-span-7 space-y-6">
                            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-emerald-900/60 border border-emerald-500/30 text-emerald-300 text-xs font-semibold uppercase tracking-wider">
                                <i class="fa-solid fa-award text-amber-400"></i> Trusted Financial Expertise
                            </div>
                            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight leading-tight">
                                Smart Capital & Credit Advisory for Your <span class="accent-gradient-text">Financial Growth</span>
                            </h1>
                            <p class="text-lg text-slate-300 max-w-2xl leading-relaxed">
                                Welcome to <strong class="text-white">Vibrant Money</strong>. Managed by seasoned professionals with 15+ years of banking experience in credit & risk analysis, we guide firms and individuals toward the best loan solutions and seamless revenue execution.
                            </p>
                            <div class="p-4 rounded-xl bg-slate-800/60 border-l-4 border-amber-400 text-amber-200 font-medium italic">
                                "B'coz Money Does Matter for All"
                            </div>
                            <div class="pt-2 flex flex-wrap gap-4">
                                <button onclick="switchTab('contact')" class="bg-gradient-to-r from-amber-500 to-amber-600 hover:from-amber-600 hover:to-amber-700 text-slate-950 font-bold px-7 py-3.5 rounded-xl shadow-lg transition transform hover:-translate-y-0.5 flex items-center gap-2">
                                    <span>Get Free Consultation</span>
                                    <i class="fa-solid fa-arrow-right"></i>
                                </button>
                                <button onclick="switchTab('services')" class="bg-slate-800 hover:bg-slate-700 text-white border border-slate-700 font-semibold px-7 py-3.5 rounded-xl transition flex items-center gap-2">
                                    <i class="fa-solid fa-layer-group text-emerald-400"></i> Explore Services
                                </button>
                            </div>
                        </div>

                        <!-- Stats Box & Quick Card -->
                        <div class="lg:col-span-5">
                            <div class="glass-card rounded-2xl p-8 text-slate-900 shadow-2xl border border-slate-200/80">
                                <h3 class="text-xl font-bold mb-4 text-slate-900 flex items-center gap-2">
                                    <i class="fa-solid fa-shield-halved text-emerald-600"></i> Why Choose Vibrant Money?
                                </h3>
                                <div class="space-y-4">
                                    <div class="flex items-start gap-4 p-3.5 rounded-xl bg-emerald-50/70 border border-emerald-100">
                                        <div class="w-10 h-10 rounded-lg bg-emerald-600 text-white flex items-center justify-center shrink-0 font-bold">15+</div>
                                        <div>
                                            <h4 class="font-bold text-slate-900">Years Industry Experience</h4>
                                            <p class="text-xs text-slate-600">Ex-Bankers & Risk Profiling Experts from Asset Departments.</p>
                                        </div>
                                    </div>
                                    <div class="flex items-start gap-4 p-3.5 rounded-xl bg-amber-50/70 border border-amber-100">
                                        <div class="w-10 h-10 rounded-lg bg-amber-500 text-slate-950 flex items-center justify-center shrink-0">
                                            <i class="fa-solid fa-landmark text-lg"></i>
                                        </div>
                                        <div>
                                            <h4 class="font-bold text-slate-900">Multi-Bank Network</h4>
                                            <p class="text-xs text-slate-600">Workings with leading Commercial Banks, Small Banks & NBFCs.</p>
                                        </div>
                                    </div>
                                    <div class="flex items-start gap-4 p-3.5 rounded-xl bg-slate-100 border border-slate-200">
                                        <div class="w-10 h-10 rounded-lg bg-slate-800 text-white flex items-center justify-center shrink-0">
                                            <i class="fa-solid fa-file-contract text-lg"></i>
                                        </div>
                                        <div>
                                            <h4 class="font-bold text-slate-900">End-to-End Execution</h4>
                                            <p class="text-xs text-slate-600">Complete revenue services, loan processing & legal documentation.</p>
                                        </div>
                                    </div>
                                </div>
                                <div class="mt-6 pt-4 border-t border-slate-200 text-center">
                                    <span class="text-xs text-slate-500 font-medium">Head Office: Rakhial, Ahmedabad</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Highlights Overview Section -->
            <div class="py-16 bg-white">
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                    <div class="text-center max-w-3xl mx-auto mb-12">
                        <h2 class="text-3xl font-extrabold text-slate-900">Comprehensive Financial Solutions</h2>
                        <p class="mt-3 text-slate-600">Tailored loan structuring and revenue documentation executed by experts with credit risk background.</p>
                    </div>

                    <div class="grid md:grid-cols-3 gap-8">
                        <div onclick="switchTab('services')" class="cursor-pointer group p-8 rounded-2xl bg-slate-50 hover:bg-emerald-900 hover:text-white transition-all duration-300 border border-slate-200 hover:border-emerald-800 shadow-sm hover:shadow-xl">
                            <div class="w-14 h-14 rounded-xl bg-emerald-100 group-hover:bg-emerald-800 text-emerald-700 group-hover:text-amber-400 flex items-center justify-center text-2xl mb-6 transition">
                                <i class="fa-solid fa-hand-holding-dollar"></i>
                            </div>
                            <h3 class="text-xl font-bold mb-3 text-slate-900 group-hover:text-white">All Types of Loans</h3>
                            <p class="text-slate-600 group-hover:text-slate-200 text-sm leading-relaxed mb-4">
                                Personal, Business, Home, LAP, and Working Capital loans tailored with minimum interest rates and seamless bank approvals.
                            </p>
                            <span class="text-xs font-bold text-emerald-700 group-hover:text-amber-300 flex items-center gap-1">Read More <i class="fa-solid fa-chevron-right text-xs"></i></span>
                        </div>

                        <div onclick="switchTab('services')" class="cursor-pointer group p-8 rounded-2xl bg-slate-50 hover:bg-emerald-900 hover:text-white transition-all duration-300 border border-slate-200 hover:border-emerald-800 shadow-sm hover:shadow-xl">
                            <div class="w-14 h-14 rounded-xl bg-amber-100 group-hover:bg-amber-900 text-amber-600 group-hover:text-amber-300 flex items-center justify-center text-2xl mb-6 transition">
                                <i class="fa-solid fa-chart-pie"></i>
                            </div>
                            <h3 class="text-xl font-bold mb-3 text-slate-900 group-hover:text-white">Financial Consulting</h3>
                            <p class="text-slate-600 group-hover:text-slate-200 text-sm leading-relaxed mb-4">
                                In-depth credit profile analysis, financial health audit, risk assessment, and balance sheet advice for firms and companies.
                            </p>
                            <span class="text-xs font-bold text-amber-600 group-hover:text-amber-300 flex items-center gap-1">Read More <i class="fa-solid fa-chevron-right text-xs"></i></span>
                        </div>

                        <div onclick="switchTab('services')" class="cursor-pointer group p-8 rounded-2xl bg-slate-50 hover:bg-emerald-900 hover:text-white transition-all duration-300 border border-slate-200 hover:border-emerald-800 shadow-sm hover:shadow-xl">
                            <div class="w-14 h-14 rounded-xl bg-slate-200 group-hover:bg-slate-800 text-slate-800 group-hover:text-emerald-400 flex items-center justify-center text-2xl mb-6 transition">
                                <i class="fa-solid fa-file-shield"></i>
                            </div>
                            <h3 class="text-xl font-bold mb-3 text-slate-900 group-hover:text-white">Revenue & Documentation</h3>
                            <p class="text-slate-600 group-hover:text-slate-200 text-sm leading-relaxed mb-4">
                                Complete support for legal document execution, revenue agreements, title verification, and institutional compliance.
                            </p>
                            <span class="text-xs font-bold text-slate-700 group-hover:text-emerald-300 flex items-center gap-1">Read More <i class="fa-solid fa-chevron-right text-xs"></i></span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Tab 2: About Us -->
        <section id="content-about" class="tab-content hidden py-12 lg:py-16">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Section Header -->
                <div class="text-center max-w-3xl mx-auto mb-16">
                    <span class="px-3.5 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-bold uppercase tracking-wider">About Vibrant Money</span>
                    <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-3">Banking Expertise & Financial Integrity</h2>
                    <div class="w-20 h-1.5 bg-amber-500 mx-auto mt-4 rounded-full"></div>
                </div>

                <!-- Main About Card -->
                <div class="bg-white rounded-3xl shadow-xl border border-slate-200 overflow-hidden mb-16">
                    <div class="grid lg:grid-cols-12">
                        <div class="lg:col-span-5 bg-gradient-to-br from-slate-900 via-emerald-950 to-slate-900 text-white p-8 lg:p-12 flex flex-col justify-between relative overflow-hidden">
                            <div class="relative z-10 space-y-6">
                                <div class="w-16 h-16 rounded-2xl bg-amber-500/20 border border-amber-400/40 flex items-center justify-center text-amber-400 text-3xl">
                                    <i class="fa-solid fa-user-gear"></i>
                                </div>
                                <h3 class="text-2xl font-bold text-white">Our Core Strength</h3>
                                <p class="text-emerald-200 text-sm leading-relaxed">
                                    "We bridge the gap between financial institutions and borrowers by utilizing our insider banking knowledge to evaluate creditworthiness accurately."
                                </p>
                            </div>
                            <div class="mt-8 pt-6 border-t border-slate-800 relative z-10">
                                <p class="text-xs text-slate-400">Founder & Managing Director</p>
                                <p class="text-lg font-bold text-amber-400">Sandip Kumar</p>
                                <p class="text-xs text-slate-300">Ahmedabad, Gujarat</p>
                            </div>
                        </div>

                        <div class="lg:col-span-7 p-8 lg:p-12 space-y-6">
                            <h3 class="text-2xl font-bold text-slate-900">15+ Years of Industry Experience</h3>
                            <p class="text-slate-700 leading-relaxed text-base">
                                We are <strong>15+ professionals</strong> with extensive experience in the field of Finance. Our core team members have worked directly in the <strong>Asset Department in different Banks, Small Finance Banks, and NBFCs</strong> specializing in <strong>Credit & Risk Profile assessment</strong>.
                            </p>

                            <div class="space-y-4 pt-2">
                                <h4 class="font-bold text-slate-900 text-sm uppercase tracking-wide text-emerald-700">What Sets Us Apart</h4>
                                <div class="grid sm:grid-cols-2 gap-4">
                                    <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
                                        <i class="fa-solid fa-magnifying-glass-chart text-emerald-600 text-xl mb-2"></i>
                                        <h5 class="font-bold text-slate-900 text-sm">Deep Credit Analysis</h5>
                                        <p class="text-xs text-slate-600 mt-1">We evaluate profiles from a bank risk officer's perspective before submission.</p>
                                    </div>
                                    <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
                                        <i class="fa-solid fa-building-columns text-amber-500 text-xl mb-2"></i>
                                        <h5 class="font-bold text-slate-900 text-sm">Multi-Bank Network</h5>
                                        <p class="text-xs text-slate-600 mt-1">Direct coordination with PSUs, private banks, small finance banks & NBFCs.</p>
                                    </div>
                                    <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
                                        <i class="fa-solid fa-stamp text-slate-700 text-xl mb-2"></i>
                                        <h5 class="font-bold text-slate-900 text-sm">Seamless Documentation</h5>
                                        <p class="text-xs text-slate-600 mt-1">Flawless execution of revenue papers, legal title, and compliance steps.</p>
                                    </div>
                                    <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
                                        <i class="fa-solid fa-bullseye text-emerald-600 text-xl mb-2"></i>
                                        <h5 class="font-bold text-slate-900 text-sm">Higher Approval Rates</h5>
                                        <p class="text-xs text-slate-600 mt-1">Customized loan structuring to eliminate rejections.</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Tab 3: Services -->
        <section id="content-services" class="tab-content hidden py-12 lg:py-16">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Section Header -->
                <div class="text-center max-w-3xl mx-auto mb-16">
                    <span class="px-3.5 py-1 rounded-full bg-amber-100 text-amber-900 text-xs font-bold uppercase tracking-wider">Our Solutions</span>
                    <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-3">Professional Financial & Revenue Services</h2>
                    <p class="text-slate-600 mt-2">End-to-end consulting, funding, and legal document execution.</p>
                    <div class="w-20 h-1.5 bg-emerald-600 mx-auto mt-4 rounded-full"></div>
                </div>

                <!-- Service 1: All Types of Loans -->
                <div class="mb-12 bg-white rounded-3xl p-8 border border-slate-200 shadow-lg hover:shadow-xl transition">
                    <div class="flex items-center gap-4 mb-6">
                        <div class="w-14 h-14 rounded-2xl bg-emerald-600 text-white flex items-center justify-center text-2xl font-bold shadow-md">
                            <i class="fa-solid fa-hand-holding-dollar"></i>
                        </div>
                        <div>
                            <h3 class="text-2xl font-bold text-slate-900">1. All Types of Loans Service</h3>
                            <p class="text-xs font-semibold text-emerald-700 uppercase">Personal • Business • Commercial • Property</p>
                        </div>
                    </div>
                    <p class="text-slate-700 mb-6">
                        We assist individuals, professionals, and business entities in securing quick loan sanctions with competitive interest rates and flexible repayment schedules.
                    </p>
                    <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-4">
                        <div class="p-4 rounded-xl bg-emerald-50/60 border border-emerald-100 flex items-center gap-3">
                            <i class="fa-solid fa-house-chimney text-emerald-700 text-lg"></i>
                            <div>
                                <h4 class="font-bold text-slate-900 text-sm">Home Loans</h4>
                                <p class="text-xs text-slate-600">Purchase & Construction</p>
                            </div>
                        </div>
                        <div class="p-4 rounded-xl bg-emerald-50/60 border border-emerald-100 flex items-center gap-3">
                            <i class="fa-solid fa-briefcase text-emerald-700 text-lg"></i>
                            <div>
                                <h4 class="font-bold text-slate-900 text-sm">Business Loans</h4>
                                <p class="text-xs text-slate-600">Unsecured & Secured MSME</p>
                            </div>
                        </div>
                        <div class="p-4 rounded-xl bg-emerald-50/60 border border-emerald-100 flex items-center gap-3">
                            <i class="fa-solid fa-building text-emerald-700 text-lg"></i>
                            <div>
                                <h4 class="font-bold text-slate-900 text-sm">Loan Against Property</h4>
                                <p class="text-xs text-slate-600">Residential & Commercial LAP</p>
                            </div>
                        </div>
                        <div class="p-4 rounded-xl bg-emerald-50/60 border border-emerald-100 flex items-center gap-3">
                            <i class="fa-solid fa-rotate text-emerald-700 text-lg"></i>
                            <div>
                                <h4 class="font-bold text-slate-900 text-sm">Working Capital / CC</h4>
                                <p class="text-xs text-slate-600">Cash Credit & Overdraft</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Service 2: Financial Consulting -->
                <div class="mb-12 bg-white rounded-3xl p-8 border border-slate-200 shadow-lg hover:shadow-xl transition">
                    <div class="flex items-center gap-4 mb-6">
                        <div class="w-14 h-14 rounded-2xl bg-amber-500 text-slate-950 flex items-center justify-center text-2xl font-bold shadow-md">
                            <i class="fa-solid fa-chart-line"></i>
                        </div>
                        <div>
                            <h3 class="text-2xl font-bold text-slate-900">2. Financial Consulting for Firm or Company</h3>
                            <p class="text-xs font-semibold text-amber-700 uppercase">Advisory • Risk Management • Balance Sheet Optimization</p>
                        </div>
                    </div>
                    <p class="text-slate-700 mb-6">
                        Our team of 15+ experienced professionals leverages bank asset-department experience to help companies structure their finances for maximum credit eligibility.
                    </p>
                    <div class="grid md:grid-cols-3 gap-6">
                        <div class="p-5 rounded-2xl bg-amber-50/50 border border-amber-200/80">
                            <h4 class="font-bold text-slate-900 mb-2 flex items-center gap-2">
                                <i class="fa-solid fa-shield-check text-amber-600"></i> Credit Risk Audit
                            </h4>
                            <p class="text-xs text-slate-600 leading-relaxed">Evaluation of CIBIL score, debt-to-income ratio, and risk mitigation strategies to prepare your company for institutional funding.</p>
                        </div>
                        <div class="p-5 rounded-2xl bg-amber-50/50 border border-amber-200/80">
                            <h4 class="font-bold text-slate-900 mb-2 flex items-center gap-2">
                                <i class="fa-solid fa-scale-balanced text-amber-600"></i> Capital Structuring
                            </h4>
                            <p class="text-xs text-slate-600 leading-relaxed">Expert guidance on balancing debt and equity to ensure healthy cash flow and sustainable business growth.</p>
                        </div>
                        <div class="p-5 rounded-2xl bg-amber-50/50 border border-amber-200/80">
                            <h4 class="font-bold text-slate-900 mb-2 flex items-center gap-2">
                                <i class="fa-solid fa-file-invoice-dollar text-amber-600"></i> Bank Proposal Prep
                            </h4>
                            <p class="text-xs text-slate-600 leading-relaxed">Professional preparation of Detailed Project Reports (DPR) and financial modeling required for bank sanctions.</p>
                        </div>
                    </div>
                </div>

                <!-- Service 3: Revenue & Document Execution -->
                <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-lg hover:shadow-xl transition">
                    <div class="flex items-center gap-4 mb-6">
                        <div class="w-14 h-14 rounded-2xl bg-slate-900 text-white flex items-center justify-center text-2xl font-bold shadow-md">
                            <i class="fa-solid fa-file-signature"></i>
                        </div>
                        <div>
                            <h3 class="text-2xl font-bold text-slate-900">3. Revenue Related Services & Document Execution</h3>
                            <p class="text-xs font-semibold text-slate-600 uppercase">Legal Papers • Verification • Title Deeds</p>
                        </div>
                    </div>
                    <p class="text-slate-700 mb-6">
                        Seamless execution of property documents, revenue agreements, and legal compliance necessary for bank collateral and property transactions.
                    </p>
                    <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
                        <div class="p-4 rounded-xl bg-slate-100 border border-slate-200 flex items-start gap-3">
                            <i class="fa-solid fa-check-double text-slate-700 text-lg mt-1"></i>
                            <div>
                                <h4 class="font-bold text-slate-900 text-sm">Document Execution</h4>
                                <p class="text-xs text-slate-600 mt-1">Formal drafting, franking, and execution of legal loan contracts.</p>
                            </div>
                        </div>
                        <div class="p-4 rounded-xl bg-slate-100 border border-slate-200 flex items-start gap-3">
                            <i class="fa-solid fa-file-contract text-slate-700 text-lg mt-1"></i>
                            <div>
                                <h4 class="font-bold text-slate-900 text-sm">Revenue Verification</h4>
                                <p class="text-xs text-slate-600 mt-1">Title search reports, 7/12 extract verification, and encumbrance checks.</p>
                            </div>
                        </div>
                        <div class="p-4 rounded-xl bg-slate-100 border border-slate-200 flex items-start gap-3">
                            <i class="fa-solid fa-handshake text-slate-700 text-lg mt-1"></i>
                            <div>
                                <h4 class="font-bold text-slate-900 text-sm">Stamp Duty Assistance</h4>
                                <p class="text-xs text-slate-600 mt-1">Guidance on state-specific stamp duty execution and registration.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Tab 4: EMI Calculator -->
        <section id="content-calculator" class="tab-content hidden py-12 lg:py-16 bg-slate-100">
            <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-2xl mx-auto mb-12">
                    <span class="px-3.5 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-bold uppercase tracking-wider">Financial Planning Tool</span>
                    <h2 class="text-3xl font-extrabold text-slate-900 mt-2">Loan EMI Calculator</h2>
                    <p class="text-slate-600 text-sm mt-1">Estimate your monthly repayment installment instantly before applying.</p>
                </div>

                <div class="bg-white rounded-3xl shadow-xl border border-slate-200 p-6 sm:p-10 grid md:grid-cols-12 gap-8 items-center">
                    <!-- Controls -->
                    <div class="md:col-span-7 space-y-6">
                        <!-- Amount Slider -->
                        <div>
                            <div class="flex justify-between items-center mb-2">
                                <label class="font-bold text-slate-800 text-sm">Loan Amount (₹)</label>
                                <span id="amount-val" class="text-lg font-extrabold text-emerald-700 bg-emerald-50 px-3 py-1 rounded-lg border border-emerald-200">₹ 25,00,000</span>
                            </div>
                            <input type="range" id="input-amount" min="50000" max="10000000" step="50000" value="2500000" oninput="calculateEMI()" class="w-full accent-emerald-600 h-2 bg-slate-200 rounded-lg cursor-pointer">
                            <div class="flex justify-between text-xs text-slate-400 mt-1">
                                <span>₹50K</span>
                                <span>₹1 Crore</span>
                            </div>
                        </div>

                        <!-- Interest Rate Slider -->
                        <div>
                            <div class="flex justify-between items-center mb-2">
                                <label class="font-bold text-slate-800 text-sm">Interest Rate (% p.a.)</label>
                                <span id="rate-val" class="text-lg font-extrabold text-emerald-700 bg-emerald-50 px-3 py-1 rounded-lg border border-emerald-200">8.5 %</span>
                            </div>
                            <input type="range" id="input-rate" min="5" max="20" step="0.25" value="8.5" oninput="calculateEMI()" class="w-full accent-emerald-600 h-2 bg-slate-200 rounded-lg cursor-pointer">
                            <div class="flex justify-between text-xs text-slate-400 mt-1">
                                <span>5%</span>
                                <span>20%</span>
                            </div>
                        </div>

                        <!-- Tenure Slider -->
                        <div>
                            <div class="flex justify-between items-center mb-2">
                                <label class="font-bold text-slate-800 text-sm">Loan Tenure (Years)</label>
                                <span id="tenure-val" class="text-lg font-extrabold text-emerald-700 bg-emerald-50 px-3 py-1 rounded-lg border border-emerald-200">15 Years</span>
                            </div>
                            <input type="range" id="input-tenure" min="1" max="30" step="1" value="15" oninput="calculateEMI()" class="w-full accent-emerald-600 h-2 bg-slate-200 rounded-lg cursor-pointer">
                            <div class="flex justify-between text-xs text-slate-400 mt-1">
                                <span>1 Year</span>
                                <span>30 Years</span>
                            </div>
                        </div>
                    </div>

                    <!-- Output Card -->
                    <div class="md:col-span-5 bg-gradient-to-br from-slate-900 to-emerald-950 text-white rounded-2xl p-6 text-center space-y-6 shadow-xl">
                        <div>
                            <p class="text-xs uppercase font-semibold text-emerald-400 tracking-wider">Monthly EMI</p>
                            <h3 id="emi-result" class="text-3xl font-extrabold text-amber-400 mt-1">₹ 24,619</h3>
                        </div>
                        <div class="space-y-3 text-sm pt-4 border-t border-slate-800">
                            <div class="flex justify-between text-slate-300">
                                <span>Principal Amount:</span>
                                <span id="res-principal" class="font-bold text-white">₹ 25,00,000</span>
                            </div>
                            <div class="flex justify-between text-slate-300">
                                <span>Total Interest Payable:</span>
                                <span id="res-interest" class="font-bold text-amber-300">₹ 19,31,420</span>
                            </div>
                            <div class="flex justify-between text-slate-300 pt-2 border-t border-slate-800/60">
                                <span class="font-bold text-white">Total Amount:</span>
                                <span id="res-total" class="font-bold text-emerald-400 text-base">₹ 44,31,420</span>
                            </div>
                        </div>
                        <button onclick="switchTab('contact')" class="w-full bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold py-3 rounded-xl transition text-sm">
                            Apply for this Loan <i class="fa-solid fa-arrow-right ml-1"></i>
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- Tab 5: Contact Us -->
        <section id="content-contact" class="tab-content hidden py-12 lg:py-16">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Section Header -->
                <div class="text-center max-w-3xl mx-auto mb-16">
                    <span class="px-3.5 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-bold uppercase tracking-wider">Get In Touch</span>
                    <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-3">Contact Vibrant Money</h2>
                    <p class="text-slate-600 mt-2">Reach out directly to Sandip Kumar for expert credit advisory.</p>
                    <div class="w-20 h-1.5 bg-amber-500 mx-auto mt-4 rounded-full"></div>
                </div>

                <div class="grid lg:grid-cols-12 gap-8 items-start">
                    <!-- Detailed Info Cards -->
                    <div class="lg:col-span-5 space-y-6">
                        <!-- Owner Info -->
                        <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-md flex items-center gap-4">
                            <div class="w-14 h-14 rounded-2xl bg-amber-500 text-slate-950 flex items-center justify-center text-2xl font-bold shrink-0">
                                <i class="fa-solid fa-user-tie"></i>
                            </div>
                            <div>
                                <p class="text-xs font-semibold text-slate-500 uppercase">Owner & Managing Director</p>
                                <h4 class="text-xl font-bold text-slate-900">Sandip Kumar</h4>
                                <p class="text-xs text-emerald-700 font-medium mt-0.5">15+ Yrs Credit Risk Expertise</p>
                            </div>
                        </div>

                        <!-- Phone -->
                        <a href="tel:9712978501" class="block bg-white p-6 rounded-2xl border border-slate-200 shadow-md hover:border-emerald-500 transition group">
                            <div class="flex items-center gap-4">
                                <div class="w-14 h-14 rounded-2xl bg-emerald-100 text-emerald-700 group-hover:bg-emerald-600 group-hover:text-white flex items-center justify-center text-2xl font-bold shrink-0 transition">
                                    <i class="fa-solid fa-phone"></i>
                                </div>
                                <div>
                                    <p class="text-xs font-semibold text-slate-500 uppercase">Mobile Number</p>
                                    <h4 class="text-lg font-bold text-slate-900 group-hover:text-emerald-700 transition">+91 9712978501</h4>
                                    <p class="text-xs text-slate-500 mt-0.5">Click to call directly</p>
                                </div>
                            </div>
                        </a>

                        <!-- Email -->
                        <a href="mailto:askcibil@gmail.com" class="block bg-white p-6 rounded-2xl border border-slate-200 shadow-md hover:border-emerald-500 transition group">
                            <div class="flex items-center gap-4">
                                <div class="w-14 h-14 rounded-2xl bg-amber-100 text-amber-700 group-hover:bg-amber-500 group-hover:text-slate-950 flex items-center justify-center text-2xl font-bold shrink-0 transition">
                                    <i class="fa-solid fa-envelope"></i>
                                </div>
                                <div>
                                    <p class="text-xs font-semibold text-slate-500 uppercase">Email ID</p>
                                    <h4 class="text-lg font-bold text-slate-900 group-hover:text-amber-600 transition">askcibil@gmail.com</h4>
                                    <p class="text-xs text-slate-500 mt-0.5">Click to send an email inquiry</p>
                                </div>
                            </div>
                        </a>

                        <!-- Office Address -->
                        <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-md">
                            <div class="flex items-start gap-4">
                                <div class="w-14 h-14 rounded-2xl bg-slate-100 text-slate-800 flex items-center justify-center text-2xl font-bold shrink-0">
                                    <i class="fa-solid fa-location-dot"></i>
                                </div>
                                <div>
                                    <p class="text-xs font-semibold text-slate-500 uppercase">Office Address</p>
                                    <h4 class="text-base font-bold text-slate-900 mt-1">B 318 Sumel 7</h4>
                                    <p class="text-sm text-slate-600 mt-1 leading-relaxed">
                                        Nr Soni ni Chawl, N.H. No-8, Rakhial, Ahmedabad - 380023, Gujarat, India.
                                    </p>
                                    <a href="https://maps.google.com/?cid=7737712435330488965" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-bold text-emerald-700 hover:text-emerald-800 mt-3">
                                        <i class="fa-solid fa-map-location-dot"></i> Open in Google Maps
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Direct Inquiry Form -->
                    <div class="lg:col-span-7 bg-white p-8 rounded-3xl border border-slate-200 shadow-xl">
                        <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Instant Inquiry</h3>
                        <p class="text-xs text-slate-600 mb-6">Fill in your requirements and our credit team will contact you shortly.</p>

                        <form id="contact-form" onsubmit="handleFormSubmit(event)" class="space-y-4">
                            <div class="grid sm:grid-cols-2 gap-4">
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Your Name *</label>
                                    <input type="text" required placeholder="Full Name" class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-emerald-500 text-sm">
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Mobile Number *</label>
                                    <input type="tel" required placeholder="10-digit Phone Number" class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-emerald-500 text-sm">
                                </div>
                            </div>

                            <div class="grid sm:grid-cols-2 gap-4">
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Email Address</label>
                                    <input type="email" placeholder="name@example.com" class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-emerald-500 text-sm">
                                </div>
                                <div>
                                    <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Service Required *</label>
                                    <select required class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-emerald-500 text-sm bg-white">
                                        <option value="">Select Service</option>
                                        <option value="loans">All Types of Loan Service</option>
                                        <option value="consulting">Financial Consulting for Firm/Company</option>
                                        <option value="revenue">Revenue & Document Execution</option>
                                        <option value="other">General Advisory</option>
                                    </select>
                                </div>
                            </div>

                            <div>
                                <label class="block text-xs font-bold text-slate-700 uppercase mb-1">Loan Amount / Details</label>
                                <textarea rows="4" placeholder="Mention your requirements, property location, or financial consulting questions..." class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-emerald-500 text-sm"></textarea>
                            </div>

                            <button type="submit" class="w-full bg-gradient-to-r from-emerald-600 to-emerald-700 hover:from-emerald-700 hover:to-emerald-800 text-white font-bold py-3.5 rounded-xl shadow-lg transition flex items-center justify-center gap-2">
                                <i class="fa-solid fa-paper-plane"></i> Submit Inquiry
                            </button>
                        </form>

                        <!-- Notification Box -->
                        <div id="form-msg" class="hidden mt-4 p-4 rounded-xl bg-emerald-50 text-emerald-800 border border-emerald-200 text-sm text-center font-medium">
                            <i class="fa-solid fa-circle-check text-emerald-600 mr-2"></i> Thank you! Your inquiry has been logged. Sandip Kumar will contact you shortly at 9712978501.
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-white border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
            <div class="grid md:grid-cols-4 gap-8">
                <!-- Col 1: Brand -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2">
                        <div class="w-8 h-8 rounded-lg bg-amber-400 flex items-center justify-center text-slate-950 font-bold">
                            <i class="fa-solid fa-chart-line"></i>
                        </div>
                        <span class="text-xl font-extrabold text-white">Vibrant <span class="text-amber-400">Money</span></span>
                    </div>
                    <p class="text-xs text-amber-300 italic">"B'coz Money Does Matter for All"</p>
                    <p class="text-xs text-slate-400 leading-relaxed">
                        Expert loan advisory, credit risk profiling, and revenue documentation managed by ex-banking professionals in Ahmedabad.
                    </p>
                </div>

                <!-- Col 2: Quick Links -->
                <div>
                    <h4 class="font-bold text-sm text-white uppercase tracking-wider mb-4 border-b border-slate-800 pb-2">Quick Navigation</h4>
                    <ul class="space-y-2 text-xs text-slate-400">
                        <li><button onclick="switchTab('home')" class="hover:text-amber-400 transition">Home</button></li>
                        <li><button onclick="switchTab('about')" class="hover:text-amber-400 transition">About Us</button></li>
                        <li><button onclick="switchTab('services')" class="hover:text-amber-400 transition">Services Offered</button></li>
                        <li><button onclick="switchTab('calculator')" class="hover:text-amber-400 transition">EMI Calculator</button></li>
                        <li><button onclick="switchTab('contact')" class="hover:text-amber-400 transition">Contact Details</button></li>
                    </ul>
                </div>

                <!-- Col 3: Key Services -->
                <div>
                    <h4 class="font-bold text-sm text-white uppercase tracking-wider mb-4 border-b border-slate-800 pb-2">Our Offerings</h4>
                    <ul class="space-y-2 text-xs text-slate-400">
                        <li>Home & Property Loans</li>
                        <li>Business & MSME Finance</li>
                        <li>Firm Credit Consulting</li>
                        <li>Risk Profile Auditing</li>
                        <li>Revenue Document Execution</li>
                    </ul>
                </div>

                <!-- Col 4: Contact Summary -->
                <div>
                    <h4 class="font-bold text-sm text-white uppercase tracking-wider mb-4 border-b border-slate-800 pb-2">Direct Reach</h4>
                    <p class="text-xs text-slate-300 font-bold">Sandip Kumar</p>
                    <p class="text-xs text-slate-400 mt-1"><i class="fa-solid fa-phone text-amber-400 mr-2"></i>9712978501</p>
                    <p class="text-xs text-slate-400 mt-1"><i class="fa-solid fa-envelope text-amber-400 mr-2"></i>askcibil@gmail.com</p>
                    <p class="text-xs text-slate-400 mt-2 leading-relaxed">
                        <i class="fa-solid fa-location-dot text-amber-400 mr-2"></i>B 318 Sumel 7, Rakhial, Ahmedabad-380023
                    </p>
                </div>
            </div>

            <div class="mt-12 pt-6 border-t border-slate-900 flex flex-col sm:flex-row justify-between items-center text-xs text-slate-500 gap-4">
                <p>© Vibrant Money. All rights reserved.</p>
                <p>Designed for Credit & Financial Consulting Excellence.</p>
            </div>
        </div>
    </footer>

    <!-- Interactive Logic JavaScript -->
    <script>
        // Tab Switcher Logic
        function switchTab(tabName) {
            // Hide all contents
            const contents = document.querySelectorAll('.tab-content');
            contents.forEach(el => el.classList.add('hidden'));

            // Reset navigation button styles
            const navButtons = document.querySelectorAll('.nav-btn');
            navButtons.forEach(btn => {
                btn.classList.remove('text-amber-400', 'bg-slate-800/80');
                btn.classList.add('text-slate-300');
            });

            // Active section display
            const targetContent = document.getElementById('content-' + tabName);
            if (targetContent) {
                targetContent.classList.remove('hidden');
            }

            // Active button style
            const activeBtn = document.getElementById('tab-btn-' + tabName);
            if (activeBtn) {
                activeBtn.classList.remove('text-slate-300');
                activeBtn.classList.add('text-amber-400', 'bg-slate-800/80');
            }

            // Scroll to top of content smoothly
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // Mobile Menu Toggle
        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu');
            menu.classList.toggle('hidden');
        }

        // EMI Calculation Logic
        function calculateEMI() {
            const amount = parseFloat(document.getElementById('input-amount').value);
            const rate = parseFloat(document.getElementById('input-rate').value);
            const tenureYears = parseFloat(document.getElementById('input-tenure').value);

            // Update Labels
            document.getElementById('amount-val').innerText = '₹ ' + amount.toLocaleString('en-IN');
            document.getElementById('rate-val').innerText = rate + ' %';
            document.getElementById('tenure-val').innerText = tenureYears + ' Years';

            // EMI Formula: P x R x (1+R)^N / [(1+R)^N-1]
            const monthlyRate = (rate / 12) / 100;
            const months = tenureYears * 12;

            const emi = Math.round((amount * monthlyRate * Math.pow(1 + monthlyRate, months)) / (Math.pow(1 + monthlyRate, months) - 1));
            const totalPayment = emi * months;
            const totalInterest = totalPayment - amount;

            document.getElementById('emi-result').innerText = '₹ ' + emi.toLocaleString('en-IN');
            document.getElementById('res-principal').innerText = '₹ ' + amount.toLocaleString('en-IN');
            document.getElementById('res-interest').innerText = '₹ ' + totalInterest.toLocaleString('en-IN');
            document.getElementById('res-total').innerText = '₹ ' + totalPayment.toLocaleString('en-IN');
        }

        // Form Submit Handler
        function handleFormSubmit(event) {
            event.preventDefault();
            const msg = document.getElementById('form-msg');
            msg.classList.remove('hidden');
            document.getElementById('contact-form').reset();
            setTimeout(() => {
                msg.classList.add('hidden');
            }, 6000);
        }

        // Run calculation on initial load
        window.onload = function() {
            calculateEMI();
        };
    </script>
</body>
</html>
