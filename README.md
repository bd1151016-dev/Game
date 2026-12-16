<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TOCFL 詞彙大挑戰 — คลังคำศัพท์และเกมทายศัพท์จีนไต้หวัน (335 คำ)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@500;700;900&family=Noto+Sans+Thai:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Noto Sans Thai', sans-serif;
      background: linear-gradient(135deg, #FFF8EE 0%, #F5F3FF 50%, #ECFDF5 100%);
      min-height: 100vh;
    }
    .hanzi-font {
      font-family: 'Noto Sans TC', 'Noto Sans Thai', sans-serif;
    }
    .perspective-1000 {
      perspective: 1000px;
    }
    .transform-style-3d {
      transform-style: preserve-3d;
      transition: transform 0.55s cubic-bezier(0.34, 1.56, 0.64, 1);
    }
    .rotate-y-180 {
      transform: rotateY(180deg);
    }
    .backface-hidden {
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    @keyframes popIn {
      0% { transform: scale(0.92); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }
    .animate-pop {
      animation: popIn 0.25s ease-out forwards;
    }
    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      20%, 60% { transform: translateX(-6px); }
      40%, 80% { transform: translateX(6px); }
    }
    .animate-shake {
      animation: shake 0.35s ease-in-out;
    }
  </style>
</head>
<body class="text-slate-800 selection:bg-amber-200 selection:text-amber-900">

  <!-- Top Header -->
  <header class="sticky top-0 z-30 bg-white/90 backdrop-blur-md border-b border-indigo-100 shadow-sm">
    <div class="max-w-4xl mx-auto px-4 py-3 space-y-2.5">
      <div class="flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2.5">
          <div class="w-10 h-10 rounded-2xl bg-gradient-to-br from-indigo-600 via-violet-600 to-amber-500 text-white flex items-center justify-center text-xl shadow-md">
            🧋
          </div>
          <div>
            <h1 class="text-base sm:text-lg font-bold bg-gradient-to-r from-indigo-700 via-violet-700 to-amber-600 bg-clip-text text-transparent leading-tight">
              TOCFL 詞彙大挑戰 — คลังคำศัพท์และเกมทายศัพท์จีนไต้หวัน
            </h1>
            <p class="text-[11px] sm:text-xs text-slate-500">ครบทั้ง 14 หน้าเอกสาร • 335 คำศัพท์พร้อมเสียงไต้หวัน</p>
          </div>
        </div>

        <!-- Stats & Reset -->
        <div class="flex flex-wrap items-center gap-1.5 text-xs">
          <div class="bg-indigo-50 text-indigo-800 px-2.5 py-1 rounded-full font-semibold border border-indigo-200">
            ⚡ <span id="stat-xp">0</span> XP
          </div>
          <div class="bg-orange-50 text-orange-700 px-2.5 py-1 rounded-full font-semibold border border-orange-200">
            🔥 Combo <span id="stat-best-combo">0</span>
          </div>
          <button id="btn-open-export" class="px-3 py-1 rounded-full bg-gradient-to-r from-indigo-600 to-violet-600 hover:from-indigo-700 hover:to-violet-700 text-white font-semibold transition shadow-xs" title="ส่งออกไฟล์หรือแชร์">
            📤 ส่งออก / แชร์
          </button>
          <button id="btn-reset-progress" class="px-2.5 py-1 rounded-full bg-slate-100 hover:bg-rose-100 text-slate-600 hover:text-rose-700 font-medium transition border border-slate-200" title="รีเซ็ตความคืบหน้า">
            🔄 รีเซ็ต
          </button>
        </div>
      </div>

      <!-- Mastery Progress Bar -->
      <div class="flex items-center gap-3">
        <div class="flex-1 bg-slate-200/80 h-2 rounded-full overflow-hidden">
          <div id="mastery-bar" class="bg-gradient-to-r from-emerald-500 via-teal-500 to-indigo-500 h-full transition-all duration-300" style="width: 0%"></div>
        </div>
        <div class="text-xs font-semibold text-emerald-700 shrink-0">
          ✅ จำได้แล้ว <span id="stat-mastered">0</span>/335
        </div>
      </div>
    </div>

    <!-- Page Selector Bar (Horizontal Scrollable Pills) -->
    <div class="max-w-4xl mx-auto px-4 pb-2.5 pt-1 overflow-x-auto no-scrollbar">
      <div id="page-filters" class="flex items-center gap-1.5 min-w-max">
        <!-- Injected by JS -->
      </div>
    </div>
  </header>

  <!-- Custom Reset Confirmation Modal (No confirm() used) -->
  <div id="reset-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl p-6 max-w-sm w-full shadow-2xl border border-slate-200 space-y-4 animate-pop">
      <div class="text-center space-y-1.5">
        <div class="text-4xl">⚠️</div>
        <h3 class="text-lg font-bold text-slate-800">รีเซ็ตความคืบหน้าทั้งหมด?</h3>
        <p class="text-xs sm:text-sm text-slate-500">คะแนน XP, คำที่จำได้แล้ว และคำที่ติดดาวทั้งหมดจะถูกล้างค่าเริ่มต้นใหม่</p>
      </div>
      <div class="grid grid-cols-2 gap-2.5">
        <button id="cancel-reset-btn" class="py-2.5 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm transition">
          ยกเลิก
        </button>
        <button id="confirm-reset-btn" class="py-2.5 rounded-2xl bg-rose-600 hover:bg-rose-700 text-white font-semibold text-sm shadow transition">
          ยืนยันรีเซ็ต
        </button>
      </div>
    </div>
  </div>

  <!-- Export & Share Modal -->
  <div id="export-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl p-6 max-w-md w-full shadow-2xl border border-indigo-100 space-y-4 animate-pop">
      <div class="flex items-center justify-between border-b border-slate-100 pb-3">
        <div class="flex items-center gap-2">
          <span class="text-2xl">📤</span>
          <h3 class="text-lg font-bold text-slate-800">ส่งออกและแชร์เกมคำศัพท์</h3>
        </div>
        <button id="close-export-btn" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center text-sm font-bold">✕</button>
      </div>

      <div class="space-y-2.5">
        <!-- Download HTML App -->
        <button id="btn-export-html" class="w-full p-3.5 rounded-2xl bg-indigo-50 hover:bg-indigo-100 border border-indigo-200 text-left flex items-center justify-between transition group">
          <div>
            <div class="font-bold text-indigo-900 text-sm">📱 ดาวน์โหลดตัวเกมทั้งแอป (.html)</div>
            <div class="text-xs text-indigo-600 mt-0.5">เก็บลงเครื่อง iPad/มือถือ เปิดเล่นใน Safari ได้แม้ไม่มีเน็ต</div>
          </div>
          <span class="text-lg group-hover:translate-y-0.5 transition">⬇️</span>
        </button>

        <!-- Download CSV -->
        <button id="btn-export-csv" class="w-full p-3.5 rounded-2xl bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 text-left flex items-center justify-between transition group">
          <div>
            <div class="font-bold text-emerald-900 text-sm">📊 ส่งออกคำศัพท์เป็นตาราง (.csv)</div>
            <div class="text-xs text-emerald-700 mt-0.5">นำไปเปิดใน Excel หรือ Import เข้า Quizlet / Anki ได้ทันที</div>
          </div>
          <span class="text-lg group-hover:translate-y-0.5 transition">⬇️</span>
        </button>

        <!-- Copy Full HTML Code (Fallback for iPad WebView) -->
        <button id="btn-copy-html" class="w-full p-3.5 rounded-2xl bg-amber-50 hover:bg-amber-100 border border-amber-200 text-left flex items-center justify-between transition">
          <div>
            <div class="font-bold text-amber-900 text-sm">📋 คัดลอกโค้ดแอปทั้งหมด (สำรองสำหรับ iPad)</div>
            <div class="text-xs text-amber-700 mt-0.5">หากปุ่มดาวน์โหลดถูกบล็อก กดคัดลอกไปวางในแอป Files ได้เลย</div>
          </div>
          <span class="text-lg">📄</span>
        </button>
      </div>

      <!-- Status Toast inside Modal -->
      <div id="export-status-msg" class="hidden rounded-xl p-2.5 text-xs font-semibold text-center bg-emerald-100 text-emerald-800"></div>

      <!-- Hidden textarea for reliable execCommand copy -->
      <textarea id="hidden-copy-buffer" class="sr-only" aria-hidden="true"></textarea>
    </div>
  </div>

  <!-- Main Container -->
  <main class="max-w-4xl mx-auto px-4 py-4 pb-24">

    <!-- Mode Navigation Tabs -->
    <nav class="grid grid-cols-4 gap-1.5 sm:gap-2.5 bg-white/85 p-1.5 rounded-2xl shadow-sm border border-indigo-100 mb-5">
      <button data-tab="flashcard" class="tab-btn active flex flex-col sm:flex-row items-center justify-center gap-1 sm:gap-2 py-2.5 px-2 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-gradient-to-r from-indigo-600 to-violet-600 text-white shadow">
        <span class="text-base sm:text-lg">🗂️</span>
        <span>การ์ดคำศัพท์</span>
      </button>
      <button data-tab="quiz" class="tab-btn flex flex-col sm:flex-row items-center justify-center gap-1 sm:gap-2 py-2.5 px-2 rounded-xl text-xs sm:text-sm font-semibold transition-all text-slate-600 hover:bg-indigo-50">
        <span class="text-base sm:text-lg">🎯</span>
        <span>ควิซทายศัพท์</span>
      </button>
      <button data-tab="match" class="tab-btn flex flex-col sm:flex-row items-center justify-center gap-1 sm:gap-2 py-2.5 px-2 rounded-xl text-xs sm:text-sm font-semibold transition-all text-slate-600 hover:bg-indigo-50">
        <span class="text-base sm:text-lg">⚡</span>
        <span>เกมจับคู่ไว</span>
      </button>
      <button data-tab="list" class="tab-btn flex flex-col sm:flex-row items-center justify-center gap-1 sm:gap-2 py-2.5 px-2 rounded-xl text-xs sm:text-sm font-semibold transition-all text-slate-600 hover:bg-indigo-50">
        <span class="text-base sm:text-lg">📖</span>
        <span>คลังศัพท์</span>
      </button>
    </nav>

    <!-- Empty Starred Notice -->
    <div id="empty-starred-notice" class="hidden bg-white rounded-3xl p-8 text-center shadow-md border border-amber-200 animate-pop">
      <div class="text-5xl mb-3">⭐</div>
      <h3 class="text-lg font-bold text-slate-800 mb-1">ยังไม่มีคำศัพท์ที่ติดดาวไว้เลย!</h3>
      <p class="text-sm text-slate-500 mb-4">ลองกดปุ่มรูปดาว ⭐ ในโหมดการ์ดคำศัพท์ ควิซ หรือคลังศัพท์ เพื่อเก็บคำที่ยังจำไม่ได้ไว้ฝึกพิเศษตรงนี้ได้เลยครับ</p>
      <button onclick="setFilter('all')" class="px-5 py-2.5 rounded-full bg-indigo-600 text-white text-sm font-medium hover:bg-indigo-700 transition shadow">
        กลับไปดูคำศัพท์ทั้งหมด (335 คำ)
      </button>
    </div>

    <!-- ==================== MODE 1: FLASHCARDS ==================== -->
    <section id="view-flashcard" class="mode-view space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-2 bg-white/85 px-4 py-2.5 rounded-2xl border border-indigo-100 shadow-sm">
        <div class="text-sm font-medium text-slate-600">
          ใบที่ <span id="fc-index" class="font-bold text-indigo-700">1</span> / <span id="fc-total">335</span>
          <span class="hidden sm:inline text-xs text-slate-400 ml-2">(Spacebar พลิก • ⬅️➡️ เลื่อน)</span>
        </div>
        <div class="flex items-center gap-2">
          <button id="fc-toggle-pinyin" class="px-3 py-1 rounded-full text-xs font-medium bg-indigo-50 text-indigo-700 border border-indigo-200 hover:bg-indigo-100 transition">
            👁️ ซ่อนพินอิน
          </button>
          <button id="fc-shuffle" class="px-3 py-1 rounded-full text-xs font-medium bg-amber-50 text-amber-700 border border-amber-200 hover:bg-amber-100 transition">
            🔀 สลับลำดับ
          </button>
        </div>
      </div>

      <!-- 3D Flip Card -->
      <div class="perspective-1000 w-full max-w-xl mx-auto">
        <div id="fc-card" class="relative w-full min-h-[350px] sm:min-h-[390px] transform-style-3d cursor-pointer select-none">
          
          <!-- Front -->
          <div class="backface-hidden absolute inset-0 bg-white rounded-3xl shadow-xl border-2 border-indigo-100 p-6 flex flex-col justify-between">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-2">
                <span id="fc-page-badge" class="px-3 py-1 rounded-full text-xs font-bold bg-amber-100 text-amber-800">หน้า 1</span>
                <span id="fc-pos-front" class="px-3 py-1 rounded-full text-xs font-bold bg-violet-100 text-violet-700">Vp</span>
              </div>
              <div class="flex items-center gap-2">
                <button id="fc-star-btn" onclick="event.stopPropagation(); toggleCurrentStar();" class="w-10 h-10 rounded-full bg-amber-50 hover:bg-amber-100 flex items-center justify-center text-xl transition border border-amber-200" title="ติดดาวทบทวน">
                  ☆
                </button>
                <button onclick="event.stopPropagation(); speakCurrentWord();" class="w-10 h-10 rounded-full bg-indigo-600 hover:bg-indigo-700 text-white flex items-center justify-center text-lg shadow transition" title="ฟังเสียงอ่านไต้หวัน">
                  🔊
                </button>
              </div>
            </div>

            <div class="text-center my-auto py-4">
              <div id="fc-hanzi" class="hanzi-font text-4xl sm:text-6xl font-black text-slate-800 tracking-wide mb-3">
                出生
              </div>
              <div id="fc-pinyin" class="text-xl sm:text-2xl font-medium text-indigo-600">
                chūshēng
              </div>
            </div>

            <div class="text-center text-xs text-slate-400">
              👆 แตะที่การ์ด หรือกด Spacebar เพื่อพลิกดูคำแปล
            </div>
          </div>

          <!-- Back -->
          <div class="backface-hidden rotate-y-180 absolute inset-0 bg-gradient-to-br from-indigo-50 via-white to-amber-50 rounded-3xl shadow-xl border-2 border-violet-200 p-6 flex flex-col justify-between overflow-y-auto">
            <div class="flex items-center justify-between border-b border-slate-200/70 pb-3">
              <div>
                <span id="fc-hanzi-back" class="hanzi-font text-xl sm:text-2xl font-bold text-slate-800 mr-2">出生</span>
                <span id="fc-pinyin-back" class="text-sm font-medium text-indigo-600">chūshēng</span>
              </div>
              <button onclick="event.stopPropagation(); speakCurrentWord();" class="px-3 py-1 rounded-full bg-indigo-100 text-indigo-700 text-xs font-semibold hover:bg-indigo-200 transition">
                🔊 อ่านคำศัพท์
              </button>
            </div>

            <div class="my-auto py-3 space-y-3.5">
              <div class="text-center">
                <div class="inline-block px-2.5 py-0.5 rounded-full bg-violet-100 text-violet-700 text-[11px] font-semibold mb-1" id="fc-pos-explain">
                  Vp = กริยาบอกผลลัพธ์/การเปลี่ยนสภาพ
                </div>
                <div id="fc-thai" class="text-2xl sm:text-3xl font-bold text-amber-700">
                  เกิด
                </div>
              </div>

              <div id="fc-example-box" class="bg-white/95 rounded-2xl p-3.5 border border-amber-200/80 shadow-sm space-y-1.5">
                <div class="flex items-center justify-between">
                  <span class="text-xs font-semibold text-indigo-600">💬 ประโยคตัวอย่าง</span>
                  <button onclick="event.stopPropagation(); speakCurrentExample();" class="px-2.5 py-0.5 rounded-full bg-amber-100 hover:bg-amber-200 text-amber-800 text-xs font-medium transition">
                    🔊 ฟังประโยค
                  </button>
                </div>
                <p id="fc-ex-zh" class="hanzi-font text-base sm:text-lg font-medium text-slate-800 leading-relaxed"></p>
                <p id="fc-ex-th" class="text-xs sm:text-sm text-slate-600 leading-relaxed"></p>
              </div>
            </div>

            <div class="text-center text-xs text-slate-400">
              👆 แตะอีกครั้งเพื่อพลิกกลับด้านหน้า
            </div>
          </div>

        </div>
      </div>

      <!-- Controls -->
      <div class="max-w-xl mx-auto grid grid-cols-3 gap-2.5 pt-1">
        <button id="fc-prev" class="py-3 px-4 rounded-2xl bg-white hover:bg-slate-50 text-slate-700 font-semibold text-sm border border-slate-200 shadow-sm transition active:scale-95">
          ⬅️ ก่อนหน้า
        </button>
        <button id="fc-master-btn" class="py-3 px-3 rounded-2xl bg-emerald-500 hover:bg-emerald-600 text-white font-semibold text-sm shadow-md shadow-emerald-500/20 transition active:scale-95">
          ✅ จำได้แล้ว (+5 XP)
        </button>
        <button id="fc-next" class="py-3 px-4 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-semibold text-sm shadow-md shadow-indigo-600/20 transition active:scale-95">
          ถัดไป ➡️
        </button>
      </div>
    </section>

    <!-- ==================== MODE 2: MULTIPLE CHOICE QUIZ ==================== -->
    <section id="view-quiz" class="mode-view hidden space-y-4 max-w-xl mx-auto">
      <!-- Controls Bar -->
      <div class="bg-white rounded-2xl p-3.5 shadow-sm border border-indigo-100 space-y-2.5">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div class="flex items-center gap-2">
            <span class="text-sm font-bold text-slate-700">ข้อที่ <span id="qz-current" class="text-indigo-600">1</span>/<span id="qz-total">10</span></span>
            <span id="qz-streak-badge" class="hidden px-2.5 py-0.5 rounded-full text-xs font-bold bg-orange-100 text-orange-600">
              🔥 Combo x<span id="qz-streak">0</span>
            </span>
          </div>

          <!-- Direction Toggle -->
          <div class="flex items-center bg-slate-100 p-1 rounded-full text-xs font-semibold">
            <button id="qz-dir-zh-th" class="px-3 py-1 rounded-full bg-indigo-600 text-white shadow-xs transition">จีน ➔ ไทย</button>
            <button id="qz-dir-th-zh" class="px-3 py-1 rounded-full text-slate-600 hover:text-slate-900 transition">ไทย ➔ จีน</button>
          </div>
        </div>

        <div class="flex flex-wrap items-center justify-between gap-2 pt-1 border-t border-slate-100 text-xs">
          <!-- Round Length -->
          <div class="flex items-center gap-1">
            <span class="text-slate-500 mr-1">จำนวนข้อ:</span>
            <button data-len="10" class="qz-len-btn px-2.5 py-1 rounded-full bg-violet-600 text-white font-semibold">10 ข้อ</button>
            <button data-len="20" class="qz-len-btn px-2.5 py-1 rounded-full bg-slate-100 text-slate-600 hover:bg-slate-200 font-medium">20 ข้อ</button>
            <button data-len="all" class="qz-len-btn px-2.5 py-1 rounded-full bg-slate-100 text-slate-600 hover:bg-slate-200 font-medium">ทั้งหมดในหน้า</button>
          </div>

          <!-- Toggles -->
          <div class="flex items-center gap-2">
            <label class="flex items-center gap-1 font-medium text-slate-600 cursor-pointer bg-slate-100 px-2.5 py-1 rounded-full">
              <input type="checkbox" id="qz-show-pinyin" checked class="accent-indigo-600">
              <span>พินอิน</span>
            </label>
            <label class="flex items-center gap-1 font-medium text-slate-600 cursor-pointer bg-slate-100 px-2.5 py-1 rounded-full">
              <input type="checkbox" id="qz-timed-mode" class="accent-amber-600">
              <span>⏱️ จับเวลา 10 วิ</span>
            </label>
          </div>
        </div>
      </div>

      <!-- Timer Bar -->
      <div id="qz-timer-wrap" class="hidden w-full bg-slate-200 h-2.5 rounded-full overflow-hidden">
        <div id="qz-timer-bar" class="bg-gradient-to-r from-emerald-400 via-amber-400 to-rose-500 h-full w-full transition-all duration-100"></div>
      </div>

      <!-- Quiz Question Card -->
      <div id="qz-play-area" class="bg-white rounded-3xl p-6 shadow-lg border-2 border-indigo-100 space-y-5">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-1.5">
            <span id="qz-page-badge" class="px-2.5 py-1 rounded-full text-xs font-bold bg-amber-100 text-amber-800">หน้า 1</span>
            <span id="qz-pos" class="px-2.5 py-1 rounded-full text-xs font-bold bg-violet-100 text-violet-700">Vp</span>
          </div>
          <button id="qz-speak-btn" onclick="speakQuizWord()" class="px-3.5 py-1.5 rounded-full bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold flex items-center gap-1 transition">
            <span>🔊 ฟังเสียงจีน</span>
          </button>
        </div>

        <div class="text-center py-2">
          <div id="qz-prompt-main" class="hanzi-font text-4xl sm:text-5xl font-black text-slate-800 mb-2">
            出生
          </div>
          <div id="qz-prompt-sub" class="text-lg sm:text-xl font-medium text-indigo-600">
            chūshēng
          </div>
        </div>

        <!-- 4 Options -->
        <div id="qz-options" class="grid grid-cols-1 gap-2.5"></div>

        <!-- Feedback Banner -->
        <div id="qz-feedback" class="hidden rounded-2xl p-3.5 text-sm font-medium text-center"></div>
      </div>

      <!-- Quiz Summary Screen -->
      <div id="qz-summary" class="hidden bg-white rounded-3xl p-6 sm:p-8 shadow-xl border-2 border-amber-200 text-center space-y-5 animate-pop">
        <div class="text-5xl">🏆</div>
        <div>
          <h3 class="text-2xl font-bold text-slate-800">สรุปผลคะแนนควิซ!</h3>
          <p class="text-sm text-slate-500 mt-1">ยอดเยี่ยมมาก ฝึกทบทวนบ่อยๆ จำได้แม่นแน่นอน</p>
        </div>

        <div class="grid grid-cols-3 gap-3 bg-indigo-50/70 p-4 rounded-2xl border border-indigo-100">
          <div>
            <div class="text-xs text-slate-500">ตอบถูก</div>
            <div id="qz-res-score" class="text-2xl font-bold text-emerald-600">8/10</div>
          </div>
          <div>
            <div class="text-xs text-slate-500">Combo สูงสุด</div>
            <div id="qz-res-combo" class="text-2xl font-bold text-orange-500">5</div>
          </div>
          <div>
            <div class="text-xs text-slate-500">ได้รับ XP</div>
            <div id="qz-res-xp" class="text-2xl font-bold text-indigo-600">+80</div>
          </div>
        </div>

        <div id="qz-missed-wrap" class="hidden text-left space-y-2.5">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span class="text-sm font-bold text-rose-600">📌 คำที่ตอบผิดในรอบนี้:</span>
            <button id="qz-star-all-missed" class="px-3 py-1.5 rounded-full bg-amber-500 hover:bg-amber-600 text-white text-xs font-bold shadow-sm transition">
              ⭐ ติดดาวคำที่ผิดทั้งหมด
            </button>
          </div>
          <div id="qz-missed-list" class="max-h-52 overflow-y-auto space-y-1.5 pr-1"></div>
        </div>

        <button onclick="startQuiz()" class="w-full py-3.5 rounded-2xl bg-gradient-to-r from-indigo-600 to-violet-600 hover:from-indigo-700 hover:to-violet-700 text-white font-bold shadow-lg transition active:scale-95">
          🔄 เล่นควิซรอบใหม่
        </button>
      </div>
    </section>

    <!-- ==================== MODE 3: SPEED MATCHING ==================== -->
    <section id="view-match" class="mode-view hidden space-y-4 max-w-2xl mx-auto">
      <div class="bg-white rounded-2xl p-3.5 shadow-sm border border-indigo-100 flex items-center justify-between">
        <div class="flex items-center gap-4 text-sm font-semibold">
          <span class="text-indigo-700">⏱️ เวลา: <span id="mt-timer" class="font-mono text-base">0.0</span> วิ</span>
          <span class="text-rose-600">❌ ผิดพลาด: <span id="mt-mistakes">0</span> ครั้ง</span>
        </div>
        <button onclick="initMatchingGame()" class="px-4 py-1.5 rounded-full bg-amber-500 hover:bg-amber-600 text-white text-xs sm:text-sm font-semibold shadow-sm transition active:scale-95">
          🔄 เล่นรอบใหม่
        </button>
      </div>

      <div id="mt-grid" class="grid grid-cols-3 sm:grid-cols-4 gap-2.5 sm:gap-3"></div>

      <div id="mt-win-banner" class="hidden bg-gradient-to-r from-emerald-500 to-teal-600 text-white rounded-3xl p-6 text-center shadow-xl space-y-3 animate-pop">
        <div class="text-4xl">🎉</div>
        <h3 class="text-xl font-bold">จับคู่ครบทั้งหมดแล้ว!</h3>
        <p class="text-sm text-emerald-50">ใช้เวลาไป <span id="mt-final-time" class="font-bold underline">12.4</span> วินาที (ผิดพลาด <span id="mt-final-mistakes" class="font-bold">0</span> ครั้ง) • รับ +30 XP!</p>
        <button onclick="initMatchingGame()" class="px-6 py-2.5 rounded-full bg-white text-emerald-700 font-bold text-sm shadow hover:bg-emerald-50 transition">
          เล่นอีกรอบ 🚀
        </button>
      </div>
    </section>

    <!-- ==================== MODE 4: DICTIONARY ==================== -->
    <section id="view-list" class="mode-view hidden space-y-3">
      <div class="bg-white rounded-2xl p-3 shadow-sm border border-indigo-100 space-y-2.5">
        <div class="relative">
          <input type="text" id="wl-search" placeholder="🔍 ค้นหาคำจีน, พินอิน (เช่น chusheng หรือ chūshēng) หรือความหมายไทย..." class="w-full pl-4 pr-10 py-2.5 rounded-xl bg-slate-50 border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:bg-white">
          <button id="wl-clear-search" class="hidden absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 text-sm">✕</button>
        </div>

        <div class="flex flex-wrap items-center justify-between gap-2 text-xs">
          <label class="flex items-center gap-2 font-medium text-slate-700 cursor-pointer select-none">
            <input type="checkbox" id="wl-only-examples" class="w-4 h-4 accent-indigo-600 rounded">
            <span>💬 เฉพาะคำที่มีประโยคตัวอย่าง</span>
          </label>
          <span class="text-slate-500 font-medium">แสดง <span id="wl-count" class="text-indigo-600 font-bold">335</span> คำ</span>
        </div>
      </div>

      <div id="wl-container" class="space-y-2.5"></div>
    </section>

  </main>

  <script>
    // ==================== COMPLETE 335-ITEM DATASET (14 PAGES) ====================
    const VOCAB_DATA = [
      // Page 1 (23 items)
      {id:1,page:1,zh:"出生",pinyin:"chūshēng",pos:"Vp",th:"เกิด",exZh:"這位先生出生在一個富有的家庭。",exTh:"คุณผู้ชายท่านนี้เกิดในครอบครัวที่ร่ำรวย"},
      {id:2,page:1,zh:"不同",pinyin:"bùtóng",pos:"Vs",th:"แตกต่าง, ไม่เหมือนกัน",exZh:"這家商店買得到不同國家的食物。",exTh:"ร้านค้าแห่งนี้สามารถหาซื้ออาหารจากประเทศต่างๆ ได้"},
      {id:3,page:1,zh:"住址",pinyin:"zhùzhǐ",pos:"N",th:"ที่อยู่",exZh:"這封信的住址寫錯了，所以信被送回來了。",exTh:"ที่อยู่ของจดหมายฉบับนี้เขียนผิด จดหมายจึงถูกตีกลับมา"},
      {id:4,page:1,zh:"母語",pinyin:"mǔyǔ",pos:"N",th:"ภาษาแม่",exZh:"一個人出生後，最早學的語言叫母語。",exTh:"หลังจากคนเราเกิดมา ภาษาแรกสุดที่เรียนรู้เรียกว่าภาษาแม่"},
      {id:5,page:1,zh:"表",pinyin:"biǎo",pos:"N",th:"ตาราง, นาฬิกาข้อมือ",exZh:"",exTh:""},
      {id:6,page:1,zh:"鐘",pinyin:"zhōng",pos:"M",th:"โมง, นาที (ใช้ใน 點鐘, 分鐘)",exZh:"點鐘、分鐘",exTh:"โมง, นาที"},
      {id:7,page:1,zh:"鐘/時鐘",pinyin:"zhōng/shízhōng",pos:"N",th:"นาฬิกา (แขวน/ตั้งโต๊ะ)",exZh:"",exTh:""},
      {id:8,page:1,zh:"傳真",pinyin:"chuánzhēn",pos:"N",th:"แฟกซ์, โทรสาร",exZh:"現在已經很少人用傳真機了，大部分都用電子郵件。",exTh:"ปัจจุบันมีคนใช้เครื่องแฟกซ์น้อยมากแล้ว ส่วนใหญ่ใช้อีเมลกันหมด"},
      {id:9,page:1,zh:"白天(•ㄊㄧㄢ)",pinyin:"báitian",pos:"N",th:"ตอนกลางวัน",exZh:"",exTh:""},
      {id:10,page:1,zh:"半夜",pinyin:"bànyè",pos:"N",th:"เที่ยงคืน, กลางดึก",exZh:"",exTh:""},
      {id:11,page:1,zh:"夜晚",pinyin:"yèwǎn",pos:"N",th:"ตอนกลางคืน, ยามค่ำคืน",exZh:"",exTh:""},
      {id:12,page:1,zh:"日子",pinyin:"rìzi",pos:"N",th:"วัน, วันเวลา, ช่วงเวลา",exZh:"你前些日子跟我借的書看完了嗎？",exTh:"หนังสือที่เธอยืมฉันไปเมื่อวันก่อนๆ อ่านจบหรือยัง?"},
      {id:13,page:1,zh:"夜",pinyin:"yè",pos:"N",th:"คืน, กลางคืน",exZh:"我這次打算去台東玩三天兩夜。",exTh:"ครั้งนี้ฉันวางแผนจะไปเที่ยวไถตง 3 วัน 2 คืน"},
      {id:14,page:1,zh:"春季",pinyin:"chūnjì",pos:"N",th:"ฤดูใบไม้ผลิ",exZh:"",exTh:""},
      {id:15,page:1,zh:"時",pinyin:"shí",pos:"N",th:"ชั่วโมง, เวลา",exZh:"一時有六十分。",exTh:"1 ชั่วโมงมี 60 นาที"},
      {id:16,page:1,zh:"不久",pinyin:"bùjiǔ",pos:"N",th:"ไม่นาน",exZh:"畢業不久，他就回國了。",exTh:"เรียนจบได้ไม่นาน เขาก็กลับประเทศแล้ว"},
      {id:17,page:1,zh:"剛才",pinyin:"gāngcái",pos:"Adv",th:"เมื่อสักครู่นี้",exZh:"他剛才還在辦公室，這會兒不知道去哪兒了。",exTh:"เมื่อสักครู่นี้เขายังอยู่ที่ออฟฟิศอยู่เลย ตอนนี้ไม่รู้ไปไหนแล้ว"},
      {id:18,page:1,zh:"早點",pinyin:"zǎodiǎn",pos:"Adv",th:"เร็วหน่อย, เช้าหน่อย (อาหารเช้า)",exZh:"你應該早點出門，才不會遲到。",exTh:"เธอควรออกจากบ้านเร็วหน่อย จะได้ไม่ไปสาย"},
      {id:19,page:1,zh:"正好",pinyin:"zhènghǎo",pos:"Adv / Vs",th:"พอดีเลย, ประจวบเหมาะ",exZh:"下週一我正好休息，可以跟你去看房子。",exTh:"วันจันทร์หน้าฉันหยุดพอดี สามารถไปดูบ้านกับเธอได้"},
      {id:20,page:1,zh:"年紀",pinyin:"niánjì",pos:"N",th:"อายุ",exZh:"",exTh:""},
      {id:21,page:1,zh:"男人",pinyin:"nánrén",pos:"N",th:"ผู้ชาย",exZh:"",exTh:""},
      {id:22,page:1,zh:"女人",pinyin:"nǚrén",pos:"N",th:"ผู้หญิง",exZh:"",exTh:""},
      {id:23,page:1,zh:"父親",pinyin:"fùqīn",pos:"N",th:"บิดา, คุณพ่อ",exZh:"",exTh:""},

      // Page 4 (25 items)
      {id:24,page:4,zh:"查",pinyin:"chá",pos:"V",th:"ตรวจสอบ, ค้นหา (ข้อมูล/พจนานุกรม)",exZh:"",exTh:""},
      {id:25,page:4,zh:"考",pinyin:"kǎo",pos:"V",th:"สอบ",exZh:"",exTh:""},
      {id:26,page:4,zh:"例如",pinyin:"lìrú",pos:"Prep",th:"ตัวอย่างเช่น",exZh:"我的興趣很廣泛，例如：爬山、唱歌、做飯。",exTh:"ความสนใจของฉันกว้างขวางมาก ตัวอย่างเช่น ปีนเขา ร้องเพลง ทำอาหาร"},
      {id:27,page:4,zh:"例(子)",pinyin:"lì(zi)",pos:"N",th:"ตัวอย่าง",exZh:"",exTh:""},
      {id:28,page:4,zh:"題目",pinyin:"tímù",pos:"N",th:"หัวข้อ, โจทย์, คำถาม",exZh:"",exTh:""},
      {id:29,page:4,zh:"題",pinyin:"tí",pos:"M",th:"ข้อ (ลักษณนามของข้อสอบ/คำถาม)",exZh:"這一題聽力問題有一點難，能不能再聽一次？",exTh:"โจทย์การฟังข้อนี้ยากนิดหน่อย ขอฟังอีกครั้งได้ไหม?"},
      {id:30,page:4,zh:"答案",pinyin:"dáàn",pos:"N",th:"คำตอบ, เฉลย",exZh:"",exTh:""},
      {id:31,page:4,zh:"念書/唸書",pinyin:"niànshū",pos:"V-sep",th:"อ่านหนังสือ, เรียนหนังสือ",exZh:"",exTh:""},
      {id:32,page:4,zh:"歷史",pinyin:"lìshǐ",pos:"N",th:"ประวัติศาสตร์",exZh:"",exTh:""},
      {id:33,page:4,zh:"數學",pinyin:"shùxué",pos:"N",th:"คณิตศาสตร์",exZh:"",exTh:""},
      {id:34,page:4,zh:"書法",pinyin:"shūfǎ",pos:"N",th:"ศิลปะการเขียนพู่กันจีน, คัดลายมือ",exZh:"",exTh:""},
      {id:35,page:4,zh:"英語",pinyin:"yīngyǔ",pos:"N",th:"ภาษาอังกฤษ",exZh:"",exTh:""},
      {id:36,page:4,zh:"作文",pinyin:"zuòwén",pos:"N / Vi",th:"เรียงความ, บทความ / เขียนเรียงความ",exZh:"用中文寫作文很難，你能教教我嗎？",exTh:"เขียนเรียงความด้วยภาษาจีนยากมาก เธอช่วยสอนฉันหน่อยได้ไหม?"},
      {id:37,page:4,zh:"漢字",pinyin:"hànzì",pos:"N",th:"ตัวอักษรจีน",exZh:"我覺得說中文不難，但是寫漢字很難。",exTh:"ฉันรู้สึกว่าการพูดภาษาจีนไม่ยาก แต่การเขียนอักษรจีนยากมาก"},
      {id:38,page:4,zh:"詞",pinyin:"cí",pos:"N",th:"คำศัพท์, คำ",exZh:"這一課有三十個生詞。",exTh:"บทนี้มีคำศัพท์ใหม่ 30 คำ"},
      {id:39,page:4,zh:"文法",pinyin:"wénfǎ",pos:"N",th:"ไวยากรณ์",exZh:"中文的文法看起來簡單，但是用起來很難。",exTh:"ไวยากรณ์ภาษาจีนดูเหมือนง่าย แต่พอเอามาใช้จริงยากมาก"},
      {id:40,page:4,zh:"加上",pinyin:"jiāshàng",pos:"V",th:"บวกกับ, เพิ่มเติม, นอกจากนั้นยัง...",exZh:"",exTh:""},
      {id:41,page:4,zh:"減",pinyin:"jiǎn",pos:"Vst",th:"ลบ (เลข), ลดลง",exZh:"",exTh:""},
      {id:42,page:4,zh:"乘",pinyin:"chéng",pos:"V",th:"คูณ (เลข), โดยสาร",exZh:"",exTh:""},
      {id:43,page:4,zh:"除",pinyin:"chú",pos:"Prep / Vst / V",th:"หาร (เลข) / นอกจาก, ยกเว้น",exZh:"",exTh:""},
      {id:44,page:4,zh:"國小",pinyin:"guóxiǎo",pos:"N",th:"โรงเรียนประถมศึกษา (ไต้หวัน)",exZh:"",exTh:""},
      {id:45,page:4,zh:"中學",pinyin:"zhōngxué",pos:"N",th:"โรงเรียนมัธยมศึกษา",exZh:"",exTh:""},
      {id:46,page:4,zh:"學院",pinyin:"xuéyuàn",pos:"N",th:"วิทยาลัย, สถาบัน, คณะ",exZh:"",exTh:""},
      {id:47,page:4,zh:"大學生",pinyin:"dàxuéshēng",pos:"N",th:"นักศึกษามหาวิทยาลัย",exZh:"",exTh:""},
      {id:48,page:4,zh:"教授",pinyin:"jiàoshòu",pos:"N",th:"ศาสตราจารย์",exZh:"在大學教書的老師，我們通常叫他們教授。",exTh:"อาจารย์ที่สอนหนังสือในมหาวิทยาลัย พวกเรามักจะเรียกพวกเขาว่าศาสตราจารย์"},

      // Page 9 (25 items)
      {id:49,page:9,zh:"籃(子)",pinyin:"lán(zi)",pos:"N",th:"ตะกร้า, เข่ง (หรือแป้นบาส)",exZh:"",exTh:""},
      {id:50,page:9,zh:"假日",pinyin:"jiàrì",pos:"N",th:"วันหยุด",exZh:"你的假日每次看起來都比我的好玩，下次放假我們一起出去玩吧！",exTh:"วันหยุดของเธอดูสนุกกว่าของฉันทุกครั้งเลย คราวหน้าหยุดยาวเราออกไปเที่ยวด้วยกันเถอะ!"},
      {id:51,page:9,zh:"結束",pinyin:"jiéshù",pos:"Vp",th:"จบ, สิ้นสุด",exZh:"考試結束以後記得要跟老師說你考了幾分。",exTh:"หลังจากสอบเสร็จสิ้นแล้ว อย่าลืมบอกครูด้วยนะว่าเธอสอบได้กี่คะแนน"},
      {id:52,page:9,zh:"完",pinyin:"wán",pos:"Vp",th:"เสร็จ, หมด, จบ",exZh:"明天考試，你的書唸完了沒？",exTh:"พรุ่งนี้สอบแล้ว เธออ่านหนังสือจบหรือยัง?"},
      {id:53,page:9,zh:"散步",pinyin:"sànbù",pos:"V-sep",th:"เดินเล่น",exZh:"我們喜歡在吃飽飯以後去河邊散個步。",exTh:"พวกเราชอบไปเดินเล่นริมแม่น้ำหลังจากกินข้าวอิ่มแล้ว"},
      {id:54,page:9,zh:"慢跑",pinyin:"mànpǎo",pos:"Vi",th:"วิ่งจ็อกกิ้ง, วิ่งเหยาะๆ",exZh:"",exTh:""},
      {id:55,page:9,zh:"野餐",pinyin:"yěcān",pos:"Vi",th:"ปิกนิก",exZh:"",exTh:""},
      {id:56,page:9,zh:"爬",pinyin:"pá",pos:"Vi",th:"ปีน, ไต่, คลาน, เดินขึ้น (บันได/เขา)",exZh:"今天大樓的電梯壞了，我要爬十層樓梯才可以到家。",exTh:"วันนี้ลิฟต์ของตึกเสีย ฉันต้องเดินขึ้นบันได 10 ชั้นถึงจะถึงบ้าน"},
      {id:57,page:9,zh:"拍",pinyin:"pāi",pos:"V",th:"ตบ (เบาๆ), ตี, ถ่าย (รูป/วิดีโอ)",exZh:"他不喜歡別人拍他的肩膀，你換一個方式叫他吧！",exTh:"เขาไม่ชอบให้คนอื่นตบไหล่เขา เธอเปลี่ยนวิธีเรียกเขาเถอะ!"},
      {id:58,page:9,zh:"抓",pinyin:"zhuā",pos:"V",th:"จับ, คว้า, ตะครุบ, เกา",exZh:"",exTh:""},
      {id:59,page:9,zh:"座位",pinyin:"zuòwèi",pos:"N",th:"ที่นั่ง",exZh:"",exTh:""},
      {id:60,page:9,zh:"新聞",pinyin:"xīnwén",pos:"N",th:"ข่าว",exZh:"每天早上看半小時的新聞是我爸爸的一個習慣。",exTh:"การดูข่าวตอนเช้าวันละครึ่งชั่วโมงเป็นนิสัยอย่างหนึ่งของคุณพ่อฉัน"},
      {id:61,page:9,zh:"體育",pinyin:"tǐyù",pos:"N",th:"พละ, การกีฬา",exZh:"女生經常在體育課的時候坐在樹底下聊天。",exTh:"พวกผู้หญิงมักจะนั่งคุยกันใต้ต้นไม้ตอนคาบเรียนวิชาพละเป็นประจำ"},
      {id:62,page:9,zh:"經常",pinyin:"jīngcháng",pos:"Adv",th:"บ่อยๆ, เป็นประจำ",exZh:"女生經常在體育課的時候坐在樹底下聊天。",exTh:"พวกผู้หญิงมักจะนั่งคุยกันใต้ต้นไม้ตอนคาบเรียนวิชาพละเป็นประจำ"},
      {id:63,page:9,zh:"雜誌",pinyin:"zázhì",pos:"N",th:"นิตยสาร",exZh:"",exTh:""},
      {id:64,page:9,zh:"美術",pinyin:"měishù",pos:"N",th:"ศิลปะ, วิจิตรศิลป์",exZh:"他對美術很有興趣，希望未來可以當一位畫家。",exTh:"เขามีความสนใจในด้านศิลปะมาก หวังว่าในอนาคตจะได้เป็นจิตรกรคนหนึ่ง"},
      {id:65,page:9,zh:"畫家",pinyin:"huàjiā",pos:"N",th:"จิตรกร, นักวาดรูป",exZh:"他對美術很有興趣，希望未來可以當一位畫家。",exTh:"เขามีความสนใจในด้านศิลปะมาก หวังว่าในอนาคตจะได้เป็นจิตรกรคนหนึ่ง"},
      {id:66,page:9,zh:"興趣",pinyin:"xìngqù",pos:"N",th:"ความสนใจ",exZh:"他對美術很有興趣，希望未來可以當一位畫家。",exTh:"เขามีความสนใจในด้านศิลปะมาก หวังว่าในอนาคตจะได้เป็นจิตรกรคนหนึ่ง"},
      {id:67,page:9,zh:"收",pinyin:"shōu",pos:"V",th:"เก็บ, รวบรวม, รับ",exZh:"老師明天一上課就會收作業，你還是今晚趕快寫完吧！",exTh:"พรุ่งนี้พอครูเริ่มสอนก็จะเก็บการบ้านทันที คืนนี้เธอยังไงก็รีบเขียนให้เสร็จเถอะ!"},
      {id:68,page:9,zh:"談",pinyin:"tán",pos:"V",th:"คุย, พูดคุย, เจรจา (จริงจัง)",exZh:"這件事情沒有那麼簡單，我覺得我們需要談一談。",exTh:"เรื่องนี้ไม่ได้ง่ายขนาดนั้น ฉันคิดว่าพวกเราจำเป็นต้องคุยกันสักหน่อย"},
      {id:69,page:9,zh:"聊",pinyin:"liáo",pos:"V",th:"คุยเล่น, เม้าท์, ปรับทุกข์",exZh:"你怎麼看起來心情不太好？要不要跟我聊一聊？",exTh:"ทำไมเธอดูอารมณ์ไม่ค่อยดีเลย? อยากคุยระบายกับฉันหน่อยไหม?"},
      {id:70,page:9,zh:"遲到",pinyin:"chídào",pos:"Vp",th:"มาสาย, ไปสาย",exZh:"",exTh:""},
      {id:71,page:9,zh:"樂器",pinyin:"yuèqì",pos:"N",th:"เครื่องดนตรี",exZh:"",exTh:""},
      {id:72,page:9,zh:"吉他",pinyin:"jítā",pos:"N",th:"กีตาร์",exZh:"",exTh:""},
      {id:73,page:9,zh:"可怕",pinyin:"kěpà",pos:"Vs",th:"น่ากลัว",exZh:"老師生氣的時候很可怕，你小心一點。",exTh:"ตอนครูโกรธน่ากลัวมาก เธอระวังตัวหน่อยนะ"},

      // Page 10 (25 items)
      {id:74,page:10,zh:"輕鬆",pinyin:"qīngsōng",pos:"Vs",th:"สบายๆ, ผ่อนคลาย, ไม่หนัก",exZh:"我的新工作不難，很輕鬆，可是要會說中文。",exTh:"งานใหม่ของฉันไม่ยาก สบายมาก แต่ต้องพูดภาษาจีนได้"},
      {id:75,page:10,zh:"情形",pinyin:"qíngxing",pos:"N",th:"สถานการณ์, สภาพการณ์, สภาพ",exZh:"他最近學習的情形看起來不錯！這次應該能考過TOCFL考試。",exTh:"สภาพการเรียนของเขาช่วงนี้ดูไม่เลวเลย! ครั้งนี้น่าจะสอบผ่านการสอบ TOCFL ได้"},
      {id:76,page:10,zh:"消息",pinyin:"xiāoxi",pos:"N",th:"ข่าวสาร, ข่าวคราว",exZh:"我這裡有一個好消息，也有一個壞消息，你要先聽哪個？",exTh:"ฉันมีข่าวดีเรื่องหนึ่ง แล้วก็มีข่าวร้ายเรื่องหนึ่ง เธออยากฟังเรื่องไหนก่อน?"},
      {id:77,page:10,zh:"看起來",pinyin:"kànqǐlái",pos:"Adv",th:"ดูเหมือนว่า, ดูท่าทาง...",exZh:"",exTh:""},
      {id:78,page:10,zh:"舞",pinyin:"wǔ",pos:"N",th:"การเต้นรำ, ระบำ",exZh:"",exTh:""},
      {id:79,page:10,zh:"游",pinyin:"yóu",pos:"Vi",th:"ว่าย (น้ำ)",exZh:"",exTh:""},
      {id:80,page:10,zh:"游泳池",pinyin:"yóuyǒngchí",pos:"N",th:"สระว่ายน้ำ",exZh:"",exTh:""},
      {id:81,page:10,zh:"遊戲",pinyin:"yóuxì",pos:"N / Vi",th:"เกม / เล่นเกม",exZh:"老師經常用遊戲幫我們複習學到的東西，我很喜歡。",exTh:"ครูมักจะใช้เกมช่วยพวกเราทบทวนสิ่งที่เรียนมาเป็นประจำ ฉันชอบมาก"},
      {id:82,page:10,zh:"茶館/茶館兒",pinyin:"cháguǎn/cháguǎnr",pos:"N",th:"โรงน้ำชา, ร้านน้ำชา",exZh:"",exTh:""},
      {id:83,page:10,zh:"門票",pinyin:"ménpiào",pos:"N",th:"ตั๋วเข้าชม, บัตรผ่านประตู",exZh:"",exTh:""},
      {id:84,page:10,zh:"陪",pinyin:"péi",pos:"V",th:"อยู่เป็นเพื่อน, ไปเป็นเพื่อน",exZh:"",exTh:""},
      {id:85,page:10,zh:"利用",pinyin:"lìyòng",pos:"V",th:"ใช้ประโยชน์จาก, อาศัย (โอกาส/เวลา)",exZh:"你要利用現在的這個好機會，把中文學好。",exTh:"เธอต้องใช้โอกาสที่ดีในตอนนี้ เรียนภาษาจีนให้เก่ง"},
      {id:86,page:10,zh:"好處",pinyin:"hǎochù",pos:"N",th:"ข้อดี, ประโยชน์",exZh:"坐公車上班的好處是很安全，但是太花時間了。",exTh:"ข้อดีของการนั่งรถเมล์ไปทำงานคือปลอดภัยมาก แต่เสียเวลามากเกินไป"},
      {id:87,page:10,zh:"壞處",pinyin:"huàichù",pos:"N",th:"ข้อเสีย, ผลเสีย",exZh:"坐公車上班的壞處是很花時間，可是很安全。",exTh:"ข้อเสียของการนั่งรถเมล์ไปทำงานคือเสียเวลามาก แต่ปลอดภัยมาก"},
      {id:88,page:10,zh:"目的",pinyin:"mùdì",pos:"N",th:"จุดประสงค์, เป้าหมาย",exZh:"我來台灣的目的是想在台灣學好中文、讀完大學。",exTh:"จุดประสงค์ที่ฉันมาไต้หวันคืออยากเรียนภาษาจีนให้เก่งและเรียนจบมหาวิทยาลัยที่ไต้หวัน"},
      {id:89,page:10,zh:"要求",pinyin:"yāoqiú",pos:"N / V",th:"ข้อเรียกร้อง / เรียกร้อง, กำหนดให้",exZh:"學校要求我們要在七月以前拿到TOCFL的A2能力證書。",exTh:"โรงเรียนกำหนดให้พวกเราต้องสอบได้ใบรับรองระดับ A2 ของ TOCFL ก่อนเดือนกรกฎาคม"},
      {id:90,page:10,zh:"合作",pinyin:"hézuò",pos:"Vs",th:"ร่วมมือกัน, ทำงานร่วมกัน",exZh:"我要跟他一起合作才可以完成這份作業。",exTh:"ฉันต้องร่วมมือกับเขาถึงจะทำงานชิ้นนี้ให้เสร็จได้"},
      {id:91,page:10,zh:"主人",pinyin:"zhǔrén",pos:"N",th:"เจ้าของ (สัตว์/บ้าน), เจ้าภาพ",exZh:"這隻貓是他的，他才是這隻貓的主人。",exTh:"แมวตัวนี้เป็นของเขา เขาต่างหากที่เป็นเจ้าของแมวตัวนี้"},
      {id:92,page:10,zh:"請客",pinyin:"qǐngkè",pos:"V-sep",th:"เลี้ยง (อาหาร/เครื่องดื่ม)",exZh:"這杯珍珠奶茶是老師買的，我們不用付錢。老師說他請客。",exTh:"ชานมไข่มุกแก้วนี้ครูเป็นคนซื้อ พวกเราไม่ต้องจ่ายเงิน ครูบอกว่าเขาเลี้ยงเอง"},
      {id:93,page:10,zh:"約",pinyin:"yuē",pos:"V",th:"นัด, ชวน",exZh:"",exTh:""},
      {id:94,page:10,zh:"約會",pinyin:"yuēhuì",pos:"N / Vi",th:"การออกเดต / ออกเดต, นัดพบ",exZh:"",exTh:""},
      {id:95,page:10,zh:"派對",pinyin:"pàiduì",pos:"N",th:"ปาร์ตี้, งานเลี้ยง",exZh:"",exTh:""},
      {id:96,page:10,zh:"祝",pinyin:"zhù",pos:"V",th:"ขออวยพรให้...",exZh:"",exTh:""},
      {id:97,page:10,zh:"留",pinyin:"liú",pos:"V",th:"ทิ้งไว้, เหลือไว้, ฝากไว้, อยู่ต่อ",exZh:"今天早上郵差在家裡的信箱留了一封信，我還沒看。",exTh:"เมื่อเช้านี้บุรุษไปรษณีย์ทิ้งจดหมายไว้ในตู้จดหมายที่บ้านหนึ่งฉบับ ฉันยังไม่ได้เปิดดูเลย"},
      {id:98,page:10,zh:"封",pinyin:"fēng",pos:"M",th:"ฉบับ (ลักษณนามของจดหมาย/อีเมล)",exZh:"今天早上郵差在家裡的信箱留了一封信，我還沒看。",exTh:"เมื่อเช้านี้บุรุษไปรษณีย์ทิ้งจดหมายไว้ในตู้จดหมายที่บ้านหนึ่งฉบับ ฉันยังไม่ได้เปิดดูเลย"},

      // Page 11 (25 items)
      {id:99,page:11,zh:"信箱",pinyin:"xìnxiāng",pos:"N",th:"ตู้จดหมาย, กล่องข้อความ (อีเมล)",exZh:"",exTh:""},
      {id:100,page:11,zh:"郵票",pinyin:"yóupiào",pos:"N",th:"แสตมป์",exZh:"",exTh:""},
      {id:101,page:11,zh:"回信",pinyin:"huíxìn",pos:"V-sep",th:"ตอบจดหมาย, ตอบอีเมล",exZh:"伯母昨天傳了一封電子郵件給你，記得今天要回信。",exTh:"เมื่อวานคุณป้าส่งอีเมลมาให้เธอ 1 ฉบับ วันนี้อย่าลืมตอบกลับด้วยนะ"},
      {id:102,page:11,zh:"郵件",pinyin:"yóujiàn",pos:"N",th:"จดหมาย, พัสดุ (電子郵件 = อีเมล)",exZh:"伯母昨天傳了一封電子郵件給你，記得今天要回信。",exTh:"เมื่อวานคุณป้าส่งอีเมลมาให้เธอ 1 ฉบับ วันนี้อย่าลืมตอบกลับด้วยนะ"},
      {id:103,page:11,zh:"弄",pinyin:"nòng",pos:"V",th:"ทำ (เช่น 弄壞 = ทำพัง)",exZh:"舊的地圖被我弄壞了，我們要買一張新的了。",exTh:"แผนที่อันเก่าถูกฉันทำพังไปแล้ว พวกเราต้องซื้ออันใหม่แล้วล่ะ"},
      {id:104,page:11,zh:"放心",pinyin:"fàngxīn",pos:"Vs-sep",th:"วางใจ, สบายใจ, หายห่วง",exZh:"你放心吧！我明天約會一定不會遲到！",exTh:"เธอวางใจได้เลย! พรุ่งนี้ฉันไปเดตไม่สายแน่นอน!"},
      {id:105,page:11,zh:"偷",pinyin:"tōu",pos:"V",th:"ขโมย, แอบทำ",exZh:"",exTh:""},
      {id:106,page:11,zh:"滿",pinyin:"mǎn",pos:"Vp",th:"เต็ม",exZh:"他的袋子裡裝滿了糖果，要分給班上的學生。",exTh:"ในถุงของเขาใส่ลูกอมจนเต็ม จะเอาไปแบ่งให้นักเรียนในห้อง"},
      {id:107,page:11,zh:"丟",pinyin:"diū",pos:"V",th:"ทำหาย, โยน, ทิ้ง",exZh:"",exTh:""},
      {id:108,page:11,zh:"換",pinyin:"huàn",pos:"V",th:"เปลี่ยน, แลก (เงิน/ของ)",exZh:"",exTh:""},
      {id:109,page:11,zh:"一塊/一塊兒",pinyin:"yīkuài/yīkuàir",pos:"Adv",th:"ด้วยกัน (เหมือน 一起)",exZh:"那家店的越南菜非常好吃，我們明天一塊(兒)去吧！",exTh:"อาหารเวียดนามร้านนั้นอร่อยมากๆ พรุ่งนี้พวกเราไปด้วยกันเถอะ!"},
      {id:110,page:11,zh:"同時",pinyin:"tóngshí",pos:"N",th:"ในเวลาเดียวกัน, พร้อมกันนั้น",exZh:"教授的這個遊戲複習了詞，同時也複習了語法，真厲害！",exTh:"เกมนี้ของศาสตราจารย์ได้ทบทวนคำศัพท์ และในเวลาเดียวกันก็ทบทวนไวยากรณ์ไปด้วย เก่งจริงๆ!"},
      {id:111,page:11,zh:"保護",pinyin:"bǎohù",pos:"V",th:"ปกป้อง, คุ้มครอง, อนุรักษ์",exZh:"",exTh:""},
      {id:112,page:11,zh:"出門",pinyin:"chūmén",pos:"V-sep",th:"ออกจากบ้าน",exZh:"我今天只出了半個小時的門，其他時間都在家裡滑手機。",exTh:"วันนี้ฉันออกจากบ้านแค่ครึ่งชั่วโมง เวลาที่เหลือก็ไถมือถืออยู่ที่บ้านตลอด"},
      {id:113,page:11,zh:"現代",pinyin:"xiàndài",pos:"N / Vs",th:"สมัยใหม่, ยุคปัจจุบัน",exZh:"回老家一起吃飯是除夕夜的傳統，可是現代人更喜歡全家一塊出國過年。",exTh:"การกลับบ้านเกิดไปกินข้าวพร้อมหน้ากันเป็นประเพณีของคืนวันสิ้นปี แต่คนสมัยใหม่ชอบพากันไปเที่ยวต่างประเทศทั้งครอบครัวช่วงตรุษจีนมากกว่า"},
      {id:114,page:11,zh:"傳統",pinyin:"chuántǒng",pos:"Vs",th:"ดั้งเดิม, ตามประเพณี",exZh:"回老家一起吃飯是除夕夜的傳統，可是現代人更喜歡全家一塊出國過年。",exTh:"การกลับบ้านเกิดไปกินข้าวพร้อมหน้ากันเป็นประเพณีของคืนวันสิ้นปี แต่คนสมัยใหม่ชอบพากันไปเที่ยวต่างประเทศทั้งครอบครัวช่วงตรุษจีนมากกว่า"},
      {id:115,page:11,zh:"除夕",pinyin:"chúxī",pos:"N",th:"คืนวันส่งท้ายปีเก่า (ก่อนตรุษจีน)",exZh:"",exTh:""},
      {id:116,page:11,zh:"春節",pinyin:"chūnjié",pos:"N",th:"เทศกาลตรุษจีน",exZh:"",exTh:""},
      {id:117,page:11,zh:"節日",pinyin:"jiérì",pos:"N",th:"เทศกาล, วันสำคัญ",exZh:"",exTh:""},
      {id:118,page:11,zh:"帶來",pinyin:"dàilái",pos:"V",th:"นำมาซึ่ง, พามา",exZh:"微笑能帶來幸福的感覺，所以要多笑一笑喔！",exTh:"รอยยิ้มสามารถนำมาซึ่งความรู้สึกที่มีความสุขได้ ดังนั้นต้องยิ้มเยอะๆ นะ!"},
      {id:119,page:11,zh:"當中",pinyin:"dāngzhōng",pos:"N",th:"ในบรรดา, ท่ามกลาง",exZh:"所有學生當中，他的中文說得最好。",exTh:"ในบรรดานักเรียนทั้งหมด เขาพูดภาษาจีนได้ดีที่สุด"},
      {id:120,page:11,zh:"法律",pinyin:"fǎlǜ",pos:"N",th:"กฎหมาย",exZh:"",exTh:""},
      {id:121,page:11,zh:"方面",pinyin:"fāngmiàn",pos:"N",th:"ด้าน, แง่มุม",exZh:"在吃的方面，他是專家。你如果想知道附近有什麼好吃的，可以問他。",exTh:"ในด้านการกิน เขาคือผู้เชี่ยวชาญ ถ้าเธออยากรู้ว่าแถวนี้มีอะไรอร่อยๆ สามารถถามเขาได้เลย"},
      {id:122,page:11,zh:"開玩笑",pinyin:"kāiwánxiào",pos:"V-sep",th:"ล้อเล่น, พูดเล่น",exZh:"她常常開玩笑，可是不是所有人都可以聽懂她的玩笑。",exTh:"เธอมักจะพูดล้อเล่นบ่อยๆ แต่ไม่ใช่ทุกคนที่จะเข้าใจมุกตลกของเธอ"},
      {id:123,page:11,zh:"可惜",pinyin:"kěxī",pos:"Vs",th:"น่าเสียดาย",exZh:"小華差一點就可以拿到第一名了，真可惜！",exTh:"เสี่ยวหัวอีกนิดเดียวก็จะได้ที่ 1 แล้ว น่าเสียดายจริงๆ!"},

      // Page 12 (25 items)
      {id:124,page:12,zh:"老太太(•ㄊㄞ)",pinyin:"lǎotàitai",pos:"N",th:"คุณยาย, หญิงชรา",exZh:"",exTh:""},
      {id:125,page:12,zh:"有名",pinyin:"yǒumíng",pos:"Vs",th:"มีชื่อเสียง, ดัง",exZh:"",exTh:""},
      {id:126,page:12,zh:"自由",pinyin:"zìyóu",pos:"N / Vs",th:"อิสระ, เสรีภาพ / เป็นอิสระ",exZh:"現在開始，你們可以自由活動，可是兩點半要回來這裡。",exTh:"เริ่มตั้งแต่ตอนนี้ พวกเธอสามารถทำกิจกรรมได้อย่างอิสระ แต่ต้องกลับมาที่นี่ตอนบ่ายสองครึ่ง"},
      {id:127,page:12,zh:"社會",pinyin:"shèhuì",pos:"N",th:"สังคม, วิชาสังคม",exZh:"歷史、地理和法律都是社會課的一部分。",exTh:"ประวัติศาสตร์ ภูมิศาสตร์ และกฎหมาย ล้วนเป็นส่วนหนึ่งของวิชาสังคม"},
      {id:128,page:12,zh:"時差",pinyin:"shíchā",pos:"N",th:"ความต่างของเวลา (โซนเวลา)",exZh:"台灣跟越南的時差是一個小時。",exTh:"ไต้หวันกับเวียดนามมีเวลาต่างกัน 1 ชั่วโมง"},
      {id:129,page:12,zh:"市區",pinyin:"shìqū",pos:"N",th:"ในตัวเมือง, เขตเมือง",exZh:"",exTh:""},
      {id:130,page:12,zh:"溫泉",pinyin:"wēnquán",pos:"N",th:"บ่อน้ำพุร้อน, ออนเซ็น",exZh:"",exTh:""},
      {id:131,page:12,zh:"公路",pinyin:"gōnglù",pos:"N",th:"ทางหลวง, ถนนสายหลัก",exZh:"",exTh:""},
      {id:132,page:12,zh:"速度",pinyin:"sùdù",pos:"N",th:"ความเร็ว",exZh:"",exTh:""},
      {id:133,page:12,zh:"到處",pinyin:"dàochù",pos:"Adv",th:"ทุกหนทุกแห่ง, เต็มไปหมด",exZh:"教室裡怎麼到處都是垃圾，把垃圾掃一掃！",exTh:"ทำไมในห้องเรียนถึงมีขยะเต็มไปหมดเลย กวาดขยะหน่อย!"},
      {id:134,page:12,zh:"地點",pinyin:"dìdiǎn",pos:"N",th:"สถานที่, จุดนัดพบ",exZh:"",exTh:""},
      {id:135,page:12,zh:"巴士",pinyin:"bāshì",pos:"N",th:"รถบัส, รถเมล์",exZh:"",exTh:""},
      {id:136,page:12,zh:"加油",pinyin:"jiāyóu",pos:"Vi",th:"เติมน้ำมัน / สู้ๆ",exZh:"",exTh:""},
      {id:137,page:12,zh:"摩托車/機車",pinyin:"mótuōchē/jīchē",pos:"N",th:"รถมอเตอร์ไซค์ (ไต้หวันเรียก 機車)",exZh:"",exTh:""},
      {id:138,page:12,zh:"船/船兒",pinyin:"chuán/chuánr",pos:"N",th:"เรือ",exZh:"",exTh:""},
      {id:139,page:12,zh:"地鐵",pinyin:"dìtiě",pos:"N",th:"รถไฟใต้ดิน (จีนแผ่นดินใหญ่)",exZh:"",exTh:""},
      {id:140,page:12,zh:"捷運",pinyin:"jiéyùn",pos:"N",th:"รถไฟฟ้า MRT (ไต้หวัน)",exZh:"",exTh:""},
      {id:141,page:12,zh:"停車場",pinyin:"tíngchēchǎng",pos:"N",th:"ลานจอดรถ, ที่จอดรถ",exZh:"",exTh:""},
      {id:142,page:12,zh:"月台",pinyin:"yuètái",pos:"N",th:"ชานชาลา (รถไฟ/รถไฟฟ้า)",exZh:"",exTh:""},
      {id:143,page:12,zh:"搭",pinyin:"dā",pos:"V",th:"โดยสาร, ขึ้น (รถ/เรือ/เครื่องบิน)",exZh:"",exTh:""},
      {id:144,page:12,zh:"飛",pinyin:"fēi",pos:"Vi",th:"บิน",exZh:"",exTh:""},
      {id:145,page:12,zh:"下",pinyin:"xià",pos:"V",th:"ลง (รถ/เรือ/เครื่องบิน)",exZh:"我要在台北一零一上車，黎明科技大學下車。",exTh:"ฉันจะขึ้นรถที่ตึกไทเป 101 และลงรถที่มหาวิทยาลัยเทคโนโลยีหลี่หมิง"},
      {id:146,page:12,zh:"上",pinyin:"shàng",pos:"V",th:"ขึ้น (รถ/เรือ/เครื่องบิน)",exZh:"我要在台北一零一上車，黎明科技大學下車。",exTh:"ฉันจะขึ้นรถที่ตึกไทเป 101 และลงรถที่มหาวิทยาลัยเทคโนโลยีหลี่หมิง"},
      {id:147,page:12,zh:"這些",pinyin:"zhèxiē",pos:"Det",th:"เหล่านี้, พวกนี้",exZh:"",exTh:""},
      {id:148,page:12,zh:"那些",pinyin:"nàxiē",pos:"Det",th:"เหล่านั้น, พวกนั้น",exZh:"",exTh:""},

      // Page 13 (25 items)
      {id:149,page:13,zh:"東方",pinyin:"dōngfāng",pos:"N",th:"ทิศตะวันออก, โลกตะวันออก",exZh:"",exTh:""},
      {id:150,page:13,zh:"非洲",pinyin:"fēizhōu",pos:"N",th:"ทวีปแอฟริกา",exZh:"",exTh:""},
      {id:151,page:13,zh:"美洲",pinyin:"měizhōu",pos:"N",th:"ทวีปอเมริกา",exZh:"",exTh:""},
      {id:152,page:13,zh:"歐洲",pinyin:"ōuzhōu",pos:"N",th:"ทวีปยุโรป",exZh:"",exTh:""},
      {id:153,page:13,zh:"亞洲",pinyin:"yàzhōu",pos:"N",th:"ทวีปเอเชีย",exZh:"",exTh:""},
      {id:154,page:13,zh:"大陸",pinyin:"dàlù",pos:"N",th:"แผ่นดินใหญ่, ทวีป",exZh:"",exTh:""},
      {id:155,page:13,zh:"動",pinyin:"dòng",pos:"Vp",th:"ขยับ, เคลื่อนไหว",exZh:"",exTh:""},
      {id:156,page:13,zh:"起",pinyin:"qǐ",pos:"Ptc",th:"ตั้งแต่ (เริ่มจากเวลานั้นเป็นต้นไป)",exZh:"百貨公司從今天起，所有的衣服都打八折。",exTh:"ห้างสรรพสินค้าตั้งแต่วันนี้เป็นต้นไป เสื้อผ้าทั้งหมดลดราคา 20%"},
      {id:157,page:13,zh:"停",pinyin:"tíng",pos:"Vp",th:"หยุด, จอด",exZh:"",exTh:""},
      {id:158,page:13,zh:"中心",pinyin:"zhōngxīn",pos:"N",th:"ใจกลาง, ศูนย์กลาง",exZh:"",exTh:""},
      {id:159,page:13,zh:"簽證",pinyin:"qiānzhèng",pos:"N",th:"วีซ่า",exZh:"",exTh:""},
      {id:160,page:13,zh:"行李",pinyin:"xínglǐ",pos:"N",th:"สัมภาระ, กระเป๋าเดินทาง",exZh:"",exTh:""},
      {id:161,page:13,zh:"背包",pinyin:"bēibāo",pos:"N",th:"กระเป๋าเป้",exZh:"",exTh:""},
      {id:162,page:13,zh:"鎖",pinyin:"suǒ",pos:"N / V",th:"แม่กุญแจ / ล็อก",exZh:"",exTh:""},
      {id:163,page:13,zh:"入口",pinyin:"rùkǒu",pos:"N",th:"ทางเข้า",exZh:"",exTh:""},
      {id:164,page:13,zh:"出口",pinyin:"chūkǒu",pos:"N",th:"ทางออก",exZh:"",exTh:""},
      {id:165,page:13,zh:"油",pinyin:"yóu",pos:"N",th:"น้ำมัน",exZh:"",exTh:""},
      {id:166,page:13,zh:"鑰匙",pinyin:"yàoshi",pos:"N",th:"ลูกกุญแจ",exZh:"",exTh:""},
      {id:167,page:13,zh:"方向",pinyin:"fāngxiàng",pos:"N",th:"ทิศทาง",exZh:"我很容易迷路，常常找不到方向。",exTh:"ฉันหลงทางง่ายมาก มักจะหาทิศทางไม่เจอเป็นประจำ"},
      {id:168,page:13,zh:"交通",pinyin:"jiāotōng",pos:"N",th:"การจราจร, การคมนาคม",exZh:"",exTh:""},
      {id:169,page:13,zh:"標準",pinyin:"biāozhǔn",pos:"N / Vs",th:"มาตรฐาน, เกณฑ์ / ได้มาตรฐาน",exZh:"TOCFL A2的通過標準是聽力435分，閱讀450分。",exTh:"เกณฑ์ผ่านระดับ A2 ของ TOCFL คือการฟัง 435 คะแนน และการอ่าน 450 คะแนน"},
      {id:170,page:13,zh:"拍照",pinyin:"pāizhào",pos:"V-sep",th:"ถ่ายรูป",exZh:"",exTh:""},
      {id:171,page:13,zh:"腿",pinyin:"tuǐ",pos:"N",th:"ขา",exZh:"",exTh:""},
      {id:172,page:13,zh:"背",pinyin:"bèi",pos:"N",th:"หลัง, แผ่นหลัง",exZh:"",exTh:""},
      {id:173,page:13,zh:"脖(子)",pinyin:"bó(zi)",pos:"N",th:"คอ, ลำคอ",exZh:"",exTh:""},

      // Page 14 (25 items)
      {id:174,page:14,zh:"汗",pinyin:"hàn",pos:"N",th:"เหงื่อ",exZh:"",exTh:""},
      {id:175,page:14,zh:"臉色",pinyin:"liǎnsè",pos:"N",th:"สีหน้า",exZh:"你的臉色很難看，是不是不太舒服？",exTh:"สีหน้าของเธอดูแย่มาก ไม่สบายหรือเปล่า?"},
      {id:176,page:14,zh:"救護車",pinyin:"jiùhùchē",pos:"N",th:"รถพยาบาล",exZh:"",exTh:""},
      {id:177,page:14,zh:"咳嗽",pinyin:"késòu",pos:"Vi",th:"ไอ",exZh:"我昨天開始咳嗽，今天想去看醫生。",exTh:"ฉันเริ่มไอตั้งแต่เมื่อวาน วันนี้อยากไปหาหมอ"},
      {id:178,page:14,zh:"發燒",pinyin:"fāshāo",pos:"Vp-sep",th:"มีไข้, ตัวร้อน",exZh:"弟弟發燒了，他要請假。",exTh:"น้องชายมีไข้ เขาต้องขอลาหยุด"},
      {id:179,page:14,zh:"頭痛",pinyin:"tóutòng",pos:"Vs",th:"ปวดหัว",exZh:"最近天氣變得很冷，所以王小姐常常頭痛。",exTh:"ช่วงนี้อากาศหนาวลงมาก คุณหวังจึงปวดหัวบ่อยๆ"},
      {id:180,page:14,zh:"疼",pinyin:"téng",pos:"Vs",th:"ปวด, เจ็บ",exZh:"我早上起來的時候，覺得頭很疼。",exTh:"ตอนฉันตื่นนอนตอนเช้า รู้สึกปวดหัวมาก"},
      {id:181,page:14,zh:"保險",pinyin:"bǎoxiǎn",pos:"N",th:"ประกันภัย",exZh:"我爸爸是保險公司的經理，要管理很多員工。",exTh:"คุณพ่อของฉันเป็นผู้จัดการบริษัทประกันภัย ต้องดูแลพนักงานจำนวนมาก"},
      {id:182,page:14,zh:"掛號",pinyin:"guàhào",pos:"V-sep",th:"ลงทะเบียนตรวจโรค (รับบัตรคิว), ส่งลงทะเบียน",exZh:"病人得先掛了號才可以看病。",exTh:"คนไข้ต้องลงทะเบียนรับบัตรคิวก่อนถึงจะตรวจโรคได้"},
      {id:183,page:14,zh:"牙刷",pinyin:"yáshuā",pos:"N",th:"แปรงสีฟัน",exZh:"",exTh:""},
      {id:184,page:14,zh:"藥房",pinyin:"yàofáng",pos:"N",th:"ร้านขายยา",exZh:"我的頭很疼，你可以幫我去藥房買藥嗎？",exTh:"ฉันปวดหัวมาก เธอช่วยไปซื้อยาที่ร้านขายยาให้ฉันหน่อยได้ไหม?"},
      {id:185,page:14,zh:"救命",pinyin:"jiùmìng",pos:"V-sep",th:"ช่วยชีวิต, ช่วยด้วย!",exZh:"救護車開得很快，因為要救人一命。",exTh:"รถพยาบาลขับเร็วมาก เพราะต้องช่วยชีวิตคน"},
      {id:186,page:14,zh:"影響",pinyin:"yǐngxiǎng",pos:"N / V",th:"ผลกระทบ, อิทธิพล / ส่งผลกระทบ",exZh:"吃太多炸的東西，對身體會有不好的影響。",exTh:"กินของทอดมากเกินไป จะส่งผลเสียต่อร่างกาย"},
      {id:187,page:14,zh:"感覺",pinyin:"gǎnjué",pos:"N / Vst",th:"ความรู้สึก / รู้สึก",exZh:"第一次考試的時候，妹妹感覺自己很緊張。",exTh:"ตอนสอบครั้งแรก น้องสาวรู้สึกว่าตัวเองตื่นเต้นมาก"},
      {id:188,page:14,zh:"精神",pinyin:"jīngshén",pos:"N",th:"จิตใจ, ความกระปรี้กระเปร่า",exZh:"每天起床後，我一定要喝一杯咖啡才會有精神。",exTh:"หลังตื่นนอนทุกวัน ฉันต้องดื่มกาแฟหนึ่งแก้วถึงจะรู้สึกสดชื่นกระปรี้กระเปร่า"},
      {id:189,page:14,zh:"正常",pinyin:"zhèngcháng",pos:"Vs",th:"ปกติ",exZh:"我的手機最近不太正常，很快就沒電了。",exTh:"มือถือของฉันช่วงนี้ไม่ค่อยปกติ แบตหมดเร็วมาก"},
      {id:190,page:14,zh:"有錢",pinyin:"yǒuqián",pos:"Vs",th:"รวย, มีเงิน",exZh:"",exTh:""},
      {id:191,page:14,zh:"生意",pinyin:"shēngyi",pos:"N",th:"ธุรกิจ, การค้าขาย",exZh:"張老闆下個月要到越南去做生意。",exTh:"เถ้าแก่จางเดือนหน้าจะไปทำธุรกิจที่เวียดนาม"},
      {id:192,page:14,zh:"商人",pinyin:"shāngrén",pos:"N",th:"นักธุรกิจ, พ่อค้า",exZh:"",exTh:""},
      {id:193,page:14,zh:"老闆娘/老板娘",pinyin:"lǎobǎnniáng",pos:"N",th:"เถ้าแก่เนี้ย, เจ้าของร้านหญิง",exZh:"",exTh:""},
      {id:194,page:14,zh:"店員",pinyin:"diànyuán",pos:"N",th:"พนักงานร้าน",exZh:"",exTh:""},
      {id:195,page:14,zh:"訂",pinyin:"dìng",pos:"V",th:"จอง, สั่งซื้อ",exZh:"我常上網訂車票、訂旅館，又快又方便。",exTh:"ฉันจองตั๋วรถและจองโรงแรมทางอินเทอร์เน็ตบ่อยๆ ทั้งเร็วและสะดวก"},
      {id:196,page:14,zh:"訂位",pinyin:"dìngwèi",pos:"V-sep",th:"จองโต๊ะ, จองที่นั่ง",exZh:"我想取消這家餐廳的訂位。",exTh:"ฉันอยากยกเลิกการจองโต๊ะของร้านอาหารนี้"},
      {id:197,page:14,zh:"得到",pinyin:"dédào",pos:"Vpt",th:"ได้รับ",exZh:"他的成績不錯，有機會得到學校的獎學金。",exTh:"ผลการเรียนของเขาไม่เลว มีโอกาสได้รับทุนการศึกษาของโรงเรียน"},
      {id:198,page:14,zh:"困難",pinyin:"kùnnán",pos:"N / Vs",th:"ความยากลำบาก / ยากลำบาก",exZh:"沒有認真準備的人，想通過考試是很困難的。",exTh:"คนที่ไม่ได้ตั้งใจเตรียมตัว อยากจะสอบผ่านเป็นเรื่องที่ยากมาก"},

      // Page 15 (25 items)
      {id:199,page:15,zh:"百貨公司",pinyin:"bǎihuògōngsī",pos:"N",th:"ห้างสรรพสินค้า",exZh:"",exTh:""},
      {id:200,page:15,zh:"夜市",pinyin:"yèshì",pos:"N",th:"ตลาดกลางคืน",exZh:"",exTh:""},
      {id:201,page:15,zh:"逛",pinyin:"guàng",pos:"V",th:"เดินเล่น, เดินเที่ยวชมของ",exZh:"明天臺灣朋友要帶我去逛夜市。",exTh:"พรุ่งนี้เพื่อนชาวไต้หวันจะพาฉันไปเดินเที่ยวตลาดกลางคืน"},
      {id:202,page:15,zh:"逛街",pinyin:"guàngjiē",pos:"V-sep",th:"เดินช้อปปิ้ง, เดินเที่ยวถนนคนเดิน",exZh:"週末我常常跟朋友一起去逛街。",exTh:"วันสุดสัปดาห์ฉันมักจะไปเดินช้อปปิ้งกับเพื่อนบ่อยๆ"},
      {id:203,page:15,zh:"排隊",pinyin:"páiduì",pos:"V-sep",th:"เข้าแถว, ต่อคิว",exZh:"",exTh:""},
      {id:204,page:15,zh:"客滿",pinyin:"kèmǎn",pos:"Vp",th:"ลูกค้าเต็ม, เต็มทุกที่นั่ง",exZh:"這家餐廳的菜又好吃又便宜，所以假日常常客滿。",exTh:"อาหารของร้านนี้อร่อยและถูก วันหยุดจึงลูกค้าเต็มร้านเป็นประจำ"},
      {id:205,page:15,zh:"刷卡",pinyin:"shuākǎ",pos:"V-sep",th:"รูดบัตร (เครดิต/เดบิต)",exZh:"",exTh:""},
      {id:206,page:15,zh:"提",pinyin:"tí",pos:"V",th:"หิ้ว, ถือ, พูดถึง",exZh:"",exTh:""},
      {id:207,page:15,zh:"流行",pinyin:"liúxíng",pos:"Vs",th:"ฮิต, เป็นที่นิยม, แฟชั่น",exZh:"白色是今年很流行的顏色。",exTh:"สีขาวเป็นสีที่ฮิตมากในปีนี้"},
      {id:208,page:15,zh:"藍色",pinyin:"lánsè",pos:"N",th:"สีน้ำเงิน, สีฟ้า",exZh:"",exTh:""},
      {id:209,page:15,zh:"綠色",pinyin:"lǜsè",pos:"N",th:"สีเขียว",exZh:"",exTh:""},
      {id:210,page:15,zh:"紅色",pinyin:"hóngsè",pos:"N",th:"สีแดง",exZh:"",exTh:""},
      {id:211,page:15,zh:"黑色",pinyin:"hēisè",pos:"N",th:"สีดำ",exZh:"",exTh:""},
      {id:212,page:15,zh:"毛衣",pinyin:"máoyī",pos:"N",th:"เสื้อไหมพรม, เสื้อกันหนาวถัก",exZh:"",exTh:""},
      {id:213,page:15,zh:"雨衣",pinyin:"yǔyī",pos:"N",th:"เสื้อกันฝน",exZh:"",exTh:""},
      {id:214,page:15,zh:"內衣",pinyin:"nèiyī",pos:"N",th:"ชุดชั้นใน, เสื้อซับใน",exZh:"",exTh:""},
      {id:215,page:15,zh:"上衣",pinyin:"shàngyī",pos:"N",th:"เสื้อท่อนบน",exZh:"",exTh:""},
      {id:216,page:15,zh:"皮鞋",pinyin:"píxié",pos:"N",th:"รองเท้าหนัง",exZh:"",exTh:""},
      {id:217,page:15,zh:"手套",pinyin:"shǒutào",pos:"N",th:"ถุงมือ",exZh:"",exTh:""},
      {id:218,page:15,zh:"口袋",pinyin:"kǒudài",pos:"N",th:"กระเป๋าเสื้อ, กระเป๋ากางเกง",exZh:"",exTh:""},
      {id:219,page:15,zh:"小費",pinyin:"xiǎofèi",pos:"N",th:"ทิป (เงินรางวัลพนักงาน)",exZh:"",exTh:""},
      {id:220,page:15,zh:"打折",pinyin:"dǎzhé",pos:"V-sep",th:"ลดราคา",exZh:"我們的產品這個禮拜都打七折。",exTh:"สินค้าของพวกเราสัปดาห์นี้ลดราคา 30% (จ่าย 70%)"},
      {id:221,page:15,zh:"零錢",pinyin:"língqián",pos:"N",th:"เงินทอน, เศษเหรียญ, เงินย่อย",exZh:"",exTh:""},
      {id:222,page:15,zh:"零用錢",pinyin:"língyòngqián",pos:"N",th:"เงินค่าขนม",exZh:"爸爸每個月都給我一千塊的零用錢。",exTh:"คุณพ่อให้เงินค่าขนมฉันเดือนละ 1,000 หยวนทุกเดือน"},
      {id:223,page:15,zh:"存",pinyin:"cún",pos:"V",th:"ฝาก (เงิน), เก็บสะสม, บันทึก",exZh:"我的錢都存在銀行裡。",exTh:"เงินของฉันฝากไว้ในธนาคารทั้งหมด"},

      // Page 16 (25 items)
      {id:224,page:16,zh:"毛",pinyin:"máo",pos:"M",th:"เหมา (หน่วยเงิน = 0.1 หยวน)",exZh:"",exTh:""},
      {id:225,page:16,zh:"高級",pinyin:"gāojí",pos:"Vs",th:"ระดับสูง, หรูหรา, พรีเมียม",exZh:"",exTh:""},
      {id:226,page:16,zh:"一般",pinyin:"yībān",pos:"Vs",th:"ทั่วไป, ธรรมดา",exZh:"他比一般孩子聰明，所以學得又快又好。",exTh:"เขาฉลาดกว่าเด็กทั่วไป จึงเรียนรู้ได้ทั้งเร็วและดี"},
      {id:227,page:16,zh:"合適",pinyin:"héshì",pos:"Vs",th:"เหมาะสม",exZh:"這個時候去公園散步非常合適。",exTh:"เวลานี้ไปเดินเล่นที่สวนสาธารณะเหมาะสมมาก"},
      {id:228,page:16,zh:"適合",pinyin:"shìhé",pos:"Vst",th:"เหมาะกับ",exZh:"這件衣服很適合你，你穿穿看。",exTh:"เสื้อตัวนี้เหมาะกับเธอมาก เธอลองใส่ดูสิ"},
      {id:229,page:16,zh:"圓",pinyin:"yuán",pos:"Vs",th:"กลม",exZh:"昨天晚上的月亮又大又圓，你看到了嗎？",exTh:"พระจันทร์เมื่อคืนทั้งใหญ่ทั้งกลม เธอเห็นหรือเปล่า?"},
      {id:230,page:16,zh:"光",pinyin:"guāng",pos:"Vp",th:"หมดเกลี้ยง",exZh:"週末到花蓮的火車票一下子就賣光了。",exTh:"ตั๋วรถไฟไปฮวาเหลียนช่วงสุดสัปดาห์ขายหมดเกลี้ยงในพริบตา"},
      {id:231,page:16,zh:"死",pinyin:"sǐ",pos:"Vp",th:"ตาย",exZh:"那隻貓生病了，三天沒吃東西也沒喝水，好像快死了。",exTh:"แมวตัวนั้นป่วย ไม่กินข้าวไม่ดื่มน้ำมาสามวันแล้ว ดูเหมือนใกล้จะตายแล้ว"},
      {id:232,page:16,zh:"髒",pinyin:"zāng",pos:"Vs",th:"สกปรก",exZh:"弟弟的手很髒，媽媽叫他先去洗手，再吃晚飯。",exTh:"มือน้องชายสกปรกมาก แม่บอกให้เขาไปล้างมือก่อน แล้วค่อยกินข้าวเย็น"},
      {id:233,page:16,zh:"破",pinyin:"pò",pos:"Vp",th:"ขาด, แตก, พัง",exZh:"哥哥的褲子破了。",exTh:"กางเกงของพี่ชายขาดแล้ว"},
      {id:234,page:16,zh:"袋",pinyin:"dài",pos:"M",th:"ถุง, กระสอบ",exZh:"媽媽買了一袋米。",exTh:"แม่ซื้อข้าวสารมาหนึ่งถุง"},
      {id:235,page:16,zh:"套",pinyin:"tào",pos:"M",th:"ชุด, เซต",exZh:"一套茶具、一套餐具",exTh:"ชุดน้ำชา 1 ชุด, ชุดอุปกรณ์ทานอาหาร 1 ชุด"},
      {id:236,page:16,zh:"沙拉",pinyin:"shālā",pos:"N",th:"สลัด",exZh:"",exTh:""},
      {id:237,page:16,zh:"牛排",pinyin:"niúpái",pos:"N",th:"สเต๊กเนื้อ",exZh:"",exTh:""},
      {id:238,page:16,zh:"海鮮",pinyin:"hǎixiān",pos:"N",th:"อาหารทะเล",exZh:"",exTh:""},
      {id:239,page:16,zh:"火腿",pinyin:"huǒtuǐ",pos:"N",th:"แฮม",exZh:"",exTh:""},
      {id:240,page:16,zh:"熱狗",pinyin:"règǒu",pos:"N",th:"ฮอตดอก",exZh:"",exTh:""},
      {id:241,page:16,zh:"饅頭",pinyin:"mántou",pos:"N",th:"หมั่นโถว",exZh:"",exTh:""},
      {id:242,page:16,zh:"米",pinyin:"mǐ",pos:"N",th:"ข้าวสาร",exZh:"",exTh:""},
      {id:243,page:16,zh:"豆腐(•ㄈㄨ)",pinyin:"dòufu",pos:"N",th:"เต้าหู้",exZh:"",exTh:""},
      {id:244,page:16,zh:"橘(子)",pinyin:"jú(zi)",pos:"N",th:"ส้ม",exZh:"",exTh:""},
      {id:245,page:16,zh:"葡萄(•ㄊㄠ)",pinyin:"pútao",pos:"N",th:"องุ่น",exZh:"",exTh:""},
      {id:246,page:16,zh:"芒果",pinyin:"mángguǒ",pos:"N",th:"มะม่วง",exZh:"",exTh:""},
      {id:247,page:16,zh:"烏龍茶",pinyin:"wūlóngchá",pos:"N",th:"ชาอู่หลง",exZh:"",exTh:""},
      {id:248,page:16,zh:"豆漿",pinyin:"dòujiāng",pos:"N",th:"น้ำเต้าหู้",exZh:"",exTh:""},

      // Page 17 (25 items)
      {id:249,page:17,zh:"可樂",pinyin:"kělè",pos:"N",th:"โคล่า, โค้ก",exZh:"",exTh:""},
      {id:250,page:17,zh:"奶茶",pinyin:"nǎichá",pos:"N",th:"ชานม",exZh:"",exTh:""},
      {id:251,page:17,zh:"汽水",pinyin:"qìshuǐ",pos:"N",th:"น้ำอัดลม",exZh:"",exTh:""},
      {id:252,page:17,zh:"冰塊/冰塊兒",pinyin:"bīngkuài/bīngkuàir",pos:"N",th:"น้ำแข็งก้อน",exZh:"我的飲料不要加糖和冰塊，謝謝。",exTh:"เครื่องดื่มของฉันไม่ใส่น้ำตาลและน้ำแข็ง ขอบคุณครับ/ค่ะ"},
      {id:253,page:17,zh:"甜點",pinyin:"tiándiǎn",pos:"N",th:"ของหวาน, ขนมหวาน",exZh:"",exTh:""},
      {id:254,page:17,zh:"餅乾",pinyin:"bǐnggān",pos:"N",th:"คุกกี้, บิสกิต, ขนมปังกรอบ",exZh:"弟弟去商店買了很多包餅乾。",exTh:"น้องชายไปร้านค้าซื้อขนมปังกรอบมาหลายห่อ"},
      {id:255,page:17,zh:"鹽",pinyin:"yán",pos:"N",th:"เกลือ",exZh:"這個菜放了太多鹽，有點鹹。",exTh:"อาหารจานนี้ใส่เกลือเยอะเกินไป เค็มไปหน่อย"},
      {id:256,page:17,zh:"味/味兒",pinyin:"wèi/wèir",pos:"N",th:"กลิ่น, รสชาติ",exZh:"",exTh:""},
      {id:257,page:17,zh:"聞",pinyin:"wén",pos:"V",th:"ดม, ได้กลิ่น",exZh:"你聞，那是什麼味道？",exTh:"เธอดมดูสิ นั่นกลิ่นอะไรน่ะ?"},
      {id:258,page:17,zh:"臭",pinyin:"chòu",pos:"Vs",th:"เหม็น",exZh:"臭豆腐太臭了，有的外國人吃了一口就不吃了。",exTh:"เต้าหู้เหม็นเหม็นเกินไป ชาวต่างชาติบางคนกินไปคำเดียวก็ไม่กินต่อแล้ว"},
      {id:259,page:17,zh:"口",pinyin:"kǒu",pos:"M",th:"คน (สมาชิกในครอบครัว), คำ",exZh:"我家只有爸爸、媽媽和我三口人。",exTh:"บ้านฉันมีแค่พ่อ แม่ และฉันรวม 3 คน"},
      {id:260,page:17,zh:"罐",pinyin:"guàn",pos:"M",th:"กระป๋อง, ขวดโหล",exZh:"桌子上有三罐可樂。",exTh:"บนโต๊ะมีโคล่า 3 กระป๋อง"},
      {id:261,page:17,zh:"顆",pinyin:"kē",pos:"M",th:"เม็ด, ลูก (ของกลมเล็ก)",exZh:"一顆糖果、一顆葡萄",exTh:"ลูกอม 1 เม็ด, องุ่น 1 ลูก"},
      {id:262,page:17,zh:"任何",pinyin:"rènhé",pos:"Det",th:"ใดๆ, ไม่ว่า...ไหน",exZh:"任何人跟他說話，他都不聽，怎麼這麼奇怪？",exTh:"ไม่ว่าใครพูดกับเขา เขาก็ไม่ฟัง ทำไมถึงแปลกขนาดนี้นะ?"},
      {id:263,page:17,zh:"許多",pinyin:"xǔduō",pos:"Det",th:"มากมาย, หลาย",exZh:"",exTh:""},
      {id:264,page:17,zh:"新鮮(•ㄒㄧㄢ)",pinyin:"xīnxian",pos:"Vs",th:"สด, สดใหม่",exZh:"這家超市的水果都很新鮮。",exTh:"ผลไม้ของซูเปอร์มาร์เก็ตแห่งนี้สดใหม่ทั้งหมด"},
      {id:265,page:17,zh:"熟",pinyin:"shóu",pos:"Vs",th:"สุก, คุ้นเคย",exZh:"",exTh:""},
      {id:266,page:17,zh:"炒",pinyin:"chǎo",pos:"V",th:"ผัด, คั่ว",exZh:"",exTh:""},
      {id:267,page:17,zh:"炸",pinyin:"zhá",pos:"V",th:"ทอด (น้ำมันท่วม)",exZh:"炸雞排是我最喜歡的小吃。",exTh:"ไก่ทอดแผ่นใหญ่เป็นของกินเล่นที่ฉันชอบที่สุด"},
      {id:268,page:17,zh:"嚐/嘗",pinyin:"cháng",pos:"V",th:"ชิม, ลิ้มรส",exZh:"我嚐了一口臭豆腐就不敢吃了。",exTh:"ฉันชิมเต้าหู้เหม็นไปคำเดียวก็ไม่กล้ากินอีกแล้ว"},
      {id:269,page:17,zh:"裝",pinyin:"zhuāng",pos:"V",th:"ติดตั้ง, บรรจุ, แกล้งทำ",exZh:"臺灣的夏天很熱，所以很多人的家裡都裝了冷氣。",exTh:"หน้าร้อนของไต้หวันร้อนมาก บ้านของคนจำนวนมากจึงติดตั้งแอร์กันหมด"},
      {id:270,page:17,zh:"不用",pinyin:"bùyòng",pos:"Adv",th:"ไม่ต้อง, ไม่จำเป็นต้อง",exZh:"住在這裡很安全，你不用擔心。",exTh:"อยู่ที่นี่ปลอดภัยมาก เธอไม่ต้องกังวล"},
      {id:271,page:17,zh:"不但",pinyin:"bùdàn",pos:"Conj",th:"ไม่เพียงแต่...",exZh:"他不但會說中文，而且會說英文。",exTh:"เขาไม่เพียงแต่พูดภาษาจีนได้ แต่ยังพูดภาษาอังกฤษได้อีกด้วย"},
      {id:272,page:17,zh:"不必",pinyin:"bùbì",pos:"Vaux",th:"ไม่จำเป็นต้อง",exZh:"我沒發燒，不必去看醫生，在家休息一下就好了。",exTh:"ฉันไม่ได้มีไข้ ไม่จำเป็นต้องไปหาหมอ พักผ่อนที่บ้านสักหน่อยก็หายแล้ว"},
      {id:273,page:17,zh:"不得了",pinyin:"bùdéliǎo",pos:"Vs",th:"สุดๆ, อย่างมาก, แย่แล้ว",exZh:"臺灣的夏天熱得不得了。",exTh:"หน้าร้อนของไต้หวันร้อนสุดๆ ไปเลย"},

      // Page 18 (25 items)
      {id:274,page:18,zh:"不管",pinyin:"bùguǎn",pos:"Conj",th:"ไม่ว่า (จะ...ก็ตาม)",exZh:"不管大人還是小孩，大多數的人都喜歡流行的東西。",exTh:"ไม่ว่าจะเป็นผู้ใหญ่หรือเด็ก คนส่วนใหญ่ก็ชอบของที่กำลังฮิต"},
      {id:275,page:18,zh:"只好",pinyin:"zhǐhǎo",pos:"Adv",th:"จำต้อง, ทำได้เพียง",exZh:"我忘了帶課本，上課的時候只好跟同學一起看。",exTh:"ฉันลืมเอาหนังสือเรียนมา ตอนเรียนเลยจำต้องดูร่วมกับเพื่อนร่วมชั้น"},
      {id:276,page:18,zh:"或",pinyin:"huò",pos:"Conj",th:"หรือ",exZh:"吃太鹹或太甜的東西，對身體都不好。",exTh:"กินของที่เค็มเกินไปหรือหวานเกินไป ล้วนไม่ดีต่อร่างกาย"},
      {id:277,page:18,zh:"可能",pinyin:"kěnéng",pos:"N",th:"อาจจะ, เป็นไปได้",exZh:"我打電話給她，她沒接，可能在睡覺。",exTh:"ฉันโทรหาเธอ เธอไม่รับสาย อาจจะกำลังนอนหลับอยู่"},
      {id:278,page:18,zh:"而且",pinyin:"érqiě",pos:"Conj",th:"อีกทั้ง, และยัง...อีกด้วย",exZh:"這家飯店又方便又乾淨，而且不貴。",exTh:"โรงแรมแห่งนี้ทั้งสะดวกทั้งสะอาด อีกทั้งยังไม่แพงอีกด้วย"},
      {id:279,page:18,zh:"原來",pinyin:"yuánlái",pos:"Adv",th:"ที่แท้ก็..., เดิมที",exZh:"原來書在你這裡，我剛在教室裡找了好久。",exTh:"ที่แท้หนังสืออยู่ที่เธอนี่เอง เมื่อกี้ฉันหาในห้องเรียนตั้งนาน"},
      {id:280,page:18,zh:"也許",pinyin:"yěxǔ",pos:"Adv",th:"บางที, อาจจะ",exZh:"陳小姐明天也許有空，我們可以請她一起來喝咖啡。",exTh:"คุณเฉินพรุ่งนี้อาจจะว่าง พวกเราสามารถชวนเธอมาดื่มกาแฟด้วยกันได้"},
      {id:281,page:18,zh:"必須",pinyin:"bìxū",pos:"Adv",th:"ต้อง, จำเป็นต้อง",exZh:"你想通過考試，就必須認真學習。",exTh:"ถ้าเธออยากสอบผ่าน ก็จำเป็นต้องตั้งใจเรียน"},
      {id:282,page:18,zh:"多麼",pinyin:"duōme",pos:"Adv",th:"ช่าง...เหลือเกิน, ...มากขนาดไหน",exZh:"多麼好的天氣啊！我們應該去外面走走。",exTh:"ช่างเป็นอากาศที่ดีเหลือเกิน! พวกเราควรออกไปเดินเล่นข้างนอกนะ"},
      {id:283,page:18,zh:"這樣",pinyin:"zhèyàng",pos:"Vs",th:"แบบนี้, อย่างนี้",exZh:"這家餐廳賣很多蛋糕和冰淇淋，這樣的甜點我都很喜歡。",exTh:"ร้านอาหารนี้ขายเค้กและไอศกรีมเยอะมาก ของหวานแบบนี้ฉันชอบทั้งหมดเลย"},
      {id:284,page:18,zh:"那樣",pinyin:"nàyàng",pos:"Adv / Vs",th:"แบบนั้น, อย่างนั้น",exZh:"像珍珠奶茶那樣的飲料，在日本也很受歡迎。",exTh:"เครื่องดื่มอย่างชานมไข่มุกแบบนั้น ที่ญี่ปุ่นก็ได้รับความนิยมมากเช่นกัน"},
      {id:285,page:18,zh:"等/等等",pinyin:"děng/děngděng",pos:"Ptc",th:"เป็นต้น, ฯลฯ",exZh:"學中文，聽、說、讀、寫等四個部分，都需要多練習。",exTh:"การเรียนภาษาจีน ทั้ง 4 ทักษะ ได้แก่ ฟัง พูด อ่าน เขียน เป็นต้น ล้วนต้องฝึกฝนเยอะๆ"},
      {id:286,page:18,zh:"別的",pinyin:"biéde",pos:"Det",th:"อื่นๆ, อย่างอื่น",exZh:"我只想喝茶，別的飲料我都不想喝。",exTh:"ฉันแค่อยากดื่มชา เครื่องดื่มอย่างอื่นฉันไม่อยากดื่มเลย"},
      {id:287,page:18,zh:"除了",pinyin:"chúle",pos:"Prep",th:"นอกจาก...แล้ว",exZh:"我除了喜歡吃蘋果，還喜歡吃香蕉。",exTh:"นอกจากฉันจะชอบกินแอปเปิลแล้ว ยังชอบกินกล้วยอีกด้วย"},
      {id:288,page:18,zh:"從來",pinyin:"cónglái",pos:"Adv",th:"ตั้งแต่ไหนแต่ไร (ไม่เคย...เลย)",exZh:"我從來沒去過美術館，因為我對藝術不感興趣。",exTh:"ฉันไม่เคยไปพิพิธภัณฑ์ศิลปะเลย เพราะฉันไม่สนใจศิลปะ"},
      {id:289,page:18,zh:"大概",pinyin:"dàgài",pos:"Adv",th:"ประมาณ, ราวๆ, น่าจะ",exZh:"爸爸每天早上大概六點起床。",exTh:"คุณพ่อตื่นนอนประมาณหกโมงเช้าทุกวัน"},
      {id:290,page:18,zh:"還好",pinyin:"háihǎo",pos:"Adv",th:"โชคดีที่..., ก็โอเคนะ, ไม่เลว",exZh:"",exTh:""},
      {id:291,page:18,zh:"極",pinyin:"jí",pos:"Adv",th:"สุดๆ, อย่างยิ่ง",exZh:"像慢跑、游泳那樣的運動，對健康極有幫助。",exTh:"การออกกำลังกายอย่างวิ่งจ็อกกิ้งหรือว่ายน้ำแบบนั้น มีประโยชน์ต่อสุขภาพอย่างยิ่ง"},
      {id:292,page:18,zh:"接著",pinyin:"jiēzhe",pos:"Adv",th:"ต่อจากนั้น, ถัดมา",exZh:"弟弟剛吃完二十個水餃，就接著吃小籠包。",exTh:"น้องชายเพิ่งกินเกี๊ยวต้มไป 20 ชิ้น ต่อจากนั้นก็กินเสี่ยวหลงเปาต่อทันที"},
      {id:293,page:18,zh:"結果",pinyin:"jiéguǒ",pos:"Conj",th:"ผลปรากฏว่า, ผลลัพธ์",exZh:"",exTh:""},
      {id:294,page:18,zh:"立刻",pinyin:"lìkè",pos:"Adv",th:"ทันที, ในทันทีทันใด",exZh:"",exTh:""},
      {id:295,page:18,zh:"沒想到",pinyin:"méixiǎngdào",pos:"Adv / V",th:"คิดไม่ถึงเลยว่า, ไม่คาดคิด",exZh:"",exTh:""},
      {id:296,page:18,zh:"其實",pinyin:"qíshí",pos:"Adv",th:"ที่จริงแล้ว, อันที่จริง",exZh:"這個菜看起來很辣，其實不太辣。",exTh:"อาหารจานนี้ดูเผ็ดมาก แต่ที่จริงแล้วไม่ค่อยเผ็ด"},
      {id:297,page:18,zh:"其中",pinyin:"qízhōng",pos:"Det",th:"ในบรรดานั้น, หนึ่งในนั้น",exZh:"這是我們的新辦公室，其中一間房間是會議室。",exTh:"นี่คือออฟฟิศใหม่ของพวกเรา หนึ่งในห้องเหล่านั้นคือห้องประชุม"},
      {id:298,page:18,zh:"完全",pinyin:"wánquán",pos:"Adv",th:"อย่างสิ้นเชิง, ทั้งหมด, สนิท",exZh:"我完全忘了今天有一場重要的會議。",exTh:"ฉันลืมไปสนิทเลยว่าวันนี้มีการประชุมสำคัญ"},

      // Page 19 (25 items)
      {id:299,page:19,zh:"相當",pinyin:"xiāngdāng",pos:"Adv",th:"ค่อนข้าง, มากทีเดียว",exZh:"這個城市的交通相當方便，去哪裡都很容易。",exTh:"การคมนาคมของเมืองนี้ค่อนข้างสะดวกมาก จะไปไหนก็ง่ายไปหมด"},
      {id:300,page:19,zh:"一切",pinyin:"yīqiè",pos:"Det",th:"ทุกสิ่งทุกอย่าง, ทั้งหมด",exZh:"家裡一切都好，請爸爸不用擔心。",exTh:"ที่บ้านทุกอย่างเรียบร้อยดี ขอคุณพ่อไม่ต้องกังวล"},
      {id:301,page:19,zh:"已",pinyin:"yǐ",pos:"Adv",th:"แล้ว, ได้...แล้ว (ย่อจาก 已經)",exZh:"",exTh:""},
      {id:302,page:19,zh:"尤其",pinyin:"yóuqí",pos:"Adv",th:"โดยเฉพาะอย่างยิ่ง",exZh:"李小姐長得很漂亮，尤其是她的眼睛。",exTh:"คุณหลี่หน้าตาสวยมาก โดยเฉพาะอย่างยิ่งดวงตาของเธอ"},
      {id:303,page:19,zh:"越",pinyin:"yuè",pos:"Adv",th:"ยิ่ง... (越來越 = ยิ่ง...เรื่อยๆ)",exZh:"最近天氣越來越熱了！",exTh:"ช่วงนี้อากาศยิ่งร้อนขึ้นเรื่อยๆ แล้ว!"},
      {id:304,page:19,zh:"整",pinyin:"zhěng",pos:"Det",th:"ทั้ง..., ตลอดทั้ง...",exZh:"",exTh:""},
      {id:305,page:19,zh:"正",pinyin:"zhèng",pos:"Adv",th:"กำลัง...อยู่",exZh:"我正閱讀一本有趣的小說。",exTh:"ฉันกำลังอ่านนิยายสนุกๆ เล่มหนึ่งอยู่"},
      {id:306,page:19,zh:"只要",pinyin:"zhǐyào",pos:"Conj",th:"ขอเพียงแค่...",exZh:"只要我有空，就去球場打球。",exTh:"ขอเพียงแค่ฉันมีเวลาว่าง ก็จะไปตีบอลที่สนาม"},
      {id:307,page:19,zh:"最好",pinyin:"zuìhǎo",pos:"Adv",th:"ทางที่ดีควรจะ..., ดีที่สุด",exZh:"要是明天你還是不舒服，最好去看醫生。",exTh:"ถ้าพรุ่งนี้เธอยังไม่สบาย ทางที่ดีควรจะไปหาหมอ"},
      {id:308,page:19,zh:"同樣",pinyin:"tóngyàng",pos:"Adv / Vs-attr",th:"เช่นเดียวกัน, เหมือนกัน",exZh:"",exTh:""},
      {id:309,page:19,zh:"空",pinyin:"kōng",pos:"Vs",th:"ว่างเปล่า, ไม่มีคนอยู่",exZh:"你們可以在這間空教室上中文課。",exTh:"พวกเธอสามารถเรียนวิชาภาษาจีนในห้องเรียนว่างห้องนี้ได้"},
      {id:310,page:19,zh:"空",pinyin:"kòng",pos:"Vs",th:"เวลาว่าง",exZh:"明天晚上我沒空，不能跟你們去KTV唱歌。",exTh:"พรุ่งนี้ตอนเย็นฉันไม่ว่าง ไปร้องคาราโอเกะกับพวกเธอไม่ได้"},
      {id:311,page:19,zh:"連",pinyin:"lián",pos:"Conj / Vst",th:"แม้แต่...ก็...",exZh:"這個題目太簡單了，連三歲小孩也會做。",exTh:"โจทย์ข้อนี้มันง่ายเกินไป แม้แต่เด็กสามขวบก็ยังทำได้"},
      {id:312,page:19,zh:"倍",pinyin:"bèi",pos:"N",th:"เท่า (จำนวนเท่าตัว)",exZh:"",exTh:""},
      {id:313,page:19,zh:"包括",pinyin:"bāokuò",pos:"Vst",th:"รวมถึง, ประกอบด้วย",exZh:"這個房子的房租不包括水費、電費。",exTh:"ค่าเช่าบ้านหลังนี้ไม่รวมค่าน้ำค่าไฟ"},
      {id:314,page:19,zh:"步",pinyin:"bù",pos:"M",th:"ก้าว, ขั้นตอน",exZh:"我們的計畫正一步一步地完成。",exTh:"แผนการของพวกเรากำลังสำเร็จลุล่วงไปทีละก้าว"},
      {id:315,page:19,zh:"當時",pinyin:"dāngshí",pos:"N",th:"ตอนนั้น, ในเวลานั้น",exZh:"",exTh:""},
      {id:316,page:19,zh:"等到",pinyin:"děngdào",pos:"Prep",th:"รอจนถึง, พอถึงเวลาที่...",exZh:"",exTh:""},
      {id:317,page:19,zh:"煩",pinyin:"fán",pos:"Vs",th:"รำคาญ, กลุ้มใจ, วุ่นวายใจ",exZh:"",exTh:""},
      {id:318,page:19,zh:"剛好",pinyin:"gānghǎo",pos:"Vs",th:"พอดี, บังเอิญพอดี",exZh:"我要打電話給他的時候，他剛好打來了。",exTh:"ตอนที่ฉันกำลังจะโทรหาเขา เขาก็โทรเข้ามาพอดี"},
      {id:319,page:19,zh:"或者",pinyin:"huòzhě",pos:"Conj",th:"หรือ, หรือไม่ก็",exZh:"生病的時候，最好在家或是去看醫生。",exTh:"เวลาป่วย ทางที่ดีควรอยู่บ้านหรือไม่ก็ไปหาหมอ"},
      {id:320,page:19,zh:"哇",pinyin:"wā",pos:"Ptc",th:"ว้าว (คำอุทาน)",exZh:"",exTh:""},
      {id:321,page:19,zh:"需",pinyin:"xū",pos:"Vst",th:"ต้องการ, จำเป็นต้อง",exZh:"",exTh:""},
      {id:322,page:19,zh:"須",pinyin:"xū",pos:"Adv",th:"ต้อง, จำเป็นต้อง",exZh:"",exTh:""},
      {id:323,page:19,zh:"直接",pinyin:"zhíjiē",pos:"Vs",th:"โดยตรง, ตรงไปตรงมา",exZh:"",exTh:""},

      // Page 20 (12 items)
      {id:324,page:20,zh:"總",pinyin:"zǒng",pos:"Adv",th:"มักจะ, เสมอ, รวมทั้งหมด",exZh:"",exTh:""},
      {id:325,page:20,zh:"泡",pinyin:"pào",pos:"V",th:"ชง (ชา/กาแฟ), แช่ (น้ำ/ออนเซ็น)",exZh:"爺爺泡的茶又香又好喝。",exTh:"ชาที่คุณปู่ชงทั้งหอมทั้งอร่อย"},
      {id:326,page:20,zh:"且",pinyin:"qiě",pos:"Conj",th:"และ, อีกทั้ง",exZh:"",exTh:""},
      {id:327,page:20,zh:"比方",pinyin:"bǐfāng",pos:"N",th:"ตัวอย่าง, การเปรียบเทียบ",exZh:"",exTh:""},
      {id:328,page:20,zh:"比方說",pinyin:"bǐfāngshūo",pos:"Vst",th:"ยกตัวอย่างเช่น",exZh:"他會說很多種語言，比方說：英文、法文、德文。",exTh:"เขาพูดได้หลายภาษา ยกตัวอย่างเช่น ภาษาอังกฤษ ภาษาฝรั่งเศส ภาษาเยอรมัน"},
      {id:329,page:20,zh:"傳",pinyin:"chuán",pos:"V",th:"ส่งต่อ, ถ่ายทอด, ส่งข้อความ/ไฟล์",exZh:"",exTh:""},
      {id:330,page:20,zh:"另",pinyin:"lìng",pos:"Det",th:"อีก..., อื่น",exZh:"",exTh:""},
      {id:331,page:20,zh:"另外",pinyin:"lìngwài",pos:"Conj / Det",th:"นอกจากนี้, อีกอย่างหนึ่ง",exZh:"我已經準備好晚餐了，另外我還做了甜點。",exTh:"ฉันเตรียมอาหารเย็นเสร็จแล้ว นอกจากนี้ฉันยังทำของหวานไว้ด้วย"},
      {id:332,page:20,zh:"左右",pinyin:"zuǒyòu",pos:"N / V",th:"ประมาณ, ราวๆ / ซ้ายขวา",exZh:"她昨晚八點左右下班。",exTh:"เมื่อคืนเธอเลิกงานประมาณสองทุ่ม"},
      {id:333,page:20,zh:"當",pinyin:"dāng",pos:"Prep",th:"เมื่อ, ตอนที่...",exZh:"當寒假一到，大家就準備要過年了。",exTh:"พอปิดเทอมฤดูหนาวมาถึง ทุกคนก็เตรียมตัวฉลองปีใหม่กันแล้ว"},
      {id:334,page:20,zh:"類",pinyin:"lèi",pos:"M",th:"ประเภท, ชนิด",exZh:"這一類的中文小說都在圖書館的二樓。",exTh:"นิยายจีนประเภทนี้ทั้งหมดอยู่ที่ชั้น 2 ของห้องสมุด"},
      {id:335,page:20,zh:"樣",pinyin:"yàng",pos:"M",th:"อย่าง, ชนิด (ลักษณนามของอาหาร/สิ่งของ)",exZh:"我們點了三樣菜。",exTh:"พวกเราสั่งกับข้าวไป 3 อย่าง"}
    ];

    const PAGE_LIST = [1, 4, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20];

    const POS_GUIDE = {
      "N": "คำนาม (Noun)",
      "V": "คำกริยาทั่วไป (Verb)",
      "Vi": "กริยาอกรรม (ไม่ต้องมีกรรม)",
      "Vp": "กริยาบอกผลลัพธ์ / การเปลี่ยนสภาพ",
      "Vp-sep": "กริยาบอกผลลัพธ์ (แยกคำได้)",
      "Vs": "คำคุณศัพท์ / กริยาบอกอาการ",
      "Vs-sep": "คำคุณศัพท์ / กริยาบอกอาการ (แยกคำได้)",
      "Vst": "กริยาบอกสภาพที่มีกรรมตามหลังได้",
      "Vpt": "กริยาบอกผลลัพธ์ที่มีกรรมตามหลัง",
      "V-sep": "กริยาแยกคำได้ (แทรกกรรมตรงกลางได้)",
      "Vaux": "กริยาช่วย (Auxiliary Verb)",
      "Adv": "คำวิเศษณ์ (Adverb)",
      "M": "ลักษณนาม (Measure Word)",
      "Det": "คำบ่งชี้ (Determiner)",
      "Prep": "คำบุพบท (Preposition)",
      "Conj": "คำสันธาน (Conjunction)",
      "Ptc": "คำเสริมน้ำเสียง / อนุภาค (Particle)"
    };

    function getPosDescription(pos) {
      if (POS_GUIDE[pos]) return `${pos} • ${POS_GUIDE[pos]}`;
      return `${pos} • ชนิดของคำในภาษาจีนไต้หวัน`;
    }

    // ==================== STATE & STORAGE ====================
    let state = {
      filter: 'all', // 'all', 'starred', or page number string
      tab: 'flashcard',
      starred: JSON.parse(localStorage.getItem('tocfl335_starred') || '[]'),
      mastered: JSON.parse(localStorage.getItem('tocfl335_mastered') || '[]'),
      xp: parseInt(localStorage.getItem('tocfl335_xp') || '0', 10),
      bestCombo: parseInt(localStorage.getItem('tocfl335_combo') || '0', 10),
      // Flashcard
      fcDeck: [...VOCAB_DATA],
      fcIdx: 0,
      fcFlipped: false,
      fcShowPinyin: true,
      // Quiz
      qzDir: 'zh-th', // 'zh-th' or 'th-zh'
      qzLen: '10', // '10', '20', 'all'
      qzQuestions: [],
      qzIdx: 0,
      qzScore: 0,
      qzStreak: 0,
      qzMaxStreak: 0,
      qzMissed: [],
      qzAnswered: false,
      qzTimerId: null,
      qzTimeLeft: 100,
      // Match
      mtTiles: [],
      mtSelected: [],
      mtMatchedIds: new Set(),
      mtMistakes: 0,
      mtStartTime: null,
      mtTimerInterval: null
    };

    function saveProgress() {
      localStorage.setItem('tocfl335_starred', JSON.stringify(state.starred));
      localStorage.setItem('tocfl335_mastered', JSON.stringify(state.mastered));
      localStorage.setItem('tocfl335_xp', state.xp.toString());
      localStorage.setItem('tocfl335_combo', state.bestCombo.toString());
      updateStatsUI();
      renderPageFilters();
    }

    function addXP(amount) {
      state.xp += amount;
      saveProgress();
    }

    function updateStatsUI() {
      document.getElementById('stat-xp').textContent = state.xp;
      document.getElementById('stat-best-combo').textContent = state.bestCombo;
      document.getElementById('stat-mastered').textContent = state.mastered.length;
      const pct = Math.min(100, Math.round((state.mastered.length / VOCAB_DATA.length) * 100));
      document.getElementById('mastery-bar').style.width = `${pct}%`;
    }

    // ==================== PAGE FILTER PILLS ====================
    function renderPageFilters() {
      const container = document.getElementById('page-filters');
      container.innerHTML = '';

      const pills = [
        { id: 'all', label: `ทั้งหมด (${VOCAB_DATA.length})` },
        { id: 'starred', label: `⭐ ติดดาว (${state.starred.length})` }
      ];

      PAGE_LIST.forEach(p => {
        const count = VOCAB_DATA.filter(w => w.page === p).length;
        pills.push({ id: String(p), label: `หน้า ${p} (${count})` });
      });

      pills.forEach(pill => {
        const isActive = state.filter === pill.id;
        const btn = document.createElement('button');
        btn.dataset.filter = pill.id;
        btn.textContent = pill.label;
        btn.className = isActive
          ? 'px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-semibold transition-all bg-indigo-600 text-white shadow-sm'
          : pill.id === 'starred'
          ? 'px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-medium transition-all bg-amber-50 text-amber-800 hover:bg-amber-100 border border-amber-300'
          : 'px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-medium transition-all bg-white text-slate-600 hover:bg-indigo-50 border border-slate-200';
        btn.onclick = () => setFilter(pill.id);
        container.appendChild(btn);
      });
    }

    // ==================== TAIWAN TTS & SOUND FX ====================
    function speakChinese(text) {
      if (!('speechSynthesis' in window) || !text) return;
      window.speechSynthesis.cancel();
      // Strip parenthetical Zhuyin like (•ㄊㄞ), (•ㄊㄧㄢ) and optional (子)/(兒)
      const cleanText = text
        .replace(/\(•[^)]+\)/g, '')
        .replace(/\(子\)/g, '子')
        .replace(/\(兒\)/g, '')
        .split('/')[0]
        .trim();
      const utter = new SpeechSynthesisUtterance(cleanText);
      utter.lang = 'zh-TW';
      const voices = window.speechSynthesis.getVoices();
      const twVoice = voices.find(v => v.lang === 'zh-TW' || v.lang.includes('TW'));
      if (twVoice) utter.voice = twVoice;
      utter.rate = 0.88;
      window.speechSynthesis.speak(utter);
    }

    if ('speechSynthesis' in window) {
      window.speechSynthesis.onvoiceschanged = () => window.speechSynthesis.getVoices();
    }

    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    let audioCtx = null;

    function playTone(type) {
      try {
        if (!audioCtx) audioCtx = new AudioCtx();
        if (audioCtx.state === 'suspended') audioCtx.resume();
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        const now = audioCtx.currentTime;

        if (type === 'correct') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(523.25, now);
          osc.frequency.setValueAtTime(659.25, now + 0.08);
          osc.frequency.setValueAtTime(783.99, now + 0.16);
          gain.gain.setValueAtTime(0.16, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.38);
          osc.start(now);
          osc.stop(now + 0.38);
        } else if (type === 'wrong') {
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(220, now);
          osc.frequency.linearRampToValueAtTime(145, now + 0.25);
          gain.gain.setValueAtTime(0.16, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);
          osc.start(now);
          osc.stop(now + 0.3);
        } else if (type === 'flip') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(380, now);
          osc.frequency.exponentialRampToValueAtTime(540, now + 0.07);
          gain.gain.setValueAtTime(0.07, now);
          gain.gain.exponentialRampToValueAtTime(0.001, now + 0.08);
          osc.start(now);
          osc.stop(now + 0.08);
        }
      } catch (e) {}
    }

    // ==================== FILTER & TAB SWITCHING ====================
    function getFilteredWords() {
      if (state.filter === 'all') return [...VOCAB_DATA];
      if (state.filter === 'starred') return VOCAB_DATA.filter(w => state.starred.includes(w.id));
      const p = parseInt(state.filter, 10);
      return VOCAB_DATA.filter(w => w.page === p);
    }

    function setFilter(filterVal) {
      state.filter = filterVal;
      renderPageFilters();
      refreshCurrentView();
    }

    function setTab(tabVal) {
      state.tab = tabVal;
      document.querySelectorAll('.tab-btn').forEach(btn => {
        const isMatch = btn.dataset.tab === tabVal;
        btn.className = isMatch
          ? 'tab-btn active flex flex-col sm:flex-row items-center justify-center gap-1 sm:gap-2 py-2.5 px-2 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-gradient-to-r from-indigo-600 to-violet-600 text-white shadow'
          : 'tab-btn flex flex-col sm:flex-row items-center justify-center gap-1 sm:gap-2 py-2.5 px-2 rounded-xl text-xs sm:text-sm font-semibold transition-all text-slate-600 hover:bg-indigo-50';
      });
      refreshCurrentView();
    }

    function refreshCurrentView() {
      clearInterval(state.qzTimerId);
      clearInterval(state.mtTimerInterval);

      const words = getFilteredWords();
      const emptyNotice = document.getElementById('empty-starred-notice');
      document.querySelectorAll('.mode-view').forEach(sec => sec.classList.add('hidden'));

      if (words.length === 0) {
        emptyNotice.classList.remove('hidden');
        return;
      } else {
        emptyNotice.classList.add('hidden');
      }

      document.getElementById(`view-${state.tab}`).classList.remove('hidden');

      if (state.tab === 'flashcard') {
        state.fcDeck = words;
        state.fcIdx = 0;
        state.fcFlipped = false;
        renderFlashcard();
      } else if (state.tab === 'quiz') {
        startQuiz();
      } else if (state.tab === 'match') {
        initMatchingGame();
      } else if (state.tab === 'list') {
        renderWordList();
      }
    }

    // ==================== MODE 1: FLASHCARDS ====================
    function renderFlashcard() {
      if (!state.fcDeck.length) return;
      const word = state.fcDeck[state.fcIdx];
      const cardEl = document.getElementById('fc-card');

      if (state.fcFlipped) cardEl.classList.add('rotate-y-180');
      else cardEl.classList.remove('rotate-y-180');

      document.getElementById('fc-index').textContent = state.fcIdx + 1;
      document.getElementById('fc-total').textContent = state.fcDeck.length;
      document.getElementById('fc-page-badge').textContent = `หน้า ${word.page}`;
      document.getElementById('fc-pos-front').textContent = word.pos;
      document.getElementById('fc-hanzi').textContent = word.zh;

      const pinyinEl = document.getElementById('fc-pinyin');
      pinyinEl.textContent = word.pinyin;
      pinyinEl.style.visibility = state.fcShowPinyin ? 'visible' : 'hidden';

      document.getElementById('fc-hanzi-back').textContent = word.zh;
      document.getElementById('fc-pinyin-back').textContent = word.pinyin;
      document.getElementById('fc-pos-explain').textContent = getPosDescription(word.pos);
      document.getElementById('fc-thai').textContent = word.th;

      const exBox = document.getElementById('fc-example-box');
      if (word.exZh) {
        exBox.classList.remove('hidden');
        document.getElementById('fc-ex-zh').textContent = word.exZh;
        document.getElementById('fc-ex-th').textContent = word.exTh;
      } else {
        exBox.classList.add('hidden');
      }

      const isStarred = state.starred.includes(word.id);
      const starBtn = document.getElementById('fc-star-btn');
      starBtn.textContent = isStarred ? '⭐' : '☆';
      starBtn.classList.toggle('bg-amber-200', isStarred);

      const isMastered = state.mastered.includes(word.id);
      const masterBtn = document.getElementById('fc-master-btn');
      masterBtn.textContent = isMastered ? '🌟 จำได้แล้ว!' : '✅ จำได้แล้ว (+5 XP)';
      masterBtn.className = isMastered
        ? 'py-3 px-3 rounded-2xl bg-teal-600 text-white font-semibold text-sm shadow-md transition active:scale-95'
        : 'py-3 px-3 rounded-2xl bg-emerald-500 hover:bg-emerald-600 text-white font-semibold text-sm shadow-md shadow-emerald-500/20 transition active:scale-95';
    }

    function speakCurrentWord() {
      const word = state.fcDeck[state.fcIdx];
      if (word) speakChinese(word.zh);
    }

    function speakCurrentExample() {
      const word = state.fcDeck[state.fcIdx];
      if (word && word.exZh) speakChinese(word.exZh);
    }

    function toggleStarById(id) {
      if (state.starred.includes(id)) {
        state.starred = state.starred.filter(item => item !== id);
      } else {
        state.starred.push(id);
      }
      saveProgress();
    }

    function toggleCurrentStar() {
      const word = state.fcDeck[state.fcIdx];
      if (!word) return;
      toggleStarById(word.id);
      if (state.filter === 'starred') {
        refreshCurrentView();
      } else {
        renderFlashcard();
      }
    }

    function flipFlashcard() {
      state.fcFlipped = !state.fcFlipped;
      playTone('flip');
      renderFlashcard();
    }

    function prevFlashcard() {
      state.fcFlipped = false;
      state.fcIdx = (state.fcIdx - 1 + state.fcDeck.length) % state.fcDeck.length;
      renderFlashcard();
    }

    function nextFlashcard() {
      state.fcFlipped = false;
      state.fcIdx = (state.fcIdx + 1) % state.fcDeck.length;
      renderFlashcard();
    }

    document.getElementById('fc-card').addEventListener('click', flipFlashcard);
    document.getElementById('fc-prev').addEventListener('click', prevFlashcard);
    document.getElementById('fc-next').addEventListener('click', nextFlashcard);

    document.getElementById('fc-master-btn').addEventListener('click', () => {
      const word = state.fcDeck[state.fcIdx];
      if (!word) return;
      if (!state.mastered.includes(word.id)) {
        state.mastered.push(word.id);
        addXP(5);
        playTone('correct');
      } else {
        state.mastered = state.mastered.filter(id => id !== word.id);
        saveProgress();
      }
      renderFlashcard();
    });

    document.getElementById('fc-toggle-pinyin').addEventListener('click', (e) => {
      state.fcShowPinyin = !state.fcShowPinyin;
      e.target.textContent = state.fcShowPinyin ? '👁️ ซ่อนพินอิน' : '👁️ แสดงพินอิน';
      renderFlashcard();
    });

    document.getElementById('fc-shuffle').addEventListener('click', () => {
      state.fcDeck = [...state.fcDeck].sort(() => Math.random() - 0.5);
      state.fcIdx = 0;
      state.fcFlipped = false;
      playTone('flip');
      renderFlashcard();
    });

    // Keyboard shortcuts for Flashcard mode
    document.addEventListener('keydown', (e) => {
      if (state.tab !== 'flashcard' || document.activeElement.tagName === 'INPUT') return;
      if (e.code === 'Space') {
        e.preventDefault();
        flipFlashcard();
      } else if (e.code === 'ArrowLeft') {
        prevFlashcard();
      } else if (e.code === 'ArrowRight') {
        nextFlashcard();
      }
    });

    // ==================== MODE 2: MULTIPLE CHOICE QUIZ ====================
    function startQuiz() {
      clearInterval(state.qzTimerId);
      const pool = getFilteredWords();
      if (!pool.length) return;

      const shuffled = [...pool].sort(() => Math.random() - 0.5);
      const limit = state.qzLen === 'all' ? shuffled.length : Math.min(parseInt(state.qzLen, 10), shuffled.length);

      state.qzQuestions = shuffled.slice(0, limit);
      state.qzIdx = 0;
      state.qzScore = 0;
      state.qzStreak = 0;
      state.qzMaxStreak = 0;
      state.qzMissed = [];

      document.getElementById('qz-play-area').classList.remove('hidden');
      document.getElementById('qz-summary').classList.add('hidden');
      document.getElementById('qz-total').textContent = state.qzQuestions.length;
      renderQuizQuestion();
    }

    function renderQuizQuestion() {
      clearInterval(state.qzTimerId);
      state.qzAnswered = false;
      const q = state.qzQuestions[state.qzIdx];
      const showPin = document.getElementById('qz-show-pinyin').checked;

      document.getElementById('qz-current').textContent = state.qzIdx + 1;
      document.getElementById('qz-page-badge').textContent = `หน้า ${q.page}`;
      document.getElementById('qz-pos').textContent = q.pos;

      const mainEl = document.getElementById('qz-prompt-main');
      const subEl = document.getElementById('qz-prompt-sub');
      const speakBtn = document.getElementById('qz-speak-btn');

      if (state.qzDir === 'zh-th') {
        mainEl.className = 'hanzi-font text-4xl sm:text-5xl font-black text-slate-800 mb-2';
        mainEl.textContent = q.zh;
        subEl.textContent = q.pinyin;
        subEl.style.display = showPin ? 'block' : 'none';
        speakBtn.classList.remove('hidden');
        speakChinese(q.zh);
      } else {
        mainEl.className = 'text-2xl sm:text-3xl font-bold text-amber-800 mb-2 leading-snug';
        mainEl.textContent = q.th;
        subEl.style.display = 'none';
        speakBtn.classList.add('hidden');
      }

      const fb = document.getElementById('qz-feedback');
      fb.classList.add('hidden');

      const distractors = VOCAB_DATA
        .filter(w => w.id !== q.id && w.th !== q.th && w.zh !== q.zh)
        .sort(() => Math.random() - 0.5)
        .slice(0, 3);

      const options = [q, ...distractors].sort(() => Math.random() - 0.5);
      const optContainer = document.getElementById('qz-options');
      optContainer.innerHTML = '';

      options.forEach(opt => {
        const btn = document.createElement('button');
        btn.className = 'w-full text-left px-4 py-3.5 rounded-2xl bg-slate-50 hover:bg-indigo-50 border-2 border-slate-200 hover:border-indigo-300 font-medium text-slate-800 text-sm sm:text-base transition active:scale-[0.99]';
        btn.dataset.id = opt.id;

        if (state.qzDir === 'zh-th') {
          btn.textContent = opt.th;
        } else {
          btn.innerHTML = `<span class="hanzi-font font-bold text-lg mr-2">${opt.zh}</span>${showPin ? `<span class="text-xs text-indigo-600">(${opt.pinyin})</span>` : ''}`;
        }

        btn.onclick = () => handleQuizAnswer(opt.id === q.id, btn, q);
        optContainer.appendChild(btn);
      });

      const isTimed = document.getElementById('qz-timed-mode').checked;
      const timerWrap = document.getElementById('qz-timer-wrap');
      const timerBar = document.getElementById('qz-timer-bar');
      if (isTimed) {
        timerWrap.classList.remove('hidden');
        state.qzTimeLeft = 100;
        timerBar.style.width = '100%';
        state.qzTimerId = setInterval(() => {
          state.qzTimeLeft -= 1;
          timerBar.style.width = `${Math.max(0, state.qzTimeLeft)}%`;
          if (state.qzTimeLeft <= 0) {
            clearInterval(state.qzTimerId);
            handleQuizAnswer(false, null, q, true);
          }
        }, 100);
      } else {
        timerWrap.classList.add('hidden');
      }
    }

    function speakQuizWord() {
      const q = state.qzQuestions[state.qzIdx];
      if (q) speakChinese(q.zh);
    }

    function handleQuizAnswer(isCorrect, clickedBtn, questionWord, isTimeout = false) {
      if (state.qzAnswered) return;
      state.qzAnswered = true;
      clearInterval(state.qzTimerId);

      if (state.qzDir === 'th-zh') speakChinese(questionWord.zh);

      const allBtns = document.querySelectorAll('#qz-options button');
      allBtns.forEach(b => {
        b.disabled = true;
        if (parseInt(b.dataset.id, 10) === questionWord.id) {
          b.className = 'w-full text-left px-4 py-3.5 rounded-2xl bg-emerald-500 text-white border-2 border-emerald-600 font-bold text-sm sm:text-base shadow-md';
        }
      });

      const fb = document.getElementById('qz-feedback');
      fb.classList.remove('hidden');

      if (isCorrect) {
        playTone('correct');
        state.qzScore++;
        state.qzStreak++;
        if (state.qzStreak > state.qzMaxStreak) state.qzMaxStreak = state.qzStreak;
        if (state.qzStreak > state.bestCombo) {
          state.bestCombo = state.qzStreak;
          saveProgress();
        }
        fb.className = 'rounded-2xl p-3 text-sm font-semibold text-center bg-emerald-100 text-emerald-800 animate-pop';
        fb.textContent = `🎉 ถูกต้อง! "${questionWord.zh}" (${questionWord.pinyin}) = ${questionWord.th}`;
      } else {
        playTone('wrong');
        state.qzStreak = 0;
        if (!state.qzMissed.some(w => w.id === questionWord.id)) {
          state.qzMissed.push(questionWord);
        }
        if (clickedBtn) {
          clickedBtn.className = 'w-full text-left px-4 py-3.5 rounded-2xl bg-rose-500 text-white border-2 border-rose-600 font-bold text-sm sm:text-base animate-shake';
        }
        const correctAnswerLabel = state.qzDir === 'zh-th'
          ? questionWord.th
          : `${questionWord.zh} (${questionWord.pinyin})`;
        fb.className = 'rounded-2xl p-3 text-sm font-semibold text-center bg-rose-100 text-rose-800 animate-pop';
        fb.textContent = isTimeout
          ? `⏰ หมดเวลา! คำตอบที่ถูกคือ "${correctAnswerLabel}"`
          : `❌ ยังไม่ถูกนะ คำตอบคือ "${correctAnswerLabel}"`;
      }

      const streakBadge = document.getElementById('qz-streak-badge');
      if (state.qzStreak >= 2) {
        streakBadge.classList.remove('hidden');
        document.getElementById('qz-streak').textContent = state.qzStreak;
      } else {
        streakBadge.classList.add('hidden');
      }

      setTimeout(() => {
        state.qzIdx++;
        if (state.qzIdx < state.qzQuestions.length) {
          renderQuizQuestion();
        } else {
          showQuizSummary();
        }
      }, 1350);
    }

    function showQuizSummary() {
      document.getElementById('qz-play-area').classList.add('hidden');
      document.getElementById('qz-timer-wrap').classList.add('hidden');
      const summary = document.getElementById('qz-summary');
      summary.classList.remove('hidden');

      const earnedXP = state.qzScore * 10 + state.qzMaxStreak * 5;
      addXP(earnedXP);

      document.getElementById('qz-res-score').textContent = `${state.qzScore}/${state.qzQuestions.length}`;
      document.getElementById('qz-res-combo').textContent = state.qzMaxStreak;
      document.getElementById('qz-res-xp').textContent = `+${earnedXP}`;

      const missedWrap = document.getElementById('qz-missed-wrap');
      const missedList = document.getElementById('qz-missed-list');
      missedList.innerHTML = '';

      if (state.qzMissed.length > 0) {
        missedWrap.classList.remove('hidden');
        state.qzMissed.forEach(w => {
          const isStar = state.starred.includes(w.id);
          const row = document.createElement('div');
          row.className = 'flex items-center justify-between bg-rose-50/70 px-3 py-2 rounded-xl border border-rose-200 text-xs sm:text-sm';
          row.innerHTML = `
            <div>
              <span class="hanzi-font font-bold text-slate-800 mr-1.5">${w.zh}</span>
              <span class="text-indigo-600 mr-1.5">(${w.pinyin})</span>
              <span class="text-slate-700 font-medium">→ ${w.th}</span>
            </div>
            <button class="star-miss-btn px-2.5 py-1 rounded-full bg-white border border-amber-300 text-xs font-medium hover:bg-amber-50 shrink-0">
              ${isStar ? '⭐ ติดดาวแล้ว' : '☆ ติดดาว'}
            </button>
          `;
          row.querySelector('.star-miss-btn').onclick = (e) => {
            toggleStarById(w.id);
            const nowStar = state.starred.includes(w.id);
            e.target.textContent = nowStar ? '⭐ ติดดาวแล้ว' : '☆ ติดดาว';
          };
          missedList.appendChild(row);
        });
      } else {
        missedWrap.classList.add('hidden');
      }
    }

    document.getElementById('qz-star-all-missed').addEventListener('click', () => {
      state.qzMissed.forEach(w => {
        if (!state.starred.includes(w.id)) state.starred.push(w.id);
      });
      saveProgress();
      document.querySelectorAll('.star-miss-btn').forEach(b => b.textContent = '⭐ ติดดาวแล้ว');
    });

    document.getElementById('qz-dir-zh-th').addEventListener('click', () => {
      state.qzDir = 'zh-th';
      document.getElementById('qz-dir-zh-th').className = 'px-3 py-1 rounded-full bg-indigo-600 text-white shadow-xs transition';
      document.getElementById('qz-dir-th-zh').className = 'px-3 py-1 rounded-full text-slate-600 hover:text-slate-900 transition';
      if (!state.qzAnswered) renderQuizQuestion();
    });

    document.getElementById('qz-dir-th-zh').addEventListener('click', () => {
      state.qzDir = 'th-zh';
      document.getElementById('qz-dir-th-zh').className = 'px-3 py-1 rounded-full bg-indigo-600 text-white shadow-xs transition';
      document.getElementById('qz-dir-zh-th').className = 'px-3 py-1 rounded-full text-slate-600 hover:text-slate-900 transition';
      if (!state.qzAnswered) renderQuizQuestion();
    });

    document.querySelectorAll('.qz-len-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        state.qzLen = btn.dataset.len;
        document.querySelectorAll('.qz-len-btn').forEach(b => {
          b.className = b.dataset.len === state.qzLen
            ? 'qz-len-btn px-2.5 py-1 rounded-full bg-violet-600 text-white font-semibold'
            : 'qz-len-btn px-2.5 py-1 rounded-full bg-slate-100 text-slate-600 hover:bg-slate-200 font-medium';
        });
        startQuiz();
      });
    });

    document.getElementById('qz-show-pinyin').addEventListener('change', () => {
      if (!state.qzAnswered) renderQuizQuestion();
    });
    document.getElementById('qz-timed-mode').addEventListener('change', () => {
      if (!state.qzAnswered) renderQuizQuestion();
    });

    // ==================== MODE 3: SPEED MATCHING ====================
    function initMatchingGame() {
      clearInterval(state.mtTimerInterval);
      const pool = getFilteredWords();
      if (!pool.length) return;

      document.getElementById('mt-win-banner').classList.add('hidden');
      const pairCount = Math.min(6, pool.length);
      const chosen = [...pool].sort(() => Math.random() - 0.5).slice(0, pairCount);

      let tiles = [];
      chosen.forEach(w => {
        tiles.push({ pairId: w.id, type: 'zh', text: w.zh, sub: w.pinyin });
        tiles.push({ pairId: w.id, type: 'th', text: w.th, sub: '' });
      });

      state.mtTiles = tiles.sort(() => Math.random() - 0.5);
      state.mtSelected = [];
      state.mtMatchedIds = new Set();
      state.mtMistakes = 0;
      state.mtStartTime = Date.now();

      document.getElementById('mt-mistakes').textContent = '0';
      document.getElementById('mt-timer').textContent = '0.0';

      state.mtTimerInterval = setInterval(() => {
        const elapsed = ((Date.now() - state.mtStartTime) / 1000).toFixed(1);
        document.getElementById('mt-timer').textContent = elapsed;
      }, 100);

      renderMatchingGrid();
    }

    function renderMatchingGrid() {
      const grid = document.getElementById('mt-grid');
      grid.innerHTML = '';

      state.mtTiles.forEach((tile, index) => {
        const isMatched = state.mtMatchedIds.has(tile.pairId);
        const isSelected = state.mtSelected.includes(index);

        const btn = document.createElement('button');
        btn.disabled = isMatched;
        btn.className = `min-h-[90px] sm:min-h-[106px] p-2.5 rounded-2xl border-2 flex flex-col items-center justify-center text-center transition-all select-none ${
          isMatched
            ? 'bg-emerald-100/80 border-emerald-400 text-emerald-700 opacity-45 scale-95'
            : isSelected
            ? 'bg-indigo-600 border-indigo-700 text-white shadow-lg scale-105'
            : 'bg-white hover:bg-indigo-50/60 border-indigo-100 text-slate-800 shadow-sm active:scale-95'
        }`;

        if (tile.type === 'zh') {
          btn.innerHTML = `
            <span class="hanzi-font text-lg sm:text-xl font-bold leading-tight">${tile.text}</span>
            <span class="text-[11px] mt-1 ${isSelected ? 'text-indigo-200' : 'text-indigo-500'}">${tile.sub}</span>
          `;
        } else {
          btn.innerHTML = `
            <span class="text-xs sm:text-sm font-semibold leading-snug">${tile.text}</span>
          `;
        }

        btn.onclick = () => handleTileClick(index);
        grid.appendChild(btn);
      });
    }

    function handleTileClick(index) {
      if (state.mtSelected.length >= 2 || state.mtSelected.includes(index)) return;
      const tile = state.mtTiles[index];
      if (tile.type === 'zh') speakChinese(tile.text);

      state.mtSelected.push(index);
      renderMatchingGrid();

      if (state.mtSelected.length === 2) {
        const [i1, i2] = state.mtSelected;
        const t1 = state.mtTiles[i1];
        const t2 = state.mtTiles[i2];

        if (t1.pairId === t2.pairId && t1.type !== t2.type) {
          playTone('correct');
          const zhTile = t1.type === 'zh' ? t1 : t2;
          speakChinese(zhTile.text);
          state.mtMatchedIds.add(t1.pairId);
          state.mtSelected = [];
          renderMatchingGrid();

          if (state.mtMatchedIds.size === state.mtTiles.length / 2) {
            clearInterval(state.mtTimerInterval);
            const finalTime = document.getElementById('mt-timer').textContent;
            document.getElementById('mt-final-time').textContent = finalTime;
            document.getElementById('mt-final-mistakes').textContent = state.mtMistakes;
            document.getElementById('mt-win-banner').classList.remove('hidden');
            addXP(30);
          }
        } else {
          state.mtMistakes++;
          document.getElementById('mt-mistakes').textContent = state.mtMistakes;
          playTone('wrong');
          setTimeout(() => {
            state.mtSelected = [];
            renderMatchingGrid();
          }, 550);
        }
      }
    }

    // ==================== MODE 4: DICTIONARY ====================
    function stripPinyinTones(str) {
      return str.normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase();
    }

    function renderWordList() {
      const container = document.getElementById('wl-container');
      const rawQuery = document.getElementById('wl-search').value.trim().toLowerCase();
      const plainQuery = stripPinyinTones(rawQuery);
      const onlyEx = document.getElementById('wl-only-examples').checked;

      document.getElementById('wl-clear-search').classList.toggle('hidden', !rawQuery);

      let words = getFilteredWords();
      if (onlyEx) {
        words = words.filter(w => w.exZh && w.exZh.trim() !== '');
      }
      if (rawQuery) {
        words = words.filter(w =>
          w.zh.toLowerCase().includes(rawQuery) ||
          w.pinyin.toLowerCase().includes(rawQuery) ||
          stripPinyinTones(w.pinyin).includes(plainQuery) ||
          w.th.toLowerCase().includes(rawQuery)
        );
      }

      document.getElementById('wl-count').textContent = words.length;
      container.innerHTML = '';

      if (words.length === 0) {
        container.innerHTML = `<div class="bg-white rounded-2xl text-center py-10 text-slate-400 text-sm border border-slate-100">ไม่พบคำศัพท์ที่ตรงกับเงื่อนไขการค้นหา</div>`;
        return;
      }

      words.forEach(w => {
        const isStarred = state.starred.includes(w.id);
        const card = document.createElement('div');
        card.className = 'bg-white rounded-2xl p-4 shadow-sm border border-indigo-100/80 hover:border-indigo-300 transition space-y-2';
        card.innerHTML = `
          <div class="flex items-start justify-between gap-2">
            <div>
              <div class="flex flex-wrap items-baseline gap-2">
                <span class="text-xs font-bold text-slate-400">#${w.id}</span>
                <span class="hanzi-font text-2xl font-bold text-slate-800">${w.zh}</span>
                <span class="text-sm font-medium text-indigo-600">${w.pinyin}</span>
                <span class="text-[11px] font-bold px-2 py-0.5 rounded-full bg-violet-100 text-violet-700">${w.pos}</span>
                <span class="text-[11px] px-2 py-0.5 rounded-full bg-amber-50 text-amber-800 border border-amber-200">หน้า ${w.page}</span>
              </div>
              <div class="text-base font-semibold text-amber-800 mt-1">${w.th}</div>
            </div>

            <div class="flex items-center gap-1.5 shrink-0">
              <button class="wl-star w-9 h-9 rounded-full border border-amber-200 flex items-center justify-center text-base transition ${isStarred ? 'bg-amber-200' : 'bg-amber-50 hover:bg-amber-100'}" title="ติดดาว">
                ${isStarred ? '⭐' : '☆'}
              </button>
              <button class="wl-speak w-9 h-9 rounded-full bg-indigo-50 hover:bg-indigo-100 text-indigo-700 flex items-center justify-center text-base transition" title="ฟังเสียงไต้หวัน">
                🔊
              </button>
            </div>
          </div>
          ${w.exZh ? `
            <div class="bg-slate-50 rounded-xl p-2.5 text-xs sm:text-sm border border-slate-100 flex items-start justify-between gap-2">
              <div>
                <div class="hanzi-font font-medium text-slate-800">${w.exZh}</div>
                <div class="text-slate-500 mt-0.5">${w.exTh}</div>
              </div>
              <button class="wl-speak-ex shrink-0 px-2.5 py-1 rounded-lg bg-white border border-slate-200 text-xs text-indigo-600 hover:bg-indigo-50 font-medium">
                🔊 ประโยค
              </button>
            </div>
          ` : ''}
        `;

        card.querySelector('.wl-speak').onclick = () => speakChinese(w.zh);
        if (w.exZh) {
          card.querySelector('.wl-speak-ex').onclick = () => speakChinese(w.exZh);
        }
        card.querySelector('.wl-star').onclick = () => {
          toggleStarById(w.id);
          renderWordList();
        };

        container.appendChild(card);
      });
    }

    document.getElementById('wl-search').addEventListener('input', renderWordList);
    document.getElementById('wl-only-examples').addEventListener('change', renderWordList);
    document.getElementById('wl-clear-search').addEventListener('click', () => {
      document.getElementById('wl-search').value = '';
      renderWordList();
    });

    // ==================== RESET MODAL & INITIALIZATION ====================
    document.getElementById('btn-reset-progress').addEventListener('click', () => {
      document.getElementById('reset-modal').classList.remove('hidden');
    });
    document.getElementById('cancel-reset-btn').addEventListener('click', () => {
      document.getElementById('reset-modal').classList.add('hidden');
    });
    document.getElementById('confirm-reset-btn').addEventListener('click', () => {
      state.starred = [];
      state.mastered = [];
      state.xp = 0;
      state.bestCombo = 0;
      saveProgress();
      document.getElementById('reset-modal').classList.add('hidden');
      refreshCurrentView();
    });

    // ==================== EXPORT & SHARE HANDLERS ====================
    function showExportToast(text) {
      const msg = document.getElementById('export-status-msg');
      msg.textContent = text;
      msg.classList.remove('hidden');
    }

    function getCleanSelfHTML() {
      const clone = document.documentElement.cloneNode(true);
      const modal = clone.querySelector('#export-modal');
      if (modal) modal.classList.add('hidden');
      const status = clone.querySelector('#export-status-msg');
      if (status) status.classList.add('hidden');
      return '<!DOCTYPE html>\n' + clone.outerHTML;
    }

    function triggerFileDownload(blob, filename) {
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(() => URL.revokeObjectURL(url), 1500);
    }

    document.getElementById('btn-open-export').addEventListener('click', () => {
      document.getElementById('export-status-msg').classList.add('hidden');
      document.getElementById('export-modal').classList.remove('hidden');
    });

    document.getElementById('close-export-btn').addEventListener('click', () => {
      document.getElementById('export-modal').classList.add('hidden');
    });

    document.getElementById('btn-export-html').addEventListener('click', () => {
      try {
        const htmlContent = getCleanSelfHTML();
        const blob = new Blob([htmlContent], { type: 'text/html;charset=utf-8' });
        triggerFileDownload(blob, 'TOCFL-335-Vocab-Game.html');
        showExportToast('✅ เริ่มดาวน์โหลดไฟล์ TOCFL-335-Vocab-Game.html แล้ว! เปิดใน Safari ได้เลย');
      } catch (e) {
        showExportToast('⚠️ เบราว์เซอร์บล็อกการดาวน์โหลด กรุณากดปุ่ม "คัดลอกโค้ดแอปทั้งหมด" ด้านล่างแทนครับ');
      }
    });

    document.getElementById('btn-export-csv').addEventListener('click', () => {
      try {
        const headers = ['ID', 'Page', 'Chinese', 'Pinyin', 'POS', 'Thai', 'Example_ZH', 'Example_TH'];
        const rows = VOCAB_DATA.map(w => [
          w.id,
          w.page,
          `"${(w.zh || '').replace(/"/g, '""')}"`,
          `"${(w.pinyin || '').replace(/"/g, '""')}"`,
          `"${(w.pos || '').replace(/"/g, '""')}"`,
          `"${(w.th || '').replace(/"/g, '""')}"`,
          `"${(w.exZh || '').replace(/"/g, '""')}"`,
          `"${(w.exTh || '').replace(/"/g, '""')}"`
        ].join(','));
        const csvString = '\uFEFF' + [headers.join(','), ...rows].join('\n');
        const blob = new Blob([csvString], { type: 'text/csv;charset=utf-8' });
        triggerFileDownload(blob, 'TOCFL-335-Vocab-List.csv');
        showExportToast('✅ ดาวน์โหลดตารางคำศัพท์ TOCFL-335-Vocab-List.csv เรียบร้อยแล้ว!');
      } catch (e) {
        showExportToast('⚠️ ไม่สามารถดาวน์โหลด CSV ได้ในหน้าต่างนี้');
      }
    });

    document.getElementById('btn-copy-html').addEventListener('click', () => {
      const htmlContent = getCleanSelfHTML();
      const buffer = document.getElementById('hidden-copy-buffer');
      buffer.value = htmlContent;
      buffer.classList.remove('sr-only');
      buffer.select();
      buffer.setSelectionRange(0, buffer.value.length);
      try {
        document.execCommand('copy');
        showExportToast('✅ คัดลอกโค้ดแอปทั้งหมดลงคลิปบอร์ดแล้ว! นำไปวางบันทึกเป็นไฟล์ .html ได้เลย');
      } catch (err) {
        showExportToast('⚠️ คัดลอกอัตโนมัติไม่สำเร็จ กรุณากดคัดลอกจากแถบ Code ด้านขวาบนแทนครับ');
      }
      buffer.classList.add('sr-only');
    });

    document.querySelectorAll('.tab-btn').forEach(btn => {
      btn.addEventListener('click', () => setTab(btn.dataset.tab));
    });

    updateStatsUI();
    renderPageFilters();
    refreshCurrentView();
  </script>
</body>
</html>
