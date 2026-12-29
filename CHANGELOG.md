# Changelog

## 1.31.7
- Cabeça real do jogador no lugar da inicial `[D]`: no balão de fala
  (nativo/customizado e no balão próprio) e no histórico do HUD, com tinta
  branca para a skin não escurecer. A inicial fica só como fallback.
- Configurações de jogador persistem ao sair do Minecraft/reiniciar o
  launcher: o interruptor "só traduzir para jogadores selecionados" não é
  mais alterado sozinho na abertura (antes o serviço desligava na abertura e
  religava ao restaurar os nomes, então a escolha do usuário nunca ficava).
  Os nomes selecionados continuam salvos e restaurados.
- Ícone e banner do addon refeitos no estilo do banner do GitHub (fundo navy,
  balão de fala com ondas de voz ciano/verde/amarelo): ícone 256x256 e
  preview 1200x420 com exemplo DE -> PT.

## 1.31.6
- Histórico do HUD não atualizava mais: a detecção de mudança usava
  `Component.toString()` das linhas (componentes vazios com tudo nos filhos),
  que pode não refletir texto/cor/ícones. Substituída por uma impressão
  estrutural própria (textos, cores, ícones e tamanhos), que detecta qualquer
  mudança renderizada.
- Traduções do chat agora entram no histórico (antes só as de voz eram
  gravadas, então o histórico parecia congelado ao testar pelo chat).
- Novo ajuste "Tamanho da bandeira" (4-24px) nas configurações do widget do
  histórico; a largura mantém a proporção real 49x32.
- Balão próprio (design nosso): fundo e texto agora são enviados com ordem de
  renderização explícita (fundo 0, texto 1) — sem isso o fundo escuro podia
  ser desenhado por cima do texto, deixando aquela placa vazia. Largura e
  altura de linha ganharam tetos de segurança contra medições absurdas.

## 1.31.5
- Bandeiras reais no balão de fala (nativo, customizado e do chat): o ícone do
  país substitui os blocos coloridos, com a proporção real do atlas do LabyMod
  (49x32, retangular como a bandeira do lado do nome no TAB) e tinta branca
  explícita — sem isso a cor escura do texto do balão multiplicava o ícone e a
  bandeira aparecia como um quadrado preto. Países sem ícone mostram o código
  (ex.: `CO`) em vez de blocos não-identificáveis.
- Histórico: a bandeira agora resolve código de país primeiro (antes `BR`,
  `CO`, `US` etc. eram tratados como idioma e caíam para texto puro), e o
  widget usa o país real do jogador segundo o LabyMod (mesma fonte da bandeira
  do TAB), caindo para o país do idioma falado (`de` -> DE, `es` -> ES) quando
  o LabyMod não conhece o país.
- Histórico: a cor do nome agora é a cor real do LabyMod (`displayColor`, a
  mesma usada no TAB/nametag, incluindo cores de grupo/staff), em vez do
  palpite fixo amarelo/ciano/branco que sobrescrevia a cor lida.
- Corrigido o histórico mostrando a mesma bandeira (BR) para todo mundo: o
  fallback que atribuía o país do idioma local a jogadores desconhecidos foi
  removido.
- Corrigido o código do idioma colado no texto da tradução (`ENVoice...`):
  o indicador passa a terminar com espaço.
- A onda de voz do voice chat não é mais suprimida por padrão
  (`suppressVoiceChatWaveform=false`): o balão de fala mantém as ondas enquanto
  a mensagem é digitalizada em tempo real.

## 1.31.4
- Bandeiras em texto: o código do idioma agora é convertido para o país certo
  (`pt` -> Brasil, `en` -> EUA, `ja` -> Japão). Antes só idiomas que coincidiam
  com códigos de país tinham cores; os outros ficavam cinza.
- Bandeiras: quando o ícone do país não está disponível, o indicador desenha os
  blocos coloridos em vez de sumir.
- Balão piscando corrigido: o editor agora adiciona a mensagem nova e só depois
  remove a anterior (o balão nunca fica vazio), e tudo roda na thread de render.
- A transcrição parcial não é mais apagada logo após ser exibida (era o que
  fazia a nametag piscar).
- A sua própria fala não envia mais balão nem tag (o jogo não desenha o seu
  nametag): a sua tradução aparece só na barra de ação.
- /vt recommended não liga mais a edição ao vivo do balão.

## 1.31.3
- Corrigido: o balão de fala não aparecia porque a extração de texto simples
  estourava com ícones (bandeiras) no componente e abortava o envio antes de o
  balão receber a mensagem. Agora ícones e componentes desconhecidos são
  ignorados sem exceção.
- O balão nativo da LabyMod e a tradução no balão do chat usam bandeiras em
  texto (blocos coloridos + código), nunca ícones que o balão não desenha.
- A cabeça do jogador no balão customizado virou a inicial do nome, porque o
  balão nativo não desenha ícones.
- A sua própria tradução agora aparece na barra de ação: o jogo não desenha o
  seu próprio nametag nem o seu balão.
- /vt bubble test [jogador] testa o caminho real (bandeiras, original e editor),
  mostra as linhas antes e logo depois do envio e o estado do balão após 2 s.
  Sem nome, prefere outro jogador próximo.

## 1.31.2
- /vt bubble test: envia uma mensagem de teste ao balão e mostra quantas linhas
  ele tinha antes e depois (isola o problema de envio x renderização).
- /vt doctor indica o próximo passo conforme o número de linhas do balão.

## 1.31.1
- Bandeiras: o componente voltou ao formato mínimo que renderiza (apenas
  tamanho), removendo largura/altura/placeholder/cor extras que faziam o ícone
  desaparecer em alguns renderers.

## 1.31.0
- faster-whisper: worker persistente (modo serve) mantém o modelo carregado
  entre falas, com fallback para um processo por frase.
- Documentação de como compilar o whisper.cpp no macOS.

## 1.30.9
- Balão da LabyMod: o editor ao vivo não pode mais esvaziar o balão (o que o
  fazia fechar) e passa a ser opcional (desligado por padrão).
- /vt doctor mostra quantas linhas o seu balão tem agora (diagnóstico).
- Log de debug do envio de balões.

## 1.30.8
- Quebra de linha corrigida: palavras maiores que a largura (URLs, palavras
  longas) agora são divididas e quebras existentes são preservadas.
- Overlay: parciais e atividade de voz são limpos ao fechar e expiram sozinhos.

## 1.30.7
- Corrigido de verdade: reativar o addon em runtime falhava com "Cannot register
  the same category twice" e abortava a inicialização. A categoria agora é
  registrada com tolerância e o addon volta a funcionar ao religar.

## 1.30.6
- /vt tts usa a voz e a velocidade configuradas (e mostra qual voz será usada).
- Mais vozes neurais mapeadas por idioma (norueguês, tailandês, indonésio, hebraico...).
- HUD do histórico: estilo da bandeira padrão agora é o ícone real.
- Indicador de atividade de voz com o ícone de som da LabyMod e barra com blocos
  que sempre renderizam.

## 1.30.5
- Bandeiras com ícone de volta ao balão da LabyMod (flagsInBubble, padrão ligado).
- Indicador não mostra mais "PT -> PT" quando origem e destino são o mesmo idioma.
- Nametag não duplica mais o sufixo se um listener antigo sobreviver a um reload.

## 1.30.4
- HUD do histórico: opção "Estilo da bandeira" (blocos coloridos, ícone ou só código)
  e deslocamento até 200 entradas.
- Proteção contra recarregamento em loop ao carregar um perfil de configuração.

## 1.30.3
- Seletor de voz do TTS: "Voz do TTS" e "Velocidade da voz" na configuração e
  /vt voice (lista as vozes do idioma de destino com clique para escolher).
- Voz neural edge-tts usada quando disponível, com fallback espeak-ng.

## 1.30.2
- TTS com voz neural (edge-tts instalado em tts-venv) e fallback para espeak-ng.
- Voz do espeak usa a região correta (pt-BR x pt-PT) e velocidade mais natural.
- HUD do histórico: inicial do jogador no lugar do ícone de cabeça, que não
  renderiza em HUD (aparecia quebrado).

## 1.30.1
- Balão nativo da LabyMod: bandeiras agora são desenhadas como texto colorido
  (blocos com as cores do país + código), porque ícones quebram o balão nativo.
- HUD do histórico: sem bandeira duplicada ("BR BR") e sem ícones que não renderizam.
- /vt doctor mostra o par de tradução e avisa quando origem e destino são o mesmo idioma.

## 1.30.0
- Instalador remoto (install-remote.sh): baixa o jar mais recente e instala sem clonar.
- install.sh detecta todas as pastas de addons (--all) e substitui o jar de forma atômica.
- release.sh: testes, build, dist, commit, tag e push em um comando.
- Documentação de instalação (docs/installation.md), badges no README e CI
  validando scripts bash e Python.

## 1.29.0
- HUD de status: motores atuais, canais/pendentes por jogador, tempo da última
  transcrição e tamanho do cache.
- Instaladores: install.sh (Linux/macOS) e install.ps1 (Windows).
- Documentação em docs/: motores, comandos, balões e problemas comuns.
- GitHub Actions valida JSON e i18n a cada push.
- Testes extras: mapa país → idioma, codec de perfis e listas de jogadores;
  PlayerNameList centraliza o parse das listas das configurações.

## 1.28.3
- Corrigido: /vt repair e a manutenção podiam travar o jogo esperando o Argos;
  agora rodam em segundo plano.
- Corrigido: /vt translate mandava mensagem fora da thread de render.

## 1.28.2
- Corrigido: reativar o addon pela LabyMod sem reiniciar o launcher. O callback
  onActivated() agora reinicializa o addon, e enable() limpa um estado parcial
  antes de começar.

## 1.28.1
- Bandeiras voltam a aparecer no balão da LabyMod; nova opção para desligá-las
  caso o balão não apareça em algum sistema.

## 1.28.0
- Histórico: entradas novas aparecem embaixo (ordem cronológica) no HUD.
- Configurações que exigem reinício do motor (executável do Whisper, VAD e seus
  limites, caminhos do Argos) agora reiniciam o processo sozinhas ao mudar.
- TTS escolhe a voz pelo idioma da tradução (espeak e edge-tts).
- Histórico não duplica mais frases repetidas consecutivas.
- Limpeza de memórias por jogador (gerações/parciais) e caches de país.

## 1.27.0
- Histórico com scroll: deslocamento no HUD e /vt history paginado com botões
  (anterior, próxima, exportar, limpar).
- /vt recommended aplica predefinições recomendadas; limite de distância passa
  a ser ativado por padrão (64 blocos) em novas instalações.
- Nível de voz calculado sobre os últimos 50 ms (mais leve por jogador).

## 1.26.0
- Corrigido: balão da LabyMod não aparecia com indicador de bandeiras (ícones
  quebram o balão nativo); nesse balão o indicador usa códigos.
- TTS: detecta mais sintetizadores (spd-say, espeak-ng, festival, flite...),
  fallback edge-tts + player, comando /vt tts e aviso com instrução de instalação.
- Histórico: cor real do nome persistida (Laby+ amarelo, LabyMod azul, normal
  branco), sem duplicar hora/nome, gravação segura entre recargas e formato
  antigo ainda aceito.
- /vt doctor mostra TTS e as últimas traduções do histórico.

## 1.25.0
- Corrigido: o balão próprio (FANCY) não aparecia (o pipeline tratava como balão nativo).
- /vt doctor: diagnóstico de motores, balão, tag, caches e histórico.
- /vt repair [cache|engines|all]: reinicia motores e limpa caches.
- Configuração "Manutenção": reparar, limpar caches, restaurar configurações ou tudo.

## 1.24.0
- Editor visual no chat (/vt editor): prévia do balão e opções clicáveis para
  estilo, exibição, indicador, original, ao vivo, voz, país, distância,
  contraste, tamanho da bandeira e duração.

## 1.23.0
- Balão customizado "Próprio" (FANCY): desenhado pelo addon com cantos
  arredondados, sombra, borda, cauda e texto multilinha (texturas incluídas).
- Estilos do balão customizado: Balão nativo, Próprio e Tag.

## 1.22.0
- Perfis de configuração: /vt profile save|load|list|delete e campo "Perfil ativo"
  na configuração para carregar um perfil pelo nome em um clique.

## 1.21.0
- Idiomas por jogador editáveis na configuração (Nome:idioma), com sincronização
  da memória de idiomas e nomes offline guardados.
- Tradução do chat pode aparecer no chat, no balão do remetente ou nos dois.
- Contraste automático das cores do balão (texto legível em fundo claro ou escuro).

## 1.20.0
- Histórico de traduções personalizável: número de entradas, altura máxima,
  hora, texto original, cabeça do jogador, bandeira do país e destaque amarelo
  para usuários LabyMod+ (os demais em branco).
- Histórico mostra sempre as entradas mais novas quando não cabe tudo, e pode
  ser exportado com /vt history export (translation-history.txt).
- 27 idiomas novos no seletor de destino (norueguês, tailandês, indonésio...).
- Cache de traduções em disco: frases repetidas são instantâneas e sobrevivem
  ao reinício.
- Thresholds do VAD (limite, fala mínima, silêncio mínimo) e energia mínima do
  áudio agora são configuráveis.

## 1.19.0
- CUSTOM_BUBBLE agora tem estilo "Balão" de verdade (balão arredondado com cauda
  da LabyMod) com cabeça do jogador, nome e moldura decorativa; o estilo "Tag"
  antigo continua disponível.
- Histórico: cache em memória evita que ele suma ao recarregar o addon por editar
  uma configuração.

## 1.18.2
- Corrigido: faster_whisper_worker.py não estava no jar (caminho errado), o que
  quebrava o faster-whisper mesmo com o ambiente instalado.
- Balão customizado: resolução do jogador por proximidade com fallback e sem
  derrubar o balão quando a detecção de país falha.
- Removido __pycache__ do jar; .gitignore atualizado.

## 1.18.0
- Histórico persistente em disco: editar configurações do addon/HUD não apaga mais
  as mensagens.
- Widget de histórico personalizável: número de entradas, hora e texto original
  (além de escala, cores e altura de linha do HUD).
- `/vt history clear` limpa o histórico.

## 1.17.0
- Edição do balão da LabyMod ao vivo: o balão é atualizado no lugar (remove as
  linhas anteriores) em vez de empilhar mensagens.
- Idioma do jogador: o país não sobrescreve mais o idioma detectado pelo Whisper
  (um jogador dos EUA falando espanhol aparecia como inglês).
- Termos entre aspas são preservados e anotados: (tradução) "original".
- Velocidade: intervalo ao vivo padrão de 1 s (mínimo 0,5 s), faster-whisper
  usado no modo ao vivo quando selecionado.

## 1.16.0
- Glossário personalizado: força o significado de termos em qualquer motor
  (`pussy => vagina; brb => já volto`).
- Modo Automático agora usa o Google grátis primeiro (mais natural) e Argos/MyMemory
  como reserva.
- Quebra automática do balão da LabyMod: ele quebra as linhas e cresce com a mensagem.

## 1.15.0
- Palavras isoladas (como "Hello") são traduzidas: duração mínima de fala reduzida.
- Nova opção "Tradução literal": mantém gírias, piadas e palavrões sem suavizar
  (motores compatíveis com OpenAI).
- Corrigido: desativar/reativar o addon sem reiniciar o jogo.

## 1.14.0
- Corrigido: desativar e reativar o addon pela LabyMod sem reiniciar o jogo.
  Listeners, comando, tag do balão e recursos agora são desregistrados ao desativar
  e recriados ao ativar.
- Registro de listeners/comandos tolerante a falhas (não aborta a ativação).

## 1.13.0
- Primeira execução escolhe o idioma de destino pelo idioma do jogo.
- Motores e modelos são baixados em segundo plano logo ao iniciar, para a primeira fala não esperar download.
- Jar versionado em `dist/` para baixar sem clonar.

## 1.12.0
- Limite de distância opcional (`distanceLimit`, `maxDistanceBlocks` de 4 a 128).
- `/vt players` mostra a distância em blocos.

## 1.11.0
- Gerenciar jogadores selecionados pela configuração (`selectedPlayers`).
- Nomes de jogadores offline ficam guardados até aparecerem.

## 1.10.0
- Balão da LabyMod recebe uma única mensagem por fala (original em cima, tradução embaixo).
- faster-whisper ausente avisa no chat, cai para whisper.cpp e instala em segundo plano.
- Detecção de idioma considera o sistema de escrita (kana, hangul, han, cirílico...).

## 1.9.0
- `/vt translate`, listas clicáveis em `/vt stt` e `/vt mode`, `/vt country` interativo.
- Filtro de alucinações clássicas do Whisper.
- Bandeiras maiores por padrão.

## 1.8.0
- País detectado pela LabyMod (snapshot do usuário), com skin/nome/locale como reserva.
- Correções no balão customizado e nas cores das bandeiras.

## 1.7.0
- `whisper-server` corrigido (flag `--temperature` inválida derrubava o servidor).
- Nomes de idioma convertidos para códigos ISO corretamente.
- `pt` → `pt-BR` não traduz mais o mesmo idioma.
- Fallback de tradução em cadeia: Argos → Google grátis → MyMemory.
- Pool de tradução com paralelismo real e canais por jogador com limite.

## 1.6.0
- faster-whisper (CTranslate2) como motor de fala.
- Detecção de país e mapeamento país → idioma.
- Canais independentes por jogador.

## 1.5.0
- Indicador de atividade de voz, transcrição ao vivo e melhorias no balão.

## 1.4.0
- Motores de fala selecionáveis (whisper.cpp auto/CLI/servidor, OpenAI, Groq).

## 1.3.0
- Parâmetros de precisão do Whisper, filtro de energia de voz e correções do balão.

## 1.0.0
- Primeira versão: whisper.cpp + Argos, nametag/balão, cores, comandos, seleção de jogadores.
