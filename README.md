# Controle Supervisório de uma Estação de Carregamento de Veículos Elétricos

Este repositório contém a documentação de um projeto de controle supervisório para uma estação de carregamento de veículos elétricos, modelada como um **Sistema a Eventos Discretos (SED)** utilizando **autômatos finitos** e a ferramenta **Supremica**.

## Descrição Geral

O projeto representa uma estação de recarga com **duas vagas de carregamento**, uma **fila de espera limitada**, dois modos de carga e uma restrição de potência associada ao transformador local.

A modelagem foi construída para representar o comportamento físico do sistema e permitir que um supervisor controle as decisões operacionais, como iniciar carregamentos, liberar vagas e realizar reparos. O objetivo é manter a operação organizada, evitando situações inválidas como ultrapassar a capacidade da fila ou iniciar cargas incompatíveis com a potência disponível.

## Objetivos

- Utilizar o **Supremica** para modelagem e análise de um sistema a eventos discretos.
- Representar a estação de carregamento por meio de autômatos finitos.
- Modelar uma fila de espera com capacidade máxima de dois veículos.
- Modelar duas vagas de carregamento independentes, chamadas `vaga_A` e `vaga_B`.
- Permitir carregamento em modo rápido ou lento.
- Representar falhas espontâneas nos carregadores.
- Representar ações de reparo para retorno dos carregadores à operação.
- Restringir o uso simultâneo de potência para evitar sobrecarga no transformador.
- Permitir a análise e apresentação do comportamento do sistema no Supremica.

## Funcionamento do Sistema

### Principais Componentes

- **Fila de espera:** armazena os veículos que aguardam atendimento.
- **Vaga A:** carregador responsável por atender um veículo por vez.
- **Vaga B:** segundo carregador, com funcionamento semelhante ao da vaga A.
- **Especificação de potência:** regra de controle que limita combinações de carregamento.

### Fluxo de Operação

O sistema funciona a partir da chegada de veículos à estação. Quando um veículo chega, ele entra na fila se houver espaço disponível. A fila possui capacidade máxima de dois veículos.

Quando existe pelo menos um veículo aguardando e uma das vagas está livre, o sistema pode iniciar uma carga. Cada vaga pode iniciar uma carga em dois modos:

- **Carga rápida:** consome a potência máxima disponível.
- **Carga lenta:** consome menos potência e pode coexistir com outra carga lenta.

Após o início da carga, a vaga permanece ocupada até que o carregamento termine. Em seguida, a vaga fica no estado de carga concluída e precisa ser liberada para voltar a ficar disponível.

Além disso, cada vaga pode falhar. Quando ocorre uma falha, a vaga entra em estado de falha e só retorna ao funcionamento normal após o evento de reparo correspondente.

### Cenários de Operação

O comportamento do sistema pode ser apresentado a partir dos seguintes cenários:

- **Atendimento normal:** um veículo chega, entra na fila, inicia carga em uma vaga livre, finaliza o carregamento e a vaga é liberada.
- **Fila cheia:** a fila aceita até dois veículos aguardando; quando está cheia, uma nova chegada não é habilitada.
- **Carga rápida:** quando uma vaga inicia carga rápida, a outra vaga não pode iniciar uma nova carga enquanto a potência estiver no limite.
- **Cargas lentas simultâneas:** quando não há carga rápida em andamento, as duas vagas podem operar em modo lento ao mesmo tempo.
- **Falha e reparo:** uma vaga pode entrar em falha e só retorna ao estado operacional após o reparo correspondente.

## Modelagem no Supremica

O sistema foi modelado com quatro autômatos:

| Tipo | Nome | Função |
|---|---|---|
| Planta | `fila` | Representa a quantidade de veículos aguardando atendimento. |
| Planta | `vaga_A` | Representa o ciclo de funcionamento do carregador A. |
| Planta | `vaga_B` | Representa o ciclo de funcionamento do carregador B. |
| Especificação | `Spec_Potencia` | Define a restrição de potência do sistema. |

As plantas representam o comportamento físico esperado da estação. A especificação representa uma regra de controle que impede acionamentos considerados inseguros ou incompatíveis com a capacidade elétrica do sistema.

## Eventos do Sistema

### Eventos Não Controláveis

Eventos não controláveis representam acontecimentos espontâneos do ambiente. O supervisor não escolhe quando eles ocorrem.

| Evento | Descrição |
|---|---|
| `chega_carro` | Um novo veículo chega à estação de carregamento. |
| `falha_A` | O carregador A apresenta falha. |
| `falha_B` | O carregador B apresenta falha. |
| `termina_A` | O carregamento na vaga A é finalizado. |
| `termina_B` | O carregamento na vaga B é finalizado. |

### Eventos Controláveis

Eventos controláveis representam decisões que podem ser permitidas ou bloqueadas pelo supervisor.

| Evento | Descrição |
|---|---|
| `inicia_rapido_A` | Inicia uma carga rápida na vaga A. |
| `inicia_rapido_B` | Inicia uma carga rápida na vaga B. |
| `inicia_lento_A` | Inicia uma carga lenta na vaga A. |
| `inicia_lento_B` | Inicia uma carga lenta na vaga B. |
| `liberar_A` | Libera a vaga A após o carregamento ser concluído. |
| `liberar_B` | Libera a vaga B após o carregamento ser concluído. |
| `Reparo_A` | Realiza o reparo do carregador A. |
| `Reparo_B` | Realiza o reparo do carregador B. |

### Proposição de Marcação

| Proposição | Descrição |
|---|---|
| `:accepting` | Indica estados marcados no Supremica. |

## Autômatos do Modelo

### Planta `fila`

A planta `fila` controla a quantidade de veículos aguardando na estação.

| Estado | Descrição |
|---|---|
| `empty` | Não há veículos aguardando. |
| `um_carro` | Existe um veículo aguardando. |
| `dois_carros` | A fila está cheia, com dois veículos aguardando. |

Funcionamento:

- `chega_carro` move a fila de `empty` para `um_carro`.
- Um novo `chega_carro` move a fila de `um_carro` para `dois_carros`.
- Eventos de início de carga retiram veículos da fila.
- Quando a fila está em `dois_carros`, não há transição de nova chegada, impedindo que a capacidade seja ultrapassada.

![Print da planta fila](docs/imagens/planta_fila.png)

### Planta `vaga_A`

A planta `vaga_A` representa o comportamento do carregador A.

| Estado | Descrição |
|---|---|
| `livre` | A vaga está disponível para iniciar uma nova carga. |
| `c_rapida` | A vaga está realizando uma carga rápida. |
| `c_lenta` | A vaga está realizando uma carga lenta. |
| `concluido` | A carga terminou e a vaga aguarda liberação. |
| `em_falha` | O carregador está em estado de falha. |

Funcionamento:

- A partir de `livre`, a vaga pode iniciar carga rápida ou lenta.
- `termina_A` leva a vaga para o estado `concluido`.
- `liberar_A` retorna a vaga para `livre`.
- `falha_A` pode levar a vaga para `em_falha`.
- `Reparo_A` retorna a vaga de `em_falha` para `livre`.

![Print da planta vaga A](docs/imagens/planta_vaga_a.png)

### Planta `vaga_B`

A planta `vaga_B` representa o comportamento do carregador B. Sua estrutura é equivalente à da vaga A, mas usando os eventos próprios do carregador B.

| Estado | Descrição |
|---|---|
| `livre` | A vaga está disponível para iniciar uma nova carga. |
| `c_rapida` | A vaga está realizando uma carga rápida. |
| `c_lenta` | A vaga está realizando uma carga lenta. |
| `concluido` | A carga terminou e a vaga aguarda liberação. |
| `em_falha` | O carregador está em estado de falha. |

Funcionamento:

- A partir de `livre`, a vaga pode iniciar carga rápida ou lenta.
- `termina_B` leva a vaga para o estado `concluido`.
- `liberar_B` retorna a vaga para `livre`.
- `falha_B` pode levar a vaga para `em_falha`.
- `Reparo_B` retorna a vaga de `em_falha` para `livre`.

![Print da planta vaga B](docs/imagens/planta_vaga_b.png)

### Especificação `Spec_Potencia`

A especificação `Spec_Potencia` representa a limitação elétrica da estação.

| Estado | Descrição |
|---|---|
| `Potencia_OK` | A potência está disponível para novas cargas. |
| `A_Maximo` | A vaga A está usando a potência máxima. |
| `B_Maximo` | A vaga B está usando a potência máxima. |

Regra principal:

- Quando a vaga A inicia carga rápida, o sistema entra no estado `A_Maximo`.
- Enquanto A está em `A_Maximo`, a vaga B não pode iniciar uma nova carga.
- Quando a vaga B inicia carga rápida, o sistema entra no estado `B_Maximo`.
- Enquanto B está em `B_Maximo`, a vaga A não pode iniciar uma nova carga.
- Cargas lentas podem ocorrer simultaneamente quando nenhuma vaga está em carga rápida.
- Ao terminar ou falhar uma carga rápida, a potência volta a ficar disponível.

![Print da especificação de potência](docs/imagens/spec_potencia.png)

## Demonstração

Link de acesso ao vídeo no YouTube:

https://youtu.be/itngNk3B8Mk

## Estrutura do Repositório

```text
.
├── README.md
├── modelos/
│   └── modelo_supremica.wmod
├── docs/
│   └── imagens/
│       ├── planta_fila.png
│       ├── planta_vaga_a.png
│       ├── planta_vaga_b.png
│       └── spec_potencia.png
```

## Desenvolvedores

- Jose Vanilson de Brito Junior
- Kayo Matheus Araujo Santos
- Rafael dos Santos Lima
