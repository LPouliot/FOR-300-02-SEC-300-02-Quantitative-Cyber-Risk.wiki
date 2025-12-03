# Measurement and Analysis with FAIR

## Learning goals

Reviewing objections to quantifying risk as a measurable quantity

Addressing factors for measurement

Discuss how to avoid bias in the estimation process

Reviewing Practical Examples

## Reducing Uncertainty

Offering measurements as a range allows you to accurately give some measurement rather than a single point of estimation
* I’ll be home `between` 9 and 10:30 vs I’ll be home at 9:45

Important Factors to Measurement
* `Bounds` - least amount and maximum amount
* `Spread` - Example, upper bound may be 3x higher than lower

Program Evaluation and Review Technique:

<img width="706" height="80" alt="image" src="https://github.com/user-attachments/assets/f074a19a-208c-4542-8d34-67ccd3afa97d" />

## Modified Curves - Tell Your story

More confidence in minimum value than others:

<img width="270" height="96" alt="image" src="https://github.com/user-attachments/assets/24938d85-9e2c-4c43-8fdb-65726f471cd5" />

More confidence in maximum value than others:

<img width="312" height="111" alt="image" src="https://github.com/user-attachments/assets/3755b271-0bf2-446f-b1f5-9179a637b9eb" />

## Working with small sets

Even a single data point brings you miles away from an IDK (I don't know) report

Example: Considering a policy for Cyber Insurance
* How much money can we lose through cyber events?
* Determine Single Loss Event vs Annualized Loss Event
* Build permutations of attacker combinations to tell a story

<img width="621" height="389" alt="image" src="https://github.com/user-attachments/assets/dcb28825-a659-4492-bd86-436647218b83" />

<img width="679" height="459" alt="image" src="https://github.com/user-attachments/assets/e2e28722-5a2f-4b42-806d-ae985faae35e" />


## Calibration

Method for gauging and improving an individual’s ability to estimate effectively

Quick: Pick another person in the class, how tall do you think they are?
* Did you remember to use a range…?
* Practice this all the time with the cost of your grocery cart, when you say you’ll return, when your flight will arrive, etc.


## Equivalent bet test

You have the chance to win $1000 in one of two ways
* Bet on whether your range contains the correct answer for a question
* Spin this wheel where you win 90% of the time

<img width="211" height="188" alt="image" src="https://github.com/user-attachments/assets/b5923e25-d54c-455d-840b-1fae662e6315" />

One of 3 Things Can Occur:
* Estimator bets on their range, meaning they are more than 90% confident in their range!
* Estimator picks the wheel, meaning they are less than 90% confident in their range
* Estimator cannot decide, meaning they have exactly 90% confidence


## Anchoring

Coming up with what is believed to be the "right" followed by offering a buffer on either side

Leads to ranges that are FAR too narrow
* Leading cause of inaccurate estimates

Example: Estimating how long it takes to mow your lawn
* You think 40 min, range may be 30-50 min


## “What if I don’t know?”


It’s rare, but sometimes you may just need to say “I don’t know” when facilitating estimates

Try picking absurd minimum and maximum values, therefore having `some` type of range

Example: How many cups of coffee did your team drink today?
* A: I have no clue!
* B: Could it be 10?
* A: Could be…
* B: Could it be 100?
* A:  Yeah, maybe…
* B: Could it be 1000?
* A: Definitely not!

<img width="717" height="274" alt="image" src="https://github.com/user-attachments/assets/3b776cef-faba-4aaf-9caa-e603a2236995" />

Continue until you reach that point of indecision between estimates and wheel spins!


# Analysis Process
## Tools, Models, Reviews, and Abstractions


## Tool Requirements

Plenty of FAIR usage can be nomenclature-based, no need for quantitative tools

Quantitative approaches require tooling, either commercial or Open-Source
* We have access to commercial tools for this course

Some orgs opt to create their own in-house tools
* Monte Carlo, OpenPERT, etc.


## Applying the FAIR Model

“Rubik’s Cube” approach


To begin: A problem to solve, a scenario to analyze

Key to ensure the scenario analyzed is framed properly
* Many questions asked are not framed to be properly risk assessed, this is our first step

<img width="487" height="66" alt="image" src="https://github.com/user-attachments/assets/177a0a85-7121-4e36-9311-531a92b39926" />

## Scenario Building

Compartmentalize:
* Asset at risk
* Threat community
* Threat Type
* Effect

Treat as a “Measure twice, cut once” methodology

## Asset at Risk

Most of the time, multiple assets are involved
* Lost/Stolen laptop - Both the device and data within are individual assets
* Plaintext Passwords - Both the password and the system/service they apply to are individual assets

Point of Attack/Container (Malicious/Benign)

## Threat Communities

Who or what is the threat?
* Human, animal, mechanical, natural?

Can be more complex than it seems
* Ex: “ Should we have a lockscreen  password on our endpoints?”

Consider which threats have a reasonable expectation of reaching the target

Each additional TCom will increase the number of analyses to be performed

## Threat Type

Be clear on the nature of the threat action
* Malicious, human error, process failure, natural, etc.

Impact can differ between types

Talk about relevancy

## Effect

Nature of the loss event, its effect on the asset
* For us, CIA triad is useful

Classification can be tricky and can often involve multiple effects
* Missing laptop = lack of availability, data within = compromised confidentiality

Again, relevancy is key


## Example Scenario Table

<img width="478" height="380" alt="image" src="https://github.com/user-attachments/assets/4181e39c-c07f-412c-adb8-5eebd526722b" />


## Tying it up with FAIR Factors

Asset under Analysis
* Understanding the vulnerability of an asset based on location/controls
* Good source of frequency data
* Comprisal of threat communities

Threat Community
* Dictates TEF
* Helps with relevancy

Threat Type
* Understand TEF
* Understand loss magnitude

Effect
* Frequency/Magnitude


## Estimations and PERT

Use aforementioned measurement techniques (calibrated PERT values) for each of our factors

### `DOCUMENT EVERY RATIONALE!`

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-47964bf6-7fff-d6c4-1a27-044e87eaeb0a">
Asset | TCom | TType | Effect | TEF | TCap
-- | -- | -- | -- | -- | --
Customer Information | Cyber Criminals | Malicious | Confidentiality | 0.5 - 2 | 0.75 - 0.95
Customer Information | Privileged Insiders | Error | Confidentiality | 2 - 6 | 0.98 - 0.99

</b><!--EndFragment-->

## Quantified loss tables

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-5e4b72e9-7fff-3975-8c4c-6bfea3a59bbf">
Loss Form | Confidentiality | Availability | Possession of $
-- | -- | -- | --
Productivity | $5000 - $75,000 | $5000 - $50,000 | $15,000 - $150,000
Replacement | $0 | $0 | $50,000 - $1.5M
Reputation | $500,000 - $1M | $100,000 - $1M | $250,000 - $2M

</b><!--EndFragment-->

## Monte Carlo Results

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-558abd0d-7fff-7646-3386-1016c1a8eccf">
Scenario No. | Mode: LEF | Mode: ALE | Max: LEF | Max: ALE
-- | -- | -- | -- | --
1 | 0.03 | $95,004 | 0.20 | $190,741
2 | 0.05 | $378,132 | 0.10 | $1,228,254

</b><!--EndFragment-->

<img width="508" height="481" alt="image" src="https://github.com/user-attachments/assets/879d7988-6ccd-478a-a058-35df1ad3288a" />

<img width="726" height="330" alt="image" src="https://github.com/user-attachments/assets/2ca5d110-1fd1-44b4-8d14-f91d1b8a6b25" />

## Abstraction

You can choose the level of abstraction at which you want to make estimates 

Use data from past loss events, and make LEF directly from those if possible. 

## RISK chart

<img width="912" height="521" alt="image" src="https://github.com/user-attachments/assets/6bdb5e15-56e6-4aec-b4d8-637dd6f3fbe5" />





