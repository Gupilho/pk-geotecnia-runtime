# PK Geotecnia: pacote do cálculo do FS

Este repositório só distribui o **pacote do cálculo do fator de segurança** usado pelo plugin PK Geotecnia
(Civil 3D, Parametrik). Ele não tem código do plugin.

O plugin calcula o FS com o [XSLOPE](https://xslope.org) (Apache 2.0), que roda em Python. O plugin chega ao
cliente como uma DLL só, e o Python com o XSLOPE não cabe nela. Por isso, na primeira vez que o FS é calculado,
o plugin pergunta e baixa este pacote uma vez para `%LOCALAPPDATA%\Parametrik\pk-geotecnia\runner\`. Não precisa
de administrador.

## O que tem no pacote

- Python 3.12.10 embeddable para Windows x64, da python.org, sem alteração;
- XSLOPE e as dependências nas versões exatas do `requirements.lock` deste release, instaladas de wheels
  binários do PyPI;
- `runtime.json`, que identifica o pacote.

Os testes dos pacotes, os executáveis de linha de comando e os `.pyc` foram retirados para o pacote ficar
menor. Os `.pyc` são gerados na primeira execução.

## Segurança

Cada versão do plugin traz gravados o endereço, o tamanho e o **SHA-256** do pacote que usa. Um arquivo que
não confere é recusado antes de ser instalado. O valor de cada pacote está nas notas do release.

Para conferir à mão, no PowerShell:

```powershell
Get-FileHash .\pkgeo-runtime-<id>.zip -Algorithm SHA256
```

## Versões

O nome do release é `xslope-<versão>-py<python>-r<revisão>`. Um XSLOPE novo gera um pacote novo, que só
entra numa versão do plugin depois de conferido contra os resultados de referência. Os pacotes antigos
continuam publicados, para as versões do plugin que ainda os usam.

## Redes que bloqueiam o download

Baixe o `.zip` do release em outro computador e use **Instalar de um arquivo…** na janela que o plugin abre.
O arquivo passa pela mesma conferência do SHA-256.

## Licenças

O pacote só redistribui software de terceiros, sem alterações, cada um com a sua licença. Os textos das
licenças vão dentro do pacote: `python\LICENSE.txt` e as pastas `*.dist-info` de cada biblioteca.

| Componente | Versão | Licença |
|---|---|---|
| Python | 3.12.10 | PSF License |
| xslope | 1.0.9 | Apache-2.0 |
| numpy | 2.5.5 | BSD-3-Clause (e componentes 0BSD, MIT, Zlib, CC0) |
| scipy | 1.18.1 | BSD-3-Clause |
| pandas | 3.1.1 | BSD-3-Clause |
| matplotlib | 3.11.2 | Matplotlib License (baseada na PSF) |
| shapely | 2.2.0 | BSD-3-Clause |
| openpyxl | 3.1.5 | MIT |
| et_xmlfile | 2.0.0 | MIT |
| fonttools | 4.68.0 | MIT |
| pillow | 13.0.0 | MIT-CMU |
| contourpy | 1.4.0 | BSD-3-Clause |
| cycler | 0.12.1 | BSD-3-Clause |
| kiwisolver | 1.5.1 | BSD-3-Clause |
| lxml | 6.1.3 | BSD-3-Clause |
| python-dateutil | 4.0.0 | BSD-3-Clause |
| python-docx | 1.2.0 | MIT |
| packaging | 26.3 | Apache-2.0 OR BSD-2-Clause |
| pyparsing | 3.3.3 | MIT |
| tabulate | 0.10.0 | MIT |
| typing_extensions | 4.16.0 | PSF-2.0 |
| tzdata | 2026.6 | Apache-2.0 |
