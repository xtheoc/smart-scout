\# Smart Scout



\## What is it?

Clubs are often faced with the tedious task of finding a replacement to a player leaving the club with very short notice. Most times, clubs end up spending more than what they have to because of the sense of urgency. This project proposes a solution by predicting the best replacement for any at any given time. The replacements are suggested after a selection process based on user based criteria and two algorithms that evaluate the expected value of a player and its similarity score to the departing player.



\---



\## How it works



\### Expected Transfer Value (xV)

xV is a way of expecting the transfer value of a player based on his performance alone. This makes seeing "undervalued" or "overvalued" players easier.



\### Similarity Engine

Similarity Score compares all relevant players to any given player and assigns a similarity score based on profile and metrics similarities.



\### Value-Similarity Index (VSI)

Lastly by combining both, similarity score and xV we can identify undervalued replacements for any given player that will ensure a "smooth" transition.



\---



\## Tech Stack

pandas

numpy

scikit-learn

xgboost

matplotlib

seaborn

beautifulsoup4

scraperfc

requests

jupyter



\## Project Structure

data/raw/		#raw scraped data	

data/processed/		#processed df with only relevant data

notebooks/		#jupyter notebooks (one for each "process")

src/			#reusable python functions (xV calculation, Sim score assignment, VSI calculation)

outputs/charts/		#similarity pie charts comparing two players



\---



\## Limitations \& Future Work

This is effective for urgent signings rather than long term as it doesn't take into account progression over time, and the metrics (xV and score) are based on current performance.





