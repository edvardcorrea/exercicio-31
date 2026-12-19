# Diagrama AS-IS — Primeiro passaporte comum no Brasil

Os números correspondem às sete etapas do [Blueprint](C_blueprint_asis.md). As setas contínuas mostram o percurso do pedido. As pontilhadas indicam suporte ou dependência funcional, sem afirmar que existe uma ligação direta entre sistemas. Os nós F1 a F5 são os pontos de falha da [rodada 4](C_grill_transcript.md).

## 1 a 4 • Do formulário à vaga

```mermaid
flowchart TD
    A["1 · Cidadão reúne documentos"] -->|envia formulário| B["2 · Portal da PF gera protocolo e taxa"]
    B -->|cidadão escolhe o meio| C["3 · Pagamento e comprovante"]
    STN["Secretaria do Tesouro Nacional"] -.->|gere| PT["PagTesouro"]
    PT -.->|Pix ou cartão| C
    C -->|consulta na PF| T{"Taxa reconhecida no pedido?"}
    AR["Sistema de Arrecadação da PF"] -.->|verificação| T
    T -->|Sim| G{"4 · Há horário adequado?"}
    T -->|Não, boleto debitado| F1{"F1 · Valor e código de barras conferem?"}
    F1 -->|Sim| R["Buscar por CPF e data de nascimento sem digitar protocolo"]
    R -->|verificar os pedidos encontrados| T
    F1 -->|Não| D["Pagar boleto correto e solicitar devolução do valor equivocado"]
    D -->|conferir novo pagamento| T
    G -->|Não| F2["F2 · Sem vaga"]
    F2 -->|tentar mais tarde ou em outro posto| G
    G -->|Sim| M["Cidadão confirma posto e horário"]
    M -->|comparece na data| P["5 · Atendimento presencial na PF"]
    classDef falha fill:#fff1df,stroke:#a34700,color:#622c00
    class F1,F2 falha
```

A [FAQ da PF][faq] distingue a chave de busca da condição para agendar. Deixar o campo de protocolo vazio ajuda a encontrar o pedido. A taxa ainda precisa estar reconhecida. O desvio F1 detalha somente o boleto debitado. Não se estende a todos os meios de pagamento.

## 5 a 7 • Do posto à entrega ou ao cancelamento

```mermaid
flowchart TD
    P["5 · PF recebe os originais do cidadão"] -->|confere dados| V{"Há divergência cadastral?"}
    BASE["Bases eleitorais e militares"] -.->|consulta quando aplicável| V
    V -->|Não| B{"Coleta eletrônica possível?"}
    V -->|Sim| F3{"F3 · Erro material esclarecido?"}
    F3 -->|Sim, atendimento prossegue| B
    F3 -->|Não, se houver exigência| E["Cidadão apresenta documentação complementar"]
    E -->|nova conferência| V
    B -->|Impossibilidade comprovada| MAN["Coleta manual excepcional e posterior inclusão eletrônica"]
    MAN -->|registro incorporado| PRE["Posto informa previsão de entrega"]
    B -->|Sim, coleta foto e digitais| PRE
    PRE -->|pedido segue para produção| C["Casa da Moeda personaliza a caderneta"]
    C -.->|produção nos bastidores| A["6 · Cidadão consulta andamento na PF"]
    PRE -->|orientação de consulta| A
    A -->|lê situação| L{"Liberado para retirada?"}
    L -->|Ainda não| A
    L -->|Sim| R{"7 · Titular comparece a tempo ao mesmo posto?"}
    R -->|Sim| K{"PF consegue conferir a biometria?"}
    K -->|Sim, identidade confirmada| OK(["Passaporte entregue ao titular"])
    K -->|Falha do sistema| F4["F4 · Titular assina recibo e posto arquiva"]
    F4 -->|entrega excepcional| OK
    R -->|Sem retirada no prazo| F5(["F5 · Cancelamento e perda da taxa"])
    S["SINPA"] -.->|cancela automaticamente| F5
    classDef falha fill:#fff1df,stroke:#a34700,color:#622c00
    class F3,F4,F5 falha
    style OK fill:#ddf6eb,stroke:#156548,color:#103f32
```

**O relógio começa no atendimento presencial.** Os [90 dias corridos][ret] não recomeçam na liberação. O desvio F4 representa a hipótese do [art. 53 da IN 173/2020][in] em que o sistema impede a conferência. O recibo não substitui a apuração de uma dúvida sobre identidade.

[guia]: https://www.gov.br/pt-br/servicos/obter-passaporte-comum-para-brasileiro
[in]: https://www.gov.br/pf/pt-br/assuntos/passaporte/legislacao/in_173_de_2020.pdf
[faq]: https://www.gov.br/pf/pt-br/assuntos/passaporte/ajuda/duvidas_/agendamento/agendamento-nao-consigo-agendar
[dec]: https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2006/decreto/d5978.htm
[cmb]: https://www.casadamoeda.gov.br/portal/acesso-a-informacao/perguntas-frequentes/passaporte.html
[ret]: https://www.gov.br/pf/pt-br/assuntos/passaporte/ajuda/duvidas_/entrega/entrega-prazos-e-acompanhamento
[stn]: https://www.gov.br/tesouronacional/pt-br/gru-e-pag-tesouro/pagtesouro/sobre-o-pagtesouro
[ag]: https://www.gov.br/pf/pt-br/assuntos/passaporte/documentacao/formulario/pagar-taxa/agendamento/agendar
[leg]: https://www.gov.br/pf/pt-br/assuntos/passaporte/legislacao
