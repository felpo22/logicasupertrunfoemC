README.md
# Super Trunfo em C

Este projeto implementa a lógica básica do jogo **Super Trunfo** usando a linguagem C.

## 👾 Como funciona
O jogador e a CPU recebem cartas aleatórias com quatro atributos:
- Ataque  
- Defesa  
- Magia  
- Velocidade  

O jogador escolhe um atributo e o programa compara com a carta da CPU para determinar o vencedor da rodada.

## 💻 Como compilar e executar

No terminal:

```bash
gcc src/main.c -o super_trunfo
./super_trunfo