# achaki--radar-de-leads
Radar de leads para originação imobiliária com dados da Receita Federal (API CNPJa)
# Achakí — Radar de Leads para Originação Imobiliária

Aplicação web de página única para identificar incorporadoras imobiliárias recém-abertas a partir de dados públicos da Receita Federal e auditar automaticamente a maturidade dos sócios no setor.

🔗 **Aplicação no ar:** [achaki.onrender.com](https://achaki.onrender.com/)  
*(Hospedado no plano gratuito do Render — a primeira abertura após inatividade pode levar alguns segundos.)*

> **Nota sobre o código-fonte:** o código de produção e o histórico original permanecem em repositório privado para proteger as credenciais de API e a integração de deploy contínuo com o Render.

## O Problema
Na originação comercial e de crédito imobiliário, mapear novas incorporadoras cedo exige cruzar manualmente registros públicos dispersos e descartar empresas inativas, holdings ou operações fora do perfil. No início da operação, o primeiro projeto geralmente roda no próprio CNPJ recém-aberto da incorporadora — antes mesmo da criação de uma SPE dedicada.

## Funcionalidades
- **Filtro setorial (CNAE `4110-7/00`):** busca direcionada para incorporação de empreendimentos imobiliários via **API CNPJa**.
- **Recorte temporal e geográfico:** filtro por período de abertura da empresa, estado e município.
- **Qualificação cadastral e tributária:** retorna apenas **matrizes ativas** e empresas **fora do Simples Nacional**.
- **Estrutura societária:** seleciona empresas com quadro societário composto integralmente por **pessoas físicas (PF)**.
- **Auditoria do histórico dos sócios:** cruza automaticamente os vínculos de cada sócio para classificar a maturidade no setor — **1º, até 2º ou até 3º empreendimento** — ajudando a priorizar a abordagem comercial.

## Arquitetura e Engenharia
- **Back-end (`server.js`):** servidor em **Node.js** responsável por consultar a API CNPJa, aplicar as regras de negócio e isolar a chave de API fora do navegador.
- **Front-end (`index.html`):** interface de página única em HTML, CSS e JavaScript puro para configuração dos filtros e visualização dos resultados.
- **Resiliência na integração:** tratamento de paginação via *pagination token* e controle de limites de requisição (*rate-limit*) da API CNPJa para evitar perda de dados ou bloqueios em consultas maiores.
- **Infraestrutura:** deploy contínuo conectado ao **GitHub + Render**.

## Uso de IA no Desenvolvimento
Projeto construído com fluxo assistido por IA generativa (**Google Gemini**) para prototipação da arquitetura back-end/front-end, integração e depuração da API CNPJa (paginação e *rate-limit*), refinamento das regras societárias e design da interface.
