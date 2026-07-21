# Escopo de Tabelas para Muro de Integracoes

## Objetivo

Definir uma arquitetura de tabelas no padrao Protheus para suportar um muro de integracoes com filas, bronze/prata e separacao entre cadastro, processamento e saida.

- uma tabela de **inbound** para receber, registrar e controlar mensagens de entrada
- uma tabela de **outbound** para preparar, registrar e controlar mensagens de saida
- tabelas auxiliares para fila, pre-processamento, tratamento e mapeamento

O objetivo e centralizar o ciclo de vida da mensagem, permitindo rastreio, reprocessamento e auditoria.

## Premissas

- Estrutura em padrao Protheus, com campos de controle e auditoria
- Registro por mensagem/evento, nao por lote
- Cada mensagem deve ter identificador unico
- O payload original deve ser armazenado para auditoria e reprocessamento
- O processamento deve permitir status, tentativas e erro de integracao
- Os aliases devem seguir o padrao `ZX*`
- O nome da tabela/alias e dos campos deve respeitar o limite de 10 caracteres totais

## Regra de Nomeacao

- Alias sempre com 3 caracteres: `ZXA`, `ZXB`, `ZXC`, `ZXD`, `ZXH`, `ZXE`, `ZXF`, `ZXG`, `ZXM`, `ZXN`
- Campo com prefixo do alias + sufixo curto
- Exemplo: `ZXA_STATUS`, `ZXB_TENTAT`, `ZXM_DEPARA`
- Sufixo precisa ser curto o suficiente para manter o total em ate 10 caracteres

## Arquitetura Proposta

### Camadas

| Camada | Alias | Papel |
| --- | --- | --- |
| Fila tecnica | `ZXC` | Controla consumo, lock, prioridade e status tecnico da fila |
| Bronze | `ZXA` | Armazena o dado bruto inbound, sem perda do payload original |
| Pre-processamento | `ZXD` | Normaliza, valida e prepara os dados para tratamento |
| Prata | `ZXH` | Guarda os dados tratados, limpos e prontos para negocio |
| Outbound | `ZXB` | Controla a saida para o middleware ou sistema externo |
| Cadastros auxiliares | `ZXN` | Parametros, domínios e tabelas de apoio da integracao |
| Cadastro de integracoes | `ZXE` | Define cada integracao disponivel no ecossistema |
| Cadastro de processos | `ZXF` | Define rotinas, eventos e execucoes de processamento |
| Cadastro de assinante | `ZXG` | Define o consumidor/destino responsavel pelo fluxo |
| Mapeamento de campos | `ZXM` | Regra de de/para entre origem, tratamento e destino |

## Desenho Das Tabelas

```mermaid
flowchart LR
  MW[Middleware] --> ZXC[ZXC - Fila tecnica]
  ZXC --> ZXA[ZXA - Inbound / Bronze]
  ZXA --> ZXD[ZXD - Pre-processamento]
  ZXD --> ZXH[ZXH - Dados tratados / Prata]
  ZXH --> ZXB[ZXB - Outbound]
  ZXE[ZXE - Integracoes] --> ZXM[ZXM - Mapeamento de campos]
  ZXF[ZXF - Processos] --> ZXD
  ZXG[ZXG - Assinante] --> ZXB
  ZXN[ZXN - Auxiliares] --> ZXE
  ZXN --> ZXF
  ZXN --> ZXG
  ZXN --> ZXM
```

### Leitura do desenho

- `ZXC` controla a entrada na fila
- `ZXA` guarda o payload bruto
- `ZXD` valida e normaliza
- `ZXH` guarda a visao tratada
- `ZXB` envia de volta ao middleware ou a outro destino
- `ZXE`, `ZXF`, `ZXG`, `ZXM` e `ZXN` sustentam a parametrizacao da arquitetura

## Tabela 1: Inbound

### Finalidade

Armazenar mensagens recebidas de sistemas externos antes ou durante o processamento interno.

### Nome sugerido

- `ZXA` para inbound

### Uso

- captura de payload recebido
- fila de processamento inbound
- controle de integracao pendente, processada ou com erro
- representa a camada bronze da entrada

### Campos sugeridos

| Campo | Tipo | Tamanho | Obrigatorio | Descricao |
| --- | --- | --- | --- | --- |
| `ZXA_FILIAL` | C | 2 | Sim | Filial de controle |
| `ZXA_IDMSG` | C | 40 | Sim | Identificador unico da mensagem |
| `ZXA_ORIGEM` | C | 30 | Sim | Sistema ou canal de origem |
| `ZXA_ENTID` | C | 20 | Sim | Entidade de negocio relacionada |
| `ZXA_CHAVE` | C | 50 | Nao | Chave de negocio externa |
| `ZXA_STATUS` | C | 3 | Sim | Status da mensagem (`PEN`, `PRC`, `ERR`, `IGN`) |
| `ZXA_TPMSG` | C | 30 | Sim | Tipo da mensagem/evento |
| `ZXA_PAYLOD` | M | Variavel | Sim | Conteudo recebido |
| `ZXA_ERRO` | M | Variavel | Nao | Detalhe de erro de processamento |
| `ZXA_TENTAT` | N | 3 | Sim | Quantidade de tentativas |
| `ZXA_DTREC` | D | 8 | Sim | Data de recebimento |
| `ZXA_HRREC` | C | 6 | Sim | Hora de recebimento |
| `ZXA_DTPRC` | D | 8 | Nao | Data de processamento |
| `ZXA_HRPRC` | C | 6 | Nao | Hora de processamento |
| `ZXA_USER` | C | 20 | Nao | Usuario responsavel pela operacao |
| `ZXA_REVISA` | C | 8 | Nao | Controle tecnico de revisao/versao |

### Regras de negocio

- nao permitir duplicidade de `ZXA_IDMSG`
- status inicia como `PEN`
- ao finalizar com sucesso, status vira `PRC`
- ao falhar, status vira `ERR`
- permitir reprocessamento controlado aumentando `ZXA_TENTAT`
- manter sempre o payload bruto original

## Tabela 2: Fila Tecnica

### Finalidade

Controlar o consumo da integracao, evitando concorrencia indevida e permitindo ordenacao e retentativa.

### Nome sugerido

- `ZXC`

### Uso

- lock de processamento
- prioridade de consumo
- fila de eventos pendentes
- controle de reprocessamento automatico

### Campos sugeridos

| Campo | Tipo | Tamanho | Obrigatorio | Descricao |
| --- | --- | --- | --- | --- |
| `ZXC_FILIAL` | C | 2 | Sim | Filial de controle |
| `ZXC_IDMSG` | C | 40 | Sim | Identificador unico da fila |
| `ZXC_ORIGEM` | C | 30 | Sim | Origem da chamada |
| `ZXC_STATUS` | C | 3 | Sim | Status da fila (`PEN`, `LCK`, `PRC`, `ERR`) |
| `ZXC_PRIOR` | N | 3 | Nao | Prioridade de execucao |
| `ZXC_TENTAT` | N | 3 | Sim | Tentativas de processamento |
| `ZXC_DTINC` | D | 8 | Sim | Data de inclusao |
| `ZXC_HRINC` | C | 6 | Sim | Hora de inclusao |
| `ZXC_DTPRC` | D | 8 | Nao | Data de processamento |
| `ZXC_HRPRC` | C | 6 | Nao | Hora de processamento |
| `ZXC_ERRO` | M | Variavel | Nao | Erro tecnico |

### Regras de negocio

- um item por execucao pendente
- status `LCK` durante processamento
- retorno para `PEN` em caso de retentativa

## Tabela 3: Pre-processamento

### Finalidade

Guardar o resultado da validacao e normalizacao antes de gravar na camada prata.

### Nome sugerido

- `ZXD`

### Uso

- validacao de layout
- transformacao de dados
- limpeza de campos obrigatorios
- aplicacao de regras tecnicas

### Campos sugeridos

| Campo | Tipo | Tamanho | Obrigatorio | Descricao |
| --- | --- | --- | --- | --- |
| `ZXD_FILIAL` | C | 2 | Sim | Filial de controle |
| `ZXD_IDMSG` | C | 40 | Sim | Identificador unico da origem |
| `ZXD_STATUS` | C | 3 | Sim | Status (`OK`, `ERR`, `WIP`) |
| `ZXD_MSGRAW` | M | Variavel | Sim | Conteudo de entrada |
| `ZXD_MSGNOR` | M | Variavel | Nao | Conteudo normalizado |
| `ZXD_ERRO` | M | Variavel | Nao | Erro de validacao |
| `ZXD_DTVAL` | D | 8 | Sim | Data da validacao |
| `ZXD_HRVAL` | C | 6 | Sim | Hora da validacao |

### Regras de negocio

- rejeitar mensagem invalida sem perder rastreio
- permitir reprocessamento apos correcao

## Tabela 4: Dados Tratados

### Finalidade

Armazenar a versao limpa e definitiva dos dados antes do uso funcional.

### Nome sugerido

- `ZXH`

### Uso

- camada prata
- base para regra de negocio
- consumo por rotinas internas

### Campos sugeridos

| Campo | Tipo | Tamanho | Obrigatorio | Descricao |
| --- | --- | --- | --- | --- |
| `ZXH_FILIAL` | C | 2 | Sim | Filial de controle |
| `ZXH_IDMSG` | C | 40 | Sim | Identificador unico |
| `ZXH_STATUS` | C | 3 | Sim | Status da carga |
| `ZXH_ORIGEM` | C | 30 | Sim | Origem do dado |
| `ZXH_ENTID` | C | 20 | Sim | Entidade de negocio |
| `ZXH_CHAVE` | C | 50 | Nao | Chave de negocio |
| `ZXH_DADOS` | M | Variavel | Sim | Conteudo tratado |
| `ZXH_DTALT` | D | 8 | Sim | Data de atualizacao |
| `ZXH_HRALT` | C | 6 | Sim | Hora de atualizacao |

### Regras de negocio

- somente dados aprovados chegam aqui
- deve ser possivel rastrear a origem no bronze e no pre-processamento

## Tabela 5: Outbound

### Finalidade

Armazenar mensagens geradas internamente para posterior envio a sistemas externos.

### Nome sugerido

- `ZXB` para outbound

### Uso

- fila de envio outbound
- controle de mensagens prontas para transmissao
- rastreio de envio, falha e reenvio
- representa a camada de saida para o middleware

### Campos sugeridos

| Campo | Tipo | Tamanho | Obrigatorio | Descricao |
| --- | --- | --- | --- | --- |
| `ZXB_FILIAL` | C | 2 | Sim | Filial de controle |
| `ZXB_IDMSG` | C | 40 | Sim | Identificador unico da mensagem |
| `ZXB_DESTNO` | C | 30 | Sim | Sistema ou canal de destino |
| `ZXB_ENTID` | C | 20 | Sim | Entidade de negocio relacionada |
| `ZXB_CHAVE` | C | 50 | Nao | Chave de negocio interna |
| `ZXB_STATUS` | C | 3 | Sim | Status da mensagem (`GER`, `AGE`, `ENV`, `ERR`, `CAN`) |
| `ZXB_TPMSG` | C | 30 | Sim | Tipo da mensagem/evento |
| `ZXB_PAYLOD` | M | Variavel | Sim | Conteudo a ser enviado |
| `ZXB_RESPO` | M | Variavel | Nao | Retorno do sistema de destino |
| `ZXB_ERRO` | M | Variavel | Nao | Detalhe de erro de envio |
| `ZXB_TENTAT` | N | 3 | Sim | Quantidade de tentativas |
| `ZXB_DTGER` | D | 8 | Sim | Data de geracao |
| `ZXB_HRGER` | C | 6 | Sim | Hora de geracao |
| `ZXB_DTENV` | D | 8 | Nao | Data de envio |
| `ZXB_HRENV` | C | 6 | Nao | Hora de envio |
| `ZXB_USER` | C | 20 | Nao | Usuario responsavel pela operacao |
| `ZXB_REVISA` | C | 8 | Nao | Controle tecnico de revisao/versao |

### Regras de negocio

- nao permitir duplicidade de `ZXB_IDMSG`
- status inicia como `GER` ou `AGE`
- ao concluir o envio, status vira `ENV`
- ao falhar, status vira `ERR`
- permitir reenvio manual ou automatico com controle de tentativas

## Tabelas de Apoio

### ZXE - Cadastro de Integracoes

Define cada integracao disponivel, tipo, origem, destino, ativo/inativo e parametros principais.

#### Campos sugeridos

| Campo | Tipo | Tamanho | Obrigatorio | Descricao |
| --- | --- | --- | --- | --- |
| `ZXE_FILIAL` | C | 2 | Sim | Filial de controle |
| `ZXE_IDINT` | C | 40 | Sim | Identificador da integracao |
| `ZXE_DESC` | C | 60 | Sim | Descricao da integracao |
| `ZXE_ORIGEM` | C | 30 | Sim | Sistema de origem |
| `ZXE_DESTNO` | C | 30 | Sim | Sistema de destino |
| `ZXE_TPMSG` | C | 30 | Sim | Tipo de mensagem |
| `ZXE_ATIVO` | C | 1 | Sim | Indicador de ativo/inativo |
| `ZXE_DTALT` | D | 8 | Sim | Data de atualizacao |
| `ZXE_HRALT` | C | 6 | Sim | Hora de atualizacao |
| `ZXE_USER` | C | 20 | Nao | Usuario responsavel |

### ZXF - Cadastro de Processos

Define processos, eventos, ordem de execucao e vinculo com rotinas de pre e pos-processamento.

#### Campos sugeridos

| Campo | Tipo | Tamanho | Obrigatorio | Descricao |
| --- | --- | --- | --- | --- |
| `ZXF_FILIAL` | C | 2 | Sim | Filial de controle |
| `ZXF_IDPROC` | C | 40 | Sim | Identificador do processo |
| `ZXF_DESC` | C | 60 | Sim | Descricao do processo |
| `ZXF_EVENT` | C | 30 | Sim | Evento disparador |
| `ZXF_ORDEM` | N | 3 | Sim | Ordem de execucao |
| `ZXF_ATIVO` | C | 1 | Sim | Indicador de ativo/inativo |
| `ZXF_PREPRC` | C | 40 | Nao | Rotina de pre-processamento |
| `ZXF_POSPRC` | C | 40 | Nao | Rotina de pos-processamento |
| `ZXF_DTALT` | D | 8 | Sim | Data de atualizacao |
| `ZXF_HRALT` | C | 6 | Sim | Hora de atualizacao |

### ZXG - Cadastro de Assinante

Define quem consome ou recebe a integracao, com dados de endpoint, ambiente e credenciais logicas.

#### Campos sugeridos

| Campo | Tipo | Tamanho | Obrigatorio | Descricao |
| --- | --- | --- | --- | --- |
| `ZXG_FILIAL` | C | 2 | Sim | Filial de controle |
| `ZXG_IDASN` | C | 40 | Sim | Identificador do assinante |
| `ZXG_NOME` | C | 60 | Sim | Nome do assinante |
| `ZXG_TPASN` | C | 20 | Sim | Tipo de assinante |
| `ZXG_URLAPI` | C | 120 | Nao | Endpoint principal |
| `ZXG_AMB` | C | 10 | Sim | Ambiente |
| `ZXG_TOKEN` | C | 80 | Nao | Credencial logica |
| `ZXG_ATIVO` | C | 1 | Sim | Indicador de ativo/inativo |
| `ZXG_DTALT` | D | 8 | Sim | Data de atualizacao |
| `ZXG_HRALT` | C | 6 | Sim | Hora de atualizacao |

### ZXM - Mapeamento de De/Para

Define a correspondencia entre campos de origem, campos tratados e campos de destino.

#### Campos sugeridos

| Campo | Tipo | Tamanho | Obrigatorio | Descricao |
| --- | --- | --- | --- | --- |
| `ZXM_FILIAL` | C | 2 | Sim | Filial de controle |
| `ZXM_IDMAP` | C | 40 | Sim | Identificador do mapeamento |
| `ZXM_IDINT` | C | 40 | Sim | Integracao vinculada |
| `ZXM_ORIG` | C | 30 | Sim | Campo de origem |
| `ZXM_DEST` | C | 30 | Sim | Campo de destino |
| `ZXM_TIPO` | C | 20 | Sim | Tipo de transformacao |
| `ZXM_OBRIG` | C | 1 | Nao | Indica obrigatoriedade |
| `ZXM_REGRA` | M | Variavel | Nao | Regra aplicada ao de/para |
| `ZXM_ATIVO` | C | 1 | Sim | Indicador de ativo/inativo |
| `ZXM_DTALT` | D | 8 | Sim | Data de atualizacao |

### ZXN - Cadastros Auxiliares

Tabela guarda-dominios para valores padrao, status, tipos, perfis e outras listas de apoio.

#### Campos sugeridos

| Campo | Tipo | Tamanho | Obrigatorio | Descricao |
| --- | --- | --- | --- | --- |
| `ZXN_FILIAL` | C | 2 | Sim | Filial de controle |
| `ZXN_IDAUX` | C | 40 | Sim | Identificador do dominio |
| `ZXN_TPREG` | C | 20 | Sim | Tipo de regra |
| `ZXN_CHAVE` | C | 30 | Sim | Chave do valor auxiliar |
| `ZXN_VALOR` | C | 60 | Sim | Valor principal |
| `ZXN_DESC` | C | 60 | Nao | Descricao complementar |
| `ZXN_ORDEM` | N | 3 | Nao | Ordem de exibicao |
| `ZXN_ATIVO` | C | 1 | Sim | Indicador de ativo/inativo |
| `ZXN_DTALT` | D | 8 | Sim | Data de atualizacao |
| `ZXN_HRALT` | C | 6 | Sim | Hora de atualizacao |

## Campos comuns recomendados

Para as duas tabelas, e recomendavel manter:

- `D_E_L_E_T_` para exclusao logica no padrao Protheus
- campos de auditoria de data/hora/usuario
- indice por filial + status + data/hora
- indice por identificador unico da mensagem
- indice por entidade + chave de negocio
- indice por status + data/hora para consulta de fila

## Indices sugeridos

### Inbound

- `ZXA_FILIAL + ZXA_STATUS + ZXA_DTREC + ZXA_HRREC`
- `ZXA_FILIAL + ZXA_IDMSG`
- `ZXA_FILIAL + ZXA_ENTID + ZXA_CHAVE`

### Outbound

- `ZXB_FILIAL + ZXB_STATUS + ZXB_DTGER + ZXB_HRGER`
- `ZXB_FILIAL + ZXB_IDMSG`
- `ZXB_FILIAL + ZXB_DESTNO + ZXB_ENTID + ZXB_CHAVE`

### Fila e Tratamento

- `ZXC_FILIAL + ZXC_STATUS + ZXC_DTINC + ZXC_HRINC`
- `ZXD_FILIAL + ZXD_STATUS + ZXD_DTVAL + ZXD_HRVAL`
- `ZXH_FILIAL + ZXH_STATUS + ZXH_DTALT + ZXH_HRALT`

## Fluxo resumido

1. middleware envia mensagem para `ZXC` e `ZXA`
2. `ZXD` valida e normaliza o conteúdo bruto
3. `ZXH` guarda os dados tratados e prontos para negocio
4. processos internos consomem `ZXH`
5. quando houver retorno ou necessidade de envio externo, `ZXB` registra a saida
6. o middleware consome `ZXB` e devolve o retorno de processamento

## Resultado esperado

Com essas duas tabelas, o projeto passa a ter:

- rastreabilidade completa das integracoes
- separacao clara entre entrada e saida
- camadas Bronze e Prata
- suporte a reprocessamento
- auditoria de payload, erro e retorno
- base para monitoramento operacional
