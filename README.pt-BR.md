<div align="center">

# 🩺 Health Deck

**Um aplicativo web leve e de arquivo único para acompanhamento pessoal de saúde com Material Design 3 (Material You) — pronto para rodar localmente ou no Blogger.**

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-006495)
![Licença](https://img.shields.io/badge/licen%C3%A7a-CC%20BY%204.0-green)
![Idiomas](https://img.shields.io/badge/idiomas-EN%20%7C%20PT--BR%20%7C%20ES-blue)
![Arquitetura](https://img.shields.io/badge/arquitetura-HTML%20%C3%9Anico%20(Pronto%20para%20Blogger)-orange)

[🇺🇸 English](README.md) &nbsp;|&nbsp; 🇧🇷 **Português (Brasil)** &nbsp;|&nbsp; [🇪🇸 Español](README.es.md)

</div>

> Atualmente conta com o módulo de **Calculadora de Insulina e Glicemia**, com o módulo de **Pressão Arterial** planejado para as próximas versões.

---

## Funcionalidades

- **Calculadora de Glicemia e Dose de Insulina**
  - Cálculo automático de dose de correção e bolus de carboidratos com base no perfil ativo (Meta, FSI e Relação Carboidrato/Insulina).
  - Proteção contra empilhamento de insulina (*"Tomou correção há menos de 2 horas?"*).
  - Alerta de emergência para hiperglicemia extrema (> 500 mg/dL).
  - Etiquetas de refeição/horário, escala de bem-estar de 1 a 5, doses aplicadas (Glargina, Lispro, Correção) e observações.
- **Gerenciador de Alimentos e Carboidratos**
  - Informe os carboidratos totais manualmente ou monte refeições a partir de uma lista pesquisável.
  - Cadastre alimentos personalizados (por gramas ou unidade) com armazenamento local e sincronização na nuvem.
  - Exporte tabelas de alimentos para **WhatsApp, PDF, CSV, Excel (.XLSX), TXT, HTML e Imagens PNG**.
- **Múltiplos Perfis de Cálculo**
  - Alterne entre perfis predefinidos ou crie perfis manuais personalizados com data de referência.
  - Compartilhe parâmetros do perfil via WhatsApp, Compartilhamento Nativo, TXT ou JSON.
- **Histórico Unificado e Exportações Completas**
  - Filtre por **período** (controle deslizante interativo de dois pontos) e **origem dos dados** (*Todos / Local / Nuvem*).
  - Ordene por mais recentes, mais antigos, dose ou glicemia.
  - Seleção múltipla e exportação para **WhatsApp, PDF (Retrato/Paisagem A4), Imagens Sociais (9:16, 1:1, 4:5, 16:9 + pré-visualização/zoom/ZIP), Relatório HTML Imprimível, CSV, Excel (.XLSX) e TXT**.
- **Sincronização na Nuvem com Google Sheets (Opcional)**
  - Sincronização bidirecional em tempo real via **Google Apps Script** (código incluso nas Configurações) com fallback opcional em CSV.
  - Visualizador integrado de **Logs de Auditoria** e **Itens Excluídos**.
- **Internacionalização (i18n)**
  - Suporte a **Inglês** (padrão), **Português (Brasil)** e **Espanhol**.
  - Detecção automática do idioma do navegador com troca manual nas Configurações.
- **Temas e Layout**
  - Temas **Claro**, **Escuro** e **AMOLED**.
  - Alternância entre Modo Aplicativo (Tela Cheia) e Modo Blog (Incorporado).
  - **Backup e Restauração em JSON** local (completo ou seletivo).

---

## Como Usar

### Opção 1: Blogger (Recomendado)
1. Abra o arquivo [index.html](index.html) e copie todo o conteúdo.
2. No painel do Blogger, crie uma nova **Página** ou **Postagem** e mude para a **Visualização em HTML**.
3. Cole o código e publique.

### Opção 2: Local / Hospedagem Estática
1. Clone ou baixe este repositório:
   ```bash
   git clone https://github.com/chyri1/health-deck.git
   ```
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno.

---

## Privacidade e Dados

- Todos os dados são armazenados **localmente no seu navegador** (`localStorage`) por padrão.
- A sincronização com o Google Sheets é **100% opcional** e conecta-se apenas à URL do Google Apps Script que você mesmo configurar.
- Sem rastreadores, analytics de terceiros ou servidores externos.

---

## Linha do Tempo e Roadmap

- **04/11/2026** — Início do projeto como uma calculadora simples e básica de dose de insulina em arquivo único.
- **19/11/2026** — Adicionado suporte a múltiplos perfis (perfis predefinidos e personalizados).
- **20/11/2026** — Adicionada sincronização em tempo real com Google Sheets (Apps Script), logs de auditoria, histórico de itens excluídos e vínculo de perfis por ID.
- **21/12/2026 (`v1.0.0`)** — Primeira versão pública no GitHub como **Health Deck**, com tradução completa (`EN / PT-BR / ES`), exportações avançadas e suporte seguro a Unicode no Blogger.
- **Em breve** — Módulo de acompanhamento de Pressão Arterial e painel unificado de saúde.

---

## Aviso Legal

Esta ferramenta destina-se apenas ao acompanhamento pessoal e fins informativos. Ela **não** substitui orientação, diagnóstico ou tratamento médico profissional. Siga sempre as prescrições e orientações do seu médico.

---

## Licença

Licenciado sob [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).  
Criado por [Chyri](https://www.chyri.com.br/).
