# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Design
### UML: Use Case Diagram (16 marks)

<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/Case%20Diagram.png" width="650"/>

### UML: Class Diagram (14 marks)

<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/Class%20Diagram.png" width="650"/>

## Testing (18 marks)

### Post Comment
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/Add%20Comment.png" width="300"/>

### Post Image
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/Add%20Comment.png" width="300"/>

### Display All Posts
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/Display%20All%20Posts.png" width="300"/>

### Like
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/Like%20Post.png" width="300"/>

### Unlike
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/Unlike%20Post.png" width="300"/>

### Add comment on Post
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/Add%20Comment%20on%20Post.png" width="300"/>

### Display User's Post
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/Display%20Users%20Post.png" width="300"/>

### Display Posts in Time Range
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/Display%20Posts%20in%20Time%20Range.png" width="300"/>

### Remove Post
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App04/Images/Remove%20Post.png" width="300"/>

### Black Box Testing
*NONE*
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Extension: Used a Parse in DisplayTimeRangePost()
2. Improvement: Create Web version
3. Improvement: Show specific message/ image posted directly after being posted
4. Improvement: Display actual comments on Newsfeed/ View All Posts
5. Improvement: Notification Centre