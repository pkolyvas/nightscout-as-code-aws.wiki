### Q. How much will it cost to run Nightscout in AWS?

Cue `it depends`. 

If you use the files in this project as-is, it should cost you about $5/month (USD) if you're hosting your Nightscout in AWS's North American regions. *Note that the default region in the Nightscout-as-Code project is roughly in Ohio*. 

There are different costs for different geographical regions and, more importantly for this question, different costs depending on which AWS services you use.

This project uses the bare minimum of services for a predictable cost. It uses the smallest possible virtual computer (or instance). Other costs are related to your domain name. But that's about it. 

There's a free tier of AWS that would be nearly-free for the first year, but the caveat is that, the following year(s), it would cost double what this project's default configuration would cost and so, you know, do the math. There are lots of resources online to help you calculate the cost. [Todo Example]

