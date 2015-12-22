![Use Case Diagram](http://yuml.me/02ac8ec2)
+ B1: User uploads lectures  
    - User signs up if not signed up.  
    - User logs in.  
    - User navigate to the form and browse his pc for the PDF file he wants to upload.  
    - User names the chosen PDF file.  
    - if the name is not unique the system will add a random string to the name to keep the URLs from repeating.  
+ B2: User views lectures' slides  
    - User signs up if not signed up.  
    - User logs in.  
    - User selects the name of the lecture he wants to view.  
    - User navigate through the lectures' slides.  
+ B3: User comments on lectures  
    - User signs up if not signed up  
    - User logs in  
    - User selects the lecture or the slide he wants to comment on  
    - User types his comment and posts it  
+ B4: User likes or dislikes slides  
    - User signs up if not signed up  
    - User logs in
    - User selects the lecture or the slide he wants to like or dislike  
    - User click on the like or the dislike button  
If the user tries to like a slide he liked before the like counter will not be incremented.  
If the user tries to dislike a slide he liked before his like will be removed and his dislike will cause the dislike counter to increment.  
