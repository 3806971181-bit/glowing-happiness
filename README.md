<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VidAI - AI智能短视频创作平台</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        * {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
        }
        
        body {
            background: #0a0a0f;
            color: #fff;
        }
        
        .gradient-text {
            background: linear-gradient(135deg, #a855f7 0%, #6366f1 50%, #06b6d4 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        .gradient-bg {
            background: linear-gradient(135deg, #a855f7 0%, #6366f1 50%, #06b6d4 100%);
        }
        
        .glass-card {
            background: rgba(255, 255, 255, 0.03);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.08);
        }
        
        .glow-purple {
            box-shadow: 0 0 60px rgba(168, 85, 247, 0.3);
        }
        
        .glow-blue {
            box-shadow: 0 0 60px rgba(99, 102, 241, 0.3);
        }
        
        .hero-glow {
            position: absolute;
            width: 600px;
            height: 600px;
            background: radial-gradient(circle, rgba(168, 85, 247, 0.15) 0%, transparent 70%);
            top: -200px;
            left: 50%;
            transform: translateX(-50%);
            pointer-events: none;
        }
        
        .feature-card:hover {
            transform: translateY(-8px);
            border-color: rgba(168, 85, 247, 0.3);
        }
        
        .feature-card {
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .video-card {
            transition: all 0.3s ease;
        }
        
        .video-card:hover {
            transform: scale(1.02);
        }
        
        .video-card:hover .play-btn {
            opacity: 1;
            transform: translate(-50%, -50%) scale(1);
        }
        
        .play-btn {
            opacity: 0;
            transform: translate(-50%, -50%) scale(0.8);
            transition: all 0.3s ease;
        }
        
        .pricing-card {
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .pricing-card:hover {
            transform: translateY(-4px);
        }
        
        .pricing-popular {
            border: 2px solid transparent;
            background: linear-gradient(#0a0a0f, #0a0a0f) padding-box,
                        linear-gradient(135deg, #a855f7, #6366f1, #06b6d4) border-box;
        }
        
        .faq-item details[open] summary .faq-icon {
            transform: rotate(45deg);
        }
        
        .faq-icon {
            transition: transform 0.3s ease;
        }
        
        .nav-blur {
            backdrop-filter: blur(20px);
            background: rgba(10, 10, 15, 0.8);
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }
        
        .float-animation {
            animation: float 6s ease-in-out infinite;
        }
        
        @keyframes pulse-glow {
            0%, 100% { opacity: 0.5; }
            50% { opacity: 1; }
        }
        
        .pulse-glow {
            animation: pulse-glow 3s ease-in-out infinite;
        }
        
        .btn-primary {
            background: linear-gradient(135deg, #a855f7 0%, #6366f1 100%);
            transition: all 0.3s ease;
        }
        
        .btn-primary:hover {
            box-shadow: 0 10px 40px rgba(168, 85, 247, 0.4);
            transform: translateY(-2px);
        }
        
        .btn-secondary {
            border: 1px solid rgba(255, 255, 255, 0.2);
            transition: all 0.3s ease;
        }
        
        .btn-secondary:hover {
            border-color: rgba(255, 255, 255, 0.4);
            background: rgba(255, 255, 255, 0.05);
        }
        
        .scene-card {
            position: relative;
            overflow: hidden;
        }
        
        .scene-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(180deg, transparent 0%, rgba(10, 10, 15, 0.9) 100%);
            z-index: 1;
        }
        
        .scene-card-content {
            position: relative;
            z-index: 2;
        }
        
        ::-webkit-scrollbar {
            width: 8px;
        }
        
        ::-webkit-scrollbar-track {
            background: #0a0a0f;
        }
        
        ::-webkit-scrollbar-thumb {
            background: rgba(168, 85, 247, 0.3);
            border-radius: 4px;
        }
        
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(168, 85, 247, 0.5);
        }
    </style>
</head>
<body class="overflow-x-hidden">
    <!-- 导航栏 -->
    <nav class="fixed top-0 left-0 right-0 z-50 nav-blur border-b border-white/5">
        <div class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
            <div class="flex items-center gap-2">
                <div class="w-10 h-10 gradient-bg rounded-xl flex items-center justify-center">
                    <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"/>
                    </svg>
                </div>
                <span class="text-xl font-bold">Vid<span class="gradient-text">AI</span></span>
            </div>
            
            <div class="hidden md:flex items-center gap-8">
                <a href="#features" class="text-gray-300 hover:text-white transition-colors text-sm">功能特性</a>
                <a href="#showcase" class="text-gray-300 hover:text-white transition-colors text-sm">作品展示</a>
                <a href="#scenes" class="text-gray-300 hover:text-white transition-colors text-sm">应用场景</a>
                <a href="#pricing" class="text-gray-300 hover:text-white transition-colors text-sm">定价方案</a>
                <a href="#faq" class="text-gray-300 hover:text-white transition-colors text-sm">常见问题</a>
            </div>
            
            <div class="flex items-center gap-3">
                <button class="btn-secondary px-4 py-2 rounded-lg text-sm font-medium">登录</button>
                <button class="btn-primary px-4 py-2 rounded-lg text-sm font-medium text-white">免费开始</button>
            </div>
        </div>
    </nav>

    <!-- Hero区域 -->
    <section class="relative min-h-screen flex items-center justify-center pt-20 pb-16">
        <div class="hero-glow"></div>
        
        <div class="max-w-7xl mx-auto px-6 text-center relative z-10">
            <div class="inline-flex items-center gap-2 glass-card px-4 py-2 rounded-full mb-8">
                <span class="w-2 h-2 bg-green-400 rounded-full pulse-glow"></span>
                <span class="text-sm text-gray-300">全新 AI 视频模型 3.0 已上线</span>
            </div>
            
            <h1 class="text-5xl md:text-7xl font-bold mb-6 leading-tight">
                用 <span class="gradient-text">AI</span> 一键创作<br>
                专业级短视频
            </h1>
            
            <p class="text-xl text-gray-400 max-w-2xl mx-auto mb-10 leading-relaxed">
                文字生成视频、数字人口播、智能剪辑、多语言翻译。<br>
                无需拍摄，3分钟产出爆款短视频，助力内容创作与跨境营销。
            </p>
            
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 mb-16">
                <button class="btn-primary px-8 py-4 rounded-xl font-semibold text-white text-lg w-full sm:w-auto">
                    🚀 免费开始创作
                </button>
                <button class="btn-secondary px-8 py-4 rounded-xl font-semibold w-full sm:w-auto flex items-center justify-center gap-2">
                    <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M8 5v14l11-7z"/>
                    </svg>
                    观看演示
                </button>
            </div>
            
            <!-- 视频预览区 -->
            <div class="relative max-w-5xl mx-auto float-animation">
                <div class="glass-card rounded-3xl p-4 glow-purple">
                    <div class="aspect-video bg-gradient-to-br from-purple-900/30 via-blue-900/30 to-cyan-900/30 rounded-2xl relative overflow-hidden">
                        <!-- 模拟视频界面 -->
                        <div class="absolute inset-0 flex items-center justify-center">
                            <div class="text-center">
                                <div class="w-20 h-20 gradient-bg rounded-full flex items-center justify-center mx-auto mb-4 cursor-pointer hover:scale-110 transition-transform">
                                    <svg class="w-10 h-10 text-white ml-1" fill="currentColor" viewBox="0 0 24 24">
                                        <path d="M8 5v14l11-7z"/>
                                    </svg>
                                </div>
                                <p class="text-gray-400">AI 视频生成演示</p>
                            </div>
                        </div>
                        
                        <!-- 装饰元素 -->
                        <div class="absolute top-6 left-6 flex items-center gap-2">
                            <div class="w-3 h-3 rounded-full bg-red-500"></div>
                            <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
                            <div class="w-3 h-3 rounded-full bg-green-500"></div>
                        </div>
                        
                        <div class="absolute bottom-6 left-6 right-6">
                            <div class="h-1 bg-white/10 rounded-full overflow-hidden">
                                <div class="h-full gradient-bg w-1/3 rounded-full"></div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- 浮动标签 -->
                <div class="absolute -left-4 top-1/4 glass-card px-4 py-3 rounded-xl hidden lg:block">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 bg-purple-500/20 rounded-lg flex items-center justify-center">
                            <span class="text-xl">✨</span>
                        </div>
                        <div>
                            <p class="text-sm font-medium">文生视频</p>
                            <p class="text-xs text-gray-400">输入文字即刻生成</p>
                        </div>
                    </div>
                </div>
                
                <div class="absolute -right-4 top-1/2 glass-card px-4 py-3 rounded-xl hidden lg:block">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 bg-blue-500/20 rounded-lg flex items-center justify-center">
                            <span class="text-xl">👤</span>
                        </div>
                        <div>
                            <p class="text-sm font-medium">数字人口播</p>
                            <p class="text-xs text-gray-400">100+ 虚拟主播</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 信任标识 -->
    <section class="py-12 border-y border-white/5">
        <div class="max-w-7xl mx-auto px-6">
            <p class="text-center text-gray-500 text-sm mb-8">全球 100,000+ 创作者与企业信赖之选</p>
            <div class="flex flex-wrap items-center justify-center gap-12 opacity-40">
                <span class="text-xl font-bold text-gray-400">TikTok</span>
                <span class="text-xl font-bold text-gray-400">YouTube</span>
                <span class="text-xl font-bold text-gray-400">Instagram</span>
                <span class="text-xl font-bold text-gray-400">Amazon</span>
                <span class="text-xl font-bold text-gray-400">Shopify</span>
                <span class="text-xl font-bold text-gray-400">Meta</span>
            </div>
        </div>
    </section>

    <!-- 核心功能 -->
    <section id="features" class="py-24">
        <div class="max-w-7xl mx-auto px-6">
            <div class="text-center mb-16">
                <span class="text-purple-400 text-sm font-semibold tracking-wider uppercase">核心功能</span>
                <h2 class="text-4xl md:text-5xl font-bold mt-4 mb-6">
                    一站式 <span class="gradient-text">AI 视频创作</span> 解决方案
                </h2>
                <p class="text-gray-400 text-lg max-w-2xl mx-auto">
                    从创意生成到成品输出，AI 全程助力，让每个人都能轻松制作专业短视频
                </p>
            </div>
            
            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- 功能1 -->
                <div class="feature-card glass-card rounded-2xl p-6">
                    <div class="w-14 h-14 bg-gradient-to-br from-purple-500 to-purple-700 rounded-xl flex items-center justify-center mb-5">
                        <svg class="w-7 h-7 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"/>
                        </svg>
                    </div>
                    <h3 class="text-xl font-semibold mb-3">文生视频</h3>
                    <p class="text-gray-400 text-sm leading-relaxed">
                        输入文字描述，AI 自动生成高质量视频画面。支持写实、动漫、3D等多种风格。
                    </p>
                </div>
                
                <!-- 功能2 -->
                <div class="feature-card glass-card rounded-2xl p-6">
                    <div class="w-14 h-14 bg-gradient-to-br from-blue-500 to-blue-700 rounded-xl flex items-center justify-center mb-5">
                        <svg class="w-7 h-7 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
                        </svg>
                    </div>
                    <h3 class="text-xl font-semibold mb-3">数字人口播</h3>
                    <p class="text-gray-400 text-sm leading-relaxed">
                        100+ 超写实虚拟主播，支持 140+ 语言对口型，一张照片即可定制专属数字人。
                    </p>
                </div>
                
                <!-- 功能3 -->
                <div class="feature-card glass-card rounded-2xl p-6">
                    <div class="w-14 h-14 bg-gradient-to-br from-cyan-500 to-cyan-700 rounded-xl flex items-center justify-center mb-5">
                        <svg class="w-7 h-7 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.232 5.232l3.536 3.536m-2.036-5.036a2.5 2.5 0 113.536 3.536L6.5 21.036H3v-3.572L16.732 3.732z"/>
                        </svg>
                    </div>
                    <h3 class="text-xl font-semibold mb-3">智能剪辑</h3>
                    <p class="text-gray-400 text-sm leading-relaxed">
                        AI 自动识别精彩片段，智能配字幕、转场、背景音乐，批量出片效率提升 10 倍。
                    </p>
                </div>
                
                <!-- 功能4 -->
                <div class="feature-card glass-card rounded-2xl p-6">
                    <div class="w-14 h-14 bg-gradient-to-br from-pink-500 to-pink-700 rounded-xl flex items-center justify-center mb-5">
                        <svg class="w-7 h-7 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5h12M9 3v2m1.048 9.5A18.022 18.022 0 016.412 9m6.088 9h7M11 21l5-10 5 10M12.751 5C11.783 10.77 8.07 15.61 3 18.129"/>
                        </svg>
                    </div>
                    <h3 class="text-xl font-semibold mb-3">多语言翻译</h3>
                    <p class="text-gray-400 text-sm leading-relaxed">
                        一键视频翻译，自动对口型、配字幕，轻松打造多语言内容，进军全球市场。
                    </p>
                </div>
            </div>
            
            <!-- 更多功能 -->
            <div class="grid md:grid-cols-3 gap-6 mt-8">
                <div class="feature-card glass-card rounded-2xl p-6">
                    <h4 class="font-semibold mb-2 flex items-center gap-2">
                        <span class="text-purple-400">🎬</span> 图生视频
                    </h4>
                    <p class="text-gray-400 text-sm">上传静态图片，AI 让画面动起来，打造电影级动态效果</p>
                </div>
                <div class="feature-card glass-card rounded-2xl p-6">
                    <h4 class="font-semibold mb-2 flex items-center gap-2">
                        <span class="text-blue-400">📝</span> AI 脚本生成
                    </h4>
                    <p class="text-gray-400 text-sm">输入主题自动生成爆款脚本，分镜、文案、旁白一站式输出</p>
                </div>
                <div class="feature-card glass-card rounded-2xl p-6">
                    <h4 class="font-semibold mb-2 flex items-center gap-2">
                        <span class="text-cyan-400">🎵</span> AI 配乐
                    </h4>
                    <p class="text-gray-400 text-sm">智能匹配背景音乐与音效，自动卡点节奏，版权无忧</p>
                </div>
            </div>
        </div>
    </section>

    <!-- 作品展示 -->
    <section id="showcase" class="py-24 bg-gradient-to-b from-transparent via-purple-950/10 to-transparent">
        <div class="max-w-7xl mx-auto px-6">
            <div class="text-center mb-16">
                <span class="text-purple-400 text-sm font-semibold tracking-wider uppercase">作品展示</span>
                <h2 class="text-4xl md:text-5xl font-bold mt-4 mb-6">
                    AI 创作的 <span class="gradient-text">无限可能</span>
                </h2>
                <p class="text-gray-400 text-lg max-w-2xl mx-auto">
                    来自全球创作者的 AI 视频作品，激发你的创作灵感
                </p>
            </div>
            
            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- 视频卡片1 -->
                <div class="video-card relative rounded-2xl overflow-hidden aspect-[9/16] cursor-pointer">
                    <div class="absolute inset-0 bg-gradient-to-br from-purple-600/40 to-pink-600/40"></div>
                    <div class="absolute inset-0 bg-black/20"></div>
                    <div class="play-btn absolute top-1/2 left-1/2 w-16 h-16 bg-white/20 backdrop-blur rounded-full flex items-center justify-center z-10">
                        <svg class="w-8 h-8 text-white ml-1" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M8 5v14l11-7z"/>
                        </svg>
                    </div>
                    <div class="absolute bottom-0 left-0 right-0 p-5 z-10">
                        <span class="text-xs bg-purple-500/50 backdrop-blur px-2 py-1 rounded-full mb-2 inline-block">二次元动漫</span>
                        <h4 class="font-semibold text-lg">赛博朋克少女</h4>
                        <p class="text-gray-300 text-sm">@创作者小明</p>
                    </div>
                </div>
                
                <!-- 视频卡片2 -->
                <div class="video-card relative rounded-2xl overflow-hidden aspect-[9/16] cursor-pointer">
                    <div class="absolute inset-0 bg-gradient-to-br from-blue-600/40 to-cyan-600/40"></div>
                    <div class="absolute inset-0 bg-black/20"></div>
                    <div class="play-btn absolute top-1/2 left-1/2 w-16 h-16 bg-white/20 backdrop-blur rounded-full flex items-center justify-center z-10">
                        <svg class="w-8 h-8 text-white ml-1" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M8 5v14l11-7z"/>
                        </svg>
                    </div>
                    <div class="absolute bottom-0 left-0 right-0 p-5 z-10">
                        <span class="text-xs bg-blue-500/50 backdrop-blur px-2 py-1 rounded-full mb-2 inline-block">数字人口播</span>
                        <h4 class="font-semibold text-lg">产品介绍短片</h4>
                        <p class="text-gray-300 text-sm">@跨境电商工作室</p>
                    </div>
                </div>
                
                <!-- 视频卡片3 -->
                <div class="video-card relative rounded-2xl overflow-hidden aspect-[9/16] cursor-pointer">
                    <div class="absolute inset-0 bg-gradient-to-br from-amber-600/40 to-orange-600/40"></div>
                    <div class="absolute inset-0 bg-black/20"></div>
                    <div class="play-btn absolute top-1/2 left-1/2 w-16 h-16 bg-white/20 backdrop-blur rounded-full flex items-center justify-center z-10">
                        <svg class="w-8 h-8 text-white ml-1" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M8 5v14l11-7z"/>
                        </svg>
                    </div>
                    <div class="absolute bottom-0 left-0 right-0 p-5 z-10">
                        <span class="text-xs bg-amber-500/50 backdrop-blur px-2 py-1 rounded-full mb-2 inline-block">写实电影</span>
                        <h4 class="font-semibold text-lg">自然风光短片</h4>
                        <p class="text-gray-300 text-sm">@影视创作者</p>
                    </div>
                </div>
            </div>
            
            <div class="text-center mt-12">
                <button class="btn-secondary px-6 py-3 rounded-xl font-medium inline-flex items-center gap-2">
                    查看更多作品
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"/>
                    </svg>
                </button>
            </div>
        </div>
    </section>

    <!-- 应用场景 -->
    <section id="scenes" class="py-24">
        <div class="max-w-7xl mx-auto px-6">
            <div class="text-center mb-16">
                <span class="text-purple-400 text-sm font-semibold tracking-wider uppercase">应用场景</span>
                <h2 class="text-4xl md:text-5xl font-bold mt-4 mb-6">
                    适用于 <span class="gradient-text">各行各业</span> 的视频创作
                </h2>
                <p class="text-gray-400 text-lg max-w-2xl mx-auto">
                    无论你是内容创作者、电商卖家还是企业营销人员，都能找到适合的解决方案
                </p>
            </div>
            
            <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- 场景1 -->
                <div class="scene-card rounded-2xl h-80 bg-gradient-to-br from-purple-600/30 to-pink-600/30">
                    <div class="scene-card-content h-full flex flex-col justify-end p-6">
                        <div class="text-4xl mb-4">🛒</div>
                        <h3 class="text-xl font-bold mb-2">跨境电商</h3>
                        <p class="text-gray-300 text-sm">快速生成多语言商品展示视频，提升亚马逊、独立站转化率</p>
                    </div>
                </div>
                
                <!-- 场景2 -->
                <div class="scene-card rounded-2xl h-80 bg-gradient-to-br from-blue-600/30 to-cyan-600/30">
                    <div class="scene-card-content h-full flex flex-col justify-end p-6">
                        <div class="text-4xl mb-4">📱</div>
                        <h3 class="text-xl font-bold mb-2">自媒体创作</h3>
                        <p class="text-gray-300 text-sm">批量产出 TikTok/YouTube/Reels 短视频，快速涨粉变现</p>
                    </div>
                </div>
                
                <!-- 场景3 -->
                <div class="scene-card rounded-2xl h-80 bg-gradient-to-br from-green-600/30 to-teal-600/30">
                    <div class="scene-card-content h-full flex flex-col justify-end p-6">
                        <div class="text-4xl mb-4">📚</div>
                        <h3 class="text-xl font-bold mb-2">教育知识</h3>
                        <p class="text-gray-300 text-sm">数字人讲解课程，知识付费、在线教育视频高效制作</p>
                    </div>
                </div>
                
                <!-- 场景4 -->
                <div class="scene-card rounded-2xl h-80 bg-gradient-to-br from-orange-600/30 to-red-600/30">
                    <div class="scene-card-content h-full flex flex-col justify-end p-6">
                        <div class="text-4xl mb-4">🏢</div>
                        <h3 class="text-xl font-bold mb-2">企业营销</h3>
                        <p class="text-gray-300 text-sm">品牌宣传、产品发布、企业培训，低成本专业视频内容</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 定价方案 -->
    <section id="pricing" class="py-24 bg-gradient-to-b from-transparent via-blue-950/10 to-transparent">
        <div class="max-w-7xl mx-auto px-6">
            <div class="text-center mb-16">
                <span class="text-purple-400 text-sm font-semibold tracking-wider uppercase">定价方案</span>
                <h2 class="text-4xl md:text-5xl font-bold mt-4 mb-6">
                    选择适合你的 <span class="gradient-text">创作计划</span>
                </h2>
                <p class="text-gray-400 text-lg max-w-2xl mx-auto">
                    灵活的定价方案，从免费试用开始，按需升级
                </p>
            </div>
            
            <div class="grid md:grid-cols-3 gap-8 max-w-5xl mx-auto">
                <!-- 免费版 -->
                <div class="pricing-card glass-card rounded-2xl p-8">
                    <h3 class="text-xl font-semibold mb-2">免费版</h3>
                    <p class="text-gray-400 text-sm mb-6">适合初次体验 AI 视频创作</p>
                    <div class="mb-8">
                        <span class="text-5xl font-bold">$0</span>
                        <span class="text-gray-400">/月</span>
                    </div>
                    <ul class="space-y-4 mb-8">
                        <li class="flex items-start gap-3 text-sm">
                            <svg class="w-5 h-5 text-green-400 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            每月 5 分钟视频生成额度
                        </li>
                        <li class="flex items-start gap-3 text-sm">
                            <svg class="w-5 h-5 text-green-400 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            基础数字人模型
                        </li>
                        <li class="flex items-start gap-3 text-sm">
                            <svg class="w-5 h-5 text-green-400 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            720P 分辨率导出
                        </li>
                        <li class="flex items-start gap-3 text-sm text-gray-500">
                            <svg class="w-5 h-5 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
                            </svg>
                            带 VidAI 水印
                        </li>
                    </ul>
                    <button class="w-full btn-secondary py-3 rounded-xl font-medium">
                        免费开始
                    </button>
                </div>
                
                <!-- 专业版 -->
                <div class="pricing-card pricing-popular rounded-2xl p-8 relative">
                    <div class="absolute -top-4 left-1/2 -translate-x-1/2 gradient-bg px-4 py-1 rounded-full text-sm font-medium">
                        最受欢迎
                    </div>
                    <h3 class="text-xl font-semibold mb-2">专业版</h3>
                    <p class="text-gray-400 text-sm mb-6">适合专业创作者与小型团队</p>
                    <div class="mb-8">
                        <span class="text-5xl font-bold">$29</span>
                        <span class="text-gray-400">/月</span>
                    </div>
                    <ul class="space-y-4 mb-8">
                        <li class="flex items-start gap-3 text-sm">
                            <svg class="w-5 h-5 text-green-400 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            每月 30 分钟视频生成额度
                        </li>
                        <li class="flex items-start gap-3 text-sm">
                            <svg class="w-5 h-5 text-green-400 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            全部 100+ 数字人模型
                        </li>
                        <li class="flex items-start gap-3 text-sm">
                            <svg class="w-5 h-5 text-green-400 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            1080P 高清无水印导出
                        </li>
                        <li class="flex items-start gap-3 text-sm">
                            <svg class="w-5 h-5 text-green-400 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            140+ 语言翻译对口型
                        </li>
                        <li class="flex items-start gap-3 text-sm">
                            <svg class="w-5 h-5 text-green-400 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            商业使用授权
                        </li>
                    </ul>
                    <button class="w-full btn-primary py-3 rounded-xl font-medium text-white">
                        立即升级
                    </button>
                </div>
                
                <!-- 企业版 -->
                <div class="pricing-card glass-card rounded-2xl p-8">
                    <h3 class="text-xl font-semibold mb-2">企业版</h3>
                    <p class="text-gray-400 text-sm mb-6">适合企业与大型团队使用</p>
                    <div class="mb-8">
                        <span class="text-5xl font-bold">定制</span>
                    </div>
                    <ul class="space-y-4 mb-8">
                        <li class="flex items-start gap-3 text-sm">
                            <svg class="w-5 h-5 text-green-400 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            无限视频生成额度
                        </li>
                        <li class="flex items-start gap-3 text-sm">
                            <svg class="w-5 h-5 text-green-400 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            专属定制数字人形象
                        </li>
                        <li class="flex items-start gap-3 text-sm">
                            <svg class="w-5 h-5 text-green-400 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            4K 超高清导出
                        </li>
                        <li class="flex items-start gap-3 text-sm">
                            <svg class="w-5 h-5 text-green-400 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            API 接口接入
                        </li>
                        <li class="flex items-start gap-3 text-sm">
                            <svg class="w-5 h-5 text-green-400 flex-shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                            </svg>
                            专属客户经理支持
                        </li>
                    </ul>
                    <button class="w-full btn-secondary py-3 rounded-xl font-medium">
                        联系销售
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- FAQ -->
    <section id="faq" class="py-24">
        <div class="max-w-3xl mx-auto px-6">
            <div class="text-center mb-16">
                <span class="text-purple-400 text-sm font-semibold tracking-wider uppercase">常见问题</span>
                <h2 class="text-4xl md:text-5xl font-bold mt-4 mb-6">
                    <span class="gradient-text">FAQ</span> 常见问题
                </h2>
            </div>
            
            <div class="space-y-4">
                <div class="faq-item glass-card rounded-xl overflow-hidden">
                    <details class="group">
                        <summary class="flex items-center justify-between p-6 cursor-pointer list-none">
                            <span class="font-medium">生成的视频可以商用吗？</span>
                            <span class="faq-icon text-2xl text-purple-400">+</span>
                        </summary>
                        <div class="px-6 pb-6 text-gray-400 text-sm leading-relaxed">
                            专业版及以上套餐生成的视频均拥有完整商业使用权，可用于电商、广告、社交媒体等商业场景。免费版生成的视频仅供个人学习体验使用。
                        </div>
                    </details>
                </div>
                
                <div class="faq-item glass-card rounded-xl overflow-hidden">
                    <details class="group">
                        <summary class="flex items-center justify-between p-6 cursor-pointer list-none">
                            <span class="font-medium">AI 生成一段视频需要多长时间？</span>
                            <span class="faq-icon text-2xl text-purple-400">+</span>
                        </summary>
                        <div class="px-6 pb-6 text-gray-400 text-sm leading-relaxed">
                            根据视频长度和复杂度不同，一般 1 分钟视频生成时间约 3-10 分钟。数字人口播类视频生成速度较快，文生视频类根据画面复杂度时间略有差异。
                        </div>
                    </details>
                </div>
                
                <div class="faq-item glass-card rounded-xl overflow-hidden">
                    <details class="group">
                        <summary class="flex items-center justify-between p-6 cursor-pointer list-none">
                            <span class="font-medium">可以用自己的形象创建数字人吗？</span>
                            <span class="faq-icon text-2xl text-purple-400">+</span>
                        </summary>
                        <div class="px-6 pb-6 text-gray-400 text-sm leading-relaxed">
                            可以！上传一张清晰的正面照片即可创建专属数字人形象。专业版支持创建 3 个专属数字人，企业版支持无限量定制。
                        </div>
                    </details>
                </div>
                
                <div class="faq-item glass-card rounded-xl overflow-hidden">
                    <details class="group">
                        <summary class="flex items-center justify-between p-6 cursor-pointer list-none">
                            <span class="font-medium">支持哪些语言的配音和翻译？</span>
                            <span class="faq-icon text-2xl text-purple-400">+</span>
                        </summary>
                        <div class="px-6 pb-6 text-gray-400 text-sm leading-relaxed">
                            支持 140+ 种语言和口音，包括英语、日语、韩语、法语、德语、西班牙语等主流语言，以及多种地方口音。视频翻译功能支持自动对口型。
                        </div>
                    </details>
                </div>
                
                <div class="faq-item glass-card rounded-xl overflow-hidden">
                    <details class="group">
                        <summary class="flex items-center justify-between p-6 cursor-pointer list-none">
                            <span class="font-medium">月度用不完的额度可以结转吗？</span>
                            <span class="faq-icon text-2xl text-purple-400">+</span>
                        </summary>
                        <div class="px-6 pb-6 text-gray-400 text-sm leading-relaxed">
                            月度额度当月有效，不支持结转下月。如果经常不够用，建议升级到更高套餐或购买加量包，加量包额度永久有效。
                        </div>
                    </details>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA区域 -->
    <section class="py-24">
        <div class="max-w-5xl mx-auto px-6">
            <div class="relative glass-card rounded-3xl p-12 md:p-16 text-center overflow-hidden glow-purple">
                <div class="absolute top-0 left-1/2 -translate-x-1/2 w-96 h-96 bg-purple-500/20 rounded-full blur-3xl"></div>
                
                <div class="relative z-10">
                    <h2 class="text-3xl md:text-5xl font-bold mb-6">
                        开启你的 <span class="gradient-text">AI 视频创作</span> 之旅
                    </h2>
                    <p class="text-gray-400 text-lg mb-10 max-w-xl mx-auto">
                        注册即送免费额度，无需信用卡，立即体验 AI 视频创作的魅力
                    </p>
                    <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
                        <button class="btn-primary px-8 py-4 rounded-xl font-semibold text-white text-lg w-full sm:w-auto">
                            🚀 免费开始创作
                        </button>
                        <button class="btn-secondary px-8 py-4 rounded-xl font-semibold w-full sm:w-auto">
                            预约产品演示
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 页脚 -->
    <footer class="border-t border-white/5 py-16">
        <div class="max-w-7xl mx-auto px-6">
            <div class="grid md:grid-cols-5 gap-10 mb-12">
                <div class="md:col-span-2">
                    <div class="flex items-center gap-2 mb-4">
                        <div class="w-10 h-10 gradient-bg rounded-xl flex items-center justify-center">
                            <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"/>
                            </svg>
                        </div>
                        <span class="text-xl font-bold">Vid<span class="gradient-text">AI</span></span>
                    </div>
                    <p class="text-gray-400 text-sm leading-relaxed mb-6 max-w-xs">
                        下一代 AI 智能短视频创作平台，让每个人都能轻松制作专业级视频内容。
                    </p>
                    <div class="flex gap-4">
                        <a href="#" class="w-10 h-10 glass-card rounded-lg flex items-center justify-center hover:bg-white/10 transition-colors">
                            <span>𝕏</span>
                        </a>
                        <a href="#" class="w-10 h-10 glass-card rounded-lg flex items-center justify-center hover:bg-white/10 transition-colors">
                            <span>in</span>
                        </a>
                        <a href="#" class="w-10 h-10 glass-card rounded-lg flex items-center justify-center hover:bg-white/10 transition-colors">
                            <span>▶</span>
                        </a>
                    </div>
                </div>
                
                <div>
                    <h4 class="font-semibold mb-4">产品</h4>
                    <ul class="space-y-3 text-sm text-gray-400">
                        <li><a href="#" class="hover:text-white transition-colors">文生视频</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">数字人口播</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">AI 剪辑</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">视频翻译</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">API 接口</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="font-semibold mb-4">资源</h4>
                    <ul class="space-y-3 text-sm text-gray-400">
                        <li><a href="#" class="hover:text-white transition-colors">帮助中心</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">使用教程</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">创作灵感</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">博客</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="font-semibold mb-4">公司</h4>
                    <ul class="space-y-3 text-sm text-gray-400">
                        <li><a href="#" class="hover:text-white transition-colors">关于我们</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">联系我们</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">隐私政策</a></li>
                        <li><a href="#" class="hover:text-white transition-colors">服务条款</a></li>
                    </ul>
                </div>
            </div>
            
            <div class="border-t border-white/5 pt-8 flex flex-col md:flex-row items-center justify-between gap-4">
                <p class="text-gray-500 text-sm">© 2026 VidAI. All rights reserved.</p>
                <p class="text-gray-500 text-sm">Made with ❤️ for creators worldwide</p>
            </div>
        </div>
    </footer>

    <script>
        // 平滑滚动
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // 导航栏滚动效果
        window.addEventListener('scroll', () => {
            const nav = document.querySelector('nav');
            if (window.scrollY > 50) {
                nav.classList.add('border-white/10');
            } else {
                nav.classList.remove('border-white/10');
            }
        });

        // 滚动动画
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        document.querySelectorAll('.feature-card, .video-card, .scene-card, .pricing-card, .faq-item').forEach(el => {
            el.style.opacity = '0';
            el.style.transform = 'translateY(30px)';
            el.style.transition = 'all 0.6s cubic-bezier(0.4, 0, 0.2, 1)';
            observer.observe(el);
        });
    </script>
</body>
</html>
