# Parcelar ou à vista?

Calculadora para decidir entre pagar uma compra à vista (Pix) ou parcelar no cartão de crédito, considerando quanto o dinheiro rende aplicado até o pagamento de cada fatura.

Funciona direto no navegador, sem instalação. No celular, use "Adicionar à tela inicial" para abrir como um app.

## Como usar

1. Na primeira vez, abra **Configurações** e informe:
   - o dia de fechamento e o dia de vencimento da fatura do cartão;
   - o rendimento da sua aplicação em % do CDI (o padrão é 115%).
2. Em cada compra, informe:
   - o valor à vista no Pix;
   - o valor parcelado, pelo total ou pelo valor de cada parcela;
   - o número de parcelas.
3. Leia o resultado:
   - o veredito ("Parcele", "Pague à vista" ou "Tanto faz") e o ganho em R$ a valor de hoje;
   - o desconto mínimo no Pix para valer a pena;
   - os juros embutidos no parcelamento;
   - o detalhe de cada parcela.

As configurações ficam salvas no navegador de cada aparelho.

## Como o cálculo funciona

Cada parcela é trazida a valor presente pela taxa da aplicação. A opção com o menor valor presente é a melhor.

- **Taxa diária da aplicação:** `((1 + CDI)^(1/252) − 1) × %CDI`.
- **Dias úteis:** só os dias úteis contam até cada pagamento, descontando os feriados nacionais. Os feriados móveis (Carnaval, Sexta-feira Santa e Corpus Christi) são calculados a partir da Páscoa.
- **Datas das parcelas:**
  - Uma compra feita antes do dia de fechamento entra na fatura que fecha neste mês.
  - Uma compra feita no dia do fechamento ou depois entra na fatura seguinte.
  - Um vencimento em dia não útil passa para o próximo dia útil.
- **Desconto de equilíbrio:** `1 − valor presente do parcelado ÷ total parcelado`.
- **Juros embutidos:** a taxa que iguala as parcelas ao valor à vista.

O CDI é buscado automaticamente na API pública do Banco Central (séries SGS 4389 e 12). Se a consulta falhar, vale o último valor salvo, que também pode ser editado à mão.

Premissas: a aplicação é isenta de IR (LCI/LCA) e tem liquidez diária.

## Arquivos

- `index.html`: a calculadora completa (HTML, CSS e JavaScript, sem dependências).
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png` e `apple-touch-icon.png`: ícone e configuração para instalar na tela inicial.
