# BS-051 — Acesso à Apuração Assistida de CBS e IBS

Status: pesquisa documental; sem chamada a API, credencial ou consulta de contribuinte

**Data de corte:** 2026-12-23. Este relatório descreve o que as fontes oficiais consultadas documentam; não confirma disponibilidade operacional fora dessas fontes.

## Resumo executivo

CBS e IBS têm documentação e maturidade distintas. A Receita publicou documentação de APIs de CBS e avisou que o ambiente beta fecharia em 14/12/2026 para preparar a operação oficial; a produção restrita de testes permaneceria disponível. O comunicado não comprova que a produção geral já esteja liberada em 23/12/2026. Para IBS, o CGIBS publica o MOC v1.10, com funcionalidades faseadas, exemplos de homologação e itens de produção futura; não foi localizada confirmação de API geral em produção.

| Tema | CBS — Receita Federal | IBS — CGIBS |
|---|---|---|
| Evidência técnica principal | Documentação web atual das APIs CBS; guia assíncrono v1.2, atualizado em 11/12/2026 | MOC da API v1.10, setembro de 2026, primeira versão oficial indicada no histórico |
| Serviços documentados | Consulta de débitos, créditos, pagamentos e recolhimentos como adquirente; emissão de DARF como contribuinte (PCONT) e como adquirente (RAD) | Habilitação, webhook e obtenção de arquivos; etapas seguintes documentam consulta/solicitação/cancelamento e recursos futuros |
| Ambiente | Produção restrita para testes; beta fechado a partir de 14/12 para preparar a produção. Estado atual da produção geral não confirmado pelas fontes consultadas | MOC descreve homologação para a primeira etapa; as colunas de produção mostram implementação futura para funcionalidades/etapas. Sem confirmação de API geral em produção |
| Autorização | Credencial de acesso gerada pelo contribuinte ou procurador digital; OAuth 2.0 Client Credentials e token Bearer na documentação | Acesso ao portal via gov.br, seleção de contribuinte autorizado e geração de Client ID/Client Secret no portal. O procedimento de delegação completo não está detalhado no MOC |
| Limites documentados | Até 4 solicitações/dia por credencial e por API; processamento até 240 min; URL assinada por até 48 h. Há exceções para geração de DARF e consulta de situação | No portal manual: até 2 solicitações/dia para cada contribuinte; até 2 solicitações por competência no mesmo dia; períodos não podem se sobrepor. Não extrapolar às APIs sem regra específica |
| Recomendação | **Seguir com adapter de leitura em modo offline/mock e contrato versionado.** Integração real só após confirmar ambiente atual e obter autorização expressa para piloto. Adiar rotas que geram DARF até revisão de segurança, autorização e escopo operacional | **Começar por importação de arquivo autorizado e mocks.** Não implementar transporte live até o CGIBS confirmar ambiente geral de produção e condições de acesso |

## CBS — documentação da Receita Federal

O comunicado de 11/12/2026 enumera seis serviços: consultar débitos, créditos, pagamentos e recolhimentos como adquirente; emitir DARF para pagamento como contribuinte (PCONT) e para recolhimento como adquirente (RAD). A Receita aponta a documentação técnica em [`docs.receitafederal.gov.br/apuracao-cbs`](https://docs.receitafederal.gov.br/apuracao-cbs/). A [Receita também anunciou o primeiro CNPJ alfanumérico](https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/julho/receita-federal-gera-o-primeiro-cnpj-em-formato-alfanumerico); como a documentação das rotas consultadas descreve raiz numérica, compatibilidade ainda precisa ser confirmada antes de integrar contribuintes com a nova composição.

O aviso operacional publicado também em 11/12 afirma que o ambiente de produção beta fecharia em 14/12 para preparação da entrada em produção; a produção restrita permaneceria disponível para testes. O aviso diz que simulador, recursos de pagamento e APIs continuariam funcionando, mas não confirma em que momento nem sob quais critérios a produção geral estaria aberta a integradores em geral. Portanto, documentação de endpoints de produção não equivale a acesso autorizado ou disponibilidade geral.

As regras comuns das APIs assíncronas (versão 1.2, 11/12/2026) descrevem:

- credenciais válidas vinculadas ao estabelecimento matriz e token OAuth 2.0 Client Credentials;
- raiz do CNPJ com 8 caracteres no path, descrita pela documentação como numérica. A Receita já anunciou emissão de CNPJ alfanumérico; não está confirmado nas fontes consultadas se essas rotas e validações aceitam a nova composição. Tratar como bloqueio de compatibilidade a resolver antes de suportar esses titulares;
- solicitação assíncrona por tíquete, consulta de situação e download posterior por URL assinada;
- webhook HTTPS opcional; a FAQ informa que a chamada de retorno não usa autenticação adicional, assinatura digital, mTLS ou header de origem. A própria documentação recomenda rota dedicada, allowlist oficial de IP, proteção da URL assinada e logs sem tokens/dados pessoais;
- até quatro solicitações por dia por API e credencial, processamento de até 240 minutos e URL de download válida por até 48 horas. Geração de DARF e consulta de situação são exceções ao limite descrito.

A Receita afirma que contribuintes ou procuradores digitais devem gerar credencial pelo serviço correspondente nos portais oficiais. Este relatório não acessou esses portais e não verificou concessão de procuração nem elegibilidade de qualquer empresa.

## IBS — documentação do CGIBS

A página oficial do CGIBS disponibiliza o [MOC API Apuração Assistida IBS v1.10](https://www.cgibs.gov.br/upload/arquivos/202609/23171119-moc-api-apuracao-assistida-ibs-v1-10-23092026.pdf), identificado no próprio histórico como primeira versão oficial, publicada em setembro de 2026.

O MOC descreve arquivos diferenciais e manuais, integração assíncrona, webhook e portal do contribuinte. O portal exige autenticação gov.br e seleção de contribuinte para o qual o usuário tenha autorização. As credenciais Client ID/Client Secret são geradas no portal; gerar um novo par invalida o anterior. O documento não especifica todo o processo de concessão/limitação de poderes de representação, então isso precisa ser confirmado em documentação oficial de autorização antes de qualquer integração.

O quadro de etapas separa serviços especificados de serviços futuros. O documento descreve homologação na primeira etapa e indica implementação futura para a coluna de produção. A existência do piloto IBS para participantes, descrito na [cartilha oficial do CGIBS](https://www.cgibs.gov.br/upload/arquivos/202601/26155056-cartilha-apurac-a-o-do-ibs-vol-2-v1-00-20260105-docx.pdf), não demonstra que a API IBS esteja disponível em produção para qualquer contribuinte. Para solicitações manuais no portal, o MOC indica até duas solicitações por dia para cada contribuinte, até duas solicitações por competência no mesmo dia e proíbe períodos sobrepostos. O documento não autoriza aplicar essas cotas automaticamente a todas as APIs.

O próprio manual registra pendências técnicas, como campos/codificações ainda não definidos em certas partes do retorno. Isso reforça a recomendação de importar arquivos com validação de versão e manter campos desconhecidos sem interpretação automática.

## Cronograma e condição externa

Em 19/12/2026, o CGIBS informou que a Fazenda, a AGU e o Comitê propuseram um acordo ao STF. **Se homologado**, o período de testes seria prorrogado até 01/03/2027; o comunicado também diz que, enquanto não houver homologação, permanece o calendário então vigente de 01/01/2027. A proposta não é tratada aqui como alteração aprovada. Rever este estado antes de planejar produção ou comunicação de datas.

## Recomendação de produto para BrasilStack

1. **Valor aberto imediato:** SDK/contracts locais e mock para os fluxos documentados, mais importador de arquivos IBS com fixtures sintéticas e preservação de versão/proveniência.
2. **CBS:** manter camada de transporte independente e adapter de leitura sem credenciais no repositório. Só testar em produção restrita com autorização expressa, processo de segurança aprovado e credenciais do titular injetadas fora do código.
3. **IBS:** preferir importação autorizada e mock até que fonte oficial confirme produção geral, autorização e especificação corrente.
4. **Rotas de pagamento:** não automatizar emissão/uso de DARF nesta etapa. São operações com efeitos financeiros e exigem autorização, revisão de segurança e escopo próprio.
5. **Possível oferta premium, ainda hipótese:** integração autorizada, homologação e suporte de implantação. Não há preço, SLA ou demanda validada neste relatório.

## Registro das fontes

Hashes SHA-256 calculados em 2026-12-23 sobre os bytes obtidos por `curl -fsSL`. Para páginas HTML dinâmicas, o hash identifica a resposta capturada nessa consulta, não uma versão normativa estável. PDFs oficiais não foram copiados para o repositório.

| Fonte oficial | Versão/data | Jurisdição | SHA-256 consultado | Estado de uso no relatório |
|---|---|---|---|---|
| [RFB — liberação de APIs CBS](https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/dezembro/liberadas-novas-apis-para-apuracao-de-cbs) | Publicado 11/12, atualizado 14/12/2026 | Brasil/federal | `554c9d9cade6acd356b2d6e2a079675968e1d2635066e7a04bb1b4ba85ad1535` | comunicado oficial, não contrato técnico |
| [RFB — fechamento do beta CBS](https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/dezembro/reforma-tributaria-do-consumo-ambiente-beta-da-cbs-sera-fechado-a-partir-de-14-de-dezembro-para-preparar-entrada-em-producao/) | Publicado 11/12/2026 | Brasil/federal | `f9723b1b58562d67deac55780135f840a4d0e094d6b1d535e99184c12aae4208` | comunicado de estado do ambiente; reconsultar antes de integrar |
| [RFB — regras comuns assíncronas CBS](https://docs.receitafederal.gov.br/apuracao-cbs/guiaapiassincrona.html) | v1.2, 11/12/2026 | Brasil/federal | `a16ed7138654f2d8f6560cb3a18de01cf7023d4113640ce7eb0cc348f4be5df9` | documentação técnica dinâmica, reconsultar |
| [RFB — FAQ das APIs CBS](https://docs.receitafederal.gov.br/apuracao-cbs/faq.html) | consultada 23/12/2026 | Brasil/federal | `bc1119f15e487fb81499ff4e063e171e9b3c9c0db93c1df1197c63ac6ce15960` | documentação técnica dinâmica |
| [CGIBS — API IBS](https://www.cgibs.gov.br/apuracao-assistida-do-ibs) | consultada 23/12/2026 | Brasil/federal | `80d889d8c917fbf11705c864c3ceb5818e6ad521e4fac3d74addc1ab3a7a1bf7` | página índice dinâmica |
| [CGIBS — MOC API IBS](https://www.cgibs.gov.br/upload/arquivos/202609/23171119-moc-api-apuracao-assistida-ibs-v1-10-23092026.pdf) | v1.10, setembro/2026 | Brasil/federal | `99613100c1d88e661259a4b2de4f2eeb9e0a2b960c28aaf0b3afec18ff34239c` | manual técnico; produção não confirmada |
| [CGIBS — proposta ao STF](https://www.cgibs.gov.br/mni) | Publicada 19/12/2026 | Brasil/federal | `6cf6781461d79f07e395b20c1ed9b24e3b07f7ebd16fb3042b4ef765af5cd95f` | proposta condicional, não norma vigente |

## Limites desta investigação

Não houve chamada a endpoint, geração de credenciais, consulta de dados reais, teste de ambiente ou prova de autorização. O relatório deve ser revalidado com a documentação oficial imediatamente antes de qualquer implementação de transporte.
