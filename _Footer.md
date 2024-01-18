# Email Deliverability




It's one of the primary gauges of success regarding your cold emails and Primary Emails.
2 factors to consider:

_**i. Email Reputation**_
> How much does the inbound email server trust your email, your copy, and your Domain Reputation?
- Protect your primary domain and maintain it very clean. Because this is where all your employees work from. Use this to warm your list at least for 1 month. See Warming tools
> Sender Reputation.
It's an aggregation of various factors like 
- Bounced Emails
- Unsubscribers
- Sending images
- Link Tracking
- Blacklists
- Spam Reports
- Configurations
- Email Volume
- Actual Spam content
- Whitelists

### 3 components to Sender Reputation:

a. **Domain-level reputation**(Anyone sending emails from your domain address. a.z.com,b.z.com,c.z.om...)
These configurations are for taking care of Email Spam like Authentication steps for an email at the domain level.
   -  SPF - Sender Policy Framework. IP check. TXT record added in DNS
> Most basic for the prevention of phishing records. It designates which IP addresses are allowed to send Email. Installed by default for Gsuite or Office 360
   -  DKIM - Domain Keys Identified Mail. TXT record added to DNS
> This is basically like a digital signature on your email. It's different for everyone, unlike MX and SPF. It holds a long Public key. It checks your message hasn't been altered in transit between sender and receiver.
   -  DMARC -domain-based message authentication reporting and conformance. Checks for spoofing 
> It's a Newer one. Used to see deliverability report. Uses DKIM and SPF to generate these reports.

b. Inbox-level reputation (Your individual inbox level a.z.com)
Warm slowly. Whatever you do you have to look like a normal Person. Tools like Mail Reach and Mail Warm help you warm up.
- Set up Multiple inboxes by setting up different sender domains.
- There should be variations of emails you send to multiple people. Don't send the same Emails every time you send for different people.
- Minimum delay between emails must be at least 2 min. Normal person rate.

c. IP address-level reputation (Location based)


_**ii) Email Configuration**_
- MX - Mail exchange.
>  Most basic one. This is like address of your email inbox. You can find it online. It's constant.

- BIMI - Brand Indicators For Message Identification. 
> This is the newest Record. It's like the blue tick you get on Twitter after verification. It adds a layer of trust to both the inbound email server and the person receiving it.


**Cold Email:**
- Doesn't work for Low-ticket items <$500, B2C.
- For Cold emails to work, you need to be B2B, filter out them based on industry and location, and then send 10,000 emails to them to make at least 1000 work. Any B2B, service business, Consulting... Don't do it for e-commerce it doesn't work unless it's an item worth $5000.
- When sending don't use your root domain at any cost. Buy domains that are around yours. But remember these new domains will have a low reputation, you have to build them slowly.
- Sending Limitations: Use only up to 2 or 3 sender domains per domain. You can make 3 but you have to keep sending a volume under 100 per domain (combined) i.e., 33 per sender domain.
- Tip: Use the same image so that it will add a layer of credibility.
- When you have a low reputation and you start blasting emails at the beginning itself and if say out of 100 30 marked you as spam, that's it. You can't send any more. Use warming tools.

- Warming tools like instantly.Ai Use it to send 2 emails per day and then ramp it up slowly to 50 in steps of 2.

- Avoid Spam-like words. Use tools like Mailmeteor.com/spam-checker

- Set your Domains and records correctly. To monitor use tools like dmarcreport.com
you can create a Dmarc record for free. You can use EasyDMARC.com to create it here and you can put it in your DNS records.

- Your Cold email must be very relevant to the people who you are sending. If not it's going to bounce and your reputation will suffer. Clean your list thoroughly to make your mail relevant to your Audience.

- Cold mail legal issues. Opt-outs, P.O. Box, No baiting people to open Email.

- Choose a sending tool. Instantly.ai

- Getting data. Quality data is costly. Appolo.ai

- Clean your Email list using tools. Million verifier, Appsumo

- The more tracking code you add in email HTML the more chance of getting caught by spam filters. So once you know the campaign is working use plain text.

## **Email Deliverability Checklist:**

Sender Reputation:
- Check Domain Configuration:
      - SPF
      - DKIM
      - DMARC
- Warming up your IP
- Spam Triggers in your content
- Content Relevancy
- Tracking links
- Responsive Design according to design
- High-Quality images with no code on it.
- Opt-outs
- Contact info
- Double Opt-ins for checking and filtering fake data
- List Cleaning (Removing inactive, invalid addresses)
- Segmentation for high relevant targeting our audience.
- 

Sending Frequency and Timing: Avoid sending too frequently and consider recipient timezones.
Monitor Engagement: Track metrics like open rates, click-through rates, and unsubscribes.
Honor Unsubscribe Requests: Promptly remove recipients who unsubscribe.
Additional Tips:

Use a reputable email service provider (ESP).
Test your emails before sending.
Monitor and analyze your deliverability metrics.
Stay up-to-date with spam filtering trends and best practices.



