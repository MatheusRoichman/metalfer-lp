# Metalfer · Protótipo de site institucional

Demo de site institucional para a Metalúrgica Metalfer (Uberlândia/MG), preparada para apresentação aos sócios Samuel e Flávia. Este protótipo demonstra como a marca pode comunicar autoridade técnica e proximidade no atendimento usando uma linguagem visual coerente com a identidade já existente (logo vermelho/preto/branco).

---

## Pitch em 30 segundos

Vocês já têm 21 anos de história, atendimento direto dos donos e cinco estrelas no Google em 100% das avaliações — diferenciais reais que hoje vivem só no WhatsApp e no boca-a-boca. Esse site institucional traz tudo isso para a fachada digital da Metalfer, em uma linguagem industrial-séria que combina com clientes do transporte pesado e do agronegócio. Sem formulário, sem cadastro, sem ruído: o site existe para gerar autoridade e levar a conversa direto pro WhatsApp da Flávia.

---

## Como abrir

Dois cliques no arquivo `index.html`. Funciona em qualquer navegador moderno (Chrome, Safari, Edge, Firefox), em desktop e mobile, sem servidor e sem dependências externas além das fontes do Google Fonts. Para apresentação à cliente, o ideal é abrir num notebook conectado à internet — as fontes carregam em segundos e o protótipo fica idêntico à versão final.

---

## O que destacar na apresentação

1. **A paleta é da Metalfer, não inventada.** Vermelho (#D32F2F) e preto profundo vêm direto da logo. Branco para a tipografia, grafite frio para áreas de respiro. Nenhuma cor introduzida que não esteja na identidade que vocês já têm.

2. **A seção de capacidades é o coração do pitch técnico.** Seis especialidades — corte, dobra CNC, plasma, oxicorte, calandra e montagem — cada uma com ícone vetorial próprio e uma especificação técnica em destaque vermelho (espessuras, tolerâncias). É essa seção que diferencia a Metalfer de uma "metalúrgica genérica" no Google.

3. **A seção "Como trabalhamos" traduz o calor humano em valor B2B.** O atendimento direto dos donos, a resposta no mesmo dia, o acompanhamento de cada peça — três pontos que comunicam o diferencial real da Metalfer sem cair em emoji ou linguagem informal demais para o setor.

4. **As reviews são reais e nominadas.** Citações curtas dos clientes do Google (Jhon Neves, Weber Silva, Anderson da Silva Sousa), apresentadas em um layout que parece um relatório técnico, não um carrossel de marketing.

5. **O botão verde do WhatsApp é a única exceção da paleta.** É a convenção universal — todo brasileiro reconhece. Aparece flutuante em todas as páginas, com um pulse sutil que chama o olho sem incomodar. Em todo lugar onde existe um CTA, ele leva direto para o (34) 99975-2868.

6. **Detalhe técnico que vai impressionar.** As ilustrações do hero, capacidades e galeria são todas SVG inline desenhadas dentro da paleta da marca — sem dependência de fotos, sem URLs externas que quebram. Quando vocês quiserem fazer um ensaio fotográfico profissional na fábrica, as ilustrações dão lugar às fotos reais sem mudar a estrutura.

---

## Próximos passos sugeridos

**Fase 1 — Validação com a Flávia (próxima reunião):**
- Confirmar tom e copy de cada seção
- Decidir se incluem foto/menção dos sócios na seção "Como trabalhamos"
- Ajustar especificações técnicas de cada capacidade (as atuais são plausíveis, mas a Metalfer pode ter limites diferentes)
- Confirmar CNPJ e dados oficiais para o footer

**Fase 2 — Produção fotográfica (1–2 semanas após fechamento):**
- Sessão de fotos profissionais no chão de fábrica para substituir as ilustrações da galeria
- Ângulos sugeridos: vista panorâmica do galpão, close de máquinas em operação, peças prontas em sequência, retrato dos sócios em ambiente de trabalho

**Fase 3 — Publicação e SEO:**
- Registro de domínio próprio (`metalfer.com.br` ou similar)
- Hospedagem
- Configuração de Google Search Console e fichas de localização
- Schema markup para metalúrgica/corte de chapas em Uberlândia

---

## Entregável complementar — domínio e e-mail corporativo

A Flávia mencionou na conversa que precisam de domínio próprio para arquivamento de notas fiscais. Isso é um serviço adicional que faz todo sentido entregar junto com o site:

- **Registro de domínio** (`metalfer.com.br`) — registro inicial e renovação anual
- **E-mail corporativo profissional** — contas como `comercial@metalfer.com.br`, `flavia@metalfer.com.br`, `samuel@metalfer.com.br` com caixa de entrada robusta (Google Workspace ou Zoho), filtros para notas fiscais e backup automático
- **Configuração de SPF, DKIM e DMARC** — autenticação que evita que e-mails da Metalfer caiam no spam dos clientes
- **Encaminhamento centralizado de NFes** — pasta dedicada para arquivamento das notas fiscais recebidas

É um pacote de fechamento que casa bem com o site: identidade digital completa em um só pacote, com mensalidade previsível e suporte direto.

---

## Escala para produção

O protótipo foi escrito em HTML/CSS/JS puro, sem framework. Para virar site de produção:

- Migrar para um stack mais robusto (Next.js ou Astro são opções leves e rápidas) caso queiram adicionar blog técnico, portfólio de obras ou painel de orçamentos
- Manter os SVGs inline — eles carregam instantaneamente e funcionam offline
- Adicionar um analytics simples (Plausible ou GA4) para medir cliques no WhatsApp
- Configurar formulário de contato como alternativa ao WhatsApp (alguns clientes B2B preferem e-mail, especialmente compradores corporativos)
- Otimizar para Core Web Vitals — o protótipo já está leve, mas em produção vale checar
- Implementar o SEO local mencionado acima (palavras-chave: "corte e dobra de chapas Uberlândia", "metalúrgica para carretas Triângulo Mineiro")

---

## Stack técnico do protótipo

- **HTML5 single-file** — sem build, abre direto no navegador
- **Tipografia** — Archivo (display), Geist (body), JetBrains Mono (specs técnicas), via Google Fonts
- **Ilustrações** — SVG inline desenhadas à mão dentro da paleta da marca
- **Animações** — CSS-only com `IntersectionObserver` para reveals
- **Acessibilidade** — `aria-label` nos elementos interativos, contraste WCAG AA, `prefers-reduced-motion` respeitado
- **Responsivo** — desktop, tablet e mobile com breakpoints em 900px e 560px

---

**Apresentação preparada por Matheus** · Uberlândia/MG · 2026
