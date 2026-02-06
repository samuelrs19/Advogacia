# Guimarães e Sousa - Site do Escritório de Advocacia

Site moderno e intuitivo para o escritório de advocacia **Guimarães e Sousa**.

## 📋 Sobre o Projeto

Site institucional desenvolvido para o escritório de advocacia Guimarães e Sousa, apresentando informações sobre o escritório, áreas de atuação, equipe e formulário de contato.

## 👥 Equipe

- **Leticia Guimarães** - Advogada
- **Valdir Sousa** - Advogado

## 🌐 Domínio

guimaraesesousa.adv.br

## 🚀 Como Usar

1. Abra o arquivo `index.html` em um navegador web
2. Ou configure em um servidor web (Apache, Nginx, etc.)

### Usando XAMPP

1. Coloque a pasta do projeto em `C:\xampp\htdocs\Advogacia`
2. Acesse `http://localhost/Advogacia` no navegador

## 📁 Estrutura do Projeto

```
Advogacia/
│
├── index.html          # Página principal
├── css/
│   └── style.css      # Estilos do site
├── js/
│   └── script.js      # Scripts JavaScript
└── README.md          # Documentação
```

## 🎨 Características

- ✅ Design moderno e responsivo
- ✅ Navegação suave entre seções
- ✅ Menu mobile funcional
- ✅ Formulário de contato
- ✅ Animações suaves
- ✅ Otimizado para SEO
- ✅ Compatível com todos os navegadores modernos

## 📝 Seções do Site

1. **Home** - Hero section com chamada principal
2. **Sobre** - Informações sobre o escritório
3. **Áreas de Atuação** - Especialidades jurídicas
4. **Equipe** - Apresentação dos advogados
5. **Contato** - Formulário e informações de contato

## 🔧 Personalização

### Alterar Informações de Contato

Edite o arquivo `index.html` na seção de contato:

```html
<!-- Linha ~200 -->
<div class="contato__item">
    <div class="contato__icon">📍</div>
    <div class="contato__details">
        <h3>Endereço</h3>
        <p>Seu endereço aqui</p>
    </div>
</div>
```

### Alterar Cores

Edite as variáveis CSS no arquivo `css/style.css`:

```css
:root {
    --primary-color: #1a1a2e;
    --accent-color: #e94560;
    /* ... */
}
```

## 📧 Configuração do Formulário

O formulário de contato atualmente mostra um alerta ao ser enviado. Para integrar com um backend:

1. Edite o arquivo `js/script.js`
2. Substitua a função de envio do formulário por uma chamada fetch/axios para seu servidor

## 🌟 Recursos Utilizados

- HTML5 semântico
- CSS3 com variáveis CSS
- JavaScript vanilla (sem dependências)
- Google Fonts (Playfair Display e Inter)
- Design responsivo (mobile-first)

## 📱 Compatibilidade

- ✅ Chrome/Edge (últimas versões)
- ✅ Firefox (últimas versões)
- ✅ Safari (últimas versões)
- ✅ Navegadores mobile

## 📄 Licença

Este projeto foi desenvolvido para o escritório Guimarães e Sousa.

---

**Desenvolvido com dedicação para Guimarães e Sousa Advocacia**
