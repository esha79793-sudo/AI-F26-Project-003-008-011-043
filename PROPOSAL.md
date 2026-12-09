# Project Title

# Smart Electricity Saver Agent

## Team

| Name | Roll Number | GitHub Username |
|---|---|---|
| Laiba Faiz | 25017119-003 | https://github.com/husnainfiaz7193-png |
| Isfah | 25017119-008 |https://github.com/esha79793-sudo |
| Sawera Nadeem | 25017119-011 |https://github.com/choudrysawera4-web |
| Amina Yaqoob | 25017119-043 |https://github.com/amina-284 |

## Idea

**One sentence:** The Smart Electricity Saver Agent helps users monitor their electricity consumption, estimate electricity costs, and receive suggestions to reduce electricity usage.
**Who uses it and why:** This agent is useful for households, students, and small offices that want to reduce their electricity bills. Many people do not know which appliances consume the most electricity or how much they cost to operate. This agent makes it easier to understand electricity usage and find ways to save energy.

## Agent Design
What it perceives (input): The agent receives appliance name, power rating in watts, daily usage hours, number of days, and electricity price per unit directly from the user. It can also read previously saved electricity usage records from a CSV file.

How it decides: The agent uses predefined rules and mathematical calculations to analyze electricity consumption. It calculates electricity units using the formula:

Energy (kWh) = (Power Rating × Daily Usage Hours × Number of Days) / 1000

It estimates electricity costs, identifies appliances with high energy consumption, compares previous usage records, and generates energy saving suggestions using simple rules.

What it does (output / action): The agent displays appliance wise electricity consumption, estimated electricity costs, usage alerts, and practical electricity saving recommendations. It also generates monthly electricity usage reports that users can view and save.


**What it does (output / action):**The agent displays appliance-wise electricity consumption, estimated electricity costs, and useful suggestions to reduce electricity usage.

### Diagram

```mermaid
flowchart TD
    A["User starts the agent"] --> B["Enter appliance details"]
    B --> C["Validate input data"]
    C --> D["Calculate energy consumption"]
    D --> E["Estimate electricity cost"]
    E --> F{"High energy consumption?"}
    F -- "Yes" --> G["Generate saving suggestions"]
    F -- "No" --> H["Show normal usage"]
    G --> I["Display consumption report"]
    H --> I
    I --> J["Show final results to user"]
```



## Tools and Libraries

| Need | What we will use |
|---|---|
| Getting data | Python input and CSV files |
| Processing | Python built in calculations and Pandas |
| Decision making | Rule based logic and mathematical calculations |
| Visualization | Matplotlib for electricity consumption graphs |
| Output | Terminal display, CSV files and monthly reports |
| Development | Visual Studio Code, Git and GitHub |

## Constraints Check

- [x] Runs from a Python script on a local computer.
- [x] Does not use n8n, Zapier, GitHub Actions, or a hosting service.
- [x] Setup instructions will be provided in the README file.
- [x] No API keys are required or committed to the repository.
- [x] The basic project demonstration can be completed in about five minutes.
## Plan
| Milestone | Goal | Owner |
|---|---|---|
| 1 | Develop user input and electricity consumption calculations. | Isfah |
| 2 | Implement electricity bill estimation and appliance usage analysis. | Laiba |
| 3 | Develop saving recommendations, usage alerts, and monthly reports. | Sawera |
| 4 | Complete testing, README documentation, and project demonstration. | Everyone |

## Risks
| What could go wrong | What we will do about it |
|---|---|
| Users enter incorrect appliance information. | Validate inputs and display error messages. |
| Electricity calculations produce incorrect results. | Test calculations using sample data. |
| Previous electricity records are missing. | Allow users to enter new records manually. |
| Development takes longer than expected. | Focus on essential features first and add optional features later. |
| Required libraries are not installed. | Provide clear installation instructions in the README. |
