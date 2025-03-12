# Sprint 3 Report

## Prepared By:
Matthew Isip, Francis Corona, Ian Stewart, and Connor Ostrowski

## Intended Progress (All of Us)
The purpose of sprint 3 was to catch up with the development of our AI model which was rolled over from the previous sprint. Sprint 3 also featured iOS and Android front-end development, which contained the tasks of creating screens to handle the results from our created feature.

Matthew’s goal for Sprint 3 was to work on the Android development, preparing the screens that the users would use to access the AI feature once completed and prepared.

Francis’s goal was to work on developing the iOS application UI. His goal was to complete all the pages for the application that would be connected to the AI later on.

Ian’s goal for the sprint was to evaluate CLIP and how it can be used to perform a similarity search in the GV art database. A second goal for Ian was to research how to use CLIP’s multimodal capabilities to combine images and their metadata in the embeddings stored in the vector database.

Connor’s goals for this sprint included numerous objectives that were centered around the implementation of a vector database for this project.

## Progress Reflection (All of Us)

Matthew was unable to fully complete his intended progress for Sprint 3, however he was able to gain a start on building the screens. Matthew felt like he was able to put in a good effort for the sprint, however the entire process of setting up the screens would require more time, as he was unable to work on the project through Spring Break.

Francis was not able to fully complete the UI for the iOS application. He was unable to fully complete it due to becoming sick over spring break. He was able to start working on the first page of the iOS application where the user would select to use the AI feature. He also created a new branch for the iOS application to do so.

Ian continued his search into CLIP and spent time learning how the model functions so that we can maximize its functionality. He researched how to use the Pinecone Database alongside the AI models. Additionally, Ian looked into running CLIP through the HuggingFace API so that we can move away from hosting the models locally on our devices.

Connor was successful in the work completed for sprint 3. There were many tasks to complete, but by the end of the sprint, there was a large amount of progress made. This work started with the research of numerous Machine Learning models that would be applicable to this project. Of the handful of models, the decision was to proceed with a program that would combine two models, CLIP from Open AI and ResNet 101. The next progress made was that a Pinecone vector database was initialized using AWS Cloud support, 2560 dimensions, and a name. Connor then developed a program that took in all the previous tasks into one. This program uses CLIP and ResNet to create embeddings, then it takes the results from both models and concatenates them. Next, the program uploads the combined embeddings to the Pinecone Database and returns the IDs of the top 5 results.

## Problems Encountered (All of Us)

The only problem that Matthew encountered throughout Sprint 3 was the sprint including spring break which took half of the sprint, requiring the rest of the development to be pushed further onto Sprint 4. As for the development side of things, Matthew encountered no problems in the week ahead of spring break, as he was able to gain a start on the screens.

Francis encountered issues regarding building the iOS application. Some files were in the wrong place that needed renaming and were moved to the root folder. He also had an issue regarding SHA-1 and the iOS app that he is continuing to troubleshoot.

Ian did not encounter any major issues as he worked through Sprint 3. The largest issue was a lack of availability during this sprint as a result of being on spring break. This unavailability put him behind on his work, so he will need to catch up during Sprint 4.

Connor was successful in most of what he wanted to accomplish. There was testing on different models that had to be done. This included doing some research on the differences between them and then actually testing them. Now, there may be better options or combinations of models that were not explored, but Connor is happy with the results that the current program produces. This may need to be explored at a later stage.

## Projected Progress (All of Us)

Matthew still feels good about the overall progress of the group. He thinks that the rest of the group was also under the impression that we would have additional time to work on sprint 3 due to spring break falling within it, however, he still feels confident in the group's ability to complete the feature if everyone is able to make progress and get their sections of the project completed.

Francis believes the group will complete the project by the deadline. Pushing some of the development to sprint four will cause the group to not be able to complete as much testing on the software, but the client is more interested in a rough working product that can be built on.

Ian continues to remain optimistic about the progress of our group. He is hopeful that we will be successful in completing this project for our client. A lot of work still needs to be done over the next few weeks, so the team needs to remain focused so we do not fall behind.

Connor is still hopeful that the project will be successful. The app development part should hopefully run smoothly as we already have a fully built app. The remaining tasks needed for the AI would be finding a Cloud-based solution to contain the ML program. The thought is that the app would use API calls to link all of the software together. It may not be possible to have the program directly integrated into the current app, since it would increase the size of the app considerably.

## Update of Burndown Chart

The team is continuing to work on resolving issues with Jira.

![Screenshot 2025-03-12 at 4 57 59 PM](https://github.com/user-attachments/assets/f9bc682b-5405-49a0-a29a-88926ffdafd9)

## Teamwork Reflections (All of Us)

Matthew feels confident in the team, he feels the team has done a better job of communicating their progress and their blocks. He feels that the team has also done a good job in breaking up the work evenly so that each member is making a significant contribution to the project. He feels that the team has gone a little quieter about progress over spring break but that was expected, as we come back and prepare to hit the project hard again as a team and ensure that progress is being made.

Francis believes that the team needs to continue to work on communicating. It still needs some improvement and more collaborative teamwork. He thinks that it is understandable that not as much progress was made on this sprint due to vacations/sickness over break and the hectic week prior with the majority of professors wrapping up exams. Francis believes that the team will crush the next sprint.

Ian believes that the team has been working well together. Although we all have busy schedules, we have been able to find time to work together, accomplishing our goals for the project.

Connor is confident that with teamwork and constant communication, the project can advance forward. He feels that there could be more explanations from each team member about their work so everyone is on the same page.

## Conclusion

The team was able to complete the following items from Sprint 3: Start the process of building the iOS and Android UI, created embeddings, and uploaded them to our Pinecone database. The team feels prepared going forward now that exams and break have subsided.
