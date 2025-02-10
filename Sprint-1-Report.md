# Sprint 1 Report  

**Prepared By:** Matthew Isip, Francis Corona, Ian Stewart, and Connor Ostrowski  

---

## Intended Progress  

The purpose of this first sprint was for us to gain a greater understanding and familiarization with AI Assistants, Vector Databases, and how they would apply to our AI search feature. This allowed us to identify areas in our intended approach that would require greater focus for future sprints.  

Matthew’s goal for the sprint was to set up and create the vector database within OpenAI that would be used by the OpenAI assistants to generate tags for the different pieces of artwork.  

Francis’s goal for the first sprint was to become familiar with the artificial intelligence tools needed to complete the project. His goal was also to get a proof of concept working to see what was possible for the project.  

Ian’s goal for the sprint was to evaluate possible ways for the AI assistant to differentiate between different types of artwork, whether it is a painting, photograph, or physical object. He also had to evaluate different AI models for image-matching effectiveness.

Connor’s goal for sprint 1 was to explore the capabilities and features of Make.com. There were a handful of tasks that involved using Make.com to create scenarios. The most significant was implementing the OpenAI API key with Make.com so we could use it to prompt it for results.  

---

## Progress Reflection 

Matthew is feeling good about the group's progress through the first sprint. He thinks that taking the first sprint to learn a little more about how the assistants and classifiers will work together will ultimately set the group up for success in the long run. He is looking forward to this upcoming second sprint as the group will be able to apply what they have learned to the actual Art Database and begin on their model.  

Francis is feeling okay about the group’s progress for the first sprint. It was important that the group took time to understand the tools and concepts involved in the project before jumping in. He believes that the AI image search project is headed in a productive direction for sprint two because of the research completed in sprint one. 

Ian feels good about the current progress of the group for sprint one. He enjoyed the extra time spent during this sprint to familiarize himself with the AI systems and various strategies for identifying matching images. As a result of the work done in sprint one, he feels that the group is on track for success during sprint two.

Connor has enjoyed the content that he has been able to learn so far. The group has taken some steps in the right direction to work towards our goal. These are a good step since the scenario Connor created using the Collective Access URL and OpenAI API to create some responses about artworks.  

---

## Problems Encountered 

For Matthew, the only problem that he encountered during this sprint occurred when planning ahead by setting up the Android Development in Android Studio. When attempting to run the application on both an emulator and a physical device, he discovered that the application immediately would crash. With some help from Josiah in regards to the API calls in the project properties, the application was fixed and was able to be displayed on both the emulator and physical device as expected.  

A problem that Francis encountered was storing images directly in the vector database. OpenAI does not support users uploading images in their vector database, so the group spent time working with Josiah Campbell to come up with a solution. Encoding the images in Base64 and uploading those encodings using an API allows the images to be stored in the vector database and should resolve our issue.  

For Ian, a problem that he encountered was in regard to returning appropriate art types from a given input image. It was initially planned to feed just an image into the AI for it to then return similar art, but he found that the AI does not know if the image is of a 2D piece of art or a 3D sculpture. The solution to this problem would be to include text metadata when communicating with the AI so that it knows the medium of the art and other relevant data such as dates and artists.

Connor had some setbacks when the first scenario he created in Make.com did not save and it was lost. This was resolved and eventually helped Connor better understand how Make.com works and was able to make some improvements to the stack. Connor also ran into a hard time when creating the modules to create and parse a JSON from the Collective Access URL.  

---

## Projected Progress  

Matthew feels confident with the overall progress of the group so far, and is looking to pick up a greater load for the upcoming sprint in creating the OpenAI assistants and attempting to connect them to the GV art database.  

Francis thought that the overall workload for the project was a lot but doable with proper time management and communication. The team decided to front-load the work on the first two sprints in anticipation of all the learning that needed to take place. Francis expects his workload to increase over the next sprint now that the team is applying more of the concepts we were learning in sprint one.  

Ian remains optimistic about meeting the project goals by the due date, confident that the current progress aligns with the timelines. He hopes that the project’s trajectory will maintain its forward momentum, ultimately leading to successful competition.

Connor is excited to move forward with the project. There will be a lot of work to do for this project going forward. Connor’s next task involved creating a proof of concept with a small subset of images. This task will have numerous child tasks that it takes before it is completed and it will be how Connor spends a large amount of time.  

---

## Update of Burndown Chart  

![image](https://github.com/user-attachments/assets/2d34898c-3198-4da3-b340-41f17cc136ae)

![image](https://github.com/user-attachments/assets/ae6aecdf-bba7-4c99-ac4d-a0b3ac43effb)

The team worked hard to come up with tasks for sprint one. However, half of the team was not familiar with Jira so the accuracy of the task completion may not be accurate, they were still complete within the sprint 1 timeframe. The team also added an extra tag for tasks that was created, but ultimately were not completed and we felt were not necessary in the future. Looking forward there were a few tasks that were pushed into sprint to.
* SCRUM-3: Generate a proof of concept using a small subset of images
* SCREM-5: AI assistants being able to handle different artworks. 

Blocked Tasks:
* SCRUM-8: Use a vector database to store images
Scrum 8 was blocked because we struggled to find a solution that allowed us to store images in the database that we needed.

---

## Teamwork Reflections 

Matthew believes that the group has done a lot better with their communication through Slack, everyone seems to be on the same page in regards to what is expected out of them. The team is also doing good at setting up meetings through everyone's busy schedules, both with each other and with the client. Everyone also seems to be contributing a good amount of work in a timely manner, and not waiting until the last minute.  

Francis believes that the team has done a great job structuring the beginning stages of the project and communicating what is and is not working with the team. Francis believes we all have a good understanding of each other’s strengths and weaknesses, and we are able to delegate work accordingly.

Ian echoes the previous remarks regarding the improvement of collaboration amongst our team members. He agrees that communication has improved and despite everyone's busy work and school schedules, we have been able to regularly meet.

Connor agrees that the team is working much better together. Communication has improved so that everyone can be more efficient. Connor would like to see people working together on tasks and everyone should feel comfortable to ask questions if they need clarification. The group has a lot ahead of us so it is important that everyone can contribute in a meaningful way.  

---

## Conclusion  

The team was able to complete the following items from Sprint One: familiarizing OpenAI assistants, researching and integrating Make.com with an OpenAI API, automating workflows, and setting up a simple vector database. Our team also spent time working with our client and other resources to plan feasible future sprints. The team feels prepared going forward in the AI Image Search development process and does not foresee any preventable obstacles that would prevent the team from completing the project.  
