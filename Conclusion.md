 
**TABLE OF CONTENT**

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [What is exclusive design?](#what-is-exclusive-design)
- [Who is the lucky one?](#who-is-the-lucky-one)
  - [What is the problem?](#what-is-the-problem)
- [How do we solve this problem?](#how-do-we-solve-this-problem)
  - [What to do with this info?](#what-to-do-with-this-info)
    - [Third time's the charm](#third-times-the-charm)
- [Darice and exclusive design](#darice-and-exclusive-design)
- [Bibliography](#bibliography)

<!-- /code_chunk_output -->


# What is exclusive design?

The internet is for all people who have access to it, it is created and developed by those people, it works for everyone, is consistent, considers all contexts, prioritises content, and adds value to the internet.

What did I just describe? **Inclusive Design**.

**Exclusive design** is the exact opposite, Exclusive design it tailor made for a ~~specific group~~ singular person. Just like inclusive design has some principles, exclusive design does too, particularly the opposites.
* **Study the situation**: instead of thinking of every context, think about the specific situation and build ontop of that. Do I understand the differences between the context of the people (with disabilities) well enough? <span style="color:red;">Do not assume it</span>.
* **Ignore convention**: While the web is supposed to be consistent, it may not be practical for everyone. inheritably these conventions were made by us, designers, for designers and not for 'normal' people. 
* **Prioritise identity**: One would usually focus on the content for the web but what if you focus on your target, the person you wish to create something for? You, the designer are not the target, thus why not have the target design with you.
* **Add nonense**: Why make it just functional? The web was made to share ideas, so why not share your exclusive creative ideas you've come up with? Make it new and interesting.

What can I do with these principles? When used correctly <sub>(correctly does not mean this order)</sub> it would create an experience that is most comfortable and enjoyable to use for the person and will ruin its previous experiences with it.

# Who is the lucky one?
<img src="https://pbs.twimg.com/profile_images/1177901516889440257/VJHRWoWt_400x400.png" align="right">

Darice de Costa, a 39 year old Aruban woman who has lived the past 19 years in The Netherlands. She is a front-end developer with a passion for accessibility and inclusiveness. 

What makes Darice the candidate for exclusive design? Darice is deaf (not Deaf) since 2007. Before that she had an hearing impairment all her life until it completely took her hearing. Ever since that moment she wasn't able to hear any sound, not even from her favourite show [FRIENDS](https://nl.wikipedia.org/wiki/Friends_(sitcom)).

## What is the problem?

The challenge was to give her a part back, how to make the auditory experience without the use of sound, particularly podcasts.

Darice still listens to podcasts, but not like someone who listens to the podcast, she is dependent on something called a _transcript_. A transcript is the textual format of what has been said in the podcast, you could see it as the script for Rachel Green in the show FRIENDS. This sounds fun and all but there is a slight problem, a transcript is not always available, nor instantaneously whenn the podcast is released. Darice sometimes has to wait for weeks! WEEKS!

Thus the challenge is to improve the experience with podcasts for Darice.

# How do we solve this problem?

Plainly? By getting to know Darice, her preferences, her wishes, and her earlier experiences. But it doesn't end here, because with that information we can create some assumptions. Those assumptions ofcourse have to be tested.

[How to test with someone like Darice](https://github.com/dewarian/human-centered-design-2021/wiki/Testing)

**What were those assumptions?** A few assumptions the team and I had were that _emotions was difficult to interpret_, _Where the tone of voice was at_, _difficult to follow_. Why these? Because that is what I see when I read a transcript.
<details><summary>Screenshot TedTalk Transcript</summary><img width="840" alt="image" src="https://user-images.githubusercontent.com/13199349/116480869-752c8980-a882-11eb-9f57-f01f4b4e851a.png">
</details>

The team and I tested those assumptions together as a team with each their own perspective of the test. From the testing we gained a few conclusions:
* The internet is too perfect, for someone who misses hearing, it creates a void, it longs for human error.
* Emotions on the screen could be interesting.
* Darice unlike this subject is pro inclusiveness and desires conventions.
* Videos which Darice does not know by heart (e.g. not FRIENDS) are required to have a closed-caption otherwise there is no use of watching it.
* Darice is a true developer, she cannot choose thus wants all the options!
* With the help of a typing interpreter we could communicate on a verbal level.

<sub>[More information about the first test](https://github.com/dewarian/human-centered-design-2021/wiki/Week-One)</sub>

## What to do with this info?

Iterate! Iterate the next assumptions based on the tests you did with Darice and what the others have tested. What does this mean? It means that with the conclusions from the first test I have to create a new test to find out more about Darice and her experience with podcasts.

Thus I started wondering what is important to her in a podcast, what does she notice and what doesn't she notice.

Unlike others I started honing into a particular problem, making a podcast humane instead of adding emotions to it. Thus I started concocting a test that somewhat represents a podcast with information and the transcript. I started with writing some questions on the webpage so Darice could read it without the help of the interpreter, this allowed me to have a finer control of the session and focus on how Darice acts upon the questions.

I was curious about the following:
* How important is the podcast information to you?
* What does it mean to you when the transcription text is not fully visible?
* What is your opinion about Accesskeys?
* What annoys you from transcripts?

With these Darice faithfully went through my new test and replied to the questions I asked her. 

In a similar fashion I duly noted these answers and compiled a new set of conclusions. For me the most important one was her reaction to the transcript, As my question hinted to it, she solely focussed on the interaction of it. _'Why is it transparent?', 'Can I disable the transparency so I can read through it quickly?'_ Yet she did not notice the way I wrote the text which was interesting, my impression was because of the emphasis on opacity.

My most notable conclusion when I was testing with Darice for the second time was that she was looking for text that is easily readable, clear cut, interactions that are normal for her. Others have tested to show the transcript in a chat like manner which gave me the following ideas:

> → What if I keep the standard layout of a transcript but cut em SHORT :scissors:.
> → Do I also test emotions?

After talking with the student-assistant Leonie <span style="color: gray;">(confirmed my thought of making it more humane)</span> and teacher Vasilis <span style="color: gray;">(adding a commentbox for people like Darice to give feedback on the transcript)</span> I actually came up with another idea, one I disregarded before.

> What about making it easier to find an available transcription or be alerted when one is available?

I disregarded this particular idea because I didn't want to chase existing companies or create a tool she has to use externally. But what if I could do it simply in a subscription like manner?

<sub>[More information about the second test](https://github.com/dewarian/human-centered-design-2021/wiki/Week-Two)</sub>

### Third time's the charm
Thus enter the third test where I tested new elements to research, What gets Darice her preference and what is her opinion about subscribing.

Conclusion? 
Creating a transcript that allows her to subscribe for when a transcription is available is something she wishes for. But she want it to be done responsibly, No newsletters to her e-mail if she just wishes for a notifiication that the transcription is available. Besides this _YES_ moment she also wishes for text to show information within the text, not at the end.

With this I could create a proof of concept that is exclusively for Darice.

<sub>[More information about the third test](https://github.com/dewarian/human-centered-design-2021/wiki/Week-Three)</sub>

# Darice and exclusive design

[Exclusive transcript page for Darice](https://www.dewarian.github.io/human-centered-desig-2021)

**Study the situation with Darice**
The situation with Darice is that she has become deaf, she cannot hear a podcast like others can. But that does not mean she is similar to other people who are deaf. Darice has clear memories of sound, music, speaking etc. But on the internet she might miss human error the most, because of the internet is being prioritised on content, I altered and tailored the content to have linguistic errors.

![](https://user-images.githubusercontent.com/13199349/116502427-c0ab5b80-a8b3-11eb-9143-bae6403daf5a.png)

**Ignore conventions for Darice**
The web says 'use conventions', coincidentally as Darice is a front-end developer that advocates accessibility and inclusiveness she **really** likes the conventions for accessibility, thus it felt kind of counter-intuative. But as mentioned creating a human experience is all about breaking conventions. Human text is part of this. 

![](https://user-images.githubusercontent.com/13199349/116501439-0f0b2b00-a8b1-11eb-978e-aaa0baa827d1.png)

**Prioritise Darice's identity**
As exclusive design is about focussing on a single personn over content, it is important to know what Darice likes. Besides her favourite show FRIENDS, she likes to read tedtalks, less is more design, science-fiction, food, and the human mind.

To incorporate Darice's identity I opted to pick something we have in common, 'less is more'. Therefore the proof of concept incorporates a design principle we both like and use a podcast about her favourite show.

![](https://user-images.githubusercontent.com/13199349/116502482-e20c4780-a8b3-11eb-842f-19cbba043c60.png)

**Add nonsense for Darice**
Things I've thought that were nonsensual to test were proven to be the most successful in Darice her eyes. I thought testing an idea where she could subscribe would give negativity gave me the biggest response as of yet. This showed me that ideas a run-of-the-mill designer deem unworthy become the most valuable aspects of testing. It might not work elsewhere

>  “They don’t know that we know they know we know.” 
> -- Phoebe, friends


# Bibliography

* [Profile Picture Darice de Cuba, Twitter 2021](https://twitter.com/darice)
* [Human-centered-design-2021 Github, CMDA-Minor-Web, 2021](https://github.com/cmda-minor-web/human-centered-design-2021)
* [Exclusive Design, Vasilis van Gemert, 2021](https://exclusive-design.vasilis.nl/)
* [Script for Friends episode 101, guineapig, 2021](https://fangj.github.io/friends/season/0101.html)

<details>
<summary>Subject requirements</summary>

Leerdoelen
* Leren hoe je (design) principles in een ontwerp kan toepassen
* User needs begrijpen en gebruiken in je ontwerp
* Leren hoe je moet testen en de resultaten gebruiken voor het verbeteren van je ontwerp.

 rubric
 |Leren hoe je (design) principles in een ontwerp kan toepassen|User needs begrijpen en gebruiken in je ontwerp|Leren hoe je moet testen en de resultaten gebruiken voor het verbeteren van je ontwerp.|
|--|--|--|
|student kan uitleggen wat exclusive design principles zijn|Er is een user scenario geschreven dat aansluit bij de identiteit van de test persoon.|De student kan een test opzetten.|
|Student laat zien hoe de exclusive design principles zijn toegepast||De student kan testresultaten toepassen om een ontwerp te verbeteren.|
|readme beschrijving van opdracht uitgelegd, probleem duidelijk beschreven en hoe het is opgelost|||

Exclusive design principles
* Study situation
  * Do I understand the difference between contexts of people with disabilities well enough? My assumption is that we don't.
* Ignore convention
  * Original said use conventions, Vasilis wonders "do current web design conventionns work for people with disabilities?" conventions are currently made by and for designers. those might not work for non-designers.
* Prioritise identity
  * Observing situation of poeple with disabilities, and designing things specifically for them is a good first step. what if we let people with disabilities play an active role in the design process? designing FOR becomes designing WITH. 
* Add nonsense
  * Can we lift accessible web design beyond functional? To answer that, it is a matter of adding nonsense, try to come up with some ideas with higherr conveptual level lthan the obvious. make it new, interesting etc.

  Why these principles? because we can. creating incllusive design websites allow people with disabilities to lead a more independent life.
</details>