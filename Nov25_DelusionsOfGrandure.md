# Unborn Monstrosity

If Gemini could spit me out an 80% accurate transcription, I think I would roll with it for this project. I would make a big hulking Frankenstein's monster of a dataset that I could use for distant viewing/reading. Last week we were talking/reading about vision models, and remembering that vision models are just models. That made me feel a bit more inspired about what is possible with an imperfect model. It can be a good tool for discovery and exploring your data, even if the results require a bit more validation.

I like that imagery of a monster and I think imagery is important. Discussing the model I create as a horrible ungodly chimera helps me remember and also communicate that it is not some mathematical reduction of my data and is instead a construction/projection/mutation. Or a bit of both? Like, we are always learning things from proxies of the thing, but fossils, traces, reflections, imprints, etc...these things are predictable in an intuitive physics way. They can all more or less be described as thing+function=output. Topic modelling is like that. LLMs, on the other hand, are more like thing+function+(nevermind actually, I must create cohesion)=output.  

Sometimes data transformation erodes things like photocopier burn. AI data transformation erodes things like a game of telephone. I think that's a good analogy.

Anyway, my monster is still rather cold and lifeless

# AI sucks

I was so dazzled by how good Gemini was at some of my OCR tests that I expected my OCR to go smoothly when it came to it. If Gemini can OCR one page, then when I give it several pages it will do the same thing. 

This has not been the case.

## One image at a time
I've found that gemini is good at OCR when it is given one image at a time, particularly something like a table or a list with consistent formatting throughout.
It is not good at doing OCR on "pages 3-5 of this PDF," for example. 
When I did that I was given something that *looked* like an excellent transcription but was complete nonsense. Just a collage of plausible words and numbers. Like an account book you would make as a prop for a movie.
The same page that Gemini can provide 95% perfect OCR for when its a JPEG is like 30% accurate when it is part of a pdf.

I suspect this is not just about format (PDF vs JPG), and is instead about the model treating the text as one big question that needs to be answered with one big answer.

There are, I think, ways to automate the process of taking little pieces of my text, sending them to a vision model separately, then compiling the results in one document. I think this is too advanced right now, and I'd like to make sure I have some learning energy left for playing around with my dataset, not just creating it. I am going to scale down my expectations of how automated and reproducible and extensive my OCR process can be. 

## If I did automate it, though

I tried thinking through what would be required to write code to automate this. I was inspired by Shawn's Qwen OCR notebook that splits up pdfs and sends images to Qwen one at a time, then puts all the results into one markdown file.

I think I would want a few more steps, because the vast majority of pages in my PDFs are not really relevant and don't need to be OCRed, which might save a lot of computing power. Alternatively, you could OCR all of them and just delete what you don't need. That seems wrong to me, but it is more in the spirit of getting the computer to do boring tasks for you I suppose. I also eventually want similar kinds of tables from different years account books to end up together in a big CSV, so why not put the transcriptions there to start with.

I manually made a csv of the pages that the relevant info is on. It is like this

```
File_name,year,Mens_debts,Goods_Remaining,Goods_Traded
B-239-d-1,1689,5-10,11,12-13
```
etc. This tells me where each year's records of e.g. Goods Traded can be found.

I thought about how I would even start figuring out how to use that table to only OCR the relevant pages. Maybe it would be a lot different from this, but I just tried mapping out each individual problem I'd have to figure out.


	- for pdf file in FOLDER
		- Split up PDF into individual pages named FILENAME_1 (1,2,3,4 for page number)
			- convert individual pages to PNG/JPG
	- for column in RELEVANT_PAGES.csv
		- create file called COLUMN_HEADER.md
	- For row in RELEVANT_PAGES.csv
		- For column in row
			- take filename from first column, page numbers from current column
				- find FILENAME_pagenumber in folder (image files with the right format name.)
					- for each file match
						- send it to gemini
							- magic?
						- return text
							- append to relevant COLUMN_HEADER.md file
							
That was enough to scratch the itch. I do not actually want to figure this out. Too much.


# Next steps

What I have actually "finished" so far is a little bit of code to generate URLs and download PDFs from the Archives of Manitoba. It is "simple" but it required a lot of learning and problem solving, and I am very pleased with it.

I am just going to try my best to get a few accurate OCR pages that I can work with, and clean them up in probably a fiddly non-code manner. I really want to play around with the data analysis and visualization stuff that I was learning in Python (much more than I want to keep talking to Gemini). I would like to make a cool-looking thing.







