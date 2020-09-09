# Add a domain to a Lighsail instance (09.09.2020)

* I have registered my domain in AWS Route 53 which by default creates a DNS hosted zone. There is a quite good instruction on how to add a DNS zone with a domain to Lightsail, which is available [here](https://lightsail.aws.amazon.com/ls/docs/en_us/articles/lightsail-how-to-create-dns-entry), but it doesn't explain what one needs to do afterwards in Route 53 (there is just a general, few step manual which kind of gives the idea on what next).

* The problem with adding a domain is that the Domain Name System servers have a Time to Live (TTL) setting which makes it a not immediate process that might even take up to 2 days to start functioning. 

* If you have set up your instance, connected it with a static IP and created a new DNS zone, you just need to:
> 1. copy the list of name servers provided at the end of the page
> 2. navigate to Route 53 [Registered domains](https://console.aws.amazon.com/route53/home#DomainListing:) section
> 3. click the domain and then use _Add or edit name servers_ to remove all pre-existing servers and paste the servers from Lightsail
> 4. after filling the list with Lightsail name servers, click _Update_
> 5. go to [Hosted zones](https://console.aws.amazon.com/route53/v2/hostedzones#) to see if there are any existing zones which were created by default during the registration - you can delete the zone connected to your domain because you are going to pay for the transfer (and you don't need it)

* Besides that I have learnt that DNS in Lightsail is for free while in Route 53 is not, I have also learnt that direct technical support is available only on not-basic plan, which costs at least $29 monthly. 