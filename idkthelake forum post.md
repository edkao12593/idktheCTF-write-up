# idkthelake

**Category:** OSINT  
**Score:** 500  
**Author:** Yeet

## Challenge

 Boy you thought Ocean Source Intelligence was easy?! Fine, allow me to switch it up. Can you can find this lake?

 Format: `idk{name_of_lake}`

![Challenge photo of the lake](idkthelake.png)

## What I tried

I threw the image directly into Yandex first. The image got corrupted by the "idk" holes so much that it didn't work. So many lakes that don't even look remotely similar.

![Yandex results for the original photo](image.png)

:sob:

So we did some magic image editing, then threw it back in. Still not working, but there are a lot of Turkish lakes. Also, there are some reeds, which would be an important point later.

![Yandex results after filling the holes](image-1.png)

## Solution

So, it looks like pure image search just won't work due to not having the original picture. What can we do? I guess we can look closely at the image first.

### Observation

Alright first, observation on what's in the picture. There are some withered reeds there.

![Withered reeds circled](idkthelakecirclereed.png)

And there is a forest near the lake.

![Forest circled](idkthelakecircleforest.png)

And there is a shore with a road near it.

![Road circled](idkthelakecirclingroad.png)

From here we can already narrow it down a lot, but it's not enough. Perhaps if we know the size of the lake, we can filter out a lot more things? If only there was a thing to use as a reference object in the picture..... Hold on, zoom in.

![Zoomed in on the road](idkthelakezoominonroad.png)

Zoom in a bit more....

**There is!**

<img src="idkthelakezoominand%20circle%20the%20car.png" alt="Car circled" width="450">

Car sizes might vary, but a car is a car, it can't be too big or too small, so we can use it as a reference object to narrow down the size. And from what I asked in Discord, no one noticed that lol.

### Building the search

From here on it's just putting everything together and searching with Overpass Turbo. Keep in mind I made a few assumptions, so if the lake wasn't found with the following criteria I would have to change them.

#### 1. Country

First the country. No idea which country it is. The environment can kinda narrow it down, but there are still a lot of candidates, so just change it if missed.

```
area["ISO3166-1"="BG"][admin_level=2]->.k;
```

#### 2. Lake size

Then, based on the car size, we can kinda guess the lower bound of the lake's perimeter:

- The car is like 10 pixels in the picture.
- A normal car usually has a length of about 4.5 meters.
- So we can tell that the lake is at least about 170 meters wide using the car.
- The length is prob longer than the width of 170, so to be safe we use 250.
- Using the oval formula to calculate the perimeter, it's about 670 if the criteria fit. This is the lower bound we guess with.

We have no idea about the upper bound cuz the picture isn't covering the full lake, so we just set it to 5000 to be generous.

And the challenge name is lake, so we just assume it isn't a river or stream. I know I can just set the criteria to lake, but there are actually a lot of water areas that weren't tagged with anything, so we could easily miss the target lake if we just filter with lake. Also, because the challenge is asking for a name, we can assume that the lake actually has a name.

Put together, the code is like this:

```
way["natural"="water"]["name"]["water"!~"river|stream|canal|ditch|wastewater|basin|lagoon"](area.k)(if: length() > 670 && length() < 5000)->.w;
```

#### 3. Forest

Next part, we see a forest beside the lake. There are trees, so we can filter with that. The following code finds forests within 30 meters of a lake, then keeps the lakes within 30 meters of those forests.

```
wr[~"^(natural|landuse)$"~"^(wood|forest)$"](around.w:30)->.f;
way.w(around.f:30)->.a;
```

#### 4. Road

And then we filter for only the ones with a road near them. Same as the forest, we find roads around the lakes, then keep the lakes around those roads.

```
way["highway"](around.a:60)->.h;
way.a(around.h:60)->.c;
```

### Full code

Then you put all the code together and begin searching. Italy, Spain, France, Turkey and Bulgaria have the most hits of the countries I checked, but Turkey and Bulgaria make more sense when looking at trees like that while having a dry part on the other side, so we look at them first. Also, uploading it to Yandex gave me Turkish results before, so we search there and Bulgaria first.

```
[out:json][timeout:50];
area["ISO3166-1"="TR"][admin_level=2]->.k;
way["natural"="water"]["name"]["water"!~"river|stream|canal|ditch|wastewater|basin|lagoon"](area.k)(if: length() > 670 && length() < 5000)->.w;
wr[~"^(natural|landuse)$"~"^(wood|forest)$"](around.w:30)->.f;
way.w(around.f:30)->.a;
way["highway"](around.a:60)->.h;
way.a(around.h:60)->.c;
.c out center;
```

### Finding the lake

I export it as JSON, then use Esri World Imagery for the image matching.

Then the rest is just staring at a bunch of lakes until you find it. You can maybe write a program that automatically filters out bad matches for you, but I didn't have experience with those, so I couldn't make a program for it and had to look at all the lakes manually. Luckily the lake is in Turkey, so we didn't have to scan other countries.

![Challenge photo next to the satellite image](lakecompare.png)

This is the one! Even tho the angle is a bit off, the unique way the reeds are shaped is the thing that gives it away!

## Why it worked

<del>I watched enough Rainbolt videos</del>

Narrowing it down with all the details in the picture helps a lot. Also, the challenge hinting at a lake narrows it down a bit too. It would be evil if the challenge name is lake but it's not actually one....

## Flag

<details>
<summary>Spoiler</summary>

`idk{lake_boraboy}`

</details>
