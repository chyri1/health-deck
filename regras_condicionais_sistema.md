# Mapeamento Completo de Regras e Condicionais do Sistema
**Projeto:** Cálculo de Insulina & Sincronização Google Sheets (BD)  
**Data do Registro:** 20/11/2026  
**Finalidade:** Guia técnico detalhado para desativação futura de condicionais locais/legadas assim que toda a base de dados estiver operando exclusivamente em nuvem.

---

## 1. Mapeamento e Identificação Histórica de Contas\n
### Atualização (20/11/2026 - Vinculação por ID e Separação de Campos):
- O banco online (sheetDados) agora armazena o ID da conta (ex: luana, gabriela, ou manual_...) ao invés do texto composto.
- Na aba Contas, o ID serve de chave primária para puxar Nome (Dra. Luana), Data da Prescrição (19/11/2026), Meta, FS e CHO.
- O front-end separa os campos: contaId, contaNome e contaData.
- O cardzinho da conta no histórico e na tela principal é inteiramente clicável, abrindo o modal com os dados do DB sem botões extras (!).


### Regras Atuais no Código (`m3calcIdentificarContaRegistro`)
Localização: `index.html` por volta da linha `5467`.

```javascript
// Data limite em que vigorou a prescrição da Dra. Gabriela:
const limiteGabriela = new Date(2026, 10, 19, 23, 59, 59, 999).getTime();

if (ts && ts <= limiteGabriela) {
    return "Dra. Gabriela (03/11/2026)";
} else if (!ts) {
    return "Dra. Gabriela (03/11/2026)";
}
return "Dra. Luana (19/11/2026)";
```

### Por que existe hoje:
Registros antigos salvos antes da implementação das contas dinâmicas não tinham o campo `conta` nem `contaData`. O sistema deduzia a médica comparando o `timestamp` do cálculo com o momento da transição médica (19/11/2026).

### O que fazer no futuro (com o DB 100% habilitado):
Quando todas as linhas na aba **"Dados"** do Google Sheets já tiverem a coluna `Conta / Prescrição` devidamente preenchida, você pode remover essa condicional temporal e fazer a leitura direta:
```javascript
function m3calcIdentificarContaRegistro(item) {
    return item.conta || "Conta não identificada";
}
```

---

## 2. Normalização de Nomes de Contas no Apps Script

### Regras no Apps Script (`doPost` e `doGet`)
```javascript
var strC = String(contasVals[n][0] || '').trim();
var lowC = strC.toLowerCase();
if (lowC.indexOf('luana') !== -1 && strC !== 'Dra. Luana (19/11/2026)') {
    contasVals[n][0] = 'Dra. Luana (19/11/2026)';
} else if ((lowC.indexOf('gabriela') !== -1 || lowC.indexOf('antiga') !== -1) && strC !== 'Dra. Gabriela (03/11/2026)') {
    contasVals[n][0] = 'Dra. Gabriela (03/11/2026)';
}
```

### Por que existe hoje:
Corrige variações legadas na planilha como `"Dra. Gabriela"`, `"Gabriela (antiga)"`, `"Luana"` ou `"Dra. Luana"`, convertendo-as para o padrão oficial com data.

### O que fazer no futuro:
Assim que a planilha tiver sido saneada uma vez com o botão de sincronização, essa rotina de substituição não precisa mais ser executada em todo `doPost`.

---

## 3. Fallbacks de Armazenamento Local (`localStorage`) vs. Nuvem

### A. Alimentos e Comidas Base
- `M3CALC_ALIMENTOS_BASE`: Lista estática de alimentos embutida no JavaScript.
- `m3calcObterPersonalizadosSalvos()`: Lê do `localStorage ('m3calc_alimentos_personalizados')`.
- **Condicional Atual**: O app mescla a lista estática com a local e envia para a aba **"Comidas"** da planilha.
- **Futuro**: Quando o app carregar os alimentos diretamente da aba **"Comidas"**, o array `M3CALC_ALIMENTOS_BASE` pode ser removido do JavaScript local.

### B. Contas Pré-definidas
- `M3CALC_CONTAS_PREDEFINIDAS`: Contém `gabriela` e `luana` fixas no código.
- `m3calcObterContasManuaisSalvas()`: Lê `m3calc_contas_manuais_lista` do `localStorage`.
- **Condicional Atual**: Ao clicar na conta, tenta ler da aba **"Contas"** do Google Sheets (`action=get_conta`). Se não conseguir, usa o fallback local.
- **Futuro**: Leitura 100% remota a partir da aba **"Contas"** do Google Sheets.

---

## 4. Regras de Colapso e Exibição de Registros

### A. No Histórico de Medições
```javascript
// Ocultar medições quando houver 40+1 registros (a partir de 41 medições)
const deveColapsarHistorico = hist.length > 40;
const itensParaExibir = (deveColapsarHistorico && !m3calc_mostrar_todas_medicoes) 
    ? hist.slice(0, 40) 
    : hist;
```
- Mostra as 40 medições mais recentes.
- Se houver 41 ou mais, insere o botão expansor *"Ver medições anteriores mais antigas (X)"*.

### B. Na Lista de Contas (Configurações)
```javascript
const totalContas = 2 + manuais.length;
const colapsarContas = totalContas > 3;

// Se colapsar, exibe apenas a 1ª manual visível (totalizando 3 contas visíveis)
// Caso a conta ativa seja uma das manuais ocultas, ela é puxada para a 3ª posição:
let listaManuaisOrdenada = [...manuais];
const idxAtiva = listaManuaisOrdenada.findIndex(m => m.id === contaAtiva.id);
if (idxAtiva > 0) {
    const [contaAtivaObj] = listaManuaisOrdenada.splice(idxAtiva, 1);
    listaManuaisOrdenada.unshift(contaAtivaObj);
}
```

---

## 5. Blacklist de Excluídos (Anti-Ressurreição por Cache)

### Localização:
- `m3calc_ids_excluidos_blacklist` no `localStorage`.
- `m3calcRegistrarIdsExcluidos(ids)` e `m3calcObterIdsExcluidos()`.

### Por que existe hoje:
Impede que itens movidos para a aba "Excluídos" reapareçam na tela caso alguma chamada secundária leia um cache antigo da CDN da Google.

### O que fazer no futuro:
Como a leitura agora é feita via Web App (`action=get_data`) em tempo real diretamente na aba **"Dados"**, essa blacklist pode ter seu tamanho reduzido ou ser limpa periodicamente sem riscos.

---

## 6. Omissão de Campos Vazios nos Resultados de Cálculo

```javascript
// 1. Momento omitido se for null/vazio:
const partesMomentoRes = [m3calc_momento_refeicao, m3calc_momento_tempo].filter(v => v && v !== 'null' && v !== 'undefined');
const linhaMomentoRes = partesMomentoRes.length > 0 ? `• <strong>Momento:</strong> ${partesMomentoRes.join(' • ')}<br>` : '';

// 2. Carboidratos omitidos se cho <= 0 e doseCHO <= 0:
itensBreakdown.push(`• <strong>Correção:</strong> ${doseCorrecao.toFixed(1)} UI <br>...`);
if (cho > 0 || doseCHO > 0) {
    itensBreakdown.push(`• <strong>Carboidratos:</strong> ${doseCHO.toFixed(1)} UI <br>...`);
}
```
- A regra médica determina que **Correção** sempre é mostrada (mesmo se zero, indicando meta atingida), enquanto **Carboidratos** só aparece se a refeição teve carboidratos.

---

## 7. Checklist para Desativação Futura (Transição para Nuvem Total)

Quando decidir migrar para um modelo 100% dependente do banco de dados na planilha:

- [ ] **Passo 1:** Garantir que todas as medições históricas foram enviadas à planilha via *"Enviar dados locais ao BD"*.
- [ ] **Passo 2:** Verificar se as abas `Dados`, `Excluídos`, `Contas` e `Comidas` estão todas preenchidas no Google Sheets.
- [ ] **Passo 3:** Simplificar `m3calcIdentificarContaRegistro()` removendo a lógica de timestamp (`limiteGabriela`).
- [ ] **Passo 4:** Fazer `m3calcCarregarListaAlimentos()` carregar assincronamente da aba `Comidas` do Google Sheets em vez de ler o array local `M3CALC_ALIMENTOS_BASE`.
- [ ] **Passo 5:** Fazer o seletor de contas carregar diretamente da aba `Contas` da planilha.
