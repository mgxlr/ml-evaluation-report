# ML Evaluation Report — Bank Marketing

**Business question:** how many calls can the bank save and still reach 80 % of the customers who subscribe to a term deposit?

**Dataset:** UCI Bank Marketing, https://archive.ics.uci.edu/dataset/222/bank+marketing. Download the zip, take `bank-full.csv` and put it in a `data/` folder next to the notebook (`data/bank-full.csv`). The data is not committed.

**Install and run**
```
pip install -r requirements.txt
jupyter notebook evaluation_report.ipynb
```
Then *Kernel → Restart Kernel and Run All Cells* (about 8 minutes).

**Result:** on the test set, the random forest calls 47 % of customers and reaches 82 % of subscribers (53 % of calls saved).

**Commits** (`git log --oneline`)
```
3c604b1 Milestone 2: sections 4-5 + measurable question, gains curve, cost-ratio sensitivity
63aeef2 Milestone 1: sections 1-3
e84916d Repo setup: README, requirements, gitignore
```
