Installation Instructions
---

1. Click on the *green* ```↓Code``` button to access a dropdown menu to clone the repo.
2. Copy the repo link provided, or click on the clipboard button to copy the repo link to your clipboard. (I have also provided a link to the repo below)
 - ```https://github.com/djangothesolarboy/horrorflow.git```
3. Head over to your terminal and ```cd``` into a directory you would like to keep the app in, I would suggest Documents, Desktop or Downloads. But it is all on preference, just remember where you put it.
4. Once you have a location you want to place the app, in your terminal type ```git clone https://github.com/djangothesolarboy/horrorflow.git```. Your terminal will begin cloning the repo to your local machine.
5. Upon completetion of the cloning ```cd``` into the app's main directory by using the command ```cd horrorflow```.
6. Once you are inside of the **Horrorflow** directory you will see a few folders; backend and frontend being the most important here. Create 2 new tabs or windows of your terminal.
 A. In one terminal you will want to ```cd``` into the frontend folder -> ```cd frontend```.
  - Run ```npm install``` to install the dependencies.
 B. In another terminal you will want to ```cd``` into the backend folder -> ```cd backend```.
  - Run ```npm install``` to install the dependencies.
 C. In your last terminal, before you do anything else, you will need to open the root directory of the app in your favorite text editor, like VSCode. -> ```code .``` <- This command will open the entire directory in your text editor you have as your default.
  - Once you have your editor open, in your terminal you will want to ```cd backend```. (You could also do it in the same tab as the other one that you've already used that command with)
  - Once inside of the backend folder you will want to ```touch .env```. This will create a ```.env``` file.
  - Inside of your editor look for a file named ```.envexample```. Copy the contents of that file into the ```.env``` file you just created.
  - In that file, generate a ```JWT_SECRET``` for yourself, along with a username, database name, and password.
  - Next you will want to create a user to use with postgres in your ```.env``` file. Whatever you choose in your ```.env``` file will be the same when you create the database. Example: ```DB_USERNAME=db_app DB_PASSWORD=db_password``` -> ```psql -c "CREATE USER db_username PASSWORD 'db_password' CREATEDB```. In your terminal (make sure you are in the backend) create the user based on the same credientials you decided upon in your ```.env``` file with the ability to create databases using this command: ```psql - c "CREATE USER db_username PASSWORD 'db_password' CREATEDB```.
  - Finally you will want to create the database using sequelize-cli with the following command: ```npx dotenv sequelize db:create```. This will create the database used for the application's data.
  - Now you will want to migrate the tables by running the following command: ```npx dotenv sequelize db:migrate```.
  - Lastly, you will want to seed the database using the command: ```npx dotenv sequelize db:seed:all```. 
  - Now the database should be setup entirely and working perfectly! Move onto the next steps to starting the application!
D. Now in both backend/frontend folder terminal tabs you are in, you will want to run the command ```npm start``` in each. This should  start up the application using ports 3000/5000. Upon a successful start, your terminal should open up a webpage in your default browser. If for some reason it doesn't open one for you, you can simply go to ```localhost:3000```.
 - From the homepage you can create a new account and start browsing through the site!

Thanks for cloning the app and checking it out! Please make sure to reach out if you have any issues.