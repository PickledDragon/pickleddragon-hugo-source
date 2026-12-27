---
title: "Everyday local rationality: Tourists looking for a rental car in Åndalsnes"
date: 2026-12-25
slug: "local-rationality-in-action-picking-up-a-rental-car-in-andalsnes"
draft: true
categories: ["engineering"]
tags: ["local-rationality", "human-factors", "postmortems"]
---

![A cruise ship docked at Åndalsnes, with mountains reflected in the still water](/images/posts/rental-car-in-andalsnes/cruise-ship.jpg)



Åndalsnes, Norway. Little tourist town at the mouth of the river Rauma where at least one cruise ship docks every day and spends a few hours for the passengers to get out and enjoy. It is also the starting point for [The Rauma Railway](https://www.thegoldentrain.com "_blank") (Raumabanen) which Lonely Planet called the world's most scenic railway line. What it means in essence is Åndalsnes receives its fair share of tourists throughout the cruise season from all over the globe. The town is full of souvenir shops, restaurants, cafes, rental car companies and everything tourists need.

<!--more-->

When you're walking the streets of Åndalsnes, you'd come across the below office. Let's say you're a tourist wanting to rent a car to get the most out of this stop on a quick road trip before the ship leaves in 8hrs or so. What would come to your mind?

{{< figure src="/images/posts/rental-car-in-andalsnes/andalsnes-avis-door.jpg" alt="Office entrance with an Åndalsnes Avis sign below a SpareBank 1 sign" caption="Office front door with a board that says Åndalsnes Avis. Own work. August 2026." >}}

That's a rental car company, isn't it? We should be able to just walk in with a credit card, identity documents, (international) driving license and get a Ford Focus for that little road trip.

Well, surprise, surprise. Åndalsnes Avis is the local newspaper that has been reporting on fjords, fish prices and whatever else the locals are interested in for a hundred years. Avis just means newspaper in Norwegian. It means exactly what it says on the tin - Åndalsnes Newspaper. Just that international travelers who do not know the language get confused with the global rental car company that they have seen in airports, train stations and their own towns. Some of us may have even used it in the past in other cities. Sadly, that knowledge isn't useful in the Åndalsnes context.

When I saw the board for the first time, I thought exactly the same - rental car company. I went to Åndalsnes by car and did not need a car, otherwise I would have been the one-hundred-and-twenty-seventh person to make this same mistake\*

How do we know there have been tens of people making this mistake? Look at the below picture.

{{< figure src="/images/posts/rental-car-in-andalsnes/notice-english.jpg" alt=`Poster on the glass door reading "Dear tourists, Åndalsnes Avis is a newspaper", with directions for car rental` caption="Poster on glass door that says 'This is a newspaper'. Own work. August 2026" >}}

One does not simply paste such a message for a one-person or two-people mistake. One would do that when tens of people walk into a newspaper's office asking if they can rent a Ford Focus for half a day.

Now if we think an English language poster would fix the situation, no-no-no. Look at the next one.

{{< figure src="/images/posts/rental-car-in-andalsnes/notice-asian-languages.jpg" alt=`A handwritten note saying "This is a newspaper!" next to a poster in Japanese, Chinese and Korean` caption="This is a news paper message in Japanese, Chinese and Korean. Own work. August 2026" >}}

Same message in Japanese, Chinese and Korean languages with pictures. I'm pretty sure Åndalsnes gets a lot of tourists from the far east as well.

Most people would look at it, have a chuckle and walk away, continuing their business. I couldn't. When I was in Åndalsnes, I was walking around with an accepted CfP for ING's TechFest, our annual internal tech festival. My proposal was titled "Why do smart people do seemingly stupid things". Yes indeed, a spicy title.

When I came across this one, it screamed local rationality to me, the very first concept I introduce in my talk (Yes NDM folks, it is RPD as well but even with the longest slot in the conference (50mins!), it wasn't in my scope). This instance was the best stage opener I could ever ask for. I could even do that on stand-up comedy style (spoiler: I did not).

For those who are not familiar with the concept of local rationality principle, it says

> People do things that make sense to them, given their goals, understanding of the situation and focus of attention at that time[1]

That's not error or stupidity. It is just humans being what we truly are. I encountered this topic for the first time in Sidney Dekker's seminal work - The Field Guide to Understanding Human Error. Later I read the works of David D. Woods and Richard I. Cook from the late 90s pointing in the same direction.

According to Local Rationality principle, when people make decisions, their context has a significant bearing on the decision. What they know and moreover, what they do not know influences the decision. Their goals and time pressure often make things worse.

Using local rationality principle, we can explain how it made sense to tens of people to walk into a newspaper's office to ask for a rental car.

- They have time constraints to get a car, make it back before the cruise leaves
- They are missing the knowledge of the Norwegian language where Avis is Newspaper
- They've been primed by the global presence of a rental car company Avis. People have seen them everywhere and might have even used it.

It is a reasonable inference that "this must be a rental car company".

Bonus: If you pay more attention, you'd see another handwritten note that says "We don't have cash". There are people walking into 'Åndalsnes newspaper' requesting cash as well. This group is primed by the huge ass "SpareBank 1" logo right above the entrance of the newspaper as seen in the image below. The bank's entrance is the one on the left side of the newspaper's office.

{{< figure src="/images/posts/rental-car-in-andalsnes/street-view-sparebank.png" alt="Street View of the building, showing SpareBank 1 signage above the Åndalsnes Avis entrance" caption="Screenshot from Google Street View. (C) 2026 Google." >}}

Why would anyone do that? Installing a board on top of somebody else's entrance?

My hypothesis is aesthetics. When you distribute 3x boards horizontally, it should look good first of all. There may not be other places on the building where all of them would fit. That's likely how a bank's logo ended up on top of a newspaper's entrance and confusing a cohort of people. Whoever made that decision wasn't stupid either, their decision made total sense to them as well. If we're to trust Google Street View history, this change came live somewhere after October 2019.

Now, I'd leave you some homework too, go to Google Street View, look at how this street evolved between available snapshots, you'd see some branding tension going on.

Local rationality can play its role in decisions that engineers and engineering teams take. When those decisions contribute to spectacular failures, they may even show up in our incident postmortems as "bad" decisions. Mix a bit of hindsight bias and these decisions may even get highlighted as a classic "You should not have done that".

So the next time you catch yourself thinking "why on earth would anyone do that?", think of the newspaper office in Åndalsnes. These tourists were not being silly. They had a ship to catch, a word they did not know and a name they thought they did. Ask the Sidney Dekker question - "How did that make sense to them at that time?" and you'll usually learn something about the situation, not just the person.

And if you're in Åndalsnes and need a car, Grand Hotel Bellevue is just around the corner. Have a great holiday season. 🙂

\*Just a made up number. I am just too cinematic to be normal ;)

## References

1. <https://skybrary.aero/articles/local-rationality>
