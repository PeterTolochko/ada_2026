# Four empirical networks

Advanced Data Analysis III

## Group exercise

How does a conclusion about a network change when you change which relationships count or which actors you include? Each group will investigate this question with a different dataset. Group 1 studies a karate club, Group 2 Florentine families, Group 3 a monastery, and Group 4 a tailor shop.

### Build your network from the two CSV files

Unzip the exercise pack and find the folder named on your group’s sheet. In RStudio, create a blank R script and save it in that folder, alongside `nodes.csv` and `edges.csv`. From the *Session* menu, choose *Set Working Directory*, then *To Source File Location*.

1.  Load `igraph` in your script. Use `read.csv()` to import the two files. Inspect both tables and explain to your group what one actual row of each records.

2.  Build the graph with `graph_from_data_frame()`. What would reversing an edge row mean in this study? Use your answer to choose the `directed` argument. Supply the node table as `vertices` so that everyone on the roster is included.

3.  Name the graph you create `g`, the name used in the examples below. Compare its vertex and edge counts with the two CSVs before starting your group’s analysis.

### What to report

Prepare two labelled plots, a table comparing the original network with your edited version or versions, and one finding illustrated by a particular person, family, or pair. Before you edit, write down what you expect to change. Give each edited graph a new name. Make the plots with `plot()`. When showing a network before and after an edit, reuse the layout of the original graph. If you remove a vertex, keep the coordinate rows for the remaining vertices in their graph order.

##### Describing a network.

`vcount(g)` and `ecount(g)` count nodes and edges. `degree(g)` gives one value per node; `mean(degree(g))` averages them. `sum(degree(g) == 0)` counts isolates. `components(g)$csize` gives the sizes of connected groups in an undirected graph. For a directed graph, `components(g, mode = "weak")` finds groups reachable when you ignore the arrows.

Density is the fraction of possible ties present. For the club, families, and tailor shop, there are $`n(n-1)/2`$ possible pairs. For monastery nominations, each arrow has a direction, giving $`n(n-1)`$ possibilities. Use `edge_density(g)` for your group’s graph.

## Group 1: The karate club

Data folder: `data/group_networks/karate/`

##### The study.

Wayne Zachary studied a university karate club that later split during a dispute between its instructor, Mr Hi, and its president, John A. Members also spent time together outside club practice. That makes it possible to ask whether a pair interacted in just one setting or in several.[^1]

##### Reading the files.

A node is a member. An undirected edge joins two members who interacted. Its weight, `activities`, counts distinct activity settings. The row `Mr Hi,Actor 2,4` means the pair shared four settings. You would need different data to count how often they met. On the plot, H denotes Mr Hi and A denotes John A.

### How much of the club stays connected across several settings?

1.  Count members, ties, and isolates. Calculate density, mean degree, and the size of the largest component. For density, each pair of members is one possible tie, regardless of how many settings they shared.

2.  Compare Mr Hi and John A. For each, report degree (number of partners) and strength (the sum of activity counts over those partners). Draw the original graph with thicker edges for pairs who shared more settings.

3.  Starting from the original each time, keep only ties with at least two shared settings, then at least three. Keep every member. For all three versions, tabulate ties, isolates, and largest component size.

4.  Find a member who retains a partner with the two-setting rule but loses their last partner with the three-setting rule. Use their original edge rows and a second plot to explain how that happened. Which rule would you choose to study contact across several parts of club life?

##### In R.

The edge value is called `activities` in this file, so pass it to the `weights` argument of `strength()` and to the `edge.width` argument of `plot()`. For the first cutoff, `E(g)[activities < 2]` selects the edges you would remove.

## Group 2: Florentine families

Data folder: `data/group_networks/florence/`

##### The study.

John Padgett used historical records to reconstruct alliances among prominent families in Renaissance Florence. Two families involved in the struggle for political control around 1430 were the Medici and the Strozzi. Here you can compare family resources with the position a family occupied among recorded marriage alliances.[^2]

##### Reading the files.

A node represents an entire family. `wealth` is its net wealth in 1427, in thousands of lira. Each edge is one undirected, binary marriage alliance. For example, `Acciaiuoli,Medici` records an alliance between two families. The row gives neither the spouses’ names nor the number of marriages.

### Would wealth and network position point to the same family?

1.  Count families and alliances. Calculate density, mean degree, and largest component size. Identify families with no recorded marriage ties and include them in the denominator for density.

2.  Make a table with family name, wealth, degree, and betweenness. Compare Medici and Strozzi. Which is wealthier? Which has more direct alliances? Which lies on more shortest paths between other families? Predict whose removal will split the network into more pieces.

3.  Use `delete_vertices()` to remove Medici from one copy and Strozzi from a separate copy of the original. For each version report the number of families, alliances, components, and size of the largest component.

4.  Find two surviving families that lose their route to one another in one edited graph. Trace one route they had in the original. Plot the original and that edited graph. What additional evidence would help you assess whether this position translated into political power?

##### In R.

Use `betweenness(g, normalized = FALSE)` for the raw score. The distance matrix in the practical tells you *how far* two families are apart (`Inf` if disconnected). To see *which families* are on one shortest path, give `shortest_paths()` two names. Its `vpath[[1]]` is the vertex sequence for the first destination; `as_ids()` prints their names. Try it, then substitute your own pair.

    route <- shortest_paths(g, from = "Strozzi", to = "Albizzi")
    as_ids(route$vpath[[1]])

## Group 3: Sampson’s monastery

Data folder: `data/group_networks/monastery/`

##### The study.

Samuel Sampson studied the social relationships of novices training to become monks. At several points he asked whom each novice liked most. Your data contain positive nominations from the last of three recorded survey waves. Respondents were asked for three choices; ties in their rankings could lead to an extra name.[^3]

##### Reading the files.

A node is a novice. A directed edge points from the respondent to a person he named. The row `Boniface,Gregory` means Boniface named Gregory. To learn whether Gregory named Boniface, look for a second row in the opposite direction. Each nomination has value one here; the files omit its rank.

### Do the most-nominated novices have the most mutual ties?

1.  Count novices and arrows. Calculate directed density using $`n(n-1)`$ possible ordered pairs. Report mean in-degree, mean out-degree, isolates, and largest weak component size. Why are the two means equal?

2.  List everyone tied for the highest in-degree. Find one pair that nominated each other and one pair with a one-way nomination. Use the rows to explain what you would miss if you ignored the arrows immediately.

3.  Keep only pairs who named each other, with one undirected edge per pair. How many mutual pairs remain? What percentage of original arrows belong to those pairs? Compare component counts and isolates in the two graphs, using weak components for the original.

4.  Compare original in-degree and number of mutual partners for each novice. Find two with the same in-degree but different numbers of mutual partners. Illustrate the difference using both plots. How does the survey’s limit on choices affect the meaning of a missing return nomination?

##### In R.

Use the same mutual-report rule as in the classroom discussion example. If A names B and B names A, the two arrows become one pair. If only A names B, that pair drops out. Count two original arrows for each surviving pair when you calculate the percentage. Use the `mode = "mutual"` option in `as_undirected()` to apply this rule.

## Group 4: Workers in a tailor shop

Data folder: `data/group_networks/tailors/`

##### The study.

In 1965, Bruce Kapferer observed social interactions among workers in a tailor shop in Zambia. He recorded which workers regularly spent time together, for example by chatting or sharing a drink. The data here come from his first observation period and include workers present in both periods of the study.[^4]

##### Reading the files.

Each node is a worker. Each undirected edge is a pair of workers observed socialising regularly. For example, `Kamwefu,Abraham` records one such pair. The file gives each pair one row, regardless of how often the two workers interacted.

### Do a worker’s contacts also socialise with each other?

1.  Describe the whole shop. Count workers, ties, and isolates. Calculate mean degree, density, and the size of the largest component. What does one worker’s degree mean in this study?

2.  Look up Nkumbula and Kalundwe. List each worker’s direct contacts and compare their degrees. Given the number of contacts each has, how many different pairs of contacts are possible in each list?

3.  Make a graph containing only Nkumbula’s contacts and the ties between them. Leave Nkumbula out. Repeat for Kalundwe. Make a table with one row each for the whole shop, Nkumbula’s contacts, and Kalundwe’s contacts. Report workers, observed ties, possible ties, and density.

4.  Draw the two contact groups side by side and label the workers. Use an example from the original edge list to explain the difference between the plots. What does counting a worker’s direct contacts miss about their position in this shop?

##### In R.

Combine `neighbors()` with `induced_subgraph()`. The first function selects a worker’s direct contacts. The second keeps those workers and the ties among them, as in the classroom exercise on seating tables. A contact with no ties to the others still belongs in the plot. Try `layout_in_circle()` to arrange each small group in a circle.

[^1]: Wayne W. Zachary (1977), [*An Information Flow Model for Conflict and Fission in Small Groups*](https://doi.org/10.1086/jar.33.4.3629752). Data from `igraphdata` 1.0.1, `karate`.

[^2]: John Padgett’s historical network data, distributed by Statnet in `ergm` 4.10.1, [`flomarriage`](https://statnet.r-universe.dev/ergm/doc/page/florentine).

[^3]: Samuel F. Sampson’s novitiate study. Statnet’s `ergm` 4.10.1 data, [`samplk3`](https://statnet.r-universe.dev/ergm/doc/manual.html#sampson) (T4 in the original study).

[^4]: Bruce Kapferer (1972), *Strategy and Transaction in an African Factory*. Data from Statnet’s `ergm` 4.10.1, `kapferer`. [Dataset description](https://sites.google.com/site/ucinetsoftware/datasets/kapferer-tailor-shop).
