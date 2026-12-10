# Digital Image Processing Project

Projeto da disciplina de Processamento Digital de Imagens (PPGComp, UNIOESTE/UTFPR): base de imagens de frutas (ft-DB), anotação, data augmentation, normalização, segmentação e classificação. Todo o código está em `dip_project.ipynb`.

## Estrutura

```
database/                      base de imagens (o que vai no ft-DB.tar.gz)
├── apple/ banana/ ... guava/  uma pasta por classe com as imagens PNG
├── annotations/
│   ├── annotations.xml        bounding boxes (CVAT)
│   └── ground-truth.zip       polígonos do ground truth da segmentação (CVAT)
└── metadata.csv               metadados das imagens
results/                       gerado pelo notebook
├── segmentation/
│   ├── automatic/             máscaras da segmentação automática
│   └── manual/                máscaras do ground truth
└── features/features.csv      vetores de características (seção 6)
dip_project.ipynb
```

As imagens seguem o padrão `<CLASSID>-<SEQ>-<V1|V2>-<B|W>.png` (classe, instância, ângulo de visão, fundo preto ou branco).

## Download da base

O arquivo `ft-DB.tar.gz` é gerado pela célula "Compress the Database" do notebook e publicado na aba *Releases* do GitHub (ele não fica no repositório por causa do tamanho).
