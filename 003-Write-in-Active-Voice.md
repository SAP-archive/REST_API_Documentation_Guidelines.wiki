# Write in active voice

"WaaS" up and welcome to the Writing-as-a-Service blog. Our API [Style and Standards](https://github.com/YaaS/REST_API_Documentation_Guidelines/blob/master/010_About_Style_And_Standards.html.md#style-and-standards) recommend always using active voice in technical content, and never passive voice. In this post, we'll discuss what is active voice, why it is recommended, and how to avoid its nemesis, passive voice. We'll also provide tips on how to refer to the subject of your content in active voice sentences when you need to avoid identifying the subject altogether, as in "We implemented a code change that disabled the production environment." 

Everyone wrestles with how to restructure sentences, refer to ourselves, and address the reader when it’s inadvisable to use passive voice. Even though passive voice is not grammatically incorrect, using it in technical documentation can create confusion and misunderstanding. For example, the following, passive-voice text has potentially conflicting meanings. What are some possible interpretations? Take a few moments to think about it and compare your guesses to mine. 

>The parameter for limiting image size was changed from `maxSize` to `size`. In the current version, the parameter that was changed can be used in the POST call.” 

What did you guess? Aside from lacking enough information about the change, the second sentence doesn’t clarify whether the reader should send a POST call using the new parameter, `size`, or using the parameter that “was changed,” which is `maxSize`. What if the reader’s current version doesn’t include the new parameter? Can readers use `maxSize` as well as `size` in the updated version? There’s no way to know except to infer the meaning and await a response code. 

Before we get too much further, let’s define active voice. No, that’s not the little voice in your head that says you should hit the gym instead of binging on Netflix. In the English language, active voice makes clear who does what without using extra words. 

In active voice, the subject performs an action. Sometimes there is a recipient of the action, for example, the pen in “I pick up a pen.” The recipient, however, is not the focus of the sentence. According to some grammar experts, the action should use a “strong" verb. “Strong” here doesn’t mean the verb must be an aggressive action. It just means the verb succinctly describes the specific action without using additional words that cloud the meaning. But let’s have fun with a “strong" verb in this example:  

>Active voice: “Frank hammers the code into the command-line interface.” 

You could also say, “Frank is hammering the code into the command-line interface,” and while this isn’t actually passive voice — it is just present progressive tense — you should avoid progressive constructions in technical docs because they add unnecessary words and are not as clear as “Frank hammers the code.”

In passive voice, the writer reverses the order so that the object of the action, which is doing nothing, takes the verb. For example:

>Passive voice: “The code was entered by Frank.”

The code gets top billing and a passive verb, “was entered”, that implies it did something when, really, Frank did all that button-mashing. We can achieve active voice by simply reorganizing the objects, Frank and the code, so that Frank, who performs the action, comes first.

How can you avoid referring to yourself or others when you can't use passive voice and a style guide prohibits using “we” and “you”? This is important in WaaS world, because our Style and Standards recommends using "you," but never "we," "us," or "our." These are acceptable in the WaaS blogs because this is not technical documentation, but even if you don't abide by our Style and Standards, there are times when it’s not appropriate to say who performed an action because you don’t want to place blame, truly don’t know who did it, or because it is entirely irrelevant to the content. An example common to the software world is an outage notification. Here’s an example of what not to do: 

>“An error was made in the old version that caused a system outage. A system update would have mitigated the effects of the outage if you had already performed it. We recommend that you update your system if you had not done so before the outage.” 

This is necessary information for users, but oftentimes we don’t want to point fingers (Frank spilled a beer on the old code) or, in this case, refer to ourselves (we totally messed up). So how can we avoid using passive voice while not referring to ourselves? What would you change? Let’s restructure the sentence to put an actor first in each sentence, followed by its action: 

>“A system outage occurred for five minutes at 4:00 AM for users running v1. If you are still using v1, update to v2 as soon as possible. The update corrects issues in v1 that can lead to outages.” 

Voila. We just made the notification easy to read, difficult to misunderstand, and laid no blame. (You’re welcome, Frank.) We used past tense when we said an outage “occurred,” but we didn’t use passive voice. Removing ourselves and our audience from the focus of the sentence doesn’t require passive voice. It just requires restructuring the sentence to objectively describe what happened. 

Even though we have a more informal vibe here at WaaS, technical documentation is all about helping readers find information easily so they can get sh** done quickly. While we can continue to introduce improvements and fixes in fun, attention-grabbing ways, we can also strive to use active voice to avoid confusion and misunderstanding. Put yourself in the reader’s place and ask yourself, “Could the reader misunderstand me in any way?” If the answer is yes, try to reorganize the sentence into an active, actor-verb-object construction. 

That said, the whole passive voice issue is so confusing that even Strunk and White, the authors of that ubiquitous college style guide, The Elements of Style, got it wrong in three out of four of their examples of passive voice. I’ll leave you with a few links that you can peruse to check on your own writing, get to know the whole, hairy story of passive voice, and see how even the masters can get it wrong. 

* [“Active Voice Versus Passive Voice” by Grammar Girl](http://www.quickanddirtytips.com/education/grammar/active-voice-versus-passive-voice) 
* [“50 Years of Stupid Grammar Advice” by Geoffrey K. Pullum, in the Chronicle of Higher Education](http://www.chronicle.com/article/50-Years-of-Stupid-Grammar/25497) 
* [“Writing Tip: Use active, not passive, sentences” on PlainLanguage.gov](http://www.plainlanguage.gov/howto/quickreference/dash/dashactive.cfm) 
* [“Use the active voice” by The Writing Center at the University of Wisconsin](https://writing.wisc.edu/Handbook/CCS_activevoice.html)