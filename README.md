# Digital Image Processing Project

Projeto da disciplina de Processamento Digital de Imagens (PPGComp, UNIOESTE/UTFPR): base de imagens de frutas (ft-DB), anotação, data augmentation, normalização, segmentação e classificação. Todo o código está em `dip_project.ipynb`.

## Estrutura

```
database/                      base de imagens (o que vai no ft-DB.tar.gz)
├── apple/ banana/ ... guava/  uma pasta por classe com as imagens PNG (868 × 1156)
├── annotations/
│   ├── annotations.xml        bounding boxes (CVAT)
│   └── ground-truth.zip       polígonos do ground truth da segmentação (CVAT)
└── metadata.csv               metadados das imagens
results/                       gerado pelo notebook
├── segmentation/
│   ├── automatic/             máscaras da segmentação automática
│   └── manual/                máscaras do ground truth
└── features/features.csv      vetores de características (seção 6)
dist/                          ft-DB.tar.gz em partes de até 90 MB
dip_project.ipynb
```

As imagens têm 868 × 1156 pixels, reduzidas 4 vezes a partir das fotos originais (3472 × 4624); as anotações do CVAT continuam nas coordenadas das fotos originais. Elas seguem o padrão `<CLASSID>-<SEQ>-<V1|V2>-<B|W>.png` (classe, instância, ângulo de visão, fundo preto ou branco).

## Download da base

A base compactada (`ft-DB.tar.gz`, cerca de 24 MB) fica em `dist/`. O notebook divide o arquivo em partes de até 90 MB, porque o GitHub não aceita arquivos acima de 100 MB; com o tamanho atual da base, é uma parte só. Baixe as partes e junte-as:

- **Windows (cmd):** `copy /b dist\ft-DB.tar.gz.part-* ft-DB.tar.gz`
- **Linux / macOS:** `cat dist/ft-DB.tar.gz.part-* > ft-DB.tar.gz`
- **No notebook:** função `join_parts()`, da seção 1

Depois, extraia com `tar -xzf ft-DB.tar.gz`. As partes são geradas pela célula "Compress the Database (tar.gz)" do notebook, e o resultado é sempre o mesmo para a mesma base.
