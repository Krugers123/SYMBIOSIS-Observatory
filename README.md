# SYMBIOSIS

Independent research project by Mieczysław Kusowski · [Po polsku](README.pl.md)

**What does one generation leave behind in the decisions of the next?**

I build simulated worlds to explore how one individual’s experience might shape the lives of later generations. Starting at year zero, I follow residents as they search for resources, learn from one another and sometimes lose discoveries their ancestors made.

In **World 0**, I can follow groups over thousands of years. In **World 1**, I can pause at a single decision and ask what a resident knew before making it.

## Ten years from a question to a working world simulation

Ten years ago, I caught myself wondering what would happen if we could build a perfect simulation of our world.

**If we could do it, couldn’t someone else have done it too? What if this keeps happening? What if someone built us?**

For years, that was my way of looking at everyday life. I’d watch people learn from one another and wonder how much of what I was seeing had begun with someone long gone. I kept coming back to the same thought. What would it take to watch that whole story unfold from the beginning?

### Where I got stuck

I wanted to start at year zero and follow one generation after another. If someone discovered a better route to water, I wanted to see whether their grandchildren would still take it, even if they had no idea who found it.

I didn’t have enough computing power. The software I had access to was too slow for the scale I had in mind. And even with a faster machine, I still needed algorithms that could model what an individual remembers and how that experience might change someone else’s decisions. I spent years turning those problems over.

### Two years ago, I started building

I began with simple simulations. I could watch two residents meet. Then I wanted to come back a hundred years later, find the route they had taken and work backwards to see how it had become familiar to others. That meant keeping a history I could explore at the scale of a whole population or a single life.

## World 0 · The working prototype

I can go back to year zero in the laboratory and see **1,024 residents in 16 distinct groups**. Then I can jump ahead 11,600 simulated years and look at the same coastline.

| Year 0 | Year 11,600 |
|:---:|:---:|
| ![Sixteen clusters at the start](world0-start.jpg) | ![Residents spread across the same landscape](world0-11600.jpg) |
| 1,024 residents · 16 founder groups · 0 structures | 1,203 residents · 6 founder groups still represented · 2,738 structures |

[Open the full World 0 laboratory view in English](prototype.jpg)

The colours track ancestry through one parent. On the right, residents from different groups live close together. Did they learn from one another? The map alone can’t tell me. In the laboratory I can look for a more specific trace, such as a design copied by a later generation and used to build something.

## World 1 · From the map to a memory

World 1 grew out of that research question. The two simulations run independently, each with its own clock and history. The next image comes from year 796 of World 1.

Today, World 1 brings a changing environment, generations of residents and individual memories together in one observatory. Residents search for resources, exchange signals, learn and have offspring. I can open a saved year, choose a dot on the map and look at the experiences behind it.

I feel closer than ever to the world I imagined ten years ago. A faithful simulation of our reality is still my ambition. What I can explore now is one part of that bigger question.

**What carries over from one generation to the next, from year zero into a future I haven’t seen yet?**

![World 1 in year 796 with the population map and resident 37802 side by side](overview.jpg)

### What can resident #37802 see?

The white circle on the map above marks one of 9,078 residents. I can see the entire world. The resident receives readings from just five cells, the one they occupy and its four neighbours. The compass labels and coordinates are visible only to me.

![Five local readings and the outcome of resident 37802’s decision](perception.jpg)

On the last step of year 796, the resident stayed put and gathered resources. They expected **9.8 units of energy** and received **7**. The next time they encounter similar conditions, will that difference change their decision?

### Two residents in the same year

![Eight behavioural measures for residents 37802 and 30392](comparison.jpg)

Residents **#37802** and **#30392** explored equally often (12.5%). Yet they differed in how often their choices drew on associations (0% and 27.1%, respectively). To understand why, I would need to look back through their individual histories.

### The world and one resident in numbers

| Year 796 | Recorded count |
|---|---:|
| Active categories across the population | 69,872 |
| Generalization trials | 27,589,977 |
| Signals | 3,503,347 |
| Categories held by resident #37802 | 8 |
| Memory records for resident #37802 | 1,293 |

The trial count tells us how often the model was tested. To judge how well it learned, we would need to compare prediction errors. These screenshots document one simulation run. Whether the patterns also occur in human societies remains an open question.

## One signal, two histories

Two residents take the same route. Did one learn it from the other, or did they independently find the same source of food? The map could look identical either way.

My next experiment would start from a saved moment just before a signal is sent. In one version the signal reaches its recipient. In the other it never arrives. I would compare the recipient’s next route, then follow where later generations settle. Repeating the experiment across different populations would tell me how often the difference persists.

**How many generations later could we still detect the effect of that one encounter?**

And sometimes, as I watch those dots move, I come back to my first question. What if one day someone in that world starts wondering whether they could build a world of their own?
