# Guia de tradução do site Saros (EN → ES América Latina e FR-CA)

Saros é uma plataforma de **learning operations** para equipes de L&D (aprendizagem e desenvolvimento) de empresas.
Público: líderes de L&D, RH, finanças. Tom: claro, direto, profissional, sem jargão vazio nem exagero de marketing.
Traduza para soar **escrito por um falante nativo**, não como tradução literal. Adapte frases; mantenha o sentido e os fatos.

## Formato (o mais importante)
- Entrada: um JSON `{ "texto em inglês": "texto em inglês" }`. Saída: **o mesmo JSON, com as MESMAS chaves, e o valor traduzido**.
- Não mude, remova nem reordene chaves. Todas as chaves precisam aparecer na saída.
- Chaves que começam com `js:`: o texto aparece dentro de widgets (perguntas, resultados). O **valor não leva o prefixo `js:`**.
  Mantenha placeholders como `%s`, `{0}`, `{name}`, `${...}` exatamente como estão.
- **HTML**: se a chave tem tags (`<a href="...">`, `<b>`, `<span class="...">`, `<br>`, `<em>`, `<svg/>`), o valor deve ter **as mesmas tags com os mesmos atributos**
  (`href`, `class`, `id`, `data-*` etc. não se traduzem). Só o texto entre as tags se traduz; o texto pode mudar de ordem se a gramática pedir,
  mas cada tag de abertura e de fechamento precisa continuar presente.
- Mantenha as entidades como estão (`&amp;`, `&nbsp;`, `&lt;`, `&gt;`, `&quot;`, `&#39;`). Pode usar letras acentuadas e aspas tipográficas normalmente (o HTML é UTF-8).
- `<svg/>` é um ícone: mantenha-o na posição lógica.
- Se um texto for só nome próprio, sigla ou valor que não se traduz (ex.: `FLUX`, `Saros`, `SSO`), devolva igual.
- Não traduza nem toque em marcadores internos entre colchetes (`[confirmar: ...]`, `[definir: ...]`): devolva idênticos.
- Respeite o tamanho: rótulos de botão, menu e abas devem ficar curtos (aproximadamente o tamanho do original).

## Nunca traduzir
Saros · FLUX · ReFrame Learning · Intake Express · LMS · LXP · HRIS · SSO · SAML · SCIM · KPI · ROI · L&D (exceto em ES, PT e FR: «capacitación», «T&D», «formation») · AI quando for sigla de produto (veja glossário) ·
nomes de ferramentas de terceiros (Slack, Teams, Workday, SAP, HubSpot, Salesforce, Zoom etc.) · fontes e relatórios citados (ATD, TalentLMS, Training Magazine…).

## Glossário comum (use sempre os mesmos termos)
| Inglês | ES (América Latina) | FR-CA |
|---|---|---|
| learning operations | operaciones de capacitación | opérations de formation |
| L&D | capacitación (equipo / área de capacitación) | formation (équipe de formation) |
| training (corporativo) | capacitación | formation |
| training request | solicitud de capacitación | demande de formation |
| training intake | recepción de solicitudes de capacitación | réception des demandes de formation |
| intake form | formulario de solicitud | formulaire de demande |
| project pipeline | pipeline de proyectos | pipeline de projets |
| learner | persona participante / participante | apprenant, apprenante (usar « personnes apprenantes » ou « apprenants » no plural) |
| role-based learning paths | rutas de aprendizaje por rol | parcours d’apprentissage par rôle |
| stakeholders | partes interesadas | parties prenantes |
| dashboard | panel | tableau de bord |
| onboarding | incorporación | intégration |
| backlog | backlog | backlog |
| workflow | flujo de trabajo | flux de travail |
| content production | producción de contenidos | production de contenu |
| analytics | analítica | analytique |
| pricing / plans | precios / planes | tarifs / forfaits |
| book a demo | agenda una demo | réservez une démo |
| work email | correo electrónico de trabajo | courriel professionnel |
| email (genérico) | correo electrónico / correo | courriel |
| sign in / log in | iniciar sesión | ouvrir une session |
| Health Check (ferramenta) | Health Check (manter) + descritor traduzido | Health Check (manter) + descritor traduzido |
| Free tools | Herramientas gratuitas | Outils gratuits |
| Coming soon | Próximamente | Bientôt |

## ES (espanhol da América Latina, es-419)
Decisão de 15/12/2026: o site em espanhol é para o público de capacitação da América Latina e hispânico dos EUA, não da Espanha.
- Trate o leitor por **tú** (imperativo de tú: «agenda», «descubre», «prueba»). Plural: «ustedes» (nunca «vosotros»). Evite «usted».
- **L&D → capacitación**: «equipo de capacitación», «área de capacitación», «operaciones de capacitación». Como sujeito, use «el área de capacitación» ou «Capacitación» (nome da área). Não use «L&D» nem «formación» no texto em espanhol (exceto em nomes de fontes, como «TalentLMS 2026 L&D Benchmark Report»).
- Vocabulário latino-americano: capacitación (não formación), capacitar / personas capacitadas (não formar / formadas), reporte (não informe), costo (não coste), video (não vídeo), etapa (não fase), rutas de aprendizaje (não itinerarios), tablero (não cuadro de mando), celular (não móvil, quando é o aparelho), computadora (não ordenador), configuración (não ajustes, para «settings»), agendar (não reservar), cursos completados (não finalizaciones), «La competencia que nadie desarrolló».
- Termos da área que ficam: solicitud, responsable, competencias, diseñadores instruccionales, KPI, LMS, pipeline, backlog.
- Linguagem inclusiva sem formas com @ ou x: prefira coletivos e perífrases («el equipo de capacitación», «las personas que lideran…»).
- Números: separador decimal vírgula; milhares com ponto a partir de 5 dígitos (1760, 12.500); **sem** espaço antes de %: «12%». Moeda: dólares, sem converter; nas ferramentas, «US$ 250 mil» / «US$ 1,2 M».
- Aspas: « » ou “ ” (consistente). Título em caixa de frase (só a primeira palavra e nomes próprios em maiúscula).

## FR-CA (francês canadense, Québec)
- **L&D → formation**: «équipe de formation», «opérations de formation», «plateforme de formation», «responsable de la formation»; como sujeito, «l’équipe de formation». Não use «L&D» no texto em francês (exceto em nomes de fontes). Decisão de 15/12/2026.
- Trate o leitor por **vous**. Use «courriel» (não «e-mail/mail»), «fin de semaine», «clavardage», «logiciel», «formation», «téléverser», «infonuagique» quando surgir.
- Prefira os termos canadenses oficiais e evite anglicismos óbvios, **mas** mantenha os termos de produto da lista «Nunca traduzir».
- Espaço fino/normal antes de « : », « ; », « ? », « ! » e « % » (use espaço insécable `&nbsp;` ou o caractere U+00A0), aspas « ».
- Números: espaço como separador de milhares (1 760 / 12 500), vírgula decimal, **símbolo $ depois do número com espaço**: «1 000 $», «12,5 %».
- Escrita inclusiva moderada: use formas épicenes e «personnes» quando soar natural; evite ponto médio.
- Títulos em caixa de frase.

## Qualidade
- Frases curtas; verbos de ação nos botões («Agenda una demo», «Réservez une démo»).
- Não omita nem acrescente informação; números, prazos e nomes iguais.
- Mantenha a mesma tradução para o mesmo termo em todo o arquivo e siga o glossário.
- Em dúvida entre literal e natural, escolha o natural, desde que o sentido fique idêntico.

## Textos dentro de código (relatórios das ferramentas)
- `⟦0⟧`, `⟦1⟧`… são expressões de código: mantenha cada marcador **exatamente igual**, uma vez, na posição que a gramática pedir.
- A sequência `\n` (barra + n) é uma quebra de linha de e-mail: mantenha-a como está.
- Mantenha `$`, `%`, números e unidades na ordem lógica do idioma, sem alterar o marcador (ex.: `$⟦3⟧/hour` → ES `⟦3⟧ $/hora`; FR-CA `⟦3⟧ $/heure`).

---
# Adendo: PT-BR (português do Brasil) — EN → PT-BR
Aqui a fonte continua sendo o inglês (as chaves são o texto em inglês). O valor é **português do Brasil**.
- Trate o leitor por **você** (imperativo de você: «agende», «descubra», «teste»). Evite «tu» e «vós».
- Vocabulário brasileiro: equipe (não «equipa»), celular, tela, arquivo, e-mail (com hífen), time (para equipes de trabalho: «equipe»), gerenciar, compartilhar, treinamento (não «formação»).
- Linguagem inclusiva sem @, x ou «e»: prefira coletivos e perífrases («a equipe de L&D», «pessoas que lideram…»).
- Números: decimal com vírgula, milhares com ponto (1.760; 12.500); **sem** espaço antes de % («12%»).
- Moeda: o site usa dólares; mantenha o valor e **escreva «US$»** (ex.: «$310,000» → «US$ 310.000»; «$250K» → «US$ 250 mil»; «$1.2M» → «US$ 1,2 milhão»), sem converter para reais.
- Aspas: “ ” . Títulos em caixa de frase (só a primeira palavra e nomes próprios em maiúscula).
- Tom: claro, direto, profissional; frases curtas; verbos de ação nos botões.
- Glossário PT-BR (linguagem do mercado de T&D no Brasil; use sempre os mesmos termos):
  learning operations → operações de T&D (plataforma de operações de T&D; nunca «gestão da aprendizagem», que é LMS) · L&D → **T&D** (exceto em nomes de fontes, como «TalentLMS 2026 L&D Benchmark Report») ·
  Saros é **feminino**: «a Saros», «da Saros», «na Saros», «a Saros foi criada» · training (corporativo) → treinamento · training request → solicitação de treinamento ·
  training intake → entrada de solicitações de treinamento · intake form → formulário de solicitação · project pipeline → pipeline de projetos ·
  role (portal, acesso, permissões) → perfil · role-based learning paths → trilhas de aprendizagem por função · instructional designer → designer instrucional (DI) ·
  the business → área de negócio (ou área solicitante) · owner → responsável · learner → pessoa aprendiz / aprendiz · stakeholders → partes interessadas ·
  dashboard → painel · onboarding → onboarding · backlog → backlog · workflow → fluxo de trabalho · content production → produção de conteúdo ·
  analytics → analytics (manter) / análises · pricing → preços · plans → planos · book a demo → agende uma demo · work email → e-mail corporativo ·
  sign in → fazer login · Free tools → Ferramentas gratuitas · Coming soon → Em breve · Health Check → Health Check (manter) + descritor: «Health Check operacional de T&D».
- Marcadores internos já em português (`[confirmar: …]`, `[definir: …]`, `[inserir …]`, «Nota interna», «Nota para o time») e textos da fonte que já estão em português: devolva **idênticos**.
