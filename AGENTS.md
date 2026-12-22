# Health Deck — Agent Guidelines & Mandatory Checklist

This project is **Health Deck**, a single-file (`index.html`), Blogger-ready Material Design 3 personal health web app with Google Sheets (Apps Script `.gs`) cloud sync.

## Mandatory Checklist Whenever Adding or Changing Any Data Field
Before considering any feature complete, **ALWAYS** verify all 5 layers:

1. **Local Storage (`index.html`):**
   - Field saved in `m3calcProcessar` (measurements), `m3calcSalvarFormComidaPopup` (foods), `m3calcSalvarContaManual` (profiles), or `m3calcColetarConfiguracoesApp` / `m3calcAplicarConfiguracoesApp` (settings).
2. **Google Sheets POST Payloads (CRITICAL — never skip!):**
   - Verify **every** `fetch(..., { method: 'POST', ... })` payload sending measurements (`m3calcEnviarItemParaSheets` AND all batch/pending upload functions), foods, profiles, and settings actually includes the new field.
   - Any `acao: 'add'` payload that only sends `comidas`, `contas`, or `configuracoes` MUST include `data: []` so the `.gs` never appends an empty `undefined às undefined` row.
3. **Embedded Google Apps Script (`.gs` inside `index.html`):**
   - `doPost` writes/updates the new column(s) AND logs full JSON details in `LOG` for measurements.
   - `doGet` reads and returns the new field(s).
   - Bump `gsVersion` and `capabilities` when the `.gs` schema/behavior changes, and update the `.gs` capability checker if needed.
4. **Manual Backup (JSON Export & Import):**
   - Verify `m3calcExportarBackupJSON` and `m3calcAplicarImportacaoSelecionada` / `m3calcProcessarArquivoBackup` include and restore the new field/setting.
5. **Exporters, UI & i18n (`M3CALC_LOCALES`):**
   - Update History cards and exporters (**CSV**, **XLSX**, **PDF**, **HTML report**, **PNG**).
   - Add all new user-facing strings to `en`, `pt-BR`, and `es` in `M3CALC_LOCALES` using pure ASCII `\uXXXX` escapes (Blogger corrupts raw non-ASCII symbols/entities inside `<script>`).

## Validation Rule
After **every** edit to `index.html`, run Node to validate every `<script>` block with `new Function(scriptBody)` before committing.
