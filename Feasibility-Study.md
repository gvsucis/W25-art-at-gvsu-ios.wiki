# Feasibility Study

## Team AI Image Search 

![Logo](https://drive.google.com/uc?export=view&id=1NzJ9Keod8McHsPO07wDJRukTQA36-nUP) 

**Members:**  
- Connor Ostrowski  
- Ian Stewart  
- Francis Corona  
- Matthew Isip  

**Supervised by:** Nathan Kemler  

---

## Table of Contents

1. [Overview](#overview)  
2. [Languages](#languages)  
3. [Libraries, DBs, APIs, and IDEs](#libraries-dbs-apis-and-ides)  
4. [Code Repository Organization](#code-repository-organization)  
5. [Software Organization](#software-organization)  
6. [Software Installation](#software-installation)  
7. [Test Plan](#test-plan)  
8. [Division of Labor](#division-of-labor)  
9. [Work Environment](#work-environment)  
10. [Sprint Planning](#sprint-planning)  

---

## Overview  
The AI Image Search Mobile App Feature project introduces an AI-driven feature to the existing **“Art at GVSU”** mobile app. The feature will allow users to take or upload a photo of an artwork and identify visually similar pieces based on elements such as **color, texture, composition, and metadata**. The feature will enhance and simplify the search process, deepening user engagement.  

---

## Languages  
The AI Image search feature will be built upon a pre-existing iOS and Android application. The iOS development will be written using Swift, while the Android side will utilize Kotlin. To train our dataset and come up with artwork suggestions we plan to create an assistant through Open AI’s Chat GPT. To effectively search the art database, we plan to create a Vector Database that stores feature embeddings of the artworks This database will enable the identification of art with similar visual traits.

---

## Libraries, DBs, APIs, and IDEs  

1. **[Jetpack Compose:](https://developer.android.com/compose)** 
We plan to use Jetpack Compose in our Android Development to ease the process of building the UI.
  
2. **[Android Studio:](https://developer.android.com/studio)**
We will use Android Studio as an IDE for the Android development. 

3. **[OpenAI:](https://openai.com/)**
We hope to use Image Models built by OpenAi as well as some OpenAI assistance technology.

4. **[Collective Access:](https://www.collectiveaccess.org/)**
Collective Access is currently being used to host the Database responsible for storing the Artwork Data around campus. We plan to use the different objects held by the unique pieces of artwork to train our model.
  
5. **[Visual Studio Code:](https://code.visualstudio.com/)**
We anticipate that we will have to deploy some scripts to run the AI searching  

---

## Code Repository Organization  
We have forked the original gvsu/art-at-gvsu-ios repository and now have a W25-art-at-gvsu-ios repository on which we can develop. The documentation for this project will be located in the repository's Wiki. There will be a branch for each new feature to develop, then it will be merged into the main repository when the feature is complete. There will also be a branch during each sprint where we have planned for software development.  

---

## Software Organization  
For the AI image search project, we will be adding a feature to the Art at GVSU iOS app that allows users to search for works of art based on keywords. Currently, the app contains the app model and SwiftUI. The app has a handful of tabs that allow users to view works of art. There is a Browse tab that displays featured pieces of art, allows the user to explore art in Augmented Reality, and allows users to browse different campuses for art. There is a tours tab that walks the user through a series of locations on a campus/building. The search tab allows users to find art based on the artwork name or artists’ name. The app also has a feature to use the camera on the user's phone to scan a QR code associated with every piece of art. The artwork is displayed with information about it including: Artists, Physical Description, Historical Context, Medium, Work Date, Location, Identifier, and Credit. The Art at GVSU model depends on its ArtGalleryClient to be responsible for the HTTP requests to the Art Gallery’s Collective Access API instance. There is also a server called art-at-gvsu-requests which is a collection of HTTP requests for the gallery’s REST API.

![Figure 1. Art at GVSU App Structure](https://drive.google.com/uc?export=view&id=1frolEzJSGE-ePbEhJo4y-gkVEZ1dqPOC)

**Figure 1. Art at GVSU App Structure**

---

## Software Installation  
To install Art at GVSU app you make a pull request from the GitHub repository for either the IOS or Android version of the app. The app requires secret files to inorder to build the program.

![Figure 2. Android App Downloaded](https://drive.google.com/uc?export=view&id=1gntdaitjEH2XbrUP2ONUz5IlPqCxn2yd)

**Figure 2. Android App Downloaded**

![Figure 3. iOS App Downloaded](https://drive.google.com/uc?export=view&id=1MKZHUdZX4GK6P4bO6cDBITeMzJVo1eeg)

**Figure 3. iOS App Downloaded**

---

## Test Plan  
The primary goal of our test plan will be to ensure that our developments have met the requirements we have set. This will include testing with a small sample of the database and evaluating the output based on some input. We want to ensure that the functionality is consistent and logical. We will then receive feedback from the client based on what they think the machine learning algorithm should determine for results. 

---

## Division of Labor  
We will use Jira boards to manage our tasks during sprints and to assign tasks to members on the team. Each Individual will be responsible for creating new tasks, assigning new tasks, and completing the assigned task.  

---

## Work Environment  
We plan to have a hybrid work environment, there will be times when it is easier for all of us to meet remotely and other times when we can at the library if we don’t have a class. 

---

## Sprint Planning  

### **Sprint 1**  
- Learn to create and use **OpenAI Assistants**.  
- Develop a **proof of concept** with a small image subset.  
- **Design** Image Recognition API.  

### **Sprint 2**  
- Create a **Vector Database** via Collective Access.  
- Integrate **OpenAI assistants** with the database.  
- Implement the **image recognition API**.  
- Ensure image uploads return relevant results.  

### **Sprint 3**  
- Design & implement **iOS Front End**.  
- Design & implement **Android Front End**.  

### **Sprint 4**  
- **Performance optimization**.  
- **Bug fixes**.  

### **Sprint 5**  
- **Documentation and final refinements**.  

### **Sprint 6**  
- **Project submission and presentation**.
