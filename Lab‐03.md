# Risk Matrices, Lies, and Misconceptions

## Part 1 - Understanding Measurement

There are 3 examples below. For each example, use what you learned in today’s lectures to meet the following goals:

* Explain whether or not the example shown is a correct form of measurement
* Explain what scale of measurement is being utilized in the given example
* If the example shown is NOT a correct form of measurement, briefly explain how it is not properly conveying risk information

### Example 1: 

<img width="475" height="257" alt="image" src="https://github.com/user-attachments/assets/a03e2087-a2ec-4513-840e-59d1a16c33ce" />


* Example one is not a correct form of measurement. The screenshot above displays a linear observation of measurement, using a poorly defined method of measuring risk. Although it is easy to view the linear progression from low risk to high risk, it doesn’t organize different types of data, meshing nominal data into one chart. Nominal data is categorical data that comprises categories that cannot be ranked or ordered, as each category is different. Like grammar, where many parts of speech form sentences, but they are very distinct when separated. There is also an illusion of control, where it feels scientific, but in reality, it is oversimplifying complex risks and leading to poor resolution or suboptimal resource allocation. 


### Example 2:

<img width="487" height="299" alt="image" src="https://github.com/user-attachments/assets/df73515a-ea38-44b8-979a-671645a12a7a" />

* Example two is very similar to example one, except this one includes far more detail, such as percentages for likelihoods and descriptions of consequences. It takes the idea of categorizing risks and expands on it much more. It uses a mix of nominal and interval data, where nominal data is data that consists of categories that cannot be ranked, such as a risk involving the weather, to a risk involving planned and malicious attacks. These datapoints can be tallied at the end to determine where it fits on the scale. Example two also has interval data, which is data that has a constant interval but lacks a true 0 point. It is closely related to ordinal, but the intervals between values or rankings are equally split. For the example above, the percentages could travel up to 100%, with specific intervals between the likelihoods and consequences. The trouble of categorical data with categories that cannot be ranked or ordered applies here, like with example one, but there is another problem with risk assessment. That would be with risk matrices and lies, where it is common for the following arbitrary features not to match current numbers within a company. Risk analysis may not collaborate with other teams, such as accountants or managers, therefore making educated guesses on possible percentages that look correct.  

## Example 3:

<img width="630" height="335" alt="image" src="https://github.com/user-attachments/assets/9f402ef1-efe7-432e-b1b5-bbcb01f35198" />

* Example three is very different compared to the first two, where it utilizes a score depending on what type of rating. There is a concept of measurement being used, but the object of measurement is not well defined. The type of data used is ratio data, which holds the same properties as interval data but possesses a natural zero. This means there is a point where the measurement does not exist; it cannot be a negative number. Because of this, data can be multiplied, divided, or even added or subtracted. Although this is an interesting way of measuring risk, it does not give a full analysis like F.A.I.R. could accomplish. Combining the methods of F.A.I.R. and giving an additional layer to specific threats and consequences with the CVSS Score could strengthen the analysis.  


## Part 2 - Building Threat Profiles

Briefly research a known threat group then, using your new understanding of FAIR Threat Profiling, create a small table with the information broken down by threat capability, threat event frequency (go find statistics on frequency), Assets, Harm, etc. Doing this will teach you how to build a sound threat profile that will become increasingly relevant in your career from both a DFIR and Cybersecurity perspective.

Examples of Threat Groups to choose from:
* ALPHV (BlackCat Ransomware)
* Lapsus$
* Conti
* DarkSide
* Lazarus Group

### `Chosen Threat Group: Scattered Spider`
* [CIA - Scattered Spider](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-320a)
* Cyber Dive - What we know about the cybercrime group Scattered Spider 
* [Varonis - Scattered Spider: What You Need to Know](https://www.varonis.com/blog/scattered-spider)
* [Office of Information Security - HC3 Threat Actor Profile](https://www.aha.org/system/files/media/file/2024/10/hc3%20tlp%20clear%20threat%20actor%20profile%20scattered%20spider-10-24-2024.pdf)
* [Bitsight - Behind Scattered Spider: Activity, TTPs, and What to Watch For](https://www.bitsight.com/blog/who-is-scattered-spider-ransomware-group)
* Naynard Nexsen - Urgent Cybersecurity Briefing:  Scattered Spider Attacks

### Threat Profile - Scattered Spider 

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-4210f909-7fff-5885-a072-3691f0557a28"><div dir="ltr" style="margin-left:0pt;" align="left">
Motive | This is a highly financially motivated group of cybercriminals seeking high-value targets for a maximum monetary return.
-- | --
Primary Intent | Their primary intent is to contain financial gain through data extortion, ransomware, and crypto theft. Data is stolen first, then threatened with public release or ransomware as leverage.
Sponsorship | There is no sponsorship. This is a group of Western cybercrime communities that partner with ransomware-as-a-service (RaaS) groups while maintaining independence.
Preferred Target Characteristics | Mostly large enterprises or organizations with significant public-facing customer service operations are vulnerable to social engineering tactics.
Preferred Targets | Hospitality, gaming, retail, insurance, aviation and transportation, telecommunications, BPOs, managed service providers (MSPs), financial services, and technology companies.
Capability | Excellence in social engineering and cloud exploitation, specifically Azure, AWS, and Microsoft 365.  Experts at impersonating IT staff and bypassing MFA. Moderate with technical sections for ransomware deployment and data exfiltration.
Personal risk tolerance | The group is known to form aggressive operations, where members are young adults and teenagers from the US and UK, with a disregard for legal consequences. Poor operational security has led to some notable successes in law enforcement.
Concern for collateral damage | The threat group shows a willingness to completely shut down critical systems, including hotels, banks, slot machines, and insurance company networks.

</div></b><!--EndFragment-->

### FAIR Risk Factors

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-acdb0e3f-7fff-9ffe-19c1-a7d1fcc794df"><div dir="ltr" style="margin-left:0pt;" align="left">
TCom | Super high contract probability once targeted. Major sophisticated social engineering with nearly all attempts against help desk workers. Extensive reconnaissance via LinkedIn and public information before attacks.
-- | --
TEF Min | Approximately eight to ten publicized attacks occur annually. (Based on reported incidents)
TEF ML | 2025 patterns show around two to three major attacks per month, with Q2 seeing UK retail attacks, US insurance, and aviation.
TEF Max | With major activity with coordinated campaigns, around four to five attacks per month, with the data displaying 100+ targets since 2022, with a rise in 2024 through 2025.
TCap Min | At a minimum, there is credential harvesting, initial access through social engineering, and data exfiltration. Not destructive reconnaissance and data theft.
Tcap ML | The more common attacks involve network compromises, privilege escalations, extensive data theft, and selective system disruption. Along with MFA bypassing and cloud manipulation.
TCap Max | The maximum amount of damage is the deployment of ransomware to ESXi hypervisors, operational shutdown for enterprises, and encryption of critical systems.

</div></b><!--EndFragment-->

### Hints and Helpful Tips
* For Threat Event Frequencies, find data on your chosen threat group. Can you find data on attributed attacks? Maybe you can find news of attacks 10 times a year, maybe 10 times a month? Determine an average, a minimum, and a maximum from this data. These will be estimates
* For Threat Capabilities, take a look at the tactics employed in any published breaches/attacks. Use your best judgment as to what levels of force, out of 100, your threat group is capable of employing against an asset. Do they have any instances of non-destructive attacks (1-10 TCap)? Do they have a history of destroying assets entirely (95-100 Tcap)? This will help you determine your minimum, “most likely”, and maximum capability levels.


## Part 3 - Measurement and FAIR

Briefly reflect on how you can combine the two topics of measurement and threat profiling together to perform real-world risk analysis utilizing the FAIR model. How does measurement play a role in FAIR? Why does FAIR work in this regard when other models don’t?
* The two topics of measurement mentioned above, along with the exercise with the threat profile, combine well with the FAIR model. Through the research of the threat profile and identification of attack patterns, I was able to convert this evidence into measurable risk factors. And through this research and applying the FAIR model to turn it into a chart with risks, consequences, and blocks, especially one that can change over time, it really heightens the ability to convert threat actor behavior into a probabilistic range that can then turn into financial risk calculations. The FAIR risk factors, such as TEF and TCap, measure risk. TEF analysis published incidents where TCap measures actual damage from least to greatest with loss calculations. Where traditional models only focus on High, Medium, and Low risk matrices, FAIR focuses on how often it will happen, how bad it will be, and what the probable financial impact. Each component can also be measured using threat intelligence, existing data of known breaches, and control assessments. 




