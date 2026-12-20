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
        journeys =
            dataFromUrl "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/tfl_rq1_rq2_clean.csv" []

        modeEncoding =
            encoding
                << position X [ pName "Date", pTemporal, pTitle "Year" ]
                << position Y [ pName "JourneysPerDayMillions", pQuant, pTitle "Journeys per day (millions)" ]
                << tooltips
                    [ [ tName "Mode", tNominal ]
                    , [ tName "Date", tTemporal ]
                    , [ tName "JourneysPerDayMillions", tQuant, tTitle "Journeys (millions)" ]
                    ]

        busChart =
            asSpec
                [ title "BUS" []
                , width 315, height 175
                , (transform << filter (fiExpr "indexof(lower(datum.Mode), 'bus') >= 0")) []
                , modeEncoding []
                , line [ maColor "#c84a45", maStrokeWidth 2.8 ]
                ]

        tubeChart =
            asSpec
                [ title "UNDERGROUND" []
                , width 315, height 175
                , (transform << filter (fiExpr "indexof(lower(datum.Mode), 'underground') >= 0 || indexof(lower(datum.Mode), 'tube') >= 0")) []
                , modeEncoding []
                , line [ maColor "#234e80", maStrokeWidth 2.8 ]
                ]

        dlrChart =
            asSpec
                [ title "DLR" []
                , width 315, height 175
                , (transform << filter (fiExpr "indexof(lower(datum.Mode), 'dlr') >= 0")) []
                , modeEncoding []
                , line [ maColor "#168c88", maStrokeWidth 2.8 ]
                ]

        overgroundChart =
            asSpec
                [ title "OVERGROUND" []
                , width 315, height 175
                , (transform << filter (fiExpr "indexof(lower(datum.Mode), 'overground') >= 0")) []
                , modeEncoding []
                , line [ maColor "#e89a36", maStrokeWidth 2.8 ]
                ]
    in
    toVegaLite [ journeys, vConcat [ asSpec [ hConcat [ busChart, tubeChart ] ], asSpec [ hConcat [ dlrChart, overgroundChart ] ] ] ]
```

_key takeaways or insights from visualisation 1 here._

## 2. How has each mode recovered following COVID-19?

```elm {v interactive}
rq2Recovery : Spec
rq2Recovery =
    let
        journeys =
            dataFromUrl "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/tfl_rq1_rq2_clean.csv" []

        recent =
            transform << filter (fiExpr "year(toDate(datum.Date)) >= 2018")

        enc =
            encoding
                << position X [ pName "Date", pTemporal, pTitle "Year" ]
                << position Y [ pName "RecoveryIndex2018_19", pQuant, pTitle "Recovery index · 2018/19 = 100" ]
                << color [ mName "Mode", mNominal, mTitle "Transport mode" ]
                << tooltips
                    [ [ tName "Date", tTemporal ]
                    , [ tName "Mode", tNominal ]
                    , [ tName "RecoveryIndex2018_19", tQuant, tTitle "Recovery index" ]
                    ]

        trajectories = asSpec [ enc [], line [ maStrokeWidth 3 ] ]

        baseline =
            asSpec
                [ (encoding << position Y [ pDatum (num 100) ]) []
                , rule [ maColor "#4c5b69", maStrokeDash [ 7, 5 ], maStrokeWidth 2 ]
                ]
    in
    toVegaLite
        [ title "RECOVERY MONITOR  |  100 = pre-pandemic demand" []
        , width 690, height 330
        , journeys
        , recent []
        , layer [ trajectories, baseline ]
        ]
```

_key takeaways or insights from visualisation 2 here._

## 3. Underground and bus demand during the March 2022 strikes

```elm {v interactive}
rq3StrikeTimeline : Spec
rq3StrikeTimeline =
    let
        journeys =
            dataFromUrl "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq3_march2022_window.csv"
                [ parse [ ( "date", foDate "%Y-%m-%d" ) ] ]

        dates = transform << filter (fiExpr "datum.strike == 'Yes'")

        tubeEnc =
            encoding
                << position X [ pName "date", pTemporal, pTitle "February–March 2022" ]
                << position Y [ pName "tube_millions", pQuant, pTitle "Tube journeys · millions" ]
                << tooltips [ [ tName "date", tTemporal ], [ tName "tube_millions", tQuant ], [ tName "strike", tNominal ] ]

        busEnc =
            encoding
                << position X [ pName "date", pTemporal, pTitle "February–March 2022" ]
                << position Y [ pName "bus_millions", pQuant, pTitle "Bus journeys · millions" ]
                << tooltips [ [ tName "date", tTemporal ], [ tName "bus_millions", tQuant ], [ tName "strike", tNominal ] ]

        tubePanel =
            asSpec
                [ title "UNDERGROUND  |  strike days in coral" []
                , width 690, height 170
                , layer
                    [ asSpec [ tubeEnc [], line [ maColor "#234e80", maStrokeWidth 3 ] ]
                    , asSpec [ dates [], tubeEnc [], point [ maColor "#ef5251", maSize 160 ] ]
                    ]
                ]

        busPanel =
            asSpec
                [ title "BUS  |  same dates" []
                , width 690, height 170
                , layer
                    [ asSpec [ busEnc [], line [ maColor "#c84a45", maStrokeWidth 3 ] ]
                    , asSpec [ dates [], busEnc [], point [ maColor "#ef5251", maSize 160 ] ]
                    ]
                ]
    in
    toVegaLite [ journeys, vConcat [ tubePanel, busPanel ] ]
```

```elm {v interactive}
rq3StrikeEffect : Spec
rq3StrikeEffect =
    let
        comparison =
            dataFromUrl "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq3_march2022_strike_comparison.csv" []

        enc =
            encoding
                << position Y [ pName "mode", pNominal, pTitle "Transport mode" ]
                << position X [ pName "percent_change_vs_controls", pQuant, pTitle "Change relative to comparison weekdays (%)" ]
                << color [ mName "mode", mNominal, mTitle "Mode" ]
                << tooltips
                    [ [ tName "strike_date", tNominal, tTitle "Strike date" ]
                    , [ tName "mode", tNominal ]
                    , [ tName "percent_change_vs_controls", tQuant, tTitle "Change (%)" ]
                    ]
    in
    toVegaLite
        [ title "STRIKE-DAY DIFFERENCE  |  Tube fell while buses rose" []
        , width 570, height 180
        , comparison
        , enc []
        , bar []
        ]
```

_key takeaways or insights from visualisation 3 here._

## 4. London's busiest and quietest Underground stations (2024)

```elm {v interactive}
rq4DemandLandscape : Spec
rq4DemandLandscape =
    let
        stations =
            dataFromUrl
                "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq4_station_demand_2024.csv"
                []

        prep =
            transform
                << calculateAs
                    "datum.annualised_entries_exits / 1000000"
                    "annual_millions"

        histogramEnc =
            encoding
                << position X
                    [ pName "annual_millions"
                    , pQuant
                    , pBin [ biMaxBins 15 ]
                    , pTitle "Annual entries and exits (millions)"
                    ]
                << position Y
                    [ pAggregate opCount
                    , pTitle "Number of stations"
                    ]
    in
    toVegaLite
        [ title "How is demand distributed across London's Underground stations?" []
        , width 590
        , height 260
        , stations
        , prep []
        , histogramEnc []
        , bar [ maColor "#397B9D", maOpacity 0.85 ]
        ]
```

```elm {v interactive}
rq4CaseStudyComparison : Spec
rq4CaseStudyComparison =
    let
        stations =
            dataFromUrl "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq4_station_demand_2024.csv" []

        focus =
            transform
                << filter (fiExpr "datum.station == 'Oakwood' || datum.station == 'Angel'")
                << calculateAs "datum.annualised_entries_exits / 1000000" "annual_millions"

        enc =
            encoding
                << position Y [ pName "station", pNominal, pTitle "" ]
                << position X [ pName "annual_millions", pQuant, pTitle "Annual entries and exits (millions)" ]
                << color [ mName "station", mNominal, mTitle "Station" ]
                << tooltips
                    [ [ tName "station", tNominal ]
                    , [ tName "annualised_entries_exits", tQuant, tTitle "Annual entries + exits" ]
                    ]
    in
    toVegaLite
        [ title "CASE STUDIES | 2024 station demand" []
        , width 590
        , height 95
        , stations
        , focus []
        , enc []
        , bar []
        ]
```

```elm {v interactive}
rq4StationRanking : Spec
rq4StationRanking =
    let
        stations =
            dataFromUrl "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq4_station_demand_2024.csv" []

        busiest =
            transform
                << filter (fiExpr "datum.annualised_entries_exits >= 39529654")
                << calculateAs "datum.annualised_entries_exits / 1000000" "annual_millions"

        quietest =
            transform
                << filter (fiExpr "datum.annualised_entries_exits <= 708953")
                << calculateAs "datum.annualised_entries_exits / 1000000" "annual_millions"

        enc =
            encoding
                << position Y
                    [ pName "station"
                    , pNominal
                    , pSort [ soByChannel chX, soDescending ]
                    , pTitle ""
                    ]
                << position X
                    [ pName "annual_millions", pQuant, pTitle "Annual entries + exits (millions)" ]
                << tooltips
                    [ [ tName "station", tNominal ]
                    , [ tName "annualised_entries_exits", tQuant, tTitle "2024 entries + exits" ]
                    ]

        mostChart =
            asSpec
                [ title "10 BUSIEST | highest 2024 station demand" []
                , width 590
                , height 250
                , busiest []
                , enc []
                , bar [ maColor "#176c91" ]
                ]

        leastChart =
            asSpec
                [ title "5 QUIETEST | lowest 2024 station demand" []
                , width 590
                , height 145
                , quietest []
                , enc []
                , bar [ maColor "#a8bfcd" ]
                ]
    in
    toVegaLite [ stations, vConcat [ mostChart, leastChart ] ]
```

_key takeaways or insights from visualisation 4 here._

## 5. Comparing Passenger Demand at Oakwood and Angel

```elm {v interactive}
rq5WeekHeatmaps : Spec
rq5WeekHeatmaps =
    let
        numbat =
            dataFromUrl "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq5_oakwood_angel_numbat_2024.csv" []

        blocks =
            transform
                << filter (fiExpr "datum.direction == 'entry'")
                << calculateAs "toNumber(substring(datum.time, 0, 2)) + toNumber(substring(datum.time, 3, 5)) / 60 + (toNumber(substring(datum.time, 0, 2)) < 5 ? 24 : 0)" "hour"
                << calculateAs "floor((datum.hour - 5) / 2) * 2 + 5" "time_block"
                << calculateAs "datum.day_type == 'MON' ? 1 : datum.day_type == 'TWT' ? 2 : datum.day_type == 'FRI' ? 3 : datum.day_type == 'SAT' ? 4 : 5" "day_order"

        heatEnc =
            encoding
                << position X
                    [ pName "time_block"
                    , pOrdinal
                    , pTitle "Two-hour start · 25/27 = after midnight"
                    ]
                << position Y [ pName "day_type", pNominal, pSort [ soByField "day_order" opMin, soAscending ], pTitle "Day type" ]
                << color
                    [ mName "modelled_passengers"
                    , mQuant
                    , mAggregate opMean
                    , mTitle "Mean entries / 15 min"
                    ]
                << tooltips
                    [ [ tName "day_type", tNominal ]
                    , [ tName "time_block", tOrdinal, tTitle "Two-hour block starts" ]
                    , [ tName "modelled_passengers", tQuant, tAggregate opMean, tTitle "Mean entries / 15 min" ]
                    ]

        oakwood =
            asSpec
                [ title "OAKWOOD  |  outer London" []
                , width 640, height 155
                , (transform << filter (fiExpr "datum.station == 'Oakwood'")) []
                , heatEnc []
                , rect []
                ]

        angel =
            asSpec
                [ title "ANGEL  |  inner London" []
                , width 640, height 155
                , (transform << filter (fiExpr "datum.station == 'Angel'")) []
                , heatEnc []
                , rect []
                ]
    in
    toVegaLite [ numbat, blocks [], vConcat [ oakwood, angel ] ]
```

```elm {v interactive}
rq5MidweekProfiles : Spec
rq5MidweekProfiles =
    let
        numbat =
            dataFromUrl "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq5_oakwood_angel_numbat_2024.csv" []

        midweek =
            transform
                << filter (fiExpr "datum.day_type == 'TWT'")
                << calculateAs "toNumber(substring(datum.time, 0, 2)) + toNumber(substring(datum.time, 3, 5)) / 60 + (toNumber(substring(datum.time, 0, 2)) < 5 ? 24 : 0)" "hour"

        lineEnc =
            encoding
                << position X [ pName "hour", pQuant, pTitle "Time of day · 24 = midnight" ]
                << position Y [ pName "modelled_passengers", pQuant, pTitle "Passengers / 15 min" ]
                << color [ mName "direction", mNominal, mTitle "Entry / exit" ]
                << tooltips
                    [ [ tName "station", tNominal ]
                    , [ tName "direction", tNominal ]
                    , [ tName "time", tNominal ]
                    , [ tName "modelled_passengers", tQuant, tTitle "Estimated passengers" ]
                    ]

        oakwood =
            asSpec
                [ title "OAKWOOD  |  morning entries and evening exits" []
                , width 640, height 225
                , (transform << filter (fiExpr "datum.station == 'Oakwood'")) []
                , lineEnc []
                , line [ maStrokeWidth 3 ]
                ]

        angel =
            asSpec
                [ title "ANGEL  |  morning arrivals and evening departures" []
                , width 640, height 225
                , (transform << filter (fiExpr "datum.station == 'Angel'")) []
                , lineEnc []
                , line [ maStrokeWidth 3 ]
                ]
    in
    toVegaLite [ numbat, midweek [], vConcat [ oakwood, angel ] ]
```

```elm {v interactive}
rq5ObservedMonthly : Spec
rq5ObservedMonthly =
    let
        footfall =
            dataFromUrl "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq5_oakwood_angel_daily.csv" []

        in2024 =
            transform << filter (fiExpr "datum.year == 2024 && datum.total_taps > 0")

        monthEnc =
            encoding
                << position X [ pName "month", pOrdinal, pTitle "Month of 2024" ]
                << position Y [ pName "total_taps", pQuant, pAggregate opMean, pTitle "Mean daily entries + exits" ]
                << tooltips
                    [ [ tName "station", tNominal ]
                    , [ tName "month", tOrdinal, tTitle "Month" ]
                    , [ tName "total_taps", tQuant, tAggregate opMean, tTitle "Monthly mean / day" ]
                    ]

        oakwood =
            asSpec
                [ title "OAKWOOD  |  observed monthly rhythm" []
                , width 640, height 150
                , (transform << filter (fiExpr "datum.station == 'Oakwood'")) []
                , monthEnc []
                , area [ maColor "#168c88", maOpacity 0.55 ]
                ]

        angel =
            asSpec
                [ title "ANGEL  |  observed monthly rhythm" []
                , width 640, height 150
                , (transform << filter (fiExpr "datum.station == 'Angel'")) []
                , monthEnc []
                , area [ maColor "#234e80", maOpacity 0.55 ]
                ]
    in
    toVegaLite [ footfall, in2024 [], vConcat [ oakwood, angel ] ]
```

_key takeaways or insights from visualisation 5 here._

_Final wrap up here._

{(references|}

{|references)}
