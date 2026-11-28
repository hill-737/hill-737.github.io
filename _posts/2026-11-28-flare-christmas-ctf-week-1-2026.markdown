---
layout: post
title: "Flare Christmas CTF Week 1 2026"
date: 2026-11-28 14:00:00 +0000
---

I participated in the first week of Flare’s Christmas CTF series. This CTF focuses on the McCallister family, reimagining the film ‘Home Alone’. Here, the burglars are cyber-criminals whose robbery is informed by information they have learnt from an info stealer that has infected the McCallister family’s computer. I found it thoroughly enjoyable, although the challenges were not particularly difficult.
Info stealers are a type of malware that hunt for sensitive information on a machine, before exfiltrating it. This might include saved passwords and account details, bitcoin wallet or banking information, or personal documents. Infections can stem from a variety of attack vectors such as phishing, ClickFix attacks, or trojans.
 
## Gold Star Student (50 points)
I started by downloading and unzipping the log file to explore what was available. This first challenge was quite simple. Having been prompted to identify Kevin’s school password, I investigated `All Passwords.txt` and searched for ‘kevin’, which allowed me to identify his school account and the associated password. 
![Kevin's school password]({{ site.baseurl }}/assets/images/2026-11-28-flare-christmas-ctf-week-1-2026/gold-star-student.png)

## A Lovely Cheese Pizza (50 points)
This challenge prompted me to identify the username and password used to order at the McCallister’s favourite pizza shop. Similarly to the previous challenge, I searched for the keyword ‘pizza’ in `All Passwords.txt` to identify the flag.
![Pizza shop account details]({{ site.baseurl }}/assets/images/2026-11-28-flare-christmas-ctf-week-1-2026/a-lovely-cheese-pizza.png)

## Kevin’s Favorite Online Store Cookie (100 points)
Next, I was challenged with uncovering a secret contained within Kevin’s session token for his “favorite online store”. In the first challenge I noted that Kevin’s data was associated with Chrome Profile 4. Upon investigating `Cookies/Cookies_Chrome_Profile 4.txt`I noticed the site `duncanstoychest[.]com`. This let me obtain the session token. 
![Kevin's session token]({{ site.baseurl }}/assets/images/2026-11-28-flare-christmas-ctf-week-1-2026/kevins-favorite-online-store.png)

Because the token is prefixed with “eyJ”, it was most likely a JSON Web Token (JWT). These always start with `{“` and usually with `{“alg:` and are base64url encoded (not encrypted). This means they will always start with the same pattern. I used the online tool `jwt[.]io` to decode the JWT, which revealed the flag in the body of the token.
![Kevin's decoded session token]({{ site.baseurl }}/assets/images/2026-11-28-flare-christmas-ctf-week-1-2026/kevins-favorite-online-store-2.png)

## Left Behind In My Documents (100 points)
Whilst file stealers often target saved browser information, they also often exfiltrate stored Documents and Downloads. Here, I was challenged to identify how the burglars knew that the whole family would be away on their Christmas holiday, if Kevin hadn’t been left behind.
It’s hinted to check the documents captured by the file stealer. In `FileGrabber/Documents/Kevin McCallister.pdf` I found Kevin’s boarding pass which features a suspiciously complex QR code compared with the rest of the family. The more squares in a QR code, the more data can be encoded within it.
![Kevin's boarding pass]({{ site.baseurl }}/assets/images/2026-11-28-flare-christmas-ctf-week-1-2026/left-behind-in-my-documents.png)
By scanning the QR code with my phone, I was able to retrieve the text of the flag.

## Home Sweet Home (100 points)
Now that the burglars know the McCallister family are away for Christmas, they need to know the address they should target. I was challenged with finding the McCallisters’ home address. I opened `Chrome/Default/Autofills.txt` to find their saved information, which I used to form the flag.
![Kevin's boarding pass]({{ site.baseurl }}/assets/images/2026-11-28-flare-christmas-ctf-week-1-2026/home-sweet-home.png)

## Working From Paris (200 points)
The burglars also manged to acquire Peter McCallister’s work VPN profile. This would let the burglars connect to his work network , potentially deploying malware. This exemplifies the principle of security only being as strong as its weakest point. Companies must prepare for employee device compromise and mitigate this threat.
We are prompted to explore data contained within Peter McCallister’s work VPN profile. By opening `VPN/OpenVPN/hartwell-lane.ovpn` as a text file I viewed further details of the VPN profile. Encoded certificates and a private key were revealed. Because they contain only alphanumeric characters, ‘+’, and ‘/’, I knew this was base64 encoded. This is also given away by the ‘=’ characters at the end of the output which are used for padding (although these aren’t present if no padding was required). I used the online tool CyberChef (gchq.github[.]io/CyberChef) to decode the private key from base64, revealing the flag.
![Kevin's dad's decoded private key]({{ site.baseurl }}/assets/images/2026-11-28-flare-christmas-ctf-week-1-2026/working-from-paris.png)
 
## Not Under the Mat (200 points)
For this final challenge, I was faced with the intimidating challenge of reverse engineering the McCallisters’ `unlock-door.exe` program which the burglars could utilise to break into the house. Working on a Mac, I wasn’t enthused by the prospect, so decided to tackle it another, sneakier way.
Executable files are in a binary format, but we can still inspect them in a text editor to look for sections of text. The `strings` command is even better as it will skip any rubbish we don’t want and just output lines of text. Initially I grepped the output for the flag prefix ‘flare{‘, but this bore no results. From this, I presumed the data would be encoded somewhere and used the following command to hunt for long strings that might contain the answer.
`strings unlock-door.exe | grep -oE '[A-Za-z0-9]{16,}'`
The output from strings is piped into the grep command, which looks for matches of the regex (16 or more alphanumeric characters). The ‘o’ option with grep means that only the matched section is printed, rather than the whole line, and the ‘E’ option indicates we want to match a regex pattern, rather than literally looking for that pattern.
A few strings jump out:
`310da7890f312c3e9e77825750bad066709f9dcd04a3cf1be91d69e56d19c9ef`
This is in hex but gives no text output on conversion
`librariesZmxhcmV7dGgzX2JhbmQxdHNfdW5sMGNrM2RfdGgzX2QwMHJ9strconv`
In the middle of this is a base64 encoded string which we can decode once again with CyberChef to retrieve the flag.
![Decoded string]({{ site.baseurl }}/assets/images/2026-11-28-flare-christmas-ctf-week-1-2026/not-under-the-mat.png)
