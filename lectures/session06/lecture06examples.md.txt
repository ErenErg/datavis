---
id: litvis

narrative-schemas:
  - ../../lectures/narrative-schemas/teaching.yml

elm:
  dependencies:
    gicentre/elm-vegalite: latest
---

@import "../../lectures/css/datavis.less"

```elm {l=hidden}
import VegaLite exposing (..)
```

```elm {l}
cyclehireData : Data
cyclehireData =
    dataFromUrl "https://gicentre.github.io/data/bicycleHiresLondon.csv" []
```

```elm {l v interactive highlight=[4-6,15,17]}
parameterExample1 : Spec
parameterExample1 =
    let
        ps =
            params
                << param "circleSize" [ paValue (num 10) ]

        enc =
            encoding
                << position X [ pName "NumberOfHires", pQuant ]
                << position Y [ pName "AvHireTime", pQuant ]
    in
    toVegaLite
        [ cyclehireData
        , ps []
        , enc []
        , point [ maNumExpr "circleSize" maSize ]
        ]
```
