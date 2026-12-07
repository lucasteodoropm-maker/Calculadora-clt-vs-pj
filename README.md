# Calculadora CLT ou PJ

Compara uma vaga CLT com uma proposta PJ e mostra qual rende mais por mês. Roda inteira no navegador: nenhum dado é enviado a servidor.

**Versão atual: V1**

## O que faz
- **CLT:** INSS progressivo e Imposto de Renda de 2026 (com a redução da Lei 15.270/2025), 13º, férias com 1/3, FGTS e benefícios.
- **PJ:** Simples Nacional (Anexos III e V, com fator R), MEI e Lucro Presumido, pró-labore, contador e custos, retenção de 10% sobre dividendos acima de R$ 50 mil por mês e estimativa do IR mínimo anual.
- **Resultado:** veredito, comparação em valor mensal equivalente, conta linha por linha e explicação separada para cada lado.
- **Valor de equilíbrio:** deixe o salário CLT ou a nota PJ em branco e a calculadora descobre o valor do outro lado que empata.
- **Interface:** seção de dados que se esconde com uma seta, modo claro e escuro, e funciona no celular.

## Como usar
Abra o `index.html` no navegador. Não precisa instalar nada.

## Atualização anual
As tabelas (INSS, IRRF, Simples Nacional, teto, salário mínimo e limite do MEI) ficam no início do script em `index.html` e precisam ser revisadas todo janeiro.

## Limitações
Estimativa educativa. Não cobre Lucro Real, Anexo IV nem atividades com regras próprias, e não substitui contador ou advogado trabalhista. A retenção de 10% sobre dividendos de empresas do Simples é contestada na Justiça, por isso pode ser desligada na calculadora.
