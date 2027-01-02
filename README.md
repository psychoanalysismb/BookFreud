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
        body {
            background-color: #F8F5F0;
            color: #2C2623;
            background-image: radial-gradient(rgba(166, 124, 82, 0.06) 1px, transparent 0);
            background-size: 28px 28px;
        }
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
        .fade-in {
            animation: fadeIn 0.35s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-sage selection:text-white leading-relaxed">

    <!-- 頂部固定導覽列 -->
    <header class="fixed top-0 left-0 right-0 z-40 bg-paper/90 backdrop-blur-md border-b border-bronze/15 transition-all duration-300" id="navbar">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <a href="#hero" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 rounded-full bg-sage text-white flex items-center justify-center font-serif text-lg shadow-sm group-hover:bg-sageHover transition-colors">
                        讀
                    </div>
                    <div class="flex flex-col">
                        <span class="font-serif font-semibold text-lg text-walnut tracking-wide leading-tight">佛洛伊德陪你讀一本書</span>
                        <span class="text-[11px] text-bronze tracking-widest">臺灣精神分析學會推廣計畫</span>
                    </div>
                </a>

                <nav class="hidden md:flex items-center gap-8">
                    <a href="#events" class="text-sm font-medium text-walnutLight hover:text-sage transition-colors">進行中的活動</a>
                    <a href="#speaker" class="text-sm font-medium text-walnutLight hover:text-sage transition-colors">擔任演講者</a>
                    <a href="#venue" class="text-sm font-medium text-walnutLight hover:text-sage transition-colors">場地合作</a>
                    <a href="#donate" class="px-5 py-2.5 rounded-full bg-sage text-white text-sm font-medium hover:bg-sageHover transition-all shadow-sm hover:shadow">捐款支持</a>
                </nav>

                <button id="mobile-menu-btn" class="md:hidden p-2 rounded-lg text-walnut hover:bg-paperDark transition-colors" aria-label="開啟選單">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.8" d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                </button>
            </div>
        </div>

        <div id="mobile-menu" class="hidden md:hidden bg-paper border-b border-bronze/15 px-4 pt-2 pb-6 space-y-3 shadow-lg">
            <a href="#events" class="block py-2 text-walnutLight hover:text-sage font-medium border-b border-bronze/10">進行中的活動</a>
            <a href="#speaker" class="block py-2 text-walnutLight hover:text-sage font-medium border-b border-bronze/10">我願意擔任演講者</a>
            <a href="#venue" class="block py-2 text-walnutLight hover:text-sage font-medium border-b border-bronze/10">提供場地合作</a>
            <a href="#donate" class="block py-3 text-center rounded-xl bg-sage text-white font-medium mt-2">捐款支持</a>
        </div>
    </header>

    <main>
        <!-- 主視覺 Hero -->
        <section id="hero" class="relative pt-32 pb-20 lg:pt-44 lg:pb-32 overflow-hidden">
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
                    「用我們自己的語言，思考、感受我們共同的生活與文化。」
                </p>
                <p class="text-sm sm:text-base text-walnutLight/80 max-w-2xl mx-auto leading-relaxed mb-10">
                    走進獨立書店的燈光與圖書館的靜謐裡。精神分析師與心理專業工作者走出診間，陪你翻開一本書，在字裡行間，重新聽見那些微小的內在回聲。
                </p>

                <div class="flex flex-wrap items-center justify-center gap-4">
                    <a href="#events" class="px-7 py-3.5 rounded-full bg-sage text-white font-medium hover:bg-sageHover transition-all shadow-md hover:shadow-lg">
                        探索進行中活動
                    </a>
                    <a href="#venue" class="px-7 py-3.5 rounded-full bg-white text-walnut border border-bronze/30 font-medium hover:bg-bronzeLight transition-all shadow-sm">
                        申請場地合作
                    </a>
                    <a href="#donate" class="px-7 py-3.5 rounded-full text-bronze hover:text-walnut font-medium underline underline-offset-4 decoration-bronze/40 transition-colors">
                        支持推廣計畫
                    </a>
                </div>

                <div class="mt-16 grid grid-cols-1 sm:grid-cols-3 gap-6 max-w-3xl mx-auto text-left">
                    <div class="bg-white/75 backdrop-blur-sm p-5 rounded-2xl border border-bronze/15">
                        <div class="text-bronze font-serif font-semibold text-base mb-1">01. 走入日常</div>
                        <p class="text-xs text-walnutLight leading-relaxed">與各地獨立書店及公共圖書館攜手，讓精神分析成為可親近的生活日常。</p>
                    </div>
                    <div class="bg-white/75 backdrop-blur-sm p-5 rounded-2xl border border-bronze/15">
                        <div class="text-bronze font-serif font-semibold text-base mb-1">02. 專業導讀</div>
                        <p class="text-xs text-walnutLight leading-relaxed">由臺灣精神分析學會會員親自領讀，從文學進入心理與潛意識的深度對話。</p>
                    </div>
                    <div class="bg-white/75 backdrop-blur-sm p-5 rounded-2xl border border-bronze/15">
                        <div class="text-bronze font-serif font-semibold text-base mb-1">03. 公益推廣</div>
                        <p class="text-xs text-walnutLight leading-relaxed">多數場次免費開放參與，透過大眾支持與場地合作，將閱讀與精神分析的種子散播至每個角落。</p>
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
                        <p class="text-walnutLight mt-3 text-sm sm:text-base max-w-xl">選擇您所在的地區，找一場適合你的閱讀沙龍，與我們一同翻開書頁。</p>
                    </div>

                    <div class="flex flex-wrap gap-2" id="region-filters">
                        <button data-region="all" class="filter-btn px-4 py-2 rounded-full text-sm font-medium transition-all bg-sage text-white shadow-sm">全部</button>
                        <button data-region="北部" class="filter-btn px-4 py-2 rounded-full text-sm font-medium transition-all bg-white text-walnutLight border border-bronze/20 hover:border-sage">北部</button>
                        <button data-region="中部" class="filter-btn px-4 py-2 rounded-full text-sm font-medium transition-all bg-white text-walnutLight border border-bronze/20 hover:border-sage">中部</button>
                        <button data-region="南部" class="filter-btn px-4 py-2 rounded-full text-sm font-medium transition-all bg-white text-walnutLight border border-bronze/20 hover:border-sage">南部</button>
                        <button data-region="東部" class="filter-btn px-4 py-2 rounded-full text-sm font-medium transition-all bg-white text-walnutLight border border-bronze/20 hover:border-sage">東部</button>
                    </div>
                </div>

                <div id="events-grid" class="grid grid-cols-1 md:grid-cols-2 gap-8"></div>
            </div>
        </section>

        <!-- 區塊 2: 我願意擔任演講者 -->
        <section id="speaker" class="py-20 bg-paper">
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-12">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sageLight text-sage text-xs font-medium mb-3">
                        限臺灣精神分析學會會員
                    </div>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-walnut">我願意擔任演講者</h2>
                    <p class="text-walnutLight mt-3 text-sm sm:text-base max-w-2xl mx-auto">
                        本計畫誠摯邀請學會會員共同參與推廣，透過您擅長或喜愛的文本，思索台灣的人文地景，與大眾開啟一場思辨對話。
                    </p>
                </div>

                <div class="bg-white rounded-3xl p-6 sm:p-10 shadow-sm border border-bronze/15">
                    <form id="speaker-form" class="space-y-6">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                            <div>
                                <label class="block text-sm font-medium text-walnut mb-2">姓名 <span class="text-bronze">*</span></label>
                                <input type="text" name="name" required placeholder="請輸入您的真實姓名" class="w-full px-4 py-3 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 focus:border-sage text-sm">
                            </div>
                            <div>
                                <label class="block text-sm font-medium text-walnut mb-2">會員身分／編號 <span class="text-bronze">*</span></label>
                                <input type="text" name="memberId" required placeholder="例：正式會員 / TPAS-1234" class="w-full px-4 py-3 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 focus:border-sage text-sm">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                            <div>
                                <label class="block text-sm font-medium text-walnut mb-2">電子郵件 <span class="text-bronze">*</span></label>
                                <input type="email" name="email" required placeholder="example@domain.com" class="w-full px-4 py-3 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 focus:border-sage text-sm">
                            </div>
                            <div>
                                <label class="block text-sm font-medium text-walnut mb-2">聯絡電話 <span class="text-bronze">*</span></label>
                                <input type="tel" name="phone" required placeholder="09XX-XXX-XXX" class="w-full px-4 py-3 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 focus:border-sage text-sm">
                            </div>
                        </div>

                        <div>
                            <label class="block text-sm font-medium text-walnut mb-2">預計導讀書目或主題 <span class="text-bronze">*</span></label>
                            <textarea name="topic" required rows="3" placeholder="請簡述您想導讀的書名、作者與主題" class="w-full px-4 py-3 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 focus:border-sage text-sm resize-none"></textarea>
                        </div>

                        <div>
                            <label class="block text-sm font-medium text-walnut mb-3">方便演講的地區（可複選）<span class="text-bronze">*</span></label>
                            <div class="flex flex-wrap gap-3">
                                <label class="inline-flex items-center gap-2 px-4 py-2 rounded-xl border border-bronze/20 bg-paper/30 cursor-pointer hover:bg-sageLight/50 text-sm">
                                    <input type="checkbox" name="speakerRegions" value="北部" class="accent-sage w-4 h-4"> 北部
                                </label>
                                <label class="inline-flex items-center gap-2 px-4 py-2 rounded-xl border border-bronze/20 bg-paper/30 cursor-pointer hover:bg-sageLight/50 text-sm">
                                    <input type="checkbox" name="speakerRegions" value="中部" class="accent-sage w-4 h-4"> 中部
                                </label>
                                <label class="inline-flex items-center gap-2 px-4 py-2 rounded-xl border border-bronze/20 bg-paper/30 cursor-pointer hover:bg-sageLight/50 text-sm">
                                    <input type="checkbox" name="speakerRegions" value="南部" class="accent-sage w-4 h-4"> 南部
                                </label>
                                <label class="inline-flex items-center gap-2 px-4 py-2 rounded-xl border border-bronze/20 bg-paper/30 cursor-pointer hover:bg-sageLight/50 text-sm">
                                    <input type="checkbox" name="speakerRegions" value="東部" class="accent-sage w-4 h-4"> 東部
                                </label>
                                <label class="inline-flex items-center gap-2 px-4 py-2 rounded-xl border border-bronze/20 bg-paper/30 cursor-pointer hover:bg-sageLight/50 text-sm">
                                    <input type="checkbox" name="speakerRegions" value="線上" class="accent-sage w-4 h-4"> 
                                </label>
                            </div>
                        </div>

                        <div>
                            <label class="block text-sm font-medium text-walnut mb-2">方便時段與備註</label>
                            <textarea name="notes" rows="2" placeholder="若有指定合作的書店也可在此備註。" class="w-full px-4 py-3 rounded-xl bg-paper/50 border border-bronze/25 focus:outline-none focus:ring-2 focus:ring-sage/40 focus:border-sage text-sm resize-none"></textarea>
                        </div>

                        <div class="pt-2">
                            <button type="submit" class="w-full py-3.5 rounded-xl bg-sage text-white font-medium hover:bg-sageHover transition-all shadow-sm hover:shadow">
                                送出演講者報名意願
                            </button>
                            <p class="text-center text-xs text-walnutLight/70 mt-3">送出後，學會精神分析推廣工作小組窗口將於 7 個工作天內與您聯繫確認細節。</p>
                        </div>
                    </form>
                </div>
            </div>
        </section>

        <!-- 區塊 3: 提供場地合作 -->
        <section id="venue" class="py-20 bg-paperDark/60 border-t border-b border-bronze/10">
            <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
                    <div class="lg:col-span-5 space-y-6">
                        <span class="text-xs font-medium tracking-widest text-bronze uppercase block">Venue Partnership</span>
                        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-walnut leading-snug">提供場地：<br>徵求各地圖書館與獨立書店合作</h2>
                        <p class="text-walnutLight text-sm sm:text-base">
                            我們相信每一座獨立書店與圖書館，都是城市裡承載心靈與思緒的容器。誠摯邀請您提供一隅安靜的閱讀空間，與我們一起促成更多深刻的相遇。
                        </p>

                        <div class="space-y-4 pt-4">
                            <div class="flex gap-4">
                                <div class="w-8 h-8 rounded-full bg-sage/15 text-sage flex items-center justify-center shrink-0 font-serif font-semibold text-sm">1</div>
                                <div>
                                    <h4 class="font-medium text-walnut text-sm">學會提供資源</h4>
                                    <p class="text-xs text-walnutLight mt-1">媒合專業精神分析學會會員講者、規劃講座主題。</p>
                                </div>
                            </div>
                            <div class="flex gap-4">
                                <div class="w-8 h-8 rounded-full bg-sage/15 text-sage flex items-center justify-center shrink-0 font-serif font-semibold text-sm">2</div>
                                <div>
                                    <h4 class="font-medium text-walnut text-sm">合作方提供空間</h4>
                                    <p class="text-xs text-walnutLight mt-1">提供可容納 15–50 人之閱讀或講座空間、基礎設備，連結在地愛書讀者群，並協助宣傳與報名。</p>
                                </div>
                            </div>
                            <div class="flex gap-4">
                                <div class="w-8 h-8 rounded-full bg-sage/15 text-sage flex items-center justify-center shrink-0 font-serif font-semibold text-sm">3</div>
                                <div>
                                    <h4 class="font-medium text-walnut text-sm">共創人文沙龍</h4>
                                    <p class="text-xs text-walnutLight mt-1">合作場地亦可搭配導讀書目進行主題選書展，深化閱讀與心理探索的交流。</p>
                                </div>
                            </div>
                        </div>
                    </div>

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

        <!-- 區塊 4: 捐款支持（單筆捐款） -->
        <section id="donate" class="py-20 bg-paper">
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-12">
                    <span class="text-xs font-medium tracking-widest text-bronze uppercase block mb-2">Support & Donate</span>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-walnut">捐款支持</h2>
                    <p class="text-walnutLight mt-3 text-sm sm:text-base max-w-2xl mx-auto">
                        您的每一份支持，都將用於推動台灣各鄉鎮的精神分析推廣講座、補助講者交通津貼等，讓心理與文學的燈火照亮更多需要的地方。
                    </p>
                </div>

                <div class="bg-white rounded-3xl p-6 sm:p-10 shadow-sm border border-bronze/15">
                    <form id="donate-form" class="space-y-6">
                        <div>
                            <label class="block text-sm font-medium text-walnut text-center mb-3">選擇單筆支持金額 (TWD)</label>
                            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
                                <button type="button" data-amount="500" class="amount-btn py-3.5 rounded-xl border border-bronze/25 text-walnut font-serif font-semibold hover:border-sage transition-all">NT$ 500</button>
                                <button type="button" data-amount="1000" class="amount-btn py-3.5 rounded-xl border-2 border-sage bg-sageLight/60 text-sage font-serif font-semibold transition-all">NT$ 1,000</button>
                                <button type="button" data-amount="3000" class="amount-btn py-3.5 rounded-xl border border-bronze/25 text-walnut font-serif font-semibold hover:border-sage transition-all">NT$ 3,000</button>
                                <button type="button" data-amount="custom" class="amount-btn py-3.5 rounded-xl border border-bronze/25 text-walnut font-medium hover:border-sage transition-all text-sm">自訂金額</button>
                            </div>
                            <div id="custom-amount-wrapper" class="hidden mt-4 max-w-xs mx-auto">
                                <div class="relative">
                                    <span class="absolute left-4 top-1/2 -translate-y-1/2 text-walnutLight text-sm font-medium">NT$</span>
                                    <input type="number" id="custom-amount-input" min="100" placeholder="請輸入金額 (最低 100)" class="w-full pl-12 pr-4 py-3 rounded-xl bg-paper/50 border border-bronze/30 focus:outline-none focus:ring-2 focus:ring-sage/40 text-sm">
                                </div>
                            </div>
                        </div>

                        <hr class="border-bronze/10">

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

                        <button type="submit" id="donate-submit-btn" class="w-full py-3.5 rounded-xl bg-sage text-white font-medium hover:bg-sageHover transition-all shadow-sm hover:shadow">
                            確認單筆捐款意願（NT$ 1,000）
                        </button>
                    </form>
                </div>
            </div>
        </section>
    </main>

    <!-- 頁尾 -->
    <footer class="bg-walnut text-paper/85 py-12">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-6">
            <div>
                <div class="font-serif text-lg font-semibold text-white">佛洛伊德陪你讀一本書</div>
                <p class="text-xs text-paper/65 mt-1">臺灣精神分析學會 ‧ 在地人文閱讀推廣計畫</p>
            </div>
            <div class="text-xs text-paper/65 space-y-1 sm:text-right">
                <p>本頁表單目前為本機展示版（提交紀錄會暫存於瀏覽器）。</p>
                <p>正式上線時可串接 Google Forms、Notion 或後端 API。</p>
            </div>
        </div>
    </footer>

    <!-- 活動報名 Modal -->
    <div id="event-modal" class="fixed inset-0 z-50 hidden bg-walnut/50 backdrop-blur-xs items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 shadow-xl border border-bronze/20 fade-in">
            <div class="flex items-start justify-between gap-4 mb-4">
                <div>
                    <span class="text-xs text-bronze font-medium">活動報名</span>
                    <h3 id="modal-event-title" class="font-serif text-xl font-bold text-walnut mt-0.5"></h3>
                    <p id="modal-event-meta" class="text-xs text-walnutLight mt-1"></p>
                </div>
                <button id="close-modal-btn" class="text-walnutLight hover:text-walnut text-xl leading-none px-1" aria-label="關閉">×</button>
            </div>
            <form id="event-register-form" class="space-y-4">
                <input type="hidden" id="modal-event-id">
                <div>
                    <label class="block text-sm font-medium text-walnut mb-1">您的姓名 <span class="text-bronze">*</span></label>
                    <input type="text" name="attendeeName" required class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 text-sm">
                </div>
                <div>
                    <label class="block text-sm font-medium text-walnut mb-1">電子郵件 <span class="text-bronze">*</span></label>
                    <input type="email" name="attendeeEmail" required class="w-full px-4 py-2.5 rounded-xl bg-paper/50 border border-bronze/25 text-sm">
                </div>
                <button type="submit" class="w-full py-3 rounded-xl bg-sage text-white font-medium hover:bg-sageHover transition-colors">送出報名</button>
            </form>
        </div>
    </div>

    <!-- 通知 Toast -->
    <div id="toast" class="fixed bottom-6 right-6 z-50 hidden max-w-sm bg-walnut text-white px-5 py-3.5 rounded-2xl shadow-lg text-sm fade-in"></div>

    <script>
        const EVENTS = [
            {
                id: 'evt-1',
                title: '《這扇門是為你而設的》：從卡夫卡談恐懼',
                region: '南部',
                venue: '高雄獨立書店合作場次',
                date: '2027/04/18 (日) 14:30',
                speaker: '臺灣精神分析學會會員導讀',
                desc: '在門檻、等待與凝視之間，重新理解現代人面對制度與內在焦慮的處境。',
                seats: '名額 30 人'
            },
            {
                id: 'evt-2',
                title: '解構《1Q84》的自戀烏托邦',
                region: '南部',
                venue: '台南在地閱讀沙龍',
                date: '2027/05/09 (日) 19:30',
                speaker: '精神分析取向臨床工作者',
                desc: '結合客體關係與記憶時間性，討論雙重世界中的依附、救贖與幻想。',
                seats: '名額 25 人'
            },
            {
                id: 'evt-3',
                title: '夢的語法與城市夜行',
                region: '北部',
                venue: '台北獨立書店',
                date: '2027/05/22 (六) 15:00',
                speaker: '學會推廣小組講者',
                desc: '從日常失語、筆誤與夢境片段出發，練習用自己的語言說出未竟之事。',
                seats: '名額 40 人'
            },
            {
                id: 'evt-4',
                title: '山海之間：身體、記憶與敘事',
                region: '東部',
                venue: '花蓮／台東合作閱讀空間',
                date: '2027/06/12 (六) 20:00',
                speaker: '臺灣精神分析學會會員',
                desc: '走進東部在地閱讀場域，與讀者展開關於文本、創傷與書寫的對話。',
                seats: '名額 25 人'
            }
        ];

        const eventsGrid = document.getElementById('events-grid');
        const filterBtns = document.querySelectorAll('.filter-btn');
        const toast = document.getElementById('toast');

        function showToast(message) {
            toast.textContent = message;
            toast.classList.remove('hidden');
            clearTimeout(showToast._timer);
            showToast._timer = setTimeout(() => toast.classList.add('hidden'), 3600);
        }

        function saveSubmission(type, payload) {
            const key = 'tpas_submissions_' + type;
            const list = JSON.parse(localStorage.getItem(key) || '[]');
            list.push({ ...payload, submittedAt: new Date().toISOString() });
            localStorage.setItem(key, JSON.stringify(list));
        }

        function renderEvents(region = 'all') {
            const filtered = region === 'all' ? EVENTS : EVENTS.filter(e => e.region === region);
            eventsGrid.innerHTML = filtered.map(e => `
                <article class="bg-white rounded-3xl p-6 sm:p-7 border border-bronze/15 shadow-sm flex flex-col justify-between gap-5 fade-in">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-3">
                            <span class="px-3 py-1 rounded-full bg-sageLight text-sage text-xs font-medium">${e.region}</span>
                            <span class="text-xs text-walnutLight">${e.seats}</span>
                        </div>
                        <h3 class="font-serif text-xl font-bold text-walnut leading-snug">${e.title}</h3>
                        <p class="text-xs text-bronze mt-1.5">${e.date} ‧ ${e.venue}</p>
                        <p class="text-sm text-walnutLight mt-3 leading-relaxed">${e.desc}</p>
                    </div>
                    <div class="flex items-center justify-between pt-4 border-t border-bronze/10">
                        <span class="text-xs text-walnutLight">${e.speaker}</span>
                        <button type="button" data-event-id="${e.id}" class="open-register-btn px-4 py-2 rounded-full bg-sage text-white text-xs font-medium hover:bg-sageHover transition-colors">
                            立即報名
                        </button>
                    </div>
                </article>
            `).join('');
        }

        filterBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                filterBtns.forEach(b => {
                    b.className = 'filter-btn px-4 py-2 rounded-full text-sm font-medium transition-all bg-white text-walnutLight border border-bronze/20 hover:border-sage';
                });
                btn.className = 'filter-btn px-4 py-2 rounded-full text-sm font-medium transition-all bg-sage text-white shadow-sm';
                renderEvents(btn.dataset.region);
            });
        });

        // 手機選單
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        mobileMenuBtn.addEventListener('click', () => mobileMenu.classList.toggle('hidden'));
        mobileMenu.querySelectorAll('a').forEach(a => a.addEventListener('click', () => mobileMenu.classList.add('hidden')));

        // 報名 Modal
        const modal = document.getElementById('event-modal');
        const closeModalBtn = document.getElementById('close-modal-btn');
        eventsGrid.addEventListener('click', (e) => {
            const btn = e.target.closest('.open-register-btn');
            if (!btn) return;
            const ev = EVENTS.find(item => item.id === btn.dataset.eventId);
            if (!ev) return;
            document.getElementById('modal-event-id').value = ev.id;
            document.getElementById('modal-event-title').textContent = ev.title;
            document.getElementById('modal-event-meta').textContent = `${ev.date}｜${ev.venue}`;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        });
        closeModalBtn.addEventListener('click', () => {
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        });
        modal.addEventListener('click', (e) => {
            if (e.target === modal) {
                modal.classList.add('hidden');
                modal.classList.remove('flex');
            }
        });
        document.getElementById('event-register-form').addEventListener('submit', (e) => {
            e.preventDefault();
            const fd = new FormData(e.target);
            saveSubmission('event_register', {
                eventId: document.getElementById('modal-event-id').value,
                name: fd.get('attendeeName'),
                email: fd.get('attendeeEmail')
            });
            e.target.reset();
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            showToast('已完成活動報名紀錄（本機暫存）。');
        });

        // 演講者與場地表單
        document.getElementById('speaker-form').addEventListener('submit', (e) => {
            e.preventDefault();
            const fd = new FormData(e.target);
            const regions = fd.getAll('speakerRegions');
            if (regions.length === 0) {
                showToast('請至少勾選一個方便演講的地區。');
                return;
            }
            saveSubmission('speaker', { ...Object.fromEntries(fd.entries()), regions });
            e.target.reset();
            showToast('已收到您的演講者報名意願，工作小組將盡快聯繫。');
        });

        document.getElementById('venue-form').addEventListener('submit', (e) => {
            e.preventDefault();
            const fd = new FormData(e.target);
            saveSubmission('venue', { ...Object.fromEntries(fd.entries()), equipment: fd.getAll('equipment') });
            e.target.reset();
            showToast('已送出場地合作申請，感謝您的支持。');
        });

        // 捐款互動（單筆捐款）
        let selectedAmount = 1000;
        const donateSubmitBtn = document.getElementById('donate-submit-btn');
        const customWrapper = document.getElementById('custom-amount-wrapper');
        const customInput = document.getElementById('custom-amount-input');

        function updateDonateBtnText() {
            const amt = selectedAmount ? `NT$ ${Number(selectedAmount).toLocaleString()}` : '自訂金額';
            donateSubmitBtn.textContent = `確認單筆捐款意願（${amt}）`;
        }

        document.querySelectorAll('.amount-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.amount-btn').forEach(b => {
                    b.className = b.dataset.amount === 'custom'
                        ? 'amount-btn py-3.5 rounded-xl border border-bronze/25 text-walnut font-medium hover:border-sage transition-all text-sm'
                        : 'amount-btn py-3.5 rounded-xl border border-bronze/25 text-walnut font-serif font-semibold hover:border-sage transition-all';
                });
                btn.className = btn.dataset.amount === 'custom'
                    ? 'amount-btn py-3.5 rounded-xl border-2 border-sage bg-sageLight/60 text-sage font-medium transition-all text-sm'
                    : 'amount-btn py-3.5 rounded-xl border-2 border-sage bg-sageLight/60 text-sage font-serif font-semibold transition-all';

                if (btn.dataset.amount === 'custom') {
                    customWrapper.classList.remove('hidden');
                    selectedAmount = Number(customInput.value) || 0;
                } else {
                    customWrapper.classList.add('hidden');
                    selectedAmount = Number(btn.dataset.amount);
                }
                updateDonateBtnText();
            });
        });

        customInput.addEventListener('input', () => {
            selectedAmount = Number(customInput.value) || 0;
            updateDonateBtnText();
        });

        document.getElementById('donate-form').addEventListener('submit', (e) => {
            e.preventDefault();
            if (!selectedAmount || selectedAmount < 100) {
                showToast('請選擇或輸入至少 NT$ 100 的單筆捐款金額。');
                return;
            }
            const fd = new FormData(e.target);
            saveSubmission('donate', { ...Object.fromEntries(fd.entries()), frequency: 'single', amount: selectedAmount });
            e.target.reset();
            showToast(`感謝支持！已記錄單筆捐款 NT$ ${selectedAmount.toLocaleString()} 意願。`);
        });

        renderEvents();
    </script>
</body>
</html>
