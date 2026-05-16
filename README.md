<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Monitor de Atividades com Tarefas - Coaching</title>
    <style>
        :root {
            --bg: #f5f5f5;
            --card-bg: #ffffff;
            --text: #2c3e50;
            --text-light: #7f8c8d;
            --border: #e0e0e0;
            --primary: #2c3e50;
            --accent: #3498db;
            --gain: #27ae60;
            --drain: #e74c3c;
            --neutral: #f39c12;
            --deep: #8e44ad;
            --collab: #2980b9;
            --surface: #95a5a6;
            --danger: #e74c3c;
            --warning: #f39c12;
            --radius: 10px;
            --shadow: 0 4px 20px rgba(0,0,0,0.08);
            --transition: 0.2s ease;
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            background: var(--bg);
            color: var(--text);
            line-height: 1.6;
            min-height: 100vh;
        }

        .header {
            background: var(--primary);
            color: white;
            padding: 1.2rem 2rem;
            box-shadow: 0 2px 10px rgba(0,0,0,0.15);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        .header-content {
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 1rem;
        }
        .header h1 { font-size: 1.4rem; font-weight: 700; }
        .header h1 span { font-weight: 300; opacity: 0.85; }
        .header-stats { display: flex; gap: 0.7rem; flex-wrap: wrap; }
        .stat-card {
            background: rgba(255,255,255,0.1);
            border-radius: var(--radius);
            padding: 0.5rem 1rem;
            text-align: center;
            min-width: 75px;
        }
        .stat-card.em-andamento {
            background: rgba(243,156,18,0.3);
            border: 1px solid rgba(243,156,18,0.5);
            animation: pulse 2s infinite;
        }
        @keyframes pulse { 0%,100%{opacity:1;} 50%{opacity:0.7;} }
        .stat-card .stat-value { font-size: 1.3rem; font-weight: 700; display: block; line-height: 1; }
        .stat-card .stat-label { font-size: 0.65rem; text-transform: uppercase; letter-spacing: 0.08em; opacity: 0.8; }

        .main-container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 1.5rem;
            display: grid;
            grid-template-columns: 400px 1fr;
            gap: 1.5rem;
        }
        @media (max-width: 1100px) { .main-container { grid-template-columns: 1fr; } }

        .panel {
            background: var(--card-bg);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            padding: 1.5rem;
            border: 1px solid var(--border);
        }
        .panel h2 {
            font-size: 1.05rem;
            font-weight: 600;
            margin-bottom: 1rem;
            padding-bottom: 0.5rem;
            border-bottom: 2px solid var(--bg);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        .panel h2::before { content: ''; width: 10px; height: 10px; background: var(--accent); border-radius: 2px; }

        .form-group { margin-bottom: 0.9rem; }
        .form-group label { display: block; font-weight: 600; font-size: 0.78rem; margin-bottom: 0.2rem; color: var(--text); }
        .form-group label .required { color: var(--drain); }
        .form-group input, .form-group select, .form-group textarea {
            width: 100%; padding: 0.55rem 0.7rem; border: 2px solid var(--border);
            border-radius: 8px; font-size: 0.84rem; font-family: inherit;
            background: #fafafa; color: var(--text); transition: var(--transition);
        }
        .form-group input:focus, .form-group select:focus, .form-group textarea:focus {
            outline: none; border-color: var(--accent);
            box-shadow: 0 0 0 3px rgba(52,152,219,0.15); background: white;
        }
        .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 0.7rem; }
        @media (max-width: 500px) { .form-row { grid-template-columns: 1fr; } }

        .energy-selector { display: flex; gap: 0.4rem; }
        .energy-option { flex: 1; }
        .energy-option input { display: none; }
        .energy-option label {
            display: flex; align-items: center; justify-content: center; gap: 0.2rem;
            padding: 0.5rem; border: 2px solid var(--border); border-radius: 8px;
            cursor: pointer; font-weight: 600; font-size: 0.78rem;
            transition: var(--transition); background: #fafafa; text-align: center;
        }
        .energy-option input:checked+label { border-color: transparent; color: white; }
        .energy-option.gain input:checked+label { background: var(--gain); }
        .energy-option.neutral input:checked+label { background: var(--neutral); }
        .energy-option.drain input:checked+label { background: var(--drain); }

        .mode-pills { display: flex; gap: 0.3rem; flex-wrap: wrap; }
        .mode-pill {
            padding: 0.35rem 0.75rem; border-radius: 20px; font-size: 0.73rem;
            font-weight: 600; cursor: pointer; border: 2px solid var(--border);
            background: #fafafa; transition: var(--transition); white-space: nowrap;
        }
        .mode-pill.active { color: white; border-color: transparent; }
        .mode-pill[data-mode="profundo"].active { background: var(--deep); }
        .mode-pill[data-mode="colaborativo"].active { background: var(--collab); }
        .mode-pill[data-mode="superficial"].active { background: var(--surface); }

        .btn {
            display: inline-block; padding: 0.65rem 1.2rem; font-size: 0.85rem;
            font-weight: 600; border: none; border-radius: 8px; cursor: pointer;
            transition: var(--transition); font-family: inherit;
        }
        .btn-primary { background: var(--primary); color: white; width: 100%; }
        .btn-primary:hover { background: #1a252f; transform: translateY(-1px); }
        .btn-success { background: var(--gain); color: white; width: 100%; }
        .btn-accent { background: var(--accent); color: white; width: 100%; }
        .btn-danger-outline { background: transparent; color: var(--danger); border: 2px solid var(--danger); width: 100%; margin-top: 0.5rem; font-size: 0.78rem; padding: 0.45rem; }
        .divider { border-top: 2px dashed var(--border); margin: 1rem 0; text-align: center; position: relative; }
        .divider span { background: white; padding: 0 0.7rem; position: relative; top: -0.55rem; font-size: 0.68rem; font-weight: 700; color: var(--text-light); }

        /* TABS */
        .tabs { display: flex; gap: 0.3rem; margin-bottom: 1rem; flex-wrap: wrap; }
        .tab {
            padding: 0.5rem 1.2rem; border-radius: 20px; font-size: 0.8rem; font-weight: 600;
            cursor: pointer; border: 2px solid var(--border); background: white;
            transition: var(--transition); white-space: nowrap;
        }
        .tab.active { background: var(--primary); color: white; border-color: var(--primary); }
        .tab-content { display: none; }
        .tab-content.active { display: block; }

        /* FILTROS */
        .activities-header { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 0.7rem; margin-bottom: 1rem; }
        .filter-pills { display: flex; gap: 0.3rem; flex-wrap: wrap; }
        .filter-pill { padding: 0.3rem 0.75rem; border-radius: 20px; font-size: 0.7rem; font-weight: 600; cursor: pointer; border: 2px solid var(--border); background: white; transition: var(--transition); }
        .filter-pill.active { background: var(--primary); color: white; border-color: var(--primary); }

        .activities-grid { display: grid; gap: 0.8rem; max-height: 62vh; overflow-y: auto; padding-right: 0.3rem; }
        .activities-grid::-webkit-scrollbar { width: 5px; }
        .activities-grid::-webkit-scrollbar-track { background: transparent; }
        .activities-grid::-webkit-scrollbar-thumb { background: #ccc; border-radius: 10px; }

        .activity-card {
            background: var(--card-bg); border: 1px solid var(--border);
            border-left: 5px solid var(--border); border-radius: var(--radius);
            padding: 1rem 1.2rem; transition: var(--transition); animation: fadeIn 0.3s ease;
        }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }
        .activity-card.em-andamento { border-left-color: var(--warning); border-style: dashed; background: #fffef9; }
        .activity-card.concluida-gain { border-left-color: var(--gain); }
        .activity-card.concluida-neutral { border-left-color: var(--neutral); }
        .activity-card.concluida-drain { border-left-color: var(--drain); }
        .card-header { display: flex; justify-content: space-between; align-items: flex-start; gap: 0.5rem; margin-bottom: 0.3rem; }
        .card-header h3 { font-size: 0.9rem; font-weight: 600; flex: 1; }
        .card-domain { font-size: 0.63rem; text-transform: uppercase; letter-spacing: 0.05em; font-weight: 700; padding: 0.15rem 0.5rem; border-radius: 20px; background: #f0f0f0; white-space: nowrap; }
        .tarefas-resumo { background: #f8f9fa; border-radius: 8px; padding: 0.6rem 0.8rem; margin: 0.5rem 0; border: 1px solid #eee; }
        .tarefa-item { display: flex; align-items: center; gap: 0.5rem; padding: 0.25rem 0; font-size: 0.78rem; border-bottom: 1px dotted #e0e0e0; }
        .tarefa-item:last-child { border-bottom: none; }
        .tarefa-numero { background: var(--accent); color: white; width: 20px; height: 20px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 0.65rem; font-weight: 700; flex-shrink: 0; }
        .tarefa-descricao { flex: 1; }
        .tarefa-duracao { font-weight: 600; color: var(--accent); font-size: 0.75rem; white-space: nowrap; }
        .tarefa-periodo { font-size: 0.65rem; color: var(--text-light); white-space: nowrap; }
        .tarefas-total { display: flex; justify-content: space-between; align-items: center; margin-top: 0.4rem; padding-top: 0.4rem; border-top: 1px solid #ddd; font-weight: 700; font-size: 0.82rem; }
        .total-valor { color: var(--accent); }
        .sem-tarefas { color: var(--text-light); font-size: 0.75rem; font-style: italic; text-align: center; padding: 0.3rem; }
        .card-meta { display: flex; gap: 0.5rem; flex-wrap: wrap; font-size: 0.72rem; color: var(--text-light); margin: 0.3rem 0; }
        .badge { display: inline-flex; align-items: center; gap: 0.15rem; font-size: 0.63rem; font-weight: 700; padding: 0.15rem 0.5rem; border-radius: 15px; }
        .badge-mode { color: white; }
        .badge-mode.profundo { background: var(--deep); }
        .badge-mode.colaborativo { background: var(--collab); }
        .badge-mode.superficial { background: var(--surface); }
        .badge-energy.gain { background: #eafaf1; color: var(--gain); }
        .badge-energy.neutral { background: #fef9e7; color: var(--neutral); }
        .badge-energy.drain { background: #fdedec; color: var(--drain); }
        .badge-status.concluida { background: #eafaf1; color: var(--gain); }
        .badge-status.andamento { background: #fef9e7; color: var(--warning); }
        .card-notes { font-size: 0.73rem; color: var(--text-light); font-style: italic; margin-top: 0.4rem; padding-top: 0.4rem; border-top: 1px dashed var(--border); }
        .card-actions { display: flex; gap: 0.3rem; margin-top: 0.6rem; flex-wrap: wrap; }
        .btn-xs { padding: 0.25rem 0.6rem; font-size: 0.68rem; font-weight: 600; border: none; border-radius: 5px; cursor: pointer; transition: var(--transition); font-family: inherit; }
        .btn-add-tarefa { background: var(--accent); color: white; }
        .btn-finalizar { background: var(--gain); color: white; }
        .btn-excluir { background: transparent; color: #999; border: 1px solid #ddd; }
        .btn-remover-tarefa { background: transparent; color: #ccc; border: none; cursor: pointer; font-size: 0.8rem; padding: 0 0.2rem; }
        .btn-remover-tarefa:hover { color: var(--danger); }

        /* LINHA DO TEMPO HORIZONTAL */
        .timeline-container { max-height: 65vh; overflow-y: auto; overflow-x: hidden; padding-right: 0.3rem; }
        .timeline-container::-webkit-scrollbar { width: 5px; }
        .timeline-container::-webkit-scrollbar-track { background: transparent; }
        .timeline-container::-webkit-scrollbar-thumb { background: #ccc; border-radius: 10px; }

        .timeline-day {
            margin-bottom: 1.5rem;
            border: 1px solid var(--border);
            border-radius: var(--radius);
            overflow: hidden;
            background: #fafafa;
        }
        .timeline-day-header {
            background: var(--primary);
            color: white;
            padding: 0.5rem 1rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-weight: 600;
            font-size: 0.85rem;
        }
        .timeline-day-header .dia-semana { font-size: 0.9rem; }
        .timeline-day-header .data-dia { font-size: 0.75rem; opacity: 0.9; }
        .timeline-day-header .total-dia {
            background: rgba(255,255,255,0.2);
            padding: 0.2rem 0.7rem;
            border-radius: 15px;
            font-size: 0.75rem;
        }

        .timeline-eixo {
            position: relative;
            height: 30px;
            background: #f0f0f0;
            border-bottom: 2px solid #ddd;
            margin: 0 10px;
        }
        .timeline-eixo-marcacao {
            position: absolute;
            top: 5px;
            font-size: 0.6rem;
            color: #666;
            transform: translateX(-50%);
            white-space: nowrap;
        }
        .timeline-eixo-linha {
            position: absolute;
            top: 20px;
            width: 1px;
            height: 10px;
            background: #ccc;
            transform: translateX(-50%);
        }

        .timeline-tracks { padding: 5px 10px; }
        .timeline-track {
            position: relative;
            height: 28px;
            margin-bottom: 4px;
            background: #fff;
            border-radius: 4px;
            border: 1px solid #eee;
        }
        .timeline-bar-h {
            position: absolute;
            top: 2px; bottom: 2px;
            border-radius: 4px;
            display: flex;
            align-items: center;
            padding: 0 6px;
            font-size: 0.65rem;
            font-weight: 600;
            color: white;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
            box-shadow: 0 1px 2px rgba(0,0,0,0.2);
            transition: opacity 0.2s;
            cursor: default;
            min-width: 4px;
        }
        .timeline-bar-h:hover { opacity: 0.85; z-index: 10; box-shadow: 0 2px 8px rgba(0,0,0,0.3); }
        .timeline-bar-h.modo-profundo { background: var(--deep); }
        .timeline-bar-h.modo-colaborativo { background: var(--collab); }
        .timeline-bar-h.modo-superficial { background: var(--surface); }
        .timeline-bar-h.energia-gain { border-bottom: 3px solid var(--gain); }
        .timeline-bar-h.energia-drain { border-bottom: 3px solid var(--drain); }
        .timeline-bar-h.energia-neutro { border-bottom: 3px solid var(--neutral); }
        .timeline-bar-h.em-andamento {
            border: 2px dashed var(--warning);
            background: repeating-linear-gradient(45deg, #f0f0f0, #f0f0f0 5px, #fff 5px, #fff 10px);
            color: #333;
        }

        .timeline-legend {
            display: flex; gap: 1rem; flex-wrap: wrap; padding: 0.5rem 1rem;
            font-size: 0.68rem; background: #f9f9f9; border-top: 1px solid #eee;
        }
        .legend-item { display: flex; align-items: center; gap: 0.3rem; }
        .legend-color { width: 14px; height: 14px; border-radius: 3px; }
        .legend-color.profundo { background: var(--deep); }
        .legend-color.colaborativo { background: var(--collab); }
        .legend-color.superficial { background: var(--surface); }

        .timeline-semana-nav {
            display: flex; align-items: center; gap: 0.8rem; margin-bottom: 1rem; flex-wrap: wrap;
        }
        .btn-nav {
            padding: 0.4rem 0.9rem; font-size: 0.78rem; font-weight: 600;
            border: 2px solid var(--border); border-radius: 8px;
            cursor: pointer; background: white; transition: var(--transition);
        }
        .btn-nav:hover { background: #f0f0f0; }
        .semana-label {
            font-weight: 700; font-size: 0.9rem; color: var(--primary);
            min-width: 200px; text-align: center;
        }

        .modal-overlay {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.5); z-index: 200;
            display: flex; align-items: center; justify-content: center;
        }
        .modal {
            background: white; border-radius: var(--radius); padding: 1.6rem;
            width: 90%; max-width: 520px; box-shadow: 0 20px 50px rgba(0,0,0,0.3);
            animation: slideDown 0.3s ease; max-height: 85vh; overflow-y: auto;
        }
        @keyframes slideDown { from { transform: translateY(-30px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
        .modal h3 { margin-bottom: 0.8rem; font-size: 1rem; }
        .modal .btn-row { display: flex; gap: 0.6rem; margin-top: 1rem; }
        .btn-cancel { background: #eee; color: var(--text); flex: 1; }
        .btn-confirm { background: var(--gain); color: white; flex: 1; }
        .empty-state { text-align: center; padding: 2.5rem 1.5rem; color: var(--text-light); }
        .empty-state .empty-icon { font-size: 2.8rem; margin-bottom: 0.5rem; opacity: 0.4; }
        .toast {
            position: fixed; bottom: 1.5rem; right: 1.5rem;
            background: var(--primary); color: white; padding: 0.8rem 1.2rem;
            border-radius: var(--radius); font-weight: 600; font-size: 0.82rem;
            z-index: 300; animation: slideUp 0.3s ease, fadeOut 0.3s ease 2.5s forwards;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }
        @keyframes slideUp { from { transform: translateY(30px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
        @keyframes fadeOut { to { opacity: 0; transform: translateY(10px); } }
        .info-hint { font-size: 0.68rem; color: var(--text-light); margin-top: 0.1rem; font-style: italic; }
    </style>
</head>
<body>

    <header class="header">
        <div class="header-content">
            <h1>📋 Monitor de Atividades <span>| Coaching</span></h1>
            <div class="header-stats">
                <div class="stat-card em-andamento">
                    <span class="stat-value" id="statEmAndamento">0</span>
                    <span class="stat-label">Em andamento</span>
                </div>
                <div class="stat-card">
                    <span class="stat-value" id="statTotalTarefas">0</span>
                    <span class="stat-label">Tarefas</span>
                </div>
                <div class="stat-card">
                    <span class="stat-value" id="statGain">0%</span>
                    <span class="stat-label">Ganho ⚡</span>
                </div>
                <div class="stat-card">
                    <span class="stat-value" id="statDrain">0%</span>
                    <span class="stat-label">Dreno 🔋</span>
                </div>
            </div>
        </div>
    </header>

    <div class="main-container">
        <aside class="panel">
            <h2>▶️ Nova Atividade</h2>
            <form id="formNovaAtividade">
                <div class="form-group">
                    <label for="nomeAtividade">Nome da Atividade <span class="required">*</span></label>
                    <input type="text" id="nomeAtividade" placeholder="Ex: Relatório Mensal, Estudar..." required>
                </div>
                <div class="form-group">
                    <label for="dataInicioAtividade">📅 Data de Início <span class="required">*</span></label>
                    <input type="datetime-local" id="dataInicioAtividade" required>
                </div>
                <div class="form-group">
                    <label>Modo Operacional <span class="required">*</span></label>
                    <div class="mode-pills" id="modePillsAtividade">
                        <span class="mode-pill" data-mode="profundo">🧠 Profundo</span>
                        <span class="mode-pill" data-mode="colaborativo">🤝 Colaborativo</span>
                        <span class="mode-pill active" data-mode="superficial">📋 Superficial</span>
                    </div>
                    <input type="hidden" id="modoAtividade" value="superficial">
                </div>
                <div class="form-group">
                    <label for="dominioAtividade">Domínio da Vida <span class="required">*</span></label>
                    <select id="dominioAtividade" required>
                        <option value="">Selecione...</option>
                        <option>Carreira & Negócios</option>
                        <option>Relacionamento & Família</option>
                        <option>Corpo & Saúde</option>
                        <option>Mente & Espírito</option>
                        <option>Finanças Patrimoniais</option>
                        <option>Lar & Logística</option>
                    </select>
                </div>
                <div class="form-group">
                    <label for="frequenciaAtividade">Frequência</label>
                    <select id="frequenciaAtividade">
                        <option>Único</option>
                        <option>Diário</option>
                        <option selected>Semanal</option>
                        <option>Quinzenal</option>
                        <option>Mensal</option>
                    </select>
                </div>
                <button type="submit" class="btn btn-primary">▶️ Criar Atividade</button>
            </form>
            <div class="divider"><span>atalho</span></div>
            <button class="btn btn-accent" id="btnAtividadeRapida">⚡ Atividade Rápida (já concluída)</button>
            <div class="form-row" style="margin-top:0.5rem;">
                <button class="btn btn-success" id="btnExportar" style="flex:1;">💾 Exportar</button>
                <button class="btn btn-accent" id="btnImportar" style="flex:1;">📥 Importar</button>
            </div>
            <button class="btn btn-danger-outline" id="btnLimparTudo">🗑️ Limpar Tudo</button>
        </aside>

        <section class="panel">
            <div class="tabs">
                <span class="tab active" data-tab="lista">📋 Lista de Atividades</span>
                <span class="tab" data-tab="timeline">📊 Linha do Tempo</span>
            </div>
            <div class="tab-content active" id="tabLista">
                <div class="activities-header">
                    <h2>📊 Atividades</h2>
                    <div class="filter-pills" id="filterPills">
                        <span class="filter-pill active" data-filter="todas">Todas</span>
                        <span class="filter-pill" data-filter="em-andamento">🟡 Em andamento</span>
                        <span class="filter-pill" data-filter="concluidas">✅ Concluídas</span>
                        <span class="filter-pill" data-filter="Carreira & Negócios">💼 Carreira</span>
                        <span class="filter-pill" data-filter="ganho">⚡ Ganho</span>
                        <span class="filter-pill" data-filter="dreno">🔋 Dreno</span>
                    </div>
                </div>
                <div class="activities-grid" id="activitiesGrid">
                    <div class="empty-state"><div class="empty-icon">📭</div><p>Nenhuma atividade</p></div>
                </div>
            </div>
            <div class="tab-content" id="tabTimeline">
                <div class="timeline-semana-nav">
                    <button class="btn-nav" id="btnSemanaAnterior">◀ Semana Anterior</button>
                    <span class="semana-label" id="semanaLabel">--</span>
                    <button class="btn-nav" id="btnProximaSemana">Próxima Semana ▶</button>
                    <button class="btn-nav" id="btnSemanaAtual" style="margin-left:auto;">📅 Hoje</button>
                </div>
                <div class="timeline-legend">
                    <span class="legend-item"><span class="legend-color profundo"></span> Profundo</span>
                    <span class="legend-item"><span class="legend-color colaborativo"></span> Colaborativo</span>
                    <span class="legend-item"><span class="legend-color superficial"></span> Superficial</span>
                    <span>|</span>
                    <span class="legend-item">⬤ Ganho (borda verde)</span>
                    <span class="legend-item">⬤ Dreno (borda vermelha)</span>
                    <span class="legend-item">⬤ Neutro (borda laranja)</span>
                    <span>|</span>
                    <span class="legend-item">▬▬ Tracejado = Em andamento</span>
                </div>
                <div class="timeline-container" id="timelineContainer">
                    <div class="empty-state"><div class="empty-icon">📊</div><p>Nenhuma tarefa nesta semana</p></div>
                </div>
            </div>
        </section>
    </div>

    <!-- MODAIS -->
    <div class="modal-overlay" id="modalTarefa" style="display:none;">
        <div class="modal">
            <h3>➕ Adicionar Tarefa</h3>
            <p style="font-size:0.82rem;color:var(--text-light);margin-bottom:0.8rem;">Atividade: <strong id="modalTarefaAtividadeNome">--</strong></p>
            <div class="form-group"><label for="tarefaDescricao">Descrição da Tarefa <span class="required">*</span></label><input type="text" id="tarefaDescricao" required></div>
            <div class="form-row">
                <div class="form-group"><label for="tarefaInicio">📅 Início <span class="required">*</span></label><input type="datetime-local" id="tarefaInicio" required></div>
                <div class="form-group"><label for="tarefaFim">📅 Término <span class="required">*</span></label><input type="datetime-local" id="tarefaFim" required></div>
            </div>
            <div class="btn-row">
                <button class="btn btn-cancel" onclick="fecharModalTarefa()">Cancelar</button>
                <button class="btn btn-confirm" id="btnSalvarTarefa">💾 Salvar Tarefa</button>
            </div>
        </div>
    </div>

    <div class="modal-overlay" id="modalFinalizar" style="display:none;">
        <div class="modal">
            <h3>🏁 Finalizar Atividade</h3>
            <p style="font-size:0.82rem;color:var(--text-light);margin-bottom:0.8rem;"><strong id="modalFinalizarNome">--</strong><br>Tarefas: <span id="modalFinalizarTarefas">0</span> | Duração total: <strong id="modalFinalizarDuracao">--</strong></p>
            <div class="form-group"><label>Micro-Fonte de Energia <span class="required">*</span></label>
                <div class="energy-selector">
                    <div class="energy-option gain"><input type="radio" name="finalizarEnergia" value="ganho" id="finGanho" required><label for="finGanho">⚡ Ganho</label></div>
                    <div class="energy-option neutral"><input type="radio" name="finalizarEnergia" value="neutro" id="finNeutro"><label for="finNeutro">➖ Neutro</label></div>
                    <div class="energy-option drain"><input type="radio" name="finalizarEnergia" value="dreno" id="finDreno"><label for="finDreno">🔋 Dreno</label></div>
                </div>
            </div>
            <div class="form-group"><label for="finalizarAprendizado">📝 Micro-Aprendizado</label><textarea id="finalizarAprendizado" rows="2"></textarea></div>
            <div class="btn-row">
                <button class="btn btn-cancel" onclick="fecharModalFinalizar()">Cancelar</button>
                <button class="btn btn-confirm" id="btnConfirmarFinalizacao">✅ Finalizar Atividade</button>
            </div>
        </div>
    </div>

    <div class="modal-overlay" id="modalRapida" style="display:none;">
        <div class="modal">
            <h3>⚡ Atividade Rápida</h3>
            <div class="form-group"><label for="rapidaNome">Nome <span class="required">*</span></label><input type="text" id="rapidaNome" required></div>
            <div class="form-row">
                <div class="form-group"><label for="rapidaInicio">📅 Início <span class="required">*</span></label><input type="datetime-local" id="rapidaInicio" required></div>
                <div class="form-group"><label for="rapidaFim">📅 Término <span class="required">*</span></label><input type="datetime-local" id="rapidaFim" required></div>
            </div>
            <div class="form-group"><label>Energia <span class="required">*</span></label>
                <div class="energy-selector">
                    <div class="energy-option gain"><input type="radio" name="rapidaEnergia" value="ganho" required><label>⚡ Ganho</label></div>
                    <div class="energy-option neutral"><input type="radio" name="rapidaEnergia" value="neutro"><label>➖ Neutro</label></div>
                    <div class="energy-option drain"><input type="radio" name="rapidaEnergia" value="dreno"><label>🔋 Dreno</label></div>
                </div>
            </div>
            <div class="form-group"><label>Modo</label>
                <div class="mode-pills" id="rapidaModePills">
                    <span class="mode-pill" data-mode="profundo">🧠 Profundo</span>
                    <span class="mode-pill" data-mode="colaborativo">🤝 Colaborativo</span>
                    <span class="mode-pill active" data-mode="superficial">📋 Superficial</span>
                </div>
                <input type="hidden" id="rapidaModo" value="superficial">
            </div>
            <div class="form-row">
                <div class="form-group"><label for="rapidaDominio">Domínio</label><select id="rapidaDominio"><option>Carreira & Negócios</option><option>Relacionamento & Família</option><option>Corpo & Saúde</option><option>Mente & Espírito</option><option>Finanças Patrimoniais</option><option>Lar & Logística</option></select></div>
                <div class="form-group"><label for="rapidaFrequencia">Frequência</label><select id="rapidaFrequencia"><option>Único</option><option>Diário</option><option selected>Semanal</option><option>Mensal</option></select></div>
            </div>
            <div class="btn-row"><button class="btn btn-cancel" onclick="fecharModalRapida()">Cancelar</button><button class="btn btn-confirm" id="btnSalvarRapida">✅ Registrar</button></div>
        </div>
    </div>

    <div class="toast" id="toast" style="display:none;"></div>

    <script>
        // ==================== VERIFICAÇÃO DE LOCALSTORAGE ====================
        function verificarLocalStorage() {
            try {
                const test = '__storage_test__';
                localStorage.setItem(test, test);
                localStorage.removeItem(test);
                return true;
            } catch (e) {
                return false;
            }
        }

        if (!verificarLocalStorage()) {
            alert('⚠️ O armazenamento local está desabilitado ou indisponível.\n\n' +
                  'Seus dados NÃO serão salvos ao fechar o navegador.\n\n' +
                  'Possíveis motivos:\n' +
                  '- Modo anônimo/privado\n' +
                  '- Configurações de privacidade do navegador\n' +
                  '- Extensão bloqueando cookies\n\n' +
                  'Recomendação: use o botão "Exportar" regularmente para fazer backup.');
        }

        // ==================== ARMAZENAMENTO ====================
        const STORAGE_KEY = 'monitor_atividades_tarefas_v4';

        function carregar() {
            if (!verificarLocalStorage()) return [];
            try {
                const dados = localStorage.getItem(STORAGE_KEY);
                return dados ? JSON.parse(dados) : [];
            } catch (e) {
                console.error('Erro ao carregar dados:', e);
                return [];
            }
        }

        function salvar(dados) {
            if (!verificarLocalStorage()) {
                toast('⚠️ Dados não salvos! Faça backup manual.');
                return;
            }
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(dados));
            } catch (e) {
                console.error('Erro ao salvar:', e);
                toast('❌ Erro ao salvar! Tente exportar seus dados.');
            }
        }

        function gerarId() { return Date.now().toString(36) + Math.random().toString(36).substr(2, 5); }

        let atividades = carregar();
        let filtroAtivo = 'todas';
        let atividadeAlvoTarefa = null;
        let atividadeAlvoFinalizar = null;
        let semanaOffset = 0;

        function toast(msg) {
            const el = document.getElementById('toast');
            el.textContent = msg; el.style.display = 'block';
            el.style.animation = 'none'; el.offsetHeight;
            el.style.animation = 'slideUp 0.3s ease, fadeOut 0.3s ease 2.5s forwards';
            setTimeout(() => el.style.display = 'none', 2800);
        }

        function formatarDataHora(iso) {
            if (!iso) return '--';
            const d = new Date(iso);
            return `${String(d.getDate()).padStart(2,'0')}/${String(d.getMonth()+1).padStart(2,'0')}/${d.getFullYear()} ${String(d.getHours()).padStart(2,'0')}:${String(d.getMinutes()).padStart(2,'0')}`;
        }
        function formatarHora(iso) {
            if (!iso) return '--';
            const d = new Date(iso);
            return `${String(d.getHours()).padStart(2,'0')}:${String(d.getMinutes()).padStart(2,'0')}`;
        }
        function calcularDuracaoMinutos(inicio, fim) {
            if (!inicio || !fim) return 0;
            const diff = new Date(fim) - new Date(inicio);
            return diff > 0 ? Math.round(diff / 60000) : 0;
        }
        function formatarDuracao(min) {
            if (!min || min <= 0) return '0 min';
            if (min < 60) return `${min} min`;
            const h = Math.floor(min / 60), m = min % 60;
            return m === 0 ? `${h}h` : `${h}h ${m}min`;
        }
        function duracaoTotalAtividade(atividade) {
            if (!atividade.tarefas || atividade.tarefas.length === 0) return 0;
            return atividade.tarefas.reduce((t, tf) => t + (tf.duracao || 0), 0);
        }

        // ---------- SEMANA ----------
        function getInicioSemana(offset) {
            const agora = new Date();
            const diaSemana = agora.getDay();
            const diff = agora.getDate() - diaSemana + (diaSemana === 0 ? -6 : 1);
            const segunda = new Date(agora.setDate(diff));
            segunda.setHours(0,0,0,0);
            segunda.setDate(segunda.getDate() + (offset * 7));
            return segunda;
        }
        function getFimSemana(inicio) {
            const fim = new Date(inicio);
            fim.setDate(fim.getDate() + 6);
            fim.setHours(23,59,59,999);
            return fim;
        }
        function formatarDataSimples(d) {
            return `${String(d.getDate()).padStart(2,'0')}/${String(d.getMonth()+1).padStart(2,'0')}/${d.getFullYear()}`;
        }
        function diaSemanaNome(d) {
            const nomes = ['Domingo', 'Segunda', 'Terça', 'Quarta', 'Quinta', 'Sexta', 'Sábado'];
            return nomes[d.getDay()];
        }

        // ---------- LISTA ----------
        function filtrar() {
            if (filtroAtivo === 'todas') return atividades;
            if (filtroAtivo === 'em-andamento') return atividades.filter(a => !a.finalizada);
            if (filtroAtivo === 'concluidas') return atividades.filter(a => a.finalizada);
            if (filtroAtivo === 'ganho') return atividades.filter(a => a.energia === 'ganho');
            if (filtroAtivo === 'dreno') return atividades.filter(a => a.energia === 'dreno');
            return atividades.filter(a => a.dominio === filtroAtivo);
        }
        function renderizarTarefasResumo(atividade) {
            if (!atividade.tarefas || atividade.tarefas.length === 0)
                return '<div class="tarefas-resumo"><div class="sem-tarefas">📭 Nenhuma tarefa ainda</div></div>';
            let h = '<div class="tarefas-resumo">';
            atividade.tarefas.forEach((t, i) => {
                h += `<div class="tarefa-item"><span class="tarefa-numero">${i+1}</span><span class="tarefa-descricao">${t.descricao||'Tarefa'}</span><span class="tarefa-periodo">${formatarHora(t.inicio)}→${formatarHora(t.fim)}</span><span class="tarefa-duracao">⏱️${formatarDuracao(t.duracao)}</span>${!atividade.finalizada?`<button class="btn-remover-tarefa" onclick="removerTarefa('${atividade.id}','${t.id}')">✕</button>`:''}</div>`;
            });
            const total = duracaoTotalAtividade(atividade);
            h += `<div class="tarefas-total"><span>📊 ${atividade.tarefas.length} tarefa(s)</span><span class="total-valor">⏱️ ${formatarDuracao(total)}</span></div></div>`;
            return h;
        }
        function renderizarLista() {
            const lista = filtrar();
            const grid = document.getElementById('activitiesGrid');
            if (lista.length === 0) {
                grid.innerHTML = '<div class="empty-state"><div class="empty-icon">📭</div><p>Nenhuma atividade</p></div>';
            } else {
                grid.innerHTML = lista.map(a => {
                    const cls = a.finalizada ? `concluida-${a.energia||'neutral'}` : 'em-andamento';
                    const dtFim = a.tarefas?.length ? a.tarefas.reduce((u,t)=>t.fim>u?t.fim:u, a.tarefas[0].fim) : null;
                    return `<div class="activity-card ${cls}">
                        <div class="card-header"><h3>${a.nome}</h3><span class="card-domain">${a.dominio}</span></div>
                        <div class="card-meta"><span>📅 ${formatarDataHora(a.dataInicio)}</span>${a.finalizada&&dtFim?`<span>🏁 ${formatarDataHora(dtFim)}</span>`:''}<span>🔄${a.frequencia}</span><span class="badge badge-mode ${a.modo}">${a.modo}</span>${a.finalizada?`<span class="badge badge-energy ${a.energia}">${a.energia==='ganho'?'⚡Ganho':a.energia==='dreno'?'🔋Dreno':'➖Neutro'}</span>`:''}<span class="badge badge-status ${a.finalizada?'concluida':'andamento'}">${a.finalizada?'✅Concluída':'🟡Em andamento'}</span></div>
                        ${renderizarTarefasResumo(a)}
                        ${a.aprendizado?`<div class="card-notes">💡${a.aprendizado}</div>`:''}
                        <div class="card-actions">${!a.finalizada?`<button class="btn-xs btn-add-tarefa" onclick="abrirModalTarefa('${a.id}')">➕Tarefa</button><button class="btn-xs btn-finalizar" onclick="abrirModalFinalizar('${a.id}')">🏁Finalizar</button>`:''}<button class="btn-xs btn-excluir" onclick="excluirAtividade('${a.id}')">🗑️Excluir</button></div>
                    </div>`;
                }).join('');
            }
            atualizarDashboard();
        }
        function atualizarDashboard() {
            const emAnd = atividades.filter(a=>!a.finalizada).length;
            const concl = atividades.filter(a=>a.finalizada);
            const tts = atividades.reduce((s,a)=>s+(a.tarefas?.length||0),0);
            const g = concl.filter(a=>a.energia==='ganho').length;
            const d = concl.filter(a=>a.energia==='dreno').length;
            document.getElementById('statEmAndamento').textContent = emAnd;
            document.getElementById('statTotalTarefas').textContent = tts;
            document.getElementById('statGain').textContent = concl.length>0?Math.round((g/concl.length)*100)+'%':'0%';
            document.getElementById('statDrain').textContent = concl.length>0?Math.round((d/concl.length)*100)+'%':'0%';
        }

        // ---------- LINHA DO TEMPO HORIZONTAL ----------
        function gerarMarcacoesEixo() {
            let marcas = '';
            for (let h = 0; h <= 24; h += 2) {
                const left = (h / 24) * 100;
                marcas += `<div class="timeline-eixo-marcacao" style="left:${left}%;">${h}h</div>`;
                marcas += `<div class="timeline-eixo-linha" style="left:${left}%;"></div>`;
            }
            return marcas;
        }

        function renderizarTimeline() {
            const container = document.getElementById('timelineContainer');
            const inicioSemana = getInicioSemana(semanaOffset);
            const fimSemana = getFimSemana(inicioSemana);
            document.getElementById('semanaLabel').textContent = `${formatarDataSimples(inicioSemana)} → ${formatarDataSimples(fimSemana)}`;

            const tarefasSemana = [];
            atividades.forEach(atv => {
                if (atv.tarefas) {
                    atv.tarefas.forEach(t => {
                        const d = new Date(t.inicio);
                        if (d >= inicioSemana && d <= fimSemana) {
                            tarefasSemana.push({...t, atividadeNome: atv.nome, atividadeId: atv.id, modo: atv.modo, energia: atv.energia, finalizada: atv.finalizada, dominio: atv.dominio});
                        }
                    });
                }
            });

            if (tarefasSemana.length === 0) {
                container.innerHTML = '<div class="empty-state"><div class="empty-icon">📊</div><p>Nenhuma tarefa nesta semana</p></div>';
                return;
            }

            const diasMap = {};
            tarefasSemana.forEach(t => {
                const d = new Date(t.inicio);
                const chave = `${d.getFullYear()}-${d.getMonth()}-${d.getDate()}`;
                if (!diasMap[chave]) diasMap[chave] = { data: d, tarefas: [] };
                diasMap[chave].tarefas.push(t);
            });

            const diasOrdenados = Object.values(diasMap).sort((a,b) => a.data - b.data);
            let html = '';
            diasOrdenados.forEach(dia => {
                const totalMinDia = dia.tarefas.reduce((s,t) => s + (t.duracao||0), 0);
                dia.tarefas.sort((a,b) => new Date(a.inicio) - new Date(b.inicio));
                html += `
                <div class="timeline-day">
                    <div class="timeline-day-header">
                        <span class="dia-semana">${diaSemanaNome(dia.data)}</span>
                        <span class="data-dia">${formatarDataSimples(dia.data)}</span>
                        <span class="total-dia">⏱️ ${formatarDuracao(totalMinDia)}</span>
                    </div>
                    <div class="timeline-eixo">${gerarMarcacoesEixo()}</div>
                    <div class="timeline-tracks">
                        ${dia.tarefas.map(t => {
                            const ini = new Date(t.inicio);
                            const fim = new Date(t.fim);
                            const minutosInicio = ini.getHours() * 60 + ini.getMinutes();
                            const duracao = t.duracao || 0;
                            const leftPct = (minutosInicio / 1440) * 100;
                            const widthPct = (duracao / 1440) * 100;
                            const modoClass = `modo-${t.modo}`;
                            const energiaClass = t.finalizada ? `energia-${t.energia||'neutro'}` : 'em-andamento';
                            const label = `${t.atividadeNome}: ${t.descricao||'Tarefa'} (${formatarHora(t.inicio)}→${formatarHora(t.fim)})`;
                            return `<div class="timeline-track"><div class="timeline-bar-h ${modoClass} ${energiaClass}" style="left:${leftPct}%; width:${Math.max(widthPct, 0.5)}%;" title="${label}">${t.descricao||t.atividadeNome}</div></div>`;
                        }).join('')}
                    </div>
                </div>`;
            });
            container.innerHTML = html;
        }

        // ==================== EXPORTAÇÃO / IMPORTAÇÃO ====================
        function exportarDados() {
            const blob = new Blob([JSON.stringify(atividades, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `backup_atividades_${new Date().toISOString().slice(0,10)}.json`;
            a.click();
            URL.revokeObjectURL(url);
            toast('💾 Backup exportado!');
        }

        function importarDados() {
            const input = document.createElement('input');
            input.type = 'file';
            input.accept = '.json';
            input.onchange = (e) => {
                const file = e.target.files[0];
                if (!file) return;
                const reader = new FileReader();
                reader.onload = (event) => {
                    try {
                        const dados = JSON.parse(event.target.result);
                        if (!Array.isArray(dados)) throw new Error('Formato inválido');
                        atividades = dados;
                        salvar(atividades);
                        renderizarLista();
                        renderizarTimeline();
                        toast('📥 Dados restaurados com sucesso!');
                    } catch (err) {
                        toast('❌ Arquivo inválido. Selecione um backup .json válido.');
                    }
                };
                reader.readAsText(file);
            };
            input.click();
        }

        // ==================== CRUD E EVENTOS ====================
        document.querySelectorAll('#modePillsAtividade .mode-pill').forEach(p => {
            p.addEventListener('click', () => {
                document.querySelectorAll('#modePillsAtividade .mode-pill').forEach(x => x.classList.remove('active'));
                p.classList.add('active');
                document.getElementById('modoAtividade').value = p.dataset.mode;
            });
        });
        document.getElementById('formNovaAtividade').addEventListener('submit', e => {
            e.preventDefault();
            const nome = document.getElementById('nomeAtividade').value.trim();
            const inicio = document.getElementById('dataInicioAtividade').value;
            const modo = document.getElementById('modoAtividade').value;
            const dominio = document.getElementById('dominioAtividade').value;
            const freq = document.getElementById('frequenciaAtividade').value;
            if (!nome || !inicio || !dominio) return toast('⚠️ Preencha os campos obrigatórios.');
            atividades.unshift({ id: gerarId(), nome, dataInicio: inicio, modo, dominio, frequencia: freq, tarefas: [], finalizada: false, energia: null, aprendizado: null });
            salvar(atividades);
            renderizarLista();
            renderizarTimeline();
            document.getElementById('formNovaAtividade').reset();
            document.getElementById('modoAtividade').value = 'superficial';
            document.querySelectorAll('#modePillsAtividade .mode-pill').forEach(x => x.classList.remove('active'));
            document.querySelector('#modePillsAtividade .mode-pill[data-mode="superficial"]').classList.add('active');
            document.getElementById('frequenciaAtividade').value = 'Semanal';
            toast('▶️ Atividade criada!');
        });

        window.abrirModalTarefa = function(id) {
            atividadeAlvoTarefa = atividades.find(a => a.id === id);
            if (!atividadeAlvoTarefa) return;
            document.getElementById('modalTarefaAtividadeNome').textContent = atividadeAlvoTarefa.nome;
            document.getElementById('tarefaDescricao').value = '';
            const agora = new Date();
            const off = agora.getTimezoneOffset();
            const iso = new Date(agora.getTime() - off * 60000).toISOString().slice(0, 16);
            document.getElementById('tarefaInicio').value = iso;
            document.getElementById('tarefaFim').value = '';
            document.getElementById('modalTarefa').style.display = 'flex';
        };
        window.fecharModalTarefa = function() { document.getElementById('modalTarefa').style.display = 'none'; atividadeAlvoTarefa = null; };
        document.getElementById('btnSalvarTarefa').addEventListener('click', () => {
            if (!atividadeAlvoTarefa) return;
            const d = document.getElementById('tarefaDescricao').value.trim();
            const ini = document.getElementById('tarefaInicio').value;
            const fim = document.getElementById('tarefaFim').value;
            if (!d || !ini || !fim) return toast('⚠️ Preencha todos os campos.');
            const dur = calcularDuracaoMinutos(ini, fim);
            if (dur <= 0) return toast('⚠️ Término deve ser posterior ao início.');
            if (!atividadeAlvoTarefa.tarefas) atividadeAlvoTarefa.tarefas = [];
            atividadeAlvoTarefa.tarefas.push({ id: gerarId(), descricao: d, inicio: ini, fim, duracao: dur });
            salvar(atividades);
            fecharModalTarefa();
            renderizarLista();
            renderizarTimeline();
            toast(`➕ Tarefa adicionada (${formatarDuracao(dur)})`);
        });
        document.getElementById('modalTarefa').addEventListener('click', function(e) { if (e.target === this) fecharModalTarefa(); });

        window.removerTarefa = function(atvId, tarId) {
            const atv = atividades.find(a => a.id === atvId);
            if (!atv || atv.finalizada) return;
            if (confirm('Remover esta tarefa?')) { atv.tarefas = atv.tarefas.filter(t => t.id !== tarId); salvar(atividades); renderizarLista(); renderizarTimeline(); toast('🗑️ Tarefa removida.'); }
        };
        window.abrirModalFinalizar = function(id) {
            atividadeAlvoFinalizar = atividades.find(a => a.id === id);
            if (!atividadeAlvoFinalizar) return;
            document.getElementById('modalFinalizarNome').textContent = atividadeAlvoFinalizar.nome;
            document.getElementById('modalFinalizarTarefas').textContent = (atividadeAlvoFinalizar.tarefas || []).length;
            document.getElementById('modalFinalizarDuracao').textContent = formatarDuracao(duracaoTotalAtividade(atividadeAlvoFinalizar));
            document.getElementById('finalizarAprendizado').value = '';
            document.querySelectorAll('input[name="finalizarEnergia"]').forEach(r => r.checked = false);
            document.getElementById('modalFinalizar').style.display = 'flex';
        };
        window.fecharModalFinalizar = function() { document.getElementById('modalFinalizar').style.display = 'none'; atividadeAlvoFinalizar = null; };
        document.getElementById('btnConfirmarFinalizacao').addEventListener('click', () => {
            if (!atividadeAlvoFinalizar) return;
            const en = document.querySelector('input[name="finalizarEnergia"]:checked');
            if (!en) return toast('⚠️ Selecione a energia.');
            atividadeAlvoFinalizar.energia = en.value;
            atividadeAlvoFinalizar.aprendizado = document.getElementById('finalizarAprendizado').value.trim() || null;
            atividadeAlvoFinalizar.finalizada = true;
            salvar(atividades);
            fecharModalFinalizar();
            renderizarLista();
            renderizarTimeline();
            toast('✅ Atividade finalizada!');
        });
        document.getElementById('modalFinalizar').addEventListener('click', function(e) { if (e.target === this) fecharModalFinalizar(); });

        window.excluirAtividade = function(id) {
            if (confirm('Excluir esta atividade e suas tarefas?')) { atividades = atividades.filter(a => a.id !== id); salvar(atividades); renderizarLista(); renderizarTimeline(); toast('🗑️ Atividade excluída.'); }
        };

        // Atividade Rápida
        document.querySelectorAll('#rapidaModePills .mode-pill').forEach(p => {
            p.addEventListener('click', () => {
                document.querySelectorAll('#rapidaModePills .mode-pill').forEach(x => x.classList.remove('active'));
                p.classList.add('active');
                document.getElementById('rapidaModo').value = p.dataset.mode;
            });
        });
        document.getElementById('btnAtividadeRapida').addEventListener('click', () => {
            document.getElementById('rapidaNome').value = ''; document.getElementById('rapidaInicio').value = ''; document.getElementById('rapidaFim').value = '';
            document.querySelectorAll('input[name="rapidaEnergia"]').forEach(r => r.checked = false);
            document.getElementById('rapidaModo').value = 'superficial';
            document.querySelectorAll('#rapidaModePills .mode-pill').forEach(x => x.classList.remove('active'));
            document.querySelector('#rapidaModePills .mode-pill[data-mode="superficial"]').classList.add('active');
            document.getElementById('modalRapida').style.display = 'flex';
        });
        window.fecharModalRapida = function() { document.getElementById('modalRapida').style.display = 'none'; };
        document.getElementById('btnSalvarRapida').addEventListener('click', () => {
            const n = document.getElementById('rapidaNome').value.trim();
            const ini = document.getElementById('rapidaInicio').value;
            const fim = document.getElementById('rapidaFim').value;
            const en = document.querySelector('input[name="rapidaEnergia"]:checked');
            const mod = document.getElementById('rapidaModo').value;
            const dom = document.getElementById('rapidaDominio').value;
            const fr = document.getElementById('rapidaFrequencia').value;
            if (!n || !ini || !fim || !en) return toast('⚠️ Preencha todos os campos.');
            const dur = calcularDuracaoMinutos(ini, fim);
            if (dur <= 0) return toast('⚠️ Término posterior ao início.');
            atividades.unshift({ id: gerarId(), nome: n, dataInicio: ini, modo: mod, dominio: dom, frequencia: fr, tarefas: [{ id: gerarId(), descricao: n, inicio: ini, fim, duracao: dur }], finalizada: true, energia: en.value, aprendizado: null });
            salvar(atividades);
            fecharModalRapida();
            renderizarLista();
            renderizarTimeline();
            toast('✅ Atividade rápida registrada!');
        });
        document.getElementById('modalRapida').addEventListener('click', function(e) { if (e.target === this) fecharModalRapida(); });

        // Exportar / Importar
        document.getElementById('btnExportar').addEventListener('click', exportarDados);
        document.getElementById('btnImportar').addEventListener('click', importarDados);

        // Limpar tudo
        document.getElementById('btnLimparTudo').addEventListener('click', () => {
            if (atividades.length === 0) return toast('📭 Nada para limpar.');
            if (confirm('⚠️ Excluir TODAS as atividades?')) { atividades = []; salvar(atividades); renderizarLista(); renderizarTimeline(); toast('🗑️ Tudo removido.'); }
        });

        // Filtros
        document.querySelectorAll('#filterPills .filter-pill').forEach(p => {
            p.addEventListener('click', () => {
                document.querySelectorAll('#filterPills .filter-pill').forEach(x => x.classList.remove('active'));
                p.classList.add('active');
                filtroAtivo = p.dataset.filter;
                renderizarLista();
            });
        });

        // Tabs
        document.querySelectorAll('.tab').forEach(tab => {
            tab.addEventListener('click', () => {
                document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
                tab.classList.add('active');
                document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
                const target = tab.dataset.tab;
                if (target === 'lista') document.getElementById('tabLista').classList.add('active');
                if (target === 'timeline') { document.getElementById('tabTimeline').classList.add('active'); renderizarTimeline(); }
            });
        });

        // Navegação semana
        document.getElementById('btnSemanaAnterior').addEventListener('click', () => { semanaOffset--; renderizarTimeline(); });
        document.getElementById('btnProximaSemana').addEventListener('click', () => { semanaOffset++; renderizarTimeline(); });
        document.getElementById('btnSemanaAtual').addEventListener('click', () => { semanaOffset = 0; renderizarTimeline(); });

        // Inicialização
        const agora = new Date();
        const off = agora.getTimezoneOffset();
        document.getElementById('dataInicioAtividade').value = new Date(agora.getTime() - off * 60000).toISOString().slice(0, 16);
        renderizarLista();
        renderizarTimeline();
    </script>
</body>
</html>
