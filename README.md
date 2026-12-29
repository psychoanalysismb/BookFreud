<!DOCTYPE html>
<html lang="zh-Hant" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>佛洛伊德陪你讀一本書｜臺灣精神分析學會推廣計畫</title>
    <!-- 引入 Google Fonts: Noto Serif TC (標題襯線) 與 Noto Sans TC (內文無襯線) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;600&family=Noto+Serif+TC:wght@400;600;700&display=swap" rel="stylesheet">
    <!-- 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        paper: '#F8F5F0',
                        paperDark: '#EFEAE1',
                        walnut: '#2C2623',
                        walnutLight: '#574E49',
                        sage: '#5A6E65',
                        sageHover: '#485951',
                        sageLight: '#E8EDE9',
                        bronze: '#A67C52',
                        bronzeLight: '#F3ECE4',
                    },
                    fontFamily: {
                        serif: ['"Noto Serif TC"', 'serif'],
                        sans: ['"Noto Sans TC"', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        /* 細膩的紙張紋理背景效果 */
        body {
            background-color: #F8F5F0;
            color: #2C2623;
            background-image: radial-gradient(rgba(166, 124, 82, 0.06) 1px, transparent 0);
            background-size: 28px 28px;
        }
        /* 自訂捲軸美化 */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #F8F5F0;
        }
        ::-webkit-scrollbar-thumb {
            background: #D4C8BA;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #A67C52;
        }
        /* 淡入動畫 */
        .fade-in {
            animation: fadeIn 0.4s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-sage selection:text-white">

    <!-- 頂部固定導覽列 -->
    <header class="fixed top-0 left-0 right-0 z-40 bg-paper/90 backdrop-blur-md border-b border-bronze/15 transition-all duration-300" id="navbar">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <!-- Logo -->
                <a href="#hero" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 rounded-full bg-sage text-white flex items-center justify-center font-serif text-lg shadow-sm group-hover:bg-sageHover transition-colors">
                        讀
                    </div>
                    <div class="flex flex-col">
                        <span class="font-serif font-semibold text-lg text-walnut tracking-wide leading-tight">佛洛伊德陪你讀一本書</span>
                        <span class="text-[11px] text-bronze tracking-widest uppercase">臺灣精神分析學會推廣計畫</span>
                    </div>
                </a>

                <!-- 桌面版選單 -->
                <nav class="hidden md:flex items-center gap-8">
                    <a href="#events" class="text-sm font-medium text-walnutLight hover:text-sage transition-colors">進行中的活動</a>
                    <a href="#speaker" class="text-sm font-medium text-walnutLight hover:text-sage transition-colors">擔任演講者</a>
                    <a href="#venue" class="text-sm font-medium text-walnutLight hover:text-sage transition-colors">場地合作</a>
                    <a href="#donate" class="px-5 py-2.5 rounded-full bg-sage text-white text-sm font-medium hover:bg-sageHover transition-all shadow-sm hover:shadow">捐款支持</a>
                </nav>

                <!-- 手機版選單按鈕 -->
                <button id="mobile-menu-btn" class="md:hidden p-2 rounded-lg text-walnut hover:bg-paperDark transition-colors" aria-label="開啟選單">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                </button>
            </div>
        </div>

        <!-- 手機版展開選單 -->
        <div id="mobile-menu" class="hidden md:hidden bg-paper border-b border-bronze/15 px-4 pt-2 pb-6 space-y-3 shadow-lg">
            <a href="#events" class="block py-2 text-walnutLight hover:text-sage font-medium border-b border-bronze/10">進行中的活動</a>
            <a href="#speaker" class="block py-2 text-walnutLight hover:text-sage font-medium border-b border-bronze/10">我願意擔任演講者</a>
            <a href="#venue" class="block py-2 text-walnutLight hover:text-sage font-medium border-b border-bronze/10">提供場地合作</a>
            <a href="#donate" class="block py-3 text-center rounded-xl bg-sage text-white font-medium mt-2">捐款支持</a>
        </div>
    </header>

    <main>
        <!-- 主視覺 Hero 區塊 -->
        <section id="hero" class="relative pt-32 pb-20 lg:pt-44 lg:pb-32 overflow-hidden">
            <!-- 裝飾性背景光暈 -->
            <div class="absolute top-20 right-0 -mr-32 w-96 h-96 rounded-full bg-bronze/10 blur-3xl pointer-events-none"></div>
            <div class="absolute bottom-0 left-0 -ml-24 w-80 h-80 rounded-full bg-sage/10 blur-3xl pointer-events-none"></div>

            <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10">
                <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-bronzeLight border border-bronze/25 text-bronze text-xs font-medium tracking-widest mb-8">
                    <span class="w-1.5 h-1.5 rounded-full bg-bronze"></span>
                    臺灣精神分析學會 ‧ 在地人文閱讀計畫
                </div>
                
                <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold text-walnut tracking-tight leading-tight mb-6">
                    佛洛伊德陪你讀一本書
                </h1>
                
                <p class="font-serif text-lg sm:text-xl text-walnutLight/90 max-w-2xl mx-auto leading-relaxed mb-4 italic">
                    「一本書就像一把斧頭，劈開我們心中那片冰封的海。」
                </p>
                <p class="text-sm sm:text-base text-walnutLight/80 max-w-2xl mx-auto leading-relaxed mb-10">
                    在獨立書店的燈光與圖書館的靜謐裡，邀請精神分析師與臨床工作者走入日常，陪你透過一本書的文字，重新聆聽夢境、渴望、失落與內在的微小回聲。
                </p>

                <div class="flex flex-wrap items-center justify-center gap-4">
                    <a href="#events" class="px-7 py-3.5 rounded-full bg-sage text-white font-medium hover:bg-sageHover transition-all shadow-md hover:shadow-lg flex items-center gap-2">
                        <span>探索進行中活動</span>
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </a>
                    <a href="#venue" class="px-7 py-3.5 rounded-full bg-white text-walnut border border-bronze/30 font-medium hover:bg-bronzeLight transition-all shadow-sm">
                        申請場地合作
                    </a>
                    <a href="#donate" class="px-7 py-3.5 rounded-full text-bronze hover:text-walnut font-medium underline underline-offset-4 decoration-bronze/40 transition-colors">
                        支持推廣計畫
                    </a>
                </div>

                <!-- 計畫精神小卡 -->
                <div class="mt-16 grid grid-cols-1 sm:grid-cols-3 gap-6 max-w-3xl mx-auto text-left">
                    <div class="bg-white/70 backdrop-blur-sm p-5 rounded-2xl border border-bronze/15">
                        <div class="text-bronze font-serif font-semibold text-base mb-1">01. 走入日常</div>
                        <p class="text-xs text-walnutLight leading-relaxed">與各地獨立書店及公共圖書館攜手，讓精神分析走出診間，成為可親近的深夜沙龍。</p>
                    </div>
                    <div class="bg-white/70 backdrop-blur-sm p-5 rounded-2xl border border-bronze/15">
                        <div class="text-bronze font-serif font-semibold text-base mb-1">02. 專業導讀</div>
                        <p class="text-xs text-walnutLight leading-relaxed">由臺灣精神分析學會會員親自領讀，從文學、電影到經典心理文本的深度對話。</p>
                    </div>
                    <div class="bg-white/70 backdrop-blur-sm p-5 rounded-2xl border border-bronze/15">
                        <div class="text-bronze font-serif font-semibold text-base mb-1">03. 公益推廣</div>
                        <p class="text-xs text-walnutLight leading-relaxed">多數場次免費開放參與，透過大眾支持與場地合作，將閱讀的種子散播至每個角落。</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- 區塊 1: 進行中的活動 -->
        <section id="events" class="py-20 bg-paperDark/60 border-t border-b border-bronze/10">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
                    <div>
                        <span class="text-xs font-medium tracking-widest text-bronze uppercase block mb-2">Ongoing Events</span>
                        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-walnut">進行中的活動</h2>
                        <p class="text-walnutLight mt-3 text-sm sm:text-base max-w-xl">選擇您所在的地區，找一場適合今晚的閱讀沙龍，與我們一同翻開書頁。</p>
                    </div>

                    <!-- 地區篩選標籤 -->
                    <div class="flex flex-wrap gap-2" id="region-filters">
                        <button data-region="all" class="filter-btn px-4 py-2 rounded-full text-sm font-medium transition-all bg-sage text-white shadow-sm">全部</button>
                        <button data-region="北部" class="filter-btn px-4 py-2 rounded-full text-sm font-medium transition-all bg-white text-walnutLight border border-bronze/20 hover:border-sage">北部</button>
                        <button data-region="中部" class="filter-btn px-4 py-2 rounded-full text-sm font-medium transition-all bg-white text-walnutLight border border-bronze/20 hover:border-sage">中部</button>
                        <button data-region="南部" class="filter-btn px-4 py-2 rounded-full text-sm font-medium transition-all bg-white text-walnutLight border border-bronze/20 hover:border-sage">南部</button>
                        <button data-region="東部／線上" class="filter-btn px-4 py-2 rounded-full text-sm font-medium transition-all bg-white text-walnutLight border border-bronze/20 hover:border-sage">東部／線上</button>
                    </div>
                </div>

                <!-- 活動卡片網格 -->
                <div id="events-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-2 gap-8">
                    <!-- 由 JavaScript 動態渲染 -->
                </div>
            </div>
        </section>

        <!-- 區塊 2: 我願意擔任演講者 (限臺灣精神分析學會會員) -->
        <section id="speaker" class="py-20 bg-paper">
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-12">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sageLight text-sage text-xs font-medium mb-3">
                        限臺灣精神分析學會會員
                    </div>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-walnut">我願意擔任演講者</h2>
                    <p class="text-walnutLight mt-3 text-sm sm:text-base max-w-2xl mx-auto leading-relaxed">
                        本計畫誠摯邀請學會會員共同參與推廣，透過您擅長或喜愛的文學、哲學與精神分析文本，與大眾開啟一場溫暖的思辨對話。
                    </p>
                </div>

                <div class="bg-white rounded-3xl p-6 sm:p-10 shadow-sm border border-bronze/15">
                    <form id="speaker-form" class="space-y-6">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                            <div>
                                <label class="block text-sm font-medium text-walnut mb-2">姓名 <span class="text-bronze">*</span></label>
                                <input type="text" name="name" required placeholder="請輸入您的真實姓名" class="w-full px-4 py-3 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 focus:border-sage transition-all text-sm">
                            </div>
                            <div>
                                <label class="block text-sm font-medium text-walnut mb-2">會員身分／編號 <span class="text-bronze">*</span></label>
                                <input type="text" name="memberId" required placeholder="例：正式會員 / TPAS-1234" class="w-full px-4 py-3 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 focus:border-sage transition-all text-sm">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                            <div>
                                <label class="block text-sm font-medium text-walnut mb-2">電子郵件 <span class="text-bronze">*</span></label>
                                <input type="email" name="email" required placeholder="example@domain.com" class="w-full px-4 py-3 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 focus:border-sage transition-all text-sm">
                            </div>
                            <div>
                                <label class="block text-sm font-medium text-walnut mb-2">聯絡電話 <span class="text-bronze">*</span></label>
                                <input type="tel" name="phone" required placeholder="09XX-XXX-XXX" class="w-full px-4 py-3 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 focus:border-sage transition-all text-sm">
                            </div>
                        </div>

                        <div>
                            <label class="block text-sm font-medium text-walnut mb-2">預計導讀書目或主題方向 <span class="text-bronze">*</span></label>
                            <textarea name="topic" required rows="3" placeholder="請簡述您想導讀的書名、作者，或欲探討的精神分析主題方向..." class="w-full px-4 py-3 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 focus:border-sage transition-all text-sm resize-none"></textarea>
                        </div>

                        <div>
                            <label class="block text-sm font-medium text-walnut mb-3">方便演講的地區（可複選）<span class="text-bronze">*</span></label>
                            <div class="flex flex-wrap gap-3">
                                <label class="inline-flex items-center gap-2 px-4 py-2 rounded-xl border border-bronze/20 bg-paper/30 cursor-pointer hover:bg-sageLight/50 transition-colors text-sm">
                                    <input type="checkbox" name="speakerRegions" value="北部" class="accent-sage w-4 h-4"> 北部
                                </label>
                                <label class="inline-flex items-center gap-2 px-4 py-2 rounded-xl border border-bronze/20 bg-paper/30 cursor-pointer hover:bg-sageLight/50 transition-colors text-sm">
                                    <input type="checkbox" name="speakerRegions" value="中部" class="accent-sage w-4 h-4"> 中部
                                </label>
                                <label class="inline-flex items-center gap-2 px-4 py-2 rounded-xl border border-bronze/20 bg-paper/30 cursor-pointer hover:bg-sageLight/50 transition-colors text-sm">
                                    <input type="checkbox" name="speakerRegions" value="南部" class="accent-sage w-4 h-4"> 南部
                                </label>
                                <label class="inline-flex items-center gap-2 px-4 py-2 rounded-xl border border-bronze/20 bg-paper/30 cursor-pointer hover:bg-sageLight/50 transition-colors text-sm">
                                    <input type="checkbox" name="speakerRegions" value="東部" class="accent-sage w-4 h-4"> 東部
                                </label>
                                <label class="inline-flex items-center gap-2 px-4 py-2 rounded-xl border border-bronze/20 bg-paper/30 cursor-pointer hover:bg-sageLight/50 transition-colors text-sm">
                                    <input type="checkbox" name="speakerRegions" value="線上" class="accent-sage w-4 h-4"> 線上講座
                                </label>
                            </div>
                        </div>

                        <div>
                            <label class="block text-sm font-medium text-walnut mb-2">方便時段與備註</label>
                            <textarea name="notes" rows="2" placeholder="例：週五晚上或週末下午較方便；若有指定合作的書店也可在此備註。" class="w-full px-4 py-3 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 focus:border-sage transition-all text-sm resize-none"></textarea>
                        </div>

                        <div class="pt-2">
                            <button type="submit" class="w-full py-3.5 rounded-xl bg-sage text-white font-medium hover:bg-sageHover transition-all shadow-sm hover:shadow flex items-center justify-center gap-2">
                                送出演講者報名意願
                            </button>
                            <p class="text-center text-xs text-walnutLight/70 mt-3">送出後，學會推廣組窗口將於 3 個工作天內與您聯繫確認細節。</p>
                        </div>
                    </form>
                </div>
            </div>
        </section>

        <!-- 區塊 3: 提供場地：徵求各地圖書館與獨立書店合作 -->
        <section id="venue" class="py-20 bg-paperDark/60 border-t border-b border-bronze/10">
            <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
                    <!-- 左側說明欄 -->
                    <div class="lg:col-span-5 space-y-6">
                        <span class="text-xs font-medium tracking-widest text-bronze uppercase block">Venue Partnership</span>
                        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-walnut leading-snug">提供場地：<br>徵求各地圖書館與獨立書店合作</h2>
                        <p class="text-walnutLight text-sm sm:text-base leading-relaxed">
                            我們相信每一座獨立書店與圖書館，都是城市裡承載靈魂與思緒的容器。誠摯邀請您提供一隅安靜的閱讀空間，與我們一起促成更多深刻的相遇。
                        </p>

                        <div class="space-y-4 pt-4">
                            <div class="flex gap-4">
                                <div class="w-8 h-8 rounded-full bg-sage/15 text-sage flex items-center justify-center shrink-0 font-serif font-semibold text-sm">1</div>
                                <div>
                                    <h4 class="font-medium text-walnut text-sm">學會提供資源</h4>
                                    <p class="text-xs text-walnutLight mt-1 leading-relaxed">媒合專業精神分析學會會員講者、規劃講座主題，並提供主視覺與線上宣傳協助。</p>
                                </div>
                            </div>
                            <div class="flex gap-4">
                                <div class="w-8 h-8 rounded-full bg-sage/15 text-sage flex items-center justify-center shrink-0 font-serif font-semibold text-sm">2</div>
                                <div>
                                    <h4 class="font-medium text-walnut text-sm">合作方提供空間</h4>
                                    <p class="text-xs text-walnutLight mt-1 leading-relaxed">提供可容納 15–50 人之閱讀或講座空間、基礎設備，並連結在地愛書讀者群。</p>
                                </div>
                            </div>
                            <div class="flex gap-4">
                                <div class="w-8 h-8 rounded-full bg-sage/15 text-sage flex items-center justify-center shrink-0 font-serif font-semibold text-sm">3</div>
                                <div>
                                    <h4 class="font-medium text-walnut text-sm">共創人文沙龍</h4>
                                    <p class="text-xs text-walnutLight mt-1 leading-relaxed">合作場地亦可搭配導讀書目進行主題選書展，深化閱讀與心靈探索的交流。</p>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- 右側表單欄 -->
                    <div class="lg:col-span-7 bg-white rounded-3xl p-6 sm:p-8 shadow-sm border border-bronze/15">
                        <form id="venue-form" class="space-y-5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                                <div>
                                    <label class="block text-sm font-medium text-walnut mb-1.5">場地／單位名稱 <span class="text-bronze">*</span></label>
                                    <input type="text" name="venueName" required placeholder="例：微光獨立書店" class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                                </div>
                                <div>
                                    <label class="block text-sm font-medium text-walnut mb-1.5">單位類型 <span class="text-bronze">*</span></label>
                                    <select name="venueType" required class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                                        <option value="">請選擇類型</option>
                                        <option value="公共圖書館">公共圖書館</option>
                                        <option value="獨立書店">獨立書店</option>
                                        <option value="藝文空間">藝文空間</option>
                                        <option value="其他">其他</option>
                                    </select>
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                                <div>
                                    <label class="block text-sm font-medium text-walnut mb-1.5">聯絡人姓名與職稱 <span class="text-bronze">*</span></label>
                                    <input type="text" name="contactName" required placeholder="例：陳小姐 / 店長" class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                                </div>
                                <div>
                                    <label class="block text-sm font-medium text-walnut mb-1.5">聯絡電話 <span class="text-bronze">*</span></label>
                                    <input type="tel" name="phone" required placeholder="09XX-XXX-XXX 或市話" class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                                </div>
                            </div>

                            <div>
                                <label class="block text-sm font-medium text-walnut mb-1.5">電子郵件 <span class="text-bronze">*</span></label>
                                <input type="email" name="email" required placeholder="example@bookstore.com" class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                            </div>

                            <div>
                                <label class="block text-sm font-medium text-walnut mb-1.5">所在縣市與地址 <span class="text-bronze">*</span></label>
                                <input type="text" name="address" required placeholder="請填寫完整縣市與場地地址" class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                                <div>
                                    <label class="block text-sm font-medium text-walnut mb-1.5">可容納人數 <span class="text-bronze">*</span></label>
                                    <input type="number" name="capacity" required min="5" placeholder="例：30" class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                                </div>
                                <div>
                                    <label class="block text-sm font-medium text-walnut mb-1.5">期望合作月份</label>
                                    <input type="month" name="preferredMonth" class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                                </div>
                            </div>

                            <div>
                                <label class="block text-sm font-medium text-walnut mb-2">場地設備（可複選）</label>
                                <div class="flex flex-wrap gap-3 text-sm">
                                    <label class="inline-flex items-center gap-1.5 cursor-pointer"><input type="checkbox" name="equipment" value="投影機" class="accent-sage"> 投影機</label>
                                    <label class="inline-flex items-center gap-1.5 cursor-pointer"><input type="checkbox" name="equipment" value="麥克風" class="accent-sage"> 麥克風／音響</label>
                                    <label class="inline-flex items-center gap-1.5 cursor-pointer"><input type="checkbox" name="equipment" value="座椅" class="accent-sage"> 活動座椅</label>
                                    <label class="inline-flex items-center gap-1.5 cursor-pointer"><input type="checkbox" name="equipment" value="Wi-Fi" class="accent-sage"> Wi-Fi</label>
                                    <label class="inline-flex items-center gap-1.5 cursor-pointer"><input type="checkbox" name="equipment" value="直播設備" class="accent-sage"> 線上直播設備</label>
                                </div>
                            </div>

                            <div>
                                <label class="block text-sm font-medium text-walnut mb-1.5">補充說明</label>
                                <textarea name="notes" rows="2" placeholder="場地特色、配合時段或特殊需求..." class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm resize-none"></textarea>
                            </div>

                            <button type="submit" class="w-full py-3.5 rounded-xl bg-bronze text-white font-medium hover:bg-[#916A44] transition-all shadow-sm hover:shadow">
                                提交場地合作申請
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- 區塊 4: 捐款支持 -->
        <section id="donate" class="py-20 bg-paper">
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-12">
                    <span class="text-xs font-medium tracking-widest text-bronze uppercase block mb-2">Support & Donate</span>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-walnut">捐款支持</h2>
                    <p class="text-walnutLight mt-3 text-sm sm:text-base max-w-2xl mx-auto leading-relaxed">
                        您的每一份支持，都將用於推動偏鄉與在地免費推廣講座、補助講者交通津貼、以及印製導讀閱讀材料，讓心理與文學的燈火照亮更多需要的地方。
                    </p>
                </div>

                <div class="bg-white rounded-3xl p-6 sm:p-10 shadow-sm border border-bronze/15">
                    <form id="donate-form" class="space-y-6">
                        <!-- 捐款頻率切換 -->
                        <div class="flex p-1.5 bg-paper rounded-2xl max-w-xs mx-auto border border-bronze/15">
                            <button type="button" data-freq="單筆捐款" class="freq-btn flex-1 py-2.5 rounded-xl text-sm font-medium bg-sage text-white shadow-sm transition-all">單筆捐款</button>
                            <button type="button" data-freq="定期定額" class="freq-btn flex-1 py-2.5 rounded-xl text-sm font-medium text-walnutLight hover:text-walnut transition-all">定期定額</button>
                        </div>

                        <!-- 金額選擇 -->
                        <div>
                            <label class="block text-sm font-medium text-walnut text-center mb-3">選擇支持金額 (TWD)</label>
                            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
                                <button type="button" data-amount="500" class="amount-btn py-3.5 rounded-xl border border-bronze/25 text-walnut font-serif font-semibold hover:border-sage transition-all">NT$ 500</button>
                                <button type="button" data-amount="1000" class="amount-btn py-3.5 rounded-xl border-2 border-sage bg-sageLight/60 text-sage font-serif font-semibold transition-all">NT$ 1,000</button>
                                <button type="button" data-amount="3000" class="amount-btn py-3.5 rounded-xl border border-bronze/25 text-walnut font-serif font-semibold hover:border-sage transition-all">NT$ 3,000</button>
                                <button type="button" data-amount="custom" class="amount-btn py-3.5 rounded-xl border border-bronze/25 text-walnut font-medium hover:border-sage transition-all text-sm">自訂金額</button>
                            </div>
                            <!-- 自訂金額輸入框 (預設隱藏) -->
                            <div id="custom-amount-wrapper" class="hidden mt-4 max-w-xs mx-auto">
                                <div class="relative">
                                    <span class="absolute left-4 top-1/2 -translate-y-1/2 text-walnutLight text-sm font-medium">NT$</span>
                                    <input type="number" id="custom-amount-input" min="100" placeholder="請輸入金額 (最低 100)" class="w-full pl-12 pr-4 py-3 rounded-xl bg-paper/50 border border-bronze/30 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                                </div>
                            </div>
                        </div>

                        <hr class="border-bronze/10">

                        <!-- 捐款人資料 -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                            <div>
                                <label class="block text-sm font-medium text-walnut mb-1.5">捐款人姓名（或填寫匿名）<span class="text-bronze">*</span></label>
                                <input type="text" name="donorName" required placeholder="例：王小明 或 匿名" class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                            </div>
                            <div>
                                <label class="block text-sm font-medium text-walnut mb-1.5">電子郵件（寄送感謝信）<span class="text-bronze">*</span></label>
                                <input type="email" name="donorEmail" required placeholder="example@domain.com" class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                            <div>
                                <label class="block text-sm font-medium text-walnut mb-1.5">收據類型</label>
                                <select name="receiptType" id="receipt-type" class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                                    <option value="不需收據">不需收據</option>
                                    <option value="電子收據">需要電子收據</option>
                                    <option value="紙本收據">需要紙本收據</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-sm font-medium text-walnut mb-1.5">抬頭／統編（選填）</label>
                                <input type="text" name="receiptTitle" placeholder="若需報帳請填寫抬頭與統編" class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                            </div>
                        </div>

                        <div class="pt-2">
                            <button type="submit" class="w-full py-4 rounded-xl bg-sage text-white font-medium text-base hover:bg-sageHover transition-all shadow-md hover:shadow-lg flex items-center justify-center gap-2">
                                <span>前往模擬捐款</span>
                                <span id="donate-btn-summary" class="text-xs bg-white/20 px-2.5 py-0.5 rounded-full">單筆 NT$ 1,000</span>
                            </button>
                            <p class="text-center text-xs text-walnutLight/70 mt-3">※ 本頁面為計畫展示版本，點擊後僅顯示模擬摘要，不會進行任何實際扣款。</p>
                        </div>
                    </form>
                </div>
            </div>
        </section>
    </main>

    <!-- 頁尾 Footer -->
    <footer class="bg-walnut text-paper/80 py-14 border-t border-bronze/20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row justify-between items-center gap-8 text-center md:text-left">
                <div>
                    <div class="font-serif text-xl text-white font-semibold tracking-wide mb-2">臺灣精神分析學會 ｜ 佛洛伊德陪你讀一本書</div>
                    <p class="text-sm text-paper/60 max-w-md leading-relaxed">透過精神分析的視角與文學的溫度，在各地獨立書店與圖書館，開啟一場關於自我與他者的深夜閱讀對話。</p>
                </div>
                <div class="space-y-2 text-sm">
                    <p>聯絡信箱：<a href="mailto:psychoanalysismb@gmail.com" class="text-bronze hover:underline">psychoanalysismb@gmail.com</a></p>
                    <p class="text-paper/50 text-xs">© 2027 臺灣精神分析學會 Taiwan Psychoanalytic Association</p>
                </div>
            </div>
        </div>
    </footer>

    <!-- 活動報名彈窗 Modal -->
    <div id="event-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-walnut/50 backdrop-blur-sm">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 shadow-2xl border border-bronze/20 relative fade-in">
            <button id="close-modal-btn" class="absolute top-5 right-5 text-walnutLight hover:text-walnut p-1 rounded-full hover:bg-paper transition-colors" aria-label="關閉">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
            </button>
            <div class="text-xs font-medium text-bronze tracking-wider uppercase mb-1">活動報名</div>
            <h3 id="modal-event-title" class="font-serif text-xl font-bold text-walnut mb-1"></h3>
            <p id="modal-event-meta" class="text-xs text-walnutLight mb-6"></p>

            <form id="event-reg-form" class="space-y-4">
                <input type="hidden" id="modal-event-id">
                <div>
                    <label class="block text-sm font-medium text-walnut mb-1">姓名 <span class="text-bronze">*</span></label>
                    <input type="text" required placeholder="請輸入您的姓名" class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                </div>
                <div>
                    <label class="block text-sm font-medium text-walnut mb-1">電子郵件 <span class="text-bronze">*</span></label>
                    <input type="email" required placeholder="將寄送行前通知信" class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                </div>
                <div>
                    <label class="block text-sm font-medium text-walnut mb-1">聯絡電話 <span class="text-bronze">*</span></label>
                    <input type="tel" required placeholder="09XX-XXX-XXX" class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                </div>
                <button type="submit" class="w-full py-3 rounded-xl bg-sage text-white font-medium hover:bg-sageHover transition-all mt-2">
                    確認送出報名
                </button>
            </form>
        </div>
    </div>

    <!-- 全域提示訊息 Toast / Dialog -->
    <div id="feedback-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-walnut/40 backdrop-blur-sm">
        <div class="bg-white rounded-3xl max-w-sm w-full p-8 text-center shadow-2xl border border-bronze/20 fade-in">
            <div class="w-14 h-14 rounded-full bg-sageLight text-sage flex items-center justify-center mx-auto mb-4">
                <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
            </div>
            <h3 id="feedback-title" class="font-serif text-xl font-bold text-walnut mb-2">已收到您的訊息</h3>
            <p id="feedback-message" class="text-sm text-walnutLight leading-relaxed mb-6"></p>
            <button id="close-feedback-btn" class="px-8 py-2.5 rounded-full bg-sage text-white text-sm font-medium hover:bg-sageHover transition-all">
                好的，我知道了
            </button>
        </div>
    </div>

    <script>
        // 模擬活動資料
        const eventsData = [
            {
                id: 1,
                region: '北部',
                status: '報名中',
                statusClass: 'bg-sageLight text-sage',
                date: '2026 年 1 月 16 日（五）19:30 - 21:00',
                location: '台北｜溫羅汀微光獨立書店',
                speaker: '林心怡 臨床心理師／學會正式會員',
                book: '《夢的解析》精選篇章導讀',
                desc: '為什麼我們總在夢裡重返未完成的告別？本場講座將以貼近日常的語言，陪你一同解讀潛意識悄悄寄出的信件。',
                isFull: false
            },
            {
                id: 2,
                region: '中部',
                status: '即將額滿',
                statusClass: 'bg-bronzeLight text-bronze',
                date: '2026 年 1 月 24 日（六）14:30 - 16:30',
                location: '台中｜臺中市立圖書館總館 講堂B',
                speaker: '陳思遠 精神科醫師／學會理事',
                book: '《憂鬱與哀悼》— 讀懂失去之後的空白',
                desc: '面對人生的失落與告別，哀悼究竟是什麼？透過佛洛伊德經典文本與當代文學的對照，溫柔陪伴每一位正走在修復路上的靈魂。',
                isFull: false
            },
            {
                id: 3,
                region: '南部',
                status: '報名中',
                statusClass: 'bg-sageLight text-sage',
                date: '2026 年 2 月 6 日（五）19:00 - 21:00',
                location: '台南｜巷弄舊書與咖啡沙龍',
                speaker: '黃予晴 精神分析候選人／學會會員',
                book: '《文明及其不滿》— 現代人的焦慮從何而來',
                desc: '在充滿比較與社群焦慮的時代，我們是否用自由換取了安全感？邀請你來一場台南老屋裡的夜間思辨對話。',
                isFull: false
            },
            {
                id: 4,
                region: '東部／線上',
                status: '名額已滿',
                statusClass: 'bg-gray-200 text-gray-500',
                date: '2026 年 2 月 14 日（六）20:00 - 21:30',
                location: '線上 Zoom 直播 ＆ 花蓮海邊書店同步連線',
                speaker: '張哲維 諮商心理師／學會會員',
                book: '《愛情心理學》— 我們為什麼總愛上相似的人',
                desc: '從早年依附與潛意識投射出發，重新看見親密關係中的重複與渴望。這場特別的夜間對談，獻給每一顆仍在學習去愛的心。',
                isFull: true
            }
        ];

        // 渲染活動卡片
        const eventsGrid = document.getElementById('events-grid');
        function renderEvents(region = 'all') {
            eventsGrid.innerHTML = '';
            const filtered = region === 'all' ? eventsData : eventsData.filter(e => e.region === region);

            filtered.forEach(ev => {
                const card = document.createElement('div');
                card.className = 'bg-white rounded-3xl p-6 sm:p-8 shadow-sm border border-bronze/15 flex flex-col justify-between hover:shadow-md transition-all fade-in';
                card.innerHTML = `
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-4">
                            <span class="px-3 py-1 rounded-full text-xs font-medium ${ev.statusClass}">${ev.status}</span>
                            <span class="text-xs text-walnutLight font-medium tracking-wide">${ev.region}</span>
                        </div>
                        <h3 class="font-serif text-xl font-bold text-walnut mb-2 leading-snug">${ev.book}</h3>
                        <p class="text-sm text-bronze font-medium mb-4">${ev.speaker}</p>
                        <p class="text-sm text-walnutLight leading-relaxed mb-6">${ev.desc}</p>
                    </div>
                    <div class="space-y-4 pt-4 border-t border-bronze/10">
                        <div class="text-xs text-walnutLight space-y-1.5">
                            <div class="flex items-center gap-2">
                                <svg class="w-4 h-4 text-bronze shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
                                <span>${ev.date}</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <svg class="w-4 h-4 text-bronze shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
                                <span>${ev.location}</span>
                            </div>
                        </div>
                        <button ${ev.isFull ? 'disabled' : `onclick="openEventModal(${ev.id})"`} 
                            class="w-full py-3 rounded-xl text-sm font-medium transition-all ${ev.isFull ? 'bg-gray-100 text-gray-400 cursor-not-allowed' : 'bg-sage text-white hover:bg-sageHover shadow-sm'}">
                            ${ev.isFull ? '名額已滿（開放候補請洽信箱）' : '我要報名'}
                        </button>
                    </div>
                `;
                eventsGrid.appendChild(card);
            });
        }
        renderEvents();

        // 篩選按鈕互動
        document.querySelectorAll('.filter-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.filter-btn').forEach(b => {
                    b.className = 'filter-btn px-4 py-2 rounded-full text-sm font-medium transition-all bg-white text-walnutLight border border-bronze/20 hover:border-sage';
                });
                btn.className = 'filter-btn px-4 py-2 rounded-full text-sm font-medium transition-all bg-sage text-white shadow-sm';
                renderEvents(btn.dataset.region);
            });
        });

        // 手機版選單切換
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        mobileMenuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });
        mobileMenu.querySelectorAll('a').forEach(link => {
            link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
        });

        // 提示視窗 Feedback Modal
        const feedbackModal = document.getElementById('feedback-modal');
        const feedbackTitle = document.getElementById('feedback-title');
        const feedbackMessage = document.getElementById('feedback-message');
        function showFeedback(title, message) {
            feedbackTitle.textContent = title;
            feedbackMessage.textContent = message;
            feedbackModal.classList.remove('hidden');
            feedbackModal.classList.add('flex');
        }
        document.getElementById('close-feedback-btn').addEventListener('click', () => {
            feedbackModal.classList.add('hidden');
            feedbackModal.classList.remove('flex');
        });

        // 活動報名彈窗邏輯
        const eventModal = document.getElementById('event-modal');
        window.openEventModal = function(id) {
            const ev = eventsData.find(e => e.id === id);
            if (!ev) return;
            document.getElementById('modal-event-id').value = ev.id;
            document.getElementById('modal-event-title').textContent = ev.book;
            document.getElementById('modal-event-meta').textContent = `${ev.date} ｜ ${ev.location}`;
            eventModal.classList.remove('hidden');
            eventModal.classList.add('flex');
        };
        document.getElementById('close-modal-btn').addEventListener('click', () => {
            eventModal.classList.add('hidden');
            eventModal.classList.remove('flex');
        });
        document.getElementById('event-reg-form').addEventListener('submit', (e) => {
            e.preventDefault();
            eventModal.classList.add('hidden');
            eventModal.classList.remove('flex');
            e.target.reset();
            showFeedback('報名成功！', '我們已收到您的活動報名資訊，行前通知信將於活動前 3 日寄送至您的信箱。期待在書頁之間與您相見。');
        });

        // 演講者表單送出
        document.getElementById('speaker-form').addEventListener('submit', (e) => {
            e.preventDefault();
            const checkedRegions = e.target.querySelectorAll('input[name="speakerRegions"]:checked');
            if (checkedRegions.length === 0) {
                showFeedback('請選擇地區', '請至少勾選一個您方便演講的地區（或選擇線上講座）。');
                return;
            }
            e.target.reset();
            showFeedback('感謝您的熱忱參與', '我們已收到您的演講者意願登記，學會推廣組窗口將於 3 個工作天內與您聯繫確認後續細節。');
        });

        // 場地合作表單送出
        document.getElementById('venue-form').addEventListener('submit', (e) => {
            e.preventDefault();
            e.target.reset();
            showFeedback('已收到場地合作申請', '感謝您願意提供寶貴的閱讀空間！我們的場地媒合窗口將於 3 至 5 個工作天內與您聯繫，共同討論後續合作可能。');
        });

        // 捐款模組互動邏輯
        let currentFreq = '單筆捐款';
        let currentAmount = 1000;
        const btnSummary = document.getElementById('donate-btn-summary');
        const customWrapper = document.getElementById('custom-amount-wrapper');
        const customInput = document.getElementById('custom-amount-input');

        function updateDonateSummary() {
            const labelFreq = currentFreq === '單筆捐款' ? '單筆' : '每月';
            btnSummary.textContent = `${labelFreq} NT$ ${Number(currentAmount || 0).toLocaleString()}`;
        }

        document.querySelectorAll('.freq-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.freq-btn').forEach(b => {
                    b.className = 'freq-btn flex-1 py-2.5 rounded-xl text-sm font-medium text-walnutLight hover:text-walnut transition-all';
                });
                btn.className = 'freq-btn flex-1 py-2.5 rounded-xl text-sm font-medium bg-sage text-white shadow-sm transition-all';
                currentFreq = btn.dataset.freq;
                updateDonateSummary();
            });
        });

        document.querySelectorAll('.amount-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.amount-btn').forEach(b => {
                    b.className = 'amount-btn py-3.5 rounded-xl border border-bronze/25 text-walnut font-serif font-semibold hover:border-sage transition-all';
                });
                btn.className = 'amount-btn py-3.5 rounded-xl border-2 border-sage bg-sageLight/60 text-sage font-serif font-semibold transition-all';
                if (btn.dataset.amount === 'custom') {
                    customWrapper.classList.remove('hidden');
                    currentAmount = Number(customInput.value) || 0;
                    customInput.focus();
                } else {
                    customWrapper.classList.add('hidden');
                    currentAmount = Number(btn.dataset.amount);
                }
                updateDonateSummary();
            });
        });

        customInput.addEventListener('input', () => {
            currentAmount = Number(customInput.value) || 0;
            updateDonateSummary();
        });

        document.getElementById('donate-form').addEventListener('submit', (e) => {
            e.preventDefault();
            if (currentAmount < 100) {
                showFeedback('金額提示', '請選擇或輸入至少 NT$ 100 的支持金額。');
                return;
            }
            const donorName = e.target.donorName.value.trim();
            const receipt = e.target.receiptType.value;
            e.target.reset();
            showFeedback(
                '感謝您的溫暖支持！',
                `親愛的 ${donorName}，您已建立「${currentFreq} NT$ ${currentAmount.toLocaleString()}」（${receipt}）之模擬捐款摘要。本頁面目前為展示用途，不會進行實際扣款。`
            );
        });
    </script>
</body>
</html>
