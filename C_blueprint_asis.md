# Service Blueprint AS-IS — Primeiro passaporte comum no Brasil

**Onde o pedido pode parar mesmo depois do débito?** O comprovante financeiro, a taxa reconhecida no pedido e a reserva de um horário são três evidências distintas. Um boleto correto pode estar associado a outro protocolo. Uma taxa reconhecida também pode coincidir com a falta de vagas. Cada caso exige um caminho diferente.

O recorte acompanha um brasileiro adulto no portal e no posto da Polícia Federal (PF). Base documental de 19/12/2026, sem observação presencial. A [entrevista](C_grill_transcript.md) define o recorte e a [pesquisa final](B_relatorio_assistente_v3.md) fundamenta a operação. O [diagrama](D_diagrama_asis.md) mostra os retornos.

## Como ler as cinco camadas

Leia as colunas em ordem. A **linha de interação** separa a ação do cidadão da resposta do serviço. A **linha de visibilidade** distingue a resposta observável do trabalho interno. A **linha de interação interna** separa a operação de cada pedido dos sistemas, bases e instituições que a sustentam. As duas tabelas formam um único percurso de sete etapas.

### Do preparo à marcação

| Camada | 1. Conferir documentos | 2. Solicitar | 3. Pagar e verificar | 4. Agendar |
|---|---|---|---|---|
| **Evidências físicas e digitais** | Lista de requisitos e originais | Formulário, protocolo e taxa | Comprovante e resultado da consulta | Horários, posto e data da marcação ou mensagem de indisponibilidade |
| **Ações do cidadão** | Verifica os requisitos e reúne documentos | Preenche e envia os dados | Paga e identifica o pedido com taxa reconhecida | Escolhe posto e horário considerando a necessidade de voltar |
| *Linha de interação* | — | — | — | — |
| **Frontstage • visível** | Portal da PF apresenta orientações | Portal recebe os dados e exibe o protocolo | Canal financeiro confirma a operação e a PF mostra a situação da taxa | Agenda apresenta opções ou informa falta de horário |
| *Linha de visibilidade* | — | — | — | — |
| **Backstage • invisível** | Ainda não há solicitação individual | Registro do pedido para consulta posterior¹ | Verificação da taxa vinculada ao pedido¹ | Verificação de marcação anterior e registro do horário escolhido¹ |
| *Linha de interação interna* | — | — | — | — |
| **Processos de suporte** | Regras documentais da PF | Infraestrutura do formulário eletrônico | PagTesouro, gerido pela Secretaria do Tesouro Nacional, no Pix e no cartão. Boleto em via própria. Sistema de Arrecadação da PF na conferência | Infraestrutura da agenda da PF |
| **⚠ Fail points** | — | — | **F1** • Boleto debitado, taxa não confirmada | **F2** • Nenhum horário disponível |

### Do posto ao encerramento

| Camada | 5. Comparecer ao posto | 6. Acompanhar | 7. Retirar ou perder o prazo |
|---|---|---|---|
| **Evidências físicas e digitais** | Originais, fotografia, recibo, informativo ou mensagem de previsão | Estado da solicitação na consulta | Caderneta, recibo excepcional ou resultado de cancelamento |
| **Ações do cidadão** | Apresenta originais e fornece biometria | Consulta o andamento e verifica a liberação | Volta pessoalmente ao mesmo posto ou deixa transcorrer o prazo |
| *Linha de interação* | — | — | — |
| **Frontstage • visível** | Atendente confere documentos com o titular, coleta foto e digitais e informa previsão | Portal da PF apresenta a situação do pedido | Posto realiza conferência biométrica e entrega a caderneta. A consulta permite verificar cancelamento |
| *Linha de visibilidade* | — | — | — |
| **Backstage • invisível** | Consulta automática de regularidade quando aplicável e tratamento das divergências | Casa da Moeda fabrica e personaliza a caderneta | Processamento da conferência ou cancelamento automático por decurso de prazo |
| *Linha de interação interna* | — | — | — |
| **Processos de suporte** | Bases eleitorais e militares e equipamentos de coleta | Infraestrutura produtiva da Casa da Moeda e serviço de consulta da PF | Equipamentos de conferência e Sistema Nacional de Passaportes (SINPA) para cancelamento |
| **⚠ Fail points** | **F3** • Divergência cadastral | — | **F4** • Falha de sistema na conferência biométrica. **F5** • Falta de retirada em 90 dias |

¹ Inferência funcional a partir do que o portal permite consultar. As fontes não identificam a arquitetura da integração nem o responsável técnico por eventual atraso. A resposta de uma tela é visível mesmo quando a operação que a gerou ocorre nos bastidores.

## Cinco pontos de falha e suas consequências

| Ponto | Caminho documentado | Evidência |
|---|---|---|
| **F1** | Comparar valor e código de barras. Se coincidem, pesquisar por CPF e data de nascimento sem informar o protocolo e identificar o pedido pago. Se divergem, pagar o boleto correto e solicitar devolução do valor equivocado. Esse segundo caminho só vale para divergência confirmada. | [FAQ da PF][faq] e [consulta da taxa][ag] |
| **F2** | Consultar outra unidade ou repetir a busca em outro momento. A mudança de posto também muda o local de retirada. | [FAQ][faq] e [guia, etapa 3][guia] |
| **F3** | Erro material identificável pode permitir continuidade. Se a dúvida sobre os dados ou a identidade persistir, a PF pode exigir prova complementar antes de prosseguir. | [IN 173/2020, arts. 43 e 44][in] |
| **F4** | Se o sistema impedir a conferência, o art. 53 prevê entrega mediante recibo assinado e arquivado. A regra também contempla ausência justificada de coleta. Não presume liberação diante de dúvida de identidade. | [IN, arts. 52 e 53][in] |
| **F5** | Sem retirada em 90 dias corridos contados do atendimento, o SINPA cancela o documento e o titular perde a taxa. É um desfecho, sem retorno automático à agenda. | [PF][ret], [regulamento, art. 29][dec] e [IN, art. 51, III][in] |

**Previsão e liberação.** A etapa 4 do [guia][guia] informa em geral seis a dez dias úteis. O art. 52 da [IN consultada][in] indica até seis dias úteis e admite exceções delimitadas. Sem ato específico do posto, a referência para voltar é o estado de disponibilidade. A previsão sozinha não prova que o passaporte chegou.

**Rastreabilidade.** A rodada 1 fixou as sete etapas. As rodadas 2 e 3 separaram a consulta visível, o processamento e o suporte, incluindo o [PagTesouro][stn] e a [Casa da Moeda][cmb]. A rodada 4 selecionou F1 a F5, a 5 definiu os dois caminhos do boleto e a 6 distinguiu entrega e cancelamento. Não se atribuem frequências às falhas.

[guia]: https://www.gov.br/pt-br/servicos/obter-passaporte-comum-para-brasileiro
[in]: https://www.gov.br/pf/pt-br/assuntos/passaporte/legislacao/in_173_de_2020.pdf
[faq]: https://www.gov.br/pf/pt-br/assuntos/passaporte/ajuda/duvidas_/agendamento/agendamento-nao-consigo-agendar
[dec]: https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2006/decreto/d5978.htm
[cmb]: https://www.casadamoeda.gov.br/portal/acesso-a-informacao/perguntas-frequentes/passaporte.html
[ret]: https://www.gov.br/pf/pt-br/assuntos/passaporte/ajuda/duvidas_/entrega/entrega-prazos-e-acompanhamento
[stn]: https://www.gov.br/tesouronacional/pt-br/gru-e-pag-tesouro/pagtesouro/sobre-o-pagtesouro
[ag]: https://www.gov.br/pf/pt-br/assuntos/passaporte/documentacao/formulario/pagar-taxa/agendamento/agendar
[leg]: https://www.gov.br/pf/pt-br/assuntos/passaporte/legislacao

### Nota sobre a coleta no posto

Na etapa 5, o art. 47, § 3º, da [IN][in] permite excepcionalmente coleta manual diante de impossibilidade comprovada de coleta eletrônica. O titular pode precisar fornecer foto. A inclusão eletrônica posterior ocorre abaixo da linha de visibilidade. Esse desvio documentado na revisão complementa a coleta e não se confunde com F4, que ocorre na entrega. Mantêm-se as cinco prioridades da rodada 4.
