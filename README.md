**📘 StoryCraft AI**
Transforme conteúdo bruto em apresentações profissionais guiadas por storytelling e inspiradas em modelos reais.
📌 Visão Geral

  StoryCraft AI é uma plataforma open-source que transforma conteúdo bruto em apresentações profissionais, combinando:
  
  Modelos reais de PPT como referência de estilo
  
  Storytelling guiado com opções a cada etapa
  
  Geração automática de slides com layout consistente
  
  Exportação para .pptx com qualidade executiva
  
  O usuário mantém controle criativo total, enquanto a IA garante coerência, clareza e profissionalismo.
  
  Este projeto nasceu para apoiar consultores, educadores, executivos e criadores que desejam apresentações de alto impacto sem perder tempo com design.

**🚀 Principais Funcionalidades**
1. 🔍 Ingestão de Apresentações-Modelo

  Faça upload de 1 ou mais arquivos .pptx.
  O sistema extrai automaticamente:
  
  Paleta de cores
  
  Tipografia
  
  Estilos e layouts recorrentes
  
  Estrutura narrativa típica
  
  Quantidade média de texto por slide
  
  Tom visual e textual dominante

O resultado é convertido em um Theme JSON, usado para gerar novos slides com estilo consistente.

2**. 🎯 Storytelling por Público-Alvo**

Selecione o público desejado:

  C-Level
  
  Técnico / Arquitetura
  
  Educadores / Professores
  
  Investidores
  
  Time de Produto / Squad
  
  Público Geral

O StoryCraft AI adapta automaticamente:

  Tom de voz
  
  Profundidade
  
  Sequência narrativa
  
  Tipo de evidência prioritária (dados, impacto, contexto, exemplos etc.)

3. ✍️** Criação Guiada do Conteúdo**

  O fluxo funciona como um “wizard de storytelling”:
  
  Objetivo da apresentação
  
  Mensagem central
  
  Problema / Contexto
  
  Conteúdo bruto (bullets, links, dados, textos)
  
  Restrições (tempo, nº de slides, idioma, etc.)
  
  Em seguida, o sistema gera:
  
  Estrutura recomendada de slides
  
  2–3 variações de conteúdo para cada slide
  
  Sugestões de visualização (gráficos, ícones, imagens)
  
  O usuário pode escolher, refinar ou reescrever cada etapa.

**4. 🎨 Motor de Layout & Design**

  Um módulo dedicado transforma o storytelling aprovado em slides reais:
  
  Escolhe layouts compatíveis com o PPT modelo
  
  Mantém tipografia, tamanhos e espaçamentos
  
  Ajusta texto para evitar poluição
  
  Insere placeholders inteligentes
  
  Sugere imagens no estilo do tema
  
  O resultado é consistente, limpo e profissional.

5**. 📦 Exportação para .pptx**

  Utiliza bibliotecas como:
  
  python-pptx (Python)
  
  PptxGenJS (Node.js)
  
  Gera:
  
  Arquivo .pptx pronto para abrir no PowerPoint/Keynote
  
  Metadados da narrativa em JSON (para refazer ou versionar)

**🧱 Arquitetura da Solução**

/storycraft-ai
│
├── ingestion/               # Leitura e análise de PPTs modelo
│   ├── theme_extractor.py
│   ├── structure_analyzer.py
│   └── style_detector.py
│
├── storytelling/            # Engine de criação narrativa (LLM)
│   ├── personas/
│   ├── slide_templates/
│   ├── content_refiner.py
│   └── generator.py
│
├── layout/                  # Seleção de layouts e composição
│   ├── layout_mapper.py
│   ├── text_fitter.py
│   └── color_manager.py
│
├── exporter/                # Geração final do PPTX
│   ├── pptx_builder.py
│   └── theme_applier.py
│
├── ui/                      # Interface web ou terminal
│   ├── web/
│   └── cli/
│
└── examples/                # PPTs de exemplo e demos

🧠** Tecnologias Utilizadas**

  Node.js ou Python (ambos totalmente compatíveis)
  
  LLM provider (OpenAI, Anthropic, AWS Bedrock etc.)
  
  python-pptx ou PptxGenJS
  
  FastAPI / Express / Next.js (opcional para UI)
  
  SQLite para persistência leve
  
  Docker para deploy consistente

**4. Fluxo de uso**
  
  Upload de um PPT modelo
  
  Escolher público-alvo
  
  Inserir conteúdo bruto
  
  Aprovar storytelling slide a slide
  
  Gerar PPT final


**🤝 Contribuindo**

Contribuições são muito bem-vindas!

  Abra uma issue
  
  Descreva a melhoria ou bug
  
  Envie um pull request com:
  
  descrição clara da mudança

**📜 Licença**

  Este projeto é licenciado sob MIT License, permitindo uso pessoal e comercial.
