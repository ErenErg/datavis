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

The TFL network carries millions of journeys, but demand is not constant across modes, stations or times of day. Especially after the COVID-19 pandemic produced a sharp interruption established travel patterns, while shorter disruptions such as industrial action, reveal how differently parts of the network respond. The visual story investigates those changes using Transport for London (TFL) journey statistics, station entry-and-exit estimates and NUMBAT typical-day profiles.

The investigation moves from the network-wide picture to individual places. It first compares demand across buses, the Underground, DLR and Overground, then examines post-pandemic recovery and the March 2022 Underground strikes. Finally, it explores differences between Underground stations and focuses on Oakwood and Angel. Two stations with very different levels and patterns of use. Interactive views let readers explore station groups, days and passenger movements. The datasets measure different things, so network journeys, annual station totals, observed daily taps and modelled NUMBAT estimates are interpreted separately.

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

What the network overview shows. All four transport modes experienced a sharp fall around 2020, followed by a recovery that differed in speed and extent. Bus and Underground journeys were already operating at much larger absolute volumes than DLR journeys, which makes a single shared vertical scale difficult to read. The four small multiples therefore emphasise each mode's own trajectory rather than implying that their separately scaled chart heights are directly comparable. The key question carried forward is not only whether passenger numbers returned, but whether they returned relative to pre-pandemic demand.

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

Recovery following COVID-19 has been uneven across the four transport modes. Indexing passenger demand against the 2018/19 baseline of 100 makes it easier to compare relative recovery despite differences in actual passenger volumes.

In the latest available reporting period, Overground recorded a recovery index of 101.1, followed by Underground at 93.1, buses at 78.8 and DLR at 77.2. This indicates that Overground had recovered beyond its pre-pandemic demand level, while the other three modes remained below their respective baselines.

The dashed reference line at 100 helps identify these differences. Factors such as changes in commuting habits, working patterns and transport services may have contributed to the different recovery rates. However, the data alone cannot establish their causes.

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

        prepared =
            transform
                << calculateAs
                    "datum.mode + ' - ' + datum.weekday"
                    "comparison_group"

        enc =
            encoding
                << position Y
                    [ pName "comparison_group"
                    , pNominal
                    , pTitle "Transport mode and strike day"
                    ]
                << position X
                    [ pName "percent_change_vs_controls"
                    , pQuant
                    , pTitle "Change relative to comparison weekdays (%)"
                    ]
                << color
                    [ mName "mode"
                    , mNominal
                    , mTitle "Transport mode"
                    ]
                << tooltips
                    [ [ tName "strike_date", tNominal, tTitle "Strike date" ]
                    , [ tName "mode", tNominal ]
                    , [ tName "percent_change_vs_controls", tQuant, tTitle "Change (%)" ]
                    ]
    in
    toVegaLite
        [ title "STRIKE-DAY DIFFERENCE | Tube fell while buses rose" []
        , width 570
        , height 200
        , comparison
        , prepared []
        , enc []
        , bar []
        ]
```

The March 2022 strikes demonstrate how passenger demand can change significantly during a short period of disruption.

Underground demand decreased by 93.53% on 1 March and 93.75% on 3 March compared with equivalent non-strike weekdays. Meanwhile, bus demand increased by 12.19% and 11.14%, respectively.

The aligned timelines provide context by showing demand before, during and after the strikes, while the percentage comparison makes the magnitude of these changes easier to understand.

These results suggest that buses may have provided an alternative during the Underground strikes. However, the data does not directly establish whether individual Underground passengers switched to buses. Other factors may also have influenced passenger demand.

## 4. London's busiest and quietest Underground stations (2024)

```elm {v interactive}
rq4StationExplorer : Spec
rq4StationExplorer =
    let
        stations =
            dataFromUrl
                "https://raw.githubusercontent.com/ErenErg/datavis/refs/heads/main/portfolio/project/data/rq4_station_demand_2024_updated.csv"
                []

        viewChoice =
            params
                << param "stationView"
                    [ paValue (str "10 busiest")
                    , paBind
                        (ipSelect
                            [ inName "Explore stations: "
                            , inOptions
                                [ "10 busiest"
                                , "5 quietest"
                                , "Oakwood and Angel"
                                ]
                            ]
                        )
                    ]

        prepared =
            transform
                << filter
                    (fiExpr
                        "(stationView == '10 busiest' && datum.annualised_entries_exits >= 39529654) || (stationView == '5 quietest' && datum.annualised_entries_exits <= 708953) || (stationView == 'Oakwood and Angel' && (datum.station == 'Oakwood' || datum.station == 'Angel'))"
                    )
                << calculateAs
                    "toNumber(datum.monday_entries) + toNumber(datum.monday_exits)"
                    "1 Monday"
                << calculateAs
                    "toNumber(datum.midweek_entries) + toNumber(datum.midweek_exits)"
                    "2 Tue–Thu"
                << calculateAs
                    "toNumber(datum.friday_entries) + toNumber(datum.friday_exits)"
                    "3 Friday"
                << calculateAs
                    "toNumber(datum.saturday_entries) + toNumber(datum.saturday_exits)"
                    "4 Saturday"
                << calculateAs
                    "toNumber(datum.sunday_entries) + toNumber(datum.sunday_exits)"
                    "5 Sunday"
                << foldAs
                    [ "1 Monday"
                    , "2 Tue–Thu"
                    , "3 Friday"
                    , "4 Saturday"
                    , "5 Sunday"
                    ]
                    "day_type"
                    "daily_passengers"

        heatmapEnc =
            encoding
                << position X
                    [ pName "day_type"
                    , pNominal
                    , pTitle "Representative day type"
                    , pAxis [ axLabelAngle 0 ]
                    ]
                << position Y
                    [ pName "station"
                    , pNominal
                    , pTitle "Station"
                    ]
                << color
                    [ mName "daily_passengers"
                    , mQuant
                    , mTitle "Daily entries + exits"
                    , mScale [ scScheme "blues" [] ]
                    ]
                << tooltips
                    [ [ tName "station", tNominal ]
                    , [ tName "day_type", tNominal ]
                    , [ tName "daily_passengers", tQuant ]
                    , [ tName "annualised_entries_exits", tQuant ]
                    ]

        stationHeatmap =
            asSpec
                [ title "STATION FINGERPRINTS | Typical daily demand in 2024" []
                , width 580
                , height 315
                , prepared []
                , heatmapEnc []
                , rect [ maStroke "white", maStrokeWidth 3 ]
                ]

        areaPrepared =
            transform
                << filter
                    (fiExpr
                        "datum.area == 'Inner London' || datum.area == 'Outer London'"
                    )
                << calculateAs
                    "datum.annualised_entries_exits / 1000000"
                    "annual_millions"

        areaEnc =
            encoding
                << position X
                    [ pName "area"
                    , pNominal
                    , pTitle "London area"
                    ]
                << position Y
                    [ pName "annual_millions"
                    , pQuant
                    , pAggregate opMean
                    , pTitle "Mean annual demand per station (millions)"
                    ]
                << color
                    [ mName "area"
                    , mNominal
                    , mTitle "London area"
                    ]
                << tooltips
                    [ [ tName "area", tNominal ]
                    , [ tName "annual_millions"
                      , tQuant
                      , tAggregate opMean
                      , tTitle "Average annual demand (millions)"
                      ]
                    ]

        areaComparison =
            asSpec
                [ title "INNER VS OUTER | Average annual station demand" []
                , width 580
                , height 190
                , areaPrepared []
                , areaEnc []
                , bar []
                ]
    in
    toVegaLite
        [ stations
        , viewChoice []
        , vConcat
            [ stationHeatmap
            , areaComparison
            ]
        ]
```

Passenger demand varies considerably across the Underground network. Waterloo and King's Cross St. Pancras record approximately 74.14 million and 73.89 million annualised entries and exits, respectively, compared with just 165,000 at Roding Valley.

The interactive heatmap allows readers to explore the busiest and quietest stations, alongside weekday and weekend demand patterns. Angel records 12.15 million annualised entries and exits, approximately 5.5 times Oakwood's 2.21 million.

Inner London stations average 13.67 million annualised entries and exits, compared with 3.95 million in Outer London. Mean demand is used to account for differences in station numbers, excluding stations outside Greater London. However, exceptionally busy stations may influence these averages, and geographical classifications require further verification.

These findings lead to a closer investigation of daily passenger patterns at Oakwood and Angel.

## 5. Comparing Passenger Demand at Oakwood and Angel

```elm {v interactive}
rq5PassengerExplorer : Spec
rq5PassengerExplorer =
    let
        numbat =
            dataFromUrl
                "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq5_oakwood_angel_numbat_2024.csv"
                []

        controls =
            params
                << param "rq5Station"
                    [ paValue (str "Both")
                    , paBind
                        (ipSelect
                            [ inName "Station: "
                            , inOptions [ "Both", "Oakwood", "Angel" ]
                            ]
                        )
                    ]
                << param "rq5Day"
                    [ paValue (str "TWT")
                    , paBind
                        (ipSelect
                            [ inName "Day: "
                            , inOptions [ "MON", "TWT", "FRI", "SAT", "SUN" ]
                            ]
                        )
                    ]
                << param "rq5Movement"
                    [ paValue (str "Both")
                    , paBind
                        (ipSelect
                            [ inName "Movement: "
                            , inOptions [ "Both", "entry", "exit" ]
                            ]
                        )
                    ]

        prepared =
            transform
                << filter
                    (fiExpr
                        "datum.day_type == rq5Day && (rq5Station == 'Both' || datum.station == rq5Station) && (rq5Movement == 'Both' || datum.direction == rq5Movement)"
                    )
                << calculateAs
                    "toNumber(substring(datum.time, 0, 2)) + toNumber(substring(datum.time, 3, 5)) / 60 + (toNumber(substring(datum.time, 0, 2)) < 5 ? 24 : 0)"
                    "hour"
                << calculateAs
                    "datum.station + ' / ' + (datum.direction == 'entry' ? 'Entries' : 'Exits')"
                    "series"

        enc =
            encoding
                << position X
                    [ pName "hour"
                    , pQuant
                    , pScale [ scDomain (doNums [ 5, 29 ]) ]
                    , pTitle "Time of day (24 = midnight)"
                    ]
                << position Y
                    [ pName "modelled_passengers"
                    , pQuant
                    , pScale [ scZero True ]
                    , pTitle "Modelled passengers per 15 minutes"
                    ]
                << color
                    [ mName "series"
                    , mNominal
                    , mTitle "Station / movement"
                    ]
                << tooltips
                    [ [ tName "station", tNominal, tTitle "Station" ]
                    , [ tName "day_type", tNominal, tTitle "Day type" ]
                    , [ tName "direction", tNominal, tTitle "Movement" ]
                    , [ tName "time", tNominal, tTitle "Time" ]
                    , [ tName "modelled_passengers", tQuant, tTitle "Modelled passengers / 15 min" ]
                    ]
    in
    toVegaLite
        [ title "THE COMMUTER PULSE | Explore 24 hours of station activity" []
        , width 650
        , height 290
        , numbat
        , controls []
        , prepared []
        , enc []
        , line [ maStrokeWidth 3 ]
        ]
```

```elm {v interactive}
rq5MonthlyIndex : Spec
rq5MonthlyIndex =
    let
        footfall =
            dataFromUrl
                "https://raw.githubusercontent.com/ErenErg/datavis/main/portfolio/project/data/rq5_oakwood_angel_daily.csv"
                []

        indexed =
            transform
                << filter (fiExpr "datum.year == 2024 && datum.total_taps > 0")
                << calculateAs
                    "datum.station == 'Angel' ? 100 * datum.total_taps / 32129.8064516129 : 100 * datum.total_taps / 6388.2258064516"
                    "january_index"

        enc =
            encoding
                << position X
                    [ pName "month"
                    , pOrdinal
                    , pTitle "Month of 2024"
                    ]
                << position Y
                    [ pName "january_index"
                    , pQuant
                    , pAggregate opMean
                    , pTitle "Monthly mean (January = 100)"
                    ]
                << color
                    [ mName "station"
                    , mNominal
                    , mTitle "Underground station"
                    ]
                << tooltips
                    [ [ tName "station", tNominal, tTitle "Station" ]
                    , [ tName "month", tOrdinal, tTitle "Month" ]
                    , [ tName "january_index", tQuant, tAggregate opMean, tTitle "Index (Jan = 100)" ]
                    ]

        traces =
            asSpec [ enc [], line [ maStrokeWidth 3 ] ]

        januaryReference =
            asSpec
                [ (encoding << position Y [ pDatum (num 100) ]) []
                , rule [ maColor "#929aa5", maStrokeDash [ 5, 5 ] ]
                ]
    in
    toVegaLite
        [ title "SEASONAL SHIFT | Mean daily demand relative to January 2024" []
        , width 650
        , height 210
        , footfall
        , indexed []
        , layer [ traces, januaryReference ]
        ]
```

I chose to compare Oakwood and Angel because they are both stations I regularly use. Oakwood is my local Underground station in outer North London, while Angel is closer to my university in inner London. After exploring the differences in annual passenger demand in RQ4, I wanted to investigate whether the two stations also have different travel patterns throughout the day.

The interactive Commuter Pulse highlights some interesting differences. During the typical midweek period, Oakwood has a clear morning peak in entries and an evening peak in exits. This may reflect commuters travelling towards central London in the morning and returning home later in the day. Angel, however, has considerably higher passenger activity and a different balance of entries and exits across the day. The interactive controls allow me to compare stations, days and passenger movements without overcrowding the visualisation.

The Seasonal Shift chart explores how demand changed throughout 2024. By setting January to 100 for each station, I can compare relative changes rather than absolute passenger numbers. It is important to recognise that the Commuter Pulse uses modelled NUMBAT estimates for typical days, while the Seasonal Shift uses observed daily passenger counts. Although both provide useful insights, their figures cannot be directly compared.

### Conclusion - London on the Move

This investigation has shown how public transport demand in London has changed over time and how these changes differ across transport modes and Underground stations. The long-term trends highlight the major disruption caused by COVID-19, while the recovery comparison shows that transport modes have not necessarily returned to their pre-pandemic levels at the same rate. The March 2022 strikes provide another example of how demand can change significantly during shorter periods of disruption.

Looking at individual stations adds another perspective. The differences in passenger demand across the Underground network show that not every station experiences the same level of activity. Comparing Oakwood, my local station, with Angel, near my university, made this investigation more personal and helped me explore how travel patterns may differ between outer and inner London.

Overall, the visualisations demonstrate that London's public transport demand is not uniform. It varies by transport mode, time period, station and time of day. Although factors such as commuting habits and changing working patterns may help explain some of these differences, the datasets alone cannot establish their causes. Combining network wide trends with a closer examination of individual stations provides a more complete picture of how London's transport system is used.

{(references|}
**Transport for London (TfL) (2026).** _Public Transport Journeys by Type of Transport_. London Datastore. Available at: https://data.london.gov.uk/dataset/public-transport-journeys-by-type-of-transport-ep8ow (Accessed: 14 December 2026).

**Transport for London (TfL) (n.d.).** _TfL Open Data: Crowding and Station Demand_. Available at: https://crowding.data.tfl.gov.uk/ (Accessed: 16 December 2026).

**Transport for London (TfL) (n.d.).** _Project NUMBAT: A Comprehensive Multi-Rail Demand Data Set for London_. Available at: https://crowding.data.tfl.gov.uk/NUMBAT/Intro_to_NUMBAT.pdf (Accessed: 18 December 2026).

**Transport for London (TfL) (2022).** _Londoners urged to plan for disrupted or cancelled services on the Tube_. Available at: https://tfl.gov.uk/info-for/media/press-releases/2022/february/londoners-urged-to-plan-for-disrupted-or-cancelled-services-on-the-tube (Accessed: 19 December 2026).

**Shneiderman, B. (1996).** ‘The eyes have it: A task by data type taxonomy for information visualizations’, _Proceedings of the IEEE Symposium on Visual Languages_, pp. 336–343. DOI: 10.1109/VL.1996.545307.

**Sedlmair, M., Meyer, M. and Munzner, T. (2012).** ‘Design Study Methodology: Reflections from the Trenches and the Stacks’, _IEEE Transactions on Visualization and Computer Graphics_, 18(12), pp. 2431–2440.
{|references)}
