## 2023-10-18 Follow-up wish-list

## Participants
**Stockholm:**  
**Gothenburg:**   
**Lund:**  
**Uppsala:**  
**Linköping:**  
**Örebro:**  
**Umeå:**

## Agenda
1. Round of feedback from each nodes.
2. Establish developers group.
3. Establish the work method for the dev-group. Meeting structure etc.
4. Set up first work-meeting for architecture and design.

## Project management
- Coordination by developer-meetings (more often) and stake-holder alignments (less often)
- Code contribution via code-review
- Information and feedback from non developers via stake-holder meetings.

## Expectation of developers
1. Active contribution with code
2. Have resources to spend time on project
3. Be available for developer-meetings
 

# 2023-09-29 Upstart meeting

## Participants
**Stockholm:** Anders Lind, Tanja Normark, Samuel Lampa, Sofia Stamouli, Lili Li  
**Gothenburg:** Isak Sylvin, Aisha  
**Lund:** Jonas Björkman  
**Uppsala:** Claes Ladenvall, Tomas Cumlin  

## Todays meeting
1. Describe the project 
2. Establish network of stakeholders
3. Set up a working model for the project
4. Feedback on MVP

## Introduction
- Part of the PLP Pandemic capabilities call (RePLP-1)
- Work package 3 - Metagenomics
>Visualisation of metagenomics analysis results:  
>An interactive visualisation tool will be built utilising the technical frameworks from the SC2Reporter. This tool will help guiding decision making by visualising sample composition and key QC metrics. To further increase the utility, a backend will be established where sample information can be stored for data aggregation and cohort level analyses. This will help understanding trends in the data both over time but also between samples in a given series. Apart from being valuable as a tool for epidemiological trending, such a visualiser will also find use in clinical microbiology for viewing metagenomics data from patients. Besides microbial composition, we aim to add qc metrics, diversity scores, flagging of known pathogens, resistome makeup and trending tools to help compare a given sample to known healthy samples.

## Stakeholders
- Gothenburg and Stockholm initial drivers. 
- Any other party who are either wants to actively contribute to the project and/or are interested in the final product

## Project model
- Gather feedback on features
- Set up a developers group who meet regularly
- Roadmap for MVP and future releases
- Development similar to sc2reporter. Split frontend/backend. Tech-stack examples (not decided upon):
  - Backend in mongo
  - Frontend in React

## MVP features - Initial thoughts
- Output from nf-core/Taxprofiler
- Collect sample data in local database (mongo?)
- Interactive Krona plot
- Only visualisation, no calculations

## Follow-up actions
- Stockholm creates a initial feature list based on their clinical micro needs
- Share with all other nodes as a starting point for local needs
- All nodes try to append/feedback to the feature wish list
- Reconvene in a new meeting in a few weeks to share results
