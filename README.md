# maulana
Elbow reducer
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DokumenKu — Manajemen & Editor Dokumen (Hijau Metalik)</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Plus Jakarta Sans & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Plus Jakarta Sans', 'Inter', 'sans-serif'],
                    },
                    colors: {
                        emeraldMetal: {
                            950: '#05130e',
                            900: '#061812',
                            850: '#091e17',
                            800: '#0d2b20',
                            750: '#0f2d23',
                            500: '#10b981',
                            400: '#34d399',
                            300: '#6ee7b7',
                            200: '#a7f3d0',
                            50: '#f0fdf4',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background: linear-gradient(135deg, #061812 0%, #0d2b20 50%, #05130e 100%);
            background-attachment: fixed;
            color: #f0fdf4;
        }
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: rgba(5, 19, 14, 0.5); }
        ::-webkit-scrollbar-thumb { background: linear-gradient(180deg, #10b981, #065f46); border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: linear-gradient(180deg, #6ee7b7, #10b981); }
        .metal-surface {
            background: rgba(15, 45, 35, 0.85);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border: 1px solid rgba(110, 231, 183, 0.22);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4), inset 0 1px 0 rgba(167, 243, 208, 0.12);
        }
        .metal-card {
            background: linear-gradient(145deg, rgba(15, 45, 35, 0.88), rgba(9, 30, 23, 0.92));
            border: 1px solid rgba(110, 231, 183, 0.2);
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.35), inset 0 1px 0 rgba(167, 243, 208, 0.1);
            transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .metal-card:hover {
            border-color: rgba(52, 211, 153, 0.55);
            box-shadow: 0 8px 30px rgba(16, 185, 129, 0.22), inset 0 1px 0 rgba(110, 231, 183, 0.35);
            transform: translateY(-2px);
        }
        .btn-metallic {
            background: linear-gradient(135deg, #059669 0%, #10b981 50%, #34d399 100%);
            background-size: 200% auto;
            color: #05130e;
            font-weight: 700;
            box-shadow: 0 4px 16px rgba(16, 185, 129, 0.35), inset 0 1px 1px rgba(255, 255, 255, 0.45);
            transition: all 0.25s ease;
        }
        .btn-metallic:hover {
            background-position: right center;
            box-shadow: 0 6px 24px rgba(52, 211, 153, 0.5), inset 0 1px 1px rgba(255, 255, 255, 0.6);
            transform: translateY(-1px);
        }
        .btn-metallic:active { transform: translateY(0); }
        .toolbar-btn { color: #a7f3d0; border: 1px solid transparent; transition: all 0.15s ease; }
        .toolbar-btn:hover {
            background: linear-gradient(135deg, rgba(16, 185, 129, 0.22), rgba(110, 231, 183, 0.1));
            border-color: rgba(110, 231, 183, 0.35);
            color: #f0fdf4;
            box-shadow: 0 0 10px rgba(52, 211, 153, 0.2);
        }
        .editor-paper {
            background: #091e17;
            border: 1px solid rgba(110, 231, 183, 0.22);
            box-shadow: 0 12px 40px rgba(0, 0, 0, 0.55), inset 0 1px 0 rgba(167, 243, 208, 0.08);
        }
        #editor-content:empty::before { content: attr(data-placeholder); color: rgba(167, 243, 208, 0.35); pointer-events: none; }
        #editor-content:focus { outline: none; }
        #editor-content h1 { font-size: 1.85rem; font-weight: 700; margin-bottom: 0.75rem; color: #f0fdf4; }
        #editor-content h2 { font-size: 1.35rem; font-weight: 600; margin-top: 1.25rem; margin-bottom: 0.5rem; color: #6ee7b7; }
        #editor-content p { margin-bottom: 0.75rem; line-height: 1.75; color: #e2f9ed; }
        #editor-content ul { list-style-type: disc; padding-left: 1.5rem; margin-bottom: 0.75rem; color: #e2f9ed; }
        #editor-content ol { list-style-type: decimal; padding-left: 1.5rem; margin-bottom: 0.75rem; color: #e2f9ed; }
        #editor-content li { margin-bottom: 0.3rem; line-height: 1.65; }
        #editor-content blockquote {
            border-left: 3px solid #34d399;
            padding-left: 1rem;
            color: #a7f3d0;
            font-style: italic;
            margin: 1rem 0;
            background: rgba(16, 185, 129, 0.06);
            padding-top: 0.5rem;
            padding-bottom: 0.5rem;
            border-radius: 0 0.5rem 0.5rem 0;
        }
        .fade-in { animation: fadeIn 0.25s ease-out; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }
        @media print {
            body { background: #ffffff !important; color: #000000 !important; }
            #sidebar, #dashboard-view, #editor-header, #editor-toolbar, #editor-footer, #toast, #custom-modal { display: none !important; }
            #editor-view, #editor-scroll-area, .editor-paper {
                display: block !important; background: #ffffff !important; border: none !important; box-shadow: none !important; padding: 0 !important; margin: 0 !important; overflow: visible !important;
            }
            #editor-title { color: #000000 !important; }
            #editor-content, #editor-content * { color: #111827 !important; }
        }
    </style>
</head>
<body class="font-sans antialiased overflow-hidden selection:bg-emerald-500/30 selection:text-emerald-100">
    <div id="app" class="flex h-screen w-full relative">
        <div id="sidebar-overlay" class="fixed inset-0 bg-black/60 backdrop-blur-xs z-30 hidden lg:hidden transition-opacity" onclick="toggleSidebar(false)"></div>

        <!-- SIDEBAR -->
        <aside id="sidebar" class="fixed lg:static inset-y-0 left-0 z-40 w-64 metal-surface flex flex-col transform -translate-x-full lg:translate-x-0 transition-transform duration-200 ease-in-out border-r border-emerald-300/20">
            <div class="h-16 px-5 flex items-center justify-between border-b border-emerald-300/15">
                <div class="flex items-center gap-2.5 cursor-pointer group" onclick="switchView('all')">
                    <div class="w-9 h-9 rounded-xl btn-metallic flex items-center justify-center shrink-0">
                        <i data-lucide="file-text" class="w-5 h-5 text-emeraldMetal-950"></i>
                    </div>
                    <div class="leading-tight">
                        <span class="font-extrabold text-base tracking-tight text-emerald-50 group-hover:text-emerald-300 transition-colors block">DokumenKu</span>
                        <span class="text-[10px] font-medium text-emerald-300/70 tracking-wider uppercase block">Hijau Metalik</span>
                    </div>
                </div>
                <button class="lg:hidden p-1.5 rounded-lg text-emerald-200 hover:bg-emerald-500/20" onclick="toggleSidebar(false)">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div class="p-4 space-y-2.5">
                <button onclick="createNewDocument()" class="w-full py-2.5 px-4 btn-metallic rounded-xl flex items-center justify-center gap-2 text-sm">
                    <i data-lucide="plus" class="w-5 h-5 stroke-[2.5]"></i>
                    <span>Dokumen Baru</span>
                </button>
                <button onclick="openUploadModal()" class="w-full py-2.5 px-4 metal-card hover:bg-emerald-500/15 text-emerald-200 hover:text-emerald-50 rounded-xl flex items-center justify-center gap-2 text-sm font-semibold border border-emerald-400/30 transition-all">
                    <i data-lucide="upload-cloud" class="w-4 h-4 text-emerald-400"></i>
                    <span>Unggah File</span>
                </button>
            </div>
            <nav class="flex-1 px-3 space-y-1 overflow-y-auto">
                <div class="px-3 py-2 text-[11px] font-semibold text-emerald-300/60 uppercase tracking-widest">Menu Utama</div>
                <button data-nav="all" onclick="switchView('all')" class="nav-item w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-sm font-medium transition-all">
                    <div class="flex items-center gap-3"><i data-lucide="files" class="w-4 h-4"></i><span>Semua Dokumen</span></div>
                    <span id="count-all" class="text-xs px-2 py-0.5 rounded-full bg-emerald-950/70 border border-emerald-400/20 text-emerald-200">0</span>
                </button>
                <button data-nav="recent" onclick="switchView('recent')" class="nav-item w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-sm font-medium transition-all">
                    <div class="flex items-center gap-3"><i data-lucide="clock" class="w-4 h-4"></i><span>Terbaru</span></div>
                </button>
                <button data-nav="favorites" onclick="switchView('favorites')" class="nav-item w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-sm font-medium transition-all">
                    <div class="flex items-center gap-3"><i data-lucide="star" class="w-4 h-4"></i><span>Favorit</span></div>
                    <span id="count-favorites" class="text-xs px-2 py-0.5 rounded-full bg-emerald-950/70 border border-emerald-400/20 text-emerald-200">0</span>
                </button>
                <button data-nav="folders" onclick="switchView('folders')" class="nav-item w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-sm font-medium transition-all">
                    <div class="flex items-center gap-3"><i data-lucide="folder" class="w-4 h-4"></i><span>Kategori / Folder</span></div>
                </button>
                <div class="pt-4 mt-4 border-t border-emerald-300/15">
                    <button data-nav="trash" onclick="switchView('trash')" class="nav-item w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-sm font-medium transition-all">
                        <div class="flex items-center gap-3"><i data-lucide="trash-2" class="w-4 h-4"></i><span>Sampah</span></div>
                        <span id="count-trash" class="text-xs px-2 py-0.5 rounded-full bg-emerald-950/70 border border-emerald-400/20 text-emerald-200">0</span>
                    </button>
                </div>
            </nav>
            <div class="p-4 border-t border-emerald-300/15 bg-emeraldMetal-950/50">
                <div class="flex items-center gap-2 text-xs text-emerald-200 mb-2">
                    <i data-lucide="hard-drive" class="w-3.5 h-3.5 text-emerald-400"></i>
                    <span class="font-semibold text-emerald-50">Penyimpanan Browser</span>
                </div>
                <div class="w-full bg-emeraldMetal-950 rounded-full h-1.5 overflow-hidden border border-emerald-500/20">
                    <div id="storage-bar" class="bg-gradient-to-r from-emerald-500 to-emerald-300 h-1.5 rounded-full transition-all duration-300" style="width: 12%"></div>
                </div>
                <p id="storage-text" class="text-[11px] text-emerald-200/60 mt-1.5">Tersimpan otomatis di localStorage</p>
            </div>
        </aside>

        <!-- MAIN -->
        <main class="flex-1 flex flex-col min-w-0 h-full overflow-hidden">
            <!-- DASHBOARD -->
            <div id="dashboard-view" class="flex-1 flex flex-col h-full overflow-hidden">
                <header class="h-16 metal-surface border-b border-emerald-300/20 px-4 lg:px-8 flex items-center justify-between gap-4 shrink-0">
                    <div class="flex items-center gap-3 flex-1 max-w-xl">
                        <button class="lg:hidden p-2 rounded-xl text-emerald-200 hover:bg-emerald-500/20" onclick="toggleSidebar(true)">
                            <i data-lucide="menu" class="w-5 h-5"></i>
                        </button>
                        <div class="relative flex-1">
                            <i data-lucide="search" class="w-4 h-4 text-emerald-300/70 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                            <input id="search-input" type="text" placeholder="Cari judul atau isi dokumen..." class="w-full pl-10 pr-9 py-2 bg-emeraldMetal-950/70 border border-emerald-400/25 focus:border-emerald-300 focus:ring-2 focus:ring-emerald-400/20 rounded-xl text-sm text-emerald-50 placeholder-emerald-200/40 transition-all outline-none" oninput="handleSearch(this.value)">
                            <button id="clear-search-btn" onclick="clearSearch()" class="hidden absolute right-3 top-1/2 -translate-y-1/2 text-emerald-300/70 hover:text-emerald-100">
                                <i data-lucide="x" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </div>
                    <div class="flex items-center gap-2">
                        <button onclick="openUploadModal()" class="hidden sm:flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-semibold metal-card text-emerald-200 hover:text-emerald-50 border border-emerald-400/30 transition-all">
                            <i data-lucide="upload" class="w-3.5 h-3.5 text-emerald-400"></i>
                            <span>Unggah File</span>
                        </button>
                        <div class="flex items-center bg-emeraldMetal-950/70 p-1 rounded-xl border border-emerald-400/20">
                            <button id="btn-view-grid" onclick="setLayout('grid')" title="Tampilan Grid" class="p-1.5 rounded-lg transition-all text-emerald-200/70">
                                <i data-lucide="layout-grid" class="w-4 h-4"></i>
                            </button>
                            <button id="btn-view-list" onclick="setLayout('list')" title="Tampilan Daftar" class="p-1.5 rounded-lg transition-all text-emerald-200/70">
                                <i data-lucide="list" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </div>
                </header>
                <div class="flex-1 overflow-y-auto p-4 lg:p-8">
                    <div class="max-w-6xl mx-auto">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
                            <div>
                                <h1 id="view-title" class="text-2xl lg:text-3xl font-bold text-emerald-50 tracking-tight">Semua Dokumen</h1>
                                <p id="view-subtitle" class="text-sm text-emerald-200/75 mt-1">Kelola, edit, dan atur semua catatan Anda dalam nuansa hijau metalik.</p>
                            </div>
                            <div id="trash-actions" class="hidden">
                                <button onclick="confirmEmptyTrash()" class="px-4 py-2 bg-red-500/15 hover:bg-red-500/25 text-red-300 border border-red-400/30 rounded-xl text-sm font-medium flex items-center gap-2 transition-colors">
                                    <i data-lucide="trash-2" class="w-4 h-4"></i>
                                    Kosongkan Sampah
                                </button>
                            </div>
                        </div>
                        <div id="folder-pills" class="hidden flex-wrap gap-2 mb-6"></div>
                        <div id="documents-container" class="fade-in"></div>
                        <div id="empty-state" class="hidden py-20 text-center">
                            <div class="w-16 h-16 metal-card rounded-2xl flex items-center justify-center mx-auto mb-4 text-emerald-400">
                                <i data-lucide="file-question" class="w-8 h-8"></i>
                            </div>
                            <h3 id="empty-title" class="text-lg font-semibold text-emerald-50">Belum ada dokumen</h3>
                            <p id="empty-desc" class="text-sm text-emerald-200/70 mt-1 max-w-sm mx-auto">Mulai buat dokumen baru untuk mencatat ide, laporan, atau panduan Anda.</p>
                            <button id="empty-cta" onclick="createNewDocument()" class="mt-5 px-5 py-2.5 btn-metallic text-sm rounded-xl inline-flex items-center gap-2">
                                <i data-lucide="plus" class="w-4 h-4 stroke-[2.5]"></i>
                                Buat Dokumen Baru
                            </button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- EDITOR -->
            <div id="editor-view" class="hidden flex-1 flex flex-col h-full overflow-hidden fade-in">
                <header id="editor-header" class="h-16 px-4 lg:px-6 metal-surface border-b border-emerald-300/20 flex items-center justify-between gap-3 shrink-0">
                    <div class="flex items-center gap-3 min-w-0 flex-1">
                        <button onclick="closeEditor()" class="p-2 -ml-2 rounded-xl text-emerald-200 hover:bg-emerald-500/20 hover:text-emerald-50 flex items-center gap-1.5 text-sm font-medium transition-colors shrink-0">
                            <i data-lucide="arrow-left" class="w-4 h-4"></i>
                            <span class="hidden sm:inline">Kembali</span>
                        </button>
                        <div class="h-5 w-px bg-emerald-300/20 hidden sm:block"></div>
                        <select id="editor-folder-select" onchange="updateDocFolder(this.value)" class="hidden sm:block text-xs font-medium bg-emeraldMetal-950/80 hover:bg-emeraldMetal-900 text-emerald-200 border border-emerald-400/25 px-3 py-1.5 rounded-lg outline-none cursor-pointer transition-colors">
                            <option value="Umum">📁 Umum</option>
                            <option value="Pekerjaan">📁 Pekerjaan</option>
                            <option value="Proyek">📁 Proyek</option>
                            <option value="Panduan">📁 Panduan</option>
                        </select>
                        <div id="save-status" class="flex items-center gap-1.5 text-xs text-emerald-200/80 truncate">
                            <i data-lucide="check-circle-2" class="w-3.5 h-3.5 text-emerald-400 shrink-0"></i>
                            <span class="truncate">Tersimpan</span>
                        </div>
                    </div>
                    <div class="flex items-center gap-2 shrink-0">
                        <button id="editor-fav-btn" onclick="toggleFavoriteCurrent()" title="Tandai Favorit" class="p-2 rounded-xl text-emerald-300/60 hover:text-amber-400 hover:bg-amber-400/10 transition-colors">
                            <i data-lucide="star" class="w-5 h-5"></i>
                        </button>
                        <button onclick="openGithubModal()" title="Bagikan ke GitHub" class="px-3 py-2 rounded-xl metal-card text-emerald-200 hover:text-emerald-50 border border-emerald-400/30 flex items-center gap-1.5 text-sm font-semibold transition-all">
                            <i data-lucide="github" class="w-4 h-4 text-emerald-400"></i>
                            <span class="hidden md:inline">GitHub</span>
                        </button>
                        <button onclick="printDocument()" title="Cetak Dokumen" class="p-2 rounded-xl text-emerald-200 hover:bg-emerald-500/20 hover:text-emerald-50 transition-colors">
                            <i data-lucide="printer" class="w-5 h-5"></i>
                        </button>
                        <div class="relative">
                            <button onclick="toggleExportMenu(event)" class="px-3.5 py-2 btn-metallic text-sm rounded-xl flex items-center gap-2">
                                <i data-lucide="download" class="w-4 h-4 stroke-[2.5]"></i>
                                <span class="hidden sm:inline">Ekspor</span>
                                <i data-lucide="chevron-down" class="w-3.5 h-3.5"></i>
                            </button>
                            <div id="export-dropdown" class="hidden absolute right-0 top-12 w-52 metal-surface rounded-xl py-1.5 z-30 fade-in">
                                <button onclick="exportDocument('md')" class="w-full px-3.5 py-2 text-left text-sm text-emerald-50 hover:bg-emerald-500/20 flex items-center gap-2">
                                    <i data-lucide="file-type" class="w-4 h-4 text-emerald-400"></i> Unduh .MD (Markdown)
                                </button>
                                <button onclick="exportDocument('html')" class="w-full px-3.5 py-2 text-left text-sm text-emerald-50 hover:bg-emerald-500/20 flex items-center gap-2">
                                    <i data-lucide="file-code" class="w-4 h-4 text-emerald-400"></i> Unduh .HTML
                                </button>
                                <button onclick="exportDocument('txt')" class="w-full px-3.5 py-2 text-left text-sm text-emerald-50 hover:bg-emerald-500/20 flex items-center gap-2">
                                    <i data-lucide="file-text" class="w-4 h-4 text-emerald-400"></i> Unduh .TXT
                                </button>
                                <div class="my-1 border-t border-emerald-300/15"></div>
                                <button onclick="copyAsMarkdown(); document.getElementById('export-dropdown').classList.add('hidden');" class="w-full px-3.5 py-2 text-left text-sm text-emerald-200 hover:bg-emerald-500/20 flex items-center gap-2">
                                    <i data-lucide="copy" class="w-4 h-4 text-emerald-400"></i> Salin Markdown
                                </button>
                            </div>
                        </div>
                    </div>
                </header>
                <div id="editor-toolbar" class="px-4 lg:px-6 py-2 bg-emeraldMetal-900/90 border-b border-emerald-300/20 flex items-center gap-1 overflow-x-auto shrink-0">
                    <div class="flex items-center gap-0.5 pr-2 border-r border-emerald-300/20">
                        <button onclick="formatDoc('undo')" title="Urungkan (Ctrl+Z)" class="toolbar-btn p-2 rounded-lg"><i data-lucide="undo-2" class="w-4 h-4"></i></button>
                        <button onclick="formatDoc('redo')" title="Ulangi (Ctrl+Y)" class="toolbar-btn p-2 rounded-lg"><i data-lucide="redo-2" class="w-4 h-4"></i></button>
                    </div>
                    <div class="flex items-center gap-0.5 px-2 border-r border-emerald-300/20">
                        <button onclick="formatDoc('bold')" title="Tebal (Ctrl+B)" class="toolbar-btn p-2 rounded-lg"><i data-lucide="bold" class="w-4 h-4"></i></button>
                        <button onclick="formatDoc('italic')" title="Miring (Ctrl+I)" class="toolbar-btn p-2 rounded-lg"><i data-lucide="italic" class="w-4 h-4"></i></button>
                        <button onclick="formatDoc('underline')" title="Garis Bawah (Ctrl+U)" class="toolbar-btn p-2 rounded-lg"><i data-lucide="underline" class="w-4 h-4"></i></button>
                    </div>
                    <div class="flex items-center gap-0.5 px-2 border-r border-emerald-300/20">
                        <button onclick="formatDoc('formatBlock', 'H1')" title="Judul Besar" class="toolbar-btn px-2.5 py-1.5 rounded-lg text-xs font-bold">H1</button>
                        <button onclick="formatDoc('formatBlock', 'H2')" title="Sub Judul" class="toolbar-btn px-2.5 py-1.5 rounded-lg text-xs font-bold">H2</button>
                        <button onclick="formatDoc('formatBlock', 'P')" title="Paragraf Normal" class="toolbar-btn px-2.5 py-1.5 rounded-lg text-xs font-medium">P</button>
                        <button onclick="formatDoc('formatBlock', 'BLOCKQUOTE')" title="Kutipan" class="toolbar-btn p-2 rounded-lg"><i data-lucide="quote" class="w-4 h-4"></i></button>
                    </div>
                    <div class="flex items-center gap-0.5 px-2 border-r border-emerald-300/20">
                        <button onclick="formatDoc('insertUnorderedList')" title="Daftar Berpoin" class="toolbar-btn p-2 rounded-lg"><i data-lucide="list" class="w-4 h-4"></i></button>
                        <button onclick="formatDoc('insertOrderedList')" title="Daftar Bernomor" class="toolbar-btn p-2 rounded-lg"><i data-lucide="list-ordered" class="w-4 h-4"></i></button>
                    </div>
                    <div class="flex items-center gap-0.5 px-2">
                        <button onclick="formatDoc('justifyLeft')" title="Rata Kiri" class="toolbar-btn p-2 rounded-lg"><i data-lucide="align-left" class="w-4 h-4"></i></button>
                        <button onclick="formatDoc('justifyCenter')" title="Rata Tengah" class="toolbar-btn p-2 rounded-lg"><i data-lucide="align-center" class="w-4 h-4"></i></button>
                        <button onclick="formatDoc('justifyRight')" title="Rata Kanan" class="toolbar-btn p-2 rounded-lg"><i data-lucide="align-right" class="w-4 h-4"></i></button>
                        <div class="h-4 w-px bg-emerald-300/20 mx-1"></div>
                        <button onclick="formatDoc('removeFormat')" title="Hapus Format" class="toolbar-btn p-2 rounded-lg text-emerald-200/80 hover:text-emerald-50"><i data-lucide="remove-formatting" class="w-4 h-4"></i></button>
                    </div>
                </div>
                <div id="editor-scroll-area" class="flex-1 overflow-y-auto p-4 sm:p-8 lg:p-12">
                    <div class="max-w-3xl mx-auto editor-paper rounded-2xl min-h-[72vh] p-6 sm:p-12 lg:p-14">
                        <input id="editor-title" type="text" placeholder="Judul Dokumen Tanpa Nama" class="w-full text-2xl sm:text-4xl font-bold text-emerald-50 placeholder-emerald-200/30 border-none outline-none bg-transparent mb-5 tracking-tight" oninput="triggerAutoSave()">
                        <div class="flex flex-wrap items-center gap-2.5 text-xs text-emerald-300/70 mb-8 pb-5 border-b border-emerald-300/15">
                            <span id="editor-meta-date">Diperbarui hari ini</span>
                            <span>•</span>
                            <span id="editor-meta-folder" class="px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-300 border border-emerald-400/20">Umum</span>
                            <span id="editor-meta-upload" class="hidden items-center gap-1.5 px-2 py-0.5 rounded bg-emerald-950/80 text-emerald-200 border border-emerald-400/25">
                                <i data-lucide="paperclip" class="w-3 h-3 text-emerald-400"></i>
                                <span id="editor-meta-upload-text"></span>
                            </span>
                        </div>
                        <div id="editor-content" contenteditable="true" data-placeholder="Mulai mengetik isi dokumen Anda di sini..." class="text-base sm:text-[17px] min-h-[380px]" oninput="triggerAutoSave()"></div>
                    </div>
                </div>
                <footer id="editor-footer" class="h-10 px-4 lg:px-6 metal-surface border-t border-emerald-300/20 flex items-center justify-between text-xs text-emerald-200/80 shrink-0">
                    <div class="flex items-center gap-4">
                        <span id="word-count" class="font-medium text-emerald-300">0 kata</span>
                        <span class="text-emerald-300/30">|</span>
                        <span id="char-count">0 karakter</span>
                    </div>
                    <div class="hidden sm:flex items-center gap-1.5 text-emerald-200/60">
                        <i data-lucide="sparkles" class="w-3.5 h-3.5 text-emerald-400"></i>
                        <span>Tema Hijau Metalik</span>
                    </div>
                </footer>
            </div>
        </main>
    </div>

    <!-- Modal Konfirmasi -->
    <div id="custom-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/65 backdrop-blur-xs">
        <div class="metal-surface rounded-2xl max-w-md w-full p-6 fade-in">
            <div class="flex items-start gap-4">
                <div class="w-10 h-10 rounded-full bg-red-500/20 border border-red-400/30 text-red-400 flex items-center justify-center shrink-0">
                    <i data-lucide="alert-triangle" class="w-5 h-5"></i>
                </div>
                <div class="flex-1">
                    <h3 id="modal-title" class="text-lg font-semibold text-emerald-50">Konfirmasi</h3>
                    <p id="modal-message" class="text-sm text-emerald-200/80 mt-1">Apakah Anda yakin?</p>
                </div>
            </div>
            <div class="flex items-center justify-end gap-2 mt-6">
                <button onclick="closeModal()" class="px-4 py-2 text-sm font-medium text-emerald-200 hover:bg-emerald-500/15 rounded-xl transition-colors">Batal</button>
                <button id="modal-confirm-btn" class="px-4 py-2 text-sm font-medium bg-red-600 hover:bg-red-500 text-white rounded-xl transition-colors shadow-lg shadow-red-600/25">Ya, Lanjutkan</button>
            </div>
        </div>
    </div>

    <!-- Modal Unggah File -->
    <div id="upload-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/70 backdrop-blur-xs">
        <div class="metal-surface rounded-2xl max-w-lg w-full p-6 fade-in relative">
            <button onclick="closeUploadModal()" class="absolute top-4 right-4 p-1.5 rounded-lg text-emerald-200/70 hover:text-emerald-50 hover:bg-emerald-500/20 transition-colors">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
            <div class="flex items-center gap-3 mb-4">
                <div class="w-10 h-10 rounded-xl btn-metallic flex items-center justify-center shrink-0">
                    <i data-lucide="upload-cloud" class="w-5 h-5 text-emeraldMetal-950"></i>
                </div>
                <div>
                    <h3 class="text-lg font-bold text-emerald-50">Unggah File Dokumen</h3>
                    <p class="text-xs text-emerald-200/75">Otomatis dijadikan dokumen baru & disimpan di localStorage.</p>
                </div>
            </div>
            <div id="drop-zone" onclick="document.getElementById('file-upload-input').click()" class="border-2 border-dashed border-emerald-400/40 hover:border-emerald-300 bg-emeraldMetal-950/60 hover:bg-emerald-500/10 rounded-2xl p-8 text-center cursor-pointer transition-all duration-200">
                <input id="file-upload-input" type="file" class="hidden" accept=".txt,.md,.html,.htm,.csv,.json,.pdf,.doc,.docx" onchange="handleFileSelect(event)">
                <div class="w-14 h-14 rounded-2xl bg-emerald-500/15 border border-emerald-400/30 text-emerald-300 flex items-center justify-center mx-auto mb-3">
                    <i data-lucide="file-up" class="w-7 h-7"></i>
                </div>
                <p class="text-sm font-semibold text-emerald-50">Klik untuk memilih file atau seret & lepas di sini</p>
                <p class="text-xs text-emerald-200/65 mt-1.5">
                    Teks otomatis dimuat: <span class="text-emerald-300 font-medium">.txt, .md, .html, .htm, .csv, .json</span><br>
                    Lampiran metadata: <span class="text-emerald-300 font-medium">.pdf, .doc, .docx</span>
                </p>
            </div>
            <div class="flex items-center justify-between mt-5 pt-4 border-t border-emerald-300/15 text-xs text-emerald-200/70">
                <span>Maksimal disarankan 2 MB untuk penyimpanan lokal.</span>
                <button onclick="closeUploadModal()" class="px-4 py-1.5 rounded-lg hover:bg-emerald-500/15 text-emerald-200 font-medium transition-colors">Tutup</button>
            </div>
        </div>
    </div>

    <!-- Modal Bagikan ke GitHub -->
    <div id="github-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/70 backdrop-blur-xs">
        <div class="metal-surface rounded-2xl max-w-2xl w-full p-6 fade-in relative max-h-[90vh] flex flex-col">
            <button onclick="closeGithubModal()" class="absolute top-4 right-4 p-1.5 rounded-lg text-emerald-200/70 hover:text-emerald-50 hover:bg-emerald-500/20 transition-colors">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
            <div class="flex items-center gap-3 mb-5 pr-8">
                <div class="w-11 h-11 rounded-xl btn-metallic flex items-center justify-center shrink-0">
                    <i data-lucide="github" class="w-6 h-6 text-emeraldMetal-950"></i>
                </div>
                <div>
                    <h3 class="text-lg font-bold text-emerald-50">Bagikan ke GitHub</h3>
                    <p class="text-xs text-emerald-200/75">Ekspor ke Markdown (.md), salin ke Gist, atau hosting aplikasi di GitHub Pages.</p>
                </div>
            </div>
            <div class="flex items-center gap-2 p-1 bg-emeraldMetal-950/75 rounded-xl border border-emerald-400/20 mb-5 shrink-0">
                <button id="gh-tab-btn-doc" onclick="switchGithubTab('doc')" class="flex-1 py-2 px-3 rounded-lg text-xs sm:text-sm font-semibold transition-all flex items-center justify-center gap-2 btn-metallic">
                    <i data-lucide="file-code-2" class="w-4 h-4"></i>
                    <span>Bagikan Dokumen</span>
                </button>
                <button id="gh-tab-btn-pages" onclick="switchGithubTab('pages')" class="flex-1 py-2 px-3 rounded-lg text-xs sm:text-sm font-semibold transition-all flex items-center justify-center gap-2 text-emerald-200/80 hover:text-emerald-50 hover:bg-emerald-500/15">
                    <i data-lucide="globe" class="w-4 h-4"></i>
                    <span>Hosting Aplikasi (GitHub Pages)</span>
                </button>
            </div>
            <div class="overflow-y-auto pr-1 space-y-4 flex-1">
                <div id="gh-tab-content-doc" class="space-y-4 fade-in">
                    <div class="metal-card rounded-xl p-4">
                        <div class="flex items-center justify-between gap-2 mb-2">
                            <span class="text-xs font-semibold uppercase tracking-wider text-emerald-300">Dokumen Terpilih</span>
                            <span class="text-[11px] px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-300 border border-emerald-400/25">Format Markdown (.md)</span>
                        </div>
                        <p id="gh-doc-title" class="text-sm font-bold text-emerald-50 truncate mb-3">-</p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                            <button onclick="downloadCurrentAsMarkdown()" class="py-2.5 px-4 btn-metallic rounded-xl flex items-center justify-center gap-2 text-sm">
                                <i data-lucide="download" class="w-4 h-4 stroke-[2.5]"></i>
                                <span>Unduh File .MD</span>
                            </button>
                            <button onclick="copyAsMarkdown()" class="py-2.5 px-4 bg-emeraldMetal-950/80 hover:bg-emerald-500/20 text-emerald-100 border border-emerald-400/35 rounded-xl flex items-center justify-center gap-2 text-sm font-semibold transition-all">
                                <i data-lucide="copy" class="w-4 h-4 text-emerald-400"></i>
                                <span>Salin sebagai Markdown</span>
                            </button>
                        </div>
                    </div>
                    <div>
                        <h4 class="text-xs font-semibold uppercase tracking-wider text-emerald-300/80 mb-2.5">Tautan Cepat GitHub.com</h4>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                            <a href="https://gist.github.com/" target="_blank" rel="noopener noreferrer" class="metal-card rounded-xl p-3.5 flex items-center gap-3 group">
                                <div class="w-9 h-9 rounded-lg bg-emerald-500/15 border border-emerald-400/25 text-emerald-300 flex items-center justify-center shrink-0"><i data-lucide="file-plus-2" class="w-4 h-4"></i></div>
                                <div class="min-w-0 flex-1">
                                    <p class="text-sm font-semibold text-emerald-50 group-hover:text-emerald-300 transition-colors">Buat GitHub Gist Baru</p>
                                    <p class="text-[11px] text-emerald-200/65 truncate">gist.github.com</p>
                                </div>
                                <i data-lucide="external-link" class="w-4 h-4 text-emerald-300/50 group-hover:text-emerald-300"></i>
                            </a>
                            <a href="https://github.com/new" target="_blank" rel="noopener noreferrer" class="metal-card rounded-xl p-3.5 flex items-center gap-3 group">
                                <div class="w-9 h-9 rounded-lg bg-emerald-500/15 border border-emerald-400/25 text-emerald-300 flex items-center justify-center shrink-0"><i data-lucide="folder-git-2" class="w-4 h-4"></i></div>
                                <div class="min-w-0 flex-1">
                                    <p class="text-sm font-semibold text-emerald-50 group-hover:text-emerald-300 transition-colors">Buat Repositori Baru</p>
                                    <p class="text-[11px] text-emerald-200/65 truncate">github.com/new</p>
                                </div>
                                <i data-lucide="external-link" class="w-4 h-4 text-emerald-300/50 group-hover:text-emerald-300"></i>
                            </a>
                        </div>
                    </div>
                </div>
                <div id="gh-tab-content-pages" class="hidden space-y-4 fade-in">
                    <div class="metal-card rounded-xl p-4 space-y-2.5">
                        <div class="flex items-center justify-between gap-2">
                            <span class="text-xs font-semibold uppercase tracking-wider text-emerald-300 flex items-center gap-1.5">
                                <i data-lucide="terminal" class="w-4 h-4"></i>
                                Perintah Git (Repositori: maulana)
                            </span>
                            <button onclick="copyGitCommands()" class="px-2.5 py-1 rounded-lg bg-emerald-500/20 hover:bg-emerald-500/30 border border-emerald-400/30 text-[11px] font-semibold text-emerald-200 flex items-center gap-1.5 transition-colors">
                                <i data-lucide="copy" class="w-3.5 h-3.5"></i> Salin Perintah
                            </button>
                        </div>
                        <pre class="bg-emeraldMetal-950/90 border border-emerald-400/25 rounded-lg p-3 text-[11px] sm:text-xs text-emerald-300 overflow-x-auto leading-relaxed font-mono">git init
git add .
git commit -m "Rilis DokumenKu - Tema Hijau Metalik"
git branch -M main
git remote add origin https://github.com/zlametmaulana/maulana.git
git push -u origin main</pre>
                    </div>
                    <div class="metal-card rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div>
                            <h4 class="text-sm font-bold text-emerald-50">Template README.md Siap Pakai</h4>
                            <p class="text-xs text-emerald-200/70 mt-0.5">Dokumentasi proyek DokumenKu untuk repositori <code class="text-emerald-300">zlametmaulana/maulana</code>.</p>
                        </div>
                        <button onclick="downloadSampleReadme()" class="py-2.5 px-4 btn-metallic rounded-xl flex items-center justify-center gap-2 text-sm shrink-0">
                            <i data-lucide="download" class="w-4 h-4 stroke-[2.5]"></i>
                            <span>Unduh README.md</span>
                        </button>
                    </div>
                </div>
            </div>
            <div class="flex items-center justify-end mt-5 pt-4 border-t border-emerald-300/15 shrink-0">
                <button onclick="closeGithubModal()" class="px-5 py-2 rounded-xl bg-emerald-500/15 hover:bg-emerald-500/25 text-emerald-100 text-sm font-semibold border border-emerald-400/25 transition-colors">Tutup</button>
            </div>
        </div>
    </div>

    <!-- Toast -->
    <div id="toast" class="fixed bottom-5 right-5 z-50 transform translate-y-20 opacity-0 transition-all duration-300 pointer-events-none">
        <div class="metal-surface text-emerald-50 text-sm px-4 py-3 rounded-xl flex items-center gap-2.5 border border-emerald-400/40 shadow-lg shadow-emerald-950/60">
            <i data-lucide="check-circle" class="w-4 h-4 text-emerald-400"></i>
            <span id="toast-message">Aksi berhasil</span>
        </div>
    </div>

    <script>
        const STORAGE_KEY = 'dokumenku_data_v1';
        let documents = [], currentView = 'all', currentLayout = 'grid', selectedFolder = 'Semua', searchQuery = '', activeDocId = null, autoSaveTimer = null, openMenuId = null;

        const defaultDocuments = [
            { id: 'doc-1', title: 'Laporan Bulanan - Desember 2026', content: `<h2>Ringkasan Eksekutif</h2><p>Pada bulan Desember 2026, pencapaian target operasional tim meningkat sebesar <strong>18% dibandingkan bulan sebelumnya</strong>.</p><h2>Pencapaian Utama</h2><ul><li>Penyelesaian migrasi sistem manajemen dokumen ke platform digital.</li><li>Peningkatan tingkat kepuasan pelanggan menjadi 4.8 dari 5.0.</li></ul>`, folder: 'Pekerjaan', type: 'report', favorite: true, trashed: false, updatedAt: new Date(Date.now() - 1000 * 60 * 30).toISOString() },
            { id: 'doc-2', title: 'Catatan Rapat Koordinasi Mingguan', content: `<p><strong>Tanggal:</strong> 26 Desember 2026<br><strong>Peserta:</strong> Tim Produk, Desain, dan Rekayasa</p><h2>Poin Pembahasan</h2><ul><li>Review antarmuka baru bertema Hijau Metalik untuk dashboard pengguna.</li><li>Pembahasan jadwal rilis fitur ekspor dokumen (.html, .txt, .md).</li></ul>`, folder: 'Pekerjaan', type: 'meeting', favorite: false, trashed: false, updatedAt: new Date(Date.now() - 1000 * 60 * 60 * 4).toISOString() },
            { id: 'doc-3', title: 'Proposal Proyek Website Portal', content: `<h2>Latar Belakang</h2><p>Diusulkan pembangunan <strong>Portal Dokumen Modern</strong> berbasis web yang cepat, aman, dan mudah digunakan.</p><blockquote>"Efisiensi dokumentasi adalah kunci kecepatan eksekusi sebuah organisasi modern."</blockquote>`, folder: 'Proyek', type: 'proposal', favorite: true, trashed: false, updatedAt: new Date(Date.now() - 1000 * 60 * 60 * 26).toISOString() },
            { id: 'doc-4', title: 'Panduan Pengguna Aplikasi DokumenKu', content: `<h2>Selamat Datang di DokumenKu!</h2><p>DokumenKu edisi <strong>Hijau Metalik</strong> adalah ruang kerja digital elegan untuk menulis dan mengelola dokumen Anda langsung di browser.</p>`, folder: 'Panduan', type: 'guide', favorite: false, trashed: false, updatedAt: new Date(Date.now() - 1000 * 60 * 60 * 72).toISOString() }
        ];

        function initApp() {
            loadDocuments();
            setLayout(currentLayout);
            switchView('all');
            setupDragAndDrop();
            lucide.createIcons();
            document.addEventListener('click', (e) => {
                if (!e.target.closest('.doc-menu-trigger') && !e.target.closest('.doc-menu-dropdown')) closeAllMenus();
                if (!e.target.closest('#export-dropdown') && !e.target.closest('[onclick*="toggleExportMenu"]')) document.getElementById('export-dropdown').classList.add('hidden');
            });
        }
        function loadDocuments() {
            try {
                const stored = localStorage.getItem(STORAGE_KEY);
                documents = stored ? JSON.parse(stored) : [...defaultDocuments];
                if (!stored) saveDocuments();
            } catch (e) { documents = [...defaultDocuments]; }
            updateStorageIndicator();
        }
        function saveDocuments() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(documents));
                updateCounts();
                updateStorageIndicator();
            } catch (e) { showToast('Penyimpanan penuh atau tidak tersedia.'); }
        }
        function updateStorageIndicator() {
            try {
                const bytes = new Blob([localStorage.getItem(STORAGE_KEY) || '']).size;
                const kb = (bytes / 1024).toFixed(1);
                document.getElementById('storage-bar').style.width = `${Math.min(100, Math.max(5, Math.round((bytes / (5 * 1024 * 1024)) * 100)))}%`;
                document.getElementById('storage-text').textContent = `Terpakai ${kb} KB di localStorage`;
            } catch (e) {}
        }
        function updateCounts() {
            const active = documents.filter(d => !d.trashed);
            document.getElementById('count-all').textContent = active.length;
            document.getElementById('count-favorites').textContent = active.filter(d => d.favorite).length;
            document.getElementById('count-trash').textContent = documents.filter(d => d.trashed).length;
        }
        function switchView(view) {
            currentView = view; closeEditor(); toggleSidebar(false);
            document.querySelectorAll('.nav-item').forEach(btn => {
                btn.className = btn.dataset.nav === view
                    ? 'nav-item w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-sm font-semibold bg-gradient-to-r from-emerald-500/25 to-emerald-400/10 text-emerald-50 border border-emerald-400/35 shadow-sm shadow-emerald-950/50 transition-all'
                    : 'nav-item w-full flex items-center justify-between px-3 py-2.5 rounded-xl text-sm font-medium text-emerald-200/80 hover:bg-emerald-500/15 hover:text-emerald-50 border border-transparent transition-all';
            });
            const titles = {
                all: ['Semua Dokumen', 'Kelola, edit, dan atur semua catatan Anda dalam nuansa hijau metalik.'],
                recent: ['Dokumen Terbaru', 'Dokumen yang paling baru saja Anda buka atau perbarui.'],
                favorites: ['Favorit', 'Akses cepat ke dokumen penting yang Anda tandai bintang.'],
                folders: ['Kategori / Folder', 'Telusuri dokumen berdasarkan kategori folder.'],
                trash: ['Sampah', 'Dokumen yang dihapus sementara. Anda dapat memulihkan atau menghapusnya permanen.']
            };
            document.getElementById('view-title').textContent = titles[view][0];
            document.getElementById('view-subtitle').textContent = titles[view][1];
            document.getElementById('trash-actions').classList.toggle('hidden', !(view === 'trash' && documents.some(d => d.trashed)));
            const fp = document.getElementById('folder-pills');
            if (view === 'folders') { fp.classList.remove('hidden'); fp.classList.add('flex'); renderFolderPills(); }
            else { fp.classList.add('hidden'); fp.classList.remove('flex'); }
            renderDocuments();
        }
        function renderFolderPills() {
            const folders = ['Semua', 'Umum', 'Pekerjaan', 'Proyek', 'Panduan'];
            document.getElementById('folder-pills').innerHTML = folders.map(f => {
                const active = selectedFolder === f;
                const count = f === 'Semua' ? documents.filter(d => !d.trashed).length : documents.filter(d => !d.trashed && d.folder === f).length;
                return `<button onclick="selectFolder('${f}')" class="px-3.5 py-1.5 rounded-full text-sm font-medium transition-all flex items-center gap-1.5 ${active ? 'btn-metallic' : 'metal-card text-emerald-200 hover:text-emerald-50'}"><i data-lucide="folder" class="w-3.5 h-3.5"></i><span>${f}</span><span class="text-xs opacity-75">(${count})</span></button>`;
            }).join('');
            lucide.createIcons();
        }
        function selectFolder(f) { selectedFolder = f; renderFolderPills(); renderDocuments(); }
        function toggleSidebar(open) {
            document.getElementById('sidebar').classList.toggle('-translate-x-full', !open);
            document.getElementById('sidebar-overlay').classList.toggle('hidden', !open);
        }
        function setLayout(layout) {
            currentLayout = layout;
            document.getElementById('btn-view-grid').className = layout === 'grid' ? 'p-1.5 rounded-lg transition-all bg-emerald-500/25 text-emerald-300 border border-emerald-400/30' : 'p-1.5 rounded-lg transition-all text-emerald-200/60 hover:text-emerald-100';
            document.getElementById('btn-view-list').className = layout === 'list' ? 'p-1.5 rounded-lg transition-all bg-emerald-500/25 text-emerald-300 border border-emerald-400/30' : 'p-1.5 rounded-lg transition-all text-emerald-200/60 hover:text-emerald-100';
            renderDocuments();
        }
        function handleSearch(val) {
            searchQuery = val.trim().toLowerCase();
            document.getElementById('clear-search-btn').classList.toggle('hidden', !searchQuery);
            renderDocuments();
        }
        function clearSearch() { document.getElementById('search-input').value = ''; handleSearch(''); }
        function getDocIcon(type) {
            return ({ report: 'bar-chart-2', meeting: 'users', proposal: 'presentation', guide: 'book-open' })[type] || 'file-text';
        }
        function formatDate(iso) {
            const diffMin = Math.floor((Date.now() - new Date(iso).getTime()) / 60000);
            if (diffMin < 1) return 'Baru saja';
            if (diffMin < 60) return `${diffMin} menit lalu`;
            const diffHr = Math.floor(diffMin / 60);
            if (diffHr < 24) return `${diffHr} jam lalu`;
            return new Date(iso).toLocaleDateString('id-ID', { day: 'numeric', month: 'short', year: 'numeric' });
        }
        function stripHtml(html) { const t = document.createElement('div'); t.innerHTML = html || ''; return (t.textContent || t.innerText || '').trim(); }
        function escapeHtml(text) { const d = document.createElement('div'); d.textContent = text; return d.innerHTML; }

        function renderDocuments() {
            updateCounts();
            let filtered = documents.filter(doc => {
                if (currentView === 'trash') return doc.trashed;
                if (doc.trashed) return false;
                if (currentView === 'favorites') return doc.favorite;
                if (currentView === 'folders' && selectedFolder !== 'Semua') return doc.folder === selectedFolder;
                return true;
            });
            if (searchQuery) filtered = filtered.filter(doc => doc.title.toLowerCase().includes(searchQuery) || stripHtml(doc.content).toLowerCase().includes(searchQuery));
            filtered.sort((a, b) => new Date(b.updatedAt) - new Date(a.updatedAt));
            if (currentView === 'recent') filtered = filtered.slice(0, 6);

            const container = document.getElementById('documents-container');
            const emptyState = document.getElementById('empty-state');
            if (filtered.length === 0) {
                container.innerHTML = ''; emptyState.classList.remove('hidden'); return;
            }
            emptyState.classList.add('hidden');
            if (currentLayout === 'grid') {
                container.className = 'grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5 fade-in';
                container.innerHTML = filtered.map(doc => `
                    <div class="group relative metal-card rounded-2xl p-5 flex flex-col cursor-pointer" onclick="handleCardClick('${doc.id}', ${doc.trashed})">
                        <div class="flex items-start justify-between gap-2 mb-3.5">
                            <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-emerald-500/25 to-emerald-900/50 border border-emerald-400/30 text-emerald-300 flex items-center justify-center shrink-0">
                                <i data-lucide="${getDocIcon(doc.type)}" class="w-5 h-5"></i>
                            </div>
                            <div class="flex items-center gap-1" onclick="event.stopPropagation()">
                                ${!doc.trashed ? `<button onclick="toggleFavorite('${doc.id}')" class="p-1.5 rounded-lg hover:bg-amber-400/15 ${doc.favorite ? 'text-amber-400' : 'text-emerald-300/40 hover:text-amber-300'}"><i data-lucide="star" class="w-4 h-4 ${doc.favorite ? 'fill-current' : ''}"></i></button>` : ''}
                                <div class="relative">
                                    <button onclick="toggleDocMenu('${doc.id}', event)" class="doc-menu-trigger p-1.5 rounded-lg text-emerald-200/60 hover:text-emerald-50 hover:bg-emerald-500/20"><i data-lucide="more-vertical" class="w-4 h-4"></i></button>
                                    ${renderDocMenuDropdown(doc)}
                                </div>
                            </div>
                        </div>
                        <h3 class="font-semibold text-emerald-50 group-hover:text-emerald-300 transition-colors line-clamp-1 mb-1.5 text-base">${escapeHtml(doc.title || 'Tanpa Judul')}</h3>
                        <p class="text-sm text-emerald-200/70 line-clamp-2 mb-4 flex-1">${escapeHtml(stripHtml(doc.content) || 'Dokumen kosong...')}</p>
                        <div class="pt-3 border-t border-emerald-300/15 flex items-center justify-between text-xs">
                            <span class="px-2.5 py-0.5 rounded-md bg-emerald-500/15 border border-emerald-400/25 text-emerald-300 font-medium">${doc.folder}</span>
                            <span class="text-emerald-200/60">${formatDate(doc.updatedAt)}</span>
                        </div>
                    </div>
                `).join('');
            } else {
                container.className = 'metal-surface rounded-2xl overflow-hidden fade-in';
                container.innerHTML = `<div class="divide-y divide-emerald-300/10">` + filtered.map(doc => `
                    <div class="group grid grid-cols-12 items-center gap-4 px-5 py-3.5 hover:bg-emerald-500/10 transition-colors cursor-pointer" onclick="handleCardClick('${doc.id}', ${doc.trashed})">
                        <div class="col-span-8 md:col-span-6 flex items-center gap-3 min-w-0">
                            <div class="w-9 h-9 rounded-lg bg-emerald-500/15 border border-emerald-400/25 text-emerald-300 flex items-center justify-center shrink-0"><i data-lucide="${getDocIcon(doc.type)}" class="w-4 h-4"></i></div>
                            <h3 class="font-medium text-emerald-50 group-hover:text-emerald-300 truncate">${escapeHtml(doc.title || 'Tanpa Judul')}</h3>
                        </div>
                        <div class="hidden md:block col-span-2"><span class="text-xs px-2.5 py-1 rounded-md bg-emerald-500/15 border border-emerald-400/25 text-emerald-300 font-medium">${doc.folder}</span></div>
                        <div class="hidden md:block col-span-3 text-sm text-emerald-200/70">${formatDate(doc.updatedAt)}</div>
                        <div class="col-span-4 md:col-span-1 flex items-center justify-end gap-1" onclick="event.stopPropagation()">
                            <button onclick="toggleDocMenu('${doc.id}', event)" class="doc-menu-trigger p-1.5 rounded-lg text-emerald-200/60 hover:text-emerald-50 hover:bg-emerald-500/20"><i data-lucide="more-vertical" class="w-4 h-4"></i></button>
                            ${renderDocMenuDropdown(doc)}
                        </div>
                    </div>
                `).join('') + `</div>`;
            }
            lucide.createIcons();
        }
        function renderDocMenuDropdown(doc) {
            if (openMenuId !== doc.id) return '';
            if (doc.trashed) return `<div class="doc-menu-dropdown absolute right-0 top-9 w-44 metal-surface rounded-xl py-1.5 z-20 fade-in"><button onclick="restoreDocument('${doc.id}')" class="w-full px-3.5 py-2 text-left text-sm text-emerald-300 hover:bg-emerald-500/20 flex items-center gap-2"><i data-lucide="rotate-ccw" class="w-4 h-4"></i> Pulihkan</button><button onclick="confirmPermanentDelete('${doc.id}')" class="w-full px-3.5 py-2 text-left text-sm text-red-400 hover:bg-red-500/20 flex items-center gap-2"><i data-lucide="trash-2" class="w-4 h-4"></i> Hapus Permanen</button></div>`;
            return `<div class="doc-menu-dropdown absolute right-0 top-9 w-48 metal-surface rounded-xl py-1.5 z-20 fade-in"><button onclick="openEditor('${doc.id}')" class="w-full px-3.5 py-2 text-left text-sm text-emerald-50 hover:bg-emerald-500/20 flex items-center gap-2"><i data-lucide="external-link" class="w-4 h-4 text-emerald-400"></i> Buka</button><button onclick="openGithubModal('${doc.id}')" class="w-full px-3.5 py-2 text-left text-sm text-emerald-50 hover:bg-emerald-500/20 flex items-center gap-2"><i data-lucide="github" class="w-4 h-4 text-emerald-400"></i> Bagikan ke GitHub</button><button onclick="duplicateDocument('${doc.id}')" class="w-full px-3.5 py-2 text-left text-sm text-emerald-50 hover:bg-emerald-500/20 flex items-center gap-2"><i data-lucide="copy" class="w-4 h-4 text-emerald-400"></i> Duplikat</button><div class="my-1 border-t border-emerald-300/15"></div><button onclick="moveToTrash('${doc.id}')" class="w-full px-3.5 py-2 text-left text-sm text-red-400 hover:bg-red-500/20 flex items-center gap-2"><i data-lucide="trash-2" class="w-4 h-4"></i> Hapus</button></div>`;
        }
        function toggleDocMenu(id, e) { e.stopPropagation(); openMenuId = (openMenuId === id) ? null : id; renderDocuments(); }
        function closeAllMenus() { if (openMenuId) { openMenuId = null; renderDocuments(); } }
        function toggleExportMenu(e) { e.stopPropagation(); document.getElementById('export-dropdown').classList.toggle('hidden'); }
        function handleCardClick(id, isTrashed) { if (!isTrashed) openEditor(id); else showToast('Pulihkan dokumen dari Sampah untuk mengedit.'); }
        function createNewDocument() {
            const newDoc = { id: 'doc-' + Date.now(), title: 'Dokumen Tanpa Judul', content: '', folder: (currentView === 'folders' && selectedFolder !== 'Semua') ? selectedFolder : 'Umum', type: 'default', favorite: false, trashed: false, updatedAt: new Date().toISOString() };
            documents.unshift(newDoc); saveDocuments(); openEditor(newDoc.id); showToast('Dokumen baru dibuat');
        }
        function toggleFavorite(id) {
            const doc = documents.find(d => d.id === id); if (!doc) return;
            doc.favorite = !doc.favorite; saveDocuments(); renderDocuments();
            if (activeDocId === id) updateEditorFavButton(doc.favorite);
            showToast(doc.favorite ? 'Ditambahkan ke Favorit' : 'Dihapus dari Favorit');
        }
        function duplicateDocument(id) {
            closeAllMenus(); const doc = documents.find(d => d.id === id); if (!doc) return;
            documents.unshift({ ...doc, id: 'doc-' + Date.now(), title: `${doc.title} (Salinan)`, updatedAt: new Date().toISOString() });
            saveDocuments(); renderDocuments(); showToast('Dokumen berhasil diduplikat');
        }
        function moveToTrash(id) { closeAllMenus(); const d = documents.find(x => x.id === id); if (d) { d.trashed = true; saveDocuments(); renderDocuments(); showToast('Dipindahkan ke Sampah'); } }
        function restoreDocument(id) { closeAllMenus(); const d = documents.find(x => x.id === id); if (d) { d.trashed = false; saveDocuments(); renderDocuments(); showToast('Dokumen dipulihkan'); } }
        function confirmPermanentDelete(id) { closeAllMenus(); showModal('Hapus Permanen?', 'Dokumen ini akan dihapus selamanya.', () => { documents = documents.filter(d => d.id !== id); saveDocuments(); renderDocuments(); showToast('Dokumen dihapus permanen'); }); }
        function confirmEmptyTrash() { showModal('Kosongkan Sampah?', 'Semua dokumen di Sampah akan dihapus permanen.', () => { documents = documents.filter(d => !d.trashed); saveDocuments(); switchView('trash'); showToast('Sampah dikosongkan'); }); }

        function openEditor(id) {
            closeAllMenus(); const doc = documents.find(d => d.id === id); if (!doc) return;
            activeDocId = id;
            document.getElementById('editor-title').value = doc.title;
            document.getElementById('editor-content').innerHTML = doc.content;
            document.getElementById('editor-folder-select').value = doc.folder;
            document.getElementById('editor-meta-date').textContent = `Diperbarui ${formatDate(doc.updatedAt)}`;
            document.getElementById('editor-meta-folder').textContent = doc.folder;
            updateEditorFavButton(doc.favorite);
            updateWordAndCharCount();
            document.getElementById('dashboard-view').classList.add('hidden');
            document.getElementById('editor-view').classList.remove('hidden');
            lucide.createIcons();
        }
        function closeEditor() { activeDocId = null; document.getElementById('editor-view').classList.add('hidden'); document.getElementById('dashboard-view').classList.remove('hidden'); renderDocuments(); }
        function updateEditorFavButton(isFav) {
            const btn = document.getElementById('editor-fav-btn');
            btn.className = isFav ? 'p-2 rounded-xl text-amber-400 bg-amber-400/15 border border-amber-400/30 transition-colors' : 'p-2 rounded-xl text-emerald-300/60 hover:text-amber-400 hover:bg-amber-400/10 border border-transparent transition-colors';
            btn.innerHTML = `<i data-lucide="star" class="w-5 h-5 ${isFav ? 'fill-current' : ''}"></i>`;
            lucide.createIcons();
        }
        function toggleFavoriteCurrent() { if (activeDocId) toggleFavorite(activeDocId); }
        function updateDocFolder(folder) { const d = documents.find(x => x.id === activeDocId); if (d) { d.folder = folder; document.getElementById('editor-meta-folder').textContent = folder; triggerAutoSave(); } }
        function formatDoc(cmd, val = null) { document.execCommand(cmd, false, val); document.getElementById('editor-content').focus(); triggerAutoSave(); }
        function triggerAutoSave() {
            updateWordAndCharCount(); clearTimeout(autoSaveTimer);
            autoSaveTimer = setTimeout(() => {
                const doc = documents.find(d => d.id === activeDocId); if (!doc) return;
                doc.title = document.getElementById('editor-title').value.trim() || 'Dokumen Tanpa Judul';
                doc.content = document.getElementById('editor-content').innerHTML;
                doc.updatedAt = new Date().toISOString();
                saveDocuments();
            }, 400);
        }
        function updateWordAndCharCount() {
            const text = document.getElementById('editor-content').innerText || '';
            document.getElementById('word-count').textContent = `${text.trim() ? text.trim().split(/\s+/).length : 0} kata`;
            document.getElementById('char-count').textContent = `${text.length} karakter`;
        }
        function exportDocument(format) {
            document.getElementById('export-dropdown').classList.add('hidden');
            const doc = documents.find(d => d.id === activeDocId); if (!doc) return;
            const safe = (doc.title || 'dokumen').replace(/[^a-z0-9]/gi, '_').toLowerCase();
            let blob, ext = format;
            if (format === 'md') blob = new Blob([`# ${doc.title}\n\n${stripHtml(doc.content)}`], { type: 'text/markdown;charset=utf-8' });
            else if (format === 'txt') blob = new Blob([`${doc.title}\n\n${stripHtml(doc.content)}`], { type: 'text/plain;charset=utf-8' });
            else blob = new Blob([`<!DOCTYPE html><html><head><meta charset="UTF-8"><title>${escapeHtml(doc.title)}</title></head><body><h1>${escapeHtml(doc.title)}</h1>${doc.content}</body></html>`], { type: 'text/html;charset=utf-8' });
            const url = URL.createObjectURL(blob), a = document.createElement('a'); a.href = url; a.download = `${safe}.${ext}`; a.click(); URL.revokeObjectURL(url);
            showToast(`Diekspor sebagai .${ext}`);
        }
        function printDocument() { window.print(); }
        function showModal(title, msg, onConfirm) {
            document.getElementById('modal-title').textContent = title;
            document.getElementById('modal-message').textContent = msg;
            document.getElementById('modal-confirm-btn').onclick = () => { onConfirm(); closeModal(); };
            document.getElementById('custom-modal').classList.remove('hidden'); document.getElementById('custom-modal').classList.add('flex');
        }
        function closeModal() { document.getElementById('custom-modal').classList.add('hidden'); document.getElementById('custom-modal').classList.remove('flex'); }
        let toastTimer = null;
        function showToast(msg) {
            const t = document.getElementById('toast'); document.getElementById('toast-message').textContent = msg;
            t.classList.remove('translate-y-20', 'opacity-0'); clearTimeout(toastTimer);
            toastTimer = setTimeout(() => t.classList.add('translate-y-20', 'opacity-0'), 2500);
        }

        // GitHub Modal
        let githubTargetDocId = null;
        function openGithubModal(id = null) {
            closeAllMenus(); githubTargetDocId = id || activeDocId;
            const d = documents.find(x => x.id === githubTargetDocId);
            document.getElementById('gh-doc-title').textContent = d ? d.title : 'Belum ada dokumen dipilih';
            switchGithubTab('doc');
            document.getElementById('github-modal').classList.remove('hidden'); document.getElementById('github-modal').classList.add('flex');
            lucide.createIcons();
        }
        function closeGithubModal() { document.getElementById('github-modal').classList.add('hidden'); document.getElementById('github-modal').classList.remove('flex'); }
        function switchGithubTab(tab) {
            document.getElementById('gh-tab-content-doc').classList.toggle('hidden', tab !== 'doc');
            document.getElementById('gh-tab-content-pages').classList.toggle('hidden', tab !== 'pages');
            document.getElementById('gh-tab-btn-doc').className = tab === 'doc' ? 'flex-1 py-2 px-3 rounded-lg text-xs sm:text-sm font-semibold transition-all flex items-center justify-center gap-2 btn-metallic' : 'flex-1 py-2 px-3 rounded-lg text-xs sm:text-sm font-semibold transition-all flex items-center justify-center gap-2 text-emerald-200/80 hover:text-emerald-50 hover:bg-emerald-500/15';
            document.getElementById('gh-tab-btn-pages').className = tab === 'pages' ? 'flex-1 py-2 px-3 rounded-lg text-xs sm:text-sm font-semibold transition-all flex items-center justify-center gap-2 btn-metallic' : 'flex-1 py-2 px-3 rounded-lg text-xs sm:text-sm font-semibold transition-all flex items-center justify-center gap-2 text-emerald-200/80 hover:text-emerald-50 hover:bg-emerald-500/15';
        }
        function downloadCurrentAsMarkdown() {
            const d = documents.find(x => x.id === (githubTargetDocId || activeDocId));
            if (!d) return showToast('Pilih dokumen terlebih dahulu.');
            const safe = (d.title || 'dokumen').replace(/[^a-z0-9]/gi, '_').toLowerCase();
            const blob = new Blob([`# ${d.title}\n\n${stripHtml(d.content)}\n`], { type: 'text/markdown;charset=utf-8' });
            const url = URL.createObjectURL(blob), a = document.createElement('a'); a.href = url; a.download = `${safe}.md`; a.click(); URL.revokeObjectURL(url);
            showToast(`File "${safe}.md" diunduh!`);
        }
        function copyAsMarkdown() {
            const d = documents.find(x => x.id === (githubTargetDocId || activeDocId));
            if (!d) return showToast('Pilih dokumen terlebih dahulu.');
            const ta = document.createElement('textarea'); ta.value = `# ${d.title}\n\n${stripHtml(d.content)}\n`;
            document.body.appendChild(ta); ta.select(); document.execCommand('copy'); document.body.removeChild(ta);
            showToast('Markdown disalin ke clipboard!');
        }
        function copyGitCommands() {
            const ta = document.createElement('textarea');
            ta.value = `git init\ngit add .\ngit commit -m "Rilis DokumenKu - Tema Hijau Metalik"\ngit branch -M main\ngit remote add origin https://github.com/zlametmaulana/maulana.git\ngit push -u origin main`;
            document.body.appendChild(ta); ta.select(); document.execCommand('copy'); document.body.removeChild(ta);
            showToast('Perintah Git disalin!');
        }
        function downloadSampleReadme() {
            const blob = new Blob([`# DokumenKu — Tema Hijau Metalik\n\nLive Demo: https://zlametmaulana.github.io/maulana/\nRepo: https://github.com/zlametmaulana/maulana.git\n`], { type: 'text/markdown;charset=utf-8' });
            const url = URL.createObjectURL(blob), a = document.createElement('a'); a.href = url; a.download = 'README.md'; a.click(); URL.revokeObjectURL(url);
            showToast('README.md diunduh!');
        }

        // Upload
        function openUploadModal() { toggleSidebar(false); document.getElementById('upload-modal').classList.remove('hidden'); document.getElementById('upload-modal').classList.add('flex'); lucide.createIcons(); }
        function closeUploadModal() { document.getElementById('upload-modal').classList.add('hidden'); document.getElementById('upload-modal').classList.remove('flex'); document.getElementById('file-upload-input').value = ''; }
        function setupDragAndDrop() {
            const dz = document.getElementById('drop-zone'); if (!dz) return;
            ['dragenter', 'dragover'].forEach(e => dz.addEventListener(e, (ev) => { ev.preventDefault(); dz.classList.add('border-emerald-300', 'bg-emerald-500/20'); }));
            ['dragleave', 'drop'].forEach(e => dz.addEventListener(e, (ev) => { ev.preventDefault(); dz.classList.remove('border-emerald-300', 'bg-emerald-500/20'); }));
            dz.addEventListener('drop', (ev) => { if (ev.dataTransfer?.files?.length) processUploadedFile(ev.dataTransfer.files[0]); });
        }
        function handleFileSelect(ev) { if (ev.target.files?.length) processUploadedFile(ev.target.files[0]); }
        function processUploadedFile(file) {
            const name = file.name, title = name.replace(/\.[^/.]+$/, '') || 'Dokumen Unggahan';
            const ext = (name.split('.').pop() || '').toLowerCase();
            const isText = ['txt', 'md', 'html', 'htm', 'csv', 'json'].includes(ext);
            const save = (content) => {
                const doc = { id: 'doc-' + Date.now(), title, content, folder: 'Umum', type: 'default', favorite: false, trashed: false, updatedAt: new Date().toISOString() };
                documents.unshift(doc); saveDocuments(); closeUploadModal(); openEditor(doc.id); showToast(`"${name}" diunggah!`);
            };
            if (isText) { const r = new FileReader(); r.onload = (e) => save(`<p>${escapeHtml(String(e.target.result || '')).replace(/\n/g, '<br>')}</p>`); r.readAsText(file, 'UTF-8'); }
            else save(`<p><strong>📎 Lampiran:</strong> ${escapeHtml(name)} (${(file.size / 1024).toFixed(1)} KB)</p>`);
        }

        window.onload = initApp;
    </script>
</body>
</html>
