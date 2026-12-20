# studio-pro-runtimes

Programas compilados que as extensões do Studio Pro baixam e instalam.

Este repositório guarda só programas compilados. Nenhum código-fonte entra aqui: o código de cada programa fica no repositório do próprio programa.

## Regra da etiqueta

Cada programa, em cada versão, tem uma release própria, com a etiqueta `<programa>-v<versão>` (por exemplo, `zapmacro-v0.6.9`).

Uma release publicada não muda. Versão nova é release nova.

Os arquivos mantêm o nome com que foram gerados. Cada release traz um `SHA256SUMS.txt` com a impressão digital de cada arquivo, a mesma que o manifesto da extensão fixa.

## Releases

| Etiqueta | Programa | Extensão que usa |
|---|---|---|
| `zapmacro-v0.6.9` | zapmacro 0.6.9 | ZapMacro |
| `connect-devices-v0.3.0` | connect-devices 0.3.0 | Connect Devices |
| `background-remover-v0.1.0` | background-remover 0.1.0 (arquivos `removedor-de-fundo-*`) | Removedor de fundo |
| `models-helper-v0.3.0` | models-helper 0.3.0 | Local Models e Local Transcription |
| `arteficial-engine-v0.1.2` | arteficial-engine 0.1.2 (arquivos `arteficial-motor-*`) | Arteficial |
| `wa-control-v0.9.0` | wa-control 0.9.0 | WA Control |

## Ao criar uma release

Crie sempre com `--latest=false`. Este repositório guarda vários programas, e o selo "Latest" do GitHub apontaria um programa qualquer. Os manifestos apontam sempre a etiqueta exata, nunca `latest`.
