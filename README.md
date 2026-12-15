<html lang="pt-BR" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="color-scheme" content="dark only">
    <meta name="theme-color" content="#09090b">
    <title>DolphinFit - Sistema de Gerenciamento</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- D3.js para Gráficos Analíticos -->
    <script src="https://d3js.org/d3.v7.min.js"></script>
    <!-- Ícones Lucide -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Fonte Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        dolphin: {
                            yellow: '#facc15',
                            gold: '#eab308',
                            amber: '#ca8a04',
                            black: '#050505',
                            dark: '#0f0f12',
                            card: '#18181b',
                            border: '#27272a'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        :root { color-scheme: dark only !important; }
        body { 
            font-family: 'Inter', sans-serif; 
            background-color: #050505 !important; 
            color: #f4f4f5 !important; 
        }

        table, .table-wrapper { background-color: #0f0f12 !important; border-color: #27272a !important; }
        thead, th { background-color: #18181b !important; color: #facc15 !important; border-color: #27272a !important; }
        tbody, tr { background-color: #0f0f12 !important; border-color: #27272a !important; }
        td { background-color: #0f0f12 !important; border-color: #27272a !important; color: #e4e4e7 !important; }
        tr:hover td { background-color: #18181b !important; }

        .text-dolphin-yellow { color: #facc15 !important; }
        .text-emerald-400 { color: #34d399 !important; }
        .text-rose-400 { color: #fb7185 !important; }
        .text-sky-400 { color: #38bdf8 !important; }

        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: #050505; }
        ::-webkit-scrollbar-thumb { background: #27272a; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #facc15; }

        @page { size: A4; margin: 10mm; }
        @media print {
            body { 
                -webkit-print-color-adjust: exact !important; 
                print-color-adjust: exact !important; 
                background-color: #050505 !important; 
            }
            .no-print { display: none !important; }
            #app-container { display: block !important; }
            main { margin-left: 0 !important; padding: 0 !important; width: 100% !important; }
            #print-area {
                background-color: #0f0f12 !important;
                border: 1px solid #27272a !important;
                padding: 16px !important;
                width: 100% !important;
                max-width: 100% !important;
            }
            table { page-break-inside: auto !important; width: 100% !important; }
            tr { page-break-inside: avoid !important; }
            * { box-shadow: none !important; }
        }
    </style>
</head>
<body class="bg-dolphin-black text-zinc-100 min-h-screen flex antialiased selection:bg-dolphin-yellow selection:text-black">

    <!-- MODAL DE CONFIRMAÇÃO / ALERTA -->
    <div id="custom-modal" class="hidden fixed inset-0 bg-black/90 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="bg-dolphin-card p-6 rounded-2xl border border-dolphin-yellow/40 max-w-sm w-full shadow-2xl">
            <div class="flex items-center gap-3 mb-3">
                <div class="p-2 bg-dolphin-yellow/10 rounded-lg text-dolphin-yellow">
                    <i data-lucide="alert-circle" class="w-6 h-6"></i>
                </div>
                <h3 id="modal-title" class="text-lg font-bold text-white">Atenção</h3>
            </div>
            <p id="modal-msg" class="text-zinc-400 text-sm mb-6">Mensagem</p>
            <div class="flex justify-end gap-3">
                <button id="modal-cancel" class="px-4 py-2 rounded-xl text-zinc-400 hover:text-white hover:bg-zinc-800 text-sm font-medium transition-colors">Cancelar</button>
                <button id="modal-ok" class="px-5 py-2 rounded-xl bg-dolphin-yellow hover:bg-dolphin-gold text-black font-bold text-sm transition-colors">Confirmar</button>
            </div>
        </div>
    </div>

    <!-- TELA DE LOGIN GOOGLE (ADM) + ACESSO FUNCIONÁRIO -->
    <div id="login-screen" class="fixed inset-0 bg-dolphin-black z-50 flex flex-col items-center justify-center p-4 overflow-y-auto">
        <div class="bg-dolphin-card p-8 md:p-10 rounded-3xl border border-dolphin-border max-w-md w-full text-center shadow-[0_0_50px_rgba(250,204,21,0.08)]">
            <div class="flex justify-center mb-6">
                <div class="w-20 h-20 bg-dolphin-yellow rounded-2xl flex items-center justify-center shadow-lg shadow-dolphin-yellow/20 transform -rotate-3">
                    <svg class="w-12 h-12 text-black" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M2 12c3-5 9-7 15-4 3 1.5 5 4 5 4s-2 2.5-5 4c-6 3-12 1-15-4Z"/>
                        <path d="M12 8c1-3 3-4 5-4-1 2-1 3.5 0 5"/>
                        <circle cx="17.5" cy="11.5" r="1" fill="currentColor"/>
                    </svg>
                </div>
            </div>
            <h1 class="text-3xl font-black text-white tracking-tight mb-1">Dolphin<span class="text-dolphin-yellow">Fit</span></h1>
            <p class="text-xs uppercase tracking-widest text-dolphin-yellow font-bold mb-3">Sistema de Gerenciamento</p>
            <p class="text-zinc-400 text-sm mb-6">Controle completo de mensalidades, pacotes, produtos, consultoria, despesas e divisão societária.</p>

            <!-- Alternador Login ADM / Funcionário -->
            <div class="grid grid-cols-2 bg-dolphin-black p-1 rounded-xl border border-dolphin-border mb-6">
                <button type="button" id="tab-login-adm" onclick="switchLoginTab('adm')" class="py-2 rounded-lg text-xs font-black uppercase transition-all bg-dolphin-yellow text-black">Administrador</button>
                <button type="button" id="tab-login-staff" onclick="switchLoginTab('staff')" class="py-2 rounded-lg text-xs font-black uppercase transition-all text-zinc-400 hover:text-white">Funcionário</button>
            </div>

            <!-- Painel Login ADM -->
            <div id="panel-login-adm">
                <button id="btn-google-login" class="w-full flex items-center justify-center gap-3 bg-dolphin-yellow hover:bg-dolphin-gold text-black font-extrabold py-3.5 px-5 rounded-xl transition-all shadow-lg shadow-dolphin-yellow/20 active:scale-[0.99]">
                    <svg class="w-5 h-5" viewBox="0 0 24 24">
                        <path fill="#000000" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/>
                        <path fill="#000000" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/>
                        <path fill="#000000" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/>
                        <path fill="#000000" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/>
                    </svg>
                    Entrar com Conta Google (ADM)
                </button>
                <div id="login-status" class="hidden mt-4 text-dolphin-yellow text-xs font-semibold animate-pulse">Conectando ao Firebase...</div>
            </div>

            <!-- Painel Login Funcionário -->
            <form id="panel-login-staff" class="hidden text-left space-y-3">
                <div>
                    <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Usuário do Funcionário</label>
                    <input type="text" id="staff-login-user" required placeholder="Ex: recepcao.dolphin" autocomplete="username" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                </div>
                <div>
                    <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Senha</label>
                    <input type="password" id="staff-login-pass" required placeholder="••••••••" autocomplete="current-password" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                </div>
                <button type="submit" class="w-full bg-dolphin-yellow hover:bg-dolphin-gold text-black font-black py-3.5 px-5 rounded-xl transition-all shadow-lg shadow-dolphin-yellow/20 flex items-center justify-center gap-2 mt-2">
                    <i data-lucide="key-round" class="w-4 h-4"></i> Entrar como Funcionário
                </button>
                <p id="staff-login-error" class="hidden text-xs text-rose-400 font-semibold text-center pt-1"></p>
            </form>
        </div>
    </div>

    <!-- ==========================================
         PORTAL EXCLUSIVO DO FUNCIONÁRIO (LANÇAMENTOS)
         ========================================== -->
    <div id="staff-container" class="hidden w-full min-h-screen bg-dolphin-black flex flex-col">
        <header class="bg-dolphin-card border-b border-dolphin-border px-4 md:px-8 py-4 flex flex-wrap items-center justify-between gap-4">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 bg-dolphin-yellow rounded-xl flex items-center justify-center text-black font-black">DF</div>
                <div>
                    <div class="flex items-center gap-2">
                        <span id="staff-gym-name" class="text-xs font-bold uppercase tracking-widest text-dolphin-yellow">DolphinFit Academia</span>
                        <span class="px-2 py-0.5 rounded bg-sky-500/15 text-sky-400 text-[10px] font-black uppercase">Lançamento Funcionário</span>
                    </div>
                    <h1 class="text-lg md:text-xl font-black text-white">Olá, <span id="staff-logged-name">Funcionário</span></h1>
                </div>
            </div>
            <button type="button" onclick="logoutStaff()" class="flex items-center gap-2 px-4 py-2 bg-zinc-900 hover:bg-rose-500/20 hover:text-rose-400 text-zinc-300 border border-zinc-800 rounded-xl transition-colors text-xs font-bold uppercase tracking-wider">
                <i data-lucide="log-out" class="w-4 h-4"></i> Sair
            </button>
        </header>

        <main class="flex-1 max-w-4xl w-full mx-auto p-4 md:p-8 space-y-6">
            <div class="bg-dolphin-card p-6 rounded-2xl border border-dolphin-border">
                <h2 class="text-xl font-black text-white mb-1">Registrar Pagamento / Venda</h2>
                <p class="text-xs text-zinc-400 mb-6">Preencha os dados do pagamento do aluno ou compra de produto. Informações financeiras gerais ficam restritas à administração.</p>

                <form id="form-staff-entry" class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Tipo de Lançamento</label>
                        <select id="stf-tipo" onchange="toggleStaffEntryFields()" required class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                            <option value="plano">Plano / Mensalidade / Pacote / Diária / Consultoria</option>
                            <option value="produto">Venda de Produto / Suplemento</option>
                        </select>
                    </div>

                    <div>
                        <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Data do Pagamento</label>
                        <input type="date" id="stf-data" required class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                    </div>

                    <div id="stf-wrap-plano-campos" class="md:col-span-2 grid grid-cols-1 md:grid-cols-3 gap-4">
                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Nome do Aluno</label>
                            <input type="text" id="stf-aluno" placeholder="Ex: João Pedro" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">O que ele pagou?</label>
                            <select id="stf-modalidade" onchange="toggleStaffModalidadeExtra()" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-3 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                                <option value="Mensalidade">Mensalidade</option>
                                <option value="Diária">Diária</option>
                                <option value="Pacote">Pacote</option>
                                <option value="Consultoria">Consultoria</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Período / Detalhe</label>
                            <select id="stf-periodo" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-3 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                                <option value="Mensal (1 mês)">Mensal (1 mês)</option>
                                <option value="Trimestral (3 meses)">Trimestral (3 meses)</option>
                                <option value="Semestral (6 meses)">Semestral (6 meses)</option>
                                <option value="Anual (12 meses)">Anual (12 meses)</option>
                                <option value="Diária Avulsa">Diária Avulsa</option>
                                <option value="Protocolo / Consultoria">Protocolo / Consultoria</option>
                            </select>
                        </div>
                    </div>

                    <div id="stf-wrap-prod-campos" class="hidden md:col-span-2 grid grid-cols-1 md:grid-cols-3 gap-4">
                        <div class="md:col-span-2">
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Qual foi o Produto?</label>
                            <input type="text" id="stf-produto" placeholder="Ex: Creatina 300g, Pré-Treino, Água, Camiseta..." class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Quantidade</label>
                            <input type="number" id="stf-qtd" value="1" min="1" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>
                    </div>

                    <div>
                        <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Forma de Pagamento</label>
                        <select id="stf-pagamento" onchange="toggleParcelas('stf')" required class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-3 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                            <option value="Pix">Pix</option>
                            <option value="Dinheiro">Dinheiro</option>
                            <option value="Cartão">Cartão</option>
                            <option value="Pix/Dinheiro">Pix/Dinheiro</option>
                            <option value="Dinheiro/Cartão">Dinheiro/Cartão</option>
                            <option value="Pix/Cartão">Pix/Cartão</option>
                        </select>
                    </div>

                    <div>
                        <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Valor do Pagamento (R$)</label>
                        <input type="number" id="stf-valor" step="0.01" min="0.01" required placeholder="0,00" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                    </div>

                    <div id="wrap-stf-pagamento-desc" class="md:col-span-2">
                        <label class="block text-xs font-bold uppercase text-dolphin-yellow mb-1.5">Descrição da Forma de Pagamento</label>
                        <input type="text" id="stf-pagamento-desc" placeholder="Ex: R$ 50 no Pix + R$ 50 em Dinheiro / ou detalhes do cartão..." class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                    </div>

                    <div id="wrap-stf-parcelas" class="hidden md:col-span-2">
                        <label class="block text-xs font-bold uppercase text-dolphin-yellow mb-1.5">Parcelas no Cartão</label>
                        <select id="stf-parcelas" class="w-full md:w-48 bg-dolphin-black border border-dolphin-yellow/50 text-white rounded-xl px-3 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                            <option value="1">1x (À vista)</option>
                            <option value="2">2x</option><option value="3">3x</option><option value="4">4x</option>
                            <option value="5">5x</option><option value="6">6x</option><option value="7">7x</option>
                            <option value="8">8x</option><option value="9">9x</option><option value="10">10x</option>
                            <option value="11">11x</option><option value="12">12x</option>
                        </select>
                    </div>

                    <div class="md:col-span-2 flex justify-end mt-2">
                        <button type="submit" class="w-full md:w-auto bg-dolphin-yellow hover:bg-dolphin-gold text-black font-black py-3 px-8 rounded-xl transition-all flex items-center justify-center gap-2 shadow-lg shadow-dolphin-yellow/10">
                            <i data-lucide="check-circle" class="w-5 h-5"></i> Enviar Pagamento
                        </button>
                    </div>
                </form>
                <div id="staff-feedback" class="hidden mt-4 p-3 rounded-xl bg-emerald-500/15 border border-emerald-500/30 text-emerald-400 text-xs font-bold"></div>
                <div id="staff-removed-notice" class="hidden mt-3 p-3 rounded-xl bg-rose-500/15 border border-rose-500/30 text-rose-400 text-xs font-bold"></div>
            </div>

            <!-- Histórico Sincronizado em Tempo Real com o ADM -->
            <div class="bg-dolphin-card rounded-2xl border border-dolphin-border overflow-hidden">
                <div class="p-4 border-b border-dolphin-border flex justify-between items-center">
                    <h3 class="text-sm font-black uppercase tracking-wider text-dolphin-yellow">Lançamentos Enviados Nesta Sessão</h3>
                    <span class="text-[11px] text-zinc-400">Sincronizado com o ADM</span>
                </div>
                <div class="overflow-x-auto table-wrapper">
                    <table class="w-full text-sm text-left">
                        <thead class="text-xs uppercase">
                            <tr>
                                <th class="px-4 py-3">Data</th>
                                <th class="px-4 py-3">Referência</th>
                                <th class="px-4 py-3">Item / Plano</th>
                                <th class="px-4 py-3">Pagamento & Descrição</th>
                                <th class="px-4 py-3 text-right">Valor</th>
                            </tr>
                        </thead>
                        <tbody id="staff-session-table" class="divide-y divide-dolphin-border">
                            <tr><td colspan="5" class="px-4 py-5 text-center text-zinc-500">Nenhum lançamento enviado ainda.</td></tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </main>
    </div>

    <!-- ==========================================
         APLICATIVO PRINCIPAL (ADMINISTRADOR)
         ========================================== -->
    <div id="app-container" class="hidden w-full flex flex-col lg:flex-row min-h-screen">
        
        <div class="lg:hidden bg-dolphin-card border-b border-dolphin-border p-4 flex items-center justify-between no-print sticky top-0 z-30">
            <div class="flex items-center gap-2.5">
                <div class="w-9 h-9 bg-dolphin-yellow rounded-lg flex items-center justify-center text-black font-black">DF</div>
                <span class="font-black text-lg text-white">Dolphin<span class="text-dolphin-yellow">Fit</span></span>
            </div>
            <button onclick="toggleMobileMenu()" class="p-2 rounded-lg bg-zinc-800 text-dolphin-yellow">
                <i data-lucide="menu" class="w-6 h-6"></i>
            </button>
        </div>

        <aside id="sidebar" class="hidden lg:flex w-full lg:w-64 bg-dolphin-card border-r border-dolphin-border flex-col no-print lg:fixed lg:h-full z-40">
            <div class="p-6 border-b border-dolphin-border hidden lg:flex items-center gap-3">
                <div class="w-11 h-11 bg-dolphin-yellow rounded-xl flex items-center justify-center text-black shadow-md shadow-dolphin-yellow/20">
                    <i data-lucide="dumbbell" class="w-6 h-6 stroke-[2.5]"></i>
                </div>
                <div>
                    <h2 class="text-xl font-black text-white tracking-tight">Dolphin<span class="text-dolphin-yellow">Fit</span></h2>
                    <p class="text-[10px] text-dolphin-yellow font-bold tracking-widest uppercase">Gestão Academia</p>
                </div>
            </div>

            <nav class="flex-1 p-4 space-y-1.5 overflow-y-auto">
                <button onclick="navigate('dashboard')" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-xl transition-all text-left font-semibold" data-target="dashboard">
                    <i data-lucide="layout-dashboard" class="w-5 h-5"></i>
                    <span>Visão Geral</span>
                </button>
                <button onclick="navigate('receitas')" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-xl transition-all text-left font-semibold" data-target="receitas">
                    <i data-lucide="badge-dollar-sign" class="w-5 h-5"></i>
                    <span>Entradas / Planos</span>
                </button>
                <button onclick="navigate('produtos')" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-xl transition-all text-left font-semibold" data-target="produtos">
                    <i data-lucide="shopping-bag" class="w-5 h-5"></i>
                    <span>Loja & Produtos</span>
                </button>
                <button onclick="navigate('despesas')" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-xl transition-all text-left font-semibold" data-target="despesas">
                    <i data-lucide="trending-down" class="w-5 h-5"></i>
                    <span>Despesas Academia</span>
                </button>
                <button onclick="navigate('socios')" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-xl transition-all text-left font-semibold" data-target="socios">
                    <i data-lucide="users" class="w-5 h-5"></i>
                    <span>Quadro Societário</span>
                </button>
                <button onclick="navigate('relatorios')" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-xl transition-all text-left font-semibold" data-target="relatorios">
                    <i data-lucide="file-spreadsheet" class="w-5 h-5"></i>
                    <span>Relatórios D3 / PDF</span>
                </button>
                <button onclick="navigate('autorizacao')" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-xl transition-all text-left font-semibold" data-target="autorizacao">
                    <i data-lucide="shield-check" class="w-5 h-5"></i>
                    <span>Autorização</span>
                </button>
            </nav>

            <div class="p-4 border-t border-dolphin-border bg-dolphin-dark">
                <div class="flex items-center gap-3 mb-3">
                    <img id="user-avatar" src="" alt="Foto" class="w-10 h-10 rounded-full border border-dolphin-yellow hidden">
                    <div id="user-avatar-fallback" class="w-10 h-10 rounded-full bg-dolphin-yellow text-black flex items-center justify-center font-black">D</div>
                    <div class="overflow-hidden">
                        <p id="user-name" class="text-sm font-bold text-white truncate">Administrador</p>
                        <p id="user-email" class="text-xs text-zinc-400 truncate">Conectado</p>
                    </div>
                </div>
                <button id="btn-logout" class="w-full flex items-center justify-center gap-2 px-4 py-2 bg-zinc-900 hover:bg-rose-500/20 hover:text-rose-400 text-zinc-300 border border-zinc-800 rounded-xl transition-colors text-xs font-bold uppercase tracking-wider">
                    <i data-lucide="log-out" class="w-4 h-4"></i> Sair da Conta
                </button>
            </div>
        </aside>

        <main class="flex-1 lg:ml-64 p-4 md:p-8 bg-dolphin-black min-h-screen">
            
            <header class="flex flex-col xl:flex-row justify-between items-start xl:items-center mb-8 no-print gap-4 bg-dolphin-card p-5 rounded-2xl border border-dolphin-border">
                <div>
                    <div class="flex items-center gap-2">
                        <span class="w-2.5 h-2.5 rounded-full bg-dolphin-yellow animate-pulse"></span>
                        <span id="gym-name-display" class="text-xs font-bold uppercase tracking-widest text-dolphin-yellow">DolphinFit Academia</span>
                    </div>
                    <h1 id="page-title" class="text-2xl md:text-3xl font-black text-white mt-0.5">Visão Geral</h1>
                </div>

                <div class="flex flex-wrap items-center gap-3 w-full xl:w-auto">
                    <div class="flex bg-dolphin-black p-1 rounded-xl border border-dolphin-border">
                        <button type="button" id="btn-modo-mensal" onclick="setFilterMode('mensal')" class="px-3 py-1.5 rounded-lg text-xs font-bold uppercase transition-all bg-dolphin-yellow text-black">Mensal</button>
                        <button type="button" id="btn-modo-diario" onclick="setFilterMode('diario')" class="px-3 py-1.5 rounded-lg text-xs font-bold uppercase transition-all text-zinc-400 hover:text-white">Diário</button>
                    </div>

                    <div id="wrap-filtro-mes" class="flex items-center gap-2 bg-dolphin-black px-3 py-2 rounded-xl border border-dolphin-border">
                        <i data-lucide="calendar" class="w-4 h-4 text-dolphin-yellow"></i>
                        <input type="month" id="filtro-mes" class="bg-transparent text-white text-sm font-semibold focus:outline-none cursor-pointer">
                    </div>

                    <div id="wrap-filtro-dia" class="hidden flex items-center gap-2 bg-dolphin-black px-3 py-2 rounded-xl border border-dolphin-border">
                        <i data-lucide="calendar-days" class="w-4 h-4 text-dolphin-yellow"></i>
                        <input type="date" id="filtro-dia" class="bg-transparent text-white text-sm font-semibold focus:outline-none cursor-pointer">
                    </div>
                </div>
            </header>

            <!-- 1. DASHBOARD / VISÃO GERAL -->
            <section id="sec-dashboard" class="page-section space-y-6">
                <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
                    <div class="bg-dolphin-card p-6 rounded-2xl border border-dolphin-border hover:border-dolphin-yellow/50 transition-colors">
                        <div class="flex justify-between items-start mb-3">
                            <span class="text-xs font-bold uppercase tracking-wider text-zinc-400">Faturamento Total</span>
                            <div class="p-2 bg-dolphin-yellow/10 rounded-xl text-dolphin-yellow"><i data-lucide="dollar-sign" class="w-5 h-5"></i></div>
                        </div>
                        <h3 id="kpi-faturamento-total" class="text-2xl md:text-3xl font-black text-dolphin-yellow">R$ 0,00</h3>
                        <p class="text-xs text-zinc-500 mt-1">Planos + Loja + Consultoria</p>
                    </div>

                    <div class="bg-dolphin-card p-6 rounded-2xl border border-dolphin-border">
                        <div class="flex justify-between items-start mb-3">
                            <span class="text-xs font-bold uppercase tracking-wider text-zinc-400">Despesas + Custos</span>
                            <div class="p-2 bg-rose-500/10 rounded-xl text-rose-400"><i data-lucide="arrow-down-right" class="w-5 h-5"></i></div>
                        </div>
                        <h3 id="kpi-gastos-totais" class="text-2xl md:text-3xl font-black text-rose-400">R$ 0,00</h3>
                        <p id="kpi-gastos-detalhe" class="text-xs text-zinc-500 mt-1">Fixas: R$ 0,00 | Custo Prod: R$ 0,00</p>
                    </div>

                    <div class="bg-dolphin-card p-6 rounded-2xl border border-emerald-500/30">
                        <div class="flex justify-between items-start mb-3">
                            <span class="text-xs font-bold uppercase tracking-wider text-zinc-400">Lucro Líquido Real</span>
                            <div class="p-2 bg-emerald-500/10 rounded-xl text-emerald-400"><i data-lucide="trending-up" class="w-5 h-5"></i></div>
                        </div>
                        <h3 id="kpi-lucro-liquido" class="text-2xl md:text-3xl font-black text-emerald-400">R$ 0,00</h3>
                        <p id="kpi-margem" class="text-xs text-zinc-500 mt-1">Margem Líquida: 0%</p>
                    </div>

                    <div class="bg-gradient-to-br from-dolphin-yellow to-dolphin-amber p-6 rounded-2xl text-black shadow-lg shadow-dolphin-yellow/10">
                        <div class="flex justify-between items-start mb-3">
                            <span class="text-xs font-black uppercase tracking-wider text-black/80">Pró-labore (50/50)</span>
                            <div class="p-2 bg-black/10 rounded-xl text-black"><i data-lucide="users" class="w-5 h-5"></i></div>
                        </div>
                        <h3 id="kpi-prolabore-unit" class="text-2xl md:text-3xl font-black text-black">R$ 0,00</h3>
                        <p class="text-xs font-bold text-black/75 mt-1">Para cada sócio (Divisão 50%)</p>
                    </div>
                </div>

                <div class="bg-dolphin-card p-6 rounded-2xl border border-dolphin-border">
                    <h3 class="text-sm font-black uppercase tracking-wider text-dolphin-yellow mb-4 flex items-center gap-2">
                        <i data-lucide="layers" class="w-4 h-4"></i> Faturamento Detalhado por Modalidade
                    </h3>
                    <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3">
                        <div class="bg-dolphin-black p-4 rounded-xl border border-dolphin-border">
                            <p class="text-xs text-zinc-400 font-medium">Mensalidades</p>
                            <p id="cat-mensalidade" class="text-lg font-extrabold text-white mt-1">R$ 0,00</p>
                        </div>
                        <div class="bg-dolphin-black p-4 rounded-xl border border-dolphin-border">
                            <p class="text-xs text-zinc-400 font-medium">Diárias</p>
                            <p id="cat-diaria" class="text-lg font-extrabold text-white mt-1">R$ 0,00</p>
                        </div>
                        <div class="bg-dolphin-black p-4 rounded-xl border border-dolphin-border">
                            <p class="text-xs text-zinc-400 font-medium">Pacotes (Trim/Sem/Anual)</p>
                            <p id="cat-pacote" class="text-lg font-extrabold text-dolphin-yellow mt-1">R$ 0,00</p>
                        </div>
                        <div class="bg-dolphin-black p-4 rounded-xl border border-dolphin-border">
                            <p class="text-xs text-zinc-400 font-medium">Consultoria / Protocolos</p>
                            <p id="cat-consultoria" class="text-lg font-extrabold text-sky-400 mt-1">R$ 0,00</p>
                        </div>
                        <div class="bg-dolphin-black p-4 rounded-xl border border-dolphin-border col-span-2 sm:col-span-1">
                            <p class="text-xs text-zinc-400 font-medium">Venda de Produtos</p>
                            <p id="cat-produtos" class="text-lg font-extrabold text-emerald-400 mt-1">R$ 0,00</p>
                        </div>
                    </div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                    <div class="lg:col-span-2 bg-dolphin-card p-6 rounded-2xl border border-dolphin-border">
                        <div class="flex justify-between items-center mb-4">
                            <h3 class="text-sm font-black uppercase tracking-wider text-white flex items-center gap-2">
                                <i data-lucide="bar-chart-3" class="w-4 h-4 text-dolphin-yellow"></i> Gráfico D3: Receitas por Categoria
                            </h3>
                        </div>
                        <div id="d3-dashboard-chart" class="w-full h-64"></div>
                    </div>

                    <div class="bg-dolphin-card p-6 rounded-2xl border border-dolphin-border flex flex-col justify-between">
                        <div>
                            <h3 class="text-sm font-black uppercase tracking-wider text-dolphin-yellow mb-4 flex items-center gap-2">
                                <i data-lucide="pie-chart" class="w-4 h-4"></i> Distribuição de Lucros
                            </h3>
                            <div id="dash-socios-list" class="space-y-3"></div>
                        </div>
                        <button onclick="navigate('socios')" class="mt-6 w-full py-2.5 px-4 rounded-xl bg-zinc-900 hover:bg-zinc-800 border border-zinc-700 text-xs font-bold uppercase tracking-wider text-dolphin-yellow transition-colors">
                            Gerenciar Sócios & Percentuais
                        </button>
                    </div>
                </div>

                <div class="bg-dolphin-card p-6 rounded-2xl border border-dolphin-border">
                    <h3 class="text-sm font-black uppercase tracking-wider text-white mb-4">Últimos Lançamentos no Período</h3>
                    <div class="overflow-x-auto table-wrapper rounded-xl border border-dolphin-border">
                        <table class="w-full text-sm text-left">
                            <thead class="text-xs uppercase">
                                <tr>
                                    <th class="px-4 py-3">Data</th>
                                    <th class="px-4 py-3">Categoria</th>
                                    <th class="px-4 py-3">Aluno / Descrição</th>
                                    <th class="px-4 py-3 text-right">Valor</th>
                                </tr>
                            </thead>
                            <tbody id="dash-recent-table" class="divide-y divide-dolphin-border"></tbody>
                        </table>
                    </div>
                </div>
            </section>

            <!-- 2. ENTRADAS / PLANOS -->
            <section id="sec-receitas" class="page-section hidden space-y-6">
                <div class="bg-dolphin-card p-6 rounded-2xl border border-dolphin-border">
                    <h3 class="text-lg font-black text-white mb-1">Registrar Pagamento de Aluno</h3>
                    <p class="text-xs text-zinc-400 mb-6">Cadastre mensalidades, diárias avulsas, pacotes fechados ou protocolos de consultoria.</p>

                    <form id="form-receita" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-6 gap-4 items-end">
                        <div class="lg:col-span-2">
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Nome do Aluno / Cliente</label>
                            <input type="text" id="rec-aluno" required placeholder="Ex: Carlos Eduardo" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Modalidade</label>
                            <select id="rec-categoria" onchange="togglePacoteField()" required class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-3 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                                <option value="Mensalidade">Mensalidade</option>
                                <option value="Diária">Diária</option>
                                <option value="Pacote">Pacote (Trim/Sem/Anual)</option>
                                <option value="Consultoria">Protocolo de Consultoria</option>
                            </select>
                        </div>

                        <div id="wrap-detalhe-plano">
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Detalhe / Duração</label>
                            <input type="text" id="rec-detalhe" placeholder="Ex: Trimestral / Semestral / Anual" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Forma de Pagamento</label>
                            <select id="rec-pagamento" onchange="toggleParcelas('rec')" required class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-3 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                                <option value="Pix">Pix</option>
                                <option value="Dinheiro">Dinheiro</option>
                                <option value="Cartão">Cartão</option>
                                <option value="Pix/Dinheiro">Pix/Dinheiro</option>
                                <option value="Dinheiro/Cartão">Dinheiro/Cartão</option>
                                <option value="Pix/Cartão">Pix/Cartão</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Valor Pago (R$)</label>
                            <input type="number" id="rec-valor" step="0.01" min="0.01" required placeholder="0,00" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>

                        <div class="lg:col-span-4">
                            <label class="block text-xs font-bold uppercase text-dolphin-yellow mb-1.5">Descrição da Forma de Pagamento</label>
                            <input type="text" id="rec-pagamento-desc" placeholder="Ex: R$ 60 no Pix + R$ 40 em Dinheiro..." class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>

                        <div id="wrap-rec-parcelas" class="hidden">
                            <label class="block text-xs font-bold uppercase text-dolphin-yellow mb-1.5">Parcelas (Cartão)</label>
                            <select id="rec-parcelas" class="w-full bg-dolphin-black border border-dolphin-yellow/50 text-white rounded-xl px-3 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                                <option value="1">1x (À vista)</option>
                                <option value="2">2x</option><option value="3">3x</option><option value="4">4x</option>
                                <option value="5">5x</option><option value="6">6x</option><option value="7">7x</option>
                                <option value="8">8x</option><option value="9">9x</option><option value="10">10x</option>
                                <option value="11">11x</option><option value="12">12x</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Data Pagamento</label>
                            <input type="date" id="rec-data" required class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-3 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>

                        <div class="lg:col-span-6 flex justify-end mt-2">
                            <button type="submit" class="w-full md:w-auto bg-dolphin-yellow hover:bg-dolphin-gold text-black font-black py-3 px-8 rounded-xl transition-all flex items-center justify-center gap-2 shadow-lg shadow-dolphin-yellow/10">
                                <i data-lucide="plus-circle" class="w-5 h-5"></i> Lançar Receita
                            </button>
                        </div>
                    </form>
                </div>

                <div class="bg-dolphin-card rounded-2xl border border-dolphin-border overflow-hidden">
                    <div class="p-5 border-b border-dolphin-border flex justify-between items-center">
                        <h3 class="font-bold text-white">Pagamentos Registrados no Período</h3>
                        <span id="badge-total-receitas" class="px-3 py-1 rounded-full bg-dolphin-yellow/10 text-dolphin-yellow text-xs font-black">R$ 0,00</span>
                    </div>
                    <div class="overflow-x-auto table-wrapper">
                        <table class="w-full text-sm text-left">
                            <thead class="text-xs uppercase">
                                <tr>
                                    <th class="px-6 py-3.5">Data</th>
                                    <th class="px-6 py-3.5">Aluno</th>
                                    <th class="px-6 py-3.5">Modalidade</th>
                                    <th class="px-6 py-3.5">Pagamento & Descrição</th>
                                    <th class="px-6 py-3.5">Detalhe / Pacote</th>
                                    <th class="px-6 py-3.5 text-right">Valor</th>
                                    <th class="px-6 py-3.5 text-center">Ações</th>
                                </tr>
                            </thead>
                            <tbody id="tabela-receitas" class="divide-y divide-dolphin-border"></tbody>
                        </table>
                    </div>
                </div>
            </section>

            <!-- 3. LOJA & PRODUTOS -->
            <section id="sec-produtos" class="page-section hidden space-y-6">
                <div class="bg-dolphin-card p-6 rounded-2xl border border-dolphin-border">
                    <h3 class="text-lg font-black text-white mb-1">Venda de Produtos & Suplementos</h3>
                    <p class="text-xs text-zinc-400 mb-6">Informe o custo de aquisição e o valor de venda para cálculo automático do lucro líquido do produto.</p>

                    <form id="form-produto" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-6 gap-4 items-end">
                        <div class="lg:col-span-2">
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Nome do Produto</label>
                            <input type="text" id="prod-nome" required placeholder="Ex: Whey Protein 900g / Camiseta" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Qtd. Vendida</label>
                            <input type="number" id="prod-qtd" value="1" min="1" required class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Custo Total (R$)</label>
                            <input type="number" id="prod-custo" step="0.01" min="0" required placeholder="0,00" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Venda Total (R$)</label>
                            <input type="number" id="prod-venda" step="0.01" min="0.01" required placeholder="0,00" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Forma de Pagamento</label>
                            <select id="prod-pagamento" onchange="toggleParcelas('prod')" required class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-3 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                                <option value="Pix">Pix</option>
                                <option value="Dinheiro">Dinheiro</option>
                                <option value="Cartão">Cartão</option>
                                <option value="Pix/Dinheiro">Pix/Dinheiro</option>
                                <option value="Dinheiro/Cartão">Dinheiro/Cartão</option>
                                <option value="Pix/Cartão">Pix/Cartão</option>
                            </select>
                        </div>

                        <div id="wrap-prod-parcelas" class="hidden">
                            <label class="block text-xs font-bold uppercase text-dolphin-yellow mb-1.5">Parcelas (Cartão)</label>
                            <select id="prod-parcelas" class="w-full bg-dolphin-black border border-dolphin-yellow/50 text-white rounded-xl px-3 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                                <option value="1">1x (À vista)</option>
                                <option value="2">2x</option><option value="3">3x</option><option value="4">4x</option>
                                <option value="5">5x</option><option value="6">6x</option><option value="7">7x</option>
                                <option value="8">8x</option><option value="9">9x</option><option value="10">10x</option>
                                <option value="11">11x</option><option value="12">12x</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Data</label>
                            <input type="date" id="prod-data" required class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-3 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>

                        <div class="lg:col-span-6 flex justify-end mt-2">
                            <button type="submit" class="w-full md:w-auto bg-dolphin-yellow hover:bg-dolphin-gold text-black font-black py-3 px-8 rounded-xl transition-all flex items-center justify-center gap-2">
                                <i data-lucide="shopping-bag" class="w-5 h-5"></i> Registrar Venda
                            </button>
                        </div>
                    </form>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                    <div class="bg-dolphin-card p-4 rounded-xl border border-dolphin-border">
                        <span class="text-xs text-zinc-400 uppercase font-bold">Faturamento Bruto Loja</span>
                        <p id="prod-resumo-venda" class="text-xl font-black text-white mt-1">R$ 0,00</p>
                    </div>
                    <div class="bg-dolphin-card p-4 rounded-xl border border-dolphin-border">
                        <span class="text-xs text-zinc-400 uppercase font-bold">Custo Mercadoria (CMV)</span>
                        <p id="prod-resumo-custo" class="text-xl font-black text-rose-400 mt-1">R$ 0,00</p>
                    </div>
                    <div class="bg-dolphin-card p-4 rounded-xl border border-emerald-500/30">
                        <span class="text-xs text-zinc-400 uppercase font-bold">Lucro Líquido Produtos</span>
                        <p id="prod-resumo-lucro" class="text-xl font-black text-emerald-400 mt-1">R$ 0,00</p>
                    </div>
                </div>

                <div class="bg-dolphin-card rounded-2xl border border-dolphin-border overflow-hidden">
                    <div class="overflow-x-auto table-wrapper">
                        <table class="w-full text-sm text-left">
                            <thead class="text-xs uppercase">
                                <tr>
                                    <th class="px-6 py-3.5">Data</th>
                                    <th class="px-6 py-3.5">Produto</th>
                                    <th class="px-6 py-3.5">Pagamento</th>
                                    <th class="px-6 py-3.5 text-center">Qtd</th>
                                    <th class="px-6 py-3.5 text-right">Custo</th>
                                    <th class="px-6 py-3.5 text-right">Venda</th>
                                    <th class="px-6 py-3.5 text-right">Lucro Real</th>
                                    <th class="px-6 py-3.5 text-center">Ações</th>
                                </tr>
                            </thead>
                            <tbody id="tabela-produtos" class="divide-y divide-dolphin-border"></tbody>
                        </table>
                    </div>
                </div>
            </section>

            <!-- 4. DESPESAS DA ACADEMIA -->
            <section id="sec-despesas" class="page-section hidden space-y-6">
                <div class="bg-dolphin-card p-6 rounded-2xl border border-dolphin-border">
                    <h3 class="text-lg font-black text-white mb-1">Lançar Despesas Operacionais</h3>
                    <p class="text-xs text-zinc-400 mb-6">Controle gastos com Manutenção, Aluguel, Energia, Limpeza, Funcionários e outros.</p>

                    <form id="form-despesa" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-4 items-end">
                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Categoria de Despesa</label>
                            <select id="desp-categoria" required class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-3 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                                <option value="Funcionários">Funcionários / Folha</option>
                                <option value="Aluguel">Aluguel</option>
                                <option value="Energia">Energia Elétrica</option>
                                <option value="Manutenção">Manutenção de Equipamentos</option>
                                <option value="Limpeza">Produtos / Serviço de Limpeza</option>
                                <option value="Água / Internet">Água / Internet / Sistemas</option>
                                <option value="Outros">Outras Despesas</option>
                            </select>
                        </div>

                        <div class="lg:col-span-2">
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Descrição / Observação</label>
                            <input type="text" id="desp-desc" required placeholder="Ex: Troca de cabo de aço / Salário Instrutor" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Data</label>
                            <input type="date" id="desp-data" required class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-3 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Valor (R$)</label>
                            <input type="number" id="desp-valor" step="0.01" min="0.01" required placeholder="0,00" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>

                        <div class="lg:col-span-5 flex justify-end mt-2">
                            <button type="submit" class="w-full md:w-auto bg-rose-600 hover:bg-rose-500 text-white font-black py-3 px-8 rounded-xl transition-all flex items-center justify-center gap-2">
                                <i data-lucide="minus-circle" class="w-5 h-5"></i> Registrar Despesa
                            </button>
                        </div>
                    </form>
                </div>

                <div class="bg-dolphin-card rounded-2xl border border-dolphin-border overflow-hidden">
                    <div class="p-5 border-b border-dolphin-border flex justify-between items-center">
                        <h3 class="font-bold text-white">Despesas Registradas no Período</h3>
                        <span id="badge-total-despesas" class="px-3 py-1 rounded-full bg-rose-500/10 text-rose-400 text-xs font-black">R$ 0,00</span>
                    </div>
                    <div class="overflow-x-auto table-wrapper">
                        <table class="w-full text-sm text-left">
                            <thead class="text-xs uppercase">
                                <tr>
                                    <th class="px-6 py-3.5">Data</th>
                                    <th class="px-6 py-3.5">Categoria</th>
                                    <th class="px-6 py-3.5">Descrição</th>
                                    <th class="px-6 py-3.5 text-right">Valor</th>
                                    <th class="px-6 py-3.5 text-center">Ações</th>
                                </tr>
                            </thead>
                            <tbody id="tabela-despesas" class="divide-y divide-dolphin-border"></tbody>
                        </table>
                    </div>
                </div>
            </section>

            <!-- 5. QUADRO SOCIETÁRIO & DIVISÃO DE PRÓ-LABORE -->
            <section id="sec-socios" class="page-section hidden space-y-6">
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                    <div class="bg-dolphin-card p-6 rounded-2xl border border-dolphin-border">
                        <h3 class="text-lg font-black text-white mb-1">Quadro Societário DolphinFit</h3>
                        <p class="text-xs text-zinc-400 mb-6">Defina os sócios e suas cotas de participação. O padrão configurado é 50% / 50% sobre o Lucro Líquido Real.</p>

                        <div class="space-y-4 mb-6">
                            <div>
                                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">Nome da Academia / Empresa</label>
                                <input type="text" id="conf-gym-name" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-bold uppercase text-zinc-400 mb-1">CNPJ (Opcional para Relatórios)</label>
                                <input type="text" id="conf-gym-cnpj" placeholder="00.000.000/0001-00" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                            </div>
                        </div>

                        <div class="border-t border-dolphin-border pt-4">
                            <div class="flex justify-between items-center mb-3">
                                <span class="text-xs font-black uppercase text-dolphin-yellow">Sócios & Cotas (%)</span>
                                <button type="button" onclick="addPartnerRow()" class="text-xs bg-zinc-800 hover:bg-zinc-700 text-dolphin-yellow font-bold px-3 py-1.5 rounded-lg">+ Adicionar Sócio</button>
                            </div>
                            <div id="partners-editor-list" class="space-y-2.5"></div>
                            <p id="partners-percent-warning" class="text-xs text-zinc-400 mt-3">Soma das cotas: <strong id="partners-total-pct" class="text-dolphin-yellow">100%</strong></p>
                        </div>

                        <button onclick="saveSociosConfig()" class="mt-6 w-full bg-dolphin-yellow hover:bg-dolphin-gold text-black font-black py-3 rounded-xl transition-all">
                            Salvar Quadro Societário
                        </button>
                    </div>

                    <div class="bg-dolphin-card p-6 rounded-2xl border border-dolphin-yellow/40 flex flex-col justify-between">
                        <div>
                            <span class="px-3 py-1 rounded-full bg-dolphin-yellow/10 text-dolphin-yellow text-xs font-black uppercase">Fechamento Automático</span>
                            <h3 class="text-xl font-black text-white mt-3 mb-1">Apuração de Pró-Labore</h3>
                            <p class="text-xs text-zinc-400 mb-6">Cálculo baseado no resultado líquido do período selecionado no topo.</p>

                            <div class="bg-dolphin-black p-4 rounded-xl border border-dolphin-border space-y-2 mb-6">
                                <div class="flex justify-between text-sm">
                                    <span class="text-zinc-400">Faturamento Bruto:</span>
                                    <span id="soc-sim-bruto" class="font-bold text-white">R$ 0,00</span>
                                </div>
                                <div class="flex justify-between text-sm">
                                    <span class="text-zinc-400">(-) Despesas + Custo Produtos:</span>
                                    <span id="soc-sim-custos" class="font-bold text-rose-400">R$ 0,00</span>
                                </div>
                                <div class="flex justify-between text-base pt-2 border-t border-dolphin-border">
                                    <span class="font-bold text-dolphin-yellow">(=) Lucro Líquido Distribuível:</span>
                                    <span id="soc-sim-liquido" class="font-black text-emerald-400">R$ 0,00</span>
                                </div>
                            </div>

                            <div id="soc-cards-preview" class="space-y-3"></div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 6. RELATÓRIOS D3 & IMPRESSÃO FINAL -->
            <section id="sec-relatorios" class="page-section hidden space-y-6">
                <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 no-print bg-dolphin-card p-4 rounded-2xl border border-dolphin-border">
                    <div>
                        <h3 class="font-bold text-white">Relatório Gerencial Consolidado</h3>
                        <p class="text-xs text-zinc-400">Alterne entre <strong>Mensal</strong> e <strong>Diário</strong> no topo da página para gerar o fechamento desejado.</p>
                    </div>
                    <button onclick="window.print()" class="bg-dolphin-yellow hover:bg-dolphin-gold text-black font-black px-6 py-2.5 rounded-xl flex items-center gap-2 transition-all shadow-lg">
                        <i data-lucide="printer" class="w-5 h-5"></i> Imprimir / Salvar PDF (A4)
                    </button>
                </div>

                <div id="print-area" class="bg-dolphin-card border border-dolphin-border p-6 md:p-10 rounded-2xl mx-auto" style="max-width: 210mm;">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center border-b-2 border-dolphin-yellow pb-5 mb-6 gap-4">
                        <div>
                            <h2 id="rel-header-gym" class="text-2xl font-black text-white uppercase tracking-tight">DOLPHINFIT ACADEMIA</h2>
                            <p id="rel-header-cnpj" class="text-xs text-zinc-400 mt-0.5"></p>
                        </div>
                        <div class="sm:text-right">
                            <span id="rel-badge-tipo" class="px-3 py-1 bg-dolphin-yellow text-black text-xs font-black uppercase rounded">FECHAMENTO MENSAL</span>
                            <p id="rel-periodo-label" class="text-base font-bold text-white mt-1.5">Período: --</p>
                        </div>
                    </div>

                    <h4 class="text-xs font-black uppercase tracking-wider text-dolphin-yellow mb-2">1. Detalhamento de Receitas por Categoria</h4>
                    <table class="w-full text-sm text-left mb-6 border border-dolphin-border border-collapse">
                        <thead>
                            <tr>
                                <th class="px-4 py-2.5 border border-dolphin-border">Categoria / Modalidade</th>
                                <th class="px-4 py-2.5 border border-dolphin-border text-center w-28">Qtd. Lanç.</th>
                                <th class="px-4 py-2.5 border border-dolphin-border text-right w-40">Faturamento (R$)</th>
                            </tr>
                        </thead>
                        <tbody id="rel-tabela-receitas"></tbody>
                    </table>

                    <h4 class="text-xs font-black uppercase tracking-wider text-dolphin-yellow mb-2">2. Detalhamento de Despesas Operacionais</h4>
                    <table class="w-full text-sm text-left mb-6 border border-dolphin-border border-collapse">
                        <thead>
                            <tr>
                                <th class="px-4 py-2.5 border border-dolphin-border">Categoria de Despesa</th>
                                <th class="px-4 py-2.5 border border-dolphin-border text-center w-28">Qtd. Lanç.</th>
                                <th class="px-4 py-2.5 border border-dolphin-border text-right w-40">Valor Pago (R$)</th>
                            </tr>
                        </thead>
                        <tbody id="rel-tabela-despesas"></tbody>
                    </table>

                    <h4 class="text-xs font-black uppercase tracking-wider text-dolphin-yellow mb-2">3. Entradas por Forma de Pagamento</h4>
                    <table class="w-full text-sm text-left mb-6 border border-dolphin-border border-collapse">
                        <thead>
                            <tr>
                                <th class="px-4 py-2.5 border border-dolphin-border">Meio de Pagamento</th>
                                <th class="px-4 py-2.5 border border-dolphin-border text-center w-28">Qtd. Vendas</th>
                                <th class="px-4 py-2.5 border border-dolphin-border text-right w-40">Total Recebido (R$)</th>
                            </tr>
                        </thead>
                        <tbody id="rel-tabela-pagamentos"></tbody>
                    </table>

                    <div class="mb-6 bg-dolphin-black p-4 rounded-xl border border-dolphin-border">
                        <h4 class="text-xs font-black uppercase tracking-wider text-zinc-400 mb-2">Análise Visual D3 (Receitas x Custos x Lucro)</h4>
                        <div id="d3-report-chart" class="w-full h-44"></div>
                    </div>

                    <h4 class="text-xs font-black uppercase tracking-wider text-dolphin-yellow mb-2">4. Resumo Financeiro & Lucro Líquido</h4>
                    <table class="w-full text-sm text-left mb-6 border border-dolphin-border border-collapse">
                        <tbody>
                            <tr>
                                <td class="px-4 py-2 border border-dolphin-border text-zinc-300">(+) Faturamento Planos (Mensalidades, Diárias, Pacotes, Consultoria)</td>
                                <td class="px-4 py-2 border border-dolphin-border text-right font-semibold text-white" id="rel-dre-planos">R$ 0,00</td>
                            </tr>
                            <tr>
                                <td class="px-4 py-2 border border-dolphin-border text-zinc-300">(+) Faturamento Bruto Venda de Produtos</td>
                                <td class="px-4 py-2 border border-dolphin-border text-right font-semibold text-white" id="rel-dre-prod-bruto">R$ 0,00</td>
                            </tr>
                            <tr class="font-bold">
                                <td class="px-4 py-2.5 border border-dolphin-border text-dolphin-yellow">(=) FATURAMENTO BRUTO TOTAL</td>
                                <td class="px-4 py-2.5 border border-dolphin-border text-right text-dolphin-yellow" id="rel-dre-bruto-total">R$ 0,00</td>
                            </tr>
                            <tr>
                                <td class="px-4 py-2 border border-dolphin-border text-zinc-300">(-) Custo dos Produtos Vendidos (CMV)</td>
                                <td class="px-4 py-2 border border-dolphin-border text-right text-rose-400" id="rel-dre-cmv">R$ 0,00</td>
                            </tr>
                            <tr>
                                <td class="px-4 py-2 border border-dolphin-border text-zinc-300">(-) Despesas Operacionais (Aluguel, Energia, Funcionários, Manutenção, Limpeza)</td>
                                <td class="px-4 py-2 border border-dolphin-border text-right text-rose-400" id="rel-dre-despesas">R$ 0,00</td>
                            </tr>
                            <tr class="font-black text-base">
                                <td class="px-4 py-3 border border-dolphin-border text-emerald-400">(=) LUCRO LÍQUIDO REAL DO PERÍODO</td>
                                <td class="px-4 py-3 border border-dolphin-border text-right text-emerald-400" id="rel-dre-liquido">R$ 0,00</td>
                            </tr>
                        </tbody>
                    </table>

                    <h4 class="text-xs font-black uppercase tracking-wider text-dolphin-yellow mb-2">5. Divisão Final de Pró-Labore (Quadro Societário)</h4>
                    <table class="w-full text-sm text-left border border-dolphin-border border-collapse">
                        <thead>
                            <tr>
                                <th class="px-4 py-2 border border-dolphin-border">Sócio</th>
                                <th class="px-4 py-2 border border-dolphin-border text-center w-32">Participação</th>
                                <th class="px-4 py-2 border border-dolphin-border text-right w-40">Valor a Receber</th>
                            </tr>
                        </thead>
                        <tbody id="rel-tabela-socios"></tbody>
                    </table>

                    <div class="mt-6 pt-4 border-t border-dolphin-border flex justify-between items-center text-[11px] text-zinc-500">
                        <span>DolphinFit - Sistema de Gerenciamento</span>
                        <span id="rel-gerado-em">Gerado automaticamente</span>
                    </div>
                </div>
            </section>

            <!-- 7. AUTORIZAÇÃO DE FUNCIONÁRIOS (ADM) -->
            <section id="sec-autorizacao" class="page-section hidden space-y-6">
                <div class="bg-dolphin-card p-6 rounded-2xl border border-dolphin-border">
                    <div class="flex items-center gap-2 mb-1">
                        <i data-lucide="shield-check" class="w-5 h-5 text-dolphin-yellow"></i>
                        <h3 class="text-lg font-black text-white">Autorização de Acesso — Funcionários</h3>
                    </div>
                    <p class="text-xs text-zinc-400 mb-6">Cadastre o usuário e senha de cada funcionário. Apenas quem tiver usuário e senha cadastrados aqui poderá acessar a tela exclusiva de lançamento de pagamentos, sem acesso ao faturamento ou lucros.</p>

                    <form id="form-staff-auth" class="grid grid-cols-1 md:grid-cols-4 gap-4 items-end">
                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Nome do Funcionário</label>
                            <input type="text" id="auth-staff-name" required placeholder="Ex: Maria Clara" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Usuário de Acesso</label>
                            <input type="text" id="auth-staff-user" required placeholder="Ex: mariaclara.df" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-bold uppercase text-zinc-400 mb-1.5">Senha</label>
                            <input type="text" id="auth-staff-pass" required placeholder="Crie uma senha" class="w-full bg-dolphin-black border border-dolphin-border text-white rounded-xl px-4 py-2.5 text-sm focus:border-dolphin-yellow focus:outline-none">
                        </div>
                        <div>
                            <button type="submit" class="w-full bg-dolphin-yellow hover:bg-dolphin-gold text-black font-black py-2.5 px-5 rounded-xl transition-all flex items-center justify-center gap-2">
                                <i data-lucide="user-plus" class="w-4 h-4"></i> Autorizar Usuário
                            </button>
                        </div>
                    </form>
                </div>

                <div class="bg-dolphin-card rounded-2xl border border-dolphin-border overflow-hidden">
                    <div class="p-5 border-b border-dolphin-border flex justify-between items-center">
                        <h3 class="font-bold text-white">Funcionários Autorizados</h3>
                        <span id="badge-total-staff" class="px-3 py-1 rounded-full bg-dolphin-yellow/10 text-dolphin-yellow text-xs font-black">0 usuários</span>
                    </div>
                    <div class="overflow-x-auto table-wrapper">
                        <table class="w-full text-sm text-left">
                            <thead class="text-xs uppercase">
                                <tr>
                                    <th class="px-6 py-3.5">Funcionário</th>
                                    <th class="px-6 py-3.5">Usuário</th>
                                    <th class="px-6 py-3.5">Senha</th>
                                    <th class="px-6 py-3.5">Permissão</th>
                                    <th class="px-6 py-3.5 text-center">Revogar</th>
                                </tr>
                            </thead>
                            <tbody id="tabela-staff-auth" class="divide-y divide-dolphin-border"></tbody>
                        </table>
                    </div>
                </div>
            </section>

        </main>
    </div>

    <!-- ==========================================
         FIREBASE SDK & LÓGICA DO SISTEMA
         ========================================== -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { 
            getAuth, 
            GoogleAuthProvider, 
            signInWithPopup, 
            onAuthStateChanged, 
            signOut 
        } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { 
            getFirestore, 
            collection, 
            doc, 
            addDoc, 
            setDoc, 
            deleteDoc, 
            getDocs,
            query,
            where,
            onSnapshot 
        } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        const firebaseConfig = typeof __firebase_config !== 'undefined' 
            ? JSON.parse(__firebase_config) 
            : {
                apiKey: "AIzaSyDEPiRtvVBLMbXBvW8OiZpb0oMnWT6jHek",
                authDomain: "powfit-club-system.firebaseapp.com",
                projectId: "powfit-club-system",
                storageBucket: "powfit-club-system.firebasestorage.app",
                messagingSenderId: "647514349670",
                appId: "1:647514349670:web:5d3483c06939cf20798da7"
            };

        const appId = typeof __app_id !== 'undefined' ? __app_id : 'powfit-club-system';

        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);

        let currentUser = null;
        let activeStaffSession = null;
        let allRecords = [];
        let authorizedStaff = [];
        let staffSessionRecordIds = new Set();
        let filterMode = 'mensal';
        const todayStr = new Date().toISOString().split('T')[0];
        let selectedMonth = todayStr.slice(0, 7);
        let selectedDay = todayStr;

        let gymSettings = {
            gymName: 'DolphinFit Academia',
            cnpj: '',
            partners: [
                { name: 'Sócio 1', percentage: 50 },
                { name: 'Sócio 2', percentage: 50 }
            ]
        };

        let unsubRecords = null;
        let unsubSettings = null;
        let unsubStaff = null;
        let unsubStaffRecordsSync = null;

        const formatBRL = (val) => new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(val || 0);
        const formatDateBR = (iso) => {
            if (!iso) return '-';
            const [y, m, d] = iso.split('-');
            return `${d}/${m}/${y}`;
        };

        document.getElementById('filtro-mes').value = selectedMonth;
        document.getElementById('filtro-dia').value = selectedDay;
        document.getElementById('rec-data').value = todayStr;
        document.getElementById('prod-data').value = todayStr;
        document.getElementById('desp-data').value = todayStr;
        document.getElementById('stf-data').value = todayStr;

        window.showModal = (title, msg, isConfirm = false) => {
            return new Promise((resolve) => {
                const modal = document.getElementById('custom-modal');
                const btnCancel = document.getElementById('modal-cancel');
                const btnOk = document.getElementById('modal-ok');

                document.getElementById('modal-title').textContent = title;
                document.getElementById('modal-msg').textContent = msg;
                btnCancel.classList.toggle('hidden', !isConfirm);
                modal.classList.remove('hidden');

                const close = (result) => {
                    modal.classList.add('hidden');
                    btnOk.onclick = null;
                    btnCancel.onclick = null;
                    resolve(result);
                };

                btnOk.onclick = () => close(true);
                btnCancel.onclick = () => close(false);
            });
        };

        // ==========================================
        // TELA DE LOGIN: ADM VS FUNCIONÁRIO
        // ==========================================
        window.switchLoginTab = (tab) => {
            const btnAdm = document.getElementById('tab-login-adm');
            const btnStaff = document.getElementById('tab-login-staff');
            const panelAdm = document.getElementById('panel-login-adm');
            const panelStaff = document.getElementById('panel-login-staff');

            if (tab === 'adm') {
                btnAdm.className = 'py-2 rounded-lg text-xs font-black uppercase transition-all bg-dolphin-yellow text-black';
                btnStaff.className = 'py-2 rounded-lg text-xs font-black uppercase transition-all text-zinc-400 hover:text-white';
                panelAdm.classList.remove('hidden');
                panelStaff.classList.add('hidden');
            } else {
                btnStaff.className = 'py-2 rounded-lg text-xs font-black uppercase transition-all bg-dolphin-yellow text-black';
                btnAdm.className = 'py-2 rounded-lg text-xs font-black uppercase transition-all text-zinc-400 hover:text-white';
                panelStaff.classList.remove('hidden');
                panelAdm.classList.add('hidden');
            }
            document.getElementById('staff-login-error').classList.add('hidden');
        };

        document.getElementById('panel-login-staff').addEventListener('submit', async (e) => {
            e.preventDefault();
            const username = document.getElementById('staff-login-user').value.trim().toLowerCase();
            const password = document.getElementById('staff-login-pass').value;
            const errEl = document.getElementById('staff-login-error');
            errEl.classList.add('hidden');

            try {
                const snap = await getDocs(collection(db, 'artifacts', appId, 'authorized_staff'));
                let matched = null;
                snap.forEach((docItem) => {
                    const data = docItem.data();
                    if ((data.username || '').toLowerCase() === username && data.password === password) {
                        matched = { id: docItem.id, ...data };
                    }
                });

                if (!matched || !matched.adminUid) {
                    errEl.textContent = "Acesso negado: usuário ou senha inválidos ou não autorizados pelo ADM.";
                    errEl.classList.remove('hidden');
                    return;
                }

                activeStaffSession = {
                    name: matched.name || matched.username,
                    username: matched.username,
                    adminUid: matched.adminUid,
                    gymName: matched.gymName || 'DolphinFit Academia'
                };
                sessionStorage.setItem('dolphinfit_staff_session', JSON.stringify(activeStaffSession));
                enterStaffPortal();
            } catch (err) {
                console.error("Erro ao validar login de funcionário:", err);
                errEl.textContent = "Não foi possível validar o acesso agora. Tente novamente.";
                errEl.classList.remove('hidden');
            }
        });

        const renderStaffSessionTable = (recordsList) => {
            const tbody = document.getElementById('staff-session-table');
            const myItems = recordsList.filter(r => staffSessionRecordIds.has(r.id));

            if (!myItems.length) {
                tbody.innerHTML = `<tr><td colspan="5" class="px-4 py-5 text-center text-zinc-500">Nenhum lançamento ativo nesta sessão.</td></tr>`;
                return;
            }

            tbody.innerHTML = myItems.map(item => {
                const isProd = item.kind === 'product';
                const ref = isProd ? `Produto (${item.quantity || 1}x)` : (item.student || '-');
                const desc = isProd ? (item.productName || '-') : `${item.category || ''} (${item.detail || ''})`;
                const payBase = `${item.paymentMethod || 'Pix'}${item.paymentMethod === 'Cartão' ? ` (${item.installments || 1}x)` : ''}`;
                const payDesc = item.paymentDescription ? `<div class="text-xs text-zinc-300 mt-0.5">${item.paymentDescription}</div>` : '';
                return `
                    <tr>
                        <td class="px-4 py-3 text-zinc-400 whitespace-nowrap">${formatDateBR(item.date)}</td>
                        <td class="px-4 py-3 font-bold text-white">${ref}</td>
                        <td class="px-4 py-3 text-zinc-300">${desc}</td>
                        <td class="px-4 py-3 text-dolphin-yellow font-semibold">${payBase}${payDesc}</td>
                        <td class="px-4 py-3 text-right font-black text-emerald-400">${formatBRL(item.amount)}</td>
                    </tr>
                `;
            }).join('');
        };

        const subscribeStaffRecordsSync = (adminUid) => {
            if (unsubStaffRecordsSync) unsubStaffRecordsSync();
            if (!adminUid) return;

            const recCol = collection(db, 'artifacts', appId, 'users', adminUid, 'records');
            unsubStaffRecordsSync = onSnapshot(recCol, (snap) => {
                const currentDocs = [];
                const currentIds = new Set();
                snap.forEach(d => {
                    currentIds.add(d.id);
                    currentDocs.push({ id: d.id, ...d.data() });
                });
                currentDocs.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));

                const removedCount = [...staffSessionRecordIds].filter(id => !currentIds.has(id)).length;
                if (removedCount > 0) {
                    [...staffSessionRecordIds].forEach(id => {
                        if (!currentIds.has(id)) staffSessionRecordIds.delete(id);
                    });
                    const notice = document.getElementById('staff-removed-notice');
                    notice.textContent = removedCount === 1
                        ? "1 lançamento foi removido pela administração e retirado da sua lista."
                        : `${removedCount} lançamentos foram removidos pela administração e retirados da sua lista.`;
                    notice.classList.remove('hidden');
                    setTimeout(() => notice.classList.add('hidden'), 4500);
                }

                renderStaffSessionTable(currentDocs);
            }, (err) => {
                console.error("Erro ao sincronizar lançamentos do funcionário:", err);
            });
        };

        const enterStaffPortal = () => {
            if (!activeStaffSession) return;
            document.getElementById('login-screen').classList.add('hidden');
            document.getElementById('app-container').classList.add('hidden');
            document.getElementById('staff-container').classList.remove('hidden');
            document.getElementById('staff-gym-name').textContent = activeStaffSession.gymName || 'DolphinFit Academia';
            document.getElementById('staff-logged-name').textContent = activeStaffSession.name;
            subscribeStaffRecordsSync(activeStaffSession.adminUid);
            lucide.createIcons();
        };

        window.logoutStaff = () => {
            if (unsubStaffRecordsSync) unsubStaffRecordsSync();
            staffSessionRecordIds.clear();
            activeStaffSession = null;
            sessionStorage.removeItem('dolphinfit_staff_session');
            document.getElementById('staff-container').classList.add('hidden');
            document.getElementById('login-screen').classList.remove('hidden');
            document.getElementById('panel-login-staff').reset();
            lucide.createIcons();
        };

        window.toggleStaffEntryFields = () => {
            const tipo = document.getElementById('stf-tipo').value;
            const wrapPlano = document.getElementById('stf-wrap-plano-campos');
            const wrapProd = document.getElementById('stf-wrap-prod-campos');
            if (tipo === 'plano') {
                wrapPlano.classList.remove('hidden');
                wrapProd.classList.add('hidden');
            } else {
                wrapPlano.classList.add('hidden');
                wrapProd.classList.remove('hidden');
            }
        };

        window.toggleStaffModalidadeExtra = () => {
            const mod = document.getElementById('stf-modalidade').value;
            const selPeriodo = document.getElementById('stf-periodo');
            if (mod === 'Mensalidade') selPeriodo.value = 'Mensal (1 mês)';
            else if (mod === 'Diária') selPeriodo.value = 'Diária Avulsa';
            else if (mod === 'Pacote') selPeriodo.value = 'Trimestral (3 meses)';
            else if (mod === 'Consultoria') selPeriodo.value = 'Protocolo / Consultoria';
        };

        document.getElementById('form-staff-entry').addEventListener('submit', async (e) => {
            e.preventDefault();
            if (!activeStaffSession || !activeStaffSession.adminUid) return;

            const tipo = document.getElementById('stf-tipo').value;
            const date = document.getElementById('stf-data').value;
            const payMethod = document.getElementById('stf-pagamento').value;
            const payDesc = document.getElementById('stf-pagamento-desc').value.trim();
            const installments = payMethod === 'Cartão' ? (parseInt(document.getElementById('stf-parcelas').value) || 1) : 1;
            const amount = parseFloat(document.getElementById('stf-valor').value);

            try {
                let createdRef = null;

                if (tipo === 'plano') {
                    const aluno = document.getElementById('stf-aluno').value.trim();
                    const modalidade = document.getElementById('stf-modalidade').value;
                    const periodo = document.getElementById('stf-periodo').value;
                    if (!aluno) {
                        await window.showModal("Campo Obrigatório", "Informe o nome do aluno.");
                        return;
                    }

                    createdRef = await addDoc(collection(db, 'artifacts', appId, 'users', activeStaffSession.adminUid, 'records'), {
                        kind: 'income',
                        student: aluno,
                        category: modalidade,
                        detail: periodo,
                        paymentMethod: payMethod,
                        paymentDescription: payDesc,
                        installments: installments,
                        date: date,
                        amount: amount,
                        launchedByStaff: activeStaffSession.username,
                        createdAt: Date.now()
                    });
                } else {
                    const prodNome = document.getElementById('stf-produto').value.trim();
                    const qtd = parseInt(document.getElementById('stf-qtd').value) || 1;
                    if (!prodNome) {
                        await window.showModal("Campo Obrigatório", "Informe qual foi o produto vendido.");
                        return;
                    }

                    createdRef = await addDoc(collection(db, 'artifacts', appId, 'users', activeStaffSession.adminUid, 'records'), {
                        kind: 'product',
                        productName: prodNome,
                        quantity: qtd,
                        cost: 0,
                        amount: amount,
                        profit: amount,
                        paymentMethod: payMethod,
                        paymentDescription: payDesc,
                        installments: installments,
                        date: date,
                        launchedByStaff: activeStaffSession.username,
                        createdAt: Date.now()
                    });
                }

                if (createdRef && createdRef.id) {
                    staffSessionRecordIds.add(createdRef.id);
                }

                const fb = document.getElementById('staff-feedback');
                fb.textContent = `Pagamento de ${formatBRL(amount)} registrado com sucesso!`;
                fb.classList.remove('hidden');
                setTimeout(() => fb.classList.add('hidden'), 3500);

                e.target.reset();
                document.getElementById('stf-data').value = todayStr;
                document.getElementById('stf-qtd').value = 1;
                toggleStaffEntryFields();
                toggleParcelas('stf');
            } catch (err) {
                console.error("Erro ao lançar pagamento pelo funcionário:", err);
                await window.showModal("Erro", "Não foi possível registrar o pagamento.");
            }
        });

        // ==========================================
        // NAVEGAÇÃO E FILTROS
        // ==========================================
        window.navigate = (sectionId) => {
            document.querySelectorAll('.page-section').forEach(s => s.classList.add('hidden'));
            document.getElementById(`sec-${sectionId}`).classList.remove('hidden');

            document.querySelectorAll('.nav-btn').forEach(btn => {
                if (btn.dataset.target === sectionId) {
                    btn.classList.add('bg-dolphin-yellow', 'text-black', 'font-black');
                    btn.classList.remove('text-zinc-400', 'hover:bg-zinc-900', 'hover:text-white');
                } else {
                    btn.classList.remove('bg-dolphin-yellow', 'text-black', 'font-black');
                    btn.classList.add('text-zinc-400', 'hover:bg-zinc-900', 'hover:text-white');
                }
            });

            const titles = {
                dashboard: 'Visão Geral',
                receitas: 'Entradas & Planos',
                produtos: 'Loja & Produtos',
                despesas: 'Despesas Operacionais',
                socios: 'Quadro Societário & Pró-Labore',
                relatorios: 'Relatórios D3 & Fechamento',
                autorizacao: 'Autorização de Funcionários'
            };
            document.getElementById('page-title').textContent = titles[sectionId] || 'DolphinFit';

            const sidebar = document.getElementById('sidebar');
            if (window.innerWidth < 1024) {
                sidebar.classList.add('hidden');
            }

            renderAll();
        };

        window.toggleMobileMenu = () => {
            const sidebar = document.getElementById('sidebar');
            sidebar.classList.toggle('hidden');
            sidebar.classList.toggle('flex');
        };

        window.setFilterMode = (mode) => {
            filterMode = mode;
            const btnM = document.getElementById('btn-modo-mensal');
            const btnD = document.getElementById('btn-modo-diario');
            const wrapM = document.getElementById('wrap-filtro-mes');
            const wrapD = document.getElementById('wrap-filtro-dia');

            if (mode === 'mensal') {
                btnM.className = 'px-3 py-1.5 rounded-lg text-xs font-bold uppercase transition-all bg-dolphin-yellow text-black';
                btnD.className = 'px-3 py-1.5 rounded-lg text-xs font-bold uppercase transition-all text-zinc-400 hover:text-white';
                wrapM.classList.remove('hidden');
                wrapD.classList.add('hidden');
            } else {
                btnD.className = 'px-3 py-1.5 rounded-lg text-xs font-bold uppercase transition-all bg-dolphin-yellow text-black';
                btnM.className = 'px-3 py-1.5 rounded-lg text-xs font-bold uppercase transition-all text-zinc-400 hover:text-white';
                wrapD.classList.remove('hidden');
                wrapM.classList.add('hidden');
            }
            renderAll();
        };

        document.getElementById('filtro-mes').addEventListener('change', (e) => {
            selectedMonth = e.target.value;
            renderAll();
        });

        document.getElementById('filtro-dia').addEventListener('change', (e) => {
            selectedDay = e.target.value;
            renderAll();
        });

        window.togglePacoteField = () => {
            const cat = document.getElementById('rec-categoria').value;
            const input = document.getElementById('rec-detalhe');
            if (cat === 'Pacote') {
                input.placeholder = 'Ex: Trimestral / Semestral / Anual';
            } else if (cat === 'Consultoria') {
                input.placeholder = 'Ex: Protocolo Hipertrofia / Dieta';
            } else if (cat === 'Diária') {
                input.placeholder = 'Ex: Treino Avulso';
            } else {
                input.placeholder = 'Ex: Musculação Livre';
            }
        };

        window.toggleParcelas = (prefix) => {
            const method = document.getElementById(`${prefix}-pagamento`).value;
            const wrap = document.getElementById(`wrap-${prefix}-parcelas`);
            if (method === 'Cartão') {
                wrap.classList.remove('hidden');
            } else {
                wrap.classList.add('hidden');
            }
        };

        const formatPaymentBadge = (item) => {
            const method = item.paymentMethod || 'Pix';
            let badge = '';
            if (method === 'Cartão') {
                const inst = item.installments || 1;
                badge = `<span class="px-2 py-0.5 rounded text-xs font-bold bg-sky-500/15 text-sky-400 border border-sky-500/30">Cartão (${inst}x)</span>`;
            } else if (method === 'Dinheiro') {
                badge = `<span class="px-2 py-0.5 rounded text-xs font-bold bg-emerald-500/15 text-emerald-400 border border-emerald-500/30">Dinheiro</span>`;
            } else if (method.includes('/')) {
                badge = `<span class="px-2 py-0.5 rounded text-xs font-bold bg-dolphin-yellow/15 text-dolphin-yellow border border-dolphin-yellow/30">${method}</span>`;
            } else {
                badge = `<span class="px-2 py-0.5 rounded text-xs font-bold bg-purple-500/15 text-purple-400 border border-purple-500/30">Pix</span>`;
            }

            if (item.paymentDescription) {
                return `<div>${badge}<div class="text-xs text-zinc-300 mt-1">${item.paymentDescription}</div></div>`;
            }
            return badge;
        };

        // ==========================================
        // LOGIN GOOGLE & SESSÃO DO ADM
        // ==========================================
        document.getElementById('btn-google-login').addEventListener('click', async () => {
            const statusEl = document.getElementById('login-status');
            statusEl.classList.remove('hidden');
            try {
                const provider = new GoogleAuthProvider();
                await signInWithPopup(auth, provider);
            } catch (error) {
                console.error("Erro no login Google:", error);
                statusEl.classList.add('hidden');
                await window.showModal(
                    "Erro no Login Google", 
                    "Verifique se o domínio está autorizado no Firebase Authentication ou se os pop-ups estão permitidos no navegador."
                );
            }
        });

        document.getElementById('btn-logout').addEventListener('click', async () => {
            const confirmOut = await window.showModal("Sair do Sistema", "Deseja encerrar sua sessão na DolphinFit?", true);
            if (confirmOut) {
                await signOut(auth);
            }
        });

        onAuthStateChanged(auth, (user) => {
            const loginScreen = document.getElementById('login-screen');
            const appContainer = document.getElementById('app-container');

            if (user) {
                currentUser = user;
                activeStaffSession = null;
                sessionStorage.removeItem('dolphinfit_staff_session');
                document.getElementById('staff-container').classList.add('hidden');

                document.getElementById('user-name').textContent = user.displayName || 'Gestor DolphinFit';
                document.getElementById('user-email').textContent = user.email || 'Conta Google Conectada';

                if (user.photoURL) {
                    const avatar = document.getElementById('user-avatar');
                    avatar.src = user.photoURL;
                    avatar.classList.remove('hidden');
                    document.getElementById('user-avatar-fallback').classList.add('hidden');
                }

                loginScreen.classList.add('hidden');
                appContainer.classList.remove('hidden');
                subscribeFirestoreData(user.uid);
            } else {
                currentUser = null;
                if (unsubRecords) unsubRecords();
                if (unsubSettings) unsubSettings();
                if (unsubStaff) unsubStaff();
                appContainer.classList.add('hidden');

                const savedStaff = sessionStorage.getItem('dolphinfit_staff_session');
                if (savedStaff) {
                    try {
                        activeStaffSession = JSON.parse(savedStaff);
                        enterStaffPortal();
                        return;
                    } catch (_) {}
                }
                loginScreen.classList.remove('hidden');
            }
            lucide.createIcons();
        });

        // ==========================================
        // FIRESTORE (ADM)
        // ==========================================
        const subscribeFirestoreData = (uid) => {
            if (!uid) return;

            const settingsDoc = doc(db, 'artifacts', appId, 'users', uid, 'settings', 'dolphinfit_config');
            unsubSettings = onSnapshot(settingsDoc, (snap) => {
                if (snap.exists()) {
                    gymSettings = { ...gymSettings, ...snap.data() };
                }
                applySettingsUI();
                renderAll();
            }, (error) => console.error("Erro ao ler configurações:", error));

            const recordsCol = collection(db, 'artifacts', appId, 'users', uid, 'records');
            unsubRecords = onSnapshot(recordsCol, (snapshot) => {
                allRecords = [];
                snapshot.forEach((docItem) => {
                    allRecords.push({ id: docItem.id, ...docItem.data() });
                });
                allRecords.sort((a, b) => (b.date || '').localeCompare(a.date || '') || (b.createdAt || 0) - (a.createdAt || 0));
                renderAll();
            }, (error) => console.error("Erro ao ler registros:", error));

            const staffQuery = query(collection(db, 'artifacts', appId, 'authorized_staff'), where('adminUid', '==', uid));
            unsubStaff = onSnapshot(staffQuery, (snapshot) => {
                authorizedStaff = [];
                snapshot.forEach((docItem) => {
                    authorizedStaff.push({ id: docItem.id, ...docItem.data() });
                });
                renderStaffTable();
            }, (error) => console.error("Erro ao ler funcionários autorizados:", error));
        };

        document.getElementById('form-staff-auth').addEventListener('submit', async (e) => {
            e.preventDefault();
            if (!currentUser) return;

            const name = document.getElementById('auth-staff-name').value.trim();
            const username = document.getElementById('auth-staff-user').value.trim().toLowerCase();
            const password = document.getElementById('auth-staff-pass').value;

            if (!name || !username || !password) return;

            const exists = authorizedStaff.some(s => (s.username || '').toLowerCase() === username);
            if (exists) {
                await window.showModal("Usuário Já Existe", `O usuário "${username}" já está cadastrado.`);
                return;
            }

            try {
                await addDoc(collection(db, 'artifacts', appId, 'authorized_staff'), {
                    name,
                    username,
                    password,
                    adminUid: currentUser.uid,
                    gymName: gymSettings.gymName || 'DolphinFit Academia',
                    createdAt: Date.now()
                });
                e.target.reset();
            } catch (err) {
                console.error("Erro ao autorizar funcionário:", err);
                await window.showModal(
                    "Erro",
                    `Não foi possível cadastrar o funcionário (${err.code || err.message || "verifique as regras do Firestore"}).`
                );
            }
        });

        window.revokeStaffAccess = async (staffDocId) => {
            if (!currentUser) return;
            const ok = await window.showModal("Revogar Acesso", "Deseja remover a permissão de entrada deste funcionário?", true);
            if (ok) {
                await deleteDoc(doc(db, 'artifacts', appId, 'authorized_staff', staffDocId));
            }
        };

        const renderStaffTable = () => {
            const tbody = document.getElementById('tabela-staff-auth');
            document.getElementById('badge-total-staff').textContent = `${authorizedStaff.length} ${authorizedStaff.length === 1 ? 'usuário' : 'usuários'}`;

            if (!authorizedStaff.length) {
                tbody.innerHTML = `<tr><td colspan="5" class="px-6 py-6 text-center text-zinc-500">Nenhum funcionário autorizado ainda. Cadastre um usuário e senha acima.</td></tr>`;
                return;
            }

            tbody.innerHTML = authorizedStaff.map(st => `
                <tr>
                    <td class="px-6 py-3.5 font-bold text-white">${st.name}</td>
                    <td class="px-6 py-3.5 text-dolphin-yellow font-semibold">${st.username}</td>
                    <td class="px-6 py-3.5 font-mono text-zinc-300">${st.password}</td>
                    <td class="px-6 py-3.5"><span class="px-2.5 py-1 rounded-lg text-xs font-bold bg-sky-500/15 text-sky-400">Lançar Pagamentos</span></td>
                    <td class="px-6 py-3.5 text-center">
                        <button onclick="revokeStaffAccess('${st.id}')" class="text-rose-400 hover:text-rose-300 p-1.5 rounded-lg hover:bg-rose-500/10" title="Revogar acesso">
                            <i data-lucide="user-x" class="w-4 h-4"></i>
                        </button>
                    </td>
                </tr>
            `).join('');
            lucide.createIcons();
        };

        // ==========================================
        // SALVAR LANÇAMENTOS DO ADM NO FIRESTORE
        // ==========================================
        document.getElementById('form-receita').addEventListener('submit', async (e) => {
            e.preventDefault();
            if (!currentUser) return;

            const payMethod = document.getElementById('rec-pagamento').value;
            const payDesc = document.getElementById('rec-pagamento-desc').value.trim();
            const installments = payMethod === 'Cartão' ? (parseInt(document.getElementById('rec-parcelas').value) || 1) : 1;

            const record = {
                kind: 'income',
                student: document.getElementById('rec-aluno').value.trim(),
                category: document.getElementById('rec-categoria').value,
                detail: document.getElementById('rec-detalhe').value.trim() || document.getElementById('rec-categoria').value,
                paymentMethod: payMethod,
                paymentDescription: payDesc,
                installments: installments,
                date: document.getElementById('rec-data').value,
                amount: parseFloat(document.getElementById('rec-valor').value),
                createdAt: Date.now()
            };

            try {
                await addDoc(collection(db, 'artifacts', appId, 'users', currentUser.uid, 'records'), record);
                e.target.reset();
                document.getElementById('rec-data').value = todayStr;
                toggleParcelas('rec');
            } catch (err) {
                console.error(err);
                await window.showModal("Erro", "Não foi possível salvar o lançamento.");
            }
        });

        document.getElementById('form-produto').addEventListener('submit', async (e) => {
            e.preventDefault();
            if (!currentUser) return;

            const cost = parseFloat(document.getElementById('prod-custo').value) || 0;
            const sale = parseFloat(document.getElementById('prod-venda').value) || 0;
            const payMethod = document.getElementById('prod-pagamento').value;
            const installments = payMethod === 'Cartão' ? (parseInt(document.getElementById('prod-parcelas').value) || 1) : 1;

            const record = {
                kind: 'product',
                productName: document.getElementById('prod-nome').value.trim(),
                quantity: parseInt(document.getElementById('prod-qtd').value) || 1,
                cost: cost,
                amount: sale,
                profit: sale - cost,
                paymentMethod: payMethod,
                installments: installments,
                date: document.getElementById('prod-data').value,
                createdAt: Date.now()
            };

            try {
                await addDoc(collection(db, 'artifacts', appId, 'users', currentUser.uid, 'records'), record);
                e.target.reset();
                document.getElementById('prod-qtd').value = 1;
                document.getElementById('prod-data').value = todayStr;
                toggleParcelas('prod');
            } catch (err) {
                console.error(err);
                await window.showModal("Erro", "Não foi possível salvar a venda do produto.");
            }
        });

        document.getElementById('form-despesa').addEventListener('submit', async (e) => {
            e.preventDefault();
            if (!currentUser) return;

            const record = {
                kind: 'expense',
                category: document.getElementById('desp-categoria').value,
                description: document.getElementById('desp-desc').value.trim(),
                date: document.getElementById('desp-data').value,
                amount: parseFloat(document.getElementById('desp-valor').value),
                createdAt: Date.now()
            };

            try {
                await addDoc(collection(db, 'artifacts', appId, 'users', currentUser.uid, 'records'), record);
                e.target.reset();
                document.getElementById('desp-data').value = todayStr;
            } catch (err) {
                console.error(err);
                await window.showModal("Erro", "Não foi possível registrar a despesa.");
            }
        });

        window.deleteRecord = async (id) => {
            if (!currentUser) return;
            const ok = await window.showModal("Excluir Registro", "Tem certeza que deseja apagar este lançamento permanentemente?", true);
            if (ok) {
                await deleteDoc(doc(db, 'artifacts', appId, 'users', currentUser.uid, 'records', id));
            }
        };

        // ==========================================
        // QUADRO SOCIETÁRIO
        // ==========================================
        const applySettingsUI = () => {
            document.getElementById('gym-name-display').textContent = gymSettings.gymName || 'DolphinFit Academia';
            document.getElementById('conf-gym-name').value = gymSettings.gymName || '';
            document.getElementById('conf-gym-cnpj').value = gymSettings.cnpj || '';

            const container = document.getElementById('partners-editor-list');
            container.innerHTML = '';
            (gymSettings.partners || []).forEach((p) => {
                container.innerHTML += `
                    <div class="flex items-center gap-2 partner-row">
                        <input type="text" value="${p.name}" placeholder="Nome do Sócio" class="partner-name flex-1 bg-dolphin-black border border-dolphin-border text-white rounded-xl px-3 py-2 text-sm focus:border-dolphin-yellow focus:outline-none">
                        <div class="flex items-center bg-dolphin-black border border-dolphin-border rounded-xl px-3 py-2 w-28">
                            <input type="number" value="${p.percentage}" min="0" max="100" step="0.1" oninput="updatePartnerPctSum()" class="partner-pct w-full bg-transparent text-dolphin-yellow font-bold text-sm text-right focus:outline-none">
                            <span class="text-zinc-500 text-xs ml-1">%</span>
                        </div>
                        ${gymSettings.partners.length > 1 ? `
                        <button type="button" onclick="removePartnerRow(this)" class="p-2 text-rose-400 hover:bg-rose-500/10 rounded-lg">
                            <i data-lucide="trash-2" class="w-4 h-4"></i>
                        </button>` : ''}
                    </div>
                `;
            });
            updatePartnerPctSum();
            lucide.createIcons();
        };

        window.addPartnerRow = () => {
            const container = document.getElementById('partners-editor-list');
            const count = container.querySelectorAll('.partner-row').length + 1;
            const div = document.createElement('div');
            div.className = 'flex items-center gap-2 partner-row';
            div.innerHTML = `
                <input type="text" value="Sócio ${count}" placeholder="Nome do Sócio" class="partner-name flex-1 bg-dolphin-black border border-dolphin-border text-white rounded-xl px-3 py-2 text-sm focus:border-dolphin-yellow focus:outline-none">
                <div class="flex items-center bg-dolphin-black border border-dolphin-border rounded-xl px-3 py-2 w-28">
                    <input type="number" value="0" min="0" max="100" step="0.1" oninput="updatePartnerPctSum()" class="partner-pct w-full bg-transparent text-dolphin-yellow font-bold text-sm text-right focus:outline-none">
                    <span class="text-zinc-500 text-xs ml-1">%</span>
                </div>
                <button type="button" onclick="removePartnerRow(this)" class="p-2 text-rose-400 hover:bg-rose-500/10 rounded-lg">
                    <i data-lucide="trash-2" class="w-4 h-4"></i>
                </button>
            `;
            container.appendChild(div);
            updatePartnerPctSum();
            lucide.createIcons();
        };

        window.removePartnerRow = (btn) => {
            btn.closest('.partner-row').remove();
            updatePartnerPctSum();
        };

        window.updatePartnerPctSum = () => {
            let sum = 0;
            document.querySelectorAll('.partner-pct').forEach(inp => {
                sum += parseFloat(inp.value) || 0;
            });
            const el = document.getElementById('partners-total-pct');
            el.textContent = `${sum.toFixed(1).replace('.0', '')}%`;
            el.className = Math.abs(sum - 100) < 0.01 ? 'text-emerald-400 font-bold' : 'text-rose-400 font-bold';
        };

        window.saveSociosConfig = async () => {
            if (!currentUser) return;
            const partners = [];
            let sum = 0;
            document.querySelectorAll('.partner-row').forEach(row => {
                const name = row.querySelector('.partner-name').value.trim() || 'Sócio';
                const pct = parseFloat(row.querySelector('.partner-pct').value) || 0;
                sum += pct;
                partners.push({ name, percentage: pct });
            });

            if (Math.abs(sum - 100) > 0.1) {
                await window.showModal("Percentual Inválido", `A soma das cotas dos sócios deve ser exatamente 100%. Atualmente está em ${sum}%.`);
                return;
            }

            gymSettings.gymName = document.getElementById('conf-gym-name').value.trim() || 'DolphinFit Academia';
            gymSettings.cnpj = document.getElementById('conf-gym-cnpj').value.trim();
            gymSettings.partners = partners;

            await setDoc(doc(db, 'artifacts', appId, 'users', currentUser.uid, 'settings', 'dolphinfit_config'), gymSettings);
            await window.showModal("Salvo com Sucesso", "Os dados da academia e do quadro societário foram atualizados.");
        };

        // ==========================================
        // GRÁFICOS D3.JS
        // ==========================================
        const drawD3Chart = (containerId, dataItems) => {
            const container = document.getElementById(containerId);
            if (!container) return;
            container.innerHTML = '';

            const width = container.clientWidth || 500;
            const height = container.clientHeight || 220;
            const margin = { top: 20, right: 20, bottom: 35, left: 65 };
            const innerW = width - margin.left - margin.right;
            const innerH = height - margin.top - margin.bottom;

            if (innerW <= 0 || innerH <= 0) return;

            const svg = d3.select(container)
                .append('svg')
                .attr('width', '100%')
                .attr('height', height)
                .attr('viewBox', `0 0 ${width} ${height}`);

            const g = svg.append('g').attr('transform', `translate(${margin.left},${margin.top})`);

            const x = d3.scaleBand()
                .domain(dataItems.map(d => d.label))
                .range([0, innerW])
                .padding(0.35);

            const maxVal = d3.max(dataItems, d => d.value) || 100;
            const y = d3.scaleLinear()
                .domain([0, maxVal * 1.15])
                .range([innerH, 0]);

            g.append('g')
                .attr('transform', `translate(0,${innerH})`)
                .call(d3.axisBottom(x))
                .selectAll('text')
                .attr('fill', '#a1a1aa')
                .style('font-size', '11px')
                .style('font-weight', '600');

            g.append('g')
                .call(d3.axisLeft(y).ticks(4).tickFormat(d => `R$${d}`))
                .selectAll('text')
                .attr('fill', '#71717a')
                .style('font-size', '10px');

            g.selectAll('.domain, .tick line').attr('stroke', '#27272a');

            g.selectAll('.bar')
                .data(dataItems)
                .enter()
                .append('rect')
                .attr('x', d => x(d.label))
                .attr('y', d => y(Math.max(0, d.value)))
                .attr('width', x.bandwidth())
                .attr('height', d => innerH - y(Math.max(0, d.value)))
                .attr('rx', 6)
                .attr('fill', d => d.color);

            g.selectAll('.label')
                .data(dataItems)
                .enter()
                .append('text')
                .attr('x', d => x(d.label) + x.bandwidth() / 2)
                .attr('y', d => y(Math.max(0, d.value)) - 6)
                .attr('text-anchor', 'middle')
                .attr('fill', '#ffffff')
                .style('font-size', '10px')
                .style('font-weight', '700')
                .text(d => d.value > 0 ? formatBRL(d.value) : '');
        };

        // ==========================================
        // CÁLCULOS AUTOMÁTICOS E RENDERIZAÇÃO GERAL
        // ==========================================
        const renderAll = () => {
            const filtered = allRecords.filter(r => {
                if (!r.date) return false;
                if (filterMode === 'mensal') return r.date.startsWith(selectedMonth);
                return r.date === selectedDay;
            });

            let totMensalidade = 0, qtdMensalidade = 0;
            let totDiaria = 0, qtdDiaria = 0;
            let totPacote = 0, qtdPacote = 0;
            let totConsultoria = 0, qtdConsultoria = 0;

            let totProdVenda = 0, totProdCusto = 0, qtdProdutos = 0;
            let totDespesas = 0;
            const despesasPorCat = {};

            const pagamentosStats = {
                'Pix': { total: 0, count: 0 },
                'Dinheiro': { total: 0, count: 0 },
                'Cartão': { total: 0, count: 0 },
                'Pix/Dinheiro': { total: 0, count: 0 },
                'Dinheiro/Cartão': { total: 0, count: 0 },
                'Pix/Cartão': { total: 0, count: 0 }
            };

            const rowsReceitas = [];
            const rowsProdutos = [];
            const rowsDespesas = [];
            const rowsRecent = [];

            filtered.forEach((item, index) => {
                if (item.kind === 'income') {
                    const val = Number(item.amount) || 0;
                    if (item.category === 'Mensalidade') { totMensalidade += val; qtdMensalidade++; }
                    else if (item.category === 'Diária') { totDiaria += val; qtdDiaria++; }
                    else if (item.category === 'Pacote') { totPacote += val; qtdPacote++; }
                    else if (item.category === 'Consultoria') { totConsultoria += val; qtdConsultoria++; }

                    const pm = item.paymentMethod || 'Pix';
                    if (!pagamentosStats[pm]) pagamentosStats[pm] = { total: 0, count: 0 };
                    pagamentosStats[pm].total += val;
                    pagamentosStats[pm].count++;

                    const staffTag = item.launchedByStaff ? ` <span class="ml-1 px-1.5 py-0.5 rounded bg-sky-500/15 text-sky-400 text-[10px] font-bold">@${item.launchedByStaff}</span>` : '';

                    rowsReceitas.push(`
                        <tr>
                            <td class="px-6 py-3.5 text-zinc-400 whitespace-nowrap">${formatDateBR(item.date)}</td>
                            <td class="px-6 py-3.5 font-bold text-white">${item.student}${staffTag}</td>
                            <td class="px-6 py-3.5"><span class="px-2.5 py-1 rounded-lg text-xs font-bold bg-dolphin-yellow/10 text-dolphin-yellow">${item.category}</span></td>
                            <td class="px-6 py-3.5">${formatPaymentBadge(item)}</td>
                            <td class="px-6 py-3.5 text-zinc-300">${item.detail || '-'}</td>
                            <td class="px-6 py-3.5 text-right font-black text-emerald-400">${formatBRL(val)}</td>
                            <td class="px-6 py-3.5 text-center">
                                <button onclick="deleteRecord('${item.id}')" class="text-rose-400 hover:text-rose-300 p-1.5 rounded-lg hover:bg-rose-500/10" title="Excluir"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
                            </td>
                        </tr>
                    `);
                } 
                else if (item.kind === 'product') {
                    const venda = Number(item.amount) || 0;
                    const custo = Number(item.cost) || 0;
                    const lucro = venda - custo;
                    totProdVenda += venda;
                    totProdCusto += custo;
                    qtdProdutos += (Number(item.quantity) || 1);

                    const pm = item.paymentMethod || 'Pix';
                    if (!pagamentosStats[pm]) pagamentosStats[pm] = { total: 0, count: 0 };
                    pagamentosStats[pm].total += venda;
                    pagamentosStats[pm].count++;

                    const staffTag = item.launchedByStaff ? ` <span class="ml-1 px-1.5 py-0.5 rounded bg-sky-500/15 text-sky-400 text-[10px] font-bold">@${item.launchedByStaff}</span>` : '';

                    rowsProdutos.push(`
                        <tr>
                            <td class="px-6 py-3.5 text-zinc-400 whitespace-nowrap">${formatDateBR(item.date)}</td>
                            <td class="px-6 py-3.5 font-bold text-white">${item.productName}${staffTag}</td>
                            <td class="px-6 py-3.5">${formatPaymentBadge(item)}</td>
                            <td class="px-6 py-3.5 text-center text-zinc-300">${item.quantity || 1}</td>
                            <td class="px-6 py-3.5 text-right text-rose-400">${formatBRL(custo)}</td>
                            <td class="px-6 py-3.5 text-right font-bold text-white">${formatBRL(venda)}</td>
                            <td class="px-6 py-3.5 text-right font-black text-emerald-400">${formatBRL(lucro)}</td>
                            <td class="px-6 py-3.5 text-center">
                                <button onclick="deleteRecord('${item.id}')" class="text-rose-400 hover:text-rose-300 p-1.5 rounded-lg hover:bg-rose-500/10" title="Excluir"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
                            </td>
                        </tr>
                    `);
                } 
                else if (item.kind === 'expense') {
                    const val = Number(item.amount) || 0;
                    totDespesas += val;
                    if (!despesasPorCat[item.category]) despesasPorCat[item.category] = { total: 0, count: 0 };
                    despesasPorCat[item.category].total += val;
                    despesasPorCat[item.category].count++;

                    rowsDespesas.push(`
                        <tr>
                            <td class="px-6 py-3.5 text-zinc-400 whitespace-nowrap">${formatDateBR(item.date)}</td>
                            <td class="px-6 py-3.5"><span class="px-2.5 py-1 rounded-lg text-xs font-bold bg-rose-500/10 text-rose-400">${item.category}</span></td>
                            <td class="px-6 py-3.5 font-medium text-white">${item.description}</td>
                            <td class="px-6 py-3.5 text-right font-black text-rose-400">${formatBRL(val)}</td>
                            <td class="px-6 py-3.5 text-center">
                                <button onclick="deleteRecord('${item.id}')" class="text-rose-400 hover:text-rose-300 p-1.5 rounded-lg hover:bg-rose-500/10" title="Excluir"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
                            </td>
                        </tr>
                    `);
                }

                if (index < 7) {
                    const isExp = item.kind === 'expense';
                    const title = item.kind === 'income' ? item.student : item.kind === 'product' ? item.productName : item.description;
                    const badge = item.kind === 'income' ? item.category : item.kind === 'product' ? 'Produto' : item.category;
                    rowsRecent.push(`
                        <tr>
                            <td class="px-4 py-3 text-zinc-400 text-xs">${formatDateBR(item.date)}</td>
                            <td class="px-4 py-3 text-xs font-bold text-dolphin-yellow">${badge}</td>
                            <td class="px-4 py-3 font-medium text-white">${title}</td>
                            <td class="px-4 py-3 text-right font-bold ${isExp ? 'text-rose-400' : 'text-emerald-400'}">${isExp ? '-' : '+'} ${formatBRL(item.amount)}</td>
                        </tr>
                    `);
                }
            });

            const totalPlanos = totMensalidade + totDiaria + totPacote + totConsultoria;
            const faturamentoBruto = totalPlanos + totProdVenda;
            const gastosTotais = totDespesas + totProdCusto;
            const lucroLiquido = faturamentoBruto - gastosTotais;
            const margem = faturamentoBruto > 0 ? ((lucroLiquido / faturamentoBruto) * 100) : 0;

            document.getElementById('kpi-faturamento-total').textContent = formatBRL(faturamentoBruto);
            document.getElementById('kpi-gastos-totais').textContent = formatBRL(gastosTotais);
            document.getElementById('kpi-gastos-detalhe').textContent = `Fixas: ${formatBRL(totDespesas)} | Custo Prod: ${formatBRL(totProdCusto)}`;
            
            const lucroEl = document.getElementById('kpi-lucro-liquido');
            lucroEl.textContent = formatBRL(lucroLiquido);
            lucroEl.className = `text-2xl md:text-3xl font-black ${lucroLiquido >= 0 ? 'text-emerald-400' : 'text-rose-400'}`;
            document.getElementById('kpi-margem').textContent = `Margem Líquida: ${margem.toFixed(1)}%`;

            const firstPartnerPct = (gymSettings.partners && gymSettings.partners[0]) ? gymSettings.partners[0].percentage : 50;
            const proLaborePrincipal = lucroLiquido > 0 ? (lucroLiquido * (firstPartnerPct / 100)) : 0;
            document.getElementById('kpi-prolabore-unit').textContent = formatBRL(proLaborePrincipal);

            document.getElementById('cat-mensalidade').textContent = formatBRL(totMensalidade);
            document.getElementById('cat-diaria').textContent = formatBRL(totDiaria);
            document.getElementById('cat-pacote').textContent = formatBRL(totPacote);
            document.getElementById('cat-consultoria').textContent = formatBRL(totConsultoria);
            document.getElementById('cat-produtos').textContent = formatBRL(totProdVenda);

            const dashSociosList = document.getElementById('dash-socios-list');
            const socCardsPreview = document.getElementById('soc-cards-preview');
            const relTabelaSocios = document.getElementById('rel-tabela-socios');

            dashSociosList.innerHTML = '';
            socCardsPreview.innerHTML = '';
            relTabelaSocios.innerHTML = '';

            (gymSettings.partners || []).forEach(p => {
                const share = lucroLiquido > 0 ? (lucroLiquido * (p.percentage / 100)) : 0;
                dashSociosList.innerHTML += `
                    <div class="bg-dolphin-black p-3.5 rounded-xl border border-dolphin-border flex items-center justify-between">
                        <div>
                            <p class="text-sm font-bold text-white">${p.name}</p>
                            <p class="text-xs text-dolphin-yellow font-semibold">Cota: ${p.percentage}%</p>
                        </div>
                        <span class="text-lg font-black text-emerald-400">${formatBRL(share)}</span>
                    </div>
                `;
                socCardsPreview.innerHTML += `
                    <div class="bg-dolphin-black p-4 rounded-xl border border-dolphin-yellow/30 flex items-center justify-between">
                        <div>
                            <p class="font-bold text-white">${p.name}</p>
                            <span class="text-xs text-zinc-400">Participação de ${p.percentage}%</span>
                        </div>
                        <span class="text-xl font-black text-dolphin-yellow">${formatBRL(share)}</span>
                    </div>
                `;
                relTabelaSocios.innerHTML += `
                    <tr>
                        <td class="px-4 py-2.5 border border-dolphin-border font-bold text-white">${p.name}</td>
                        <td class="px-4 py-2.5 border border-dolphin-border text-center text-zinc-300">${p.percentage}%</td>
                        <td class="px-4 py-2.5 border border-dolphin-border text-right font-black text-dolphin-yellow">${formatBRL(share)}</td>
                    </tr>
                `;
            });

            document.getElementById('soc-sim-bruto').textContent = formatBRL(faturamentoBruto);
            document.getElementById('soc-sim-custos').textContent = formatBRL(gastosTotais);
            document.getElementById('soc-sim-liquido').textContent = formatBRL(lucroLiquido);

            document.getElementById('dash-recent-table').innerHTML = rowsRecent.join('') || '<tr><td colspan="4" class="px-4 py-6 text-center text-zinc-500">Nenhuma movimentação neste período.</td></tr>';
            document.getElementById('tabela-receitas').innerHTML = rowsReceitas.join('') || '<tr><td colspan="7" class="px-6 py-6 text-center text-zinc-500">Nenhum pagamento lançado neste período.</td></tr>';
            document.getElementById('tabela-produtos').innerHTML = rowsProdutos.join('') || '<tr><td colspan="8" class="px-6 py-6 text-center text-zinc-500">Nenhuma venda de produto neste período.</td></tr>';
            document.getElementById('tabela-despesas').innerHTML = rowsDespesas.join('') || '<tr><td colspan="5" class="px-6 py-6 text-center text-zinc-500">Nenhuma despesa registrada neste período.</td></tr>';

            document.getElementById('badge-total-receitas').textContent = formatBRL(totalPlanos);
            document.getElementById('badge-total-despesas').textContent = formatBRL(totDespesas);
            document.getElementById('prod-resumo-venda').textContent = formatBRL(totProdVenda);
            document.getElementById('prod-resumo-custo').textContent = formatBRL(totProdCusto);
            document.getElementById('prod-resumo-lucro').textContent = formatBRL(totProdVenda - totProdCusto);

            document.getElementById('rel-header-gym').textContent = gymSettings.gymName || 'DOLPHINFIT ACADEMIA';
            document.getElementById('rel-header-cnpj').textContent = gymSettings.cnpj ? `CNPJ: ${gymSettings.cnpj}` : 'Sistema de Gerenciamento Financeiro';
            
            if (filterMode === 'mensal') {
                document.getElementById('rel-badge-tipo').textContent = 'FECHAMENTO MENSAL';
                const [y, m] = selectedMonth.split('-');
                document.getElementById('rel-periodo-label').textContent = `Mês de Referência: ${m}/${y}`;
            } else {
                document.getElementById('rel-badge-tipo').textContent = 'FECHAMENTO DIÁRIO';
                document.getElementById('rel-periodo-label').textContent = `Data: ${formatDateBR(selectedDay)}`;
            }

            document.getElementById('rel-tabela-receitas').innerHTML = `
                <tr>
                    <td class="px-4 py-2 border border-dolphin-border text-white">Mensalidades</td>
                    <td class="px-4 py-2 border border-dolphin-border text-center text-zinc-300">${qtdMensalidade}</td>
                    <td class="px-4 py-2 border border-dolphin-border text-right font-semibold text-white">${formatBRL(totMensalidade)}</td>
                </tr>
                <tr>
                    <td class="px-4 py-2 border border-dolphin-border text-white">Diárias Avulsas</td>
                    <td class="px-4 py-2 border border-dolphin-border text-center text-zinc-300">${qtdDiaria}</td>
                    <td class="px-4 py-2 border border-dolphin-border text-right font-semibold text-white">${formatBRL(totDiaria)}</td>
                </tr>
                <tr>
                    <td class="px-4 py-2 border border-dolphin-border text-white">Pacotes (Trimestral / Semestral / Anual)</td>
                    <td class="px-4 py-2 border border-dolphin-border text-center text-zinc-300">${qtdPacote}</td>
                    <td class="px-4 py-2 border border-dolphin-border text-right font-semibold text-white">${formatBRL(totPacote)}</td>
                </tr>
                <tr>
                    <td class="px-4 py-2 border border-dolphin-border text-white">Protocolos de Consultoria</td>
                    <td class="px-4 py-2 border border-dolphin-border text-center text-zinc-300">${qtdConsultoria}</td>
                    <td class="px-4 py-2 border border-dolphin-border text-right font-semibold text-white">${formatBRL(totConsultoria)}</td>
                </tr>
                <tr>
                    <td class="px-4 py-2 border border-dolphin-border text-white">Loja & Venda de Produtos (Bruto)</td>
                    <td class="px-4 py-2 border border-dolphin-border text-center text-zinc-300">${qtdProdutos}</td>
                    <td class="px-4 py-2 border border-dolphin-border text-right font-semibold text-white">${formatBRL(totProdVenda)}</td>
                </tr>
            `;

            let despRowsRel = '';
            for (const [cat, info] of Object.entries(despesasPorCat)) {
                despRowsRel += `
                    <tr>
                        <td class="px-4 py-2 border border-dolphin-border text-white">${cat}</td>
                        <td class="px-4 py-2 border border-dolphin-border text-center text-zinc-300">${info.count}</td>
                        <td class="px-4 py-2 border border-dolphin-border text-right text-rose-400 font-semibold">${formatBRL(info.total)}</td>
                    </tr>
                `;
            }
            document.getElementById('rel-tabela-despesas').innerHTML = despRowsRel || `
                <tr><td colspan="3" class="px-4 py-3 border border-dolphin-border text-center text-zinc-500">Nenhuma despesa operacional registrada neste período.</td></tr>
            `;

            document.getElementById('rel-tabela-pagamentos').innerHTML = Object.entries(pagamentosStats).map(([metodo, info]) => `
                <tr>
                    <td class="px-4 py-2 border border-dolphin-border text-white font-medium">${metodo}</td>
                    <td class="px-4 py-2 border border-dolphin-border text-center text-zinc-300">${info.count}</td>
                    <td class="px-4 py-2 border border-dolphin-border text-right text-dolphin-yellow font-semibold">${formatBRL(info.total)}</td>
                </tr>
            `).join('');

            document.getElementById('rel-dre-planos').textContent = formatBRL(totalPlanos);
            document.getElementById('rel-dre-prod-bruto').textContent = formatBRL(totProdVenda);
            document.getElementById('rel-dre-bruto-total').textContent = formatBRL(faturamentoBruto);
            document.getElementById('rel-dre-cmv').textContent = `- ${formatBRL(totProdCusto)}`;
            document.getElementById('rel-dre-despesas').textContent = `- ${formatBRL(totDespesas)}`;
            document.getElementById('rel-dre-liquido').textContent = formatBRL(lucroLiquido);

            drawD3Chart('d3-dashboard-chart', [
                { label: 'Mensalidades', value: totMensalidade, color: '#facc15' },
                { label: 'Diárias', value: totDiaria, color: '#eab308' },
                { label: 'Pacotes', value: totPacote, color: '#fde047' },
                { label: 'Consultoria', value: totConsultoria, color: '#38bdf8' },
                { label: 'Produtos', value: totProdVenda, color: '#34d399' }
            ]);

            drawD3Chart('d3-report-chart', [
                { label: 'Fat. Bruto', value: faturamentoBruto, color: '#facc15' },
                { label: 'Despesas + CMV', value: gastosTotais, color: '#fb7185' },
                { label: 'Lucro Líquido', value: Math.max(0, lucroLiquido), color: '#34d399' }
            ]);

            lucide.createIcons();
        };

        window.addEventListener('resize', () => {
            if (currentUser) renderAll();
        });

        navigate('dashboard');
    </script>
</body>
</html>
