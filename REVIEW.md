# Revisão – Dados para Viagens · Explorar

**Data:** 28/12/2026  
**Escopo:** integração criminalidade (Ministério da Justiça / Sinesp), troca de ícones, remoção de inundações.

## Alterações aplicadas

### Criminalidade (MJ / Sinesp MAPA 2026)
- Índice estadual continua sendo **roubo + furto de celular** (Anuário FBSP 2026) como proxy de gravidade.
- Ao clicar no estado no mapa, o popup agora lista:
  - Taxa local e % vs média nacional
  - **Principais delitos nacionais (2025)**:
    - Homicídio doloso: 31.448 vítimas (−10,5%)
    - Tentativa de homicídio: 34.199 (−8,5%)
    - Furto de veículo: 201.699 (−6,2%)
    - Apreensão de arma: 107.646 (+4,4%)
    - Presos por mandado: 294.568 (+5,9%)
- Fonte citada: Infográficos MAPA 2026 (gov.br/mj).

### Ícones
- Criminalidade → `bandido-reduzida.jpg` (data-URI)
- Qualidade do ar → `qualidade do ar-reduzida.jpg` (data-URI)
- Praias → mantido FontAwesome (só 2 imagens anexadas)

### Removido
- Botão e legenda de **Onda / Pontos de Inundação** (MODIS)
- Código `EXTRA.flood` neutralizado

## Arquivo
`Dados_para_Viagens_Explorar.html` (versão revisada)

## Próximos passos sugeridos
1. Substituir proxy de celular por taxas oficiais de homicídio/roubo por UF quando houver API estável do Sinesp VDE.
2. Externalizar as imagens base64 para arquivos estáticos.
3. Testar em mobile o tamanho dos ícones (18 px).
