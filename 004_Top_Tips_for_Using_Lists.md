# Top Tips for Using Lists 

>“There are three kinds of people in this world: 1) People who make lists, 2) People who don't make lists, and 3) People who carve tiny Nativity scenes out of pecan hulls. I'm sorry, there isn't really a third category; it's just that a workable list needs a minimum of three items, I feel.” - Mary Roach

Lists are a natural way to present items in software documentation. Anytime you document two, or more appropriately, three or more items of the same type, using a list format can: 

* condense bulky text into readable phrases
* help readers instantly recognize a related set of items
* aid readers’ ability to remember the list items

It seems like a no-brainer to use lists in your content, right? But whoa there, Nelly. Using an inappropriate list style, mixing the structure of list items, or failing to properly introduce a list can distract or confuse your readers. Following are some best practices for using, introducing, and constructing lists.

For the TL;DR (too long; didn’t read) summary of this article, see the [Style and Standards guidelines](https://devportal.yaas.io/tools/documentationguidelines/index.html#BasicTextFormatting-ordered-and-unordered-lists) for lists. Read on for details and examples of those guidelines. 

## List styles
There are many types of list. Which type to use depends on your content and its context. Because we’re talking strictly technical documentation here, we’ll stick to the basic numbered and bulleted list styles. Lists with Roman numerals, decimals, and quad-level indentations are best reserved for dissertations, multi-volume publications, and legal documents. Technical documentation is already suspected of causing symptoms of boredom and nihilism, including: 

* Heavy sighs
* Eye rolls
* Fruitless, frustrated link-clicking
* Drowsiness
* Feelings of futility, leading to giving up and calling tech support

Keeping these symptoms to a minimum means keeping the documentation simple and, in most cases, limiting list styles to the easily comprehensible numbered and bulleted formats. Therefore, use a bulleted list to display related, non-sequential items, and use a numbered list to present items in a specified order. 

### Numbered lists
Numbered lists identify items in a sequence. Sequential items include procedures, prioritized information, or chronological events. Numbered lists make instructions easier to read than paragraphs, and easier for readers to find their place again when they look away to perform the actions.

Here’s a sequential list in action.

#### Prepare wood for stain
Follow these steps to smooth and condition wood before applying stain. 

1. Sand the wood in the direction of the grain. Start with a coarse grain and progress to finer-grained sandpaper as necessary. 
1. Thoroughly wipe the sawdust off the wood using a tack cloth. 
1. Apply wood conditioner evenly with a paint brush. 
1. After 15 minutes, wipe off excess wood conditioner with a clean cloth. You are ready to stain the wood. 

It’s important the you do not use a bulleted list for sequential information. Doing so allows the reader to assume that order is unimportant. Here’s an example of a predicament you don’t want to get into by using the wrong type of list: 

#### Set up the Cat Herder service
* Complete these steps before performing requests on the Cat Herder service. 
* Install the Cat Herder service chip subcutaneously, behind one ear. Have a veterinarian perform the chip installation. 
* Update the **Tracked Cats** list to include the ID of each cat. Use the ID located on the service chip. 
* Set the herding range, in miles, in the **Range Finder** utility. 
* Add recall options for each cat by integrating with third-party herding tools, such as CatShepherd or HelloAgainKitty.  

If you thought herding cats was tough before, this unordered list doesn’t make the job any easier. A bulleted list tells the reader that sequence doesn’t matter, but it clearly does here because we’ve asked the reader to use information available only on a chip already stuck in a cat. Readers only know the order is important and wrong when they encounter a problem. Documentation must minimize errors and frustration, and using a numbered list can also help you identify disordered information.

### Bulleted lists
When sequence is not important or is irrelevant, use a bulleted list. A bulleted list shows the relationship between items. The following example has no order, because the list items are simply choices the reader can make based on preference. 

#### Available courses on UselessInfo.net
Got spare time? Fritter it away by learning how to: 

* Bake with corn 
* Teach your cat to use the toilet
* Interpret your dreams

Never assume that readers can “figure out” that you intended a bulleted list to represent a sequence just because it’s obvious to you. Refer back to the example, **Set up the Cat Herding service**, for a reminder of how confusing it can be when you use the wrong list format. 

## More rules for lists
As G.I. Joe might agree, knowing which list style to use is half the battle. The other half is made up of: 

Providing context for your list in the form of an introduction
* Using punctuation appropriately
* Maintaining consistency in list item structure 
* Keeping all list items together, as opposed to inserting a new paragraph in the middle of the list
* Introducing critical, related information before the list instead of after

The following sections describe why and how to apply these rules. 

### Provide context
Introduce your lists with a sentence that describes the contents of the list and the purpose for the list items. For a numbered list of procedures, describe the goal of the procedures, as in, “Follow these steps to map employee accounts from your Human Resources software to your employee resource portal.” For a bulleted list, describe the way the list items are related or their significance to readers. For example, “Here are five ways to contribute to an open source project.”

You might wonder whether to use a colon at the end of your list intro. The answer lies in the introductory sentence itself. You’ll notice the preceding examples do not use colons. That’s because they are complete sentences. If you introduce lists with a phrase, use a colon as shown. 

#### Bake with corn
Baking with corn is fun! There are many recipes for corn-based baked goods, including: 

* Cornbread
* Cornbread muffins
* Cornbread mini muffins

### Use punctuation appropriately
Speaking of colons, what about punctuation within list items? In a typical English composition, you can often treat list items as extensions of the introductory sentence, including punctuation and transitional words like “and” at the end of list items. That approach is acceptable in some writing styles. However, our [Style and Standards](https://devportal.yaas.io/tools/documentationguidelines/index.html#BasicTextFormatting-ordered-and-unordered-lists) recommends not using punctuation on list items formed from sentence fragments. One reason is that it gets messy in a technical document. Plus, it’s simply easier for everyone to remember “don’t use punctuation in sentence fragments” than “use these punctuation types in these circumstances.”

Avoid punctuating your lists as follows. Do not use:
* Commas to indicate that another item follows, 
* Semicolons; 
* Additional words to indicate a subsequent list item, and
* Periods on sentence fragments, even to show the list is complete.

Of course, there are other types of punctuation within list items. The most common is the hyphen or colon that separates a term from its description. One preferred format is to use colons, as shown in this list of fields.

* **Name:** The account holder’s first and last name
* **Role:** The account holder’s user role in the application
* **Email:** The account holder’s email address

Or, you can avoid the whole colon-or-hyphen conundrum by using complete sentences in your list items as shown.

* **Name** specifies the account holder’s first and last name and appears in the user profile.
* **Role** defines the account holder’s access level and permissions set.
* **Email** is the account holder’s email address, used to send system notifications. 

### Be consistent
To make list items consistent in structure, either use complete sentences for every item within a list, or use sentence fragments only. Do not mix complete and incomplete sentences. How would you change the following crime against list-manity to be more consistent?

#### Teach your cat to use the toilet
Whether it’s a good idea or not, these tips can make scooping the litter box a thing of the past.  

* Litter box: Move it to the bathroom the cat will use.
* Scooping – empty into toilet instead
* Fit a training tray over the top of the toilet seat.
* Must be physically able to get on the toilet; don’t toilet-train cats with physical issues 

Looks messy, and I’m not just talking about the list style! Consistently-structured list items are easier to read and remember.

### Keep list items together
Don’t split a list with interrupting content. The sentence after a list should introduce a new paragraph. For example, the paragraph in the middle of the following list truly doesn’t contribute anything meaningful to the list items themselves, but would be valuable information to include on its own, either before or after the entire list. 

#### Top reasons to wear shutter shades
Here are five conditions under which it is appropriate to wear louvered sunglasses. 
* It’s 1984 and you’re in an [Animotion video](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwizt5zZuNzWAhVollQKHRTsDBwQyCkIKzAA&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DhIs5StN8J-0&usg=AOvVaw02aMgAKeCBDr0V6qLF-gwE).
* You have a lens allergy.

In case you’re still wondering what shutter shades are, here’s a [visual](https://www.google.com/search?safe=active&biw=1360&bih=505&tbm=isch&sa=1&q=dog+shutter+shades&oq=dog+shutter+shades&gs_l=psy-ab.3...38272.38620.0.38972.2.2.0.0.0.0.91.182.2.2.0....0...1.1.64.psy-ab..0.0.0....0.FqmplYD3sm8#imgrc=iZ68nJM_FCazGM:). 

* You need to hide all the eye rolling you plan to do, but still want to see at full luminosity. 
* Your long eyelashes need an escape hatch.
* You are Macho Man Randy Savage. 

No one likes to be interrupted, so why interrupt your reader’s train of thought? 

### Introduce critical information first
If you leave important information hanging after a list, readers who only read the list or skim the topic can overlook critical information. Unlike fiction audiences, technical documentation readers don’t always devour every word and hang on until the very end to see the protagonist get closure.  

Imagine following a long set of procedures, only to get to the end and realize that you needed to complete a prerequisite first, the procedure doesn’t apply to your situation, or you made a big mistake because critical information appears after the instructions? This example shows the danger of ignoring this principle.

#### Update account data
Follow these steps to update details for one or more accounts. 

1. Send a GET request to obtain the ID for the account to update. 
1. Send a PUT request to update the account details. Include the account IDs and the new values for the updated parameters. 
1. To verify the account details updated successfully, send a GET request with the account IDs and view the updated details.  

>**Warning:** If you send a partial request to update multiple accounts, the service permanently deletes all data for the unspecified fields. Either include the existing values for all fields, even those you do not want to update, or update the accounts one at a time.

By this time, you might well have permanently exiled account data to that big, black hole in the cloud and are banging your head repeatedly against the keyboard in preparation to find a new job. But that will never happen to you, because now you know the tried-and-true rules of list-making. So, make like a boat and get “[listing](https://en.wikipedia.org/wiki/Angle_of_list)!” 
