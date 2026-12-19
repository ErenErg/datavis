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

```elm {v interactive}
rq5DailyProfiles : Spec
rq5DailyProfiles =
    let
        stationData =
            dataFromUrl
                "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq5_oakwood_angel_numbat_2024.csv"
                []

        daySelector =
            params
                << param "selectedDay"
                    [ paValue (str "TWT")
                    , paBind
                        (ipSelect
                            [ inName "Day type: "
                            , inOptions [ "MON", "TWT", "FRI", "SAT", "SUN" ]
                            ]
                        )
                    ]

        commonTransform =
            transform
                << filter (fiExpr "datum.day_type == selectedDay")
                << calculateAs
                    "toNumber(substring(datum.time, 0, 2)) + toNumber(substring(datum.time, 3, 5)) / 60 + (toNumber(substring(datum.time, 0, 2)) < 5 ? 24 : 0)"
                    "hour"

        oakwoodFilter =
            transform
                << filter (fiExpr "datum.station == 'Oakwood'")

        angelFilter =
            transform
                << filter (fiExpr "datum.station == 'Angel'")

        chartEncoding =
            encoding
                << position X
                    [ pName "hour"
                    , pQuant
                    , pTitle "Time of day"
                    , pScale [ scDomain (doNums [ 5, 29 ]) ]
                    ]
                << position Y
                    [ pName "modelled_passengers"
                    , pQuant
                    , pTitle "Passengers per 15 minutes"
                    , pScale [ scZero True ]
                    ]
                << color
                    [ mName "direction"
                    , mNominal
                    , mTitle "Journey direction"
                    ]
                << tooltips
                    [ [ tName "station", tNominal, tTitle "Station" ]
                    , [ tName "day_type", tNominal, tTitle "Day type" ]
                    , [ tName "direction", tNominal, tTitle "Direction" ]
                    , [ tName "time", tNominal, tTitle "Time" ]
                    , [ tName "modelled_passengers", tQuant, tTitle "Estimated passengers" ]
                    ]

        oakwoodChart =
            asSpec
                [ title "OAKWOOD - Outer London" []
                , width 650
                , height 200
                , oakwoodFilter []
                , chartEncoding []
                , line [ maStrokeWidth 2.5 ]
                ]

        angelChart =
            asSpec
                [ title "ANGEL - Inner London" []
                , width 650
                , height 200
                , angelFilter []
                , chartEncoding []
                , line [ maStrokeWidth 2.5 ]
                ]
    in
    toVegaLite
        [ stationData
        , daySelector []
        , commonTransform []
        , vConcat [ oakwoodChart, angelChart ]
        ]
```

```elm {v interactive}
rq5ObservedDemand : Spec
rq5ObservedDemand =
    let
        stationData =
            dataFromUrl
                "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq5_oakwood_angel_daily.csv"
                [ parse [ ( "date", foDate "%Y-%m-%d" ) ] ]

        recentData =
            transform
                << filter
                    (fiExpr "year(datum.date) == 2024")

        chartEncoding =
            encoding
                << position X
                    [ pName "date"
                    , pTemporal
                    , pTitle "Date (2024)"
                    ]
                << position Y
                    [ pName "total_taps"
                    , pQuant
                    , pTitle "Daily entries and exits"
                    ]
                << color
                    [ mName "station"
                    , mNominal
                    , mTitle "Underground station"
                    ]
                << tooltips
                    [ [ tName "date", tTemporal, tTitle "Date" ]
                    , [ tName "station", tNominal, tTitle "Station" ]
                    , [ tName "entries", tQuant, tTitle "Entries" ]
                    , [ tName "exits", tQuant, tTitle "Exits" ]
                    , [ tName "total_taps", tQuant, tTitle "Total entries and exits" ]
                    ]
    in
    toVegaLite
        [ title "Observed passenger demand at Oakwood and Angel (2024)" []
        , width 660
        , height 300
        , stationData
        , recentData []
        , chartEncoding []
        , line [ maStrokeWidth 2 ]
        ]
```

_key takeaways or insights from visualisation 5 here._

_Final wrap up here._

{(references|}

{|references)}
