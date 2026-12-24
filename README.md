# Regressão Linear

Regressão linear com TensorFlow dos casos de COVID-19 em Alagoas.

## Dados para o treinamento

O modelo foi construído com dados do dia 25 de Fevereiro de 2020 à 30 de Setembro de 2020. Os dados de predição são do dia 1 até o dia 20 de Outubro de 2020.

### Fonte, atribuição e termos de uso dos dados

Os registros de casos e óbitos da planilha [`src/covid_AL_spreadsheet.xlsx`](src/covid_AL_spreadsheet.xlsx) foram obtidos do [Painel Coronavírus Brasil](https://covid.saude.gov.br/), mantido pelo Ministério da Saúde. O painel atribui os números às Secretarias Estaduais de Saúde; neste repositório foi usado o recorte referente a Alagoas (AL).

Os dados governamentais estão sujeitos aos [Termos de Uso de Dados Abertos do Portal Brasileiro de Dados Abertos](https://www.gov.br/governodigital/pt-br/legislacao/resolucaocginda22432017pdf.pdf), aprovados pela Resolução CGINDA nº 2, de 24 de março de 2017. Esses termos autorizam o uso para qualquer finalidade, na ausência de termos adicionais ou de licença específica, e abrangem uso, reúso, transformação, distribuição, redistribuição, compilação, extração, cópia, difusão, modificação e adaptação. Também se aplica o regime de livre utilização das bases disponibilizadas pelo Poder Executivo federal, estabelecido pelo [art. 4º do Decreto nº 8.777/2016](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2016/decreto/d8777.htm). A fonte deve ser creditada e eventuais condições adicionais indicadas nos metadados oficiais devem ser observadas.

Adaptações realizadas neste repositório: seleção da série estadual de Alagoas; conversão para o formato XLSX; tradução e seleção das colunas de região, estado, data, casos e óbitos novos e acumulados; e inclusão da coluna `validation`, com os casos acumulados observados de 1º a 20 de outubro de 2020 para comparação com as predições. A planilha contém dados de treinamento de 25 de fevereiro a 30 de setembro de 2020.

A licença MIT deste repositório se aplica ao código e **não substitui nem modifica os termos de utilização dos dados de terceiros**. A reutilização ou redistribuição da planilha deve respeitar os termos citados acima e as condições publicadas pela fonte oficial.

## Como executar?

- Clone o repositório
- Instale o tensorflow com o comando: `npm install @tensorflow/tfjs`
- Instale o xlsx com o comando: `npm install xlsx`
- Execute no terminal, dentro da pasta src, o seguinte comando: `node linear_regression.js`

Agora você pode acessar os resultados da predição dos casos do dia 1 até o dia 20 de Outubro de 2020.

## Observações

- Versão do node utilizada: v12.19.0
- [Documentação do TensorFlow.js](https://www.tensorflow.org/js)
