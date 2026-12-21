<p align="center"><img src="icons/icon-512.png" width="160" alt="Ícone do Pingue-Pongue Supremo"></p>

# Pingue-Pongue Supremo 🏓

Jogo de pingue-pongue (tênis de mesa) em 3D, feito em HTML + JavaScript puro, sem dependências.
Funciona no navegador do computador e do celular, e pode ser **instalado como app** (PWA) e jogado offline.

## Recursos
- Você segura a raquete: o movimento na hora da batida dá **topspin, corte e curva**.
- **Regras reais**: games até 11, vantagem de 2, troca de saque a cada 2 pontos (a cada 1 no 10–10), LET, faltas.
- **Especiais**: Super Efeito (3 pontos seguidos), Zigue-zague Tonto → Golpe Supremo, Bola Fantasma, Muralha, Deixadinha, Cortada, Contra-golpe, Saque Bomba, Fervor.
- **7 campeonatos** com Quartas, Semifinal e Final, troféus e prêmios — e **chefões** nas finais: Robô RX-11, Mestre Panda e Chefão Dragão.
- **Adversários com técnica própria** (Bloqueio Perfeito, Bola Gelo, Bola de Fogo, Gancho, Zig-Zag, Bumerangue, Balão).
- **Modos de jogo**: Desafio de Técnicas, Sobrevivência, Dupla contra Robôs e 2 Jogadores no mesmo aparelho.
- **Combo**, **20 conquistas**, **replay em câmera lenta** dos pontos bonitos e torcida com ola, placas e fogos.
- **Torcida** animada com som.
- **Mesa com luzes de LED** que mudam de cor no ponto, no Super Efeito, no Golpe Supremo e no rali em chamas.
- **Física realista**: resistência do ar, efeito Magnus, quique com efeito, rastros, swing da raquete com rastro e bola girando.
- Funciona em **qualquer tela** (celular em pé, deitado, tablet e PC), respeitando o entalhe/notch.
- **Loja**: 64 raquetes (9 com **poder especial** ⚡), 12 rastros (deixam a bola mais rápida), 15 chapéus, 13 roupas e 13 olhos.

## Jogar online (GitHub Pages)
1. No repositório, vá em **Settings → Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
3. Em 1–2 minutos o jogo estará em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

## Instalar como app
Abra o link do GitHub Pages:
- **Android / Chrome / Edge**: menu ⋮ → *Instalar app* (ou *Adicionar à tela inicial*).
- **iPhone / iPad (Safari)**: botão Compartilhar → *Adicionar à Tela de Início*.

## Rodar localmente
```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

## Controles (sem botões!)
| Ação | Celular / tablet | Computador |
|---|---|---|
| Mover a raquete (lados, frente e trás) | arrastar o dedo | mover o mouse |
| Efeito para a **direita** | mexer com **1 dedo** | mover o mouse |
| Efeito para a **esquerda** | mexer com **2 dedos** | segurar Shift ou botão direito |
| Topspin / corte | para cima / para baixo na batida | igual |
| Efeito **Zig-Zag** | mexer com **3 dedos** | segurar Alt ou Ctrl |
| **SNAKE** | girar a raquete **3 vezes** e bater | girar o mouse 3 vezes |
| **TORNADO** | girar **5 vezes** e bater | girar 5 vezes |
| **Gancho** | desenhar um **L** | igual |
| **Bumerangue** | desenhar um **V** | igual |
| **Bola Dupla** | desenhar um **8** | igual |
| **Bola de Fogo** | sacudir para cima e para baixo | igual |
| **Bola Gelo** | dedo parado na tela por 2 s e bater devagar | segurar o clique parado |
| **Balão** | longe da mesa, bater para cima | igual |
| **Bloqueio Perfeito** | raquete parada no centro da bola | igual |
| **Saque Fantasma** | soltar o saque com um puxão para cima | igual |
| Sacar | segurar e soltar | segurar e soltar o clique |
| Pausa | botão ⏸ | P / Esc |
| Jogador 2 (modo 2 jogadores) | tocar na parte de cima da tela | setas ← → e Enter |

Golpe Supremo, Bola Fantasma e Muralha agora são automáticos.

O progresso (moedas, itens, troféus) fica salvo no navegador.
