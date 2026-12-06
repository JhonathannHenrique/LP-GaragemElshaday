# Landing Page Garagem Elshaday

Landing page da Garagem Elshaday, estúdio de estética automotiva, feita em HTML, CSS e JavaScript puros, com visual escuro, animações e efeitos interativos.

**Acesse:** https://garagemelshaday.vercel.app

## Sobre o projeto

A página apresenta o estúdio e leva o visitante ao agendamento. Ela é a vitrine do negócio, e o [sistema de agendamento da Garagem Elshaday](https://github.com/JhonathannHenrique/SistemaAgendamento-GaragemElshaday) é a parte onde o cliente marca o horário.

## Seções

- **Topo:** chamada principal, botões "Reservar meu horário" e "Ver serviços" e um cartão 3D com a foto de um carro.
- **Faixa de serviços** rolando sem parar (polimento técnico e comercial, vitrificação, higienização interna, limpeza de motor, cristalização de vidros, pacotes e outros).
- **Serviços:** seis cartões numerados (polimento, vitrificação, higienização interna, estética de detalhes, detalhamento de pintura e pacotes).
- **Diferenciais:** produtos, equipe e agendamento.
- **Depoimentos** de clientes.
- Links para o Instagram do estúdio e para o agendamento.

## Destaques de front-end

- Cursor personalizado com anel que segue o mouse com atraso suave (`requestAnimationFrame`) e cresce sobre links e cartões.
- Cartão 3D com efeito de paralaxe: gira conforme a posição do mouse e volta a flutuar quando o mouse sai.
- Elementos que aparecem ao rolar a página com `IntersectionObserver`.
- Animações em CSS puro (`@keyframes`): grade de fundo em movimento, faixa de serviços em loop, entrada com fade e números flutuantes.
- Layout responsivo com ajuste para telas de até 900 px.
- Tipografia do Google Fonts (Bebas Neue, Barlow e Barlow Condensed).

## Tecnologias

- HTML5, CSS3 e JavaScript puro, em um único `index.html`, sem framework nem build
- Publicado na Vercel

## Como rodar localmente

```bash
git clone https://github.com/JhonathannHenrique/LP-GaragemElshaday.git
cd LP-GaragemElshaday
npx serve .
```

Ou abra o `index.html` direto no navegador.

## Projeto relacionado

- [SistemaAgendamento-GaragemElshaday](https://github.com/JhonathannHenrique/SistemaAgendamento-GaragemElshaday): sistema de agendamento online do estúdio (Next.js, Prisma, PostgreSQL e NextAuth).

## Autor

**Jhonathan Henrique** · [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br) · [LinkedIn](https://www.linkedin.com/in/jhonathannhenrique/)
