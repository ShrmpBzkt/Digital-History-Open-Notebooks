in which I do not recognize "data" as a plural.

# I have made some plots using python with pandas and matplotlib
I'm not quite sure how I landed here, but I was messing around with R a bit and it was just feeling clunky and confusing. I did some re-assessing and I figured that since I'm not trying to do really fancy data analysis, maybe python will be easier and more versatile for future purposes. So that's why python.

I track my strength training with a spreadsheet, so I used my data from 4 months at the gym to play around with because I understand it well. Trying out sample datasets was confusing, because I couldn't tell what I was doing when all I was getting back was random numbers. This way I can focus on learning code, not learning how to interpret someone else's data.

## I first learned a few little things:
- If you try filtering a csv for integers with python dictionaries, null values will confuse it and it won't work. 
- You can use python to replace ",," in a csv with ",0," and then it will work
```
with open('sample_data/LiftsDataset.csv', mode='r', encoding='utf-8') as f:
  filedata = f.read()

zeros = filedata.replace(",,",",0,")

with open('sample_data/LiftsDataset.csv', mode='w', encoding='utf-8') as f:
  f.write(zeros)
```

- But if the null is in the last column, that wont work. I did not figure out how to do that and I moved on. (I tried for so so long)
- Then, I used pandas to start looking at my data, and I realized the zeroes were messing things up! In my case 0 would mean I'm a weak baby who lifted 0 pounds. I don't want zeros there polluting my lifting data. Pandas can also deal with nulls better than dictionaries can. I removed my hard-won zeros
```
df = pd.read_csv('sample_data/LiftsDataset2.csv')
print(df.describe())
```
(This returned a mean bench weight of 32 pounds. v embarassing. no good.)

## Then, I started plotting things with matplotlib
First, I checked out what my data was looking like generally. 
```
import matplotlib.pyplot as plt
df.plot()
plt.show()
```
This gave me something like this (although, I removed the bench data from the following chart)

<img width="640" height="480" alt="Squats" src="https://github.com/user-attachments/assets/c6e41897-5f89-49bc-9959-7ad2703d0364" />

There are some problems with this chart. Null values aren't charted, and neither are values that have null values on either side of them! This works out ok for squats because I squat a lot, but it meant that the bench data was basically empty. The other problem is that the x axis is by session, not time. I suspect that the steep spike at the end really represents infrequent training, not sudden improvement. I do have the dates with this data, so I know both these problems could be fixed. I tried googling it for a while but eventually got tired of sifting through answers I didn't understand and just did some fun stuff.

The reason I keep track of my lifts is to make sure that I'm actually continually challenging myself and getting stronger. That seems to be the case from the weight lifted, but the number of reps also trend down. Its normal to be able to lift more weight at lower reps. Am I actually getting stronger?

To compare my strength at each session, I converted everything to an estimated 1 rep max (1rm). Lifters use a formula to estimate the weight they could lift for one repetition based on the actual repetitions they managed at a given weight. I used that formula to create a new column in my data frame.
```
df["Bench_1rm"] = df["Bench weight"] * ((df["Bench rep"] / 30) + 1)
```
Since I have the power of the computer on my side, I made two columns with alternate formulas for 1rm as well (by exercise scientists Brzycki and Lombardi)

```
df["Squat_Brzycki"] = df["Squat weight"] * (36/ (37 - df["Squat rep"]))
df["Squat_Lombardi"] = df["Squat weight"] * (df["Squat rep"] ** 0.10)

```
Then I made a plot of my 3 squat 1rm measurements over my sessions, and saved it.

```
squatrepmax = df[["Squat_1rm", "Squat_Brzycki", "Squat_Lombardi"]]
squatrepmax.plot()
plt.savefig('Squatrepmax.png')
```
(No, I did not get this right the first time.)
Here's what I got:

<img width="640" height="480" alt="Squatrepmax" src="https://github.com/user-attachments/assets/32767cef-2bdb-4f3e-84e2-dbd6fbfc32eb" />

Cool! A strong visual argument that I've gotten stronger, with a few setbacks along the way.

I feel like I've gotten the lay of the land enough to start thinking about actually getting the data I want to use for my project. This was sort of a good exercise for thinking about how that data needs to be formatted (like, if there should be zeroes or NaNs). Maybe not that useful. Fun to play around with anyway. 
