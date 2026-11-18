# Histórico das análises — out–nov/2026

Conclusões de cada foto e decisões de método, para quem for continuar a série.

## Série

| Foto | Estoque | Venda mês | Cobertura | Margem | GMROI | Excesso > 45 dias |
|---|---|---|---|---|---|---|
| 01/10 | R$ 72,1 mi | R$ 31,7 mi | 68 dias | 14,9% | 0,79 | R$ 25,4 mi |
| 16/10 | R$ 70,6 mi | R$ 32,5 mi | 65 dias | 16,0% | 0,88 | R$ 22,5 mi |
| 28/10 | R$ 76,4 mi | R$ 32,8 mi | 70 dias | 15,5% | 0,80 | R$ 28,1 mi |
| 03/11 | R$ 70,6 mi | R$ 33,5 mi | 63 dias | 14,3% | 0,81 | R$ 21,7 mi |
| 12/11 | R$ 77,1 mi | R$ 33,6 mi | 69 dias | 14,1% | 0,73 | R$ 27,5 mi |
| 18/11 | R$ 78,3 mi | R$ 32,8 mi | 72 dias | 15,5% | 0,78 | R$ 30,1 mi |

## 01/10 — primeira foto

- R$ 72,1 mi para 68 dias de venda (~80 dias a custo). GMROI 0,79.
- O excesso está nos grandes: a curva A tem 70% do excesso. L'Oréal (92 dias, 17,7% do estoque para 13,0% da venda), Colgate e Flora somavam 49% do capital acima de 45 dias.
- Cauda: 137 fornecedores da curva C com 5% da venda e 22% dos SKUs; 70 fornecedores sem venda. Ganho operacional (endereços, cadastro), não financeiro.
- 8 fornecedores com mais de um cadastro (Flora com 4). Daí a configuração de `grupos`.
- Pendências abertas: Cervejaria Petrópolis (margem zero, 249 dias), saldos negativos (Jacobs, Vanisul).

## 16/10 — melhora concentrada

- Estoque −R$ 1,5 mi com venda +2,4%. Mas L'Oréal e Colgate sozinhas reduziram R$ 3,9 mi; 37 fornecedores aumentaram (+R$ 4,7 mi).
- Flora piorou (96 → 109 dias). Siena e Haleon entraram com mais de 500 dias de cobertura.
- Margem subiu para 16,0%, 96% disso em Unilever e Colgate. Hipótese levantada: verba ou bonificação pontual.

## 28/10 — fechamento de mês

- Estoque +R$ 5,8 mi em 12 dias; Unilever e L'Oréal explicaram 94% da alta.
- Margem caiu para 15,5%: a alta de 16/10 era em parte pontual.
- Flora pela terceira foto piorando (123 dias). Compras sem giro: Arrozeira Pelotas, Angelo Auricchio, Bela Vista, Perfumes Dana (de 5 para 103 dias após recomendação de reposição, origem do "teto de cobertura para reposição").
- Decisão de método: 16/10 é meio de mês e 28/10 é fechamento. Comparar as duas mistura calendário com gestão. Recomendado fixar a data de extração.

## 03/11 — primeira comparação mês contra mês

- Mesma posição do mês que 01/10: estoque −R$ 1,5 mi com venda +5,5%; cobertura 63 dias, a melhor da série.
- O volume do fechamento de 28/10 saiu em 6 dias (Unilever 59 → 50, L'Oréal 81 → 64): a piora de 28/10 era calendário.
- Margem 14,3%, a mais baixa da série. Venda +R$ 1,7 mi no mês com margem em reais estável (+R$ 50 mil). A queda aparece também fora dos três maiores, então não é só mix. Conta: −0,6 ponto de margem ≈ R$ 210 mil/mês, contra ~R$ 18 mil/mês de economia por carregar menos estoque.
- Flora na quarta foto sem melhora (125 dias). Bombril também sem melhora em nenhuma foto (69 → 96 dias), identificado pela regra automática.
- A base passou a vir com a coluna CODFORNEC e uma linha de detalhe repetida da Flora; a leitura descarta linhas de detalhe.

## 12/11 — meio de mês, comparado com 16/10

- Estoque +R$ 6,5 mi em 9 dias desde 03/11, com venda estável: a cobertura de 63 dias durou uma semana. Contra 16/10 (mesmo ponto do mês): 65 → 69 dias, GMROI 0,88 → 0,73.
- Unilever +R$ 2,8 mi (50 → 58 dias), mesmo movimento de 28/10. Critério combinado: se não voltar para perto de 50 dias na foto de início de dezembro, é compra sem giro.
- Margem 14,1%, a mais baixa da série. Correção da leitura de 03/11: desde 01/10 a queda de 0,9 ponto (≈ R$ 287 mil/mês) está em Colgate, Unilever e L'Oréal (R$ 265 mil); fora dos três a margem está estável (14,7% → 14,6%) e subiu desde 03/11.
- Colgate: estoque −R$ 1,9 mi desde 01/10 (70 → 55 dias) com margem caindo em todas as fotos desde 16/10 (20,3% → 14,8%). Economia de capital ~R$ 23 mil/mês contra ~R$ 140 mil/mês de margem.
- Flora na quinta foto sem melhora (151 dias) e com compra nova de R$ 1,2 mi no cadastro principal. Bombril também na quinta (109 dias), venda −22% desde 01/10.
- Compras sem giro em 9 dias: B S Dist. Higiene (102 → 172 dias), Embelleze, Pastifício Selmi, Marilan, Bebidas Grassi. Petrópolis liquidando abaixo do custo (136 → 47 dias, margem −1,1%). Nutrimental reposta para 52 dias, acima do alvo.
- Decisão de método: 16/10 tinha margem pontualmente alta; para margem, ler também contra 01/10 e 03/11. O texto revisado fica em `analises/2026-11-12.json`.

## 18/11 — margem volta, estoque não

- Cobertura de 72 dias e R$ 30,1 mi acima de 45 dias, os piores da série. Desde 03/11, +R$ 7,7 mi de estoque; nos últimos 6 dias a venda mensal caiu R$ 784 mil (L'Oréal, Unilever, Bombril).
- Margem 15,5%: em 6 dias voltaram os mesmos três da queda (Unilever 11,7% → 14,2%, Colgate 14,8% → 17,7%, L'Oréal 17,4% → 18,8%). Fora dos três, 14,3% → 14,6% → 14,8% desde 03/11.
- Correção de 12/11: a conclusão de que a Colgate reduziu estoque à custa de margem foi precipitada. A margem dos três grandes oscila 2 a 3 pontos entre fotos (provável data de verbas, bonificações e ajustes de custo).
- Unilever em 59 dias (não voltou); L'Oréal 70 → 81 dias com venda caindo. Os dois somam R$ 9,9 mi de excesso, um terço da base.
- Flora: primeira melhora em 6 fotos (151 → 132 dias), excesso ainda acima de 03/11. Bombril na sexta foto sem melhora (118 dias, venda −32% desde 01/10).
- Compras sem giro em 6 dias: Santher, Raymundo da Fonte, Neugebauer (44 → 127 dias), J Macedo, Bebidas Grassi, Marilan, Arrozeira Pelotas (margem zero).
- Decisão de método: margem de fornecedor da curva A não se lê por foto; ler por mês fechado, com verbas. Critérios para a foto de 1º–3/12: Unilever perto de 50 dias, L'Oréal abaixo de 70, Flora abaixo de 130, Bombril sem nova alta.

## Decisões de método

1. Comparar sempre fotos do mesmo ponto do mês (regra padrão do projeto).
2. Margem e estoque juntos: reduzir cobertura com desconto pode custar mais margem do que economiza em capital.
3. Cobertura-alvo inicial de 45 dias (A 35–45, B 45–60, C sob demanda), a ajustar pelo lead time de cada indústria.
4. Custo de capital de 1,2% a.m. é premissa; trocar pela taxa real.
5. Análise por fornecedor indica onde olhar; a decisão de compra é no nível SKU.
6. Margem dos fornecedores da curva A oscila com a data de lançamento de verbas: ler por mês fechado, não por foto.
