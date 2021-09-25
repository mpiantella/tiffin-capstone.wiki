# Planning

**Expectations**: making a business case for the new system (and setting it up as a project once approved). How does the APP fulfill a need for customers, the business, etc? Is it feasible to do based on the ROI? If it is an APP that is expected to be useful for 5 years, will the benefits outweigh the expenses (NPV)? 

Github offers a feature to manage projects from the repositories. By using this tool I can centralize the management of the project, document the process, staying close to the code. This is a free tool, with a simple user interface, well documented and functional. The user experience is well thought out and the chosen, Kanban template is ideal for this solo project. 

For costs related to this project see [AWS-Pricing](https://github.com/mpiantella/tiffin-capstone/wiki/AWS-Pricing)

## SWOT

|template type|SWOT Analysis Template|Item                                                              |note  |votes |score | owner      |
|-------------|----------------------|------------------------------------------------------------------|------|------|------|------------|
|name         |Remote Brilliance     |                                                                  |      |      |      |            |
|objective    |                      |                                                                  |      |      |      |            |
|Strengths    |                      |Uniquely serves a market                                          |      |1     |0     |maria lucena|
|Strengths    |                      |There is demand for remote jobs                                   |      |1     |0     |maria lucena|
|Strengths    |                      |Noble goal                                                        |      |1     |0     |maria lucena|
|Weaknesses   |                      |There are many online tools that serve a similar purpose          |      |1     |0     |maria lucena|
|Weaknesses   |                      |The goal could be too broad                                       |      |1     |0     |maria lucena|
|Weaknesses   |                      |Lack of intellectual property                                     |      |1     |0     |maria lucena|
|Weaknesses   |                      |Users can learn the purpose and apply to other tools              |      |1     |0     |maria lucena|
|Opportunities|                      |Leave the goals portion out if the scope becomes too guide        |      |1     |0     |maria lucena|
|Opportunities|                      |Limited resources for conducting in-depth studies                 |      |1     |0     |maria lucena|
|Threats      |                      |The idea could be quickly mimicked by larger professional networks|      |1     |0     |maria lucena|
|Threats      |                      |The UI will be basic                                              |      |1     |0     |maria lucena|


***

## Feasibility

Description of feasibility

![(A feasibility study examines operational, technical, economic and schedule factors.  Shelley & Rosenblatt, 2016)](https://github.com/mpiantella/tiffin-capstone/blob/main/docs/feasibility.png)
 
Shelley & Rosenblatt,2016

**Operational** 

Remote Brilliance’s primary goal is to connect women to find remote jobs, help them improve their lives, and help close the gender gap. The application should behave similarly to LinkedIn or FlexJobs, but with the added focus on the specific audience and their needs. The UI should be self-explanatory and easy to follow, but a few guides should be created to simplify it for most novice job seekers. All levels of expertise should be assumed, but the least knowledgeable end will be given higher precedence.

**Economic**

The application will be using the AWS free-tier offerings of AppSync and Lambdas mainly. By using S3 with the basic settings to serve a Single Page Application (SPA), the costs of acquiring a domain name and paying host services are bypassed. AWS CloudFront will potentially incur the highest charges, but the free tier should cover this project “50 GB of data transfer out, 12 months free”.  Using a dedicated IP with custom SSL costs $600 a month. However, AWS allows users to “use your own SSL certificates with Amazon CloudFront at no additional charge with Server Name Indication (SNI) Custom SSL” (Amazon CloudFront Adds SNI Custom SSL and HTTP to HTTPS Redirect Features 2018). Deploying the application will not incur costs, but once it starts accepting traffic, the billing alerts should be configured. 

**Technical**

I will be the only developer working on this project. After conducting some analysis of the required work, I’ve decided to limit the functionality only to have the training portion be static lists. Some structure should be added to help users save and customize priority for going over the content, but other than that, those pages will be static content either loaded from other pages or links to them. All the necessary skills are available for this.

**Schedule**

The project features will need to be limited. The UI should be aesthetically pleasing, but the minimalist approach will be taken. Implementation should be limited to 8 weeks (or 4 Sprints). Design should be completed within a week. 

ROI 

This project has a single developer to execute all of the phases. Popular job-search sites, like Indeed and LinkedIn, have millions of visitors a month. Indeed.com reports it has 250M unique monthly visitors (About indeed, n.d.). The department of labor reports in 2020, there will be 75,538 women in the working force, which make up 48% of it (Women of Working Age n.d.). Remote Brilliance seeks to serve those part of the workforce and those searching. After scanning the market, the aim is to strive for 10,000 active users in the platform a month. 

Infrastructure Costs

This leads to a monthly cost of AWS reaching $240 (S3 $20 + CloudFront $85 + AppSync $75 + Lambda $40 + DynamoDB $20, in a year this would cost at least $2880. The first year is free if the consumption does not exceed the free tier specification. Calculating the expected volume of traffic increases for the first three years, the costs of AWS should be around $6000.

Staff Cost
An engineer working full-time on the project for eight weeks would be $25,600 (40 hours x $40 x 16 weeks). Hiring the engineer full-time by offering a $50,0000 salary for three years will cost $150,000. 

Other costs
Advertisement and unexpected costs can be budgeted at $5000 per year.

Business Model

The application can create revenue in two ways: stay free of charge and offering advertisement with a pay-per-click model. That will allow the application to remain nonprofit, and it will help work towards the UN’s Sustainability Goal #5, Achieve gender equality and empower all women and girls (United Nations, n.d.). Another option is to have a subscriber model that will charge a reasonable monthly fee per job posting. To remain comparable and competitive with similar firms in the market, it could start at $20 for up to 10 posting a month. As the site user base and traffic increase, those prices will need to be reevaluated.

Calculating ROI

Costs per year: $2880 (AWS)+ $50,000 (Staff) + $5000 (Other) = $57,880
Revenue per year: (1000 subscribers X $20 x 12 months) = $240,000

Three Years Investment ROI

Amount invested: $173,640
Amount Returned: $720,000


| Investment Gain      | $546,360.00 |
| ----------- | ----------- |
| ROI      | 314.65%     |
| Annualized ROI  | 60.40%       |
| Investment Length | 3.01 years       |


## Risks

Time is a significant constraint for this project. With only one developer on board, I would need to manage my tasks very carefully and not overexert any duties. There is a lot to build, and the best way to manage the risks is by instead of building functionality that does not add significant value. AWS can become costly if the services being used are not configured correctly. Use billing alerts to know when the testing is close to hitting the free tier accommodations and try to halt actions that incur extra expenses. UI will need to remain simple to avoid scope creep with design implementation. Security needs to be evaluated with Cognito or AppSync.

***

# Analysis

**Expectations**: Getting the requirements. 5 Categories: Input, Output, Process, Performance, and Security. These can be obtained in many ways (interviews (especially users), surveys, looking at the old system, looking at paper output documents, looking at input documents, etc.). Once you get the requirements, then you make a logical model of the system. She would want to make a model of each screen of the APP. Many requirements should be noticeable in the model such as inputs, processes, and outputs (security and performance may not be so obvious in the model). You would take other things into consideration such as good interface design practices, If there is a database behind the App, etc.

# Design

**Expectations**: Here is where you can build the APP based on the logical model.

# Implementation

**Expectations**: This is testing all aspects of the system and mapping out how this will be implemented. If she is going to list it for sale then or for download, There would be an implementation plan on how this will be done. Training and user manuals (if an App this may be part of the APP). 

# Controls and Maintenance

**Expectations**:  Security will be built into the App. If she will have users logging in, how many attempts before they are locked out, encryption, etc. She may need to outline this in a report too. Maintenance is more post-implementation and she may not be able to do this section. There are 5 types of maintenance: perfective, corrective, adaptive, and preventive



[References](https://github.com/mpiantella/tiffin-capstone/wiki/References).