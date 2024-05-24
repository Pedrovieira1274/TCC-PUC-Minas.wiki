*** Fluxo completo do processo ETL. Para melhor visualização, as informações estão apresentadas as etapas de cada fluxo.**

![Imagem 03 - Fluxo completo do processo ETL](https://github.com/Pedrovieira1274/TCC-PUC-Minas/assets/170687062/766da54e-0143-4eb0-b796-01674f175b96)

*** Fluxo da consolidação do histórico de CAT de Janeiro de 2019 a Dezembro de 2020. Em seguida foi realizado a limpeza dos dados para excluir as linhas com dados nulos e com espaços desnecessários à direita do texto dos registros. Na mesma imagem contempla o segundo fluxo, sendo dentro do primeiro fluxo, foi realizado a inclusão da Tabela 14 do eSocial para se obter o texto completo do agente causador.**

![Imagem 04 - Fluxo ELT de importe de dados de CAT e Agente Causador (Tabela 14 eSocial)](https://github.com/Pedrovieira1274/TCC-PUC-Minas/assets/170687062/862f5920-f3ae-4fab-8295-301fe1973a4d)

*** Fluxo para inclusão de uma base contendo a descrição do tipo de atividade econômica atrelado ao número do CNAE. Para assim, poder adicionar a base final a nomenclatura do CNAE.**

![Imagem 05 - Fluxo ETL de importe de dados de CNAE vs Atividade](https://github.com/Pedrovieira1274/TCC-PUC-Minas/assets/170687062/e691b194-999c-441c-bf6a-b0f25bca9389)

*** Fluxo da junção do primeiro, segundo e do terceiro fluxo.**

![Imagem 06 - Fluxo ETL de junção do primeiro, segundo e do terceiro fluxo](https://github.com/Pedrovieira1274/TCC-PUC-Minas/assets/170687062/5a433184-d7a4-4009-9a5a-05915287cf0c)

*** Fluxo para unificar as informações do quarto fluxo e acrescentou-se o tipo do Número do CID10 atrelado a nomenclatura da categoria do CID informado no histórico de CAT’s.**

![Imagem 07 - Fluxo ETL de unificação dos dados e geração final da base tratada](https://github.com/Pedrovieira1274/TCC-PUC-Minas/assets/170687062/42fbd382-cec5-4a30-9939-d50d01aa8b15)
