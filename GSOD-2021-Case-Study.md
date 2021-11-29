# The R Project: Organize useR! Conference Documentation

Organization or Project: The R Project ([Season of Docs 2021 wiki](https://github.com/rstats-gsod/gsod2021/wiki))

Organization Description: [R](https://www.r-project.org/) is an integrated suite of software facilities for data manipulation, calculation, and graphical display. There are thousands of add-on packages available through the [[https://cran.r-project.org/][Comprehensive R Archive Network (CRAN)]], extending the core functionality of R to cover a wide range of tools for modern data science. 

Authors: [Matt Bannert @mbannert](https://github.com/mbannert), [Noa Tamir noatamir](https://github.com/noatamir), [Heather Turner (@hturner)](https://github.com/hturner)

# Case Study

## Problem Statement: What Problem Were You Trying to Solve With New or Improved Documentation?

[useR!](https://www.r-project.org/conferences/), the annual conference of The R Project for Statistical Computing, is organized by a different team of community organizers each year. Before this project, information was mainly passed from one organizing team to the next in the form of a large directory/repository of files produced during the organization. This was hard to navigate, with a lot of extraneous local/event-specific detail. Long-term history was not well-preserved, with some pieces of information gathered centrally, but other information scattered in direct messages/emails/documents that were not passed on, or that was only stored in people's memories. This meant that organizers often re-evaluated/re-designed similar tools or processes and they often found it easier to ask questions of past organizers than to find out information for themselves. It also made it hard to ensure improvements made one year were carried over to later years.

New and improved documentation was required to ease the burden on both conference organizers and the voluntary groups that support them across the years, such as the R Foundation Conference Committee (RFCC). This became even more important with the higher demands on organizers due to the requirement for a strong online component. Comprehensive and centralized documentation was expected to help sustain a high-quality conference and to facilitate longer-term planning.

## Proposal abstract: a brief summary of the original organization proposal

In this project, we gather facts about previous useR! conferences as well as existing pieces of documentation around the useR! conferences and streamline this information into two main outputs: a useR! knowledge base and an interactive information dashboard. The knowledge base is organized in the form of an online book. The satRdays knowledge base from the wider community of the R Language and the DISCOVER cookbook are examples of existing HOWTOs similar to the suggested knowledge base. The cookbook's focus on diversity and inclusion in scientific computing conference has particular role model character for our proposal. The information dashboard provides a tool to interactively browse historical information. It visualizes stats and figures of past conferences and links to resources to support future planning, such as scaling and budgeting. Dashboard were useful to the R community in the based as they provide a record and promote engagment (see also useR! 2019 tweets). 



## Project description: a narrative description of your project.

Include: 

<!-- Matt: I suggest to write one paragraph, i.e., at least 2 sentences for each of these questions / bullets (and then probably remove the h3 header artificially introduced by me. -->

### How you created your proposal (and link to the original project ideas page).

### How you recruited and selected a technical writer or other participants.

The 2021 edition of useR! was explicitly advertised as an online conference early on. Doing so allowed for an unprecedented inclusivity, welcoming participants from more than 130 countries. This global community effort also provided the seeding ground for this GSOD project.
Participants were partly involved in the proposal, in fact the dashboard idea was suggested by the actual developer of the dashboard.
Technical writers for the knowledge base were selected based on their written application to the GSOD admins.

<!-- @Heather can you add 2 sentences about the recruiting of the technical writers -->


### Who worked on the project (use usernames if requested by participants).

Noa Tamir worked on the project as a project lead. Ben Ubah worked as a developer for the information dashboard. 
The following people contributed as writers to the knowledge base: 

- Yanina Bellini Saibene
- Liz Hare
- Dorothea Hug Peter
- Rocío Joo
- Natalia Morandeira
- Sangeet Moy Das
- Andrea Sánchez-Tapia
- Nathalie Vialaneix

Heather Turner and Matthias Bannert supported the project as GSOD admins. 
The project used the time and scope according to the original proposal. 

### What went well? 

The project management worked well and was able to overcome major hurdles such key contributors dropping out. We were able to integrate and coordinate a diverse group of people across timezones. We would definitely choose similar roles for such project again -- in particular the project lead role paid off. 

### What was unexpected? What hurdles or setbacks did you face?

In August multiple contributors were unavailable for a several weeks due to personal reasons. One person decided not to come back and the team had to recruit a replacement and regroup. To make up for the lost time, we had to increase our pace in the last three months of the project. An additional, but minor hurdle was the availability of historical information to the entire team. 

### What documentation was created, updated, improved, or removed? 

We created a brand new knowledge base collecting, streamlining and updating information from different sources. Information about previous years was mostly gathered from different git repositories and exchange with the R Foundation Conference Committee (RFCC). The secound outlet is an information dashboard statistics around the useR! conferences. Both the dashboard and knowledge base make use of R language based static website generators to create and update content. The knowledge base makes use of the R {bookdown} package to render an online book from markdown. The info dashboard is rendered using the {flexdashboard} R package. We make use of continuous integration / continuous development technique to facilitate deployment to GitLab Pages or GitHub Pages. Neither documentation tool existed before the GSOD project. 




## Did this project result in any new or updated processes or procedures in your organization?

Given the size and scope the useR! conferences, useR! 2022 was already in the making when the GSOD project started. Hence we expect our work to graze the upcoming useR! but have much larger effect on future organizers and the R Foundation Conference Committee. Because local organizers are volunteers that change every year, we believe that a comprehensive guide to common useR! processes has the most substantial impact at the beginning of a cycle when teams are being formed and tasks are shared. The same is likely the case for the statistics on the conferences that help analyze trends around the conferences as they help to set the focus for the respective upcoming conference. 

The onboarding process for new useR! organizers will make use of both documentation tools. Particularly, pointers from one organization team to the next can use the new documentation as a homogeneous, quality source to refer to.  After each useR! conference organizers will update both, the information dashboard and the knowledge base.


## Metrics

Because useR! is an annual conference, usage rate metrics will become most useful only after July 2022 when the 2022 edition of the conference is in the books and a new team of organizers takes over. Apart from usage and popularity metrics, the time to reach certain milestones within the yearly conference cycle are potential benchmarks to show the value of of the documentation project. Feedback from the yearly, local organizers collected by more time invariant parts of useR! organization such as the R Foundation Conference Committee or the recently assembled global useR! working group is a valuable future metric. In addition, metrics that measure the scope of the documentation such as the amount of old documentation that was replaced give insights already today.

 
<!-- 

At least 80% of the conference-related markdown files currently maintained in the useRorganization GitLab repository and the Forwards conferences and event_best_practices GitHub repositories are deprecated by incorporating and updating that information in the knowledgebase.  noa/heather check with Andrea or manually
The information board documents key information (e.g. keynote speakers, program committee members, presentation numbers) for at least 5 years, up to the present year.  noa: done for X years back  The new dashboard is used by useR! organizers and the wider R community. This would be measured by searching for links to the dashboard in the organizer communication (e.g. Slack workspace) and internet (e.g. with Google Search Console).  new organizers are using it. X% of uinique users are from the USoA where the current organizers are from  - it is our biggest source of  users at the moment [working group shortlink, USA organizers shortlink] 
At least two community members that are not directly involved in the project contribute corrections/updates to the documentation or data sources it relies on, by making a pull request or commit to the git repository. this is in one of hte meeting minutes and Andrea or Ben know more names. As many as X, so Y times obver -->

## Summary: 
In 2-4 paragraphs, summarize your project experience. What did you learn? What would you do differently in the future? What advice would you give projects trying to solve a similar problem with documentation?

The overall project experience was very positive. First, we are confident to have started a resource with value to our community. Second, it was great to see a heterogeneous, global team successfully conduct the project and deliver on time. Third, we were able to overcome challenges thanks to organization, team effort and the apt duration of Google Season of Docs. 



The team consisted of a project lead, two main contributors, a group of supporting volunteers and two GSoD admins. We learned how to meet each person at their own pace throughout different phases of their contribution and stages of the project. The project lead role helped us  manage different energy levels, preferred time of work while structuring and leading progress and content meetings alike. Based on this experience we advise other projects with multiple contributors to carefully choose a suitable person for project lead responsibilities. 



 


* Be ready to quickly work out a plan B in case the team changes
* It was great to have a heterogeneous team be succesful - this kind of work inspires us 
* The team structure worked really well for us: 1 lead, 2 contributors, group of volunteers to support
* Each person took some time to find ( and voice ) their own prefered time of work and had diffrent energy levels throughout the project and we learned how to meet each person at their own pace 


------------

Meeting minutes: https://gitlab.com/rconf/userorganization/-/wikis/GSOD-Meeting-Minutes-TOC

Original Proposal: https://github.com/rstats-gsod/gsod2021/wiki/GSOD-2021-Proposal

Infoboard Gitlab: https://gitlab.com/rconf/userinfoboard

Knowledgebase Gitlab: https://gitlab.com/rconf/userknowledgebase

------------
Case study guidance
Keeping a weekly log of project updates will help you create your case study. For each week, record project progress (including links to pull requests, issues, or conversations, where useful), what went well (or not well), things you learned, and questions that were asked.
When writing your case study, be kind. Avoid blame and keep it constructive. Remember that case studies are public!
Use the same tone in your case study as you would for a blog post or tutorial; don’t be overly formal.