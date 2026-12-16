---
id: litvis

narrative-schemas:
  - ../../lectures/narrative-schemas/teaching.yml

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

<!-- Everything above this line should probably be left untouched. -->

# Session 9: Practical Exercises

{(task|}

Use this document as a place to add your answers to the week's practical exercises.

{|task)}

## 1. Comparison of Network Visualization Approaches

| Visualization Type             | Advantages                                                                                             | Disadvantages                                                                                                        |
| ------------------------------ | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| Node-link diagram              | Makes it easy to see how individual nodes are connected and identify groups.                           | Large networks can become cluttered with overlapping lines, making them difficult to understand.                     |
| Matrix view                    | Works better for larger networks because connections are shown as cells rather than overlapping lines. | It can be harder to follow paths between nodes, and the ordering of rows and columns can affect how patterns appear. |
| Sankey diagram                 | Clearly shows the direction and relative size of flows between different groups.                       | Can become difficult to read when there are many categories and crossing flows.                                      |
| OD Map (grid map of grid maps) | Shows where journeys start and end while preserving some geographical context.                         | Can be confusing to understand initially, especially when there are many locations or flows.                         |

## 2. Co-authorship Insights

**Insight 1: Some authors have published considerably more papers than others.**

The bar chart showing the number of papers per author helps identify which researchers have contributed to more publications. This suggests that some authors are more active within the research group.

**Insight 2: Some authors collaborate with more people than others.**

The co-author distribution bar chart shows differences in the number of collaborators each author has worked with. This helps identify authors who are more connected within the co-authorship network.

**Insight 3: Collaborations form groups rather than being evenly distributed across all authors.**

The node-link diagram using the Gephi layout helps show groups of authors who frequently work together. Compared with the random node layout, it is easier to identify these connections. The matrix view can also help identify frequently collaborating pairs.

## Conclusion

I found this session quite interesting because I hadn't really considered how many different ways networks could be visualised. I personally found node-link diagrams easier to understand, although they can become messy when there are too many connections. This also made me think about my TfL project, particularly how I could visualise connections between Underground stations on the Northern and Piccadilly lines. A network diagram could help show how stations are connected and identify important interchange stations, while a matrix view could be useful for comparing passenger flows between stations. Overall, this session helped me understand that different visualisations are useful for different purposes, and I could potentially apply some of these ideas to my final project.
