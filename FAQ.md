### Q. How much will it cost to run Nightscout in AWS?

Cue `it depends` by `pretty much everyone all the time`. 

If you use the files in this project as-is, it should cost you about $5/month (USD) if you're hosting your Nightscout in AWS's North American regions. *Note that the default region in the Nightscout-as-Code project is roughly in Ohio*. 

But don't take our word for it... here's the open source [infracost](https://www.infracost.io/docs/) tool's output:   

<img width="1169" alt="Screen Shot 2022-08-31 at 4 40 24 PM" src="https://user-images.githubusercontent.com/43178667/187768175-d3dd694a-53af-41ed-9372-888472e891fe.png">
*NB—This cost breakdown is missing the montly cost of the Route53 zone that was created when you registered your domain via AWS. That's an additional $0.50/month.*

***

There are different costs for different geographical regions and, more importantly for this question, different costs depending on which AWS services you use.

This project uses the bare minimum of services for a predictable cost. It uses the smallest possible virtual computer (or instance). Other costs are related to your domain name. But that's about it. 

There's a free tier of AWS that would be nearly-free for the first year, but the caveat is that, after the free period is over, it would cost double what this project's default configuration would cost. So, you know, do the math. There are lots of resources online to help you calculate the cost once you develop a certain degree of comfort. 

### Q. Why use a public cloud provider over hosting it myself at home?

It really depends on what kind of challenge you're looking for. Running Nightscout on your own hardware, at home, adds a lot of variables. For some of us, those are fun challenges, and exploring how this stuff works—and getting it to work—brings great joy. But if you don't want to have to worry about equipment failure, maintenance, and more, a public cloud provider can abstract away all the pain of doing a substantial part of this yourself. 

Conversely, we can't emphasize enough that there some risks. Someone could compromise your account, and you could be on the hook for a huge bill, so it's important to be sure you're willing to try this. 

