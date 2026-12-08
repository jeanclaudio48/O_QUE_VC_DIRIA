# O que você diria? — Android TV

Jogo de situações bíblicas para Android TV. Cada participante recebe uma situação sorteada e tem um tempo para responder o que diria e qual texto bíblico usaria.

## O que há nesta versão
- Interface renovada para TV, com visual escuro, azul-marinho, roxo e dourado.
- Telas mais claras para configuração, rodada, cronômetro e conclusão.
- Navegação por controle remoto (setas e OK), com foco visual destacado.
- Participantes personalizados (até 12), tempo configurável e pontuação.
- Sorteio embaralhado das situações, sem repetição até terminar o conjunto.
- Ícone novo com uma Bíblia aberta e um balão de pergunta.
- Mantém as situações existentes em `app/src/main/assets/perguntas.js`.
- Mantém o fluxo de compilação pelo GitHub Actions.

## Como editar as situações
Abra `app/src/main/assets/perguntas.js` no GitHub, clique no lápis, edite a lista `QUESTIONS` e faça Commit.

## Como gerar o APK
1. Envie os arquivos atualizados para o repositório GitHub.
2. Abra a aba **Actions**.
3. Selecione a execução mais recente do workflow **Gerar APK**.
4. Em **Artifacts**, baixe **PerguntasDaFe-APK** e extraia o APK.
5. Instale na TV Android.

## Observação
O projeto continua usando Android WebView e não exige bibliotecas adicionais. As configurações salvas anteriormente usam a mesma chave de armazenamento para preservar os participantes e o tempo já configurados.


### Correções desta revisão
- Banner próprio para Android TV com o símbolo completo e o nome do jogo (o launcher da TV usa o banner, não apenas o ícone quadrado).
- Ícone adaptativo Android e fallback para versões antigas.
- Cronômetro explicitamente decorativo e não focalizável; o foco do controle remoto permanece nos botões e campos interativos.


## Otimização e adaptação multiplataforma
- Layout responsivo para celular, tablet e Android TV, incluindo orientação retrato/paisagem.
- Cronômetro atualiza os elementos existentes sem reconstruir a tela ao atingir os últimos cinco segundos.
- WebView configurada para evitar zoom acidental, rolagem elástica e timers ativos em segundo plano.
- Preferência por movimento reduzido respeitada pelo CSS.
- Funcionalidades, banco local de participantes/configurações e situações mantidos.
