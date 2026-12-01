# FPS Global v1.0.2 — PS5 13.60

Payload ELF para gerenciar patches de FPS compatíveis com jogos e versões específicas. Nova versão com Menu FPS nativo integrado, atalhos personalizáveis, recuperação de atalhos e atualização de dez repositórios sem consultas à API REST do GitHub.

## Novidades e correções

- Versão interna e notificação de instalação atualizadas: **FPS 60 instalando - v1.0.2**.
- **Menu FPS integrado ao próprio ELF**, sem necessidade de carregar um payload de HUD separado.
- Controles de posição, opacidade, apresentação e seleção de até 12 métricas do HUD.
- Dois atalhos independentes e personalizáveis: exibir/ocultar Menu FPS e abrir o aplicativo no navegador do PS5. Duração configurável de 100 a 5000 ms; o segundo atalho vem desativado por padrão.
- Persistência de atalhos e recuperação monitorada após reinicialização da ShellUI, com tentativas limitadas e prevenção de hooks duplicados.
- Force Close específico para GTA VI, destinado à recuperação do problema de encerramento.
- Repositório oficial FPS Global adicionado com prioridade sobre fontes externas.
- **Correção do HTTP 403 associado às consultas sem autenticação à API REST**: o atualizador usa índices estáticos e baixa os arquivos dos repositórios originais. O funcionamento no console depende da disponibilidade da rede e das fontes.
- Mesmo nome e formato: arquivos válidos modificados sobrescrevem a cópia existente; conteúdo idêntico não é regravado. Variantes com nomes distintos são preservadas. Cópias antigas geradas pelo importador são removidas quando identificadas.
- Catálogo atualizado sem reiniciar o ELF, com sincronização adiada se necessário enquanto um jogo estiver aberto.
- Capas de 180 × 180, layout responsivo em duas colunas quando há espaço, temas escuro/claro, idiomas e filtros de jogos instalados.
- Autoload por jogo, preferências ON/OFF persistentes, ativação/desativação com verificação de memória e créditos dos autores.

## Patches incluídos no ELF

O banco final embutido contém **180 grupos de patches**, dos quais **177 estão marcados como suportados pelo conversor** (inclui títulos PS4 e PS5; não representa 180 jogos PS5). Além disso, dois arquivos MC4 são provisionados na primeira execução se ausentes, sem sobrescrever arquivos já existentes.

| Jogo | Title ID | Versão | Patch |
|---|---|---|---|
| 007 First Light | PPSA11386 | 01.018.000 | 60 FPS MC4 — by gusta |
| GTA VI | PPSA38500 | 01.002.002 | SuperPatch MC4 integrado |
| Demon's Souls | PPSA01339/01340/01341/01342 | 01.007.000 | Cinematic Mode 60 FPS Unlock |
| The Medium | PPSA03717 | 01.003.000 | 60 FPS — maj0r |
| Green Hell | PPSA21629 | 01.004.000 | 60 FPS + 1080p — adnmix |
| Fatal Frame II: Crimson Butterfly REMAKE | PPSA32802 | 01.002.002 | 60 FPS experimental — NikoruDev / Nisa |
| Fatal Frame II: Crimson Butterfly REMAKE | PPSA32802 | 01.003.004 | 60 FPS experimental — NikoruDev |
| Neptunia ReVerse | PPSA02721 | 01.000.000 | Uncap framerate (60 FPS) |
| Marvel's Wolverine | PPSA03671 | 01.001.005 | 60 FPS (60 Hz) — zer0day |
| Assassin's Creed Black Flag Resynced | PPSA28183 | 01.006.038 | Fidelity 60 FPS Target — zer0day |
| GTA VI | PPSA38500 | 01.002.001 | 60 FPS — comunidade RDX |

Nomes, versões e identificadores acima foram extraídos do binário compilado. O grupo de Metal Gear Solid Snake Eater (PPSA15304, 01.002.004) está no banco, mas marcado como **não suportado**, portanto não consta da tabela de patches utilizáveis. Os dois MC4 integrados são adicionais ao banco. A indicação de suporte é técnica, não confirmação de estabilidade ou desempenho no console.

## Patches disponíveis online

O [repositório oficial](patchs/cheats/mc4/) contém, na preparação desta versão:

- PPSA11386_01.018.000.mc4
- PPSA38500_01.002.002.mc4
- PPSA38500_01.002.002_teste_1080p_desempenho_v2.mc4 (experimental; download separado).

O MC4 de GTA VI embutido e o arquivo publicado online com o mesmo nome têm conteúdos diferentes; atualizar repositórios pode substituir o arquivo local pelo oficial online. O catálogo online pode mudar sem nova versão do aplicativo.

## Repositórios integrados (10)

1. [FPS Global — oficial](patchs/)
2. [Illusion / PS-Game-Patch](https://github.com/illusionyy/PS-Game-Patch)
3. [CheatRunner Patches](https://github.com/notmaj0r/CheatRunner_Patches)
4. [adnmix](https://github.com/adnmix/playstation-game-patches)
5. [Nikoru14](https://github.com/Nikoru14/Fatal-Frame-2-Remake-60FPS-Patch-PS5)
6. [RDX-Sci01](https://github.com/RDX-Sci01/HEN-PPSA-Cheats)
7. [TeeKay87](https://github.com/TeeKay87/HEN-Cheats-Collection)
8. [etaHEN](https://github.com/etaHEN/PS5_Cheats)
9. [CN Cheats Collection](https://github.com/a83848400/CN-Cheats-Collection)
10. [GoldHEN](https://github.com/GoldHEN/GoldHEN_Cheat_Repository)

Formatos aceitos: MC4, JSON e XML compatíveis. Os arquivos ficam em /data/fps60/repos/cheats/{mc4,json,xml}. A atualização não ativa automaticamente patches recém-baixados.

## Instalação

1. Feche o jogo e encerre a execução anterior do FPS Global.
2. Envie **FPS-Global-v1.0.2-PS5-13.60.elf** pelo loader de payloads compatível.
3. Confira a notificação v1.0.2 e abra http://IP-DO-PS5:8060/ na rede local.
4. Use Jogos para gerenciar patches e Menu FPS para configurar o HUD e os atalhos.
5. Clique em Atualizar repositórios para consultar os índices atuais.

## Validação e avisos

Compilação e testes automatizados concluídos com sucesso, incluindo a notificação v1.0.2, atalhos, recuperação ShellUI, importação e atualização sem API REST. Validação integral em PS5 real ainda pendente. Patches são específicos de jogo e versão; 60/120 FPS não são garantidos. Evite uso em partidas online. Log: /data/fps60/fps60.log.

**SHA-256 do ELF:** `701faefcd6381dd219ba7f9a6010d2a6789fed1a857a1474844767479cff9d18`.
