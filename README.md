# FPS Global — Downloads oficiais

Repositório público de distribuição dos builds compilados e patches do FPS Global para PS5 13.60. O código-fonte permanece privado.

## FPS Global v1.0.2

Build compilado e testado automaticamente. A publicação do arquivo na seção Releases está pendente.

**[Notas completas da versão 1.0.2](RELEASE-NOTES-v1.0.2.md)** — atualizações, patches incluídos, fontes, instalação e limitações.

- Menu FPS integrado ao ELF e dois atalhos personalizáveis.
- Persistência e recuperação dos atalhos após reinício da ShellUI.
- Force Close GTA VI.
- Dez fontes de patches, com índice estático para evitar o limite da API REST do GitHub.
- Sobrescrita de arquivos modificados e prevenção de duplicatas.
- Autoload, temas, idiomas, capas 180 × 180 e importação MC4/JSON/XML.

Arquivo da nova versão: `FPS-Global-v1.0.2-PS5-13.60.elf`.

## Downloads publicados

- [FPS Global v1.0.1](https://github.com/gustalhenri16/fps-global-releases/releases/tag/v1.0.1) — [changelog](RELEASE-NOTES-v1.0.1.md).
- [FPS Global Beta v1.0](https://github.com/gustalhenri16/fps-global-releases/releases/tag/v1.0-beta).

## Patches oficiais

**Patches by gusta:** 007 First Light (60 FPS, PPSA11386, 01.018.000) e GTA VI (SuperPatch, PPSA38500, 01.002.002), integrados ao ELF. A variante experimental GTA VI 1080p Desempenho V2 está disponível online. O aplicativo também integra nove fontes externas da comunidade.

[Consultar patches oficiais](patchs/) — atualização pelo próprio aplicativo. Os arquivos baixados e manuais ficam na mesma estrutura:

```text
/data/fps60/
├── repos/cheats/
│   ├── json/
│   ├── mc4/
│   │   ├── PPSA11386_01.018.000.mc4
│   │   └── PPSA38500_01.002.002.mc4
│   └── xml/
├── enabled.txt
├── disabled_v3.txt
└── fps60.log
```

## Instalação

Feche o jogo e o payload anterior, envie o ELF pelo loader compatível e abra http://IP-DO-PS5:8060/ na mesma rede. Confira o Title ID e a versão instalada antes de ativar um patch.

Software experimental. Patches de memória não garantem a taxa de quadros desejada; não utilize em partidas online.
