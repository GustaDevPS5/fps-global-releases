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

## Patches exclusivos — by gusta

| Jogo | Title ID | Versão | Patch |
|---|---|---|---|
| 007 First Light | PPSA11386 | 01.018.000 | 60 FPS (MC4) |
| GTA VI | PPSA38500 | 01.002.002 | SuperPatch (MC4) |

Os dois patches acima estão integrados ao ELF e são instalados automaticamente caso os arquivos ainda não existam.

O repositório oficial também disponibiliza a variante experimental de GTA VI **1080p Desempenho V2**, para download pelo atualizador.

## Integração com outros repositórios

O FPS Global possui integração com 10 fontes de patches, incluindo o repositório oficial e nove fontes externas da comunidade. Suporta arquivos MC4, JSON e XML compatíveis e permite atualizar o catálogo diretamente pelo aplicativo, sem reinstalar o ELF. Os patches oficiais têm prioridade quando há nomes idênticos.

[Repositório oficial de patches](patchs/)

## Instalação

1. Feche o jogo e encerre a execução anterior do FPS Global.
2. Envie **FPS-Global-v1.0.2-PS5-13.60.elf** pelo loader de payloads compatível.
3. Confira a notificação v1.0.2 e abra http://IP-DO-PS5:8060/ na rede local.
4. Use Jogos para gerenciar patches e Menu FPS para configurar o HUD e os atalhos.
5. Clique em Atualizar repositórios para consultar os índices atuais.

## Validação e avisos

Compilação e testes automatizados concluídos com sucesso, incluindo a notificação v1.0.2, atalhos, recuperação ShellUI, importação e atualização sem API REST. Validação integral em PS5 real ainda pendente. Patches são específicos de jogo e versão; 60/120 FPS não são garantidos. Evite uso em partidas online. Log: /data/fps60/fps60.log.

**SHA-256 do ELF:** `701faefcd6381dd219ba7f9a6010d2a6789fed1a857a1474844767479cff9d18`.
