&lt;!DOCTYPE html&gt;
&lt;html lang=&quot;fr&quot; class=&quot;h-full&quot;&gt;
&lt;head&gt;
  &lt;meta charset=&quot;UTF-8&quot; /&gt;
  &lt;meta name=&quot;viewport&quot; content=&quot;width=device-width, initial-scale=1.0&quot; /&gt;
  &lt;title&gt;MonBudget Pro — Gestion des Revenus Salariaux &amp; Dépenses&lt;/title&gt;
  &lt;script src=&quot;https://cdn.tailwindcss.com/3.4.17&quot;&gt;&lt;/script&gt;
  &lt;script src=&quot;https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js&quot;&gt;&lt;/script&gt;
  &lt;script src=&quot;https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js&quot;&gt;&lt;/script&gt;
  &lt;link rel=&quot;preconnect&quot; href=&quot;https://fonts.googleapis.com&quot; /&gt;
  &lt;link rel=&quot;preconnect&quot; href=&quot;https://fonts.gstatic.com&quot; crossorigin /&gt;
  &lt;link href=&quot;https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&amp;display=swap&quot; rel=&quot;stylesheet&quot; /&gt;
  &lt;script&gt;
    tailwind.config = {
      darkMode: &#39;class&#39;,
      theme: {
        extend: {
          fontFamily: { sans: [&#39;Inter&#39;, &#39;system-ui&#39;, &#39;-apple-system&#39;, &#39;sans-serif&#39;] },
          colors: {
            brand: {
              50: &#39;#eef2ff&#39;,
              100: &#39;#e0e7ff&#39;,
              200: &#39;#c7d2fe&#39;,
              300: &#39;#a5b4fc&#39;,
              400: &#39;#818cf8&#39;,
              500: &#39;#6366f1&#39;,
              600: &#39;#4f46e5&#39;,
              700: &#39;#4338ca&#39;,
              800: &#39;#3730a3&#39;,
              900: &#39;#312e81&#39;,
            }
          }
        }
      }
    };
  &lt;/script&gt;
  &lt;style&gt;
    html, body { font-family: &#39;Inter&#39;, system-ui, -apple-system, sans-serif; }
    .custom-scrollbar::-webkit-scrollbar { width: 6px; height: 6px; }
    .custom-scrollbar::-webkit-scrollbar-track { background: transparent; }
    .custom-scrollbar::-webkit-scrollbar-thumb { background: rgba(100,116,139,0.28); border-radius: 9999px; }
    .custom-scrollbar::-webkit-scrollbar-thumb:hover { background: rgba(100,116,139,0.45); }
    .nav-item.active {
      background-color: #4f46e5;
      color: #ffffff;
      box-shadow: 0 4px 12px -2px rgba(79,70,229,0.35);
    }
    .dark .nav-item.active {
      background-color: #6366f1;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade { animation: fadeIn 0.22s ease-out; }
    .modal-backdrop { backdrop-filter: blur(4px); }
    @media print {
      .no-print { display: none !important; }
      body { background: #fff !important; color: #000 !important; }
    }
  &lt;/style&gt;
&lt;/head&gt;
&lt;body class=&quot;h-full bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 antialiased&quot;&gt;

  &lt;!-- ================= LOCK / AUTH SCREEN ================= --&gt;
  &lt;div id=&quot;authGate&quot; class=&quot;no-print fixed inset-0 z-[100] flex items-center justify-center p-4 bg-gradient-to-br from-slate-950 via-slate-900 to-indigo-950&quot;&gt;
    &lt;div class=&quot;w-full max-w-md bg-white dark:bg-slate-900 rounded-3xl shadow-2xl border border-slate-200/80 dark:border-slate-800 overflow-hidden animate-fade&quot;&gt;
      &lt;div class=&quot;px-7 pt-8 pb-5 text-center&quot;&gt;
        &lt;div class=&quot;w-14 h-14 mx-auto rounded-2xl bg-gradient-to-br from-brand-600 to-indigo-500 text-white flex items-center justify-center shadow-lg shadow-indigo-500/30 mb-4&quot;&gt;
          &lt;i data-lucide=&quot;lock&quot; class=&quot;w-7 h-7&quot;&gt;&lt;/i&gt;
        &lt;/div&gt;
        &lt;h2 class=&quot;text-xl font-bold tracking-tight text-slate-900 dark:text-white&quot;&gt;MonBudget Pro&lt;/h2&gt;
        &lt;p id=&quot;authSubtitle&quot; class=&quot;text-xs text-slate-500 dark:text-slate-400 mt-1&quot;&gt;Espace personnel verrouillé&lt;/p&gt;
      &lt;/div&gt;

      <!-- First-time Setup Form -->
      <form id="authSetupForm" class="px-7 pb-8 space-y-4 hidden">
        <div class="p-3 rounded-xl bg-brand-50 dark:bg-brand-950/50 border border-brand-100 dark:border-brand-900 text-xs text-brand-800 dark:text-brand-200">
          Créez votre accès privé pour verrouiller vos revenus et dépenses sur cet appareil.
        </div>
        <div>
          <label for="setupUsername" class="block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1">Nom d'utilisateur</label>
          <input id="setupUsername" type="text" required autocomplete="username" placeholder="Ex: mon_nom" class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-brand-500" />
        </div>
        <div>
          <label for="setupPassword" class="block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1">Mot de passe (min. 4 caractères)</label>
          <div class="relative">
            <input id="setupPassword" type="password" required minlength="4" autocomplete="new-password" placeholder="Choisissez un mot de passe fort" class="w-full pl-3.5 pr-10 py-2.5 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-brand-500" />
            <button type="button" data-toggle-pwd="setupPassword" class="absolute right-2.5 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 p-1" aria-label="Afficher le mot de passe">
              <i data-lucide="eye" class="w-4 h-4"></i>
            </button>
          </div>
        </div>
        <div>
          <label for="setupPasswordConfirm" class="block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1">Confirmer le mot de passe</label>
          <input id="setupPasswordConfirm" type="password" required minlength="4" autocomplete="new-password" placeholder="Répétez le mot de passe" class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-brand-500" />
        </div>
        <p id="setupError" class="text-xs font-medium text-rose-600 dark:text-rose-400 hidden"></p>
        <button type="submit" class="w-full py-2.5 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-sm font-semibold shadow-md shadow-indigo-500/20 transition flex items-center justify-center gap-2">
          <i data-lucide="shield-check" class="w-4 h-4"></i>
          Activer le verrouillage
        </button>
      </form>

      <!-- Login Form -->
      <form id="authLoginForm" class="px-7 pb-8 space-y-4 hidden">
        <div class="text-center text-xs text-slate-500 dark:text-slate-400">
          Connectez-vous en tant que <strong id="loginUsernameDisplay" class="text-slate-900 dark:text-white">utilisateur</strong>
        </div>
        <div>
          <label for="loginPassword" class="block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1">Mot de passe</label>
          <div class="relative">
            <input id="loginPassword" type="password" required autocomplete="current-password" placeholder="Entrez votre mot de passe" class="w-full pl-3.5 pr-10 py-2.5 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 text-slate-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-brand-500" />
            <button type="button" data-toggle-pwd="loginPassword" class="absolute right-2.5 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 p-1" aria-label="Afficher le mot de passe">
              <i data-lucide="eye" class="w-4 h-4"></i>
            </button>
          </div>
        </div>
        <p id="loginError" class="text-xs font-medium text-rose-600 dark:text-rose-400 hidden"></p>
        <button id="loginSubmitBtn" type="submit" class="w-full py-2.5 rounded-xl bg-brand-600 hover:bg-brand-700 disabled:opacity-50 disabled:cursor-not-allowed text-white text-sm font-semibold shadow-md shadow-indigo-500/20 transition flex items-center justify-center gap-2">
          <i data-lucide="unlock" class="w-4 h-4"></i>
          Déverrouiller
        </button>
        <p class="text-[11px] text-center text-slate-400">Protection locale par empreinte SHA-256 salée</p>
      </form>
    </div>
  &lt;/div&gt;

  &lt;div id=&quot;appShell&quot; class=&quot;min-h-screen flex flex-col lg:flex-row transition duration-200&quot;&gt;

    <!-- Sidebar Desktop -->
    <aside class="no-print hidden lg:flex lg:flex-col lg:w-64 lg:fixed lg:inset-y-0 bg-white dark:bg-slate-900 border-r border-slate-200 dark:border-slate-800 z-30">
      <div class="flex items-center gap-3 px-6 py-5 border-b border-slate-100 dark:border-slate-800">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-brand-600 to-indigo-500 flex items-center justify-center text-white shadow-md">
          <i data-lucide="wallet" class="w-5 h-5"></i>
        </div>
        <div>
          <h1 class="text-base font-bold tracking-tight text-slate-900 dark:text-white leading-tight">MonBudget Pro</h1>
          <p class="text-xs text-slate-500 dark:text-slate-400">Revenus & Dépenses</p>
        </div>
      </div>

      <nav class="flex-1 px-3 py-4 space-y-1 overflow-y-auto custom-scrollbar" aria-label="Navigation principale">
        <button data-tab="dashboard" class="nav-item active w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
          <i data-lucide="layout-dashboard" class="w-4 h-4"></i>
          <span>Tableau de bord</span>
        </button>
        <button data-tab="income" class="nav-item w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
          <i data-lucide="trending-up" class="w-4 h-4"></i>
          <span>Revenus salariaux</span>
        </button>
        <button data-tab="expenses" class="nav-item w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
          <i data-lucide="receipt" class="w-4 h-4"></i>
          <span>Dépenses</span>
        </button>
        <button data-tab="budgets" class="nav-item w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
          <i data-lucide="pie-chart" class="w-4 h-4"></i>
          <span>Budgets & Plafonds</span>
        </button>
        <button data-tab="goals" class="nav-item w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
          <i data-lucide="target" class="w-4 h-4"></i>
          <span>Objectifs d'épargne</span>
        </button>
        <button data-tab="invest" class="nav-item w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
          <i data-lucide="sparkles" class="w-4 h-4"></i>
          <span>Conseil Épargne (24h)</span>
        </button>
        <button data-tab="settings" class="nav-item w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
          <i data-lucide="settings" class="w-4 h-4"></i>
          <span>Paramètres & Export</span>
        </button>
      </nav>

      <div class="p-4 border-t border-slate-100 dark:border-slate-800">
        <div class="rounded-xl bg-gradient-to-br from-slate-900 to-slate-800 dark:from-slate-800 dark:to-slate-900 p-4 text-white">
          <div class="flex items-center justify-between mb-1">
            <span class="text-xs font-medium text-slate-300">Solde cumulé</span>
            <i data-lucide="shield-check" class="w-4 h-4 text-emerald-400"></i>
          </div>
          <p id="sidebarTotalBalance" class="text-lg font-bold tracking-tight">0 FCFA</p>
          <p class="text-[11px] text-slate-400 mt-1">Sauvegardé localement</p>
        </div>
        <button id="sidebarLockBtn" type="button" class="mt-3 w-full flex items-center justify-center gap-2 px-3 py-2 rounded-xl text-xs font-semibold border border-slate-200 dark:border-slate-700 text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 hover:text-rose-600 dark:hover:text-rose-400 transition">
          <i data-lucide="lock" class="w-3.5 h-3.5"></i>
          <span>Verrouiller la session</span>
        </button>
      </div>
    </aside>

    <!-- Mobile Top Header & Drawer -->
    <header class="no-print lg:hidden sticky top-0 z-30 bg-white/95 dark:bg-slate-900/95 backdrop-blur border-b border-slate-200 dark:border-slate-800 px-4 py-3 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <button id="mobileMenuBtn" type="button" aria-label="Ouvrir le menu" class="p-2 rounded-lg text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">
          <i data-lucide="menu" class="w-5 h-5"></i>
        </button>
        <div class="flex items-center gap-2">
          <div class="w-8 h-8 rounded-lg bg-brand-600 text-white flex items-center justify-center">
            <i data-lucide="wallet" class="w-4 h-4"></i>
          </div>
          <span class="font-bold text-sm tracking-tight">MonBudget Pro</span>
        </div>
      </div>
      <div class="flex items-center gap-2">
        <button id="mobileLockBtn" type="button" aria-label="Verrouiller" class="p-2 rounded-lg text-slate-600 dark:text-slate-300 hover:bg-rose-50 dark:hover:bg-rose-950/50 hover:text-rose-600">
          <i data-lucide="lock" class="w-4 h-4"></i>
        </button>
        <button id="mobileThemeBtn" type="button" aria-label="Changer de thème" class="p-2 rounded-lg text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800">
          <i data-lucide="moon" class="w-4 h-4"></i>
        </button>
        <button id="mobileQuickAddBtn" type="button" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-brand-600 text-white text-xs font-semibold hover:bg-brand-700 transition">
          <i data-lucide="plus" class="w-3.5 h-3.5"></i>
          Ajouter
        </button>
      </div>
    </header>

    <!-- Mobile Drawer Overlay -->
    <div id="mobileDrawer" class="no-print fixed inset-0 z-40 hidden lg:hidden">
      <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-slate-900/50 modal-backdrop"></div>
      <div class="relative w-64 max-w-[80vw] h-full bg-white dark:bg-slate-900 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between px-5 py-4 border-b border-slate-100 dark:border-slate-800">
          <span class="font-bold text-base">MonBudget Pro</span>
          <button id="mobileDrawerClose" type="button" class="p-1.5 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-800">
            <i data-lucide="x" class="w-5 h-5"></i>
          </button>
        </div>
        <nav class="flex-1 p-3 space-y-1">
          <button data-tab="dashboard" class="nav-item active w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
            <i data-lucide="layout-dashboard" class="w-4 h-4"></i><span>Tableau de bord</span>
          </button>
          <button data-tab="income" class="nav-item w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
            <i data-lucide="trending-up" class="w-4 h-4"></i><span>Revenus salariaux</span>
          </button>
          <button data-tab="expenses" class="nav-item w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
            <i data-lucide="receipt" class="w-4 h-4"></i><span>Dépenses</span>
          </button>
          <button data-tab="budgets" class="nav-item w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
            <i data-lucide="pie-chart" class="w-4 h-4"></i><span>Budgets & Plafonds</span>
          </button>
          <button data-tab="goals" class="nav-item w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
            <i data-lucide="target" class="w-4 h-4"></i><span>Objectifs d'épargne</span>
          </button>
          <button data-tab="invest" class="nav-item w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
            <i data-lucide="sparkles" class="w-4 h-4"></i><span>Conseil Épargne (24h)</span>
          </button>
          <button data-tab="settings" class="nav-item w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
            <i data-lucide="settings" class="w-4 h-4"></i><span>Paramètres & Export</span>
          </button>
        </nav>
      </div>
    </div>

    <!-- Main Content -->
    <main class="flex-1 lg:pl-64 flex flex-col min-w-0">
      <!-- Desktop Top Toolbar -->
      <div class="no-print sticky top-0 z-20 bg-slate-50/90 dark:bg-slate-950/90 backdrop-blur border-b border-slate-200/70 dark:border-slate-800/70 px-4 sm:px-6 lg:px-8 py-3.5">
        <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3">
          <div class="flex items-center gap-3">
            <div>
              <h2 id="pageTitle" class="text-lg sm:text-xl font-bold tracking-tight text-slate-900 dark:text-white">Tableau de bord</h2>
              <p id="pageSubtitle" class="text-xs text-slate-500 dark:text-slate-400">Aperçu financier mensuel et suivi de votre salaire</p>
            </div>
          </div>

          <div class="flex items-center gap-2 sm:gap-3 flex-wrap">
            <!-- Month Switcher -->
            <div class="flex items-center bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 rounded-xl shadow-sm">
              <button id="prevMonthBtn" type="button" aria-label="Mois précédent" class="p-2 text-slate-600 dark:text-slate-300 hover:text-brand-600 dark:hover:text-brand-400 hover:bg-slate-50 dark:hover:bg-slate-800 rounded-l-xl transition">
                <i data-lucide="chevron-left" class="w-4 h-4"></i>
              </button>
              <span id="currentMonthLabel" class="px-3 text-xs sm:text-sm font-semibold min-w-[130px] text-center capitalize">décembre 2026</span>
              <button id="nextMonthBtn" type="button" aria-label="Mois suivant" class="p-2 text-slate-600 dark:text-slate-300 hover:text-brand-600 dark:hover:text-brand-400 hover:bg-slate-50 dark:hover:bg-slate-800 rounded-r-xl transition">
                <i data-lucide="chevron-right" class="w-4 h-4"></i>
              </button>
            </div>

            <!-- Theme Toggle -->
            <button id="desktopThemeBtn" type="button" aria-label="Changer de thème" class="hidden sm:inline-flex items-center justify-center w-9 h-9 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition shadow-sm">
              <i data-lucide="moon" class="w-4 h-4"></i>
            </button>

            <!-- Primary CTA -->
            <button id="addTransactionBtn" type="button" class="hidden sm:inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-sm font-semibold shadow-sm transition">
              <i data-lucide="plus" class="w-4 h-4"></i>
              <span>Nouvelle opération</span>
            </button>
          </div>
        </div>
      </div>

      <!-- Views Container -->
      <div class="flex-1 px-4 sm:px-6 lg:px-8 py-6 max-w-7xl w-full mx-auto space-y-6">

        <!-- ================= DASHBOARD VIEW ================= -->
        <section id="view-dashboard" class="tab-view animate-fade space-y-6">
          <!-- 24h Savings Advisor Banner -->
          <div id="digestBanner" class="bg-gradient-to-r from-indigo-600 via-brand-600 to-emerald-600 rounded-2xl p-4 sm:p-5 text-white shadow-md flex flex-wrap items-center justify-between gap-4">
            <div class="flex items-start gap-3 min-w-0">
              <div class="w-10 h-10 rounded-xl bg-white/15 flex items-center justify-center flex-shrink-0">
                <i data-lucide="clock" class="w-5 h-5"></i>
              </div>
              <div class="min-w-0">
                <div class="flex flex-wrap items-center gap-2">
                  <h3 class="text-sm font-bold">Analyse épargne automatique (toutes les 24h)</h3>
                  <span id="bannerCountdown" class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-white/20">Prochaine : --:--:--</span>
                </div>
                <p id="bannerDigestText" class="text-xs text-white/90 mt-0.5">Calcul en cours de votre reste à épargner...</p>
              </div>
            </div>
            <button type="button" data-goto="invest" class="px-4 py-2 rounded-xl bg-white text-brand-700 hover:bg-slate-100 text-xs font-bold shadow-sm transition whitespace-nowrap">
              Voir les pistes sûres →
            </button>
          </div>
          <!-- KPI Grid -->
          <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 border border-slate-200/80 dark:border-slate-800 shadow-sm">
              <div class="flex items-center justify-between mb-3">
                <span class="text-xs font-semibold uppercase tracking-wide text-slate-500 dark:text-slate-400">Revenus du mois</span>
                <div class="w-9 h-9 rounded-xl bg-emerald-50 dark:bg-emerald-950/60 text-emerald-600 dark:text-emerald-400 flex items-center justify-center">
                  <i data-lucide="arrow-down-left" class="w-5 h-5"></i>
                </div>
              </div>
              <p id="kpiIncome" class="text-2xl font-bold text-slate-900 dark:text-white tracking-tight">0 FCFA</p>
              <p id="kpiIncomeSub" class="text-xs text-emerald-600 dark:text-emerald-400 mt-1.5 font-medium">0 opérations</p>
            </div>

            <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 border border-slate-200/80 dark:border-slate-800 shadow-sm">
              <div class="flex items-center justify-between mb-3">
                <span class="text-xs font-semibold uppercase tracking-wide text-slate-500 dark:text-slate-400">Dépenses du mois</span>
                <div class="w-9 h-9 rounded-xl bg-rose-50 dark:bg-rose-950/60 text-rose-600 dark:text-rose-400 flex items-center justify-center">
                  <i data-lucide="arrow-up-right" class="w-5 h-5"></i>
                </div>
              </div>
              <p id="kpiExpense" class="text-2xl font-bold text-slate-900 dark:text-white tracking-tight">0 FCFA</p>
              <p id="kpiExpenseSub" class="text-xs text-rose-600 dark:text-rose-400 mt-1.5 font-medium">0% du revenu</p>
            </div>

            <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 border border-slate-200/80 dark:border-slate-800 shadow-sm">
              <div class="flex items-center justify-between mb-3">
                <span class="text-xs font-semibold uppercase tracking-wide text-slate-500 dark:text-slate-400">Solde net mensuel</span>
                <div class="w-9 h-9 rounded-xl bg-brand-50 dark:bg-brand-950/60 text-brand-600 dark:text-brand-400 flex items-center justify-center">
                  <i data-lucide="scale" class="w-5 h-5"></i>
                </div>
              </div>
              <p id="kpiBalance" class="text-2xl font-bold text-slate-900 dark:text-white tracking-tight">0 FCFA</p>
              <p id="kpiBalanceSub" class="text-xs text-slate-500 dark:text-slate-400 mt-1.5">Reste disponible</p>
            </div>

            <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 border border-slate-200/80 dark:border-slate-800 shadow-sm">
              <div class="flex items-center justify-between mb-3">
                <span class="text-xs font-semibold uppercase tracking-wide text-slate-500 dark:text-slate-400">Taux d'épargne</span>
                <div class="w-9 h-9 rounded-xl bg-amber-50 dark:bg-amber-950/60 text-amber-600 dark:text-amber-400 flex items-center justify-center">
                  <i data-lucide="piggy-bank" class="w-5 h-5"></i>
                </div>
              </div>
              <p id="kpiSavingsRate" class="text-2xl font-bold text-slate-900 dark:text-white tracking-tight">0%</p>
              <div class="mt-2 h-1.5 w-full rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden">
                <div id="kpiSavingsBar" class="h-full rounded-full bg-amber-500 transition-all duration-300" style="width:0%"></div>
              </div>
            </div>
          </div>

          <!-- Charts Row -->
          <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            <div class="lg:col-span-2 bg-white dark:bg-slate-900 rounded-2xl p-5 sm:p-6 border border-slate-200/80 dark:border-slate-800 shadow-sm">
              <div class="flex items-center justify-between mb-4">
                <div>
                  <h3 class="text-sm sm:text-base font-bold text-slate-900 dark:text-white">Évolution Revenus vs Dépenses</h3>
                  <p class="text-xs text-slate-500 dark:text-slate-400">Comparaison sur les 6 derniers mois</p>
                </div>
                <span class="text-xs font-medium px-2.5 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300">6 mois</span>
              </div>
              <div class="relative h-72 w-full">
                <canvas id="trendChart"></canvas>
              </div>
            </div>

            <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 sm:p-6 border border-slate-200/80 dark:border-slate-800 shadow-sm flex flex-col">
              <div class="mb-4">
                <h3 class="text-sm sm:text-base font-bold text-slate-900 dark:text-white">Répartition des dépenses</h3>
                <p class="text-xs text-slate-500 dark:text-slate-400">Par catégorie sur le mois affiché</p>
              </div>
              <div class="relative h-56 w-full flex-shrink-0">
                <canvas id="categoryChart"></canvas>
              </div>
              <div id="categoryLegend" class="mt-4 space-y-2 text-xs overflow-y-auto max-h-36 custom-scrollbar"></div>
            </div>
          </div>

          <!-- Bottom Row: Recent Transactions + Budget Alerts -->
          <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            <div class="lg:col-span-2 bg-white dark:bg-slate-900 rounded-2xl border border-slate-200/80 dark:border-slate-800 shadow-sm overflow-hidden">
              <div class="px-5 sm:px-6 py-4 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between">
                <div>
                  <h3 class="text-sm sm:text-base font-bold text-slate-900 dark:text-white">Dernières opérations du mois</h3>
                  <p class="text-xs text-slate-500 dark:text-slate-400">Revenus salariaux et dépenses enregistrés</p>
                </div>
                <button type="button" data-goto="expenses" class="text-xs font-semibold text-brand-600 dark:text-brand-400 hover:underline">Voir tout →</button>
              </div>
              <div id="recentTransactionsList" class="divide-y divide-slate-100 dark:divide-slate-800"></div>
            </div>

            <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 sm:p-6 border border-slate-200/80 dark:border-slate-800 shadow-sm flex flex-col">
              <div class="flex items-center justify-between mb-4">
                <div>
                  <h3 class="text-sm sm:text-base font-bold text-slate-900 dark:text-white">Suivi des budgets</h3>
                  <p class="text-xs text-slate-500 dark:text-slate-400">Alertes et plafonds mensuels</p>
                </div>
                <button type="button" data-goto="budgets" class="text-xs font-semibold text-brand-600 dark:text-brand-400 hover:underline">Ajuster</button>
              </div>
              <div id="dashboardBudgetSummary" class="space-y-4 flex-1"></div>
            </div>
          </div>
        </section>

        <!-- ================= INCOME VIEW ================= -->
        <section id="view-income" class="tab-view hidden animate-fade space-y-6">
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 border border-slate-200/80 dark:border-slate-800 shadow-sm">
              <p class="text-xs font-semibold uppercase tracking-wide text-slate-500 dark:text-slate-400">Salaire net total</p>
              <p id="incomeTotalCard" class="text-2xl font-bold text-emerald-600 dark:text-emerald-400 mt-1">0 FCFA</p>
            </div>
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 border border-slate-200/80 dark:border-slate-800 shadow-sm">
              <p class="text-xs font-semibold uppercase tracking-wide text-slate-500 dark:text-slate-400">Salaire de base</p>
              <p id="incomeBaseCard" class="text-2xl font-bold text-slate-900 dark:text-white mt-1">0 FCFA</p>
            </div>
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 border border-slate-200/80 dark:border-slate-800 shadow-sm">
              <p class="text-xs font-semibold uppercase tracking-wide text-slate-500 dark:text-slate-400">Primes & Revenus annexes</p>
              <p id="incomeBonusCard" class="text-2xl font-bold text-indigo-600 dark:text-indigo-400 mt-1">0 FCFA</p>
            </div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            <!-- Income List -->
            <div class="lg:col-span-2 bg-white dark:bg-slate-900 rounded-2xl border border-slate-200/80 dark:border-slate-800 shadow-sm overflow-hidden">
              <div class="px-5 sm:px-6 py-4 border-b border-slate-100 dark:border-slate-800 flex flex-wrap items-center justify-between gap-3">
                <div>
                  <h3 class="text-base font-bold">Sources de revenus</h3>
                  <p class="text-xs text-slate-500 dark:text-slate-400">Gérez vos salaires, primes, indemnités et revenus complémentaires</p>
                </div>
                <button id="addIncomeBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition">
                  <i data-lucide="plus" class="w-4 h-4"></i>
                  Ajouter un revenu
                </button>
              </div>
              <div class="overflow-x-auto">
                <table class="w-full text-left text-sm">
                  <thead class="bg-slate-50 dark:bg-slate-800/60 text-xs uppercase text-slate-500 dark:text-slate-400">
                    <tr>
                      <th class="px-5 py-3 font-semibold">Source / Libellé</th>
                      <th class="px-4 py-3 font-semibold">Type</th>
                      <th class="px-4 py-3 font-semibold">Date</th>
                      <th class="px-4 py-3 font-semibold text-right">Montant</th>
                      <th class="px-5 py-3 font-semibold text-right">Actions</th>
                    </tr>
                  </thead>
                  <tbody id="incomeTableBody" class="divide-y divide-slate-100 dark:divide-slate-800"></tbody>
                </table>
              </div>
            </div>

            <!-- Salary Breakdown Simulator -->
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 sm:p-6 border border-slate-200/80 dark:border-slate-800 shadow-sm space-y-4">
              <div class="flex items-center gap-2.5">
                <div class="w-8 h-8 rounded-lg bg-brand-50 dark:bg-brand-950 text-brand-600 dark:text-brand-400 flex items-center justify-center">
                  <i data-lucide="calculator" class="w-4 h-4"></i>
                </div>
                <div>
                  <h3 class="text-sm font-bold">Simulateur Brut → Net</h3>
                  <p class="text-[11px] text-slate-500 dark:text-slate-400">Estimez vos retenues mensuelles</p>
                </div>
              </div>
              <div class="space-y-3 text-sm">
                <div>
                  <label class="block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1" for="simGross">Salaire brut mensuel</label>
                  <input id="simGross" type="number" min="0" step="500" value="420000" class="w-full px-3 py-2 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500" />
                </div>
                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <label class="block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1" for="simSocial">Cotisations (%)</label>
                    <input id="simSocial" type="number" min="0" max="50" step="0.5" value="5" class="w-full px-3 py-2 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500" />
                  </div>
                  <div>
                    <label class="block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1" for="simTax">Impôts (%)</label>
                    <input id="simTax" type="number" min="0" max="60" step="0.5" value="12" class="w-full px-3 py-2 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500" />
                  </div>
                </div>
                <div>
                  <label class="block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1" for="simBonus">Primes / Indemnités</label>
                  <input id="simBonus" type="number" min="0" step="500" value="40000" class="w-full px-3 py-2 rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500" />
                </div>
                <div class="pt-3 border-t border-slate-100 dark:border-slate-800 space-y-1.5 text-xs">
                  <div class="flex justify-between text-slate-600 dark:text-slate-400">
                    <span>Retenue sociale</span>
                    <span id="simSocialOut" class="font-medium text-rose-600 dark:text-rose-400">-0</span>
                  </div>
                  <div class="flex justify-between text-slate-600 dark:text-slate-400">
                    <span>Impôt sur le revenu</span>
                    <span id="simTaxOut" class="font-medium text-rose-600 dark:text-rose-400">-0</span>
                  </div>
                  <div class="flex justify-between text-sm font-bold pt-2 border-t border-dashed border-slate-200 dark:border-slate-700">
                    <span>Net estimé à percevoir</span>
                    <span id="simNetOut" class="text-emerald-600 dark:text-emerald-400">0</span>
                  </div>
                </div>
                <button id="applySimIncomeBtn" type="button" class="w-full py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-xs font-semibold transition">
                  Enregistrer ce salaire net dans le mois
                </button>
              </div>
            </div>
          </div>
        </section>

        <!-- ================= EXPENSES VIEW ================= -->
        <section id="view-expenses" class="tab-view hidden animate-fade space-y-6">
          <!-- Filters Bar -->
          <div class="bg-white dark:bg-slate-900 rounded-2xl p-4 sm:p-5 border border-slate-200/80 dark:border-slate-800 shadow-sm flex flex-wrap items-center gap-3">
            <div class="relative flex-1 min-w-[200px]">
              <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2"></i>
              <input id="expenseSearch" type="text" placeholder="Rechercher une dépense (ex: loyer, courses)..." class="w-full pl-9 pr-3 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500" />
            </div>
            <select id="expenseCategoryFilter" class="px-3 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500">
              <option value="all">Toutes les catégories</option>
            </select>
            <select id="expenseMethodFilter" class="px-3 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500">
              <option value="all">Tous les paiements</option>
              <option value="Espèces">Espèces</option>
              <option value="Wave">Wave</option>
              <option value="Orange Money">Orange Money</option>
              <option value="MTN MoMo">MTN MoMo</option>
              <option value="Bankily">Bankily</option>
              <option value="Masrvi">Masrvi</option>
              <option value="Virement">Virement</option>
              <option value="Carte bancaire">Carte bancaire</option>
            </select>
            <button id="addExpenseBtn" type="button" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-semibold transition">
              <i data-lucide="plus" class="w-4 h-4"></i>
              Ajouter une dépense
            </button>
          </div>

          <!-- Expenses Table -->
          <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200/80 dark:border-slate-800 shadow-sm overflow-hidden">
            <div class="px-5 py-3.5 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between text-xs text-slate-500 dark:text-slate-400">
              <span id="expenseCountLabel">0 dépenses</span>
              <span id="expenseSumLabel" class="font-bold text-slate-900 dark:text-white text-sm">Total : 0 FCFA</span>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left text-sm">
                <thead class="bg-slate-50 dark:bg-slate-800/60 text-xs uppercase text-slate-500 dark:text-slate-400">
                  <tr>
                    <th class="px-5 py-3 font-semibold">Description</th>
                    <th class="px-4 py-3 font-semibold">Catégorie</th>
                    <th class="px-4 py-3 font-semibold">Paiement</th>
                    <th class="px-4 py-3 font-semibold">Date</th>
                    <th class="px-4 py-3 font-semibold">Statut</th>
                    <th class="px-4 py-3 font-semibold text-right">Montant</th>
                    <th class="px-5 py-3 font-semibold text-right">Actions</th>
                  </tr>
                </thead>
                <tbody id="expenseTableBody" class="divide-y divide-slate-100 dark:divide-slate-800"></tbody>
              </table>
            </div>
          </div>
        </section>

        <!-- ================= BUDGETS VIEW ================= -->
        <section id="view-budgets" class="tab-view hidden animate-fade space-y-6">
          <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 sm:p-6 border border-slate-200/80 dark:border-slate-800 shadow-sm flex flex-wrap items-center justify-between gap-4">
            <div>
              <h3 class="text-base font-bold">Plafonds budgétaires mensuels</h3>
              <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Définissez une limite par catégorie pour éviter les dépassements.</p>
            </div>
            <div class="flex items-center gap-6 text-sm">
              <div>
                <p class="text-xs text-slate-500 dark:text-slate-400">Budget total alloué</p>
                <p id="budgetTotalAllocated" class="font-bold text-slate-900 dark:text-white">0 FCFA</p>
              </div>
              <div>
                <p class="text-xs text-slate-500 dark:text-slate-400">Total dépensé</p>
                <p id="budgetTotalSpent" class="font-bold text-rose-600 dark:text-rose-400">0 FCFA</p>
              </div>
            </div>
          </div>

          <div id="budgetsGrid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4"></div>
        </section>

        <!-- ================= GOALS VIEW ================= -->
        <section id="view-goals" class="tab-view hidden animate-fade space-y-6">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div>
              <h3 class="text-base font-bold">Mes objectifs d'épargne</h3>
              <p class="text-xs text-slate-500 dark:text-slate-400">Suivez la progression de vos projets personnels et versez vos économies mensuelles.</p>
            </div>
            <button id="addGoalBtn" type="button" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-sm font-semibold transition">
              <i data-lucide="plus" class="w-4 h-4"></i>
              Nouvel objectif
            </button>
          </div>
          <div id="goalsGrid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-5"></div>
        </section>

        <!-- ================= INVEST / 24H SAVINGS ADVISOR VIEW ================= -->
        <section id="view-invest" class="tab-view hidden animate-fade space-y-6">
          <!-- Top Summary Banner -->
          <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 sm:p-6 border border-slate-200/80 dark:border-slate-800 shadow-sm flex flex-wrap items-center justify-between gap-4">
            <div>
              <div class="flex flex-wrap items-center gap-2.5">
                <h3 class="text-base sm:text-lg font-bold">Bilan d'épargne toutes les 24 heures</h3>
                <span id="investCountdownBadge" class="text-xs font-semibold px-2.5 py-1 rounded-full bg-brand-50 dark:bg-brand-950 text-brand-700 dark:text-brand-300">Prochaine : --:--:--</span>
              </div>
              <p id="investLastRunText" class="text-xs text-slate-500 dark:text-slate-400 mt-1">Dernière analyse : --</p>
            </div>
            <button id="runDigestNowBtn" type="button" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-xs sm:text-sm font-semibold shadow-sm transition">
              <i data-lucide="refresh-cw" class="w-4 h-4"></i>
              Recalculer maintenant
            </button>
          </div>

          <!-- KPI Row -->
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 border border-slate-200/80 dark:border-slate-800 shadow-sm">
              <p class="text-xs font-semibold uppercase tracking-wide text-slate-500 dark:text-slate-400">Reste du salaire ce mois</p>
              <p id="investRemainingVal" class="text-2xl font-bold text-emerald-600 dark:text-emerald-400 mt-1">0 FCFA</p>
              <p id="investRemainingSub" class="text-xs text-slate-500 dark:text-slate-400 mt-1">Revenus moins dépenses</p>
            </div>
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 border border-slate-200/80 dark:border-slate-800 shadow-sm">
              <p class="text-xs font-semibold uppercase tracking-wide text-slate-500 dark:text-slate-400">Matelas de sécurité conseillé</p>
              <p id="investEmergencyTarget" class="text-2xl font-bold text-slate-900 dark:text-white mt-1">0 FCFA</p>
              <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">3 mois de dépenses courantes</p>
            </div>
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 border border-slate-200/80 dark:border-slate-800 shadow-sm">
              <p class="text-xs font-semibold uppercase tracking-wide text-slate-500 dark:text-slate-400">Statut recommandé</p>
              <p id="investStageLabel" class="text-lg font-bold text-brand-600 dark:text-brand-400 mt-1">Constitution</p>
              <p id="investStageDesc" class="text-xs text-slate-500 dark:text-slate-400 mt-1">Priorisez une épargne disponible</p>
            </div>
          </div>

          <!-- Recommended Prudent Options -->
          <div class="space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h3 class="text-sm sm:text-base font-bold">Répartition prudente suggérée pour votre surplus</h3>
              <span class="text-xs text-slate-500 dark:text-slate-400">Adaptée dynamiquement à votre reste disponible</span>
            </div>
            <div id="investOptionsGrid" class="grid grid-cols-1 md:grid-cols-3 gap-4"></div>
          </div>

          <!-- Interactive Compounding Simulator + 24h History -->
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-5 sm:p-6 border border-slate-200/80 dark:border-slate-800 shadow-sm space-y-4">
              <div class="flex items-center gap-2.5">
                <div class="w-9 h-9 rounded-xl bg-emerald-50 dark:bg-emerald-950 text-emerald-600 dark:text-emerald-400 flex items-center justify-center">
                  <i data-lucide="trending-up" class="w-4 h-4"></i>
                </div>
                <div>
                  <h3 class="text-sm font-bold">Simulateur de croissance prudente</h3>
                  <p class="text-xs text-slate-500 dark:text-slate-400">Projection si vous placez votre épargne chaque mois</p>
                </div>
              </div>

              <div class="space-y-3">
                <div>
                  <div class="flex justify-between text-xs mb-1">
                    <span class="text-slate-600 dark:text-slate-400">Versement mensuel</span>
                    <strong id="projMonthlyLabel">0 FCFA</strong>
                  </div>
                  <input id="projMonthly" type="number" min="0" step="5000" value="100000" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500" />
                </div>
                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <label for="projRate" class="block text-xs text-slate-600 dark:text-slate-400 mb-1">Taux annuel estimé (%)</label>
                    <select id="projRate" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500">
                      <option value="3.5">3,5% — Livret / Épargne</option>
                      <option value="4.5" selected>4,5% — Dépôt à terme (DAT)</option>
                      <option value="5.5">5,5% — Obligations d'État</option>
                      <option value="6.5">6,5% — FCP diversifié prudent</option>
                    </select>
                  </div>
                  <div>
                    <label for="projYears" class="block text-xs text-slate-600 dark:text-slate-400 mb-1">Horizon</label>
                    <select id="projYears" class="w-full px-3 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500">
                      <option value="1">1 an</option>
                      <option value="3" selected>3 ans</option>
                      <option value="5">5 ans</option>
                      <option value="10">10 ans</option>
                    </select>
                  </div>
                </div>

                <div class="pt-3 border-t border-slate-100 dark:border-slate-800 grid grid-cols-3 gap-2 text-center">
                  <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70">
                    <p class="text-[11px] text-slate-500 dark:text-slate-400">Versé</p>
                    <p id="projPrincipalOut" class="text-xs sm:text-sm font-bold mt-0.5">0</p>
                  </div>
                  <div class="p-3 rounded-xl bg-emerald-50 dark:bg-emerald-950/60">
                    <p class="text-[11px] text-emerald-700 dark:text-emerald-300">Intérêts</p>
                    <p id="projInterestOut" class="text-xs sm:text-sm font-bold text-emerald-600 dark:text-emerald-400 mt-0.5">+0</p>
                  </div>
                  <div class="p-3 rounded-xl bg-brand-50 dark:bg-brand-950/60">
                    <p class="text-[11px] text-brand-700 dark:text-brand-300">Total estimé</p>
                    <p id="projTotalOut" class="text-xs sm:text-sm font-bold text-brand-600 dark:text-brand-400 mt-0.5">0</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Digest History -->
            <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200/80 dark:border-slate-800 shadow-sm overflow-hidden flex flex-col">
              <div class="px-5 py-4 border-b border-slate-100 dark:border-slate-800">
                <h3 class="text-sm font-bold">Historique des bilans (24h)</h3>
                <p class="text-xs text-slate-500 dark:text-slate-400">Suivi automatique de votre reste disponible à chaque analyse</p>
              </div>
              <div id="digestHistoryList" class="divide-y divide-slate-100 dark:divide-slate-800 flex-1 max-h-72 overflow-y-auto custom-scrollbar"></div>
            </div>
          </div>

          <!-- Transparency / Caution Notice -->
          <div class="rounded-2xl p-4 bg-amber-50 dark:bg-amber-950/30 border border-amber-200/80 dark:border-amber-900/60 text-xs text-amber-900 dark:text-amber-200 flex items-start gap-3">
            <i data-lucide="info" class="w-4 h-4 flex-shrink-0 mt-0.5"></i>
            <p>
              <strong>Information importante :</strong> Ces propositions sont fournies à titre éducatif et indicatif uniquement. Aucun placement financier n'est garanti sans risque : vérifiez toujours les taux, frais et agréments auprès d'une banque agréée ou d'un conseiller financier certifié avant d'investir. Comme ce site fonctionne en local sans serveur, la vérification des 24 heures se déclenche automatiquement dès que la page est ouverte ou rouverte après ce délai.
            </p>
          </div>
        </section>

        <!-- ================= SETTINGS VIEW ================= -->
        <section id="view-settings" class="tab-view hidden animate-fade space-y-6">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <div class="bg-white dark:bg-slate-900 rounded-2xl p-6 border border-slate-200/80 dark:border-slate-800 shadow-sm space-y-5">
              <h3 class="text-base font-bold flex items-center gap-2">
                <i data-lucide="sliders" class="w-4 h-4 text-brand-600"></i>
                Préférences d'affichage
              </h3>
              <div class="space-y-4">
                <div>
                  <label for="currencySelect" class="block text-sm font-medium mb-1">Devise principale</label>
                  <select id="currencySelect" class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500">
                    <option value="XOF" selected>Franc CFA (FCFA / XOF)</option>
                    <option value="XAF">Franc CFA Afrique centrale (FCFA / XAF)</option>
                    <option value="MRU">Ouguiya mauritanienne (MRU)</option>
                    <option value="EUR">Euro (EUR €)</option>
                    <option value="USD">Dollar américain (USD $)</option>
                    <option value="MAD">Dirham marocain (MAD)</option>
                  </select>
                  <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">Change le symbole monétaire et le formatage des montants sans modifier vos valeurs saisies.</p>
                </div>
                <div class="flex items-center justify-between pt-2 border-t border-slate-100 dark:border-slate-800">
                  <div>
                    <p class="text-sm font-medium">Mode sombre</p>
                    <p class="text-xs text-slate-500 dark:text-slate-400">Interface confortable pour la lecture de nuit</p>
                  </div>
                  <button id="settingsThemeToggle" type="button" class="px-4 py-2 rounded-xl text-xs font-semibold border border-slate-200 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
                    Basculer le thème
                  </button>
                </div>
              </div>
            </div>

            <div class="bg-white dark:bg-slate-900 rounded-2xl p-6 border border-slate-200/80 dark:border-slate-800 shadow-sm space-y-5">
              <h3 class="text-base font-bold flex items-center gap-2">
                <i data-lucide="database" class="w-4 h-4 text-emerald-600"></i>
                Gestion des données & Sauvegarde
              </h3>
              <p class="text-xs text-slate-500 dark:text-slate-400">Toutes vos données sont enregistrées directement dans votre navigateur. Exportez-les régulièrement pour garder une copie.</p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <button id="exportCsvBtn" type="button" class="flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-semibold transition">
                  <i data-lucide="file-spreadsheet" class="w-4 h-4"></i>
                  Exporter en CSV
                </button>
                <button id="exportJsonBtn" type="button" class="flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-slate-900 dark:bg-slate-700 hover:bg-slate-800 text-white text-sm font-semibold transition">
                  <i data-lucide="download" class="w-4 h-4"></i>
                  Sauvegarde JSON
                </button>
                <label class="flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 text-sm font-semibold cursor-pointer transition">
                  <i data-lucide="upload" class="w-4 h-4"></i>
                  Importer JSON
                  <input id="importJsonInput" type="file" accept=".json,application/json" class="hidden" />
                </label>
                <button id="printReportBtn" type="button" class="flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl border border-slate-300 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 text-sm font-semibold transition">
                  <i data-lucide="printer" class="w-4 h-4"></i>
                  Imprimer le rapport
                </button>
              </div>
              <div class="pt-4 border-t border-slate-100 dark:border-slate-800 flex flex-wrap gap-3">
                <button id="restoreDemoBtn" type="button" class="px-4 py-2 rounded-xl text-xs font-semibold bg-brand-50 dark:bg-brand-950/60 text-brand-700 dark:text-brand-300 hover:bg-brand-100 dark:hover:bg-brand-900 transition">
                  Recharger les données d'exemple
                </button>
                <button id="resetAllBtn" type="button" class="px-4 py-2 rounded-xl text-xs font-semibold bg-rose-50 dark:bg-rose-950/60 text-rose-600 dark:text-rose-400 hover:bg-rose-100 dark:hover:bg-rose-900 transition">
                  Tout effacer
                </button>
              </div>
            </div>

            <!-- Security & Access Card -->
            <div class="lg:col-span-2 bg-white dark:bg-slate-900 rounded-2xl p-6 border border-slate-200/80 dark:border-slate-800 shadow-sm space-y-5">
              <div class="flex flex-wrap items-center justify-between gap-3">
                <div>
                  <h3 class="text-base font-bold flex items-center gap-2">
                    <i data-lucide="shield" class="w-4 h-4 text-brand-600"></i>
                    Sécurité & Verrouillage personnel
                  </h3>
                  <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">Seul votre mot de passe permet de déverrouiller ce tableau de bord sur cet appareil.</p>
                </div>
                <button id="settingsLockNowBtn" type="button" class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-slate-900 dark:bg-slate-700 hover:bg-slate-800 text-white text-xs font-semibold transition">
                  <i data-lucide="lock" class="w-3.5 h-3.5"></i>
                  Verrouiller maintenant
                </button>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-6 pt-2 border-t border-slate-100 dark:border-slate-800">
                <div class="space-y-3">
                  <label for="autoLockSelect" class="block text-sm font-medium">Verrouillage automatique (inactivité)</label>
                  <select id="autoLockSelect" class="w-full px-3.5 py-2.5 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500">
                    <option value="5">Après 5 minutes</option>
                    <option value="15">Après 15 minutes</option>
                    <option value="30">Après 30 minutes</option>
                    <option value="0">Désactivé (manuel uniquement)</option>
                  </select>
                  <p class="text-xs text-slate-500 dark:text-slate-400">Protège vos chiffres financiers si vous laissez l'écran ouvert sans surveillance.</p>
                </div>

                <form id="changePasswordForm" class="space-y-3">
                  <p class="text-sm font-medium">Changer le mot de passe</p>
                  <input id="curPwdInput" type="password" required placeholder="Mot de passe actuel" class="w-full px-3.5 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500" />
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                    <input id="newPwdInput" type="password" required minlength="4" placeholder="Nouveau mot de passe" class="w-full px-3.5 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500" />
                    <input id="newPwdConfirmInput" type="password" required minlength="4" placeholder="Confirmer" class="w-full px-3.5 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500" />
                  </div>
                  <button type="submit" class="px-4 py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-xs font-semibold transition">
                    Mettre à jour le mot de passe
                  </button>
                </form>
              </div>
            </div>
          </div>
        </section>
      </div>
    </main>
  &lt;/div&gt;

  &lt;!-- ================= MODALS ================= --&gt;
  &lt;!-- Transaction Modal --&gt;
  &lt;div id=&quot;txModal&quot; class=&quot;no-print fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/50 modal-backdrop&quot;&gt;
    &lt;div class=&quot;bg-white dark:bg-slate-900 rounded-2xl w-full max-w-md shadow-2xl border border-slate-200 dark:border-slate-800 overflow-hidden animate-fade&quot;&gt;
      &lt;div class=&quot;px-6 py-4 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between&quot;&gt;
        &lt;h3 id=&quot;txModalTitle&quot; class=&quot;text-base font-bold&quot;&gt;Nouvelle opération&lt;/h3&gt;
        &lt;button type=&quot;button&quot; data-close-modal=&quot;txModal&quot; class=&quot;p-1.5 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-800&quot;&gt;
          &lt;i data-lucide=&quot;x&quot; class=&quot;w-4 h-4&quot;&gt;&lt;/i&gt;
        &lt;/button&gt;
      &lt;/div&gt;
      &lt;form id=&quot;txForm&quot; class=&quot;p-6 space-y-4&quot;&gt;
        &lt;input type=&quot;hidden&quot; id=&quot;txId&quot; /&gt;
        &lt;div class=&quot;grid grid-cols-2 gap-2 p-1 bg-slate-100 dark:bg-slate-800 rounded-xl&quot;&gt;
          &lt;button type=&quot;button&quot; data-tx-type=&quot;expense&quot; class=&quot;tx-type-btn py-2 text-xs font-semibold rounded-lg transition bg-white dark:bg-slate-900 text-rose-600 shadow-sm&quot;&gt;Dépense&lt;/button&gt;
          &lt;button type=&quot;button&quot; data-tx-type=&quot;income&quot; class=&quot;tx-type-btn py-2 text-xs font-semibold rounded-lg transition text-slate-600 dark:text-slate-300&quot;&gt;Revenu&lt;/button&gt;
        &lt;/div&gt;
        &lt;div&gt;
          &lt;label for=&quot;txTitle&quot; class=&quot;block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1&quot;&gt;Libellé / Description *&lt;/label&gt;
          &lt;input id=&quot;txTitle&quot; required type=&quot;text&quot; placeholder=&quot;Ex: Salaire mensuel, Loyer, Courses...&quot; class=&quot;w-full px-3.5 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500&quot; /&gt;
        &lt;/div&gt;
        &lt;div class=&quot;grid grid-cols-2 gap-3&quot;&gt;
          &lt;div&gt;
            &lt;label for=&quot;txAmount&quot; class=&quot;block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1&quot;&gt;Montant *&lt;/label&gt;
            &lt;input id=&quot;txAmount&quot; required type=&quot;number&quot; min=&quot;1&quot; step=&quot;any&quot; placeholder=&quot;0&quot; class=&quot;w-full px-3.5 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500&quot; /&gt;
          &lt;/div&gt;
          &lt;div&gt;
            &lt;label for=&quot;txDate&quot; class=&quot;block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1&quot;&gt;Date *&lt;/label&gt;
            &lt;input id=&quot;txDate&quot; required type=&quot;date&quot; class=&quot;w-full px-3.5 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500&quot; /&gt;
          &lt;/div&gt;
        &lt;/div&gt;
        &lt;div class=&quot;grid grid-cols-2 gap-3&quot;&gt;
          &lt;div&gt;
            &lt;label for=&quot;txCategory&quot; class=&quot;block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1&quot;&gt;Catégorie&lt;/label&gt;
            &lt;select id=&quot;txCategory&quot; class=&quot;w-full px-3 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500&quot;&gt;&lt;/select&gt;
          &lt;/div&gt;
          &lt;div&gt;
            &lt;label for=&quot;txMethod&quot; class=&quot;block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1&quot;&gt;Moyen de paiement&lt;/label&gt;
            &lt;select id=&quot;txMethod&quot; class=&quot;w-full px-3 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500&quot;&gt;
              &lt;option value=&quot;Virement&quot;&gt;Virement&lt;/option&gt;
              &lt;option value=&quot;Espèces&quot;&gt;Espèces&lt;/option&gt;
              &lt;option value=&quot;Wave&quot;&gt;Wave&lt;/option&gt;
              &lt;option value=&quot;Orange Money&quot;&gt;Orange Money&lt;/option&gt;
              &lt;option value=&quot;MTN MoMo&quot;&gt;MTN MoMo&lt;/option&gt;
              &lt;option value=&quot;Bankily&quot;&gt;Bankily&lt;/option&gt;
              &lt;option value=&quot;Masrvi&quot;&gt;Masrvi&lt;/option&gt;
              &lt;option value=&quot;Carte bancaire&quot;&gt;Carte bancaire&lt;/option&gt;
            &lt;/select&gt;
          &lt;/div&gt;
        &lt;/div&gt;
        &lt;div class=&quot;grid grid-cols-2 gap-3&quot;&gt;
          &lt;div&gt;
            &lt;label for=&quot;txStatus&quot; class=&quot;block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1&quot;&gt;Statut&lt;/label&gt;
            &lt;select id=&quot;txStatus&quot; class=&quot;w-full px-3 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500&quot;&gt;
              &lt;option value=&quot;Payé&quot;&gt;Payé / Reçu&lt;/option&gt;
              &lt;option value=&quot;En attente&quot;&gt;En attente&lt;/option&gt;
            &lt;/select&gt;
          &lt;/div&gt;
          &lt;div class=&quot;flex items-end pb-2&quot;&gt;
            &lt;label class=&quot;inline-flex items-center gap-2 text-xs font-medium text-slate-600 dark:text-slate-300 cursor-pointer&quot;&gt;
              &lt;input id=&quot;txRecurring&quot; type=&quot;checkbox&quot; class=&quot;rounded border-slate-300 text-brand-600 focus:ring-brand-500&quot; /&gt;
              Opération récurrente
            &lt;/label&gt;
          &lt;/div&gt;
        &lt;/div&gt;
        &lt;div class=&quot;pt-3 flex items-center justify-end gap-2&quot;&gt;
          &lt;button type=&quot;button&quot; data-close-modal=&quot;txModal&quot; class=&quot;px-4 py-2 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800&quot;&gt;Annuler&lt;/button&gt;
          &lt;button type=&quot;submit&quot; class=&quot;px-5 py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-sm font-semibold transition&quot;&gt;Enregistrer&lt;/button&gt;
        &lt;/div&gt;
      &lt;/form&gt;
    &lt;/div&gt;
  &lt;/div&gt;

  &lt;!-- Goal Modal --&gt;
  &lt;div id=&quot;goalModal&quot; class=&quot;no-print fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/50 modal-backdrop&quot;&gt;
    &lt;div class=&quot;bg-white dark:bg-slate-900 rounded-2xl w-full max-w-md shadow-2xl border border-slate-200 dark:border-slate-800 overflow-hidden animate-fade&quot;&gt;
      &lt;div class=&quot;px-6 py-4 border-b border-slate-100 dark:border-slate-800 flex items-center justify-between&quot;&gt;
        &lt;h3 class=&quot;text-base font-bold&quot;&gt;Nouvel objectif d&#39;épargne&lt;/h3&gt;
        &lt;button type=&quot;button&quot; data-close-modal=&quot;goalModal&quot; class=&quot;p-1.5 rounded-lg hover:bg-slate-100 dark:hover:bg-slate-800&quot;&gt;
          &lt;i data-lucide=&quot;x&quot; class=&quot;w-4 h-4&quot;&gt;&lt;/i&gt;
        &lt;/button&gt;
      &lt;/div&gt;
      &lt;form id=&quot;goalForm&quot; class=&quot;p-6 space-y-4&quot;&gt;
        &lt;div&gt;
          &lt;label for=&quot;goalName&quot; class=&quot;block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1&quot;&gt;Nom de l&#39;objectif *&lt;/label&gt;
          &lt;input id=&quot;goalName&quot; required type=&quot;text&quot; placeholder=&quot;Ex: Fonds d&#39;urgence, Terrain, Voyage...&quot; class=&quot;w-full px-3.5 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500&quot; /&gt;
        &lt;/div&gt;
        &lt;div class=&quot;grid grid-cols-2 gap-3&quot;&gt;
          &lt;div&gt;
            &lt;label for=&quot;goalTarget&quot; class=&quot;block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1&quot;&gt;Montant cible *&lt;/label&gt;
            &lt;input id=&quot;goalTarget&quot; required type=&quot;number&quot; min=&quot;1&quot; step=&quot;any&quot; class=&quot;w-full px-3.5 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500&quot; /&gt;
          &lt;/div&gt;
          &lt;div&gt;
            &lt;label for=&quot;goalSaved&quot; class=&quot;block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1&quot;&gt;Déjà épargné&lt;/label&gt;
            &lt;input id=&quot;goalSaved&quot; type=&quot;number&quot; min=&quot;0&quot; step=&quot;any&quot; value=&quot;0&quot; class=&quot;w-full px-3.5 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500&quot; /&gt;
          &lt;/div&gt;
        &lt;/div&gt;
        &lt;div&gt;
          &lt;label for=&quot;goalDeadline&quot; class=&quot;block text-xs font-medium text-slate-600 dark:text-slate-400 mb-1&quot;&gt;Date cible&lt;/label&gt;
          &lt;input id=&quot;goalDeadline&quot; type=&quot;date&quot; class=&quot;w-full px-3.5 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500&quot; /&gt;
        &lt;/div&gt;
        &lt;div class=&quot;pt-2 flex justify-end gap-2&quot;&gt;
          &lt;button type=&quot;button&quot; data-close-modal=&quot;goalModal&quot; class=&quot;px-4 py-2 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800&quot;&gt;Annuler&lt;/button&gt;
          &lt;button type=&quot;submit&quot; class=&quot;px-5 py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-sm font-semibold&quot;&gt;Créer&lt;/button&gt;
        &lt;/div&gt;
      &lt;/form&gt;
    &lt;/div&gt;
  &lt;/div&gt;

  &lt;!-- Confirm / Contribute Modal --&gt;
  &lt;div id=&quot;confirmModal&quot; class=&quot;no-print fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/50 modal-backdrop&quot;&gt;
    &lt;div class=&quot;bg-white dark:bg-slate-900 rounded-2xl w-full max-w-sm shadow-2xl border border-slate-200 dark:border-slate-800 p-6 animate-fade&quot;&gt;
      &lt;h3 id=&quot;confirmTitle&quot; class=&quot;text-base font-bold mb-2&quot;&gt;Confirmation&lt;/h3&gt;
      &lt;p id=&quot;confirmMessage&quot; class=&quot;text-sm text-slate-600 dark:text-slate-400 mb-5&quot;&gt;&lt;/p&gt;
      &lt;div id=&quot;confirmInputWrap&quot; class=&quot;hidden mb-4&quot;&gt;
        &lt;input id=&quot;confirmInput&quot; type=&quot;number&quot; min=&quot;1&quot; step=&quot;any&quot; placeholder=&quot;Montant à ajouter&quot; class=&quot;w-full px-3.5 py-2 text-sm rounded-xl border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500&quot; /&gt;
      &lt;/div&gt;
      &lt;div class=&quot;flex justify-end gap-2&quot;&gt;
        &lt;button id=&quot;confirmCancelBtn&quot; type=&quot;button&quot; class=&quot;px-4 py-2 rounded-xl text-sm font-medium text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800&quot;&gt;Annuler&lt;/button&gt;
        &lt;button id=&quot;confirmOkBtn&quot; type=&quot;button&quot; class=&quot;px-4 py-2 rounded-xl text-sm font-semibold text-white bg-rose-600 hover:bg-rose-700&quot;&gt;Confirmer&lt;/button&gt;
      &lt;/div&gt;
    &lt;/div&gt;
  &lt;/div&gt;

  &lt;!-- Toast Container --&gt;
  &lt;div id=&quot;toastContainer&quot; class=&quot;no-print fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0&quot;&gt;&lt;/div&gt;

  &lt;script&gt;
    (() =&gt; {
      const STORAGE_KEY = &#39;monbudget_pro_v2&#39;;
      const EXPENSE_CATEGORIES = [
        { name: &#39;Logement&#39;, color: &#39;#4f46e5&#39;, icon: &#39;home&#39; },
        { name: &#39;Alimentation&#39;, color: &#39;#10b981&#39;, icon: &#39;shopping-cart&#39; },
        { name: &#39;Transport&#39;, color: &#39;#f59e0b&#39;, icon: &#39;car&#39; },
        { name: &#39;Factures &amp; Télécom&#39;, color: &#39;#0ea5e9&#39;, icon: &#39;zap&#39; },
        { name: &#39;Santé&#39;, color: &#39;#ef4444&#39;, icon: &#39;heart-pulse&#39; },
        { name: &#39;Famille &amp; Éducation&#39;, color: &#39;#8b5cf6&#39;, icon: &#39;graduation-cap&#39; },
        { name: &#39;Loisirs&#39;, color: &#39;#ec4899&#39;, icon: &#39;smile&#39; },
        { name: &#39;Autres&#39;, color: &#39;#64748b&#39;, icon: &#39;tag&#39; },
      ];
      const INCOME_CATEGORIES = [
        { name: &#39;Salaire de base&#39;, color: &#39;#059669&#39;, icon: &#39;briefcase&#39; },
        { name: &#39;Prime / Bonus&#39;, color: &#39;#6366f1&#39;, icon: &#39;award&#39; },
        { name: &#39;Indemnités&#39;, color: &#39;#0ea5e9&#39;, icon: &#39;plus-circle&#39; },
        { name: &#39;Revenu complémentaire&#39;, color: &#39;#d97706&#39;, icon: &#39;laptop&#39; },
      ];
      const CATEGORY_META = [...EXPENSE_CATEGORIES, ...INCOME_CATEGORIES].reduce((acc, c) =&gt; {
        acc[c.name] = c;
        return acc;
      }, {});

      const CURRENCY_FORMATS = {
        MRU: { symbol: &#39;MRU&#39;, after: true },
        EUR: { symbol: &#39;€&#39;, after: true },
        USD: { symbol: &#39;$&#39;, after: false },
        XOF: { symbol: &#39;FCFA&#39;, after: true },
        XAF: { symbol: &#39;FCFA&#39;, after: true },
        MAD: { symbol: &#39;MAD&#39;, after: true },
      };

      const TAB_INFO = {
        dashboard: [&#39;Tableau de bord&#39;, &#39;Aperçu financier mensuel et suivi de votre salaire&#39;],
        income: [&#39;Revenus salariaux&#39;, &#39;Salaires, primes, indemnités et simulateur brut/net&#39;],
        expenses: [&#39;Dépenses&#39;, &#39;Consultez, filtrez et gérez chaque dépense&#39;],
        budgets: [&#39;Budgets &amp; Plafonds&#39;, &#39;Définissez vos limites de dépenses mensuelles par catégorie&#39;],
        goals: [&quot;Objectifs d&#39;épargne&quot;, &#39;Planifiez vos projets et suivez vos économies&#39;],
        invest: [&#39;Conseil Épargne (24h)&#39;, &#39;Calcul quotidien du reste disponible et pistes prudentes de placement&#39;],
        settings: [&#39;Paramètres &amp; Export&#39;, &#39;Devise, thème et sauvegarde locale de vos données&#39;],
      };

      function getDefaultState() {
        return {
          currency: &#39;XOF&#39;,
          theme: &#39;light&#39;,
          currentMonth: &#39;2026-12&#39;,
          lastDigestAt: 0,
          digestHistory: [],
          budgets: {
            &#39;Logement&#39;: 90000,
            &#39;Alimentation&#39;: 80000,
            &#39;Transport&#39;: 30000,
            &#39;Factures &amp; Télécom&#39;: 35000,
            &#39;Santé&#39;: 20000,
            &#39;Famille &amp; Éducation&#39;: 40000,
            &#39;Loisirs&#39;: 20000,
            &#39;Autres&#39;: 15000,
          },
          goals: [
            { id: &#39;g1&#39;, name: &#39;Fonds d\&#39;urgence (3 mois)&#39;, target: 900000, saved: 380000, deadline: &#39;2027-08-01&#39; },
            { id: &#39;g2&#39;, name: &#39;Achat équipement pro&#39;, target: 450000, saved: 215000, deadline: &#39;2027-04-15&#39; },
            { id: &#39;g3&#39;, name: &#39;Voyage &amp; Famille&#39;, target: 350000, saved: 120000, deadline: &#39;2027-06-30&#39; },
          ],
          transactions: [
            // Décembre 2026
            { id: &#39;t1&#39;, type: &#39;income&#39;, title: &#39;Salaire mensuel net&#39;, amount: 385000, category: &#39;Salaire de base&#39;, method: &#39;Virement&#39;, date: &#39;2026-12-01&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;t2&#39;, type: &#39;income&#39;, title: &#39;Indemnité transport &amp; logement&#39;, amount: 45000, category: &#39;Indemnités&#39;, method: &#39;Virement&#39;, date: &#39;2026-12-01&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;t3&#39;, type: &#39;income&#39;, title: &#39;Prime de fin d\&#39;année&#39;, amount: 60000, category: &#39;Prime / Bonus&#39;, method: &#39;Virement&#39;, date: &#39;2026-12-18&#39;, status: &#39;Payé&#39;, recurring: false },
            { id: &#39;t4&#39;, type: &#39;expense&#39;, title: &#39;Loyer appartement&#39;, amount: 85000, category: &#39;Logement&#39;, method: &#39;Bankily&#39;, date: &#39;2026-12-02&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;t5&#39;, type: &#39;expense&#39;, title: &#39;Courses alimentaires mensuelles&#39;, amount: 54000, category: &#39;Alimentation&#39;, method: &#39;Espèces&#39;, date: &#39;2026-12-04&#39;, status: &#39;Payé&#39;, recurring: false },
            { id: &#39;t6&#39;, type: &#39;expense&#39;, title: &#39;Électricité &amp; Eau&#39;, amount: 18500, category: &#39;Factures &amp; Télécom&#39;, method: &#39;Masrvi&#39;, date: &#39;2026-12-06&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;t7&#39;, type: &#39;expense&#39;, title: &#39;Internet &amp; Forfait mobile&#39;, amount: 12000, category: &#39;Factures &amp; Télécom&#39;, method: &#39;Bankily&#39;, date: &#39;2026-12-08&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;t8&#39;, type: &#39;expense&#39;, title: &#39;Carburant &amp; trajets quotidiens&#39;, amount: 23000, category: &#39;Transport&#39;, method: &#39;Espèces&#39;, date: &#39;2026-12-10&#39;, status: &#39;Payé&#39;, recurring: false },
            { id: &#39;t9&#39;, type: &#39;expense&#39;, title: &#39;Soutien familial mensuel&#39;, amount: 35000, category: &#39;Famille &amp; Éducation&#39;, method: &#39;Wave&#39;, date: &#39;2026-12-12&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;t10&#39;, type: &#39;expense&#39;, title: &#39;Pharmacie &amp; consultation&#39;, amount: 9500, category: &#39;Santé&#39;, method: &#39;Espèces&#39;, date: &#39;2026-12-15&#39;, status: &#39;Payé&#39;, recurring: false },
            { id: &#39;t11&#39;, type: &#39;expense&#39;, title: &#39;Marché frais &amp; légumes&#39;, amount: 16500, category: &#39;Alimentation&#39;, method: &#39;Espèces&#39;, date: &#39;2026-12-17&#39;, status: &#39;Payé&#39;, recurring: false },
            { id: &#39;t12&#39;, type: &#39;expense&#39;, title: &#39;Sortie restaurant &amp; café&#39;, amount: 11000, category: &#39;Loisirs&#39;, method: &#39;Bankily&#39;, date: &#39;2026-12-19&#39;, status: &#39;Payé&#39;, recurring: false },
            // Novembre 2026
            { id: &#39;n1&#39;, type: &#39;income&#39;, title: &#39;Salaire mensuel net&#39;, amount: 385000, category: &#39;Salaire de base&#39;, method: &#39;Virement&#39;, date: &#39;2026-11-01&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;n2&#39;, type: &#39;income&#39;, title: &#39;Indemnités mensuelles&#39;, amount: 45000, category: &#39;Indemnités&#39;, method: &#39;Virement&#39;, date: &#39;2026-11-01&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;n3&#39;, type: &#39;expense&#39;, title: &#39;Loyer appartement&#39;, amount: 85000, category: &#39;Logement&#39;, method: &#39;Bankily&#39;, date: &#39;2026-11-02&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;n4&#39;, type: &#39;expense&#39;, title: &#39;Alimentation &amp; marché&#39;, amount: 72000, category: &#39;Alimentation&#39;, method: &#39;Espèces&#39;, date: &#39;2026-11-07&#39;, status: &#39;Payé&#39;, recurring: false },
            { id: &#39;n5&#39;, type: &#39;expense&#39;, title: &#39;Factures &amp; Télécom&#39;, amount: 31000, category: &#39;Factures &amp; Télécom&#39;, method: &#39;Masrvi&#39;, date: &#39;2026-11-11&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;n6&#39;, type: &#39;expense&#39;, title: &#39;Transport &amp; carburant&#39;, amount: 26000, category: &#39;Transport&#39;, method: &#39;Espèces&#39;, date: &#39;2026-11-15&#39;, status: &#39;Payé&#39;, recurring: false },
            { id: &#39;n7&#39;, type: &#39;expense&#39;, title: &#39;Famille &amp; scolarité&#39;, amount: 38000, category: &#39;Famille &amp; Éducation&#39;, method: &#39;Wave&#39;, date: &#39;2026-11-20&#39;, status: &#39;Payé&#39;, recurring: true },
            // Octobre 2026
            { id: &#39;o1&#39;, type: &#39;income&#39;, title: &#39;Salaire mensuel net&#39;, amount: 385000, category: &#39;Salaire de base&#39;, method: &#39;Virement&#39;, date: &#39;2026-10-01&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;o2&#39;, type: &#39;income&#39;, title: &#39;Prestation freelance&#39;, amount: 55000, category: &#39;Revenu complémentaire&#39;, method: &#39;Bankily&#39;, date: &#39;2026-10-14&#39;, status: &#39;Payé&#39;, recurring: false },
            { id: &#39;o3&#39;, type: &#39;expense&#39;, title: &#39;Dépenses fixes &amp; loyer&#39;, amount: 118000, category: &#39;Logement&#39;, method: &#39;Virement&#39;, date: &#39;2026-10-03&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;o4&#39;, type: &#39;expense&#39;, title: &#39;Alimentation &amp; sorties&#39;, amount: 89000, category: &#39;Alimentation&#39;, method: &#39;Espèces&#39;, date: &#39;2026-10-12&#39;, status: &#39;Payé&#39;, recurring: false },
            { id: &#39;o5&#39;, type: &#39;expense&#39;, title: &#39;Transport &amp; entretien&#39;, amount: 42000, category: &#39;Transport&#39;, method: &#39;Espèces&#39;, date: &#39;2026-10-22&#39;, status: &#39;Payé&#39;, recurring: false },
            // Septembre 2026
            { id: &#39;s1&#39;, type: &#39;income&#39;, title: &#39;Salaire mensuel net&#39;, amount: 385000, category: &#39;Salaire de base&#39;, method: &#39;Virement&#39;, date: &#39;2026-09-01&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;s2&#39;, type: &#39;expense&#39;, title: &#39;Loyer &amp; charges&#39;, amount: 115000, category: &#39;Logement&#39;, method: &#39;Bankily&#39;, date: &#39;2026-09-03&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;s3&#39;, type: &#39;expense&#39;, title: &#39;Rentrée &amp; fournitures&#39;, amount: 65000, category: &#39;Famille &amp; Éducation&#39;, method: &#39;Espèces&#39;, date: &#39;2026-09-09&#39;, status: &#39;Payé&#39;, recurring: false },
            { id: &#39;s4&#39;, type: &#39;expense&#39;, title: &#39;Alimentation du mois&#39;, amount: 74000, category: &#39;Alimentation&#39;, method: &#39;Espèces&#39;, date: &#39;2026-09-16&#39;, status: &#39;Payé&#39;, recurring: false },
            // Août 2026
            { id: &#39;a1&#39;, type: &#39;income&#39;, title: &#39;Salaire mensuel net&#39;, amount: 365000, category: &#39;Salaire de base&#39;, method: &#39;Virement&#39;, date: &#39;2026-08-01&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;a2&#39;, type: &#39;income&#39;, title: &#39;Indemnité d\&#39;activité&#39;, amount: 35000, category: &#39;Indemnités&#39;, method: &#39;Virement&#39;, date: &#39;2026-08-01&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;a3&#39;, type: &#39;expense&#39;, title: &#39;Loyer &amp; factures&#39;, amount: 112000, category: &#39;Logement&#39;, method: &#39;Bankily&#39;, date: &#39;2026-08-03&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;a4&#39;, type: &#39;expense&#39;, title: &#39;Courses &amp; loisirs d\&#39;été&#39;, amount: 109000, category: &#39;Loisirs&#39;, method: &#39;Espèces&#39;, date: &#39;2026-08-18&#39;, status: &#39;Payé&#39;, recurring: false },
            // Juillet 2026
            { id: &#39;j1&#39;, type: &#39;income&#39;, title: &#39;Salaire mensuel net&#39;, amount: 365000, category: &#39;Salaire de base&#39;, method: &#39;Virement&#39;, date: &#39;2026-07-01&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;j2&#39;, type: &#39;expense&#39;, title: &#39;Loyer &amp; électricité&#39;, amount: 116000, category: &#39;Logement&#39;, method: &#39;Bankily&#39;, date: &#39;2026-07-02&#39;, status: &#39;Payé&#39;, recurring: true },
            { id: &#39;j3&#39;, type: &#39;expense&#39;, title: &#39;Alimentation &amp; transport&#39;, amount: 98000, category: &#39;Alimentation&#39;, method: &#39;Espèces&#39;, date: &#39;2026-07-15&#39;, status: &#39;Payé&#39;, recurring: false },
          ]
        };
      }

      let state = loadState();
      let activeTab = &#39;dashboard&#39;;
      let trendChartInstance = null;
      let categoryChartInstance = null;
      let currentTxType = &#39;expense&#39;;

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return getDefaultState();
          const parsed = JSON.parse(raw);
          if (!parsed || !Array.isArray(parsed.transactions)) return getDefaultState();
          return Object.assign(getDefaultState(), parsed);
        } catch (e) {
          return getDefaultState();
        }
      }

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (e) {
          // Ignore storage quota / privacy mode errors
        }
      }

      function formatMoney(value) {
        const num = Number(value) || 0;
        const cfg = CURRENCY_FORMATS[state.currency] || CURRENCY_FORMATS.XOF;
        const formatted = new Intl.NumberFormat(&#39;fr-FR&#39;, { maximumFractionDigits: 0 }).format(Math.round(num));
        return cfg.after ? `${formatted} ${cfg.symbol}` : `${cfg.symbol}${formatted}`;
      }

      function formatDate(dateStr) {
        if (!dateStr) return &#39;-&#39;;
        const d = new Date(dateStr + &#39;T12:00:00&#39;);
        if (isNaN(d.getTime())) return dateStr;
        return new Intl.DateTimeFormat(&#39;fr-FR&#39;, { day: &#39;2-digit&#39;, month: &#39;short&#39;, year: &#39;numeric&#39; }).format(d);
      }

      function formatMonthLabel(ym) {
        const [y, m] = ym.split(&#39;-&#39;).map(Number);
        const d = new Date(y, m - 1, 1);
        return new Intl.DateTimeFormat(&#39;fr-FR&#39;, { month: &#39;long&#39;, year: &#39;numeric&#39; }).format(d);
      }

      function shiftMonth(ym, delta) {
        const [y, m] = ym.split(&#39;-&#39;).map(Number);
        const d = new Date(y, m - 1 + delta, 1);
        const ny = d.getFullYear();
        const nm = String(d.getMonth() + 1).padStart(2, &#39;0&#39;);
        return `${ny}-${nm}`;
      }

      function escapeHtml(str) {
        return String(str || &#39;&#39;).replace(/[&amp;&lt;&gt;&quot;&#39;]/g, s =&gt; ({
          &#39;&amp;&#39;: &#39;&amp;amp;&#39;, &#39;&lt;&#39;: &#39;&amp;lt;&#39;, &#39;&gt;&#39;: &#39;&amp;gt;&#39;, &#39;&quot;&#39;: &#39;&amp;quot;&#39;, &quot;&#39;&quot;: &#39;&amp;#39;&#39;
        }[s]));
      }

      function showToast(message, type = &#39;success&#39;) {
        const container = document.getElementById(&#39;toastContainer&#39;);
        const colors = {
          success: &#39;bg-emerald-600 text-white&#39;,
          error: &#39;bg-rose-600 text-white&#39;,
          info: &#39;bg-slate-900 dark:bg-slate-700 text-white&#39;,
        };
        const el = document.createElement(&#39;div&#39;);
        el.className = `pointer-events-auto px-4 py-3 rounded-xl shadow-lg text-sm font-medium flex items-center gap-2 animate-fade ${colors[type] || colors.info}`;
        el.innerHTML = `&lt;span&gt;${escapeHtml(message)}&lt;/span&gt;`;
        container.appendChild(el);
        setTimeout(() =&gt; {
          el.style.opacity = &#39;0&#39;;
          el.style.transition = &#39;opacity 0.25s ease&#39;;
          setTimeout(() =&gt; el.remove(), 260);
        }, 2800);
      }

      function applyTheme() {
        const isDark = state.theme === &#39;dark&#39;;
        document.documentElement.classList.toggle(&#39;dark&#39;, isDark);
        document.querySelectorAll(&#39;#desktopThemeBtn i, #mobileThemeBtn i&#39;).forEach(icon =&gt; {
          icon.setAttribute(&#39;data-lucide&#39;, isDark ? &#39;sun&#39; : &#39;moon&#39;);
        });
        refreshIcons();
      }

      function refreshIcons() {
        if (window.lucide &amp;&amp; typeof window.lucide.createIcons === &#39;function&#39;) {
          window.lucide.createIcons();
        }
      }

      function getMonthTransactions(ym = state.currentMonth) {
        return state.transactions
          .filter(t =&gt; t.date &amp;&amp; t.date.startsWith(ym))
          .sort((a, b) =&gt; (b.date || &#39;&#39;).localeCompare(a.date || &#39;&#39;));
      }

      function switchTab(tab) {
        if (!TAB_INFO[tab]) return;
        activeTab = tab;
        document.querySelectorAll(&#39;.tab-view&#39;).forEach(sec =&gt; sec.classList.add(&#39;hidden&#39;));
        const target = document.getElementById(`view-${tab}`);
        if (target) target.classList.remove(&#39;hidden&#39;);
        document.querySelectorAll(&#39;.nav-item&#39;).forEach(btn =&gt; {
          btn.classList.toggle(&#39;active&#39;, btn.dataset.tab === tab);
        });
        document.getElementById(&#39;pageTitle&#39;).textContent = TAB_INFO[tab][0];
        document.getElementById(&#39;pageSubtitle&#39;).textContent = TAB_INFO[tab][1];
        document.getElementById(&#39;mobileDrawer&#39;).classList.add(&#39;hidden&#39;);
        renderAll();
      }

      function renderAll() {
        document.getElementById(&#39;currentMonthLabel&#39;).textContent = formatMonthLabel(state.currentMonth);
        document.getElementById(&#39;currencySelect&#39;).value = state.currency;

        // Global cumulative balance
        const totalInc = state.transactions.filter(t =&gt; t.type === &#39;income&#39;).reduce((s, t) =&gt; s + Number(t.amount || 0), 0);
        const totalExp = state.transactions.filter(t =&gt; t.type === &#39;expense&#39;).reduce((s, t) =&gt; s + Number(t.amount || 0), 0);
        document.getElementById(&#39;sidebarTotalBalance&#39;).textContent = formatMoney(totalInc - totalExp);

        renderDashboard();
        renderIncome();
        renderExpenses();
        renderBudgets();
        renderGoals();
        renderInvest();
        updateSalarySimulator();
        refreshIcons();
      }

      function renderDashboard() {
        const monthTx = getMonthTransactions();
        const incomes = monthTx.filter(t =&gt; t.type === &#39;income&#39;);
        const expenses = monthTx.filter(t =&gt; t.type === &#39;expense&#39;);
        const sumInc = incomes.reduce((s, t) =&gt; s + Number(t.amount || 0), 0);
        const sumExp = expenses.reduce((s, t) =&gt; s + Number(t.amount || 0), 0);
        const balance = sumInc - sumExp;
        const savingsRate = sumInc &gt; 0 ? Math.max(0, Math.round((balance / sumInc) * 100)) : 0;
        const expRatio = sumInc &gt; 0 ? Math.round((sumExp / sumInc) * 100) : 0;

        document.getElementById(&#39;kpiIncome&#39;).textContent = formatMoney(sumInc);
        document.getElementById(&#39;kpiIncomeSub&#39;).textContent = `${incomes.length} entrée${incomes.length &gt; 1 ? &#39;s&#39; : &#39;&#39;} ce mois`;
        document.getElementById(&#39;kpiExpense&#39;).textContent = formatMoney(sumExp);
        document.getElementById(&#39;kpiExpenseSub&#39;).textContent = sumInc &gt; 0 ? `${expRatio}% du revenu mensuel` : `${expenses.length} dépense${expenses.length &gt; 1 ? &#39;s&#39; : &#39;&#39;}`;

        const balEl = document.getElementById(&#39;kpiBalance&#39;);
        balEl.textContent = formatMoney(balance);
        balEl.className = `text-2xl font-bold tracking-tight ${balance &lt; 0 ? &#39;text-rose-600 dark:text-rose-400&#39; : &#39;text-slate-900 dark:text-white&#39;}`;
        document.getElementById(&#39;kpiBalanceSub&#39;).textContent = balance &lt; 0 ? &#39;Déficit mensuel&#39; : &#39;Reste disponible / épargnable&#39;;

        document.getElementById(&#39;kpiSavingsRate&#39;).textContent = `${savingsRate}%`;
        document.getElementById(&#39;kpiSavingsBar&#39;).style.width = `${Math.min(100, savingsRate)}%`;
        document.getElementById(&#39;kpiSavingsBar&#39;).className = `h-full rounded-full transition-all duration-300 ${
          savingsRate &gt;= 20 ? &#39;bg-emerald-500&#39; : savingsRate &gt;= 10 ? &#39;bg-amber-500&#39; : &#39;bg-rose-500&#39;
        }`;

        // Recent Transactions
        const listEl = document.getElementById(&#39;recentTransactionsList&#39;);
        const recent = monthTx.slice(0, 6);
        if (recent.length === 0) {
          listEl.innerHTML = `&lt;div class=&quot;p-8 text-center text-sm text-slate-500 dark:text-slate-400&quot;&gt;Aucune opération enregistrée pour ${formatMonthLabel(state.currentMonth)}.&lt;/div&gt;`;
        } else {
          listEl.innerHTML = recent.map(t =&gt; {
            const meta = CATEGORY_META[t.category] || { color: &#39;#64748b&#39;, icon: &#39;tag&#39; };
            const isInc = t.type === &#39;income&#39;;
            return `
              &lt;div class=&quot;px-5 py-3.5 flex items-center justify-between gap-3 hover:bg-slate-50/80 dark:hover:bg-slate-800/40 transition&quot;&gt;
                &lt;div class=&quot;flex items-center gap-3 min-w-0&quot;&gt;
                  &lt;div class=&quot;w-9 h-9 rounded-xl flex items-center justify-center flex-shrink-0&quot; style=&quot;background:${meta.color}18;color:${meta.color}&quot;&gt;
                    &lt;i data-lucide=&quot;${meta.icon}&quot; class=&quot;w-4 h-4&quot;&gt;&lt;/i&gt;
                  &lt;/div&gt;
                  &lt;div class=&quot;min-w-0&quot;&gt;
                    &lt;p class=&quot;text-sm font-semibold truncate&quot;&gt;${escapeHtml(t.title)}&lt;/p&gt;
                    &lt;p class=&quot;text-xs text-slate-500 dark:text-slate-400 truncate&quot;&gt;${escapeHtml(t.category)} • ${formatDate(t.date)} • ${escapeHtml(t.method)}&lt;/p&gt;
                  &lt;/div&gt;
                &lt;/div&gt;
                &lt;span class=&quot;text-sm font-bold whitespace-nowrap ${isInc ? &#39;text-emerald-600 dark:text-emerald-400&#39; : &#39;text-rose-600 dark:text-rose-400&#39;}&quot;&gt;
                  ${isInc ? &#39;+&#39; : &#39;-&#39;}${formatMoney(t.amount)}
                &lt;/span&gt;
              &lt;/div&gt;
            `;
          }).join(&#39;&#39;);
        }

        // Dashboard Budget Summary (top 4 categories)
        const catTotals = {};
        expenses.forEach(e =&gt; { catTotals[e.category] = (catTotals[e.category] || 0) + Number(e.amount || 0); });
        const summaryEl = document.getElementById(&#39;dashboardBudgetSummary&#39;);
        const rankedCats = EXPENSE_CATEGORIES
          .map(c =&gt; ({
            ...c,
            spent: catTotals[c.name] || 0,
            limit: Number(state.budgets[c.name] || 0),
          }))
          .sort((a, b) =&gt; (b.limit &gt; 0 ? b.spent / b.limit : 0) - (a.limit &gt; 0 ? a.spent / a.limit : 0))
          .slice(0, 5);

        summaryEl.innerHTML = rankedCats.map(c =&gt; {
          const pct = c.limit &gt; 0 ? Math.round((c.spent / c.limit) * 100) : 0;
          const barColor = pct &gt; 100 ? &#39;bg-rose-500&#39; : pct &gt;= 75 ? &#39;bg-amber-500&#39; : &#39;bg-emerald-500&#39;;
          return `
            &lt;div&gt;
              &lt;div class=&quot;flex items-center justify-between text-xs mb-1&quot;&gt;
                &lt;span class=&quot;font-semibold text-slate-700 dark:text-slate-200&quot;&gt;${escapeHtml(c.name)}&lt;/span&gt;
                &lt;span class=&quot;text-slate-500 dark:text-slate-400&quot;&gt;${formatMoney(c.spent)} / ${formatMoney(c.limit)}&lt;/span&gt;
              &lt;/div&gt;
              &lt;div class=&quot;h-2 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden&quot;&gt;
                &lt;div class=&quot;h-full rounded-full transition-all duration-300 ${barColor}&quot; style=&quot;width:${Math.min(100, pct)}%&quot;&gt;&lt;/div&gt;
              &lt;/div&gt;
            &lt;/div&gt;
          `;
        }).join(&#39;&#39;);

        // Charts
        if (activeTab === &#39;dashboard&#39;) {
          renderTrendChart();
          renderCategoryChart(expenses);
        }
      }

      function renderTrendChart() {
        const canvas = document.getElementById(&#39;trendChart&#39;);
        if (!canvas || typeof Chart === &#39;undefined&#39;) return;
        const isDark = state.theme === &#39;dark&#39;;
        const labels = [];
        const incomeSeries = [];
        const expenseSeries = [];

        for (let i = -5; i &lt;= 0; i++) {
          const ym = shiftMonth(state.currentMonth, i);
          const [y, m] = ym.split(&#39;-&#39;).map(Number);
          const label = new Intl.DateTimeFormat(&#39;fr-FR&#39;, { month: &#39;short&#39; }).format(new Date(y, m - 1, 1));
          labels.push(label.charAt(0).toUpperCase() + label.slice(1));
          const txs = getMonthTransactions(ym);
          incomeSeries.push(txs.filter(t =&gt; t.type === &#39;income&#39;).reduce((s, t) =&gt; s + Number(t.amount || 0), 0));
          expenseSeries.push(txs.filter(t =&gt; t.type === &#39;expense&#39;).reduce((s, t) =&gt; s + Number(t.amount || 0), 0));
        }

        if (trendChartInstance) trendChartInstance.destroy();
        trendChartInstance = new Chart(canvas, {
          type: &#39;bar&#39;,
          data: {
            labels,
            datasets: [
              {
                label: &#39;Revenus&#39;,
                data: incomeSeries,
                backgroundColor: &#39;#10b981&#39;,
                borderRadius: 6,
                maxBarThickness: 28,
              },
              {
                label: &#39;Dépenses&#39;,
                data: expenseSeries,
                backgroundColor: &#39;#f43f5e&#39;,
                borderRadius: 6,
                maxBarThickness: 28,
              }
            ]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            interaction: { mode: &#39;index&#39;, intersect: false },
            plugins: {
              legend: {
                position: &#39;top&#39;,
                align: &#39;end&#39;,
                labels: { color: isDark ? &#39;#cbd5e1&#39; : &#39;#334155&#39;, usePointStyle: true, boxWidth: 8, font: { family: &#39;Inter&#39;, size: 12 } }
              },
              tooltip: {
                callbacks: {
                  label: ctx =&gt; `${ctx.dataset.label}: ${formatMoney(ctx.parsed.y)}`
                }
              }
            },
            scales: {
              x: {
                grid: { display: false },
                ticks: { color: isDark ? &#39;#94a3b8&#39; : &#39;#64748b&#39;, font: { family: &#39;Inter&#39;, size: 11 } }
              },
              y: {
                beginAtZero: true,
                grid: { color: isDark ? &#39;rgba(148,163,184,0.12)&#39; : &#39;rgba(148,163,184,0.2)&#39; },
                ticks: {
                  color: isDark ? &#39;#94a3b8&#39; : &#39;#64748b&#39;,
                  font: { family: &#39;Inter&#39;, size: 11 },
                  callback: v =&gt; new Intl.NumberFormat(&#39;fr-FR&#39;, { notation: &#39;compact&#39; }).format(v)
                }
              }
            }
          }
        });
      }

      function renderCategoryChart(expenses) {
        const canvas = document.getElementById(&#39;categoryChart&#39;);
        const legendEl = document.getElementById(&#39;categoryLegend&#39;);
        if (!canvas || typeof Chart === &#39;undefined&#39;) return;
        const totals = {};
        expenses.forEach(e =&gt; { totals[e.category] = (totals[e.category] || 0) + Number(e.amount || 0); });
        const entries = Object.entries(totals).filter(([, v]) =&gt; v &gt; 0).sort((a, b) =&gt; b[1] - a[1]);
        const grandTotal = entries.reduce((s, [, v]) =&gt; s + v, 0);

        if (categoryChartInstance) categoryChartInstance.destroy();

        if (entries.length === 0) {
          categoryChartInstance = new Chart(canvas, {
            type: &#39;doughnut&#39;,
            data: { labels: [&#39;Aucune dépense&#39;], datasets: [{ data: [1], backgroundColor: [&#39;#e2e8f0&#39;], borderWidth: 0 }] },
            options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: false }, tooltip: { enabled: false } }, cutout: &#39;70%&#39; }
          });
          legendEl.innerHTML = `&lt;p class=&quot;text-center text-slate-400 py-2&quot;&gt;Aucune dépense ce mois-ci.&lt;/p&gt;`;
          return;
        }

        const labels = entries.map(([k]) =&gt; k);
        const data = entries.map(([, v]) =&gt; v);
        const colors = labels.map(l =&gt; (CATEGORY_META[l] &amp;&amp; CATEGORY_META[l].color) || &#39;#64748b&#39;);

        categoryChartInstance = new Chart(canvas, {
          type: &#39;doughnut&#39;,
          data: {
            labels,
            datasets: [{ data, backgroundColor: colors, borderWidth: 2, borderColor: state.theme === &#39;dark&#39; ? &#39;#0f172a&#39; : &#39;#ffffff&#39; }]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            cutout: &#39;66%&#39;,
            plugins: {
              legend: { display: false },
              tooltip: {
                callbacks: {
                  label: ctx =&gt; `${ctx.label}: ${formatMoney(ctx.parsed)} (${grandTotal &gt; 0 ? Math.round((ctx.parsed / grandTotal) * 100) : 0}%)`
                }
              }
            }
          }
        });

        legendEl.innerHTML = entries.map(([cat, val], i) =&gt; {
          const pct = grandTotal &gt; 0 ? Math.round((val / grandTotal) * 100) : 0;
          return `
            &lt;div class=&quot;flex items-center justify-between gap-2&quot;&gt;
              &lt;div class=&quot;flex items-center gap-2 min-w-0&quot;&gt;
                &lt;span class=&quot;w-2.5 h-2.5 rounded-full flex-shrink-0&quot; style=&quot;background:${colors[i]}&quot;&gt;&lt;/span&gt;
                &lt;span class=&quot;truncate text-slate-700 dark:text-slate-300&quot;&gt;${escapeHtml(cat)}&lt;/span&gt;
              &lt;/div&gt;
              &lt;span class=&quot;font-semibold text-slate-900 dark:text-white whitespace-nowrap&quot;&gt;${pct}% · ${formatMoney(val)}&lt;/span&gt;
            &lt;/div&gt;
          `;
        }).join(&#39;&#39;);
      }

      function renderIncome() {
        const incomes = getMonthTransactions().filter(t =&gt; t.type === &#39;income&#39;);
        const total = incomes.reduce((s, t) =&gt; s + Number(t.amount || 0), 0);
        const base = incomes.filter(t =&gt; t.category === &#39;Salaire de base&#39;).reduce((s, t) =&gt; s + Number(t.amount || 0), 0);
        const bonus = total - base;

        document.getElementById(&#39;incomeTotalCard&#39;).textContent = formatMoney(total);
        document.getElementById(&#39;incomeBaseCard&#39;).textContent = formatMoney(base);
        document.getElementById(&#39;incomeBonusCard&#39;).textContent = formatMoney(bonus);

        const tbody = document.getElementById(&#39;incomeTableBody&#39;);
        if (incomes.length === 0) {
          tbody.innerHTML = `&lt;tr&gt;&lt;td colspan=&quot;5&quot; class=&quot;px-5 py-10 text-center text-sm text-slate-500 dark:text-slate-400&quot;&gt;Aucun revenu enregistré pour ${formatMonthLabel(state.currentMonth)}.&lt;/td&gt;&lt;/tr&gt;`;
          return;
        }
        tbody.innerHTML = incomes.map(t =&gt; `
          &lt;tr class=&quot;hover:bg-slate-50/80 dark:hover:bg-slate-800/40 transition&quot;&gt;
            &lt;td class=&quot;px-5 py-3.5 font-semibold&quot;&gt;
              ${escapeHtml(t.title)}
              ${t.recurring ? &#39;&lt;span class=&quot;ml-2 text-[10px] font-semibold px-2 py-0.5 rounded-full bg-indigo-50 dark:bg-indigo-950 text-indigo-600 dark:text-indigo-300&quot;&gt;Récurrent&lt;/span&gt;&#39; : &#39;&#39;}
            &lt;/td&gt;
            &lt;td class=&quot;px-4 py-3.5 text-xs text-slate-600 dark:text-slate-300&quot;&gt;${escapeHtml(t.category)}&lt;/td&gt;
            &lt;td class=&quot;px-4 py-3.5 text-xs text-slate-500 dark:text-slate-400 whitespace-nowrap&quot;&gt;${formatDate(t.date)}&lt;/td&gt;
            &lt;td class=&quot;px-4 py-3.5 text-right font-bold text-emerald-600 dark:text-emerald-400 whitespace-nowrap&quot;&gt;+${formatMoney(t.amount)}&lt;/td&gt;
            &lt;td class=&quot;px-5 py-3.5 text-right whitespace-nowrap&quot;&gt;
              &lt;button type=&quot;button&quot; data-edit-tx=&quot;${t.id}&quot; class=&quot;p-1.5 text-slate-400 hover:text-brand-600 dark:hover:text-brand-400&quot; title=&quot;Modifier&quot;&gt;&lt;i data-lucide=&quot;pencil&quot; class=&quot;w-4 h-4&quot;&gt;&lt;/i&gt;&lt;/button&gt;
              &lt;button type=&quot;button&quot; data-del-tx=&quot;${t.id}&quot; class=&quot;p-1.5 text-slate-400 hover:text-rose-600 dark:hover:text-rose-400&quot; title=&quot;Supprimer&quot;&gt;&lt;i data-lucide=&quot;trash-2&quot; class=&quot;w-4 h-4&quot;&gt;&lt;/i&gt;&lt;/button&gt;
            &lt;/td&gt;
          &lt;/tr&gt;
        `).join(&#39;&#39;);
      }

      function renderExpenses() {
        const filterCat = document.getElementById(&#39;expenseCategoryFilter&#39;);
        const currentCatVal = filterCat.value;
        if (filterCat.options.length &lt;= 1) {
          EXPENSE_CATEGORIES.forEach(c =&gt; {
            const opt = document.createElement(&#39;option&#39;);
            opt.value = c.name;
            opt.textContent = c.name;
            filterCat.appendChild(opt);
          });
          filterCat.value = currentCatVal || &#39;all&#39;;
        }

        const q = (document.getElementById(&#39;expenseSearch&#39;).value || &#39;&#39;).toLowerCase().trim();
        const cat = filterCat.value;
        const method = document.getElementById(&#39;expenseMethodFilter&#39;).value;

        const expenses = getMonthTransactions()
          .filter(t =&gt; t.type === &#39;expense&#39;)
          .filter(t =&gt; cat === &#39;all&#39; || t.category === cat)
          .filter(t =&gt; method === &#39;all&#39; || t.method === method)
          .filter(t =&gt; !q || t.title.toLowerCase().includes(q) || t.category.toLowerCase().includes(q));

        const total = expenses.reduce((s, t) =&gt; s + Number(t.amount || 0), 0);
        document.getElementById(&#39;expenseCountLabel&#39;).textContent = `${expenses.length} dépense${expenses.length &gt; 1 ? &#39;s&#39; : &#39;&#39;}`;
        document.getElementById(&#39;expenseSumLabel&#39;).textContent = `Total : ${formatMoney(total)}`;

        const tbody = document.getElementById(&#39;expenseTableBody&#39;);
        if (expenses.length === 0) {
          tbody.innerHTML = `&lt;tr&gt;&lt;td colspan=&quot;7&quot; class=&quot;px-5 py-10 text-center text-sm text-slate-500 dark:text-slate-400&quot;&gt;Aucune dépense ne correspond à vos critères.&lt;/td&gt;&lt;/tr&gt;`;
          return;
        }
        tbody.innerHTML = expenses.map(t =&gt; {
          const meta = CATEGORY_META[t.category] || { color: &#39;#64748b&#39; };
          const isPaid = t.status !== &#39;En attente&#39;;
          return `
            &lt;tr class=&quot;hover:bg-slate-50/80 dark:hover:bg-slate-800/40 transition&quot;&gt;
              &lt;td class=&quot;px-5 py-3.5 font-semibold&quot;&gt;${escapeHtml(t.title)}&lt;/td&gt;
              &lt;td class=&quot;px-4 py-3.5&quot;&gt;
                &lt;span class=&quot;inline-flex items-center gap-1.5 text-xs font-medium px-2.5 py-1 rounded-full&quot; style=&quot;background:${meta.color}18;color:${meta.color}&quot;&gt;
                  ${escapeHtml(t.category)}
                &lt;/span&gt;
              &lt;/td&gt;
              &lt;td class=&quot;px-4 py-3.5 text-xs text-slate-600 dark:text-slate-300&quot;&gt;${escapeHtml(t.method)}&lt;/td&gt;
              &lt;td class=&quot;px-4 py-3.5 text-xs text-slate-500 dark:text-slate-400 whitespace-nowrap&quot;&gt;${formatDate(t.date)}&lt;/td&gt;
              &lt;td class=&quot;px-4 py-3.5&quot;&gt;
                &lt;span class=&quot;text-xs font-semibold px-2 py-0.5 rounded-full ${isPaid ? &#39;bg-emerald-50 dark:bg-emerald-950 text-emerald-600 dark:text-emerald-400&#39; : &#39;bg-amber-50 dark:bg-amber-950 text-amber-600 dark:text-amber-400&#39;}&quot;&gt;
                  ${escapeHtml(t.status || &#39;Payé&#39;)}
                &lt;/span&gt;
              &lt;/td&gt;
              &lt;td class=&quot;px-4 py-3.5 text-right font-bold text-rose-600 dark:text-rose-400 whitespace-nowrap&quot;&gt;-${formatMoney(t.amount)}&lt;/td&gt;
              &lt;td class=&quot;px-5 py-3.5 text-right whitespace-nowrap&quot;&gt;
                &lt;button type=&quot;button&quot; data-edit-tx=&quot;${t.id}&quot; class=&quot;p-1.5 text-slate-400 hover:text-brand-600 dark:hover:text-brand-400&quot; title=&quot;Modifier&quot;&gt;&lt;i data-lucide=&quot;pencil&quot; class=&quot;w-4 h-4&quot;&gt;&lt;/i&gt;&lt;/button&gt;
                &lt;button type=&quot;button&quot; data-del-tx=&quot;${t.id}&quot; class=&quot;p-1.5 text-slate-400 hover:text-rose-600 dark:hover:text-rose-400&quot; title=&quot;Supprimer&quot;&gt;&lt;i data-lucide=&quot;trash-2&quot; class=&quot;w-4 h-4&quot;&gt;&lt;/i&gt;&lt;/button&gt;
              &lt;/td&gt;
            &lt;/tr&gt;
          `;
        }).join(&#39;&#39;);
      }

      function renderBudgets() {
        const expenses = getMonthTransactions().filter(t =&gt; t.type === &#39;expense&#39;);
        const spentByCat = {};
        expenses.forEach(e =&gt; { spentByCat[e.category] = (spentByCat[e.category] || 0) + Number(e.amount || 0); });

        const totalAllocated = EXPENSE_CATEGORIES.reduce((s, c) =&gt; s + Number(state.budgets[c.name] || 0), 0);
        const totalSpent = expenses.reduce((s, e) =&gt; s + Number(e.amount || 0), 0);

        document.getElementById(&#39;budgetTotalAllocated&#39;).textContent = formatMoney(totalAllocated);
        document.getElementById(&#39;budgetTotalSpent&#39;).textContent = formatMoney(totalSpent);

        const grid = document.getElementById(&#39;budgetsGrid&#39;);
        grid.innerHTML = EXPENSE_CATEGORIES.map(c =&gt; {
          const limit = Number(state.budgets[c.name] || 0);
          const spent = spentByCat[c.name] || 0;
          const remaining = limit - spent;
          const pct = limit &gt; 0 ? Math.round((spent / limit) * 100) : 0;
          const barClass = pct &gt; 100 ? &#39;bg-rose-500&#39; : pct &gt;= 75 ? &#39;bg-amber-500&#39; : &#39;bg-emerald-500&#39;;
          const statusBadge = pct &gt; 100
            ? &#39;&lt;span class=&quot;text-[11px] font-semibold px-2 py-0.5 rounded-full bg-rose-50 dark:bg-rose-950 text-rose-600 dark:text-rose-400&quot;&gt;Dépassé&lt;/span&gt;&#39;
            : pct &gt;= 75
              ? &#39;&lt;span class=&quot;text-[11px] font-semibold px-2 py-0.5 rounded-full bg-amber-50 dark:bg-amber-950 text-amber-600 dark:text-amber-400&quot;&gt;Attention&lt;/span&gt;&#39;
              : &#39;&lt;span class=&quot;text-[11px] font-semibold px-2 py-0.5 rounded-full bg-emerald-50 dark:bg-emerald-950 text-emerald-600 dark:text-emerald-400&quot;&gt;Maîtrisé&lt;/span&gt;&#39;;

          return `
            &lt;div class=&quot;bg-white dark:bg-slate-900 rounded-2xl p-5 border border-slate-200/80 dark:border-slate-800 shadow-sm space-y-4&quot;&gt;
              &lt;div class=&quot;flex items-center justify-between gap-2&quot;&gt;
                &lt;div class=&quot;flex items-center gap-2.5&quot;&gt;
                  &lt;div class=&quot;w-9 h-9 rounded-xl flex items-center justify-center&quot; style=&quot;background:${c.color}18;color:${c.color}&quot;&gt;
                    &lt;i data-lucide=&quot;${c.icon}&quot; class=&quot;w-4 h-4&quot;&gt;&lt;/i&gt;
                  &lt;/div&gt;
                  &lt;div&gt;
                    &lt;h4 class=&quot;text-sm font-bold&quot;&gt;${escapeHtml(c.name)}&lt;/h4&gt;
                    &lt;p class=&quot;text-[11px] text-slate-500 dark:text-slate-400&quot;&gt;${pct}% utilisé&lt;/p&gt;
                  &lt;/div&gt;
                &lt;/div&gt;
                ${statusBadge}
              &lt;/div&gt;
              &lt;div class=&quot;h-2.5 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden&quot;&gt;
                &lt;div class=&quot;h-full rounded-full transition-all duration-300 ${barClass}&quot; style=&quot;width:${Math.min(100, pct)}%&quot;&gt;&lt;/div&gt;
              &lt;/div&gt;
              &lt;div class=&quot;flex items-center justify-between text-xs&quot;&gt;
                &lt;span class=&quot;text-slate-500 dark:text-slate-400&quot;&gt;Dépensé : &lt;strong class=&quot;text-slate-900 dark:text-white&quot;&gt;${formatMoney(spent)}&lt;/strong&gt;&lt;/span&gt;
                &lt;span class=&quot;${remaining &lt; 0 ? &#39;text-rose-600 dark:text-rose-400 font-semibold&#39; : &#39;text-slate-500 dark:text-slate-400&#39;}&quot;&gt;
                  ${remaining &lt; 0 ? `Dépassement : ${formatMoney(Math.abs(remaining))}` : `Reste : ${formatMoney(remaining)}`}
                &lt;/span&gt;
              &lt;/div&gt;
              &lt;div class=&quot;pt-2 border-t border-slate-100 dark:border-slate-800 flex items-center gap-2&quot;&gt;
                &lt;label class=&quot;text-xs text-slate-500 dark:text-slate-400 flex-shrink-0&quot;&gt;Plafond :&lt;/label&gt;
                &lt;input type=&quot;number&quot; min=&quot;0&quot; step=&quot;500&quot; value=&quot;${limit}&quot; data-budget-cat=&quot;${escapeHtml(c.name)}&quot; class=&quot;flex-1 min-w-0 px-2.5 py-1.5 text-xs font-semibold rounded-lg border border-slate-200 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-brand-500&quot; /&gt;
              &lt;/div&gt;
            &lt;/div&gt;
          `;
        }).join(&#39;&#39;);
      }

      function renderGoals() {
        const grid = document.getElementById(&#39;goalsGrid&#39;);
        if (state.goals.length === 0) {
          grid.innerHTML = `&lt;div class=&quot;md:col-span-2 xl:col-span-3 bg-white dark:bg-slate-900 rounded-2xl p-10 text-center border border-slate-200 dark:border-slate-800 text-sm text-slate-500&quot;&gt;Aucun objectif défini. Cliquez sur « Nouvel objectif » pour commencer.&lt;/div&gt;`;
          return;
        }
        grid.innerHTML = state.goals.map(g =&gt; {
          const target = Math.max(1, Number(g.target || 0));
          const saved = Number(g.saved || 0);
          const pct = Math.min(100, Math.round((saved / target) * 100));
          const done = saved &gt;= target;
          return `
            &lt;div class=&quot;bg-white dark:bg-slate-900 rounded-2xl p-5 border border-slate-200/80 dark:border-slate-800 shadow-sm flex flex-col justify-between space-y-4&quot;&gt;
              &lt;div&gt;
                &lt;div class=&quot;flex items-start justify-between gap-2 mb-3&quot;&gt;
                  &lt;div&gt;
                    &lt;h4 class=&quot;text-sm font-bold text-slate-900 dark:text-white&quot;&gt;${escapeHtml(g.name)}&lt;/h4&gt;
                    &lt;p class=&quot;text-xs text-slate-500 dark:text-slate-400 mt-0.5&quot;&gt;${g.deadline ? `Échéance : ${formatDate(g.deadline)}` : &#39;Sans échéance fixe&#39;}&lt;/p&gt;
                  &lt;/div&gt;
                  &lt;button type=&quot;button&quot; data-del-goal=&quot;${g.id}&quot; class=&quot;p-1.5 text-slate-400 hover:text-rose-600 rounded-lg&quot; title=&quot;Supprimer&quot;&gt;
                    &lt;i data-lucide=&quot;trash-2&quot; class=&quot;w-4 h-4&quot;&gt;&lt;/i&gt;
                  &lt;/button&gt;
                &lt;/div&gt;
                &lt;div class=&quot;flex items-baseline justify-between mb-1.5&quot;&gt;
                  &lt;span class=&quot;text-lg font-bold ${done ? &#39;text-emerald-600 dark:text-emerald-400&#39; : &#39;text-brand-600 dark:text-brand-400&#39;}&quot;&gt;${formatMoney(saved)}&lt;/span&gt;
                  &lt;span class=&quot;text-xs text-slate-500 dark:text-slate-400&quot;&gt;sur ${formatMoney(target)} (${pct}%)&lt;/span&gt;
                &lt;/div&gt;
                &lt;div class=&quot;h-2.5 rounded-full bg-slate-100 dark:bg-slate-800 overflow-hidden&quot;&gt;
                  &lt;div class=&quot;h-full rounded-full transition-all duration-300 ${done ? &#39;bg-emerald-500&#39; : &#39;bg-brand-600&#39;}&quot; style=&quot;width:${pct}%&quot;&gt;&lt;/div&gt;
                &lt;/div&gt;
              &lt;/div&gt;
              &lt;button type=&quot;button&quot; data-contribute-goal=&quot;${g.id}&quot; class=&quot;w-full py-2 rounded-xl text-xs font-semibold border border-brand-200 dark:border-brand-800 text-brand-700 dark:text-brand-300 hover:bg-brand-50 dark:hover:bg-brand-950/60 transition flex items-center justify-center gap-1.5&quot;&gt;
                &lt;i data-lucide=&quot;plus-circle&quot; class=&quot;w-4 h-4&quot;&gt;&lt;/i&gt;
                Ajouter un versement
              &lt;/button&gt;
            &lt;/div&gt;
          `;
        }).join(&#39;&#39;);
      }

      function updateSalarySimulator() {
        const gross = Math.max(0, Number(document.getElementById(&#39;simGross&#39;).value) || 0);
        const socialPct = Math.max(0, Number(document.getElementById(&#39;simSocial&#39;).value) || 0);
        const taxPct = Math.max(0, Number(document.getElementById(&#39;simTax&#39;).value) || 0);
        const bonus = Math.max(0, Number(document.getElementById(&#39;simBonus&#39;).value) || 0);
        const socialAmt = gross * (socialPct / 100);
        const taxAmt = Math.max(0, (gross - socialAmt) * (taxPct / 100));
        const net = gross - socialAmt - taxAmt + bonus;

        document.getElementById(&#39;simSocialOut&#39;).textContent = `-${formatMoney(socialAmt)}`;
        document.getElementById(&#39;simTaxOut&#39;).textContent = `-${formatMoney(taxAmt)}`;
        document.getElementById(&#39;simNetOut&#39;).textContent = formatMoney(net);
        return Math.round(net);
      }

      // Transaction Modal helpers
      function populateTxCategories(type, selected = &#39;&#39;) {
        const sel = document.getElementById(&#39;txCategory&#39;);
        const list = type === &#39;income&#39; ? INCOME_CATEGORIES : EXPENSE_CATEGORIES;
        sel.innerHTML = list.map(c =&gt; `&lt;option value=&quot;${escapeHtml(c.name)}&quot;&gt;${escapeHtml(c.name)}&lt;/option&gt;`).join(&#39;&#39;);
        if (selected &amp;&amp; list.some(c =&gt; c.name === selected)) sel.value = selected;
      }

      function setTxTypeUI(type) {
        currentTxType = type;
        document.querySelectorAll(&#39;.tx-type-btn&#39;).forEach(btn =&gt; {
          const active = btn.dataset.txType === type;
          btn.className = `tx-type-btn py-2 text-xs font-semibold rounded-lg transition ${
            active
              ? `bg-white dark:bg-slate-900 shadow-sm ${type === &#39;income&#39; ? &#39;text-emerald-600&#39; : &#39;text-rose-600&#39;}`
              : &#39;text-slate-600 dark:text-slate-300&#39;
          }`;
        });
        populateTxCategories(type);
      }

      function openTxModal(type = &#39;expense&#39;, editTx = null) {
        document.getElementById(&#39;txForm&#39;).reset();
        document.getElementById(&#39;txId&#39;).value = editTx ? editTx.id : &#39;&#39;;
        document.getElementById(&#39;txModalTitle&#39;).textContent = editTx ? &#39;Modifier l\&#39;opération&#39; : &#39;Nouvelle opération&#39;;
        setTxTypeUI(editTx ? editTx.type : type);
        if (editTx) {
          document.getElementById(&#39;txTitle&#39;).value = editTx.title;
          document.getElementById(&#39;txAmount&#39;).value = editTx.amount;
          document.getElementById(&#39;txDate&#39;).value = editTx.date;
          populateTxCategories(editTx.type, editTx.category);
          document.getElementById(&#39;txMethod&#39;).value = editTx.method || &#39;Espèces&#39;;
          document.getElementById(&#39;txStatus&#39;).value = editTx.status || &#39;Payé&#39;;
          document.getElementById(&#39;txRecurring&#39;).checked = !!editTx.recurring;
        } else {
          const today = &#39;2026-12-20&#39;;
          document.getElementById(&#39;txDate&#39;).value = state.currentMonth === &#39;2026-12&#39; ? today : `${state.currentMonth}-01`;
        }
        const modal = document.getElementById(&#39;txModal&#39;);
        modal.classList.remove(&#39;hidden&#39;);
        modal.classList.add(&#39;flex&#39;);
      }

      function closeModal(id) {
        const modal = document.getElementById(id);
        modal.classList.add(&#39;hidden&#39;);
        modal.classList.remove(&#39;flex&#39;);
      }

      function openConfirm({ title, message, okText = &#39;Confirmer&#39;, okClass = &#39;bg-rose-600 hover:bg-rose-700&#39;, showInput = false, onConfirm }) {
        document.getElementById(&#39;confirmTitle&#39;).textContent = title;
        document.getElementById(&#39;confirmMessage&#39;).textContent = message;
        const okBtn = document.getElementById(&#39;confirmOkBtn&#39;);
        okBtn.textContent = okText;
        okBtn.className = `px-4 py-2 rounded-xl text-sm font-semibold text-white transition ${okClass}`;
        const wrap = document.getElementById(&#39;confirmInputWrap&#39;);
        const input = document.getElementById(&#39;confirmInput&#39;);
        wrap.classList.toggle(&#39;hidden&#39;, !showInput);
        if (showInput) input.value = &#39;&#39;;

        const cleanup = () =&gt; {
          closeModal(&#39;confirmModal&#39;);
          okBtn.onclick = null;
          cancelBtn.onclick = null;
        };
        const cancelBtn = document.getElementById(&#39;confirmCancelBtn&#39;);
        cancelBtn.onclick = cleanup;
        okBtn.onclick = () =&gt; {
          const val = showInput ? Number(input.value) : null;
          if (showInput &amp;&amp; (!val || val &lt;= 0)) {
            showToast(&#39;Veuillez saisir un montant valide.&#39;, &#39;error&#39;);
            return;
          }
          cleanup();
          onConfirm(val);
        };
        const modal = document.getElementById(&#39;confirmModal&#39;);
        modal.classList.remove(&#39;hidden&#39;);
        modal.classList.add(&#39;flex&#39;);
        if (showInput) setTimeout(() =&gt; input.focus(), 50);
      }

      // ================= 24H SAVINGS DIGEST &amp; INVESTMENT ADVISOR =================
      const DIGEST_INTERVAL_MS = 24 * 60 * 60 * 1000;
      let digestTickId = null;

      function getCurrentMonthSummary() {
        const monthTx = getMonthTransactions();
        const inc = monthTx.filter(t =&gt; t.type === &#39;income&#39;).reduce((sum, t) =&gt; sum + Number(t.amount || 0), 0);
        const exp = monthTx.filter(t =&gt; t.type === &#39;expense&#39;).reduce((sum, t) =&gt; sum + Number(t.amount || 0), 0);
        const rem = Math.max(0, inc - exp);
        return { inc, exp, rawBal: inc - exp, rem };
      }

      function computePrudentRecommendations(remaining, emergencyTarget) {
        if (remaining &lt;= 0) {
          return {
            stage: &#39;Équilibre prioritaire&#39;,
            stageDesc: &quot;Réduisez vos dépenses variables avant d&#39;investir.&quot;,
            allocations: [
              { title: &#39;Audit des dépenses&#39;, pct: 100, amount: 0, rate: &#39;0%&#39;, risk: &#39;Sécurité&#39;, color: &#39;#64748b&#39;, desc: &quot;Identifiez les postes dépassant votre plafond dans l&#39;onglet Budgets.&quot; },
              { title: &#39;Compte épargne de précaution&#39;, pct: 0, amount: 0, rate: &#39;3% – 4%&#39;, risk: &#39;Très faible&#39;, color: &#39;#10b981&#39;, desc: &#39;Prêt à recevoir vos prochains surplus dès que votre solde redevient positif.&#39; },
              { title: &#39;Obligations / DAT&#39;, pct: 0, amount: 0, rate: &#39;4,5% – 6%&#39;, risk: &#39;Faible&#39;, color: &#39;#4f46e5&#39;, desc: &quot;Envisageable une fois l&#39;équilibre mensuel rétabli.&quot; },
            ]
          };
        }
        if (remaining &lt; emergencyTarget * 0.5) {
          return {
            stage: &#39;Constitution du matelas&#39;,
            stageDesc: &#39;Gardez une majorité liquide pour les imprévus.&#39;,
            allocations: [
              { title: &#39;Compte épargne rémunéré&#39;, pct: 70, amount: Math.round(remaining * 0.7), rate: &#39;3% – 4% / an&#39;, risk: &#39;Très faible&#39;, color: &#39;#10b981&#39;, desc: &#39;Disponible à tout moment en banque pour sécuriser vos urgences.&#39; },
              { title: &#39;Dépôt à terme (DAT court)&#39;, pct: 20, amount: Math.round(remaining * 0.2), rate: &#39;4% – 5% / an&#39;, risk: &#39;Faible&#39;, color: &#39;#4f46e5&#39;, desc: &quot;Capital bloqué 3 à 6 mois dans une banque agréée avec taux connu d&#39;avance.&quot; },
              { title: &#39;Bons du Trésor / FCP prudent&#39;, pct: 10, amount: Math.round(remaining * 0.1), rate: &#39;5% – 6,5% / an&#39;, risk: &#39;Faible à modéré&#39;, color: &#39;#0ea5e9&#39;, desc: &#39;Première exposition diversifiée pour préparer la croissance long terme.&#39; },
            ]
          };
        }
        return {
          stage: &#39;Croissance prudente&#39;,
          stageDesc: &#39;Votre surplus permet de diversifier sereinement.&#39;,
          allocations: [
            { title: &#39;Compte épargne rémunéré&#39;, pct: 40, amount: Math.round(remaining * 0.4), rate: &#39;3% – 4% / an&#39;, risk: &#39;Très faible&#39;, color: &#39;#10b981&#39;, desc: &#39;Base liquide pour couvrir les imprévus sans casser vos placements.&#39; },
            { title: &quot;Dépôt à terme / Obligations d&#39;État&quot;, pct: 40, amount: Math.round(remaining * 0.4), rate: &#39;4,5% – 6% / an&#39;, risk: &#39;Faible&#39;, color: &#39;#4f46e5&#39;, desc: &#39;Revenu fixe régulier (Bons ou Obligations du Trésor zone FCFA).&#39; },
            { title: &#39;FCP diversifié / BRVM long terme&#39;, pct: 20, amount: Math.round(remaining * 0.2), rate: &#39;5,5% – 7,5% / an&#39;, risk: &#39;Modéré&#39;, color: &#39;#f59e0b&#39;, desc: &quot;Fonds gérés et agréés pour faire fructifier l&#39;épargne sur 3 à 5 ans et plus.&quot; },
          ]
        };
      }

      function formatCountdown(ms) {
        if (ms &lt;= 0) return &#39;00:00:00&#39;;
        const totalSec = Math.floor(ms / 1000);
        const h = String(Math.floor(totalSec / 3600)).padStart(2, &#39;0&#39;);
        const m = String(Math.floor((totalSec % 3600) / 60)).padStart(2, &#39;0&#39;);
        const s = String(totalSec % 60).padStart(2, &#39;0&#39;);
        return `${h}:${m}:${s}`;
      }

      function updateCountdownLabels() {
        const last = Number(state.lastDigestAt || 0);
        const nextAt = last + DIGEST_INTERVAL_MS;
        const remainingMs = Math.max(0, nextAt - Date.now());
        const txt = `Prochaine : ${formatCountdown(remainingMs)}`;
        const b1 = document.getElementById(&#39;bannerCountdown&#39;);
        const b2 = document.getElementById(&#39;investCountdownBadge&#39;);
        if (b1) b1.textContent = txt;
        if (b2) b2.textContent = txt;
        if (isUnlocked &amp;&amp; last &gt; 0 &amp;&amp; remainingMs === 0) {
          checkDailyDigest(true);
        }
      }

      function startDigestCountdown() {
        if (digestTickId) clearInterval(digestTickId);
        updateCountdownLabels();
        digestTickId = setInterval(updateCountdownLabels, 1000);
      }

      function checkDailyDigest(notify = false) {
        const now = Date.now();
        const last = Number(state.lastDigestAt || 0);
        if (last === 0 || (now - last) &gt;= DIGEST_INTERVAL_MS) {
          runDigestNow(notify);
        }
      }

      function runDigestNow(notify = true) {
        const { inc, exp, rawBal, rem } = getCurrentMonthSummary();
        const now = Date.now();
        state.lastDigestAt = now;
        if (!Array.isArray(state.digestHistory)) state.digestHistory = [];
        state.digestHistory.unshift({
          timestamp: now,
          month: state.currentMonth,
          income: inc,
          expense: exp,
          remaining: rawBal,
          suggestedPrimary: rem &gt; 0 ? Math.round(rem * 0.4) : 0,
        });
        state.digestHistory = state.digestHistory.slice(0, 12);
        saveState();
        renderInvest();
        updateCountdownLabels();
        if (notify) {
          showToast(rawBal &gt; 0
            ? `Bilan 24h effectué : ${formatMoney(rawBal)} disponibles à faire fructifier.`
            : &#39;Bilan 24h effectué : votre solde est négatif ou nul ce mois-ci.&#39;);
        }
      }

      function updateProjectionSimulator() {
        const monthlyInput = document.getElementById(&#39;projMonthly&#39;);
        if (!monthlyInput) return;
        const monthly = Math.max(0, Number(monthlyInput.value) || 0);
        const rate = Math.max(0, Number(document.getElementById(&#39;projRate&#39;).value) || 0) / 100;
        const years = Math.max(1, Number(document.getElementById(&#39;projYears&#39;).value) || 1);
        const months = years * 12;
        const r = rate / 12;
        const principal = monthly * months;
        const total = r &gt; 0 ? monthly * ((Math.pow(1 + r, months) - 1) / r) : principal;
        const interest = Math.max(0, total - principal);

        document.getElementById(&#39;projMonthlyLabel&#39;).textContent = formatMoney(monthly);
        document.getElementById(&#39;projPrincipalOut&#39;).textContent = formatMoney(principal);
        document.getElementById(&#39;projInterestOut&#39;).textContent = `+${formatMoney(interest)}`;
        document.getElementById(&#39;projTotalOut&#39;).textContent = formatMoney(total);
      }

      function renderInvest() {
        const { inc, exp, rawBal, rem } = getCurrentMonthSummary();
        const emergencyTarget = Math.max(0, exp * 3);
        const rec = computePrudentRecommendations(rem, emergencyTarget);

        // Banner on dashboard
        const bannerText = document.getElementById(&#39;bannerDigestText&#39;);
        if (bannerText) {
          bannerText.textContent = rawBal &gt; 0
            ? `Reste disponible : ${formatMoney(rawBal)} — piste principale : ${rec.allocations[0].title} (${rec.allocations[0].rate}).`
            : `Votre solde mensuel est de ${formatMoney(rawBal)}. Consultez les conseils pour rétablir l&#39;équilibre.`;
        }

        // Invest view cards
        const remVal = document.getElementById(&#39;investRemainingVal&#39;);
        if (!remVal) return;
        remVal.textContent = formatMoney(rawBal);
        remVal.className = `text-2xl font-bold mt-1 ${rawBal &gt; 0 ? &#39;text-emerald-600 dark:text-emerald-400&#39; : &#39;text-rose-600 dark:text-rose-400&#39;}`;
        document.getElementById(&#39;investRemainingSub&#39;).textContent = `Revenus ${formatMoney(inc)} − Dépenses ${formatMoney(exp)}`;
        document.getElementById(&#39;investEmergencyTarget&#39;).textContent = formatMoney(emergencyTarget);
        document.getElementById(&#39;investStageLabel&#39;).textContent = rec.stage;
        document.getElementById(&#39;investStageDesc&#39;).textContent = rec.stageDesc;

        const last = Number(state.lastDigestAt || 0);
        document.getElementById(&#39;investLastRunText&#39;).textContent = last &gt; 0
          ? `Dernière analyse : ${new Intl.DateTimeFormat(&#39;fr-FR&#39;, { day: &#39;2-digit&#39;, month: &#39;short&#39;, year: &#39;numeric&#39;, hour: &#39;2-digit&#39;, minute: &#39;2-digit&#39; }).format(new Date(last))}`
          : &#39;Dernière analyse : en attente&#39;;

        // Options grid
        const grid = document.getElementById(&#39;investOptionsGrid&#39;);
        grid.innerHTML = rec.allocations.map(opt =&gt; `
          &lt;div class=&quot;bg-white dark:bg-slate-900 rounded-2xl p-5 border border-slate-200/80 dark:border-slate-800 shadow-sm flex flex-col justify-between space-y-3&quot;&gt;
            &lt;div&gt;
              &lt;div class=&quot;flex items-center justify-between gap-2 mb-2&quot;&gt;
                &lt;span class=&quot;text-[11px] font-semibold px-2.5 py-0.5 rounded-full&quot; style=&quot;background:${opt.color}18;color:${opt.color}&quot;&gt;Risque : ${escapeHtml(opt.risk)}&lt;/span&gt;
                &lt;span class=&quot;text-xs font-bold text-slate-500 dark:text-slate-400&quot;&gt;${opt.pct}%&lt;/span&gt;
              &lt;/div&gt;
              &lt;h4 class=&quot;text-sm font-bold text-slate-900 dark:text-white&quot;&gt;${escapeHtml(opt.title)}&lt;/h4&gt;
              &lt;p class=&quot;text-xs text-slate-500 dark:text-slate-400 mt-1&quot;&gt;${escapeHtml(opt.desc)}&lt;/p&gt;
            &lt;/div&gt;
            &lt;div class=&quot;pt-3 border-t border-slate-100 dark:border-slate-800 flex items-center justify-between&quot;&gt;
              &lt;span class=&quot;text-base font-bold&quot; style=&quot;color:${opt.color}&quot;&gt;${formatMoney(opt.amount)}&lt;/span&gt;
              &lt;span class=&quot;text-[11px] font-medium text-slate-500 dark:text-slate-400&quot;&gt;Indicatif : ${escapeHtml(opt.rate)}&lt;/span&gt;
            &lt;/div&gt;
          &lt;/div&gt;
        `).join(&#39;&#39;);

        // Pre-seed simulator with current remaining balance if user hasn&#39;t edited it
        const projInput = document.getElementById(&#39;projMonthly&#39;);
        if (projInput &amp;&amp; projInput.dataset.touched !== &#39;1&#39; &amp;&amp; rem &gt; 0) {
          projInput.value = Math.round(rem);
        }
        updateProjectionSimulator();

        // History list
        const histEl = document.getElementById(&#39;digestHistoryList&#39;);
        const history = Array.isArray(state.digestHistory) ? state.digestHistory : [];
        if (history.length === 0) {
          histEl.innerHTML = `&lt;div class=&quot;p-6 text-center text-xs text-slate-400&quot;&gt;Aucun bilan enregistré pour le moment.&lt;/div&gt;`;
        } else {
          histEl.innerHTML = history.map(item =&gt; `
            &lt;div class=&quot;px-5 py-3 flex items-center justify-between gap-3 text-xs&quot;&gt;
              &lt;div&gt;
                &lt;p class=&quot;font-semibold text-slate-800 dark:text-slate-200&quot;&gt;${new Intl.DateTimeFormat(&#39;fr-FR&#39;, { day: &#39;2-digit&#39;, month: &#39;short&#39;, hour: &#39;2-digit&#39;, minute: &#39;2-digit&#39; }).format(new Date(item.timestamp))}&lt;/p&gt;
                &lt;p class=&quot;text-slate-500 dark:text-slate-400&quot;&gt;Période : ${formatMonthLabel(item.month)}&lt;/p&gt;
              &lt;/div&gt;
              &lt;span class=&quot;font-bold whitespace-nowrap ${item.remaining &gt;= 0 ? &#39;text-emerald-600 dark:text-emerald-400&#39; : &#39;text-rose-600 dark:text-rose-400&#39;}&quot;&gt;
                ${item.remaining &gt;= 0 ? &#39;+&#39; : &#39;&#39;}${formatMoney(item.remaining)}
              &lt;/span&gt;
            &lt;/div&gt;
          `).join(&#39;&#39;);
        }
      }

      document.getElementById(&#39;runDigestNowBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; runDigestNow(true));
      document.getElementById(&#39;projMonthly&#39;).addEventListener(&#39;input&#39;, e =&gt; {
        e.target.dataset.touched = &#39;1&#39;;
        updateProjectionSimulator();
      });
      document.getElementById(&#39;projRate&#39;).addEventListener(&#39;change&#39;, updateProjectionSimulator);
      document.getElementById(&#39;projYears&#39;).addEventListener(&#39;change&#39;, updateProjectionSimulator);

      // Event Bindings
      document.querySelectorAll(&#39;.nav-item&#39;).forEach(btn =&gt; {
        btn.addEventListener(&#39;click&#39;, () =&gt; switchTab(btn.dataset.tab));
      });
      document.querySelectorAll(&#39;[data-goto]&#39;).forEach(btn =&gt; {
        btn.addEventListener(&#39;click&#39;, () =&gt; switchTab(btn.dataset.goto));
      });
      document.querySelectorAll(&#39;[data-close-modal]&#39;).forEach(btn =&gt; {
        btn.addEventListener(&#39;click&#39;, () =&gt; closeModal(btn.dataset.closeModal));
      });

      document.getElementById(&#39;mobileMenuBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; {
        document.getElementById(&#39;mobileDrawer&#39;).classList.remove(&#39;hidden&#39;);
      });
      document.getElementById(&#39;mobileDrawerClose&#39;).addEventListener(&#39;click&#39;, () =&gt; {
        document.getElementById(&#39;mobileDrawer&#39;).classList.add(&#39;hidden&#39;);
      });
      document.getElementById(&#39;mobileDrawerBackdrop&#39;).addEventListener(&#39;click&#39;, () =&gt; {
        document.getElementById(&#39;mobileDrawer&#39;).classList.add(&#39;hidden&#39;);
      });

      document.getElementById(&#39;prevMonthBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; {
        state.currentMonth = shiftMonth(state.currentMonth, -1);
        saveState();
        renderAll();
      });
      document.getElementById(&#39;nextMonthBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; {
        state.currentMonth = shiftMonth(state.currentMonth, 1);
        saveState();
        renderAll();
      });

      function toggleTheme() {
        state.theme = state.theme === &#39;dark&#39; ? &#39;light&#39; : &#39;dark&#39;;
        saveState();
        applyTheme();
        renderAll();
      }
      document.getElementById(&#39;desktopThemeBtn&#39;).addEventListener(&#39;click&#39;, toggleTheme);
      document.getElementById(&#39;mobileThemeBtn&#39;).addEventListener(&#39;click&#39;, toggleTheme);
      document.getElementById(&#39;settingsThemeToggle&#39;).addEventListener(&#39;click&#39;, toggleTheme);

      document.getElementById(&#39;addTransactionBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; openTxModal(&#39;expense&#39;));
      document.getElementById(&#39;mobileQuickAddBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; openTxModal(&#39;expense&#39;));
      document.getElementById(&#39;addIncomeBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; openTxModal(&#39;income&#39;));
      document.getElementById(&#39;addExpenseBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; openTxModal(&#39;expense&#39;));

      document.querySelectorAll(&#39;.tx-type-btn&#39;).forEach(btn =&gt; {
        btn.addEventListener(&#39;click&#39;, () =&gt; setTxTypeUI(btn.dataset.txType));
      });

      document.getElementById(&#39;txForm&#39;).addEventListener(&#39;submit&#39;, e =&gt; {
        e.preventDefault();
        const id = document.getElementById(&#39;txId&#39;).value;
        const payload = {
          id: id || &#39;t_&#39; + Date.now(),
          type: currentTxType,
          title: document.getElementById(&#39;txTitle&#39;).value.trim(),
          amount: Math.max(0, Number(document.getElementById(&#39;txAmount&#39;).value) || 0),
          date: document.getElementById(&#39;txDate&#39;).value,
          category: document.getElementById(&#39;txCategory&#39;).value,
          method: document.getElementById(&#39;txMethod&#39;).value,
          status: document.getElementById(&#39;txStatus&#39;).value,
          recurring: document.getElementById(&#39;txRecurring&#39;).checked,
        };
        if (!payload.title || payload.amount &lt;= 0 || !payload.date) return;

        if (id) {
          const idx = state.transactions.findIndex(t =&gt; t.id === id);
          if (idx &gt;= 0) state.transactions[idx] = payload;
          showToast(&#39;Opération mise à jour.&#39;);
        } else {
          state.transactions.push(payload);
          showToast(payload.type === &#39;income&#39; ? &#39;Revenu ajouté avec succès.&#39; : &#39;Dépense ajoutée avec succès.&#39;);
        }
        state.currentMonth = payload.date.slice(0, 7);
        saveState();
        closeModal(&#39;txModal&#39;);
        renderAll();
      });

      // Delegate Edit / Delete Transactions &amp; Goals
      document.addEventListener(&#39;click&#39;, e =&gt; {
        const editBtn = e.target.closest(&#39;[data-edit-tx]&#39;);
        if (editBtn) {
          const tx = state.transactions.find(t =&gt; t.id === editBtn.dataset.editTx);
          if (tx) openTxModal(tx.type, tx);
          return;
        }
        const delBtn = e.target.closest(&#39;[data-del-tx]&#39;);
        if (delBtn) {
          const id = delBtn.dataset.delTx;
          openConfirm({
            title: &#39;Supprimer cette opération ?&#39;,
            message: &#39;Cette action retirera définitivement cette ligne de votre historique.&#39;,
            okText: &#39;Supprimer&#39;,
            onConfirm: () =&gt; {
              state.transactions = state.transactions.filter(t =&gt; t.id !== id);
              saveState();
              renderAll();
              showToast(&#39;Opération supprimée.&#39;, &#39;info&#39;);
            }
          });
          return;
        }
        const delGoalBtn = e.target.closest(&#39;[data-del-goal]&#39;);
        if (delGoalBtn) {
          const id = delGoalBtn.dataset.delGoal;
          openConfirm({
            title: &#39;Supprimer cet objectif ?&#39;,
            message: &#39;La progression associée à cet objectif sera effacée.&#39;,
            okText: &#39;Supprimer&#39;,
            onConfirm: () =&gt; {
              state.goals = state.goals.filter(g =&gt; g.id !== id);
              saveState();
              renderAll();
              showToast(&#39;Objectif supprimé.&#39;, &#39;info&#39;);
            }
          });
          return;
        }
        const contribBtn = e.target.closest(&#39;[data-contribute-goal]&#39;);
        if (contribBtn) {
          const g = state.goals.find(x =&gt; x.id === contribBtn.dataset.contributeGoal);
          if (!g) return;
          openConfirm({
            title: `Versement : ${g.name}`,
            message: &#39;Indiquez le montant à ajouter à votre épargne pour cet objectif.&#39;,
            okText: &#39;Ajouter&#39;,
            okClass: &#39;bg-brand-600 hover:bg-brand-700&#39;,
            showInput: true,
            onConfirm: val =&gt; {
              g.saved = Number(g.saved || 0) + val;
              saveState();
              renderAll();
              showToast(`+${formatMoney(val)} ajouté à « ${g.name} ».`);
            }
          });
        }
      });

      // Filters
      [&#39;expenseSearch&#39;, &#39;expenseCategoryFilter&#39;, &#39;expenseMethodFilter&#39;].forEach(id =&gt; {
        document.getElementById(id).addEventListener(&#39;input&#39;, () =&gt; renderExpenses());
        document.getElementById(id).addEventListener(&#39;change&#39;, () =&gt; renderExpenses());
      });

      // Budgets inline editing
      document.getElementById(&#39;budgetsGrid&#39;).addEventListener(&#39;change&#39;, e =&gt; {
        const input = e.target.closest(&#39;[data-budget-cat]&#39;);
        if (!input) return;
        const cat = input.dataset.budgetCat;
        state.budgets[cat] = Math.max(0, Number(input.value) || 0);
        saveState();
        renderAll();
        showToast(`Plafond mis à jour pour ${cat}.`);
      });

      // Salary simulator
      [&#39;simGross&#39;, &#39;simSocial&#39;, &#39;simTax&#39;, &#39;simBonus&#39;].forEach(id =&gt; {
        document.getElementById(id).addEventListener(&#39;input&#39;, updateSalarySimulator);
      });
      document.getElementById(&#39;applySimIncomeBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; {
        const net = updateSalarySimulator();
        if (net &lt;= 0) {
          showToast(&#39;Le salaire net estimé doit être supérieur à 0.&#39;, &#39;error&#39;);
          return;
        }
        state.transactions.push({
          id: &#39;t_sim_&#39; + Date.now(),
          type: &#39;income&#39;,
          title: &#39;Salaire net (simulateur)&#39;,
          amount: net,
          category: &#39;Salaire de base&#39;,
          method: &#39;Virement&#39;,
          date: `${state.currentMonth}-01`,
          status: &#39;Payé&#39;,
          recurring: true,
        });
        saveState();
        renderAll();
        showToast(`Salaire net de ${formatMoney(net)} enregistré.`);
      });

      // Goals modal
      document.getElementById(&#39;addGoalBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; {
        document.getElementById(&#39;goalForm&#39;).reset();
        const modal = document.getElementById(&#39;goalModal&#39;);
        modal.classList.remove(&#39;hidden&#39;);
        modal.classList.add(&#39;flex&#39;);
      });
      document.getElementById(&#39;goalForm&#39;).addEventListener(&#39;submit&#39;, e =&gt; {
        e.preventDefault();
        state.goals.push({
          id: &#39;g_&#39; + Date.now(),
          name: document.getElementById(&#39;goalName&#39;).value.trim(),
          target: Math.max(1, Number(document.getElementById(&#39;goalTarget&#39;).value) || 0),
          saved: Math.max(0, Number(document.getElementById(&#39;goalSaved&#39;).value) || 0),
          deadline: document.getElementById(&#39;goalDeadline&#39;).value,
        });
        saveState();
        closeModal(&#39;goalModal&#39;);
        renderAll();
        showToast(&#39;Objectif d\&#39;épargne créé.&#39;);
      });

      // Currency select
      document.getElementById(&#39;currencySelect&#39;).addEventListener(&#39;change&#39;, e =&gt; {
        state.currency = e.target.value;
        saveState();
        renderAll();
        showToast(`Devise changée en ${state.currency}.`);
      });

      // Exports &amp; Imports
      document.getElementById(&#39;exportCsvBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; {
        const headers = [&#39;Date&#39;, &#39;Type&#39;, &#39;Libellé&#39;, &#39;Catégorie&#39;, &#39;Moyen de paiement&#39;, &#39;Statut&#39;, &#39;Montant&#39;, &#39;Devise&#39;];
        const rows = state.transactions.map(t =&gt; [
          t.date,
          t.type === &#39;income&#39; ? &#39;Revenu&#39; : &#39;Dépense&#39;,
          `&quot;${String(t.title || &#39;&#39;).replace(/&quot;/g, &#39;&quot;&quot;&#39;)}&quot;`,
          `&quot;${String(t.category || &#39;&#39;).replace(/&quot;/g, &#39;&quot;&quot;&#39;)}&quot;`,
          t.method,
          t.status || &#39;Payé&#39;,
          t.type === &#39;income&#39; ? t.amount : -t.amount,
          state.currency
        ].join(&#39;,&#39;));
        const csv = &#39;\uFEFF&#39; + [headers.join(&#39;,&#39;), ...rows].join(&#39;\n&#39;);
        downloadFile(csv, `monbudget-${state.currentMonth}.csv`, &#39;text/csv;charset=utf-8;&#39;);
        showToast(&#39;Export CSV téléchargé.&#39;);
      });

      document.getElementById(&#39;exportJsonBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; {
        downloadFile(JSON.stringify(state, null, 2), `monbudget-sauvegarde-${state.currentMonth}.json`, &#39;application/json&#39;);
        showToast(&#39;Sauvegarde JSON téléchargée.&#39;);
      });

      function downloadFile(content, filename, mime) {
        const blob = new Blob([content], { type: mime });
        const url = URL.createObjectURL(blob);
        const a = document.createElement(&#39;a&#39;);
        a.href = url;
        a.download = filename;
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(() =&gt; URL.revokeObjectURL(url), 1000);
      }

      document.getElementById(&#39;importJsonInput&#39;).addEventListener(&#39;change&#39;, e =&gt; {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = ev =&gt; {
          try {
            const parsed = JSON.parse(ev.target.result);
            if (!parsed || !Array.isArray(parsed.transactions)) throw new Error(&#39;Format invalide&#39;);
            state = Object.assign(getDefaultState(), parsed);
            saveState();
            applyTheme();
            renderAll();
            showToast(&#39;Données importées avec succès.&#39;);
          } catch (err) {
            showToast(&#39;Fichier JSON invalide.&#39;, &#39;error&#39;);
          }
        };
        reader.readAsText(file);
        e.target.value = &#39;&#39;;
      });

      document.getElementById(&#39;printReportBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; window.print());

      document.getElementById(&#39;restoreDemoBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; {
        openConfirm({
          title: &#39;Recharger les données d\&#39;exemple ?&#39;,
          message: &#39;Cela remplacera vos données actuelles par un jeu d\&#39;exemple réaliste.&#39;,
          okText: &#39;Recharger&#39;,
          okClass: &#39;bg-brand-600 hover:bg-brand-700&#39;,
          onConfirm: () =&gt; {
            state = getDefaultState();
            saveState();
            applyTheme();
            renderAll();
            showToast(&#39;Données d\&#39;exemple rechargées.&#39;);
          }
        });
      });

      document.getElementById(&#39;resetAllBtn&#39;).addEventListener(&#39;click&#39;, () =&gt; {
        openConfirm({
          title: &#39;Tout effacer ?&#39;,
          message: &#39;Toutes vos opérations et objectifs seront supprimés de ce navigateur.&#39;,
          okText: &#39;Tout effacer&#39;,
          onConfirm: () =&gt; {
            state.transactions = [];
            state.goals = [];
            saveState();
            renderAll();
            showToast(&#39;Toutes les données ont été effacées.&#39;, &#39;info&#39;);
          }
        });
      });

      // ================= AUTH / LOCK SYSTEM =================
      const AUTH_STORAGE_KEY = &#39;monbudget_pro_auth_v1&#39;;
      let isUnlocked = false;
      let failedAttempts = 0;
      let lockoutUntil = 0;
      let lockoutTimerId = null;
      let inactivityTimerId = null;

      function loadAuth() {
        try {
          const raw = localStorage.getItem(AUTH_STORAGE_KEY);
          return raw ? JSON.parse(raw) : null;
        } catch (e) {
          return null;
        }
      }

      function saveAuth(authObj) {
        try {
          localStorage.setItem(AUTH_STORAGE_KEY, JSON.stringify(authObj));
        } catch (e) {}
      }

      function generateSalt() {
        if (window.crypto &amp;&amp; window.crypto.getRandomValues) {
          const arr = new Uint8Array(16);
          window.crypto.getRandomValues(arr);
          return Array.from(arr, b =&gt; b.toString(16).padStart(2, &#39;0&#39;)).join(&#39;&#39;);
        }
        return String(Date.now()) + &#39;_&#39; + Math.random().toString(16).slice(2);
      }

      async function hashPassword(password, salt) {
        const input = salt + &#39;:&#39; + password;
        if (window.crypto &amp;&amp; window.crypto.subtle) {
          const enc = new TextEncoder().encode(input);
          const buf = await window.crypto.subtle.digest(&#39;SHA-256&#39;, enc);
          return Array.from(new Uint8Array(buf), b =&gt; b.toString(16).padStart(2, &#39;0&#39;)).join(&#39;&#39;);
        }
        // Fallback non-crypto hash if SubtleCrypto is unavailable
        let h = 2166136261;
        for (let i = 0; i &lt; input.length; i++) {
          h ^= input.charCodeAt(i);
          h = Math.imul(h, 16777619);
        }
        return &#39;fb_&#39; + (h &gt;&gt;&gt; 0).toString(16);
      }

      function showAuthGate() {
        isUnlocked = false;
        if (inactivityTimerId) {
          clearTimeout(inactivityTimerId);
          inactivityTimerId = null;
        }
        const gate = document.getElementById(&#39;authGate&#39;);
        const shell = document.getElementById(&#39;appShell&#39;);
        const setupForm = document.getElementById(&#39;authSetupForm&#39;);
        const loginForm = document.getElementById(&#39;authLoginForm&#39;);
        const subtitle = document.getElementById(&#39;authSubtitle&#39;);
        const auth = loadAuth();

        gate.classList.remove(&#39;hidden&#39;);
        gate.classList.add(&#39;flex&#39;);
        shell.classList.add(&#39;opacity-0&#39;, &#39;pointer-events-none&#39;, &#39;select-none&#39;);

        if (!auth || !auth.hash) {
          subtitle.textContent = &#39;Configuration de votre accès privé&#39;;
          setupForm.classList.remove(&#39;hidden&#39;);
          loginForm.classList.add(&#39;hidden&#39;);
          document.getElementById(&#39;setupError&#39;).classList.add(&#39;hidden&#39;);
        } else {
          subtitle.textContent = &#39;Espace personnel verrouillé&#39;;
          setupForm.classList.add(&#39;hidden&#39;);
          loginForm.classList.remove(&#39;hidden&#39;);
          document.getElementById(&#39;loginUsernameDisplay&#39;).textContent = auth.username || &#39;Propriétaire&#39;;
          document.getElementById(&#39;loginPassword&#39;).value = &#39;&#39;;
          document.getElementById(&#39;loginError&#39;).classList.add(&#39;hidden&#39;);
          document.getElementById(&#39;autoLockSelect&#39;).value = String(auth.autoLockMinutes ?? 15);
          updateLockoutUI();
        }
        refreshIcons();
      }

      function hideAuthGate() {
        isUnlocked = true;
        const gate = document.getElementById(&#39;authGate&#39;);
        const shell = document.getElementById(&#39;appShell&#39;);
        gate.classList.add(&#39;hidden&#39;);
        gate.classList.remove(&#39;flex&#39;);
        shell.classList.remove(&#39;opacity-0&#39;, &#39;pointer-events-none&#39;, &#39;select-none&#39;);
        const auth = loadAuth();
        if (auth) {
          document.getElementById(&#39;autoLockSelect&#39;).value = String(auth.autoLockMinutes ?? 15);
        }
        resetInactivityTimer();
        checkDailyDigest(false);
        startDigestCountdown();
        renderAll();
      }

      function updateLockoutUI() {
        const submitBtn = document.getElementById(&#39;loginSubmitBtn&#39;);
        const errEl = document.getElementById(&#39;loginError&#39;);
        const remaining = Math.ceil((lockoutUntil - Date.now()) / 1000);
        if (remaining &gt; 0) {
          submitBtn.disabled = true;
          errEl.textContent = `Trop de tentatives. Réessayez dans ${remaining} seconde${remaining &gt; 1 ? &#39;s&#39; : &#39;&#39;}.`;
          errEl.classList.remove(&#39;hidden&#39;);
          if (!lockoutTimerId) {
            lockoutTimerId = setInterval(() =&gt; {
              const rem = Math.ceil((lockoutUntil - Date.now()) / 1000);
              if (rem &lt;= 0) {
                clearInterval(lockoutTimerId);
                lockoutTimerId = null;
                failedAttempts = 0;
                submitBtn.disabled = false;
                errEl.classList.add(&#39;hidden&#39;);
              } else {
                errEl.textContent = `Trop de tentatives. Réessayez dans ${rem} seconde${rem &gt; 1 ? &#39;s&#39; : &#39;&#39;}.`;
              }
            }, 1000);
          }
        } else {
          submitBtn.disabled = false;
        }
      }

      function resetInactivityTimer() {
        if (inactivityTimerId) clearTimeout(inactivityTimerId);
        if (!isUnlocked) return;
        const auth = loadAuth();
        const mins = auth &amp;&amp; typeof auth.autoLockMinutes === &#39;number&#39; ? auth.autoLockMinutes : 15;
        if (mins &lt;= 0) return;
        inactivityTimerId = setTimeout(() =&gt; {
          showAuthGate();
          showToast(&#39;Session verrouillée après inactivité.&#39;, &#39;info&#39;);
        }, mins * 60 * 1000);
      }

      [&#39;mousemove&#39;, &#39;keydown&#39;, &#39;click&#39;, &#39;touchstart&#39;, &#39;scroll&#39;].forEach(evt =&gt; {
        document.addEventListener(evt, resetInactivityTimer, { passive: true });
      });

      document.querySelectorAll(&#39;[data-toggle-pwd]&#39;).forEach(btn =&gt; {
        btn.addEventListener(&#39;click&#39;, () =&gt; {
          const inp = document.getElementById(btn.dataset.togglePwd);
          if (!inp) return;
          const isPwd = inp.type === &#39;password&#39;;
          inp.type = isPwd ? &#39;text&#39; : &#39;password&#39;;
          const icon = btn.querySelector(&#39;i&#39;);
          if (icon) icon.setAttribute(&#39;data-lucide&#39;, isPwd ? &#39;eye-off&#39; : &#39;eye&#39;);
          refreshIcons();
        });
      });

      document.getElementById(&#39;authSetupForm&#39;).addEventListener(&#39;submit&#39;, async e =&gt; {
        e.preventDefault();
        const username = document.getElementById(&#39;setupUsername&#39;).value.trim();
        const pwd = document.getElementById(&#39;setupPassword&#39;).value;
        const confirmPwd = document.getElementById(&#39;setupPasswordConfirm&#39;).value;
        const errEl = document.getElementById(&#39;setupError&#39;);

        if (!username) {
          errEl.textContent = &#39;Veuillez saisir un nom d\&#39;utilisateur.&#39;;
          errEl.classList.remove(&#39;hidden&#39;);
          return;
        }
        if (pwd.length &lt; 4) {
          errEl.textContent = &#39;Le mot de passe doit contenir au moins 4 caractères.&#39;;
          errEl.classList.remove(&#39;hidden&#39;);
          return;
        }
        if (pwd !== confirmPwd) {
          errEl.textContent = &#39;Les deux mots de passe ne correspondent pas.&#39;;
          errEl.classList.remove(&#39;hidden&#39;);
          return;
        }

        const salt = generateSalt();
        const hash = await hashPassword(pwd, salt);
        saveAuth({ username, salt, hash, autoLockMinutes: 15 });
        errEl.classList.add(&#39;hidden&#39;);
        hideAuthGate();
        showToast(&#39;Accès privé activé. Vous seul pouvez déverrouiller ce site.&#39;);
      });

      document.getElementById(&#39;authLoginForm&#39;).addEventListener(&#39;submit&#39;, async e =&gt; {
        e.preventDefault();
        if (Date.now() &lt; lockoutUntil) {
          updateLockoutUI();
          return;
        }
        const auth = loadAuth();
        if (!auth || !auth.hash) {
          showAuthGate();
          return;
        }
        const pwd = document.getElementById(&#39;loginPassword&#39;).value;
        const errEl = document.getElementById(&#39;loginError&#39;);
        const computed = await hashPassword(pwd, auth.salt || &#39;&#39;);
        if (computed === auth.hash) {
          failedAttempts = 0;
          errEl.classList.add(&#39;hidden&#39;);
          hideAuthGate();
          showToast(`Bienvenue, ${auth.username || &#39;Propriétaire&#39;} !`);
        } else {
          failedAttempts += 1;
          document.getElementById(&#39;loginPassword&#39;).value = &#39;&#39;;
          if (failedAttempts &gt;= 5) {
            lockoutUntil = Date.now() + 30 * 1000;
            updateLockoutUI();
          } else {
            const left = 5 - failedAttempts;
            errEl.textContent = `Mot de passe incorrect (${left} essai${left &gt; 1 ? &#39;s&#39; : &#39;&#39;} restant${left &gt; 1 ? &#39;s&#39; : &#39;&#39;}).`;
            errEl.classList.remove(&#39;hidden&#39;);
          }
        }
      });

      [&#39;sidebarLockBtn&#39;, &#39;mobileLockBtn&#39;, &#39;settingsLockNowBtn&#39;].forEach(id =&gt; {
        const el = document.getElementById(id);
        if (el) el.addEventListener(&#39;click&#39;, () =&gt; {
          showAuthGate();
          showToast(&#39;Session verrouillée.&#39;, &#39;info&#39;);
        });
      });

      document.getElementById(&#39;autoLockSelect&#39;).addEventListener(&#39;change&#39;, e =&gt; {
        const auth = loadAuth();
        if (!auth) return;
        auth.autoLockMinutes = Number(e.target.value) || 0;
        saveAuth(auth);
        resetInactivityTimer();
        showToast(auth.autoLockMinutes &gt; 0
          ? `Verrouillage automatique réglé sur ${auth.autoLockMinutes} min.`
          : &#39;Verrouillage automatique désactivé.&#39;);
      });

      document.getElementById(&#39;changePasswordForm&#39;).addEventListener(&#39;submit&#39;, async e =&gt; {
        e.preventDefault();
        const auth = loadAuth();
        if (!auth) return;
        const cur = document.getElementById(&#39;curPwdInput&#39;).value;
        const next = document.getElementById(&#39;newPwdInput&#39;).value;
        const conf = document.getElementById(&#39;newPwdConfirmInput&#39;).value;

        const curHash = await hashPassword(cur, auth.salt || &#39;&#39;);
        if (curHash !== auth.hash) {
          showToast(&#39;Mot de passe actuel incorrect.&#39;, &#39;error&#39;);
          return;
        }
        if (next.length &lt; 4) {
          showToast(&#39;Le nouveau mot de passe doit avoir au moins 4 caractères.&#39;, &#39;error&#39;);
          return;
        }
        if (next !== conf) {
          showToast(&#39;La confirmation ne correspond pas.&#39;, &#39;error&#39;);
          return;
        }
        const newSalt = generateSalt();
        auth.salt = newSalt;
        auth.hash = await hashPassword(next, newSalt);
        saveAuth(auth);
        e.target.reset();
        showToast(&#39;Mot de passe mis à jour avec succès.&#39;);
      });

      // Init
      applyTheme();
      showAuthGate();
    })();
  &lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;
