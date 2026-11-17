# VISION MODEL OCR EXPERIMENTS

Here, I am playing around with OCRing handwritten text.

# Shawn's Qwen Colab Notebook

I used Shawn's colab notebook with code for OCR with Qwen. Here is what I got for one of his sample images of archaeology stuff.

```
"Drawing Register\n\nSite code:\nic2020WAR\nSite Name:\nLower Radbourne\nArea:\nC32C70\n\nDrawing No. | Description | Context No. | Section/ Plan | Drawing Sheet | Issued by: | Date: | Checked\n1001 | Re-ex plan of F1010, north east corner w/c A | F1010 | P | 1001 | EJR | 26/7/21 |\n1002 | Plan of burnt pit feature, NE of F1010, possible furnace | F1010 | P | 1002 | EJR | 27/7/21 |\n1003 | Plan of yellow deposit and burning of burnt area | (1012) (1018) | P1003 | 1003 | IV | 27/7/21 |\n1004 | Plan of Brown silty clay deposit | (1019) | P | 1004 | WC | 27/7/21 |\n1005 | Continued Plan of (1019) | (1019) | P | 1005 | WC | 27/7/21 |\n1006 | Continued Plan of (1019) | (1019) | P | 1006 | WC | 27/7/21 |\n1007 | Continued Plan of (1019) | (1019) | P | 1007 | WC | 27/7/21 |\n1008 | Plan of (1017) | (1017) | P1008 | 1008 | IV | 29/7/21 |\n1009 | Plan of (1017) | (1017) | P1009 | 1009 | IV | 29/7/21 |\n1010 | Plan of (1035) light brown deposit | (1035) | P | 1010 | RJ | 29/7/21 |\n1011 | Plan of (1035) light brown deposit | (1035) | P | 1011 | RJ | 29/7/21 |\n1012 | Plan of (1035) light brown deposit | (1035) | P | 1012 | RJ | 29/7/21 |\n1013 | Section of (1011) (1034) burnt deposit | (1011)/(1034) | S | 1013 | EJR | 29/7/21 |\n1014 | Plan of (1011) (1034) burnt deposit | (1011)/(1034) | P | 1014 | EJR | 29/7/21 |\n1015 | Partial excavated plan of burnt deposit material | (1011)/(1024) | P | 1015 | EJR | 29/7/21 |\n1016 | Plan of silt deposit | (1018)+(1021)-(1033) | P | 1016 | RJ | 30/7/21 |\n1017 | SE FAC SEC DITCH (1037) | (1018)+(1028) | S | 1017 | RJ | 30/7/21 |\n1018 | NW FAC SEC DITCH (1037) | 1018+(1028)/(1023) | S | 1018 | RJ | 30/7/21 |\n1019 | Plan of ditch (1037) | (1037) | P | 1019 | SC | 2/8/21 |\n1020 | Plan of Pt (1041) | 1041 | S | 1020 | CLH | 2/8/21 |\n102
```

This is really impressive, but there are a lot of errors and they follow a few patterns. I looked at items 1001-1020 and found these errors:



1001 : "w/c" should be "area" I think (this is what I'd think of as a normal old OCR error. the rest get AI-y)

1003: "burning" is wrong. Text is illegible, maybe "remains"

1010 : "Brown" should be "grey." there are illegible words after deposit that aren't included.  "(1035)" should be "(1016)" - very legible!

1011 : "deposit" should be "dep btwn (1016), (1017)"

1012 : same errors as last

1015 : "Partial" should be "Half", "deposit" should be dark, "(1024)" should be "1034"

1016 : "silt deposit" is totally wrong - sondage?

1017 : "RJ" should be "JC"

1018 : "RJ" should be JC, "1018" should be "1017"

1019 : "SC" should be "JC", "1019" should be "1017" (6 and 7 overlayed)

1020 : "(1041)" should be "(1039)", "S" should be "P", "1020" should be 1018 "CLH" should be "SC", date should be '""'



Out of the first 20 lines, 10 had significant errors.  Some had several errors. Most errors follow a similar pattern. Sometimes information is taken from the wrong cell of the table - an error that I often make as a human scanning from one side of a document to another, so difficult to spot.

Sometimes it's worse than this, and the obvious written text has been completely bowled over by what the model expects to be there. "Dark" becomes "deposit," "grey" becomes "brown." "Dep btwn" becomes "Deposit." It is standardizing the information even when if it just had the word on its own, I think it would read it correctly.

This error is made a lot with numbers as the model looks for patterns places there are none. Sometimes the model spits out a higher number for each line, even when the actual numbers are the same. Sometimes numbers in one line get copied to a line with similar text, even though the real numbers change.

This is a totally different kind of error than what is typical in older OCR models, and it can't be fixed the same ways. Old OCR text can be cleaned up using regular expressions / find and replace, turning nonsense into the words that are supposed to be there. You can look for exceptional/weird words and fix them. Here the opposite is happening. Weird words are being turned into ones that are predictable. It is hard to fix "dark" turning into "deposit" because 'deposit' isn't an odd word to find in these data.

These kinds of errors would cause significant problems in data like this. If the whole point is to know which drawings correspond to which contexts, thats the part the transcription really screwed up.


# Part 2: Using HBC handwriting in Qwen

I'm going to use HBC data in Qwen to see how it does with old handwriting and weird old words. I'm going to give it something without complicated formatting because I think that might complicate things too much here.

<img width="600" height="1182" alt="HBC_Handwriting_Sample" src="https://github.com/user-attachments/assets/c3244e1c-4204-46bf-af76-fe9ca3283073" />


I plugged my own image into the program. Mine was a jpeg and I replaced the word "png" with "jpeg" in the code, hoping that it would all work the same. Why didn't I just make it a png? who knows. It seemed to work fine.

Here is what I got, with errors highlighted in red:

<img width="502" height="646" alt="Transcription_Errors_Qwen" src="https://github.com/user-attachments/assets/e6bd2e04-9bdc-42d8-b3eb-3a65a20232d2" />


Even though there are lots of mistakes here, this feels sort of promising. The mistakes make a bit more sense. Things are left as nonsense rather than being smoothed out (for the most part). A word that looks like "Jark" is left as "Jark" even though that's not a word. 

I messed around with the "System" role, and got different results, but they weren't more accurate

# Part 3 Using Gemini

- I put the same sample image into Gemini chat
- I first wrote the system role message from Shawn's Qwen code, but asking for a markdown file instead: "You provide excellent OCR of any submitted image. You only return the transcribed text, following normal transcription conventions. Return as markdown." 

Here is what I got

```

2
The Overwritten Invojce Continu[ed]

10/2 { Leather Look: Glasses rem:d 109 } ... numb[er] 12[1]
     { Ditto Rec'd . . . . . . . 12 }

10/2 { Ice Chissells remaines 1142 } ... 114[2]
     { Ditto Receiued . . . . . . }

10/2 { Hatchets small & great rem:d 2551 } . 2671
     { Ditto receiued . . . . . . 120 }

12/2 { Nett Lines remaines . 765 } . . 845
     { Ditto Receiued . . . . . 80 }

     { Kniues larg long rem:d 2397
     {        ditto receiued . 300
     {        small ditto rem:d 1130
     {        Larg Roach rem:d 1162
     {        ditto receiued . 120
12/2 {        small roach rem:d 1239 } . . 7707
     {        Ditto receiued . 150
     {        Jack ditto rem:d . 42
     {        Ditto receiued . 103
     { Jack w:th wood: handles rem:d 61
     { Ditto w:th box hafts rem:d 24
     { Kniues of seuerall sorts rem:d } 979

10/2 Romall Handkercheifes rem:d . . 99

11/2 { Scrapers remaines . 856 } . . . . 871
     { Ditto Receiued . . . . 15 }

11/3 { Sword blades remaines 330 } . . 342
     { Ditto receiued . . . . 12 }

11/3 { Larg powder hornes rem:d 1145 } 1268
     { Ditto receiued . . . . 60 }
     { small ditto remaines . . 63 }

11/3 { Ivory Combs remaines 1167 }
     { Ditto receiued . . . . . 24 } 1283
     { Box ditto remaines . . . 92 }

```

*This is basically perfect.*

It is really surprising to me how misspellings have been preserved, and how the formatting makes sense. I really like how there are square brackets around numbers that should be there mathematically, but were cut off on the side. 

In previous experiments I've done, Gemini bowled over strange words, like the Qwen test above. Here, that doesn't happen. Maybe this is from setting the system role first. It is something to be wary of as I move forward


# Datacentres in the North

Just this past weekend I was learning about Kevin O'Leary's datacentre planned for Northern Alberta. The massive project's water use is being challenged by the Sturgeon Lake Cree First Nation, and I imagine this is harbinger of many more projects like this. 

Northern Indigenous groups often haven't faced the same extremity of pressure of settlement as groups to the south have (because climate), but they've instead faced  industry - resource extraction, hydroelectric - that interferes with their treaty rights, and I can see the AI frenzy introducing a forceful new wave of industrial colonialism. The north is an attractive setting for these hyperscale data centre projects: low land cost, low energy cost, cold climate, lower population. Thinking about this makes my skin crawl. 

I have a healthy amount of luddic skepticism and I generally hate most things to do with AI. I hate the personal aversion to friction people develop with chatbots, I hate the political role of "AI" as a way to wave away social problems ("we can solve social problems by throwing computing power at them in the future"), I hate inelegant, resource-intensive solutions to simple problems. That said, Gemini is really really really good at OCR. In my situation of being a graduate student who can't hire an RA to do transcription for me, AI OCR is likely a pretty effective labour-saving tool that could make my life easier (*if* transcription is an important task).

I started my history practice with research-inflected art projects, so I think about method in a poetic or aesthetic sense sometimes. Since my work focuses on early moments of Northern diplomacy and colonialism, I think extra sensitivity is required here. I don't think using a chatbot to do work for you sometimes is necessarily bad, and I know the computing I'm doing is a drop in the ocean. But since I have the luxury of experimenting and playing around with things, it's worth playing around with my negative feelings about it. It would be super cool to OCR a bunch of early HBC texts with computing power from a project that supports Indigenous sovereignty. It doesn't feel super cool to do it using Gemini.
# Conclusions/Questions/Next steps

Technical
- Gemini is really, really good at this.
- The tendency of AI to smooth over irregular words is a huge problem. It could result in the erasure of an item that was only available in one year's account books, for example.
	- Ways this could be addressed:
		- Maybe Gemini + a good system role fixes this
		- Feeding images separately, so that the AI tool doesn't treat it as one consistent corpus
		- Manually providing a list of all the items in each year's accounts
		- Getting it to flag words it doesn't expect instead of just erasing them??
- The mixing-up of numbers is a problem
	- Since the account books reference themselves, irregularities could be flagged and checked. Gemini did pretty good though.

Project
- I'm not that excited about dialing-in my AI prompting skills, but I am excited about messing around with stuff once it is OCR'ed. 
- It is okay for my OCR to be imperfect, in terms of accuracy or ethics, because this is just an experiment in methods. I can use imperfect OCR and address it as a piece of the puzzle that needs to be sorted out if I were to do a public-facing project.
- I am going to proceed with Gemini, but I think that means thoroughly treating this project as an experiment and not using it to, for example, create charts for my MRE. Like, maybe OCRing some stuff will give me data to play with to point me in the direction of what would be a useful data visualization, and then I can go about checking/inputing those data manually. Or maybe I'm pilled on Gemini now and I won't care in a week. TBD.
