# Clínica Ayra: protótipo de redesign

Proposta de nova home para a [Clínica Ayra](https://www.clinicaayra.com.br/). É uma demonstração: as fotos e as avaliações são marcadores, e a página está marcada para não aparecer no Google.

## O que tem

- Topo com botões de agendamento, WhatsApp fixo e mensagens que identificam de onde veio cada contato
- Flor de lótus 3D (Three.js) que se abre conforme a rolagem, rolagem suave (Lenis) e cursor personalizado
- Dados estruturados (`MedicalClinic`, `FAQPage`) e banner de cookies (LGPD)
- Versão mais leve no celular, e sem animações para quem configurou o sistema para reduzi-las

## Como rodar

É um site estático. Basta abrir o `index.html` no navegador, conectado à internet, porque as bibliotecas vêm de CDN. Na Vercel, importe o repositório sem configuração de build.
