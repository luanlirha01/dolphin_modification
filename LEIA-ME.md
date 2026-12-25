# Meu Dolphin

Dolphin modificado para uso pessoal. Base: Dolphin oficial, versão a6519f7 (24/12/2026).
Licença: GPL 2.0 ou mais nova, a mesma do Dolphin.

## Gerar o programa

1. No GitHub, crie um repositório **público** (Actions é grátis nos públicos).
2. Clique em **uploading an existing file** e arraste tudo desta pasta, inclusive a pasta `.github`.
3. Clique em **Commit changes**. A compilação começa sozinha.
4. Abra a aba **Actions** e espere o sinal verde.
5. Clique na compilação e baixe **MeuDolphin** no fim da página.
6. Extraia numa pasta, como `C:\MeuDolphin`, e abra `Dolphin.exe`.

Se `MeuDolphin-LTO` também ficar verde, teste as duas e fique com a mais rápida.
Precisa de Windows 10 (1903 ou mais novo) e de um processador com AVX2, como o i3-5005U.

As configurações ficam na pasta `User`, ao lado do programa. Um Dolphin já instalado não é afetado.

## Controle de Xbox 360

Ligue o cabo e abra o jogo. O perfil entra sozinho.

| Jogo | Botões |
|---|---|
| Mario Kart Wii | RT ou A acelera, LT ou B freia, RB drift, LB item, Y olha para trás, direcional faz manobra |
| Mario Strikers Charged | A passa, X ou RT chuta, B pancada, Y usa item, RB troca item, LT chute alto, analógico direito dribla e defende |
| CoD Modern Warfare Reflex | RT atira, LT mira, X recarrega, A pula, B agacha, RB granada, Y troca de arma, analógico direito mira |
| CoD Modern Warfare 3 e Black Ops | Classic Controller: botões com o mesmo nome |
| Jogos de GameCube | Botões com o mesmo nome, Z no RB |

Trocar o perfil de um jogo: botão direito no jogo, **Controle deste jogo**.
Mudar botões com o jogo aberto altera só o perfil daquele tipo de jogo.

## Onde ficam as novidades

- **Configurar > Modo Fácil:** controle automático e Modo PC Fraco.
- **Configurar > Personalização:** temas, cores, fonte, papel de parede, barra e estilo próprio.
- **Botão direito no jogo:** controle, Dual Core, motor de vídeo e velocidade da CPU emulada.
- **Diário de Desempenho:** um arquivo por partida em `User/Logs/Diario`.

## As três versões

São o mesmo programa, compilado de jeitos diferentes. Fique com a mais rápida no seu PC.

- **MeuDolphin:** compilador da Microsoft, do jeito normal.
- **MeuDolphin-LTO:** o mesmo, otimizando o programa inteiro de uma vez.
- **MeuDolphin-Clang:** compilador LLVM/Clang, que é open source, também com LTO.
