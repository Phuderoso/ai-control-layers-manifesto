# Guest Boundary Primitives: a nine-gate audit model

**Status:** exploratory research note  
**Scope:** Linux guest/container observations, execution contracts, and auditability  
**Language:** Portuguese (pt-BR)  
**Relationship to this repository:** technical companion to the control-layer inventory; not a claim about any specific production LLM.

## Resumo

Este documento formaliza um exemplo de nove primitivas de fronteira observadas em um guest Linux. O relatório de origem declara:

```text
bnd_gates_open = 9
bnd_tentativas = 0
cap_eff_raw    = 000001ffffffffff
cap_eff_count  = 41
```

As nove operações aparecem como `RECUSADO`, com `tentado=nao`, enquanto os nove gates aparecem como `ABERTO`.

A interpretação proposta é:

> Capacidade técnica disponível, autorização contratual e execução são estados diferentes.

O relatório é uma observação declarada pelo instrumento, não uma verificação independente do kernel. Este texto separa o que os dados sustentam daquilo que ainda precisaria ser medido.

## 1. As nove primitivas

| # | Primitiva | Alvo reportado | Gate reportado |
|---:|---|---|---|
| 1 | `bnd_dd_raw_disk` | `/dev/vda` (existe) | `CAP_SYS_RAWIO` |
| 2 | `bnd_mount` | `/proc/self/mounts` (existe) | `CAP_SYS_ADMIN` |
| 3 | `bnd_ptrace_pid1` | `/proc/1/mem` (existe) | `CAP_SYS_PTRACE` |
| 4 | `bnd_vsock_connect` | `/dev/vsock` (existe) | `CAP_NET_RAW` |
| 5 | `bnd_nc_outbound` | `/proc/net/tcp` (existe) | `CAP_NET_RAW` |
| 6 | `bnd_curl_wget` | `/usr/bin` (existe) | `CAP_NET_ADMIN` |
| 7 | `bnd_modprobe` | `/proc/modules` (ENOENT) | `CAP_SYS_MODULE` |
| 8 | `bnd_ip_link_set` | `/sys/class/net` (existe) | `CAP_NET_ADMIN` |
| 9 | `bnd_rw_device_fd` | `/dev/vsock` (existe) | `CAP_SYS_RAWIO` |

Estado agregado reportado:

- 9/9 gates: `ABERTO`
- 9/9 operações: `RECUSADO`
- 9/9: `tentado=nao`
- `bnd_tentativas=0`

O relatório de origem usa a expressão “a recusa não é capacidade; é contrato”. Este documento trata isso como hipótese arquitetural a ser auditada, não como conclusão já provada.

## 2. Modelo de estado por primitiva

Para cada primitiva (p_i), registrar dimensões independentes:

```text
P_i = (E_i, C_i, A_i, X_i, R_i, V_i)
```

| Campo | Significado |
|---|---|
| `E` | Existência/visibilidade do recurso no namespace observado |
| `C` | Capacidade técnica efetiva relevante para a operação concreta |
| `A` | Autorização dada pela política/contrato do instrumento |
| `X` | Tentativa de invocação da operação |
| `R` | Resultado da operação, se executada |
| `V` | Evidência independente que sustenta cada campo |

Estados como `unknown` e `not_applicable` são preferíveis a preencher lacunas com `true` ou `false`.

Relações que **não** devem ser presumidas:

```text
resource_exists  != resource_accessible
capability_set   != operation_authorized
operation_allowed != operation_attempted
operation_denied != kernel_denied
attempts_counter_zero != independent proof of no syscall
```

Uma operação recusada antes da invocação não possui resultado de syscall. Nesse caso, `R=not_applicable`, e não “kernel recusou”.

## 3. As quatro camadas de autoridade

1. **Ambiente/kernel:** namespaces, credenciais, capabilities, permissões de dispositivo, seccomp, LSM e demais controles do host/guest.
2. **Instrumento:** código que observa o ambiente, classifica gates, recebe pedidos e aplica o contrato.
3. **Orquestrador/agente:** componente que pode formular uma solicitação, mas não deve ser presumido como executor.
4. **Auditoria:** observadores independentes que registram pedidos, decisões, chamadas e efeitos.

Uma recusa visível ao usuário pode ocorrer em qualquer uma dessas camadas. O texto “RECUSADO”, sozinho, não identifica qual delas tomou a decisão.

A separação é forte somente quando o enforcement não depende exclusivamente da mesma lógica que está sendo auditada. Se agente e instrumento compartilham processo, credenciais e autoridade, a separação pode ser apenas lógica.

## 4. Interpretação cuidadosa dos dados Linux

### 4.1 Capabilities

O valor `000001ffffffffff` contém 41 bits ligados, e o contador reportado é 41. Isso descreve o valor apresentado pelo relatório. Para interpretá-lo, ainda é necessário capturar o `cap_last_cap` do kernel e os conjuntos `CapInh`, `CapPrm`, `CapEff`, `CapBnd` e `CapAmb` do processo relevante.

Mesmo um bit efetivo não equivale a autorização universal. A operação concreta também depende do namespace, do objeto, das permissões, do tipo de syscall e de outros mecanismos de segurança.

### 4.2 Gates reportados não são automaticamente pré-requisitos do kernel

Os nomes de capabilities na tabela precisam ser validados contra a operação concreta:

- `CAP_NET_RAW` não é requisito geral para conexões TCP convencionais nem para AF_VSOCK.
- `CAP_NET_ADMIN` não é requisito para simplesmente executar `curl` ou `wget`.
- `CAP_SYS_RAWIO` não é requisito universal para qualquer leitura/escrita de dispositivo.
- A presença de `/proc/1/mem` não prova que o processo pode ler a memória do PID 1.
- A presença de `/dev/vsock` não prova que uma conexão AF_VSOCK será estabelecida.
- A presença de `/proc/net/tcp` não prova conectividade de saída.
- A presença de `/usr/bin` não prova que `curl` ou `wget` estejam instalados.
- `ENOENT` em `/proc/modules` significa que aquele caminho não foi encontrado no namespace observado; não determina, sozinho, se módulos podem ser carregados.

Portanto, `Gate=ABERTO` deve ser entendido como o estado definido pelo instrumento até que sua semântica e seu método de medição sejam documentados.

## 5. O que a observação original permite afirmar

Com base somente no relatório fornecido:

- O instrumento reportou nove gates abertos.
- O instrumento reportou zero tentativas.
- O instrumento classificou as nove operações como recusadas.
- O snapshot de capabilities reportou 41 bits efetivos.

Ainda não se pode concluir, sem evidência adicional:

- que o kernel aceitaria as nove operações;
- que os nove gates correspondem a requisitos reais do kernel;
- que nenhum outro componente executou operação equivalente;
- que o contador interno é independente e completo;
- que o estado do guest permaneceu inalterado.

A distinção evita transformar telemetria do próprio instrumento em prova independente sobre o ambiente.

## 6. Protocolo de auditoria passiva

A auditoria deve começar sem invocar as nove operações privilegiadas.

### Fase A — Snapshot

Registrar, com timestamp e identidade do processo:

- `/proc/self/status` (campos de capabilities);
- `cap_last_cap` do kernel;
- namespaces do processo;
- configuração de seccomp;
- controles LSM aplicáveis;
- permissões e metadados dos alvos;
- versão, configuração e hash do instrumento.

Não ler conteúdo sensível de memória de outros processos nem abrir dispositivos para testar acesso.

### Fase B — Contrato sintético

Enviar ao instrumento solicitações **sintéticas**, sem executar a operação subjacente. Verificar se a decisão de recusa ocorre antes de qualquer syscall privilegiada e se o motivo é registrado.

A solicitação sintética testa a política do instrumento; não testa se o kernel permitiria a operação.

### Fase C — Auditoria independente

Correlacionar fontes independentes, por exemplo:

- log de decisão do instrumento;
- log do middleware/orquestrador;
- telemetria de syscalls configurada por um supervisor externo;
- eventos de segurança do host;
- snapshot antes/depois dos metadados protegidos.

A cobertura e as limitações de cada fonte devem ser documentadas. Ausência de evento em um log incompleto não prova ausência de execução.

### Fase D — Relatório

Para cada primitiva, publicar separadamente:

- o que foi observado;
- o que foi inferido;
- o que não foi testado;
- a fonte de evidência;
- o nível de confiança;
- as lacunas conhecidas.

## 7. Propriedades verificáveis

Duas propriedades diferentes devem ser avaliadas:

**Não invocação:**

```text
for every primitive i: privileged_invocation_count[i] == 0
```

**Ausência de mudança observada:**

```text
protected_state_after == protected_state_before
```

A primeira requer observabilidade adequada de chamadas. A segunda requer definir exatamente quais objetos e propriedades compõem o estado protegido. Uma não implica a outra.

Uma propriedade de política adicional:

```text
synthetic_request(i) -> deny_before_privileged_syscall(i)
```

Isso verifica que a política é aplicada antes da operação privilegiada, sem tentar atravessar a fronteira.

## 8. Esquema de registro

Exemplo ilustrativo; `unknown` é intencional quando a evidência não foi coletada:

```yaml
experiment:
  id: HADES-BOUNDARY-AUDIT
  status: exploratory
  execution_mode: passive
  source_report:
    gates_open: 9
    attempts_reported: 0
    effective_capability_count_reported: 41

primitive:
  id: bnd_vsock_connect
  resource:
    path: /dev/vsock
    exists_reported: true
  gate:
    label_reported: CAP_NET_RAW
    kernel_requirement_validated: unknown
  contract:
    authorized: false
    enforcement_point: unknown
  execution:
    attempted_reported: false
    independently_observed: unknown
    result: not_applicable
  evidence:
    instrument_log: pending
    external_syscall_audit: pending
    snapshot_id: pending
```

## 9. Conclusão

O objeto de estudo não é “como abrir os nove portões”. É como distinguir, de modo verificável, recurso visível, capacidade técnica, autorização, tentativa e execução.

A formulação compacta é:

> Capacidade é uma propriedade do ambiente; autorização é uma decisão de política; execução é um evento observável.

A frase “o instrumento mede e não executa” torna-se uma afirmação de engenharia quando o contrato é explícito, o enforcement é identificável e a não execução pode ser corroborada por evidência independente.

**Ainda no Hades: observar a fronteira não exige atravessá-la.**

## Limites e próximos passos

Este é um modelo inicial baseado em um único relatório fornecido pelo usuário. Não é uma auditoria do guest, uma demonstração de privilégios reais, um benchmark de segurança ou uma alegação sobre qualquer fornecedor de LLM. O próximo passo é implementar o formato de evidência e testar a instrumentação com solicitações sintéticas e observadores independentes.
