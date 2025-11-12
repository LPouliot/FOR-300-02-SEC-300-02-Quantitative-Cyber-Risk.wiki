# F.A.I.R Concepts and ontology

## What is FAIR?

* _Factor Analysis of Information Risk_ - what it means 
* A model for understanding, analyzing, and quantifying risk
* Enterprise-level scalable model

How often does it happen, and how bad is it when it does happen 

<img width="1030" height="590" alt="image" src="https://github.com/user-attachments/assets/10a53cd5-929d-4e05-addd-ed226be28a76" />

## The Bald Tire

1. Picture a tire so bald that you can hardly tell it ever had treat. How much risk is there?
1. The tire is now tied to a rope hanging from a tree branch. 
1. The rope is now frayed halfway through, just below where it’s tied to the branch
1. Now the tire swing is suspended over an 80ft cliff with sharp jagged rocks below

`Answer: Very little risk`

Why? 
* Who cares if an empty old tire falls to the rocks below? We never mentioned any person!


# Don’t make assumptions

## FAIR Definitions

`THREAT` 
* Anything that is capable of acting in a manner that can result in harm (the agents that can cause a loss event to occur)
1. A tornado
1. A car driver
1. A hacker

`VULNERABILITY` 
* Not weaknesses or exploitable softwares/systems, but rather a value based on threat conditions.
* * This unpatched software can increase our vulnerability

`RISK`
* The probable frequency and probable magnitude of future loss

# Battle of the concepts

## Possibility vs probability

Should we consider all bad things that can happen?

A wizard approaches! Choose wisely…
* 100% possible
* 83% probable

Another example - The Weather
* 63% chance it will rain at some point during the week
* Not great, but still better with a small time frame

Timeframes are important - on a long enough timeline, the chance of something happening approaches 100%

## Forecasts vs predictions

“Are you telling me that we will get hacked in the next year” or “Are you sure that a patient will file a lawsuit against us in the next 6 months?”

FAIR provides temporally-bound probability
* `NOT certitude`

So why do it?

Clean your vocabulary and understand that risk analysis is a representation of reality

## Objectivity vs subjectivity

2 ends of a continuum

The Traffic Light Problem



Risk Analysis
* Both subjective and objective


Repeatability and Validity makeup “Quality”
* `Repeatability` - Can multiple different people get the same results within a specified range?
* `Validity` - Are measurement methods actually risk-relevant?

# The FAIR Risk Ontology

## Decomposing “Risk”

Reminder: The probably frequency and probable magnitude of future loss

Any risk analysis should be considered a measure of probability

Used to make informed decisions

<img width="637" height="165" alt="image" src="https://github.com/user-attachments/assets/5d49181a-b071-4c6f-8766-f8bc06837dfb" />

## Loss event frequency

The probable frequency, within a given time-frame, that loss will materialize from a threat agent’s activity
* Most common: Annual

Examples of Loss Events:
* Data center outage due to weather conditions
* Corrupted databases
* An employee injures themselves on a wet floor
* A hacker steals sensitive PII from customers

Example of Disposition:
* Between 5 and 25 times a year with the most likely frequency at 10 times a year

<img width="492" height="142" alt="image" src="https://github.com/user-attachments/assets/caf7c34c-d3ea-4d6c-a9b2-87b50e3fe8d7" />

## Threat Event Frequency

The probable frequency, within a given time-frame, that threat agents will act in a manner that may result in loss

Examples of Threat Events:
* Betting 000 on Black at the Roulette Table (TE)
* * Ball lands in a Red pocket (LE)
* A hacker attacks a website (TE)
* * Sensitive data is exfiltrated (LE)
* A new software release is pushed into production (TE)
* * A problem with the release occurs (LE)

Threat Events are NOT guarantees of loss in any capacity

Derived from Contact Frequency and the Probability of Action

<img width="756" height="271" alt="image" src="https://github.com/user-attachments/assets/28c6f197-0499-464c-b6d0-1f88aacc3cfe" />


## Contact Frequency

The probable frequency, within a given time-frame, that threat agents will come into contact with assets

This level of contact can be physical or logical

Three types of contact
* Random
* Regular
* Intentional

Practice Examples:
* A Burglar cruises through your neighborhood
* Your website is scanned
* A bear smells or sees you at your campsite
* A database administrator sees sensitive info while troubleshooting

## Solution: Controls

Look for ways to reduce probability/frequency of a threat agent coming into contact with an asset

Examples:
* Move a facility away from a tornado zone
* Implement a firewall to block network access to a given server/application
* Exterminate pests living in your basement before they nest upstairs

## Probability of Action

The probability that a threat agent will act upon an asset once contact has occurred

3 factors drive the choice to act:
* Perceived value of the act
* Perceived level of effort and/or cost
* Perceived level of risk (to threat agent)

Driving down PoA drives down TEF

## Vulnerability

The probability that a threat agent’s actions will result in loss
* The house is 100% vulnerable to damage from a tornado
* That lock is 10% vulnerable to compromise via raking
* That password is 1% vulnerable to brute force attacks


Expressed with a “most likely” value along with a range
* That lock is between 5 and 20% vulnerable to raking, with a MLV of 10%


Why?
* There will ALWAYS be aspects that introduce uncertainty


Estimate derived from TCap and Difficulty

<img width="887" height="291" alt="image" src="https://github.com/user-attachments/assets/2a2a548c-9cab-4678-9583-a72583db1f59" />

## Threat Capability

The capability of a threat agent
* Not always concrete, often ambiguous

TCap Continuum
* Scale from 1 to 100
* Least to most capable

Controls can improve TCap in-house and reduce TCap maliciously


## Difficulty

The level of difficulty that a threat agent must overcome

Again, not measured discretely and is a continuum-based estimate

TCap will be used to measure effectiveness of controls affecting Difficulty

Difficulty is ALWAYS measured against TCap

Steel Bar Example

Goal: Measuring Vuln by comparing whether TCap is greater than Diff
* Hence why the same scale is used

## Loss Magnitude

The probable magnitude of primary and secondary loss resulting from an event taking place

Stakeholders and Perspective
* Primary
* Secondary


In the FAIR formula, where does secondary loss get measured?
* It doesn’t!


Controls
* Disaster recovery/contingency planning (Primary)
* Incident Response processes (Primary)
* Redundancy (Primary)
* Customer Data Encryption (Secondary)

#  Final Takeaway

### The FAIR Risk Ontology can be viewed as flexible in terms of which layer of the model that you make your estimates with. It CANNOT however be added to or subtracted from and still remain sound in practice.












