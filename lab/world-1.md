[SYMBIOSIS](../README.md)　/　03　/　[Polski](world-1.pl.md)

# World 1 · From the map to a memory

I built World 1 to study how residents use experience when they encounter something new. The two simulations run independently, each with its own clock and history. The next image comes from year 796 of World 1.

Today, World 1 brings a changing environment, generations of residents and individual memories together in one observatory. Residents search for resources, exchange signals, learn and have offspring. I can open a saved year, choose a dot on the map and look at the experiences behind it.

I feel closer than ever to the world I imagined ten years ago. A faithful simulation of our reality is still my ambition. What I can explore now is one part of that bigger question.

**What carries over from one generation to the next, from year zero into a future I haven’t seen yet?**

![World 1 in year 796 with the population map and resident 37802 side by side](../overview.jpg)

## A changing world needs a record of our own choices

World 1 began with 256 residents and no active categories. A category lets a resident group similar experiences. The same number can mean different things to two residents.

![Residents and active categories from year 0 through year 796](figures/world1.svg)

| Census | Residents | Active categories | What changed |
|---:|---:|---:|---|
| 100 | 673 | 11,969 | The highest recorded generation index was 4. |
| 334 → 335 | 1,260 → 1,263 | 24,815 → 24,880 | We introduced additional opportunities to work with materials and demonstrate actions. |
| 366 → 367 | 1,400 → 1,390 | 24,727 → 24,969 | We expanded the map to study movement beyond the original territory. |
| 417 → 418 | 1,571 → 1,577 | 27,020 → 27,517 | We changed coastlines, connected land masses and removed shortcuts across the old boundary. |
| 500 | 2,518 | 27,255 | More residents shared almost the same total number of categories as in year 417. |
| 796 | 9,078 | 69,872 | The highest generation index reached 29. |

The dashed lines mark the last censuses before the two geography changes. We preserved residents’ positions and memories through the coastline change. We also changed the resources and routes available to them. To estimate the effect of those changes, I would need a parallel history starting from the same census with the old geography intact.

## A different picture per resident

From year 417 to year 500 the population grew by 947, while the total number of active categories grew by just 235. Dividing by the population gives **17.2 categories per resident** at the first census and **10.8** at the second. By year 796 the mean was **7.7**.

Did individuals lose categories? Or did many young residents enter the population with fewer experiences? A useful next check would compare residents of similar ages and follow the same individuals across censuses.

[Download the thirteen censuses](data/world1.csv)

## What can resident #37802 see?

The white circle on the map above marks one of 9,078 residents. I can see the entire world. The resident receives readings from just five cells, the one they occupy and its four neighbours. The compass labels and coordinates are visible only to me.

![Five local readings and the outcome of resident 37802’s decision](../perception.jpg)

On the last step of year 796, the resident stayed put and gathered resources. They expected **9.8 units of energy** and received **7**. The next time they encounter similar conditions, will that difference change their decision?

## Two residents in the same year

![Eight behavioural measures for residents 37802 and 30392](../comparison.jpg)

Residents **#37802** and **#30392** explored equally often (12.5%). Yet they differed in how often their choices drew on associations (0% and 27.1%, respectively). To understand why, I would need to look back through their individual histories.

## The world and one resident in numbers

| Year 796 | Recorded count |
|---|---:|
| Active categories across the population | 69,872 |
| Generalization trials | 27,589,977 |
| Signals | 3,503,347 |
| Categories held by resident #37802 | 8 |
| Memory records for resident #37802 | 1,293 |

The trial count tells us how often the model was tested. To judge how well it learned, we would need to compare prediction errors. These screenshots document one simulation run. Whether the patterns also occur in human societies remains an open question.

---

← [World 0 · What survived?](world-0.md)　·　[SYMBIOSIS](../README.md)　·　[Measurement notebook](measurements.md) →
