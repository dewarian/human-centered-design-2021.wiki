**Table of Content**

- [Introductions 👋](https://github.com/dewarian/human-centered-design-2021/wiki/Week-One#introductions-)
- [Problem 🤔](#problem-)
- [How did we test? 🧪](https://github.com/dewarian/human-centered-design-2021/wiki/Week-One#how-did-we-test-)
- [Conclusions 🧐](https://github.com/dewarian/human-centered-design-2021/wiki/Week-One#conclusions-)
- [Bibliography 📚](https://github.com/dewarian/human-centered-design-2021/wiki/Week-One#bibliography-)

# Introductions 👋

Starting with inclusive design, Inclusive design focusing on one person, Darice.\
Darice is a 39-year-old Aruban who has been living in The Netherlands since she was 19 years old.
What makes her interesting you might ask? She always had her hearing impaired but not completely, in high school she started wearing hearing aids. Slowly but surely because of circumstances, she became completely deaf on a later age.

# Problem 🤔

What 'problem' are we trying to solve for Darice? The assignment we received is that we have to improve her experience in either podcasts or closed captions, but will focus on podcasts.

**What is the problem with Darice and podcasts?** Well they aren't friendly for someone who became deaf. She has to rely on the transcript, usually, a long robotic text which isn't always available or is but on a much later date. To sum up, transcripts are very bland and require constant checking whether they are available or not.

We are tasked to improve this experience and make it more pleasurable. We cannot change the world in a single night but we can take baby steps to improve it, First, we throw out the big pieces, we cannot change the way Spotify works in a short period, demanding that they create a piece of software that transcripts every podcast or asking YouTube to improve their Dutch Closed-Captions while the English auto-generated captions aren't even in order.

**So what can we do?** Creating something that Darice can enjoy, is accessible (which is important to her), and reminds her of the human interaction. What does this contain?

- Human imperfection
- Convenience at the fingertip
- Differentiation between speakers
- Easy but pleasurable

The first few assumptions we had before talking to Darice were;

1. "It is difficult to follow when who speaks", "It is pleasurable to read what the other party said", "emotion in the text".
1. "With a highlight, highlighting which text is being said while being able to fast forward and rewind.", "Visualising a podcast in a chat like manner, showing emotion like [apple messages](<https://www.pinterest.dk/pin/567805465519958978/?amp_client_id=CLIENT_ID(_)&mweb_unauth_id={{default.session}}&amp_url=https%3A%2F%2Fwww.pinterest.dk%2Famp%2Fpin%2F567805465519958978%2F&open_share=t>)".
1. "Show emotions based on colour, visualizing text with animations based on the emotion".
1. "emphasizing on parts of the text based on the tonation".

So based on these assumptions and what we later learned from testing I came to the conclusion, we have been mixing the two assignments up, we want to create a pleasurable experience for transcribed podcasts, not for closed captions.

# How did we test? 🧪

We tested the assumptions we made with small rapid components created in plain HTML, CSS, and JavaScript. Each teammate created a component that we wanted Darice to test. To know what font size is preferable, How she liked a certain part of a bigger picture if she had a preference in how long a paragraph is, what her thoughts were on colour use or animations.

These components can be found on the Github pages of [Nathan Neelis](https://nathanneelis.github.io/human-centered-design-2021/font-emotion/font-emotion.html).

In the interview with Darice we started with some introductions, information about ourselves, information about her, her history with hearing impairment and being deaf, what her profession is <sub><sup>(she's a front-end developer 🖤)</sub></sup> and then started asking questions about the topics we wished to learn more about.

I'll mention some insights which I've found most particularly interesting.

- Spotify does not help people with hearing impairment by adding a transcript to their podcasts. Darice has to check out the podcast, navigate to their user page, go to their own website, and then look if they have a transcript for that podcast _(it gets worse, if they don't, she has to revisit the website on a later date to see if they have added the transcript)_.
- Her favourite tv-show, Friends, used a real audience for the laugh track, to see whether the jokes were actually funny or not. This shows how important the script actually is, not just for "regular" people but also people like Darice, Expression, scene, setting, visuals, in general, bring the story to the viewer.
- TED is one of the very few companies that do it right, their shows, podcasts, and livestream contain at least a transcript as they are pro-accessible.
- Darice rather want colours to be used to differentiate between speakers than to distinguish emotions. Transcripts aren't read word by word but are scanned through.
  - No pictures as those distract too much and "I don't want to stare at someone when I read.".
  - Likes how the transcript is separated in text bubbles.
- Differentiating emotion based on colour is an 'eh', currently, they are shown by mentioning a specific emotion in brackets or parentheses. What Darice might find cool is to append a spoken sentence with an emoji depicting the emotion present at that time.
- Darice finds it important that if a website or book is mentioned that it's directly available and not somewhere in the depths of hell called the bibliography. This also makes the transcript :sparkles: interactive :sparkles:.
- Enjoys the accessibility and ability to change the font size and leading, including and most importantly, <br>🌚 dark mode 🌚.

More can be found in [my transcription of the conversation we have had with Darice](https://www.notion.so/Notes-Darice-8b1c0b8760294660b707ead54e903817).

# Conclusions 🧐

So what did I find out from this session with Darice? I've found out that life isn't easy on the internet if you have a hearing impairment, it can also be incredibly dull, hence interaction and visual stimulation are **key**. She isn't blind, she can see colours perfectly, so the boring old textbook transcript needs to get a makeover.

It needs an uplift, make it enjoyable to read, make it humane and make it visually attractive, and as of last and especially not least, **accessible**.

So the topics I would like to point my focus towards to would be the following:

- Accessible for all.
- Dark mode.
- Distinction between speakers based on colour.
- Enable the _experimental_ hyper-advanced language of the decade; Emojis 🤪.
- Enjoyable experience, make it chat-like. Humans make grammar and spelling errors.
- Interaction with the text, Darice can navigate to the websites and books by clicking on them (or hovering over them).

The following topics I will put on the sideline:

- Changing a big company like Spotify or Netflix.
- Focussing on emotions as there is no real interest in.
- Creating a transcript service for the whole wide web.
- A product that curates to the need of people with a hearing impairment, a place where they can find videos, podcasts, and more with a transcript, without having to navigate through many pages to see if the desired media even has a transcript.
- A product that sends reminders or texts that a podcast became available with a transcript.

# What's next 🔮

What am I planning to do for the next round of testing? Currently I would like to expand the idea of creating a transcript for a podcast (maybe about the sitcom Friends or a TEDtalk) in a chat like manner emphasizing on colour, similar to how Whatsapp handles a groupchat.

To carry over certain elements from the previous test I would need to create the following for my idea:

- Changeable font-sizing and leading.
- `Max-width` of `65ch` on paragraphs and or `600px`.
- Colours to differentiate speakers.
- Dark mode on the concept.

An idea that came to me while I was writing this article is incorporating my conclusions or assumptions in the concept itself, so Darice can read it and tell her opinion about it as she is not only the target but also a senior in the frontend-development scene.

# Bibliography 📚

<sup><sub>Kinda ironic don't you think?</sub></sup>

[Transcription of the interview with Darice De Costa, N. Bommezijn, 2021](https://www.notion.so/Notes-Darice-8b1c0b8760294660b707ead54e903817)  
[Cumulative collection of components to test with Darice De Costa, 2021](https://nathanneelis.github.io/human-centered-design-2021/font-emotion/font-emotion.html)  
[Course Assignment, HvA CMD Minor Web Development, K. Reynders, V. van Gemert, 2021](https://github.com/cmda-minor-web/human-centered-design-2021/blob/master/course/Opdracht.md)  
[Cumulative collection of notes, Team Darice, 2021](https://docs.google.com/document/d/1ZsZj-KA7TAlmOElhN-op57KyOdlNyTn1t_NAczW1kDg/view)
