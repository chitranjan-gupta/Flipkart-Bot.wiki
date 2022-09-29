## Creating Telegram Bot
1. Open Your Telegram Account.
2. Search for BotFather.
3. Open the first choice which have a blue checkmark.
4. In the bottom you will Menu section, click on it.
5. After a popup will scroll up, in the popup select 'create new bot'.
6. It will ask for a name of the bot, give the name you like.
7. Next it will ask for a username for the bot, read the instructions to proceed.
8. Now you will get a link to your bot and also the token to access the bot using http api.
9. Copy the token.

## Setting up the environment to run the bot locally
1. Install Git in your system from https://git-scm.com.
2. Install python interpreter for your system from https://python.org.
3. Clone this repository by running the command in your terminal or command prompt `git clone https://github.com/chitranjan01/Flipkart-Bot`.
4. Enter the Flipkart-Bot directory by running the command in your terminal or command prompt `cd Flipkart-Bot`
5. Install the python libraries by running the command in your terminal or command prompt `pip install -r requirements.txt`.
6. Add the token value in the environment variable of your system in windows or Edit the BOT_TOKEN variable in the bot.py.
### Steps to add the token value in the environment variable of your system in windows : 
  1. Search 'Environment variables'.
  2. Select the first choice 'Edit System Environment Variables for your account'.
  3. A popup box will open. Click on 'Environment Variables'.
  4. A window will open. In the Your Section 'Use variables for Your Name' not on system variable section. Click on New.
  5. A Dialog box will open. In the Variable Name Section type 'token'. And in the variable value section paste the token value
  6. Click on ok and ok and ok.
### OR
### Steps to edit the BOT_TOKEN variable in the bot.py
  1. Open the bot.py python file inside any text editor
  2. Search for BOT_TOKEN
  3. Paste the token value which you have copied from the telegram right side of the BOT_TOKEN variable
  4. Save the bot.py file
### Finally
 Run the bot.py by running the command in your terminal or command prompt `python bot.py`
