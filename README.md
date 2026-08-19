# EF LOG · Landing Page

Landing page institucional para a **Ef Log Transporte Rodoviário de Cargas LTDA**, empresa de transporte rodoviário de cargas sediada em Itapoá/SC. Site estático de página única (*single page*), construído em **HTML, CSS e JavaScript puros** (sem frameworks ou build step), com dados públicos de cadastro (Receita Federal), previsão do tempo em tempo real, mapa incorporado e formulário de contato.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-blue)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/license-proprietary-lightgrey)

---

## Sumário

- [Visão geral](#visão-geral)
- [Demonstração](#demonstração)
- [Stack e dependências](#stack-e-dependências)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Como executar localmente](#como-executar-localmente)
- [Seções da página](#seções-da-página)
- [Integrações externas](#integrações-externas)
- [Design system](#design-system)
- [Responsividade](#responsividade)
- [Acessibilidade](#acessibilidade)
- [Configuração / dados a revisar antes do deploy](#configuração--dados-a-revisar-antes-do-deploy)
- [Deploy](#deploy)
- [Problemas conhecidos e decisões de projeto](#problemas-conhecidos-e-decisões-de-projeto)
- [Roadmap sugerido](#roadmap-sugerido)
- [Licença](#licença)

---

## Visão geral

| | |
|---|---|
| **Tipo** | Landing page institucional, página única com navegação por âncora |
| **Empresa** | Ef Log Transporte Rodoviário de Cargas LTDA (CNPJ 43.013.112/0001-90) |
| **Localização** | Itapoá, Santa Catarina — próximo ao Porto de Itapoá |
| **Objetivo** | Apresentar a empresa, seus produtos/soluções e serviços de transporte, e converter visitantes em leads via WhatsApp, ligação, e-mail ou formulário de contato |
| **Idioma** | pt-BR |

## Demonstração

O projeto é um único arquivo HTML autocontido. Basta abrir `index.html` em qualquer navegador moderno — não há necessidade de servidor, build ou instalação de dependências.

## Stack e dependências

Sem frameworks, bundlers ou gerenciador de pacotes. Todas as dependências são carregadas via CDN, diretamente no `<head>` do HTML:

| Dependência | Uso |
|---|---|
| [Google Fonts](https://fonts.google.com/) — `Oswald` e `Work Sans` | Tipografia (display / corpo de texto) |
| [Open-Meteo API](https://open-meteo.com/) | Previsão do tempo em tempo real (gratuita, sem necessidade de chave de API) |
| Google Maps Embed | Mapa incorporado (`iframe`, sem necessidade de chave de API) |
| SVG inline | Ícones e ilustrações (sem bibliotecas de ícones externas) |

> Como não há build step, qualquer edição em `index.html` é refletida diretamente ao recarregar a página.

## Estrutura do projeto

```
.
├── index.html              # Página única: HTML + CSS + JS inline
└── assets/
    └── ef_log_-_logo.png   # Logotipo da empresa (PNG, fundo transparente)
```

## Como executar localmente

Não é necessário nenhum processo de build. Escolha uma das opções abaixo:

**Opção 1 — Abrir diretamente**
```bash
# Basta dar duplo clique em index.html, ou:
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

**Opção 2 — Servidor local (recomendado)**

Recomendado para evitar eventuais restrições do navegador ao protocolo `file://` (ex.: `iframe` do mapa, `fetch` da previsão do tempo):

```bash
# Com Python 3
python3 -m http.server 8080

# Com Node.js
npx serve .
```

Depois acesse `http://localhost:8080`.

## Seções da página

Navegação por âncora (`#id`), definida no `<header>` e replicada no `<footer>`:

| Seção | Âncora | Conteúdo |
|---|---|---|
| Página Principal | `#inicio` | Hero, prévia de produtos e serviços, localização e previsão do tempo |
| Empresa | `#empresa` | Texto institucional e tags de atividades (dados públicos de cadastro) |
| Produtos | `#produtos` | Grade de cards com frota, equipamentos e soluções logísticas |
| Serviços | `#servicos` | Lista dos serviços prestados (transporte municipal, interestadual/internacional, armazenagem, carga e descarga, locação de veículos) |
| Contato | `#contato` | Mapa incorporado, endereço, telefone/WhatsApp, e-mail e formulário |

## Integrações externas

### Previsão do tempo (Open-Meteo)
```js
// Coordenadas de Itapoá/SC — atualizar caso a sede mude
var LAT = -26.1249, LON = -48.6156;
fetch(`https://api.open-meteo.com/v1/forecast?latitude=${LAT}&longitude=${LON}&current_weather=true&timezone=America%2FSao_Paulo`)
```
Não requer chave de API. Em caso de falha de rede, exibe mensagem de fallback ao usuário.

### Mapa (Google Maps Embed)
Incorporado via `iframe` apontando para a query de localização da empresa — não requer chave de API do Google Maps.

### Contato
- **WhatsApp**: links `https://wa.me/55<DDD><número>` abrem conversa direta.
- **Ligação**: links `tel:+55<DDD><número>`.
- **E-mail**: links `mailto:` e formulário de contato que monta um e-mail (assunto + corpo preenchidos) e abre o cliente de e-mail padrão do usuário — **não há envio via backend/servidor**.

## Design system

Paleta e tipografia centralizadas em variáveis CSS (`:root`), facilitando reskin sem alterar marcação:

```css
--asphalt-900   /* fundo principal (dark) */
--asphalt-800   /* fundo secundário */
--asphalt-700   /* bordas/superfícies elevadas */
--route-blue         /* azul secundário (ilustrações) */
--route-blue-light   /* azul secundário claro (ícones/links) */
--signal-yellow      /* cor de destaque (textos, botões, ícones) */
--signal-yellow-dim  /* variação escura do destaque */
--concrete-100  /* texto padrão sobre fundo escuro */
--font-display  /* Oswald — títulos, navegação, botões */
--font-body     /* Work Sans — corpo de texto */
```

> Apesar do nome da variável (`--signal-yellow`), a cor de destaque atual do projeto é azul (`#2e3776`), herdada da identidade visual da logo. O nome foi mantido por compatibilidade com o restante do CSS — ao trocar a paleta, altere apenas o valor da variável.

## Responsividade

Mobile-first com breakpoints principais em `900px` e `560px`. Destaques de implementação:

- **Menu mobile**: painel deslizante (*drawer*) fixo, com largura própria (não depende do atalho `inset`) e isolado do contexto `flex` do header via `flex:none`, evitando problemas de dimensionamento em navegadores diferentes.
- **Overlay**: fundo escurecido atrás do menu mobile aberto, com clique para fechar.
- O blur do header (`backdrop-filter`) é aplicado em um pseudo-elemento (`::before`), e não no `header` diretamente — isso evita que o header vire um *containing block* indesejado para elementos com `position:fixed` (como o menu mobile).

## Acessibilidade

- Uso de `:focus-visible` com contorno visível em elementos interativos.
- Atributo `aria-expanded` no botão do menu mobile.
- Textos alternativos (`alt`) em imagens.
- Contraste de texto revisado nos botões (`--signal-yellow` como fundo usa texto branco, não escuro, para manter legibilidade).

> **Atenção:** a cor de destaque atual (`#2e3776`) tem contraste reduzido quando usada como *texto/ícone* sobre o fundo escuro do site (~1.6:1, abaixo do mínimo recomendado de 4.5:1 pela WCAG AA). Considerar uma variação mais clara para texto pequeno, mantendo o tom original em áreas maiores (botões, ilustrações).

## Configuração / dados a revisar antes do deploy

Este projeto foi criado a partir de dados públicos de cadastro (Receita Federal / Econodata) e alguns valores são **placeholders** — revisar antes de publicar em produção:

- [ ] Confirmar telefone/WhatsApp reais (`tel:` e `wa.me` no `<footer>` e em `#contato`).
- [ ] Confirmar e-mail(s) de contato — **atenção**: o `mailto:` fixo no JavaScript do formulário (`contato@eflog.com.br`) está diferente do e-mail exibido na seção de contato (`geral@eflogtransporte.com.br`); unificar para o endereço correto.
- [ ] Validar coordenadas usadas na previsão do tempo (`LAT`/`LON`) contra o endereço final da sede.
- [ ] Validar o endereço/CEP exibido (há uma pequena divergência entre `89.249-000` e `89.249-970` em diferentes trechos do texto).
- [ ] Revisar textos institucionais (razão social, CNPJ, capital social, CNAEs) junto à empresa, já que foram extraídos de fonte pública de terceiros.

## Deploy

Por ser um site 100% estático, pode ser publicado em qualquer hospedagem de arquivos estáticos, por exemplo:

- Netlify / Vercel (deploy por arraste-e-solte ou Git)
- GitHub Pages
- Servidor próprio (Nginx/Apache) — bastando copiar `index.html` e a pasta `assets/`

Nenhuma variável de ambiente ou etapa de build é necessária.

## Problemas conhecidos e decisões de projeto

- **Formulário de contato**: por não haver backend, o envio é feito via `mailto:`, abrindo o cliente de e-mail do usuário com os dados preenchidos. Para captura direta de leads (sem depender do cliente de e-mail local), avaliar integração futura com um serviço de formulários (ex. Formspree, EmailJS) ou backend próprio.
- **Bloco "Ficha Cadastral"**: presente no código-fonte, porém comentado (`<!-- ... -->`) na seção Empresa. Mantido no HTML para facilitar reativação futura, se necessário.
- **Sem processo de build**: escolha intencional para manter o projeto simples e fácil de hospedar/editar. Caso o projeto cresça (novas páginas, componentes reutilizáveis), avaliar migração para uma estrutura com bundler.

## Roadmap sugerido

- [ ] Envio do formulário via serviço de e-mail transacional (sem depender do cliente local do usuário)
- [ ] Página(s) adicional(is) para detalhes de cada serviço
- [ ] Internacionalização (EN/ES) caso a empresa passe a atender clientes internacionais
- [ ] Testes automatizados de regressão visual (ex. Playwright) para os breakpoints principais

## Licença

Uso proprietário — todos os direitos reservados à Ef Log Transporte Rodoviário de Cargas LTDA. Este repositório não possui licença de código aberto associada.
