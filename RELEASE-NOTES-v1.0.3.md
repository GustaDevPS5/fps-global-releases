# FPS Global v1.0.3 — PS5 13.60

Nova versão com os patches híbridos de GTA VI integrados diretamente ao ELF, compatíveis com PS5 Base e PS5 Pro. Os modos Qualidade e Desempenho estão disponíveis para as versões 01.002.001 e 01.002.002 (PPSA38500).

## GTA VI — Modo Qualidade | 1260p / 60 FPS
Prioriza a qualidade visual, com resolução interna nominal de 1260p (58,33% de 4K) e alvo de renderização de 60 FPS.

- Texturas e decalques em Ultra.
- Texture Streaming e Imposter Quality em Ultra.
- Filtro anisotrópico 16x e TexLodScale Global 1,10.
- POM, terreno, Subsurface Scattering, LodScale e Mip Bias originais.
- **PS5 Base:** ajustes experimentais de Ray Tracing: sombras direcionais e locais no nível mínimo (valor 0); RT LOD Light Shadows e RT Dynamic Shadows ativados.
- **PS5 Pro:** Ray Tracing original preservado, com reconstrução PSSR mantida e escala interna nominal de 1260p.

## GTA VI — Modo Desempenho | 1080p / 60 FPS
Prioriza a fluidez, com resolução interna nominal de 1080p (50% de 4K) e alvo de renderização de 60 FPS.

- Texturas e decalques em Ultra.
- Texture Streaming, Terrain Quality, Imposter Quality e Subsurface Scattering em High.
- Filtro anisotrópico 16x e TexLodScale Global 1,10.
- POM, LodScale, Mip Bias e Sharpen originais.
- **PS5 Base:** Ray Tracing original preservado.
- **PS5 Pro:** BVH Quality em High para aliviar o custo do Ray Tracing; demais parâmetros de RT originais preservados. Reconstrução PSSR mantida, com escala interna nominal de 1080p.

## Recursos integrados aos dois modos

- **Câmera em primeira pessoa:** pressione **R3 + direcional esquerdo** para acionar o comando experimental de câmera.
- **Remoção de restrições regionais:** ajuste experimental integrado.
- **Motion Blur desativado.**
- Vinheta e bordas escuras originais preservadas.
- Detecção experimental de PS5 Base/Pro no mesmo MC4; TAA2U no Base e algoritmo PSSR original no Pro, com destino nominal de reconstrução em 4K.
- Alvo interno de 60 FPS e ajustes de temporização/VideoOut, incluindo intervalo interno de aproximadamente 8,33 ms (120 Hz). Não é uma imposição direta de 120 Hz à saída HDMI; a frequência efetiva depende da TV e da negociação de vídeo do PS5.

## Comparativo dos modos

| Configuração | Qualidade | Desempenho |
|---|---|---|
| Resolução interna nominal | 1260p | 1080p |
| Escala de renderização | 58,33% | 50% |
| Alvo de renderização | 60 FPS | 60 FPS |
| Texturas / decalques | Ultra | Ultra |
| Texture Streaming | Ultra | High |
| Imposter Quality | Ultra | High |
| Terrain Quality | Original | High |
| Subsurface Scattering | Original | High |
| Filtro anisotrópico | 16x | 16x |
| TexLodScale Global | 1,10 | 1,10 |
| Mip Bias | Original | Original |
| Motion Blur | OFF | OFF |
| PSSR (Pro) | Original | Original |
| BVH (Pro) | Original | High |
| Ray Tracing (Base) | Ajustes de sombras | Original |
| Primeira pessoa | R3 + esquerda | R3 + esquerda |

## Patches incluídos no ELF

| Jogo | Versão | Patch |
|---|---|---|
| GTA VI | 01.002.001 | Qualidade — Base + Pro |
| GTA VI | 01.002.001 | Desempenho — Base + Pro |
| GTA VI | 01.002.002 | Qualidade — Base + Pro |
| GTA VI | 01.002.002 | Desempenho — Base + Pro |
| 007 First Light (PPSA11386) | 01.018.000 | 60 FPS |

## Atualizações do aplicativo

- Quatro MC4 híbridos mais recentes do GTA VI integrados diretamente ao ELF; arquivos legados removidos do build.
- Patch do 007 First Light preservado.
- Correção do erro 403 na atualização da lista de patches.
- Integração de repositórios, importação MC4/JSON/XML, menu FPS e Force Close GTA VI mantidos.
- Prevenção de duplicatas no banco embutido. Os arquivos já existentes no console são preservados; utilize a atualização pelo app para substituir arquivos antigos de mesmo nome.
- [Patches oficiais disponíveis separadamente](https://github.com/gustalhenri16/fps-global-releases/tree/main/patchs/cheats/mc4).

## Instalação

Feche o jogo e o payload anterior. Envie o ELF pelo loader compatível com o PS5 desbloqueado e abra a interface do FPS Global. Selecione apenas um modo de GTA VI compatível com a versão instalada.

## Créditos e validação

Patches e integração: **by gusta**. Câmera e ajuste regional: **ZiZc3**. Referências: **OverkillLabs3** e **holidayjesus/ViceTuner**.

Compilação e integridade dos MC4/ELF verificadas. Os valores de configuração são extraídos dos patches; resolução, FPS, câmera e efeitos gráficos efetivos dependem de validação no console. 60 FPS é um alvo, não uma garantia de desempenho. Não utilizar em partidas online.
