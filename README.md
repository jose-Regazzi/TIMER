# Timer de luta

Timer de rounds para treino de boxe, muay thai, MMA e kickboxing, feito principalmente para o celular.
São arquivos estáticos (`index.html`, `manifest.json`, `sw.js` e os ícones), sem instalação: abra no navegador ou hospede em qualquer serviço de site estático.

## No celular
- O timer ocupa a tela toda; os ajustes abrem pelo botão **Ajustes**. Os botões ficam embaixo, ao alcance do polegar, e a tela não apaga durante o treino.
- **Instalar como app**: no Android (Chrome), menu ⋮ > *Instalar app*; no iPhone (Safari), Compartilhar > *Adicionar à Tela de Início*. Depois de hospedado em HTTPS, funciona até sem internet.
- No iPhone, desligue o modo silencioso para ouvir os bipes.

## Como usar
- **Treinos prontos**: Boxe amador e profissional, Muay thai, Muay thai amador, MMA, Saco de pancada, Sparring, Sombra, Tabata e Condicionamento.
- **Configurar**: início (contagem), tempo do round/exercício, descanso, rounds, blocos, descanso entre blocos, aviso antes do fim e volta à calma.
- **Exercício de cada round**: escreva um por linha (ex.: "Jab e direto", "Chute circular") e ele aparece na tela no round certo.
- **Cronômetro geral**: fica no topo e corre independente do timer (pausar o timer não para o cronômetro). Ele liga sozinho na primeira vez que você aperta Lutar, se estiver zerado, e tem seus próprios botões de iniciar/pausar e zerar.
- **Sons**: sino de ringue no início do round, três toques no fim, batida de madeira no aviso (padrão 10s antes do fim), bipes na contagem do descanso e voz opcional em português.
- Cores: vermelho = luta, azul = descanso, laranja = últimos segundos, amarelo = início.
- Salve seus próprios treinos com um nome (ficam guardados no navegador).
- Atalhos no computador: espaço inicia/pausa, → pula, ← volta, R reinicia, C cronômetro geral, F tela cheia.

## Como colocar online (grátis)
- **Netlify Drop**: acesse app.netlify.com/drop e arraste esta pasta inteira.
- **GitHub Pages**: crie um repositório, envie todos os arquivos da pasta e ative Pages em Settings > Pages.
- **Vercel / Cloudflare Pages**: importe a pasta como site estático, sem build.
