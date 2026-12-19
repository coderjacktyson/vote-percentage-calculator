# Vote Percentage Calculator

Election results are often reported as vote percentages because a share is easier to compare than a long list of raw totals. A candidate who receives 12,500 votes out of 50,000 valid votes has won one quarter of the vote, or 25%. This repository explains that calculation, works through several examples, and provides a small calculator made with HTML, CSS and JavaScript. For an immediate answer in your browser, try this [vote percentage calculator](https://percentagedecreasecalculator.com/vote-percentage-calculator/) by entering the votes received and the total number of valid votes.

## What is a vote percentage?

A vote percentage is the share of valid votes won by a candidate, party, proposal or answer. It is used in public elections, referendums, student elections, club ballots, workplace votes and online polls. Percentages reveal the balance of support even when turnout changes between contests. A candidate with 20,000 votes in a small constituency might have a larger share than a candidate with 30,000 votes in a much larger one. The percentage does not replace the raw vote count, turnout or winning margin, but it puts those figures into context. Always state whether the denominator includes only valid votes or every ballot cast.

## Vote percentage formula

The formula is:

**Vote percentage = votes for a candidate or option / total valid votes x 100**

Take the votes received by the candidate or option, divide that figure by the total number of valid votes in the same contest, and multiply the decimal by 100. Invalid, spoilt or rejected ballots are normally excluded from the total valid votes. If you deliberately include them, call the result a share of ballots cast rather than a share of valid votes. The votes for all options, divided by the same valid-vote total, should add up to approximately 100%, allowing for rounding.

## Worked examples

### Example 1: 12,500 out of 50,000 valid votes

Divide 12,500 by 50,000 to get 0.25. Multiply by 100 and the result is **25%**. This means one in four valid voters supported that candidate or option.

### Example 2: 8,400 out of 21,000 valid votes

Calculate 8,400 / 21,000 = 0.40. Multiplying by 100 gives **40%**. If another candidate received the remaining votes, that candidate's share would be 60%, although real contests may include several candidates and minor options.

### Example 3: 3,275 out of 9,850 valid votes

Here, 3,275 / 9,850 = 0.332487..., so the vote percentage is **33.25%** to two decimal places. Reporting 33.2% or about one third may be enough for a headline, while the full count supports an exact recount or audit.

## How to use the calculator

Open `index.html` in a web browser. Enter the votes received by the candidate or option in the first box. Enter the total valid votes for that contest in the second box, then select the calculate button. The result appears as a percentage rounded to two decimal places. Before publishing, check that both numbers come from the same round, ward, constituency or question. In a multi-round or preferential system, use the total valid votes for the round you are describing, because transfers can change both the numerator and the context.

## Common mistakes

A frequent mistake is dividing by registered voters instead of valid votes. That calculates support among the electorate, which is a different measure and will usually be lower when turnout is below 100%. Another error is including rejected ballots in one candidate's denominator but not in another's. Keep the base consistent. Do not confuse a percentage-point lead with a percentage increase: moving from 40% to 45% is a five-percentage-point rise and a 12.5% relative increase. Rounding can make published shares total 99.9% or 100.1%; keep unrounded figures for checking. Finally, a higher vote percentage does not always mean more votes when comparing different electorates.

## Frequently asked questions

### How do I calculate what percentage of votes a candidate received?

Divide the candidate's votes by the total valid votes and multiply by 100. For example, 12,500 / 50,000 x 100 = 25%.

### Are spoilt ballots included in total valid votes?

No. Total valid votes normally means ballots accepted and counted for an option. Spoilt or rejected ballots may be reported separately or included in turnout.

### What percentage is needed to win?

It depends on the voting system. A simple majority of valid votes is more than 50%, while a plurality winner may win with less than 50% when several candidates split the vote.

### Why do vote percentages not add up to exactly 100%?

Rounding is the usual reason. A missing candidate, an omitted minor option or inconsistent denominators can also explain the difference.

### Can I use this for a poll or club election?

Yes. Enter the votes for one choice and the total valid votes cast in that poll. The same share calculation applies at any scale.

## About this project

This project is a transparent, dependency-free demonstration of percentage arithmetic and form validation. It works offline once downloaded and can be adapted for election reporting, classroom activities or community ballots.
