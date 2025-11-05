# NigerianNewsHub<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nigerian News Hub - Your Trusted Source for Nigerian News</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }
        .animate-pulse {
            animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
        }
        .hover-scale:hover {
            transform: scale(1.05);
        }
        .transition-transform {
            transition: transform 0.3s ease;
        }
    </style>
</head>
<body class="bg-gray-50">
    <!-- Header -->
    <header class="bg-green-700 text-white shadow-lg sticky top-0 z-50">
        <div class="container mx-auto px-4">
            <div class="flex items-center justify-between py-4">
                <div class="flex items-center space-x-3">
                    <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 20H5a2 2 0 01-2-2V6a2 2 0 012-2h10a2 2 0 012 2v1m2 13a2 2 0 01-2-2V7m2 13a2 2 0 002-2V9a2 2 0 00-2-2h-2m-4-3H9M7 16h6M7 8h6v4H7V8z"></path>
                    </svg>
                    <div>
                        <h1 class="text-2xl font-bold">Nigerian News Hub</h1>
                        <p class="text-xs text-green-100">Your trusted source for Nigerian news</p>
                    </div>
                </div>

                <button onclick="toggleMenu()" class="lg:hidden p-2 hover:bg-green-600 rounded">
                    <svg id="menuIcon" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                </button>

                <div class="hidden lg:flex items-center space-x-4 text-sm">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                    </svg>
                    <span id="lastUpdated">Last updated: --:--:--</span>
                </div>
            </div>

            <!-- Desktop Navigation -->
            <nav class="hidden lg:flex space-x-1 pb-3 border-t border-green-600 pt-3">
                <button onclick="filterNews('all')" class="category-btn flex items-center space-x-2 px-4 py-2 rounded transition-colors bg-white text-green-700 font-semibold" data-category="all">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 20H5a2 2 0 01-2-2V6a2 2 0 012-2h10a2 2 0 012 2v1m2 13a2 2 0 01-2-2V7m2 13a2 2 0 002-2V9a2 2 0 00-2-2h-2m-4-3H9M7 16h6M7 8h6v4H7V8z"></path>
                    </svg>
                    <span>All News</span>
                </button>
                <button onclick="filterNews('politics')" class="category-btn flex items-center space-x-2 px-4 py-2 rounded transition-colors hover:bg-green-600" data-category="politics">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"></path>
                    </svg>
                    <span>Politics</span>
                </button>
                <button onclick="filterNews('business')" class="category-btn flex items-center space-x-2 px-4 py-2 rounded transition-colors hover:bg-green-600" data-category="business">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                    </svg>
                    <span>Business</span>
                </button>
                <button onclick="filterNews('world')" class="category-btn flex items-center space-x-2 px-4 py-2 rounded transition-colors hover:bg-green-600" data-category="world">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                    </svg>
                    <span>World</span>
                </button>
                <button onclick="filterNews('trending')" class="category-btn flex items-center space-x-2 px-4 py-2 rounded transition-colors hover:bg-green-600" data-category="trending">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"></path>
                    </svg>
                    <span>Trending</span>
                </button>
            </nav>
        </div>

        <!-- Mobile Navigation -->
        <nav id="mobileMenu" class="hidden lg:hidden bg-green-600 border-t border-green-500">
            <button onclick="filterNews('all'); toggleMenu()" class="mobile-category-btn w-full flex items-center space-x-3 px-4 py-3 transition-colors bg-green-700 font-semibold" data-category="all">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 20H5a2 2 0 01-2-2V6a2 2 0 012-2h10a2 2 0 012 2v1m2 13a2 2 0 01-2-2V7m2 13a2 2 0 002-2V9a2 2 0 00-2-2h-2m-4-3H9M7 16h6M7 8h6v4H7V8z"></path>
                </svg>
                <span>All News</span>
            </button>
            <button onclick="filterNews('politics'); toggleMenu()" class="mobile-category-btn w-full flex items-center space-x-3 px-4 py-3 transition-colors hover:bg-green-700" data-category="politics">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"></path>
                </svg>
                <span>Politics</span>
            </button>
            <button onclick="filterNews('business'); toggleMenu()" class="mobile-category-btn w-full flex items-center space-x-3 px-4 py-3 transition-colors hover:bg-green-700" data-category="business">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                </svg>
                <span>Business</span>
            </button>
            <button onclick="filterNews('world'); toggleMenu()" class="mobile-category-btn w-full flex items-center space-x-3 px-4 py-3 transition-colors hover:bg-green-700" data-category="world">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                </svg>
                <span>World</span>
            </button>
            <button onclick="filterNews('trending'); toggleMenu()" class="mobile-category-btn w-full flex items-center space-x-3 px-4 py-3 transition-colors hover:bg-green-700" data-category="trending">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"></path>
                </svg>
                <span>Trending</span>
            </button>
        </nav>
    </header>

    <!-- Breaking News Ticker -->
    <div class="bg-red-600 text-white py-2 overflow-hidden">
        <div class="container mx-auto px-4 flex items-center space-x-4">
            <div class="flex items-center space-x-2 bg-white text-red-600 px-3 py-1 rounded font-bold text-sm">
                <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                </svg>
                <span>BREAKING</span>
            </div>
            <div class="animate-pulse">
                <p class="text-sm font-medium">Live Updates: Nigerian markets reach new heights • President announces new economic policies • Tech sector sees record growth</p>
            </div>
        </div>
    </div>

    <!-- Main Content -->
    <div class="container mx-auto px-4 py-8">
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
            <!-- News Articles -->
            <div class="lg:col-span-2">
                <div class="flex items-center justify-between mb-6">
                    <h2 id="categoryTitle" class="text-3xl font-bold text-gray-900">All News</h2>
                    <button onclick="loadNews()" class="flex items-center space-x-2 bg-green-600 text-white px-4 py-2 rounded hover:bg-green-700 transition-colors text-sm">
                        <span>Refresh</span>
                    </button>
                </div>

                <div id="newsContainer" class="space-y-6">
                    <!-- News articles will be loaded here by JavaScript -->
                </div>
            </div>

            <!-- Sidebar -->
            <div class="space-y-6">
                <!-- Trending Section -->
                <div class="bg-white rounded-lg shadow-md p-6">
                    <div class="flex items-center space-x-2 mb-4 pb-3 border-b-2 border-red-500">
                        <svg class="w-5 h-5 text-red-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"></path>
                        </svg>
                        <h3 class="text-xl font-bold text-gray-900">Trending Now</h3>
                    </div>
                    <div id="trendingNews" class="space-y-4">
                        <!-- Trending news will be loaded here -->
                    </div>
                </div>

                <!-- Categories Overview -->
                <div class="bg-white rounded-lg shadow-md p-6">
                    <h3 class="text-xl font-bold text-gray-900 mb-4 pb-3 border-b">Browse by Category</h3>
                    <div id="categoryList" class="space-y-2">
                        <!-- Category buttons will be loaded here -->
                    </div>
                </div>

                <!-- Advertisement Placeholder -->
                <div class="bg-gradient-to-br from-green-600 to-green-700 rounded-lg shadow-md p-8 text-white text-center">
                    <h4 class="text-lg font-bold mb-2">Advertisement</h4>
                    <p class="text-sm text-green-100">Your ad could be here</p>
                    <div class="mt-4 h-40 bg-white bg-opacity-20 rounded flex items-center justify-center">
                        <span class="text-xs">300 x 250</span>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-8 mt-12">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div>
                    <h4 class="font-bold text-lg mb-3">About Us</h4>
                    <p class="text-gray-400 text-sm">Nigerian News Hub brings you the latest news and updates from across Nigeria and beyond.</p>
                </div>
                <div>
                    <h4 class="font-bold text-lg mb-3">Quick Links</h4>
                    <ul class="space-y-2 text-sm text-gray-400">
                        <li class="hover:text-white cursor-pointer">Contact Us</li>
                        <li class="hover:text-white cursor-pointer">Privacy Policy</li>
                        <li class="hover:text-white cursor-pointer">Terms of Service</li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-bold text-lg mb-3">Follow Us</h4>
                    <p class="text-gray-400 text-sm">Stay connected on social media for instant updates</p>
                </div>
            </div>
            <div class="border-t border-gray-800 mt-8 pt-6 text-center text-sm text-gray-400">
                <p>© 2025 Nigerian News Hub. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // News data
        const newsData = [
            {
                id: 1,
                title: "Nigeria's Economy Shows Strong Growth in Q4 2025",
                excerpt: "Economic indicators point to robust recovery with GDP growth exceeding expectations across multiple sectors including agriculture and technology.",
                category: "business",
                image: "https://images.unsplash.com/photo-1526304640581-d334cdbbf45e?w=800&h=500&fit=crop",
                author: "Adebayo Okonkwo",
                time: "15 mins ago",
                trending: true
            },
            {
                id: 2,
                title: "New Infrastructure Projects Approved for Lagos State",
                excerpt: "State government announces major road construction and public transport improvements to ease congestion in the metropolis.",
                category: "politics",
                image: "https://images.unsplash.com/photo-1449824913935-59a10b8d2000?w=800&h=500&fit=crop",
                author: "Chioma Eze",
                time: "32 mins ago",
                trending: true
            },
            {
                id: 3,
                title: "Nigerian Startups Attract Record Foreign Investment",
                excerpt: "Tech ecosystem continues to flourish as fintech and e-commerce companies secure multi-million dollar funding rounds.",
                category: "business",
                image: "https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=800&h=500&fit=crop",
                author: "Ibrahim Musa",
                time: "1 hour ago",
                trending: false
            },
            {
                id: 4,
                title: "Education Reform: FG Launches New Digital Learning Initiative",
                excerpt: "Federal government partners with tech companies to provide tablets and internet access to public schools nationwide.",
                category: "politics",
                image: "https://images.unsplash.com/photo-1503676260728-1c00da094a0b?w=800&h=500&fit=crop",
                author: "Ngozi Okafor",
                time: "2 hours ago",
                trending: false
            },
            {
                id: 5,
                title: "Super Eagles Qualify for International Tournament",
                excerpt: "National team secures spot in upcoming championship after impressive performance in qualifying matches.",
                category: "trending",
                image: "https://images.unsplash.com/photo-1579952363873-27f3bade9f55?w=800&h=500&fit=crop",
                author: "Oluwaseun Adeyemi",
                time: "3 hours ago",
                trending: true
            },
            {
                id: 6,
                title: "African Union Summit: Nigeria Takes Leadership Role",
                excerpt: "President addresses continental gathering on trade agreements and regional security cooperation.",
                category: "world",
                image: "https://images.unsplash.com/photo-1529107386315-e1a2ed48a620?w=800&h=500&fit=crop",
                author: "Fatima Abubakar",
                time: "4 hours ago",
                trending: false
            },
            {
                id: 7,
                title: "Renewable Energy Projects Gain Momentum Across Nigeria",
                excerpt: "Solar and wind power installations increase as country diversifies energy sources and reduces carbon footprint.",
                category: "business",
                image: "https://images.unsplash.com/photo-1509391366360-2e959784a276?w=800&h=500&fit=crop",
                author: "Emeka Nwosu",
                time: "5 hours ago",
                trending: false
            },
            {
                id: 8,
                title: "Healthcare Breakthrough: New Medical Research Center Opens",
                excerpt: "State-of-the-art facility in Abuja to focus on tropical diseases and pharmaceutical development.",
                category: "trending",
                image: "https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?w=800&h=500&fit=crop",
                author: "Dr. Amina Bello",
                time: "6 hours ago",
                trending: true
            }
        ];

        let currentCategory = 'all';

        // Toggle mobile menu
        function toggleMenu() {
            const menu = document.getElementById('mobileMenu');
            const icon = document.getElementById('menuIcon');
            menu.classList.toggle('hidden');
            
            if (menu.classList.contains('hidden')) {
                icon.innerHTML = '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>';
            } else {
                icon.innerHTML = '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>';
            }
        }

        // Filter news by category
        function filterNews(category) {
            currentCategory = category;
            
            // Update category title
            const titles = {
                'all': 'All News',
                'politics': 'Politics',
                'business': 'Business',
                'world': 'World',
                'trending': 'Trending'
            };
            document.getElementById('categoryTitle').textContent = titles[category];
            
            // Update active state for desktop buttons
            document.querySelectorAll('.category-btn').forEach(btn => {
                if (btn.dataset.category === category) {
                    btn.className = 'category-btn flex items-center space-x-2 px-4 py-2 rounded transition-colors bg-white text-green-700 font-semibold';
                } else {
                    btn.className = 'category-btn flex items-center space-x-2 px-4 py-2 rounded transition-colors hover:bg-green-600';
                }
            });
            
            // Update active state for mobile buttons
            document.querySelectorAll('.mobile-category-btn').forEach(btn => {
                if (btn.dataset.category === category) {
                    btn.className = 'mobile-category-btn w-full flex items-center space-x-3 px-4 py-3 transition-colors bg-green-700 font-semibold';
                } else {
                    btn.className = 'mobile-category-btn w-full flex items-center space-x-3 px-4 py-3 transition-colors hover:bg-green-700';
                }
            });
            
            renderNews();
        }

        // Render news articles
        function renderNews() {
            const container = document.getElementById('newsContainer');
            const filtered = currentCategory === 'all' 
                ? newsData 
                : newsData.filter(article => article.category === currentCategory);
            
            container.innerHTML = filtered.map(article => `
                <article class="bg-white rounded-lg shadow-md overflow-hidden hover:shadow-xl transition-shadow group">
                    <div class="md:flex">
                        <div class="md:w-2/5 relative overflow-hidden">
                            <img src="${article.image}" alt="${article.title}" class="w-full h-64 md:h-full object-cover transition-transform duration-300 group-hover:scale-105">
                            ${article.trending ? `
                                <div class="absolute top-3 left-3 bg-red-500 text-white px-3 py-1 rounded-full text-xs font-bold flex items-center space-x-1">
                                    <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"></path>
                                    </svg>
                                    <span>Trending</span>
                                </div>
                            ` : ''}
                        </div>
                        <div class="p-6 md:w-3/5">
                            <div class="flex items-center space-x-3 text-sm text-gray-500 mb-3">
                                <span class="bg-green-100 text-green-700 px-3 py-1 rounded-full font-medium capitalize">
                                    ${article.category}
                                </span>
                                <span class="flex items-center space-x-1">
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                                    </svg>
                                    <span>${article.time}</span>
                                </span>
                            </div>
                            <h3 class="text-xl font-bold text-gray-900 mb-3 group-hover:text-green-600 transition-colors">
                                ${article.title}
                            </h3>
                            <p class="text-gray-600 mb-4 leading-relaxed">
                                ${article.excerpt}
                            </p>
                            <div class="flex items-center justify-between">
                                <span class="text-sm text-gray-500">By ${article.author}</span>
                                <button class="flex items-center space-x-2 text-green-600 hover:text-green-700 font-medium text-sm">
                                    <span>Read More</span>
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path>
                                    </svg>
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        // Render trending news
        function renderTrending() {
            const container = document.getElementById('trendingNews');
            const trending = newsData.filter(article => article.trending).slice(0, 3);
            
            container.innerHTML = trending.map((article, idx) => `
                <div class="flex space-x-3 group cursor-pointer">
                    <div class="flex-shrink-0 w-8 h-8 bg-red-500 text-white rounded-full flex items-center justify-center font-bold">
                        ${idx + 1}
                    </div>
                    <div class="flex-1">
                        <h4 class="font-semibold text-gray-900 group-hover:text-green-600 transition-colors text-sm leading-tight">
                            ${article.title}
                        </h4>
                        <p class="text-xs text-gray-500 mt-1">${article.time}</p>
                    </div>
                </div>
            `).join('');
        }

        // Render category list
        function renderCategoryList() {
            const container = document.getElementById('categoryList');
            const categories = [
                { id: 'politics', name: 'Politics', icon: 'M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z' },
                { id: 'business', name: 'Business', icon: 'M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z' },
                { id: 'world', name: 'World', icon: 'M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z' },
                { id: 'trending', name: 'Trending', icon: 'M13 7h8m0 0v8m0-8l-8 8-4-4-6 6' }
            ];
            
            container.innerHTML = categories.map(cat => {
                const count = newsData.filter(n => n.category === cat.id).length;
                return `
                    <button onclick="filterNews('${cat.id}')" class="w-full flex items-center justify-between p-3 rounded hover:bg-gray-50 transition-colors group">
                        <div class="flex items-center space-x-3">
                            <svg class="w-5 h-5 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="${cat.icon}"></path>
                            </svg>
                            <span class="font-medium text-gray-700 group-hover:text-green-600">
                                ${cat.name}
                            </span>
                        </div>
                        <span class="bg-gray-100 text-gray-600 px-3 py-1 rounded-full text-xs font-semibold">
                            ${count}
                        </span>
                    </button>
                `;
            }).join('');
        }

        // Update last updated time
        function updateTime() {
            const now = new Date();
            document.getElementById('lastUpdated').textContent = `Last updated: ${now.toLocaleTimeString()}`;
        }

        // Load news
        function loadNews() {
            renderNews();
            renderTrending();
            renderCategoryList();
            updateTime();
        }

        // Initialize on page load
        document.addEventListener('DOMContentLoaded', function() {
            loadNews();
            // Update time every minute
            setInterval(updateTime, 60000);
        });
    </script>
</body>
</html>
