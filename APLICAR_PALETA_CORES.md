# 🎨 Aplicar Paleta de Cores da Identidade Visual

## Status Atual

✅ **Fonte Felix Titling** - Já aplicada no CSS  
✅ **Logo** - Já copiado para `images/logo.png`  
⏳ **Paleta de Cores** - Aguardando aplicação

## Como Identificar as Cores

### Opção 1: Usar o Extrator de Cores
1. Abra o arquivo `extrair_cores.html` no navegador
2. Clique nas áreas coloridas do logo
3. Anote os códigos hexadecimais das cores principais
4. Atualize o arquivo `css/style.css` com essas cores

### Opção 2: Abrir o PDF da Paleta
1. Abra o arquivo `IDENTIDADE_VISUAL/Paleta de cor e tipografia/PALETA DE COR MODELO.pdf`
2. Identifique as cores principais (geralmente há códigos hexadecimais ou RGB)
3. Anote as cores principais:
   - Cor primária (principal)
   - Cor secundária
   - Cor de destaque/accent
   - Cor de texto

### Opção 3: Usar Ferramenta Online
1. Acesse https://imagecolorpicker.com/
2. Faça upload de uma imagem do logo ou mockup
3. Clique nas áreas para obter os códigos hexadecimais

## Cores que Precisam ser Identificadas

No arquivo `css/style.css`, atualize as seguintes variáveis CSS:

```css
:root {
    --primary-color: #XXXXXX;    /* Cor principal do escritório */
    --secondary-color: #XXXXXX; /* Cor secundária */
    --accent-color: #XXXXXX;     /* Cor de destaque (botões, links) */
    --gold-color: #XXXXXX;      /* Cor dourada (se houver) */
    --text-color: #XXXXXX;      /* Cor do texto principal */
    --text-light: #XXXXXX;       /* Cor do texto secundário */
}
```

## Após Identificar as Cores

1. Abra `css/style.css`
2. Localize a seção `:root` (linhas 1-20)
3. Substitua os valores `#XXXXXX` pelas cores reais da identidade visual
4. Salve o arquivo
5. Recarregue o site no navegador

## Exemplo de Cores Comuns em Escritórios de Advocacia

- **Azul escuro**: #1a1a2e, #16213e, #0d1b2a
- **Dourado**: #d4af37, #c9a961, #b8860b
- **Vermelho/Burgundy**: #8b0000, #722f37
- **Preto**: #000000, #1a1a1a
- **Branco**: #ffffff

**Nota:** Essas são apenas sugestões. Use as cores exatas da identidade visual do escritório.
