# National UFO Reporting Center Data: Planning a UFO Vacation

**How should I plan my next vacation to increase my chances of seeing a UFO / UAP?**

Final project for **DATASCI 200: Introduction to Data Science Programming**, UC Berkeley MIDS (Fall 2025). David Stroud.

📓 [Notebook](ufo_sightings_eda.ipynb) · 📊 [Presentation](reports/presentation.pdf)

---

## Overview

The National UFO Reporting Center (NUFORC) is the largest independent collection of UFO / UAP sightings available on the internet. The data goes back to the 1970s, when people would call or report through a telephone hotline. Now the data is largely collected and stored online at their website. I found a dataset that was scraped and maintained on Kaggle, at the [NUFORC Kaggle page](https://www.kaggle.com/datasets/NUFORC/ufo-sightings), as the starting point.

**Sub-questions:**
- Where do the most sightings occur (where)?
- What time do they typically occur in those locations (when)?
- What shape should I be looking for (what)?

I'm taking a naive approach to this analysis. I plan to focus on the location(s) with the most sightings, narrow the period of time, and then look at the general shape of the object as it relates to the duration. UFO sightings have a strong social bias against them, so this project aims to look at the data as presented, without judgement or preconceived ideas.

**Core assumptions:**
- All observations are independent of each other
- No qualitative differences between events
- Reporting bias is not a consideration

## The UFO Vacation

**Where:** Seattle, WA (USA)

**When:**
- First two weeks of July
- Fridays and Saturdays
- Between 4pm and midnight

**What:**
- Looking for a light (assumed hovering)
- Will be visible for about 2.5 minutes (median)

![Sighting frequency by city and month](images/heatmap_month.png)

## Findings

### Where do the most sightings occur?

The data is skewed towards English-speaking countries. In fact, observations largely came from the United States. The US accounted for all but one region in the top 20 by number of observations; Ontario, Canada broke into the top 20 from outside the US. Although California as a state had the most observations, it was Seattle that led the list of cities. Anecdotally, there seems to be a positive correlation between population and the number of observations.

![Top 10 locations by city](images/top10_cities.png)

### What time do they typically occur in those locations?

Using the top 10 cities, I broke the datetime of each event into month, day of the month, day of the week and time of day, and built a heatmap for each.

- **Month:** Seattle had a higher number of sightings during the summer. I would choose July as the primary month.
- **Day of the month:** the first two weeks of a month in Seattle are the best time period for planning.
- **Day of the week:** Fridays and Saturdays in Seattle are the most active days.
- **Time of day:** most observations occur during periods of darkness, with a large number between 8pm and midnight. The best time of day is between 4pm and midnight.

### What shape should I be looking for?

I plotted the duration of sightings for the 10 most common shapes. The median for most objects is about 2 to 3 minutes, with a majority of the middle 50% under 15 minutes. All events, except for the outliers, are under an hour. We should be looking for a light or triangle shape in the sky that only stays visible for 2 to 3 minutes.

![Distribution of sighting duration by shape](images/duration_by_shape.png)

## Data preparation

- The original dataset went from 80,332 rows and 11 columns to 66,040 rows and 8 columns after cleaning.
- Normalized and stripped column names (one column had a hidden space in its name).
- Converted the event date and the posted date to datetime format.
- Dropped latitude and longitude (city, state and country are available) and the hours/minutes duration (duration in seconds captures the same data).
- Removed any incomplete records.

## Next steps

This data exploration took a naive approach. It was a starting point to understand the broader dataset, using simple questions to dive into the data. With more time, I would include additional data, like proximity to airports, military bases, and the weather on the days of observations, to see if there are any clear associations. A deeper analysis of the comments on each observation with NLP techniques could also provide additional detail on the quality of each event.

It's easy to dismiss the data as nonsense, but knowing this kept me more determined to focus on what the data is showing and not apply my own bias to the exploratory analysis.

## Running it

```bash
git clone https://github.com/strouddm/ufo-reporting-eda.git
cd ufo-reporting-eda
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

Then download the data (see [data/README.md](data/README.md)) and open `ufo_sightings_eda.ipynb`.

Built with Python, pandas, matplotlib and seaborn.

---

*This README was drafted with AI assistance from my original notebook, presentation and analysis.*
