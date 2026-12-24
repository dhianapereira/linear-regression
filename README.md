# Regressão Linear

Regressão linear com TensorFlow dos casos de COVID-19 em Alagoas.

## Dados para o treinamento

O modelo foi construído com dados do dia 25 de Fevereiro de 2020 à 30 de Setembro de 2020. Os dados de predição são do dia 1 até o dia 20 de Outubro de 2020.

### Fonte dos dados

Os dados de casos e óbitos por COVID-19 foram obtidos do [Painel Coronavírus Brasil](https://covid.saude.gov.br/), mantido pelo Ministério da Saúde, com informações fornecidas pelas Secretarias Estaduais de Saúde.

Os dados foram filtrados para o estado de Alagoas e adaptados para o formato utilizado neste projeto.

A reutilização dos dados está sujeita aos termos de uso da fonte original. A licença MIT deste repositório se aplica apenas ao código desenvolvido para o projeto.

## Como executar?

- Clone o repositório
- Instale o tensorflow com o comando: `npm install @tensorflow/tfjs`
- Instale o xlsx com o comando: `npm install xlsx`
- Execute no terminal, dentro da pasta src, o seguinte comando: `node linear_regression.js`

Agora você pode acessar os resultados da predição dos casos do dia 1 até o dia 20 de Outubro de 2020.

## Observações

- Versão do node utilizada: v12.19.0
- [Documentação do TensorFlow.js](https://www.tensorflow.org/js)
