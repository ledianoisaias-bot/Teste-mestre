<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <title>Quiz Voz Contínuo – 10 Artigos em Periodontia & Saúde Bucal (100 questões)</title>
  <style>
    :root {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: #0f172a;
      color: #e5e7eb;
    }
    body {
      margin: 0;
      padding: 0;
      display: flex;
      min-height: 100vh;
      align-items: center;
      justify-content: center;
    }
    .app {
      background: #020617;
      border-radius: 16px;
      padding: 24px;
      max-width: 900px;
      width: 100%;
      box-shadow: 0 20px 40px rgba(0,0,0,0.5);
      border: 1px solid #1f2937;
    }
    h1 {
      margin-top: 0;
      font-size: 1.6rem;
      color: #f97316;
      text-align: center;
    }
    .meta {
      display: flex;
      justify-content: space-between;
      font-size: 0.9rem;
      margin-bottom: 8px;
      color: #9ca3af;
      gap: 8px;
      flex-wrap: wrap;
    }
    .progress-bar {
      width: 100%;
      height: 8px;
      background: #111827;
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 20px;
    }
    .progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg,#22c55e,#16a34a);
      transition: width 0.3s ease;
    }
    .question-box {
      background: #020617;
      border-radius: 12px;
      padding: 16px;
      border: 1px solid #1f2937;
      margin-bottom: 16px;
    }
    .question-text {
      font-size: 1rem;
      margin-bottom: 12px;
    }
    .options {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-bottom: 12px;
    }
    .option-btn {
      border-radius: 999px;
      padding: 10px 16px;
      border: 1px solid #1f2937;
      background: #020617;
      color: #e5e7eb;
      text-align: left;
      cursor: pointer;
      font-size: 0.95rem;
      transition: all 0.15s ease;
    }
    .option-btn:hover {
      background: #111827;
    }
    .option-btn.selected {
      border-color: #38bdf8;
      background: #0f172a;
    }
    .option-btn.correct {
      border-color: #22c55e;
      background: #052e16;
    }
    .option-btn.incorrect {
      border-color: #ef4444;
      background: #450a0a;
    }
    .controls {
      display: flex;
      gap: 8px;
      margin-bottom: 10px;
      flex-wrap: wrap;
    }
    button.action {
      border-radius: 999px;
      padding: 10px 16px;
      border: none;
      cursor: pointer;
      font-size: 0.9rem;
      font-weight: 500;
      background: #f97316;
      color: #111827;
      transition: background 0.15s ease, transform 0.05s ease;
    }
    button.action.secondary {
      background: #111827;
      color: #e5e7eb;
    }
    button.action.voice {
      background: #22c55e;
      color: #022c22;
    }
    button.action.voice.listening {
      background: #ef4444;
      color: #fee2e2;
    }
    button.action:hover {
      background: #fb923c;
    }
    button.action.secondary:hover {
      background: #1f2937;
    }
    button.action.voice:hover {
      background: #4ade80;
    }
    button.action:active {
      transform: scale(0.98);
    }
    .feedback {
      font-size: 0.95rem;
      margin-bottom: 4px;
    }
    .feedback.correct {
      color: #4ade80;
    }
    .feedback.incorrect {
      color: #f97316;
    }
    .comment {
      font-size: 0.9rem;
      color: #d1d5db;
      margin-bottom: 4px;
    }
    .reference {
      font-size: 0.8rem;
      color: #9ca3af;
    }
    .score-box {
      margin-top: 16px;
      padding-top: 10px;
      border-top: 1px dashed #1f2937;
      font-size: 0.9rem;
      color: #9ca3af;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 6px;
    }
    .badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.8rem;
      border: 1px solid #1f2937;
      background: #020617;
      color: #e5e7eb;
    }
    .hint {
      font-size: 0.75rem;
      color: #9ca3af;
      margin-top: 4px;
    }
    @media (max-width: 640px) {
      .app { border-radius: 0; height: 100vh; max-width: 100%; }
    }
  </style>
</head>
<body>
  <div class="app">
    <h1>Quiz Voz Contínuo – 10 Artigos em Periodontia &amp; Saúde Bucal (100 questões)</h1>
    <div class="meta">
      <div id="question-counter">Questão 1 de 100</div>
      <div id="score-counter">Acertos: 0</div>
    </div>
    <div class="progress-bar">
      <div class="progress-fill" id="progress-fill"></div>
    </div>

    <div class="question-box">
      <div class="question-text" id="question-text"></div>
      <div class="options" id="options-container"></div>

      <div class="controls">
        <button class="action secondary" id="btn-read">🔊 Ler questão</button>
        <button class="action voice" id="btn-voice">🎙️ Ativar modo voz contínuo</button>
        <button class="action" id="btn-confirm">Confirmar resposta</button>
        <button class="action secondary" id="btn-next" disabled>Próxima questão</button>
        <button class="action secondary" id="btn-restart">Reiniciar quiz</button>
      </div>
      <div class="hint">
        Voz: diga por exemplo <strong>"alternativa A"</strong>, <strong>"alternativa B"</strong>, <strong>"alternativa C"</strong> ou <strong>"alternativa D"</strong>.
      </div>

      <div id="feedback" class="feedback"></div>
      <div id="comment" class="comment"></div>
      <div id="reference" class="reference"></div>
    </div>

    <div class="score-box">
      <div><span class="badge" id="final-score-badge">Progresso: 0%</span></div>
      <div id="status-text">Status: em andamento</div>
    </div>
  </div>

  <script>
    // ===============================
    //  QUESTÕES (100 questões)
    // ===============================
    const questions = [
      // === ARTIGO 1 – Adesivos universais × dentina ===
      {
        text: "1) No estudo de Hardan sobre adesivos universais à dentina, qual técnica aumentou a força de união?",
        options: [
          "Reduzir o tempo de aplicação para 5 segundos",
          "Aplicação ativa (scrubbing) do adesivo",
          "Uso de dessensibilizante antes do adesivo",
          "Não evaporar o solvente com ar"
        ],
        correct: 1,
        comment: "A aplicação ativa (scrubbing) melhora a infiltração dos monômeros e a remoção de solvente, aumentando a resistência de união.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin: Systematic Review and Meta-analysis."
      },
      {
        text: "2) Segundo o mesmo artigo, qual estratégia prejudica a força de união dos adesivos universais?",
        options: [
          "Aplicação em múltiplas camadas",
          "Tempo de aplicação reduzido",
          "Tempo de fotoativação prolongado",
          "Uso de camada hidrofóbica adicional"
        ],
        correct: 1,
        comment: "Tempo de aplicação reduzido não permite infiltração adequada e resulta em interface adesiva mais frágil.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "3) Qual das opções abaixo foi considerada benéfica para a longevidade da união adesiva à dentina?",
        options: [
          "Dessensibilizante antes do adesivo",
          "Ethanol-wet bonding",
          "Dispensa de jato de ar",
          "Fotoativação com menor intensidade"
        ],
        correct: 1,
        comment: "A técnica de ethanol-wet bonding melhora a infiltração e reduz o colapso de colágeno, favorecendo a estabilidade da interface.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "4) A aplicação de uma camada hidrofóbica sobre o adesivo universal tem qual principal efeito?",
        options: [
          "Aumentar a sorção de água",
          "Reduzir a nanoinfiltração e a degradação",
          "Diminuir a espessura do filme de adesivo",
          "Impedir a infiltração monomérica"
        ],
        correct: 1,
        comment: "Uma camada hidrofóbica adicional reduz sorção de água e nanoinfiltração, protegendo a interface adesiva.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "5) A inibição de MMPs com clorexidina ou outros agentes, quando associada aos universais, tem efeito:",
        options: [
          "Nocivo imediato à união",
          "Benéfico na estabilidade em longo prazo",
          "Irrelevante em qualquer tempo",
          "Exclusivo para esmalte"
        ],
        correct: 1,
        comment: "A inibição de MMPs reduz degradação da matriz colágena e tende a preservar a união ao longo do tempo.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "6) O aumento do tempo de fotoativação dos universais promove:",
        options: [
          "Menor grau de conversão",
          "Maior grau de conversão e melhor desempenho mecânico",
          "Aumento de sorção de água",
          "Impossibilidade de polimerização completa"
        ],
        correct: 1,
        comment: "Fotoativação mais prolongada favorece o grau de conversão dos monômeros e melhora a resistência de união.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "7) Em relação à estratégia de condicionamento, o estudo sugere que os universais:",
        options: [
          "Devem ser usados apenas em modo autocondicionante",
          "Podem se beneficiar do modo etch-and-rinse em determinadas situações",
          "Não podem ser aplicados sobre esmalte",
          "São incompatíveis com condicionamento prévio"
        ],
        correct: 1,
        comment: "Alguns universais têm melhor desempenho em esmalte quando usados com ácido fosfórico prévio (etch-and-rinse seletivo).",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "8) Uma das limitações citadas na revisão sobre universais à dentina é:",
        options: [
          "Ausência total de ensaios clínicos",
          "Heterogeneidade de protocolos e desfechos entre estudos",
          "Proibição de uso clínico dos adesivos",
          "Impossibilidade de uso em dentina esclerosada"
        ],
        correct: 1,
        comment: "A grande variação metodológica dificulta comparações diretas e metanálises robustas.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "9) A influência do jato de ar na interface adesiva está relacionada a:",
        options: [
          "Aumentar a espessura residual de solvente se insuficiente",
          "Não ter qualquer papel",
          "Promover microfissuras obrigatoriamente",
          "Remover completamente o monômero funcional"
        ],
        correct: 0,
        comment: "Secagem insuficiente deixa solvente residual e diminui o grau de conversão e a resistência de união.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "10) No contexto da revisão, uma recomendação prática para uso clínico de universais em dentina seria:",
        options: [
          "Aplicar rapidamente e sem fricção",
          "Reduzir ao máximo o tempo de aplicação",
          "Aplicar com fricção e respeitar tempo mínimo recomendado",
          "Evitar o uso em dentina profunda"
        ],
        correct: 2,
        comment: "Aplicação ativa e respeito ao tempo mínimo do fabricante são estratégias consistentes com os achados.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },

      // === ARTIGO 2 – Adesivos universais × zircônia ===
      {
        text: "11) No estudo sobre adesivos universais à zircônia, qual componente foi apontado como chave para a união química?",
        options: [
          "HEMA",
          "Bis-GMA",
          "10-MDP",
          "Silano isolado"
        ],
        correct: 2,
        comment: "O monômero 10-MDP é crucial para a ligação química à zircônia via interação com grupos óxido/metálicos.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia Substrates."
      },
      {
        text: "12) Após jateamento com alumina, como se comportaram os adesivos universais em relação aos primers fosfatados para zircônia?",
        options: [
          "Desempenho inferior em todos os cenários",
          "Desempenho semelhante ou superior",
          "Somente superior em amostras não envelhecidas",
          "Sem adesão mensurável"
        ],
        correct: 1,
        comment: "Os universais mostraram desempenho semelhante ou superior aos primers fosfatados quando associados ao jateamento com alumina.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "13) Qual tratamento de superfície foi mais frequentemente associado à boa união à zircônia?",
        options: [
          "Condicionamento com ácido fosfórico",
          "Condicionamento com ácido fluorídrico",
          "Jateamento com partículas de alumina",
          "Nenhum tratamento de superfície"
        ],
        correct: 2,
        comment: "O jateamento com alumina aumentou rugosidade e energia superficial, favorecendo microrretenção e contato químico.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "14) De forma geral, após tratamento triboquímico com sílica, o uso de silano isolado foi:",
        options: [
          "Sempre superior aos adesivos universais",
          "Inferior em todos os estudos",
          "Sem diferença consistente em relação aos universais",
          "Proibido pelos fabricantes"
        ],
        correct: 2,
        comment: "Após tratamento triboquímico, silano e universais apresentaram resultados semelhantes, sem clara superioridade.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "15) Um dos universais com melhor desempenho na união à zircônia continha:",
        options: [
          "Alto teor de HEMA",
          "Alta carga de partículas",
          "Maior concentração de 10-MDP",
          "Somente monômeros hidrofílicos"
        ],
        correct: 2,
        comment: "Adesivos com maior concentração de MDP tendem a ter melhor desempenho químico com a zircônia.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "16) A termociclagem nas amostras de zircônia serviu para:",
        options: [
          "Simular envelhecimento clínico",
          "Aumentar a rugosidade superficial",
          "Remover o MDP da interface",
          "Reduzir a energia superficial"
        ],
        correct: 0,
        comment: "A termociclagem é utilizada como método de envelhecimento artificial para testar durabilidade da união.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "17) Uma limitação destacada na revisão sobre universais em zircônia foi:",
        options: [
          "Ausência total de estudos in vitro",
          "Grande heterogeneidade de protocolos de tratamento de superfície",
          "Proibição ética de jateamento",
          "Inexistência de uso clínico da zircônia"
        ],
        correct: 1,
        comment: "A ampla variação de protocolos dificulta comparações e metanálises mais fortes.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "18) Em termos clínicos, a revisão sugere que os adesivos universais podem:",
        options: [
          "Substituir com segurança todos os primers sem análise crítica",
          "Ser considerados como alternativa viável, desde que associado algum condicionamento mecânico",
          "Ser usados sem qualquer preparo superficial",
          "Nunca serem usados em zircônia"
        ],
        correct: 1,
        comment: "Os universais são alternativas interessantes, especialmente quando combinados a jateamento ou triboquímico.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "19) O principal tipo de estudo incluído na revisão de zircônia foi:",
        options: [
          "Ensaio clínico randomizado",
          "Estudos in vitro de resistência de união",
          "Estudo de coorte",
          "Estudo ecológico"
        ],
        correct: 1,
        comment: "A maior parte das evidências vem de ensaios in vitro de resistência de união.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "20) A recomendação geral da revisão para clínica é considerar:",
        options: [
          "Uso arbitrário de qualquer adesivo",
          "Compatibilidade do sistema, presença de MDP e protocolo de superfície",
          "Evitar qualquer tipo de condicionamento",
          "Não utilizar zircônia em próteses fixas"
        ],
        correct: 1,
        comment: "O clínico deve atentar para química do adesivo (MDP), protocolo de jateamento e recomendações do fabricante.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },

      // === ARTIGO 3 – Sindemia obesidade, RI, cárie e periodontite ===
      {
        text: "21) No estudo sindêmico com adolescentes, qual conjunto de fatores esteve associado à maior carga de doença oral?",
        options: [
          "Baixo consumo de açúcar e alta escolaridade",
          "Desigualdade social, obesidade e resistência à insulina",
          "Prática intensa de atividade física e dieta restrita",
          "Uso regular de fio dental e bochechos"
        ],
        correct: 1,
        comment: "Desigualdades sociais, obesidade e resistência à insulina integraram o quadro sindêmico com cárie e periodontite.",
        reference: "Artigo – Obesity, Insulin Resistance, Caries and Periodontitis: Syndemic Framework."
      },
      {
        text: "22) O desfecho principal do estudo sindêmico foi:",
        options: [
          "Perda dentária total",
          "Índice de placa visível isolado",
          "Carga de doença oral crônica (cárie + periodontite)",
          "Apenas profundidade de sondagem"
        ],
        correct: 2,
        comment: "Os autores trabalharam com uma variável latente representando a carga de doença oral crônica.",
        reference: "Artigo – Obesity, Insulin Resistance, Caries and Periodontitis: Syndemic Framework."
      },
      {
        text: "23) O tipo de modelo estatístico usado para avaliar interações entre condições no estudo foi:",
        options: [
          "Regressão linear simples",
          "Modelo de equações estruturais (SEM)",
          "ANOVA de uma via",
          "Teste t pareado"
        ],
        correct: 1,
        comment: "Foi utilizado SEM para modelar relações entre fatores sociais, metabólicos e desfechos orais.",
        reference: "Artigo – Obesity, Insulin Resistance, Caries and Periodontitis: Syndemic Framework."
      },
      {
        text: "24) O conceito de 'sindemia' no estudo indica que:",
        options: [
          "As doenças ocorrem de forma independente",
          "As doenças competem entre si por recursos",
          "As doenças interagem negativamente e se potencializam",
          "Não há relação entre condições sistêmicas e bucais"
        ],
        correct: 2,
        comment: "Sindemia expressa a interação sinérgica de múltiplas doenças influenciadas por contexto social.",
        reference: "Artigo – Obesity, Insulin Resistance, Caries and Peri<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <title>Quiz Voz Contínuo – 10 Artigos em Periodontia & Saúde Bucal (100 questões)</title>
  <style>
    :root {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: #0f172a;
      color: #e5e7eb;
    }
    body {
      margin: 0;
      padding: 0;
      display: flex;
      min-height: 100vh;
      align-items: center;
      justify-content: center;
    }
    .app {
      background: #020617;
      border-radius: 16px;
      padding: 24px;
      max-width: 900px;
      width: 100%;
      box-shadow: 0 20px 40px rgba(0,0,0,0.5);
      border: 1px solid #1f2937;
    }
    h1 {
      margin-top: 0;
      font-size: 1.6rem;
      color: #f97316;
      text-align: center;
    }
    .meta {
      display: flex;
      justify-content: space-between;
      font-size: 0.9rem;
      margin-bottom: 8px;
      color: #9ca3af;
      gap: 8px;
      flex-wrap: wrap;
    }
    .progress-bar {
      width: 100%;
      height: 8px;
      background: #111827;
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 20px;
    }
    .progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg,#22c55e,#16a34a);
      transition: width 0.3s ease;
    }
    .question-box {
      background: #020617;
      border-radius: 12px;
      padding: 16px;
      border: 1px solid #1f2937;
      margin-bottom: 16px;
    }
    .question-text {
      font-size: 1rem;
      margin-bottom: 12px;
    }
    .options {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-bottom: 12px;
    }
    .option-btn {
      border-radius: 999px;
      padding: 10px 16px;
      border: 1px solid #1f2937;
      background: #020617;
      color: #e5e7eb;
      text-align: left;
      cursor: pointer;
      font-size: 0.95rem;
      transition: all 0.15s ease;
    }
    .option-btn:hover {
      background: #111827;
    }
    .option-btn.selected {
      border-color: #38bdf8;
      background: #0f172a;
    }
    .option-btn.correct {
      border-color: #22c55e;
      background: #052e16;
    }
    .option-btn.incorrect {
      border-color: #ef4444;
      background: #450a0a;
    }
    .controls {
      display: flex;
      gap: 8px;
      margin-bottom: 10px;
      flex-wrap: wrap;
    }
    button.action {
      border-radius: 999px;
      padding: 10px 16px;
      border: none;
      cursor: pointer;
      font-size: 0.9rem;
      font-weight: 500;
      background: #f97316;
      color: #111827;
      transition: background 0.15s ease, transform 0.05s ease;
    }
    button.action.secondary {
      background: #111827;
      color: #e5e7eb;
    }
    button.action.voice {
      background: #22c55e;
      color: #022c22;
    }
    button.action.voice.listening {
      background: #ef4444;
      color: #fee2e2;
    }
    button.action:hover {
      background: #fb923c;
    }
    button.action.secondary:hover {
      background: #1f2937;
    }
    button.action.voice:hover {
      background: #4ade80;
    }
    button.action:active {
      transform: scale(0.98);
    }
    .feedback {
      font-size: 0.95rem;
      margin-bottom: 4px;
    }
    .feedback.correct {
      color: #4ade80;
    }
    .feedback.incorrect {
      color: #f97316;
    }
    .comment {
      font-size: 0.9rem;
      color: #d1d5db;
      margin-bottom: 4px;
    }
    .reference {
      font-size: 0.8rem;
      color: #9ca3af;
    }
    .score-box {
      margin-top: 16px;
      padding-top: 10px;
      border-top: 1px dashed #1f2937;
      font-size: 0.9rem;
      color: #9ca3af;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 6px;
    }
    .badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.8rem;
      border: 1px solid #1f2937;
      background: #020617;
      color: #e5e7eb;
    }
    .hint {
      font-size: 0.75rem;
      color: #9ca3af;
      margin-top: 4px;
    }
    @media (max-width: 640px) {
      .app { border-radius: 0; height: 100vh; max-width: 100%; }
    }
  </style>
</head>
<body>
  <div class="app">
    <h1>Quiz Voz Contínuo – 10 Artigos em Periodontia &amp; Saúde Bucal (100 questões)</h1>
    <div class="meta">
      <div id="question-counter">Questão 1 de 100</div>
      <div id="score-counter">Acertos: 0</div>
    </div>
    <div class="progress-bar">
      <div class="progress-fill" id="progress-fill"></div>
    </div>

    <div class="question-box">
      <div class="question-text" id="question-text"></div>
      <div class="options" id="options-container"></div>

      <div class="controls">
        <button class="action secondary" id="btn-read">🔊 Ler questão</button>
        <button class="action voice" id="btn-voice">🎙️ Ativar modo voz contínuo</button>
        <button class="action" id="btn-confirm">Confirmar resposta</button>
        <button class="action secondary" id="btn-next" disabled>Próxima questão</button>
        <button class="action secondary" id="btn-restart">Reiniciar quiz</button>
      </div>
      <div class="hint">
        Voz: diga por exemplo <strong>"alternativa A"</strong>, <strong>"alternativa B"</strong>, <strong>"alternativa C"</strong> ou <strong>"alternativa D"</strong>.
      </div>

      <div id="feedback" class="feedback"></div>
      <div id="comment" class="comment"></div>
      <div id="reference" class="reference"></div>
    </div>

    <div class="score-box">
      <div><span class="badge" id="final-score-badge">Progresso: 0%</span></div>
      <div id="status-text">Status: em andamento</div>
    </div>
  </div>

  <script>
    // ===============================
    //  QUESTÕES (100 questões)
    // ===============================
    const questions = [
      // === ARTIGO 1 – Adesivos universais × dentina ===
      {
        text: "1) No estudo de Hardan sobre adesivos universais à dentina, qual técnica aumentou a força de união?",
        options: [
          "Reduzir o tempo de aplicação para 5 segundos",
          "Aplicação ativa (scrubbing) do adesivo",
          "Uso de dessensibilizante antes do adesivo",
          "Não evaporar o solvente com ar"
        ],
        correct: 1,
        comment: "A aplicação ativa (scrubbing) melhora a infiltração dos monômeros e a remoção de solvente, aumentando a resistência de união.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin: Systematic Review and Meta-analysis."
      },
      {
        text: "2) Segundo o mesmo artigo, qual estratégia prejudica a força de união dos adesivos universais?",
        options: [
          "Aplicação em múltiplas camadas",
          "Tempo de aplicação reduzido",
          "Tempo de fotoativação prolongado",
          "Uso de camada hidrofóbica adicional"
        ],
        correct: 1,
        comment: "Tempo de aplicação reduzido não permite infiltração adequada e resulta em interface adesiva mais frágil.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "3) Qual das opções abaixo foi considerada benéfica para a longevidade da união adesiva à dentina?",
        options: [
          "Dessensibilizante antes do adesivo",
          "Ethanol-wet bonding",
          "Dispensa de jato de ar",
          "Fotoativação com menor intensidade"
        ],
        correct: 1,
        comment: "A técnica de ethanol-wet bonding melhora a infiltração e reduz o colapso de colágeno, favorecendo a estabilidade da interface.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "4) A aplicação de uma camada hidrofóbica sobre o adesivo universal tem qual principal efeito?",
        options: [
          "Aumentar a sorção de água",
          "Reduzir a nanoinfiltração e a degradação",
          "Diminuir a espessura do filme de adesivo",
          "Impedir a infiltração monomérica"
        ],
        correct: 1,
        comment: "Uma camada hidrofóbica adicional reduz sorção de água e nanoinfiltração, protegendo a interface adesiva.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "5) A inibição de MMPs com clorexidina ou outros agentes, quando associada aos universais, tem efeito:",
        options: [
          "Nocivo imediato à união",
          "Benéfico na estabilidade em longo prazo",
          "Irrelevante em qualquer tempo",
          "Exclusivo para esmalte"
        ],
        correct: 1,
        comment: "A inibição de MMPs reduz degradação da matriz colágena e tende a preservar a união ao longo do tempo.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "6) O aumento do tempo de fotoativação dos universais promove:",
        options: [
          "Menor grau de conversão",
          "Maior grau de conversão e melhor desempenho mecânico",
          "Aumento de sorção de água",
          "Impossibilidade de polimerização completa"
        ],
        correct: 1,
        comment: "Fotoativação mais prolongada favorece o grau de conversão dos monômeros e melhora a resistência de união.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "7) Em relação à estratégia de condicionamento, o estudo sugere que os universais:",
        options: [
          "Devem ser usados apenas em modo autocondicionante",
          "Podem se beneficiar do modo etch-and-rinse em determinadas situações",
          "Não podem ser aplicados sobre esmalte",
          "São incompatíveis com condicionamento prévio"
        ],
        correct: 1,
        comment: "Alguns universais têm melhor desempenho em esmalte quando usados com ácido fosfórico prévio (etch-and-rinse seletivo).",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "8) Uma das limitações citadas na revisão sobre universais à dentina é:",
        options: [
          "Ausência total de ensaios clínicos",
          "Heterogeneidade de protocolos e desfechos entre estudos",
          "Proibição de uso clínico dos adesivos",
          "Impossibilidade de uso em dentina esclerosada"
        ],
        correct: 1,
        comment: "A grande variação metodológica dificulta comparações diretas e metanálises robustas.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "9) A influência do jato de ar na interface adesiva está relacionada a:",
        options: [
          "Aumentar a espessura residual de solvente se insuficiente",
          "Não ter qualquer papel",
          "Promover microfissuras obrigatoriamente",
          "Remover completamente o monômero funcional"
        ],
        correct: 0,
        comment: "Secagem insuficiente deixa solvente residual e diminui o grau de conversão e a resistência de união.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },
      {
        text: "10) No contexto da revisão, uma recomendação prática para uso clínico de universais em dentina seria:",
        options: [
          "Aplicar rapidamente e sem fricção",
          "Reduzir ao máximo o tempo de aplicação",
          "Aplicar com fricção e respeitar tempo mínimo recomendado",
          "Evitar o uso em dentina profunda"
        ],
        correct: 2,
        comment: "Aplicação ativa e respeito ao tempo mínimo do fabricante são estratégias consistentes com os achados.",
        reference: "Hardan et al. – Bond Strength of Universal Adhesives to Dentin."
      },

      // === ARTIGO 2 – Adesivos universais × zircônia ===
      {
        text: "11) No estudo sobre adesivos universais à zircônia, qual componente foi apontado como chave para a união química?",
        options: [
          "HEMA",
          "Bis-GMA",
          "10-MDP",
          "Silano isolado"
        ],
        correct: 2,
        comment: "O monômero 10-MDP é crucial para a ligação química à zircônia via interação com grupos óxido/metálicos.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia Substrates."
      },
      {
        text: "12) Após jateamento com alumina, como se comportaram os adesivos universais em relação aos primers fosfatados para zircônia?",
        options: [
          "Desempenho inferior em todos os cenários",
          "Desempenho semelhante ou superior",
          "Somente superior em amostras não envelhecidas",
          "Sem adesão mensurável"
        ],
        correct: 1,
        comment: "Os universais mostraram desempenho semelhante ou superior aos primers fosfatados quando associados ao jateamento com alumina.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "13) Qual tratamento de superfície foi mais frequentemente associado à boa união à zircônia?",
        options: [
          "Condicionamento com ácido fosfórico",
          "Condicionamento com ácido fluorídrico",
          "Jateamento com partículas de alumina",
          "Nenhum tratamento de superfície"
        ],
        correct: 2,
        comment: "O jateamento com alumina aumentou rugosidade e energia superficial, favorecendo microrretenção e contato químico.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "14) De forma geral, após tratamento triboquímico com sílica, o uso de silano isolado foi:",
        options: [
          "Sempre superior aos adesivos universais",
          "Inferior em todos os estudos",
          "Sem diferença consistente em relação aos universais",
          "Proibido pelos fabricantes"
        ],
        correct: 2,
        comment: "Após tratamento triboquímico, silano e universais apresentaram resultados semelhantes, sem clara superioridade.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "15) Um dos universais com melhor desempenho na união à zircônia continha:",
        options: [
          "Alto teor de HEMA",
          "Alta carga de partículas",
          "Maior concentração de 10-MDP",
          "Somente monômeros hidrofílicos"
        ],
        correct: 2,
        comment: "Adesivos com maior concentração de MDP tendem a ter melhor desempenho químico com a zircônia.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "16) A termociclagem nas amostras de zircônia serviu para:",
        options: [
          "Simular envelhecimento clínico",
          "Aumentar a rugosidade superficial",
          "Remover o MDP da interface",
          "Reduzir a energia superficial"
        ],
        correct: 0,
        comment: "A termociclagem é utilizada como método de envelhecimento artificial para testar durabilidade da união.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "17) Uma limitação destacada na revisão sobre universais em zircônia foi:",
        options: [
          "Ausência total de estudos in vitro",
          "Grande heterogeneidade de protocolos de tratamento de superfície",
          "Proibição ética de jateamento",
          "Inexistência de uso clínico da zircônia"
        ],
        correct: 1,
        comment: "A ampla variação de protocolos dificulta comparações e metanálises mais fortes.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "18) Em termos clínicos, a revisão sugere que os adesivos universais podem:",
        options: [
          "Substituir com segurança todos os primers sem análise crítica",
          "Ser considerados como alternativa viável, desde que associado algum condicionamento mecânico",
          "Ser usados sem qualquer preparo superficial",
          "Nunca serem usados em zircônia"
        ],
        correct: 1,
        comment: "Os universais são alternativas interessantes, especialmente quando combinados a jateamento ou triboquímico.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "19) O principal tipo de estudo incluído na revisão de zircônia foi:",
        options: [
          "Ensaio clínico randomizado",
          "Estudos in vitro de resistência de união",
          "Estudo de coorte",
          "Estudo ecológico"
        ],
        correct: 1,
        comment: "A maior parte das evidências vem de ensaios in vitro de resistência de união.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },
      {
        text: "20) A recomendação geral da revisão para clínica é considerar:",
        options: [
          "Uso arbitrário de qualquer adesivo",
          "Compatibilidade do sistema, presença de MDP e protocolo de superfície",
          "Evitar qualquer tipo de condicionamento",
          "Não utilizar zircônia em próteses fixas"
        ],
        correct: 1,
        comment: "O clínico deve atentar para química do adesivo (MDP), protocolo de jateamento e recomendações do fabricante.",
        reference: "Lima et al. – Bonding Efficacy of Universal Resin Adhesives to Zirconia."
      },

      // === ARTIGO 3 – Sindemia obesidade, RI, cárie e periodontite ===
      {
        text: "21) No estudo sindêmico com adolescentes, qual conjunto de fatores esteve associado à maior carga de doença oral?",
        options: [
          "Baixo consumo de açúcar e alta escolaridade",
          "Desigualdade social, obesidade e resistência à insulina",
          "Prática intensa de atividade física e dieta restrita",
          "Uso regular de fio dental e bochechos"
        ],
        correct: 1,
        comment: "Desigualdades sociais, obesidade e resistência à insulina integraram o quadro sindêmico com cárie e periodontite.",
        reference: "Artigo – Obesity, Insulin Resistance, Caries and Periodontitis: Syndemic Framework."
      },
      {
        text: "22) O desfecho principal do estudo sindêmico foi:",
        options: [
          "Perda dentária total",
          "Índice de placa visível isolado",
          "Carga de doença oral crônica (cárie + periodontite)",
          "Apenas profundidade de sondagem"
        ],
        correct: 2,
        comment: "Os autores trabalharam com uma variável latente representando a carga de doença oral crônica.",
        reference: "Artigo – Obesity, Insulin Resistance, Caries and Periodontitis: Syndemic Framework."
      },
      {
        text: "23) O tipo de modelo estatístico usado para avaliar interações entre condições no estudo foi:",
        options: [
          "Regressão linear simples",
          "Modelo de equações estruturais (SEM)",
          "ANOVA de uma via",
          "Teste t pareado"
        ],
        correct: 1,
        comment: "Foi utilizado SEM para modelar relações entre fatores sociais, metabólicos e desfechos orais.",
        reference: "Artigo – Obesity, Insulin Resistance, Caries and Periodontitis: Syndemic Framework."
      },
      {
        text: "24) O conceito de 'sindemia' no estudo indica que:",
        options: [
          "As doenças ocorrem de forma independente",
          "As doenças competem entre si por recursos",
          "As doenças interagem negativamente e se potencializam",
          "Não há relação entre condições sistêmicas e bucais"
        ],
        correct: 2,
        comment: "Sindemia expressa a interação sinérgica de múltiplas doenças influenciadas por contexto social.",
        reference: "Artigo – Obesity, Insulin Resistance, Caries and Peri
