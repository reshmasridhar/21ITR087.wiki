Welcome to the 21ITR087 wiki!

***

step1:check git version(git --version)  

![image](https://github.com/reshmasridhar/21ITR087/assets/118598698/a7836350-124e-43c9-bb88-768b206dbfae)  

Step2:create a folder/directory and open it in cmd
      once it is opened give the command(git init) .this command will create a directory called .git inside the respective directory  

![image](https://github.com/reshmasridhar/21ITR087/assets/118598698/dec28f18-8bb2-4089-9259-c9858d7e8a53)  

step3:create a text file,then enter the command(git add .\textfilename.txt) in the cmd.This command adds the text file to the stagging area.  

![image](https://github.com/reshmasridhar/21ITR087/assets/118598698/d153cc37-a415-4909-8d8c-cbfc1a20f9c3)  

Step 4:configure using the commands( git config --global user.name "reshmasridhar" and git config --global user.email "reshmasridhar0804@gmail.com")  

Step 5:enter the commit command(git commit -m "first commit") along with any message. now the file is in the local repository.  
 
![image](https://github.com/reshmasridhar/21ITR087/assets/118598698/d30c10ee-e4be-4716-b3dd-a68b16febf0d)  

Step 6:enter the command git branch -M main,so that the branch name is renamed to main from master  

![image](https://github.com/reshmasridhar/21ITR087/assets/118598698/f6a6aaf3-6be7-4980-923d-43427e48adcc)  

Step 7:enter the command (git remote add origin https://github.com/reshmasridhar/21ITR087.git) this command specifies that whenever a file is pushed it should be pushed to this particular repository.  

Step 8: enter the command (git push -u origin main) .now the local repository is pushed to remote repository.  

![image](https://github.com/reshmasridhar/21ITR087/assets/118598698/0cbd3fe6-8cab-4f2b-90fc-0e8bd556166d)  


Step 9:To protect from directly editing the main branch,go to branches --> branch protection rule --> enable require a pull request before merging  

![image](https://github.com/reshmasridhar/21ITR087/assets/118598698/d84e8699-4077-460f-a4a6-449be3604917)  

Step 10:without directly editing the main branch we can create a new branch named dept-branch  

![image](https://github.com/reshmasridhar/21ITR087/assets/118598698/c1ae2e13-321e-46c5-bd85-7665b80d4f01)  
  
Step 11:update the text file and save the file. Then run the following commands to add and push the file in that branch  
   
![image](https://github.com/reshmasridhar/21ITR087/assets/118598698/9875498e-9bcc-47ad-ae1a-77f4e1e7cc01)  
Step 12:once the file is pushed it will ask for a review  
  
![Screenshot 2024-06-20 223306](https://github.com/reshmasridhar/21ITR087/assets/118598698/027793a4-32ab-48f1-88ec-6d64f1143175)
Step 13:Add collaborator  
![Screenshot 2024-06-20 224133](https://github.com/reshmasridhar/21ITR087/assets/118598698/ed76fe2d-2322-42cf-9619-5c7f16d5be9e)  
step 14:Add reviewer   

![Screenshot 2024-06-21 085055](https://github.com/reshmasridhar/21ITR087/assets/118598698/0208d302-9a91-4142-96b5-c54900ddd267)
Step 15: once they reviewed and approved this pull request your new branch is successfully merged with the main branch
![Screenshot 2024-06-21 090059](https://github.com/reshmasridhar/21ITR087/assets/118598698/30707d6b-5385-4e63-9778-f1fdf0dd4a8d)

  


   




 







