---
title: "How Verbs are Killing Creativity"
date: 2015-02-15 23:11:41.513 +0000
description: "A new paradigm for the next generation of applications"
image: /blogs/img/how-verbs-are-killing-creativity/01.jpg
medium_url: https://medium.com/@ajmmertens/how-verbs-are-killing-creativity-7b2e58b4cc37
---
<figure>
<img src="/blogs/img/how-verbs-are-killing-creativity/01.jpg" alt="" width="4488" height="2992" loading="lazy">
</figure>

*A new paradigm for the next generation of applications*

---

Welcome to the first installment of the Cortex development blog! We’ll kick this one off with a small story, followed by a profound idea.

---

Late 2011 I was working on a small strategy game. It featured a simple simulation of a population that had to survive in an environment with scarce resources. The key to victory was sustainability: only through modest growth could a population thrive.

The project didn’t go so well. At some point I noticed that just 10 percent of the code was dedicated to gameplay. The rest was glue code, stitching together 3D graphics, networking and user interface. Reluctantly, I pulled the plug on the project. My one man team just couldn’t support a code base of which 90% was dead weight.

Turns out this problem wasn’t experienced only by me.

**Today, app developers struggle for relevance.** On average 85% of smart device owners use between [1 and 20 apps](http://www.statista.com/statistics/300486/mean-number-of-apps-used-regularly-by-device-uk/). Yet [100.000 apps](http://www.statista.com/statistics/263795/number-of-available-apps-in-the-apple-app-store/) are added to the Apple appstore *each month*. If only 0.01% of these apps is worth checking out, that is still 10 new worthwhile apps a month!

Here’s a fact. **Apps that** [**network**](http://flic.io/)**, do** [**better**](https://www.indiegogo.com/projects/flic-the-wireless-smart-button)**.** The reason is simple. Unless you have [really deep pockets](https://www.apple.com/ios/whats-new/continuity/) you‘ll at best impact just a thin slice of a users life. There are many slices to impact, and most users do not micro manage. Thus to reach a critical threshold for usability, apps *must* cooperate.

But cooperation is expensive.

Just like my game, app developers often deal with small team sizes and lots of 3rd party APIs. Keeping focus on an app’s core functionality is hard enough. **Being social easily becomes an afterthought**. This bothered me quite a bit. Being an engineer, I started thinking about how to fix it.

Here is what I found.

**Software engineers are trained to think in verbs.** We all remember the courses on [OOP](http://en.wikipedia.org/wiki/Object-oriented_programming) where we had to spot verbs in a case and translate them into methods. Misery would befall those daring enough to tear down the walls of [data encapsulation](http://en.wikipedia.org/wiki/Encapsulation_%28object-oriented_programming%29). Yet I found verbs to be at the very root of my problem.

You see, there is a near infinite number of verbs and about as many interpretations. API designers hand-pick sets of verbs (methods) and write disambiguating documentation. **Verbs are not machine-readable.** This makes it impossible for APIs to “just” share information.

The solution came in an idea so counter intuitive, it took a while to sink in (or maybe I’m just a slow thinker). To get rid of verbs, I, well, got rid of verbs. **Forget encapsulation.** What remained was naked, unadulterated data. And data *is* machine-readable. Decades of computer science yielded many tools to accurately capture the structure of data.

I later learned that this is an actual paradigm, called **data centricity**, that it is already being successfully applied in many [industrial IT](http://portals.omg.org/dds/) systems, and, with a touch of irony, in [game engine design](http://gamearchitect.net/Articles/DataDrivenDesign.html).

[Cortex](https://github.com/cortexlang) is the project I embarked on three years ago to bring data centricity to the masses. Because the paradigm is here to [stay](http://www.ebizq.net/blogs/enterprise/2009/11/eight_reasons_why_data-centric.php). Those embracing it will gain a much needed and definitive competitive advantage. I’m for one very excited to see how it will transform the industry!

And the game? Guess that’s a project that can wait a few more years… ☺

Sander
