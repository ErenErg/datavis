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

## 3. Underground and bus demand during the March 2022 strikes

```elm {v interactive}
rq3StrikeTimeline : Spec
rq3StrikeTimeline =
    let
        journeyData =
            dataFromUrl "https://raw.githubusercontent.com/ErenErg/datavis/refs/heads/main/portfolio/project/data/rq3_march2022_window.csv"
                [ parse [ ( "date", foDate "%Y-%m-%d" ) ] ]

        strikeFilter =
            transform
                << filter (fiExpr "datum.strike == 'Yes'")

        tubeEnc =
            encoding
                << position X [ pName "date", pTemporal, pTitle "Date (2022)" ]
                << position Y [ pName "tube_millions", pQuant, pTitle "Tube journeys (millions)" ]

        busEnc =
            encoding
                << position X [ pName "date", pTemporal, pTitle "Date (2022)" ]
                << position Y [ pName "bus_millions", pQuant, pTitle "Bus journeys (millions)" ]

        tubeSpec =
            asSpec
                [ width 720
                , height 180
                , layer
                    [ asSpec [ tubeEnc [], line [ maColor "#2677a9", maStrokeWidth 2.5 ] ]
                    , asSpec [ strikeFilter [], tubeEnc [], point [ maColor "#be3545", maSize 105 ] ]
                    ]
                ]

        busSpec =
            asSpec
                [ width 720
                , height 180
                , layer
                    [ asSpec [ busEnc [], line [ maColor "#317e67", maStrokeWidth 2.5 ] ]
                    , asSpec [ strikeFilter [], busEnc [], point [ maColor "#be3545", maSize 105 ] ]
                    ]
                ]
    in
    toVegaLite [ journeyData, vConcat [ tubeSpec, busSpec ] ]
```

_key takeaways or insights from visualisation 3 here._

## 4. London's busiest and quietest Underground stations (2024)

```elm {v interactive}
rq4StationRanking : Spec
rq4StationRanking =
    let
        stationData =
            dataFromUrl "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq4_station_demand_2024.csv" []

        busiestTransform =
            transform
                << filter (fiExpr "datum.annualised_entries_exits >= 39529654")
                << calculateAs "datum.annualised_entries_exits / 1000000" "annual_millions"

        quietestTransform =
            transform
                << filter (fiExpr "datum.annualised_entries_exits <= 708953")
                << calculateAs "datum.annualised_entries_exits / 1000000" "annual_millions"

        enc =
            encoding
                << position Y
                    [ pName "station"
                    , pNominal
                    , pSort [ soByChannel chX, soDescending ]
                    , pTitle "Station"
                    ]
                << position X
                    [ pName "annual_millions"
                    , pQuant
                    , pTitle "Annual entries + exits (millions)"
                    ]

        biggest =
            asSpec
                [ width 520
                , height 290
                , stationData
                , busiestTransform []
                , enc []
                , bar [ maColor "#246a9b" ]
                ]

        smallest =
            asSpec
                [ width 520
                , height 190
                , stationData
                , quietestTransform []
                , enc []
                , bar [ maColor "#9d6eaf" ]
                ]
    in
    toVegaLite [ vConcat [ biggest, smallest ] ]
```

_key takeaways or insights from visualisation 4 here._

## 5. Comparing Passenger Demand at Oakwood and Angel

_key takeaways or insights from visualisation 5 here._

_Final wrap up here._

{(references|}

{|references)}
