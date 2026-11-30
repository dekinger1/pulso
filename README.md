# Pulso — metrônomo falante

Metrônomo completo para navegador, inspirado nos metrônomos de estudo como o Boss DB-90. Conta os tempos em voz alta, mistura subdivisões, toca ritmos de bateria e ajuda a treinar o tempo. Pode ser instalado como app no celular, tablet ou computador e funciona offline.

**Abrir o app:** https://dekinger1.github.io/pulso/

## Funções

- **Andamento** de 30 a 250 BPM, tap tempo, ajuste por ±1/±10 e BPM digitado tocando no número do visor
- **Mixer de ritmo** com volume próprio para acento, semínima, colcheia, semicolcheia, tercina, voz e bateria
- **Contagem por voz** em português (vozes do sistema) ou inglês (voz embutida, offline)
- **Pré-contagem** de 1 ou 2 compassos antes de começar
- **12 ritmos de bateria**: Rock, Pop 16, Funk, Disco, Shuffle, Half-time shuffle, Reggae, Bossa nova, Samba, Baião, Valsa e Balada 6/8
- **5 timbres de clique** e compassos de 0 a 12 tempos
- **Modo Gradual**: vai de um BPM a outro em degraus, com quantos compassos você quiser em cada andamento
- **Contagem silenciosa** (compassos tocando e mudos) e **timer de estudo**
- **Time check**: bata no pad, no teclado ou na bateria (pelo microfone) e veja se está adiantado ou atrasado, com notas perdidas, média, desvio e precisão
- **Setlist** com troca de música por botões, setas ou pedal de virar página
- **8 memórias** de configuração
- **Tom de referência** com Lá central de 435 a 445 Hz
- Tema claro e escuro; layout próprio para celular e tablet, com o topo fixo e painéis deslizantes

## Como instalar

- **Android (Chrome):** abra o link, menu ⋮ › *Instalar app*
- **iPhone / iPad (Safari):** abra o link, *Compartilhar* › *Adicionar à Tela de Início*
- **Computador (Chrome ou Edge):** ícone de instalar no fim da barra de endereço

Depois da primeira abertura, o app funciona sem internet.

## Atalhos de teclado

| Tecla | Ação |
|---|---|
| Espaço | Tocar / parar |
| T | Tap tempo |
| C | Liga/desliga a pré-contagem |
| ↑ ↓ | ±1 BPM (com Shift, ±10) |
| F ou J | Batida do time check |
| ← → / Page Up, Page Down | Música anterior / próxima (setlist ligado) |

## Dicas

- **Time check com microfone:** use fone de ouvido com fio, senão o microfone ouve o próprio clique. Ajuste a sensibilidade pelo medidor e calibre o atraso até a média ficar perto de 0 ms.
- **Voz em português:** usa as vozes instaladas no aparelho (no Windows, Maria e Daniel). Se não houver nenhuma, instale em *Configurações › Hora e idioma › Fala*.

## Privacidade

Tudo roda no seu aparelho. Configurações, memórias e setlist ficam salvos apenas no navegador; nada é enviado para servidor algum. O microfone só é usado quando você liga essa opção no time check, e o áudio não sai do aparelho.

## Sobre

Projeto pessoal, sem relação com a Roland Corporation ou a marca Boss. "Dr. Beat" e "DB-90" são marcas de seus respectivos donos e são citados apenas como referência de inspiração.

Feito em HTML, CSS e JavaScript, sem dependências: Web Audio API para o som, Web Speech API para as vozes do sistema e service worker para funcionar offline. A voz em inglês foi gerada com o [Piper TTS](https://github.com/rhasspy/piper).
