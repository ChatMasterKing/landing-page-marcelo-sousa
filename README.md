<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Marcelo Sousa | Analista de Riscos Operacionais</title>
    <!-- Tailwind CSS para Estilização -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Configuração de cores customizadas -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        darkBg: '#0d1117',
                        cardBg: '#161b22',
                        accent: '#38bdf8', // Azul tech/confiança
                        accentHover: '#0ea5e9'
                    },
                    fontFamily: {
                        sans: ['Inter', 'ui-sans-serif', 'system-ui', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <!-- Ícones Lucide -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        /* Importando fonte do Google */
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        
        body { font-family: 'Inter', sans-serif; }
        
        /* Estilização para o Acordeão (Detalhes) */
        details > summary {
            list-style: none;
        }
        details > summary::-webkit-details-marker {
            display: none;
        }
        /* Animação suave para abrir */
        details[open] summary ~ * {
            animation: fadeIn 0.4s ease-in-out;
        }
        @keyframes fadeIn {
            0% { opacity: 0; transform: translateY(-10px); }
            100% { opacity: 1; transform: translateY(0); }
        }
        /* Rotação do ícone ao abrir */
        details[open] summary .chevron-icon {
            transform: rotate(180deg);
        }
        
        /* Scrollbar customizada */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #0d1117; }
        ::-webkit-scrollbar-thumb { background: #334155; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #475569; }
    </style>
</head>
<body class="bg-darkBg text-gray-300 antialiased selection:bg-accent selection:text-white">

    <!-- Navegação / Header Fixo -->
    <nav class="fixed w-full bg-darkBg/90 backdrop-blur-md z-50 border-b border-gray-800">
        <div class="max-w-5xl mx-auto px-6 py-4 flex justify-between items-center">
            <span class="text-xl font-bold text-white tracking-wider">M<span class="text-accent">S</span></span>
            <div class="space-x-6 text-sm font-medium hidden md:flex">
                <a href="#sobre" class="hover:text-accent transition-colors">Sobre</a>
                <a href="#experiencia" class="hover:text-accent transition-colors">Experiência</a>
                <a href="#certificacoes" class="hover:text-accent transition-colors">Certificações</a>
                <a href="#contato" class="hover:text-accent transition-colors">Contato</a>
            </div>
            <!-- Botão Mobile Mapeado para o Contato -->
            <a href="#contato" class="md:hidden text-accent"><i data-lucide="menu"></i></a>
        </div>
    </nav>

    <!-- Hero Section -->
    <header class="pt-32 pb-20 px-6 max-w-5xl mx-auto flex flex-col md:flex-row items-center gap-12">
        <div class="w-48 h-48 md:w-64 md:h-64 rounded-full overflow-hidden border-4 border-gray-800 shadow-[0_0_30px_rgba(56,189,248,0.15)] flex-shrink-0">
            <!-- INSTRUÇÃO: Substitua 'sua-foto.jpg' pelo nome do arquivo da sua foto ou link -->
            <!-- Exemplo: src="./minha-foto.jpg" -->
            <img src="https://via.placeholder.com/400x400/161b22/38bdf8?text=Sua+Foto+Aqui" 
                 alt="Marcelo Sousa" 
                 class="w-full h-full object-cover" 
                 id="profile-img">
        </div>
        
        <div class="text-center md:text-left">
            <h2 class="text-accent font-medium tracking-wide uppercase mb-2 text-sm">Portfólio Profissional</h2>
            <h1 class="text-4xl md:text-6xl font-bold text-white mb-4">Marcelo Sousa</h1>
            <p class="text-xl text-gray-400 mb-6 font-light">Analista de Riscos Operacionais <br class="hidden md:block"/> <span class="text-sm">Consórcio Magalu | Franca, SP</span></p>
            
            <div class="flex flex-wrap gap-3 justify-center md:justify-start mb-8">
                <span class="px-3 py-1 bg-gray-800 text-xs rounded-full border border-gray-700">Gestão de Riscos</span>
                <span class="px-3 py-1 bg-gray-800 text-xs rounded-full border border-gray-700">Compliance & LGPD</span>
                <span class="px-3 py-1 bg-gray-800 text-xs rounded-full border border-gray-700">Java Back-end</span>
                <span class="px-3 py-1 bg-gray-800 text-xs rounded-full border border-gray-700">Inovação & Cultura</span>
            </div>

            <div class="flex gap-4 justify-center md:justify-start">
                <a href="#contato" class="px-6 py-3 bg-accent hover:bg-accentHover text-gray-900 font-semibold rounded-lg transition-all flex items-center gap-2">
                    <i data-lucide="mail" class="w-5 h-5"></i> Contato
                </a>
                <a href="https://www.linkedin.com/in/marcelo-sousa-7b312b6a" target="_blank" class="px-6 py-3 bg-gray-800 hover:bg-gray-700 text-white font-medium rounded-lg transition-all border border-gray-700 flex items-center gap-2">
                    <i data-lucide="linkedin" class="w-5 h-5"></i> LinkedIn
                </a>
            </div>
        </div>
    </header>

    <!-- Resumo / Sobre -->
    <section id="sobre" class="py-16 bg-cardBg border-y border-gray-800">
        <div class="max-w-5xl mx-auto px-6">
            <div class="flex items-center gap-3 mb-8">
                <i data-lucide="user" class="text-accent w-6 h-6"></i>
                <h2 class="text-2xl font-bold text-white">Sobre Mim</h2>
            </div>
            <div class="grid md:grid-cols-3 gap-8">
                <div class="md:col-span-2 text-gray-400 space-y-4 leading-relaxed">
                    <p>
                        Analista de Riscos focado em traduzir a complexidade dos processos de negócio em estratégias de mitigação claras, estruturadas e alinhadas aos objetivos organizacionais. 
                    </p>
                    <p>
                        Atualmente no Consórcio Magalu, atuo em frentes essenciais para a resiliência e sustentabilidade corporativa. Além das frentes técnicas, possuo um forte histórico de contribuição para a cultura organizacional, tendo liderado o grupo de afinidade LGBTQIAPN+#, conectando pautas de diversidade e inclusão diretamente à inovação.
                    </p>
                    <p>
                        Sou um profissional em constante evolução técnica, transitando entre a Governança e o Desenvolvimento Back-end (Java/Spring), aberto a conexões sobre riscos, tecnologia e resiliência corporativa.
                    </p>
                </div>
                <div class="space-y-4">
                    <div class="bg-darkBg p-5 rounded-lg border border-gray-800">
                        <h4 class="text-white font-medium flex items-center gap-2 mb-3"><i data-lucide="target" class="w-4 h-4 text-accent"></i> Focos de Atuação</h4>
                        <ul class="text-sm space-y-2 text-gray-400">
                            <li>• Mapeamento e Matrizes de Risco</li>
                            <li>• Cultura e Engajamento</li>
                            <li>• Monitoramento de KRIs</li>
                            <li>• Cibersegurança e SOX</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Experiência Profissional (Interativa) -->
    <section id="experiencia" class="py-20 max-w-5xl mx-auto px-6">
        <div class="flex items-center gap-3 mb-10">
            <i data-lucide="briefcase" class="text-accent w-6 h-6"></i>
            <h2 class="text-2xl font-bold text-white">Experiência Profissional</h2>
        </div>

        <div class="space-y-4">
            
            <!-- Consórcio Magalu -->
            <div class="bg-cardBg border border-gray-800 rounded-xl overflow-hidden">
                <div class="p-6 border-b border-gray-800">
                    <h3 class="text-xl font-bold text-white">Consórcio Magalu</h3>
                    <p class="text-sm text-gray-400">Novembro 2020 - Presente • Franca, SP</p>
                </div>
                
                <div class="p-2 space-y-2 bg-darkBg/50">
                    <!-- Cargo 1 -->
                    <details class="group bg-cardBg rounded-lg p-1 cursor-pointer">
                        <summary class="flex justify-between items-center font-medium p-4 text-white hover:text-accent transition-colors">
                            <div>
                                <h4 class="font-semibold">Analista de Gestão de Riscos</h4>
                                <span class="text-xs text-gray-500 font-normal">Jan 2025 - Presente</span>
                            </div>
                            <i data-lucide="chevron-down" class="chevron-icon w-5 h-5 text-gray-500 transition-transform duration-300"></i>
                        </summary>
                        <div class="px-4 pb-4 pt-2 text-sm text-gray-400 space-y-2">
                            <p>• Desenvolver ações de aculturamento de gestão de riscos.</p>
                            <p>• Avaliar processos de negócio e identificar riscos envolvidos, contribuindo para a elaboração de controles, políticas e procedimentos.</p>
                            <p>• Participar dos processos de mapeamento de riscos das áreas funcionais e elaborar matrizes de riscos.</p>
                            <p>• Engajar as áreas de negócio na construção de planos de ação para mitigação.</p>
                            <p>• Apoiar no desenvolvimento e monitoramento de indicadores de riscos (KRIs).</p>
                        </div>
                    </details>

                    <!-- Cargo 2 -->
                    <details class="group bg-cardBg rounded-lg p-1 cursor-pointer">
                        <summary class="flex justify-between items-center font-medium p-4 text-white hover:text-accent transition-colors">
                            <div>
                                <h4 class="font-semibold">Assistente Júnior - Operações & Receitas</h4>
                                <span class="text-xs text-gray-500 font-normal">Jun 2023 - Jan 2025</span>
                            </div>
                            <i data-lucide="chevron-down" class="chevron-icon w-5 h-5 text-gray-500 transition-transform duration-300"></i>
                        </summary>
                        <div class="px-4 pb-4 pt-2 text-sm text-gray-400 space-y-2">
                            <p>• Colaboração com atendimento ao cliente para questões de pagamento, contestações e dúvidas sobre faturas.</p>
                            <p>• Preparação de relatórios semanais de receitas, auxiliando na análise financeira.</p>
                            <p>• Participação ativa em treinamentos internos sobre produtos e processos financeiros.</p>
                        </div>
                    </details>

                    <!-- Cargo 3 -->
                    <details class="group bg-cardBg rounded-lg p-1 cursor-pointer">
                        <summary class="flex justify-between items-center font-medium p-4 text-white hover:text-accent transition-colors">
                            <div>
                                <h4 class="font-semibold">Auxiliar Pleno - Reativação</h4>
                                <span class="text-xs text-gray-500 font-normal">Nov 2021 - Jun 2023</span>
                            </div>
                            <i data-lucide="chevron-down" class="chevron-icon w-5 h-5 text-gray-500 transition-transform duration-300"></i>
                        </summary>
                        <div class="px-4 pb-4 pt-2 text-sm text-gray-400 space-y-2">
                            <p>• Contato pro-ativo com clientes para retenção, personalizando abordagens com base nos motivos de cancelamento.</p>
                            <p>• Trabalho com equipes de vendas para garantir processos de reversão bem-sucedidos.</p>
                            <p>• Monitoramento de relatórios e extração de insights estratégicos.</p>
                        </div>
                    </details>

                    <!-- Cargo 4 -->
                    <details class="group bg-cardBg rounded-lg p-1 cursor-pointer">
                        <summary class="flex justify-between items-center font-medium p-4 text-white hover:text-accent transition-colors">
                            <div>
                                <h4 class="font-semibold">Auxiliar Júnior</h4>
                                <span class="text-xs text-gray-500 font-normal">Nov 2020 - Nov 2021</span>
                            </div>
                            <i data-lucide="chevron-down" class="chevron-icon w-5 h-5 text-gray-500 transition-transform duration-300"></i>
                        </summary>
                        <div class="px-4 pb-4 pt-2 text-sm text-gray-400 space-y-2">
                            <p>• Atendimento direto aos clientes sobre produtos de consórcio.</p>
                            <p>• Processamento de adesão, contemplação e transferência de cotas dentro dos prazos.</p>
                            <p>• Resolução de reclamações com empatia e registro no sistema de gerenciamento.</p>
                        </div>
                    </details>
                </div>
            </div>

            <!-- Outras Experiências -->
            <details class="group bg-cardBg border border-gray-800 rounded-xl overflow-hidden cursor-pointer">
                <summary class="flex justify-between items-center p-6 text-white hover:text-accent transition-colors">
                    <div>
                        <h3 class="text-xl font-bold">Experiências Anteriores</h3>
                        <p class="text-sm text-gray-400 font-normal mt-1">Mult Pneus (2019) & J&L Batista (2014-2018)</p>
                    </div>
                    <i data-lucide="chevron-down" class="chevron-icon w-6 h-6 text-gray-500 transition-transform duration-300"></i>
                </summary>
                <div class="p-6 pt-2 border-t border-gray-800 bg-darkBg/30 space-y-6">
                    <div>
                        <h4 class="font-semibold text-white">Auxiliar Administrativo | Mult Pneus</h4>
                        <span class="text-xs text-gray-500">Fev 2019 - Out 2019 • Guanambi, BA</span>
                        <div class="mt-2 text-sm text-gray-400 space-y-1">
                            <p>• Coordenação diária da loja, equipe de vendas e mecânicos.</p>
                            <p>• Monitoramento de estoque e fluxo de caixa.</p>
                            <p>• Criação de campanhas sazonais e acompanhamento contábil.</p>
                        </div>
                    </div>
                    <div>
                        <h4 class="font-semibold text-white">Auxiliar Administrativo | J&L Batista</h4>
                        <span class="text-xs text-gray-500">Mai 2014 - Set 2018 • Franca, SP</span>
                        <div class="mt-2 text-sm text-gray-400 space-y-1">
                            <p>• Suporte ao gerente na coordenação financeira e de estoque.</p>
                            <p>• Processamento de pedidos, notas fiscais e logística de entrega.</p>
                            <p>• Contas a pagar/receber e reconciliação bancária.</p>
                        </div>
                    </div>
                </div>
            </details>

        </div>
    </section>


    <!-- Certificações (Interativas) -->
    <section id="certificacoes" class="py-20 bg-cardBg border-y border-gray-800">
        <div class="max-w-5xl mx-auto px-6">
            <div class="flex flex-col md:flex-row md:items-center justify-between mb-10 gap-4">
                <div class="flex items-center gap-3">
                    <i data-lucide="award" class="text-accent w-6 h-6"></i>
                    <h2 class="text-2xl font-bold text-white">Licenças e Certificações</h2>
                </div>
                <span class="text-xs text-gray-500 bg-darkBg px-3 py-1 rounded-full border border-gray-800">Clique nas categorias para expandir</span>
            </div>

            <div class="space-y-4">
                
                <!-- Categoria: Risco & Governança -->
                <details class="bg-darkBg border border-gray-800 rounded-xl group" open>
                    <summary class="flex justify-between items-center p-5 cursor-pointer hover:bg-gray-800/50 transition-colors">
                        <div class="flex items-center gap-3">
                            <i data-lucide="shield-check" class="text-gray-400"></i>
                            <h3 class="text-lg font-semibold text-white">Governança, Riscos & Compliance</h3>
                        </div>
                        <i data-lucide="chevron-down" class="chevron-icon w-5 h-5 text-gray-500 transition-transform duration-300"></i>
                    </summary>
                    <div class="p-5 border-t border-gray-800 grid md:grid-cols-2 gap-4">
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Lei Sarbanes-Oxley (SOX)</h4><p class="text-xs text-gray-500">CEFIS (Jan 2026)</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Compliance e Proteção de Dados (LGPD)</h4><p class="text-xs text-gray-500">PUCRS (Nov 2025)</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Gestão de Riscos no Mercado Financeiro</h4><p class="text-xs text-gray-500">ANCORD (Out 2025)</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Prevenção à Lavagem de Dinheiro (PLD)</h4><p class="text-xs text-gray-500">ANCORD (Out 2025)</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Recuperação de Ativos e Combate à Corrupção</h4><p class="text-xs text-gray-500">Enap (Out 2025)</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Introdução à Gestão de Riscos</h4><p class="text-xs text-gray-500">Enap (Jan 2025)</p></div>
                    </div>
                </details>

                <!-- Categoria: Tecnologia & Dev -->
                <details class="bg-darkBg border border-gray-800 rounded-xl group">
                    <summary class="flex justify-between items-center p-5 cursor-pointer hover:bg-gray-800/50 transition-colors">
                        <div class="flex items-center gap-3">
                            <i data-lucide="code" class="text-gray-400"></i>
                            <h3 class="text-lg font-semibold text-white">Tecnologia, Dados & Segurança</h3>
                        </div>
                        <i data-lucide="chevron-down" class="chevron-icon w-5 h-5 text-gray-500 transition-transform duration-300"></i>
                    </summary>
                    <div class="p-5 border-t border-gray-800 grid md:grid-cols-2 gap-4">
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Santander 2026 - AI Java Back-end (Bootcamp)</h4><p class="text-xs text-gray-500">DIO (Jul 2026) • Solid, Spring</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Design Patterns com Java (GoF ao Spring)</h4><p class="text-xs text-gray-500">DIO (Jul 2026)</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">SOLID e Clean Code em Java</h4><p class="text-xs text-gray-500">DIO (Jul 2026)</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Analista de Cibersegurança (Governança)</h4><p class="text-xs text-gray-500">IBSEC (Set 2025)</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Fundamentos da Tecnologia Blockchain</h4><p class="text-xs text-gray-500">LinkedIn (Set 2025)</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Segurança Microsoft: Conceitos, Nuvem e IA</h4><p class="text-xs text-gray-500">LinkedIn (Set 2025)</p></div>
                        <!-- Extra small tech courses -->
                        <div class="md:col-span-2 text-xs text-gray-400 pt-2 flex flex-wrap gap-2">
                            <span class="bg-cardBg px-2 py-1 rounded">Dominando Interfaces e Lambda (Java)</span>
                            <span class="bg-cardBg px-2 py-1 rounded">Collections em Java</span>
                            <span class="bg-cardBg px-2 py-1 rounded">Debugging e Tratamento de Exceções</span>
                            <span class="bg-cardBg px-2 py-1 rounded">Maven e Gradle</span>
                        </div>
                    </div>
                </details>

                <!-- Categoria: Negócios & Educação -->
                <details class="bg-darkBg border border-gray-800 rounded-xl group">
                    <summary class="flex justify-between items-center p-5 cursor-pointer hover:bg-gray-800/50 transition-colors">
                        <div class="flex items-center gap-3">
                            <i data-lucide="trending-up" class="text-gray-400"></i>
                            <h3 class="text-lg font-semibold text-white">Negócios, Economia & Soft Skills</h3>
                        </div>
                        <i data-lucide="chevron-down" class="chevron-icon w-5 h-5 text-gray-500 transition-transform duration-300"></i>
                    </summary>
                    <div class="p-5 border-t border-gray-800 grid md:grid-cols-2 gap-4">
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Tributação, Inovação e Economia Digital</h4><p class="text-xs text-gray-500">PUCRS (Nov 2025)</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Ecossistema de Fintechs e Pagamentos Digitais</h4><p class="text-xs text-gray-500">FGV Online (Set 2025)</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Negócios Baseados em Plataformas Digitais</h4><p class="text-xs text-gray-500">FGV Online (Set 2025)</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Educação Financeira e Controles Internos</h4><p class="text-xs text-gray-500">B3 (Set 2025)</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">Produtividade, Negociação e Influência</h4><p class="text-xs text-gray-500">Escola Conquer (2021/2024)</p></div>
                        <div class="bg-cardBg p-4 rounded-lg border border-gray-800"><h4 class="text-white font-medium text-sm">PCA 10 - Administradoras de Consórcios</h4><p class="text-xs text-gray-500">ABAC (Abr 2021)</p></div>
                    </div>
                </details>

            </div>
        </div>
    </section>

    <!-- Formação Acadêmica -->
    <section class="py-16 max-w-5xl mx-auto px-6">
        <div class="flex items-center gap-3 mb-8">
            <i data-lucide="graduation-cap" class="text-accent w-6 h-6"></i>
            <h2 class="text-2xl font-bold text-white">Formação Acadêmica</h2>
        </div>
        
        <div class="grid md:grid-cols-3 gap-6">
            <div class="bg-cardBg border border-gray-800 p-6 rounded-xl hover:border-accent transition-colors">
                <h3 class="text-white font-bold mb-1">Universidade Anhanguera</h3>
                <p class="text-accent text-sm mb-3">Bacharelado, Economia</p>
                <p class="text-xs text-gray-500">Jan 2023 - Dez 2027</p>
            </div>
            
            <div class="bg-cardBg border border-gray-800 p-6 rounded-xl hover:border-accent transition-colors">
                <h3 class="text-white font-bold mb-1">Escola Conquer</h3>
                <p class="text-gray-300 text-sm mb-3">Dev. Pessoal, Inteligência Emocional e Oratória</p>
                <p class="text-xs text-gray-500">2021</p>
            </div>

            <div class="bg-cardBg border border-gray-800 p-6 rounded-xl hover:border-accent transition-colors">
                <h3 class="text-white font-bold mb-1">E.E. Profª Maria Ap Sales Manreza</h3>
                <p class="text-gray-300 text-sm mb-3">Pedagogia - Ensino Médio</p>
                <p class="text-xs text-gray-500">2006 - 2013</p>
            </div>
        </div>
    </section>

    <!-- Contato / Footer -->
    <footer id="contato" class="bg-black py-12 mt-12 border-t border-gray-800">
        <div class="max-w-5xl mx-auto px-6 flex flex-col md:flex-row justify-between items-center gap-6">
            <div>
                <h2 class="text-xl font-bold text-white mb-2">Vamos conversar?</h2>
                <p class="text-gray-400 text-sm">Aberto a conexões, trocas de experiências e oportunidades.</p>
            </div>
            
            <div class="flex flex-col sm:flex-row gap-4">
                <a href="mailto:marcelomafeso2012@gmail.com" class="flex items-center gap-2 text-gray-400 hover:text-accent transition-colors text-sm bg-gray-900 px-4 py-2 rounded-lg border border-gray-800">
                    <i data-lucide="mail" class="w-4 h-4"></i> marcelomafeso2012@gmail.com
                </a>
                <a href="https://wa.me/5516994545827" target="_blank" class="flex items-center gap-2 text-gray-400 hover:text-green-400 transition-colors text-sm bg-gray-900 px-4 py-2 rounded-lg border border-gray-800">
                    <i data-lucide="phone" class="w-4 h-4"></i> (16) 99454-5827
                </a>
            </div>
        </div>
        <div class="max-w-5xl mx-auto px-6 mt-12 text-center text-xs text-gray-600">
            &copy; 2026 Marcelo Sousa. Todos os direitos reservados.
        </div>
    </footer>

    <!-- Inicializar Ícones -->
    <script>
        lucide.createIcons();
    </script>
</body>
</html>
