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

# Data Visualization Project Reflection

{(whoami|}
Eren Erguvan
eren.erguvan@city.ac.uk
{|whoami)}

{(task|}

You should complete this datavis project reflection document and submit it, along with **your visual data story** on **Moodle** by **Sunday 20th December, 5pm UK time**. Submissions will be awarded up to **80 marks** towards your coursework assessment total. These marks are split across the two documents (40 marks for **project_reflection.md** and 40 marks for **visual_story.md**).

{|task)}

## User Tasks

The project investigates passenger demand across London's public transport network, focusing on how usage has changed over time, how different transport modes have responded to major disruptions, and how passenger demand varies between Underground stations. The investigation begins with network-wide patterns before moving towards comparisons of individual stations.
The five research questions established in the original proposal were:

1. How has passenger demand across London's major public transport modes (Underground, buses, DLR and Overground) changed since 2010?
2. How have different transport modes recovered following COVID-19, and which have experienced the greatest changes compared with pre-pandemic usage?
3. How do Underground and bus passenger numbers change during selected periods of industrial action compared with similar non-strike periods?
4. Which Underground stations experience the highest and lowest passenger demand, and what differences can be identified between central and outer London stations?
5. How do passenger demand patterns at Oakwood and Angel differ in terms of changes over time, weekday and weekend usage, and peak travel periods?

The overall direction remained consistent with the proposal, although several questions were refined during development.

For RQ3, the investigation focused on the Underground strikes of 1 and 3 March 2022. Selecting a defined period allowed passenger demand to be examined immediately before, during and after the disruption.

RQ4 was refined to investigate differences between Inner and Outer London using a geographical classification of stations. This provided a clearer definition than the original central-versus-outer comparison. The final visualisation combines an interactive station-demand explorer with an additional chart comparing average annual demand across the two geographical groups.

RQ5 focuses on Oakwood and Angel because they represent two locations with different relationships to the transport network. Oakwood is a local station in outer North London, while Angel is located in Inner London near the university. Comparing them provides a more detailed continuation of the geographical investigation introduced in RQ4.

## Design Alternatives

Several visualisation approaches were considered before deciding on the final designs. The main aim was to identify which visualisations answered each research question most clearly and effectively. This involved exploring different chart types, visual encodings and interactive features, while considering their advantages and limitations.

#### RQ1 — Changes in Transport Demand

The first alternative was a combined line chart displaying passenger demand for the Underground, bus, DLR and Overground on the same axes. This allowed for a direct comparison between transport modes over time and helped identify major changes affecting multiple modes simultaneously.

However, differences in passenger volumes made trends in smaller transport modes more difficult to identify. Bus and Underground demand occupied most of the vertical scale, making changes in DLR and Overground demand less noticeable.

A proportional multi-line chart was also considered. This approach would display the percentage of journeys made using each transport mode, allowing changes in their relative popularity to be compared over time.

However, displaying percentages would remove information about actual passenger volumes. An increase in the proportion of journeys made using a particular mode would not necessarily indicate an increase in its overall passenger demand.

These alternatives led to the selection of small-multiple line charts, which preserve actual passenger figures while making individual transport trends easier to examine.

#### RQ2 — Recovery Following COVID-19

The initial design considered for RQ2 was a line chart showing actual passenger journeys before, during and after the pandemic.

This approach preserved the original passenger figures and provided an understanding of the scale of each transport mode. However, differences in pre-pandemic passenger volumes made it difficult to compare how well each mode had recovered.

A percentage-recovery bar chart was considered as an alternative. By comparing passenger demand against a pre-pandemic benchmark, differences in recovery between transport modes would become easier to identify.

The main limitation of this approach was the loss of detail over time. Although it could show how much each transport mode had recovered at a particular point, it would not show how demand changed throughout the recovery period.

These alternatives highlighted the importance of balancing actual passenger figures, relative comparisons and changes over time.

#### RQ3 — Industrial Action

For the investigation of the March 2022 strikes, a diverging percentage-change bar chart was initially considered. This would show whether passenger demand increased or decreased compared with similar non-strike weekdays.

The main advantage of this design was that it clearly communicated the direction and magnitude of these changes. However, it provided limited information about passenger demand in the days surrounding the strikes.

Another alternative was a combined time-series chart showing both Underground and bus journeys. This offered better temporal context by allowing demand to be examined before, during and after the strike dates.

However, combining both transport modes on the same chart created problems due to their different passenger volumes. Changes in one transport mode could appear less significant because of the shared scale.

Considering these limitations led to a design that combines separate but aligned timelines with an additional percentage comparison.

#### RQ4 — Underground Station Demand

Several visualisation approaches were explored for RQ4 because the research question focused on both individual station demand and geographical differences.

The first alternative was a geographic bubble map, where Underground stations would be displayed according to their locations, with the size of each circle representing annual passenger demand. This would provide geographical context and help identify areas with particularly high station demand.

However, many stations in central London are located close together, which could result in overlapping circles and labels. Additionally, comparing passenger volumes accurately using circle sizes would be more difficult.

A ranked bar chart was considered as a second alternative. Ordering stations by annual passenger demand made it easier to identify the busiest and quietest stations. Compared with the bubble map, bars also allowed passenger figures to be compared using a common quantitative scale.

However, this approach did not show how passenger demand varied across different days and provided limited insight into geographical differences between stations.

The initial interactive station explorer addressed the first part of the research question by allowing users to explore the busiest stations, quietest stations and the comparison between Oakwood and Angel. However, it became clear that this design did not sufficiently address the geographical aspect of the research question.

An additional comparison between Inner and Outer London stations was therefore introduced. Instead of creating another geographic map, an aggregated bar chart was used to compare average annual passenger demand per station.

The revised design separates the research question into two analytical tasks: exploring individual station-demand patterns and comparing passenger demand between geographical groups.

#### RQ5 — Oakwood and Angel

One of the initial alternatives for RQ5 was to create separate passenger-activity heatmaps for Oakwood and Angel.

Heatmaps provided a compact way of displaying changes in passenger demand throughout the day and made periods of high and low activity easier to identify. However, using multiple heatmaps made direct comparisons more difficult, particularly when comparing station entries and exits.

Another alternative was a larger dashboard containing separate daily passenger profiles and monthly demand charts. This would allow different aspects of station activity to be explored within the same dashboard.

The main disadvantage was that the visual story became unnecessarily long. Some information was repeated, and users would need to move between multiple charts to make comparisons.

A simpler monthly comparison was also considered, but this would not sufficiently answer the part of the research question concerning morning and evening passenger peaks.

These considerations led to a more compact interactive design, allowing users to explore different stations, day types and passenger movements without needing a separate chart for every possible combination.

## Preliminary Sketches

The preliminary sketches show the different visualisation approaches considered for each research question. Two alternative designs are presented for each question to explore different ways of displaying the data. The sketches focus on chart layouts, visual encodings and the advantages and limitations of each approach. The values shown in the sketches are illustrative rather than actual results from the datasets.

#### RQ1 — Changes in Transport Demand

**Sketch A: Combined Multi-Line Chart**

![RQ1 - Combined multi-line chart](./sketches/rq1%20multiline%20straight%20and%20cut%20chart.jpeg)

The first sketch displays passenger demand across four transport modes on a single line chart. Different line styles are used to distinguish the transport modes, allowing their demand to be compared over time.

However, the differences in passenger volumes make changes in smaller transport modes, such as DLR and Overground, more difficult to identify when using a shared vertical scale.

**Sketch B: Proportional Multi-Line Chart**

![RQ1 - Proportional multi-line chart](./sketches/rq1%20mutliline%20chart%20dotted.jpeg)

The second sketch explores the proportion of TfL journeys made using each transport mode over time. Rather than displaying absolute passenger figures, the vertical axis represents percentages, while points along the lines represent individual reporting years.

This approach makes it easier to investigate changes in the relative popularity of different transport modes. However, it does not show whether overall passenger demand has increased or decreased, as changes in proportional demand do not necessarily reflect changes in actual passenger numbers.

#### RQ2 — Recovery Following COVID-19

**Sketch A: Absolute-Demand Line Chart**

![RQ2 - Absolute-demand line chart](./sketches/rq2%20absolute%20demand%20chart.jpeg)

The first sketch displays actual passenger numbers before, during and after the pandemic. This preserves the original scale of demand for each transport mode and makes changes over time visible.

However, differences in passenger volumes make it difficult to compare how well each transport mode recovered following the pandemic.

**Sketch B: Percentage-Recovery Bar Chart**

![RQ2 - Percentage-recovery bar chart](./sketches/rq2%20percentage%20chart.jpeg)

The second sketch uses percentage-recovery bars to compare each transport mode against its pre-pandemic demand level. A horizontal reference line at 100% indicates a return to pre-pandemic demand.

This makes relative recovery easier to compare between transport modes. However, it does not show how recovery progressed over time, as it only provides a comparison at a particular point.

#### RQ3 — March 2022 Industrial Action

**Sketch A: Diverging Percentage-Change Bar Chart**

![RQ3 - Diverging percentage-change bar chart](./sketches/rq3%20divergin%20percentage%20chart.jpeg)

The first sketch uses diverging bars to show the direction and magnitude of changes in passenger demand during industrial action. Bars above and below the zero baseline represent increases and decreases in demand compared with non-strike days.

Although this makes the changes easy to identify and compare, it provides limited information about passenger demand on the surrounding days.

**Sketch B: Combined Underground and Bus Timeline**

![RQ3 - Combined Underground and bus timeline](./sketches/rq3%20combined%20bar%20chart.jpeg)

The second sketch displays Underground and bus demand on a shared timeline, with the strike dates highlighted. This provides better context for understanding changes in passenger demand before, during and after the strikes.

However, differences in passenger volumes between the two transport modes make the magnitude of their changes harder to compare when using a shared vertical scale.

#### RQ4 — Underground Station Demand

**Sketch A: Geographic Bubble Map**

![RQ4 - Geographic bubble map](./sketches/rq4%20geographical%20bubble%20map.jpeg)

The first sketch uses a geographic bubble map, where station locations represent their geographical positions and different circle sizes represent categories of annual passenger demand.

This provides geographical context and allows potential patterns across London to be explored. However, overlapping circles and labels could make the map difficult to interpret, particularly in central London. Comparing passenger demand accurately through circle sizes could also be difficult.

**Sketch B: Ranked Station Bar Chart**

![RQ4 - Ranked station bar chart](./sketches/rq4%20station%20bar%20chart.jpeg)

The second sketch uses a horizontal bar chart to compare annual passenger demand across different Underground stations, including Waterloo, Victoria, Oxford Circus, Angel and Oakwood.

Ordering the stations by passenger demand makes identifying busier and quieter stations easier. Using a common scale also allows more accurate comparisons between stations.

However, this design provides limited information about geographical differences and does not show how passenger demand varies across different day types.

#### RQ5 — Oakwood and Angel

**Sketch A: Separate Station-Activity Heatmaps**

![RQ5 - Separate station-activity heatmaps](./sketches/rq5%20seperate%20heat%20map.jpeg)

The first sketch uses separate heatmaps to display passenger-activity patterns at Oakwood and Angel. The horizontal axis represents different times of the day, while the vertical axis represents days of the week. Different shading intensities represent higher and lower passenger demand.

This makes periods of high and low demand easier to identify. However, directly comparing the two stations requires readers to look between separate heatmaps. The design also does not clearly distinguish between station entries and exits.

**Sketch B: Extended Dashboard**

![RQ5 - Extended dashboard](./sketches/rq5%20extended%20dashboard.jpeg)

The second sketch combines daily passenger profiles with a monthly demand comparison in a dashboard layout. Different line styles distinguish between Oakwood and Angel, allowing their passenger patterns to be compared.

Although this approach allows different aspects of station activity to be explored together, extending the dashboard to cover additional day types and passenger movements could increase visual complexity and require more space. This led to the consideration of interactive controls as a more compact alternative.

## Rationale for Final Design

The final visual story uses a combination of line charts, heatmaps, bar charts and interactive features. Rather than using the same chart type throughout the project, each visualisation was selected based on the requirements of its research question.

The overall structure moves from analysing demand across the transport network to investigating individual Underground stations in more detail. This creates a connection between the five research questions.

#### RQ1 — Small-Multiple Line Charts

The final design for RQ1 consists of four small-multiple line charts, with one chart for each transport mode.

Line charts are suitable for showing changes over time, as the horizontal axis represents time while the vertical axis represents passenger demand.

Displaying each transport mode separately makes trends in DLR and Overground demand easier to identify. These trends were less noticeable when all four transport modes shared the same vertical scale.

The small-multiple layout also provides a consistent structure, making it easier for readers to identify similarities and differences between transport modes.

However, using different vertical scales means that readers need to pay closer attention to the axes when comparing actual passenger volumes.

This design follows Munzner's (2015) emphasis on choosing visual representations based on the analytical task and the effectiveness of the visual encoding.

#### RQ2 — Indexed Recovery Line Chart

For RQ2, an indexed line chart was selected, with 2018/19 being used as the pre-pandemic reference value of 100.

Indexing makes it possible to compare the recovery of transport modes regardless of differences in their original passenger volumes.

A horizontal reference line at 100 helps readers identify whether each transport mode has returned to its pre-pandemic demand level.

Using a line chart also allows changes throughout the recovery period to be examined, rather than simply comparing demand at two different points in time.

One limitation is that indexed values do not show actual passenger volumes. Therefore, this visualisation should be interpreted alongside RQ1, which provides further context about overall passenger demand.

#### RQ3 — Aligned Timelines and Percentage Comparison

The final design for RQ3 uses separate but aligned time-series charts for Underground and bus demand, with the strike dates highlighted.

Using a common horizontal axis makes it easier to identify changes occurring on the same dates. Separating the transport modes also reduces the scaling problems identified in the original combined line chart.

An additional percentage comparison was included to show the relative size of these changes and make comparisons between the two transport modes easier.

This combination was selected because the two representations answer slightly different questions. The timelines show how passenger demand changed throughout the selected period, while the percentage comparison shows how significant these changes were.

An important limitation is that changes in Underground and bus demand do not provide evidence of individual passenger behaviour. For example, an increase in bus demand during an Underground strike does not necessarily prove that Underground passengers switched to buses.

#### RQ4 — Interactive Station Explorer and Inner–Outer London Comparison

The final design for RQ4 consists of two complementary visualisations.

The first is an interactive station-demand heatmap, which allows readers to switch between the ten busiest stations, five quietest stations and the comparison between Oakwood and Angel.

The horizontal axis represents the typical day type, while the vertical axis displays the station names. Colour intensity represents the estimated number of daily entries and exits.

This approach makes it possible to identify differences between stations and day types without creating several separate charts. Tooltips display exact numerical values, while the dropdown menu allows readers to focus on specific groups of stations.

These interactive features follow Shneiderman's (1996) general principles of filtering and providing details on demand.

The second visualisation compares mean annual passenger demand per station between Inner and Outer London.

This chart was introduced after identifying that the original station explorer did not fully answer the geographical part of RQ4.

A bar chart was selected because the comparison involves two geographical categories and a quantitative value. Using bars with a common baseline makes differences in average passenger demand easier to identify.

The geographical groups are based on Inner and Outer London borough classifications rather than Underground fare zones.

Mean passenger demand per station was selected instead of total passenger demand because Inner and Outer London contain different numbers of stations. Comparing total demand could therefore be influenced by the number of stations within each geographical group.

However, this approach has some limitations. The mean can be affected by particularly busy stations, while grouping stations into two categories hides differences between individual stations within each area. A distribution chart or median comparison could provide additional context.

The current station classifications also need to be verified against authoritative station-location and borough-boundary data before the numerical results can be considered definitive.

Together, these two visualisations address different parts of RQ4. The interactive station explorer identifies high- and low-demand stations and their daily patterns, while the geographical comparison explores differences between Inner and Outer London.

Combining these visualisations provides a more complete answer to the research question than either chart would provide on its own.

#### RQ5 — Interactive Commuter Pulse and Monthly Comparison

The final design for RQ5 combines an interactive daily passenger-profile chart with a monthly indexed comparison.

The main chart allows readers to select Oakwood, Angel or both stations, alongside different representative day types and passenger movements.

This reduces the number of separate charts needed while still allowing detailed passenger patterns to be investigated.

Different colours are used to distinguish each combination of station and passenger movement. The legend, tooltips and interactive controls help readers identify individual series and focus on specific comparisons without overcrowding the chart.

The interactive controls allow readers to focus on specific comparisons, following Shneiderman's (1996) principles of filtering and providing details on demand.

The supporting monthly chart compares changes in passenger demand throughout 2024, using January as an indexed reference value of 100 for each station.

This allows relative changes in demand to be compared despite the differences in overall passenger volumes between Oakwood and Angel.

It is also important to recognise that the two charts use different types of data. The daily passenger profiles use modelled NUMBAT estimates, while the monthly comparison uses observed station-demand data. Therefore, the results should be interpreted as separate but complementary perspectives on station activity.

#### Overall Reflection on the Design Process

The development process showed that a visualisation may initially appear suitable but become less effective when applied to real data.

For example, the geographic bubble map considered for RQ4 provided geographical context, but overlapping station markers and difficulties comparing circle sizes made it less effective.

Similarly, the original dashboard considered for RQ5 provided a large amount of detail but made the overall visual story unnecessarily long and complicated.

The development of RQ4 also highlighted the importance of checking whether a visualisation fully answers its research question. Although the initial station explorer successfully displayed high- and low-demand stations, it did not provide a clear comparison between Inner and Outer London. Identifying this limitation led to the introduction of an additional bar chart.

These examples demonstrate the importance of reviewing and improving visualisation designs throughout the development process rather than committing to the first idea. Sedlmair, Meyer and Munzner (2012) discuss premature commitment as a potential problem in visualisation design studies.

Overall, the final visual story uses different representations according to the analytical task. Small multiples are used to examine trends, indexing to compare relative recovery, aligned timelines to investigate transport disruption, heatmaps to explore station-demand patterns and interactive controls to support more detailed comparisons.

## GenAI Disclosure

I used OpenAI ChatGPT to assist with the initial planning of the project and the preparation and cleaning of the TfL datasets. This included identifying potential data-quality issues and suggesting approaches to organising the data for visualisation and help debugging errors(Data errors like displayin NaN and visualisation errors like a missing data columns or misnamed ones).

All the final sketches, words and code are my own.

## References

Munzner, T. (2015). Visualization Analysis and Design. CRC Press.

Sedlmair, M., Meyer, M. and Munzner, T. (2012). ‘Design Study Methodology: Reflections from the Trenches and the Stacks’, IEEE Transactions on Visualization and Computer Graphics, 18(12), pp. 2431–2440. https://doi.org/10.1109/TVCG.2012.213

Shneiderman, B. (1996). ‘The eyes have it: A task by data type taxonomy for information visualizations’, Proceedings of the IEEE Symposium on Visual Languages, pp. 336–343. https://doi.org/10.1109/VL.1996.545307

Greater London Authority (2021). The London Plan 2021.
