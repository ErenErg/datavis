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

# Your Story Title Here

{(whoami|}
Eren Erguvan
eren.erguvan@city.ac.uk
{|whoami)}

Introduction to motivate the reader here.

## First Research Question here

```elm {l v interactive}

rq1TransportTrends : Spec
rq1TransportTrends =
    let
        data =
            dataFromUrl
                "https://raw.githubusercontent.com/ErenErg/datavis/refs/heads/main/portfolio/project/data/tfl_rq1_rq2_clean.csv"
                []

        enc =
            encoding
                << position X
                    [ pName "Date"
                    , pTemporal
                    , pTitle "Year"
                    ]
                << position Y
                    [ pName "JourneysPerDayMillions"
                    , pQuant
                    , pTitle "Average daily journeys (millions)"
                    ]
                << color
                    [ mName "Mode"
                    , mNominal
                    ]
                << tooltips
                    [ [ tName "Date", tTemporal ]
                    , [ tName "Mode", tNominal ]
                    , [ tName "JourneysPerDayMillions", tQuant ]
                    ]
    in
    toVegaLite
        [ title "London Public Transport Demand Since 2010" []
        , width 650
        , height 350
        , data
        , enc []
        , line []
        ]
```

_key takeaways or insights from visualisation 1 here._

## Second Research Question here

```elm {l v interactive}
rq2Recovery : Spec
rq2Recovery =
    let
        data =
            dataFromUrl
                "https://raw.githubusercontent.com/ErenErg/datavis/refs/heads/main/portfolio/project/data/tfl_rq1_rq2_clean.csv"
                []

        enc =
            encoding
                << position X
                    [ pName "Date"
                    , pTemporal
                    , pTitle "Year"
                    ]
                << position Y
                    [ pName "RecoveryIndex2018_19"
                    , pQuant
                    , pTitle "Demand index (2018/19 = 100)"
                    ]
                << color
                    [ mName "Mode"
                    , mNominal
                    ]
                << tooltips
                    [ [ tName "Date", tTemporal ]
                    , [ tName "Mode", tNominal ]
                    , [ tName "RecoveryIndex2018_19", tQuant ]
                    ]
    in
    toVegaLite
        [ title "Public Transport Recovery Compared with 2018/19" []
        , width 650
        , height 350
        , data
        , enc []
        , line []
        ]
```

_key takeaways or insights from visualisation 2 here._

## Third Research Question here

_Visualisation 3 here._

_key takeaways or insights from visualisation 3 here._

_Final wrap up here._

{(references|}

{|references)}
