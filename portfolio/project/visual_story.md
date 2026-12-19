---
id: litvis

narrative-schemas:
  - ../../lectures/narrative-schemas/project.yml

elm:
  dependencies:
    gicentre/elm-vegalite: latest
    gicentre/tidy: latest
---

@import "../../lectures/css/datavis.less"

```elm {l=hidden}
import Tidy exposing (..)
import VegaLite exposing (..)
```

# London on the Move: How Public Transport Demand Has Changed

{(whoami|}
Eren Erguvan
eren.erguvan@city.ac.uk
{|whoami)}

Introduction to motivate the reader here.

## 1. How has transport demand changed since 2010?

```elm {v interactive}
rq1Demand : Spec
rq1Demand =
    let
        data =
            dataFromUrl
                "https://raw.githubusercontent.com/ErenErg/datavis/refs/heads/main/portfolio/project/data/tfl_rq1_rq2_clean.csv"
                []

        enc =
            encoding
                << position X
                    [ pName "Date", pTemporal, pTitle "Year" ]
                << position Y
                    [ pName "JourneysPerDayMillions", pQuant, pTitle "Daily journeys (millions)" ]
                << color [ mName "Mode", mNominal, mTitle "Transport mode" ]
                << tooltips
                    [ [ tName "Date", tTemporal ]
                    , [ tName "Mode", tNominal ]
                    , [ tName "JourneysPerDayMillions", tQuant, tTitle "Daily journeys (millions)" ]
                    ]
    in
    toVegaLite
        [ title "Daily public transport journeys by mode, 2010–2026" []
        , width 650
        , height 340
        , data
        , enc []
        , line []
        ]
```

_key takeaways or insights from visualisation 1 here._

## 2. How has each mode recovered following COVID-19?

```elm {v interactive}
rq2Recovery : Spec
rq2Recovery =
    let
        data =
            dataFromUrl
                "https://raw.githubusercontent.com/ErenErg/datavis/refs/heads/main/portfolio/project/data/tfl_rq1_rq2_clean.csv"
                []

        trans =
            transform
                << filter (fiExpr "year(toDate(datum.Date)) >= 2018")

        enc =
            encoding
                << position X
                    [ pName "Date", pTemporal, pTitle "Year" ]
                << position Y
                    [ pName "RecoveryIndex2018_19", pQuant, pTitle "Index (2018/19 = 100)" ]
                << color [ mName "Mode", mNominal, mTitle "Transport mode" ]
                << tooltips
                    [ [ tName "Date", tTemporal ]
                    , [ tName "Mode", tNominal ]
                    , [ tName "RecoveryIndex2018_19", tQuant, tTitle "Recovery index" ]
                    ]

        modeLines =
            asSpec
                [ enc []
                , line []
                ]

        benchmark =
            asSpec
                [ (encoding << position Y [ pDatum (num 100) ]) []
                , rule [ maColor "gray", maStrokeDash [ 5, 5 ] ]
                ]
    in
    toVegaLite
        [ title "Recovery against pre-pandemic demand (2018/19 = 100)" []
        , width 650
        , height 340
        , data
        , trans []
        , layer [ modeLines, benchmark ]
        ]
```

_key takeaways or insights from visualisation 2 here._

## Third Research Question here

_Visualisation 3 here._

_key takeaways or insights from visualisation 3 here._

_Final wrap up here._

{(references|}

{|references)}
