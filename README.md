# Radar Tático

**Português (Brasil)** · [English](README.en.md)

Aplicativo experimental para estudar operações de 1 a 30 dias em ações brasileiras. O projeto combina registro de carteira, análise estatística, alertas por e-mail e auditoria das oportunidades que ficaram de fora.

**Estágio** · Protótipo funcional com piloto por convite em validação. Este repositório apresenta o projeto. O código do aplicativo real, a amostra de treinamento e as bases de avaliação permanecem privados.

**[Abrir demonstração interativa em português](https://guilhermebrandao1108-cell.github.io/radar-tatico/)**

![Ilustração do painel com saldo fictício e dois ativos inventados](imagens/painel.png)

*Ilustração da interface. Todos os números e códigos de ativos da imagem são fictícios.*

## A pergunta central

Quando um sinal de compra parece promissor, como descobrir se o modelo realmente selecionou bem? O Radar registra também os papéis rejeitados. Assim, é possível comparar as decisões com o que aconteceu depois e identificar filtros que merecem investigação.

## Experiência de uso

1. O usuário registra aportes, retiradas, rendimentos, compras e vendas. O saldo é contábil e depende dos lançamentos manuais.
2. O botão **Buscar oportunidades** consulta as cotações e verifica a cobertura dos dados. O Radar pode encerrar a busca sem encontrar entrada.
3. Quando há uma entrada elegível, o relatório apresenta preço de referência, quantidade, custo estimado, alvo e justificativa. A força do sinal expressa uma característica histórica e não garante segurança.
4. O acompanhamento das posições sinaliza condições de revisão e saída. O usuário decide se executa uma operação na corretora.
5. O piloto permite ativar e desativar boletins na conta Google autorizada. As consultas programadas ocorrem perto de 10h30 e 15h30, no horário de Brasília.

## Arquitetura

| Componente | Responsabilidade |
| --- | --- |
| HTML, CSS e JavaScript | Interface em preto e branco e formulários de movimentação |
| Google Apps Script | Identidade, regras de negócio, análise no servidor e agendamento |
| brapi e Banco Central | Séries de mercado e referência diária do CDI |
| Propriedades por usuário | Histórico de movimentações, preferências e carteiras teóricas |
| Google Sheets | Observações de auditoria e resultados posteriores |
| MailApp | Boletins opcionais para a própria conta |

## Como o modelo é avaliado

O modelo 0.22 usa padrões de preço e casos históricos semelhantes. A análise compara retorno e risco com uma referência de caixa. A lógica de decisão fica no servidor.

Duas carteiras teóricas partem de R$ 10 mil cada e recebem as mesmas leituras programadas. Uma reserva uma fração fixa do caixa para cada entrada. A outra varia o valor conforme a força do sinal. A comparação acompanha retorno, exposição, volatilidade, maior queda desde um pico e diferença para o CDI.

A auditoria registra decisões e motivos no momento da busca. Depois calcula o desempenho em 1, 3, 5, 10, 15 e 30 pregões. Uma rejeição técnica, uma falha de dados e uma compra inviável por falta de saldo são situações distintas. A avaliação por prazo fixo é separada do desempenho das carteiras com regras de saída.

## Validação e limites

- Os testes locais cobrem movimentações, custos, agendamentos, classificação de sinais, separação de contas e atualização dos horizontes de auditoria. A implantação para convidados ainda requer validação com contas Google distintas.
- Preços podem sofrer atraso e ajustes. Duas leituras por dia não capturam toda a trajetória intradiária.
- Resultados históricos têm observações sobrepostas e podem refletir seleção de ativos e períodos. A validação prospectiva está em desenvolvimento.
- O aplicativo não acessa contas bancárias, não transmite ordens e não oferece proteção contínua contra perdas.

## Privacidade e acesso

A demonstração pública usa ativos inventados e um roteiro fixo. Seu código é público e independente do aplicativo privado. No piloto, cada participante usa a própria conta Google e a própria chave de cotações. O acesso depende de convite. Durante a validação, use somente dados fictícios.

Nunca publique chaves, e-mails, extratos ou informações financeiras em issues, comentários ou capturas de tela.

Projeto experimental para estudo de engenharia de software e análise quantitativa. Nenhum resultado constitui promessa de rentabilidade.
