
# CST460 Capstone Project Team Charter and Proposal

**Purpose**: to explicitly state the purpose of the team, how the team will accomplish the assignment, and establish ground rules of professionalism to achieve results.  

|Course Title | CST460_151 Research in Computer Science |
| ------------- | ----------- |
|Course /Term** |Fall 2021|
|Professor’s Name |Owen Fritz|

### Purpose of Group (Project):

To create an application that helps women looking to improve their quality of life, find remote jobs, connect with companies and organizations offering these opportunities, and organizations willing to train them if needed in the state of Pennsylvania.

The tech stack of the application includes Nodejs for the backend and Vuejs for the frontend. The application will need to connect to other APIs to find the networking information users are seeking. It should work like a hub that allows users to:

- There will be two types of users: seekers and supporters. A seeker is a person looking for training, while the supporter either trains or helps seekers connect with trainers.
- Jobs listings and training based on filters (keys word, job or training, zip code)
- Create a user profile.
- Connects to LinkedIn to autofill information. Recommend to users.
- Create a list of jobs to watch and train for. Track progress.
- Notification feature.
- Will have an education center that displays information to other sites.
- Have networking central. Here people can connect and exchange communication. 

### Frontend

I will take a mobile-first design approach for this web application, using responsive design for styles, interactions, and flows. Vuetify is a library with built-in components created based on the Material design specification (open-source design system). Using a library like this saves design time and yields a better product. These style guides have been curated and are visually pleasing, but they are usable and compliant with UX standards. The components in the UI should resemble the components found in the backend, so the entire platform has a uniform language and naming conventions for entities. 

### Backend

Object-oriented principles to design entities and modules will be used. Ideally, components will be loosely coupled, and depending on the size of the application, they would be structured as a monorepo. The language will be JavaScript with Nodejs runtime. It will be a cloud application hosted in AWS. This will be an event-driven application, for which Lambdas can be used as entry points fronted with an API resolver. Because this application will mainly be a hub connecting to multiple APIs, GraphQL can be used to serve all endpoints which are offered in AWS through AppSync. GraphQL is a query and manipulation language for APIs, which has the concepts of resolvers, among other things. Lambdas can be used to host resolver functionality, with a DynamoDb for storage. The code will be hosted in my personal GitHub account.

## Planning 

I will be following the principles of the Software Development Lifecycle with the Agile methodology. I will have a backlog with the Sprint iterations, and while all stories will be assigned to me, I will still track work to do with them and size them so I can better manage the project's scope. Github offers a project management feature to track backlogs using a Kanban-style, which I will be levering. Planning, design, implementation, and monitoring will be tracked here.


## Desired Outcome/Results of the project:

The aspirations I have for this project are twofold. One, to create an application that could be used to help women in the state of PA find better jobs. This scoped application can be used as a model to implement in other places. As for the technical portion, ideally, the UI should be visually pleasing and usable. More importantly, the functionality should meet its goal of leveraging the cloud and services that speed the time to delivery as they promise. It is my own architectural design, and I hope to track this all in a centralized location I can share with my professors and prospective employers. It will become part of my professional portfolio.

## What are the risks and mitigation strategies of completing this project (you may use a table)? 

The main risk I foresee is running out of time due to a broad scope. While I have used some of these tools, especially AWS Lambdas and GraphQL, extensively, I have not done all the parts of an application like this on my own. Also, finding the right resources and endpoints might be time-consuming, and I will need to do extensive research to find these sources. While I have used VueJS, frontend frameworks are not my strong suit, and I fear it will be time-consuming. All of this will be scoped out in the backlog with Sprint goals, this should help mitigate issues at my own check-in points, and I will make decisions on how to adjust if needed to drop certain functionality to move forward.

## Why is this application needed?

As part of my DEC400 Impact course, I am working on a project that considers gender inequality and issues like wage disparity based on gender. Women in PA makes at least 10K less than man a year. The intention is to scope this to a regional platform that could be used to model a national and even international one later. There are many platforms out there, but this could be hyper-focused on helping women find remote jobs, and if they do not qualify, then connect them to resource them that can train them for free or for a portion of the cost. While this can be used by men, women in PA and around the world need to be paid better and deserve a better quality of life. We need to offer more creative ways of tackling this issue and give the power to the women and not wait for those in power to do it for them.


## Are there any other software applications that currently exist like this? If yes, then why is yours going to be better. If not, how do you think this software will perform in a production environment? 


One could argue that LinkedIn is already doing this. There are indeed many networking platforms that focus on helping women become more educated about their opportunities and helping them break the glass ceiling. This wants to connect them to remote jobs and low cost to free training. Ideally, this will connect women to organizations with the funds to help them train and organizations that they can qualify for.

## Team Name
_Pretty Tough_

## Team Logo

![Pretty Tough Logo](https://github.com/mpiantella/tiffin-capstone/blob/main/docs/logo.png)

## Team Motto
_Connect women and improve their lives._