<img width="250" alt="pitriggers" align="left" src="https://cloud.githubusercontent.com/assets/10930201/17979791/06675dd4-6ac2-11e6-9fd5-4389d78acd6e.png">If you want a text or email alert every time someone's device leaves or arrives, you can easily set it up inside of Initial State!

Go [here](https://support.initialstate.com/hc/en-us/articles/360003857212?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pi%20Streaming%20Presence%20Detector%20-%20%5BSU%5D%20-%20Sign%20up%20for%20account) to sign up for an Initial State account. 

We are going to follow the Trigger notification setup process outlined at [here](https://support.initialstate.com/hc/en-us/articles/360002992031-Adding-a-Trigger?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pi%20Streaming%20Presence%20Detector%20-%20%5BSU%5D%20-%20Adding%20a%20Trigger%20Support%20Page).

Just click on the shelf icon (in the top tray to the left of the Initial State logo) if it's not already open, and click on "settings" beneath your "Who's at the Office?" bucket name. Click on the "Triggers" tab in the settings menu. 

You'll want to set up your triggers like mine on the left. Select the data stream to trigger on (you can use the drop-down list to select from existing streams once a data bucket has loaded or you can type in the stream name/key manually; *note Safari does not support HTML5 dropdown lists). In my example screenshot, I selected "Adam".

Select the conditional operator, in this case '=', and set it equal to either present (which I symbolized with the emoji 🏢  , aka "office") or whatever you used for not present (in my case 🚫 🏢 ).

Click the '+' button to add the Trigger condition and choose either email or SMS. Click the '+' button to add the action. You'll need to input any verification code if adding a new phone number or email to complete setup. Click done to return to the main screen.

Your trigger is now live and will fire when the condition is met!

I set mine up to text me when Adam, the hardest worker at Initial State, finally left the office:

<p align="center"><img src="https://cloud.githubusercontent.com/assets/10930201/17979685/937cf66c-6ac1-11e6-80c6-31f0ac154cf4.JPG" width="250"></p>


[<< Part 3: Reboot on Network Loss](Part-3.-Reboot-on-Network-Loss)