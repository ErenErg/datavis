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
rq4StationMap : Spec
rq4StationMap =
    let
        stations =
            dataFromUrl "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq4_station_demand_2024.csv" []

        locations =
            transform
                << calculateAs "(datum.station == \"Waterloo LU\" ? -0.1143 : (datum.station == \"King's Cross St. Pancras\" ? -0.1238 : (datum.station == \"Victoria LU\" ? -0.1447 : (datum.station == \"Liverpool Street LU\" ? -0.0823 : (datum.station == \"London Bridge LU\" ? -0.0864 : (datum.station == \"Paddington TfL\" ? -0.1755 : (datum.station == \"Stratford\" ? -0.0042 : (datum.station == \"Oxford Circus\" ? -0.1415 : (datum.station == \"Farringdon\" ? -0.1053 : (datum.station == \"Angel\" ? -0.1058 : (datum.station == \"Oakwood\" ? -0.1318 : (datum.station == \"Roding Valley\" ? 0.0439 : (datum.station == \"Chigwell\" ? 0.0755 : (datum.station == \"Grange Hill\" ? 0.0923 : (datum.station == \"North Ealing\" ? -0.2887 : (datum.station == \"Theydon Bois\" ? 0.1033 : null))))))))))))))))" "longitude"
                << calculateAs "(datum.station == \"Waterloo LU\" ? 51.5036 : (datum.station == \"King's Cross St. Pancras\" ? 51.5308 : (datum.station == \"Victoria LU\" ? 51.4965 : (datum.station == \"Liverpool Street LU\" ? 51.5178 : (datum.station == \"London Bridge LU\" ? 51.5052 : (datum.station == \"Paddington TfL\" ? 51.5154 : (datum.station == \"Stratford\" ? 51.5416 : (datum.station == \"Oxford Circus\" ? 51.515 : (datum.station == \"Farringdon\" ? 51.5203 : (datum.station == \"Angel\" ? 51.5322 : (datum.station == \"Oakwood\" ? 51.6476 : (datum.station == \"Roding Valley\" ? 51.6171 : (datum.station == \"Chigwell\" ? 51.6177 : (datum.station == \"Grange Hill\" ? 51.6132 : (datum.station == \"North Ealing\" ? 51.5175 : (datum.station == \"Theydon Bois\" ? 51.6717 : null))))))))))))))))" "latitude"
                << filter (fiExpr "isValid(datum.latitude) && isValid(datum.longitude)")
                << calculateAs "datum.station == 'Oakwood' ? 'Oakwood' : datum.station == 'Angel' ? 'Angel' : 'Other stations'" "highlight"
                << calculateAs "datum.annualised_entries_exits / 1000000" "annual_millions"

        enc =
            encoding
                << position X [ pName "longitude", pQuant, pTitle "Longitude · west to east" ]
                << position Y [ pName "latitude", pQuant, pTitle "Latitude · south to north" ]
                << size [ mName "annual_millions", mQuant, mTitle "Annual journeys (millions)" ]
                << color [ mName "highlight", mNominal, mTitle "Stations" ]
                << tooltips
                    [ [ tName "station", tNominal, tTitle "Station" ]
                    , [ tName "annual_millions", tQuant, tTitle "Entries + exits (millions)" ]
                    , [ tName "latitude", tQuant ]
                    , [ tName "longitude", tQuant ]
                    ]
    in
    toVegaLite
        [ title "LONDON, BY STATION DEMAND  |  selected examples" []
        , width 690, height 390
        , stations
        , locations []
        , enc []
        , circle [ maOpacity 0.74 ]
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
                << position Y [ pName "station", pNominal, pSort [ soByChannel chX, soDescending ], pTitle "Station" ]
                << position X [ pName "annual_millions", pQuant, pTitle "Annual entries + exits (millions)" ]
                << tooltips
                    [ [ tName "station", tNominal ]
                    , [ tName "annual_millions", tQuant, tTitle "Million journeys" ]
                    ]

        busiestChart =
            asSpec
                [ title "10 BUSIEST" []
                , width 530, height 280
                , busiest []
                , enc []
                , bar [ maColor "#234e80" ]
                ]

        quietestChart =
            asSpec
                [ title "5 QUIETEST" []
                , width 530, height 180
                , quietest []
                , enc []
                , bar [ maColor "#168c88" ]
                ]
    in
    toVegaLite [ stations, vConcat [ busiestChart, quietestChart ] ]
```

_key takeaways or insights from visualisation 4 here._

## 5. Comparing Passenger Demand at Oakwood and Angel

```elm {v interactive}
rq5WeekHeatmaps : Spec
rq5WeekHeatmaps =
    let
        numbat =
            dataFromUrl "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq5_oakwood_angel_numbat_2024.csv" []

        entryOnly =
            transform
                << filter (fiExpr "datum.direction == 'entry'")
                << calculateAs "toNumber(substring(datum.time, 0, 2)) + toNumber(substring(datum.time, 3, 5)) / 60 + (toNumber(substring(datum.time, 0, 2)) < 5 ? 24 : 0)" "hour"

        heatEnc =
            encoding
                << position X [ pName "hour", pOrdinal, pTitle "Time of day · 05:00 to 04:45" ]
                << position Y [ pName "day_type", pNominal, pTitle "Day type" ]
                << color [ mName "modelled_passengers", mQuant, mTitle "Modelled entries / 15 min" ]
                << tooltips
                    [ [ tName "station", tNominal ]
                    , [ tName "day_type", tNominal ]
                    , [ tName "time", tNominal ]
                    , [ tName "modelled_passengers", tQuant, tTitle "Estimated entries" ]
                    ]

        oakwood =
            asSpec
                [ title "OAKWOOD  |  north London" []
                , width 690, height 145
                , (transform << filter (fiExpr "datum.station == 'Oakwood'")) []
                , heatEnc []
                , rect []
                ]

        angel =
            asSpec
                [ title "ANGEL  |  inner London" []
                , width 690, height 145
                , (transform << filter (fiExpr "datum.station == 'Angel'")) []
                , heatEnc []
                , rect []
                ]
    in
    toVegaLite [ numbat, entryOnly [], vConcat [ oakwood, angel ] ]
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
                [ title "OAKWOOD  |  typical Tue–Thu" []
                , width 690, height 190
                , (transform << filter (fiExpr "datum.station == 'Oakwood'")) []
                , lineEnc []
                , line [ maStrokeWidth 3 ]
                ]

        angel =
            asSpec
                [ title "ANGEL  |  typical Tue–Thu" []
                , width 690, height 190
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

        enc =
            encoding
                << position X [ pName "month", pOrdinal, pTitle "Month of 2024" ]
                << position Y [ pName "total_taps", pQuant, pAggregate opMean, pTitle "Mean daily entries + exits" ]
                << color [ mName "station", mNominal, mTitle "Station" ]
                << tooltips
                    [ [ tName "station", tNominal ]
                    , [ tName "month", tNominal ]
                                        ]
    in
    toVegaLite
        [ title "MONTHLY RHYTHM  |  observed 2024 mean daily station demand" []
        , width 690, height 285
        , footfall
        , in2024 []
        , enc []
        , line [ maStrokeWidth 3 ]
        ]
```

_key takeaways or insights from visualisation 5 here._

_Final wrap up here._

{(references|}

{|references)}
