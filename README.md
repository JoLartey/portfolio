# portfolio

```html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Joana Adjarkie Lartey — Data Analyst | SQL, Excel, Power BI</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Chart.js for Interactive Data Visualizations -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        slate: {
                            850: '#172033',
                            900: '#0f172a',
                            950: '#080d1a',
                        },
                        brand: {
                            50: '#eff6ff',
                            100: '#dbeafe',
                            500: '#3b82f6',
                            600: '#2563eb',
                            700: '#1d4ed8',
                            900: '#1e3a8a',
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-300 antialiased selection:bg-brand-600 selection:text-white">

    <!-- Top Navigation Bar -->
    <header class="sticky top-0 z-40 w-full backdrop-blur-md bg-white/80 dark:bg-slate-950/80 border-b border-slate-200 dark:border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <!-- Brand / Logo -->
            <a href="#" class="flex items-center gap-2.5 group">
                <div class="w-9 h-9 rounded-xl bg-slate-900 dark:bg-brand-600 text-white flex items-center justify-center font-mono font-bold text-sm shadow-sm group-hover:scale-105 transition-transform">
                    <span id="nav-initials">JL</span>
                </div>
                <span id="nav-name" class="font-bold text-slate-900 dark:text-white tracking-tight">Joana Adjarkie Lartey</span>
            </a>

            <!-- Desktop Navigation Links -->
            <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-slate-600 dark:text-slate-300">
                <a href="#skills" class="hover:text-brand-600 dark:hover:text-brand-400 transition-colors">Competencies</a>
                <a href="#projects" class="hover:text-brand-600 dark:hover:text-brand-400 transition-colors">Case Studies</a>
                <a href="#experience" class="hover:text-brand-600 dark:hover:text-brand-400 transition-colors">Experience</a>
                <a href="#credentials" class="hover:text-brand-600 dark:hover:text-brand-400 transition-colors">Credentials</a>
                <a href="#contact" class="hover:text-brand-600 dark:hover:text-brand-400 transition-colors">Contact</a>
            </nav>

            <!-- Action Controls -->
            <div class="flex items-center gap-2 sm:gap-3">
                <!-- Customize Portfolio Toggle -->
                <button onclick="toggleCustomizeDrawer()" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-50 text-brand-700 hover:bg-brand-100 dark:bg-brand-900/40 dark:text-brand-300 dark:hover:bg-brand-900/60 border border-brand-200 dark:border-brand-800 transition-all shadow-sm" title="Live Edit Portfolio">
                    <i data-lucide="sliders-horizontal" class="w-3.5 h-3.5"></i>
                    <span class="hidden sm:inline">Customize</span>
                </button>

                <!-- Theme Toggle -->
                <button onclick="toggleTheme()" aria-label="Toggle Dark Mode" class="p-2 rounded-lg text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors">
                    <i data-lucide="sun" class="w-4 h-4 hidden dark:block"></i>
                    <i data-lucide="moon" class="w-4 h-4 block dark:hidden"></i>
                </button>

                <!-- Mobile Menu Button -->
                <button onclick="toggleMobileMenu()" aria-label="Open Menu" class="md:hidden p-2 rounded-lg text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="menu" class="w-5 h-5"></i>
                </button>
            </div>
        </div>

        <!-- Mobile Dropdown Navigation -->
        <div id="mobile-menu" class="hidden md:hidden border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 px-4 py-3 space-y-2">
            <a href="#skills" onclick="toggleMobileMenu()" class="block py-2 text-sm font-medium text-slate-700 dark:text-slate-200">Competencies</a>
            <a href="#projects" onclick="toggleMobileMenu()" class="block py-2 text-sm font-medium text-slate-700 dark:text-slate-200">Case Studies</a>
            <a href="#experience" onclick="toggleMobileMenu()" class="block py-2 text-sm font-medium text-slate-700 dark:text-slate-200">Experience</a>
            <a href="#credentials" onclick="toggleMobileMenu()" class="block py-2 text-sm font-medium text-slate-700 dark:text-slate-200">Credentials</a>
            <a href="#contact" onclick="toggleMobileMenu()" class="block py-2 text-sm font-medium text-slate-700 dark:text-slate-200">Contact</a>
        </div>
    </header>

    <main>
        <!-- 1. HERO SECTION -->
        <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-28 border-b border-slate-200 dark:border-slate-800/80">
            <!-- Subtle Background Grid Pattern -->
            <div class="absolute inset-0 -z-10 bg-[linear-gradient(to_right,#80808012_1px,transparent_1px),linear-gradient(to_bottom,#80808012_1px,transparent_1px)] bg-[size:24px_24px]"></div>

            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                    <!-- Left Copy Column -->
                    <div class="lg:col-span-7 space-y-6">
                        <!-- Availability Badge -->
                        <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-emerald-50 dark:bg-emerald-950/60 border border-emerald-200 dark:border-emerald-800/80 text-emerald-700 dark:text-emerald-300 text-xs font-semibold tracking-wide">
                            <span class="relative flex h-2 w-2">
                                <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                                <span class="relative inline-flex rounded-full h-2 w-2 bg-emerald-500"></span>
                            </span>
                            <span id="hero-status">Available Now · Senior Data Analyst, BI &amp; Risk Analytics</span>
                        </div>

                        <!-- Name & Headline -->
                        <div class="space-y-3">
                            <h1 id="hero-name" class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-slate-900 dark:text-white leading-[1.1]">
                                Joana Adjarkie Lartey
                            </h1>
                            <p id="hero-role" class="text-xl sm:text-2xl font-semibold text-brand-600 dark:text-brand-400">
                                Data Analyst | SQL, Excel, Power BI | Turning Data into Insights that Drive Business Decisions
                            </p>
                        </div>

                        <!-- Executive Summary -->
                        <p id="hero-bio" class="text-base sm:text-lg text-slate-600 dark:text-slate-300 leading-relaxed max-w-2xl">
                            Business-focused Data &amp; Analytics professional with an actuarial science foundation, an MSc in Business Information Systems, and cross-functional experience spanning Scottish Widows (Lloyds Banking Group), Marwilak Foundation, freelance analytics, and public-sector financial reconciliation. Skilled in Power BI, SQL, Python, and Excel/Power Query within FCA/Consumer Duty and financial control environments.
                        </p>

                        <!-- Primary CTAs -->
                        <div class="flex flex-wrap items-center gap-4 pt-2">
                            <a href="#projects" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-slate-900 hover:bg-slate-800 dark:bg-brand-600 dark:hover:bg-brand-500 text-white font-semibold text-sm shadow-lg shadow-slate-900/10 dark:shadow-brand-600/20 transition-all">
                                <span>View Case Studies</span>
                                <i data-lucide="arrow-down-right" class="w-4 h-4"></i>
                            </a>

                            <button onclick="downloadMockResume()" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white dark:bg-slate-900 hover:bg-slate-50 dark:hover:bg-slate-800 text-slate-900 dark:text-white font-semibold text-sm border border-slate-300 dark:border-slate-700 shadow-sm transition-all">
                                <i data-lucide="file-text" class="w-4 h-4 text-slate-500"></i>
                                <span>Download Resume</span>
                            </button>

                            <a href="#contact" class="inline-flex items-center justify-center gap-2 px-4 py-3.5 rounded-xl text-slate-600 dark:text-slate-300 hover:text-brand-600 dark:hover:text-brand-400 font-semibold text-sm transition-colors">
                                <span>Contact</span>
                            </a>
                        </div>

                        <!-- Quick Social Links -->
                        <div class="flex items-center gap-5 pt-4 text-sm text-slate-500 dark:text-slate-400">
                            <a id="hero-github" href="https://github.com" target="_blank" rel="noopener" class="inline-flex items-center gap-1.5 hover:text-slate-900 dark:hover:text-white transition-colors">
                                <i data-lucide="github" class="w-4 h-4"></i>
                                <span>GitHub</span>
                            </a>
                            <a id="hero-linkedin" href="https://www.linkedin.com/in/joanalartey1" target="_blank" rel="noopener" class="inline-flex items-center gap-1.5 hover:text-slate-900 dark:hover:text-white transition-colors">
                                <i data-lucide="linkedin" class="w-4 h-4"></i>
                                <span>LinkedIn</span>
                            </a>
                            <span class="inline-flex items-center gap-1.5">
                                <i data-lucide="map-pin" class="w-4 h-4"></i>
                                <span id="hero-location">Edinburgh, UK · Hybrid, Remote &amp; Relocation Ready</span>
                            </span>
                        </div>
                    </div>

                    <!-- Right Executive Impact Summary Card -->
                    <div class="lg:col-span-5">
                        <div class="rounded-2xl bg-slate-900 text-white p-6 sm:p-8 shadow-2xl border border-slate-800 relative overflow-hidden">
                            <div class="flex items-center justify-between border-b border-slate-800 pb-4 mb-6">
                                <div class="flex items-center gap-2">
                                    <span class="w-2.5 h-2.5 rounded-full bg-rose-500"></span>
                                    <span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span>
                                    <span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
                                    <span class="ml-2 font-mono text-xs text-slate-400">cv_impact_metrics.sql</span>
                                </div>
                                <span class="text-xs font-mono px-2 py-0.5 rounded bg-slate-800 text-brand-400">Verified Impact</span>
                            </div>

                            <div class="grid grid-cols-2 gap-4 mb-6">
                                <div class="p-4 rounded-xl bg-slate-800/70 border border-slate-700/60">
                                    <p class="text-xs text-slate-400 font-medium uppercase tracking-wider">Complaint Time</p>
                                    <p class="text-2xl sm:text-3xl font-extrabold text-emerald-400 mt-1">~18%</p>
                                    <p class="text-xs text-slate-400 mt-1">Faster resolution handling</p>
                                </div>
                                <div class="p-4 rounded-xl bg-slate-800/70 border border-slate-700/60">
                                    <p class="text-xs text-slate-400 font-medium uppercase tracking-wider">Reporting Prep</p>
                                    <p class="text-2xl sm:text-3xl font-extrabold text-brand-400 mt-1">-40%</p>
                                    <p class="text-xs text-slate-400 mt-1">Power Query pipeline automation</p>
                                </div>
                                <div class="p-4 rounded-xl bg-slate-800/70 border border-slate-700/60">
                                    <p class="text-xs text-slate-400 font-medium uppercase tracking-wider">Reconciliation</p>
                                    <p class="text-2xl sm:text-3xl font-extrabold text-amber-400 mt-1">-30%</p>
                                    <p class="text-xs text-slate-400 mt-1">Month-end time · 100% audit fit</p>
                                </div>
                                <div class="p-4 rounded-xl bg-slate-800/70 border border-slate-700/60">
                                    <p class="text-xs text-slate-400 font-medium uppercase tracking-wider">Client Decisions</p>
                                    <p class="text-2xl sm:text-3xl font-extrabold text-purple-400 mt-1">+20%</p>
                                    <p class="text-xs text-slate-400 mt-1">Data-driven (+15% efficiency)</p>
                                </div>
                            </div>

                            <div class="font-mono text-xs text-slate-300 bg-slate-950/90 p-4 rounded-xl border border-slate-800 leading-relaxed">
                                <span class="text-brand-400">SELECT</span> domain, automation_gain, governance_standard<br>
                                <span class="text-brand-400">FROM</span> career_impact_log<br>
                                <span class="text-brand-400">WHERE</span> regulated_or_board_ready = <span class="text-emerald-400">TRUE</span><br>
                                <span class="text-brand-400">ORDER BY</span> commercial_value <span class="text-brand-400">DESC</span>;
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 2. INTERACTIVE SKILLS & TECH STACK MATRIX -->
        <section id="skills" class="py-20 bg-white dark:bg-slate-900/40 border-b border-slate-200 dark:border-slate-800">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-12">
                    <div>
                        <p class="text-xs font-bold uppercase tracking-widest text-brand-600 dark:text-brand-400 mb-2">Core Competencies &amp; Proficiency</p>
                        <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 dark:text-white">Skills &amp; Tech Stack Matrix</h2>
                    </div>
                    <p class="text-sm text-slate-600 dark:text-slate-400 max-w-md">
                        Click any competency pill to filter matching case studies below. Proficiency levels reflect hands-on CV delivery.
                    </p>
                </div>

                <!-- 4 Categorized Competency Cards -->
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                    <!-- Category 1: Data Analytics & Business Intelligence -->
                    <div class="rounded-2xl p-6 bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm hover:border-brand-500/50 transition-colors">
                        <div class="w-10 h-10 rounded-xl bg-blue-100 dark:bg-blue-950 text-blue-600 dark:text-blue-400 flex items-center justify-center mb-4">
                            <i data-lucide="bar-chart-3" class="w-5 h-5"></i>
                        </div>
                        <h3 class="font-bold text-slate-900 dark:text-white text-lg mb-1">Data Analytics &amp; BI</h3>
                        <p class="text-xs text-slate-500 dark:text-slate-400 mb-4">Dashboards, MI reporting, KPIs &amp; ETL queries</p>
                        <div class="flex flex-wrap gap-2">
                            <button onclick="filterProjectsBySkill('BI Dashboard')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">Power BI · Advanced</button>
                            <button onclick="filterProjectsBySkill('BI Dashboard')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">Excel &amp; Power Query · Advanced</button>
                            <button onclick="filterProjectsBySkill('BI Dashboard')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">DAX · Intermediate</button>
                            <button onclick="filterProjectsBySkill('SQL')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">SQL · Beg/Int</button>
                            <button onclick="filterProjectsBySkill('Python')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">Python · Intermediate</button>
                            <button onclick="filterProjectsBySkill('BI Dashboard')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">Tableau · Beg/Int</button>
                            <button onclick="filterProjectsBySkill('BI Dashboard')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">VBA · Beginner</button>
                        </div>
                    </div>

                    <!-- Category 2: Finance & Risk -->
                    <div class="rounded-2xl p-6 bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm hover:border-brand-500/50 transition-colors">
                        <div class="w-10 h-10 rounded-xl bg-emerald-100 dark:bg-emerald-950 text-emerald-600 dark:text-emerald-400 flex items-center justify-center mb-4">
                            <i data-lucide="shield-check" class="w-5 h-5"></i>
                        </div>
                        <h3 class="font-bold text-slate-900 dark:text-white text-lg mb-1">Finance &amp; Risk</h3>
                        <p class="text-xs text-slate-500 dark:text-slate-400 mb-4">Actuarial foundation, controls &amp; regulation</p>
                        <div class="flex flex-wrap gap-2">
                            <button onclick="filterProjectsBySkill('Python')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">Actuarial Modelling</button>
                            <button onclick="filterProjectsBySkill('SQL')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">Reconciliation &amp; Controls</button>
                            <button onclick="filterProjectsBySkill('BI Dashboard')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">Budget &amp; Variance</button>
                            <button onclick="filterProjectsBySkill('All')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">FCA / Consumer Duty</button>
                            <button onclick="filterProjectsBySkill('All')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">AML &amp; Risk Assessment</button>
                        </div>
                    </div>

                    <!-- Category 3: AI & Automation -->
                    <div class="rounded-2xl p-6 bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm hover:border-brand-500/50 transition-colors">
                        <div class="w-10 h-10 rounded-xl bg-amber-100 dark:bg-amber-950 text-amber-600 dark:text-amber-400 flex items-center justify-center mb-4">
                            <i data-lucide="bot" class="w-5 h-5"></i>
                        </div>
                        <h3 class="font-bold text-slate-900 dark:text-white text-lg mb-1">AI &amp; Automation</h3>
                        <p class="text-xs text-slate-500 dark:text-slate-400 mb-4">Workflow automation &amp; decision support</p>
                        <div class="flex flex-wrap gap-2">
                            <button onclick="filterProjectsBySkill('Python')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">Generative AI / ChatGPT · Adv</button>
                            <button onclick="filterProjectsBySkill('BI Dashboard')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">Microsoft Copilot · Int</button>
                            <button onclick="filterProjectsBySkill('BI Dashboard')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">Power Automate · Beg</button>
                            <button onclick="filterProjectsBySkill('Python')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">ML Fundamentals · Beg</button>
                            <button onclick="filterProjectsBySkill('SQL')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">Azure · Beg</button>
                        </div>
                    </div>

                    <!-- Category 4: Business & Stakeholder Management -->
                    <div class="rounded-2xl p-6 bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm hover:border-brand-500/50 transition-colors">
                        <div class="w-10 h-10 rounded-xl bg-purple-100 dark:bg-purple-950 text-purple-600 dark:text-purple-400 flex items-center justify-center mb-4">
                            <i data-lucide="users" class="w-5 h-5"></i>
                        </div>
                        <h3 class="font-bold text-slate-900 dark:text-white text-lg mb-1">Business &amp; Leadership</h3>
                        <p class="text-xs text-slate-500 dark:text-slate-400 mb-4">Executive briefings, governance &amp; coaching</p>
                        <div class="flex flex-wrap gap-2">
                            <button onclick="filterProjectsBySkill('BI Dashboard')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">Stakeholder Engagement</button>
                            <button onclick="filterProjectsBySkill('All')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">Process Improvement</button>
                            <button onclick="filterProjectsBySkill('Python')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">Decision Support</button>
                            <button onclick="filterProjectsBySkill('All')" class="skill-pill px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:border-brand-500 hover:text-brand-600 dark:hover:text-brand-400 transition-all">M365 &amp; Google Workspace · Adv</button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. FEATURED CASE STUDIES -->
                    <!-- PROJECT 1: POWER BI & POWER QUERY -->
                    <article data-categories="BI Dashboard,SQL" class="project-card flex flex-col justify-between rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm hover:shadow-xl transition-all duration-300 overflow-hidden">
                        <div>
                            <!-- Top Card Header -->
                            <div class="p-6 pb-4">
                                <div class="flex items-center justify-between gap-2 mb-3">
                                    <div class="flex flex-wrap gap-1.5">
                                        <span class="px-2.5 py-0.5 rounded-md text-xs font-semibold bg-amber-50 dark:bg-amber-950 text-amber-700 dark:text-amber-300 border border-amber-200/60 dark:border-amber-800">BI Dashboard</span>
                                        <span class="px-2.5 py-0.5 rounded-md text-xs font-semibold bg-blue-50 dark:bg-blue-950 text-blue-700 dark:text-blue-300 border border-blue-200/60 dark:border-blue-800">SQL</span>
                                    </div>
                                    <span class="text-xs font-mono text-slate-400">Power BI · Power Query</span>
                                </div>

                                <h3 class="text-xl font-bold text-slate-900 dark:text-white leading-snug mb-2">
                                    Multi-Initiative KPI Reporting &amp; Power Query Automation
                                </h3>
                                <p class="text-sm text-slate-600 dark:text-slate-400">
                                    <strong class="text-slate-900 dark:text-slate-200">Key Finding:</strong> Automated Excel Power Query reporting pipelines cut manual prep time by <span class="text-emerald-600 dark:text-emerald-400 font-semibold">40%</span> while Power BI KPI views aligned board &amp; funder decisions across five initiatives.
                                </p>
                            </div>

                            <!-- Interactive Initiative & Reporting Efficiency Matrix -->
                            <div class="px-6 py-4 bg-slate-50 dark:bg-slate-950/60 border-y border-slate-200/80 dark:border-slate-800">
                                <div class="flex items-center justify-between mb-2">
                                    <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">5-Initiative KPI &amp; Prep Time Matrix</span>
                                    <span class="text-xs font-mono text-emerald-600 dark:text-emerald-400">-40% Manual Prep</span>
                                </div>
                                <div class="grid grid-cols-5 gap-1.5 text-center font-mono text-xs mt-3">
                                    <div class="text-slate-400 text-[10px]">Stream</div>
                                    <div class="text-slate-400 text-[10px]">Init 1</div>
                                    <div class="text-slate-400 text-[10px]">Init 2</div>
                                    <div class="text-slate-400 text-[10px]">Init 3</div>
                                    <div class="text-slate-400 text-[10px]">Init 4-5</div>

                                    <div class="py-1.5 text-slate-600 dark:text-slate-400 font-semibold">KPI Target</div>
                                    <div class="py-1.5 rounded bg-brand-600 text-white">96%</div>
                                    <div class="py-1.5 rounded bg-brand-500/80 text-white">92%</div>
                                    <div class="py-1.5 rounded bg-brand-500/60 text-slate-900 dark:text-white">89%</div>
                                    <div class="py-1.5 rounded bg-brand-500/45 text-slate-900 dark:text-white">94%</div>

                                    <div class="py-1.5 text-slate-600 dark:text-slate-400 font-semibold">Pre-PQ</div>
                                    <div class="py-1.5 rounded bg-rose-500/75 text-white">6.0h</div>
                                    <div class="py-1.5 rounded bg-rose-500/65 text-white">4.5h</div>
                                    <div class="py-1.5 rounded bg-rose-500/55 text-slate-900 dark:text-white">5.0h</div>
                                    <div class="py-1.5 rounded bg-rose-500/45 text-slate-900 dark:text-white">4.5h</div>

                                    <div class="py-1.5 text-slate-600 dark:text-slate-400 font-semibold">Post-PQ</div>
                                    <div class="py-1.5 rounded bg-emerald-500/85 text-white">3.6h</div>
                                    <div class="py-1.5 rounded bg-emerald-500/75 text-white">2.7h</div>
                                    <div class="py-1.5 rounded bg-emerald-500/65 text-slate-900 dark:text-white">3.0h</div>
                                    <div class="py-1.5 rounded bg-emerald-500/55 text-slate-900 dark:text-white">2.7h</div>
                                </div>
                                <p class="text-[11px] text-slate-500 mt-2">Standardised board briefings &amp; safeguarding risk governance.</p>
                            </div>
                        </div>

                        <!-- Bottom Actions -->
                        <div class="p-6 pt-4 flex items-center justify-between gap-3">
                            <button onclick="openCaseStudyModal(0)" class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 dark:bg-brand-600 dark:hover:bg-brand-500 text-white text-xs font-semibold transition-colors">
                                <i data-lucide="book-open" class="w-3.5 h-3.5"></i>
                                <span>Deep-Dive Analysis</span>
                            </button>
                            <a href="https://github.com" target="_blank" rel="noopener" class="p-2.5 rounded-xl border border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-600 dark:text-slate-300 transition-colors" title="View BI & Query Notes">
                                <i data-lucide="github" class="w-4 h-4"></i>
                            </a>
                            <button onclick="openCaseStudyModal(0)" class="p-2.5 rounded-xl border border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-600 dark:text-slate-300 transition-colors" title="Open Case Study">
                                <i data-lucide="external-link" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </article>

                    <!-- PROJECT 2: PYTHON & STATISTICAL ANALYSIS -->
                    <article data-categories="Python" class="project-card flex flex-col justify-between rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm hover:shadow-xl transition-all duration-300 overflow-hidden">
                        <div>
                            <!-- Top Card Header -->
                            <div class="p-6 pb-4">
                                <div class="flex items-center justify-between gap-2 mb-3">
                                    <div class="flex flex-wrap gap-1.5">
                                        <span class="px-2.5 py-0.5 rounded-md text-xs font-semibold bg-emerald-50 dark:bg-emerald-950 text-emerald-700 dark:text-emerald-300 border border-emerald-200/60 dark:border-emerald-800">Python</span>
                                        <span class="px-2.5 py-0.5 rounded-md text-xs font-semibold bg-purple-50 dark:bg-purple-950 text-purple-700 dark:text-purple-300 border border-purple-200/60 dark:border-purple-800">EDA &amp; BI</span>
                                    </div>
                                    <span class="text-xs font-mono text-slate-400">Pandas · Matplotlib</span>
                                </div>

                                <h3 class="text-xl font-bold text-slate-900 dark:text-white leading-snug mb-2">
                                    Exploratory Analytics &amp; Decision-Support Visuals
                                </h3>
                                <p class="text-sm text-slate-600 dark:text-slate-400">
                                    <strong class="text-slate-900 dark:text-slate-200">Key Finding:</strong> Cleaned multi-source datasets and delivered Python &amp; BI visuals that drove a <span class="text-emerald-600 dark:text-emerald-400 font-semibold">+20% rise in client data-driven decisions</span> and <span class="text-emerald-600 dark:text-emerald-400 font-semibold">+15% operational efficiency</span>.
                                </p>
                            </div>

                            <!-- Interactive Chart.js Preview -->
                            <div class="px-6 py-4 bg-slate-50 dark:bg-slate-950/60 border-y border-slate-200/80 dark:border-slate-800">
                                <div class="flex items-center justify-between mb-2">
                                    <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">Client Impact Benchmark (%)</span>
                                    <span class="text-xs font-mono px-2 py-0.5 rounded bg-emerald-100 dark:bg-emerald-950 text-emerald-700 dark:text-emerald-300">UK &amp; Ghana Clients</span>
                                </div>
                                <div class="h-36 w-full relative">
                                    <canvas id="abTestChart"></canvas>
                                </div>
                            </div>
                        </div>

                        <!-- Bottom Actions -->
                        <div class="p-6 pt-4 flex items-center justify-between gap-3">
                            <button onclick="openCaseStudyModal(1)" class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 dark:bg-brand-600 dark:hover:bg-brand-500 text-white text-xs font-semibold transition-colors">
                                <i data-lucide="book-open" class="w-3.5 h-3.5"></i>
                                <span>Deep-Dive Analysis</span>
                            </button>
                            <a href="https://github.com" target="_blank" rel="noopener" class="p-2.5 rounded-xl border border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-600 dark:text-slate-300 transition-colors" title="View Python Workflow">
                                <i data-lucide="github" class="w-4 h-4"></i>
                            </a>
                            <button onclick="openCaseStudyModal(1)" class="p-2.5 rounded-xl border border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-600 dark:text-slate-300 transition-colors" title="Open Case Study">
                                <i data-lucide="external-link" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </article>

                    <!-- PROJECT 3: FINANCIAL RECONCILIATION & VBA AUTOMATION -->
                    <article data-categories="BI Dashboard,SQL" class="project-card flex flex-col justify-between rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm hover:shadow-xl transition-all duration-300 overflow-hidden">
                        <div>
                            <!-- Top Card Header -->
                            <div class="p-6 pb-4">
                                <div class="flex items-center justify-between gap-2 mb-3">
                                    <div class="flex flex-wrap gap-1.5">
                                        <span class="px-2.5 py-0.5 rounded-md text-xs font-semibold bg-amber-50 dark:bg-amber-950 text-amber-700 dark:text-amber-300 border border-amber-200/60 dark:border-amber-800">BI Dashboard</span>
                                        <span class="px-2.5 py-0.5 rounded-md text-xs font-semibold bg-blue-50 dark:bg-blue-950 text-blue-700 dark:text-blue-300 border border-amber-200/60 dark:border-blue-800">Finance &amp; Controls</span>
                                    </div>
                                    <span class="text-xs font-mono text-slate-400">Excel · VBA · Audit</span>
                                </div>

                                <h3 class="text-xl font-bold text-slate-900 dark:text-white leading-snug mb-2">
                                    Month-End Reconciliation Automation &amp; Budget Variance
                                </h3>
                                <p class="text-sm text-slate-600 dark:text-slate-400">
                                    <strong class="text-slate-900 dark:text-slate-200">Key Finding:</strong> Excel macros, pivot tables, and VBA cut month-end reconciliation time by <span class="text-emerald-600 dark:text-emerald-400 font-semibold">30%</span> while sustaining <span class="text-emerald-600 dark:text-emerald-400 font-semibold">100% accuracy</span> and audit compliance across cost centres.
                                </p>
                            </div>

                            <!-- Interactive KPI Widget with Region/Quarter Toggles -->
                            <div class="px-6 py-4 bg-slate-50 dark:bg-slate-950/60 border-y border-slate-200/80 dark:border-slate-800">
                                <div class="flex items-center justify-between gap-2 mb-3">
                                    <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">Cost Centre Control Preview</span>
                                    <div class="flex gap-1.5">
                                        <select id="kpi-region" onchange="updateInventoryWidget()" aria-label="Select Cost Centre Group" class="text-xs rounded-md bg-white dark:bg-slate-800 border border-slate-300 dark:border-slate-700 px-2 py-1 font-medium text-slate-700 dark:text-slate-200">
                                            <option value="UK">Cost Centres A-C</option>
                                            <option value="EU">Cost Centres D-F</option>
                                            <option value="ALL">All Cost Centres</option>
                                        </select>
                                        <select id="kpi-quarter" onchange="updateInventoryWidget()" aria-label="Select Close Cycle" class="text-xs rounded-md bg-white dark:bg-slate-800 border border-slate-300 dark:border-slate-700 px-2 py-1 font-medium text-slate-700 dark:text-slate-200">
                                            <option value="Q4">Close H2</option>
                                            <option value="Q3">Close H1</option>
                                        </select>
                                    </div>
                                </div>

                                <!-- Dynamic KPI Numbers -->
                                <div class="grid grid-cols-3 gap-2 text-center">
                                    <div class="p-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                                        <p class="text-[10px] uppercase text-slate-400 font-semibold">Close Cycle</p>
                                        <p id="widget-stock" class="text-sm sm:text-base font-extrabold text-amber-600 dark:text-amber-400 mt-0.5">-30%</p>
                                    </div>
                                    <div class="p-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                                        <p class="text-[10px] uppercase text-slate-400 font-semibold">Audit Match</p>
                                        <p id="widget-fill" class="text-sm sm:text-base font-extrabold text-emerald-600 dark:text-emerald-400 mt-0.5">100%</p>
                                    </div>
                                    <div class="p-2.5 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                                        <p class="text-[10px] uppercase text-slate-400 font-semibold">Variance Gap</p>
                                        <p id="widget-days" class="text-sm sm:text-base font-extrabold text-brand-600 dark:text-brand-400 mt-0.5">1.8%</p>
                                    </div>
                                </div>
                                <p class="text-[11px] text-slate-500 mt-2.5 flex items-center justify-between">
                                    <span>Toggle cost centre group &amp; cycle</span>
                                    <span class="font-mono text-emerald-600 dark:text-emerald-400">● Audit Trail</span>
                                </p>
                            </div>
                        </div>

                        <!-- Bottom Actions -->
                        <div class="p-6 pt-4 flex items-center justify-between gap-3">
                            <button onclick="openCaseStudyModal(2)" class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 dark:bg-brand-600 dark:hover:bg-brand-500 text-white text-xs font-semibold transition-colors">
                                <i data-lucide="book-open" class="w-3.5 h-3.5"></i>
                                <span>Deep-Dive Analysis</span>
                            </button>
                            <a href="https://github.com" target="_blank" rel="noopener" class="p-2.5 rounded-xl border border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-600 dark:text-slate-300 transition-colors" title="View Reconciliation Logic">
                                <i data-lucide="github" class="w-4 h-4"></i>
                            </a>
                            <button onclick="openCaseStudyModal(2)" class="p-2.5 rounded-xl border border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-600 dark:text-slate-300 transition-colors" title="Open Case Study">
                                <i data-lucide="external-link" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </article>

                </div>
            </div>
        </section>

        <!-- 4. EXPERIENCE & FILTERABLE ROLES TIMELINE -->
        <section id="experience" class="py-20 bg-white dark:bg-slate-900/40 border-b border-slate-200 dark:border-slate-800">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
                    <div>
                        <p class="text-xs font-bold uppercase tracking-widest text-brand-600 dark:text-brand-400 mb-2">Career Trajectory</p>
                        <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 dark:text-white">Professional Experience</h2>
                    </div>

                    <!-- Role Filter Pills -->
                    <div class="inline-flex flex-wrap gap-1.5 p-1.5 rounded-xl bg-slate-200/70 dark:bg-slate-900 border border-slate-200 dark:border-slate-800" role="tablist">
                        <button onclick="setRoleFilter('All Roles')" data-role-filter="All Roles" class="role-filter-btn px-3.5 py-2 rounded-lg text-xs font-semibold transition-all bg-white dark:bg-slate-800 text-slate-900 dark:text-white shadow-sm">
                            All Roles
                        </button>
                        <button onclick="setRoleFilter('Analytics & BI')" data-role-filter="Analytics & BI" class="role-filter-btn px-3.5 py-2 rounded-lg text-xs font-semibold transition-all text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white">
                            Analytics &amp; BI
                        </button>
                        <button onclick="setRoleFilter('Finance & Risk')" data-role-filter="Finance & Risk" class="role-filter-btn px-3.5 py-2 rounded-lg text-xs font-semibold transition-all text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white">
                            Finance &amp; Risk
                        </button>
                        <button onclick="setRoleFilter('Operations & Service')" data-role-filter="Operations & Service" class="role-filter-btn px-3.5 py-2 rounded-lg text-xs font-semibold transition-all text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white">
                            Operations &amp; Service
                        </button>
                    </div>
                </div>

                <!-- Primary Roles Timeline -->
                <div class="relative border-l-2 border-slate-200 dark:border-slate-800 ml-2.5 space-y-8">
                    <!-- Role 1: Scottish Widows (Lloyds Banking Group) -->
                    <div data-role-categories="Finance & Risk,Operations & Service" class="role-item relative pl-7">
                        <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-brand-600 ring-4 ring-white dark:ring-slate-950"></span>
                        <div class="p-5 sm:p-6 rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                            <div class="flex flex-wrap items-center justify-between gap-2 mb-1">
                                <h3 class="font-bold text-lg text-slate-900 dark:text-white">Scottish Widows (Lloyds Banking Group) — Senior Customer Service Advisor</h3>
                                <span class="text-xs font-mono font-semibold px-2.5 py-0.5 rounded-full bg-brand-50 dark:bg-brand-950 text-brand-700 dark:text-brand-300">Edinburgh, UK · Feb 2026 – Oct 2026</span>
                            </div>
                            <p class="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-3">FCA-Regulated Life, Pensions &amp; Investments · Consumer Duty &amp; AI Champion</p>
                            <ul class="space-y-2 text-sm text-slate-600 dark:text-slate-300 list-disc list-inside">
                                <li>Support non-advised, FCA-regulated customer interactions across Scottish Widows life, pensions and investment products, applying Consumer Duty and vulnerability frameworks to achieve good customer outcomes.</li>
                                <li>Use CRM and customer data to identify vulnerability indicators and customer needs, escalating emerging risk trends to risk and conduct dashboards.</li>
                                <li>Contribute to management information and complaint-handling workflows, identifying process improvements that contributed to reduced complaint resolution handling time by <strong>approximately 18%</strong>.</li>
                                <li>Act as digital champion within the team, coaching colleagues on AI-assisted decision-support tools and digital journeys introduced as part of the Scottish Widows / Lloyds transformation programme.</li>
                                <li>Synthesise customer feedback and operational data for product and process improvement discussions with senior managers while maintaining up-to-date knowledge of FCA regulations, AML and Consumer Duty.</li>
                            </ul>
                        </div>
                    </div>

                    <!-- Role 2: Marwilak Foundation -->
                    <div data-role-categories="Analytics & BI,Finance & Risk,Operations & Service" class="role-item relative pl-7">
                        <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-emerald-600 ring-4 ring-white dark:ring-slate-950"></span>
                        <div class="p-5 sm:p-6 rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                            <div class="flex flex-wrap items-center justify-between gap-2 mb-1">
                                <h3 class="font-bold text-lg text-slate-900 dark:text-white">Marwilak Foundation — Director II – Administration</h3>
                                <span class="text-xs font-mono font-semibold px-2.5 py-0.5 rounded-full bg-emerald-50 dark:bg-emerald-950 text-emerald-700 dark:text-emerald-300">Edinburgh, UK · Mar 2023 – Present</span>
                            </div>
                            <p class="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-3">Power BI KPIs · Power Query Automation · Safeguarding Risk Governance</p>
                            <ul class="space-y-2 text-sm text-slate-600 dark:text-slate-300 list-disc list-inside">
                                <li>Lead operational coordination and programme administration for a community foundation, supporting strategic planning, stakeholder engagement and fundraising support.</li>
                                <li>Design and maintain Power BI performance dashboards tracking KPIs across five community initiatives, enabling data-driven resource allocation and funder impact reporting.</li>
                                <li>Build automated reporting pipelines in Excel Power Query, reducing manual preparation time by <strong>40%</strong> and improving data reliability for board-level reporting.</li>
                                <li>Develop a safeguarding-aligned risk assessment framework adopted organisation-wide to strengthen compliance and programme governance, plus executive briefings for board and external stakeholders.</li>
                            </ul>
                        </div>
                    </div>

                    <!-- Role 3: W Edinburgh -->
                    <div data-role-categories="Operations & Service" class="role-item relative pl-7">
                        <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-amber-500 ring-4 ring-white dark:ring-slate-950"></span>
                        <div class="p-5 sm:p-6 rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                            <div class="flex flex-wrap items-center justify-between gap-2 mb-1">
                                <h3 class="font-bold text-lg text-slate-900 dark:text-white">W Edinburgh — Guest Experience Expert</h3>
                                <span class="text-xs font-mono font-semibold px-2.5 py-0.5 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300">Edinburgh, UK · Apr 2025 – Feb 2026</span>
                            </div>
                            <p class="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-3">Multi-Channel Service · Operational Logging · POS &amp; Process Compliance</p>
                            <ul class="space-y-2 text-sm text-slate-600 dark:text-slate-300 list-disc list-inside">
                                <li>Managed multi-channel guest communications via telephone, email, chat and mobile, resolving complex queries and maintaining high service standards.</li>
                                <li>Processed and logged guest requests in operational systems, ensuring accurate data entry and cross-departmental coordination.</li>
                                <li>Handled point-of-sale and room service transactions with attention to detail and process compliance in a fast-paced environment.</li>
                            </ul>
                        </div>
                    </div>

                    <!-- Role 4: Freelance / Independent Projects -->
                    <div data-role-categories="Analytics & BI" class="role-item relative pl-7">
                        <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-purple-600 ring-4 ring-white dark:ring-slate-950"></span>
                        <div class="p-5 sm:p-6 rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                            <div class="flex flex-wrap items-center justify-between gap-2 mb-1">
                                <h3 class="font-bold text-lg text-slate-900 dark:text-white">Freelance / Independent Projects — Data Analyst</h3>
                                <span class="text-xs font-mono font-semibold px-2.5 py-0.5 rounded-full bg-purple-50 dark:bg-purple-950 text-purple-700 dark:text-purple-300">UK / Ghana · Jan 2021 – Feb 2023</span>
                            </div>
                            <p class="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-3">EDA · Python (pandas, matplotlib) · Power BI &amp; Tableau Visualisations</p>
                            <ul class="space-y-2 text-sm text-slate-600 dark:text-slate-300 list-disc list-inside">
                                <li>Conducted exploratory data analysis across diverse business and policy datasets, identifying trends and patterns to inform client decision-making.</li>
                                <li>Built Python (pandas, matplotlib) and Power BI / Tableau visualisations for client presentations, contributing to a <strong>20% increase</strong> in data-driven decision-making reported by clients.</li>
                                <li>Cleaned and preprocessed large datasets to ensure analytical accuracy and collaborated with stakeholders to deliver a <strong>15% improvement</strong> in operational efficiency across engagements.</li>
                            </ul>
                        </div>
                    </div>

                    <!-- Role 5: Accra Metropolitan Assembly -->
                    <div data-role-categories="Finance & Risk,Analytics & BI" class="role-item relative pl-7">
                        <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-slate-500 ring-4 ring-white dark:ring-slate-950"></span>
                        <div class="p-5 sm:p-6 rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                            <div class="flex flex-wrap items-center justify-between gap-2 mb-1">
                                <h3 class="font-bold text-lg text-slate-900 dark:text-white">Accra Metropolitan Assembly — Accounts Assistant (Reconciliation)</h3>
                                <span class="text-xs font-mono font-semibold px-2.5 py-0.5 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300">Accra, Ghana · Sep 2017 – Sep 2022</span>
                            </div>
                            <p class="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-3">Financial Controls · Excel Macros, Pivot Tables &amp; VBA · Budget Variance</p>
                            <ul class="space-y-2 text-sm text-slate-600 dark:text-slate-300 list-disc list-inside">
                                <li>Reconciled bank statements and cash books across multiple departmental cost centres, maintaining <strong>100% accuracy</strong> and full audit compliance.</li>
                                <li>Introduced Excel automation using macros, pivot tables and VBA, reducing month-end reconciliation time by <strong>30%</strong> and strengthening audit-trail integrity.</li>
                                <li>Provided data-driven insight for budget forecasting and variance analysis, liaised with internal audit and compliance teams on risk mitigation controls, and mentored national service personnel and interns.</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Expandable Additional Experience Accordion -->
                <div class="mt-8 rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 overflow-hidden">
                    <button onclick="toggleAdditionalExperience()" aria-expanded="false" id="additional-exp-btn" class="w-full px-6 py-4 flex items-center justify-between text-left hover:bg-slate-100/70 dark:hover:bg-slate-800/50 transition-colors">
                        <div class="flex items-center gap-2.5">
                            <i data-lucide="layers" class="w-4 h-4 text-brand-600"></i>
                            <span class="font-bold text-sm sm:text-base text-slate-900 dark:text-white">Additional Experience (Argos · Call-In Homecare Ltd · YEAH · Unibank Ghana)</span>
                        </div>
                        <i id="additional-exp-chevron" data-lucide="chevron-down" class="w-5 h-5 text-slate-500 transition-transform duration-200"></i>
                    </button>
                    <div id="additional-exp-panel" class="hidden px-6 pb-6 pt-2 border-t border-slate-200/80 dark:border-slate-800">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 text-sm">
                            <div class="p-4 rounded-xl bg-white dark:bg-slate-950/60 border border-slate-200 dark:border-slate-800">
                                <p class="font-bold text-slate-900 dark:text-white">Stock Assistant — Argos</p>
                                <p class="text-xs font-mono text-slate-500 mb-1.5">Edinburgh, UK · Aug 2024 – Jan 2025</p>
                                <p class="text-slate-600 dark:text-slate-300">Maintained stock accuracy and supported operational workflows in a fast-paced retail environment.</p>
                            </div>
                            <div class="p-4 rounded-xl bg-white dark:bg-slate-950/60 border border-slate-200 dark:border-slate-800">
                                <p class="font-bold text-slate-900 dark:text-white">Care Assistant — Call-In Homecare Ltd</p>
                                <p class="text-xs font-mono text-slate-500 mb-1.5">Edinburgh, UK · Feb 2023 – Dec 2024</p>
                                <p class="text-slate-600 dark:text-slate-300">Delivered personalised care support with accurate records and safeguarding compliance; collaborated with multidisciplinary teams to manage client risk.</p>
                            </div>
                            <div class="p-4 rounded-xl bg-white dark:bg-slate-950/60 border border-slate-200 dark:border-slate-800">
                                <p class="font-bold text-slate-900 dark:text-white">Advocate &amp; PA to President — Youth Empowerment and Advocacy Hub (YEAH)</p>
                                <p class="text-xs font-mono text-slate-500 mb-1.5">Accra, Ghana · Sep 2018 – Sep 2019</p>
                                <p class="text-slate-600 dark:text-slate-300">Maintained <strong>98% error-free</strong> document preparation and used data metrics to monitor advocacy impact.</p>
                            </div>
                            <div class="p-4 rounded-xl bg-white dark:bg-slate-950/60 border border-slate-200 dark:border-slate-800">
                                <p class="font-bold text-slate-900 dark:text-white">Bancassurance &amp; Front Desk Officer (Intern) — Unibank Ghana</p>
                                <p class="text-xs font-mono text-slate-500 mb-1.5">Accra, Ghana · Aug 2016</p>
                                <p class="text-slate-600 dark:text-slate-300">Delivered customer service in a regulated banking environment, achieving <strong>90% satisfaction</strong> and supporting policy sales growth.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 5. CERTIFICATIONS, CREDENTIALS & EDUCATION SECTION -->
        <section id="credentials" class="py-20 border-b border-slate-200 dark:border-slate-800">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
                    <div>
                        <p class="text-xs font-bold uppercase tracking-widest text-brand-600 dark:text-brand-400 mb-2">Qualifications &amp; Continuous Learning</p>
                        <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 dark:text-white">Certifications, Credentials &amp; Education</h2>
                    </div>

                    <!-- Certification Filter Pills -->
                    <div class="inline-flex flex-wrap gap-1.5 p-1.5 rounded-xl bg-slate-200/70 dark:bg-slate-900 border border-slate-200 dark:border-slate-800" role="tablist">
                        <button onclick="setCertFilter('All')" data-cert-filter="All" class="cert-filter-btn px-3.5 py-2 rounded-lg text-xs font-semibold transition-all bg-white dark:bg-slate-800 text-slate-900 dark:text-white shadow-sm">
                            All
                        </button>
                        <button onclick="setCertFilter('Completed')" data-cert-filter="Completed" class="cert-filter-btn px-3.5 py-2 rounded-lg text-xs font-semibold transition-all text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white">
                            Completed
                        </button>
                        <button onclick="setCertFilter('CPD & In Progress')" data-cert-filter="CPD & In Progress" class="cert-filter-btn px-3.5 py-2 rounded-lg text-xs font-semibold transition-all text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white">
                            CPD &amp; In Progress
                        </button>
                    </div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-10">
                    <!-- Certifications & Professional Development (7 Cols) -->
                    <div class="lg:col-span-7 space-y-4">
                        <h3 class="text-sm font-bold uppercase tracking-wider text-slate-500 flex items-center gap-2 mb-2">
                            <i data-lucide="award" class="w-4 h-4 text-brand-600"></i>
                            <span>Certifications &amp; Professional Development</span>
                        </h3>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div data-cert-status="Completed" class="cert-card p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
                                <span class="inline-block text-[11px] font-mono font-semibold px-2.5 py-0.5 rounded-full bg-emerald-50 dark:bg-emerald-950 text-emerald-700 dark:text-emerald-300 mb-2">Completed</span>
                                <h4 class="font-bold text-slate-900 dark:text-white">IBM SkillsBuild: Data Analytics</h4>
                                <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">IBM</p>
                            </div>

                            <div data-cert-status="Completed" class="cert-card p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
                                <span class="inline-block text-[11px] font-mono font-semibold px-2.5 py-0.5 rounded-full bg-emerald-50 dark:bg-emerald-950 text-emerald-700 dark:text-emerald-300 mb-2">Completed · Grade: Platinum</span>
                                <h4 class="font-bold text-slate-900 dark:text-white">Python for Data Science</h4>
                                <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">Coursera / Azubi Africa</p>
                            </div>

                            <div data-cert-status="CPD & In Progress" class="cert-card p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
                                <span class="inline-block text-[11px] font-mono font-semibold px-2.5 py-0.5 rounded-full bg-brand-50 dark:bg-brand-950 text-brand-700 dark:text-brand-300 mb-2">Ongoing CPD</span>
                                <h4 class="font-bold text-slate-900 dark:text-white">Consumer Duty &amp; Vulnerable Customer Frameworks</h4>
                                <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">Scottish Widows / Lloyds Banking Group (in-role)</p>
                            </div>

                            <div data-cert-status="CPD & In Progress" class="cert-card p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
                                <span class="inline-block text-[11px] font-mono font-semibold px-2.5 py-0.5 rounded-full bg-amber-50 dark:bg-amber-950 text-amber-700 dark:text-amber-300 mb-2">In Progress</span>
                                <h4 class="font-bold text-slate-900 dark:text-white">Microsoft Power BI Data Analyst Associate</h4>
                                <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">Microsoft Certification Track</p>
                            </div>

                            <div data-cert-status="CPD & In Progress" class="cert-card sm:col-span-2 p-5 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-sm">
                                <span class="inline-block text-[11px] font-mono font-semibold px-2.5 py-0.5 rounded-full bg-amber-50 dark:bg-amber-950 text-amber-700 dark:text-amber-300 mb-2">Exam Prep</span>
                                <h4 class="font-bold text-slate-900 dark:text-white">Microsoft Azure Fundamentals (AZ-900)</h4>
                                <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">Cloud &amp; Data Platform Foundations</p>
                            </div>
                        </div>
                    </div>

                    <!-- Academic Education Summary (5 Cols) -->
                    <div class="lg:col-span-5 space-y-4">
                        <h3 class="text-sm font-bold uppercase tracking-wider text-slate-500 flex items-center gap-2 mb-2">
                            <i data-lucide="graduation-cap" class="w-4 h-4 text-brand-600"></i>
                            <span>Academic Education</span>
                        </h3>

                        <div class="space-y-4">
                            <div class="p-5 rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                                <span class="text-xs font-mono text-brand-600 dark:text-brand-400 font-semibold">Sep 2022 – Oct 2023 · UK</span>
                                <h4 class="font-bold text-slate-900 dark:text-white mt-1">MSc Business Information Systems</h4>
                                <p class="text-sm font-medium text-slate-700 dark:text-slate-300 mt-0.5">Edinburgh Napier University</p>
                                <p class="text-xs text-slate-500 dark:text-slate-400 mt-2">Modules: Data Management, AI &amp; Machine Learning, Business Intelligence, Digital Strategy.</p>
                            </div>

                            <div class="p-5 rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                                <span class="text-xs font-mono text-brand-600 dark:text-brand-400 font-semibold">Jun 2020 – Oct 2020</span>
                                <h4 class="font-bold text-slate-900 dark:text-white mt-1">Graduate Trainee Programme in Data Science</h4>
                                <p class="text-sm font-medium text-slate-700 dark:text-slate-300 mt-0.5">German Institute of Business and Technology</p>
                                <p class="text-xs text-slate-500 dark:text-slate-400 mt-2">Focus: Python, SQL, Statistical Modelling, Data Visualisation.</p>
                            </div>

                            <div class="p-5 rounded-2xl bg-slate-50 dark:bg-slate-900 border border-slate-200 dark:border-slate-800">
                                <span class="text-xs font-mono text-brand-600 dark:text-brand-400 font-semibold">Sep 2013 – Jun 2017 · Ghana</span>
                                <h4 class="font-bold text-slate-900 dark:text-white mt-1">BSc Actuarial Science</h4>
                                <p class="text-sm font-medium text-slate-700 dark:text-slate-300 mt-0.5">Methodist University College Ghana</p>
                                <p class="text-xs text-slate-500 dark:text-slate-400 mt-2">Focus: Probability Theory, Financial Mathematics, Risk Modelling, Statistics.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 6. CONTACT SECTION -->
        <section id="contact" class="py-20">
            <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="rounded-3xl bg-slate-900 text-white p-8 sm:p-12 shadow-2xl border border-slate-800">
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-10">
                        <!-- Left Direct Contact Info -->
                        <div class="lg:col-span-5 space-y-6">
                            <div>
                                <p class="text-xs font-bold uppercase tracking-widest text-brand-400 mb-2">Get In Touch</p>
                                <h2 class="text-3xl font-extrabold tracking-tight">Let’s turn data into your next advantage.</h2>
                            </div>
                            <p class="text-sm text-slate-300 leading-relaxed">
                                Looking for a Data Analyst who bridges rigorous SQL/Python engineering with clear executive communication? Reach out directly or send a quick message.
                            </p>

                            <div class="space-y-3 pt-2">
                                <div class="flex items-center justify-between p-3.5 rounded-xl bg-slate-800/80 border border-slate-700">
                                    <div class="flex items-center gap-3 overflow-hidden">
                                        <i data-lucide="mail" class="w-4 h-4 text-brand-400 shrink-0"></i>
                                        <span id="contact-email-display" class="text-sm font-mono truncate">joanalartey.jl@gmail.com</span>
                                    </div>
                                    <button onclick="copyEmail()" class="px-2.5 py-1 rounded-lg bg-slate-700 hover:bg-slate-600 text-xs font-semibold transition-colors shrink-0">
                                        Copy
                                    </button>
                                </div>
                                <p class="text-xs text-slate-400">
                                    Languages: English (fluent), Akan / Twi (native) · Interests: AI ethics in financial services, women in fintech, data literacy education.
                                </p>
                                <div class="flex items-center gap-3 pt-1">
                                    <a id="contact-linkedin" href="https://www.linkedin.com/in/joanalartey1" target="_blank" rel="noopener" class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-sm font-semibold transition-colors">
                                        <i data-lucide="linkedin" class="w-4 h-4 text-brand-400"></i>
                                        <span>LinkedIn</span>
                                    </a>
                                    <a id="contact-github" href="https://github.com" target="_blank" rel="noopener" class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-sm font-semibold transition-colors">
                                        <i data-lucide="github" class="w-4 h-4 text-slate-300"></i>
                                        <span>GitHub</span>
                                    </a>
                                </div>
                            </div>
                        </div>

                        <!-- Right Interactive Message Form -->
                        <div class="lg:col-span-7">
                            <form onsubmit="handleContactSubmit(event)" class="space-y-4 bg-slate-950/60 p-6 rounded-2xl border border-slate-800">
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                    <div>
                                        <label for="sender-name" class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Your Name</label>
                                        <input id="sender-name" type="text" required placeholder="Sarah Jenkins" class="w-full px-4 py-2.5 rounded-xl bg-slate-900 border border-slate-700 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-brand-500">
                                    </div>
                                    <div>
                                        <label for="sender-email" class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Work Email</label>
                                        <input id="sender-email" type="email" required placeholder="sarah@company.com" class="w-full px-4 py-2.5 rounded-xl bg-slate-900 border border-slate-700 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-brand-500">
                                    </div>
                                </div>
                                <div>
                                    <label for="sender-message" class="block text-xs font-semibold uppercase tracking-wider text-slate-400 mb-1.5">Role or Inquiry Details</label>
                                    <textarea id="sender-message" rows="3" required placeholder="Hi Alex, we're hiring a Senior Product Data Analyst and loved your A/B testing case study..." class="w-full px-4 py-2.5 rounded-xl bg-slate-900 border border-slate-700 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-brand-500"></textarea>
                                </div>
                                <button type="submit" class="w-full py-3 rounded-xl bg-brand-600 hover:bg-brand-500 text-white font-semibold text-sm shadow-lg shadow-brand-600/20 transition-all flex items-center justify-center gap-2">
                                    <i data-lucide="send" class="w-4 h-4"></i>
                                    <span>Send Message</span>
                                </button>
                            </form>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-200 dark:border-slate-800 py-8 text-center text-xs text-slate-500 dark:text-slate-400">
        <div class="max-w-7xl mx-auto px-4 flex flex-col sm:flex-row items-center justify-between gap-4">
            <p>© <span id="footer-year">2026</span> <span id="footer-name">Joana Adjarkie Lartey</span>. Edinburgh, UK · Hybrid, Remote &amp; Relocation Ready.</p>
            <button onclick="toggleCustomizeDrawer()" class="text-brand-600 dark:text-brand-400 hover:underline font-medium">
                Customize name, email &amp; links →
            </button>
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- 4. INTERACTIVE CASE STUDY DEEP-DIVE MODAL                             -->
    <!-- ===================================================================== -->
    <div id="case-study-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 sm:p-6 bg-slate-950/75 backdrop-blur-sm" role="dialog" aria-modal="true">
        <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl max-w-4xl w-full max-h-[90vh] flex flex-col shadow-2xl overflow-hidden">
            <!-- Modal Header -->
            <div class="px-6 py-4 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between gap-4 bg-slate-50 dark:bg-slate-950">
                <div>
                    <div id="modal-tags" class="flex flex-wrap gap-1.5 mb-1"></div>
                    <h3 id="modal-title" class="text-lg sm:text-xl font-extrabold text-slate-900 dark:text-white">Case Study Title</h3>
                </div>
                <button onclick="closeCaseStudyModal()" aria-label="Close Modal" class="p-2 rounded-xl text-slate-500 hover:bg-slate-200 dark:hover:bg-slate-800 transition-colors">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <!-- Modal Scrollable Content -->
            <div class="p-6 sm:p-8 overflow-y-auto space-y-6 text-sm leading-relaxed">
                <!-- Executive Highlight Banner -->
                <div class="p-4 rounded-xl bg-brand-50 dark:bg-brand-950/50 border border-brand-200 dark:border-brand-800/80 flex items-start gap-3">
                    <i data-lucide="sparkles" class="w-5 h-5 text-brand-600 dark:text-brand-400 shrink-0 mt-0.5"></i>
                    <div>
                        <p class="text-xs font-bold uppercase tracking-wider text-brand-700 dark:text-brand-300">Executive Summary &amp; ROI</p>
                        <p id="modal-impact" class="text-slate-800 dark:text-slate-200 font-medium mt-0.5"></p>
                    </div>
                </div>

                <!-- 5-Step Analytical Framework Grid -->
                <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                    <div class="p-4 rounded-xl bg-slate-50 dark:bg-slate-950/60 border border-slate-200 dark:border-slate-800">
                        <h4 class="font-bold text-slate-900 dark:text-white flex items-center gap-2 mb-2">
                            <span class="w-5 h-5 rounded-full bg-slate-900 dark:bg-brand-600 text-white text-xs flex items-center justify-center">1</span>
                            Business Question
                        </h4>
                        <p id="modal-question" class="text-slate-600 dark:text-slate-300"></p>
                    </div>

                    <div class="p-4 rounded-xl bg-slate-50 dark:bg-slate-950/60 border border-slate-200 dark:border-slate-800">
                        <h4 class="font-bold text-slate-900 dark:text-white flex items-center gap-2 mb-2">
                            <span class="w-5 h-5 rounded-full bg-slate-900 dark:bg-brand-600 text-white text-xs flex items-center justify-center">2</span>
                            Data &amp; Cleaning
                        </h4>
                        <p id="modal-data" class="text-slate-600 dark:text-slate-300"></p>
                    </div>

                    <div class="p-4 rounded-xl bg-slate-50 dark:bg-slate-950/60 border border-slate-200 dark:border-slate-800">
                        <h4 class="font-bold text-slate-900 dark:text-white flex items-center gap-2 mb-2">
                            <span class="w-5 h-5 rounded-full bg-slate-900 dark:bg-brand-600 text-white text-xs flex items-center justify-center">3</span>
                            Analytical Methodology
                        </h4>
                        <p id="modal-analysis" class="text-slate-600 dark:text-slate-300"></p>
                    </div>

                    <div class="p-4 rounded-xl bg-slate-50 dark:bg-slate-950/60 border border-slate-200 dark:border-slate-800">
                        <h4 class="font-bold text-slate-900 dark:text-white flex items-center gap-2 mb-2">
                            <span class="w-5 h-5 rounded-full bg-emerald-600 text-white text-xs flex items-center justify-center">4</span>
                            Key Findings &amp; Action
                        </h4>
                        <p id="modal-recommendation" class="text-slate-600 dark:text-slate-300"></p>
                    </div>
                </div>

                <!-- Sample Code Snippet -->
                <div>
                    <div class="flex items-center justify-between mb-2">
                        <span id="modal-code-label" class="text-xs font-mono font-bold uppercase tracking-wider text-slate-500">Production Query / Script</span>
                        <button onclick="copyModalCode()" class="text-xs font-semibold text-brand-600 dark:text-brand-400 hover:underline flex items-center gap-1">
                            <i data-lucide="copy" class="w-3.5 h-3.5"></i>
                            <span>Copy Snippet</span>
                        </button>
                    </div>
                    <pre class="p-4 rounded-xl bg-slate-950 text-slate-200 font-mono text-xs overflow-x-auto border border-slate-800 leading-relaxed"><code id="modal-code"></code></pre>
                </div>
            </div>

            <!-- Modal Footer -->
            <div class="px-6 py-3.5 border-t border-slate-200 dark:border-slate-800 bg-slate-50 dark:bg-slate-950 flex items-center justify-between">
                <span class="text-xs text-slate-500">Structured using the Question → Data → Action framework</span>
                <button onclick="closeCaseStudyModal()" class="px-4 py-2 rounded-xl bg-slate-900 dark:bg-slate-800 text-white text-xs font-semibold hover:bg-slate-800 transition-colors">
                    Close Reader
                </button>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 6. LIVE CUSTOMIZE PORTFOLIO SLIDE-OVER DRAWER                         -->
    <!-- ===================================================================== -->
    <div id="customize-drawer" class="fixed inset-0 z-50 hidden justify-end bg-slate-950/60 backdrop-blur-xs">
        <div class="w-full max-w-md bg-white dark:bg-slate-900 h-full shadow-2xl border-l border-slate-200 dark:border-slate-800 flex flex-col">
            <div class="px-6 py-4 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <i data-lucide="sliders-horizontal" class="w-4 h-4 text-brand-600"></i>
                    <h3 class="font-bold text-slate-900 dark:text-white">Customize Portfolio</h3>
                </div>
                <button onclick="toggleCustomizeDrawer()" class="p-1.5 rounded-lg text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div class="p-6 overflow-y-auto space-y-4 flex-1 text-sm">
                <p class="text-xs text-slate-500 dark:text-slate-400">
                    Edit the fields below to preview your own personal branding live across the portfolio. Changes persist in your browser.
                </p>

                <div>
                    <label class="block text-xs font-semibold uppercase text-slate-500 mb-1">Full Name</label>
                    <input id="edit-name" type="text" oninput="applyCustomization()" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white">
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase text-slate-500 mb-1">Role Headline</label>
                    <input id="edit-role" type="text" oninput="applyCustomization()" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white">
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase text-slate-500 mb-1">Availability Badge</label>
                    <input id="edit-status" type="text" oninput="applyCustomization()" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white">
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase text-slate-500 mb-1">Location</label>
                    <input id="edit-location" type="text" oninput="applyCustomization()" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white">
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase text-slate-500 mb-1">Value Proposition / Bio</label>
                    <textarea id="edit-bio" rows="4" oninput="applyCustomization()" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white"></textarea>
                </div>

                <div>
                    <label class="block text-xs font-semibold uppercase text-slate-500 mb-1">Contact Email</label>
                    <input id="edit-email" type="email" oninput="applyCustomization()" class="w-full px-3.5 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white">
                </div>

                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold uppercase text-slate-500 mb-1">GitHub URL</label>
                        <input id="edit-github" type="url" oninput="applyCustomization()" class="w-full px-3 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white text-xs">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold uppercase text-slate-500 mb-1">LinkedIn URL</label>
                        <input id="edit-linkedin" type="url" oninput="applyCustomization()" class="w-full px-3 py-2 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-slate-900 dark:text-white text-xs">
                    </div>
                </div>
            </div>

            <div class="p-4 border-t border-slate-200 dark:border-slate-800 flex items-center justify-between gap-3 bg-slate-50 dark:bg-slate-950">
                <button onclick="resetCustomization()" class="px-4 py-2 rounded-xl border border-slate-300 dark:border-slate-700 text-xs font-semibold text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">
                    Reset Defaults
                </button>
                <button onclick="toggleCustomizeDrawer()" class="px-5 py-2 rounded-xl bg-brand-600 hover:bg-brand-500 text-white text-xs font-semibold">
                    Done
                </button>
            </div>
        </div>
    </div>

    <!-- Non-intrusive Toast Notification -->
    <div id="toast" class="fixed bottom-5 right-5 z-50 hidden items-center gap-2.5 px-4 py-3 rounded-xl bg-slate-900 dark:bg-slate-800 text-white text-xs font-semibold shadow-xl border border-slate-700">
        <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-400"></i>
        <span id="toast-message">Action completed</span>
    </div>

    <script>
        // =========================================================================
        // 1. DATA & STATE MANAGEMENT
        // =========================================================================
        const defaultProfile = {
            name: "Joana Adjarkie Lartey",
            role: "Data Analyst | SQL, Excel, Power BI | Turning Data into Insights that Drive Business Decisions",
            status: "Available Now · Senior Data Analyst, BI & Risk Analytics",
            location: "Edinburgh, UK · Hybrid, Remote & Relocation Ready",
            bio: "Business-focused Data & Analytics professional with an actuarial science foundation, an MSc in Business Information Systems, and cross-functional experience spanning Scottish Widows (Lloyds Banking Group, Feb 2026 – Oct 2026), Marwilak Foundation, freelance analytics, and public-sector financial reconciliation. Skilled in Power BI, SQL, Python, and Excel/Power Query within FCA/Consumer Duty and financial control environments.",
            email: "joanalartey.jl@gmail.com",
            github: "https://github.com",
            linkedin: "https://www.linkedin.com/in/joanalartey1"
        };

        const caseStudies = [
            {
                title: "Multi-Initiative KPI Reporting & Power Query Automation",
                tags: ["Power BI", "Power Query", "KPI Reporting", "Risk Governance"],
                impact: "Reduced manual reporting preparation time by 40% via automated Excel Power Query pipelines while standardising Power BI KPI dashboards across five community initiatives and embedding safeguarding risk governance.",
                question: "How can programme leaders and board stakeholders track five initiatives and risk indicators reliably without spending hours manually compiling spreadsheets?",
                data: "Consolidated multi-initiative operational logs, activity milestones, and safeguarding risk records into structured Power Query transformation steps with validation rules and clear naming standards.",
                analysis: "Automated data cleansing, date/category normalisation, and KPI aggregation before feeding Power BI performance visuals and executive board briefings.",
                recommendation: "Adopted repeatable Power Query refresh templates across all five initiatives (-40% prep time) and rolled out the safeguarding-aligned risk assessment framework organisation-wide.",
                codeLabel: "Power Query (M) · Automated Reporting Pipeline Pattern",
                code: `let
    Source = Excel.CurrentWorkbook(){[Name="tbl_Initiative_Logs"]}[Content],
    CleanHeaders = Table.TransformColumnNames(Source, Text.Trim),
    TypedColumns = Table.TransformColumnTypes(CleanHeaders, {
        {"Initiative", type text},
        {"Reporting_Period", type date},
        {"Target_Value", type number},
        {"Actual_Value", type number},
        {"Risk_Rating", type text}
    }),
    FilteredRows = Table.SelectRows(TypedColumns, each [Initiative] <> null and [Reporting_Period] <> null),
    AddAttainment = Table.AddColumn(FilteredRows, "KPI_Attainment_Pct", each
        if [Target_Value] > 0 then Number.Round(([Actual_Value] / [Target_Value]) * 100, 1) else null,
        type number
    )
in
    AddAttainment`
            },
            {
                title: "Exploratory Analytics & Decision-Support Visuals",
                tags: ["Python", "Pandas", "Matplotlib", "Power BI", "Tableau"],
                impact: "Delivered cleaned analytical datasets and visual decision support across UK and Ghana client engagements, contributing to a 20% increase in data-driven decision-making and a 15% improvement in operational efficiency.",
                question: "How can clients turn messy, multi-source operational and policy data into clear visual evidence that supports faster, higher-confidence decisions?",
                data: "Audited raw client datasets in Python (pandas) to resolve missing values, inconsistent categories, and duplicate records prior to analysis.",
                analysis: "Performed exploratory data analysis (EDA) to surface trend shifts, segment performance gaps, and operational bottlenecks, presenting findings via matplotlib, Power BI, and Tableau visuals.",
                recommendation: "Paired visual scorecards with actionable operational adjustments, helping clients lift data-driven decision-making by 20% and operational efficiency by 15%.",
                codeLabel: "Python (Pandas & Matplotlib) · EDA & Trend Summary",
                code: `import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("client_operations.csv")
df_clean = (
    df.dropna(subset=["period", "metric_value"])
      .assign(period=lambda d: pd.to_datetime(d["period"]))
      .sort_values("period")
)

summary = df_clean.groupby("segment", as_index=False)["metric_value"].agg(
    mean_val="mean",
    median_val="median",
    records="count"
)
print(summary.to_string(index=False))`
            },
            {
                title: "Month-End Reconciliation Automation & Budget Variance",
                tags: ["Excel", "VBA", "Pivot Tables", "Reconciliation", "Audit Controls"],
                impact: "Cut month-end reconciliation time by 30% using Excel macros, pivot tables, and VBA while maintaining 100% accuracy, audit-trail compliance, and variance insight across departmental cost centres.",
                question: "How can multi-cost-centre bank and cash book reconciliations be accelerated without compromising 100% accuracy or internal audit traceability?",
                data: "Standardised bank statement extracts, cash book ledgers, and departmental budget allocations across cost centres with clear audit-trail checks.",
                analysis: "Automated repetitive matching and summary steps with Excel macros, pivot tables, and VBA, paired with budget-to-actual variance analysis for fiscal planning and internal audit liaison.",
                recommendation: "Maintained 100% reconciliation accuracy and audit compliance while reducing month-end close effort by 30% and strengthening risk mitigation controls.",
                codeLabel: "Excel VBA · Reconciliation & Variance Check Snippet",
                code: `Sub FlagReconciliationVariance()
    Dim ws As Worksheet
    Dim lastRow As Long, i As Long
    Set ws = ActiveSheet
    lastRow = ws.Cells(ws.Rows.Count, "A").End(xlUp).Row

    For i = 2 To lastRow
        If IsNumeric(ws.Cells(i, "C").Value) And IsNumeric(ws.Cells(i, "D").Value) Then
            ws.Cells(i, "E").Value = ws.Cells(i, "C").Value - ws.Cells(i, "D").Value
            If Abs(ws.Cells(i, "E").Value) < 0.005 Then
                ws.Cells(i, "F").Value = "Reconciled"
            Else
                ws.Cells(i, "F").Value = "Review Variance"
            End If
        End If
    Next i
End Sub`
            }
        ];

        const inventoryMockData = {
            UK: {
                Q4: { stock: "-30%", fill: "100%", days: "1.4%" },
                Q3: { stock: "-28%", fill: "100%", days: "1.9%" }
            },
            EU: {
                Q4: { stock: "-31%", fill: "100%", days: "1.6%" },
                Q3: { stock: "-29%", fill: "100%", days: "2.1%" }
            },
            ALL: {
                Q4: { stock: "-30%", fill: "100%", days: "1.5%" },
                Q3: { stock: "-28%", fill: "100%", days: "2.0%" }
            }
        };

        // =========================================================================
        // 2. INITIALIZATION & THEME
        // =========================================================================
        document.addEventListener("DOMContentLoaded", () => {
            lucide.createIcons();
            initTheme();
            loadCustomization();
            renderABTestChart();
        });

        function initTheme() {
            const savedTheme = localStorage.getItem("da_portfolio_theme");
            if (savedTheme === "dark" || (!savedTheme && window.matchMedia("(prefers-color-scheme: dark)").matches)) {
                document.documentElement.classList.add("dark");
            }
        }

        function toggleTheme() {
            const isDark = document.documentElement.classList.toggle("dark");
            localStorage.setItem("da_portfolio_theme", isDark ? "dark" : "light");
            renderABTestChart();
        }

        function toggleMobileMenu() {
            document.getElementById("mobile-menu").classList.toggle("hidden");
        }

        function showToast(msg) {
            const toast = document.getElementById("toast");
            document.getElementById("toast-message").textContent = msg;
            toast.classList.remove("hidden");
            toast.classList.add("flex");
            setTimeout(() => {
                toast.classList.add("hidden");
                toast.classList.remove("flex");
            }, 3000);
        }

        // =========================================================================
        // 3. INTERACTIVE PROJECT FILTERING & WIDGETS
        // =========================================================================
        function setProjectFilter(category) {
            // Update active button styles
            document.querySelectorAll(".filter-btn").forEach(btn => {
                const isSelected = btn.getAttribute("data-filter") === category;
                if (isSelected) {
                    btn.classList.add("bg-white", "dark:bg-slate-800", "text-slate-900", "dark:text-white", "shadow-sm");
                    btn.classList.remove("text-slate-600", "dark:text-slate-400");
                } else {
                    btn.classList.remove("bg-white", "dark:bg-slate-800", "text-slate-900", "dark:text-white", "shadow-sm");
                    btn.classList.add("text-slate-600", "dark:text-slate-400");
                }
            });

            // Filter project cards
            document.querySelectorAll(".project-card").forEach(card => {
                const cats = card.getAttribute("data-categories").split(",");
                if (category === "All" || cats.includes(category)) {
                    card.classList.remove("hidden");
                } else {
                    card.classList.add("hidden");
                }
            });
        }

        function filterProjectsBySkill(category) {
            setProjectFilter(category);
            document.getElementById("projects").scrollIntoView({ behavior: "smooth" });
            showToast(`Filtered projects by: ${category}`);
        }

        function updateInventoryWidget() {
            const region = document.getElementById("kpi-region").value;
            const quarter = document.getElementById("kpi-quarter").value;
            const data = inventoryMockData[region][quarter];

            document.getElementById("widget-stock").textContent = data.stock;
            document.getElementById("widget-fill").textContent = data.fill;
            document.getElementById("widget-days").textContent = data.days;
        }

        // =========================================================================
        // ROLE & CERTIFICATION FILTERS + EXPANDABLE ADDITIONAL EXPERIENCE
        // =========================================================================
        function setRoleFilter(roleCategory) {
            document.querySelectorAll(".role-filter-btn").forEach(btn => {
                const isSelected = btn.getAttribute("data-role-filter") === roleCategory;
                if (isSelected) {
                    btn.classList.add("bg-white", "dark:bg-slate-800", "text-slate-900", "dark:text-white", "shadow-sm");
                    btn.classList.remove("text-slate-600", "dark:text-slate-400");
                } else {
                    btn.classList.remove("bg-white", "dark:bg-slate-800", "text-slate-900", "dark:text-white", "shadow-sm");
                    btn.classList.add("text-slate-600", "dark:text-slate-400");
                }
            });

            document.querySelectorAll(".role-item").forEach(item => {
                const cats = item.getAttribute("data-role-categories").split(",");
                if (roleCategory === "All Roles" || cats.includes(roleCategory)) {
                    item.classList.remove("hidden");
                } else {
                    item.classList.add("hidden");
                }
            });
        }

        function toggleAdditionalExperience() {
            const panel = document.getElementById("additional-exp-panel");
            const btn = document.getElementById("additional-exp-btn");
            const chevron = document.getElementById("additional-exp-chevron");
            const isHidden = panel.classList.toggle("hidden");
            btn.setAttribute("aria-expanded", String(!isHidden));
            chevron.classList.toggle("rotate-180", !isHidden);
        }

        function setCertFilter(statusCategory) {
            document.querySelectorAll(".cert-filter-btn").forEach(btn => {
                const isSelected = btn.getAttribute("data-cert-filter") === statusCategory;
                if (isSelected) {
                    btn.classList.add("bg-white", "dark:bg-slate-800", "text-slate-900", "dark:text-white", "shadow-sm");
                    btn.classList.remove("text-slate-600", "dark:text-slate-400");
                } else {
                    btn.classList.remove("bg-white", "dark:bg-slate-800", "text-slate-900", "dark:text-white", "shadow-sm");
                    btn.classList.add("text-slate-600", "dark:text-slate-400");
                }
            });

            document.querySelectorAll(".cert-card").forEach(card => {
                const status = card.getAttribute("data-cert-status");
                if (statusCategory === "All" || status === statusCategory) {
                    card.classList.remove("hidden");
                } else {
                    card.classList.add("hidden");
                }
            });
        }

        // =========================================================================
        // 4. CHART.JS VISUALIZATION (PROJECT 2)
        // =========================================================================
        let abChartInstance = null;

        function renderABTestChart() {
            const ctx = document.getElementById("abTestChart");
            if (!ctx) return;

            if (abChartInstance) {
                abChartInstance.destroy();
            }

            const isDark = document.documentElement.classList.contains("dark");
            const textColor = isDark ? "#94a3b8" : "#475569";
            const gridColor = isDark ? "rgba(148, 163, 184, 0.1)" : "rgba(148, 163, 184, 0.2)";

            abChartInstance = new Chart(ctx, {
                type: "bar",
                data: {
                    labels: ["Data-Driven Decisions", "Operational Efficiency"],
                    datasets: [{
                        label: "Reported Uplift (%)",
                        data: [20, 15],
                        backgroundColor: [
                            "#10b981",
                            "#3b82f6"
                        ],
                        borderRadius: 8,
                        barThickness: 36
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { display: false },
                        tooltip: {
                            callbacks: {
                                label: (context) => `Reported Gain: +${context.raw}%`
                            }
                        }
                    },
                    scales: {
                        y: {
                            min: 0,
                            max: 25,
                            grid: { color: gridColor },
                            ticks: {
                                color: textColor,
                                font: { size: 10, family: "JetBrains Mono" },
                                callback: (v) => "+" + v + "%"
                            }
                        },
                        x: {
                            grid: { display: false },
                            ticks: {
                                color: textColor,
                                font: { size: 11, weight: "600" }
                            }
                        }
                    }
                }
            });
        }

        // =========================================================================
        // 5. DEEP-DIVE CASE STUDY MODAL
        // =========================================================================
        function openCaseStudyModal(index) {
            const study = caseStudies[index];
            if (!study) return;

            document.getElementById("modal-title").textContent = study.title;
            document.getElementById("modal-impact").textContent = study.impact;
            document.getElementById("modal-question").textContent = study.question;
            document.getElementById("modal-data").textContent = study.data;
            document.getElementById("modal-analysis").textContent = study.analysis;
            document.getElementById("modal-recommendation").textContent = study.recommendation;
            document.getElementById("modal-code-label").textContent = study.codeLabel;
            document.getElementById("modal-code").textContent = study.code;

            const tagsContainer = document.getElementById("modal-tags");
            tagsContainer.innerHTML = study.tags.map(tag =>
                `<span class="px-2 py-0.5 rounded text-[11px] font-semibold bg-brand-100 dark:bg-brand-950 text-brand-700 dark:text-brand-300">${tag}</span>`
            ).join("");

            const modal = document.getElementById("case-study-modal");
            modal.classList.remove("hidden");
            modal.classList.add("flex");
            document.body.style.overflow = "hidden";
            lucide.createIcons();
        }

        function closeCaseStudyModal() {
            const modal = document.getElementById("case-study-modal");
            modal.classList.add("hidden");
            modal.classList.remove("flex");
            document.body.style.overflow = "";
        }

        function copyModalCode() {
            const codeText = document.getElementById("modal-code").textContent;
            copyToClipboard(codeText, "Code snippet copied to clipboard");
        }

        // Close modal on backdrop click or Escape key
        document.getElementById("case-study-modal").addEventListener("click", (e) => {
            if (e.target.id === "case-study-modal") closeCaseStudyModal();
        });
        document.addEventListener("keydown", (e) => {
            if (e.key === "Escape") {
                closeCaseStudyModal();
                document.getElementById("customize-drawer").classList.add("hidden");
                document.getElementById("customize-drawer").classList.remove("flex");
            }
        });

        // =========================================================================
        // 6. LIVE CUSTOMIZATION DRAWER & PERSISTENCE
        // =========================================================================
        function toggleCustomizeDrawer() {
            const drawer = document.getElementById("customize-drawer");
            const isHidden = drawer.classList.contains("hidden");
            if (isHidden) {
                drawer.classList.remove("hidden");
                drawer.classList.add("flex");
            } else {
                drawer.classList.add("hidden");
                drawer.classList.remove("flex");
            }
        }

        function loadCustomization() {
            let saved = defaultProfile;
            try {
                const raw = localStorage.getItem("da_portfolio_profile_joana_lartey") || localStorage.getItem("da_portfolio_profile");
                if (raw) saved = { ...defaultProfile, ...JSON.parse(raw) };
            } catch (e) {}

            document.getElementById("edit-name").value = saved.name;
            document.getElementById("edit-role").value = saved.role;
            document.getElementById("edit-status").value = saved.status;
            document.getElementById("edit-location").value = saved.location;
            document.getElementById("edit-bio").value = saved.bio;
            document.getElementById("edit-email").value = saved.email;
            document.getElementById("edit-github").value = saved.github;
            document.getElementById("edit-linkedin").value = saved.linkedin;

            renderProfile(saved);
        }

        function applyCustomization() {
            const updated = {
                name: document.getElementById("edit-name").value || defaultProfile.name,
                role: document.getElementById("edit-role").value || defaultProfile.role,
                status: document.getElementById("edit-status").value || defaultProfile.status,
                location: document.getElementById("edit-location").value || defaultProfile.location,
                bio: document.getElementById("edit-bio").value || defaultProfile.bio,
                email: document.getElementById("edit-email").value || defaultProfile.email,
                github: document.getElementById("edit-github").value || defaultProfile.github,
                linkedin: document.getElementById("edit-linkedin").value || defaultProfile.linkedin,
            };

            localStorage.setItem("da_portfolio_profile_joana_lartey", JSON.stringify(updated));
            renderProfile(updated);
        }

        function resetCustomization() {
            localStorage.removeItem("da_portfolio_profile_joana_lartey");
            localStorage.removeItem("da_portfolio_profile");
            loadCustomization();
            showToast("Portfolio reset to default placeholder content");
        }

        function renderProfile(profile) {
            const initials = profile.name
                .split(" ")
                .map(n => n[0])
                .join("")
                .substring(0, 2)
                .toUpperCase() || "DA";

            document.getElementById("nav-initials").textContent = initials;
            document.getElementById("nav-name").textContent = profile.name;
            document.getElementById("hero-name").textContent = profile.name;
            document.getElementById("hero-role").textContent = profile.role;
            document.getElementById("hero-status").textContent = profile.status;
            document.getElementById("hero-location").textContent = profile.location;
            document.getElementById("hero-bio").textContent = profile.bio;
            document.getElementById("footer-name").textContent = profile.name;
            document.getElementById("contact-email-display").textContent = profile.email;

            document.getElementById("hero-github").href = profile.github;
            document.getElementById("contact-github").href = profile.github;
            document.getElementById("hero-linkedin").href = profile.linkedin;
            document.getElementById("contact-linkedin").href = profile.linkedin;
            document.title = `${profile.name} — Data Analyst Portfolio`;
        }

        // =========================================================================
        // 7. UTILITIES (CLIPBOARD, RESUME DOWNLOAD, FORM SUBMIT)
        // =========================================================================
        function copyToClipboard(text, successMsg) {
            const textarea = document.createElement("textarea");
            textarea.value = text;
            textarea.style.position = "fixed";
            textarea.style.opacity = "0";
            document.body.appendChild(textarea);
            textarea.select();
            try {
                document.execCommand("copy");
                showToast(successMsg);
            } catch (err) {
                showToast("Unable to copy automatically");
            }
            document.body.removeChild(textarea);
        }

        function copyEmail() {
            const email = document.getElementById("contact-email-display").textContent;
            copyToClipboard(email, `Copied ${email}`);
        }

        function downloadMockResume() {
            const name = document.getElementById("hero-name").textContent;
            const role = document.getElementById("hero-role").textContent;
            const email = document.getElementById("contact-email-display").textContent;
            const linkedinUrl = document.getElementById("contact-linkedin").href;
            const resumeText = `${name.toUpperCase()}\n${role}\nLocation: Edinburgh, UK · Hybrid, Remote & Relocation Ready\nEmail: ${email}\nLinkedIn: ${linkedinUrl}\n\nSUMMARY\nBusiness-focused Data & Analytics professional with an actuarial science foundation (BSc Actuarial Science), an MSc in Business Information Systems (Edinburgh Napier University), and experience across Scottish Widows (Lloyds Banking Group, Feb 2026 – Oct 2026), Marwilak Foundation, freelance analytics, and Accra Metropolitan Assembly.\n\nHIGHLIGHTS\n- Scottish Widows (Lloyds Banking Group, Feb 2026 – Oct 2026): FCA-regulated life, pensions & investments; Consumer Duty & vulnerability risk escalation; ~18% reduction in complaint resolution handling time; digital champion for AI-assisted decision-support tools.\n- Marwilak Foundation: Power BI KPI dashboards across five community initiatives; Excel Power Query cutting manual reporting prep by 40%; safeguarding-aligned risk framework.\n- Freelance Data Analyst: Python (pandas, matplotlib) & Power BI/Tableau visuals (+20% client data-driven decision-making, +15% operational efficiency).\n- Accra Metropolitan Assembly: Bank & cash book reconciliations (100% accuracy & audit compliance); Excel macros, pivot tables & VBA (-30% month-end reconciliation time).`;

            const blob = new Blob([resumeText], { type: "text/plain;charset=utf-8" });
            const url = URL.createObjectURL(blob);
            const a = document.createElement("a");
            a.href = url;
            a.download = `${name.replace(/\s+/g, "_")}_Data_Analyst_Resume.txt`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast("Downloaded resume summary file");
        }

        function handleContactSubmit(event) {
            event.preventDefault();
            const sender = document.getElementById("sender-name").value;
            event.target.reset();
            showToast(`Thanks ${sender}! Your message has been queued.`);
        }
    </script>
</body>
</html>
```
