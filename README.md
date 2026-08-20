Resposta do Laboratório: A Wiki Perdida dos Arquivos Corporativos

1. Proposta de solução

A solução será construída utilizando exclusivamente serviços da AWS para transformar os documentos brutos da pasta `ram/` em uma Wiki Corporativa Inteligente, pesquisável, segura e escalável.

Os arquivos originais não serão alterados. Eles serão utilizados como fonte para um fluxo de ingestão e processamento dentro da AWS.

A arquitetura proposta utiliza:

Amazon S3 para armazenamento dos documentos;
AWS Lambda para orquestração e processamento;
Amazon Textract para extração de texto dos documentos;
Amazon OpenSearch Service para indexação e pesquisa;
Amazon Bedrock para recursos de inteligência artificial;
AWS IAM para controle de acesso;
AWS KMS para criptografia;
AWS CloudTrail para rastreabilidade e auditoria.

2. Armazenamento dos documentos

Os documentos da pasta `ram/` serão armazenados no Amazon S3.

Os arquivos originais serão mantidos sem alterações, garantindo que exista uma fonte original preservada para auditoria e reprocessamento.

O bucket deverá utilizar bloqueio de acesso público e criptografia.

A organização lógica poderá utilizar prefixos separados para os documentos originais e os resultados processados, sem modificar os arquivos existentes em `ram/`.

O Amazon S3 foi escolhido por ser um serviço de armazenamento altamente durável, escalável e integrado aos demais serviços da AWS.

3. Extração do conteúdo

Quando um documento estiver disponível para processamento, o fluxo poderá ser iniciado por um evento do Amazon S3.

O AWS Lambda será responsável por iniciar o processamento e encaminhar o documento para o Amazon Textract.

O Amazon Textract será utilizado para extrair textos e informações presentes nos documentos, inclusive documentos que contenham conteúdo digitalizado.

O resultado da extração será disponibilizado para a etapa de processamento e indexação.

O uso do Textract evita a necessidade de ferramentas externas de OCR e mantém toda a solução dentro do ecossistema AWS.

4. Processamento e indexação

Após a extração do conteúdo pelo Amazon Textract, o AWS Lambda poderá tratar o resultado, organizar o texto e preparar os dados para pesquisa.

Os documentos processados serão indexados no Amazon OpenSearch Service.

A indexação permitirá pesquisar rapidamente informações presentes nos documentos, tornando o conteúdo da Wiki pesquisável.

O OpenSearch foi escolhido porque fornece recursos de pesquisa e indexação escaláveis e pode ser integrado aos demais serviços da AWS.

5. Inteligência artificial

O Amazon Bedrock será utilizado para adicionar recursos de inteligência artificial à Wiki.

Quando um usuário realizar uma pergunta em linguagem natural, a aplicação poderá pesquisar primeiro o conteúdo relevante no Amazon OpenSearch Service.

Os resultados encontrados serão utilizados como contexto para o modelo disponibilizado pelo Amazon Bedrock.

O modelo poderá então gerar uma resposta baseada nos documentos corporativos recuperados.

Esse fluxo evita que a resposta dependa apenas do conhecimento geral do modelo e permite que as respostas sejam fundamentadas no conteúdo da própria Wiki.

A solução também poderá apresentar os documentos utilizados como fonte da resposta, aumentando a transparência e a rastreabilidade.

6. Fluxo de dados

O fluxo completo da solução será:

1. Os documentos existentes na pasta `ram/` são disponibilizados no Amazon S3.
2. Os arquivos originais permanecem preservados e não são alterados.
3. Um evento do Amazon S3 pode iniciar o processamento.
4. O AWS Lambda recebe o evento e inicia o fluxo.
5. O Lambda encaminha o documento para o Amazon Textract.
6. O Textract extrai o conteúdo textual do documento.
7. O Lambda processa e organiza o resultado da extração.
8. O conteúdo processado é enviado ao Amazon OpenSearch Service.
9. O OpenSearch indexa o conteúdo para permitir pesquisas rápidas.
10. O usuário acessa a Wiki e realiza uma pesquisa ou pergunta.
11. A aplicação consulta o OpenSearch para recuperar informações relevantes.
12. O conteúdo recuperado é enviado como contexto para o Amazon Bedrock.
13. O Bedrock gera uma resposta baseada nas informações recuperadas.
14. A Wiki apresenta a resposta e as fontes utilizadas.

Fluxo resumido:

`S3 → Lambda → Textract → Lambda → OpenSearch → Bedrock → Wiki`

---

7. Segurança

A segurança será implementada utilizando os próprios mecanismos da AWS.

O AWS IAM será utilizado para controlar as permissões dos usuários e serviços. Cada componente deverá possuir somente as permissões necessárias para executar sua função, seguindo o princípio do menor privilégio.

O bucket do Amazon S3 deverá permanecer com acesso público bloqueado.

Os dados armazenados poderão utilizar criptografia por meio do AWS KMS, protegendo os documentos e informações processadas.

As credenciais e permissões não deverão ser armazenadas diretamente no código da aplicação.

O acesso aos serviços deverá ser realizado por meio de roles e políticas do IAM.

O AWS CloudTrail será utilizado para registrar chamadas de API e atividades realizadas no ambiente AWS, permitindo auditoria e investigação de eventos.

8. Rastreabilidade

A rastreabilidade será garantida mantendo os documentos originais no Amazon S3 e registrando as operações realizadas nos serviços AWS.

O AWS CloudTrail permitirá acompanhar operações realizadas nos recursos.

Os documentos processados poderão manter referências ao arquivo de origem, permitindo identificar de qual documento uma determinada informação foi extraída.

Nas respostas geradas pelo Amazon Bedrock, a aplicação deverá apresentar os documentos ou trechos utilizados como contexto sempre que possível.

Isso permite que os usuários verifiquem a origem das informações apresentadas pela Wiki.

9. Custo

A arquitetura utiliza serviços gerenciados da AWS e pode ser dimensionada conforme a quantidade de documentos e consultas.

O Amazon S3 permite armazenar os documentos sem necessidade de manter servidores próprios.

O AWS Lambda utiliza um modelo baseado na execução das funções, evitando manter infraestrutura computacional permanentemente ativa para tarefas eventuais.

O processamento poderá ser acionado somente quando novos documentos forem adicionados ou quando houver necessidade de atualização.

Também é importante monitorar o consumo do Amazon Textract, Amazon OpenSearch Service e Amazon Bedrock, pois esses serviços podem representar parcelas relevantes do custo conforme o volume de documentos e consultas.

O uso de monitoramento e limites de consumo permite manter o custo sob controle.

10. Escalabilidade

A solução é escalável porque utiliza serviços gerenciados da AWS.

O Amazon S3 pode armazenar grandes volumes de documentos sem necessidade de provisionar armazenamento manualmente.

O AWS Lambda permite processar novos documentos conforme a demanda.

O Amazon Textract pode ser utilizado para processar documentos em escala.

O Amazon OpenSearch Service pode ser dimensionado conforme o volume de dados e pesquisas.

O Amazon Bedrock permite adicionar recursos de inteligência artificial sem necessidade de administrar servidores de modelos.

Dessa forma, a arquitetura pode crescer conforme aumentam a quantidade de documentos e o número de usuários da Wiki.

11. Conclusão

A solução proposta transforma os documentos brutos da pasta `ram/` em uma Wiki Corporativa Inteligente utilizando exclusivamente serviços da AWS.

O Amazon S3 preserva os documentos originais, o Amazon Textract realiza a extração do conteúdo, o AWS Lambda coordena o processamento, o Amazon OpenSearch Service permite pesquisar as informações e o Amazon Bedrock adiciona recursos de inteligência artificial para responder perguntas em linguagem natural.

O AWS IAM, AWS KMS e AWS CloudTrail fornecem mecanismos de segurança, controle de acesso, criptografia e auditoria.

A arquitetura também foi planejada considerando custo, rastreabilidade e escalabilidade, permitindo que a solução cresça conforme o volume de documentos e usuários, sem necessidade de ferramentas externas.
