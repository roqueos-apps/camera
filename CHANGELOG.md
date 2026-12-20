# Changelog

O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/), e o projeto
usa [versionamento semântico](https://semver.org/lang/pt-BR/).

## [Não lançado]

## [0.1.5] - 2026-12-20

### Corrigido

- A prévia continua visível durante o início da câmera. Se a reprodução falhar ou não
  começar em dez segundos, a Câmera libera as trilhas e oferece retomar a prévia.
- Os controles e avisos acompanham o tema claro e o escuro sem alterar a imagem ao vivo.

## [0.1.4] - 2026-11-28

### Mudado

- O `app-sdk` sobe para a 0.4.0, que traz `sistema.tela` (celular ou mesa, ponteiro e área
  segura) e `sistema.atalhos` como capacidades opcionais.
- O kit `@roqueos-apps/ui` sobe para a 0.8.0: o texto e os botões do kit passam de 4,5:1 de
  contraste no tema claro e no escuro (0.7.0), e a casca de app fica disponível.

### Adicionado

- A documentação no padrão da família: `docs/` em inglês (índice, começar, arquitetura,
  referência, operação, quando quebra, glossário, integrações, testes e modelo de ameaças), o par
  em pt-BR em `docs/pt-BR/`, o manifesto `docs/docs.json`, e o README e o CONTRIBUTING em inglês
  com o par em português (`README.pt-BR.md`, `docs/pt-BR/CONTRIBUTING.md`).

### Mudado

- O kit de interface (`@roqueos-apps/ui`) entra por HTTPS (`github:roqueos-apps/ui#v0.6.0`), no
  mesmo commit de antes (`d2a66cb`). Pelo `git+ssh` o GitHub Actions não instalava sem chave,
  nem com o repo aberto (medido em 29/09 no `verificar`: `Permission denied (publickey)`).

## [0.1.3] - 2026-09-28

### Corrigido

- Iniciando, o visor dizia a mesma frase duas vezes, no título ("Iniciando câmera") e embaixo
  ("Iniciando câmera..."). Agora diz uma vez, como o carregando de antes, dentro do RoqueOS. Achado
  no QA do build que ia instalar a 0.1.2, que por isso não foi instalada.

## [0.1.2] - não instalada: a 0.1.3 saiu antes do deploy

### Mudado

- O SDK pinado na tag `v0.3.0` do `app-sdk`, que está na `main`, no lugar do commit do PR #5.
  O código do SDK que o app usa é o mesmo: entre os dois só mudaram o CHANGELOG e o
  `tag-na-main` do próprio SDK.

## [0.1.1] - não instalada: pinava o SDK num commit do PR #5

A auditoria de paridade de 28/09/2026 (Goal 28): o founder pediu que nenhuma funcionalidade
se perdesse na saída do núcleo.

### Adicionado

- `paridade.json`: o inventário do que a Câmera fazia dentro do RoqueOS, item por item, e o que
  aconteceu com cada coisa na saída (48 itens: 41 mantidas, 7 mudaram, 0 perdidas). Cada item
  cita o teste deste repo que o prova, ou a evidência, e o RoqueOS confere o arquivo no pacote
  instalado: teste citado que não existe mais, estado de dúvida ou perda sem decisão escrita
  reprovam. O arquivo vai no pacote (`files`).

### Corrigido

- **No app do iPhone, o disparador volta a ficar acima da barra de gestos**: a margem de baixo
  volta a usar a `--safe-area-inset-bottom` que o RoqueOS congela, com o `env()` só de
  reserva, como a Câmera fazia antes da saída.

### Mudado

- Iniciando, o visor mostra a barra do carregando que corre (o carregador de antes), parada no
  perfil leve; a folha de ajustes fecha também arrastando a alça (kit `ui` 0.6.0).

## [0.1.0] - não instalada: pinava o SDK num commit do PR #5

A Câmera sai do RoqueOS para o próprio repositório, falando com ele pelo `app-sdk` 0.3.0 e
desenhada com o kit `ui` 0.4.0. Para quem usa, as fotos e os vídeos continuam indo para as
Imagens, com o mesmo nome de arquivo. A `v0.1.0` pina o SDK num commit do PR #5 do
`app-sdk`; ganha data a primeira versão que o RoqueOS instala, pinada na tag da 0.3.0: a
0.1.3.

### Mudado

- A câmera que não abre por outro motivo que não a permissão (ocupada por outro app, ou
  nenhuma câmera) mostra "Câmera indisponível" com "Tentar novamente". Antes o visor ficava
  preto e mudo: a tela só mostrava o estado com um erro que o motor nunca preenchia.
- Sem conta, salvar avisa que é preciso entrar, e a captura fica na tela para baixar ou
  compartilhar. Antes a Câmera tentava gravar como `guest`.
- O botão da galeria se chama Imagens, o nome da pasta que ele abre, para o leitor de tela e
  para quem passa o mouse. Antes ele se chamava "Câmera".
- As opções dos ajustes (temporizador, proporção, resolução, grade) e o modo foto ou vídeo
  dizem qual está escolhida para o leitor de tela (`aria-pressed`), e os interruptores do
  espelho e do nível têm o texto ao lado clicável.
- Os botões da barra, o disparador e as ações têm o foco visível no verde da Câmera.
- A janela estreita (e não só a tela pequena) esconde os rótulos do modo e encolhe o
  disparador: uma janela pequena na mesa também cabe.
- A descrição do app, que estava em inglês em oito idiomas, está traduzida nos dez.
