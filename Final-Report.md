### Abstract

Grand Valley State University’s Art Gallery manages a collection of approximately 30,000 unique artworks displayed across its campuses, aiming to enhance educational access and foster art appreciation among students, faculty, and visitors. Each artwork is accompanied by a QR code linked to the Art at GVSU mobile application (available on iOS and Android), which currently allows users to access detailed information about individual pieces through QR code scanning. To broaden the app’s functionality and make the collection more accessible, our capstone project introduces an AI-powered image search feature. This feature enables users to photograph any artwork, utilizing machine learning techniques, specifically Meta AI’s FAISS (Facebook Artificial Intelligence Similarity Search), to analyze visual characteristics such as color, form, texture, and composition. The app then recommends visually similar artworks from the collection, encouraging users to explore related pieces and engage more deeply with the gallery’s holdings. By integrating this innovative feature, the project aligns with the gallery’s mission to promote art education and appreciation while leveraging cutting-edge AI technology to enhance the user experience.

### Introduction

The Art at GVSU mobile application serves as a digital gateway to Grand Valley State University’s extensive art collection, offering users access to detailed information about artworks displayed across its campuses. However, the app’s previous search capabilities were limited to QR code scanning or manual searches by artwork title or artist name. These methods required users to have prior knowledge of the collection or physical access to a QR code, which restricted exploration and engagement, particularly for casual visitors or those new to art. Recognizing the potential of artificial intelligence to transform user interaction, our capstone project introduces an AI-powered image search feature to the Art at GVSU app. This feature allows users to photograph an artwork, after which the app employs Meta AI’s FAISS technology to identify and recommend visually similar pieces from the collection. By analyzing attributes such as color palettes, textures, forms, and compositions, the feature empowers users to discover artworks effortlessly, fostering curiosity and appreciation. This advancement not only enhances the app’s accessibility but also aligns with the gallery’s goal of making its collection a dynamic educational resource for diverse audiences.

### AI Image Search
Our feature is displayed next to the QR scan icon on the search tab of the mobile application, allowing users easy access (Figure 1). Once a user selects the AI Search feature, the camera becomes available for the user to take a picture of the desired art piece (Figure 2). From there, the user simply scans a piece of artwork located at GVSU.

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/edf5f7a9-8af0-4c1d-8260-35e5df9488cd"
    alt="Figure 1"
    width="300"
  />&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
  <img
    src="https://github.com/user-attachments/assets/51cdf795-ec8a-44ee-8244-95dca1d7fdc4"
    alt="Figure 2"
    width="300"
  />
</p>

<p align="center">
 <strong>Figure 1</strong>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<strong>Figure 2</strong>
</p>

After capturing an image with their phone, the photo is sent to generate vector embeddings using two models: CLIP and ResNet101. The embeddings are then processed by Facebook AI Similarity Search (FAISS), which was implemented to support local deployment of the app. A FastAPI web server returns JSON responses to the app.

On the front end, the user can see the image they selected (Figure 3), in addition to several related pieces of artwork that the user is then able to select and view. When the user clicks a related image, the name of the artwork, the artist behind it, and other information are displayed (Figure 4).

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/74bdb2d4-3554-4d64-8dc2-eb42bbf6bc7d"
    alt="Figure 3"
    width="300"
  />&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
  <img
    src="https://github.com/user-attachments/assets/9a2290ac-3911-4222-9aa3-575af2e83a0f"
    alt="Figure 4"
    width="300"
  />
</p>

<p align="center">
 <strong>Figure 3</strong>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<strong>Figure 4</strong>
</p>

Our project uses FastAPI to power a backend for our image search. Initially, the art database is uploaded and then processed using a combination of CLIP and ResNet101 to generate complex embeddings that represent both the visual and semantic traits of the artwork. These embeddings are stored in a local FAISS vector database, allowing for fast and efficient searching across thousands of images.


The Art at GVSU app connects to this backend and queries it with the image taken by the user. An embedding is created from this image and used to query the vector database. The system returns a list of similar image IDs, which correspond to the IDs within the museum’s Collective Access database. This allows the app to retrieve and display the relevant artwork information.

Through the implementation of our feature with the front end, we utilized pre-existing Kotlin libraries and Jetpack Compose on the Android side. On the iOS side, we used Swift to implement the AI button, Camera, and Results views.


### Software Engineering Code of Ethics and Professional Practice:

* 2.03. Use the property of a client or employer only in ways properly authorized, and with the client’s or employer’s knowledge and consent.
  * We followed this code in numerous ways. Our client was able to supply us with images from their art collection that they own. 
* 3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose
  * We set goals at the beginning of the project with keeping in mind that we had to develop our skills in the areas of AI and app development. 
* 4.03. Maintain professional objectivity with respect to any software or related documents they are asked to evaluate.
  * We were able to have many productive discussions as a team and with our client which we centered around software development. 
* 6.08. Take responsibility for detecting, correcting, and reporting errors in software and associated documents on which they work.
  * All members were counted on and delivered when issues came up in software or other documents. 
* 7.05. Give a fair hearing to the opinions, concerns, or complaints of a colleague.
  * Every team member felt that they could give an opinion on topics and they would receive a fair hearing. 
* 8.04. Improve their understanding of the software and related documents on which they work and of the environment in which they will be used.
  * Each member gained valuable technical experience and improved their background knowledge of software development. 

### Teamwork Reflection:

Matthew has learned a lot about the use of custom APIs and the use of AI assistants throughout this project. He has also learned a lot about what goes into project management and the relevance of scrums in completing tasks. He is proud of the way that the group was able to overcome challenges within the earlier sprints when searching for a model that would work for the group's case. The group stayed persistent and ultimately was able to deliver a product to the customer that they were satisfied with.

Connor was able to gain valuable skills surrounding how models like ResNet and Clip work to create computer vision techniques. These helped us to identify and classify images that share common characteristics. Connor was also able to gain experience with vector databases, like Pinecone. The databases store large arrays of data about an image, and sort them based on how similar the values are. 

Francis Corona gained valuable experience throughout the AI Image Search project. He was able to learn new technologies such as vector databases and implementing AI strategies. He also gained experience working with existing code bases and with new programming languages such as Swift.

Ian Stewart gained a lot of valuable experience through working on this project for the GVSU art gallery. While working with the AI models, he learned about vector embeddings and vector databases, and how to utilize this technology to perform image search. He was also able to recall his knowledge about project management and how to use sprints to plan out the work. Ian is proud of the work that the team has been able to get done over the past few months.


### Conclusions:

Throughout the team's semester, we were able to develop an end-to-end functioning prototype for the GV Art Gallery. Using a sample piece of artwork, the team was able to construct and host a model and successfully display similar artworks within the app's front-end. The team faced trouble in the early stages when coming up with an AI compatible database that was able to handle images. Bouncing around from software to software, the team was able to figure out a solution that successfully returned scores for artworks. Another issue that the team faced was within the Jira software, as stories began to merge after the completion of sprints, as well as charts displaying improperly. The team was still able to navigate through these issues and was able to eventually find a solution. The team utilized a range of skills taken from classes here at Grand Valley, like Mobile Application Development to help with the creation of both IOS and Android Front-Ends, and Data Mining to help with the creation and training of the Artwork model. Throughout the issues encountered, the team was able to still deliver a product that was complete, and gave the customer a product in which they could expand it from the subset of images, to cover the entire database of over 30,000 images. Overall, the team was able to learn a lot of valuable skills that they will be able to use in their future endeavors. The use of custom AI assistants was something that was new to the entire team, and having the ability to learn about them now within such a growing industry will only benefit them in the future.

https://docs.google.com/document/d/1sq9XSsW7CpdTOOm_FGoKw_zYcXRNQsUDMYigRKeODz0/edit?tab=t.0