# 🎮 Portfólio Gamer - Naian Ferreira

[![GitHub](https://img.shields.io/badge/GitHub-Naian1-00ff88?style=for-the-badge&logo=github)](https://github.com/Naian1)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Naian%20Ferreira-00d4ff?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/naian-ferreira-222952172/)
[![Discord](https://img.shields.io/badge/Discord-0nul1-ff006e?style=for-the-badge&logo=discord)](https://discord.com/users/714444640442515516)

> Portfólio pessoal com tema gamer, desenvolvido com HTML, CSS e JavaScript puro. Design moderno, animações suaves e totalmente responsivo!

## ✨ Características

- 🎨 **Design Gamer** com cores neon e efeitos glitch
- 🌟 **Animações suaves** e interativas em todos os elementos
- 📱 **100% Responsivo** - funciona perfeitamente em mobile, tablet e desktop
- 🎯 **Efeitos de partículas** animadas no background
- ⚡ **Performance otimizada** com lazy loading
- 🖱️ **Cursor personalizado** estilo gamer
- 🔗 **Links sociais** para Discord, Instagram, LinkedIn e GitHub
- ✍️ **Efeito de digitação** animado
- 🎪 **Scroll suave** entre seções

## 🚀 Começando

### Visualizar Localmente

1. *🎨 Alterar Cores do Tema

Edite as variáveis CSS no início do arquivo `style.css`:
```css
:root {
    --primary-color: #00ff88;      /* Verde neon */
    --secondary-color: #00d4ff;    /* Azul neon */
    --accent-color: #ff006e;       /* Rosa neon */
    --bg-dark: #0a0e27;            /* Fundo escuro */
}
```

### 🔗 Atualizar Instagram

No arquivo `index.html`, procure por "instagram.com" e substitua pelos seus links:
- Linha ~72: Link do hero (topo)
- Linha ~288: Link da seção de contato

```html
<a href="https://instagram.com/seu-usuario" target="_blank">
```

### 📂 Adicionar Mais Projetos

Na seção **Projects** do `index.html` (a partir da linha ~182), duplique um card existente:
```html
<div class="project-card">
    <div class="project-header">
        <i class="fas fa-rocket"></i> <!-- Ícone do Font Awesome -->
    </div>
    <div class="project-content">
        <h3>Nome do Projeto</h3>
        <span class="badge">Status</span>
        <p>Descrição do projeto...</p>
        <div class="tech-stack">
            <span class="tech">React</span>
            <span class="tech">Node.js</span>
        </div>
        <div class="project-links">
            <a href="seu-link-github" target="_blank" class="btn-link">
                <i class="fab fa-github"></i> Ver Código
            </a>
        </div>
    </div>
</div>
```

### 👤 Alterar Informações Pessoais

Edite a seção "Sobre Mim" no `index.html` (linha ~129) com sua própria descrição
   ```
3. **Dica**: Use imagem quadrada (500x500px) para melhor resultado!

## 📝 Personalização

### Cores
Edite as variáveis CSS no arquivo `style.css`:
```css
:root {
    --primary-color: #00ff88;
    --secondary-color: #00d4ff;
    --accent-color: #ff006e;
}
```

### Redes Sociais
Atualize os links no arquivo `index.html` na seção de social links e contato.
 (Colocar Online)

### Opção 1: GitHub Pages (Recomendado) ⭐

1. **Crie um repositório no GitHub**
   - Nome sugerido: `portfolio` ou `seu-usuario.github.io`

2. **Faça upload dos arquivos**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/seu-usuario/portfolio.git
   git push -u origin main
   ```

3. **Ative o GitHub Pages**
   - Vá em: **Settings** → **Pages**
   - Em **Source**, selecione `main` branch
   - Clique em **Save**

4. ✅ **Seu site estará em**: `seu-usuario.github.io/portfolio`

### Opção 2: Netlify (Mais Rápido) ⚡

1. Acesse [netlify.com](https://netlify.com)
2. **Arraste a pasta** do projeto direto no site (drag & drop!)
3. ✅ **Pronto!** URL: `seu-site.netlify.app`
4. **Opcional**: Conecte com GitHub para deploy automático

### Opção 3: Vercel 🚀

1. Acesse [vercel.com](https://vercel.com)
2. Faça login com GitHub
3. **Import Repository**
4. ✅ **Deploy automático!** URL: `seu-portfolio.vercel.app`

## 📊 Performance

- ⚡ Carregamento rápido (< 2s)
- 📱 100% Mobile-friendly
- ♿ Acessível
- 🎨 Animações otimizadas com CSS
- 💾 Sem dependências pesadas

## 🎯 Próximas Melhorias Sugeridas

- [ ] Adicionar modo claro/escuro
- [ ] Seção de blog/artigos
- [ ] Formulário de contato funcional
- [ ] Integração com API do GitHub (mostrar repos dinamicamente)
- [ ] Adicionar mais projetos
- [ ] Google Analytics
- [ ] SEO otimizado

## 📄 Licença

Este projeto é **open source**. Sinta-se livre para usar, modificar e compartilhar! 🎉

## 💬 Contato

- 💼 **LinkedIn**: [Naian Ferreira](https://www.linkedin.com/in/naian-ferreira-222952172/)
- 💻 **GitHub**: [@Naian1](https://github.com/Naian1)
- 💬 **Discord**: 0nul1 (ID: 714444640442515516)
- 📸 **Instagram**: [Adicione seu link]

---

<div align="center">

**Desenvolvido com 💚 e muito café ☕ por Naian**

⭐ Se curtiu, deixa uma estrela no repo!

</div>
## 🎯 Features Implementadas

- [x] Navegação suave
- [x] Menu mobile responsivo
- [x] Efeito de digitação
- [x] Efeito glitch no título
- [x] Partículas animadas
- [x] Cards de projetos interativos
- [x] Cursor personalizado
- [x] Animações de scroll
- [x] Links para redes sociais
- [x] Footer com animação

## 🌐 Deploy

Você pode fazer deploy deste site em:
- GitHub Pages
- Netlify
- Vercel
- Qualquer serviço de hospedagem estática

## 📄 Licença

Este projeto é de código aberto. Sinta-se livre para usar e modificar!

## 💬 Contato

- GitHub: [@Naian1](https://github.com/Naian1)
- Discord: [Seu Discord]
- Instagram: [Seu Instagram]
- LinkedIn: [Seu LinkedIn]

---

Desenvolvido com 💚 e muito café ☕
