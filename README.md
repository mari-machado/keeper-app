# Keeper 🛡️

> Os detectores leem a mensagem. O Keeper protege o pagamento.

O Keeper é uma camada antifraude para Pix que utiliza inteligência artificial para identificar possíveis golpes antes que o pagamento aconteça. A solução busca proteger principalmente pessoas idosas contra golpes de falso parente, falsas centrais bancárias, engenharia social e outros tipos de fraude, sem retirar sua autonomia financeira.

## O problema

Golpes envolvendo Pix frequentemente exploram urgência, confiança e manipulação emocional. Pessoas idosas podem ser convencidas a transferir dinheiro por mensagens de familiares falsos, ligações de supostas centrais bancárias ou até vozes clonadas por IA.

Grande parte das soluções atua antes da fraude, alertando sobre mensagens suspeitas, ou depois, tentando recuperar o dinheiro. O Keeper propõe atuar no momento em que o pagamento está prestes a acontecer.

## A solução

O Keeper analisa o contexto de uma solicitação de pagamento e identifica sinais de risco, como valores atípicos, novos destinatários, mensagens suspeitas e possíveis situações de coação.

Quando identifica um risco relevante, pode:

- **Liberar:** pagamentos considerados seguros seguem normalmente.
- **Verificar:** solicita uma palavra-código familiar para confirmar a legitimidade.
- **Reter:** pagamentos suspeitos ficam pendentes e um familiar de confiança é notificado para avaliar o caso.

A proposta é oferecer proteção inteligente, sem estabelecer limites fixos de valor ou tornar a pessoa protegida dependente de autorização constante.

## Como funciona

1. A pessoa envia uma mensagem, áudio, link suspeito ou inicia uma solicitação de pagamento.
2. O sistema analisa o conteúdo e os sinais de risco.
3. A IA classifica o possível golpe e gera uma explicação simples.
4. Dependendo do risco, o pagamento é liberado, passa por uma verificação ou fica retido.
5. Em casos suspeitos, o familiar de confiança recebe um alerta e pode aprovar ou bloquear a operação.

## Tecnologias previstas

- **Frontend:** Next.js, TypeScript e Tailwind CSS
- **Backend:** Convex
- **Comunicação:** Telegram Bot API
- **IA:** LLM e Whisper
- **Pagamentos:** AbacatePay
- **Leitura de links:** Firecrawl
- **E-mail:** Resend

## Diferencial

O Keeper combina análise contextual por IA, sinais comportamentais, palavra-código familiar e intervenção de uma pessoa de confiança quando necessário. A proposta é prevenir fraudes no momento do pagamento, priorizando segurança e autonomia.

## Repositório

O código e as instruções de execução serão disponibilizados neste repositório.
<p align="center">
  <b>Proteção para quem a gente ama, sem tratar ninguém como incapaz.</b><br/>
</p>
