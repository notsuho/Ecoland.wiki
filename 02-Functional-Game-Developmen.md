Functional Game Development Documentation by Development & Implementation Team (SJ & KA)
For the 16.2 2026 meeting as needed
Also, for PG internal guidance
Last updated: 15.2 2026

Technology Review
For the game development portion of the project, Unity was picked as the editor. The reason for this was because Unity was what the game team members had most prior experience working with, and the customer did not have any specific requirements on which engine should be used.
For documentation and internal guidance purposes, the team is using Unity with the following specs and/or versioning:
•	Unity Hub -- v3.16.2
•	Unity Editor -- v6000.3.5f2
Because there is no previous work in Unity to account for, the team will be starting from a clean slate. The editor version is the latest as of writing, and the main reason for choosing it is that it will ensure our working version will be unlikely to become deprecated during development.
There was also a matter of the database as mentioned in the project plan’s software section, and for which the customer asked for clarification during SG1. In a PG team meeting after the SG1, the team discussed this, and it was decided that implementing a database solution for the articles is likely unnecessary. This is because the format of the news articles used will likely be JSON or XML, which we believe can be handled without the need for a dedicated database. Additionally, because the recommended course of action for obtaining the articles would be to download them in batches to build a collection from which the game can draw from, without the need to request new ones during runtime, thus mitigating potential issues with internet connection or API availability.
For IDE use, we recommend no enforced choice: i.e., team members may use what they are most comfortable with. As a lot of the work will be done in the Unity Editor, this will leave mainly the scripting to be carried out in IDE, the programming language for this in Unity is generally C#.

Github Repository
Has now been added, both game team members have been added as collaborators, rest of the PG members can be added if needed. In case the customer wants it (And PG team approves the decision), they can also be given view-only rights to the repository if they have a GitHub account they can use for this purpose. This will also help with the later project steps after deliverables, so the customer can fork the project repository in its final state for future use or sharing.

Steering Group 2 update
The game team has been working on learning the Unity tools and workflows as well as preparing to start working on transferring the game flows and logic over from the design team’s work. Some of the design and news team’s Figma work has been imported to Unity to be used as assets, such as backgrounds and user interface elements like buttons.
Additionally, because a webGL version that can run in a browser window is likely the best candidate for creating the final Unity build for the Ecoland game, the game team has been experimenting with building a webGL app and hosting it on Github Pages as practice.
Finally, in the progress meeting on 16.2, adding the customer as a view-only contributor to the Github repository was discussed, and the idea was approved.
