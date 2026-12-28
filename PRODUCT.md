# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

**Principal (confirmado):** instituições financeiras, como times de câmbio, derivativos e fintechs, que buscam experiência específica nesse mercado. Chegam ao site para avaliar se a Okada Systems tem profundidade técnica e vivência no setor antes de fazer contato.

**Alcance (confirmado):** Brasil e exterior. A versão em inglês busca clientes internacionais e tem o mesmo peso da versão em português.

## Product Purpose

Site institucional da Okada Systems, consultoria de engenharia de software e cloud conduzida pelo fundador, Ravel Okada. Apresenta serviços, método, trabalhos e trajetória.

Sucesso é o visitante iniciar uma conversa por e-mail (`contato@okadasystems.com.br`). Inferido do site atual, onde esse é o único canal de contato direto.

## Positioning

A mesma pessoa que desenvolveu sistemas de câmbio e derivativos em C#/.NET também projeta e opera a infraestrutura AWS onde eles rodam, com Terraform. O trabalho segue Spec-Driven Development: a especificação é aprovada pelo cliente antes do código, e os critérios de aceite viram testes automatizados.

## Operating Context

- Atendimento remoto, em projetos fechados ou acompanhamento contínuo, sempre versionados no repositório do cliente.
- Fluxo de entrega: especificar, planejar, implementar (assistido por agentes de IA, com revisão do fundador), validar e entregar.
- O cliente recebe a especificação junto com o código.

## Capabilities and Constraints

**Serviços**
- Aplicações: APIs em C#/.NET, sistemas para o mercado financeiro, APIs e automações em Python.
- Cloud: arquitetura e migração para AWS, Terraform e CI/CD, segurança e cadeia de suprimentos, governança de custos e LGPD.

**Vocabulário do setor, a manter exato:** câmbio à vista, derivativos, precificação em tempo real, spread, ring buffer, padrão Disruptor, protocolo FIX, FpML, Bloomberg, WebSocket.

**Restrições confirmadas**
- Zero JavaScript. HTML e CSS estáticos, sem build, com CSP `default-src 'none'` e sem recursos de terceiros.
- Nenhum cookie ou rastreador, inclusive analytics. O rodapé faz essa promessa ao visitante.
- PT-BR em `/` e EN em `/en/`. Toda mudança de conteúdo atualiza as duas versões no mesmo PR.
- Hospedagem no Cloudflare Pages; só `public/` é publicado.
- Links `mailto:` ficam entre `<!--email_off-->` e `<!--/email_off-->`.
- `npm run validate` precisa passar.

**Contratação (confirmado)**
- Assina NDA quando necessário.
- Usa IA sem expor dados de clientes e aceita trabalhar com a ferramenta e a licença oferecidas pelo contrato.

## Brand Commitments

- Nome: Okada Systems. Domínio: `okadasystems.com.br`.
- Voz em primeira pessoa do singular, a do fundador ("desenvolvo", "entrego"), sem "nós" corporativo. "Escrevemos juntos" é aceitável quando inclui o cliente.
- Nunca citar nomes de clientes. Entre os empregadores, só o Itaú Unibanco está autorizado, sempre como emprego anterior e nunca como cliente. Os demais são descritos por papel e setor.
- Marca atual: `public/favicon.svg` e o símbolo no cabeçalho.

## Evidence on Hand

Todo o conteúdo abaixo já está publicado em `public/index.html` e `public/en/index.html`.

- Trabalhos: plataforma de câmbio e derivativos, migração de GCP para AWS, cadeia de suprimentos endurecida em vários times, app de finanças com criptografia por usuário (projeto próprio).
- Certificações: HashiCorp Certified: Terraform Associate; Microsoft Certified: Azure Fundamentals.
- Formação: pós-graduação em Offensive Cyber Security (FIAP); tecnólogo em Análise e Desenvolvimento de Sistemas (Fatec Taquaritinga).
- Itaú Unibanco: engenharia de câmbio e derivativos, setembro de 2021 a março de 2025 (LinkedIn do fundador). Desenvolvedor de software desde maio de 2019.
- Atuação atual, desde março de 2025: apresentar como "arquiteto de software e DevOps", sem citar cargo de liderança nem empregador.
- CNPJ: 69.819.341/0001-90.
- LinkedIn: `https://www.linkedin.com/in/ravel-okada-36317616b/`.
- GitHub: `https://github.com/okaada`.

**Ausentes do repositório, não inventar:** depoimentos, logos ou nomes de clientes, métricas de resultado, preços e fotos. O código e o limite de 500 ms no hero são um exemplo ilustrativo, não um resultado medido.

## Product Principles

1. Provar experiência no mercado financeiro com detalhe técnico correto, não com adjetivos.
2. Tratar português e inglês como versões de mesmo peso.
3. O próprio site demonstra a disciplina que vende: seguro, leve e sem rastreamento.
4. Preservar a confidencialidade: mostrar o trabalho sem expor para quem foi feito.
5. Falar com franqueza, na voz de quem faz o trabalho.
