# 👾 Pac Arena

Jogo multiplayer em tempo real inspirado no Pac-Man. Vários jogadores entram pelo navegador, andam pelo mesmo labirinto e disputam as comidas. Feito na disciplina de **Sistemas Distribuídos** da UFERSA.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![AWS SQS](https://img.shields.io/badge/AWS_SQS-FF4F8B?style=flat-square&logo=amazonsqs&logoColor=white)

## Como funciona

- O **servidor é a fonte da verdade**: guarda o mapa, a posição e a pontuação de cada jogador e as comidas restantes
- O cliente envia só a intenção de movimento (`up`, `down`, `left`, `right`); o servidor valida contra as paredes e transmite o novo estado para todos via **Socket.IO**
- Cada comida vale 10 pontos; quando o mapa é limpo, todos ganham 100 pontos de bônus e uma nova fase começa
- Eventos importantes são publicados em uma fila **Amazon SQS**, para que outros serviços possam consumi-los sem depender do servidor do jogo

```mermaid
flowchart LR
    A[Navegador A] <-->|Socket.IO| S[Servidor Node.js]
    B[Navegador B] <-->|Socket.IO| S
    S -->|SendMessage| Q[(Amazon SQS)]
```

### Eventos enviados ao SQS

| Tipo | Quando |
| --- | --- |
| `JOGADOR_ENTROU` | Um jogador entra na partida |
| `COMIDA_COLETADA` | Um jogador pega uma comida (inclui posição e pontuação) |
| `FASE_CONCLUIDA` | Todas as comidas foram coletadas (inclui o placar) |
| `JOGADOR_SAIU` | Um jogador desconecta |

Sem `SQS_QUEUE_URL` configurada, o servidor apenas registra os eventos no console, então o jogo roda localmente sem conta na AWS.

## Como executar

Requer Node.js 20 ou superior.

```bash
git clone https://github.com/lucascp05/jogonline-sd.git
cd jogonline-sd
npm install
npm start
```

Abra `http://localhost:3000` em duas ou mais abas, informe um nome e use as **setas do teclado** para jogar.

### Variáveis de ambiente

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `PORT` | `3000` | Porta do servidor HTTP |
| `SQS_QUEUE_URL` | — | URL da fila SQS que recebe os eventos |
| `AWS_REGION` | `us-east-1` | Região da fila |

As credenciais da AWS são lidas pela cadeia padrão do SDK (variáveis de ambiente, perfil local ou papel IAM da instância/tarefa).

## Estrutura

```
├── server.js          # Express, Socket.IO, regras do jogo e envio ao SQS
└── public/
    └── index.html     # tela do jogo: labirinto, placar e registro de eventos
```

---

Desenvolvido por [Lucas Assis da Costa Pereira](https://github.com/lucascp05).
