# Serial Commas: The Price of Omission

What’s the difference between an [Oxford comma](https://en.wikipedia.org/wiki/Serial_comma) and no Oxford comma? According to a court in the state of Maine, potentially $10 million. The New York Times (NYT) recently reported a [United States Court of Appeals verdict](https://www.nytimes.com/2017/03/16/us/oxford-comma-lawsuit.html?emc=edit_nn_20170319&nl=morning-briefing&nlid=79261557&te=1) that centered on the omission of the Oxford comma in a state law regarding overtime pay, and the outsized impact of that tiny, missing punctuation mark on a labor dispute between truck drivers and a dairy farm.

An Oxford comma, or serial comma, as we’ll call it from here on, helps differentiate between the last two items in a list. A missing serial comma can create confusion about whether the statement applies to each list item individually, or whether the last two items are connected. For example, in the following statement, which does not include a serial comma, are name and ID separate values or a single value?

>In your request, include the values for the request date, name and ID.

How does your perception of the statement change when it includes a serial comma?

>In your request, include the values for the request date, name, and ID.

Clearly, the second example identifies three separate values. **Behold, the power of the serial comma.**

While the NYT article declares, “The debate over commas is often a pretty inconsequential one,” we beg to differ. Just when you think the reader can deduce your intentions from the context, you’ve broken a cardinal rule of tech writing: Don’t assume anything about the reader’s prior knowledge or ability to intuit your intentions. In other words, never leave a door open to misinterpretation. We try not to write code that compilers could interpret in variable ways; why dismiss such clarity in documentation?

When can you **leave out** the serial comma? When you deliberately intend the reader to interpret the last two items in a list as an indivisible pair, or as a single item. For example, this sentence correctly indicates that the Social Media Post and Social Media User services are two services in the **Social Media Core** package:

>Use the Social Media Core services, Social Media Post and Social Media User, to manage data from common social media channels.

If you don’t yet see the difference, I’ll write that sentence again, adding an unnecessary serial comma.

>Use the Social Media Core services, Social Media Post, and Social Media User, to manage data from common social media channels.

You can see how the sentence changed to imply, incorrectly, that there are three Social Media services, and one of them is called the Social Media Core service. 

Take a look at the NYT [article](https://www.nytimes.com/2017/03/16/us/oxford-comma-lawsuit.html?emc=edit_nn_20170319&nl=morning-briefing&nlid=79261557&te=1) to see how a missing comma changed the meaning of a law written according to Maine’s own legislation writing guidelines. Our [Style and Standards](https://github.com/YaaS/REST_API_Documentation_Guidelines/blob/master/010_About_Style_And_Standards.html.md), on the other hand, heartily embraces the serial comma, with the understanding that what might seem “pedantic” or “nit-picking” can often mean the difference between clarity and — in one case, at least — up to $10 million dollars.