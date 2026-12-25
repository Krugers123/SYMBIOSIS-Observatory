# SYMBIOSIS

Independent research project by Mieczysław Kusowski · [Po polsku](README.pl.md)

Ten years ago, a thought occurred to me. If we could one day build a perfect simulation of our world, someone else might already have done it.

**What if this keeps happening? What if someone built us, too?**

![SYMBIOSIS. A researcher watches a world in which someone is building another world. An eye watches them both.](symbiosis.png)

## From a question to two working worlds

For years, that question stayed with me. I’d watch people learn from one another and wonder how much of what we do today began with someone long gone.

Imagine someone finds a shorter route to water and shows it to a neighbour. A hundred years later, their grandchildren still take that path. Nobody remembers who first walked it.

**When did one person’s discovery become something a whole community knew?**

I wanted to go back to that first encounter and watch what happened next, generation by generation. I didn’t have enough computing power. The software I could get was too slow. And I kept coming back to a problem I couldn’t solve with a faster machine. How do you model one person’s experience so it can shape someone else’s decision?

Two years ago, I started building. The first simulations were simple. Today I run two independent worlds, each with its own clock and history. In one I can follow thousands of years of change. In the other I can pause at a single decision.

[How I got started →](lab/origins.md)

## World 0 · The same coastline 11,600 years later

I go back to year zero in my first laboratory. Sixteen clusters stand out on the map. Now I move forward 11,600 years. Pick a bay on the first map and see who lives around it on the second.

| Year 0 | Year 11,600 |
|:---:|:---:|
| ![Sixteen clusters at the start](world0-start.jpg) | ![Residents spread across the same landscape](world0-11600.jpg) |
| 1,024 residents · 16 founder groups · 0 structures | 1,203 residents · 6 founder groups still represented · 2,738 structures |

Two censuses caught me by surprise. In year 3,000 and again in year 11,600, exactly **1,203 residents** were alive. The first census recorded 13 founder groups. The second recorded just six.

A colour on this map tracks ancestry through one parent. Knowledge can travel to a neighbour. When the last dot of a particular colour disappears, someone in another group might still be building from a design they learned from that group.

By year 11,600 the archive had recorded **212,534 builds** from designs copied faithfully across generations. How many of those designs outlived the group that first made them? That question is still open.

[Follow World 0 through nine censuses →](lab/world-0.md) · [See the laboratory](prototype.jpg)

## World 1 · What can one of 9,078 residents see?

In World 0, I could check whether someone had reproduced another resident’s design. I also wanted to see how a resident would draw on past experience in a situation they had never encountered.

I open year 796 in the World 1 observatory. Just west of the centre of the map, a white circle marks **resident #37802**. On the right is their cognitive model, with eight categories and 1,293 memories.

![World 1 in year 796. The population map and resident 37802’s cognitive model.](overview.jpg)

I can see the entire map. The resident gets readings from their own cell and four neighbouring cells. They have no access to their coordinates or to the clock that tells me year 796 is about to end.

![Readings from five cells, the resident’s choice and the outcome of gathering resources.](perception.jpg)

On the last step of that year, #37802 stayed put and gathered resources. They expected **9.8 units of energy** and got **7**.

Will they choose differently next time? What if they move and meet someone they would otherwise never have met?

[Explore World 1, changes to the terrain and two residents’ profiles →](lab/world-1.md)

## One signal, two histories

Back to the path to water. I see two residents walking the same route. One might have shown it to the other. They could just as easily have found it independently.

I’d like to run two versions of the world from the same instant, just before a signal is sent. In one, the signal reaches its recipient. In the other, it never arrives. First I’d compare the recipient’s next step. Then I’d look at where their descendants live ten generations later.

**How long can we still detect the trace of a single encounter in the history of a world?**

[Read the proposed experiment →](lab/next.md) · [Measurement notebook and limitations](lab/measurements.md)

---

My ambition is to simulate our reality as faithfully as I can. These two worlds let me study a few parts of it. I can start at year zero and watch individual decisions add up to a future I haven’t seen yet.

And sometimes, watching those dots move, I come back to the question I asked ten years ago.

> **What if one day a resident of my simulated world decides to build a world of their own?**

[World 0 data](lab/data/world0.csv) · [World 1 data](lab/data/world1.csv) · [Prediction comparison](lab/data/intervals.csv)
