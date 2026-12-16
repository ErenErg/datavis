---
id: litvis

narrative-schemas:
  - ../narrative-schemas/teaching.yml

elm:
  dependencies:
    gicentre/elm-vegalite: latest
    gicentre/elm-vega: latest
    gicentre/tidy: latest
---

@import "../css/datavis.less"

```elm {l=hidden}
import Tidy exposing (..)
import Vega as V
import VegaLite exposing (..)
```

<!-- Everything above this line should probably be left untouched. -->

# Visualizing migration with and interactive Sankey diagram

_To illustrate how Sankey diagrams with interaction can be used to show global migration patterns._

The data come from [Abel and Cohen (2019)](#references) migration estimates and are available [here](https://figshare.com/collections/Bilateral_international_migration_flow_estimates_for_200_countries/4470464). They estimate the numbers of people who migrate between countries over a 5 year period (so exclude migration estimates within a country). Several 5-year periods are included in the dataset

- 1990-1995
- 1995-2000
- 2000-2005
- 2005-2010
- 2010-2015
- 2015-2020

The full dataset has migration data for 200 countries, giving a bilateral migration matrix of 200x200 = 40,000 values for each 5 year period. To simplify the dataset we can consider migration that crosses continents by aggregating country migration totals by continent. This aggregation, that I pre-computed used this [country-continent lookup table](https://gicentre.github.io/data/datavis/countryLookup.csv).

Here is the aggregated table:

```elm {l=hidden}
migrationTable : Table
migrationTable =
    """year,oContinent,dContinent,migration
1990,Africa,Africa,4297155
1990,Asia,Africa,94336
1990,Europe,Africa,25320
1990,North America,Africa,1825
1990,South America,Africa,224
1990,Oceania,Africa,4
1990,Africa,Asia,240526
1990,Asia,Asia,3840158
1990,Europe,Asia,460428
1990,North America,Asia,47067
1990,South America,Asia,172280
1990,Oceania,Asia,8543
1990,Africa,Europe,555764
1990,Asia,Europe,1749854
1990,Europe,Europe,2610393
1990,North America,Europe,117855
1990,South America,Europe,170851
1990,Oceania,Europe,33744
1990,Africa,North America,289566
1990,Asia,North America,2194616
1990,Europe,North America,355479
1990,North America,North America,4053118
1990,South America,North America,517207
1990,Oceania,North America,40203
1990,Africa,South America,997
1990,Asia,South America,6720
1990,Europe,South America,8970
1990,North America,South America,14338
1990,South America,South America,229543
1990,Oceania,South America,198
1990,Africa,Oceania,21550
1990,Asia,Oceania,199057
1990,Europe,Oceania,49425
1990,North America,Oceania,9383
1990,South America,Oceania,4546
1990,Oceania,Oceania,40366
1995,Africa,Africa,2081322
1995,Asia,Africa,127088
1995,Europe,Africa,60552
1995,North America,Africa,2623
1995,South America,Africa,693
1995,Oceania,Africa,156
1995,Africa,Asia,230632
1995,Asia,Asia,4761674
1995,Europe,Asia,314973
1995,North America,Asia,54456
1995,South America,Asia,114801
1995,Oceania,Asia,15070
1995,Africa,Europe,685619
1995,Asia,Europe,1648657
1995,Europe,Europe,2648519
1995,North America,Europe,167012
1995,South America,Europe,259597
1995,Oceania,Europe,39120
1995,Africa,North America,300459
1995,Asia,North America,2267363
1995,Europe,North America,377413
1995,North America,North America,4225360
1995,South America,North America,538550
1995,Oceania,North America,41888
1995,Africa,South America,1100
1995,Asia,South America,8180
1995,Europe,South America,11089
1995,North America,South America,15725
1995,South America,South America,230200
1995,Oceania,South America,251
1995,Africa,Oceania,50256
1995,Asia,Oceania,208107
1995,Europe,Oceania,64638
1995,North America,Oceania,11546
1995,South America,Oceania,3047
1995,Oceania,Oceania,92934
2000,Africa,Africa,2259468
2000,Asia,Africa,131374
2000,Europe,Africa,106905
2000,North America,Africa,8735
2000,South America,Africa,1203
2000,Oceania,Africa,1730
2000,Africa,Asia,407718
2000,Asia,Asia,7256439
2000,Europe,Asia,168775
2000,North America,Asia,70503
2000,South America,Asia,25307
2000,Oceania,Asia,14496
2000,Africa,Europe,1929385
2000,Asia,Europe,1847929
2000,Europe,Europe,4365849
2000,North America,Europe,305138
2000,South America,Europe,1556299
2000,Oceania,Europe,26918
2000,Africa,North America,410442
2000,Asia,North America,1802349
2000,Europe,North America,174531
2000,North America,North America,2306633
2000,South America,North America,439790
2000,Oceania,North America,15373
2000,Africa,South America,2011
2000,Asia,South America,21351
2000,Europe,South America,21269
2000,North America,South America,19093
2000,South America,South America,467415
2000,Oceania,South America,306
2000,Africa,Oceania,98821
2000,Asia,Oceania,416419
2000,Europe,Oceania,74471
2000,North America,Oceania,25207
2000,South America,Oceania,10629
2000,Oceania,Oceania,98468
2005,Africa,Africa,2400383
2005,Asia,Africa,120468
2005,Europe,Africa,68932
2005,North America,Africa,9315
2005,South America,Africa,3732
2005,Oceania,Africa,4030
2005,Africa,Asia,1127488
2005,Asia,Asia,12723034
2005,Europe,Asia,207309
2005,North America,Asia,88709
2005,South America,Asia,35528
2005,Oceania,Asia,19822
2005,Africa,Europe,1204413
2005,Asia,Europe,1712922
2005,North America,Europe,314889
2005,South America,Europe,925018
2005,Oceania,Europe,40110
2005,Europe,Europe,4797463
2005,Africa,North America,460581
2005,Asia,North America,2135946
2005,Europe,North America,265801
2005,North America,North America,3016612
2005,South America,North America,560327
2005,Oceania,North America,18030
2005,Africa,South America,6247
2005,Asia,South America,27314
2005,North America,South America,37587
2005,South America,South America,796989
2005,Europe,South America,35600
2005,Oceania,South America,679
2005,Africa,Oceania,108049
2005,Asia,Oceania,732274
2005,North America,Oceania,31460
2005,South America,Oceania,25397
2005,Europe,Oceania,132207
2005,Oceania,Oceania,133408
2010,Asia,Africa,220598
2010,Europe,Africa,61257
2010,North America,Africa,10932
2010,South America,Africa,5030
2010,Oceania,Africa,2118
2010,Africa,Africa,4472229
2010,Africa,Asia,809644
2010,Asia,Asia,12597203
2010,Europe,Asia,394187
2010,North America,Asia,38916
2010,South America,Asia,14970
2010,Oceania,Asia,5968
2010,Africa,Europe,949790
2010,Asia,Europe,1566515
2010,Europe,Europe,2238729
2010,North America,Europe,194962
2010,South America,Europe,116293
2010,Oceania,Europe,27872
2010,Asia,North America,3159376
2010,Europe,North America,251923
2010,South America,North America,334619
2010,Oceania,North America,35782
2010,Africa,North America,710098
2010,North America,North America,1378153
2010,Africa,South America,11527
2010,Asia,South America,45266
2010,Europe,South America,127734
2010,North America,South America,79581
2010,South America,South America,557190
2010,Oceania,South America,371
2010,Africa,Oceania,77000
2010,Asia,Oceania,667975
2010,Europe,Oceania,87541
2010,South America,Oceania,29046
2010,Oceania,Oceania,98157
2010,North America,Oceania,34424
2015,Africa,Africa,3095192
2015,Asia,Africa,170091
2015,Europe,Africa,64676
2015,North America,Africa,8170
2015,Oceania,Africa,2030
2015,South America,Africa,1884
2015,Africa,Asia,579477
2015,Asia,Asia,7966585
2015,Europe,Asia,492313
2015,North America,Asia,48215
2015,South America,Asia,39357
2015,Oceania,Asia,9724
2015,Africa,Europe,1494707
2015,Asia,Europe,3993975
2015,Europe,Europe,5650874
2015,North America,Europe,396657
2015,South America,Europe,672372
2015,Oceania,Europe,49678
2015,Africa,North America,609891
2015,Asia,North America,1226925
2015,North America,North America,1331922
2015,Europe,North America,277406
2015,South America,North America,904758
2015,Oceania,North America,63545
2015,Africa,South America,9196
2015,Asia,South America,52928
2015,Europe,South America,76619
2015,North America,South America,355799
2015,South America,South America,4430285
2015,Oceania,South America,755
2015,Africa,Oceania,81931
2015,Asia,Oceania,824534
2015,Europe,Oceania,191511
2015,North America,Oceania,41608
2015,South America,Oceania,46409
2015,Oceania,Oceania,96429"""
        |> fromCSV
```

^^^elm{m=(tableSummary 10 migrationTable)}^^^

A reminder that the figures in this table refer only to inter-country migration, so, for example the Africa-Africa continental figure excludes any migration within any African countries. The 'year' column refers to the start of the 5-year period (e.g. 1990 indicates migration that occurred between the start of 1990 and the end of 1994).

We can provide the data to the Sankey builder (as in the lecture notes) with the addition of in interactive range slider to select the time period to show and a transformation that filters the dataset so that it only displays the currently selected time period.

The addition of the interactive slider is similar to the way you do this in Vega-Lite (where you bind a [ipRange](https://package.elm-lang.org/packages/gicentre/elm-vegalite/latest/VegaLite#ipRange) to a named parameter, except in Vega, we use [signals](https://package.elm-lang.org/packages/gicentre/elm-vega/latest/Vega#5-1-signals) instead of [parameters](https://package.elm-lang.org/packages/gicentre/elm-vegalite/latest/VegaLite#7-parameters).

The sankey builder has the option of adding a signal and a data transformation function that will respond to the interactive signal value. This allows us to interactively change the Sankey output depending on which year period has been selected.

```elm {l v interactive}
sankeyMigration : Spec
sankeyMigration =
    let
        coAuthorData =
            V.dataFromColumns "sankeyData" []
                << V.dataColumn "year" (V.vNums (numColumn "year" migrationTable))
                << V.dataColumn "oContinent" (V.vStrs (strColumn "oContinent" migrationTable))
                << V.dataColumn "dContinent" (V.vStrs (strColumn "dContinent" migrationTable))
                << V.dataColumn "migration" (V.vNums (numColumn "migration" migrationTable))

        sig =
            V.signal
                "yearSelector"
                [ V.siValue (V.vNum 1990)
                , V.siBind (V.iRange [ V.inMin 1990, V.inMax 2015, V.inStep 5 ])
                ]

        filterYear =
            [ V.trFilter (V.expr "datum.year == yearSelector") ]

        sankey =
            { defaultSankey
                | data = coAuthorData []
                , oName = "oContinent"
                , dName = "dContinent"
                , vName = "migration"
                , oLabel = "Origin continent"
                , dLabel = "Destination continent"
                , signal = sig
                , trans = filterYear
            }
    in
    sankeyBuilder sankey
```

## References

**Abel, G. and Cohen, J.** (2019). [Bilateral international migration flow estimates for 200 countries](https://doi.org/10.1038/s41597-019-0089-3) _Scientific Data_, 6(82).

## Sankey Builder with elm-vega

_See source code of this document for details._

```elm {l=hidden}
-- Record for storing Sankey customisation options.


type alias Sankey =
    { data : V.DataTable
    , dataSource : String
    , oName : String
    , dName : String
    , vName : String
    , width : Float
    , height : Float
    , oLabel : String
    , dLabel : String
    , cScale : List V.ScaleProperty
    , signal : List V.Spec -> List V.Spec
    , trans : List V.Transform
    }



-- The main Sankey diagram builder


defaultSankey =
    { data =
        (V.dataFromColumns "sankeyData" []
            << V.dataColumn "o" (V.vStrs [ "o" ])
            << V.dataColumn "d" (V.vStrs [ "d" ])
            << V.dataColumn "v" (V.vNums [ 1 ])
        )
            []
    , dataSource = "sankeyData"
    , oName = "o"
    , dName = "d"
    , vName = "v"
    , width = 600
    , height = 600
    , oLabel = "state 1"
    , dLabel = "state 2"
    , cScale = [ V.scType V.scOrdinal, V.scRange V.raCategory ]
    , signal = identity
    , trans = []
    }


sankeyBuilder : Sankey -> Spec
sankeyBuilder sankey =
    let
        ds =
            V.dataSource <|
                (sankey.data
                    |> V.transform
                        (sankey.trans
                            ++ [ V.trFormula ("datum['" ++ sankey.oName ++ "']") "stk1"
                               , V.trFormula ("datum['" ++ sankey.dName ++ "']") "stk2"
                               , V.trFormula ("datum['" ++ sankey.vName ++ "']") "size"
                               ]
                        )
                )
                    :: [ V.data "nodes" [ V.daSource sankey.dataSource ]
                            |> V.transform
                                [ V.trFilter (V.expr "!groupSelector || groupSelector.stk1 == datum.stk1 || groupSelector.stk2 == datum.stk2")
                                , V.trFormula "datum.stk1+datum.stk2" "key"
                                , V.trFoldAs [ V.field "stk1", V.field "stk2" ] "stack" "grpId"
                                , V.trFormula "datum.stack == 'stk1' ? datum.stk1+' '+datum.stk2 : datum.stk2+' '+datum.stk1" "sortField"
                                , V.trStack
                                    [ V.stField (V.field "size")
                                    , V.stSort [ ( V.field "sortField", V.descend ) ]
                                    , V.stGroupBy [ V.field "stack" ]
                                    ]
                                , V.trFormula "(datum.y0+datum.y1)/2" "yc"
                                ]
                       , V.data "groups" [ V.daSource "nodes" ]
                            |> V.transform
                                [ V.trAggregate
                                    [ V.agFields [ V.field "size" ]
                                    , V.agOps [ V.opSum ]
                                    , V.agGroupBy [ V.field "stack", V.field "grpId" ]
                                    , V.agAs [ "total" ]
                                    ]
                                , V.trStack
                                    [ V.stField (V.field "total")
                                    , V.stSort [ ( V.field "grpId", V.descend ) ]
                                    , V.stGroupBy [ V.field "stack" ]
                                    ]
                                , V.trFormula "scale('yScale', datum.y0)" "scaledY0"
                                , V.trFormula "scale('yScale', datum.y1)" "scaledY1"
                                , V.trFormula "datum.stack == 'stk1'" "rightLabel"
                                , V.trFormula "datum.total/domain('yScale')[1]" "percentage"
                                ]
                       , V.data "destinationNodes" [ V.daSource "nodes" ]
                            |> V.transform [ V.trFilter (V.expr "datum.stack == 'stk2'") ]
                       , V.data "edges" [ V.daSource "nodes" ]
                            |> V.transform
                                [ V.trFilter (V.expr "datum.stack == 'stk1'")
                                , V.trLookup "destinationNodes" (V.field "key") [ V.field "key" ] [ V.luAs [ "target" ] ]
                                , V.trLinkPath
                                    [ V.lpOrient V.orHorizontal
                                    , V.lpShape V.lsDiagonal
                                    , V.lpSourceX (V.fExpr "scale('xScale', 'stk1') + bandwidth('xScale')")
                                    , V.lpSourceY (V.fExpr "scale('yScale', datum.yc)")
                                    , V.lpTargetX (V.fExpr "scale('xScale', 'stk2')")
                                    , V.lpTargetY (V.fExpr "scale('yScale', datum.target.yc)")
                                    ]
                                , V.trFormula "range('yScale')[0]-scale('yScale', datum.size)" "strokeWidth"
                                , V.trFormula "datum.size/domain('yScale')[1]" "percentage"
                                ]
                       ]

        si =
            V.signals
                << V.signal "groupHover"
                    [ V.siValue (V.vStr "{}")
                    , V.siOn
                        [ V.evHandler [ V.esSelector (V.str "@groupMark:mouseover") ]
                            [ V.evUpdate "{stk1:datum.stack=='stk1' && datum.grpId, stk2:datum.stack=='stk2' && datum.grpId}" ]
                        , V.evHandler [ V.esSelector (V.str "mouseout") ] [ V.evUpdate "{}" ]
                        ]
                    ]
                << V.signal "groupSelector"
                    [ V.siValue V.vFalse
                    , V.siOn
                        [ V.evHandler [ V.esSelector (V.str "@groupMark:click!") ]
                            [ V.evUpdate "{stack:datum.stack, stk1:datum.stack=='stk1' && datum.grpId, stk2:datum.stack=='stk2' && datum.grpId}" ]
                        , V.evHandler
                            [ V.esObject [ V.esType V.etClick, V.esMarkName "groupReset" ]
                            , V.esObject [ V.esType V.etDblClick ]
                            ]
                            [ V.evUpdate "false" ]
                        ]
                    ]
                << sankey.signal

        sc =
            V.scales
                << V.scale "xScale"
                    [ V.scType V.scBand
                    , V.scDomain (V.doStrs (V.strs [ "stk1", "stk2" ]))
                    , V.scRange V.raWidth
                    , V.scPaddingInner (V.num 0.95)
                    , V.scPaddingOuter (V.num 0.05)
                    ]
                << V.scale "yScale"
                    [ V.scType V.scLinear
                    , V.scDomain (V.doData [ V.daDataset "nodes", V.daField (V.field "y1") ])
                    , V.scRange V.raHeight
                    ]
                << V.scale "cScale" sankey.cScale
                << V.scale "stackNames"
                    [ V.scType V.scOrdinal
                    , V.scDomain (V.doStrs (V.strs [ "stk1", "stk2" ]))
                    , V.scRange (V.raStrs [ sankey.oLabel, sankey.dLabel ])
                    ]

        ax =
            V.axes
                << V.axis "xScale"
                    V.siTop
                    [ V.axDomain V.false
                    , V.axTicks V.false
                    , V.axLabelPadding (V.num 10)
                    , V.axEncode
                        [ ( V.aeLabels
                          , [ V.enUpdate [ V.maText [ V.vScale "stackNames", V.vField (V.field "value") ] ] ]
                          )
                        ]
                    ]
                << V.axis "yScale"
                    V.siLeft
                    [ V.axDomain V.false
                    , V.axTicks V.false
                    , V.axLabels V.false
                    ]

        mk =
            V.marks
                -- Left and right stacks representing each transition combination between the two states.
                << V.mark V.rect
                    [ V.mFrom [ V.srData (V.str "nodes") ]
                    , V.mEncode
                        [ V.enEnter
                            [ V.maWidth [ V.vScale "xScale", V.vBand (V.num 1) ]
                            , V.maX [ V.vScale "xScale", V.vField (V.field "stack") ]
                            , V.maY [ V.vScale "yScale", V.vField (V.field "y0") ]
                            , V.maY2 [ V.vScale "yScale", V.vField (V.field "y1") ]
                            , V.maFill [ V.vScale "cScale", V.vField (V.field "grpId") ]
                            , V.maStroke [ V.black ]
                            , V.maStrokeWidth [ V.vNum 0.2 ]
                            ]
                        ]
                    ]
                -- Left and right stack groups (group of nodes with common origin or destination).
                << V.mark V.rect
                    [ V.mName "groupMark"
                    , V.mFrom [ V.srData (V.str "groups") ]
                    , V.mEncode
                        [ V.enEnter
                            [ V.maFillOpacity [ V.vNum 0 ]
                            , V.maFill [ V.vStr "white" ]
                            , V.maWidth [ V.vScale "xScale", V.vBand (V.num 1) ]
                            , V.maStroke [ V.vStr "white" ]
                            , V.maStrokeWidth [ V.vNum 2 ]
                            , V.maCornerRadius [ V.vNum 2 ]
                            ]
                        , V.enUpdate
                            [ V.maX [ V.vScale "xScale", V.vField (V.field "stack") ]
                            , V.maY [ V.vField (V.field "scaledY0") ]
                            , V.maY2 [ V.vField (V.field "scaledY1") ]
                            , V.maTooltip [ V.vSignal "datum.grpId + '   ' + format(datum.total, ',.0f') + '   (' + format(datum.percentage, '.1%') + ')'" ]
                            ]
                        , V.enHover
                            [ V.maStrokeOpacity [ V.vNum 1 ]
                            ]
                        ]
                    ]
                -- The Sankey flow lines.
                << V.mark V.path
                    [ V.mName "edgeMark"
                    , V.mFrom [ V.srData (V.str "edges") ]
                    , V.mClip (V.clEnabled V.true)
                    , V.mEncode
                        [ V.enUpdate
                            [ V.maStroke
                                [ V.ifElse "groupSelector && groupSelector.stack=='stk1'"
                                    [ V.vScale "cScale", V.vField (V.field "stk2") ]
                                    [ V.vScale "cScale", V.vField (V.field "grpId") ]
                                ]
                            , V.maStrokeWidth [ V.vField (V.field "strokeWidth") ]
                            , V.maPath [ V.vField (V.field "path") ]
                            , V.maStrokeOpacity [ V.vSignal "!groupSelector && (groupHover.stk1 == datum.stk1 || groupHover.stk2 == datum.stk2) ? 0.9 : 0.3" ]
                            , V.maZIndex [ V.vSignal "!groupSelector && (groupHover.stk1 == datum.stk1 || groupHover.stk2 == datum.stk2) ? 1 : 0" ]
                            , V.maTooltip [ V.vSignal "datum.stk1 + ' → ' + datum.stk2 + '    ' + format(datum.size, ',.0f') + '   (' + format(datum.percentage, '.1%') + ')'" ]
                            ]
                        , V.enHover [ V.maStrokeOpacity [ V.vNum 1 ] ]
                        ]
                    ]
                -- Group labels.
                << V.mark V.text
                    [ V.mFrom [ V.srData (V.str "groups") ]
                    , V.mInteractive V.false
                    , V.mEncode
                        [ V.enUpdate
                            [ V.maX [ V.vSignal "scale('xScale', datum.stack) + (datum.rightLabel ? bandwidth('xScale') + 8 : -8)" ]
                            , V.maY [ V.vSignal "(datum.scaledY0 + datum.scaledY1)/2" ]
                            , V.maAlign [ V.vSignal "datum.rightLabel ? 'left' : 'right'" ]
                            , V.maBaseline [ V.vMiddle ]
                            , V.maFontWeight [ V.vStr "bold" ]
                            , V.maText [ V.vSignal "abs(datum.scaledY0-datum.scaledY1) > 13 ? datum.grpId : ''" ]
                            ]
                        ]
                    ]
    in
    V.toVega
        [ V.width sankey.width, V.height sankey.height, ds, si [], sc [], ax [], mk [] ]


categoricalDomainMap : List ( String, String ) -> List V.ScaleProperty
categoricalDomainMap scaleDomainPairs =
    -- Convenience function for creating a custom categorical colour scheme
    -- from a list of category-colour tuples.
    let
        ( domain, range ) =
            List.unzip scaleDomainPairs
    in
    [ V.scType V.scOrdinal
    , V.scDomain (V.doStrs (V.strs domain))
    , V.scRange (V.raStrs range)
    ]
```
