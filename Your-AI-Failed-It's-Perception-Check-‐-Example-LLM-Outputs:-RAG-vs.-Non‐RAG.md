# Example LLM Outputs: RAG vs Non-RAG

In our experiments, we asked a locally hosted LLM the same question twice:

> “How do I determine how far a character can travel in a day across mixed terrain types during a hexcrawl?”

The only difference between the two tests was the use of a Retrieval-Augmented Generation (RAG) pipeline in the second example, using the same model and the same system prompt. Only the second one had contextual knowledge to draw from.

---

## Response Without RAG

While the response made us smile (with apologies to Sir David Attenborough — the explorer-narrator trope is unmistakable), it’s mostly confident fluff. The movement values might loosely reference real systems, but they’re untraceable and not grounded in the rule set we provided.

> **Note:** The model did *not* receive any background information or rulebook content. It had to rely on internal patterns alone.


_Ah, my dear adventurer, you seek to know the distance your character can traverse in a day across diverse landscapes, eh? Well, let me tell you, it's a bit more complicated than just rolling a d20 and adding some numbers. But fear not, for I shall guide you through the process with the utmost clarity and precision!_

_First, you must consider the terrain types you'll be traversing. Will it be a mix of plains, forests, mountains, and rivers? Each terrain type has its own unique challenges and obstacles that can affect your character's movement._
_For example, plains offer relatively easy travel, with no obstacles to hinder your progress. Forests, on the other hand, can be more challenging due to dense foliage and uneven terrain. Mountains can be treacherous, with steep slopes and rocky terrain that can slow your progress. And rivers can be tricky to cross, depending on their depth and flow._

_Once you've accounted for the terrain types, you'll need to consider your character's physical abilities and the weight of their gear. Are they strong and agile, or are they more frail and encumbered by heavy packs? Their physical prowess and gear can greatly impact their movement speed and endurance._
_Now, let's talk about the distance your character can travel in a day. The amount of ground your character can cover depends on their movement speed, which is determined by their physical abilities, gear, and the terrain they're traversing. Here's a general guideline for movement speeds based on terrain type:_
_- Plains: 20-30 miles per day_
_- Forests: 10-20 miles per day_
_- Mountains: 5-15 miles per day_
_- Rivers: 5-15 miles per day (depending on the river's depth and flow)_

_Of course, these are just rough estimates, and the actual distance your character can travel will depend on a variety of factors, such as their level of exhaustion, the weight of their gear, and any obstacles they encounter along the way._
_To determine how far your character can travel in a day, you'll need to consider these factors and use your best judgment._


---

## Response With RAG

This version includes context retrieved from the actual source material. The model uses these references directly and provides a more useful, concrete answer.


> **Note:** The system prompt was the same. The only difference was the injected context from our RAG pipeline.


_Miles Per AP by Terrain table:_
* _Plains: 6 miles/AP_
* _Coastal: 6 miles/AP_
* _Aquatic: 3 miles/AP_
* _Desert: 4 miles/AP_
* _Forest: 4 miles/AP_
* _Hills: 4 miles/AP_
* _Jungle: 2 miles/AP_
* _Mountain: 2 miles/AP_
* _Swamp: 2 miles/AP_
 
_Movement is measured in hexes per day traveled, or miles per AP by terrain._
_The Basic Movement rules (p 77) incorporate an easy-to-implement interpretation of what is involved._
_The Miles Per AP by Terrain table applies to any mode of transportation._
_Difficult terrain can double the time for movement._

_Question: How do I determine how far a character can travel in a day across mixed terrain types during a hexcrawl?_

_Answer: To determine how far a character can travel in a day across mixed terrain types during a hexcrawl, you can use the Miles Per AP by Terrain table. The table shows the number of miles a character can travel per action point (AP) for different terrain types. For example, in plains terrain, a character can travel 6 miles per AP. In difficult terrain, such as overgrown groves or sweltering swamps, the time for movement is doubled, so the character can travel 2 miles per AP._

_To calculate the total distance traveled in a day, you can use the following formula:_
_Total distance = (number of hexes crossed x AP per hex) + (number of AP spent on movement x miles per AP)_

_For example, if you cross 3 hexes in a day, each with a different terrain type (plains, coastal, and aquatic), and you spend 4 AP on movement, your total distance traveled would be:_
_Total distance = (3 x 6) + (4 x 3) = 18 + 12 = 30 miles_


---

## Summary

- **Without RAG:** The response was confident, verbose, and ultimately unhelpful. Like the bard at your local tavern.
- **With RAG:** The response was structured, traceable, and directly based on rulebook data.
- **Lesson:** Grounding the queries in real data made a big difference. RAG closes the gap between storytelling and accurate decision-making. 

If you’d like to see the system prompt or code used to generate these results, visit the main repo:
[AI GM Assistant on GitHub](https://github.com/liminalfield/ai-gm-assistant)