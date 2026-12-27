# tin-hoc-10-hk1
```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ôn tập cuối học kì I - Môn Tin học 10 | Trường THPT Định Quán</title>
  <!-- Tải Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Font Inter hỗ trợ tiếng Việt đẹp -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            navy: {
              DEFAULT: '#1B365D',
              dark: '#122542',
              light: '#274C82',
            },
            tealaccent: {
              DEFAULT: '#0D9488',
              light: '#14B8A6',
              soft: '#CCFBF1',
            }
          }
        }
      }
    }
  </script>
  <style>
    /* Hiệu ứng chuyển động mượt mà */
    .fade-in {
      animation: fadeIn 0.25s ease-out forwards;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    /* Tùy chỉnh thanh cuộn cho bảng câu hỏi */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col font-sans antialiased">

  <!-- HEADER CHÍNH -->
  <header class="bg-navy text-white shadow-md sticky top-0 z-30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 cursor-pointer" onclick="confirmGoHome()">
        <div class="w-10 h-10 rounded-xl bg-tealaccent flex items-center justify-center shadow-inner shrink-0">
          <!-- Icon máy tính / Tin học SVG -->
          <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
          </svg>
        </div>
        <div class="leading-tight">
          <h1 class="font-bold text-sm sm:text-base md:text-lg tracking-tight">Tin học 10 - THPT Định Quán</h1>
          <p class="text-xs text-teal-200 font-medium">Ôn tập cuối học kì I • Năm học 2026–2027</p>
        </div>
      </div>

      <!-- Thông tin nhanh khi đang làm bài -->
      <div id="header-quiz-stats" class="hidden flex items-center gap-2 sm:gap-3">
        <div class="bg-navy-dark/80 border border-white/15 px-3 py-1.5 rounded-xl flex items-center gap-2 text-xs sm:text-sm font-semibold">
          <svg class="w-4 h-4 text-teal-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
          <span id="timer-display">00:00</span>
        </div>
        <button onclick="openMobilePalette()" class="lg:hidden bg-tealaccent hover:bg-teal-600 text-white px-3 py-1.5 rounded-xl text-xs font-semibold transition flex items-center gap-1.5">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
          Câu hỏi
        </button>
      </div>
    </div>
  </header>

  <!-- NỘI DUNG CHÍNH -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8">

    <!-- ================= MÀN HÌNH 1: TRANG CHỦ ================= -->
    <section id="view-home" class="fade-in max-w-4xl mx-auto">
      <div class="bg-white rounded-3xl shadow-sm border border-slate-200 overflow-hidden mb-6">
        <div class="bg-gradient-to-br from-navy via-navy-light to-tealaccent p-6 sm:p-10 text-white relative overflow-hidden">
          <div class="relative z-10 max-w-2xl">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-white/15 backdrop-blur text-xs font-semibold text-teal-100 mb-4">
              <span class="w-2 h-2 rounded-full bg-teal-300"></span>
              Hệ thống luyện thi tương tác • 100% bám sát đề cương
            </span>
            <h2 class="text-2xl sm:text-3xl md:text-4xl font-extrabold leading-tight mb-3">
              Ôn tập cuối học kì I - Môn Tin học 10 | Trường THPT Định Quán
            </h2>
            <p class="text-slate-100/90 text-sm sm:text-base">
              Luyện tập nhanh, chấm điểm tự động theo thang điểm 10, hỗ trợ chế độ xem đáp án ngay hoặc thi thử như thật.
            </p>
          </div>
          <!-- Họa tiết nền -->
          <div class="absolute -right-12 -bottom-12 w-56 h-56 rounded-full bg-white/10 blur-2xl pointer-events-none"></div>
          <div class="absolute right-10 top-6 w-24 h-24 rounded-full bg-teal-300/20 blur-xl pointer-events-none"></div>
        </div>

        <div class="p-6 sm:p-8">
          <h3 class="text-base sm:text-lg font-bold text-navy mb-4 flex items-center gap-2">
            <span class="w-1.5 h-6 bg-tealaccent rounded-full"></span>
            1. Chọn phần thi muốn ôn tập
          </h3>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-8">
            <!-- Lựa chọn: Toàn bộ đề -->
            <button type="button" onclick="selectScope('all')" id="scope-all"
              class="scope-card text-left p-5 rounded-2xl border-2 border-navy bg-navy/5 transition-all hover:shadow-md focus:outline-none">
              <div class="flex items-center justify-between mb-3">
                <div class="w-10 h-10 rounded-xl bg-navy text-white flex items-center justify-center font-bold">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2" />
                  </svg>
                </div>
                <span class="scope-badge px-2.5 py-0.5 rounded-full text-xs font-bold bg-navy text-white">Đã chọn</span>
              </div>
              <h4 class="font-bold text-navy text-base mb-1">Toàn bộ đề</h4>
              <p class="text-xs text-slate-500">30 câu trắc nghiệm + 9 câu Đúng/Sai</p>
            </button>

            <!-- Lựa chọn: Phần I -->
            <button type="button" onclick="selectScope('part1')" id="scope-part1"
              class="scope-card text-left p-5 rounded-2xl border-2 border-slate-200 bg-white transition-all hover:border-tealaccent hover:shadow-md focus:outline-none">
              <div class="flex items-center justify-between mb-3">
                <div class="w-10 h-10 rounded-xl bg-teal-50 text-tealaccent flex items-center justify-center font-bold">
                  I
                </div>
                <span class="scope-badge hidden px-2.5 py-0.5 rounded-full text-xs font-bold bg-navy text-white">Đã chọn</span>
              </div>
              <h4 class="font-bold text-slate-800 text-base mb-1">Chỉ Phần I</h4>
              <p class="text-xs text-slate-500">30 câu trắc nghiệm nhiều lựa chọn</p>
            </button>

            <!-- Lựa chọn: Phần II -->
            <button type="button" onclick="selectScope('part2')" id="scope-part2"
              class="scope-card text-left p-5 rounded-2xl border-2 border-slate-200 bg-white transition-all hover:border-tealaccent hover:shadow-md focus:outline-none">
              <div class="flex items-center justify-between mb-3">
                <div class="w-10 h-10 rounded-xl bg-teal-50 text-tealaccent flex items-center justify-center font-bold">
                  II
                </div>
                <span class="scope-badge hidden px-2.5 py-0.5 rounded-full text-xs font-bold bg-navy text-white">Đã chọn</span>
              </div>
              <h4 class="font-bold text-slate-800 text-base mb-1">Chỉ Phần II</h4>
              <p class="text-xs text-slate-500">9 câu Đúng / Sai (mỗi câu 4 ý a, b, c, d)</p>
            </button>
          </div>

          <h3 class="text-base sm:text-lg font-bold text-navy mb-4 flex items-center gap-2">
            <span class="w-1.5 h-6 bg-tealaccent rounded-full"></span>
            2. Tùy chọn chế độ làm bài
          </h3>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-8">
            <!-- Chế độ luyện tập / thi thử -->
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200">
              <p class="text-sm font-semibold text-navy mb-3">Chế độ chấm điểm</p>
              <div class="flex flex-col gap-2">
                <label class="flex items-center gap-3 p-2.5 rounded-xl bg-white border border-slate-200 cursor-pointer hover:border-tealaccent transition">
                  <input type="radio" name="quizMode" value="practice" checked class="w-4 h-4 text-tealaccent accent-tealaccent" />
                  <div>
                    <div class="text-sm font-semibold text-slate-800">Chế độ luyện tập</div>
                    <div class="text-xs text-slate-500">Chấm và hiện đáp án đúng ngay từng câu</div>
                  </div>
                </label>
                <label class="flex items-center gap-3 p-2.5 rounded-xl bg-white border border-slate-200 cursor-pointer hover:border-tealaccent transition">
                  <input type="radio" name="quizMode" value="exam" class="w-4 h-4 text-tealaccent accent-tealaccent" />
                  <div>
                    <div class="text-sm font-semibold text-slate-800">Chế độ thi thử</div>
                    <div class="text-xs text-slate-500">Làm hết bài và nộp bài mới chấm điểm</div>
                  </div>
                </label>
              </div>
            </div>

            <!-- Tùy chọn xáo trộn -->
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 flex flex-col justify-between">
              <div>
                <p class="text-sm font-semibold text-navy mb-3">Sắp xếp câu hỏi</p>
                <label class="flex items-center justify-between gap-3 p-3 rounded-xl bg-white border border-slate-200 cursor-pointer hover:border-tealaccent transition">
                  <div>
                    <div class="text-sm font-semibold text-slate-800">Xáo trộn câu hỏi</div>
                    <div class="text-xs text-slate-500">Đảo thứ tự câu hỏi trong mỗi phần</div>
                  </div>
                  <input type="checkbox" id="opt-shuffle" class="w-5 h-5 accent-tealaccent rounded cursor-pointer" />
                </label>
              </div>
              <div class="mt-4 p-3 rounded-xl bg-teal-50/70 border border-teal-200/70 text-xs text-teal-900">
                <strong>Mẹo:</strong> Phần II tính điểm chuẩn theo quy tắc mới (1 ý đúng: 0.1đ • 2 ý: 0.25đ • 3 ý: 0.5đ • 4 ý: 1.0đ) hoặc quy đổi về thang điểm 10.
              </div>
            </div>
          </div>

          <button onclick="startQuiz()"
            class="w-full py-4 rounded-2xl bg-navy hover:bg-navy-light active:scale-[0.99] text-white font-bold text-base sm:text-lg shadow-lg shadow-navy/20 transition flex items-center justify-center gap-2">
            <span>Bắt đầu làm bài ngay</span>
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" />
            </svg>
          </button>
        </div>
      </div>
    </section>

    <!-- ================= MÀN HÌNH 2: LÀM BÀI ================= -->
    <section id="view-quiz" class="hidden fade-in">
      <!-- Thanh tiến độ -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 mb-5">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-2 text-xs sm:text-sm">
          <div class="font-semibold text-navy flex items-center gap-2">
            <span id="mode-badge" class="px-2.5 py-0.5 rounded-full bg-teal-50 text-tealaccent border border-teal-200 font-bold text-xs">Luyện tập</span>
            <span id="progress-text">Đã làm: 0 / 39 câu</span>
          </div>
          <div class="text-slate-500 font-medium" id="progress-percent">0%</div>
        </div>
        <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
          <div id="progress-bar" class="h-full bg-gradient-to-r from-navy to-tealaccent rounded-full transition-all duration-300" style="width: 0%"></div>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- Cột trái: Thẻ câu hỏi hiện tại -->
        <div class="lg:col-span-8 xl:col-span-9">
          <div id="question-container" class="bg-white rounded-3xl shadow-sm border border-slate-200 p-5 sm:p-8 fade-in">
            <!-- Nội dung câu hỏi sẽ được render bằng JS -->
          </div>

          <!-- Điều hướng trước / sau -->
          <div class="mt-5 flex items-center justify-between gap-3">
            <button onclick="prevQuestion()" id="btn-prev"
              class="px-5 py-3 rounded-2xl bg-white border border-slate-200 text-slate-700 hover:bg-slate-50 font-semibold text-sm transition flex items-center gap-2 disabled:opacity-40 disabled:cursor-not-allowed">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
              </svg>
              Câu trước
            </button>

            <button onclick="confirmSubmit()" id="btn-submit-inline"
              class="hidden sm:inline-flex px-5 py-3 rounded-2xl bg-tealaccent hover:bg-teal-600 text-white font-bold text-sm shadow-sm transition items-center gap-2">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
              </svg>
              Nộp bài / Xem kết quả
            </button>

            <button onclick="nextQuestion()" id="btn-next"
              class="px-5 py-3 rounded-2xl bg-navy hover:bg-navy-light text-white font-semibold text-sm transition flex items-center gap-2 disabled:opacity-40 disabled:cursor-not-allowed">
              Câu tiếp theo
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
              </svg>
            </button>
          </div>
        </div>

        <!-- Cột phải: Bảng điều hướng câu hỏi (Desktop) -->
        <aside class="hidden lg:block lg:col-span-4 xl:col-span-3 sticky top-20">
          <div class="bg-white rounded-3xl shadow-sm border border-slate-200 p-5">
            <h3 class="font-bold text-navy text-sm mb-3 flex items-center justify-between">
              <span>Bảng câu hỏi</span>
              <span class="text-xs font-medium text-slate-400" id="palette-count">0/0</span>
            </h3>
            <div id="palette-desktop" class="space-y-4 max-h-[55vh] overflow-y-auto pr-1"></div>

            <!-- Chú thích màu -->
            <div class="mt-4 pt-4 border-t border-slate-100 grid grid-cols-2 gap-2 text-xs text-slate-600">
              <div class="flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-slate-100 border border-slate-300"></span> Chưa làm</div>
              <div class="flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-navy"></span> Đã làm</div>
              <div class="flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-emerald-500"></span> Đúng</div>
              <div class="flex items-center gap-1.5"><span class="w-3 h-3 rounded bg-rose-500"></span> Sai</div>
            </div>

            <div class="mt-4 flex flex-col gap-2">
              <button onclick="confirmSubmit()" class="w-full py-3 rounded-xl bg-tealaccent hover:bg-teal-600 text-white font-bold text-sm shadow-sm transition">
                Nộp bài / Xem kết quả
              </button>
              <button onclick="confirmRestart()" class="w-full py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm transition">
                Làm lại
              </button>
            </div>
          </div>
        </aside>
      </div>
    </section>

    <!-- ================= MÀN HÌNH 3: KẾT QUẢ ================= -->
    <section id="view-result" class="hidden fade-in max-w-5xl mx-auto">
      <div class="bg-white rounded-3xl shadow-sm border border-slate-200 overflow-hidden mb-6">
        <div class="bg-gradient-to-r from-navy to-tealaccent p-6 sm:p-8 text-white text-center">
          <p class="text-teal-100 text-sm font-semibold uppercase tracking-wider mb-2">Kết quả bài làm của bạn</p>
          <div class="text-5xl sm:text-6xl font-extrabold mb-2">
            <span id="res-score">0.0</span><span class="text-2xl sm:text-3xl text-teal-200 font-bold"> / 10</span>
          </div>
          <p id="res-message" class="text-base sm:text-lg font-medium text-white/95">Hoàn thành tốt! Hãy tiếp tục phát huy.</p>
        </div>

        <div class="p-6 sm:p-8">
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 sm:gap-4 mb-6">
            <div class="p-4 rounded-2xl bg-emerald-50 border border-emerald-200 text-center">
              <div class="text-2xl font-extrabold text-emerald-700" id="res-correct">0</div>
              <div class="text-xs font-semibold text-emerald-800 mt-0.5">Câu / ý đúng</div>
            </div>
            <div class="p-4 rounded-2xl bg-rose-50 border border-rose-200 text-center">
              <div class="text-2xl font-extrabold text-rose-700" id="res-wrong">0</div>
              <div class="text-xs font-semibold text-rose-800 mt-0.5">Câu / ý sai</div>
            </div>
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 text-center">
              <div class="text-2xl font-extrabold text-slate-700" id="res-unanswered">0</div>
              <div class="text-xs font-semibold text-slate-600 mt-0.5">Chưa trả lời</div>
            </div>
            <div class="p-4 rounded-2xl bg-navy/5 border border-navy/15 text-center">
              <div class="text-2xl font-extrabold text-navy" id="res-time">00:00</div>
              <div class="text-xs font-semibold text-navy mt-0.5">Thời gian</div>
            </div>
          </div>

          <div class="flex flex-wrap items-center justify-center gap-3">
            <button onclick="scrollToReview('all')" class="px-6 py-3 rounded-2xl bg-navy hover:bg-navy-light text-white font-bold text-sm transition">
              Xem lại chi tiết bài làm
            </button>
            <button onclick="scrollToReview('wrong')" class="px-6 py-3 rounded-2xl bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 font-bold text-sm transition">
              Chỉ xem câu làm sai
            </button>
            <button onclick="goHome()" class="px-6 py-3 rounded-2xl bg-tealaccent hover:bg-teal-600 text-white font-bold text-sm transition">
              Làm lại từ đầu
            </button>
          </div>
        </div>
      </div>

      <!-- Khu vực xem lại chi tiết -->
      <div id="review-section" class="bg-white rounded-3xl shadow-sm border border-slate-200 p-5 sm:p-8">
        <div class="flex flex-wrap items-center justify-between gap-3 mb-6 pb-4 border-b border-slate-10
