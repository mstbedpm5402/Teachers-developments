<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Unit Four: Teacher Professional Learning, Coaching, and Collaboration | LMS Player</title>
  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Inter Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              50: '#eff6ff',
              100: '#dbeafe',
              200: '#bfdbfe',
              500: '#3b82f6',
              600: '#2563eb',
              700: '#1d4ed8',
              800: '#1e40af',
              900: '#1e3a8a',
            }
          }
        }
      }
    }
  </script>
  <style>
    /* Custom scrollbar for clean LMS feel */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
    @media print {
      #sidebar, #topbar, #bottom-nav, .no-print {
        display: none !important;
      }
      #main-scroll {
        overflow: visible !important;
        height: auto !important;
      }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased selection:bg-brand-100 selection:text-brand-900">

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <!-- ===================================================================== -->
  <!-- AUTHENTICATION GATE: LEARNER REGISTRATION & LOGIN (LEARNER / ADMIN)   -->
  <!-- ===================================================================== -->
  <div id="auth-gate" class="min-h-screen bg-gradient-to-br from-slate-900 via-slate-800 to-brand-950 flex flex-col justify-center py-8 px-4 sm:px-6 lg:px-8">
    <div class="max-w-4xl w-full mx-auto grid grid-cols-1 lg:grid-cols-12 bg-white rounded-3xl shadow-2xl overflow-hidden border border-slate-200/80">
      
      <!-- Left Course Branding & Access Info Panel -->
      <div class="lg:col-span-5 bg-gradient-to-br from-slate-900 via-brand-900 to-indigo-950 text-white p-7 sm:p-8 flex flex-col justify-between">
        <div>
          <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold bg-emerald-500/20 text-emerald-200 border border-emerald-400/30">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
            LMS Enrollment & Access Gate
          </span>
          <p class="mt-4 text-xs font-bold uppercase tracking-wider text-brand-200">Instructional Leadership in the 21st Century</p>
          <h1 class="mt-1.5 text-2xl font-extrabold leading-tight">Unit Four: Teacher Professional Learning, Coaching, and Collaboration</h1>
          <p class="mt-3 text-xs sm:text-sm text-slate-300 leading-relaxed">
            Complete A–Z Online Module (5–7 hours • 100 Marks). Register as an educational leader or educator to request enrollment approval via Email or WhatsApp.
          </p>

          <div class="mt-6 space-y-3 text-xs">
            <div class="flex items-start gap-2.5 p-3 rounded-2xl bg-white/5 border border-white/10">
              <span class="w-5 h-5 rounded-full bg-brand-500/30 text-brand-200 font-bold flex items-center justify-center shrink-0">1</span>
              <span><strong>Register:</strong> Submit your role, school, Email, and WhatsApp phone number.</span>
            </div>
            <div class="flex items-start gap-2.5 p-3 rounded-2xl bg-white/5 border border-white/10">
              <span class="w-5 h-5 rounded-full bg-emerald-500/30 text-emerald-200 font-bold flex items-center justify-center shrink-0">2</span>
              <span><strong>Admin Approval:</strong> Receive official confirmation via Email or WhatsApp from the Course Administrator.</span>
            </div>
            <div class="flex items-start gap-2.5 p-3 rounded-2xl bg-white/5 border border-white/10">
              <span class="w-5 h-5 rounded-full bg-indigo-500/30 text-indigo-200 font-bold flex items-center justify-center shrink-0">3</span>
              <span><strong>Learn & Certify:</strong> Access Lessons 4.1–4.10, interactive labs, case studies, 100-mark assessments, and your Certificate.</span>
            </div>
          </div>
        </div>

        <div class="mt-6 pt-4 border-t border-white/10 text-[11px] text-slate-400 flex items-center justify-between">
          <span>Target: Principals, Coaches & Teachers</span>
          <span>Sections A–Z</span>
        </div>
      </div>

      <!-- Right Auth Forms Panel -->
      <div class="lg:col-span-7 p-6 sm:p-8 flex flex-col justify-center">
        <!-- Auth Mode Switcher Tabs -->
        <div class="grid grid-cols-2 gap-2 p-1.5 bg-slate-100 rounded-2xl mb-6">
          <button id="tab-login-btn" onclick="switchAuthTab('login')" class="py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition bg-white text-slate-900 shadow-xs">
            Login (Learner & Admin)
          </button>
          <button id="tab-register-btn" onclick="switchAuthTab('register')" class="py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition text-slate-600 hover:text-slate-900">
            Learner Registration
          </button>
        </div>

        <!-- TAB A: LOGIN FORM -->
        <div id="auth-login-panel" class="space-y-4">
          <div>
            <h2 class="text-xl font-extrabold text-slate-900">Sign In to Unit Four</h2>
            <p class="text-xs text-slate-500 mt-0.5">Enter your approved Learner credentials or Course Admin credentials.</p>
          </div>

          <div id="login-status-banner" class="hidden"></div>

          <form onsubmit="handleLoginSubmit(event)" class="space-y-4">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Email Address</label>
              <input type="email" id="login-email" required placeholder="e.g., learner@school.edu or admin email" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Password</label>
              <input type="password" id="login-password" required placeholder="Enter password" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
            </div>
            <button type="submit" class="w-full py-3 px-4 rounded-xl bg-slate-900 text-white text-sm font-bold hover:bg-slate-800 transition shadow-sm">
              Sign In to LMS
            </button>
          </form>

          <!-- Subtle Admin Login Helper Toggle -->
          <div class="pt-3 border-t border-slate-100">
            <button type="button" onclick="toggleAdminHelper()" class="text-xs font-semibold text-brand-700 hover:text-brand-900 flex items-center gap-1.5">
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/></svg>
              Course Admin Login Helper
            </button>
            <div id="admin-helper-box" class="hidden mt-2.5 p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-xs space-y-2">
              <div class="flex items-center justify-between">
                <span class="font-bold text-slate-800">Default / Active Admin Access:</span>
                <button type="button" onclick="fillAdminDemoCredentials()" class="px-2.5 py-1 rounded-lg bg-brand-600 text-white font-semibold hover:bg-brand-700 transition">
                  Auto-Fill Admin Login
                </button>
              </div>
              <div class="text-slate-600 font-mono text-[11px]" id="admin-helper-credentials-display">
                Email: mstbedpm5402@gmail.com • Default Pass: 54025402
              </div>
              <p class="text-[11px] text-slate-500">Admin password & email can be changed anytime inside <strong>Course Admin Settings</strong>.</p>
            </div>
          </div>
        </div>

        <!-- TAB B: LEARNER REGISTRATION FORM -->
        <div id="auth-register-panel" class="hidden space-y-4">
          <div>
            <h2 class="text-xl font-extrabold text-slate-900">Learner Registration</h2>
            <p class="text-xs text-slate-500 mt-0.5">Complete your profile to request Admin Approval via Email or WhatsApp.</p>
          </div>

          <div id="register-confirmation-box" class="hidden"></div>

          <form id="learner-register-form" onsubmit="handleRegistrationSubmit(event)" class="space-y-3">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Full Name *</label>
                <input type="text" id="reg-name" required placeholder="e.g., Selamawit Tadesse" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Role / Position *</label>
                <select id="reg-role" required class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl bg-white focus:ring-2 focus:ring-brand-500 focus:outline-none">
                  <option value="Principal">Principal</option>
                  <option value="Vice-Principal">Vice-Principal</option>
                  <option value="Department Head">Department Head</option>
                  <option value="Instructional Coach">Instructional Coach</option>
                  <option value="Supervisor">Supervisor</option>
                  <option value="Mentor Teacher">Mentor Teacher</option>
                  <option value="Teacher" selected>Teacher</option>
                  <option value="Education Officer">Education Officer</option>
                </select>
              </div>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">School / Organization *</label>
              <input type="text" id="reg-school" required placeholder="e.g., Bole Secondary School / Education Office" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Email Address *</label>
                <input type="email" id="reg-email" required placeholder="you@example.com" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">WhatsApp Phone Number *</label>
                <input type="tel" id="reg-whatsapp" required placeholder="+251911223344" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
              </div>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Create Password *</label>
              <input type="password" id="reg-password" required minlength="4" placeholder="Choose a login password" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
            </div>

            <button type="submit" class="w-full py-3 px-4 rounded-xl bg-emerald-600 text-white text-sm font-bold hover:bg-emerald-700 transition shadow-sm">
              Submit Registration for Admin Approval
            </button>
          </form>

          <!-- Learner Registration Status Checker & Quick Follow-Up -->
          <div class="pt-4 border-t border-slate-100 space-y-2.5">
            <div class="flex items-center justify-between">
              <span class="text-xs font-bold text-slate-700">Already Registered? Check Enrollment Status</span>
              <span class="text-[11px] text-slate-400">Instant Lookup</span>
            </div>
            <div class="flex flex-col sm:flex-row gap-2">
              <input
                type="email"
                id="reg-status-lookup-email"
                placeholder="Enter your registered email..."
                class="flex-1 px-3 py-2 text-xs border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none"
              />
              <button
                type="button"
                onclick="checkLearnerRegistrationStatus()"
                class="px-3.5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-bold border border-slate-300 transition shrink-0"
              >
                Check Status
              </button>
            </div>
            <div id="reg-status-lookup-result" class="hidden"></div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- MAIN LMS COURSE PLAYER SHELL (SHOWN WHEN LOGGED IN)                   -->
  <!-- ===================================================================== -->
  <div id="lms-app-shell" class="hidden h-screen overflow-hidden">

    <!-- Mobile Sidebar Backdrop -->
    <div id="sidebar-backdrop" onclick="toggleSidebar(false)" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-30 hidden lg:hidden transition-opacity"></div>

    <!-- Collapsible Left Sidebar Navigation -->
    <aside id="sidebar" class="fixed lg:static inset-y-0 left-0 z-40 w-80 bg-white border-r border-slate-200 flex flex-col transform -translate-x-full lg:translate-x-0 transition-transform duration-200 ease-in-out shrink-0">
      <!-- Sidebar Header -->
      <div class="p-4 border-b border-slate-200 bg-gradient-to-br from-slate-900 to-brand-900 text-white">
        <div class="flex items-center justify-between gap-2">
          <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-brand-500/30 text-brand-100 border border-brand-400/30">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/></svg>
            UNIT FOUR • A–Z MODULE
          </span>
          <button onclick="toggleSidebar(false)" class="lg:hidden p-1.5 rounded-lg text-slate-300 hover:text-white hover:bg-white/10" aria-label="Close sidebar">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
          </button>
        </div>
        <h1 class="mt-2.5 text-sm font-bold leading-snug text-white">Instructional Leadership in the 21st Century</h1>
        <p class="mt-0.5 text-xs text-brand-200 line-clamp-1">Teacher Professional Learning, Coaching & Collaboration</p>

        <!-- Overall Progress Bar -->
        <div class="mt-3.5 pt-3 border-t border-white/10">
          <div class="flex items-center justify-between text-xs mb-1.5">
            <span class="text-brand-100 font-medium">Module Progress</span>
            <span id="sidebar-progress-text" class="font-bold text-white">0% (0/26)</span>
          </div>
          <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden">
            <div id="sidebar-progress-bar" class="h-full bg-emerald-400 rounded-full transition-all duration-300" style="width: 0%"></div>
          </div>
        </div>
      </div>

      <!-- Sidebar Search/Filter Bar -->
      <div class="p-3 border-b border-slate-200 bg-slate-50/70">
        <div class="relative">
          <svg class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/></svg>
          <input
            type="text"
            id="sidebar-search"
            oninput="filterSidebar(this.value)"
            placeholder="Filter sections (A–Z, Lesson 4.5, Quiz...)"
            class="w-full pl-9 pr-8 py-2 text-xs bg-white border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-brand-500 focus:border-brand-500 transition"
          />
          <button id="clear-search-btn" onclick="clearSidebarSearch()" class="hidden absolute right-2.5 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
          </button>
        </div>
      </div>

      <!-- Navigation List -->
      <nav id="sidebar-nav" class="flex-1 overflow-y-auto p-3 space-y-5">
        <!-- Populated dynamically by JS -->
      </nav>

      <!-- Sidebar Footer Actions -->
      <div class="p-3 border-t border-slate-200 bg-slate-50 flex flex-col gap-2">
        <button onclick="openCertificateModal()" class="w-full inline-flex items-center justify-center gap-1.5 px-3 py-2 text-xs font-bold text-white bg-emerald-600 rounded-xl hover:bg-emerald-700 transition shadow-xs">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z"/></svg>
          Course Certificate
        </button>
        <button onclick="openSummaryModal()" class="w-full inline-flex items-center justify-center gap-1.5 px-3 py-2 text-xs font-semibold text-slate-700 bg-white border border-slate-300 rounded-xl hover:bg-slate-100 transition">
          <svg class="w-3.5 h-3.5 text-brand-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
          Export / Print Portfolio
        </button>
      </div>
    </aside>

    <!-- Main Content Area -->
    <div class="flex-1 flex flex-col min-w-0 overflow-hidden">

      <!-- Top Header Bar -->
      <header id="topbar" class="h-16 bg-white border-b border-slate-200 px-4 sm:px-6 flex items-center justify-between gap-4 shrink-0 z-20">
        <div class="flex items-center gap-3 min-w-0">
          <button onclick="toggleSidebar(true)" class="lg:hidden p-2 rounded-xl text-slate-600 hover:bg-slate-100 border border-slate-200" aria-label="Open navigation">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/></svg>
          </button>
          <div class="min-w-0">
            <div class="flex items-center gap-2 text-xs text-slate-500">
              <span id="topbar-group-badge" class="font-semibold text-brand-700 bg-brand-50 px-2 py-0.5 rounded-md">Module Overview</span>
              <span>•</span>
              <span id="topbar-section-code" class="font-mono font-semibold text-slate-600">Section A</span>
            </div>
            <h2 id="topbar-title" class="text-sm sm:text-base font-bold text-slate-900 truncate">Module Cover Page</h2>
          </div>
        </div>

        <div class="flex items-center gap-2 sm:gap-3 shrink-0">
          <div class="hidden sm:flex items-center gap-2 text-xs text-slate-600 bg-slate-100 px-3 py-1.5 rounded-xl border border-slate-200">
            <svg class="w-4 h-4 text-amber-500" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            <span>5–7 hrs</span>
            <span class="text-slate-300">|</span>
            <span class="font-semibold text-slate-800">100 Marks</span>
          </div>

          <!-- Admin Panel Button (Visible only when Admin is logged in) -->
          <button id="topbar-admin-btn" onclick="openAdminView('approvals')" class="hidden inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-bold text-white bg-emerald-600 hover:bg-emerald-700 transition shadow-xs">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
            <span class="hidden sm:inline">Course Admin & Approvals</span>
            <span id="pending-count-pill" class="px-1.5 py-0.5 rounded-full text-[10px] bg-white text-emerald-800 font-extrabold">0</span>
          </button>

          <button onclick="openSummaryModal()" class="p-2 sm:px-3 sm:py-1.5 rounded-xl text-xs font-semibold text-brand-700 bg-brand-50 hover:bg-brand-100 border border-brand-200 transition flex items-center gap-1.5" title="View Progress & Export">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/></svg>
            <span class="hidden md:inline">Portfolio</span>
          </button>

          <button onclick="openCertificateModal()" class="p-2 sm:px-3 sm:py-1.5 rounded-xl text-xs font-bold text-emerald-800 bg-emerald-50 hover:bg-emerald-100 border border-emerald-300 transition flex items-center gap-1.5" title="View & Print Course Certificate">
            <svg class="w-4 h-4 text-emerald-700" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z"/></svg>
            <span class="hidden md:inline">Certificate</span>
          </button>

          <!-- Active User Badge & Sign Out -->
          <div class="hidden sm:flex flex-col items-end leading-tight px-2">
            <span id="topbar-user-name" class="text-xs font-bold text-slate-900 truncate max-w-[140px]">Learner</span>
            <span id="topbar-user-role" class="text-[10px] text-slate-500 truncate max-w-[140px]">Role</span>
          </div>

          <button onclick="handleLogout()" class="p-2 sm:px-2.5 sm:py-1.5 rounded-xl text-xs font-semibold text-slate-600 hover:text-rose-700 bg-slate-100 hover:bg-rose-50 border border-slate-200 transition" title="Sign Out">
            <span class="hidden sm:inline">Logout</span>
            <svg class="w-4 h-4 sm:hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"/></svg>
          </button>
        </div>
      </header>

      <!-- Scrollable Lesson Content Container -->
      <main id="main-scroll" class="flex-1 overflow-y-auto px-4 sm:px-8 py-6 sm:py-8">
        <div class="max-w-4xl mx-auto">
          <!-- Dynamic Section Content OR Course Admin Panel -->
          <div id="section-content" class="space-y-6"></div>

          <!-- Section Completion & Prev/Next Footer -->
          <div id="bottom-nav" class="mt-10 pt-6 border-t border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-4 pb-8">
            <button id="prev-btn" onclick="navigatePrev()" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-4 py-2.5 text-sm font-semibold text-slate-700 bg-white border border-slate-300 rounded-xl hover:bg-slate-50 disabled:opacity-40 disabled:pointer-events-none transition">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/></svg>
              Previous Section
            </button>

            <button id="complete-toggle-btn" onclick="toggleCurrentSectionComplete()" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-5 py-2.5 text-sm font-semibold rounded-xl shadow-xs transition">
              <!-- Populated dynamically -->
            </button>

            <button id="next-btn" onclick="navigateNext()" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-4 py-2.5 text-sm font-semibold text-white bg-brand-600 rounded-xl hover:bg-brand-700 disabled:opacity-40 disabled:pointer-events-none transition shadow-xs">
              Next Section
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/></svg>
            </button>
          </div>
        </div>
      </main>
    </div>
  </div>

  <!-- Export / Portfolio Summary Modal -->
  <div id="summary-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-xs">
    <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 max-w-2xl w-full max-h-[88vh] flex flex-col overflow-hidden">
      <div class="px-6 py-4 border-b border-slate-200 flex items-center justify-between bg-slate-50">
        <div>
          <h3 class="text-lg font-bold text-slate-900">Unit Four Learning Portfolio & Progress</h3>
          <p class="text-xs text-slate-500">Review completion status, quiz score, and export your completed worksheets.</p>
        </div>
        <button onclick="closeSummaryModal()" class="p-2 rounded-xl text-slate-400 hover:text-slate-700 hover:bg-slate-200/60">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div id="summary-modal-body" class="p-6 overflow-y-auto space-y-5 text-sm">
        <!-- Populated dynamically -->
      </div>
      <div class="px-6 py-4 border-t border-slate-200 bg-slate-50 flex flex-wrap items-center justify-between gap-3">
        <button onclick="resetAllProgress()" class="px-3.5 py-2 text-xs font-semibold text-rose-600 hover:bg-rose-50 rounded-xl border border-rose-200 transition">
          Reset All Module Data
        </button>
        <div class="flex items-center gap-2">
          <button onclick="copyPortfolioText()" class="inline-flex items-center gap-1.5 px-4 py-2 text-xs font-semibold text-slate-700 bg-white border border-slate-300 rounded-xl hover:bg-slate-100 transition">
            <svg class="w-4 h-4 text-brand-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m2 4H10m0 0l3-3m-3 3l3 3"/></svg>
            Copy All Notes
          </button>
          <button onclick="window.print()" class="inline-flex items-center gap-1.5 px-4 py-2 text-xs font-semibold text-white bg-brand-600 rounded-xl hover:bg-brand-700 transition">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"/></svg>
            Print / Save PDF
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Admin Approval Action Modal (Email & WhatsApp Dispatch) -->
  <div id="approval-dispatch-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-xs">
    <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 max-w-lg w-full overflow-hidden">
      <div class="px-6 py-4 border-b border-slate-200 bg-emerald-50 flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="w-8 h-8 rounded-xl bg-emerald-600 text-white flex items-center justify-center">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/></svg>
          </div>
          <div>
            <h3 class="text-base font-bold text-slate-900" id="dispatch-modal-title">Learner Approved!</h3>
            <p class="text-xs text-emerald-800" id="dispatch-modal-subtitle">Send official confirmation via Email or WhatsApp</p>
          </div>
        </div>
        <button onclick="closeApprovalDispatchModal()" class="p-1.5 rounded-xl text-slate-500 hover:bg-emerald-100">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div id="dispatch-modal-body" class="p-6 space-y-4 text-sm"></div>
      <div class="px-6 py-3.5 border-t border-slate-200 bg-slate-50 flex justify-end">
        <button onclick="closeApprovalDispatchModal()" class="px-4 py-2 rounded-xl bg-slate-900 text-white text-xs font-bold hover:bg-slate-800">
          Done
        </button>
      </div>
    </div>
  </div>

  <!-- Certificate of Completion Modal (Includes Admin & Instructors) -->
  <div id="certificate-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-6 bg-slate-900/70 backdrop-blur-xs">
    <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 max-w-4xl w-full max-h-[92vh] flex flex-col overflow-hidden">
      <div class="px-6 py-4 border-b border-slate-200 flex items-center justify-between bg-slate-50 no-print">
        <div>
          <h3 class="text-lg font-bold text-slate-900">Unit Four Certificate of Completion</h3>
          <p class="text-xs text-slate-500">Official completion record endorsing the learner, Course Administrator, and Lead Instructors.</p>
        </div>
        <button onclick="closeCertificateModal()" class="p-2 rounded-xl text-slate-400 hover:text-slate-700 hover:bg-slate-200/60">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>

      <div id="certificate-modal-body" class="p-4 sm:p-8 overflow-y-auto bg-slate-100/70">
        <!-- Populated dynamically -->
      </div>

      <div class="px-6 py-4 border-t border-slate-200 bg-slate-50 flex flex-wrap items-center justify-between gap-3 no-print">
        <button onclick="closeCertificateModal()" class="px-4 py-2 text-xs font-semibold text-slate-700 bg-white border border-slate-300 rounded-xl hover:bg-slate-100 transition">
          Close
        </button>
        <div class="flex items-center gap-2">
          <button onclick="copyCertificateSummary()" class="inline-flex items-center gap-1.5 px-4 py-2 text-xs font-semibold text-slate-700 bg-white border border-slate-300 rounded-xl hover:bg-slate-100 transition">
            Copy Certificate Details
          </button>
          <button onclick="window.print()" class="inline-flex items-center gap-1.5 px-4 py-2 text-xs font-bold text-white bg-emerald-600 rounded-xl hover:bg-emerald-700 transition shadow-xs">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"/></svg>
            Print / Save Certificate PDF
          </button>
        </div>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // 1. CURRICULUM DATA CONSTANTS (SECTIONS A–Z)
    // =========================================================================
    const SECTIONS = [
      { id: 'A', title: 'Module Cover Page', group: 'Module Overview (A–E)' },
      { id: 'B', title: 'Unit Overview', group: 'Module Overview (A–E)' },
      { id: 'C', title: 'Unit Learning Outcomes', group: 'Module Overview (A–E)' },
      { id: 'D', title: 'Unit Structure', group: 'Module Overview (A–E)' },
      { id: 'E', title: 'Required Online Resources', group: 'Module Overview (A–E)' },
      { id: 'F', title: 'Lesson 4.1: Why Teacher Professional Learning Matters', group: 'Core Lessons (F–O)' },
      { id: 'G', title: 'Lesson 4.2: Adult Learning Principles', group: 'Core Lessons (F–O)' },
      { id: 'H', title: 'Lesson 4.3: Identifying Teacher-Learning Needs', group: 'Core Lessons (F–O)' },
      { id: 'I', title: 'Lesson 4.4: Designing Professional Development', group: 'Core Lessons (F–O)' },
      { id: 'J', title: 'Lesson 4.5: Mentoring and Coaching', group: 'Core Lessons (F–O)' },
      { id: 'K', title: 'Lesson 4.6: Peer Observation and Feedback', group: 'Core Lessons (F–O)' },
      { id: 'L', title: 'Lesson 4.7: Professional Learning Communities', group: 'Core Lessons (F–O)' },
      { id: 'M', title: 'Lesson 4.8: Lesson Study', group: 'Core Lessons (F–O)' },
      { id: 'N', title: 'Lesson 4.9: Evaluating Professional Learning', group: 'Core Lessons (F–O)' },
      { id: 'O', title: 'Lesson 4.10: Building Collaborative Culture', group: 'Core Lessons (F–O)' },
      { id: 'P', title: 'Online Activities (1–6)', group: 'Interactive Practice (P–T)' },
      { id: 'Q', title: 'Discussion Questions (50 Prompts)', group: 'Interactive Practice (P–T)' },
      { id: 'R', title: 'Case Studies (1–6)', group: 'Interactive Practice (P–T)' },
      { id: 'S', title: 'Group Activity: PD Improvement Plan', group: 'Interactive Practice (P–T)' },
      { id: 'T', title: 'Role-Play Activity: Coaching Conversation', group: 'Interactive Practice (P–T)' },
      { id: 'U', title: 'Unit Quiz (20 Marks)', group: 'Assessments, AI & Resources (U–Z)' },
      { id: 'V', title: 'Written Assignment (50 Marks)', group: 'Assessments, AI & Resources (U–Z)' },
      { id: 'W', title: 'Reflection Journal (30 Marks)', group: 'Assessments, AI & Resources (U–Z)' },
      { id: 'X', title: 'Assessment Rubrics', group: 'Assessments, AI & Resources (U–Z)' },
      { id: 'Y', title: 'AI-Assisting Tools', group: 'Assessments, AI & Resources (U–Z)' },
      { id: 'Z', title: 'External Links, Glossary & References', group: 'Assessments, AI & Resources (U–Z)' }
    ];

    const LEARNING_OUTCOMES = [
      'Explain the importance of teacher professional learning.',
      'Apply adult-learning principles to professional development.',
      'Identify teacher-learning needs using classroom evidence and student data.',
      'Design an effective professional-development plan.',
      'Explain the difference between training, mentoring, and coaching.',
      'Conduct coaching conversations that support teacher growth.',
      'Organize peer observation and feedback.',
      'Establish and support professional learning communities.',
      'Use lesson study to improve teaching.',
      'Evaluate the impact of professional learning on classroom practice.',
      'Build a collaborative school culture.',
      'Reflect on their role as a developer of teachers.'
    ];

    const DISCUSSION_CATEGORIES = [
      {
        id: 'tpl',
        title: 'Teacher Professional Learning (10)',
        questions: [
          'Why is teacher professional learning important?',
          'What is the difference between training and professional learning?',
          'Why do one-off workshops often fail to change teaching?',
          'What makes professional development effective?',
          'How can leaders identify teacher-learning needs?',
          'What evidence can be used to identify teacher needs?',
          'How can student data inform professional development?',
          'How can classroom observation identify teacher-learning needs?',
          'What barriers prevent teachers from participating in professional learning?',
          'How can leaders overcome these barriers?'
        ]
      },
      {
        id: 'adult',
        title: 'Adult Learning (10)',
        questions: [
          'What are adult-learning principles?',
          'Why should professional development be practical?',
          'How can teachers’ experience be used in professional learning?',
          'Why is reflection important?',
          'How can teachers apply new strategies in classrooms?',
          'Why is follow-up support important?',
          'How can leaders make professional development relevant?',
          'How can teachers learn from one another?',
          'What role can online learning play?',
          'How can professional learning be evaluated?'
        ]
      },
      {
        id: 'coaching',
        title: 'Coaching and Mentoring (10)',
        questions: [
          'What is mentoring?',
          'What is coaching?',
          'What is the difference between mentoring and coaching?',
          'How can coaching improve teaching?',
          'What makes coaching effective?',
          'What coaching questions help teachers reflect?',
          'How can leaders give feedback without criticizing teachers?',
          'How can coaching build trust?',
          'How can mentors support new teachers?',
          'How can leaders support coaches and mentors?'
        ]
      },
      {
        id: 'collab',
        title: 'Collaboration (10)',
        questions: [
          'What is a professional learning community?',
          'What are the key features of an effective PLC?',
          'How can PLCs improve teaching?',
          'What is peer observation?',
          'How can peer observation support teacher growth?',
          'What is lesson study?',
          'How can lesson study improve learning?',
          'What barriers prevent teacher collaboration?',
          'How can leaders build a collaborative culture?',
          'What action will you take to support teacher learning in your school?'
        ]
      },
      {
        id: 'reflect',
        title: 'Reflection Prompts (10)',
        questions: [
          'What does professional learning look like in your school?',
          'What is one teacher-learning need in your school?',
          'What evidence can you collect?',
          'What coaching practice do you already use?',
          'What coaching practice do you need to improve?',
          'How can you create time for teacher collaboration?',
          'What barriers prevent collaboration in your school?',
          'How can you build trust among teachers?',
          'How will you evaluate professional learning?',
          'What action will you take in the next month?'
        ]
      }
    ];

    const CASE_STUDIES = [
      {
        id: 1,
        title: 'Case Study 1: The One-Day Workshop',
        badge: 'PD Design & Follow-Up',
        scenario: 'A school organizes a one-day workshop on active learning. An external trainer presents slides for six hours. Teachers listen, take notes, and receive a certificate. After the workshop, teachers return to their classrooms. Most continue using lecture methods. No one observes lessons or provides follow-up support. Three months later, learner participation remains low.',
        questions: [
          'Why did the workshop fail to change teaching?',
          'What was missing after the workshop?',
          'What should the school have done before the workshop?',
          'What should the school do during the workshop?',
          'What should the school do after the workshop?',
          'How can coaching support teachers?',
          'How can peer observation help?',
          'How can PLCs support application?',
          'How can the school evaluate impact?',
          'What would you do differently as a leader?'
        ],
        actions: [
          'Identify a specific learning need before the workshop.',
          'Involve teachers in planning.',
          'Use practical demonstration and practice.',
          'Ask teachers to apply one strategy.',
          'Conduct classroom follow-up.',
          'Organize peer observation.',
          'Establish a PLC.',
          'Review learner participation and achievement.'
        ]
      },
      {
        id: 2,
        title: 'Case Study 2: The New Teacher',
        badge: 'Mentoring & Coaching',
        scenario: 'Ms. Hanna is a newly assigned teacher. She struggles with classroom management. Learners talk during lessons, and she spends much time trying to control noise. Her lessons are disorganized, and learners complete little work. The department head, Mr. Daniel, has noticed the problem but has not spoken to her because he does not want to embarrass her.',
        questions: [
          'What support does Ms. Hanna need?',
          'Why might Mr. Daniel be hesitant to speak to her?',
          'How can he provide support without embarrassing her?',
          'What coaching questions should he ask?',
          'What classroom-management strategies could Ms. Hanna learn?',
          'How can peer observation help?',
          'Who could mentor Ms. Hanna?',
          'What should Mr. Daniel do first?',
          'How can progress be monitored?',
          'What indicators can measure improvement?'
        ],
        actions: [
          'Hold a private, supportive meeting.',
          'Identify one specific goal, such as improving transitions.',
          'Arrange observation of an experienced teacher.',
          'Provide a mentor.',
          'Use peer observation.',
          'Give constructive feedback.',
          'Monitor progress over four weeks.'
        ]
      },
      {
        id: 3,
        title: 'Case Study 3: The Silent Department',
        badge: 'Departmental PLCs',
        scenario: 'The English department has six teachers. They meet only to distribute materials and announce deadlines. Teachers do not share strategies, observe one another, discuss student work, or analyze assessment results. When learners perform poorly, teachers blame learners, parents, or the curriculum.',
        questions: [
          'What is missing in the department?',
          'How does lack of collaboration affect teaching?',
          'What should the department head do first?',
          'How can a PLC be established?',
          'What topics should PLC meetings address?',
          'How can peer observation be introduced?',
          'How can student work be used?',
          'How can assessment data guide improvement?',
          'What barriers may arise?',
          'How can the department measure improvement?'
        ],
        actions: [
          'Establish monthly PLC meetings.',
          'Focus on one learning problem.',
          'Use student work and assessment data.',
          'Introduce peer observation.',
          'Share effective strategies.',
          'Set collective goals.',
          'Review progress regularly.'
        ]
      },
      {
        id: 4,
        title: 'Case Study 4: Coaching Without Trust',
        badge: 'Trust & Confidentiality',
        scenario: 'A new instructional coach, Mr. Samuel, is assigned to support teachers. He begins observing lessons without informing teachers. After observations, he gives critical feedback in front of other teachers. Teachers become defensive. Some avoid him. Others stop trying new methods because they fear criticism.',
        questions: [
          'Why did coaching fail?',
          'What mistakes did Mr. Samuel make?',
          'How can he rebuild trust?',
          'What should he do before observing lessons?',
          'How should feedback be given?',
          'How can confidentiality be protected?',
          'How can teachers be involved in setting goals?',
          'How can coaching become supportive?',
          'What indicators can measure trust and improvement?',
          'What would you do differently?'
        ],
        actions: [
          'Meet teachers individually.',
          'Explain the purpose of coaching.',
          'Ask teachers to choose a focus.',
          'Observe with consent.',
          'Give feedback privately.',
          'Use strengths-based feedback.',
          'Agree on next steps.',
          'Follow up supportively.'
        ]
      },
      {
        id: 5,
        title: 'Case Study 5: PLC Without Focus',
        badge: 'Structured PLC Inquiry',
        scenario: 'A school establishes weekly PLC meetings. Teachers meet, drink tea, discuss general issues, and complain about learners and parents. Meetings often end without decisions. After three months, teachers say PLCs are a waste of time. The principal is disappointed.',
        questions: [
          'Why did the PLC fail?',
          'What was missing?',
          'What should PLC meetings focus on?',
          'How can student learning become the focus?',
          'What meeting norms should be established?',
          'How can teachers use evidence?',
          'How can actions be agreed upon?',
          'How can progress be monitored?',
          'What role should the principal play?',
          'How can the PLC be improved?'
        ],
        actions: [
          'Set a clear focus, such as reading comprehension.',
          'Use student evidence.',
          'Establish meeting norms.',
          'Assign roles.',
          'End each meeting with an action.',
          'Review progress at the next meeting.',
          'Celebrate small successes.'
        ]
      },
      {
        id: 6,
        title: 'Case Study 6: Lesson Study in Mathematics',
        badge: 'Lesson Study Cycle',
        scenario: 'A mathematics department wants to improve learners’ problem-solving skills. Teachers decide to use lesson study. They plan a lesson together. One teacher teaches it while others observe learner responses. After the lesson, they discuss what learners understood, where they struggled, and how the lesson could be improved. They revise the lesson and teach it to another class.',
        questions: [
          'What is lesson study?',
          'Why is lesson study useful?',
          'What should observers focus on?',
          'How can learner errors help improve teaching?',
          'How can the lesson be revised?',
          'What role should the department head play?',
          'How can the school evaluate impact?',
          'What barriers may arise?',
          'How can teachers share learning?',
          'What would you do differently?'
        ],
        actions: [
          'Focus on learner learning, not teacher performance.',
          'Use learner work and responses as evidence.',
          'Revise the lesson based on evidence.',
          'Share results with other teachers.',
          'Repeat the cycle with another topic.'
        ]
      }
    ];

    const QUIZ_QUESTIONS = [
      {
        q: 'Teacher professional learning should be based on:',
        options: ['Personal interest of the leader', 'Teacher and learner needs', 'Availability of trainers only', 'External requirements only'],
        answer: 1,
        explanation: 'Effective professional learning starts with real learner needs and teacher practice evidence rather than arbitrary topics or trainer availability.'
      },
      {
        q: 'Which is an example of formative professional-learning follow-up?',
        options: ['Issuing an attendance certificate at the end of a seminar', 'Conducting a post-workshop classroom visit and coaching conversation', 'Distributing printed lecture slides to all departments', 'Filing the annual training budget report'],
        answer: 1,
        explanation: 'Formative follow-up supports teachers as they apply new practices in classrooms through observation, evidence review, and coaching.'
      },
      {
        q: 'According to adult-learning principles, teachers learn most effectively when professional development:',
        options: ['Focuses exclusively on abstract educational theory', 'Is delivered through uninterrupted six-hour lectures', 'Connects directly to real classroom challenges and includes active practice', 'Treats all teachers as beginners regardless of prior classroom experience'],
        answer: 2,
        explanation: 'Adult learners value relevance, prior experience, active participation, practical application, reflection, and ongoing follow-up.'
      },
      {
        q: 'Which source provides the most direct evidence of how teachers are currently facilitating instruction?',
        options: ['School enrollment registers', 'Classroom observations and student work samples', 'External trainer biographies', 'National ministry press releases'],
        answer: 1,
        explanation: 'Classroom observations, student work, lesson plans, and assessment data reveal actual instructional practices and learner responses.'
      },
      {
        q: 'What is the primary distinction between mentoring and coaching?',
        options: ['Mentoring is punitive, while coaching is optional', 'Mentoring provides broad, longer-term career and school support, while coaching targets a specific instructional goal', 'Coaching is only for newly hired teachers, while mentoring is only for principals', 'Mentoring uses classroom data, while coaching avoids lesson observation'],
        answer: 1,
        explanation: 'Mentoring typically offers broader, ongoing guidance and orientation, whereas coaching focuses on a specific instructional goal and reflective cycle.'
      },
      {
        q: 'In the Coaching Feedback Model, what should immediately follow stating an observed strength?',
        options: ['Comparing the teacher to higher-performing colleagues', 'Providing specific classroom evidence supporting that strength', 'Issuing a formal warning for areas of weakness', 'Ending the meeting so the teacher can reflect alone'],
        answer: 1,
        explanation: 'Pairing strengths with concrete classroom evidence grounds feedback in objective observation rather than vague praise.'
      },
      {
        q: 'For peer observation to build trust rather than defensiveness, it should be:',
        options: ['Unannounced and used for annual salary appraisal', 'Focused on criticizing personal teaching style', 'Confidential, evidence-based, and anchored on mutually agreed criteria', 'Conducted publicly during staff meetings'],
        answer: 2,
        explanation: 'Trust grows when peer observation is respectful, confidential, improvement-focused, and guided by agreed criteria.'
      },
      {
        q: 'What distinguishes a true Professional Learning Community (PLC) from a routine administrative department meeting?',
        options: ['PLCs focus on distributing textbooks and announcing exam dates', 'PLCs engage in ongoing, collaborative inquiry around student learning evidence', 'PLCs are led exclusively by external consultants', 'PLCs avoid discussing student assessment results'],
        answer: 1,
        explanation: 'PLCs center on shared responsibility, student learning evidence, collaborative inquiry, and concrete classroom follow-up.'
      },
      {
        q: 'During a Lesson Study cycle, what is the primary focus of peer observers in the classroom?',
        options: ['Grading the host teacher’s personality and voice projection', 'Checking whether the teacher follows the textbook word-for-word', 'Observing learner responses, engagement, understanding, and misconceptions', 'Counting how many times the teacher writes on the board'],
        answer: 2,
        explanation: 'Lesson study examines the collaboratively planned research lesson through how learners participate, think, and respond.'
      },
      {
        q: 'At the highest level of evaluating professional learning (Impact), what evidence must an instructional leader examine?',
        options: ['Teacher satisfaction forms from the workshop day', 'Attendance sheets from PLC meetings', 'Measurable improvements in student learning outcomes and classroom engagement', 'The number of workshops scheduled on the school calendar'],
        answer: 2,
        explanation: 'Level 4 (Impact) evaluates whether changes in teaching practice and adult learning translate into improved student learning.'
      }
    ];

    const GLOSSARY_TERMS = [
      { term: 'Adult Learning (Andragogy)', def: 'Principles recognizing that adults learn best when learning is self-directed, practical, relevant to real challenges, and builds on prior experience.' },
      { term: 'Coaching Conversation', def: 'A structured, confidential dialogue using evidence and reflective questions to help a teacher refine a specific classroom practice.' },
      { term: 'Formative Feedback', def: 'Constructive, non-evaluative information shared during the learning process to guide improvement rather than assign a final rating.' },
      { term: 'Lesson Study', def: 'A collaborative inquiry cycle originating in Japan where teachers jointly plan, observe, analyze, and refine a live research lesson.' },
      { term: 'Mentoring', def: 'An ongoing supportive relationship in which an experienced educator guides a newer colleague in professional growth, school culture, and pedagogy.' },
      { term: 'Peer Observation', def: 'A reciprocal, non-judgmental process in which colleagues observe one another’s lessons to share strategies and reflect on student learning.' },
      { term: 'Professional Learning Community (PLC)', def: 'A team of educators who meet regularly to examine student evidence, share effective practices, and take collective responsibility for learning outcomes.' },
      { term: 'Psychological Safety', def: 'A shared belief within a school team that colleagues can ask questions, admit challenges, and test new practices without fear of embarrassment or punishment.' }
    ];

    // =========================================================================
    // 2. AUTHENTICATION, ADMIN SETTINGS & LEARNER STORAGE
    // =========================================================================
    const STORAGE_KEY = 'il21_unit4_lms_state_v2';
    const ADMIN_CONFIG_KEY = 'il21_unit4_admin_config_v1';
    const LEARNERS_KEY = 'il21_unit4_learners_v1';
    const SESSION_KEY = 'il21_unit4_session_v1';

    const DEFAULT_ADMIN_CONFIG = {
      primaryEmail: 'mstbedpm5402@gmail.com',
      aliasEmail: 'mohammedscho2023@gmail.com',
      password: '54025402',
      adminWhatsApp: '+251917106325',
      adminSupportEmail: 'mstbedpm5402@gmail.com',
      adminName: 'Course Administrator',
      adminTitle: 'LMS Course Administrator',
      leadInstructorName: 'Dr. Abebe Kebede',
      leadInstructorTitle: 'Lead Instructor • Instructional Leadership',
      coInstructorName: 'Prof. Tigist Alemu',
      coInstructorTitle: 'Co-Instructor • Coaching & PLCs',
      accessMode: 'approval_required', // 'approval_required' | 'auto_approve'
      assessmentsEnabled: true,
      welcomeTemplate: 'Congratulations {name}! Your registration for "Unit Four: Teacher Professional Learning, Coaching, and Collaboration" (Instructional Leadership in the 21st Century) has been APPROVED by the Course Administrator. You can now log in using your registered email ({email}) and password to complete the A–Z module and 100-mark assessments.'
    };

    const SEED_LEARNERS = [
      {
        id: 'lrn_seed_1',
        name: 'Dawit Bekele',
        role: 'Department Head',
        school: 'Menelik II Preparatory School',
        email: 'dawit.bekele@school.edu.et',
        whatsapp: '+251911458920',
        password: 'password123',
        status: 'Pending',
        registeredAt: '2026-11-29 14:20',
        quizScore: null,
        completedCount: 0
      },
      {
        id: 'lrn_seed_2',
        name: 'Meron Hailu',
        role: 'Instructional Coach',
        school: 'Addis Ketema Secondary School',
        email: 'meron.hailu@school.edu.et',
        whatsapp: '+251922784310',
        password: 'password123',
        status: 'Approved',
        registeredAt: '2026-11-28 09:45',
        quizScore: 18,
        completedCount: 14
      }
    ];

    function loadAdminConfig() {
      try {
        const raw = localStorage.getItem(ADMIN_CONFIG_KEY);
        if (!raw) {
          localStorage.setItem(ADMIN_CONFIG_KEY, JSON.stringify(DEFAULT_ADMIN_CONFIG));
          return { ...DEFAULT_ADMIN_CONFIG };
        }
        return { ...DEFAULT_ADMIN_CONFIG, ...JSON.parse(raw) };
      } catch (e) {
        return { ...DEFAULT_ADMIN_CONFIG };
      }
    }

    function saveAdminConfig(cfg) {
      adminConfig = cfg;
      try {
        localStorage.setItem(ADMIN_CONFIG_KEY, JSON.stringify(cfg));
      } catch (e) {}
      updateAdminHelperDisplay();
    }

    function loadLearners() {
      try {
        const raw = localStorage.getItem(LEARNERS_KEY);
        if (!raw) {
          localStorage.setItem(LEARNERS_KEY, JSON.stringify(SEED_LEARNERS));
          return JSON.parse(JSON.stringify(SEED_LEARNERS));
        }
        return JSON.parse(raw);
      } catch (e) {
        return JSON.parse(JSON.stringify(SEED_LEARNERS));
      }
    }

    function saveLearners(list) {
      learners = list;
      try {
        localStorage.setItem(LEARNERS_KEY, JSON.stringify(list));
      } catch (e) {}
      updatePendingBadge();
    }

    function loadSession() {
      try {
        const raw = localStorage.getItem(SESSION_KEY);
        return raw ? JSON.parse(raw) : null;
      } catch (e) {
        return null;
      }
    }

    function saveSession(sess) {
      currentSession = sess;
      try {
        if (sess) localStorage.setItem(SESSION_KEY, JSON.stringify(sess));
        else localStorage.removeItem(SESSION_KEY);
      } catch (e) {}
    }

    let adminConfig = loadAdminConfig();
    let learners = loadLearners();
    let currentSession = loadSession();
    let activeAdminView = null; // null | 'approvals' | 'settings'
    let adminLearnerSearch = '';
    let adminLearnerStatusFilter = 'All';

    const defaultState = {
      currentSection: 'A',
      completedSections: [],
      checkedOutcomes: [],
      quizAnswers: {},
      quizSubmitted: false,
      activeDiscussionTab: 'tpl',
      discussionNotes: {},
      caseStudyNotes: {},
      activityInputs: {},
      groupPlanInputs: {},
      rolePlayChecklist: [],
      reflectionJournalText: '',
      assignmentDraftText: ''
    };

    function getUserStorageKey() {
      const id = currentSession ? currentSession.email.toLowerCase() : 'guest';
      return `${STORAGE_KEY}_${id}`;
    }

    let state = loadState();

    function loadState() {
      try {
        const raw = localStorage.getItem(getUserStorageKey());
        if (!raw) return { ...defaultState };
        return { ...defaultState, ...JSON.parse(raw) };
      } catch (e) {
        return { ...defaultState };
      }
    }

    function saveState() {
      try {
        localStorage.setItem(getUserStorageKey(), JSON.stringify(state));
      } catch (e) {}
      // Sync learner progress & quiz score back to learners directory
      if (currentSession && currentSession.role === 'learner') {
        const idx = learners.findIndex(l => l.email.toLowerCase() === currentSession.email.toLowerCase());
        if (idx !== -1) {
          learners[idx].completedCount = state.completedSections.length;
          if (state.quizSubmitted) {
            let s = 0;
            QUIZ_QUESTIONS.forEach((q, i) => { if (state.quizAnswers[i] === q.answer) s += 2; });
            learners[idx].quizScore = s;
          }
          saveLearners(learners);
        }
      }
      updateProgressUI();
    }

    // =========================================================================
    // 2B. AUTH GATE HANDLERS (REGISTRATION, LOGIN, EMAIL & WHATSAPP)
    // =========================================================================
    function sanitizeWhatsAppNumber(phone) {
      return String(phone || '').replace(/[^\d]/g, '');
    }

    function buildWhatsAppUrl(phone, text) {
      const digits = sanitizeWhatsAppNumber(phone);
      return `https://wa.me/${digits}?text=${encodeURIComponent(text)}`;
    }

    function buildMailtoUrl(toEmail, subject, body) {
      return `mailto:${encodeURIComponent(toEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
    }

    function switchAuthTab(tab) {
      const loginPanel = document.getElementById('auth-login-panel');
      const regPanel = document.getElementById('auth-register-panel');
      const loginBtn = document.getElementById('tab-login-btn');
      const regBtn = document.getElementById('tab-register-btn');

      if (tab === 'login') {
        loginPanel.classList.remove('hidden');
        regPanel.classList.add('hidden');
        loginBtn.className = 'py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition bg-white text-slate-900 shadow-xs';
        regBtn.className = 'py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition text-slate-600 hover:text-slate-900';
      } else {
        loginPanel.classList.add('hidden');
        regPanel.classList.remove('hidden');
        regBtn.className = 'py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition bg-white text-slate-900 shadow-xs';
        loginBtn.className = 'py-2.5 px-3 rounded-xl text-xs sm:text-sm font-bold transition text-slate-600 hover:text-slate-900';
      }
    }

    function toggleAdminHelper() {
      document.getElementById('admin-helper-box').classList.toggle('hidden');
      updateAdminHelperDisplay();
    }

    function updateAdminHelperDisplay() {
      const el = document.getElementById('admin-helper-credentials-display');
      if (el) {
        el.textContent = `Email: ${adminConfig.primaryEmail} • Password: ${adminConfig.password}`;
      }
    }

    function fillAdminDemoCredentials() {
      document.getElementById('login-email').value = adminConfig.primaryEmail;
      document.getElementById('login-password').value = adminConfig.password;
      showToast('Admin credentials filled. Click Sign In to LMS.');
    }

    function handleRegistrationSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('reg-name').value.trim();
      const role = document.getElementById('reg-role').value;
      const school = document.getElementById('reg-school').value.trim();
      const email = document.getElementById('reg-email').value.trim().toLowerCase();
      const whatsapp = document.getElementById('reg-whatsapp').value.trim();
      const password = document.getElementById('reg-password').value;

      if (email === adminConfig.primaryEmail.toLowerCase() || email === adminConfig.aliasEmail.toLowerCase()) {
        showToast('This email is reserved for the Course Administrator.', 'info');
        return;
      }

      const existingIdx = learners.findIndex(l => l.email.toLowerCase() === email);
      const initialStatus = adminConfig.accessMode === 'auto_approve' ? 'Approved' : 'Pending';
      const nowStr = new Date().toISOString().slice(0, 16).replace('T', ' ');

      const newRecord = {
        id: existingIdx !== -1 ? learners[existingIdx].id : 'lrn_' + Date.now(),
        name,
        role,
        school,
        email,
        whatsapp,
        password,
        status: initialStatus,
        registeredAt: nowStr,
        quizScore: existingIdx !== -1 ? learners[existingIdx].quizScore : null,
        completedCount: existingIdx !== -1 ? learners[existingIdx].completedCount : 0
      };

      if (existingIdx !== -1) learners[existingIdx] = newRecord;
      else learners.unshift(newRecord);
      saveLearners(learners);
      updatePendingBadge();

      const notifyMsg = `Hello Course Admin, I have registered for Unit Four: Teacher Professional Learning, Coaching, and Collaboration.\n\nName: ${name}\nRole: ${role}\nSchool: ${school}\nEmail: ${email}\nWhatsApp: ${whatsapp}\n\nPlease review and approve my enrollment.`;
      const mailtoLink = buildMailtoUrl(adminConfig.adminSupportEmail || adminConfig.primaryEmail, `LMS Enrollment Approval Request - ${name}`, notifyMsg);
      const waLink = buildWhatsAppUrl(adminConfig.adminWhatsApp, notifyMsg);

      const box = document.getElementById('register-confirmation-box');
      box.classList.remove('hidden');

      if (initialStatus === 'Approved') {
        box.innerHTML = `
          <div class="p-4 rounded-2xl bg-emerald-50 border border-emerald-300 text-emerald-950 text-xs space-y-2.5">
            <div class="font-bold text-sm text-emerald-900">✓ Registration Approved Automatically!</div>
            <p>Auto-approval is currently enabled. You may now switch to the <strong>Login</strong> tab and sign in immediately.</p>
            <button type="button" onclick="switchAuthTab('login'); document.getElementById('login-email').value='${escapeHtml(email)}';" class="px-3.5 py-2 rounded-xl bg-emerald-600 text-white font-bold hover:bg-emerald-700">
              Proceed to Login
            </button>
          </div>
        `;
      } else {
        box.innerHTML = `
          <div class="p-4 rounded-2xl bg-amber-50 border border-amber-300 text-amber-950 text-xs space-y-3">
            <div class="flex items-center justify-between gap-2">
              <div class="font-bold text-sm text-amber-900">⏳ Registration Submitted — Pending Admin Approval</div>
              <span class="px-2 py-0.5 rounded-full font-mono text-[10px] bg-amber-200/80 text-amber-950">${escapeHtml(newRecord.id)}</span>
            </div>
            <p class="leading-relaxed">
              Thank you, <strong>${escapeHtml(name)}</strong> (${escapeHtml(role)} at <strong>${escapeHtml(school)}</strong>)! Your request is now <strong>Pending</strong>. Course access unlocks once the Course Administrator approves your enrollment via Email or WhatsApp.
            </p>
            <div class="pt-1">
              <div class="font-bold text-amber-900 mb-1.5">Notify Admin Now for Faster Approval:</div>
              <div class="flex flex-wrap gap-2">
                <a href="${mailtoLink}" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-brand-600 text-white font-bold hover:bg-brand-700 transition">
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
                  Send via Email
                </a>
                <a href="${waLink}" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-green-600 text-white font-bold hover:bg-green-700 transition">
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/></svg>
                  Send via WhatsApp
                </a>
                <button type="button" onclick="copyTextToClipboard('${escapeHtml(notifyMsg.replace(/'/g, "\\'").replace(/\n/g, '\\n'))}', 'Registration summary copied!')" class="px-3 py-2 rounded-xl bg-white text-amber-950 border border-amber-300 font-bold hover:bg-amber-100 transition">
                  Copy Summary
                </button>
              </div>
            </div>
          </div>
        `;
      }

      document.getElementById('learner-register-form').reset();
      showToast('Registration submitted successfully!');
    }

    function checkLearnerRegistrationStatus() {
      const input = document.getElementById('reg-status-lookup-email');
      const resultEl = document.getElementById('reg-status-lookup-result');
      const email = (input ? input.value : '').trim().toLowerCase();

      if (!email) {
        showToast('Enter an email address to check registration status.', 'info');
        return;
      }

      const found = learners.find(l => l.email.toLowerCase() === email);
      resultEl.classList.remove('hidden');

      if (!found) {
        resultEl.innerHTML = `
          <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs text-slate-700">
            No registration found for <strong>${escapeHtml(email)}</strong>. Please complete the registration form above first.
          </div>
        `;
        return;
      }

      if (found.status === 'Approved') {
        resultEl.innerHTML = `
          <div class="p-3.5 rounded-xl bg-emerald-50 border border-emerald-300 text-emerald-950 text-xs flex flex-wrap items-center justify-between gap-2">
            <div>
              <strong>✓ Approved:</strong> ${escapeHtml(found.name)} (${escapeHtml(found.role)}) can sign in now.
            </div>
            <button type="button" onclick="switchAuthTab('login'); document.getElementById('login-email').value='${escapeHtml(found.email)}';" class="px-3 py-1.5 rounded-lg bg-emerald-600 text-white font-bold hover:bg-emerald-700">
              Sign In Now
            </button>
          </div>
        `;
        return;
      }

      if (found.status === 'Rejected') {
        resultEl.innerHTML = `
          <div class="p-3 rounded-xl bg-rose-50 border border-rose-200 text-rose-900 text-xs">
            <strong>✕ Rejected:</strong> Enrollment for <strong>${escapeHtml(found.email)}</strong> was not approved. Contact Admin (${escapeHtml(adminConfig.adminSupportEmail)}).
          </div>
        `;
        return;
      }

      const pingMsg = `Hello Course Admin, following up on my Pending registration for Unit Four: ${found.name} (${found.email}, ${found.whatsapp}).`;
      const mailtoLink = buildMailtoUrl(adminConfig.adminSupportEmail || adminConfig.primaryEmail, `Pending Enrollment Follow-Up - ${found.name}`, pingMsg);
      const waLink = buildWhatsAppUrl(adminConfig.adminWhatsApp, pingMsg);

      resultEl.innerHTML = `
        <div class="p-3.5 rounded-xl bg-amber-50 border border-amber-300 text-amber-950 text-xs space-y-2">
          <div>
            <strong>⏳ Pending Approval:</strong> ${escapeHtml(found.name)} • Registered ${escapeHtml(found.registeredAt)}
          </div>
          <div class="flex flex-wrap gap-2">
            <a href="${mailtoLink}" class="px-2.5 py-1 rounded-lg bg-brand-600 text-white font-bold hover:bg-brand-700">Email Admin</a>
            <a href="${waLink}" target="_blank" rel="noopener noreferrer" class="px-2.5 py-1 rounded-lg bg-green-600 text-white font-bold hover:bg-green-700">WhatsApp Admin</a>
          </div>
        </div>
      `;
    }

    function setLoginBanner(type, htmlContent) {
      const banner = document.getElementById('login-status-banner');
      if (!banner) return;
      banner.classList.remove('hidden');
      if (type === 'pending') {
        banner.className = 'p-3.5 rounded-xl bg-amber-50 border border-amber-300 text-amber-950 text-xs space-y-2';
      } else if (type === 'error') {
        banner.className = 'p-3.5 rounded-xl bg-rose-50 border border-rose-200 text-rose-900 text-xs font-medium';
      } else {
        banner.className = 'p-3.5 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-900 text-xs font-medium';
      }
      banner.innerHTML = htmlContent;
    }

    function handleLoginSubmit(e) {
      e.preventDefault();
      const email = document.getElementById('login-email').value.trim().toLowerCase();
      const password = document.getElementById('login-password').value;

      const isAdminEmail =
        email === (adminConfig.primaryEmail || '').toLowerCase() ||
        email === (adminConfig.aliasEmail || '').toLowerCase();

      if (isAdminEmail) {
        if (password === adminConfig.password) {
          saveSession({
            role: 'admin',
            name: adminConfig.adminName || 'Course Administrator',
            position: adminConfig.adminTitle || 'LMS Course Administrator',
            school: 'Unit Four Administration',
            email: adminConfig.primaryEmail
          });
          state = loadState();
          enterLMSApp();
          showToast('Signed in as Course Administrator.');
          return;
        }
        setLoginBanner('error', 'Incorrect Course Administrator password. Default password is <strong>54025402</strong> unless changed in Admin Settings.');
        return;
      }

      const learner = learners.find(l => l.email.toLowerCase() === email);
      if (!learner || learner.password !== password) {
        setLoginBanner('error', 'Invalid email or password. If you are new, switch to <strong>Learner Registration</strong>.');
        return;
      }

      if (learner.status === 'Pending') {
        const msg = `Hello Course Admin, please approve my Unit Four account: ${learner.name} (${learner.email}, ${learner.whatsapp}).`;
        setLoginBanner(
          'pending',
          `<div><strong>⏳ Account Pending Admin Approval:</strong> Your registration is awaiting approval by the Course Administrator.</div>
           <div class="flex flex-wrap gap-2 pt-1">
             <a href="${buildMailtoUrl(adminConfig.adminSupportEmail || adminConfig.primaryEmail, 'Approval Request - ' + learner.name, msg)}" class="px-2.5 py-1 rounded-lg bg-brand-600 text-white font-bold">Email Admin</a>
             <a href="${buildWhatsAppUrl(adminConfig.adminWhatsApp, msg)}" target="_blank" rel="noopener noreferrer" class="px-2.5 py-1 rounded-lg bg-green-600 text-white font-bold">WhatsApp Admin</a>
           </div>`
        );
        return;
      }

      if (learner.status === 'Rejected') {
        setLoginBanner('error', `Your enrollment request was not approved. Please contact ${escapeHtml(adminConfig.adminSupportEmail)}.`);
        return;
      }

      saveSession({
        role: 'learner',
        name: learner.name,
        position: learner.role,
        school: learner.school,
        email: learner.email
      });
      state = loadState();
      enterLMSApp();
      showToast(`Welcome back, ${learner.name}!`);
    }

    function handleLogout() {
      saveSession(null);
      activeAdminView = null;
      document.getElementById('lms-app-shell').classList.add('hidden');
      document.getElementById('auth-gate').classList.remove('hidden');
      document.getElementById('login-password').value = '';
      showToast('Signed out of Unit Four LMS.');
    }

    function enterLMSApp() {
      document.getElementById('auth-gate').classList.add('hidden');
      document.getElementById('lms-app-shell').classList.remove('hidden');

      const nameEl = document.getElementById('topbar-user-name');
      const roleEl = document.getElementById('topbar-user-role');
      const adminBtn = document.getElementById('topbar-admin-btn');

      if (currentSession) {
        if (nameEl) nameEl.textContent = currentSession.name;
        if (roleEl) roleEl.textContent = currentSession.role === 'admin' ? 'Course Admin' : (currentSession.position || 'Learner');
        if (adminBtn) {
          if (currentSession.role === 'admin') adminBtn.classList.remove('hidden');
          else adminBtn.classList.add('hidden');
        }
      }

      updatePendingBadge();
      updateProgressUI();
      renderSidebar(document.getElementById('sidebar-search')?.value || '');
      if (activeAdminView) renderAdminWorkspace();
      else renderCurrentSection();
    }

    function updatePendingBadge() {
      const pill = document.getElementById('pending-count-pill');
      if (!pill) return;
      const pendingCount = learners.filter(l => l.status === 'Pending').length;
      pill.textContent = String(pendingCount);
    }

    // =========================================================================
    // 3. SHARED UI HELPERS & NAVIGATION / PROGRESS
    // =========================================================================
    function escapeHtml(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function showToast(message, variant = 'success') {
      const container = document.getElementById('toast-container');
      if (!container) return;
      const toast = document.createElement('div');
      const bg = variant === 'info' ? 'bg-slate-800 text-white border-slate-700' : 'bg-emerald-900 text-white border-emerald-700';
      toast.className = `px-4 py-2.5 rounded-xl border shadow-lg text-xs font-semibold pointer-events-auto transition-all ${bg}`;
      toast.textContent = message;
      container.appendChild(toast);
      setTimeout(() => {
        toast.style.opacity = '0';
        setTimeout(() => toast.remove(), 250);
      }, 3000);
    }

    function copyTextToClipboard(text, successMsg = 'Copied to clipboard!') {
      const value = String(text ?? '');
      if (!value) {
        showToast('Nothing to copy yet.', 'info');
        return;
      }
      const helper = document.createElement('textarea');
      helper.value = value;
      helper.style.position = 'fixed';
      helper.style.opacity = '0';
      document.body.appendChild(helper);
      helper.select();
      try {
        document.execCommand('copy');
        showToast(successMsg);
      } catch (e) {
        showToast('Could not copy automatically.', 'info');
      }
      document.body.removeChild(helper);
    }

    function card(title, subtitle, bodyHtml, badgeText = '') {
      return `
        <section class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
          <div class="px-6 py-4 border-b border-slate-100 bg-slate-50/70 flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="text-base sm:text-lg font-bold text-slate-900">${title}</h3>
              ${subtitle ? `<p class="text-xs text-slate-500 mt-0.5">${subtitle}</p>` : ''}
            </div>
            ${badgeText ? `<span class="px-3 py-1 rounded-full text-xs font-semibold bg-brand-50 text-brand-700 border border-brand-200">${badgeText}</span>` : ''}
          </div>
          <div class="p-6">${bodyHtml}</div>
        </section>
      `;
    }

    function bulletList(items, bulletColorClass = 'text-brand-600') {
      return `
        <ul class="space-y-2 text-xs sm:text-sm text-slate-700">
          ${items.map(item => `
            <li class="flex items-start gap-2.5 leading-relaxed">
              <span class="${bulletColorClass} font-bold mt-0.5 shrink-0">•</span>
              <span>${item}</span>
            </li>
          `).join('')}
        </ul>
      `;
    }

    function toggleSidebar(forceOpen) {
      const sidebar = document.getElementById('sidebar');
      const backdrop = document.getElementById('sidebar-backdrop');
      if (!sidebar || !backdrop) return;
      const isClosed = sidebar.classList.contains('-translate-x-full');
      const shouldOpen = typeof forceOpen === 'boolean' ? forceOpen : isClosed;
      if (shouldOpen) {
        sidebar.classList.remove('-translate-x-full');
        backdrop.classList.remove('hidden');
      } else {
        sidebar.classList.add('-translate-x-full');
        backdrop.classList.add('hidden');
      }
    }

    function filterSidebar(query) {
      const clearBtn = document.getElementById('clear-search-btn');
      if (clearBtn) {
        if (query.trim()) clearBtn.classList.remove('hidden');
        else clearBtn.classList.add('hidden');
      }
      renderSidebar(query);
    }

    function clearSidebarSearch() {
      const input = document.getElementById('sidebar-search');
      if (input) input.value = '';
      filterSidebar('');
    }

    function renderSidebar(filterQuery = '') {
      const nav = document.getElementById('sidebar-nav');
      if (!nav) return;
      const q = filterQuery.trim().toLowerCase();

      const groups = [
        'Module Overview (A–E)',
        'Core Lessons (F–O)',
        'Interactive Practice (P–T)',
        'Assessments, AI & Resources (U–Z)'
      ];

      nav.innerHTML = groups.map(group => {
        const items = SECTIONS.filter(s =>
          s.group === group &&
          (!q || s.id.toLowerCase().includes(q) || s.title.toLowerCase().includes(q) || group.toLowerCase().includes(q))
        );
        if (items.length === 0) return '';

        return `
          <div>
            <div class="px-2.5 mb-1.5 text-[11px] font-extrabold uppercase tracking-wider text-slate-400">${group}</div>
            <div class="space-y-1">
              ${items.map(sec => {
                const isActive = !activeAdminView && state.currentSection === sec.id;
                const isDone = state.completedSections.includes(sec.id);
                return `
                  <button
                    type="button"
                    onclick="selectSection('${sec.id}')"
                    class="w-full flex items-center justify-between gap-2 px-3 py-2 rounded-xl text-left text-xs transition ${
                      isActive
                        ? 'bg-brand-600 text-white font-bold shadow-xs'
                        : 'text-slate-700 hover:bg-slate-100 font-medium'
                    }"
                  >
                    <span class="flex items-center gap-2 min-w-0">
                      <span class="font-mono text-[11px] font-bold px-1.5 py-0.5 rounded ${
                        isActive ? 'bg-white/20 text-white' : 'bg-slate-100 text-slate-700'
                      }">${sec.id}</span>
                      <span class="truncate">${sec.title}</span>
                    </span>
                    ${isDone ? `<span class="text-[11px] font-bold shrink-0 ${isActive ? 'text-emerald-200' : 'text-emerald-600'}">✓</span>` : ''}
                  </button>
                `;
              }).join('')}
            </div>
          </div>
        `;
      }).join('');
    }

    function selectSection(sectionId) {
      activeAdminView = null;
      state.currentSection = sectionId;
      saveState();
      toggleSidebar(false);
      renderSidebar(document.getElementById('sidebar-search')?.value || '');
      renderCurrentSection();
      document.getElementById('main-scroll')?.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function navigatePrev() {
      const idx = SECTIONS.findIndex(s => s.id === state.currentSection);
      if (idx > 0) selectSection(SECTIONS[idx - 1].id);
    }

    function navigateNext() {
      const idx = SECTIONS.findIndex(s => s.id === state.currentSection);
      if (idx >= 0 && idx < SECTIONS.length - 1) selectSection(SECTIONS[idx + 1].id);
    }

    function toggleCurrentSectionComplete() {
      const secId = state.currentSection;
      const pos = state.completedSections.indexOf(secId);
      if (pos === -1) {
        state.completedSections.push(secId);
        showToast(`Section ${secId} marked as completed.`);
      } else {
        state.completedSections.splice(pos, 1);
        showToast(`Section ${secId} marked as incomplete.`, 'info');
      }
      saveState();
      renderSidebar(document.getElementById('sidebar-search')?.value || '');
      updateProgressUI();
    }

    function updateProgressUI() {
      const total = SECTIONS.length;
      const done = state.completedSections.length;
      const pct = Math.round((done / total) * 100);

      const textEl = document.getElementById('sidebar-progress-text');
      const barEl = document.getElementById('sidebar-progress-bar');
      if (textEl) textEl.textContent = `${pct}% (${done}/${total})`;
      if (barEl) barEl.style.width = `${pct}%`;

      const toggleBtn = document.getElementById('complete-toggle-btn');
      if (toggleBtn) {
        const isDone = state.completedSections.includes(state.currentSection);
        toggleBtn.className = `w-full sm:w-auto inline-flex items-center justify-center gap-2 px-5 py-2.5 text-sm font-semibold rounded-xl shadow-xs transition ${
          isDone
            ? 'bg-emerald-600 text-white hover:bg-emerald-700'
            : 'bg-white text-slate-800 border border-slate-300 hover:bg-slate-50'
        }`;
        toggleBtn.innerHTML = isDone
          ? '<span>✓ Completed (Click to Undo)</span>'
          : '<span>Mark Section Completed</span>';
      }
    }

    // =========================================================================
    // 4. SECTION RENDERERS (A–Z)
    // =========================================================================
    function renderCurrentSection() {
      if (activeAdminView) {
        renderAdminWorkspace();
        return;
      }

      document.getElementById('bottom-nav')?.classList.remove('hidden');
      const sec = SECTIONS.find(s => s.id === state.currentSection) || SECTIONS[0];

      const groupBadge = document.getElementById('topbar-group-badge');
      const codeEl = document.getElementById('topbar-section-code');
      const titleEl = document.getElementById('topbar-title');
      if (groupBadge) groupBadge.textContent = sec.group;
      if (codeEl) codeEl.textContent = `Section ${sec.id}`;
      if (titleEl) titleEl.textContent = sec.title;

      const idx = SECTIONS.findIndex(s => s.id === sec.id);
      const prevBtn = document.getElementById('prev-btn');
      const nextBtn = document.getElementById('next-btn');
      if (prevBtn) prevBtn.disabled = idx <= 0;
      if (nextBtn) nextBtn.disabled = idx >= SECTIONS.length - 1;

      updateProgressUI();

      const renderers = {
        A: renderSectionA,
        B: renderSectionB,
        C: renderSectionC,
        D: renderSectionD,
        E: renderSectionE,
        F: renderSectionF,
        G: renderSectionG,
        H: renderSectionH,
        I: renderSectionI,
        J: renderSectionJ,
        K: renderSectionK,
        L: renderSectionL,
        M: renderSectionM,
        N: renderSectionN,
        O: renderSectionO,
        P: renderSectionP,
        Q: renderSectionQ,
        R: renderSectionR,
        S: renderSectionS,
        T: renderSectionT,
        U: renderSectionU,
        V: renderSectionV,
        W: renderSectionW,
        X: renderSectionX,
        Y: renderSectionY,
        Z: renderSectionZ
      };

      const container = document.getElementById('section-content');
      if (container) {
        const fn = renderers[sec.id] || renderSectionA;
        container.innerHTML = fn();
      }
    }

    function renderSectionA() {
      const metadata = [
        ['Course Title', 'Instructional Leadership in the 21st Century'],
        ['Unit Title', 'Teacher Professional Learning, Coaching, and Collaboration'],
        ['Unit Number', 'Unit Four'],
        ['Duration', '5–7 Hours Online / Blended Study'],
        ['Assessment Total', '100 Marks (Quiz: 20 • Assignment: 50 • Reflection Journal: 30)'],
        ['Delivery Mode & LMS', 'Online and Blended • Moodle, Google Classroom, Microsoft Teams, Canvas, or LMS'],
        ['Prerequisite', 'Units One, Two, and Three'],
        ['Target Learners', 'Principals, Vice-Principals, Department Heads, Instructional Coaches, Supervisors, Mentor Teachers, Teachers, and Education Officers']
      ];

      return `
        <div class="bg-gradient-to-br from-slate-900 via-brand-900 to-indigo-950 text-white rounded-3xl p-6 sm:p-8 shadow-md">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span class="px-3 py-1 rounded-full text-xs font-bold bg-white/15 text-brand-100 border border-white/20">
              Section A • Module Cover Page
            </span>
            <span class="text-xs font-mono text-emerald-300 font-bold">Final Complete A–Z Online Module</span>
          </div>
          <h2 class="mt-4 text-2xl sm:text-3xl font-extrabold leading-tight">
            Unit Four: Teacher Professional Learning, Coaching, and Collaboration
          </h2>
          <p class="mt-2.5 text-xs sm:text-sm text-slate-200 leading-relaxed max-w-3xl">
            Brings together lecture notes, online activities, 50 discussion questions, 6 case studies, group planning, coaching role-plays, an auto-graded quiz, written assignment, reflection journal, assessment rubrics, AI-assisting tools, glossary, and references into one complete learning workspace.
          </p>
          <div class="mt-6 flex flex-wrap gap-3">
            <button type="button" onclick="selectSection('B')" class="px-4 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-slate-950 text-xs sm:text-sm font-extrabold transition shadow-xs">
              Start Unit Overview (Section B) →
            </button>
            <button type="button" onclick="selectSection('F')" class="px-4 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 text-white text-xs sm:text-sm font-bold border border-white/20 transition">
              Jump to Lesson 4.1 (Section F)
            </button>
          </div>
        </div>

        ${card(
          'Module Specifications & Learner Profile',
          'Course metadata for Unit Four',
          `
            <div class="overflow-x-auto rounded-xl border border-slate-200">
              <table class="w-full text-left border-collapse text-xs sm:text-sm">
                <tbody class="divide-y divide-slate-200">
                  ${metadata.map(([k, v]) => `
                    <tr class="hover:bg-slate-50">
                      <td class="py-3 px-4 font-bold text-slate-800 bg-slate-50/70 w-48">${escapeHtml(k)}</td>
                      <td class="py-3 px-4 text-slate-700">${escapeHtml(v)}</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          `,
          'Cover Metadata'
        )}
      `;
    }

    // --- SECTION B: UNIT OVERVIEW ---
    function renderSectionB() {
      return card(
        "Section B: Unit Overview",
        "Core philosophy and scope of Unit Four",
        `
          <div class="space-y-4 text-sm sm:text-base text-slate-700 leading-relaxed">
            <div class="p-4 rounded-xl bg-brand-50 border border-brand-200 text-brand-950 font-medium">
              Teachers improve when they receive useful feedback, opportunities to learn, time to collaborate, and support to apply new practices in their classrooms. One-off workshops rarely change teaching unless they are followed by coaching, peer learning, classroom application, and reflection.
            </div>
            <p>
              This unit focuses on how instructional leaders can build a culture of continuous professional learning. It covers:
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2">
              ${[
                "Adult learning principles (Andragogy)",
                "Evidence-based teacher needs identification",
                "Structured professional development planning",
                "Mentoring and instructional coaching",
                "Non-judgmental peer observation & feedback",
                "Professional Learning Communities (PLCs)",
                "Collaborative Lesson Study cycles",
                "Four-level evaluation of PD impact"
              ].map(topic => `
                <div class="flex items-center gap-2.5 p-3 rounded-xl bg-slate-50 border border-slate-200 text-sm font-medium text-slate-800">
                  <span class="w-2 h-2 rounded-full bg-brand-600 shrink-0"></span>
                  <span>${topic}</span>
                </div>
              `).join('')}
            </div>
          </div>
        `,
        "Overview"
      );
    }

    // --- SECTION C: UNIT LEARNING OUTCOMES ---
    function renderSectionC() {
      const checkedCount = state.checkedOutcomes.length;
      return card(
        "Section C: Unit Learning Outcomes",
        "Track your confidence across all 12 unit outcomes as you study",
        `
          <div class="mb-4 flex items-center justify-between bg-slate-50 p-3.5 rounded-xl border border-slate-200">
            <span class="text-xs sm:text-sm font-semibold text-slate-700">Self-Assessment Readiness Checklist</span>
            <span class="px-3 py-1 rounded-full text-xs font-bold bg-emerald-100 text-emerald-800">${checkedCount} / ${LEARNING_OUTCOMES.length} Mastered</span>
          </div>
          <p class="text-sm text-slate-600 mb-4">By the end of Unit Four, learners will be able to:</p>
          <div class="space-y-2.5">
            ${LEARNING_OUTCOMES.map((outcome, idx) => {
              const checked = state.checkedOutcomes.includes(idx);
              return `
                <label class="flex items-start gap-3 p-3.5 rounded-xl border cursor-pointer transition ${
                  checked ? 'bg-emerald-50/60 border-emerald-300' : 'bg-white border-slate-200 hover:bg-slate-50'
                }">
                  <input type="checkbox" ${checked ? 'checked' : ''} onchange="toggleOutcome(${idx})" class="mt-0.5 w-4 h-4 rounded text-brand-600 focus:ring-brand-500" />
                  <span class="text-xs font-bold text-slate-400 mt-0.5">${idx + 1}.</span>
                  <span class="text-sm ${checked ? 'text-slate-900 font-medium' : 'text-slate-700'}">${outcome}</span>
                </label>
              `;
            }).join('')}
          </div>
        `,
        "12 Outcomes"
      );
    }

    function toggleOutcome(idx) {
      const pos = state.checkedOutcomes.indexOf(idx);
      if (pos === -1) state.checkedOutcomes.push(idx);
      else state.checkedOutcomes.splice(pos, 1);
      saveState();
      renderCurrentSection();
    }

    // --- SECTION D: UNIT STRUCTURE ---
    function renderSectionD() {
      return card(
        "Section D: Complete Unit Structure (Sections A–Z)",
        "Click any row below to jump directly to that section",
        `
          <div class="overflow-x-auto rounded-xl border border-slate-200">
            <table class="w-full text-left border-collapse text-sm">
              <thead>
                <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                  <th class="py-3 px-4 font-bold w-24">Section</th>
                  <th class="py-3 px-4 font-bold">Content Title</th>
                  <th class="py-3 px-4 font-bold hidden sm:table-cell">Module Area</th>
                  <th class="py-3 px-4 font-bold text-right">Status</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200">
                ${SECTIONS.map(sec => {
                  const done = state.completedSections.includes(sec.id);
                  return `
                    <tr onclick="selectSection('${sec.id}')" class="hover:bg-brand-50/60 cursor-pointer transition">
                      <td class="py-2.5 px-4 font-mono font-bold text-brand-700">${sec.id}</td>
                      <td class="py-2.5 px-4 font-medium text-slate-900">${sec.title}</td>
                      <td class="py-2.5 px-4 text-xs text-slate-500 hidden sm:table-cell">${sec.group}</td>
                      <td class="py-2.5 px-4 text-right">
                        <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold ${
                          done ? 'bg-emerald-100 text-emerald-800' : 'bg-slate-100 text-slate-600'
                        }">
                          ${done ? 'Completed' : 'Open'}
                        </span>
                      </td>
                    </tr>
                  `;
                }).join('')}
              </tbody>
            </table>
          </div>
        `,
        "26 Sections"
      );
    }

    // --- SECTION E: REQUIRED ONLINE RESOURCES ---
    function renderSectionE() {
      const readings = [
        {
          title: "OECD, School Leadership for Developing Professional Learning Communities",
          desc: "Explains how instructional leadership supports teacher collaboration and reflective dialogue.",
          url: "http://www.oecd.org/en/publications/school-leadership-for-developing-professional-learning-communities_5jlr5798b937-en"
        },
        {
          title: "OECD, Teacher Professional Learning",
          desc: "Explains how collaborative communities and reflection can be integrated into teachers’ daily work.",
          url: "https://www.oecd.org/content/dam/oecd/en/publications/reports/2025/12/teacher-professional-learning_12638ac9/0cceeddf-en.pdf"
        },
        {
          title: "OECD, Unlocking High-Quality Teaching",
          desc: "Examines practices that support high-quality teaching, including collaboration and classroom interaction.",
          url: "https://www.oecd.org/en/publications/2025/04/unlocking-high-quality-teaching_808bd876.html"
        },
        {
          title: "OECD, Moving Towards More Evidence-Informed Practices",
          desc: "Discusses professional learning communities and evidence-informed teacher inquiry.",
          url: "https://www.oecd.org/en/publications/2025/04/unlocking-high-quality-teaching_808bd876/full-report/moving-towards-more-evidence-informed-practices_40a7f54a.html"
        }
      ];

      const videos = [
        { title: "Teacher Professional Development", url: "https://www.youtube.com/results?search_query=teacher+professional+development" },
        { title: "Instructional Coaching in Schools", url: "https://www.youtube.com/results?search_query=instructional+coaching+in+schools" },
        { title: "Professional Learning Communities in Schools", url: "https://www.youtube.com/results?search_query=professional+learning+communities+in+schools" },
        { title: "Peer Observation and Feedback", url: "https://www.youtube.com/results?search_query=peer+observation+and+feedback+teachers" }
      ];

      return `
        ${card(
          "Core Readings (OECD Publications)",
          "Foundational policy and research texts for Unit Four",
          `
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              ${readings.map((r, i) => `
                <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/60 flex flex-col justify-between gap-3">
                  <div>
                    <span class="text-xs font-bold text-brand-700">Reading ${i + 1}</span>
                    <h4 class="mt-1 text-sm font-bold text-slate-900">${r.title}</h4>
                    <p class="mt-1.5 text-xs text-slate-600 leading-relaxed">${r.desc}</p>
                  </div>
                  <a href="${r.url}" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs font-semibold text-brand-700 hover:text-brand-900">
                    <span>Access Resource</span>
                    <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
                  </a>
                </div>
              `).join('')}
            </div>
          `,
          "4 Core Readings"
        )}

        ${card(
          "Video Resources (Curated YouTube Searches)",
          "Watch practitioner demonstrations and leadership discussions",
          `
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              ${videos.map(v => `
                <a href="${v.url}" target="_blank" rel="noopener noreferrer" class="flex items-center justify-between p-4 rounded-xl border border-slate-200 hover:border-rose-300 hover:bg-rose-50/40 transition group">
                  <div class="flex items-center gap-3">
                    <div class="w-9 h-9 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center shrink-0">
                      <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
                    </div>
                    <div>
                      <div class="text-sm font-bold text-slate-900 group-hover:text-rose-700">${v.title}</div>
                      <div class="text-xs text-slate-500">YouTube Video Collection</div>
                    </div>
                  </div>
                  <svg class="w-4 h-4 text-slate-400 group-hover:text-rose-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
                </a>
              `).join('')}
            </div>
          `,
          "4 Video Topics"
        )}
      `;
    }

    // --- SECTION F: LESSON 4.1 ---
    function renderSectionF() {
      return `
        ${card(
          "4.1.1 Teachers Are the Key to Learning",
          "Lesson 4.1: Why Teacher Professional Learning Matters",
          `
            <p class="text-sm text-slate-700 mb-4 leading-relaxed">
              Teachers have a major influence on student learning. However, even experienced teachers need opportunities to learn, reflect, improve, and adapt their practice. Teacher professional learning helps teachers:
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              ${bulletList([
                "Improve subject knowledge.",
                "Strengthen teaching methods.",
                "Use assessment effectively.",
                "Support diverse learners."
              ])}
              ${bulletList([
                "Use technology appropriately.",
                "Reflect on classroom practice.",
                "Solve teaching challenges.",
                "Improve learner outcomes."
              ])}
            </div>
          `,
          "Lesson 4.1"
        )}

        ${card(
          "4.1.2 Professional Learning Is More Than Workshops",
          "Moving from isolated events to continuous classroom support",
          `
            <p class="text-sm text-slate-700 mb-4 leading-relaxed">
              Many schools organize workshops, but workshops alone do not always improve teaching. Teachers need follow-up support, opportunities to practice, feedback, and time to collaborate. Effective professional learning includes:
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
              ${[
                "Clear goals", "Practical activities", "Classroom application", "Coaching or mentoring",
                "Peer collaboration", "Reflection", "Follow-up support", "Evaluation of impact"
              ].map((item, i) => `
                <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs font-semibold text-slate-800">
                  <span class="text-brand-600 font-bold mr-1">${i + 1}.</span> ${item}
                </div>
              `).join('')}
            </div>
          `
        )}

        ${card(
          "4.1.3 Professional Learning Should Focus on Learning",
          "Starting with a student learning problem rather than a generic topic",
          `
            <div class="p-4 rounded-xl bg-amber-50 border border-amber-200 text-sm text-amber-950 mb-4">
              <strong>Shift in Mindset:</strong> Instead of saying, <em>“We will conduct a workshop on active learning,”</em> an instructional leader should ask:
            </div>
            ${bulletList([
              "Which learners are not participating?",
              "What teaching practices may be causing low participation?",
              "What evidence do we have?",
              "What specific teaching strategies do teachers need?",
              "How will we support teachers to apply the strategies?",
              "How will we know whether learner participation improves?"
            ], 'text-amber-600')}
          `
        )}

        ${card(
          "4.1.4 Role of Instructional Leaders",
          "Key leadership responsibilities in teacher professional learning",
          bulletList([
            "Identify teacher-learning needs.",
            "Plan relevant professional development.",
            "Create time for collaboration.",
            "Support classroom application.",
            "Provide coaching and feedback.",
            "Monitor impact.",
            "Recognize teacher growth.",
            "Build a culture of continuous learning."
          ], 'text-emerald-600')
        )}
      `;
    }

    // --- SECTION G: LESSON 4.2 ---
    function renderSectionG() {
      const principles = [
        ["Relevance", "Learning should connect to teachers’ real work", "Use classroom challenges as the focus"],
        ["Experience", "Teachers bring valuable experience", "Invite teachers to share strategies"],
        ["Active participation", "Adults learn by doing", "Use role-play, planning, and practice"],
        ["Collaboration", "Teachers learn from one another", "Use peer discussion and group work"],
        ["Feedback", "Adults improve through constructive feedback", "Use coaching conversations"],
        ["Application", "Learning should be applied in classrooms", "Ask teachers to try a new strategy"],
        ["Reflection", "Adults learn by reflecting on experience", "Use reflection journals"],
        ["Follow-up", "Learning needs continued support", "Conduct classroom follow-up visits"]
      ];

      return `
        ${card(
          "4.2.1 Adults Learn Differently",
          "Lesson 4.2: Adult Learning Principles (Andragogy)",
          `
            <p class="text-sm text-slate-700 mb-4 leading-relaxed">
              Teachers are adult learners. Professional development should respect their experience, expertise, and professional responsibilities. Adults learn best when learning is:
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              ${bulletList([
                "Relevant to their work.",
                "Practical and applicable.",
                "Respectful and collaborative.",
                "Based on real classroom problems."
              ])}
              ${bulletList([
                "Interactive and participatory.",
                "Supported by feedback.",
                "Connected to follow-up practice.",
                "Evaluated for impact."
              ])}
            </div>
          `,
          "Lesson 4.2"
        )}

        ${card(
          "4.2.2 Principles of Adult Learning",
          "Eight core principles and practical school examples",
          `
            <div class="overflow-x-auto rounded-xl border border-slate-200">
              <table class="w-full text-left border-collapse text-sm">
                <thead>
                  <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                    <th class="py-3 px-4 font-bold">Principle</th>
                    <th class="py-3 px-4 font-bold">Meaning</th>
                    <th class="py-3 px-4 font-bold">Practical Example</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  ${principles.map(row => `
                    <tr class="hover:bg-slate-50">
                      <td class="py-3 px-4 font-bold text-brand-700">${row[0]}</td>
                      <td class="py-3 px-4 text-slate-700">${row[1]}</td>
                      <td class="py-3 px-4 text-slate-600">${row[2]}</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          `
        )}

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          ${card(
            "4.2.3 Common Problems in PD",
            "Why traditional PD initiatives fail",
            bulletList([
              "Too theoretical.",
              "Not connected to classroom practice.",
              "One-off and unsupported.",
              "Not based on teacher needs.",
              "Delivered without participation.",
              "Not followed by coaching.",
              "Not evaluated for impact.",
              "Focused on compliance rather than learning."
            ], 'text-rose-600')
          )}
          ${card(
            "4.2.4 Effective Professional Development",
            "Essential components of high-impact PD",
            bulletList([
              "A clear learning goal.",
              "Identification of teacher needs.",
              "Practical demonstration.",
              "Opportunities to practice.",
              "Peer collaboration.",
              "Classroom application.",
              "Coaching and feedback.",
              "Reflection & Evaluation of impact."
            ], 'text-emerald-600')
          )}
        </div>
      `;
    }

    // --- SECTION H: LESSON 4.3 ---
    function renderSectionH() {
      const areas = [
        "Classroom observation", "Student assessment", "Lesson plans", "Student work",
        "Teacher self-assessment", "Teacher interviews", "Attendance data", "Parent feedback"
      ];
      return `
        ${card(
          "4.3.1 & 4.3.2 Why Identify Needs & Sources of Evidence",
          "Lesson 4.3: Identifying Teacher-Learning Needs",
          `
            <p class="text-sm text-slate-700 mb-4 leading-relaxed">
              Professional development should respond to real needs. Leaders should not choose topics based only on personal interest, external requirements, or available trainers. Instructional leaders can identify teacher-learning needs from:
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              ${bulletList([
                "Classroom observations.",
                "Student assessment results.",
                "Lesson plans.",
                "Student work.",
                "Teacher self-assessment."
              ])}
              ${bulletList([
                "Teacher interviews.",
                "Focus-group discussions.",
                "Attendance and participation data.",
                "Parent feedback.",
                "School improvement priorities."
              ])}
            </div>
          `,
          "Lesson 4.3"
        )}

        ${card(
          "4.3.3 Needs-Assessment Questions & 4.3.5 Grade 4 Reading Example",
          "Diagnostic inquiry and applied school illustration",
          `
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <h4 class="text-sm font-bold text-slate-900 mb-3">Key Needs-Assessment Questions</h4>
                ${bulletList([
                  "What learning problems are learners facing?",
                  "Which teaching practices need improvement?",
                  "Which teachers need support?",
                  "What knowledge or skills do teachers need?",
                  "What resources are available?",
                  "What barriers may affect implementation?",
                  "How will we know whether professional learning has worked?"
                ])}
              </div>
              <div class="p-4 rounded-xl bg-brand-50 border border-brand-200">
                <h4 class="text-sm font-bold text-brand-900 mb-2">4.3.5 Practical Example: Grade 4 Reading Comprehension</h4>
                <p class="text-xs text-brand-800 mb-3 leading-relaxed">
                  If many Grade 4 learners struggle with reading comprehension, the school may identify a need for teacher learning in:
                </p>
                ${bulletList([
                  "Asking comprehension questions.",
                  "Teaching vocabulary.",
                  "Using discussion strategies.",
                  "Using graphic organizers.",
                  "Providing feedback.",
                  "Monitoring reading progress."
                ], 'text-brand-700')}
              </div>
            </div>
          `
        )}

        ${card(
          "4.3.4 Needs-Assessment Template",
          "Reference structure (interactive version available in Section P)",
          `
            <div class="overflow-x-auto rounded-xl border border-slate-200">
              <table class="w-full text-left border-collapse text-sm">
                <thead>
                  <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                    <th class="py-2.5 px-4 font-bold">Area</th>
                    <th class="py-2.5 px-4 font-bold">Evidence Collected</th>
                    <th class="py-2.5 px-4 font-bold">Need Identified</th>
                    <th class="py-2.5 px-4 font-bold">Possible Professional-Learning Action</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  ${areas.map(area => `
                    <tr>
                      <td class="py-2.5 px-4 font-semibold text-slate-800">${area}</td>
                      <td class="py-2.5 px-4 text-slate-400 italic text-xs">[Record data source]</td>
                      <td class="py-2.5 px-4 text-slate-400 italic text-xs">[Specify skill/practice gap]</td>
                      <td class="py-2.5 px-4 text-slate-400 italic text-xs">[Specify PD & coaching support]</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          `
        )}
      `;
    }

    // --- SECTION I: LESSON 4.4 ---
    function renderSectionI() {
      const exampleRows = [
        ["Learning need", "Teachers need strategies to improve reading comprehension"],
        ["Goal", "Improve Grade 4 learners’ reading comprehension"],
        ["Target teachers", "Grade 4 teachers"],
        ["Activities", "Workshop, demonstration lesson, peer observation, coaching"],
        ["Timeline", "One term"],
        ["Responsible person", "Principal, reading coordinator, Grade 4 teachers"],
        ["Resources", "Reading texts, graphic organizers, question cards"],
        ["Follow-up support", "Classroom visits and coaching"],
        ["Success indicators", "Improved comprehension scores and learner participation"],
        ["Evaluation method", "Pre- and post-assessment, observation, teacher reflection"]
      ];

      return `
        ${card(
          "4.4.1 & 4.4.3 Professional-Development Plan & Worked Example",
          "Lesson 4.4: Designing Professional Development",
          `
            <p class="text-sm text-slate-700 mb-4">
              A complete professional-development plan translates diagnosed needs into structured, supported action over time. Below is the 10-element template illustrated with the <strong>Grade 4 Reading Comprehension</strong> example:
            </p>
            <div class="overflow-x-auto rounded-xl border border-slate-200">
              <table class="w-full text-left border-collapse text-sm">
                <thead>
                  <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                    <th class="py-3 px-4 font-bold w-48">Plan Item</th>
                    <th class="py-3 px-4 font-bold">Worked Example: Improving Reading Comprehension</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  ${exampleRows.map(r => `
                    <tr class="hover:bg-slate-50">
                      <td class="py-2.5 px-4 font-bold text-brand-700">${r[0]}</td>
                      <td class="py-2.5 px-4 text-slate-700">${r[1]}</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          `,
          "Lesson 4.4"
        )}

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          ${card(
            "4.4.4 Types of Professional Development",
            "Diverse formats beyond traditional workshops",
            `
              <div class="flex flex-wrap gap-2">
                ${[
                  "Workshops", "Seminars", "Demonstration lessons", "Peer observation",
                  "Coaching", "Mentoring", "Lesson study", "Professional learning communities",
                  "Online courses", "Self-directed learning", "Action research",
                  "Teacher exchange visits", "Collaborative planning"
                ].map(t => `<span class="px-3 py-1.5 rounded-xl bg-slate-100 text-slate-800 text-xs font-semibold border border-slate-200">${t}</span>`).join('')}
              </div>
            `
          )}
          ${card(
            "4.4.5 Follow-Up Support",
            "Essential mechanisms to ensure classroom transfer",
            bulletList([
              "Classroom visits.",
              "Coaching conversations.",
              "Peer observation.",
              "Sharing examples of student work.",
              "Reflection meetings.",
              "Collaborative planning.",
              "Feedback on lesson plans.",
              "Reviewing learner progress."
            ], 'text-emerald-600')
          )}
        </div>
      `;
    }

    // --- SECTION J: LESSON 4.5 ---
    function renderSectionJ() {
      const comparison = [
        ["Broader support", "Focused on a specific goal"],
        ["Often longer-term", "Often short-term or ongoing"],
        ["Shares experience and advice", "Uses questions and reflection"],
        ["Supports professional growth", "Improves specific practice"],
        ["May include personal and professional support", "Focuses on teaching and learning"]
      ];

      const cycleSteps = [
        "1. Identify a goal.", "2. Discuss the lesson.", "3. Observe the lesson.", "4. Analyze evidence.",
        "5. Give feedback.", "6. Agree on next steps.", "7. Follow up.", "8. Review progress."
      ];

      return `
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          ${card(
            "4.5.1 What Is Mentoring?",
            "Holistic guidance for professional growth",
            `
              <p class="text-sm text-slate-700 mb-3">Mentoring is a supportive relationship in which an experienced teacher or leader guides a less experienced teacher. Mentoring may include:</p>
              ${bulletList([
                "Orientation to the school.",
                "Support with lesson planning.",
                "Classroom-management advice.",
                "Emotional support.",
                "Professional guidance & sharing experience."
              ])}
            `,
            "Lesson 4.5"
          )}
          ${card(
            "4.5.2 What Is Coaching?",
            "Targeted, inquiry-driven practice improvement",
            `
              <p class="text-sm text-slate-700 mb-3">Coaching is a focused process that helps a teacher improve a specific teaching practice. Coaching usually includes:</p>
              ${bulletList([
                "Identifying a goal.",
                "Observing practice.",
                "Giving evidence-based feedback.",
                "Asking reflective questions.",
                "Agreeing on next steps & follow-up support."
              ], 'text-emerald-600')}
            `
          )}
        </div>

        ${card(
          "4.5.3 Difference Between Mentoring and Coaching",
          "Side-by-side comparison",
          `
            <div class="overflow-x-auto rounded-xl border border-slate-200">
              <table class="w-full text-left border-collapse text-sm">
                <thead>
                  <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                    <th class="py-3 px-4 font-bold w-1/2">Mentoring</th>
                    <th class="py-3 px-4 font-bold w-1/2">Coaching</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  ${comparison.map(row => `
                    <tr>
                      <td class="py-2.5 px-4 text-slate-700">${row[0]}</td>
                      <td class="py-2.5 px-4 text-brand-800 font-medium">${row[1]}</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          `
        )}

        ${card(
          "4.5.4 Coaching Conversation Cycle & 4.5.6 Coaching Feedback Model",
          "Structured 8-step cycle and 5-step strengths-based feedback protocol",
          `
            <h4 class="text-sm font-bold text-slate-900 mb-3">8-Step Coaching Conversation Cycle</h4>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 mb-6">
              ${cycleSteps.map(step => `
                <div class="p-3 rounded-xl bg-brand-50 border border-brand-200 text-xs font-bold text-brand-900">${step}</div>
              `).join('')}
            </div>

            <h4 class="text-sm font-bold text-slate-900 mb-3">4.5.6 Coaching Feedback Model (5-Step Script)</h4>
            <div class="space-y-2.5">
              ${[
                ["1. Strength", "“I noticed that you used group work effectively.”", "bg-emerald-50 border-emerald-200 text-emerald-950"],
                ["2. Evidence", "“Learners discussed the question and shared answers.”", "bg-slate-50 border-slate-200 text-slate-800"],
                ["3. Area for growth", "“Some learners did not have a clear role.”", "bg-amber-50 border-amber-200 text-amber-950"],
                ["4. Suggestion", "“Next time, assign roles such as leader, recorder, and presenter.”", "bg-brand-50 border-brand-200 text-brand-950"],
                ["5. Next step", "“Would you like to try this in your next lesson?”", "bg-indigo-50 border-indigo-200 text-indigo-950"]
              ].map(item => `
                <div class="p-3.5 rounded-xl border ${item[2]} text-sm flex flex-col sm:flex-row sm:items-center gap-1 sm:gap-3">
                  <span class="font-bold shrink-0 w-36">${item[0]}:</span>
                  <span>${item[1]}</span>
                </div>
              `).join('')}
            </div>
          `
        )}

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          ${card(
            "4.5.5 Effective Coaching Questions",
            "Prompts that stimulate teacher reflection",
            bulletList([
              "What would you like to improve in your teaching?",
              "What went well in the lesson?",
              "What evidence shows that learners learned?",
              "What challenges did you notice?",
              "What could you try next time?",
              "How can I support you?",
              "What will you do before the next lesson?",
              "How will you know whether the strategy worked?"
            ])
          )}
          ${card(
            "4.5.7 Role of Instructional Leaders",
            "Sustaining coaching systems across the school",
            bulletList([
              "Creating time for coaching.",
              "Training coaches and mentors.",
              "Matching mentors with teachers.",
              "Monitoring coaching conversations.",
              "Protecting confidentiality.",
              "Recognizing progress.",
              "Building trust."
            ], 'text-emerald-600')
          )}
        </div>
      `;
    }

    // --- SECTION K: LESSON 4.6 ---
    function renderSectionK() {
      const obsAreas = [
        "Learning objective", "Learner engagement", "Questioning", "Group work",
        "Use of materials", "Formative assessment", "Classroom management", "Inclusion", "Feedback to learners"
      ];
      return `
        ${card(
          "4.6.1 What Is Peer Observation? & 4.6.2 Benefits",
          "Lesson 4.6: Peer Observation and Feedback",
          `
            <p class="text-sm text-slate-700 mb-4 leading-relaxed">
              Peer observation is when teachers observe one another’s lessons to learn, share strategies, and improve practice. Peer observation should be <strong>voluntary where possible, focused on improvement, respectful, confidential, based on agreed criteria, and followed by constructive feedback</strong>.
            </p>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <h4 class="text-sm font-bold text-slate-900 mb-2.5">Benefits of Peer Observation</h4>
                ${bulletList([
                  "See different teaching methods.",
                  "Reflect on their own practice.",
                  "Share effective strategies.",
                  "Build professional trust.",
                  "Improve classroom practice.",
                  "Learn from colleagues."
                ])}
              </div>
              <div>
                <h4 class="text-sm font-bold text-slate-900 mb-2.5">4.6.3 7-Step Peer-Observation Cycle</h4>
                ${bulletList([
                  "1. Agree on a focus.",
                  "2. Conduct a pre-observation meeting.",
                  "3. Observe the lesson.",
                  "4. Record evidence.",
                  "5. Hold a feedback conversation.",
                  "6. Agree on next steps.",
                  "7. Follow up."
                ], 'text-emerald-600')}
              </div>
            </div>
          `,
          "Lesson 4.6"
        )}

        ${card(
          "4.6.4 Peer-Observation Form",
          "Standard classroom evidence-recording tool",
          `
            <div class="overflow-x-auto rounded-xl border border-slate-200">
              <table class="w-full text-left border-collapse text-sm">
                <thead>
                  <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                    <th class="py-2.5 px-4 font-bold">Observation Area</th>
                    <th class="py-2.5 px-4 font-bold">Evidence Observed</th>
                    <th class="py-2.5 px-4 font-bold">Strength</th>
                    <th class="py-2.5 px-4 font-bold">Area for Improvement</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  ${obsAreas.map(area => `
                    <tr>
                      <td class="py-2.5 px-4 font-semibold text-slate-800">${area}</td>
                      <td class="py-2.5 px-4 text-xs text-slate-400 italic">[Objective notes]</td>
                      <td class="py-2.5 px-4 text-xs text-slate-400 italic">[What worked well]</td>
                      <td class="py-2.5 px-4 text-xs text-slate-400 italic">[Next step suggestion]</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          `
        )}

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          ${card(
            "4.6.5 Feedback Rules",
            "Seven golden rules for constructive peer feedback",
            bulletList(["Specific", "Respectful", "Evidence-based", "Constructive", "Focused on improvement", "Confidential", "Actionable"])
          )}
          ${card(
            "4.6.6 Role of Instructional Leaders",
            "Enabling peer observation across departments",
            bulletList([
              "Explaining its purpose.",
              "Providing observation tools.",
              "Creating time (class coverage).",
              "Pairing teachers strategically.",
              "Training teachers in feedback.",
              "Monitoring participation.",
              "Celebrating learning."
            ], 'text-emerald-600')
          )}
        </div>
      `;
    }

    // --- SECTION L: LESSON 4.7 ---
    function renderSectionL() {
      const agenda = [
        ["0:00–0:10", "Review previous action"],
        ["0:10–0:25", "Share evidence of student learning"],
        ["0:25–0:40", "Identify challenges and successful strategies"],
        ["0:40–0:55", "Plan next classroom action"],
        ["0:55–1:00", "Assign responsibilities and set next meeting"]
      ];

      return `
        ${card(
          "4.7.1 & 4.7.2 Professional Learning Communities (PLCs)",
          "Lesson 4.7: Collaborative inquiry focused on student learning",
          `
            <p class="text-sm text-slate-700 mb-4 leading-relaxed">
              A <strong>Professional Learning Community (PLC)</strong> is a group of teachers who meet regularly to improve teaching and learning through collaboration, reflection, and shared inquiry.
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
              ${[
                "Shared goals", "Regular meetings", "Focus on student learning",
                "Collaborative inquiry", "Open discussion", "Mutual trust",
                "Shared responsibility", "Evidence-based reflection", "Action and follow-up"
              ].map(f => `
                <div class="p-3 rounded-xl bg-brand-50/70 border border-brand-200 text-xs font-bold text-brand-900 text-center">${f}</div>
              `).join('')}
            </div>
          `,
          "Lesson 4.7"
        )}

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          ${card(
            "4.7.3 9-Step PLC Meeting Cycle",
            "Continuous inquiry loop",
            bulletList([
              "1. Identify a learning problem.",
              "2. Examine student evidence.",
              "3. Share teaching strategies.",
              "4. Plan an action.",
              "5. Apply the strategy in classrooms.",
              "6. Bring back evidence.",
              "7. Reflect on results.",
              "8. Adjust practice.",
              "9. Continue improvement."
            ])
          )}
          ${card(
            "4.7.4 Standard 60-Minute PLC Agenda",
            "Time-boxed structure for productive meetings",
            `
              <div class="overflow-x-auto rounded-xl border border-slate-200">
                <table class="w-full text-left border-collapse text-sm">
                  <thead>
                    <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                      <th class="py-2.5 px-4 font-bold w-28">Time</th>
                      <th class="py-2.5 px-4 font-bold">Activity</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-200">
                    ${agenda.map(row => `
                      <tr>
                        <td class="py-2.5 px-4 font-mono font-bold text-brand-700 text-xs">${row[0]}</td>
                        <td class="py-2.5 px-4 text-slate-800">${row[1]}</td>
                      </tr>
                    `).join('')}
                  </tbody>
                </table>
              </div>
            `
          )}
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          ${card(
            "4.7.5 PLC Discussion Questions",
            "Guiding prompts for team inquiry",
            bulletList([
              "What are learners struggling with?",
              "What evidence do we have?",
              "What strategies have we tried?",
              "What worked? What did not work?",
              "What will we try next?",
              "Who will try it & when will we review progress?"
            ])
          )}
          ${card(
            "4.7.6 Role of Instructional Leaders",
            "Protecting and empowering PLCs",
            bulletList([
              "Creating time for meetings.",
              "Providing meeting space.",
              "Supporting teacher leadership.",
              "Participating without dominating.",
              "Providing resources.",
              "Monitoring progress & recognizing collaboration.",
              "Protecting meeting time from administrative announcements."
            ], 'text-emerald-600')
          )}
        </div>
      `;
    }

    // --- SECTION M: LESSON 4.8 ---
    function renderSectionM() {
      const steps = [
        "1. Identify a learning goal.", "2. Plan a research lesson.", "3. Teach the lesson.", "4. Observe learner learning.",
        "5. Discuss evidence.", "6. Revise the lesson.", "7. Teach the revised lesson.", "8. Reflect and share learning."
      ];
      return `
        ${card(
          "4.8.1 & 4.8.2 What Is Lesson Study & The 8-Step Cycle",
          "Lesson 4.8: Collaborative Lesson Planning, Observation, and Refinement",
          `
            <p class="text-sm text-slate-700 mb-4 leading-relaxed">
              <strong>Lesson study</strong> is a collaborative process in which teachers plan, observe, discuss, and improve a lesson together—shifting the focus from evaluating an individual teacher to studying how students learn.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
              ${steps.map(s => `
                <div class="p-3 rounded-xl bg-indigo-50 border border-indigo-200 text-xs font-bold text-indigo-950">${s}</div>
              `).join('')}
            </div>
          `,
          "Lesson 4.8"
        )}

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          ${card(
            "4.8.3 Benefits of Lesson Study",
            "Why teams use research lessons",
            bulletList([
              "Focus on learner learning.",
              "Plan lessons collaboratively.",
              "Observe how learners respond.",
              "Identify misconceptions.",
              "Improve teaching strategies.",
              "Build professional trust.",
              "Share expertise."
            ])
          )}
          ${card(
            "4.8.4 Lesson-Study Observation Focus",
            "What peer observers record during the research lesson",
            bulletList([
              "Learner participation.",
              "Learner understanding.",
              "Learner questions.",
              "Learner errors.",
              "Group work.",
              "Teacher questioning.",
              "Use of materials.",
              "Evidence of learning."
            ], 'text-indigo-600')
          )}
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          ${card(
            "4.8.5 Lesson-Study Reflection Questions",
            "Post-lesson debriefing prompts",
            bulletList([
              "What did learners learn?",
              "What evidence shows learning?",
              "Which learners struggled?",
              "Why did some learners struggle?",
              "What teaching strategies worked?",
              "What should be changed in the lesson?",
              "What will we do next?"
            ])
          )}
          ${card(
            "4.8.6 Role of Instructional Leaders",
            "Supporting lesson study teams",
            bulletList([
              "Creating time.",
              "Supporting teacher teams.",
              "Providing resources.",
              "Participating as observers.",
              "Encouraging reflection.",
              "Recognizing teacher learning.",
              "Sharing results across the school."
            ], 'text-emerald-600')
          )}
        </div>
      `;
    }

    // --- SECTION N: LESSON 4.9 ---
    function renderSectionN() {
      const levels = [
        ["Level 1: Reaction", "Did teachers find the activity useful?", "Feedback forms, discussion"],
        ["Level 2: Learning", "Did teachers gain knowledge or skills?", "Quizzes, reflections, lesson plans"],
        ["Level 3: Application", "Are teachers using new practices?", "Classroom observation, lesson plans"],
        ["Level 4: Impact", "Has student learning improved?", "Assessment data, student work"]
      ];

      return `
        ${card(
          "4.9.1 & 4.9.2 Levels of Evaluating Professional Learning",
          "Lesson 4.9: Measuring Changes in Teaching and Student Outcomes",
          `
            <p class="text-sm text-slate-700 mb-4 leading-relaxed">
              Evaluation helps leaders know whether professional development is improving teaching and learning rather than merely counting workshop attendance.
            </p>
            <div class="overflow-x-auto rounded-xl border border-slate-200">
              <table class="w-full text-left border-collapse text-sm">
                <thead>
                  <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                    <th class="py-3 px-4 font-bold">Evaluation Level</th>
                    <th class="py-3 px-4 font-bold">Core Evaluation Question</th>
                    <th class="py-3 px-4 font-bold">Sources of Evidence</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  ${levels.map(row => `
                    <tr class="hover:bg-slate-50">
                      <td class="py-3 px-4 font-bold text-brand-700">${row[0]}</td>
                      <td class="py-3 px-4 text-slate-800 font-medium">${row[1]}</td>
                      <td class="py-3 px-4 text-slate-600">${row[2]}</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          `,
          "Lesson 4.9"
        )}

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          ${card(
            "4.9.3 Evaluation Tools",
            "Instruments for collecting evidence",
            bulletList([
              "Feedback forms", "Reflection journals", "Classroom observations",
              "Lesson-plan review", "Student-work analysis", "Assessment data",
              "Teacher interviews & focus groups", "PLC meeting records"
            ])
          )}
          ${card(
            "4.9.4 Evaluation Questions",
            "Guiding review inquiries",
            bulletList([
              "Did teachers participate actively?",
              "Did teachers learn new strategies?",
              "Are teachers applying strategies?",
              "Has learner engagement improved?",
              "Has learner achievement improved?",
              "What barriers remain & what support is needed?",
              "Should the program continue, change, or stop?"
            ])
          )}
          ${card(
            "4.9.5 Role of Leaders",
            "Leading evidence-based evaluation",
            bulletList([
              "Setting clear indicators.",
              "Collecting evidence.",
              "Observing classrooms.",
              "Reviewing learner data.",
              "Holding follow-up meetings.",
              "Providing feedback.",
              "Adjusting support & sharing results."
            ], 'text-emerald-600')
          )}
        </div>
      `;
    }

    // --- SECTION O: LESSON 4.10 ---
    function renderSectionO() {
      return `
        ${card(
          "4.10.1 & 4.10.2 What Is Collaborative Culture & Characteristics",
          "Lesson 4.10: Building a Collaborative School Culture",
          `
            <p class="text-sm text-slate-700 mb-4 leading-relaxed">
              <strong>Collaborative culture</strong> is a school culture in which teachers trust one another, share ideas, discuss challenges, observe lessons, and work together to improve learning.
            </p>
            <div class="grid grid-cols-3 sm:grid-cols-5 gap-2.5">
              ${[
                "Trust", "Respect", "Open communication", "Shared goals", "Teacher leadership",
                "Collective responsibility", "Continuous learning", "Recognition", "Psychological safety"
              ].map(c => `
                <div class="p-3 rounded-xl bg-emerald-50 border border-emerald-200 text-xs font-bold text-emerald-900 text-center">${c}</div>
              `).join('')}
            </div>
          `,
          "Lesson 4.10"
        )}

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          ${card(
            "4.10.3 Barriers to Collaboration",
            "Obstacles leaders must diagnose",
            bulletList([
              "Lack of time.",
              "Lack of trust.",
              "Fear of criticism.",
              "Competition among teachers.",
              "Poor leadership.",
              "Lack of resources.",
              "Heavy workload.",
              "Unclear goals.",
              "Weak communication."
            ], 'text-rose-600')
          )}
          ${card(
            "4.10.4 Strategies to Build Collaboration",
            "Practical cultural levers",
            bulletList([
              "Create regular meeting time.",
              "Establish clear meeting norms.",
              "Encourage teacher leadership.",
              "Use peer observation.",
              "Support PLCs.",
              "Recognize collaboration.",
              "Address conflict respectfully.",
              "Share success stories.",
              "Involve teachers in decision-making."
            ])
          )}
          ${card(
            "4.10.5 Role of Instructional Leaders",
            "Modeling and sustaining trust",
            bulletList([
              "Modeling collaborative behavior.",
              "Creating safe spaces for discussion.",
              "Encouraging teacher voice.",
              "Supporting teacher leadership.",
              "Providing time and resources.",
              "Recognizing teacher effort.",
              "Addressing barriers.",
              "Celebrating collective progress."
            ], 'text-emerald-600')
          )}
        </div>
      `;
    }

    // --- SECTION P: ONLINE ACTIVITIES (1-6) ---
    function renderSectionP() {
      const needsAreas = [
        "Classroom observation", "Student assessment", "Lesson plans", "Student work",
        "Teacher self-assessment", "Teacher interviews", "Attendance data", "Parent feedback"
      ];
      const pdItems = [
        "Learning need", "Goal", "Target teachers", "Activities", "Timeline",
        "Responsible person", "Resources", "Follow-up support", "Success indicators", "Evaluation method"
      ];
      const coachingPrompts = [
        "1. Opening question", "2. Observation focus", "3. Feedback statement",
        "4. Reflective question", "5. Next step", "6. Follow-up plan"
      ];
      const peerObsFields = [
        "1. Teacher name", "2. Class and subject", "3. Lesson objective", "4. Observation focus",
        "5. Evidence of learner engagement", "6. Evidence of learning", "7. Strengths",
        "8. Areas for improvement", "9. Suggestions", "10. Follow-up action"
      ];
      const plcAgenda = [
        ["0:00–0:10", "Review previous action"],
        ["0:10–0:25", "Share evidence of student learning"],
        ["0:25–0:40", "Identify challenges and successful strategies"],
        ["0:40–0:55", "Plan next classroom action"],
        ["0:55–1:00", "Assign responsibilities and set next meeting"]
      ];
      const webinarAgenda = [
        ["0:00–0:10", "Welcome and objectives"],
        ["0:10–0:25", "Mini-lecture: Adult learning and professional development"],
        ["0:25–0:45", "Coaching role-play"],
        ["0:45–1:05", "PLC planning activity"],
        ["1:05–1:20", "Group presentations"],
        ["1:20–1:30", "Reflection and assignment briefing"]
      ];

      return `
        <div class="bg-brand-50 border border-brand-200 rounded-2xl p-4 flex flex-wrap items-center justify-between gap-3">
          <div class="text-xs sm:text-sm text-brand-950">
            <strong>Interactive Lab:</strong> Complete Activities 1–6 below. All entries save automatically to your browser and can be exported anytime.
          </div>
          <button onclick="exportActivitiesText()" class="px-4 py-2 rounded-xl bg-brand-600 text-white text-xs font-semibold hover:bg-brand-700 transition shrink-0">
            Copy All Completed Activities
          </button>
        </div>

        ${card(
          "Activity 1: Teacher-Learning Needs Assessment",
          "Fill in school evidence, identified needs, and proposed PD actions",
          `
            <div class="overflow-x-auto rounded-xl border border-slate-200">
              <table class="w-full text-left border-collapse text-xs sm:text-sm">
                <thead>
                  <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                    <th class="py-2.5 px-3 font-bold w-40">Area</th>
                    <th class="py-2.5 px-3 font-bold">Evidence Collected</th>
                    <th class="py-2.5 px-3 font-bold">Need Identified</th>
                    <th class="py-2.5 px-3 font-bold">Possible PD Action</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  ${needsAreas.map((area, idx) => `
                    <tr>
                      <td class="py-2 px-3 font-semibold text-slate-800">${area}</td>
                      ${['ev', 'need', 'act'].map(col => {
                        const key = `act1_${idx}_${col}`;
                        return `<td class="p-1.5"><input type="text" value="${escapeHtml(state.activityInputs[key] || '')}" oninput="saveActivityInput('${key}', this.value)" placeholder="Enter..." class="w-full px-2.5 py-1.5 text-xs border border-slate-200 rounded-lg focus:ring-2 focus:ring-brand-500 focus:outline-none" /></td>`;
                      }).join('')}
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          `,
          "Activity 1"
        )}

        ${card(
          "Activity 2: Professional-Development Plan Builder",
          "Draft a structured PD plan for a priority need in your school",
          `
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              ${pdItems.map((item, idx) => {
                const key = `act2_${idx}`;
                return `
                  <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">${item}</label>
                    <input type="text" value="${escapeHtml(state.activityInputs[key] || '')}" oninput="saveActivityInput('${key}', this.value)" placeholder="Specify ${item.toLowerCase()}..." class="w-full px-3 py-2 text-xs border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
                  </div>
                `;
              }).join('')}
            </div>
          `,
          "Activity 2"
        )}

        ${card(
          "Activity 3: Coaching Conversation Practice",
          "Prepare a coaching conversation for a teacher who wants to improve learner participation",
          `
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              ${coachingPrompts.map((prompt, idx) => {
                const key = `act3_${idx}`;
                return `
                  <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">${prompt}</label>
                    <textarea rows="2" oninput="saveActivityInput('${key}', this.value)" placeholder="Draft your script for ${prompt.toLowerCase()}..." class="w-full px-3 py-2 text-xs border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none">${escapeHtml(state.activityInputs[key] || '')}</textarea>
                  </div>
                `;
              }).join('')}
            </div>
          `,
          "Activity 3"
        )}

        ${card(
          "Activity 4: Peer-Observation Form",
          "Customize or complete a 10-point peer-observation record for your school",
          `
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              ${peerObsFields.map((field, idx) => {
                const key = `act4_${idx}`;
                return `
                  <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">${field}</label>
                    <input type="text" value="${escapeHtml(state.activityInputs[key] || '')}" oninput="saveActivityInput('${key}', this.value)" placeholder="Enter details..." class="w-full px-3 py-2 text-xs border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
                  </div>
                `;
              }).join('')}
            </div>
          `,
          "Activity 4"
        )}

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          ${card(
            "Activity 5: PLC Meeting Plan (60 Mins)",
            "Plan specific facilitator notes for each agenda block",
            `
              <div class="space-y-3">
                ${plcAgenda.map((row, idx) => {
                  const key = `act5_${idx}`;
                  return `
                    <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
                      <div class="flex items-center justify-between text-xs font-bold mb-1.5">
                        <span class="text-slate-800">${row[1]}</span>
                        <span class="font-mono text-brand-700">${row[0]}</span>
                      </div>
                      <input type="text" value="${escapeHtml(state.activityInputs[key] || '')}" oninput="saveActivityInput('${key}', this.value)" placeholder="Facilitator prompts / evidence to review..." class="w-full px-2.5 py-1.5 text-xs bg-white border border-slate-300 rounded-lg focus:ring-2 focus:ring-brand-500 focus:outline-none" />
                    </div>
                  `;
                }).join('')}
              </div>
            `,
            "Activity 5"
          )}

          ${card(
            "Activity 6: Live Webinar Schedule (90 Mins)",
            "Synchronous blended session guide & participant notes",
            `
              <div class="space-y-2.5 mb-4">
                ${webinarAgenda.map(row => `
                  <div class="flex items-center justify-between p-2.5 rounded-xl bg-slate-50 border border-slate-200 text-xs">
                    <span class="font-medium text-slate-800">${row[1]}</span>
                    <span class="font-mono font-bold text-indigo-700 shrink-0 ml-2">${row[0]}</span>
                  </div>
                `).join('')}
              </div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Live Webinar Takeaways & Notes</label>
              <textarea rows="3" oninput="saveActivityInput('act6_notes', this.value)" placeholder="Record key takeaways from your live webinar session..." class="w-full px-3 py-2 text-xs border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none">${escapeHtml(state.activityInputs['act6_notes'] || '')}</textarea>
            `,
            "Activity 6"
          )}
        </div>
      `;
    }

    function saveActivityInput(key, val) {
      state.activityInputs[key] = val;
      saveState();
    }

    function exportActivitiesText() {
      let out = "UNIT FOUR: ONLINE ACTIVITIES PORTFOLIO\n=====================================\n\n";
      Object.keys(state.activityInputs).forEach(k => {
        if (state.activityInputs[k].trim()) {
          out += `[${k}]: ${state.activityInputs[k].trim()}\n`;
        }
      });
      copyTextToClipboard(out, 'All completed activity notes copied!');
    }

    // --- SECTION Q: DISCUSSION QUESTIONS (50 QUESTIONS) ---
    function renderSectionQ() {
      const activeCat = DISCUSSION_CATEGORIES.find(c => c.id === state.activeDiscussionTab) || DISCUSSION_CATEGORIES[0];

      return card(
        "Section Q: Discussion Questions & Reflection Prompts (50 Questions)",
        "Select a thematic tab below and jot down your discussion responses",
        `
          <div class="flex flex-wrap gap-2 mb-6 pb-4 border-b border-slate-200">
            ${DISCUSSION_CATEGORIES.map(cat => {
              const active = cat.id === activeCat.id;
              return `
                <button onclick="setDiscussionTab('${cat.id}')" class="px-3.5 py-2 rounded-xl text-xs font-semibold transition ${
                  active
                    ? 'bg-brand-600 text-white shadow-xs'
                    : 'bg-slate-100 text-slate-700 hover:bg-slate-200'
                }">
                  ${cat.title}
                </button>
              `;
            }).join('')}
          </div>

          <div class="space-y-4">
            ${activeCat.questions.map((q, idx) => {
              const key = `${activeCat.id}_${idx}`;
              const savedNote = state.discussionNotes[key] || '';
              return `
                <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/50">
                  <div class="flex items-start gap-2.5 mb-2">
                    <span class="px-2 py-0.5 rounded-md bg-brand-100 text-brand-800 text-xs font-bold shrink-0">Q${idx + 1}</span>
                    <p class="text-sm font-semibold text-slate-900">${q}</p>
                  </div>
                  <textarea
                    rows="2"
                    oninput="saveDiscussionNote('${key}', this.value)"
                    placeholder="Write your discussion post or personal reflection note..."
                    class="w-full px-3 py-2 text-xs bg-white border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none"
                  >${escapeHtml(savedNote)}</textarea>
                </div>
              `;
            }).join('')}
          </div>
        `,
        "5 Themes • 50 Prompts"
      );
    }

    function setDiscussionTab(id) {
      state.activeDiscussionTab = id;
      saveState();
      renderCurrentSection();
    }

    function saveDiscussionNote(key, val) {
      state.discussionNotes[key] = val;
      saveState();
    }

    // --- SECTION R: CASE STUDIES (1-6) ---
    function renderSectionR() {
      return `
        <div class="space-y-6">
          ${CASE_STUDIES.map(cs => {
            const noteVal = state.caseStudyNotes[cs.id] || '';
            return `
              <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
                <div class="px-6 py-4 border-b border-slate-100 bg-slate-50/70 flex flex-wrap items-center justify-between gap-2">
                  <h3 class="text-base sm:text-lg font-bold text-slate-900">${cs.title}</h3>
                  <span class="px-3 py-1 rounded-full text-xs font-semibold bg-indigo-50 text-indigo-700 border border-indigo-200">${cs.badge}</span>
                </div>
                <div class="p-6 space-y-5">
                  <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 text-sm text-slate-800 leading-relaxed">
                    <strong class="text-slate-900 block mb-1">Scenario:</strong>
                    ${cs.scenario}
                  </div>

                  <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-2.5">Analytical Questions (1–10)</h4>
                    <ol class="grid grid-cols-1 sm:grid-cols-2 gap-x-6 gap-y-1.5 list-decimal list-inside text-xs sm:text-sm text-slate-700">
                      ${cs.questions.map(q => `<li>${q}</li>`).join('')}
                    </ol>
                  </div>

                  <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1.5">Your Case Analysis & Leadership Response</label>
                    <textarea
                      rows="3"
                      oninput="saveCaseStudyNote(${cs.id}, this.value)"
                      placeholder="Draft your response to the case questions before revealing recommended actions..."
                      class="w-full px-3.5 py-2.5 text-xs sm:text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none"
                    >${escapeHtml(noteVal)}</textarea>
                  </div>

                  <div>
                    <button
                      onclick="toggleCaseActions(${cs.id})"
                      class="inline-flex items-center gap-2 px-4 py-2 rounded-xl text-xs font-semibold bg-emerald-50 text-emerald-800 border border-emerald-200 hover:bg-emerald-100 transition"
                    >
                      <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/></svg>
                      Reveal / Hide Possible Leadership Actions
                    </button>
                    <div id="cs-actions-${cs.id}" class="hidden mt-3 p-4 rounded-xl bg-emerald-50/70 border border-emerald-200">
                      <h5 class="text-xs font-bold uppercase text-emerald-900 mb-2">Recommended Leadership Actions</h5>
                      ${bulletList(cs.actions, 'text-emerald-600')}
                    </div>
                  </div>
                </div>
              </div>
            `;
          }).join('')}
        </div>
      `;
    }

    function saveCaseStudyNote(id, val) {
      state.caseStudyNotes[id] = val;
      saveState();
    }

    function toggleCaseActions(id) {
      const el = document.getElementById(`cs-actions-${id}`);
      if (el) el.classList.toggle('hidden');
    }

    // --- SECTION S: GROUP ACTIVITY ---
    function renderSectionS() {
      const instructions = [
        "1. Identify one teacher-learning need.",
        "2. Collect evidence.",
        "3. Set a goal.",
        "4. Design professional-development activities.",
        "5. Include follow-up support.",
        "6. Assign responsibilities.",
        "7. Create a timeline.",
        "8. Identify resources.",
        "9. Develop indicators.",
        "10. Identify risks and solutions."
      ];

      const rows = [
        "Teacher-learning need", "Evidence", "Goal", "Target teachers",
        "Activities", "Follow-up support", "Responsible person", "Timeline",
        "Resources", "Indicators", "Risks", "Risk-reduction strategy"
      ];

      return `
        ${card(
          "Section S: Group Activity — Professional-Development Improvement Plan",
          "Work in groups of 3–5 learners using the 10-step design process",
          `
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 mb-6">
              ${instructions.map(step => `
                <div class="p-2.5 rounded-xl bg-slate-50 border border-slate-200 text-xs font-semibold text-slate-800">${step}</div>
              `).join('')}
            </div>

            <div class="flex items-center justify-between mb-3">
              <h4 class="text-sm font-bold text-slate-900">Collaborative Group Planning Template (12 Rows)</h4>
              <button onclick="copyGroupPlan()" class="px-3 py-1.5 rounded-xl bg-brand-600 text-white text-xs font-semibold hover:bg-brand-700 transition">
                Copy Group Plan
              </button>
            </div>

            <div class="overflow-x-auto rounded-xl border border-slate-200">
              <table class="w-full text-left border-collapse text-sm">
                <thead>
                  <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                    <th class="py-3 px-4 font-bold w-52">Plan Item</th>
                    <th class="py-3 px-4 font-bold">Group Plan Details</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  ${rows.map((label, idx) => {
                    const key = `grp_${idx}`;
                    return `
                      <tr>
                        <td class="py-2.5 px-4 font-bold text-slate-800 bg-slate-50/50">${label}</td>
                        <td class="p-2">
                          <input
                            type="text"
                            value="${escapeHtml(state.groupPlanInputs[key] || '')}"
                            oninput="saveGroupPlanInput('${key}', this.value)"
                            placeholder="Enter ${label.toLowerCase()}..."
                            class="w-full px-3 py-1.5 text-xs sm:text-sm border border-slate-200 rounded-lg focus:ring-2 focus:ring-brand-500 focus:outline-none"
                          />
                        </td>
                      </tr>
                    `;
                  }).join('')}
                </tbody>
              </table>
            </div>
          `,
          "Groups of 3–5"
        )}
      `;
    }

    function saveGroupPlanInput(key, val) {
      state.groupPlanInputs[key] = val;
      saveState();
    }

    function copyGroupPlan() {
      const rows = [
        "Teacher-learning need", "Evidence", "Goal", "Target teachers",
        "Activities", "Follow-up support", "Responsible person", "Timeline",
        "Resources", "Indicators", "Risks", "Risk-reduction strategy"
      ];
      const text = "GROUP ACTIVITY: PROFESSIONAL-DEVELOPMENT IMPROVEMENT PLAN\n" +
        rows.map((r, i) => `${r}: ${state.groupPlanInputs['grp_' + i] || '[Not entered]'}`).join('\n');
      copyTextToClipboard(text, 'Group PD Improvement Plan copied!');
    }

    // --- SECTION T: ROLE-PLAY ACTIVITY ---
    function renderSectionT() {
      const coachSteps = [
        "1. Ask the teacher about her goal.",
        "2. Listen carefully.",
        "3. Identify one focus.",
        "4. Discuss observation evidence.",
        "5. Ask reflective questions.",
        "6. Suggest one strategy.",
        "7. Agree on a next step.",
        "8. Offer follow-up support."
      ];

      const sampleQuestions = [
        "What would you like to improve?",
        "What does learner participation look like in your classroom?",
        "What have you tried before?",
        "What challenges do you face?",
        "What evidence shows that learners are participating?",
        "What strategy could you try next?",
        "How will you know whether it works?",
        "What support would help you?"
      ];

      return `
        ${card(
          "Section T: Role-Play Activity — Coaching Conversation",
          "Pair practice: Person A (Instructional Coach) & Person B (Teacher)",
          `
            <div class="p-4 rounded-xl bg-amber-50 border border-amber-200 text-sm text-amber-950 mb-6">
              <strong>Scenario:</strong> Ms. Lemlem is a teacher who wants to improve learner participation. Her lessons are mostly lecture-based, and only a few learners answer questions. Mr. Abebe, the instructional coach, wants to support her without making her feel judged.
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <h4 class="text-sm font-bold text-slate-900 mb-3">Coach Observation & Practice Checklist</h4>
                <div class="space-y-2">
                  ${coachSteps.map((step, idx) => {
                    const checked = state.rolePlayChecklist.includes(idx);
                    return `
                      <label class="flex items-center gap-3 p-3 rounded-xl border cursor-pointer transition ${
                        checked ? 'bg-emerald-50 border-emerald-300' : 'bg-white border-slate-200 hover:bg-slate-50'
                      }">
                        <input type="checkbox" ${checked ? 'checked' : ''} onchange="toggleRolePlayStep(${idx})" class="w-4 h-4 rounded text-brand-600 focus:ring-brand-500" />
                        <span class="text-xs sm:text-sm font-medium ${checked ? 'text-emerald-950' : 'text-slate-700'}">${step}</span>
                      </label>
                    `;
                  }).join('')}
                </div>
              </div>

              <div class="p-4 rounded-xl bg-brand-50/70 border border-brand-200">
                <h4 class="text-sm font-bold text-brand-900 mb-3">Sample Coaching Questions Bank</h4>
                ${bulletList(sampleQuestions, 'text-brand-600')}
              </div>
            </div>
          `,
          "Pair Role-Play"
        )}
      `;
    }

    function toggleRolePlayStep(idx) {
      const pos = state.rolePlayChecklist.indexOf(idx);
      if (pos === -1) state.rolePlayChecklist.push(idx);
      else state.rolePlayChecklist.splice(pos, 1);
      saveState();
      renderCurrentSection();
    }

    // --- SECTION U: INTERACTIVE AUTO-GRADED UNIT QUIZ (20 MARKS) ---
    function renderSectionU() {
      if (!adminConfig.assessmentsEnabled && (!currentSession || currentSession.role !== 'admin')) {
        return card(
          "Section U: Unit Four Assessment Quiz (20 Marks)",
          "Submissions temporarily paused by Course Administrator",
          `<div class="p-4 rounded-xl bg-amber-50 border border-amber-200 text-sm text-amber-950">The Course Administrator has temporarily disabled quiz submissions in Course Admin Settings. Please check back later.</div>`,
          "Paused"
        );
      }
      const answeredCount = Object.keys(state.quizAnswers).length;
      let score = 0;
      if (state.quizSubmitted) {
        QUIZ_QUESTIONS.forEach((q, idx) => {
          if (state.quizAnswers[idx] === q.answer) score += 2;
        });
      }

      return card(
        "Section U: Unit Four Assessment Quiz (20 Marks)",
        "10 Multiple-Choice Questions • 2 Marks Each • Instant Auto-Grading",
        `
          ${state.quizSubmitted ? `
            <div class="mb-6 p-5 rounded-2xl border ${score >= 14 ? 'bg-emerald-50 border-emerald-300 text-emerald-950' : 'bg-amber-50 border-amber-300 text-amber-950'} flex flex-wrap items-center justify-between gap-4">
              <div>
                <div class="text-xs font-bold uppercase tracking-wider opacity-75">Quiz Result</div>
                <div class="text-2xl font-extrabold mt-0.5">${score} / 20 Marks (${Math.round((score / 20) * 100)}%)</div>
                <p class="text-xs mt-1">${score >= 14 ? 'Excellent mastery of Unit Four instructional leadership concepts!' : 'Review the explanations below and retake the quiz to strengthen your score.'}</p>
              </div>
              <button onclick="resetQuiz()" class="px-4 py-2 rounded-xl bg-slate-900 text-white text-xs font-semibold hover:bg-slate-800 transition">
                Retake Quiz
              </button>
            </div>
          ` : `
            <div class="mb-6 p-4 rounded-xl bg-slate-50 border border-slate-200 flex items-center justify-between text-xs sm:text-sm">
              <span class="text-slate-700 font-medium">Answered: <strong>${answeredCount} / ${QUIZ_QUESTIONS.length}</strong> questions</span>
              <span class="text-slate-500">2 marks per correct answer</span>
            </div>
          `}

          <div class="space-y-6">
            ${QUIZ_QUESTIONS.map((item, qIdx) => {
              const userAns = state.quizAnswers[qIdx];
              const letters = ['A', 'B', 'C', 'D'];
              return `
                <div class="p-4 sm:p-5 rounded-2xl border border-slate-200 bg-white">
                  <div class="flex items-start gap-2.5 mb-3">
                    <span class="px-2.5 py-0.5 rounded-lg bg-slate-900 text-white text-xs font-bold shrink-0">Q${qIdx + 1}</span>
                    <p class="text-sm sm:text-base font-bold text-slate-900">${item.q}</p>
                  </div>
                  <div class="space-y-2">
                    ${item.options.map((opt, oIdx) => {
                      const isSelected = userAns === oIdx;
                      const isCorrect = item.answer === oIdx;
                      let optionStyle = 'border-slate-200 hover:bg-slate-50 text-slate-700';
                      if (state.quizSubmitted) {
                        if (isCorrect) optionStyle = 'border-emerald-400 bg-emerald-50 text-emerald-950 font-semibold';
                        else if (isSelected && !isCorrect) optionStyle = 'border-rose-400 bg-rose-50 text-rose-950';
                      } else if (isSelected) {
                        optionStyle = 'border-brand-500 bg-brand-50 text-brand-950 font-semibold';
                      }

                      return `
                        <label class="flex items-center gap-3 p-3 rounded-xl border cursor-pointer transition ${optionStyle}">
                          <input
                            type="radio"
                            name="quiz_q_${qIdx}"
                            ${isSelected ? 'checked' : ''}
                            ${state.quizSubmitted ? 'disabled' : ''}
                            onchange="selectQuizOption(${qIdx}, ${oIdx})"
                            class="w-4 h-4 text-brand-600 focus:ring-brand-500"
                          />
                          <span class="font-bold text-xs w-5">${letters[oIdx]}.</span>
                          <span class="text-xs sm:text-sm flex-1">${opt}</span>
                          ${state.quizSubmitted && isCorrect ? '<span class="text-xs font-bold text-emerald-700">✓ Correct</span>' : ''}
                          ${state.quizSubmitted && isSelected && !isCorrect ? '<span class="text-xs font-bold text-rose-700">✗ Incorrect</span>' : ''}
                        </label>
                      `;
                    }).join('')}
                  </div>
                  ${state.quizSubmitted ? `
                    <div class="mt-3 p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs text-slate-700">
                      <strong class="text-slate-900">Explanation:</strong> ${item.explanation}
                    </div>
                  ` : ''}
                </div>
              `;
            }).join('')}
          </div>

          ${!state.quizSubmitted ? `
            <div class="mt-6 flex justify-end">
              <button onclick="submitQuiz()" class="px-6 py-3 rounded-xl bg-brand-600 text-white text-sm font-bold hover:bg-brand-700 transition shadow-sm">
                Submit Quiz & Calculate Score
              </button>
            </div>
          ` : ''}
        `,
        "20 Marks"
      );
    }

    function selectQuizOption(qIdx, oIdx) {
      state.quizAnswers[qIdx] = oIdx;
      saveState();
      renderCurrentSection();
    }

    function submitQuiz() {
      if (Object.keys(state.quizAnswers).length < QUIZ_QUESTIONS.length) {
        showToast('Please answer all 10 questions before submitting.', 'info');
        return;
      }
      state.quizSubmitted = true;
      if (!state.completedSections.includes('U')) {
        state.completedSections.push('U');
      }
      saveState();
      renderSidebar(document.getElementById('sidebar-search').value);
      renderCurrentSection();
      showToast('Quiz graded! Review your score and explanations above.');
    }

    function resetQuiz() {
      state.quizAnswers = {};
      state.quizSubmitted = false;
      saveState();
      renderCurrentSection();
    }

    // --- SECTION V: WRITTEN ASSIGNMENT (50 MARKS) ---
    function renderSectionV() {
      if (!adminConfig.assessmentsEnabled && (!currentSession || currentSession.role !== 'admin')) {
        return card(
          "Section V: Written Assignment (50 Marks)",
          "Submissions temporarily paused by Course Administrator",
          `<div class="p-4 rounded-xl bg-amber-50 border border-amber-200 text-sm text-amber-950">The Course Administrator has temporarily disabled assignment workspaces in Course Admin Settings.</div>`,
          "Paused"
        );
      }
      const draft = state.assignmentDraftText || '';
      const words = draft.trim() ? draft.trim().split(/\s+/).length : 0;

      const sections = [
        ["1. Context and Needs Assessment (10 Marks)", "Describe your school setting, target teacher group, and the specific student learning problem. Present at least three sources of evidence (e.g., assessment data, classroom observations, student work) used to identify the teacher-learning need."],
        ["2. Professional Development Design (12 Marks)", "Apply adult-learning principles to outline concrete learning goals, participatory activities (moving beyond one-off workshops), timeline, responsible leads, and required resources."],
        ["3. Coaching and Peer Collaboration Strategy (12 Marks)", "Explain how you will embed follow-up support through instructional coaching conversations, peer observation protocols, and either a Professional Learning Community (PLC) or Lesson Study cycle. Include sample coaching questions and observation criteria."],
        ["4. Building a Collaborative Culture (8 Marks)", "Identify two potential barriers to teacher participation or trust in your context and detail practical leadership strategies to overcome them."],
        ["5. Evaluation Plan (8 Marks)", "Outline how you will evaluate the initiative across all four levels—Reaction, Learning, Application, and Impact—specifying concrete indicators and evidence-collection tools."]
      ];

      return card(
        "Section V: Written Assignment (50 Marks)",
        "Designing an Evidence-Based School Professional Learning and Coaching Plan • 1,200–1,500 Words",
        `
          <div class="p-4 rounded-xl bg-brand-50 border border-brand-200 text-sm text-brand-950 mb-5">
            <strong>Task:</strong> Acting in the role of an instructional leader (principal, vice-principal, department head, or instructional coach), design a comprehensive, one-term <strong>Teacher Professional Learning Plan</strong> addressing a real or realistic instructional challenge in your school context.
          </div>

          <div class="space-y-3 mb-6">
            ${sections.map(s => `
              <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/60">
                <h4 class="text-sm font-bold text-slate-900">${s[0]}</h4>
                <p class="mt-1 text-xs sm:text-sm text-slate-700 leading-relaxed">${s[1]}</p>
              </div>
            `).join('')}
          </div>

          <div class="border-t border-slate-200 pt-5">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
              <label class="text-sm font-bold text-slate-900">Assignment Outline & Draft Workspace</label>
              <div class="flex items-center gap-3">
                <span id="assignment-word-count" class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700">${words} / 1,200–1,500 words</span>
                <button onclick="copyTextToClipboard(state.assignmentDraftText, 'Assignment draft copied!')" class="text-xs font-semibold text-brand-700 hover:underline">Copy Draft</button>
              </div>
            </div>
            <textarea
              rows="8"
              oninput="updateAssignmentDraft(this.value)"
              placeholder="Draft your 5-section Professional Learning Plan here (auto-saved locally)..."
              class="w-full p-4 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none leading-relaxed"
            >${escapeHtml(draft)}</textarea>
          </div>
        `,
        "50 Marks"
      );
    }

    function updateAssignmentDraft(val) {
      state.assignmentDraftText = val;
      saveState();
      const words = val.trim() ? val.trim().split(/\s+/).length : 0;
      const badge = document.getElementById('assignment-word-count');
      if (badge) badge.textContent = `${words} / 1,200–1,500 words`;
    }

    // --- SECTION W: REFLECTION JOURNAL (30 MARKS) ---
    function renderSectionW() {
      const text = state.reflectionJournalText || '';
      const words = text.trim() ? text.trim().split(/\s+/).length : 0;

      const prompts = [
        ["1. Current Reality", "How does teacher professional learning currently operate in your school or institution, and where does it fall short of continuous, classroom-embedded growth?"],
        ["2. Leadership Shift", "Which habit from this unit—such as shifting from telling to asking reflective coaching questions, protecting PLC time, or focusing observations on student learning—requires the most intentional change in your leadership practice?"],
        ["3. Trust and Psychological Safety", "What specific steps will you take over the next 30 days to strengthen trust and psychological safety so teachers feel safe experimenting with new strategies?"],
        ["4. Immediate Action Commitment", "State one concrete, measurable action you will implement within the next month to support teacher collaboration, along with how you will verify its effect."]
      ];

      return card(
        "Section W: Reflection Journal (30 Marks)",
        "Critical Leadership Self-Reflection • Target Length: 500–700 Words",
        `
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-6">
            ${prompts.map(p => `
              <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
                <h4 class="text-xs font-bold uppercase text-brand-700 mb-1">${p[0]}</h4>
                <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${p[1]}</p>
              </div>
            `).join('')}
          </div>

          <div>
            <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
              <label class="text-sm font-bold text-slate-900">Reflection Journal Scratchpad (Live Word Counter)</label>
              <div class="flex items-center gap-3">
                <span id="journal-word-count" class="text-xs font-bold px-3 py-1 rounded-full ${
                  words >= 500 && words <= 700 ? 'bg-emerald-100 text-emerald-800' : 'bg-slate-100 text-slate-700'
                }">${words} / 500–700 words</span>
                <button onclick="copyTextToClipboard(state.reflectionJournalText, 'Reflection journal copied!')" class="text-xs font-semibold text-brand-700 hover:underline">Copy Entry</button>
              </div>
            </div>
            <textarea
              rows="9"
              oninput="updateReflectionJournal(this.value)"
              placeholder="Write your 500–700 word reflection addressing all four leadership prompts..."
              class="w-full p-4 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none leading-relaxed"
            >${escapeHtml(text)}</textarea>
          </div>
        `,
        "30 Marks"
      );
    }

    function updateReflectionJournal(val) {
      state.reflectionJournalText = val;
      saveState();
      const words = val.trim() ? val.trim().split(/\s+/).length : 0;
      const badge = document.getElementById('journal-word-count');
      if (badge) {
        badge.textContent = `${words} / 500–700 words`;
        badge.className = `text-xs font-bold px-3 py-1 rounded-full ${
          words >= 500 && words <= 700 ? 'bg-emerald-100 text-emerald-800' : 'bg-slate-100 text-slate-700'
        }`;
      }
    }

    // --- SECTION X: ASSESSMENT RUBRICS ---
    function renderSectionX() {
      const assignmentRubric = [
        ["Needs Assessment & Evidence (10 Marks)", "Clear learning problem backed by 3+ triangulated evidence sources; strong link between student data and teacher needs.", "Clear learning problem supported by 2–3 evidence sources with logical link to teacher needs.", "General learning problem identified; relies on 1–2 weak or anecdotal evidence sources.", "No clear evidence cited; topic appears chosen arbitrarily without needs analysis."],
        ["PD Design & Adult Learning (12 Marks)", "Explicitly integrates adult-learning principles; cohesive, practical, multi-stage plan with realistic timeline and resources.", "Incorporates active learning and clear structure; timeline and resources are mostly complete.", "Relies heavily on traditional workshop delivery; limited integration of adult-learning principles.", "Incomplete plan; consists solely of a one-off event without practical application."],
        ["Coaching, Peer Observation & PLCs (12 Marks)", "Detailed, non-punitive coaching cycle, observation focus, and PLC/Lesson Study structure tightly aligned to the goal.", "Includes coaching, peer observation, and collaborative structures with clear roles and basic tools.", "Mentions follow-up support generally, but lacks specific protocols, questions, or structure.", "Omission of coaching, peer observation, or collaborative follow-up mechanisms."],
        ["Collaborative Culture & Barriers (8 Marks)", "Insightful analysis of local barriers (time, trust, workload) paired with actionable, realistic leadership solutions.", "Identifies relevant barriers and proposes practical strategies to build teacher buy-in and trust.", "Identifies surface-level barriers with generic or top-down solutions.", "Fails to address school culture, psychological safety, or implementation barriers."],
        ["Four-Level Evaluation Plan (8 Marks)", "Comprehensive indicators and tools mapped cleanly across Reaction, Learning, Application, and Student Impact.", "Covers all four evaluation levels with appropriate tools and measurable indicators.", "Covers 2–3 levels; over-relies on workshop satisfaction surveys rather than classroom impact.", "Evaluation plan is missing or measures only attendance and completion."]
      ];

      const journalRubric = [
        ["Depth of Critical Reflection (10 Marks)", "Honest, insightful analysis linking personal leadership habits directly to Unit Four frameworks.", "Thoughtful reflection connecting unit concepts to personal school context.", "Descriptive summary of school practices with limited personal self-critique.", "Superficial response that restates lecture notes without personal reflection."],
        ["Application to Trust & Culture (10 Marks)", "Concrete, empathetic strategies for building psychological safety and non-judgmental feedback.", "Clear recognition of trust dynamics with practical steps to improve teacher openness.", "General statements about teamwork without concrete trust-building behaviors.", "Ignores relational trust or frames leadership strictly as compliance monitoring."],
        ["Actionability & Clarity (10 Marks)", "Specific 30-day commitment with clear verification indicators; polished, well-structured writing.", "Realistic next step with a basic method for checking progress; clear organization.", "Vague intention (e.g., 'encourage teachers more') without timeline or verification.", "No concrete action step identified; disorganized or incomplete writing."]
      ];

      return `
        ${card(
          "1. Written Assignment Rubric (50 Marks Total)",
          "Section X: Assessment Criteria & Performance Standards",
          `
            <div class="overflow-x-auto rounded-xl border border-slate-200">
              <table class="w-full text-left border-collapse text-xs">
                <thead>
                  <tr class="bg-slate-100 text-slate-800 border-b border-slate-200">
                    <th class="py-3 px-3 font-bold w-40">Criterion</th>
                    <th class="py-3 px-3 font-bold text-emerald-800 bg-emerald-50/70">Exemplary (85–100%)</th>
                    <th class="py-3 px-3 font-bold text-brand-800 bg-brand-50/70">Proficient (70–84%)</th>
                    <th class="py-3 px-3 font-bold text-amber-800 bg-amber-50/70">Developing (50–69%)</th>
                    <th class="py-3 px-3 font-bold text-rose-800 bg-rose-50/70">Beginning (&lt;50%)</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  ${assignmentRubric.map(r => `
                    <tr>
                      <td class="py-3 px-3 font-bold text-slate-900 bg-slate-50/50">${r[0]}</td>
                      <td class="py-3 px-3 text-slate-700">${r[1]}</td>
                      <td class="py-3 px-3 text-slate-700">${r[2]}</td>
                      <td class="py-3 px-3 text-slate-700">${r[3]}</td>
                      <td class="py-3 px-3 text-slate-700">${r[4]}</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          `,
          "50 Marks Rubric"
        )}

        ${card(
          "2. Reflection Journal Rubric (30 Marks Total)",
          "Grading standards for the 500–700 word leadership reflection",
          `
            <div class="overflow-x-auto rounded-xl border border-slate-200">
              <table class="w-full text-left border-collapse text-xs">
                <thead>
                  <tr class="bg-slate-100 text-slate-800 border-b border-slate-200">
                    <th class="py-3 px-3 font-bold w-40">Criterion</th>
                    <th class="py-3 px-3 font-bold text-emerald-800 bg-emerald-50/70">Exemplary (85–100%)</th>
                    <th class="py-3 px-3 font-bold text-brand-800 bg-brand-50/70">Proficient (70–84%)</th>
                    <th class="py-3 px-3 font-bold text-amber-800 bg-amber-50/70">Developing (50–69%)</th>
                    <th class="py-3 px-3 font-bold text-rose-800 bg-rose-50/70">Beginning (&lt;50%)</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  ${journalRubric.map(r => `
                    <tr>
                      <td class="py-3 px-3 font-bold text-slate-900 bg-slate-50/50">${r[0]}</td>
                      <td class="py-3 px-3 text-slate-700">${r[1]}</td>
                      <td class="py-3 px-3 text-slate-700">${r[2]}</td>
                      <td class="py-3 px-3 text-slate-700">${r[3]}</td>
                      <td class="py-3 px-3 text-slate-700">${r[4]}</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          `,
          "30 Marks Rubric"
        )}
      `;
    }

    // --- SECTION Y: AI-ASSISTING TOOLS ---
    function renderSectionY() {
      const aiTools = [
        {
          area: "Needs Analysis",
          use: "Summarize anonymized classroom observation notes or student error patterns to spot recurring instructional themes.",
          prompt: "Analyze these anonymized Grade 4 reading comprehension error notes and group the top three student misconceptions with suggested teaching strategies."
        },
        {
          area: "Coaching Preparation",
          use: "Generate open-ended, non-judgmental reflective coaching questions tailored to a teacher's chosen focus area.",
          prompt: "Act as an instructional coach. Give me 6 open-ended, strengths-based reflection questions for a teacher working on student questioning techniques."
        },
        {
          area: "Observation Tools",
          use: "Draft customized, low-inference peer observation checklists aligned to a specific lesson objective.",
          prompt: "Create a 1-page peer observation checklist focused strictly on observable student engagement during small-group math problem solving."
        },
        {
          area: "PLC & Lesson Study",
          use: "Generate structured 60-minute PLC agendas, discussion protocols, or differentiated practice tasks for a research lesson.",
          prompt: "Draft a 60-minute PLC meeting agenda for 5 English teachers analyzing student paragraph-writing samples to plan next week's reteach."
        }
      ];

      return `
        ${card(
          "Section Y: AI-Assisting Tools for Instructional Leaders",
          "Practical generative AI workflows with one-click copyable prompts",
          `
            <p class="text-sm text-slate-700 mb-5 leading-relaxed">
              Instructional leaders and teachers can responsibly use generative AI tools (such as Gemini, ChatGPT, Claude, or MagicSchool AI) to save preparation time and deepen collaborative inquiry, provided human judgment and data privacy remain central.
            </p>
            <div class="space-y-4">
              ${aiTools.map((t, idx) => `
                <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/60">
                  <div class="flex flex-wrap items-center justify-between gap-2 mb-1.5">
                    <span class="text-sm font-bold text-brand-800">${idx + 1}. ${t.area}</span>
                    <button onclick="copyTextToClipboard('${t.prompt.replace(/'/g, "\\'")}', 'AI prompt copied!')" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-lg bg-white border border-slate-300 text-xs font-semibold text-slate-700 hover:bg-brand-50 hover:text-brand-700 transition">
                      <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2"/></svg>
                      Copy Prompt
                    </button>
                  </div>
                  <p class="text-xs text-slate-600 mb-2.5">${t.use}</p>
                  <div class="p-3 rounded-lg bg-slate-900 text-slate-100 font-mono text-xs leading-relaxed">
                    “${t.prompt}”
                  </div>
                </div>
              `).join('')}
            </div>
          `,
          "AI Workflows"
        )}

        ${card(
          "Ethical Guardrails for AI Use in Schools",
          "Mandatory privacy and leadership standards",
          bulletList([
            "<strong>Protect Confidentiality:</strong> Never upload identifiable student names, grades, or confidential teacher evaluation records into public AI tools.",
            "<strong>Keep Humans in the Loop:</strong> AI can suggest coaching questions or lesson ideas, but trust, empathy, and professional judgment belong to the instructional leader."
          ], 'text-amber-600')
        )}
      `;
    }

    // --- SECTION Z: EXTERNAL LINKS, GLOSSARY, AND REFERENCES ---
    function renderSectionZ() {
      const extLinks = [
        { name: "OECD Teaching and Learning International Survey (TALIS) Insights", url: "https://www.oecd.org/en/topics/sub-issues/teachers-and-school-leaders.html" },
        { name: "Education Endowment Foundation (EEF) – Effective Professional Development Guidance", url: "https://educationendowmentfoundation.org.uk/education-evidence/guidance-reports/effective-professional-development" },
        { name: "Learning Forward – Standards for Professional Learning", url: "https://learningforward.org/standards-for-professional-learning/" },
        { name: "World Bank – Teach Primary Classroom Observation Tool", url: "https://www.worldbank.org/en/topic/education/brief/teach-helping-countries-track-and-improve-teaching-quality" }
      ];

      const references = [
        "Darling-Hammond, L., Hyler, M. E., & Gardner, M. (2017). Effective Teacher Professional Development. Learning Policy Institute.",
        "DuFour, R., DuFour, R., Eaker, R., Many, T. W., & Mattos, M. (2020). Learning by Doing: A Handbook for Professional Learning Communities at Work (4th ed.). Solution Tree Press.",
        "Guskey, T. R. (2000). Evaluating Professional Development. Corwin Press.",
        "Knight, J. (2018). The Impact Cycle: What Instructional Coaches Should Do to Foster Powerful Improvements in Teaching. Corwin Press.",
        "Knowles, M. S., Holton, E. F., & Swanson, R. A. (2015). The Adult Learner: The Definitive Classic in Adult Education and Human Resource Development (8th ed.). Routledge.",
        "OECD. (2016). School Leadership for Developing Professional Learning Communities. OECD Publishing.",
        "OECD. (2025). Teacher Professional Learning & Unlocking High-Quality Teaching. OECD Publishing."
      ];

      return `
        ${card(
          "External Links & Open Toolkits",
          "Section Z: Global frameworks, observation tools, and standards",
          `
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              ${extLinks.map(l => `
                <a href="${l.url}" target="_blank" rel="noopener noreferrer" class="p-3.5 rounded-xl border border-slate-200 hover:border-brand-300 hover:bg-brand-50/50 transition flex items-center justify-between gap-2">
                  <span class="text-xs sm:text-sm font-semibold text-slate-800">${l.name}</span>
                  <svg class="w-4 h-4 text-brand-600 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
                </a>
              `).join('')}
            </div>
          `,
          "Section Z"
        )}

        ${card(
          "Interactive Searchable Glossary of Key Terms",
          "Filter Unit Four terminology instantaneously",
          `
            <div class="mb-4">
              <input
                type="text"
                oninput="filterGlossary(this.value)"
                placeholder="Search glossary terms (e.g., Andragogy, Lesson Study, PLC, Psychological Safety...)"
                class="w-full px-4 py-2.5 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none"
              />
            </div>
            <div id="glossary-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              ${renderGlossaryItems('')}
            </div>
          `
        )}

        ${card(
          "Academic & Policy References",
          "Key scholarly works informing Unit Four",
          `
            <ul class="space-y-2 text-xs sm:text-sm text-slate-700 list-disc list-inside">
              ${references.map(ref => `<li>${ref}</li>`).join('')}
            </ul>
          `
        )}
      `;
    }

    function renderGlossaryItems(query) {
      const q = query.trim().toLowerCase();
      const filtered = GLOSSARY_TERMS.filter(item =>
        !q || item.term.toLowerCase().includes(q) || item.def.toLowerCase().includes(q)
      );
      if (filtered.length === 0) {
        return `<div class="col-span-full text-center py-6 text-xs text-slate-500">No glossary terms match "${escapeHtml(query)}".</div>`;
      }
      return filtered.map(item => `
        <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
          <h4 class="text-sm font-bold text-brand-800">${item.term}</h4>
          <p class="mt-1 text-xs text-slate-600 leading-relaxed">${item.def}</p>
        </div>
      `).join('');
    }

    function filterGlossary(val) {
      const list = document.getElementById('glossary-list');
      if (list) list.innerHTML = renderGlossaryItems(val);
    }

    // =========================================================================
    // 4B. COURSE ADMIN PANEL & SETTINGS (APPROVALS + EMAIL/WHATSAPP + CONFIG)
    // =========================================================================
    function openAdminView(tab = 'approvals') {
      if (!currentSession || currentSession.role !== 'admin') return;
      activeAdminView = tab;
      toggleSidebar(false);
      renderAdminWorkspace();
      document.getElementById('main-scroll').scrollTo({ top: 0, behavior: 'smooth' });
    }

    function closeAdminView() {
      activeAdminView = null;
      renderCurrentSection();
    }

    function renderAdminWorkspace() {
      document.getElementById('topbar-group-badge').textContent = 'Administration';
      document.getElementById('topbar-section-code').textContent = 'ADMIN';
      document.getElementById('topbar-title').textContent = 'Course Admin, Enrollment Approvals & Settings';
      document.getElementById('bottom-nav').classList.add('hidden');

      const container = document.getElementById('section-content');
      const total = learners.length;
      const pending = learners.filter(l => l.status === 'Pending').length;
      const approved = learners.filter(l => l.status === 'Approved').length;
      const rejected = learners.filter(l => l.status === 'Rejected').length;

      container.innerHTML = `
        <div class="bg-gradient-to-r from-slate-900 to-emerald-950 text-white rounded-2xl p-6 flex flex-wrap items-center justify-between gap-4 shadow-md">
          <div>
            <span class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-500/20 text-emerald-200 border border-emerald-400/30">Course Administrator Console</span>
            <h2 class="mt-2 text-xl sm:text-2xl font-extrabold">Enrollment Approvals & Course Admin Settings</h2>
            <p class="text-xs text-slate-300 mt-1">Approve or reject learner registrations via Email/WhatsApp and manage Admin credentials.</p>
          </div>
          <button onclick="closeAdminView()" class="px-4 py-2 rounded-xl bg-white/10 hover:bg-white/20 text-white text-xs font-bold border border-white/20 transition">
            ← Return to Unit Four Course
          </button>
        </div>

        <!-- Admin Navigation Tabs -->
        <div class="flex flex-wrap gap-2 p-1.5 bg-white rounded-2xl border border-slate-200 shadow-xs">
          <button onclick="openAdminView('approvals')" class="flex-1 sm:flex-none px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition ${
            activeAdminView === 'approvals' ? 'bg-slate-900 text-white' : 'text-slate-600 hover:bg-slate-100'
          }">
            1. Enrollment Approvals & Learners (${pending} Pending)
          </button>
          <button onclick="openAdminView('settings')" class="flex-1 sm:flex-none px-4 py-2.5 rounded-xl text-xs sm:text-sm font-bold transition ${
            activeAdminView === 'settings' ? 'bg-slate-900 text-white' : 'text-slate-600 hover:bg-slate-100'
          }">
            2. Course Admin Settings (Email, Password & Access)
          </button>
        </div>

        ${activeAdminView === 'approvals' ? renderAdminApprovalsTab(total, pending, approved, rejected) : renderAdminSettingsTab()}
      `;
    }

    function renderAdminApprovalsTab(total, pending, approved, rejected) {
      const q = adminLearnerSearch.trim().toLowerCase();
      const filteredLearners = learners.filter(lrn => {
        const matchesStatus = adminLearnerStatusFilter === 'All' || lrn.status === adminLearnerStatusFilter;
        const matchesQuery = !q ||
          (lrn.name && lrn.name.toLowerCase().includes(q)) ||
          (lrn.email && lrn.email.toLowerCase().includes(q)) ||
          (lrn.role && lrn.role.toLowerCase().includes(q)) ||
          (lrn.school && lrn.school.toLowerCase().includes(q)) ||
          (lrn.whatsapp && lrn.whatsapp.toLowerCase().includes(q));
        return matchesStatus && matchesQuery;
      });

      return `
        <!-- Summary Metrics -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
          <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-xs">
            <div class="text-xs font-bold text-slate-400 uppercase">Total Applicants</div>
            <div class="text-2xl font-extrabold text-slate-900 mt-1">${total}</div>
          </div>
          <div class="bg-amber-50 p-4 rounded-2xl border border-amber-200 shadow-xs">
            <div class="text-xs font-bold text-amber-700 uppercase">Pending Approval</div>
            <div class="text-2xl font-extrabold text-amber-900 mt-1">${pending}</div>
          </div>
          <div class="bg-emerald-50 p-4 rounded-2xl border border-emerald-200 shadow-xs">
            <div class="text-xs font-bold text-emerald-700 uppercase">Approved Learners</div>
            <div class="text-2xl font-extrabold text-emerald-900 mt-1">${approved}</div>
          </div>
          <div class="bg-rose-50 p-4 rounded-2xl border border-rose-200 shadow-xs">
            <div class="text-xs font-bold text-rose-700 uppercase">Rejected / Revoked</div>
            <div class="text-2xl font-extrabold text-rose-900 mt-1">${rejected}</div>
          </div>
        </div>

        <!-- Learners Directory & Approval Table -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
          <div class="px-6 py-4 border-b border-slate-100 bg-slate-50/70 flex flex-wrap items-center justify-between gap-3">
            <div>
              <h3 class="text-base font-bold text-slate-900">Registered Learners & Enrollment Requests</h3>
              <p class="text-xs text-slate-500">Filter, approve, export CSV, or dispatch confirmation via Email or WhatsApp.</p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              ${pending > 0 ? `
                <button onclick="approveAllPendingLearners()" class="px-3 py-1.5 rounded-xl bg-emerald-600 text-white text-xs font-bold hover:bg-emerald-700 transition shadow-xs">
                  Approve All Pending (${pending})
                </button>
              ` : ''}
              <button onclick="exportLearnersCsv()" class="px-3 py-1.5 rounded-xl bg-brand-50 border border-brand-200 text-xs font-bold text-brand-800 hover:bg-brand-100 transition">
                Export CSV
              </button>
              <button onclick="resetDemoLearners()" class="px-3 py-1.5 rounded-xl bg-white border border-slate-300 text-xs font-semibold text-slate-700 hover:bg-slate-100 transition">
                Reset Samples
              </button>
            </div>
          </div>

          <!-- Search & Status Filter Bar -->
          <div class="px-6 py-3 bg-white border-b border-slate-100 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div class="relative flex-1 max-w-md">
              <input
                type="text"
                value="${escapeHtml(adminLearnerSearch)}"
                oninput="updateAdminLearnerSearch(this.value)"
                placeholder="Search by name, email, role, school, or WhatsApp..."
                class="w-full px-3.5 py-2 text-xs border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none"
              />
            </div>
            <div class="flex flex-wrap gap-1.5">
              ${['All', 'Pending', 'Approved', 'Rejected'].map(st => {
                const active = adminLearnerStatusFilter === st;
                return `
                  <button
                    type="button"
                    onclick="setAdminLearnerStatusFilter('${st}')"
                    class="px-3 py-1.5 rounded-xl text-xs font-bold transition ${
                      active ? 'bg-slate-900 text-white' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'
                    }"
                  >
                    ${st}
                  </button>
                `;
              }).join('')}
            </div>
          </div>

          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="bg-slate-100 text-slate-700 border-b border-slate-200 text-xs">
                  <th class="py-3 px-4 font-bold">Learner & Role</th>
                  <th class="py-3 px-4 font-bold">Contact (Email & WhatsApp)</th>
                  <th class="py-3 px-4 font-bold">Status</th>
                  <th class="py-3 px-4 font-bold">Progress / Quiz</th>
                  <th class="py-3 px-4 font-bold text-right">Admin Actions</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200">
                ${filteredLearners.length === 0 ? `
                  <tr><td colspan="5" class="py-8 text-center text-slate-500 text-xs">No matching learner records found.</td></tr>
                ` : filteredLearners.map(lrn => {
                  const statusBadge = lrn.status === 'Approved'
                    ? 'bg-emerald-100 text-emerald-800 border-emerald-200'
                    : lrn.status === 'Rejected'
                      ? 'bg-rose-100 text-rose-800 border-rose-200'
                      : 'bg-amber-100 text-amber-800 border-amber-200';
                  return `
                    <tr class="hover:bg-slate-50/80">
                      <td class="py-3.5 px-4">
                        <div class="font-bold text-slate-900">${escapeHtml(lrn.name)}</div>
                        <div class="text-xs text-brand-700 font-semibold">${escapeHtml(lrn.role)}</div>
                        <div class="text-[11px] text-slate-500">${escapeHtml(lrn.school)} • ${escapeHtml(lrn.registeredAt)}</div>
                      </td>
                      <td class="py-3.5 px-4 text-xs space-y-1">
                        <div class="font-mono text-slate-800">${escapeHtml(lrn.email)}</div>
                        <div class="font-mono text-green-700 font-semibold">${escapeHtml(lrn.whatsapp)}</div>
                      </td>
                      <td class="py-3.5 px-4">
                        <span class="inline-flex px-2.5 py-1 rounded-full text-xs font-bold border ${statusBadge}">
                          ${lrn.status}
                        </span>
                      </td>
                      <td class="py-3.5 px-4 text-xs text-slate-700">
                        <div>Sections: <strong>${lrn.completedCount || 0}/26</strong></div>
                        <div>Quiz: <strong>${lrn.quizScore !== null && lrn.quizScore !== undefined ? lrn.quizScore + '/20' : 'Pending'}</strong></div>
                      </td>
                      <td class="py-3.5 px-4 text-right">
                        <div class="inline-flex flex-wrap justify-end gap-1.5">
                          <button onclick="approveLearner('${lrn.id}')" class="px-3 py-1.5 rounded-xl bg-emerald-600 text-white text-xs font-bold hover:bg-emerald-700 transition">
                            Approve & Notify
                          </button>
                          ${lrn.status !== 'Rejected' ? `
                            <button onclick="rejectLearner('${lrn.id}')" class="px-2.5 py-1.5 rounded-xl bg-amber-50 text-amber-800 border border-amber-200 text-xs font-semibold hover:bg-amber-100 transition">
                              Reject
                            </button>
                          ` : ''}
                          <button onclick="deleteLearner('${lrn.id}')" class="px-2.5 py-1.5 rounded-xl bg-rose-50 text-rose-700 border border-rose-200 text-xs font-semibold hover:bg-rose-100 transition">
                            Delete
                          </button>
                        </div>
                      </td>
                    </tr>
                  `;
                }).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function updateAdminLearnerSearch(val) {
      adminLearnerSearch = val;
      renderAdminWorkspace();
    }

    function setAdminLearnerStatusFilter(status) {
      adminLearnerStatusFilter = status;
      renderAdminWorkspace();
    }

    function approveAllPendingLearners() {
      let count = 0;
      learners = learners.map(l => {
        if (l.status === 'Pending') {
          count += 1;
          return { ...l, status: 'Approved' };
        }
        return l;
      });
      if (count > 0) {
        saveLearners(learners);
        updatePendingBadge();
        renderAdminWorkspace();
        showToast(`Approved ${count} pending learner(s)!`);
      }
    }

    function exportLearnersCsv() {
      const headers = ['ID', 'Name', 'Role', 'School', 'Email', 'WhatsApp', 'Status', 'RegisteredAt', 'CompletedSections', 'QuizScore'];
      const csvRows = [headers.join(',')];
      learners.forEach(l => {
        const vals = [
          l.id, l.name, l.role, l.school, l.email, l.whatsapp,
          l.status, l.registeredAt, `${l.completedCount || 0}/26`,
          l.quizScore !== null && l.quizScore !== undefined ? `${l.quizScore}/20` : 'Pending'
        ].map(v => `"${String(v || '').replace(/"/g, '""')}"`);
        csvRows.push(vals.join(','));
      });
      copyTextToClipboard(csvRows.join('\n'), 'Learner directory CSV copied to clipboard!');
    }

    function approveLearner(id) {
      const idx = learners.findIndex(l => l.id === id);
      if (idx === -1) return;
      learners[idx].status = 'Approved';
      saveLearners(learners);
      renderAdminWorkspace();
      openApprovalDispatchModal(learners[idx], 'approved');
      showToast(`${learners[idx].name} approved!`);
    }

    function rejectLearner(id) {
      const idx = learners.findIndex(l => l.id === id);
      if (idx === -1) return;
      learners[idx].status = 'Rejected';
      saveLearners(learners);
      renderAdminWorkspace();
      openApprovalDispatchModal(learners[idx], 'rejected');
      showToast(`${learners[idx].name} marked as Rejected.`, 'info');
    }

    function deleteLearner(id) {
      learners = learners.filter(l => l.id !== id);
      saveLearners(learners);
      renderAdminWorkspace();
      showToast('Learner record deleted.', 'info');
    }

    function resetDemoLearners() {
      saveLearners(JSON.parse(JSON.stringify(SEED_LEARNERS)));
      renderAdminWorkspace();
      showToast('Sample learner records restored.');
    }

    function openApprovalDispatchModal(learner, actionType) {
      const modal = document.getElementById('approval-dispatch-modal');
      const title = document.getElementById('dispatch-modal-title');
      const subtitle = document.getElementById('dispatch-modal-subtitle');
      const body = document.getElementById('dispatch-modal-body');

      let msgText = '';
      let emailSubject = '';

      if (actionType === 'approved') {
        title.textContent = `Enrollment Approved: ${learner.name}`;
        subtitle.textContent = 'Dispatch official approval notification via Email or WhatsApp';
        emailSubject = 'Approved: Unit Four - Instructional Leadership in the 21st Century';
        msgText = adminConfig.welcomeTemplate
          .replace(/\{name\}/g, learner.name)
          .replace(/\{email\}/g, learner.email)
          .replace(/\{role\}/g, learner.role)
          .replace(/\{school\}/g, learner.school);
      } else {
        title.textContent = `Enrollment Status Updated: ${learner.name}`;
        subtitle.textContent = 'Optional notification to applicant via Email or WhatsApp';
        emailSubject = 'Update: Unit Four LMS Enrollment Status';
        msgText = `Hello ${learner.name}, thank you for applying to Unit Four: Teacher Professional Learning, Coaching, and Collaboration. At this time, your enrollment request was not approved. Please contact the Course Administrator (${adminConfig.adminSupportEmail}) for further details.`;
      }

      const mailtoHref = buildMailtoUrl(learner.email, emailSubject, msgText);
      const waHref = buildWhatsAppUrl(learner.whatsapp, msgText);

      body.innerHTML = `
        <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 text-xs space-y-1">
          <div><strong>Recipient:</strong> ${escapeHtml(learner.name)} (${escapeHtml(learner.role)})</div>
          <div><strong>Email:</strong> ${escapeHtml(learner.email)}</div>
          <div><strong>WhatsApp:</strong> ${escapeHtml(learner.whatsapp)}</div>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Prepared Notification Message</label>
          <textarea rows="4" id="dispatch-message-preview" class="w-full p-3 text-xs border border-slate-300 rounded-xl bg-white focus:ring-2 focus:ring-brand-500 focus:outline-none">${escapeHtml(msgText)}</textarea>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
          <a href="${mailtoHref}" class="flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl bg-brand-600 text-white text-xs font-bold hover:bg-brand-700 transition shadow-xs">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
            Send Approval via Email
          </a>
          <a href="${waHref}" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl bg-green-600 text-white text-xs font-bold hover:bg-green-700 transition shadow-xs">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/></svg>
            Send Approval via WhatsApp
          </a>
        </div>
      `;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeApprovalDispatchModal() {
      const modal = document.getElementById('approval-dispatch-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function renderAdminSettingsTab() {
      return `
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <!-- Card 1: Change Admin Login Email & Password -->
          <div class="bg-white rounded-2xl border border-slate-200 shadow-xs p-6 space-y-4">
            <div>
              <h3 class="text-base font-bold text-slate-900">Admin Credentials & Password Change</h3>
              <p class="text-xs text-slate-500 mt-0.5">Update the Course Admin login email or change the default password (<code>54025402</code>).</p>
            </div>

            <form onsubmit="handleAdminCredentialsUpdate(event)" class="space-y-3.5">
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Primary Admin Login Email</label>
                <input type="email" id="cfg-admin-email" required value="${escapeHtml(adminConfig.primaryEmail)}" class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Current Admin Password (Required to Save)</label>
                <input type="password" id="cfg-current-pass" required placeholder="Enter current password (e.g., 54025402)" class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">New Admin Password</label>
                  <input type="password" id="cfg-new-pass" minlength="4" placeholder="Leave blank to keep current" class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Confirm New Password</label>
                  <input type="password" id="cfg-confirm-pass" minlength="4" placeholder="Re-enter new password" class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
                </div>
              </div>
              <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-slate-900 text-white text-xs font-bold hover:bg-slate-800 transition">
                Save Updated Admin Email & Password
              </button>
            </form>
          </div>

          <!-- Card 2: Course Access Control & Notification Channels -->
          <div class="bg-white rounded-2xl border border-slate-200 shadow-xs p-6 space-y-4">
            <div>
              <h3 class="text-base font-bold text-slate-900">Access Control & Notification Settings</h3>
              <p class="text-xs text-slate-500 mt-0.5">Configure Admin WhatsApp/Email contacts, approval mode, and welcome message.</p>
            </div>

            <form onsubmit="handleAdminCourseSettingsUpdate(event)" class="space-y-3.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Admin WhatsApp Number</label>
                  <input type="tel" id="cfg-admin-wa" required value="${escapeHtml(adminConfig.adminWhatsApp)}" class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Admin Support Email</label>
                  <input type="email" id="cfg-support-email" required value="${escapeHtml(adminConfig.adminSupportEmail)}" class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none" />
                </div>
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Enrollment Access Mode</label>
                <select id="cfg-access-mode" class="w-full px-3.5 py-2 text-sm border border-slate-300 rounded-xl bg-white focus:ring-2 focus:ring-brand-500 focus:outline-none">
                  <option value="approval_required" ${adminConfig.accessMode === 'approval_required' ? 'selected' : ''}>Require Admin Approval (Default — Email & WhatsApp)</option>
                  <option value="auto_approve" ${adminConfig.accessMode === 'auto_approve' ? 'selected' : ''}>Auto-Approve New Registrations Immediately</option>
                </select>
              </div>

              <label class="flex items-center gap-2.5 p-3 rounded-xl bg-slate-50 border border-slate-200 cursor-pointer">
                <input type="checkbox" id="cfg-assessments-enabled" ${adminConfig.assessmentsEnabled ? 'checked' : ''} class="w-4 h-4 rounded text-brand-600" />
                <span class="text-xs font-semibold text-slate-800">Enable Unit Quiz (Section U) & Written Assignment (Section V) Submissions</span>
              </label>

              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Approval Email / WhatsApp Template ({name}, {email}, {role}, {school})</label>
                <textarea rows="3" id="cfg-welcome-template" class="w-full p-3 text-xs border border-slate-300 rounded-xl focus:ring-2 focus:ring-brand-500 focus:outline-none">${escapeHtml(adminConfig.welcomeTemplate)}</textarea>
              </div>

              <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-emerald-600 text-white text-xs font-bold hover:bg-emerald-700 transition">
                Save Course Access & Notification Settings
              </button>
            </form>
          </div>

          <!-- Card 3: Certificate Signatories (Course Admin & Instructors) -->
          <div class="bg-white rounded-2xl border border-slate-200 shadow-xs p-6 space-y-4 lg:col-span-2">
            <div>
              <h3 class="text-base font-bold text-slate-900">Certificate Signatories (Course Admin & Instructors)</h3>
              <p class="text-xs text-slate-500 mt-0.5">Customize the Course Administrator and Instructor names and titles printed on every Certificate of Completion.</p>
            </div>

            <form onsubmit="handleCertificateFacultyUpdate(event)" class="grid grid-cols-1 md:grid-cols-3 gap-4">
              <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 space-y-2.5">
                <div class="text-xs font-bold uppercase text-emerald-700">Course Administrator</div>
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Admin Name</label>
                  <input type="text" id="cfg-cert-admin-name" required value="${escapeHtml(adminConfig.adminName)}" class="w-full px-3 py-2 text-xs border border-slate-300 rounded-xl bg-white focus:ring-2 focus:ring-brand-500 focus:outline-none" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Admin Title</label>
                  <input type="text" id="cfg-cert-admin-title" required value="${escapeHtml(adminConfig.adminTitle)}" class="w-full px-3 py-2 text-xs border border-slate-300 rounded-xl bg-white focus:ring-2 focus:ring-brand-500 focus:outline-none" />
                </div>
              </div>

              <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 space-y-2.5">
                <div class="text-xs font-bold uppercase text-brand-700">Lead Instructor</div>
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Lead Instructor Name</label>
                  <input type="text" id="cfg-cert-lead-name" required value="${escapeHtml(adminConfig.leadInstructorName)}" class="w-full px-3 py-2 text-xs border border-slate-300 rounded-xl bg-white focus:ring-2 focus:ring-brand-500 focus:outline-none" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Lead Instructor Title</label>
                  <input type="text" id="cfg-cert-lead-title" required value="${escapeHtml(adminConfig.leadInstructorTitle)}" class="w-full px-3 py-2 text-xs border border-slate-300 rounded-xl bg-white focus:ring-2 focus:ring-brand-500 focus:outline-none" />
                </div>
              </div>

              <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 space-y-2.5">
                <div class="text-xs font-bold uppercase text-indigo-700">Co-Instructor / Faculty</div>
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Co-Instructor Name</label>
                  <input type="text" id="cfg-cert-co-name" required value="${escapeHtml(adminConfig.coInstructorName)}" class="w-full px-3 py-2 text-xs border border-slate-300 rounded-xl bg-white focus:ring-2 focus:ring-brand-500 focus:outline-none" />
                </div>
                <div>
                  <label class="block text-xs font-semibold text-slate-700 mb-1">Co-Instructor Title</label>
                  <input type="text" id="cfg-cert-co-title" required value="${escapeHtml(adminConfig.coInstructorTitle)}" class="w-full px-3 py-2 text-xs border border-slate-300 rounded-xl bg-white focus:ring-2 focus:ring-brand-500 focus:outline-none" />
                </div>
              </div>

              <div class="md:col-span-3 flex justify-end">
                <button type="submit" class="px-5 py-2.5 rounded-xl bg-brand-600 text-white text-xs font-bold hover:bg-brand-700 transition shadow-xs">
                  Save Certificate Admin & Instructors
                </button>
              </div>
            </form>
          </div>
        </div>
      `;
    }

    function handleCertificateFacultyUpdate(e) {
      e.preventDefault();
      adminConfig.adminName = document.getElementById('cfg-cert-admin-name').value.trim();
      adminConfig.adminTitle = document.getElementById('cfg-cert-admin-title').value.trim();
      adminConfig.leadInstructorName = document.getElementById('cfg-cert-lead-name').value.trim();
      adminConfig.leadInstructorTitle = document.getElementById('cfg-cert-lead-title').value.trim();
      adminConfig.coInstructorName = document.getElementById('cfg-cert-co-name').value.trim();
      adminConfig.coInstructorTitle = document.getElementById('cfg-cert-co-title').value.trim();
      saveAdminConfig(adminConfig);
      showToast('Certificate Admin & Instructor signatories updated!');
    }

    function handleAdminCredentialsUpdate(e) {
      e.preventDefault();
      const newEmail = document.getElementById('cfg-admin-email').value.trim().toLowerCase();
      const currentPass = document.getElementById('cfg-current-pass').value;
      const newPass = document.getElementById('cfg-new-pass').value;
      const confirmPass = document.getElementById('cfg-confirm-pass').value;

      if (currentPass !== adminConfig.password) {
        showToast('Current Admin password is incorrect.', 'info');
        return;
      }

      if (newPass || confirmPass) {
        if (newPass !== confirmPass) {
          showToast('New password and confirmation do not match.', 'info');
          return;
        }
        adminConfig.password = newPass;
      }

      adminConfig.primaryEmail = newEmail;
      saveAdminConfig(adminConfig);

      if (currentSession && currentSession.role === 'admin') {
        currentSession.email = newEmail;
        saveSession(currentSession);
      }

      renderAdminWorkspace();
      showToast('Admin email & password updated! Future logins will use the new credentials.');
    }

    function handleAdminCourseSettingsUpdate(e) {
      e.preventDefault();
      adminConfig.adminWhatsApp = document.getElementById('cfg-admin-wa').value.trim();
      adminConfig.adminSupportEmail = document.getElementById('cfg-support-email').value.trim();
      adminConfig.accessMode = document.getElementById('cfg-access-mode').value;
      adminConfig.assessmentsEnabled = document.getElementById('cfg-assessments-enabled').checked;
      adminConfig.welcomeTemplate = document.getElementById('cfg-welcome-template').value.trim();
      saveAdminConfig(adminConfig);
      showToast('Course access & notification settings saved!');
    }

    // =========================================================================
    // 5. PORTFOLIO SUMMARY MODAL & EXPORT
    // =========================================================================
    function openSummaryModal() {
      const modal = document.getElementById('summary-modal');
      const body = document.getElementById('summary-modal-body');

      const completedCount = state.completedSections.length;
      const pct = Math.round((completedCount / SECTIONS.length) * 100);

      let quizScoreText = "Not yet submitted";
      if (state.quizSubmitted) {
        let s = 0;
        QUIZ_QUESTIONS.forEach((q, i) => { if (state.quizAnswers[i] === q.answer) s += 2; });
        quizScoreText = `${s} / 20 Marks (${Math.round((s / 20) * 100)}%)`;
      }

      const journalWords = state.reflectionJournalText.trim() ? state.reflectionJournalText.trim().split(/\s+/).length : 0;
      const assignWords = state.assignmentDraftText.trim() ? state.assignmentDraftText.trim().split(/\s+/).length : 0;

      body.innerHTML = `
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
          <div class="p-3.5 rounded-xl bg-brand-50 border border-brand-200">
            <div class="text-[11px] font-bold uppercase text-brand-700">Completion</div>
            <div class="text-lg font-extrabold text-brand-950 mt-0.5">${pct}%</div>
            <div class="text-[11px] text-brand-800">${completedCount} of 26 sections</div>
          </div>
          <div class="p-3.5 rounded-xl bg-emerald-50 border border-emerald-200">
            <div class="text-[11px] font-bold uppercase text-emerald-700">Unit Quiz</div>
            <div class="text-sm font-extrabold text-emerald-950 mt-1">${quizScoreText}</div>
          </div>
          <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200">
            <div class="text-[11px] font-bold uppercase text-slate-500">Assignment Draft</div>
            <div class="text-sm font-extrabold text-slate-900 mt-1">${assignWords} words</div>
          </div>
          <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200">
            <div class="text-[11px] font-bold uppercase text-slate-500">Reflection Journal</div>
            <div class="text-sm font-extrabold text-slate-900 mt-1">${journalWords} words</div>
          </div>
        </div>

        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-2">Section Completion Checklist (A–Z)</h4>
          <div class="grid grid-cols-4 sm:grid-cols-7 gap-1.5">
            ${SECTIONS.map(sec => {
              const done = state.completedSections.includes(sec.id);
              return `
                <button onclick="closeSummaryModal(); selectSection('${sec.id}')" class="p-2 rounded-lg text-xs font-bold border text-center transition ${
                  done ? 'bg-emerald-100 border-emerald-300 text-emerald-900' : 'bg-slate-50 border-slate-200 text-slate-500 hover:bg-slate-100'
                }">
                  ${sec.id} ${done ? '✓' : ''}
                </button>
              `;
            }).join('')}
          </div>
        </div>
      `;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeSummaryModal() {
      const modal = document.getElementById('summary-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function copyPortfolioText() {
      const lines = [
        "INSTRUCTIONAL LEADERSHIP IN THE 21ST CENTURY",
        "UNIT FOUR: TEACHER PROFESSIONAL LEARNING, COACHING, AND COLLABORATION",
        `Progress: ${state.completedSections.length}/26 Sections Completed`,
        "\n--- WRITTEN ASSIGNMENT DRAFT ---",
        state.assignmentDraftText || "[No draft entered]",
        "\n--- REFLECTION JOURNAL ---",
        state.reflectionJournalText || "[No journal entry]"
      ];
      copyTextToClipboard(lines.join('\n'), 'Full Unit Four portfolio copied!');
    }

    function resetAllProgress() {
      state = { ...defaultState };
      saveState();
      renderSidebar('');
      renderCurrentSection();
      closeSummaryModal();
      showToast('All module progress and notes cleared.', 'info');
    }

    // =========================================================================
    // 5B. CERTIFICATE OF COMPLETION (ADMIN & INSTRUCTORS)
    // =========================================================================
    function getCertificateDetails() {
      const recipientName = currentSession ? currentSession.name : 'Course Participant';
      const recipientRole = currentSession ? (currentSession.position || 'Educator') : 'Educator';
      const recipientSchool = (currentSession && currentSession.school) ? currentSession.school : 'Instructional Leadership Cohort';
      const completedCount = state.completedSections.length;
      const pct = Math.round((completedCount / SECTIONS.length) * 100);

      let quizScore = 0;
      if (state.quizSubmitted) {
        QUIZ_QUESTIONS.forEach((q, idx) => {
          if (state.quizAnswers[idx] === q.answer) quizScore += 2;
        });
      }

      const issueDate = new Date().toLocaleDateString('en-US', {
        year: 'numeric',
        month: 'long',
        day: 'numeric'
      });

      const certId = `IL21-U4-${(currentSession ? currentSession.email : 'LMS').slice(0, 4).toUpperCase()}-2026`;

      return {
        recipientName,
        recipientRole,
        recipientSchool,
        completedCount,
        totalSections: SECTIONS.length,
        pct,
        quizScore,
        quizSubmitted: state.quizSubmitted,
        issueDate,
        certId
      };
    }

    function openCertificateModal() {
      const modal = document.getElementById('certificate-modal');
      const body = document.getElementById('certificate-modal-body');
      const d = getCertificateDetails();

      body.innerHTML = `
        <div class="bg-white rounded-2xl border-4 border-double border-brand-800 p-6 sm:p-10 shadow-md text-center relative overflow-hidden">
          <div class="text-[11px] font-extrabold uppercase tracking-[0.22em] text-brand-700">
            Instructional Leadership in the 21st Century
          </div>
          <h2 class="mt-2 text-2xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
            Certificate of Completion
          </h2>
          <p class="mt-2 text-xs sm:text-sm text-slate-500">
            This official record certifies that
          </p>

          <div class="mt-4 py-2 px-4 inline-block border-b-2 border-brand-600">
            <div class="text-xl sm:text-3xl font-extrabold text-brand-900">${escapeHtml(d.recipientName)}</div>
            <div class="text-xs font-semibold text-slate-600 mt-0.5">
              ${escapeHtml(d.recipientRole)} • ${escapeHtml(d.recipientSchool)}
            </div>
          </div>

          <p class="mt-5 max-w-2xl mx-auto text-xs sm:text-sm text-slate-700 leading-relaxed">
            has engaged with <strong>Unit Four: Teacher Professional Learning, Coaching, and Collaboration</strong> (5–7 Hours • 100-Mark Assessment Framework), covering adult learning principles, evidence-based needs analysis, coaching conversations, peer observation, PLCs, lesson study, and four-level evaluation.
          </p>

          <div class="mt-6 grid grid-cols-3 gap-3 max-w-xl mx-auto text-center">
            <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
              <div class="text-[10px] font-bold uppercase text-slate-400">Module Progress</div>
              <div class="text-sm sm:text-base font-extrabold text-slate-900 mt-0.5">${d.pct}% (${d.completedCount}/${d.totalSections})</div>
            </div>
            <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
              <div class="text-[10px] font-bold uppercase text-slate-400">Unit Quiz Score</div>
              <div class="text-sm sm:text-base font-extrabold text-brand-700 mt-0.5">${d.quizSubmitted ? `${d.quizScore}/20` : 'In Progress'}</div>
            </div>
            <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
              <div class="text-[10px] font-bold uppercase text-slate-400">Date Issued</div>
              <div class="text-xs sm:text-sm font-bold text-slate-900 mt-1">${escapeHtml(d.issueDate)}</div>
            </div>
          </div>

          <!-- Course Administrator & Instructors Signatories -->
          <div class="mt-8 pt-6 border-t border-slate-200 grid grid-cols-1 sm:grid-cols-3 gap-6 text-center">
            <div class="flex flex-col items-center">
              <div class="font-serif italic text-base text-slate-800 border-b border-slate-400 pb-1 px-4 w-48 truncate">${escapeHtml(adminConfig.leadInstructorName)}</div>
              <div class="mt-1.5 text-xs font-bold text-slate-900">${escapeHtml(adminConfig.leadInstructorName)}</div>
              <div class="text-[11px] text-brand-700 font-semibold">${escapeHtml(adminConfig.leadInstructorTitle)}</div>
            </div>

            <div class="flex flex-col items-center">
              <div class="font-serif italic text-base text-slate-800 border-b border-slate-400 pb-1 px-4 w-48 truncate">${escapeHtml(adminConfig.coInstructorName)}</div>
              <div class="mt-1.5 text-xs font-bold text-slate-900">${escapeHtml(adminConfig.coInstructorName)}</div>
              <div class="text-[11px] text-indigo-700 font-semibold">${escapeHtml(adminConfig.coInstructorTitle)}</div>
            </div>

            <div class="flex flex-col items-center">
              <div class="font-serif italic text-base text-slate-800 border-b border-slate-400 pb-1 px-4 w-48 truncate">${escapeHtml(adminConfig.adminName)}</div>
              <div class="mt-1.5 text-xs font-bold text-slate-900">${escapeHtml(adminConfig.adminName)}</div>
              <div class="text-[11px] text-emerald-700 font-semibold">${escapeHtml(adminConfig.adminTitle)}</div>
              <div class="text-[10px] font-mono text-slate-500 mt-0.5">${escapeHtml(adminConfig.adminSupportEmail)}</div>
            </div>
          </div>

          <div class="mt-6 text-[10px] font-mono text-slate-400">
            Certificate ID: ${escapeHtml(d.certId)} • Course Admin WhatsApp: ${escapeHtml(adminConfig.adminWhatsApp)}
          </div>
        </div>
      `;

      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeCertificateModal() {
      const modal = document.getElementById('certificate-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function copyCertificateSummary() {
      const d = getCertificateDetails();
      const text = [
        "CERTIFICATE OF COMPLETION",
        "Course: Instructional Leadership in the 21st Century",
        "Unit: Unit Four — Teacher Professional Learning, Coaching, and Collaboration",
        `Learner: ${d.recipientName} (${d.recipientRole} — ${d.recipientSchool})`,
        `Progress: ${d.pct}% (${d.completedCount}/${d.totalSections} Sections) | Quiz: ${d.quizSubmitted ? d.quizScore + '/20' : 'In Progress'}`,
        `Lead Instructor: ${adminConfig.leadInstructorName} (${adminConfig.leadInstructorTitle})`,
        `Co-Instructor: ${adminConfig.coInstructorName} (${adminConfig.coInstructorTitle})`,
        `Course Administrator: ${adminConfig.adminName} (${adminConfig.adminTitle} • ${adminConfig.adminSupportEmail})`,
        `Date Issued: ${d.issueDate} | Certificate ID: ${d.certId}`
      ].join('\n');
      copyTextToClipboard(text, 'Certificate summary copied!');
    }

    // =========================================================================
    // 6. INITIALIZATION
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      updateAdminHelperDisplay();
      if (currentSession) {
        enterLMSApp();
      } else {
        document.getElementById('auth-gate').classList.remove('hidden');
        document.getElementById('lms-app-shell').classList.add('hidden');
      }
    });
  </script>
</body>
</html>
